# Step 06 — Response writer with exact bytes

Dependency: 03, accepted and committed. Independent of 04 and 05.

## Goal

Serialize a response exactly as specified in
[contracts/transport.md](../contracts/transport.md) section 8: status line,
header order, framing headers owned by the transport, the CRLF separator, and
the declared number of body bytes, with suppression for `HEAD` and `204`.

## Allowed files

Created, under `src/main/java/edu/algebra/http/transport/`:
`ResponseWriter.java`, `SocketResponse.java`, `StatusReasons.java`.

Created: `src/test/java/edu/algebra/http/transport/ResponseWriterTest.java`.

Modified: `ConnectionTask.java`, to write its canned response through the
writer.

Must not change: any other file.

## Agreed interfaces

`SocketResponse implements Response` from
[contracts/design.md](../contracts/design.md). `sendHeaders(status, -1)` emits
no `Content-Length`; `sendHeaders(status, n)` emits `Content-Length: n` and
expects exactly `n` body bytes.

## Worker roles

- java-builder: `ResponseWriter`, `SocketResponse`, `StatusReasons`.
- test-builder: `ResponseWriterTest`, asserting on raw bytes.
- verifier: `evidence/step-06/attempt-N/`, including both byte captures.
- orchestrator: `log.md`, diff review, staging and the commit.

## Focused tests

`ResponseWriterTest` asserts on a byte array, not on a parsed response:

- status line is `HTTP/1.1 200 OK` followed by CRLF
- the standard reason phrase accompanies every status this service emits
- `Date` is present and parses as RFC 1123 in GMT
- `Connection: close` is always present
- header order is `Date`, `Connection`, framing, then application headers in
  insertion order
- a repeated application header such as two `Set-Cookie` values is written
  twice, not joined
- exactly one empty line separates headers from body
- `Content-Length` equals the UTF-8 byte count, proven with a body containing
  `Ž` and other multi-byte characters
- a `HEAD` request writes headers including `Content-Length` and zero body bytes
- a `204` writes no `Content-Length` and no body
- writing fewer bytes than declared throws at exchange close
- writing more bytes than declared throws at exchange close
- `clearHeaders()` after commit throws
- `statusSent()` is `-1` before commit and the sent status after

## Regression gate

```sh
mvn -B -Dtest=ResponseWriterTest verify
mvn -B clean verify
```

## Manual observations

With `RawClient`, capture the full response for the canned handler and compare
it byte for byte against the baseline JDK capture from step 01. Record both and
explain every difference; the expected differences are `Connection: close`
being present and the header name casing the writer chooses.

## Evidence

`evidence/step-06/attempt-N/`, including both captures.

## Repair boundary

Two attempts. The common failure is computing `Content-Length` from
`String.length()`; the repair is to encode to bytes first and measure those.

## Commit message

```text
step-06: write responses with exact framing and body suppression
```

## Stop and resume

Record which status codes already have reason phrases, since the list grows as
later steps introduce new errors.
