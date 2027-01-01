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

### encryption in transit
**Meaning:** Protecting data with encryption while it moves across a network, for example with TLS, SSH, IPsec or WireGuard. People along the path can see that traffic flows but cannot read or silently change it. It does not protect data stored at either end.
**Usage:** "The database link inside the data center also needs encryption in transit, not just the public API."
**Related:** TLS, encryption at rest, end-to-end encryption vs transport encryption, VPN
**Plain:** Information is scrambled while it travels, so someone listening on the way cannot read it.
**Simple:** A document carried across town in a locked case. It is safe on the road, but lies open again on the recipient's desk.

### padlock icon (browser lock)
**Meaning:** The browser's sign that a page was loaded over HTTPS with a valid certificate for that address. It says the connection is encrypted, not that the site is honest. Some browsers have replaced it with a neutral settings icon.
**Usage:** "The phishing page had a padlock too, so don't tell users that the lock means safe."
**Related:** HTTPS, certificate, phishing, domain validation
**Plain:** The little lock means nobody on the way can read what you send. It does not mean the people receiving it can be trusted.
**Simple:** A sealed envelope keeps others from reading your letter, even if you posted it to a swindler.

### symmetric encryption (session encryption)
**Meaning:** Encryption where the same secret key locks and unlocks the data. TLS, SSH and VPNs use it for the actual traffic because it is fast, after both sides have agreed on the key with public-key methods.
**Usage:** "The handshake is the expensive part, the symmetric encryption of the traffic costs very little."
**Related:** session key, AES-GCM, asymmetric encryption, Diffie-Hellman
**Plain:** Both sides hold the same secret and use it to scramble and unscramble what they send.
**Simple:** Two friends have copies of one key to a box they send back and forth.

### asymmetric encryption (public-key cryptography)
**Meaning:** Cryptography using a key pair, one public and one private. In network protocols it mainly proves identity with signatures and helps both sides agree on a shared secret. The bulk of the traffic is then protected with faster symmetric encryption.
**Usage:** "The server proves itself with its key pair, and after that the connection switches to symmetric keys."
**Related:** public key and private key, digital signature, Diffie-Hellman, certificate
**Plain:** Each side has two linked keys, one to hand out and one to keep secret. This lets strangers set up a private connection.
**Simple:** Anyone can drop mail through the slot in your door, but only your key opens the door to read it.

### public key and private key
**Meaning:** Two mathematically linked keys. The public key can be shared freely and sits in certificates, SSH authorized_keys files and VPN configs. The private key stays on its owner's machine and proves that the owner is who the public key says.
**Usage:** "Send me your public key for the server, and never paste the private one into a chat."
**Related:** asymmetric encryption, authorized_keys, certificate, digital signature
**Plain:** One half you can show to anyone, the other half you keep to yourself. Together they let a computer check who you are.
**Simple:** You give a building a copy of your fingerprint for the door reader. The print on file identifies you, but the finger stays with you.

### session key
**Meaning:** A temporary symmetric key created for one connection, derived during the TLS, SSH or VPN handshake. It encrypts that connection's traffic and is thrown away afterwards, and long connections may replace it from time to time.
**Usage:** "Once you log the session keys, the packet analyzer can decrypt that capture."
**Related:** symmetric encryption, forward secrecy, key exchange, TLS handshake
**Plain:** A secret made for a single conversation and then discarded.
**Simple:** A locker code that works for one visit and is reset when you leave.

### digital signature
**Meaning:** A value made with a private key that anyone can check with the matching public key. It shows who signed the data and that it has not changed. Certificates carry the authority's signature, and a TLS server signs the handshake to prove it holds the key.
**Usage:** "The chain fails because the signature on the intermediate can't be verified with that root."
**Related:** public key and private key, certificate authority, hash (fingerprint), TLS handshake
**Plain:** A mathematical seal that shows who sent something and that nobody altered it on the way.
**Simple:** A wax seal with a unique stamp: everyone knows the pattern, only the owner has the stamp, and a broken seal shows tampering.

