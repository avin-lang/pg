# Design decisions

Each entry was settled on the user's delegation 2026-11-15. Entries marked **Review with the user**
are the debatable ones.

## Rows hold decoded values

A row is `Row(columns, values: Vector[PgValue])`, every value decoded when the row arrives, rather
than raw bytes decoded on `get`. A row is then plain sendable data, so a pooled connection's body can
give rows back, and reading a column twice costs nothing. `get[T: FromPg]` reads a `PgValue` as `T`;
`FromPg` has one static, `fromPg(PgValue) -> Option[Self]`, and NULL is the value `PgNull`, so
`Option[T]` needs no second hook. Alternatives weighed: raw bytes with a decode per `get` (rows not
sendable without copying the format and type of every column), and a per-type decoder trait over
bytes (two hooks, binary and text, for every type).

## Parameters are `ToPg` trait objects; `ToPg` is `Sendable`

`query(sql, params: ToPg*)` takes any mix of values: `query("…", 1, "x", Some(3))`. `ToPg` gives a
value (`toPg -> PgValue`) and its type's OID (`pgOid`). It extends `Sendable`, so a statement's
parameters can be handed to a pooled connection's thread as they are. `Typed(oid, value)` binds a
value with an OID of the program's choosing.

## `string` is sent with OID 0

A `string` parameter leaves its type to the server, which infers it from the statement, so a string
can be given for a parameter of any type the server reads from text (`"2020-01-02"` for a date
column). A vector of strings, or of nothing but `None`, does the same for an array. The cost is that
`select $1` with a string is `text` only because the server falls back to it.

## Binary where the client decodes it, text otherwise

Results come in binary for bool, the integers, floats, the text types, bytea, uuid, date, timestamp,
timestamptz, json/jsonb and arrays of those, chosen per column from the cached statement's
description; numeric and time come in text. The simple protocol is all text, and every type reads
from either. Parameters go in binary for the same types, text for the rest.

## Infinite dates and timestamps are the types' `Max` and `Min`

`infinity` and `-infinity` of `date`, `timestamp` and `timestamptz` read as `Date.Max`/`Date.Min`
(and the `DateTime` and `Instant` ones), and those values are sent as infinity. A program comparing
dates gets the ordering it expects. Alternative: a separate `PgInfinity` variant every reader would
have to match.

## Numeric `NaN`/`Infinity` and the time `24:00:00` arrive as `PgOther`

No `BigDecimal` holds NaN or an infinity, and no `Time` holds 24:00:00, so these values come as
`PgOther(oid, text)`: readable as a `PgValue` or its text, and a `BadColumn` error when read as
`BigDecimal` or `Time`. Alternative: map 24:00:00 to the next day's midnight, which would lose the
distinction PostgreSQL keeps.

## JSON is sent as `jsonb`; `Typed(114, …)` keeps `json`

A `Json` parameter is sent as `jsonb`, PostgreSQL's preferred form. A program that wants `json`
semantics (key order and duplicates kept) binds `Typed(114, PgJson(doc))`, which is sent as `json`
text. **Review with the user**: `json` as the default would surprise nobody reading a `json` column,
but most schemas use `jsonb`.

## One `PgError` data type, wrapping `IoError` as `Io`

Every failure is a `PgError`: `Server(Diagnostic)` with every field of an ErrorResponse, `Io(IoError)`,
`Tls(TlsError)`, `TlsRefused`, `Auth`, `Protocol`, `BadColumn`, `Config`, `RolledBack`, `Closed`,
`PoolTimedOut`, `PoolClosed`. One type lets `?` cross every layer, and lets `PgPool.use` flatten the
pool's `PoolError` into the same type its body answers. The first brief said connection errors would
be `IoError`; they are `Io(IoError)` inside `PgError`, with `cause` giving the `IoError`.
**Review with the user.**

## `BadColumn(column, reason)`

A column that cannot be read as the type asked for, is absent, or is NULL where the type has none, is
`BadColumn` naming the column (`#2` for an index out of range) and saying why. It is a program error
rather than the server's, so it is not a `Server` error, and it names the column so a mismatch
between a row type and a query is found from the message.

## TLS always verifies; `require` = `verify-full`; `verify-ca` and `allow` are refused

avin's TLS client always checks the certificate against the trusted authorities and the host name,
and has no encrypt-only mode. So `sslmode=require` verifies, as `verify-full` does, rather than
libpq's encrypt-without-verifying. `verify-ca` (certificate without host name) and `allow` (plain
first, TLS if refused) are refused as unknown modes rather than silently strengthened or weakened.
**Review with the user**: a server with a self-signed certificate needs `sslrootcert`, where libpq's
`require` would connect without it.

## `prefer` falls back to a fresh plain connection

Under `sslmode=prefer` (the default, as in libpq), a server that answers the TLS request with `N`
gets the startup on the same TCP connection; one whose certificate does not verify is abandoned and a
new plain connection made. libpq's `prefer` would have connected encrypted without verifying; this
client prefers an honest plain connection to an unverified encrypted one. **Review with the user**:
a failed verification falling back to plain text may hide a misconfigured or impersonated server.

## SCRAM-SHA-256 with SASLprep, and the server must prove itself

The password is prepared with `saslPrep` (RFC 4013) before it is salted; a password SASLprep refuses
is used as it is, as the server does when it stores one. A server that sends AuthenticationOk after
SCRAM began without a valid SASLFinal signature is refused, so a server that does not know the
password cannot pretend to. Channel binding (`SCRAM-SHA-256-PLUS`) is not offered.

## The statement cache

