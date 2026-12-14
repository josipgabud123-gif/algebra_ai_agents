# Step 01 — Transport-neutral interfaces and a JDK adapter

Dependency: the verified baseline commit. Begin only after the baseline exists
in the independent workspace with 107 passing tests.

## Goal

Remove every reference to `com.sun.net.httpserver` from the application by
introducing `Request`, `Response`, `Exchange`, `AppHandler`, `Transport` and
`TransportFactory` exactly as specified in
[contracts/design.md](../contracts/design.md) section 2, and by moving the
existing JDK server behind an adapter that implements them. Observable
behavior does not change at all: this step moves types, not logic.

## Allowed files

Created, under `src/main/java/edu/algebra/http/`:
`Request.java`, `Response.java`, `Exchange.java`, `AppHandler.java`,
`Transport.java`, `TransportFactory.java`, `HeaderFields.java`.

Created, under `src/main/java/edu/algebra/http/jdk/`:
`JdkTransportFactory.java`, `JdkTransport.java`, `JdkExchange.java`.

Modified: `ServerApp.java`, `Router.java`, `AdmissionHandler.java`,
`ErrorBoundary.java`, `GreetingHandler.java`, `EchoHandler.java`,
`SessionHandler.java`, `Responses.java`.

Mechanically modified tests, lambda bodies only: `AdmissionTest.java`,
`ConcurrencyTest.java`, `LoadProbeTest.java`, `ResilienceTest.java`. Their
delegate lambdas currently call `HttpExchange` methods and must call the new
equivalents. No assertion, timing, latch or expected value may change.

Must not change: `SessionStore.java`, `ServerConfig.java`,
`SessionCapacityException.java`, `App.java`, `pom.xml`, and every other test
file.

## Agreed interfaces

The six interfaces are copied verbatim from the design contract and are frozen
for the rest of the build. `HeaderFields` is the concrete multi-map backing
`Request.headers(String)` and the response header store: case-insensitive
lookup, insertion-ordered, repeats preserved.

`ServerApp` keeps `start(ServerConfig)` and `start(ServerConfig, Clock)`, and
its delegate seam becomes `start(ServerConfig, AppHandler)`. The third seam,
`start(ServerConfig, AppHandler, TransportFactory)`, is added here and defaults
to `JdkTransportFactory` everywhere in this step.

## Worker roles

- java-builder: the six new interfaces, `HeaderFields`, the `jdk` adapter
  package and the eight modified production files.
- test-builder: the four mechanical lambda-body edits only, with no change to
  any assertion, latch, timeout or expected value.
- verifier: `evidence/step-01/attempt-N/`, including the `com.sun` source scan.
- orchestrator: `log.md`, diff review against the allowed-file list, explicit
  staging and the commit.

## Focused tests

No new tests. This step is proven by the unchanged existing suite: if any
behavior moved, one of the 107 assertions fails. In addition the verifier runs
a source-level check that no file outside `edu/algebra/http/jdk/` and no test
file contains the string `com.sun.net.httpserver`.

## Regression gate

```sh
mvn -B clean verify
```

Require exit 0, at least 107 tests, zero failures, zero errors, zero skipped.
A reduced total means an assertion was lost and is a failure of this step.

## Manual observations

```sh
java -jar target/java-03-http-server.jar --port 8080
curl.exe -i http://127.0.0.1:8080/health
curl.exe -i "http://127.0.0.1:8080/hello?name=Ada"
curl.exe -i -c cookies.txt http://127.0.0.1:8080/session
curl.exe -i -b cookies.txt http://127.0.0.1:8080/session
```

Record the actual status lines, headers and bodies. They must be identical to
the baseline capture, including header names and `Content-length` values.

## Evidence

`evidence/step-01/attempt-N/` with `verification.md`, raw transcripts, command
metadata, the `com.sun` source scan output and the SHA-256 manifest.

## Repair boundary

Two attempts. A third failure stops the build. Most likely failure is the
`ErrorBoundary` commit check: if `statusSent()` does not return `-1` before
commit, `ResilienceTest` fails. Repair that inside the adapter, never by
changing the test.

## Commit message

```text
step-01: introduce transport-neutral interfaces behind a JDK adapter
```

## Stop and resume

On interruption record the active worker, which of the eight production files
were already converted, and the exact next file. A half-converted tree does not
compile, so the next attempt continues the same conversion rather than starting
over.
