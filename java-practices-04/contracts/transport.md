# Transport contract — HTTP/1.1 subset to implement

Scope: the protocol, size, framing, error, timeout, admission and lifecycle
decisions the custom transport must satisfy. Interfaces and ownership of the
application boundary are in [design.md](design.md). Observable application
behavior is fixed by the [Java 03 HTTP contract](../plans/java03-reference/contracts/http.md)
and must not change.

Every rule below is written so that one test can prove it. A rule without a
number or an exact status is not a rule and must not be merged.

## 1. Request line

| Decision | Value |
|---|---|
| Accepted versions | `HTTP/1.1` and `HTTP/1.0` |
| Any other version token | `505`, then close |
| Accepted target form | origin-form only: `/path` or `/path?query` |
| Absolute-form, authority-form, asterisk-form | `400`, then close |
| Method token | any sequence of RFC 7230 token characters; routing decides support |
| Target parsing | `java.net.URI`; `URISyntaxException` is `400` |
| Line terminator | strict `CRLF` |
| Bare `LF` as a line terminator | `400`, then close |
| Leading empty lines before the request line | not tolerated, `400` |

Rationale for strict CRLF: this is a protocol exercise, the rule is simple to
state and to test, and every library client already sends CRLF. Tolerating bare
LF would be a silent extension that no test could distinguish from a bug.

## 2. Headers

| Decision | Value |
|---|---|
| Syntax | `name: value CRLF`, name is a token, value is trimmed of leading and trailing spaces and tabs |
| Name matching | case-insensitive |
| Repeated headers | preserved in arrival order, never joined |
| Obsolete line folding (leading space on a continuation line) | `400` |
| Header block terminator | one empty line (`CRLF CRLF`) |
| `Host` | required for `HTTP/1.1`; missing or repeated is `400`; the value is not validated |
| `Host` on `HTTP/1.0` | optional |
| `Expect: 100-continue` | transport writes `HTTP/1.1 100 Continue CRLF CRLF` before reading the body |
| Any other `Expect` value | `417`, then close |
| `Connection` in the request | parsed but ignored; the response always closes |

## 3. Size limits

| Limit | Value | Status when exceeded |
|---|---|---|
| Request line, including CRLF | 8192 bytes | `414` |
| One header line, including CRLF | 8192 bytes | `431` |
| Number of header lines | 100 | `431` |
| Total header block bytes | 16384 bytes | `431` |
| Request body, decoded | 65536 bytes | `413` |
| One chunk's data | 65536 bytes | `413` |
| Chunk size line, including extensions | 1024 bytes | `400` |
| Trailer section, total bytes | 4096 bytes | `431` |

The body limit is deliberately larger than the application's own 4097-byte
bounded read in `EchoHandler`. The transport limit protects memory and socket
time; the application limit decides the `413` for `/echo`. Both must keep
working, and a body between 4097 and 65536 bytes must still reach the handler
so that the application, not the transport, produces that `413`.

Counting rule: every limit counts raw bytes received from the socket, not
decoded characters, and is enforced while reading rather than afterwards. An
oversized request is rejected as soon as the limit is crossed; the rest of the
input is never buffered.

## 4. Body framing

| Case | Decision |
|---|---|
| Neither `Content-Length` nor `Transfer-Encoding` | no body; the body stream is empty |
| One valid `Content-Length` | exactly that many bytes follow |
| `Content-Length` that is not a non-negative decimal integer | `400` |
| `Content-Length` repeated, even with identical values | `400` |
| `Transfer-Encoding: chunked` | chunked decoding, see below |
| `Transfer-Encoding` with any other value | `501` |
| `Transfer-Encoding` together with `Content-Length` | `400` |
| Connection closes before the declared body is complete | no response, close |

Rejecting duplicate `Content-Length` headers even when the values agree is
deliberate: request smuggling defences are easier to verify as an absolute rule
than as a comparison, and no legitimate client sends the header twice.

### Chunked decoding

```text
chunk      = HEX-SIZE [ ";" extension ] CRLF data CRLF
last-chunk = "0" [ ";" extension ] CRLF
trailers   = *( header-line CRLF ) CRLF
```

| Decision | Value |
|---|---|
| Size token | hexadecimal, case-insensitive, no sign, no whitespace |
| Chunk extensions | parsed and discarded |
| Missing CRLF after chunk data | `400` |
| Size token that is not valid hexadecimal | `400` |
| Decoded total above the body limit | `413` |
| Trailers | read, bounded, and discarded |
| EOF before the last chunk | no response, close |

Trailers are read and discarded rather than rejected because discarding is
closer to the standard, costs only a bounded read, and keeps the transport
usable by clients that send them. The discard must be explicit in the code and
covered by a test, so that it is a decision rather than an omission.

## 5. Error responses

A protocol error produces a response only while nothing has been committed for
that connection. Once the response head has been written, the transport closes
the socket and writes nothing further; it never attempts to replace a status
that is already on the wire.

