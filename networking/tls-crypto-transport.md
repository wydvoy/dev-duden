### TLS Handshake
**Meaning:** The process where client and server negotiate cipher suites, exchange certificates, and establish secure session keys before application data transfer.
**Usage:** "The TLS handshake completed in 180ms during the initial connection."
**Related:** Cipher suites, key exchange, certificate, session resumption
**Plain:** Before sending real data over a secure connection, the browser and server agree on how to encrypt, the server proves its identity with a certificate, and both set up shared secret keys.
**Simple:** Two spies meet, show ID badges, agree on a secret code, and only then start passing messages.

### Cipher Suite
**Meaning:** Named combination of authentication, encryption, and hash algorithms used during the TLS handshake.
**Usage:** "The server prefers ECDHE-ECDSA-AES256-GCM-SHA384 as the cipher suite."
**Related:** TLS 1.3, AEAD, key exchange, hash algorithm
**Plain:** A named bundle of methods for a secure connection: one for proving identity, one for scrambling data, and one for checking it wasn't changed. Both sides agree on one bundle at the start.
**Simple:** Two friends agree on a set: a secret handshake, a code language, and a seal on every note to show nobody tampered.

### ALPN (Application-Layer Protocol Negotiation)
**Meaning:** TLS extension allowing client and server to negotiate which application protocol (e.g., HTTP/1.1, HTTP/2) to use over the same connection.
**Usage:** "ALPN tells the server we want h2: the browser sends 'h2,http1.1' in the ClientHello."
**Related:** Next Protocol Negotiation, HTTP/2, protocol selection, handshake extension
**Plain:** When a browser opens a secure connection, it lists the web protocols (sets of rules for talking), such as HTTP/2, that it can use. The server picks one, so both sides agree during setup.
**Simple:** Before a call starts, you say "I speak English or Spanish," and the other person answers "Spanish," so the call begins in Spanish.

### SNI (Server Name Indication)
**Meaning:** TLS extension that sends the requested hostname in the ClientHello, allowing the server to present the correct certificate.
**Usage:** "Without SNI, the server can't serve multiple HTTPS sites on one IP address."
**Related:** Certificate, virtual hosting, privacy, ClientHello
**Plain:** At the very start of a secure connection, the browser names the website it wants. One server hosting many sites can then show the matching identity card for that site.
**Simple:** At a shared mailbox building, you tell the clerk which company you're visiting, so they hand you that company's badge, not another's.

### Certificate
**Meaning:** Digital document binding a public key to an identity, signed by a trusted certificate authority.
**Usage:** "The web server presents a certificate valid for example.com with a 398-day validity."
**Related:** PKI, public key, private key, CA
**Plain:** A certificate is a digital document that ties a public key (a lock anyone can use to send you secrets) to a name like a website. A trusted authority signs it to vouch for that link.
**Simple:** A passport shows your photo and name, stamped by the government, so a border guard trusts that the face belongs to that name.

### PKI (Public Key Infrastructure)
**Meaning:** Ecosystem of certificate authorities, registration authorities, and policies managing digital certificates.
**Usage:** "Our PKI uses an internal CA for mTLS between services."
**Related:** CA, RA, certificate, trust chain
**Plain:** Public key infrastructure is the whole setup of trusted authorities, helper offices and rules that issue, check and cancel digital certificates, so computers can trust each other's identities.
**Simple:** A country's passport system: offices check your papers, print passports, and keep a list of stolen ones that border guards can check.

### mTLS (mutual TLS)
**Meaning:** Both client and server present certificates, authenticating each side of the connection.
**Usage:** "The API gateway requires mTLS: the client cert is issued by our internal CA."
**Related:** TLS, certificate, mutual authentication, zero trust
**Plain:** In mutual TLS, both sides of a secure connection show a certificate, so the server checks the client's identity as well as the client checking the server's.
**Simple:** At a secret club, the guard shows a badge to you, and you show your membership card back before either lets the other in.