### hash (fingerprint)
**Meaning:** A short fixed-length value calculated from data, where any change produces a different result. Network admins compare certificate and SSH host key fingerprints to confirm identity, and check download hashes to find damaged or replaced files.
**Usage:** "Read me the fingerprint on the server console and I'll compare it before I type yes."
**Related:** SHA-256, SSH host key, certificate pinning, checksum
**Plain:** A short code that summarizes a file or key. If two codes match, you are looking at the same thing.
**Simple:** Comparing the last digits of a serial number over the phone instead of describing the whole device.

### forward secrecy
**Meaning:** A property of key exchange where stealing a server's long-term private key later does not unlock earlier recorded connections. Each session uses fresh temporary keys that are deleted afterwards. TLS 1.3 certificate handshakes provide it by using ephemeral Diffie-Hellman.
**Usage:** "Drop the static RSA suites so every connection gets forward secrecy."
**Related:** Diffie-Hellman, session key, TLS 1.3, ephemeral key
**Plain:** Even if the server's main secret is stolen one day, old conversations stay unreadable.
**Simple:** Each meeting room gets a new lock that is destroyed after use, so a stolen master badge cannot reopen yesterday's rooms.

### Diffie-Hellman (DHE, ECDHE)
**Meaning:** A key exchange in which two sides each send a public value and compute the same shared secret, which never travels over the network. ECDHE is the elliptic curve form with temporary keys used in TLS. By itself it does not prove who the other side is.
**Usage:** "The server signs its ECDHE share, that's what stops someone in the middle from swapping it."
**Related:** forward secrecy, session key, digital signature, man-in-the-middle attack
**Plain:** A clever method that lets two computers agree on a secret while others are listening, without ever sending the secret.
**Simple:** Two people each mix a private color into a shared paint, swap the mixtures and add their own color again. Both end with the same shade.

### AES-GCM
**Meaning:** The AES block cipher run in Galois/Counter Mode, which encrypts data and produces an authentication tag that reveals any change. It is widely used in TLS, SSH and IPsec and is very fast on processors with AES instructions.
**Usage:** "The load balancer prefers AES-GCM because the CPUs accelerate it in hardware."
**Related:** AEAD, ChaCha20-Poly1305, TLS 1.3, cipher suite
**Plain:** A very common way of scrambling network data that also notices if someone tampered with it. AES means Advanced Encryption Standard.
**Simple:** A locked parcel with a tamper sticker: the lock hides the contents and the sticker shows whether anyone touched it.

### ChaCha20-Poly1305
**Meaning:** An encryption method that combines the ChaCha20 stream cipher with the Poly1305 authenticator. It is fast in plain software, so it suits phones and small devices without AES hardware. TLS 1.3, SSH and WireGuard use it.
**Usage:** "On the old router, ChaCha20-Poly1305 gives much better throughput than AES."
**Related:** AEAD, AES-GCM, WireGuard, cipher suite
**Plain:** Another strong way to scramble data that stays quick on weaker hardware.
**Simple:** A hand tool that works quickly anywhere, compared with a power tool that is only fast where there is a socket for it.

### AEAD
**Meaning:** Authenticated Encryption with Associated Data: one operation that keeps data secret and detects changes, and can also protect unencrypted fields such as headers from alteration. TLS 1.3 allows only AEAD ciphers.
**Usage:** "The header stays readable for routing, but as associated data in the AEAD it can't be altered."
**Related:** AES-GCM, ChaCha20-Poly1305, MAC (message authentication code), TLS 1.3
**Plain:** Encryption that hides the content and also raises an alarm if anything was changed.
**Simple:** A sealed clear-window envelope: the address can be read, the letter cannot, and changing either one breaks the seal.

