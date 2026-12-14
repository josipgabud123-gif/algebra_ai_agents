# Design contract — the application/transport boundary

Scope: the transport-independent interfaces that both the inherited JDK-backed
transport and the new custom HTTP/1.1 transport must satisfy, plus the resource
ownership and test seams that follow from them. Protocol-level decisions (sizes,
framing, timeouts, error bodies) live in [transport.md](transport.md).

Behavioral baseline: [Java 03 HTTP contract](../plans/java03-reference/contracts/http.md).
Every observable behavior described there must survive unchanged. The current
JDK-specific class layout is described in the
[Java 03 design contract](../plans/java03-reference/contracts/design.md).

## 1. What is actually coupled today

Eight production files import `com.sun.net.httpserver`: `ServerApp`,
`AdmissionHandler`, `ErrorBoundary`, `Router`, `GreetingHandler`, `EchoHandler`,
`SessionHandler` and `Responses`. `SessionStore`, `ServerConfig`,
`SessionCapacityException` and `App` are already transport-independent and must
not change for transport reasons.

The complete surface the application uses from `HttpExchange` is nine members:

| `HttpExchange` member | Used by | Required capability |
|---|---|---|
| `getRequestMethod()` | Router, SessionHandler, Responses | request method token |
| `getRequestURI().getPath()` | Router | decoded request path |
| `getRequestURI().getRawQuery()` | GreetingHandler | undecoded query string |
| `getRequestHeaders().get(name)` | SessionHandler | case-insensitive multi-value lookup |
| `getRequestBody()` | EchoHandler | request body stream |
| `getResponseHeaders().set/clear()` | Router, SessionHandler, Responses, ErrorBoundary | mutable response headers before commit |
| `sendResponseHeaders(status, len)` | Responses | commit status line and headers |
| `getResponseBody()` | Responses | response body stream |
| `getResponseCode()` | ErrorBoundary | has the response been committed? |
| `close()` via `try (exchange)` | Responses, ErrorBoundary, EchoHandler | end the exchange exactly once |

Nothing else is needed. The new interfaces expose exactly this surface and no
more, so that neither transport can grow an undeclared dependency.

## 2. Interfaces

New types in package `edu.algebra.http`. The custom transport implementation
lives in `edu.algebra.http.transport`; the JDK adapter lives in
`edu.algebra.http.jdk`. Handlers import neither.

```java
public interface Request {
    String method();                      // "GET", "POST", ...
    String path();                        // percent-decoded, never null
    String rawQuery();                    // undecoded, null when absent
    List<String> headers(String name);    // case-insensitive, repeats preserved, never null
    InputStream body();                   // empty stream when there is no body
}

public interface Response {
    void setHeader(String name, String value);     // replaces all values
    void addHeader(String name, String value);     // appends a repeated header
    void clearHeaders();                           // only legal before commit
    void sendHeaders(int status, long bodyLength) throws IOException;
    OutputStream body();                           // only legal after commit
    int statusSent();                              // -1 until committed
}

public interface Exchange extends AutoCloseable {
    Request request();
    Response response();
    @Override void close();               // idempotent, never throws checked
}

@FunctionalInterface
public interface AppHandler {
    void handle(Exchange exchange) throws IOException;
}
```

`AppHandler` deliberately mirrors the shape of `HttpHandler`, so the existing
decorator chain (`AdmissionHandler` -> `ErrorBoundary` -> `Router` -> leaf
handler) and the `try (exchange)` idiom survive with a mechanical edit instead
of a redesign. This keeps the first implementation step small and reviewable.

## 3. Decisions that are easy to get wrong

**Path is decoded, query is not.** `Router` matches a decoded path; the greeting
handler receives the raw query and performs its own strict UTF-8 and `+`-as-space
decoding, including its own 400 responses. A transport that decodes the query
early changes `/hello?name=%C5%BDeljka` and breaks `RoutingTest`.

**Request targets are parsed with `java.net.URI`.** Both transports derive
`path()` and `rawQuery()` from `java.net.URI`, which is a standard library class
and not part of the HTTP server being replaced. This preserves today's rejection
of malformed raw targets, noted in [server docs](../docs/server.md), without
writing and justifying a second URI parser. A `URISyntaxException` is a protocol
error handled per [transport.md](transport.md).

**Headers are a multi-map keyed case-insensitively.** `SessionHandler` reads
every `Cookie` header, so repeats must be preserved in arrival order. A
`Map<String, String>` is not sufficient. Lookup must match `cookie`, `Cookie`
and `COOKIE`.

