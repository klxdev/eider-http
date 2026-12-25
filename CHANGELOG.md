# Changelog

eider-http's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.3

- **A handler can learn that its client has left before there is an answer.** With `Config.watch`, `server.wait_or_gone(request, parker, deadline)` waits for what the handler waits for and for the end of the connection at once (HTTP/1.1; an HTTP/2 request is not watched). Without it such a handler went on, and kept the server from stopping. `server.Config` has a new field, `watch`; make configurations with `server.config()`.
- **A streamed response to an HTTP/1.0 client is not chunked.** Such a client does not know the coding and took the chunk
  sizes for a part of the body. Now it gets the plain bytes, and the connection is closed after them; with a
  `Content-Length` header nothing changes. New: `http.stream_head`.
- **A streamed response can tell that its client has gone.** The `Duplex.recv` of a chunked response failed at once with `Unsupported`; over HTTP/1.1 it now waits until its deadline (`TimedOut`) or until the client closes the connection (`BrokenPipe`). A stream that only sends when something happens (server-sent events) kept its connection and its task until the next write.
- **A streamed response with a `Content-Length` header keeps it** (HTTP/1.1), and its body is sent without chunked coding. The header was dropped before. Sending more than that fails; ending before it closes the connection.
- **An upload leaves its connection to the next call (#24).** When the answer to a streamed body of a known size came as soon as its last byte was sent, the client took it for an early refusal and closed the connection.
- **A refused upload gets the refusal (#24).** After an answer that ends the connection, a 413 for example, the server read at most 64 KiB more before it closed; a client that was still sending then got a reset, and "send: deadline exceeded or connection closed" instead of the 413. It now reads on until the client closes, for at most 1 s as before.
- **An answer to HEAD can give its own `Content-Length`** when its body is empty: how long the body would be, of a file for example. It was always 0 before.

## 0.10.2

- **A client dropped without `close()` ends its connections (#23).** A program that dropped a `pool.Client` or an `h2.Client` with an open HTTP/2 connection waited until the server or the idle limit (90 s in the pool, none in `h2.options()`) ended it, because dropping a task's last handle joins it. The last copy now closes the connection, as `close` does. The pool's idle HTTP/1.1 connections, whose sockets stayed open, are closed the same way. Streams of an `h2.Client` fail once its last copy is gone, so keep the client as long as its streams. `h2.Client.tasks` is now an `h2.Running` instead of a list of tasks; code that only passes it on is unaffected.
- **`pool.Call.with_source`: request bodies read while they are sent**, over HTTP/1.1 and h2, from a file, bytes or any reader (`pool.Source`; docs/pool.md "Streaming requests"). `client.Conn` gained `request_stream` and `open_response_stream`, `h2.Stream` `send_body`, `http` `write_request_head` and `stream_size`. `pool.Call` has a new field, `source`; make calls with `pool.call`.
- **The HTTP/2 client keeps a response that arrives before the request body is sent (eider-lang#278).** A server may answer early and stop the body with RST_STREAM NO_ERROR (RFC 9113 section 8.1). `h2.Client.fetch` and the pool then failed with "the stream is closed for sending" and lost the response; they now return it. `h2.answered_early` tells this case from a failure, for code that sends on a `Stream` itself.

## 0.10.1

Additions only; nothing existing changes.

- **`pool.Client.open`: streamed response bodies**, over HTTP/1.1 and h2. It returns the response's head and a `pool.Incoming` (a `stream.Reader` with `close`) that reads the body a piece at a time, with no size limit and no decoding (docs/pool.md "Streaming responses").
- `pool.canceller()` and `Client.open_cancellable`: stop the reading of a streamed response from another task.
- `client.Conn` gained `open_response`, `read_body`, `body_done` and `end_body`; `parse.Parser` gained `stream_body`, `body_done` and `idle_phase`. Nothing existing changes behaviour.

## 0.10.0

For Eider 0.10: the version and the `eider` series move to 0.10 with the toolchain; no source changes.

## 0.9.0

For Eider 0.9: the version and the `eider` series move to 0.9 with the toolchain.

- **HTTP/2: the client's preface is queued before its reader starts, and DATA that arrives on a stream the endpoint has reset is dropped** instead of being treated as a connection error. Both were races seen as rare test failures (`h2_rst_noerror_test`, `ws_h2_test`); 600 stress runs pass.
- **The server sends `Connection: close` when a handler sets `keep_alive = false`.** It closed the connection without saying so, so a pooled client kept it for its next request and found it closed (a retry, or a failed request that could not be retried).
- Tests: the ALPN interop check and two test races are fixed.

## 0.8.3

Needs eider-json 0.8.1. eider-json 0.8.0 names `std/serial`, which Eider 0.8.1 removed, so a program whose only path to eider-json was eider-http 0.8.2 did not build on Eider 0.8.1 or later. No source changes.

## 0.8.2

For Eider 0.8.1: `std/serial` is now `std/serialization` and the attribute `@[serial(...)]` is `@[serialization(...)]` (#207; the old names are removed, no alias). Sources that name the module or the attribute are migrated; nothing else changes.

## 0.8.1

Features for the axum/hyper gaps (milestone v0.8.1; issues #13 to #21). All are additive: nothing changes for a program that does not use them,
except where noted under "Breaking". Docs: docs/extract.md, cookie.md, pool.md, multipart.md, auth.md, limit.md, ws-extensions.md, ops.md, h3.md.

- `http/extract`: typed extractors `json[T]`, `query[T]`, `form[T]`, `path[T]` (and `json_with`, `form_with`, `read_body`, `json_bytes`) that read a request into a `@[derive(Deserialize)]` type through std/serial and eider-json, with a typed `Rejection` that becomes problem+json: 400 malformed, 415 wrong Content-Type, 413 over the limit (streamed bodies are cut off at the limit), 422 invalid with every `@[check]` violation and its field place (JSON pointer for bodies, name for query and path). Queries and forms handle repeated keys (`List` fields), `Option`, percent-decoding and numbers and bools from text. `respond_json[T]` writes a value as a JSON response. docs/extract.md.
- **`http/cookie`** (#15): the `Cookie` header, `Set-Cookie` built and parsed (Path, Domain, Max-Age, Expires, Secure, HttpOnly,
  SameSite, Partitioned) with the RFC 6265bis rules (name and value validity, no header injection, size limits, `__Host-` and
  `__Secure-` prefixes, lenient RFC 6265 date parsing), a signed jar (HMAC-SHA-256 over name and value, constant-time verify, a list
  of keys for rotation) and a private jar (AES-256-GCM, the name as associated data, rotation). Docs: docs/cookie.md. Tests:
  `tests/cookie_test.ei`.
- **`http/cookiejar`**: a client cookie store (domain and path matching, expiry, Secure, "leave Secure cookies alone", limits).
  Test: `tests/cookiejar_test.ei`.
- **`http/pool`** (#14): a high-level client: a pool of keep-alive HTTP/1.1 connections per authority (max idle per host, idle timeout,
  stale-connection detection, one retry of an idempotent call), HTTP/2 multiplexing over one connection when ALPN selects `h2`,
  redirects (301/302/303/307/308 method and body rules, a limit, credentials dropped across origins, https to http refused by default),
  a cookie jar, a base URL, default headers, one deadline per call, gzip/deflate/zstd decoding. Thread-safe (state behind `sync.Lock`s).
  Docs: docs/pool.md. Tests: `tests/pool_test.ei`, `tests/pool_tls_test.ei`.
- **`http/h2`**: a client stream of a HEAD request no longer fails with PROTOCOL_ERROR when the response's `content-length` is not
  followed by a body (also 204 and 304); found by the pool's HEAD test. (5 lines in h2.ei: a `head_req` field of `Strm`.)
- `http/multipart` (multipart.ei): `multipart/form-data` request bodies (RFC 7578/2046) as a stream. A pure
  incremental `Parser` (same result for any chunking), a `Form` over a `stream.Reader` (a streamed
  `Request.stream`: `next_part`, `read` in chunks, nothing buffered), and `collect`/`parse_request` (text in
  memory, files in memory up to `max_memory`, then a 0600 temp file under `spill_dir`). Boundary handling
  (quoted, 70 chars, split across reads, boundary-like content, preamble/epilogue), `filename*` (RFC 5987/2231),
  limits (parts, header bytes, part bytes, total bytes, fields) with typed errors mapped to 400/413/415
  problem+json, `safe_filename`/`header_safe`, and a `Builder` writer with a random boundary. Interop tests
  against `curl -F` and Python's email/http stdlib. docs/multipart.md.
- **http/auth, http/jwt, http/csrf** (docs/auth.md): the `Authorization` header (Basic per RFC 7617 with UTF-8 and colons in passwords, Bearer per RFC 6750) with verifiers, constant-time tables and `basic`, `bearer`, `jwt_bearer`, `require_scope` middleware (401 `invalid_token`, 403 `insufficient_scope`, 400 `invalid_request`, the principal, scopes and claims in the request context); JWT/JWS verification and signing (HS256/384/512, RS256/384/512, PS256/384/512, ES256, ES384, EdDSA) with a strict allow-list bound to the key type (no `none`, no algorithm confusion), `kid` key sets and JWKS parsing, `exp`/`nbf`/`iat` with leeway, `iss`/`aud`, size limits; CSRF protection with signed double-submit tokens bound to the session, `Origin`/`Sec-Fetch-Site` checks and a small SameSite cookie helper. Tests include RFC 7515 A.1, jwt.io's HS256 vector, OpenSSL- and python-made tokens.
- `http/limit`: tower-style layers. `limiter`/`concurrency`: a shared in-flight cap (global, per
  route, or per key with `by`) that queues (bounded length and wait, FIFO hand-off) or sheds with
  `503` + `Retry-After` problem+json; `shedder`/`load_shed`: an adaptive (AIMD on latency, queue
  age) cap; `timeout`/`timeouts`: handler timeout answering `504` with counters; `retry`: a client
  helper over `client.fetch`/`fetch_host` with a retry budget, exponential backoff with jitter,
  idempotent-methods-only default and `Retry-After`. Counters via `expose(metrics)`.
- WebSocket: permessage-deflate (RFC 7692) in `http/ws` (new module `http/wsext`): `Options.with_deflate()` /
  `deflate_with(level, min, takeover)` on the server, `ws.dial_with`/`DialOptions` on the client, `Client.recv_message`;
  negotiates `Sec-WebSocket-Extensions` (`*_no_context_takeover`, `client_max_window_bits`), RSV1 on a compressed
  message's first frame, the `00 00 ff ff` tail, context takeover, and caps what a message inflates to at `max_message`
  (a bomb closes with 1009); off by default. WebSocket over HTTP/2 (RFC 8441): `h2.Options.connect_protocol`
  advertises `SETTINGS_ENABLE_CONNECT_PROTOCOL` and `h2.handler` hands an extended CONNECT to the handler, where
  `ws.accept` answers 200 and runs the same `Conn` over the stream's DATA; `ws.dial_h2(h2.Client, ...)` is the client.
  `h2.Conn.open` refuses `:protocol` until the peer advertised the setting. Docs: docs/ws-extensions.md.
- `http/proxyproto`: HAProxy PROXY protocol v1 and v2 at the start of an accepted connection (all address families, TCP/UDP, LOCAL and PROXY, TLVs: ALPN, authority, SSL, unique id, CRC32c checked; strict limits: 107-byte v1 line, 536-byte v2 header by default), a trusted-proxies allow-list (`proxy.Trust`), modes `Required` and `Optional` and refuse-or-ignore for an untrusted sender (a header that is recognised but invalid always drops the connection), a writer (`encode_v1`, `encode_v2`, `connect`), and `server.Config.proxy_protocol` (default `None`) so `Request.peer` and the rate-limit key are the real client. `http/unixsock`: serving and dialling Unix-domain sockets: `listen` (stale socket files removed only when nothing listens, an optional permission mode applied before the socket is reachable, abstract sockets), `connect`/`fetch`/`get` with `Host: localhost` (the Docker Engine API), h2c over a unix socket. docs/ops.md.
- **HTTP/3 building blocks (issue #20): `http/h3frame`, `http/qpack`, `http/h3`.** RFC 9000 varints and RFC 9114 frames
  with an incremental decoder that streams DATA and skips grease frames; QPACK (RFC 9204) with static and dynamic tables,
  encoder and decoder streams and blocked streams (RFC 9204 appendix B reproduced byte for byte, checked against libnghttp3 in
  both directions); and a sans-IO HTTP/3 connection (control stream, SETTINGS, requests, responses, trailers, interim
  responses, GOAWAY, every error code of RFC 9114) that runs over any set of streams, tested Eider to Eider over in-memory
  ones. The QUIC transport itself is not included: it is blocked on header protection primitives in `crypto`, a message-level
  handshake API with `quic_transport_parameters` in eider-tls, and (for quality) UDP ancillary data in `std.net`;
  `docs/h3.md` lists the exact asks.

- **Breaking for code that builds these records by position or calls them as listed:** `server.Config` has one new last field
  (`proxy_protocol`); `ws.Options`, `ws.Client`, `ws.Frame`, `ws.Decoder` and `h2.Options` gained fields (use `ws.options()` and `h2.options()`);
  `ws.Client.send_text` / `send_binary` take `inout self`; `http.ws` now imports `http.h2`.
- **Not included:** the QUIC transport (HTTP/3 above it is), ES512 for JWT, a public suffix list for cookies. See each docs page and issue #20.

## 0.8.0

For Eider 0.8: the version and the `eider` series move to 0.8 with the toolchain; no source changes.

## 0.7.8

- **`http/h2`**: RST_STREAM(NO_ERROR) from a peer that has already sent its whole message no longer fails the stream: what it sent stays
  readable and only our sending stops (RFC 9113 section 8.1). grpc-go sends it right after its trailers; an Eider client calling a Go
  server failed about 1 call in 100 with "the peer reset the stream (NO_ERROR)" when the reset was handled before the response was read.
  Test: `tests/h2_rst_noerror_test.ei`.

## 0.7.7

Needs Eider 0.7.10 or later (`scripts/env.sh` refuses an older toolchain). HTTP/2 (RFC 9113) and HPACK (RFC 7541), for gRPC (eider-http#9). Docs: docs/services.md "HTTP/2". **Off by default for the
server**; nothing changes for a program that does not use it.

- **`http/hpack`**: the encoder and decoder (static and dynamic tables, Huffman, size limits, never-indexed credentials). RFC 7541
  Appendix C vectors pass; checked against libnghttp2's encoder and decoder on random blocks, both directions.
- **`http/h2frame`**: the frame codec with each type's size and stream rules.
- **`http/h2`**: connections, streams, flow control (connection and stream windows, replenished as the application reads), SETTINGS,
  PING, GOAWAY, RST_STREAM, trailers, streaming in both directions at once, as a server (`serve`, `serve_until`, `serve_listener`) and as a
  client (`connect`, `dial`, `Client.fetch`) over any connected duplex (`Wire`: `wire_of_transport`, `wire_of_duplex`, `wire_with_prefix`);
  `accept_server` / `accept_client` for `Upgrade: h2c` on a connection a handler took over (both of Docker's BuildKit shapes); `handler`
  runs an `http.Handler` on HTTP/2. Limits against rapid reset, CONTINUATION floods, SETTINGS/PING/empty-DATA floods, oversized headers and
  slow peers (`h2.Options`).
- **`server.Config.h2`** (None: HTTP/1.1 only, as before) serves HTTP/2 on the HTTP/1.1 listener (prior-knowledge h2c, or ALPN `h2` over https
  with `secure.ServerTls.with_h2()`); `Config.h2_wrap` is a layer around the stream handler, for protocols that take whole streams (gRPC).
  `secure.connect_h2` is the https client; `ClientTls.connector_alpn(name, protocols)`.
- Tested against curl (nghttp2), the Rust `h2` crate as client and as server, and h2spec (147 of 147, strict, on an HTTP/2-only server; 146 of
  147 on a shared port, the invalid-preface test expects GOAWAY); `tests/h2_interop.sh`.
- **Breaking for code that builds records by position:** `server.Config` has two new last fields (`h2`, `h2_wrap`) and `secure.ServerTls` one
  (`h2`); `config()` and `secure.server(...)` fill them with the old behaviour.

## 0.7.6

Needs Eider 0.7.9 or later (`scripts/env.sh` refuses an older toolchain). No code changes.

- **Eider 0.7.7 and 0.7.8 can crash a server built with this library.** A finished task's stack was put in the runtime's stack cache before its unused pages were discarded; another worker could take the stack for a new task in between, and the late discard zeroed that task's live frames (a parked task's wait record, return addresses): intermittent SIGSEGV in programs that start and end many tasks, which a server does. 0.7.8's faster task turnover made it far likelier (eider-http's own `tests/server_test.ei` crashed in 14 of 20 unoptimized runs on 0.7.8 and 5 of 20 on 0.7.7; 0 of 40 on 0.7.9). Fixed in Eider 0.7.9; earlier toolchains can crash.

## 0.7.5

Throughput: on the bench/ hello-world (`GET /users/:id`, keep-alive, 8 CPUs, idle machine) from 33% to 112% (64 connections) and 104% (256) of axum's on the same machine (`bash bench/run.sh`); CPU per request from 47 to 14 µs (axum 13). **Needs Eider 0.7.8 or later** (`fd.wait_ready_or_unpark`, `net.try_send`; eider-lang's CHANGELOG): `scripts/env.sh` refuses an older toolchain with that message. No change to the public API, to the defaults or to what the server accepts and refuses.

- **One registration per wait, one system call per send.** A connection waits for its socket and for the server's stop with `fd.wait_ready_or_unpark` on its own parker (the stop sets a flag and unparks every connection's parker: `server.Live`) instead of `wait_ready2` on the socket and a waker descriptor (two `epoll_ctl` per wait, and a `poll` per request to ask whether the stop had come: now one atomic load). `sock.send_by` sends first and waits for writability only when the send buffer is full (it waited first: a registration and a park for a socket that is nearly always writable).
- **No lock on the per-request path.** The handled-requests counter and the waiting gauge are atomics (`Stats` and `Server.waiting()` read them as before, also after `serve` returns); the `Date` header text is made once per second per connection; the parser, the response writer and the router no longer build a list for each literal they compare or write (`http.eq_ci_s`, `eq_s`, `count_s`, `find_s`, `has_token_s`, `reason_str`: additive), parse a head in one pass (`parse.field_at`) instead of splitting it into lines and then fields, and do nothing for a target or path segment that has nothing to decode; the route's pattern text is made once at registration; `decode_request` is skipped for a request with no `Transfer-Encoding`; the handler call no longer copies the method and the path.
- Every check is as before: the same header-name, value and framing validation (the head parser's errors and their order are unchanged, tests/parse_test and tests/fuzz_test), the same limits, deadlines, 408/413/431 answers and graceful shutdown (tests/server_test).
- **bench/** (new): `hello.ei`, the same routes in axum (`bench/axum`), a keep-alive load generator (`bench/loadgen`, std only) and `bench/run.sh`, which pins the servers and the load generator to different CPUs and prints req/s and the server's CPU time per request, the number to trust on a busy machine. `hello.ei` raises `max_requests` (the default of 1000 makes a connection reconnect every 1000 requests; axum has no such cap).

## 0.7.4

- **https: TLS 1.3 for the server, the client and WebSocket, over eider-tls** (eider-lang#223, acceptance criterion 4 of #29; for Eider 0.7.6). Docs: docs/services.md "TLS".
  - **`http/transport`** (new): `Transport` (a socket and, for https, a `Secure` session), `Acceptor`, `Connector`. Every read, write, wait and close of `http/server`, `http/client` and the `http/ws` client now goes through it; plain connections take the same calls as before (one `match`; the in-process throughput benchmark, 8 keep-alive connections x 6000 requests, is within noise of 0.7.3: 713-776 ms against 721-775 ms for 48,000 requests, best of five rounds, twice) and **it imports no TLS**.
  - **`http/secure`** (new; the only module that imports eider-tls and, through it, crypto). Server: `server_from_files / from_pem / from_der` (PEM or DER chain and key: Ed25519, P-256, P-384, RSA 2048-8192), `with_client_auth_pem(ca, required)`, `with_handshake_timeout` (default 10 s), `with_max_handshakes` (default 128), `acceptor()`, `reload` / `reload_files` (a new certificate for the connections accepted afterwards, without a restart). TLS 1.3 only, ALPN `http/1.1`. Client: `client_system()` (system CA bundle), `client_roots_pem(pem)`, `client_insecure_skip_verify_for_tests()`, `with_identity`, `connect_host`, `connect_url`, `get_url`, `dial_ws` (`wss://`); verification, SNI and host name checks are on; redirects are not followed (the client follows none).
  - **`service.Options.with_tls(acceptor)`**; `serve` and `run` use it through `server.Config.secure`.
  - Slowloris and handshake floods: the handshake runs in the connection's task, bounded by `handshake_timeout` from the moment the connection takes its worker slot and by `max_handshakes` at once; failures close the connection (a TLS port does not answer 503) and are counted (`Stats.tls_failed`, `http_server_tls_handshake_failures_total`). Handlers see `get_ctx("tls")` (cipher suite) and `get_ctx("tls_client_cert")` (leaf DER); `Request.peer` is unchanged. `close_notify` is sent on every close.
  - `ws.dial_conn(conn, target, protocols, dl)` (the handshake over a connected `client.Conn`), `client.connect_bytes(name, port, lim, connector, dl)`, `client.host_header_for`, `Conn.transport()`, `Conn.is_https()`, `Conn.alpn()`.
  - **Breaking for code that builds records by position or reads their fields:** `server.Config` has a new last field `secure`; `server.Stats` a new last field `tls_failed`; `client.Conn` two new last fields `connector` and `sec`; `ws.Client.fd: i32` is now `ws.Client.tr: transport.Transport` (`c.tr.fd` is the descriptor). `service.Options` is unchanged (`with_tls` sets `server.secure`; `with_server` keeps it). `client.Conn.close` still needs only `io`.
  - **Dependencies and grants**: `[deps.tls]` (eider-tls 0.7.1, granted `net io clock fs`) and `[deps.crypto] toolchain = true` (granted `io`). **The minimum must be raised to the eider-tls release that has the toolchain's crypto in its manifest** (main has it, the v0.7.1 tag does not; eider-postgres has the same note); until then `scripts/env.sh` takes eider-tls from `../eider-tls` (or `$EIDER_TLS`) and tests run against it. Eider 0.7.6 or later is required (it ships `packages/crypto`): `scripts/env.sh` says so. **A program that only serves or fetches plain HTTP needs no grant for tls or crypto and no new grant for http**: it never loads them, and the grants per package (eider-lang#60) are only about what http's own modules use, which is unchanged (`net io clock threads`, plus `fs` for `http/service` and `http/profiling` as before). It still fetches eider-tls and resolves crypto (eider-pkg is per package), so it needs Eider 0.7.6.
  - Tests: tests/tls_test.ei (also under TSan) and tests/tls_interop.sh against `openssl s_client`, `curl` and `openssl s_server`, over the PKI in tests/pki (from eider-tls). `scripts/test.sh` runs both.

## 0.7.3

- `service.ei` and the tests use `let mut` instead of the removed `var` (eider-lang#2, Eider 0.7.5; `let mut` is valid in 0.7 too). No change in behaviour.

## 0.7.2

- **`Content-Encoding` with eider-compression** (eider-lang#37; for Eider 0.7.3). `[deps.compression]` (eider-compression 0.7.0, granted `io` and `clock`: its `streams` module names them, see docs/services.md N20) and a new module `http/compress`:
  - **Response compression**, `compress.responses(options, h)`: `Accept-Encoding` negotiated with q-values among gzip and deflate (zstd only after `with_zstd(level)`: eider-compression's encoder has no Huffman literal coding, so its ratio, 3.07 at level 3, is below gzip's 3.72 at similar speed), `Vary: Accept-Encoding`, a 1024-byte floor, an allow-list of media types (`text/*`, JSON, XML, JavaScript, SVG; `with_type`), strong ETags made weak, no double encoding, nothing for HEAD, 1xx/204/205/206/304, `Content-Range`, `Range` requests, `Cache-Control: no-transform`, `compress.never(resp)` or `except(f)`; a body that does not shrink is sent as it is; streamed (chunked) responses are compressed piece by piece (flushed per event for `text/event-stream`); `with_level`.
  - **Request decoding**, `compress.requests(limits, h)`: `Content-Encoding: gzip|x-gzip|deflate|zstd` bodies (buffered or streamed) are decoded under `compression.Limits`; 413 on a bomb (output or ratio), 415 for an unsupported coding or a list of two, 400 for corrupt or truncated data.
  - **The server no longer answers 501 for `Transfer-Encoding: gzip, chunked`** (also deflate, zstd): it decodes before the handler under the route's body limit (`Config.decode_max`, a new last field of `Config`: **breaking for code that builds it by position**); other codings stay 501.
  - **Client**: `Conn.with_decoding(limits)` (off by default; `Conn` has a new last field `decode`, **breaking for code that builds it by position**) sends `Accept-Encoding: gzip, deflate, zstd` and decodes gzip/deflate/zstd responses under the same kind of limits.
  - **`http/static`**: `with_precompressed()` serves `file.gz` siblings to clients that accept gzip (`Options` has a new last field).
  - **`http/service`**: both directions are on by default (`Options` has two new last fields): response compression for the allow-listed types, and request decoding up to the server's `limits.max_body`. Decision: request decoding is on because hard limits bound it and a handler could not use the raw bytes anyway; response compression is on because a production service is expected to compress and the allow-list excludes already-compressed types. The risk is BREACH (a body mixing a secret with reflected input), documented in http/compress and docs/services.md; `no_compression()`, `compress.never(resp)` and `except(f)` are the exits, `no_request_decoding()` and `with_request_decoding(n)` the others. HEAD responses are passed through without a coding (their `Content-Length` is the identity one). Rate limiting, proxies and the other layers are unchanged.

- **Logging is eider-logging, not `std/log`** (eider-lang#216, for Eider 0.7.3): `Config.log`, `Options.with_logger`, `middleware.access_log_with`, `middleware.recover`, `trace.log_sink` take a `logging.Logger`; `import logging` replaces `import std.log`. eider.toml has a `[deps.logging]` table (granted `io` and `clock`), so a package that builds a `Logger` for http depends on eider-logging too. The access record carries the logger's context fields (`Logger.with_context`) as well as its base fields.

## 0.7.1

For Eider 0.7 (`eider = "0.7"`).

- **A trap in a handler is a 500** (eider-lang#54): `http/server` runs every handler (and the
  producer of a streamed response) under `task.catch`: the client gets the standard `500 Internal
  Server Error` and nothing of the trap, the trap is logged (`Config.log`, a `std/log` Logger,
  error level to stderr by default; `None` turns it off), `Stats.traps` counts it, the connection
  is closed after the response, and the server carries on. `middleware.recover(lg, h)` does the
  same inside the access log and `metrics.wrap` so they record the 500; `middleware.timeout` answers a
  trapped handler 500 at once (it was 503 at the deadline). **Breaking for code that builds the
  records by position:** `Config` has a new last field (`log`) and `Stats` has `traps`.

- **`http/proxy`: the client address behind a proxy, with nothing trusted by default** (eider-http#3).
  `proxy.trust_none().allow("10.0.0.0/8")` lists the proxies (CIDR ranges; `/0` is refused;
  `allow_unix()` for unix-socket proxies); `proxy.middleware(trust, h)` then sets `Request.peer`
  to the client from `X-Forwarded-For` (or `Forwarded` after `use_forwarded()`; only the one
  header named is read) when the connection is from such a proxy, and puts the proxy in the
  request context as `proxy_peer`. The list is walked from the right, skipping trusted proxies; it
  is bounded (2 KiB, 16 elements) and strict (anything but an IP literal that the walk reads makes
  the header ignored); addresses are canonical.
- **`http/ratelimit`** (eider-http#3): `ratelimit.new(requests, per, burst)`, `middleware(lim, h)`
  (429 with `Retry-After`), keyed by client address (IPv6 by /64) or `by(f)`, `except(f)`, a table
  bounded by `with_max_keys`, `allow_at` for tests.
  Not done (eider-http#3): `X-Forwarded-Proto` / `-Host` (the scheme and host of the original
  request), the PROXY protocol, a rate limit shared between processes. Per-route limits: wrap
  that route's handler in its own limiter.

- **Observability** (eider-http#5, the criteria left open): `Metrics.add_source(f)` with
  `metrics.counter_text` / `gauge_text` puts other components on `/metrics`; `Server.expose(m)`
  adds the server's counters (connections, rejected, handled, bad, timeouts, handler traps, the
  waiting gauge), `Limiter.expose(m)` the rate limiter's; `Server.stats()` and `waiting()` read them
  live (`Server` has a new last field, `sh`: **breaking** for code that builds it by position, which
  only `listen` should). `Metrics` has a new last field (`sources`), likewise. Tracing (`traceparent`) and
  metrics by route/operation were done in 0.5.0; the sampling profiler for services is
  `http/profiling` (eider-profiler reads its files), now tested in both a plain and a `--profile`
  build. `profiling.is_local` accepts IP literals only (it took any text starting with `127.`).

- **Production defaults** (eider-http#6): `http/health` (`/healthz`, `/readyz` with named checks,
  `drain()`), `http/service`: `service.options()`, `service.handler(router, o)` (request ids,
  trusted-proxy peer, access log, metrics, problem+json, rate limit, trap containment, probes,
  `/metrics`, opt-in profiling) and `service.serve` / `service.run` (drain on SIGTERM: readiness
  503, `drain_delay`, graceful stop). Rate limiting is on by default (1000/s, burst 2000 per
  address); nothing is trusted in forwarded headers until `with_trust`.
  Not done (eider-http#6): the pprof-compatible profile export. It needs a converter from the
  profile file (JSON lines, docs/runtime.md "Profile format") to pprof's `profile.proto`; that
  belongs in eider-profiler (`eider-profiler pprof`), after which `/debug/pprof/profile` here is a
  few lines. `service.run`'s signal path (`std/service.cancel_on_term`) has no test of its own;
  `serve` with a token is tested.

- **`http/static`** (eider-http#7): `static.mount(inout router, "/assets", "web/dist", static.options())`
  or `static.dir(root, opts).handler("path")` for a `/*path` route. Media types by extension
  (`application/wasm` included), a strong `ETag` and `If-None-Match` (304), `Cache-Control`
  `immutable` for content-hashed file names and `no-cache` for the rest, `index.html` for directories
  (never a listing; `/dir` redirects to `/dir/`), an optional SPA fallback (`with_spa`), dot files
  never served (`with_well_known` for `.well-known`), and path checks after decoding: no empty, `.`,
  `..`, dot, control, `\\`, NUL or non-UTF-8 segments, and the canonical path must be inside the
  canonical root (symlinks out are 404). The only module here that uses `fs` besides profiling.
  Not done (eider-http#7): `Last-Modified` and `Range` (std/fs has no file times, sizes or partial
  reads), streaming large files (files are read whole, 16 MiB by default), precompressed
  (`.gz`/`.br`) variants.

- **The client takes a host name with a deadline** (eider-lang#59, with Eider 0.7.1's
  `net.lookup_by`): `client.connect_host(name, port, dl)`, `connect_host_with`, `fetch_host`, `get_host`,
  `post_host`, `client.resolve`, `client.valid_host`. Names are resolved before the deadline, address literals
  never reach the resolver, the addresses are tried in turn (each with an equal share of the
  remaining time), a `Conn` made from a name resolves again to reconnect, `Host` is the name, and
  names that could not be hosts are refused before any lookup. **Breaking for code that builds a `Conn`
  by position:** it has two new last fields (`name`, `port`). `ws.dial` still takes an address.
  Not done: happy-eyeballs (parallel attempts), a resolver cache, `ws.dial` by name.

## 0.7.0

For Eider 0.7 (`eider = "0.7"`). Requires eider-json 0.7.0. Nothing else changed.

## 0.6.0

For Eider 0.6 (`eider = "0.6"`).

- **`http/server` serves a task per connection** (eider-lang#14, decision C830): `serve` keeps its
  signature and its behaviour (deadlines, back-pressure with `queue` and 503, graceful shutdown,
  lingering close). A connection waits for its socket and the stop signal with one
  `fd.wait_ready2` and parks, so there is no thread and no poller per connection; the default
  `Config.workers` is now 10,000 connections served at once (it was 16 threads), `queue` stays 64.
  A handler that computes for long without waiting occupies a scheduler thread. Needs Eider 0.6. Requires eider-json 0.6.0.

## 0.5.0

For Eider 0.5 (`eider = "0.5"`). Requires eider-json 0.5.0.

**Breaking:** `Request` and `Response` have a new last field (`stream`), `Msg` has `streaming` and `Config` has `plan`: code that builds these records by position must be updated (build them with field names). Without a plan or a stream, parsing and responses behave as before. eider-http#5 (tracing) is partly done and stays open.

- `http/testing` (eider-lang#30): an in-process test client, `testing.client(handler)` with `get`,
  `post`, `put`, `delete`, `post_json`, `send`, default headers (`with_header`) and a peer address
  (`from_peer`); no socket or thread. Requests are validated as `write_request` does and the
  handler's response is serialized with `write_response`, so a response the server would refuse to
  send fails the test. `testing.text`, `header`, `is` read the response.

- `middleware.access_log_with(logger, h)`, `access_fields` and `access_line`: the access record
  through a `std/log` Logger (typed fields, the logger's level and base fields) (eider-http#8).
  `access_log(out, h)` is unchanged.

- http/trace (eider-http#5): W3C `traceparent` propagation (`wrap`, `inject`, `parse`), request spans
  to a sink (`log_sink`, `collect`), `trace_id` in access records; the router sets the matched route
  in the request and response context; `metrics.by_route`: `route` label on the counters and one
  histogram per route (`observe_route`; the label is the pattern, or the `operation` context an
  OpenAPI layer sets). Without `by_route` the exposition is unchanged.

- Streaming bodies and per-route limits before the body (eider-http#2): `http.Plan` / `Planner`
  (`Config.plan`, `Router.route_with`, `Router.planner`, `Parser.set_plan`); `Request.stream`, an
  `http.Body` that is a `stream.Reader`; `Response.stream`, chunked responses from a producer
  (`http.Stream`, `Duplex`). **Breaking for code that builds the records by position:**
  `Request` and `Response` have a new last field (`stream`), `Msg` has `streaming`, `Config` has
  `plan`, the parser has the `body_next` side. Parsing and responses without a plan are unchanged.

- WebSockets and server-sent events (eider-http#4): `http/ws` (handshake, framing, close handshake and
  limits, pure SHA-1, `dial` client) and `http/sse`, on `Response.stream`. `write_request` keeps a
  `Connection: Upgrade` header on upgrade requests.

## 0.4.0

For Eider 0.4 (`eider = "0.4"`). Requires eider-json 0.4.0. Nothing else changed.

## 0.3.0

For Eider 0.3 (`eider = "0.3"`): every plain string literal interpolates (eider-lang U29), so
the literals with braces here are raw strings or have their braces doubled. Requires eider-json 0.3.0. Nothing else changed.

With eider-lang's automatic grants (#135, #141) a depender's grant covers every module of this
package: `clock, fs, io, net, threads` (`fs` for `http.profiling`).

## 0.2.0

For Eider 0.2 (`eider = "0.2"`): eider-lang's 0.2 builds programs only through LLVM (clang
17 or newer; U23) and bootstraps the compiler from a WebAssembly seed (seed/eiderc.wasm; U24).
scripts/env.sh recognises such a checkout (seed/eiderc.wasm, or seed/eiderc.c before).
Nothing else changed.

## 0.1.3

The scripts find the Eider toolchain through `eider` (eider-lang#133) instead of a fixed
eider-lang checkout: scripts/env.sh takes `$EIDER_TOOLCHAIN` (a toolchain directory or an
eider-lang checkout; eider-lang's scripts/check-tools.sh sets it to its checkout), else the
toolchain `eider toolchain show --json` names for this repository's `eider = "0.1"` (the
newest installed 0.1 release), else stops with exit 2 and says to install `eider`
(install.sh). eiderc and eider-pkg run through `eider` with that toolchain (`eider eiderc`,
`eider eider-pkg`), or directly when `eider` is not on the PATH. `EIDER_ROOT` and
`EIDER_LANG` no longer choose the toolchain, and `../eider-lang` is no longer the default.
The pinned `.vendor/<name>` fallback for a dependency applies when the toolchain is an
eider-lang checkout. Tested with the released Eider 0.1.0 and with eider-lang main. No
change to the library's code.

## 0.1.2

scripts/env.sh takes a dependency that has no `EIDER_<NAME>` and no sibling checkout from the
toolchain's pinned release in `$EIDER_ROOT/.vendor/<name>` when eider-lang's `vendor.lock`
pins it (its `scripts/vendor.sh fetch <name>` fetches and hash-checks it on first use), else
from its repository. The toolchain's old `vendor/` is no longer looked at (eider-lang #130 and
#124; no backwards compatibility). No change to the library's code.

Needs an Eider 0.1 toolchain; the pinned copy needs one with `vendor.lock` (eider-lang #122),
and without one a dependency comes from a sibling checkout or the network.

## 0.1.1

Imports in the dotted form (eider-lang C8.26, issue #91): `import std.net`, `import json`,
and this package's own modules by its name (`import http`, `import http.parse` instead of
`import "http.ei"`, `import "../parse.ei"`), in the code, the tests, the README,
docs/services.md and the program scripts/build.sh generates to check every module.

Needs an Eider 0.1 toolchain whose compiler knows dotted imports (the eider-lang commit after
the next seed); an older 0.1 compiler stops at the first dotted import (E0001).

Also since 0.1.0: server, metrics and access_log change their shared state in place with
`sync.Lock.modify` (eider-lang C320, issue #90), so this release also needs a std with
`Lock.modify`.

## 0.1.0

The first release as a repository of its own, for Eider 0.1. The code is eider-lang's
`packages/http` as of the split (its history is kept), without JSON-RPC:

- Moved out: `http/jsonrpc` is eider-rpc's `rpc/jsonrpc` (with its test); the examples
  went with the frameworks that use them (examples/kvstore to eider-rpc, examples/todo to
  eider-openapi); docs/services.md came along without the JSON-RPC parts.
- json is a git dependency (eider-json 0.1.0); the fuzz test carries its PRNG
  (tests/rng.ei) instead of depending on eider-lang's packages/fuzz.
- `VERSION`, `eider = "0.1"`, `scripts/build.sh` and `scripts/test.sh` against an eider-lang
  checkout (`EIDER_ROOT`), refusing a toolchain of another MAJOR.MINOR, with
  `EIDER_PKG_OVERRIDE` set for sibling checkouts (scripts/env.sh).
- `scripts/version.sh` (`check`, `sync`): eider.toml agrees with VERSION; eider-lang's
  `scripts/version.sh check-siblings` and `bump` drive it.