### MAC (message authentication code)
**Meaning:** A short check value computed from a message and a shared secret key. The receiver computes it again, and a mismatch means the data was altered or came from someone without the key. It is unrelated to a MAC address.
**Usage:** "The record fails the MAC check, so TLS drops the connection instead of passing bad data up."
**Related:** HMAC, AEAD, hash (fingerprint), integrity
**Plain:** A tag only someone with the secret could make, showing that a message arrived unchanged.
**Simple:** Two people agree on a secret stamp. A letter without a matching stamp is thrown away.

### RSA vs ECDSA certificate
**Meaning:** Two key types for server certificates. RSA is older and accepted nearly everywhere but needs large keys. ECDSA uses elliptic curves, giving much smaller keys and signatures and cheaper signing on the server. Some servers offer both.
**Usage:** "Serve the ECDSA certificate by default and keep RSA for the ancient clients."
**Related:** certificate, digital signature, TLS handshake, elliptic curve cryptography
**Plain:** Two kinds of website ID. The newer kind is smaller and faster to use, the older kind works with very old devices.
**Simple:** A compact chip card and a bulky older pass: both open the door, but some old readers only accept the bulky one.

### SSH (Secure Shell)
**Meaning:** A protocol for logging in to remote machines and running commands over an encrypted connection, usually on TCP port 22. It also copies files and forwards ports. The client checks the server's host key and then proves its own identity with a key or password.
**Usage:** "SSH into the edge router from the management network and check the interface counters."
**Related:** SSH host key, ssh-agent, port forwarding, scp and rsync over SSH
**Plain:** A safe way to type commands on a computer somewhere else. Everything sent between the two is encrypted.
**Simple:** A private phone line to a machine in another building, where you tell it what to do and hear its answers.

### SSH config (~/.ssh/config)
**Meaning:** A text file that stores per-host settings for the SSH client, such as a short alias, real hostname, user, port, key file and jump host. It saves retyping long options and also applies to tools that use SSH.
**Usage:** "Add a Host entry to your SSH config and then you only have to type ssh staging."
**Related:** SSH (Secure Shell), SSH jump host (ProxyJump), identity file, known_hosts
**Plain:** A list of saved shortcuts for the servers you connect to.
**Simple:** Speed dial: you press one short name and the phone fills in the full number and dialing details.

### ssh-agent
**Meaning:** A background program that holds unlocked private keys in memory and signs login challenges for SSH clients, so the passphrase is typed once per session. Agent forwarding lets a remote host request signatures, which is risky on untrusted machines.
**Usage:** "Add your key to ssh-agent and git stops asking for the passphrase on every push."
**Related:** SSH (Secure Shell), passphrase, agent forwarding, ssh-add
**Plain:** A helper that remembers your unlocked key while you work, so you don't enter its password again and again.
**Simple:** An assistant who signs with your stamp whenever you need it, after you unlocked the drawer once in the morning.

### SSH host key changed warning
**Meaning:** The SSH client's alert that a server's host key differs from the one saved in known_hosts. It often follows a reinstall or a reused IP address, but can also mean someone is intercepting the connection. Verify the new fingerprint before removing the old entry.
**Usage:** "The host key warning is expected, we rebuilt that VM yesterday, but compare the fingerprint anyway."
**Related:** known_hosts, TOFU (trust on first use), hash (fingerprint), man-in-the-middle attack
**Plain:** Your computer says the server does not look like the one it met before. Check why before you continue.
**Simple:** The shop you always visit suddenly has a different owner behind the counter. Maybe it was sold, maybe not, so ask first.

### Permission denied (publickey)
**Meaning:** The SSH error shown when the server accepts none of the keys the client offered and allows no other login method. Common causes are a wrong user name, the wrong key file, a missing entry in authorized_keys or bad file permissions. Verbose mode shows which keys were tried.
**Usage:** "Permission denied (publickey), run ssh -v and see whether it even offers your key."
**Related:** SSH (Secure Shell), authorized_keys, ssh-agent, SSH config
**Plain:** The server did not recognize any key your computer showed, so it refused the login.
**Simple:** You try every key on your ring at a door and none fits. Maybe wrong door, wrong ring, or nobody ever fitted a lock for your key.

