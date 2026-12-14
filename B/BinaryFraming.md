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
  </tbody>
</table>

Wire encoding	ASCII text with human-readable headers and delimiters (\r\n, blank lines, chunk sizes in hex).	Fixed-structure binary frames; every frame has a 9-octet header (3-byte length, 1-byte type, 1-byte flags, 4-byte stream ID) followed by payload bytes.


This involves 
- splitting messages into smaller binary frames for multiplexing and lower parsing overhead.
</html>
