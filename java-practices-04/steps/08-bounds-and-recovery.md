# Step 08 — Deadlines, connection limits, error handling and cleanup

Dependency: 07, accepted and committed.

## Goal

Bound every resource the transport owns: read deadlines, concurrent
connections, error responses before the application runs, and cleanup after
failure, per [contracts/transport.md](../contracts/transport.md) sections 5, 6,
7 and 9.

## Allowed files

Modified, under `src/main/java/edu/algebra/http/transport/`:
`SocketTransport.java`, `ConnectionTask.java`, `ProtocolException.java`.

Created: `src/main/java/edu/algebra/http/transport/ConnectionLimit.java`,
`src/test/java/edu/algebra/http/transport/TransportLimitsTest.java`,
`src/test/java/edu/algebra/http/transport/TransportDeadlineTest.java`.

Must not change: application source, existing tests, `pom.xml`.

## Agreed interfaces

Deadlines are configured on the transport, not on `ServerConfig`, so the CLI
and `AppTest` stay untouched. Tests construct a transport with shortened
deadlines through a package-private constructor; production uses the contract
values.

## Worker roles

- java-builder: `ConnectionLimit` and the deadline, limit and cleanup changes
  in `SocketTransport`, `ConnectionTask` and `ProtocolException`.
- test-builder: `TransportLimitsTest` and `TransportDeadlineTest`.
- verifier: `evidence/step-08/attempt-N/`, including observed timings against
  the configured deadlines.
- orchestrator: `log.md`, diff review, staging and the commit.

## Focused tests

`TransportDeadlineTest`:

- a client that connects and sends nothing is closed after the first-byte
  deadline, with no response written
- a client that sends half a request line and stalls receives 408 after the
  inter-read deadline
- a client that trickles one byte per interval, each within the inter-read
  deadline, is still closed with 408 at the total-request deadline
- a stalled client does not delay an unrelated client's successful `/health`,
  proven with a latch rather than with timing alone

`TransportLimitsTest`:

- with the limit set to 2, a third simultaneous connection receives
  `503 Busy\n` and is closed
- the connection counter returns to zero after all clients disconnect, proven
  by a fourth connection succeeding afterwards
- a handler that throws leaves the socket closed and the application permit
  released, proven by the next request succeeding
- an oversized header set is rejected before any application handler runs,
  proven by a delegate that records invocations
- `close()` during an in-flight request completes within the shutdown bound and
  the port rebinds

## Regression gate

```sh
mvn -B -Dtest='TransportLimitsTest,TransportDeadlineTest' verify
mvn -B clean verify
```

## Manual observations

Open a raw connection by hand, send nothing, and time how long the server holds
it. Then saturate the connection limit from a loop and record the first `503`.

## Evidence

`evidence/step-08/attempt-N/`, including observed timings against the
configured deadlines.

## Repair boundary

Two attempts. The likely failure is a leaked counter on an exception path; the
repair is a `finally` block, not a larger limit.

## Commit message

```text
step-08: bound reads, connections and failure cleanup
```

## Stop and resume

Record the deadline values actually used by the tests, since they differ from
the production contract values.