### Session Resumption
**Meaning:** Mechanism allowing a client to resume a previous TLS session without a full handshake, using session IDs or tickets.
**Usage:** "Session resumption reduces the handshake latency on reconnection."
**Related:** Session ID, TLS ticket, PSK, 0-RTT
**Plain:** A client that already set up a secure connection with a server can reuse saved details from that session, skipping most of the full setup when it reconnects.
**Simple:** You show your wristband at the theme park gate and walk straight back in, without buying a new ticket and queueing again.

### HSTS (HTTP Strict Transport Security)
**Meaning:** Policy mechanism telling browsers to only connect via HTTPS for a specified domain, preloading HTTPS.
**Usage:** "The HSTS header with a 180-day max-age prevents HTTP downgrade attacks."
**Related:** HTTPS only, preload, secure flag, upgrade-insecure-requests
**Plain:** A website tells browsers to always use the secure version (HTTPS) for its address for a set time. The browser then refuses plain, unencrypted connections to that site.
**Simple:** After visiting your bank once, your browser remembers "only use the locked door here," and won't open the unlocked one even if a link points there.

### TLS Pinning
**Meaning:** Hardcoding expected certificate or public key in the client to detect unexpected changes or MITM.
**Usage:** "Certificate pinning in the mobile app catches rogue CAs."
**Related:** HPKP (deprecated), expected cert, trust on first use, MITM detection
**Plain:** An app has the expected certificate or key built in. When it connects, it compares what the server shows against that saved copy and treats a mismatch as a warning sign.
**Simple:** You know your friend's handwriting. A note signed with their name but in different handwriting makes you suspicious, even if it looks official.

### TLS Fingerprinting
**Meaning:** Identifying client or server TLS implementations by analyzing handshake parameters and cipher order.
**Usage:** "JA3 generates a client fingerprint from the TLS client hello parameters."
**Related:** JA3, JA4, client identification, signature
**Plain:** By looking at the settings a program offers while starting a secure connection, such as the order of its encryption choices, an observer can guess which software made the connection.
**Simple:** Even without seeing faces, you recognize each family member by how they knock on the door: the rhythm and number of taps.

### JA3
**Meaning:** Client-side TLS fingerprint constructed from the ClientHello cipher suites, extensions, and other parameters.
**Usage:** "The JA3 hash 'b6e5e5...' matches known malware behavior in the firewall."
**Related:** TLS fingerprinting, ClientHash, threat intelligence, signature
**Plain:** JA3 turns the options a client lists when starting a secure connection, such as its encryption choices and extras, into a short fingerprint that identifies the kind of client software.
**Simple:** A doorman jots down each guest's knock pattern as a short code, then notices when an unwanted guest's code shows up again.

### JA4
**Meaning:** A TLS client fingerprint from FoxIO that succeeds JA3. It sorts ciphers and extensions before hashing, so browsers that shuffle their extensions keep the same fingerprint, and it stays partly readable. The wider JA4+ family covers servers, HTTP, SSH and more.
**Usage:** "Chrome's JA3 changes on every connection, so match on JA4 instead."
**Related:** JA3, TLS fingerprinting, ClientHello, bot detection
**Plain:** JA4 is a newer method that recognizes a program by the way it starts a secure connection. It still works when the program shuffles the order of its options.
**Simple:** A doorman who recognizes you by the items in your bag, no matter in which order you unpack them.

### TLS 1.2
**Meaning:** Widely deployed version of the TLS protocol, supporting AES-GCM, CBC mode, and SHA-256/384 signatures.
**Usage:** "Many legacy services still run TLS 1.2: upgrade to 1.3 for better security."
**Related:** Version, RFC 5246, cipher suites, handshake
**Plain:** TLS 1.2 is an older but still widely used version of the rules that encrypt web traffic. It supports several encryption methods, some now considered weaker than newer options.
**Simple:** A well-known door lock is still on many gates and works fine, though newer lock models are stronger.

### TLS 1.3
**Meaning:** Latest TLS version with reduced handshake round-trips, 0-RTT data, and improved cipher suite support.
**Usage:** "Enable TLS 1.3 on the server: the handshake completes in one round-trip."
**Related:** Version, 0-RTT, AEAD, handshake
**Plain:** TLS 1.3 is the newer version of the rules for encrypting web traffic. Setting up a connection takes fewer back-and-forth trips, and it can even send data straight away on a repeat visit.
**Simple:** A new door lock that opens with one tap instead of three turns, and remembers regular visitors so they can walk in immediately.