### Ed25519 key
**Meaning:** A modern public-key type based on an elliptic curve, widely recommended for SSH. Keys and signatures are very short and signing is fast. Very old servers and devices may not support it.
**Usage:** "Generate an Ed25519 key for the new laptop and remove the old one from the servers."
**Related:** SSH (Secure Shell), ssh-keygen, public key and private key, elliptic curve cryptography
**Plain:** A newer, compact kind of digital key used to log in to servers.
**Simple:** A small modern door key that is just as secure as a heavy old one and easier to carry.

### SSH jump host (ProxyJump)
**Meaning:** A reachable server used to get to machines on a private network. With the ProxyJump option the client opens a connection through it to the target, and the inner session stays encrypted end to end, so private keys need not be copied to the jump host.
**Usage:** "The database box has no public IP, go through the bastion with ssh -J."
**Related:** bastion host, SSH config, port forwarding, private network
**Plain:** You first connect to a gatekeeper computer, which passes you on to machines that cannot be reached directly.
**Simple:** You can't call an office extension directly, so the reception desk connects you through.

### scp and rsync over SSH
**Meaning:** Two command-line ways to copy files between machines through an SSH login. scp simply copies the named files. rsync compares both sides and sends only what changed, can resume partial transfers and suits repeated deployments.
**Usage:** "Use rsync for the build folder, scp would upload all of it every single time."
**Related:** SSH (Secure Shell), SFTP, delta transfer, deployment
**Plain:** Tools that move files safely to or from another computer.
**Simple:** scp photocopies the whole binder each time. rsync only replaces the pages that changed.

### certificate signing request (CSR)
**Meaning:** A file you send to a certificate authority to get a certificate. It holds your public key, the names the certificate should cover and a signature made with your private key. The private key itself stays on your machine.
**Usage:** "Regenerate the CSR with the www name included, otherwise the new certificate won't cover it."
**Related:** certificate authority, public key and private key, subject alternative name, certificate
**Plain:** An application form for a website ID. You send the public part of your key and keep the secret part.
**Simple:** A passport application with your photo: you submit what should be printed on the document, and your house keys stay home.

### domain, organization and extended validation (DV, OV, EV)
**Meaning:** Three levels of checking before a certificate is issued. DV only confirms control of the domain, OV also checks that the organization exists, and EV adds stricter legal checks. All three give the same encryption strength.
**Usage:** "A DV certificate is enough for this API, nobody is going to inspect the company name."
**Related:** certificate authority, certificate, ACME, padlock icon
**Plain:** Some certificates only show that you control the web address. Others also show that a real company stands behind it.
**Simple:** A library card may only check your address, while opening a bank account checks who you really are.

### Certbot
**Meaning:** A free command-line client that uses the ACME protocol to request and renew certificates, most often from Let's Encrypt. It proves domain control by an HTTP or DNS challenge and can configure some web servers.
**Usage:** "Run a Certbot dry run so we know renewal works before the certificate runs out."
**Related:** Let's Encrypt, ACME, certificate, DNS challenge
**Plain:** A program that gets a website's security certificate for free and keeps renewing it.
**Simple:** An assistant who renews your parking permit before it expires and sticks the new one on the windshield.

### internal CA (private certificate authority)
**Meaning:** A certificate authority run by an organization for its own services and devices. It issues certificates for internal names, and only machines that have its root installed trust them. Its private key needs strong protection.
**Usage:** "The intranet tool uses our internal CA, so laptops need the root certificate before it loads cleanly."
**Related:** trust store (root store), intermediate certificate, mTLS, client certificate
**Plain:** A company's own office for issuing digital IDs that its computers accept. CA means certificate authority.
**Simple:** A staff badge is accepted at every door in your firm but means nothing at the building next door.

### trust store (root store)
**Meaning:** The list of root certificates that an operating system, browser or runtime accepts as starting points of trust. A server certificate is valid only if its chain ends at one of them. Programs may use different stores on one machine.
**Usage:** "The browser is happy but the Java service fails, it has its own trust store without our root."
**Related:** certificate authority, certificate chain, internal CA, unable to get local issuer certificate
**Plain:** A device's built-in list of organizations whose digital IDs it believes.
**Simple:** A doorman's list of which ID issuers are accepted. A card from anyone else is turned away.

