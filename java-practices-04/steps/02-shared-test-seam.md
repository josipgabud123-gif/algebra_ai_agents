# Step 02 — Parameterize the shared application tests over a transport factory

Dependency: 01, accepted and committed.

## Goal

Build the seam that will later run one assertion against two transports, while
only the JDK transport exists. After this step every shared application test
obtains its server through a `TransportFactory` parameter instead of creating
one directly, so adding the custom transport in step 07 is a one-line
registration rather than a test rewrite.

## Allowed files

Created: `src/test/java/edu/algebra/http/Transports.java`, an enum of registered
transport factories used as a JUnit `@ParameterizedTest` argument source, and
`src/test/java/edu/algebra/http/ServerUnderTest.java`, a small helper that
starts a server for a given factory and exposes its port.

Modified: `RoutingTest.java`, `EchoTest.java`, `SessionHttpTest.java`,
`ConcurrencyTest.java`, `AdmissionTest.java`, `ResilienceTest.java`,
`ServerLifecycleTest.java` — only to obtain their server through the new helper
and to become parameterized.

Must not change: any production source, `pom.xml`, `AppTest.java`,
`LoadProbeTest.java`, `SessionStoreTest.java`, `MutableClock.java`.

## Agreed interfaces

```java
enum Transports implements TransportFactory { JDK; }
```

The enum has exactly one constant in this step. Step 07 adds `CUSTOM` and
nothing else changes.

## Worker roles

- java-builder: not dispatched. This step changes no production source, and
  dispatching it would invite one.
- test-builder: `Transports.java`, `ServerUnderTest.java` and the
  parameterization of the seven shared test classes.
- verifier: `evidence/step-02/attempt-N/`, including the per-class test-count
  comparison against step 01.
- orchestrator: `log.md`, diff review, staging and the commit.

## Focused tests

```sh
mvn -B -Dtest='RoutingTest,EchoTest,SessionHttpTest,ConcurrencyTest,AdmissionTest,ResilienceTest,ServerLifecycleTest' verify
```

Every assertion that existed before must still execute. The verifier compares
the per-class test counts in the Surefire XML against the baseline counts and
reports any class whose total dropped.

## Regression gate

```sh
mvn -B clean verify
```

Exit 0, at least 107 tests, zero failures, errors and skips. The total may rise
if parameterization multiplies a class; it may never fall.

## Manual observations

None. This step changes no runtime behavior. Record that fact explicitly rather
than leaving the section empty.

## Evidence

`evidence/step-02/attempt-N/`, including the per-class count comparison table.

## Repair boundary

Two attempts. The expected failure is a shared fixture: tests that currently
create a server in `@BeforeEach` and store it in a field need the factory
before the field is initialized. Fix with a parameter-resolved setup, not by
deleting the fixture.

## Commit message

```text
step-02: run shared application tests through a transport factory seam
```

## Stop and resume

This is the recommended first `STOP_AFTER` boundary. At this point the
application is decoupled, the comparison seam exists, and no custom transport
code has been written yet.
