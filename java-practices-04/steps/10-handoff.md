# Step 10 — Measurement, documentation and handoff

Dependency: 09, accepted and committed.

## Goal

Demonstrate the finished system: both transports passing everything, a packaged
run, a measured load result for this machine, and documentation of the subset
and its limits. No new transport behavior is added in this step.

## Allowed files

Modified: `docs/server.md`, `README.md`, `log.md`, and
`contracts/transport.md` section 10 only if a limit must be corrected to match
what was built.

Created: `docs/java04-validation.md`.

Must not change: any production source, any test, `pom.xml`. If a defect is
found here, it is a repair of the step that owns it, not work inside this step.

## Agreed interfaces

None. No interface changes in this step. Any interface defect discovered here
reopens the step that introduced it.

## Worker roles

- java-builder: not dispatched. No production source may change in this step.
- test-builder: not dispatched. No test may change in this step.
- verifier: runs the full suite on both transports, the packaged manual
  sequence and the load probe, and writes `evidence/step-10/attempt-N/`.
- orchestrator: `docs/java04-validation.md`, the documentation updates,
  `log.md`, diff review, staging and the commit.

## Focused tests

None new. The gate is the full suite on both transports.

## Regression gate

```sh
mvn -B clean verify
```

Exit 0, zero failures, errors and skips, and the full doubled total from step
07 onward.

## Manual observations

```sh
java -jar target/java-03-http-server.jar --port 8080
curl.exe -i http://127.0.0.1:8080/health
curl.exe -i "http://127.0.0.1:8080/hello?name=Ada"
curl.exe -i -X POST --data-binary hello http://127.0.0.1:8080/echo
curl.exe -i -c cookies.txt http://127.0.0.1:8080/session
curl.exe -i -b cookies.txt http://127.0.0.1:8080/session
curl.exe -i -b cookies.txt -X DELETE http://127.0.0.1:8080/session
java -cp target/java-03-http-server.jar edu.algebra.http.LoadProbe http://127.0.0.1:8080 200 10
```

Run the whole sequence twice, once per transport. Record the load line verbatim
with this machine's CPU, OS, JDK and Maven versions.

Correctness and speed are reported separately. The custom transport is not
assumed to be faster, and the Java 03 reference figure of 1993 requests per
second on an Apple M4 Max is not a target and is never copied forward.

## Evidence

`evidence/step-10/attempt-N/`, containing both curl transcripts, both load
lines, the final Surefire totals and the final SHA-256 manifest.

## Repair boundary

One attempt. A failure here means an earlier step was accepted wrongly: stop,
identify the owning step, and reopen it rather than patching at handoff.

## Commit message

```text
step-10: record measured handoff evidence and document the HTTP/1.1 subset
```

## Stop and resume

This is the final step. `log.md` ends with every step `complete`, the observed
commit hashes, the measured load line, and an explicit statement of the subset:
one request per connection, `Connection: close`, no TLS, no HTTP/2, no
compression, no WebSockets, and the limits from the transport contract.