### mkcert
**Meaning:** A small tool for development that creates a local certificate authority, adds it to the machine's trust stores and issues certificates for names such as localhost. Its root key must not be shared, and it is not meant for production.
**Usage:** "Use mkcert so the local site runs on HTTPS without browser warnings."
**Related:** internal CA, trust store, localhost, self-signed certificate
**Plain:** A helper that gives programmers a working secure address on their own computer for testing.
**Simple:** A visitor badge you print for your own house: accepted at home, worthless anywhere else.

### NET::ERR_CERT_AUTHORITY_INVALID
**Meaning:** A Chromium browser error saying the certificate chain does not end in a trusted authority. Typical causes are a self-signed certificate, a missing intermediate, an internal CA that is not installed, or something intercepting traffic.
**Usage:** "ERR_CERT_AUTHORITY_INVALID only on the office network, that smells like the inspecting proxy."
**Related:** trust store, self-signed certificate, incomplete certificate chain, TLS inspection
**Plain:** The browser does not trust whoever issued the site's ID, so it warns you before opening the page.
**Simple:** A guard gets an ID card issued by a club he has never heard of and will not accept it.

### NET::ERR_CERT_DATE_INVALID
**Meaning:** A Chromium browser error meaning the current time is outside the certificate's validity period. Usually the certificate has expired, but a wrong clock on the visitor's device causes the same message.
**Usage:** "Only one user sees ERR_CERT_DATE_INVALID, ask them to check the date on their laptop."
**Related:** certificate expiry, NTP, Certbot, certificate
**Plain:** The site's ID is out of date, or your device thinks it is a different day than it is.
**Simple:** A ticket is refused because it ran out, or because the inspector's watch shows the wrong date.

### NET::ERR_CERT_COMMON_NAME_INVALID
**Meaning:** A Chromium browser error meaning the certificate does not cover the host name in the address bar. Modern browsers check the subject alternative names, not the old common name field.
**Usage:** "We get ERR_CERT_COMMON_NAME_INVALID on the www host, the certificate only lists the bare domain."
**Related:** subject alternative name, wildcard certificate, SNI, certificate signing request
**Plain:** The site showed an ID made out to a different web address.
**Simple:** You come to collect a parcel with an ID card that has a different name than the label.

### unable to get local issuer certificate
**Meaning:** An OpenSSL verification error, also seen in curl, Node.js, Python and git, meaning the program cannot find the certificate that signed the one it received. The server may omit an intermediate, or the client's trust store lacks the root.
**Usage:** "curl says unable to get local issuer certificate, check whether the server sends the intermediate."
**Related:** incomplete certificate chain, trust store (root store), intermediate certificate, OpenSSL
**Plain:** The program cannot trace the site's ID back to anyone it already trusts.
**Simple:** A reference letter is signed by someone unknown, and nobody included the note saying who vouches for that person.

### incomplete certificate chain
**Meaning:** A server setup that sends its own certificate without the needed intermediate certificates. Some browsers cover the gap from a cache or by fetching the missing one, while other clients fail, so the fault looks random.
**Usage:** "It works in my browser but the mobile app rejects it, classic incomplete chain."
**Related:** intermediate certificate, certificate chain, trust store, unable to get local issuer certificate
**Plain:** The website shows its own ID but forgets the paper that connects it to a trusted issuer.
**Simple:** A family tree with one generation missing: you cannot show that the youngest descends from the ancestor.

