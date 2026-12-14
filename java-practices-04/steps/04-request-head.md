# Step 04 — Bounded request head parser

Dependency: 03, accepted and committed.

## Goal

Read the request line and header block from a byte stream into an immutable
parsed head, enforcing every limit and every syntax rule in
[contracts/transport.md](../contracts/transport.md) sections 1 to 3. The parser
reads from an `InputStream`, not from a `Socket`, so it can be tested without
networking and with input split at any byte.

## Allowed files

Created, under `src/main/java/edu/algebra/http/transport/`:
`RequestHeadParser.java`, `ParsedHead.java`, `ProtocolException.java`,
`LineReader.java`.

Created: `src/test/java/edu/algebra/http/transport/RequestHeadParserTest.java`,
`src/test/java/edu/algebra/http/transport/ChoppedInputStream.java` — a test
helper that returns a caller-chosen number of bytes per `read()`, including
single-byte reads.

Modified: `ConnectionTask.java`, only to call the parser and map a
`ProtocolException` to its status; the canned response body stays.

Must not change: any other file.

## Agreed interfaces

```java
record ParsedHead(String method, String version, URI target, HeaderFields headers) { }

final class RequestHeadParser {
    ParsedHead parse(InputStream in) throws IOException, ProtocolException;
}
```

`ProtocolException` carries the HTTP status and the fixed body to send.

## Worker roles

- java-builder: `RequestHeadParser`, `ParsedHead`, `ProtocolException`,
  `LineReader`, and the minimal `ConnectionTask` wiring.
- test-builder: `RequestHeadParserTest` and the `ChoppedInputStream` helper.
- verifier: `evidence/step-04/attempt-N/`, recording which fragmentation sizes
  were exercised.
- orchestrator: `log.md`, diff review, staging and the commit.

## Focused tests

`RequestHeadParserTest`, every case run three times through
`ChoppedInputStream` with 1-byte, 7-byte and whole-input reads, so that no test
passes only because the input arrived in one piece:

- a minimal valid `GET` with `Host`
- repeated headers preserved in order, `Cookie` twice
- case-insensitive lookup for `host`, `Host`, `HOST`
- values trimmed of surrounding spaces and tabs
- `HTTP/1.0` accepted, `HTTP/2.0` rejected with 505
- absolute-form target rejected with 400
- bare `LF` line ending rejected with 400
- obsolete folded header rejected with 400
- missing `Host` on 1.1 rejected with 400, present on 1.0 accepted
- repeated `Host` rejected with 400
- `Expect: 100-continue` recorded, other `Expect` rejected with 417
- request line of exactly 8192 bytes accepted, 8193 rejected with 414
- header line of exactly 8192 bytes accepted, 8193 rejected with 431
- 100 headers accepted, 101 rejected with 431
- total header bytes at 16384 accepted, above rejected with 431
- EOF after the request line rejected as premature, no response sent
- EOF mid-header-name rejected as premature
- a target that fails `URI` parsing rejected with 400

The limit tests assert the boundary on both sides. A test that only sends an
over-limit input cannot distinguish a correct limit from one that is too small.

## Regression gate

```sh
mvn -B -Dtest=RequestHeadParserTest verify
mvn -B clean verify
```

Exit 0, zero failures, errors and skips.

## Manual observations

Using `RawClient`, send `GET /health HTTP/1.1` followed by `Host:` in a second
write three seconds later, and confirm the connection is still open and the
parse completes. Record the elapsed time.

## Evidence

`evidence/step-04/attempt-N/`. The verification note must state which
fragmentation sizes were exercised.

## Repair boundary

Two attempts. The usual failure is a limit checked after buffering instead of
while reading; the repair is to count bytes inside the read loop, not to raise
the limit.

## Commit message

```text
step-04: parse request line and headers with bounded reads
```

## Stop and resume

Record which parser rules already have tests. Resumption continues the list; it
does not restart with a different parser design.