Error responses reuse the application's existing fixed bodies and
`text/plain; charset=utf-8`, so that both transports stay byte-identical where
their behavior overlaps:

| Status | Body | Cause |
|---|---|---|
| `400` | `Bad request\n` | malformed syntax, bad framing, missing `Host` |
| `408` | `Request timeout\n` | a read deadline expired |
| `413` | `Payload too large\n` | body or chunk over the limit |
| `414` | `Bad request\n` | request line over 8192 bytes |
| `417` | `Bad request\n` | unsupported `Expect` |
| `431` | `Bad request\n` | header limits exceeded |
| `501` | `Bad request\n` | unsupported `Transfer-Encoding` |
| `503` | `Busy\n` | connection limit reached |
| `505` | `Bad request\n` | unsupported HTTP version |

Statuses `408`, `413`, `414`, `417`, `431`, `501`, `503` and `505` are new to
this transport and are produced before any application handler runs. The
application's own `400`, `404`, `405`, `413`, `500` and `503` responses are
unchanged and keep their existing bodies.

Every error response carries `Connection: close` and is followed by an orderly
socket close.

## 6. Read deadlines

| Deadline | Value | On expiry |
|---|---|---|
| Accept to first byte | 10 s | close without a response |
| Between reads while a message is incomplete | 10 s | `408`, then close |
| Whole request, first byte to end of body | 30 s | `408`, then close |

The first deadline sends no response because a client that has sent nothing has
not made a request. Deadlines are implemented with `Socket.setSoTimeout` plus a
monotonic total-duration check, so a slow trickle of single bytes cannot hold a
connection open indefinitely.

## 7. Admission and connections

| Decision | Value |
|---|---|
| Maximum accepted concurrent connections | 256 |
| Behaviour at the limit | accept, respond `503 Busy\n`, close |
| Counter lifetime | incremented after `accept`, decremented in `finally` after the socket is closed |
| Requests per connection | exactly one |
| Response `Connection` header | always `close` |
| Application admission | unchanged `Semaphore`, 32 permits, inside `AdmissionHandler` |

Connection admission and application admission protect different resources. A
socket holds a file descriptor and a read buffer from the moment it is accepted,
before any request exists, so the application semaphore cannot bound it.
Answering `503` rather than dropping the socket is chosen so that the rejection
is observable by a test and reuses a body the application already defines.

## 8. Response framing

| Decision | Value |
|---|---|
| Status line | `HTTP/1.1 <code> <reason>CRLF` |
| Reason phrases | the standard phrase for each status this service emits |
| Header order | `Date`, `Connection`, transport framing headers, then application headers in insertion order |
| `Date` | RFC 1123 in GMT, written by the transport |
| `Connection` | always `close` |
| `Content-Length` | written by the transport from the declared body length |
| Declared length `-1` | no `Content-Length`, no body bytes |
| Declared length `n >= 0` | `Content-Length: n` and exactly `n` bytes |
| Writing more or fewer bytes than declared | `IllegalStateException` at exchange close; the socket is closed |
| Byte counting | UTF-8 bytes, never character counts |

### Body suppression

| Case | Rule |
|---|---|
| `HEAD` request | headers and `Content-Length` as for `GET`, zero body bytes |
| `204` | no `Content-Length`, no body |
| `304` | not produced by this application |

`HEAD` has no supplied route, so it reaches the existing 404 or 405 path; the
suppression rule still applies to those responses.

## 9. Lifecycle ownership

| Resource | Owner | Rule |
|---|---|---|
| Listening `ServerSocket` | transport | bound to `127.0.0.1` only; port `0` resolves to an actual port readable through `port()` |
| Accept loop thread | transport | one platform or virtual thread, stopped by closing the listener |
| Connection task | transport | one virtual thread per accepted socket |
| Connection socket | transport | closed in `finally`, always, including protocol errors and handler failures |
| Response completion | application | a handler must commit a response before returning |

### Shutdown

1. Close the listening socket so no new connection is accepted.
2. Stop admitting; in-flight connections continue.
3. Wait up to 2 s for active connection tasks to finish.
4. Close still-open sockets, which unblocks any thread parked in a read.
5. Interrupt remaining tasks and wait at most a further 1 s.
6. `close()` is idempotent and never blocks without a bound.

The port must be rebindable immediately after `close()` returns, which is the
existing `ServerLifecycleTest` assertion and applies unchanged to this transport.

## 10. Out of scope

TLS, HTTP/2, HTTP/3, content compression, WebSockets, authentication, caching,
ranged requests, request pipelining and persistent connections. Persistent
connections may be added after the core build as an optional extension; doing so
changes section 7 and the `Connection` header rule and requires its own tests.

This is an educational HTTP/1.1 subset. It is correct for the inputs it accepts
and explicit about the inputs it refuses, but it has not been reviewed or
measured as an internet-facing server.