### handshake failure (SSL_ERROR_HANDSHAKE_FAILURE_ALERT)
**Meaning:** An error meaning one side aborted the TLS handshake, usually with a handshake_failure alert. Firefox shows it as SSL_ERROR_HANDSHAKE_FAILURE_ALERT. Often client and server share no protocol version or cipher suite, but a missing SNI name or a required client certificate can cause it too.
**Usage:** "Handshake failure from the old terminal, it only speaks TLS 1.0 and we turned that off."
**Related:** cipher suite mismatch, TLS version negotiation, SNI, TLS alert
**Plain:** The two computers could not agree on how to talk securely, so they gave up right at the start.
**Simple:** Two people want a private chat but share no language, so the conversation never starts.

### wrong version number (TLS error)
**Meaning:** An OpenSSL error that usually means the bytes received were not TLS at all. A typical cause is speaking HTTPS to a port that answers plain HTTP, or a proxy setting that uses https where the proxy expects http.
**Usage:** "Wrong version number just means that port is serving plain HTTP, change the URL."
**Related:** OpenSSL, HTTPS, HTTP_PROXY and NO_PROXY, ERR_SSL_PROTOCOL_ERROR
**Plain:** One side expected a scrambled conversation and got ordinary text. The message is misleading about the cause.
**Simple:** You expect a coded message, receive a normal postcard, and your decoder complains that the code is the wrong edition.

### ERR_SSL_PROTOCOL_ERROR
**Meaning:** A browser error saying the server's reply during the secure connection setup was invalid. Common reasons include TLS not being enabled on that port, a broken proxy or server configuration, or interference by security software.
**Usage:** "ERR_SSL_PROTOCOL_ERROR right after the deploy, make sure the server block actually has ssl enabled."
**Related:** TLS handshake, wrong version number (TLS error), reverse proxy, TLS alert
**Plain:** The browser tried to open a private connection and got an answer that made no sense.
**Simple:** You knock with the agreed signal and someone answers with gibberish, so you walk away.

### TLS alert
**Meaning:** A short TLS message reporting a problem or a normal closing. Names such as handshake_failure, unknown_ca or certificate_expired point to the cause. A close_notify alert says the sender is done, so truncation can be noticed.
**Usage:** "The capture shows the client sending an unknown_ca alert, so it is the client that rejects us."
**Related:** TLS handshake, handshake failure, packet capture, cipher suite
**Plain:** A brief signal inside a secure connection that says what went wrong or that the talk is over.
**Simple:** A referee's hand signal: one gesture tells everyone why play stopped.

### TLS version negotiation
**Meaning:** The part of the handshake where client and server settle on a protocol version. The client lists what it supports and the server picks one, normally the newest both allow. If none overlaps, the connection fails.
**Usage:** "Negotiation lands on TLS 1.2 because the middle appliance doesn't handle 1.3."
**Related:** TLS handshake, TLS 1.3, downgrade attack, cipher suite
**Plain:** Before talking, both computers agree which edition of the security rules to use.
**Simple:** Two players compare which game console they both own and then play on the newest shared one.

### downgrade attack
**Meaning:** An attack where someone in the path pushes both sides into an older or weaker version or cipher than they could use. It is prevented by disabling old versions, by TLS downgrade signals and by HSTS, which stops fallback to plain HTTP.
**Usage:** "Turn off the legacy versions completely, then there is nothing to downgrade to."
**Related:** TLS version negotiation, HSTS, man-in-the-middle attack, cipher suite
**Plain:** An intruder tricks two computers into using weaker protection that is easier to break.
**Simple:** Someone tells both of you the other one only has the flimsy old lock, so you both use it.

### cipher suite mismatch
**Meaning:** A connection failure where the client offers no set of encryption algorithms that the server is willing to use. It tends to appear after hardening a server, or with very old clients and devices.
**Usage:** "After we trimmed the cipher list, the label printer can't connect, cipher suite mismatch."
**Related:** cipher suite, handshake failure, TLS version negotiation, SSL Labs test
**Plain:** The two computers have no scrambling method in common.
**Simple:** One person only pays by check and the shop only takes cards, so no sale happens.

