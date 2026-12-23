# The high-level client (`http/pool`)

`http/client` is one connection to one address, and `Conn.request` follows nothing. `http/pool` is what a program that
calls services wants on top of it: a pool of keep-alive connections per authority, HTTP/2 multiplexing when the server
picks `h2`, redirects, a cookie jar, a base URL, default headers, a deadline per call and gzip.

```
import http.pool
import http.cookiejar

let c = pool.new()                                            // http:// only; pool.system() or .with_tls(..) for https
    .with_base("http://127.0.0.1:8080/api/".bytes())
    .with_header("Accept", "application/json".bytes())
    .with_cookies(cookiejar.new())
    .with_timeout(time.seconds(10))
let r = c.get("users/7".bytes())                              // Result[http.Response, String]
let r2 = c.send(pool.call("POST", "/login".bytes()).with_body("application/json", body).with_timeout(time.seconds(2)))
```

A `Client` is cheap to copy and all its copies share one pool (state is behind `sync.Lock`s); hand a copy to every task.
`Ok(response)` is any status; `Err(text)` is for what could not be done: a URL, a connection, a deadline, a response that
does not parse, a refused or endless redirect.

## Connections

- The pool is per authority (`scheme://host:port`). A call takes the newest idle HTTP/1.1 connection of its authority or opens a
  new one: the number of connections follows the calls in flight. `with_max_idle_per_host(n)` (8; 0 keeps none) is the number
  kept idle, `with_idle_timeout(d)` (90 s) how long. Expired ones are closed when the pool is next used; nothing runs in the background.
- A connection goes back only when the response was read to the end and neither side asked to close: `Connection: close` (also
  from a server that ends a connection after `max_requests`) and an HTTP/1.0 response without keep-alive close it.
- An idle connection is checked before it is used. One that the server closed, or that has bytes nobody asked for, is dropped
  (`Stats.reused` does not count it). A call that fails on a pooled connection before any response, because the server closed
  it in the same moment, is sent once more on a new connection when its method is idempotent (GET, HEAD, PUT, DELETE, OPTIONS,
  TRACE); a POST is not.
- `https`: the client offers ALPN `h2` and `http/1.1`. When the server picks `h2` the authority has one connection and
  every call is a stream on it (`Stats.h2_conns`), up to the server's `max_streams` at once; the others wait for a slot. A
  connection that ended (GOAWAY, an error, the idle limit of `with_idle_timeout`) is replaced by the next call. The first
  calls to an https authority whose protocol is not yet known wait for one another's handshake (one task dials at a time) so that
  a burst ends up on one h2 connection; after that nothing is serialized. `with_h2(false)` offers `http/1.1` only.
  `with_h2_options(..)` sets the windows and limits of the h2 connections.
- Trust: `pool.system()` reads the CA bundle of the operating system (needs `fs`); `with_tls(secure.client_roots_pem(..))` trusts
  exactly your roots; without either, an https URL is an `Err`. The certificate and the host name are verified (`http/secure`).
  Plain `http://` is HTTP/1.1 only: there is no h2c prior knowledge.
- `send` reads a response whole, up to `limits.max_body` (16 MiB); see "Streaming responses". Not here: proxies, a limit on the total number
  of connections per host (a burst of N calls opens N connections), `Retry-After`, a DNS cache (a name is resolved per new
  connection).

## Streaming responses

`open` is `send` that returns when the final response's head is there:

```
let o = c.open(pool.call("GET", url))?       // o.head: status and headers
let mut body = o.body
while true {
    let piece = body.read(65536)?            // empty at the end
    if piece.len() == 0 { break }
    ...
}
```

- Nothing is read from the network until it is asked for, so a slow reader slows the server down (TCP, or the h2 window);
  what is buffered is bounded by one read (HTTP/1.1) or the stream window (h2). `limits.max_body` does not apply.
- The call's timeout covers everything up to the head, then each read by itself (`read_by` may set an earlier deadline). A
  `TimedOut` leaves the body readable; another error ends it. A cut body is an error, except for an HTTP/1 response over
  plain http with neither Content-Length nor chunking, which ends where the server closes.
- Read the body to its end or `close` it: until then it holds its connection (HTTP/1.1) or stream (h2). Closing early
  closes the HTTP/1.1 connection and resets the h2 stream.
- Redirects, cookies and the retry of a dead pooled connection work as in `send`. No `Accept-Encoding` is added and
  nothing is decoded. Trailers are not reported.

## Streaming requests

`Call.with_source` gives a call a body that is read while it is sent, with `send` and with `open`:

```
let r = c.send(pool.call("PUT", url).with_source("application/zip", pool.file_source("big.zip".bytes())?))
```

