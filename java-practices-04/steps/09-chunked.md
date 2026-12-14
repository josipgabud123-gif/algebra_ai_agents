# Step 09 — Chunked request bodies

Dependency: 08, accepted and committed. Full Java 03 compatibility is not
claimed before this step is complete.

## Goal

Replace the 501 rejection from step 05 with a bounded chunked decoder meeting
[contracts/transport.md](../contracts/transport.md) section 4, including chunk
sizes, extensions, trailers and conflicting framing.

## Allowed files

Created: `src/main/java/edu/algebra/http/transport/ChunkedInputStream.java`,
`src/test/java/edu/algebra/http/transport/ChunkedBodyTest.java`.

Modified: `BodyFraming.java` only, to route `chunked` to the decoder.

Must not change: any other file.

## Agreed interfaces

`ChunkedInputStream extends InputStream`, constructed with the underlying
stream and the remaining body budget. It throws `ProtocolException` with the
contract status for every malformed case and never buffers a whole body.

## Worker roles

- java-builder: `ChunkedInputStream` and the single routing change in
  `BodyFraming`.
- test-builder: `ChunkedBodyTest`, including the end-to-end echo cases.
- verifier: `evidence/step-09/attempt-N/`, including the echoed-file byte
  comparison.
- orchestrator: `log.md`, diff review, staging and the commit.

## Focused tests

`ChunkedBodyTest`, all through `ChoppedInputStream`:

- a single chunk decodes to its bytes
- several chunks concatenate in order
- a chunk split across reads at the size line, inside the data, and across the
  trailing CRLF
- `0` terminates the body and leaves the stream at EOF
- chunk extensions after `;` are discarded
- trailers after the last chunk are read and discarded
- trailers above the trailer limit are 431
- a non-hexadecimal size token is 400
- a size line above 1024 bytes is 400
- a missing CRLF after chunk data is 400
- one chunk above 65536 bytes is 413
- a decoded total above 65536 bytes is 413, even in many small chunks
- EOF before the last chunk closes without a response
- binary content survives unchanged, including `0x00` and `0x0D 0x0A` inside the
  data

End-to-end, through the real server on the custom transport:

- a chunked `POST /echo` of 4096 bytes returns exactly those bytes with 200
- a chunked `POST /echo` of 4097 bytes returns 413 from the application
- a chunked request with `Content-Length` as well is 400

## Regression gate

```sh
mvn -B -Dtest='ChunkedBodyTest,EchoTest' verify
mvn -B clean verify
```

## Manual observations

```sh
curl.exe -i -X POST -H "Transfer-Encoding: chunked" --data-binary @sample.bin http://127.0.0.1:8080/echo
```

Record the returned bytes and compare them with the input file.

## Evidence

`evidence/step-09/attempt-N/`, including the byte comparison of the echoed file.

## Repair boundary

Two attempts. A decoder that passes the data tests but fails a limit test is
usually counting decoded bytes per chunk instead of across the whole body.

## Commit message

```text
step-09: decode bounded chunked request bodies
```

## Stop and resume

On completion, update `log.md` to state that the intermediate-subset caveat
recorded at step 07 no longer applies.
