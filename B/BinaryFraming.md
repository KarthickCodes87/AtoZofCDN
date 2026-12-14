<html>
HTTP/2 replaced plain-text formatting with a binary framing layer. HTTP/2 keeps HTTP's high-level semantics (methods, status codes, headers, and URIs) and replaced the  wire format with a binary framing layer (defined in RFC 7540). That is, Instead of sending messages as ASCII text strings over the wire, HTTP/2 breaks every message into small, typed frames that carry explicit length, type, flag, and stream identifier metadata.

<table>
  <caption>HTTP1.1 vs HTTP2</caption>
  <thead>
      <tr>
        <th>Dimension</th>
        <th>HTTP1.1</th>
        <th>HTTP2</th>
      </tr>
  </thead>
  <tbody>
      <tr>
        <td>encoding</td>
        <td>ASCII text with human-readable headers and delimiters (\r\n)</td>
        <td>Fixed-structure binary frames; every frame has a 9-octet header followed by payload bytes</td>
      </tr>
      <tr>
        <td>Message boundaries</td>
        <td>Determined by scanning text delimiters, Content-Length headers, or Transfer-Encoding: chunked markers.</td>
        <td>Explicitly given by the frame's Length field and flags (such as END_STREAM and END_HEADERS).</td>
      </tr>
  </tbody>
</table>

This involves 
- splitting messages into smaller binary frames for multiplexing and lower parsing overhead.

- In essence, True multiplexing (sending multiple requests and responses concurrently and interleaving their pieces over a single TCP connection) becomes practical and deterministic because of binary framing.

- Elimination of HTTP-layer head-of-line blocking: In HTTP/1.1 (with or without pipelining), a slow response or large payload early in the queue stalls subsequent responses on that connection. With binary frames, a large image or slow API response can yield the wire between frames so smaller, higher-priority assets (like CSS, JS, or small API payloads) make progress in parallel.

- Multiplexing lets clients reuse a single persistent TCP/TLS connection across many concurrent requests, cutting TCP handshakes, TLS negotiations, and TCP slow-start penalties.

- Note that, Multiplexing solves HTTP-level blocking above TCP, not packet loss at TCP.


<B>Within a CDN environment:</B>
- Binary framing enables HPACK header compression and long-lived multiplexed streams, which cuts header bytes and TLS/TCP handshakes—saving CPU on crypto and compression
- Because HTTP/2 connections stay open longer to serve multiplexed streams, an edge PoP with many sporadic or mobile clients can hold more concurrent idle sockets in RAM/kernel tables—requiring tuning of idle timeouts and connection limits so memory COGS does not creep up


</html>
