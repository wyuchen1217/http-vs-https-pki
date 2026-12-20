# PKI Lab — Yuchen Wang

## 1. Web Server Setup

I hosted both the HTTP and HTTPS versions of the site locally without writing a custom `server.py` file. The browser acted as the client, and the servers ran on the same Windows computer.

### HTTP server

I opened PowerShell in the directory containing `index.html` and started Python's built-in HTTP server with:

```powershell
py -m http.server 8000 --bind 127.0.0.1
```

The `--bind 127.0.0.1` option restricted the server to the IPv4 loopback interface, so it was reachable only from the local machine. I accessed the page at:

```text
http://localhost:8000/index.html?capture=1
```

I captured the connection in Wireshark using the loopback capture adapter. The main display filter was:

```text
tcp.port == 8000
```

The HTTP capture was saved as:

```text
http.pcap
```

### HTTPS server

I generated a self-signed certificate for `localhost`, added it to the local Windows trust store, and used OpenSSL's built-in TLS test server instead of a custom Python server.

PowerShell did not initially recognize the `openssl` command because OpenSSL was not in the Windows `PATH`. I therefore launched the OpenSSL executable supplied with Git for Windows and ran the following server command:

```bash
openssl s_server -accept 127.0.0.1:8443 \
  -cert localhost-cert.pem \
  -key localhost-key.pem \
  -WWW \
  -tls1_2 \
  -no_ticket
```

The `-tls1_2` option forced a TLS 1.2 handshake so the server Certificate message would be visible in Wireshark. The `-no_ticket` option reduced the chance that the browser would resume an earlier TLS session instead of performing a complete handshake.

The server listened on the IPv4 loopback address at TCP port `8443`. I accessed it using the hostname rather than the numeric IP address:

```text
https://localhost:8443/index.html
```

Using `localhost` was important because it allowed the browser to include the hostname in the TLS Server Name Indication (SNI) extension.

I captured the HTTPS connection using the loopback adapter and filtered it with:

```text
tcp.port == 8443
```

The HTTPS capture was saved as:

```text
https.pcap
```

During the lab I made an initial HTTPS capture to inspect the ClientHello and ServerHello, and then made a fresh forced-TLS-1.2 capture to obtain a complete visible Certificate message. Packet numbering changed between these captures because each capture began at a different time.

## 2. Why HTTP Is Insecure

HTTP sends its application-layer request and response data without encryption. An observer who can capture the traffic can read the requested resource, HTTP headers, and response body directly.

### HTTP request evidence

Packet 4 contains the HTTP request:

```text
Packet 4
GET /index.html?capture=1 HTTP/1.1
Host: localhost:8000
```

These selected fields are sufficient to identify the exact requested resource and the destination virtual host. The request line exposes:

```text
/index.html?capture=1
```

Therefore, an eavesdropper does not merely learn that the client contacted a web server. The eavesdropper also learns the path and query string requested by the browser. Other browser headers were also carried in the same plaintext HTTP request, but the two fields above provide the clearest packet-level evidence.

### HTTP response evidence

Packet 11 contains the server response:

```text
Packet 11
HTTP/1.0 200 OK
Content-Type: text/html
```

The response body was readable in the reassembled HTTP stream. It included the following lines from my test page:

```html
<h1>PKI Lab Test Page</h1>
<p>This sentence should be visible in the HTTP packet capture.</p>
<p>Student: Yuchen Wang</p>
```

This is direct evidence that HTTP does not protect confidentiality. A packet sniffer can reconstruct the TCP stream and recover both sides of the exchange. In a more sensitive application, the same weakness could expose search terms, form submissions, session cookies, authentication headers, personal data, or downloaded content.

HTTP also does not provide the server-authentication and record-integrity guarantees supplied by TLS. An on-path attacker may be able not only to read the communication, but also to modify plaintext requests or responses without the browser detecting the modification through TLS authentication.

## 3. HTTPS Upgrade

### Certificate generation

I created a self-signed X.509 certificate and private key for `localhost` with OpenSSL:

```powershell
openssl req `
  -x509 `
  -newkey rsa:2048 `
  -sha256 `
  -days 30 `
  -noenc `
  -keyout localhost-key.pem `
  -out localhost-cert.pem `
  -subj "/CN=localhost" `
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" `
  -addext "basicConstraints=critical,CA:TRUE" `
  -addext "keyUsage=critical,digitalSignature,keyEncipherment,keyCertSign" `
  -addext "extendedKeyUsage=serverAuth"
