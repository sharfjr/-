# Legacy alpha snapshot — HTTP

Source: https://protocol-explorer-alpha.vercel.app/
Retrieved through the URL-reading channel on 2026-12-13 after Playwright returned ERR_CONNECTION_CLOSED.
Formatting below preserves the returned readable text, not the DOM.

Protocol Explorer · Learn how the internet works

Client 192.168.1.10
DNS Resolver 8.8.8.8
Web Server 203.0.113.10

HTTP — ACTIVE
Hypertext Transfer Protocol

HTTP is the protocol of the web: a client asks for a resource, such as an HTML page, and the server answers with a status code, headers and usually a body. Every exchange is one request and one response, written as readable text in HTTP/1.1.

LAYER Application (Layer 7)
DEFAULT PORT 80 (HTTPS: 443)
TRANSPORT TCP
DATA FORMAT Text (headers + optional body)
COMMON METHODS GET, POST, PUT, DELETE, HEAD
DEFINED IN RFC 9110, RFC 9112

PACKET FLOW

| NO. | TIME | SOURCE | DESTINATION | PROTOCOL | INFO | SIZE |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.000s | 192.168.1.10 | 8.8.8.8 | DNS | Standard query A www.example.com | 75 B |
| 2 | 0.012s | 8.8.8.8 | 192.168.1.10 | DNS | Standard query response A 203.0.113.10 | 91 B |
| 3 | 0.024s | 192.168.1.10 | 203.0.113.10 | TCP | 52344 → 80 [SYN] Seq=0 | 66 B |
| 4 | 0.041s | 203.0.113.10 | 192.168.1.10 | TCP | 80 → 52344 [SYN, ACK] Seq=0 Ack=1 | 66 B |
| 5 | 0.058s | 192.168.1.10 | 203.0.113.10 | TCP | 52344 → 80 [ACK] Seq=1 Ack=1 | 60 B |
| 6 | 0.058s | 192.168.1.10 | 203.0.113.10 | HTTP | GET / HTTP/1.1 | 484 B |
| 7 | 0.076s | 203.0.113.10 | 192.168.1.10 | HTTP | HTTP/1.1 200 OK (text/html), 9 segments | 12.8 KB |

Note: the alpha snapshot and the current official-domain simulation may show different illustrative sizes and packet segmentation. They are teaching examples, not measurements.
