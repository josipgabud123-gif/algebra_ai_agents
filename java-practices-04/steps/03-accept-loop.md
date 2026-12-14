# Step 03 — Accept loop, connection lifecycle and bounded shutdown

Dependency: 01, accepted and committed. Independent of 02.

## Goal

Accept TCP connections on `127.0.0.1` with our own `ServerSocket`, run one
virtual thread per connection, and shut down within a bound. The connection
handler writes a fixed canned response and closes; no parsing and no
application involvement yet. This isolates socket ownership from protocol work.

## Allowed files

Created, under `src/main/java/edu/algebra/http/transport/`:
`SocketTransport.java`, `SocketTransportFactory.java`, `ConnectionTask.java`.

Created: `src/test/java/edu/algebra/http/transport/AcceptLoopTest.java`,
`src/test/java/edu/algebra/http/transport/RawClient.java` — a test helper that
opens a socket, writes bytes in controlled fragments with pauses, and reads the
raw response.

Must not change: any existing production or test file, `pom.xml`.

## Agreed interfaces

`SocketTransportFactory implements TransportFactory`. `SocketTransport`
implements `Transport`: `port()` returns the actual bound port, `close()` is
idempotent and follows the six-step shutdown in
[contracts/transport.md](../contracts/transport.md) section 9. The `AppHandler`
passed to the factory is stored but not yet invoked.

## Worker roles

- java-builder: `SocketTransport`, `SocketTransportFactory`, `ConnectionTask`.
- test-builder: `AcceptLoopTest` and the `RawClient` helper.
- verifier: `evidence/step-03/attempt-N/`, including observed shutdown timings.
- orchestrator: `log.md`, diff review, staging and the commit.

## Focused tests

`AcceptLoopTest`:

- `bindsToEphemeralPortAndReportsIt` — port 0 yields a nonzero `port()`.
- `bindsLoopbackOnly` — the socket's bound address is `127.0.0.1`.
- `acceptsOverlappingConnections` — ten simultaneous sockets each receive the
  canned response; a latch proves overlap rather than inferring it from speed.
- `occupiedPortFailsStartup` — starting twice on the same port throws
  `IOException`.
- `closeReleasesPortForRebind` — after `close()`, a new transport binds the
  same port.
- `closeIsIdempotent` — a second `close()` neither throws nor blocks.
- `closeUnblocksAParkedReader` — a client that connects and sends nothing does
  not prevent `close()` from returning within the shutdown bound.

## Regression gate

```sh
mvn -B -Dtest=AcceptLoopTest verify
mvn -B clean verify
```

Exit 0, zero failures, errors and skips, total at or above 107 plus the new
tests.

## Manual observations

With a scratch main or a test that holds the transport open, connect with
`RawClient` and confirm the canned bytes arrive, then confirm with
`netstat -ano | findstr :PORT` that the listener disappears after `close()`.

## Evidence

`evidence/step-03/attempt-N/`, including the shutdown timing observed for
`closeUnblocksAParkedReader`.

## Repair boundary

Two attempts. The likely failure is shutdown hanging because a thread is parked
in `read()`: the fix is closing the socket to force an exception, not
lengthening the wait.

## Commit message

```text
step-03: add accept loop with per-connection tasks and bounded shutdown
```

## Stop and resume

On interruption, confirm no test server is still bound before resuming; a
leaked listener makes the next attempt's port assertions fail for the wrong
reason.