### Pre-Shared Key (PSK)
**Meaning:** TLS extension using a previously shared secret for session resumption or 0-RTT data transmission.
**Usage:** "The TLS-PSK cipher suite uses a pre-shared key for session resumption."
**Related:** Session resumption, 0-RTT, key exchange, encryption
**Plain:** Two sides that already share a secret can use it to resume a secure connection, or even send data right away, instead of building trust from scratch.
**Simple:** Old friends with a secret handshake skip introductions and start chatting the moment they meet.

### Certificate Transparency
**Meaning:** Logging framework requiring public issuance of X.509 certificates to monitor and detect improper CA behavior.
**Usage:** "CT logs help detect mis-issued certificates: the monitoring system alerts on anomalies."
**Related:** Log, SCT, CA, certificate
**Plain:** Every certificate a trusted authority issues must be written into public logs. Anyone can check those logs to spot certificates that were issued wrongly or without permission.
**Simple:** Every key a locksmith cuts is listed on a public noticeboard, so you'd notice if someone got a copy of your house key.

### OCSP (Online Certificate Status Protocol)
**Meaning:** A protocol for asking a certificate authority whether a certificate has been revoked. It slows connections and tells the authority which sites are visited, so major browsers and Let's Encrypt have moved to published revocation lists and short-lived certificates.
**Usage:** "Let's Encrypt shut down its OCSP servers, so remove the stapling settings from nginx."
**Related:** OCSP Stapling, CRL, Revocation, short-lived certificate
**Plain:** A way to ask a certificate's issuer whether it has been cancelled. It is being replaced by lists that browsers download in advance and by certificates that expire quickly.
**Simple:** Before accepting a credit card, the shop phones the bank to ask whether the card was reported stolen.

### OCSP Stapling
**Meaning:** Server periodically fetches and includes its own OCSP response in the TLS handshake, reducing client lookups.
**Usage:** "OCSP stapling improves performance: the server provides the status during the handshake."
**Related:** OCSP, handshake, latency, validation
**Plain:** Instead of each visitor checking whether a certificate is cancelled, the server regularly fetches a signed "still valid" answer itself and hands it over while setting up the connection.
**Simple:** You bring a fresh, signed letter from your bank saying your card is fine, so the shop doesn't need to call the bank.

### Certificate Chain
**Meaning:** Ordered list of certificates from the end-entity certificate up to the root trust anchor.
**Usage:** "The certificate chain includes the leaf, intermediate, and root CA certificates."
**Related:** Leaf, intermediate, root, trust anchor
**Plain:** A certificate chain links a website's certificate through one or more middle certificates up to a root that the device already trusts. Each certificate is signed by the one above it.
**Simple:** A note from a teacher, approved by the principal, approved by the school board, which everyone already trusts.

### Self-Signed Certificate
**Meaning:** Certificate where the issuer and subject are identical, often used for internal services or testing.
**Usage:** "The dev server uses a self-signed cert: the browser shows a warning."
**Related:** issuer, subject, trust, testing
**Plain:** A self-signed certificate is signed by the same party it describes, not by a trusted authority. It works for private or test setups, but browsers usually show a warning.
**Simple:** You write your own ID card and sign it yourself. Your friends might accept it, but a security guard won't.

### Root Certificate
**Meaning:** Self-signed certificate at the top of a trust chain, pre-trusted by operating systems or browsers.
**Usage:** "The Root CA's public key is embedded in the browser's trust store."
**Related:** Trust, chain, issuer, self-signed
**Plain:** A root certificate sits at the top of a trust chain and signs itself. Operating systems and browsers ship with these already trusted, so everything they vouch for can be trusted too.
**Simple:** The government's official seal: everyone already trusts it, so any document carrying a stamp that traces back to it is accepted.

### Intermediate Certificate
**Meaning:** Certificate signed by a CA or another intermediate, used to separate the root from end-entity certificates.
**Usage:** "The intermediate CA signs the server cert: chains rotate without touching the root."
**Related:** Root, chain, issuer, end-entity
**Plain:** An intermediate certificate sits between the root and a website's certificate. The root signs it, then it signs website certificates, so the precious root can stay locked away.
**Simple:** The head office signs a manager's badge, and the manager signs staff badges, so the boss's master stamp stays in the safe.