```

The important outputs were:

```text
localhost-cert.pem  — the public certificate
localhost-key.pem   — the corresponding private key
```

The Subject Alternative Name extension contained both:

```text
DNS:localhost
IP Address:127.0.0.1
```

I converted the certificate to DER format for Windows:

```powershell
openssl x509 `
  -in localhost-cert.pem `
  -outform DER `
  -out localhost-cert.cer
```

I then added the certificate to the current user's trusted root certificate store:

```powershell
Import-Certificate `
  -FilePath .\localhost-cert.cer `
  -CertStoreLocation Cert:\CurrentUser\Root
```

After importing the certificate and restarting the browser, the browser could treat this specific locally generated certificate as trusted. The private key remained on the server side and should not be committed to the course repository.

### Why a public CA will not issue this certificate

A publicly trusted certificate authority must validate control of every DNS name or IP address included in a certificate. `localhost` is a special local name that always refers to the requesting computer; it is not a globally unique public DNS name that one person or organization can exclusively control. Similarly, `127.0.0.1` belongs to the reserved IPv4 loopback range rather than to a publicly reachable server.

The CA/Browser Forum Baseline Requirements prohibit publicly trusted certificate authorities from issuing ordinary public server certificates containing internal names or reserved IP addresses. A self-signed certificate combined with a local trust-store entry is therefore appropriate for this isolated lab, but it would not establish public Internet trust.

## 4. HTTP vs. HTTPS Comparison

The two captures demonstrate the main confidentiality difference between HTTP and HTTPS.

| Observation | HTTP capture | HTTPS capture |
|---|---|---|
| Requested path | Readable as `/index.html?capture=1` | Protected inside encrypted TLS application data |
| HTTP headers | Readable in Follow HTTP Stream | Not readable without the session keys |
| HTML response body | Readable as plaintext | Not readable in the ordinary packet capture |
| TCP/IP metadata | Visible | Still visible |
| Server hostname | Visible in the HTTP `Host` header | Still visible in the TLS ClientHello SNI in this capture |
| Integrity/authentication | No TLS protection | TLS authenticates the server certificate and protects record integrity |

### Readable HTTP payload

The HTTP capture exposes application data such as:

```text
Packet 4: GET /index.html?capture=1 HTTP/1.1
Packet 11: HTTP/1.0 200 OK (text/html)
Body: <p>This sentence should be visible in the HTTP packet capture.</p>
```

### Encrypted HTTPS payload

After the TLS handshake, Wireshark displayed the protected request and response records as TLS Application Data rather than as readable HTTP:

```text
TLSv1.2 Record Layer: Application Data Protocol: http-over-tls
Content Type: Application Data (23)
```

The Application Data records followed the handshake records in the HTTPS flow. Wireshark showed that encrypted bytes were exchanged, but it did not reveal the HTTP request line, HTTP headers, or HTML body. In particular, the plaintext sentence visible in the HTTP stream did not appear as readable text in the ordinary HTTPS packet details.

This is because TLS encrypts application data after the handshake establishes shared session keys. TLS does not make the packets disappear; it transforms readable HTTP bytes into authenticated ciphertext that an ordinary on-path observer cannot interpret. The client and server can decrypt the records because they possess the negotiated session secrets.

## 5. Handshake Interpretation

### TCP three-way handshake

The HTTP capture begins with the following TCP three-way handshake:

```text
Packet 1: 52438 → 8000 [SYN]
Packet 2: 8000 → 52438 [SYN, ACK]
Packet 3: 52438 → 8000 [ACK]
```

Packet 1 is the client's connection request. The client sends a TCP segment with the SYN flag set from ephemeral port `52438` to server port `8000`. It also supplies the client's initial sequence number.

Packet 2 is the server's response. The server acknowledges the client's SYN and sends its own SYN, establishing the server's initial sequence number.

Packet 3 is the client's final acknowledgment. Once this ACK is received, both endpoints have synchronized their initial sequence numbers and can exchange application data. The HTTP GET request follows in Packet 4.

### TLS ClientHello

The initial HTTPS capture contains the ClientHello in Packet 17:

```text
Packet 17
Handshake Protocol: Client Hello
    Handshake Type: Client Hello (1)
    Extension: server_name
        Server Name: localhost
```

The ClientHello begins TLS negotiation. It advertises capabilities such as supported protocol versions, cipher suites, signature algorithms, key-exchange groups, and extensions. The SNI extension states that the requested hostname is `localhost`. This allows a server hosting multiple HTTPS names on one IP address to select the appropriate certificate and configuration.

### TLS ServerHello

The initial HTTPS capture contains the ServerHello in Packet 20:

