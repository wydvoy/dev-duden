### TLS Handshake
**Meaning:** The process where client and server negotiate cipher suites, exchange certificates, and establish secure session keys before application data transfer.
**Usage:** "The TLS handshake completed in 180ms during the initial connection."
**Related:** Cipher suites, key exchange, certificate, session resumption

### Cipher Suite
**Meaning:** Named combination of authentication, encryption, and hash algorithms used during the TLS handshake.
**Usage:** "The server prefers ECDHE-ECDSA-AES256-GCM-SHA384 as the cipher suite."
**Related:** TLS 1.3, AEAD, key exchange, hash algorithm

### ALPN (Application-Layer Protocol Negotiation)
**Meaning:** TLS extension allowing client and server to negotiate which application protocol (e.g., HTTP/1.1, HTTP/2) to use over the same connection.
**Usage:** "ALPN tells the server we want h2: the browser sends 'h2,http1.1' in the ClientHello."
**Related:** Next Protocol Negotiation, HTTP/2, protocol selection, handshake extension

### SNI (Server Name Indication)
**Meaning:** TLS extension that sends the requested hostname in the ClientHello, allowing the server to present the correct certificate.
**Usage:** "Without SNI, the server can't serve multiple HTTPS sites on one IP address."
**Related:** Certificate, virtual hosting, privacy, ClientHello

### Certificate
**Meaning:** Digital document binding a public key to an identity, signed by a trusted certificate authority.
**Usage:** "The web server presents a certificate valid for example.com with a 398-day validity."
**Related:** PKI, public key, private key, X.509, CA

### PKI (Public Key Infrastructure)
**Meaning:** Ecosystem of certificate authorities, registration authorities, and policies managing digital certificates.
**Usage:** "Our PKI uses an internal CA for mTLS between services."
**Related:** CA, RA, certificate, trust chain, root store

### mTLS (mutual TLS)
**Meaning:** Both client and server present certificates, authenticating each side of the connection.
**Usage:** "The API gateway requires mTLS: the client cert is issued by our internal CA."
**Related:** TLS, certificate, mutual authentication, zero trust

### Session Resumption
**Meaning:** Mechanism allowing a client to resume a previous TLS session without a full handshake, using session IDs or tickets.
**Usage:** "Session resumption reduces the handshake latency on reconnection."
**Related:** Session ID, TLS ticket, PSK, 0-RTT

### HSTS (HTTP Strict Transport Security)
**Meaning:** Policy mechanism telling browsers to only connect via HTTPS for a specified domain, preloading HTTPS.
**Usage:** "The HSTS header with a 180-day max-age prevents HTTP downgrade attacks."
**Related:** HTTPS only, preload, secure flag, upgrade-insecure-requests

### TLS Pinning
**Meaning:** Hardcoding expected certificate or public key in the client to detect unexpected changes or MITM.
**Usage:** "Certificate pinning in the mobile app catches rogue CAs."
**Related:** HPKP (deprecated), expected cert, trust on first use, MITM detection

### TLS Fingerprinting
**Meaning:** Identifying client or server TLS implementations by analyzing handshake parameters and cipher order.
**Usage:** "JA3 generates a client fingerprint from the TLS client hello parameters."
**Related:** JA3, JA4, client identification, server fingerprint, signature

### JA3
**Meaning:** Client-side TLS fingerprint constructed from the ClientHello cipher suites, extensions, and other parameters.
**Usage:** "The JA3 hash 'b6e5e5...' matches known malware behavior in the firewall."
**Related:** TLS fingerprinting, ClientHash, threat intelligence, signature

### JA4
**Meaning:** Server-side and client-side TLS improvement over JA3, incorporating key exchange and fragmentation patterns.
**Usage:** "JA4 sees differ on the server: the client uses a custom TLS library."
**Related:** JA3, server fingerprint, key share, version, fragmentation

### TLS 1.2
**Meaning:** Widely deployed version of the TLS protocol, supporting AES-GCM, CBC mode, and SHA-256/384 signatures.
**Usage:** "Many legacy services still run TLS 1.2: upgrade to 1.3 for better security."
**Related:** Version, RFC 5246, cipher suites, handshake

### TLS 1.3
**Meaning:** Latest TLS version with reduced handshake round-trips, 0-RTT data, and improved cipher suite support.
**Usage:** "Enable TLS 1.3 on the server: the handshake completes in one round-trip."
**Related:** Version, RFC 8446, 0-RTT, AEAD, handshake

### Pre-Shared Key (PSK)
**Meaning:** TLS extension using a previously shared secret for session resumption or 0-RTT data transmission.
**Usage:** "The TLS-PSK cipher suite uses a pre-shared key for session resumption."
**Related:** Session resumption, 0-RTT, key exchange, encryption

### Certificate Transparency
**Meaning:** Logging framework requiring public issuance of X.509 certificates to monitor and detect improper CA behavior.
**Usage:** "CT logs help detect mis-issued certificates: the monitoring system alerts on anomalies."
**Related:** Log, SCT, CA, certificate, audit

### OCSP (Online Certificate Status Protocol)
**Meaning:** Protocol for checking the revocation status of an X.509 certificate in real time.
**Usage:** "The client sends an OCSP request: the responder returns the certificate status."
**Related:** Revocation, responder, request, status, staple

### OCSP Stapling
**Meaning:** Server periodically fetches and includes its own OCSP response in the TLS handshake, reducing client lookups.
**Usage:** "OCSP stapling improves performance: the server provides the status during the handshake."
**Related:** OCSP, response, handshake, latency, validation