### SSL Labs test
**Meaning:** A free online check from Qualys SSL Labs that connects to a public HTTPS server and grades its certificate chain, protocol versions, cipher suites and known weaknesses. It cannot reach hosts on private networks.
**Usage:** "Run the SSL Labs test after the change and make sure we didn't lose the A grade."
**Related:** cipher suite, incomplete certificate chain, HSTS, TLS version negotiation
**Plain:** A website that examines how safely another website sets up its connections and gives it a school-style grade.
**Simple:** A home inspector tries the doors and windows and hands you a report card.

### DTLS (Datagram TLS)
**Meaning:** A version of TLS adapted to run over datagrams such as UDP, where packets can be lost or reordered. It adds its own handshake retransmission and sequence handling. WebRTC and some VPNs use it.
**Usage:** "The call media is keyed over DTLS, so a blocked handshake means no audio."
**Related:** TLS, UDP, WebRTC, SRTP
**Plain:** The same kind of protection web pages use, made to fit quick messages that may get lost on the way.
**Simple:** Secure mail sent as separate postcards: each is protected on its own, so one missing card doesn't stop the others.

### STARTTLS
**Meaning:** A command that turns an already open plain-text connection into a TLS one, used by mail and directory protocols such as SMTP, IMAP and LDAP. Unless TLS is required, an attacker can remove the offer and keep traffic readable.
**Usage:** "Require STARTTLS on the submission port, don't just offer it."
**Related:** opportunistic encryption, SMTP ports (25, 465, 587), implicit TLS, downgrade attack
**Plain:** Two computers begin chatting openly and then agree to switch to a private mode.
**Simple:** You start a talk in the hallway and say "let's step into the office" before anything private.

### opportunistic encryption
**Meaning:** Encrypting a connection whenever the other side supports it, and otherwise continuing unencrypted, often without strict identity checks. It stops casual eavesdropping but not an active attacker who blocks or impersonates.
**Usage:** "Server-to-server mail is often only opportunistic encryption, unless a policy enforces it."
**Related:** STARTTLS, MTA-STS, downgrade attack, man-in-the-middle attack
**Plain:** Use a private channel if possible, but send anyway if not. It helps, but promises nothing.
**Simple:** You close the office door if there is one, and talk in the open if there isn't.

### end-to-end encryption vs transport encryption
**Meaning:** Transport encryption protects each network hop, so servers in between can decrypt and read the data. End-to-end encryption locks content on the sender's device and unlocks it only on the recipient's, so relaying servers see only ciphertext and metadata.
**Usage:** "We have TLS to the chat server, but that is transport encryption, not end-to-end."
**Related:** encryption in transit, TLS, metadata, TLS re-encryption
**Plain:** In one case the company in the middle can read your messages. In the other, only you and the person you write to can.
**Simple:** A courier who opens and reseals your letter at each depot, compared with a locked box only your friend can open.

### TLS passthrough
**Meaning:** A proxy or load balancer setting that forwards the encrypted stream to the backend without decrypting it. The backend holds the certificate. The proxy can route by SNI but cannot see paths or headers.
**Usage:** "Use passthrough for that service, it needs to see the client certificate itself."
**Related:** TLS termination, SNI, layer 4 load balancer, client certificate
**Plain:** The middle server hands the sealed traffic straight on without opening it.
**Simple:** A mailroom reads the name on the envelope and forwards it unopened.

### TLS re-encryption (edge to origin)
**Meaning:** A setup where a proxy or CDN ends the client's TLS connection, reads the request, then opens a second TLS connection to the origin server. The traffic is protected on both legs but visible inside the proxy. The origin certificate should be verified.
**Usage:** "Don't let the CDN talk plain HTTP to us, turn on re-encryption and verify our certificate."
**Related:** TLS termination, reverse proxy, CDN, origin server
**Plain:** A middle server unlocks your message, looks at it, and locks it again before sending it on.
**Simple:** A secretary opens a sealed letter, sorts it, puts it in a new sealed envelope and sends it to the boss.