```text
Packet 20
Handshake Protocol: Server Hello
    Handshake Type: Server Hello (2)
    Version: TLS 1.2
    Cipher Suite: TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
```

The ServerHello confirms the protocol and cryptographic choices for the session. In this capture, the negotiated protocol was TLS 1.2 and the selected cipher suite was `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`.

At a high level, this suite means:

- ECDHE provides an ephemeral key exchange and forward secrecy.
- RSA is used with the certificate's authentication key.
- AES-128-GCM provides authenticated encryption for TLS records.
- SHA-256 is used within the suite's handshake and key-derivation construction.

In the later forced-TLS-1.2 recapture, Packet 10 contained the ServerHello together with the Certificate, Server Key Exchange, and Server Hello Done messages. This illustrates that one TCP frame may contain several TLS records and handshake messages.

### Certificate message

The forced-TLS-1.2 capture exposed the server Certificate message in Packet 10:

```text
Packet 10
TLSv1.2 Record Layer: Handshake Protocol: Certificate
    Content Type: Handshake (22)
    Version: TLS 1.2 (0x0303)
    Record Length: 823
    Handshake Type: Certificate (11)
    Handshake Length: 819
    Certificates Length: 816
    Certificate Length: 813
```

Wireshark decoded the following X.509 fields from the certificate:

```text
X.509 Version: v3 (2)
Serial Number: 0x679713950e5cf7ff38627abb9b83eafb9af5346a
Signature Algorithm: sha256WithRSAEncryption
Issuer Common Name: localhost
Subject Common Name: localhost
Subject Public Key Algorithm: rsaEncryption
```

The certificate message provides the server's public certificate to the client. The client checks that the certificate is valid for the requested hostname and chains to a locally trusted root. In this lab, the certificate was trusted because I explicitly installed the self-signed certificate in the local Windows trust store.

The Subject and Issuer both identify `localhost`. Their equality is consistent with the certificate being self-signed rather than issued by an external certificate authority. The `sha256WithRSAEncryption` field identifies the certificate's signature algorithm, while `rsaEncryption` under `subjectPublicKeyInfo` indicates that the certificate contains an RSA public key. These fields do not mean that the webpage body was directly encrypted with RSA; the negotiated TLS record cipher protected the application data.

## 6. What Still Leaks Over HTTPS

HTTPS protects the HTTP application payload, but it does not hide all communication metadata.

### Destination IP address and ports

The IP and TCP headers remain visible because the operating system and network must know where to deliver each packet. In this local experiment, the successful IPv4 connection used the loopback address:

```text
127.0.0.1
```

The server port was:

```text
8443
```

In the forced-TLS-1.2 capture, Packet 10 traveled from server port `8443` to the browser's ephemeral port `51114`:

```text
Source Address: 127.0.0.1
Destination Address: 127.0.0.1
Source Port: 8443
Destination Port: 51114
```

An observer can therefore identify the source and destination IP addresses, source and destination ports, protocol, connection direction, and approximate duration even without decrypting TLS.

My trace also showed an IPv6-to-IPv4 fallback behavior. The browser attempted to use the IPv6 loopback address `::1`, while the OpenSSL server had been bound only to `127.0.0.1`. The browser then established the working connection over IPv4. This demonstrated that `localhost` can resolve to both IPv6 and IPv4 loopback addresses, while the actual connection depends on which address families the server listens on.

### SNI hostname leakage

Packet 17 in the initial HTTPS trace reveals the hostname in the ClientHello:

```text
Extension: server_name
Server Name: localhost
```

Thus, even though the later HTTP request is encrypted, an on-path observer of this ordinary TLS handshake can still learn the hostname requested by the client.

The destination IP and SNI provide different information. One IP address may host multiple names, so the SNI may reveal a more specific service than the IP alone. In this lab both values refer to the local computer, but the same protocol behavior matters on the public Internet.

### Certificate information

In TLS 1.2, the server's Certificate message was visible before the encrypted application-data exchange. Packet 10 contained the ServerHello, Certificate, Server Key Exchange, and Server Hello Done messages.

The visible certificate fields included:

```text
Handshake Type: Certificate (11)
Certificate Length: 813
X.509 Version: v3 (2)
Signature Algorithm: sha256WithRSAEncryption
Issuer Common Name: localhost
Subject Common Name: localhost
Subject Public Key Algorithm: rsaEncryption
```

A passive observer of this TLS 1.2 handshake could therefore inspect certificate metadata such as the version, serial number, issuer, subject, public-key algorithm, signature algorithm, validity period, and certificate extensions.