### Expired Certificate
**Meaning:** Certificate past its validityNotBefore/NotAfter dates, causing validation errors and browser warnings.
**Usage:** "The server cert expired last month: users see the red warning triangle."
**Related:** Validity, notAfter, notBefore, error
**Plain:** A certificate has dates it is valid between. After the end date passes, browsers and apps reject it and show errors or warnings, even if nothing else changed.
**Simple:** A store won't accept your library card after its printed end date, even though your name and photo are still correct.

### Certificate Renewal
**Meaning:** Process of generating a new certificate before the current one expires, maintaining uninterrupted service.
**Usage:** "Automated renewal via Certbot ensures the certificate never expires: zero downtime."
**Related:** Certbot, ACME, automation, certificate
**Plain:** Before a certificate runs out, a new one is created and swapped in, so visitors never hit an expired certificate and the service keeps working.
**Simple:** You renew your passport a few months before it ends, so your summer trip isn't blocked at the airport.

### CRL (Certificate Revocation List)
**Meaning:** List of revoked certificates published by the CA, used by clients to check revocation status.
**Usage:** "The client checks the CRL: the certificate is on the revocation list."
**Related:** Revocation, list, CA, status
**Plain:** A certificate authority publishes a list of certificates it has cancelled before their end date. Clients check that list to make sure a certificate they're shown isn't on it.
**Simple:** A club posts a list of cancelled membership cards at the door, and the bouncer checks each card against it.

### Delta CRL
**Meaning:** Partial CRL containing only certificates revoked since the last CRL publication, reducing download size.
**Usage:** "The delta CRL contains only the recently revoked certificates: efficient distribution."
**Related:** CRL, revocation, partial, efficiency
**Plain:** A delta list contains only the certificates cancelled since the last full list was published. Clients download this short update instead of the whole list again.
**Simple:** Instead of reprinting the whole banned-cards list each day, the club posts a small note: "Also cancelled since Monday: these three cards."

### SMIME (Secure/Multipurpose Internet Mail Extensions)
**Meaning:** Standard for public-key encryption and signing of MIME data, often used for email security.
**Usage:** "S/MIME certificates sign and encrypt outgoing email: the recipient validates the signature."
**Related:** Email, signing, encryption, certificate
**Plain:** S/MIME is a standard for signing and encrypting email using certificates, so the recipient can check who sent it and only they can read it.
**Simple:** A letter in a locked box that only the recipient can open, sealed with the sender's wax stamp proving who sent it.

### OpenPGP
**Meaning:** Standard for data encryption and signing using public-key cryptography, separate from X.509 PKI.
**Usage:** "OpenPGP keys are independent of TLS certificates: use for email privacy."
**Related:** Email, signing, encryption, key
**Plain:** OpenPGP is a standard for encrypting and signing data, often email, with public and private key pairs. People vouch for keys themselves rather than relying on the certificate authorities used by websites.
**Simple:** Friends exchange padlocks in person and vouch for each other, instead of asking a government office to confirm who owns each padlock.

### Key Exchange
**Meaning:** Cryptographic method (e.g., ECDHE, DHE) that establishes shared secrets during the TLS handshake.
**Usage:** "ECDHE provides forward secrecy: the session keys are ephemeral."
**Related:** Handshake, key agreement, ephemeral, DH
**Plain:** During the setup of a secure connection, both sides use a math method to arrive at the same shared secret without ever sending that secret across the network.
**Simple:** Two painters each mix a secret color into shared yellow, swap the mixes, add their own secret again, and both end up with the same color.

### Key Share
**Meaning:** Public value sent by each party during key exchange, used to compute the shared secret.
**Usage:** "The ClientKeyExchange sends the key share: the server computes the master secret."
**Related:** Ephemeral, DH, ECDH, master secret
**Plain:** Each side sends a public value during the key exchange. Combining the other side's public value with its own private value lets each side calculate the same shared secret.
**Simple:** Each friend stirs a secret color into common paint and swaps jars. Each adds their secret to the jar received, and both get the same shade.