**Body length convention.** `sendHeaders(status, n)` with `n >= 0` means exactly
`n` bytes follow and the transport emits `Content-Length: n`. `n == -1` means no
body at all; the transport emits no `Content-Length` and writing to `body()` is
an error. Unknown-length responses are not supported: every response this
application produces has a known byte length. This is intentionally stricter
and clearer than the JDK convention, where `0` means chunked.

**The transport owns framing headers.** `Content-Length`, `Connection` and
`Date` are written by the transport, never by application code. The application
owns `Content-Type`, `Allow` and `Set-Cookie`.

**Commit is one-way.** After `sendHeaders`, `statusSent()` returns that status
and `clearHeaders()` is illegal. `ErrorBoundary` relies on `statusSent() == -1`
to decide whether a 500 can still replace a partial response.

## 4. Resource ownership

| Resource | Owner | Rule |
|---|---|---|
| Listening socket | transport | bound and closed by `ServerApp.close()` |
| Connection socket and its streams | transport | closed after the handler returns, including on failure |
| Read deadlines | transport | applied to every read, see transport.md |
| Connection count limit | transport | protects sockets and file descriptors |
| Application permit (semaphore, 32) | `AdmissionHandler` | protects handler work, released in `finally` |
| Response completion | application | a handler must commit a response before returning |
| Session state | `SessionStore` | unchanged, transport-agnostic |

Connection admission and application admission are separate limits on separate
resources. A socket consumes a file descriptor before a complete request exists,
so the existing semaphore cannot bound it. Both are specified and tested apart.

`Exchange.close()` ends the exchange: it flushes the response and, for a
committed response with a declared length, verifies that exactly that many bytes
were written. It does not itself close the socket; the transport does that after
the handler returns, because `Connection: close` is a transport decision.

## 5. Selecting a transport

`ServerApp` gains a transport factory seam instead of a new CLI option:

```java
public interface Transport extends AutoCloseable {
    int port();
    @Override void close();
}

public interface TransportFactory {
    Transport start(ServerConfig config, AppHandler handler) throws IOException;
}
```

- `ServerApp.start(ServerConfig)` keeps its current signature and uses the
  custom transport once it is complete, the JDK transport before that.
- `ServerApp.start(ServerConfig, AppHandler)` keeps the existing delegate seam
  used by `ResilienceTest` and `AdmissionTest`, with `AppHandler` replacing
  `HttpHandler`.
- `ServerApp.start(ServerConfig, AppHandler, TransportFactory)` is the new seam
  that lets one test run the same assertions against both transports.

The CLI is not extended. `AppTest` asserts that unknown arguments fail, and
adding options would widen the surface this exercise is not about. A manual run
against the JDK transport uses the system property `edu.algebra.http.transport`
with values `jdk` or `custom`, read once in `App`, defaulting to `custom`.

## 6. Test strategy

| Existing test | Treatment |
|---|---|
| `AppTest` | unchanged; CLI only, no transport dependency |
| `LoadProbeTest` | unchanged; exercises the JDK HTTP client, not the server |
| `SessionStoreTest` | unchanged; no HTTP involved |
| `RoutingTest`, `EchoTest`, `SessionHttpTest`, `ConcurrencyTest` | become shared application tests, parameterized over both transports |
| `AdmissionTest`, `ResilienceTest` | shared, but their injection seam changes from `HttpHandler` to `AppHandler` |
| `ServerLifecycleTest` | shared; bind, occupied port, close, rebind apply to both |

Shared tests are parameterized with a JUnit `@ParameterizedTest` over a
`TransportFactory` enum, so every assertion runs twice and a behavioral
difference between transports fails the build. No assertion is dropped: the only
edits permitted to existing tests are the mechanical ones required by the
interface rename and the parameterization.

New tests are transport-specific and do not use `HttpClient`, because the JDK
client will not produce malformed input. They open a raw `Socket`, write bytes
deliberately split across writes with pauses, and assert on the exact response
bytes. They cover: fragmented request lines and headers, premature EOF, oversized
metadata and bodies, conflicting framing, chunked decoding, read deadlines,
connection-limit behavior and bounded shutdown.

## 7. What is out of scope

TLS, HTTP/2, HTTP/3, compression, WebSockets and authentication. Persistent
connections are an optional extension after the core build; the core sends
`Connection: close` and serves one request per connection. The result is an
educational HTTP/1.1 subset with the limits documented in transport.md.
