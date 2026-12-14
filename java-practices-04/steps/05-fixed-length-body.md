# Step 05 — Fixed-length request bodies

Dependency: 04, accepted and committed.

## Goal

Decide a request's framing from its parsed head and expose a bounded body
stream for the `Content-Length` case, following
[contracts/transport.md](../contracts/transport.md) section 4. Chunked bodies
are explicitly rejected with 501 in this step and implemented in step 09.

## Allowed files

Created, under `src/main/java/edu/algebra/http/transport/`:
`BodyFraming.java`, `FixedLengthInputStream.java`.

Created: `src/test/java/edu/algebra/http/transport/BodyFramingTest.java`.

Modified: `ConnectionTask.java`, `RequestHeadParser.java` only if a framing
field must be surfaced.

Must not change: any other file.

## Agreed interfaces

```java
final class BodyFraming {
    static InputStream bodyOf(ParsedHead head, InputStream in)
            throws ProtocolException;
}
```

`FixedLengthInputStream` returns exactly the declared bytes, reports EOF after
them, and throws `ProtocolException` if the underlying stream ends early.

## Worker roles

- java-builder: `BodyFraming`, `FixedLengthInputStream` and the wiring.
- test-builder: `BodyFramingTest`.
- verifier: `evidence/step-05/attempt-N/`.
- orchestrator: `log.md`, diff review, staging and the commit.

## Focused tests

`BodyFramingTest`, again through `ChoppedInputStream`:

- no framing headers yields an empty body stream
- a valid `Content-Length` yields exactly those bytes, binary-safe
- a body delivered in fragments is reassembled
- `Content-Length: 0` yields an empty stream
- a non-numeric, negative, hexadecimal or space-padded length is 400
- two `Content-Length` headers are 400 even when the values are equal
- `Transfer-Encoding: chunked` is 501 in this step
- `Transfer-Encoding: gzip` is 501
- `Transfer-Encoding` with `Content-Length` is 400
- a declared length above 65536 is 413
- a declared length of exactly 65536 is accepted
- truncated input before the declared length closes without a response
- reading past the declared length returns EOF rather than the next request's
  bytes

## Regression gate

```sh
mvn -B -Dtest=BodyFramingTest verify
mvn -B clean verify
```

## Manual observations

With `RawClient`, send a `POST` whose body arrives in three writes with one
second between them and confirm all bytes are collected in order.

## Evidence

`evidence/step-05/attempt-N/`.

## Repair boundary

Two attempts. Watch for the body limit being enforced against the declared
header value only; it must also be enforced against bytes actually read.

## Commit message

```text
step-05: read fixed-length request bodies within declared limits
```

## Stop and resume

Record whether the 501 rejection for chunked is in place, because step 09
replaces exactly that branch.