### Packet sizes and timing

Encryption hides the plaintext content but does not completely hide traffic shape. An observer can still measure:

- the number of packets in each direction;
- the size of TLS records and TCP segments;
- the timing between client requests and server responses;
- the total connection duration;
- whether the connection transfers a small page or a much larger object;
- patterns caused by repeated requests or multiple resources.

A specific example appears in Packet 10:

```text
Packet 10
Timestamp: 0.318691800 seconds
Frame Length: 1284 bytes
TCP Payload Length: 1240 bytes
ServerHello TLS record length: 93 bytes
Certificate TLS record length: 823 bytes
```

The frame combined several handshake records, including a relatively small ServerHello record and a much larger Certificate record. Even without reading the certificate contents, an observer could distinguish that this server-to-client frame carried substantially more data than a simple acknowledgment. The timestamp also reveals when the server produced its handshake response. Comparing such timestamps across the packet list exposes inter-packet delays and the overall duration of the exchange.

These features may support traffic analysis or website fingerprinting. They generally do not reveal the exact HTML text by themselves, but they can allow probabilistic inferences about user behavior or the type of content transferred.

### DNS leakage

DNS normally resolves a hostname before the TCP and TLS handshakes. With traditional plaintext DNS, an observer may see the queried hostname even before the TLS connection begins.

In this experiment, `localhost` was resolved by the operating system's local name-resolution configuration rather than by sending a public DNS query. Therefore, no external DNS response was required to reach the server. This is an important limitation of the local trace: the absence of a public DNS packet for `localhost` does not mean DNS is private in ordinary Internet browsing.

Encrypted DNS mechanisms, such as DNS over HTTPS or DNS over TLS, can protect the DNS query while it travels to the resolver, although the resolver and the destination network may still learn relevant metadata.

### Encrypted Client Hello

Encrypted Client Hello (ECH), standardized in RFC 9849, encrypts sensitive portions of the TLS ClientHello using a public key advertised for the service. In particular, it can protect the real SNI value that appeared in plaintext in Packet 17.

ECH would close the specific ClientHello hostname leak demonstrated by:

```text
Server Name: localhost
```

However, ECH would not by itself hide:

- the destination IP address;
- source and destination ports;
- packet sizes;
- packet timing;
- connection duration;
- a separate plaintext DNS query.

Therefore, ECH improves hostname privacy but does not make a TLS flow unobservable.

## 7. Reflection & Tinkering

This lab required more troubleshooting than simply starting a server. My first difficulty was understanding the difference between running a server and writing server code. The assignment required me to host a local web server, but it did not require a custom `server.py`. I eventually used Python's command-line HTTP server for the plaintext portion and OpenSSL's `s_server` for HTTPS. This let me focus on PKI and packet analysis rather than treating the server implementation as the main programming task.

I also had difficulty using Wireshark filters correctly. At first, I treated the filter as though it created or captured traffic. I learned that a display filter only changes which already captured packets are visible. I needed to begin a capture on the loopback adapter, generate fresh browser traffic, stop the capture, and then apply filters such as:

```text
tcp.port == 8000
tcp.port == 8443
tls.handshake.type == 1
tls.handshake.type == 2
tls.handshake.type == 11
```

This distinction explained why a filter could make the packet list appear empty even when the original capture still contained packets.

A second problem occurred when I tried to launch the OpenSSL server from PowerShell. The shell returned:

```text
The term 'openssl' is not recognized as a name of a cmdlet,
function, script file, or executable program.
```

This showed that the OpenSSL executable was not available through the PowerShell `PATH`. I resolved the problem by using the OpenSSL executable installed with Git for Windows. I then launched `s_server` with `-tls1_2` and `-no_ticket`, made a fresh capture, and successfully found the Certificate message with:

```text
tls.handshake.type == 11
```

Another capture-specific surprise was the IPv6 fallback. The hostname `localhost` can refer to both `::1` and `127.0.0.1`, but my OpenSSL server was listening only on the IPv4 address. The browser's initial IPv6 attempt did not become the successful TLS session, and it then connected through IPv4. This behavior initially looked like unrelated or failed traffic, but it was part of the browser's address-selection process.

I also learned why my first Certificate filter returned no results. A capture may omit a complete handshake, resume an earlier session, or use a TLS version in which later handshake messages are encrypted. Forcing a fresh TLS 1.2 session produced Packet 10, which clearly displayed:

```text
Server Hello, Certificate, Server Key Exchange, Server Hello Done
```

