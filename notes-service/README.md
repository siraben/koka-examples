# notes-service

A small notes API in Koka: HTTP/1.1 over TCP, JSON in and out, SQLite for
storage, structured logs, and cancellation-aware cleanup throughout.

The service demonstrates how to combine the libraries in
[`koka-packages`](https://github.com/siraben/koka-packages).

## Setup

Check out [`koka-packages`](https://github.com/siraben/koka-packages) and the
[Koka compiler fork](https://github.com/siraben/koka) alongside `koka-examples`.
The fork supplies the project commands and `[native]` dependency support.
From `notes-service/`:

```sh
nix develop ../../koka#user
koka fetch --locked            # verify dependencies against koka.lock
koka test --locked             # unit tests
koka build --locked --release  # optimized build
koka run --locked              # start the server
```

Integration and stress tests start a real server process:

```sh
./run-integration-tests.sh
./run-integration-tests.sh --asan     # under AddressSanitizer/UBSan/LeakSanitizer
```

The suite contains 46 assertions covering readiness, the item lifecycle,
malformed and oversized input, routing, 40 concurrent creates, connection
churn, 100 short requests, keep-alive, slow and disconnected clients, logging,
graceful shutdown, and persistence across a restart. Sanitizer runs require
GCC or Clang selected by name. The Nix user shell supplies a compiler wrapper
that selects the toolchain; outside the shell, set `KOKA` to a wrapper that
passes `--cc=gcc` or `--cc=clang` if needed.

Several assertions verify their prerequisites and result counts. `curl` uses
`000` for connection refusal, DNS failure, and its own timeout, so the suite
rejects that code. Raw-socket probes require `nc`. The concurrent count and
connection-reuse checks confirm that the requested operations occurred.

`wait` with no arguments includes the server process started with `&`. The
concurrency section instead uses `wait "${client_pids[@]}"` so subsequent checks
run while the server is active.

## Configuration

All configuration is optional and read from the environment:

| Variable | Default | Meaning |
| --- | --- | --- |
| `NOTES_HOST` | `127.0.0.1` | Bind address |
| `NOTES_PORT` | `8080` | Port; `0` asks the OS for a free one |
| `NOTES_DB` | `notes.db` | SQLite database file |
| `NOTES_LOG` | `info` | `debug`, `info`, `warn`, or `error` |
| `NOTES_RUN_MS` | `0` | Stop after this many ms; `0` runs forever |

An invalid decimal value for `NOTES_PORT` stops startup instead of falling back
to the default. An unsupported `NOTES_LOG` value behaves the same way.

`NOTES_RUN_MS` lets integration tests observe graceful self-shutdown without
killing the server process.

The database file is created on first run and migrated in place. Each migration
in `src/notes/store.kk` runs in its own transaction. Reapplying the migrations
is a no-op.

## Requests

```sh
curl localhost:8080/health
curl -X POST -H 'content-type: application/json' \
     -d '{"title":"buy milk","body":"semi-skimmed"}' localhost:8080/items
curl localhost:8080/items
curl localhost:8080/items/1
curl -X DELETE localhost:8080/items/1
```

| Method | Path | Success | Notes |
| --- | --- | --- | --- |
| `GET` | `/health` | 200 | Touches the database |
| `GET` | `/items` | 200 | Newest first, at most 100 |
| `GET` | `/items/:id` | 200 | 404 when absent |
| `POST` | `/items` | 201 | Returns the stored note |
| `DELETE` | `/items/:id` | 204 | 404 when absent |

The API returns 400 for malformed JSON, 415 for the wrong content type, 422 for
a well-formed document that fails validation, 413 for an oversized body,
404/405 from the router, and 500 with a generic body for internal errors. The
log contains the internal detail; the client response does not.

## Architecture

```text
  main.kk            configuration, wiring, shutdown
    notes/api.kk     routes, hand-written JSON codecs, validation
    notes/store.kk   prepared statements, transactions, migrations
      http/          message parsing, router, connection loop
      runtime/       libuv event loop, tasks, TCP, channels
      sqlite/        the SQLite binding
      logging/       structured logging as an effect
```

Each connection runs as one task inside one task group, so it cannot outlive the
server. The event loop is single-threaded. One task uses the database connection
at a time, so the service needs no pool or lock.

## How Koka is used

**Handlers read as the sequence of checks they are.** Every step in a request
either yields a value or short-circuits with the response to send, which is
`either<response,a>` — spelled `step<a>` here. `with x <- s.or-respond`
desugars to `or-respond(s, fn(x) ...)`, so the rest of the handler becomes the
continuation and the failure path is stated once:

```koka
pub fun create-item( r : request ) : <notes,async,logger|io> response
  with j             <- r.json-body.or-respond
  with (title, body) <- new-note(j).or-respond
  with n             <- attempt({ create-in-store(title, body) }).or-respond
  created-json(note-json(n))
```

Four checks occupy four lines in execution order. Written with `match`, the
same handler nests four levels deep. The second line binds a pattern directly.

Each step names its own failure, so the status codes are decided where the
knowledge is: `json-body` distinguishes a missing content type (415) from a
body that will not parse (400), `new-note` returns 422 because a well-formed
document this API declines is not a malformed one, and `attempt` turns anything
the store raises into a logged 500 — after re-raising cancellation, which is
the server stopping rather than a request failing.

**The store is an effect, and the tests give it a different meaning.** The
routes never mention SQLite:

```koka
pub fun list-items() : <notes,async,logger|io> response
  with ns <- attempt({ list-from-store(page-size) }).or-respond
  ok-json(notes-json(ns))
```

`routes(d)` installs `with-sqlite(d)`, so the service talks to the database.
`unit-test.kk` installs `with-memory(seed)` instead, and the same handlers run
over a list — no file, database, or clock. A `:database` parameter supports
another database connection. The `notes` effect also supports a non-database
handler, so tests can exercise the HTTP surface without SQLite.

The in-memory handler numbers IDs from one and derives `created` from a fixed
instant. Tests can therefore assert exact IDs and timestamps without relying on
the SQLite clock. Ten tests cover status codes, validation, and codecs this way
without opening a file or database.

**Logging.** `logger` is an effect. A handler says *what* happened; the
handler installed at the edge decides where it goes and what context it
carries. The server installs it per connection with the request id already in
context, so anything a handler logs carries that id without threading it
through. It is installed per connection rather than around the whole server
because `spawn` fixes a task's effect row — a task cannot inherit an ambient
`logger` from its parent.

**Cancellation.** The `async` effect implements cancellation. A cancelled task
is resumed once with `Cancelled`, and its next suspension point raises an
exception. That exception unwinds through the same path as any other, so
cleanup needs no special case for shutdown. A handler tells a cancellation
from a real failure with `is-cancellation` and re-raises it rather than turning
it into a 500.

**Resource management.** Outside tasks, `resource/scope` runs release on
success, failure, and cancellation. *Inside* a task, `finally`
cannot span a suspension point — when the scheduler captures a continuation and
returns without resuming, Koka treats the computation as abandoned and runs
`finally` immediately — so sockets use `runtime/task`'s `defer`, which releases
when the task really ends. Database connections and statements are outside
that path and use `resource/scope` directly.

## Limits

The transport limits are enforced while reading, so an oversized request is
refused before it is buffered:

| Limit | Value | Exceeded |
| --- | --- | --- |
| Request line | 8 KiB | 414 |
| Header block | 16 KiB | 431 |
| Header count | 100 | 431 |
| Request body | 1 MiB | 413 |
| Reads per request | 1024 | 408 |
| Concurrent connections | 256 | Connection not accepted |
| Requests per connection | 100 | Connection closed |
| Request timeout | 15 s | 408 |
| Idle keep-alive | 30 s | Connection closed |

The parser limits are resource ceilings, checked while parsing. Exceeding one
is malformed input:

| Limit | Value | Exceeded |
| --- | --- | --- |
| JSON document | 1 MiB | 400 |
| JSON nesting depth | 8 | 400 |
| JSON object members | 32 | 400 |

The field limits are this API's own rules, checked after a document has parsed.
Exceeding one is a well-formed request we decline:

| Limit | Value | Exceeded |
| --- | --- | --- |
| Title/body | 200/10,000 characters | 422 |
| Page size | 100 notes | Silently capped |

The three tables preserve the distinction between transport, parser, and field
failures. A 10,001-character body remains below the parser ceiling and reaches
field validation, which returns 422 rather than a 400 parse error.

## Known limitations

- Shutdown is driven by `NOTES_RUN_MS` rather than a signal; the runtime has no
  signal handling yet.
- IPv4 only.
- No TLS. Put a terminating proxy in front of it.
- No authentication, no pagination cursors, no partial updates.
- The task scheduler is cooperative: a handler that never suspends is not
  interrupted by cancellation.