### Finished Message
**Meaning:** TLS message verifying that the handshake exchange was integrity-protected and cipher parameters are active.
**Usage:** "The Finished message is the first protected under the new cipher: verify the handshake."
**Related:** Handshake, verify, ChangeCipherSpec, encryption
**Plain:** At the end of the setup for a secure connection, each side sends a Finished message, the first one protected by the new keys. It confirms nobody tampered with the earlier setup messages.
**Simple:** After agreeing on a secret code, each spy sends one coded line summarizing the whole chat, proving nobody changed the conversation along the way.

### ChangeCipherSpec
**Meaning:** TLS record type signaling that subsequent records are encrypted with the negotiated cipher suite.
**Usage:** "The server sends ChangeCipherSpec: from here on, all traffic is encrypted."
**Related:** Handshake, encryption, record type, transition
**Plain:** ChangeCipherSpec is a signal in a secure connection meaning "from now on, everything I send is encrypted with the settings we just agreed on."
**Simple:** Two friends agree on a secret language, then one says "switching now," and every sentence after that is in code.

### ServerHello
**Meaning:** TLS message from the server choosing the cipher suite, compression, and sending the server certificate and key share.
**Usage:** "The ServerHello contains the chosen cipher: the client proceeds with the handshake."
**Related:** Handshake, server, cipher selection, key share
**Plain:** ServerHello is the server's reply when a secure connection starts. It picks the encryption method from the client's list and sends its certificate and its part of the key exchange.
**Simple:** A waiter hears your list of favorite dishes, picks one the kitchen can make, and shows the restaurant's license.

### ClientHello
**Meaning:** TLS message from the client proposing supported versions, cipher suites, extensions (SNI, ALPN, PSK), and a random value.
**Usage:** "The ClientHello includes the supported versions: the server selects TLS 1.3."
**Related:** Handshake, client, extensions, random
**Plain:** ClientHello is the first message a client sends when starting a secure connection. It lists the versions and encryption methods it supports, extras like the site name, and a random number.
**Simple:** You walk into a restaurant and say: "Table for one, I can eat pasta or pizza, and I'm here for the Rossi party."

### Master Secret
**Meaning:** Secret value computed from the key exchange and random values, used to derive encryption keys.
**Usage:** "The master secret is derived from the key exchange and ClientHello/ServerHello random values."
**Related:** Key exchange, random, encryption keys, derivation
**Plain:** The master secret is a value both sides calculate from the key exchange and the random numbers each side sent. The actual encryption keys are then made from it.
**Simple:** Two bakers mix the same secret starter dough from shared ingredients, then make all their different breads from that one dough.

### Derive Keys
**Meaning:** Process of expanding the master secret into encryption and authentication keys using PRF (Pseudo-Random Function).
**Usage:** "The keys are derived using the TLS PRF: the master secret and labels."
**Related:** Master secret, PRF, labels, encryption
**Plain:** Both sides feed the master secret into a fixed scrambling recipe to produce several separate keys, some for encrypting data and some for checking it wasn't changed.
**Simple:** One master key is cut into copies for different doors: one for the front door, one for the safe.

### Export Controls
**Meaning:** Government regulations restricting the strength and distribution of cryptographic software and key lengths.
**Usage:** "The product complies with EAR: key lengths are limited for export compliance."
**Related:** Law, key length, software, distribution
**Plain:** Government rules limit how strong encryption in exported software can be, or who it may be sent to. Products may need to restrict key sizes or get approval to sell abroad.
**Simple:** A shop may sell sturdy safes at home, but needs a permit before shipping its strongest model to another country.

### Quantum-Resistant Cryptography
**Meaning:** Cryptographic algorithms designed to withstand attacks by quantum computers. NIST standardized ML-KEM, formerly Kyber, for key exchange and ML-DSA, formerly Dilithium, for signatures in 2024, and browsers already combine ML-KEM with X25519 in TLS.
**Usage:** "Turn on the X25519MLKEM768 key exchange, so traffic recorded today can't be decrypted later."
**Related:** ML-KEM, ML-DSA, post-quantum, key exchange
**Plain:** Post-quantum cryptography uses newer math designed to stay secure even against future quantum computers, which could break many of today's encryption methods.
**Simple:** Building a new kind of lock now, because a future master key is coming that could open today's locks.