### Certificate Chain
**Meaning:** Ordered list of certificates from the end-entity certificate up to the root trust anchor.
**Usage:** "The certificate chain includes the leaf, intermediate, and root CA certificates."
**Related:** Leaf, intermediate, root, trust anchor, chain building

### Self-Signed Certificate
**Meaning:** Certificate where the issuer and subject are identical, often used for internal services or testing.
**Usage:** "The dev server uses a self-signed cert: the browser shows a warning."
**Related:** Root, issuer, subject, trust, testing

### Root Certificate
**Meaning:** Self-signed certificate at the top of a trust chain, pre-trusted by operating systems or browsers.
**Usage:** "The Root CA's public key is embedded in the browser's trust store."
**Related:** Trust, chain, issuer, self-signed, anchor

### Intermediate Certificate
**Meaning:** Certificate signed by a CA or another intermediate, used to separate the root from end-entity certificates.
**Usage:** "The intermediate CA signs the server cert: chains rotate without touching the root."
**Related:** Root, chain, issuer, end-entity, hierarchy

### Expired Certificate
**Meaning:** Certificate past its validityNotBefore/NotAfter dates, causing validation errors and browser warnings.
**Usage:** "The server cert expired last month: users see the red warning triangle."
**Related:** Validity, notAfter, notBefore, renewal, error

### Certificate Renewal
**Meaning:** Process of generating a new certificate before the current one expires, maintaining uninterrupted service.
**Usage:** "Automated renewal via Certbot ensures the certificate never expires: zero downtime."
**Related:** Certbot, ACME, validity, automation, certificate

### CRL (Certificate Revocation List)
**Meaning:** List of revoked certificates published by the CA, used by clients to check revocation status.
**Usage:** "The client checks the CRL: the certificate is on the revocation list."
**Related:** Revocation, list, CA, status, check

### Delta CRL
**Meaning:** Partial CRL containing only certificates revoked since the last CRL publication, reducing download size.
**Usage:** "The delta CRL contains only the recently revoked certificates: efficient distribution."
**Related:** CRL, revocation, partial, distribution, efficiency

### SMIME (Secure/Multipurpose Internet Mail Extensions)
**Meaning:** Standard for public-key encryption and signing of MIME data, often used for email security.
**Usage:** "S/MIME certificates sign and encrypt outgoing email: the recipient validates the signature."
**Related:** Email, signing, encryption, certificate, MIME

### OpenPGP
**Meaning:** Standard for data encryption and signing using public-key cryptography, separate from X.509 PKI.
**Usage:** "OpenPGP keys are independent of TLS certificates: use for email privacy."
**Related:** Email, signing, encryption, key, separate from PKI

### Key Exchange
**Meaning:** Cryptographic method (e.g., ECDHE, DHE) that establishes shared secrets during the TLS handshake.
**Usage:** "ECDHE provides forward secrecy: the session keys are ephemeral."
**Related:** Handshake, key agreement, ephemeral, PFS, DH

### Key Share
**Meaning:** Public value sent by each party during key exchange, used to compute the shared secret.
**Usage:** "The ClientKeyExchange sends the key share: the server computes the master secret."
**Related:** Ephemeral, DH, ECDH, master secret, computation

### Finished Message
**Meaning:** TLS message verifying that the handshake exchange was integrity-protected and cipher parameters are active.
**Usage:** "The Finished message is the first protected under the new cipher: verify the handshake."
**Related:** Handshake, verify, ChangeCipherSpec, encryption

### ChangeCipherSpec
**Meaning:** TLS record type signaling that subsequent records are encrypted with the negotiated cipher suite.
**Usage:** "The server sends ChangeCipherSpec: from here on, all traffic is encrypted."
**Related:** Handshake, encryption, record type, transition

### ServerHello
**Meaning:** TLS message from the server choosing the cipher suite, compression, and sending the server certificate and key share.
**Usage:** "The ServerHello contains the chosen cipher: the client proceeds with the handshake."
**Related:** Handshake, server, cipher selection, key share

### ClientHello
**Meaning:** TLS message from the client proposing supported versions, cipher suites, extensions (SNI, ALPN, PSK), and a random value.
**Usage:** "The ClientHello includes the supported versions: the server selects TLS 1.3."
**Related:** Handshake, client, extensions, random, versions

### Master Secret
**Meaning:** Secret value computed from the key exchange and random values, used to derive encryption keys.
**Usage:** "The master secret is derived from the key exchange and ClientHello/ServerHello random values."
**Related:** Key exchange, random, encryption keys, derivation

### Derive Keys
**Meaning:** Process of expanding the master secret into encryption and authentication keys using PRF (Pseudo-Random Function).
**Usage:** "The keys are derived using the TLS PRF: the master secret and labels."
**Related:** Master secret, PRF, labels, keys, encryption

### Export Controls
**Meaning:** Government regulations restricting the strength and distribution of cryptographic software and key lengths.
**Usage:** "The product complies with EAR: key lengths are limited for export compliance."
**Related:** Law, jurisdiction, key length, software, distribution

### Quantum-Resistant Cryptography
**Meaning:** Post-quantum algorithms (e.g., Kyber, Dilithium) designed to resist attacks from quantum computers.
**Usage:** "The TLS working group is evaluating Kyber key exchange for post-quantum security."
**Related:** PQC, post-quantum, NIST, Kyber, Dilithium

---
(continues on next page)