### client certificate
**Meaning:** A certificate that a client presents during the TLS handshake to prove which device, service or user it is. The server checks it against an authority it trusts. Using certificates on both sides is called mutual TLS.
**Usage:** "The partner API answers with a 400 until our client certificate is configured."
**Related:** mTLS, internal CA, TLS handshake, API key
**Plain:** A digital ID that the visitor shows to the server, not only the other way round.
**Simple:** A gym that checks your member card at the door, while you already see its sign above it.

### OpenSSL, BoringSSL and LibreSSL
**Meaning:** Libraries that implement TLS and cryptographic functions. OpenSSL is the widely used original line, BoringSSL is Google's trimmed fork used in Chrome and Android, and LibreSSL is a cleanup fork from the OpenBSD project. Their options and APIs differ.
**Usage:** "That command flag fails on your Mac because the system tool is LibreSSL, not OpenSSL."
**Related:** TLS, cipher suite, Heartbleed, cryptographic library
**Plain:** Ready-made code that programs use to set up secure connections, in three related versions.
**Simple:** Three editions of one cookbook: mostly the same dishes, with some pages removed or rewritten.

### Heartbleed
**Meaning:** A flaw in OpenSSL disclosed in 2014 that let a remote party read pieces of server memory through the TLS heartbeat feature, possibly including keys and passwords. It is fixed by updating, then replacing exposed certificates and secrets.
**Usage:** "That appliance still runs a build from before the Heartbleed fix, patch it and reissue the certificate."
**Related:** OpenSSL, buffer over-read, certificate revocation, patching
**Plain:** A famous mistake in widely used security software that could spill private information from servers.
**Simple:** You ask a clerk to repeat one word but claim it was a long one, and they read on into their private notes.

### POODLE and BEAST
**Meaning:** Attacks on old encryption modes in SSL 3.0 and early TLS that could reveal parts of protected data, such as session cookies. The defense is to disable SSL 3.0 and TLS 1.0 and 1.1 and to use modern AEAD ciphers.
**Usage:** "The scanner still mentions POODLE because one listener accepts SSL 3.0."
**Related:** downgrade attack, TLS version negotiation, AEAD, CBC mode
**Plain:** Two well-known weaknesses that showed the oldest secure connection rules should no longer be used.
**Simple:** Once an old lock model is shown to open with a trick, you replace it everywhere.

### ML-KEM and ML-DSA
**Meaning:** Two lattice-based algorithms standardized by NIST to resist attacks by future quantum computers. ML-KEM establishes shared keys and ML-DSA makes signatures. TLS and SSH deployments often pair ML-KEM with a classical exchange in a hybrid.
**Usage:** "Our browser traffic already uses a hybrid with ML-KEM, signatures are the next step."
**Related:** post-quantum cryptography, Diffie-Hellman, harvest now, decrypt later, digital signature
**Plain:** Newer math for locking and signing data that is designed to hold up against very powerful future computers.
**Simple:** Changing to a new kind of lock before anyone has built the tool that opens the old one.

### harvest now, decrypt later
**Meaning:** The strategy of recording encrypted traffic today in order to break it once stronger methods, such as large quantum computers, exist. It matters for data that must stay secret for many years, and is countered by post-quantum key exchange now.
**Usage:** "These records are sensitive for decades, so harvest now, decrypt later is a real concern for us."
**Related:** ML-KEM and ML-DSA, forward secrecy, post-quantum cryptography, packet capture
**Plain:** Someone saves your scrambled messages today, hoping to unscramble them years later.
**Simple:** A thief carries off a locked safe and waits until a tool that opens it is invented.

### TOFU (trust on first use)
**Meaning:** Accepting a server's identity on the first connection without outside proof, saving it, and warning if it ever changes. SSH host keys often work this way. The weak point is the very first contact.
**Usage:** "With TOFU the first login is the risky one, publish the host fingerprints so people can check."
**Related:** known_hosts, SSH host key changed warning, hash (fingerprint), certificate pinning
**Plain:** You believe who someone is the first time you meet and notice if a different one shows up later.
**Simple:** You don't check a new neighbor's ID, but you would notice a stranger opening their door next month.