---
(continues on next page)

### certificate authority (CA)
**Meaning:** A trusted organisation or system that verifies identity and signs digital certificates, binding a public key to a name. Clients trust a certificate if it chains up to a root CA in their trust store.
**Usage:** "Internal services use certificates from our private CA, so add its root to the container image."
**Related:** X.509, TLS, certificate chain, Let's Encrypt
**Plain:** A trusted issuer that vouches that a website's identity card is genuine, so browsers can trust it.
**Simple:** A passport office: border staff trust your passport because they trust the office that issued it.

### Let's Encrypt / ACME (Automatic Certificate Management Environment)
**Meaning:** Let's Encrypt is a free, automated, non-profit certificate authority. ACME is the protocol, standardised in RFC 8555, that clients use to prove control of a domain via HTTP or DNS challenges and obtain or renew certificates automatically.
**Usage:** "The ACME client renews the certificate every 60 days, so nobody has to remember."
**Related:** certificate authority, TLS, X.509, DNS challenge
**Plain:** A free service that gives websites security certificates, and the automatic method programs use to request and renew them without human help.
**Simple:** A free key-cutting machine that checks you live at the address and refreshes your key automatically before it stops working.

### SAN (Subject Alternative Name)
**Meaning:** An X.509 certificate extension listing all hostnames and IP addresses the certificate is valid for. Modern browsers check only the SAN, not the common name.
**Usage:** "The cert fails for api.example.com because it's missing from the SAN list."
**Related:** X.509, TLS, certificate authority, wildcard certificate
**Plain:** The list inside a website's security certificate of all the web addresses it is allowed to protect.
**Simple:** A parking permit listing every street you may park on; any street not on it gets you a ticket.

### SSL (Secure Sockets Layer)
**Meaning:** The original encryption protocol for web connections, now deprecated and insecure in all versions and replaced by TLS. The name survives in everyday speech, as in "SSL certificate" and library names like OpenSSL.
**Usage:** "When the vendor says SSL they mean TLS; SSLv3 has been disabled for years."
**Related:** TLS, HTTPS, X.509, certificate authority
**Plain:** The older, now-retired way of encrypting web connections. People still say "SSL" when they really mean its successor, TLS.
**Simple:** People still say "dial a number" even though phones haven't had dials for decades.

### TLS (Transport Layer Security)
**Meaning:** The standard protocol that encrypts and authenticates connections over TCP, used by HTTPS, mail and many APIs. A handshake verifies the server's certificate and agrees on keys; TLS 1.3 is the current version.
**Usage:** "The handshake fails because the client only supports TLS 1.0."
**Related:** SSL, HTTPS, certificate authority, mTLS
**Plain:** The security layer that scrambles data travelling between two computers so others can't read or change it, and checks the server is who it claims.
**Simple:** A sealed, tamper-proof envelope that also carries a signature proving who sent it.

### X.509
**Meaning:** The standard format for public key certificates, containing a subject, issuer, validity period, public key, extensions such as SAN and key usage, and the issuer's signature. It is used by TLS, code signing and S/MIME.
**Usage:** "Dump the X.509 fields with openssl x509 -text and check the expiry."
**Related:** certificate authority, SAN, TLS, certificate chain
**Plain:** The standard layout for digital identity certificates, listing who it belongs to, who issued it, and when it expires.
**Simple:** The fixed layout of a passport: name, photo, issuing country and expiry, always in the same places.

### certificate expiry monitoring
**Meaning:** Automatically tracking the expiry dates of TLS certificates across endpoints, internal services and client trust stores, and alerting well before they lapse. Expired certificates remain a common cause of avoidable outages, especially as lifetimes shorten.
**Usage:** "Certificate expiry monitoring paged us 14 days out, but the renewal job had silently failed."
**Related:** TLS certificate, ACME (Automatic Certificate Management Environment), monitoring, openssl s_client
**Plain:** Keeping an automatic eye on when the security certificates websites rely on will run out, and warning people in time to renew them.
**Simple:** A reminder that your passport expires in two months, before you're stuck at the airport.