Finally, I was surprised by how much HTTPS still exposed. The HTTP request and response body disappeared into TLS Application Data, but the ClientHello still revealed:

```text
Server Name: localhost
```

The IP addresses, ports, packet sizes, certificate metadata, and timing were also visible. HTTPS therefore protected the content of the exchange without concealing the existence or complete shape of the communication.

### AI claim checked against the capture

I used an LLM while learning how to complete the lab without a custom `server.py`. One claim from the model was:

> In an ordinary TLS connection, the ClientHello can expose the requested hostname through the SNI/server_name extension.

I verified this claim against the actual bytes decoded by Wireshark. Packet 17 in the initial HTTPS trace contained:

```text
Handshake Protocol: Client Hello
Extension: server_name
Server Name: localhost
```

The claim held up for my capture. I did not accept the statement only as a conceptual explanation; I checked the named field and packet number directly.

I also checked the model's claim that a complete TLS 1.2 handshake exposes a Certificate message to a passive packet capture. After forcing TLS 1.2, Packet 10 contained a visible `Certificate (11)` message and exposed the certificate's Subject, Issuer, signature algorithm, and public-key algorithm. This second claim also held up under packet-level verification.

## 8. (Extra credit) Decrypted TLS

I did not complete the `SSLKEYLOGFILE` extra-credit portion and do not claim the extra-credit points.

The ordinary HTTPS capture remained encrypted because Wireshark did not possess the browser's TLS session secrets. To decrypt a future capture, I would need to set `SSLKEYLOGFILE` before launching the browser, configure Wireshark's TLS `(Pre)-Master-Secret log filename` setting, and capture a new connection. Possession of the key-log file would allow Wireshark to derive the session keys and recover the plaintext HTTP request and response; a passive observer with only the `.pcap` file would not have those secrets.

## Appendix: AI usage

### Prompt 1

```text
Host a local web server—is a server.py file required?
```

### Model guidance used

The model explained that a custom Python file was not required. It suggested using:

```powershell
py -m http.server 8000 --bind 127.0.0.1
```

I verified this operationally: the server accepted a browser connection, Packet 4 contained the GET request, and Packet 11 contained the `200 OK` response.

### Prompt 2

```text
Give me concrete steps to complete the lab without server.py.
```

### Model guidance used

The model suggested using Python's built-in server for HTTP and OpenSSL `s_server` for HTTPS. It also suggested using `localhost` in the HTTPS URL so the ClientHello would include SNI.

I verified the SNI claim in the initial HTTPS trace:

```text
Extension: server_name
Server Name: localhost
```

### Prompt 3

```text
Is 127.0.0.1 a customizable IP address?
```

### Model guidance used

The model explained that `127.0.0.1` is the standard IPv4 loopback address, not an arbitrary address selected for this lab. The successful local connections in my captures used the loopback environment rather than a remote network interface.

### Prompt 4

```text
Why does tls.handshake.type == 11 return no results, and how can I capture the certificate?
```

### Model guidance used

The model suggested creating a fresh complete TLS 1.2 handshake and preventing session-ticket resumption. After correcting the missing-OpenSSL-path problem, I ran the server with `-tls1_2` and `-no_ticket`. The new capture displayed the Certificate message in Packet 10.

### Verification summary

The following AI-assisted claims were checked against my own setup or packet evidence:

| Claim | Verification | Result |
|---|---|---|
| A custom `server.py` is not required | Python command-line server produced Packets 4 and 11 | Confirmed |
| The TCP handshake occurs before the HTTP request | Packets 1–3 precede Packet 4 | Confirmed |
| SNI can reveal the hostname | ClientHello contains `Server Name: localhost` | Confirmed |
| The server chooses TLS parameters in ServerHello | ServerHello shows TLS 1.2 and the selected cipher suite | Confirmed |
| A full TLS 1.2 handshake exposes the Certificate message | Packet 10 contains `Certificate (11)` | Confirmed |
| The self-signed certificate has matching Subject and Issuer | Packet 10 shows both Common Names as `localhost` | Confirmed |
| HTTPS hides the HTTP payload but not all metadata | Application Data is opaque while SNI, IPs, ports, sizes, timing, and certificate fields remain visible | Confirmed |

### Standards consulted

- Noise Lab, *Public Key Infrastructure* assignment and grading rubric.
- CA/Browser Forum, *Baseline Requirements for the Issuance and Management of Publicly-Trusted TLS Server Certificates*.
- RFC 9849, *TLS Encrypted Client Hello*.
- Python documentation for the `http.server` command-line interface.
- OpenSSL documentation for `openssl s_server`.