Statements run through `query`/`execute` are prepared once under a generated name and kept, keyed by
the SQL and the parameter OIDs, up to `statement_cache_size` (100), the least recently used closed
first. A cached statement the server refuses as stale (`0A000` "cached plan must not change result
type", or `26000`, the statement gone) is dropped and prepared again once, outside a transaction. Size 0 prepares every statement
unnamed.

## Transactions nest as savepoints; cancellation rolls back through `defer`

`transaction(f)` is `BEGIN` … `COMMIT`/`ROLLBACK`; inside another it is `SAVEPOINT`/`RELEASE` or
`ROLLBACK TO`. A body that answers `Ok` after a statement aborted the transaction gets `RolledBack`,
not a commit that the server would turn into a rollback. A `defer` rolls back when the thread is
cancelled, and a failed rollback marks the connection broken.

## A transaction's body may answer errors of the program's own

Settled on the user's delegation 2026-12-24, after `avin.sqlite`, whose reasons for the form hold here: an overload beside the
first, `transaction[T, E](f: (Connection) -> Result[T, E]) -> Result[T, PgError | E]`, the same on a
pool for `transaction(f)`, `use(f)` and `use(timeout, f)`, so a body with only the driver's errors
is written and inferred as before. A pool's failure is a `PgError` in the union, never an `E`.
There is no `savepoint` method: a transaction inside another is the savepoint.

A rollback that fails is the answer, its `PgError` in place of the body's error, in both overloads and
where a COMMIT was refused for a deadline passed: the caller would otherwise believe work undone that
may not be. One case is set apart: where the connection is broken or closed by the time the body
answers, no rollback is tried and the body's error stands, since the server drops an ended session's
transaction. Alternative: answer the rollback's failure there too, which would be `Closed` in place
of what ended the session, and `Closed` is `safeToRetry`.

## CancelRequest over plain TCP, with libpq's race

A cancelled statement sends a CancelRequest on a new plain TCP connection (as libpq's `PQcancel`
does, even for a TLS session), then drains the main connection to ReadyForQuery within 30 seconds,
or marks it broken. The protocol's race is kept: a cancel that arrives after the statement finished
can cancel the next statement on the connection, as with every PostgreSQL client. The drain closes
most of the window, since the next statement is not sent until ReadyForQuery.

## The pool: `Pool.lease`, rolled back on return

`PgPool` wraps `avin.threads.Pool[Connection, PgError]` through `lease`, so a body can mark its
connection broken. A connection handed back broken or closed is let go; one handed back inside a
transaction is rolled back (and let go if that fails); `validate` lends only a connection that is
open, idle, and has nothing unread from the server, which catches one the server ended while it sat
idle. Ordinary use, one connection per request with a transaction inside, needs one pooled resource
at a time.

## The bounded queue, lifetimes, jitter and counters belong to `avin.threads.Pool`

Settled on the user's delegation 2026-11-15 (branch `pool-production`, in pg and in avin). The
pool's FIFO waiting, `maxWaiting` with its `QueueFull`, `maxLifetime`, `jitter` and the running
totals of `counters()` were added to avin's `Pool` rather than built in `PgPool`: only the pool's
lock knows the queue's length (a count kept outside overshoots by every caller racing past it),
when a resource was made, and which calls waited. Every pooled resource wants them, and pgx keeps
the same split, its generic `puddle` pool counting and `pgxpool` choosing the policy. `PgPool` keeps
what is PostgreSQL's: the ping, the health-check thread and the defaults. This pg branch needs the
avin release that carries them. **Review with the user**: it makes pg's branch depend on an avin
branch landing and releasing first.

## pgx's policy and defaults

Settled on the user's delegation 2026-11-15. `maxLifetime` 1 hour, `idleTimeout` 30 minutes,
`healthCheck` every minute and a ping for a connection idle at least 1 second are pgx's defaults,
long proven under Go's lightweight threads; `maxSize` stays 10, and `maxWaiting`, `jitter` and
`acquireTimeout` default to none, as pgx's do. Before this the pool had no lifetime and no idle
limit. **Review with the user**: a lifetime and an idle limit are now on by default.

`jitter` lengthens each connection's limits by its own random part of it, as pgx's
`MaxConnLifetimeJitter` does, so a lifetime is a true minimum; one `jitter` serves both limits.

## The health check is a thread of the pool's own

Settled on the user's delegation 2026-11-15. Every `healthCheck` a lightweight thread calls the
pool's `evictIdle` (connections past `maxLifetime` or `idleTimeout`) and `warm` (up to `minIdle`),
and it warms once as soon as the pool opens, as pgx creates `MinConns` in the background. It waits
on a channel with a timeout, so `close` ends it at once: `close` closes the channel, joins the
thread, then closes the pool. A connection it cannot make is tried again at the next check; nobody
waits on its failure. `healthCheck = None` runs no thread, for a pool that wants none (avin's own
`Pool` has none, by its own decision). It does not ping idle connections, as pgx's does not:
lending does.

## Ping before lending a connection idle at least `pingAfter`

Settled on the user's delegation 2026-11-15. A connection lent after sitting idle is first checked
cheaply (open, not broken, not in a transaction, nothing unread), and where it was idle at least
`pingAfter` also pinged: an empty statement, a round trip answered by EmptyQueryResponse, waiting at
most `pingTimeout`; one that fails or is slower is broken, let go, and another found. "Idle" is
`Connection.idleFor`, the time since the server was last heard from, which the connection keeps
itself, so the pool needs no hook. pgx pings with `-- ping` when a connection has been idle over a
second; the empty statement is the cheapest round trip the protocol has. Alternatives weighed:
pinging every lend (a round trip per request); never pinging (a connection a firewall dropped
silently is lent and fails the request); `validate` given the idle time by `Pool` (a change to
`Pool`'s `validate` type for what the connection can say itself).

## `PoolBusy`, and `PgPoolStats`

Settled on the user's delegation 2026-11-15. `QueueFull` becomes `PoolBusy`, a case of its own so a
server can answer 503 rather than 500 or a timeout's 504. `stats()` now answers `PgPoolStats`, the
snapshot (`total`, `idle`, `inUse`, `waiting`) and the totals (`acquires`, `waited`, `waitTime`,
`timeouts`, `rejected`, `created`, `destroyed`) in one value with a server's names, read from the
pool's `stats()` and `counters()` a moment apart. It replaces the `PoolStats` that `stats()` answered
before, whose names were the generic pool's.

## Host lookup holds its worker

Found 2026-11-15, reported to avin, not worked around: `TcpStream.connect` resolves the host with
`sysl.net.resolve`, a `getaddrinfo` bound without `blocking`, so while the resolver waits the worker
is held and no other worker is started in its place, and a collection waits for it. Every other wait
the driver makes parks the lightweight thread on the runtime's poller or its locks. A numeric host
(`127.0.0.1`) or one in the hosts file answers at once, so this shows only with a slow resolver.

## Tracing: a tracer answers a span, and the span carries the context

pgx's tracers take a `context.Context` at the start of an operation and answer one, which is then
handed to the end. avin has no context value, so the same carrying is done with a value of the
tracer's own: `queryStart(QueryStart) -> QuerySpan`, and the span's `queryEnd(QueryEnd)`. A trace id,
a counter, a parent span: the tracer keeps it in the span it makes, typed as it likes, and no
downcast is needed. A tracer with nothing per operation answers one shared span, often itself (the
slow-query log does). The same shape serves prepare, connect, batch and pool acquire; the pool's span
also takes `released`, so one span covers a connection from the wait to its return. Alternatives
weighed: a generic tracer trait with the context as a type parameter (a configuration field cannot
hold a tracer of an unknown context type), and an opaque `Sendable` token handed from start to end
(the tracer would have to cast it back). **Review with the user**: a value the *caller* holds, such as
an HTTP request's id, has no way into `queryStart`, since avin has no ambient context and the query
methods take none; a middleware today makes a tracer per request, or puts the id where its tracer
can read it. A per-call context argument, or an ambient one in avin, would settle it.

## One field per hook on `PgConfig`; the pool's tracer is on the configuration too

`PgConfig` has `queryTracer`, `prepareTracer`, `connectTracer`, `batchTracer` and `poolTracer`, each an
`Option` of its trait. pgx has one `Tracer` field and finds the other hooks by asserting which
interfaces it implements, which avin does not offer; separate fields say plainly what is traced. A
pool made with a configuration traces with its `poolTracer`, as pgxpool reads its tracer from the
connection configuration, so one value configures everything. Every hook trait and span trait is
`Sendable`: a configuration is shared by a pool's threads, and the pool's span is used inside the
isolated body that holds the connection.

## A hook costs one option test when unset, and runs outside every lock

Each hook is called from one spot: `run`, `runStatement` and `simpleQuery` for statements, `parse`
for preparing, `Connection.connect` for connecting, `PgPool.leased` for the pool. With the hook
`None` the spot is a `match` that goes straight to the untraced code, so nothing is allocated and no
clock is read. A connection is used by one thread and holds no lock; the pool's lock is let go
before the body runs and taken only after it returns, so a hook may use the pool (its statistics,
another of its connections) without waiting on itself. A hook is told the backend's pid, never the
connection, so it cannot start a statement on the connection in the middle of one.

## Statement and pool ends are reported from a `defer`, so a cancelled thread's end arrives

The end of a statement, a prepare, a connect and a pool acquire is told from a `defer` where the
operation did not return, with `cancelled` true and no error, rows or tag. A pool use cancelled while
it waits is told `acquireEnd` as cancelled; one cancelled after it was lent is told `released` as
usual. The statements a transaction and a pool run for themselves (`BEGIN`, `COMMIT`, savepoints,
the `ROLLBACK` on return) are traced as statements, as pgx traces them.

## Hooks answer nothing; a trap in one stops the program

A hook's methods return `unit`, so there is no error for the client to handle and nothing a hook does
can fail the operation or leave the connection in a state of its own making. A trap inside a hook
stops the program, as a trap does everywhere in avin (threads.md: a failure is a value, a trap stops
the program); pgx's hooks cannot fail either, and a panic in one ends the program unless the caller
recovers it.
Catching a trap is not something avin offers, so this is the language's rule rather than this
client's choice.

## Parameter values are hidden unless `traceParameters` is set

`QueryStart.params` is empty by default and `paramCount` always set, so a tracer that logs what it is
told does not log a password or a token bound as a parameter. `traceParameters = true` hands the
values over, for a development log. The slow-query log never writes them either way.

## The slow-query log is a `QueryTracer` with a threshold and a line sink

`SlowQueryLog(threshold, sink = eprintln)` writes one line for each statement whose time is at or
past the threshold, failed and cancelled ones included: `slow query: <time> on backend <pid>, <rows
| failed SQLSTATE | cancelled>: <sql>`. A sink of strings fits any logger; to run it beside a
program's own tracer, the two are combined with `QueryTracers` (below).

## Several tracers as one: `QueryTracers(Vector[QueryTracer])`, one combinator per hook

A hook field holds one tracer, so, after pgx's `multitracer`, `QueryTracers`, `PrepareTracers`,
`ConnectTracers`, `BatchTracers` and `PoolTracers` each wrap a `Vector` of tracers of their kind and
are one themselves. A start asks every tracer, in the vector's order, for its span; the combined span
holds those spans and tells each the end (and, for batches, each statement; for the pool, the
release) in the same order. Each tracer thus carries its own context exactly as it would alone. An
empty vector watches nothing; the hook is still set, so it costs the option test plus an empty loop.
Alternatives weighed: one `Tracers` value implementing all five traits from five vectors (a single
name, but every program would build vectors for hooks it does not use, and a tracer of one kind
could not be passed); a variadic `QueryTracers.of(a, b)` (the vector literal is as short); hook
fields holding a `Vector` themselves (every unset hook would cost a length test instead of an option
test, and the common one-tracer case would need brackets). Ends are told in start order rather than
reverse (pgx's `multitracer` does the same); a program whose tracers nest, such as an outer timing
span around an inner one, would want reverse. **Review with the user**: the order of ends.

## Batches are traced around the whole send, the statements told once it has been read

`sendBatch` on a connection whose configuration has a `batchTracer` runs between `batchStart` and
`batchEnd`, in either mode, and a pool's `sendBatch` lends through the pool's traced lease, so the
pool tracer sees the lend and return around the batch's own span. A cached statement found stale
and the batch rerun is one traced batch. The batch is read eagerly, so the statements' outcomes are
told in order after the last answer has been read, each with its text, parameter count, rows, tag
and error (`Skipped` for those an atomic batch did not run), and before `batchEnd`. `batchEnd`
carries the batch's own error where it could not be run at all (closed, broken), else the first
statement's failure other than `Skipped`, which is what `BatchResults.failure` answers, as pgx's
batch end carries the first error read. The end is told from a `defer`, as `tracedQuery` does, so a
batch whose thread is cancelled ends with `cancelled` and no statements told. An empty batch is
traced too (size 0, nothing told): every call is observed, and it costs nothing on the wire. The
statements a batch prepares for itself are not told to the `prepareTracer`; they are part of the
batch's one span. Alternatives weighed: telling each statement as its answer is read (closer to
pgx's lazy reader, but the statements a refused send never ran would then be told out of order or
not at all, and the eager reader gains nothing from it); telling the statements that did complete
before a cancellation (they are not answers the caller will ever see). **Review with the user**:
whether the batch's own preparing should be told to the prepare tracer.

## Batches: an immutable `Batch`, read eagerly into `BatchResults`

`Batch` is plain data: `queue` answers a new batch with one more statement, so a batch is sendable
and can be built on one thread and run on a pooled connection's. `sendBatch` reads every answer
before it returns, into `BatchResults` (plain data, one `Result[QueryResult, PgError]` per
statement), and `BatchResults.reader()` reads them in order as each statement's kind asks
(`execute`, `query`, `queryOne`, `queryAs`, `queryValue`), much as pgx's `BatchResults` does. Reading
eagerly means the connection is never left in the middle of a batch while the program reads, and a
pooled body can give the results back. Alternatives weighed: a mutable builder (`b.queue(…)` with no
reassignment, as in pgx), which would not be sendable; and pgx's lazy reader over the connection,
which keeps every answer's rows out of memory at once but ties the connection to the reader until it
is closed. **Review with the user**: whether a lazy, streaming reader is wanted for batches whose
answers are too big to hold.

## A batch is one implicit transaction by default; `Independent` syncs each statement

`Atomic` (the default) sends every statement's Bind and Execute with a single Sync at the end, as
pgx does: the batch is one implicit transaction, a failure fails that statement and the server skips
the rest (`Skipped`), and what ran before it is rolled back. `Independent` ends each statement with a
Sync of its own, so each outside a transaction is committed or fails alone. Inside
`transaction(f)` both join the open transaction, and a failure leaves it failed (`25P02` for the
statements after it in an independent batch). Alternatives weighed: offering only the atomic form
(pgx), or making independence the default (fewer surprises for a list of unrelated writes, but
weaker than what pgx users expect).

## Statements are prepared first, together; a refused one is sent unprepared

A batch prepares the statements the cache does not hold in one round trip before it runs (each Parse
and Describe with its own Sync, so a refusal is refused alone), because a parameter's binary
encoding depends on the type the server infers. A statement the server refuses to prepare, most
often one on a table an earlier statement of the batch creates, is not failed then: it is sent in
its place unprepared (Parse, Bind with text parameters, Describe of the portal, Execute) and its
rows are read as text, so a real error fails it where it stands and the rest of the batch follows
the protocol's rules. Inside a transaction the preparing is wrapped in `SAVEPOINT pg_batch` and
rolled back to, so a refused Parse does not fail the transaction (prepared statements outlive the
rollback). Parameters that do not fit a prepared statement (a `Config` error found before anything is
sent) fail an atomic batch before any of it runs, every other statement answering `Skipped`; an
independent batch fails only that statement. A batch of more distinct statements than the cache
holds keeps them all while it runs and trims the cache after; with no cache they are closed with the
next statement prepared. A cached statement made stale by DDL fails its statement; an atomic batch
outside a transaction, which kept nothing, is then run once more with the statement prepared afresh,
as a single statement is. Alternatives weighed: pgx's rule, where a statement that cannot be
prepared fails the whole batch (so a batch cannot create a table and use it); and preparing inline
in the same pipeline, which needs the parameter types before they are known. **Review with the
user**: the unprepared fallback is invisible except in its text encoding of parameters.

## A large batch is written by a thread of its own over a split connection

Settled on the user's delegation 2026-11-16. The server stops reading while it cannot write, so a
client that writes a whole large batch before reading deadlocks once both directions' socket buffers
fill. Every connection is split (`ByteStream.split()`) into a reading and a writing half as it is
made. A batch of at most 32 KiB is written whole and then read, on the calling thread, as before: that
is well under what the sockets hold, and it spares a small batch a thread. A larger one is handed, as
one immutable `ArraySeq[byte]`, to a lightweight thread that owns the writing half for as long as it
writes, while the calling thread reads the answers; the whole batch is in flight at once, with no
round trip but the batch's own. The writer waits for room with a `select` on `writable()` beside a
stop channel and writes in parts of at least 64 KiB, each a whole number of statements: an atomic
batch whose answer fails stops it after the part under way and has it write the Sync, so the
statements not yet written are never sent. The writing half is the connection's again once the thread
ends, and the batch waits for it before it returns, so nothing else ever writes while it does. A statement of an atomic batch is never followed by a Flush now: the one Sync comes
last. Alternatives weighed: keeping the 32 KiB windows (one round trip per thousand small
statements, which a split makes needless); a non-blocking write that reads whenever the socket is
full, on one thread, as pgx does (possible with `writeSome` and `writable()`, but it interleaves two
state machines in the reader where the split keeps each simple); spawning a writer for every batch
however small (a thread for a batch that fits the buffers anyway). **Review with the user**: the 32
KiB below which a batch is written inline, chosen as the old window was.

## A cancelled batch: stop the writer, drain every ReadyForQuery owed; a cut write breaks the connection

A batch keeps count of the ReadyForQuery messages owed, counting every Sync its writing thread may
write. A cancelled batch sends the CancelRequest, stops the writing thread, which finishes the part
under way and, for an atomic batch, writes the Sync, and reads the answers while it does, since the
server may be waiting for them to be read before it reads more; once the thread has ended, the Syncs
it did not write are owed no longer, and the rest is read until nothing is owed, each wait within
the drain limit. An atomic batch then has kept nothing. An independent batch keeps what its
statements before the cancelled one committed, and the ones written after it still run; those not
yet written are not sent. A thread cancelled while a write of its own is under way (a batch written
inline, or a single statement) may have sent half a message, so the connection is broken at once
rather than drained to the limit; the writing thread is never cancelled, so it never cuts a message.
A connection that broke while its writing thread still runs waits for it, at most the drain limit, as
it is closed.

## The superlinear time of large batches is the collector's

Settled on the user's delegation 2026-11-16. Batches of 10 000 and 50 000 statements took 9 and 12 µs
a statement against 3 µs at 1 000. A sampling profile of a 50 000 batch put about 70% of the reading
thread in the collector, most of it the sweep, and keeping 64 MiB of byte arrays live, which raises
the collector's budget past its 8 MiB floor, brought the 10 000 batch to 3 µs. The client's part was
its garbage: each statement's messages were built in an `Out` of their own, copied into a
`Vector[byte]` and copied again into the window, and each statement's cache key was made afresh. A
batch is now written into one `Out`, its statements' ends noted, and a statement with the text and
parameter types of the one before it takes that one's plan without a key being made. The message
reader also copies a message that arrives in many chunks once, into a buffer sized for the whole
message, rather than joining it again for every chunk. What remains is the collector's: a
non-generational mark and sweep traces every result already read at every collection, and the cost
an object adds grows as the live heap outgrows the caches; a pure avin program that keeps small
objects while it makes garbage shows the same curve, per element 270 ns at 10 000 and 1.4 µs at
400 000, levelling off after. Reported to avin rather than worked around.

## `connectTimeout` is one deadline per server, over the whole connection

Settled on the user's delegation 2026-11-16 (branch `resilience`). The timeout used to be set on the
socket once it was connected, so the TCP connect itself had no limit (75 s or more against an address
that drops packets), and each later wait had the whole timeout again, so a server answering a little
at a time could take any time. Now each server's attempt (name lookup, TCP, TLS, authentication, and
checking the kind of server) runs inside `withTimeout`, which cancels it wherever it is and closes
what it opened; the answer is `Io` with kind `TimedOut`. The socket timeout is still set too. A
duration of zero or less is none, as libpq reads `connect_timeout=0`. In a host list each server
gets the whole timeout afresh, as in libpq. Alternatives weighed: a deadline threaded through every
read (much more code in `connection.avin`), and a connect primitive with a timeout in `avin.net`
(covers TCP only). **Review with the user**: the default stays `None`, as in libpq and pgx, so a
connection waits as long as the network does; a server might prefer a default such as 10 s.

## A dead connection is found before the statement is sent: `NotSent` and `safeToRetry`

Settled on the user's delegation 2026-11-16 (branch `resilience`). When the server ends a session
(a restart sends FATAL `57P01`, then closes) the client finds out only when it next reads. So between
requests a connection first reads what the server has sent unasked, from its own buffer and from the
socket, never waiting: a notice or a parameter is dealt with as usual, while an error or the end of
the connection breaks it, and the statement is not sent. Outside a transaction that failure is
`NotSent(failure)`; inside one it is the failure itself, since the transaction is lost and the
statement alone is not the thing to run again. `PgError.safeToRetry` is true for `NotSent` and for
`Closed` only: pgx's `SafeToRetry` means the same, that nothing reached the server. A pool answers a
connection it could not make as `NotSent` where the server could not be reached (`Io`) or answered
that it is starting, stopping (class `57P`) or cannot take the connection (class `08`); a wrong
password and other refusals answer as they are. Nothing in the driver runs a statement again by
itself. The same check made `isHealthy` read the reader's buffer too: an end of session that arrived
in the same read as the last answer was buffered, and a pool would have lent that connection.
**Review with the user**: retry semantics. `PoolTimedOut` and `PoolBusy` are not counted as safe
although nothing ran, since running again into an overloaded pool is the wrong reflex; and the pool
does not retry even a `NotSent` statement on another connection, though it safely could, so a
caller sees every failure (pgx's pool does not retry either; `database/sql` does, once, on
`ErrBadConn`).

## A session that ends during a request answers what the server said

Settled on the user's delegation 2026-12-24. A FATAL or PANIC error is the request's answer as soon as it is read, `Server`
with its code, and the connection is broken; the client does not wait for the server to hang up, nor
answer the `Io` of the hang-up. Where the server sent an error of any severity for the request and
then hung up, that first error is the answer, as it is where the session goes on. `Io` is left for a
connection that ends with nothing said, and for a last message lost with the connection, as a reset
in the middle of a large write can lose it: a write that fails first reads what has arrived. In a
batch the error is the whole batch's `Err`, whatever results came before it. A COPY whose own source
failed keeps the source's error.

`safeToRetry` is false for all of these: the server had the statement, and one that ended with FATAL
may have been committed first (a commit waiting for a synchronous standby is, when an administrator
ends its session). Alternatives weighed: `Io` with the server's error as its cause (hides the code
from `e.code`); an error of its own for an ended session (`isBroken` already says so, and code that
matches `Server` would miss it); true for a FATAL answering BEGIN, which changed nothing (one more
rule for a case the caller meets as a whole transaction).