### hostname verification
**Meaning:** The TLS client check that the server certificate's subject alternative names match the hostname being contacted, on top of validating the certificate chain. Disabling it allows anyone with any valid certificate to impersonate the server.
**Usage:** "The client trusted the chain but skipped hostname verification, so any valid cert would do."
**Related:** TLS certificate, Subject Alternative Name (SAN), man-in-the-middle attack, wildcard certificate
**Plain:** Checking that a website's security certificate was really issued for the exact site name you meant to visit, not just for some site.
**Simple:** A courier checks your ID not only looks real but also shows the name on the parcel.

### known_hosts (SSH host key verification)
**Meaning:** SSH's trust-on-first-use check: the client stores each server's public host key in ~/.ssh/known_hosts and warns loudly if it later changes, which may mean a rebuilt server or a man-in-the-middle attack.
**Usage:** "The host key changed because we rebuilt the box, so remove the old line from known_hosts."
**Related:** SSH, SSH key pair (authorized_keys), trust on first use (TOFU), fingerprint
**Plain:** Your computer remembers the identity of each server you connect to securely, and warns you if that identity ever changes, which might mean someone is impersonating it.
**Simple:** Recognising a friend's voice on the phone, and getting suspicious when "they" suddenly sound different.

### openssl s_client
**Meaning:** The OpenSSL command-line subcommand that opens a TLS connection to a server and prints the handshake, certificate chain, protocol version and cipher, used to debug TLS endpoints.
**Usage:** "Run openssl s_client -connect host:443 -servername host to see which cert SNI returns."
**Related:** TLS handshake, certificate chain, SNI (Server Name Indication), certificate expiry monitoring
**Plain:** A command-line tool for testing a website's secure connection and seeing exactly which security certificate it presents.
**Simple:** Knocking on a door and asking to see the occupant's ID card through the peephole before going in.

### PEM / DER / PKCS#12 (certificate formats)
**Meaning:** Common encodings for keys and certificates: DER is binary ASN.1, PEM is base64 DER between BEGIN and END lines, and PKCS#12 (.p12, .pfx) is a password-protected bundle holding a private key with its certificate chain.
**Usage:** "The load balancer wants a PKCS#12 file, so bundle the PEM key and chain with openssl pkcs12."
**Related:** X.509 certificate, certificate chain, private key, openssl s_client
**Plain:** Different file formats for storing security certificates and keys: one is raw binary, one is text you can paste, and one is a locked bundle holding everything together.
**Simple:** The same document saved as a PDF, a plain text file, or a password-protected zip.

### TLS session ticket
**Meaning:** An encrypted blob of resumption state that a TLS server hands the client, so the client can later resume a session in one round trip without the server storing per-session state. Ticket keys must be rotated to preserve forward secrecy.
**Usage:** "Share and rotate the ticket keys across the fleet, or resumption fails whenever a client hits another node."
**Related:** session resumption, TLS handshake, forward secrecy, 0-RTT
**Plain:** A sealed note a website gives your browser after a secure connection, so next time the browser can reconnect quickly without repeating the full setup.
**Simple:** A cloakroom ticket: you hand it back later and get your coat without describing it again.

### SSH key pair (authorized_keys)
**Meaning:** Public-key authentication for SSH: the user keeps a private key, and the matching public key is listed in the server's ~/.ssh/authorized_keys, so login proves possession of the key instead of sending a password. Ed25519 is the current default type.
**Usage:** "Add your public key to authorized_keys on the box and turn off password login."
**Related:** SSH, known_hosts (SSH host key verification), public-key cryptography, ssh-agent
**Plain:** A matched pair of digital keys for logging into a server: you keep one secret, the server stores the other, and together they prove it's you without a password.
**Simple:** A padlock you hand out freely and a single key only you hold; only you can open it.

### SSL stripping
**Meaning:** A man-in-the-middle attack that downgrades a victim's connection from HTTPS to plain HTTP by rewriting redirects and links, so the attacker can read and modify traffic. HSTS and HSTS preloading are the defence.
**Usage:** "Without HSTS, the first plain-HTTP request is the window for SSL stripping."
**Related:** HSTS (HTTP Strict Transport Security), man-in-the-middle attack, downgrade attack, HTTPS
**Plain:** An attack where someone secretly sitting between you and a website quietly removes the secure connection, so your data travels unprotected without you noticing.
**Simple:** A fake bank clerk swaps your sealed envelope for an open one before passing it on.

