# What can a packet capture reveal about HTTPS?

I served the same page over HTTP and HTTPS on a local Windows machine. Wireshark showed the full HTTP request, including the query string. In the HTTPS trace, the hostname was still visible, but the path and query were encrypted.

## Capture comparison

| Observation | HTTP | HTTPS with TLS 1.2 |
| --- | --- | --- |
| Hostname | Visible in the Host header | Visible in the ClientHello SNI extension |
| Request target | `/index.html?capture=1` | Encrypted application data |
| Server certificate | No TLS exchange | Visible in the full handshake |
| Packet timing and size | Visible | Visible |

## How I compared the traces

I used Python’s HTTP server for the plaintext baseline and OpenSSL for the TLS endpoint. I selected TLS 1.2 and disabled session tickets to make a full certificate exchange easier to observe. In Wireshark, I separated the TCP connection setup from the TLS negotiation before comparing the application data.

The version choice matters. A TLS 1.3 trace would hide the certificate message from a passive observer. Whether the real hostname is exposed also depends on the use of Encrypted Client Hello.

**Tools** · Wireshark, OpenSSL, Python, Windows

---

Yuchen Wang · Security & Privacy Lab 1 · University of Chicago · Summer 2026  
[Course assignment](https://noise-lab.net/security-course/assignments/pki/) · This project summary was adapted from my lab report with AI assistance. The original submission remains private.

**Other labs** · [OAuth 2.0](https://github.com/wyuchen1217/oauth-drive-api) · [DNS privacy](https://github.com/wyuchen1217/dns-over-https-privacy) · [Content ID](https://github.com/wyuchen1217/youtube-content-id-study)