## Several servers: `hosts`, libpq's lists, and `targetSessionAttrs`

Settled on the user's delegation 2026-11-16 (branch `resilience`). `PgConfig.hosts: Vector[Host]`,
`Host(name, port = 5432)`, empty by default so `host` and `port` keep their meaning; `servers` is the
list either way, and parsing a list also sets `host` and `port` to its first. A URL lists
`host:port` entries (libpq's form); `PgConfig.parse` also reads libpq's keyword form, where `port`
lists one per host or gives one for all, since the brief named `host=a,b port=x,y`. Servers are
tried in order, each within `connectTimeout`; where none will do, the answer is the last server's
failure, as `TcpStream.connect` answers for a name with several addresses. The kind of server is
read from the `in_hot_standby` and `default_transaction_read_only` the server reports at startup
(version 14 and later), or asked with one query otherwise; `read-only` is a standby or read-only by
default, as libpq has it. `prefer-standby` keeps the first server that connects while it looks for a
standby, rather than libpq's second pass, which connects again. A server of the wrong kind is
`NoTarget(reason)`, a new variant, since `Config` and `Server` say something else. The tests stand a
server with `default_transaction_read_only` on in for a read-only server, and a scripted server
reporting `in_hot_standby` in for a standby, since a real standby needs replication set up.
**Review with the user**: the default is `any`, as libpq's; and the error is the last server's, where
libpq joins every server's into one message.

## `pgbouncer`: unnamed statements in one round trip, results as text

Settled on the user's delegation 2026-11-16 (branch `resilience`). PgBouncer in transaction mode may
give each transaction a different server connection, so a statement prepared under a name, or even
an unnamed one parsed in one round trip and bound in the next, may be gone. With `pgbouncer` (URL
`pgbouncer=true`, the name Prisma uses for the same switch) a statement is Parse (unnamed), Bind,
Describe, Execute and Sync in one write, parameters and rows as text, as pgx's `exec` mode does;
nothing is cached; a batch sends each statement that way; `prepare` is refused with `Config`. The
statement cache and `statementCacheSize = 0` stay as they were, since `0` still prepares in a round
trip of its own. Tested against the server itself, no `pgbouncer` binary being installed:
`pg_prepared_statements` stays empty, and a scripted server proves the one round trip. Alternatives
weighed: pgx's several query modes as one enum (more surface than the one case needs), and naming
the flag for what it does (`namedStatements = false`). **Review with the user**: the name, the
default (off), and refusing `prepare` rather than running a prepared statement unnamed each time.

## Found: a host lookup cannot be cut short

Found 2026-11-16, not worked around, and not reproduced (no slow resolver was at hand). Name
resolution is a blocking call in avin 0.0.30, and `withTimeout` answers only once everything it
cancelled has ended, so by its contract a lookup in progress holds the timeout until the resolver
answers. `connectTimeout` would then bound a slow resolver only after it answers. A numeric host or
one in the hosts file answers at once. A cancellable or time-limited lookup in `avin.net` would
close it.
## LISTEN/NOTIFY: a `Listener` with a connection and a thread of its own

Settled on the user's delegation 2026-11-16. A `Listener` owns a dedicated connection on a
lightweight thread of its own, which waits in one `select` on the connection (`Connection` is a
`Readiness`), on a command channel (`listen`, `unlisten`, `unlistenAll`, `channels`, `close`, each
answered on a reply channel, so any thread may call them), and, while an event is held back, on room
in the events channel. It delivers `ListenEvent`s: `Notified(Notification(channel, payload, pid))`,
`Dropped(count)`, `Disconnected(error)` and `Reconnected(attempts)`, in the order they happened.
`Listener.open` connects and LISTENs before answering, so a bad password or an unreachable server is
the caller's error. Channel names are quoted identifiers, `"` doubled, so they are used exactly as
written; an empty name or one holding a NUL is refused on this side with `Config` (the first is a
server syntax error, the second cannot be sent), which also means a channel remembered while
disconnected can never be refused on reconnecting. A name over the server's 63 bytes is truncated by
the server, as every identifier is. Alternatives weighed: pgx's shape alone,
`Conn.WaitForNotification(ctx)` on a connection the program drives (kept as
`Connection.waitForNotification`, but a program then writes the reconnect and the runtime LISTEN
itself), and a listener that shares a pooled connection (a pooled connection is reset and lent to
others, so its LISTENs would not survive).

## Notifications on an ordinary connection go to a hook; a wait answers those that arrive idle

Settled on the user's delegation 2026-11-16. `PgConfig.notifications: Option[@sendable
(Notification) -> unit]` is pgx's `OnNotification`: each notification a connection reads while it
runs a statement is handed to it, on that thread, and dropped without one, as before. It never
disturbs the statement. `Connection.waitForNotification(timeout)` reads while the connection is idle
and answers the first notification, `None` at the timeout, and the server's error where it ends the
connection (`57P01` when an administrator terminates it), which breaks the connection; a
notification it reads is answered and not also given to the hook. **Review with the user**: pgx's
`Conn` also keeps the notifications read during statements in an unbounded slice that
`WaitForNotification` drains first; here they go to the hook or are dropped, so memory stays bounded
on a connection that LISTENs and never waits, at the price that a program mixing statements and
waits on one connection must set the hook (or use a `Listener`, which does).

## A listener's back-pressure: a bounded queue that drops and counts

Settled on the user's delegation 2026-11-16. The events wait in a channel of `capacity` (default
1024). While it is full, further notifications are dropped and counted, in `listener.dropped` and in
a `Dropped(count)` event that takes their place in the order and is delivered as soon as there is
room, without waiting for another notification to carry it. Control events (`Disconnected`,
`Reconnected`) are never dropped: they wait in a small list in front of the queue, and a second gap
while the consumer has not yet been told of the first merges into it, so that list stays at a few
entries however often the connection drops. The notifications a LISTEN's own round trip reads are
kept up to `capacity` and go through the same path. **Review with the user**: the alternatives were
blocking the listener while the queue is full (the server then queues the notifications, up to its
8 GB `max_notify_queue_pages`, past which every NOTIFY in the database fails, so one slow consumer
would break every sender), and dropping the oldest instead of the newest (keeps the freshest, but
reorders what the consumer sees around the gap).

## A listener reconnects with a doubling backoff and reports the gap

Settled on the user's delegation 2026-11-16. Where the connection fails, the listener closes it,
delivers `Disconnected(error)`, tries again at once, then after `minBackoff` (100 ms) doubling to
`maxBackoff` (30 s), serving commands meanwhile: a `listen` or `unlisten` while disconnected is
remembered and answered `Ok`, and made on reconnecting. Once connected it LISTENs to every channel
again and delivers `Reconnected(attempts)`. The server keeps no notifications for a listener that is
not connected, so the two events bound what was lost. A LISTEN that breaks the connection counts as
done, the reconnection making it. No jitter: one listener per process is the usual shape. It retries
for ever, until closed.

## Delivery to an actor: asks with a window of unanswered events

Settled on the user's delegation 2026-11-16. Actor mailboxes are unbounded, so `Listener.toActor`
follows the actors chapter's rule for a producer that must not outrun its consumer: each event goes
as the message `make(event, ack)`, an ask, and the actor tells `ack` once it has handled it. At most
`window` (16) asks are unanswered; past that the forwarding thread waits, the listener's queue fills
and drops as `open`'s does. An ask unanswered for an hour counts as answered. The listener stops when
the actor ends (watched through `ended()`), and the forwarder stops waiting on an ended actor's asks.
**Review with the user**: the ack is a burden on the actor's code; the alternative, plain `tell`
with no bound, breaks the back-pressure requirement for any actor slower than its notifications.

## Notifications between requests, and the listener's connect, with the resilience work

Settled on the user's delegation 2026-11-16 (merging `listen-notify` onto `resilience`). The check
made before a statement is sent (a server-ended session is found, never waited for) reads what the
server sent unasked, and a notification is among the messages it may find: it goes to the
`notifications` hook, or is dropped without one, exactly as during a statement, and is never taken
for an unexpected message that breaks the connection. `waitForNotification` does not make that
check, since it would hand to the hook the very notifications the wait is there to answer; it reads
for itself and an error the server sent ends the connection as before. A `Listener` connects, and
reconnects, through `connect`, so each of its attempts has `connectTimeout` and walks `hosts` by
`targetSessionAttrs`, and a pgbouncer-mode configuration is used as it is. The listener's own hook
(not the configuration's) catches what the check reads while a LISTEN or UNLISTEN is sent, and
delivers it after the statement. `isHealthy`, which a pool asks before lending, reads what is
unasked the same way, so a notification that reached an idle pooled connection no longer makes it
unfit and be discarded; where it finds the server's error it breaks the connection and keeps the
failure, which the next request answers as `NotSent`, as if that request had found it.

## COPY: four calls, typed rows in binary and raw bytes as they are

Settled on the user's delegation 2026-11-16. `copyFrom(table, columns, rows)` and `copyTo(query,
each)` (with `copyToAs[T]`) carry typed rows; `copyIn(sql, source)` and `copyOut(sql, sink)` carry a
COPY statement's own bytes, so text, CSV and binary all go through them. pgx's `CopyFrom` and
`CopyTo` are the model: its `CopyFrom` takes a table and columns and writes binary, its `CopyTo` takes
the whole statement and a writer; `copyTo` with typed rows has no pgx counterpart and takes a query,
since a COPY's output carries no column types and the client must describe the query first.
`copyFrom`'s rows are an `Iterable[Vector[ToPg]]`, which a vector, an iterator and a `Channel` all
are, so one signature serves eager rows, lazy ones and a producer thread. The table is asked for its
column types with a Parse and Describe of `SELECT <columns> FROM <table>` on the unnamed statement,
one round trip that leaves nothing prepared, which also suits `pgbouncer`; pgx does the same. Each
value is encoded for its column's type, not its own, and one of another type is converted through
its text as the server converts a parameter. **Review with the user**: the table and column names are
quoted, each part of a dotted table name separately (a part already quoted is kept), so names are
matched exactly, as pgx's `Identifier` does; a table whose name contains a dot must be written quoted.

## COPY: binary where every column's type is known, text otherwise

Settled on the user's delegation 2026-11-16. COPY's binary format has no per-column fallback, so
`copyFrom` and `copyTo` use it only where the client writes and reads every column's type in binary,
and COPY's text format otherwise (an `inet`, an enum, an `interval` column), values written with the
same text a parameter's would be and read with the same decoding a text result's is. For that,
`numeric` (base-10000 digits, weight, sign and display scale; NaN and the infinities read as
`PgOther`, as in text), `time` (microseconds; `24:00:00` read as `PgOther`), `oid` and `"char"` gained
binary encodings, and `numeric` and `time` binary decodings. Queries still ask for `numeric` and
`time` in text, so their behaviour is unchanged.

## COPY data goes in 64 KiB CopyData chunks; the source is read only as it is sent

Settled on the user's delegation 2026-11-16. Rows are gathered into one CopyData message until it
holds 64 KiB, then sent, so memory holds one chunk and one row whatever the row count (a million rows
of three columns grew the process by 8 MB, taking 1.1 to 1.6 s against 6.1 s for the same rows as
INSERTs in batches of 10,000, three rounds under `marshal run --exclusive`). The source, rows or a `Reader`, is read only after the chunk
before has been written, and out of COPY the next message is read only once the writer's write or
the row function has answered, so back-pressure is the socket's in both directions. Between chunks the client
reads, without waiting, anything the server has sent: in copy-in mode that can only be the error that
ended it (the server then drops the rest and sends ReadyForQuery), so a constraint broken early stops
the sending early rather than after the whole source.

## COPY's failures leave the connection usable

Settled on the user's delegation 2026-11-16. A client-side failure going in (a row of the wrong width,
a value no conversion fits, a `Reader` error) sends CopyFail, whose message is the error's, and
answers the client's error (`Config`, `Io`), not the server's acknowledgement of the CopyFail. A
cancelled thread going in also sends CopyFail rather than a CancelRequest, because the server waiting
for COPY data does not act on a cancel until data arrives; where COPY had not begun yet the answering
CopyInResponse is answered with CopyFail. A sink or row function failing coming out sends a
CancelRequest and drains what the server still sends, as a cancelled statement does, rather than
closing the connection as pgx does. A statement given to `copyIn` or `copyOut` that is not that kind
of COPY is run (a COPY FROM given to `copyOut` is answered with CopyFail so it cannot hang) and
answers `Config`. `copyOut`'s writer failing answers `Io` with the write's error (see the next
entry).

## `copyOut` writes to an `io.ByteWriter`; the chunk function is gone

Settled on the user's delegation 2026-11-17. `copyOut(sql, sink: ByteWriter)` takes avin's byte sink,
so a file, a TCP, Unix or TLS connection, one half of a split connection and a streamed HTTP
response's `BodyWriter` are all sinks as they are, as `copyIn` already took any `io.Reader`; pgx's
`CopyTo` takes an `io.Writer` the same way. The earlier form, a function given each chunk, is
dropped rather than kept beside it: pg is pre-1.0, one form is easier to learn, and a function's
work is a `ByteWriter` of one method (`class LineCount: ByteWriter` in the README), so nothing that
could be written before is lost. `copyTo` and `copyToAs` keep their row functions, which take rows,
not bytes. **Review with the user**: dropping the chunk function costs a caller who only wanted to
look at the bytes a small class instead of a lambda; an overload taking the function could come
back if that proves common.

The server sends a CopyData message per row, so writing each as it came would make a write, and a
chunk of a chunked HTTP body, per row. `copyOut` instead gathers the messages that have already
arrived into one write of up to 64 KiB (a write is made once the gathered bytes reach 64 KiB, and as
soon as nothing more is waiting on the connection, so a lone row is not held back); a message of
64 KiB or more with nothing gathered is written as it is, uncopied. Nothing is read from the server
while a write is under way, so a slow writer slows the server through the socket's back-pressure and
memory holds at most one gathered write and one message (a 2 ms-per-write sink took 41 MB through in
writes of at most 64 KiB and a row). Alternatives weighed: a write per message (simplest, but a
write per row to a socket); a fixed 64 KiB buffer flushed only when full or at the end (holds a slow
trickle of rows back from the reader, which a live export should not do). A failed write stops
everything as a failing function did: nothing more is written, a CancelRequest stops the server and
what it still sends is drained, and the answer is `Io` with the write's error. The last gathered
write is made when the server's CopyDone arrives; one failing there answers `Io` too, but sends no
CancelRequest, since the server has finished and a late cancel could reach the next statement.

## Deadlines come from the thread's request context and are kept by cancellation

Settled on the user's delegation 2026-11-17. The driver takes no deadline or context parameter: every
request keeps the deadline in the calling thread's request context (`avin.threads.Context`), set by
`withDeadline` or `withTimeout` around the work. A deadline that passes while a request waits, for
the server, for a pooled connection, or for a connection being made, cancels the thread where it
waits (avin's rule), and the driver's existing cancellation path does the rest: a CancelRequest from
a `defer`, the answer drained to every ReadyForQuery owed, a transaction rolled back, a COPY stopped
with CopyFail or a CancelRequest, the connection handed back to its pool. The caller's answer is
`withDeadline`'s `Err(DeadlineExceeded)`, not a `PgError`, because the body that would have
returned the `PgError` was stopped. This is pgx's behaviour (a query under a context deadline is
cancelled on the server and the caller gets the context's error) with avin's ambient context in
place of pgx's `ctx` argument, so no signature changed. Alternatives weighed: a `deadline` argument
on every call (pgx's shape; the tax the avin decision rejected); turning a cancellation into a
`PgError` (the body is gone, so there is no one to return it to). **Review with the user**: in an
`Independent` batch the CancelRequest stops the statement the server is running; statements queued
after it, each its own transaction with its own Sync, were already sent and still run, as they do
under pgx. Cancelling each of them too would take a CancelRequest per ReadyForQuery, which races the
server moving on to the next statement.

## A request started after its deadline is not sent: `DeadlinePassed`

Settled on the user's delegation 2026-11-17. Before a request is sent (every statement, prepare,
batch, COPY, a transaction's BEGIN and COMMIT), before a pool is asked for a connection, and before a
connection is made, a deadline already passed fails the call at once with the new variant
`DeadlinePassed(deadline: Instant)`, whose `safeToRetry` is true (nothing reached the server) and whose
`code` is `None`. It is reached where a request starts after the cancellation, in a `defer` above
all, and in the moment between the deadline and the cancellation landing. A COMMIT refused this way
rolls the transaction (or savepoint) back, so the connection is not left inside a transaction the
caller has given up. The driver's own tidying (rollback, `reset`, the pool's `ping`) runs regardless
of the deadline, so a cancelled request's cleanup in a `defer` is never refused. A refused pool call
tells no pool tracer, since nothing was asked of the pool. Alternatives weighed: `NotSent(...)` around
an inner reason (`NotSent` means the connection had ended, which it had not); `Io(TimedOut)` (it
reads as a network failure); no check, leaving it to the cancellation (a `defer` would then send
statements whose deadline is long past).

## `statement_timeout` is not sent from the deadline

Settled on the user's delegation 2026-11-17. The CancelRequest is the deadline's enforcement on the
server; no `SET statement_timeout` is sent from `remaining()`. Measured on the test server over
loopback, 5000 statements a round, three rounds: `select 1` through the statement cache took 465-643
ms, and the same preceded by its own `SET statement_timeout` 864-965 ms, a second round trip per
statement (+80-90%); sent in the same simple-protocol message, `SET ...; select 1` took 451-473 ms
against 419-482 ms for `select 1` alone, but the setting outlives the statement in the session, so
it must be set again or reset for every statement (a statement that reads no deadline would inherit
the last one), and under `pgbouncer` session state goes to whichever server connection the pooler
hands the next transaction. The setting would add something only where the CancelRequest cannot
reach the server, and there the connection is broken by the drain limit anyway. Alternatives
weighed: an opt-in setting that pipelines `SET` with each statement (deferred until a program needs
it); `SET LOCAL` inside transactions only (covers a fraction of statements).

## The request id is pg's own key, and every trace event carries it

Settled on the user's delegation 2026-11-17. `pg.requestId` is a module-level `Key[string]`; the
value set under it around an operation (`withValue(pg.requestId, id, …)`) is read once as the
operation starts and carried on every start and end event (`QueryStart`, `QueryEnd`, `PrepareStart`,
`PrepareEnd`, `ConnectStart`, `ConnectEnd`, `BatchStart`, `BatchEnd`, `AcquireEnd`, `Released`) as
`requestId: Option[string] = None`, a trailing field with a default so existing constructions still
compile. The slow-query log writes `slow query for request <id>: …` where one is set. The pool's
`acquireStart()` takes no event, so it is not told; its `AcquireEnd` is. Keys are told apart by
identity, so a server framework's own request-id key is not pg's: the program sets pg's alongside its
own. Alternatives weighed: tracers reading `Context.current()` themselves (they run on the operation's
thread and can, but a span reported from a `defer` or by a shared tracer would each have to know
to); a key the program hands to `PgConfig` (lets a framework's key be used directly; one more
setting, and a key of another type would need converting). **Review with the user**: whether a
`PgConfig.requestKey` should let a framework's own `Key[string]` be read instead.