### TLS inspection (TLS interception)
**Meaning:** A middlebox, such as a corporate proxy or NGFW, decrypting TLS traffic by acting as the server to clients with certificates from a CA installed on managed devices, then re-encrypting to the real server. It enables scanning but weakens end-to-end security and breaks pinning.
**Usage:** "The CLI fails on the office network because TLS inspection swaps in the corporate CA."
**Related:** NGFW (next-generation firewall), man-in-the-middle attack, certificate pinning, root CA
**Plain:** A company network device that opens and checks encrypted web traffic on work computers, then seals it again, so it can scan for threats.
**Simple:** A mailroom that opens staff letters, checks them, and reseals them with its own official stamp.

### TLS record layer
**Meaning:** The lowest layer of TLS that splits application data into records of at most 16 KB, each with a content type, version and length, and protects them with the negotiated cipher. Handshake, alert and application messages all travel inside records.
**Usage:** "Smaller TLS records at connection start get the first bytes to the browser sooner."
**Related:** TLS handshake, AEAD, TCP, cipher suite
**Plain:** The part of secure web connections that cuts data into small numbered chunks and locks each one before sending.
**Simple:** Mailing a long manuscript in numbered sealed envelopes rather than one huge parcel.

### wildcard certificate
**Meaning:** A TLS certificate whose name is *.example.com, valid for any single-level subdomain such as api.example.com but not example.com itself or a.b.example.com. Convenient, but a leaked key compromises every subdomain.
**Usage:** "The wildcard covers app.example.com but not eu.app.example.com, so that one needs its own cert."
**Related:** TLS certificate, Subject Alternative Name (SAN), hostname verification, DNS Wildcard
**Plain:** One security certificate that covers every direct sub-address of a website, like shop.example.com and blog.example.com, instead of one per name.
**Simple:** A master key for every flat on one floor, but not for the floors above.

### ACME challenge (HTTP-01, DNS-01, TLS-ALPN-01)
**Meaning:** The test by which a certificate authority checks that you control a domain before issuing. HTTP-01 fetches a file over port 80, TLS-ALPN-01 checks a special TLS handshake, and DNS-01 looks for a TXT record and is the usual choice for wildcard certificates.
**Usage:** "The host isn't reachable from outside, so use the DNS-01 challenge."
**Related:** Let's Encrypt / ACME, wildcard certificate, TXT Record, CAA record
**Plain:** Before you get a certificate, you must prove that the domain is yours by placing a given token there.
**Simple:** Proving a car is yours by flashing its lights on request.

### short-lived certificate (47-day certificate)
**Meaning:** A certificate valid for days or weeks, which limits the damage of a stolen key and makes revocation less important. CA/Browser Forum rules cut the maximum for public TLS certificates to 200 days in March 2026, then 100 days in 2027 and 47 days in 2029, so manual renewal stops being practical.
**Usage:** "With 47-day certificates coming, any renewal that still needs a ticket is a future outage."
**Related:** Certificate Renewal, Let's Encrypt / ACME, certificate expiry monitoring, CRL
**Plain:** Security certificates expire ever sooner, so renewing them must happen automatically.
**Simple:** A day pass instead of a permanent badge: if it is lost, it is worthless by tomorrow.

### hybrid key exchange (X25519MLKEM768)
**Meaning:** A key exchange combining a classical algorithm with a post-quantum one, so the session stays safe as long as either holds. Major browsers use X25519 with ML-KEM-768 in TLS 1.3. The larger ClientHello can trip old middleboxes that expect it in one packet.
**Usage:** "Enable the hybrid key exchange now, recorded traffic could be decrypted once quantum computers arrive."
**Related:** Quantum-Resistant Cryptography, Key Exchange, TLS 1.3, ClientHello
**Plain:** Two different locks protect the connection. Even if a future computer breaks one, the other still holds.
**Simple:** A bike secured with both a chain and a frame lock, so a thief needs two tools.
