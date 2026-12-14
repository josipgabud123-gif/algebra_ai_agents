# Step 07 — Reconnect the application and compare both transports

Dependency: 02, 05 and 06, all accepted and committed. This is the
compatibility gate of the whole build.

## Goal

Invoke the real `AppHandler` chain from the connection task, replace the canned
response with the application's response, and register the custom transport in
the shared test enum so that every shared assertion runs against both
transports.

## Allowed files

Created: `src/main/java/edu/algebra/http/transport/SocketExchange.java`,
`src/main/java/edu/algebra/http/transport/SocketRequest.java`.

Modified: `ConnectionTask.java`, `SocketTransport.java`, and the single enum
constant list in `src/test/java/edu/algebra/http/Transports.java` to add
`CUSTOM`.

Must not change: any application source, any assertion in any existing test,
`pom.xml`.

## Agreed interfaces

`SocketRequest implements Request` and `SocketExchange implements Exchange`
from [contracts/design.md](../contracts/design.md). `path()` and `rawQuery()`
come from the `java.net.URI` produced in step 04. The raw query is passed
through undecoded.

## Worker roles

- java-builder: `SocketRequest`, `SocketExchange` and the wiring in
  `ConnectionTask` and `SocketTransport`.
- test-builder: the single enum constant added to `Transports.java`, and
  nothing else. Any urge to adjust an assertion here is a finding to report,
  not an edit to make.
- verifier: `evidence/step-07/attempt-N/`, including both curl transcripts and
  the per-class doubling table.
- orchestrator: `log.md`, diff review, staging and the commit.

## Focused tests

No new test classes. The proof is that the existing shared suites now execute
twice:

```sh
mvn -B -Dtest='RoutingTest,EchoTest,SessionHttpTest,ConcurrencyTest,AdmissionTest,ResilienceTest,ServerLifecycleTest' verify
```

The verifier records the per-class totals and confirms each is exactly double
its step-02 value, or explains any class that is legitimately not parameterized.

Behaviors that must hold identically on both transports, called out because
they are the ones most likely to differ:

- `/hello?name=%C5%BDeljka` returns `Hello, Želja`-style UTF-8 correctly, which
  proves the raw query survived undecoded
- `/hello?name=Ana+Maria` treats `+` as a space
- a name over 80 code points returns 400
- `/echo` returns 4096 bytes unchanged and 413 at 4097
- `/health/extra` returns 404, not a prefix match
- `DELETE /session` returns 204 with the clearing cookie and no body
- two `Cookie` headers are both considered
- a replayed deleted session id receives a different new id
- 200 concurrent visits on one cookie produce the unique set 2..201
- a saturated semaphore returns `Busy\n` with 503

## Regression gate

```sh
mvn -B clean verify
```

Exit 0, zero failures, errors and skips, and a total meaningfully above 107
because the shared classes now run twice.

## Manual observations

Run the packaged JAR once under each transport using the system property from
[contracts/design.md](../contracts/design.md) section 5, and repeat the full
`curl.exe` sequence from `README.md` against both. Record both transcripts side
by side.

## Evidence

`evidence/step-07/attempt-N/`, including both curl transcripts and the
per-class doubling table.

## Repair boundary

Two attempts, and this step is the one most likely to need them. A difference
between transports is a real finding: record it, identify which side is wrong
against [the Java 03 HTTP contract](../plans/java03-reference/contracts/http.md),
and fix the transport. Never adjust an assertion to make the two agree.

## Commit message

```text
step-07: serve the application through the custom transport
```

## Stop and resume

This is the second recommended `STOP_AFTER` boundary. At this point full
compatibility is claimed only for fixed-length framing; record that limitation
explicitly in `log.md` so it cannot be mistaken for completion.