- `pool.file_source(path)`, `pool.bytes_source(b)`, `pool.once_source(body, size)` for a body that can be read only once, or a
  `pool.Source` of your own: `size`, and `open`, which starts the body from its beginning. `open` is called for each time the body is sent: again
  after a 307 or 308 redirect, and when a dead pooled connection is replaced. A body read once can't be sent again: the call fails.
- With a `size` the request has a `Content-Length`, and a body that comes to more or less fails the call. Without one it goes out
  chunked over HTTP/1.1.
- The call's timeout then holds for each piece of the body, for connecting and for the response, not for the call as a whole.
- A server that answers before it has the whole body (a 413, say) is sent no more of it; its response is returned, and an HTTP/1.1
  connection is closed after that. A 1xx response stops nothing. `Expect: 100-continue` is not sent.

## Redirects

`with_max_redirects(n)` (10; per call: `Call.with_max_redirects`; 0 returns the 3xx as it is).

| status | next request |
|---|---|
| 301, 302 | GET and no body when the method was POST; the same method and body otherwise |
| 303 | GET and no body, unless the method was HEAD |
| 307, 308 | the same method and body |
| 300, 304, others, or no `Location` | the response is returned as it is |

When the method turns into GET, the `Content-*` headers go with the body. `Location` is resolved against the URL it came from (RFC
3986: absolute, `//host/p`, `/p`, `?q`, `p`, `../p`, dot segments removed; a fragment is dropped); any scheme but http(s) is an
`Err`. When the target is another origin (scheme, host or port differ), `Authorization`, `Proxy-Authorization`, `Cookie` and `Host`
are dropped from that hop on, whether the call or the client's defaults set them; the jar picks its cookies again for each URL.
A redirect from `https` to `http` is an `Err` unless `with_allow_downgrade(true)` (the other direction is followed). More redirects
than the limit, a loop included, is an `Err` ("too many redirects"). The returned response has the context values `url` (the
final URL) and `redirects` (how many were followed): `resp.get_ctx("url")`.

## URLs, headers, deadline, decoding

- `with_base(url)` makes a relative call URL resolve against it the way a browser resolves a link: `users/7` goes below the base
  path (which should end in `/`), `/users/7` replaces it. A relative URL with no base, or a bad base, is an `Err`.
- `with_header(name, value)` on the client is sent with every call unless the call has a header of the same name;
  `Call.with_header` adds one. Headers are checked as the HTTP/1.1 writer does (no line breaks), also for h2.
- One deadline covers a call, redirects, connecting and TLS included: the client's `with_timeout` (30 s) or the call's.
- Compressed responses are decoded (gzip, deflate, zstd) with an `Accept-Encoding` sent when the call set none, within
  `compression.limits()`; `with_decoding(None)` leaves them as they came.
- `Stats` (`c.stats()`): `requests` (one per hop), `opened`, `reused`, `redirects`, `idle`, `h2_conns`.
- `c.close()` closes the idle and h2 connections; the client keeps working afterwards. It is not required: when the last copy of
  a client goes (an opened response's body holds one), its idle and h2 connections are closed too.
- Response `version` is 10 or 11 over HTTP/1.x and 20 over h2.

A response that goes on for as long as the server likes (a log tail, server-sent events) is stopped from another task with a
`Cancel`:

```
let stop = pool.canceller()
let o = c.open_cancellable(pool.call("GET", url), stop)?
// in the reading task: read until Err with kind NotConnected
// in any task: stop.cancel()
```

A read that is waiting returns within `CANCEL_STEP_MS` (100 ms) and the reading task gives up the connection (HTTP/1.1) or
resets the stream (h2). The wait for the response's head is not interrupted. Without it, `close` is for the reading task only
and waits for a read to return.

## Cookies

With `with_cookies(jar)` every response's `Set-Cookie` headers go to the jar and every request gets the jar's `Cookie` header (added
to a `Cookie` header the call sets itself). Rules and limits of the jar: [cookie.md](cookie.md).

## Tests

`tests/pool_test.ei` (plain http: reuse counted by the server's accepted connections, `Connection: close`, the idle limits on
both sides, a pooled connection the server closed, a pooled connection that dies under a GET and under a POST, eight calls that
wait for each other, redirect statuses, chains, loops and limits, credentials across origins, cookies, base URL, default
headers, deadlines, gzip) and `tests/pool_tls_test.ei` (https: h2 multiplexing with calls that wait for each other, bodies, HEAD,
body limit, redirects and cookies over h2, replacement of the h2 connection, HTTP/1.1 over TLS, `with_h2(false)`, verification
failures, the https to http downgrade). `tests/pool_stream_test.ei` covers `open`: every framing whole, cut and malformed
from a raw server, a read that times out, and large bodies, early close and reuse over HTTP/1.1 and h2.
