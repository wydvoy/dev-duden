### IPsec
**Meaning:** Suite of protocols securing IP communications by authenticating and encrypting each IP packet in a data stream.
**Usage:** "Site-to-site VPN uses IPsec with ESP and AH: AH provides integrity, ESP provides encryption."
**Related:** AH, ESP, IKE, SA, transform set

### AH (Authentication Header)
**Meaning:** IPsec protocol providing connectionless integrity and authentication of IP packets, but no confidentiality.
**Usage:** "AH ensures the packet wasn't tampered with: but the payload is still plaintext."
**Related:** IPsec, ESP, integrity, authentication, no encryption

### ESP (Encapsulating Security Payload)
**Meaning:** IPsec protocol providing confidentiality (encryption), authentication, and optional connectionless integrity.
**Usage:** "ESP encrypts the payload: the packet provides confidentiality and authentication."
**Related:** IPsec, AH, confidentiality, encryption, SA

### IKE (Internet Key Exchange)
**Meaning:** Protocol automatically establishing Security Associations (SAs) for IPsec, using Diffie-Hellman or ECDH.
**Usage:** "IKE Phase 1 creates the secure channel: Phase 2 negotiates the IPsec SAs."
**Related:** Key exchange, SA, Phase 1/Phase 2, DH

### SA (Security Association)
**Meaning:** Defined set of security parameters (protocol, SPI, keys, SA direction) for securing traffic with IPsec.
**Usage:** "The outbound SA uses ESP with AES-GCM: the packet is encrypted and authenticated."
**Related:** IPsec, ESP, AH, keys, parameters

### Transform Set
**Meaning:** Combination of IPsec security protocols and algorithms (e.g., ESP-AES256-SHA256) applied to a data stream.
**Usage:** "The transform set defines ESP-AES256-SHA256: the packet is encrypted and authenticated."
**Related:** IPsec, algorithm, ESP, AH, combination

### Phase 1
**Meaning:** First IKE phase creating a bidirectional authenticated channel (ISAKMP SA) between peers.
**Usage:** "Phase 1 negotiates the IKE SA: the channel is encrypted with AES-256."
**Related:** IKE, bidirectional, authenticated, channel

### Phase 2
**Meaning:** Second IKE phase negotiating IPsec SAs (transform sets, SPIs, keys) for protecting data traffic.
**Usage:** "Phase 2 negotiates the IPsec SAs: the data traffic is protected."
**Related:** IKE, IPsec, SAs, transform set, data protection

### IKEv1
**Meaning:** First version of the Internet Key Exchange protocol, widely deployed but with known limitations.
**Usage:** "IKEv1 is still seen on legacy devices: IKEv2 is preferred for new deployments."
**Related:** IKE, version, interoperability, legacy

### IKEv2
**Meaning:** Second version of IKE, more secure, with NAT-Detection, MORE, and improved key exchange.
**Usage:** "IKEv2 supports MORE and NAT-Detection: the connection is more robust."
**Related:** IKE, version, MORE, NAT-D, robust

### NAT-D (NAT Discovery)
**Meaning:** IKE mechanism detecting and traversing NAT devices, using keepalive messages to maintain the tunnel.
**Usage:** "NAT-D keeps the tunnel alive: the keepalive packets traverse the NAT."
**Related:** IKE, NAT, keepalive, traversal, maintain

### MORE (Mode Negotiation)
**Meaning:** IKEv2 extension allowing negotiation of additional payload types beyond the basic exchange.
**Usage:** "MORE allows the IKEv2 exchange to carry: additional security associations."
**Related:** IKEv2, extension, negotiation, payload types

### Quick Mode
**Meaning:** IKE Phase 2 exchange negotiating IPsec SAs, following Main Mode or Aggressive Mode Phase 1.
**Usage:** "Quick Mode negotiates the IPsec SA: the SPI is chosen and keys are derived."
**Related:** IKE, Phase 2, SA, SPI, key derivation

### Main Mode
**Meaning:** IKE Phase 1 exchange using three messages to authenticate both peers and establish the ISAKMP SA.
**Usage:** "Main Mode provides full authentication: the identity of both peers is verified."
**Related:** IKE, Phase 1, authentication, three messages

### Aggressive Mode
**Meaning:** IKE Phase 1 exchange using fewer messages (one instead of three), trading security for speed.
**Usage:** "Aggressive Mode completes Phase 1 in one round-trip: less secure but faster."
**Related:** IKE, Phase 1, one round-trip, faster, less secure

### IKED (IKE Daemon)
**Meaning:** Background process implementing the IKE protocol, typically on routers and firewalls.
**Usage:** "The iked daemon handles IKE: the IPsec SAs are established automatically."
**Related:** IKE, daemon, router, firewall, automation

### IPsec Tunnel Mode
**Meaning:** IPsec mode where the entire original IP packet is encapsulated within a new IP packet, keeping the original header hidden.
**Usage:** "Tunnel mode encapsulates the original packet: the inner header is protected."
**Related:** Tunnel mode, original packet, inner header, confidentiality

### IPsec Transport Mode
**Meaning:** IPsec mode where only the IP payload is encrypted and authenticated, leaving the original IP header exposed.
**Usage:** "Transport mode protects the payload: the original header is visible."
**Related:** Transport mode, payload, original header, exposure

### IPsec Gateway
**Meaning:** Device at the boundary of a security domain that terminates or initiates IPsec tunnels.
**Usage:** "The IPsec gateway terminates the site-to-site tunnel: the traffic is decrypted."
**Related:** Device, boundary, terminate, initiate, tunnel

### IPsec Headend
**Meaning:** Central device terminating multiple IPsec tunnels, often in a hub-and-spoke or full-mesh topology.
**Usage:** "The headend manages 50 spoke tunnels: the traffic is decrypted and forwarded."
**Related:** Gateway, central, tunnels, hub-and-spoke, full-mesh

### Crypto ACL
**Meaning:** Access control list defining which traffic should be protected by IPsec, often used to select interesting traffic.
**Usage:** "The crypto ACL permits only the subnet: other traffic is sent in the clear."
**Related:** ACL, interesting traffic, select, IPsec

### Interesting Traffic
**Meaning:** Traffic matching the crypto ACL that triggers IPsec SA establishment and encryption.
**Usage:** "Only the interesting traffic triggers the IPsec SA: the rest flows unprotected."
**Related:** Crypto ACL, trigger, SA, unprotected

### SA Lifetime
**Meaning:** Time or byte limit after which an IPsec SA is expired and re-keyed, preventing long-term key usage.
**Usage:** "The SA lifetime is 1 hour or 4096 MB: whichever comes first."
**Related:** Lifetime, re-key, byte limit, expiration

### Rekey
**Meaning:** Process of generating new IPsec SA keys, typically triggered by SA lifetime expiration or manual initiation.
**Usage:** "The rekey generates new ESP keys: the old keys are discarded."
**Related:** SA lifetime, new keys, old keys, discard

### Dead Peer Detection
**Meaning:** Mechanism detecting when an IPsec peer becomes unresponsive, tearing down the tunnel and triggering re-key.
**Usage:** "DPD detects the dead peer: the tunnel is torn down and re-keyed."
**Related:** Peer, unresponsive, tunnel, tear down, re-key

### Manual SA
**Meaning:** IPsec Security Association configured manually (keys and SPIs), not negotiated via IKE.
**Usage:** "Manual SA is used for testing: the keys are configured on both peers."
**Related:** IKE, negotiated, manual, configured

### IPsec Proposal
**Meaning:** List of security parameters (encryption, authentication, protocol) proposed during IKE Phase 2 Quick Mode.
**Usage:** "The proposal includes ESP-AES256-SHA256: the peer accepts or rejects."
**Related:** IKE, Phase 2, parameters, encryption, authentication

### IPsec Policy
**Meaning:** Administrative configuration defining which traffic is protected, by which IPsec parameters, and on which interfaces.
**Usage:** "The IPsec policy applies ESP to the LAN subnet: the traffic is encrypted."
**Related:** Configuration, which traffic, parameters, interfaces

### GRE over IPsec
**Meaning:** GRE tunnel encapsulated within IPsec, providing the flexibility of GRE with the security of IPsec.
**Usage:** "GRE over IPsec carries the routing traffic: IPsec provides the security on top."
**Related:** GRE, IPsec, tunneling, security, routing

### L2TP over IPsec
**Meaning:** L2TP tunnel secured by IPsec, providing the PPP emulation of L2TP with IPsec encryption and authentication.
**Usage:** "L2TP over IPsec: the PPP session is encrypted and authenticated."
**Related:** L2TP, PPP, encryption, authentication, security

### SSL-VPN
**Meaning:** VPN solution using SSL/TLS to provide secure remote access, typically via a web browser without native client software.
**Usage:** "The SSL-VPN portal provides web-based access: no client required."
**Related:** SSL/TLS, remote access, web browser, no client

### IPsec-NAT Traversal
**Meaning:** Technique allowing IPsec packets to traverse NAT devices, often using UDP encapsulation of ESP.
**Usage:** "NAT traversal encapsulates ESP in UDP: the NAT device allows the passage."
**Related:** NAT, ESP, UDP, encapsulation, traversal

### XAUTH (Extended Authentication)
**Meaning:** IKE extension prompting for additional user credentials (e.g., password, OTP) after the initial IKE authentication.
**Usage:** "XAUTH prompts for the password: the user enters credentials after IKE Main Mode."
**Related:** IKE, authentication, credentials, OTP, password

### EAP-TLS
**Meaning:** EAP method using certificates for authentication, often used in wireless and VPN contexts.
**Usage:** "EAP-TLS uses client and server certificates: strong mutual authentication."
**Related:** EAP, certificates, mutual, authentication

### IKE POLICY
**Meaning:** Set of parameters (encryption, hash, DH group, lifetime) proposed by an IKE implementation during Phase 1/Phase 2.
**Usage:** "The IKE policy proposes AES-256, SHA256, and 2048-bit MODP: the peer matches."
**Related:** Phase 1/Phase 2, parameters, peer, match

### IKE PROPOSAL
**Meaning:** Specific combination of cryptographic algorithms and parameters offered during IKE negotiation.
**Usage:** "The IKE proposal includes AES-128, SHA1, and 1536-bit MODP: the peer selects."
**Related:** Algorithm, encryption, hash, DH group, negotiation

### IKE AUTH
**Meaning:** IKE authentication phase verifying the identities of both peers, using pre-shared keys or certificates.
**Usage:** "IKE AUTH verifies the identities: the pre-shared key is validated."
**Related:** Authentication, identity, PSK, certificate

### IKE SA
**Meaning:** ISAKMP Security Association, protecting the IKE control channel itself, established in Phase 1.
**Usage:** "The IKE SA protects the IKE messages: the channel is secure."
**Related:** ISAKMP, control channel, Phase 1, protected

### Child SA
**Meaning:** IPsec Security Association protecting the actual data traffic, established in Phase 2 Quick Mode.
**Usage:** "The Child SA protects the data: the ESP header and payload are encrypted."
**Related:** IPsec, data traffic, Phase 2, encrypted

### IKE Lifetime
**Meaning:** Duration or byte limit for which an IKE SA remains valid, after which a new Phase 1 exchange is needed.
**Usage:** "The IKE lifetime is 8 hours: after that, a new Main Mode starts."
**Related:** Phase 1, duration, byte limit, new exchange

### IKE Keepalive
**Meaning:** Short payload sent periodically on the IKE SA to detect peer liveness, preventing stale SAs.
**Usage:** "The IKE keepalive detects the dead peer: the tunnel is torn down."
**Related:** Peer, liveness, detection, tunnel, stale

### IKE NAT Traversal
**Meaning:** UDP encapsulation of IKE messages allowing IKE to traverse NAT devices, similar to IPsec NAT-D.
**Usage:** "IKE NAT traversal uses UDP encapsulation: the NAT device forwards the packets."
**Related:** NAT, UDP, encapsulation, traversal, IKE

### IPsec SPI (Security Parameter Index)
**Meaning:** 32-bit value in the IPsec header identifying which SA should be used to process the packet.
**Usage:** "The SPI is chosen during IKE: the receiver uses it to look up the SA."
**Related:** IPsec, SA, 32-bit, identifier, receiver

### IPsec Sequence Number
**Meaning:** 32-bit field in ESP providing anti-replay protection, ensuring packets are processed in order.
**Usage:** "The sequence number prevents replay: the receiver tracks the highest number seen."
**Related:** ESP, anti-replay, order, protection, receiver

### IPsec Anti-Replay
**Meaning:** Mechanism rejecting out-of-order or duplicate ESP packets, using the sequence number field.
**Usage:** "Anti-replay rejects the old sequence number: the packet is dropped."
**Related:** ESP, sequence number, out-of-order, duplicate

### IPsec PFS (Perfect Forward Secrecy)
**Meaning:** IPsec feature ensuring that compromise of long-term keys does not disclose past session keys, using Diffie-Hellman exchange.
**Usage:** "PFS ensures: even if the long-term key is compromised, past session keys remain safe."
**Related:** Long-term key, session key, compromise, Diffie-Hellman

### IPsec DH Group
**Meaning:** Diffie-Hellman group identifier used for key exchange in IKE, determining the strength of the exchanged secret.
**Usage:** "The DH group is 14 (2048-bit MODP): a balance of security and performance."
**Related:** Key exchange, group, strength, performance, MODP

### IPsec Cipher
**Meaning:** Symmetric encryption algorithm used within ESP, such as AES-128, AES-256, ChaCha20.
**Usage:** "The cipher is AES-256-GCM: the payload is encrypted with authenticated encryption."
**Related:** Encryption, algorithm, ESP, AES, GCM

### IPsec Auth
**Meaning:** Authentication algorithm used within ESP or AH, such as SHA-256, SHA-384, SHA-512, or HMAC-MD5.
**Usage:** "The auth is HMAC-SHA256: the packet integrity is verified."
**Related:** Authentication, algorithm, ESP, AH, integrity

### IPsec Key
**Meaning:** Secret value used by the IPsec cipher and auth algorithms, negotiated via IKE or configured manually.
**Usage:** "The key is derived during IKE: the encryption and auth use the same key material."
**Related:** Derived, IKE, encryption, auth, material

### IPsec SA Direction
**Meaning:** Distinguishing inbound from outbound SAs, as IPsec applies differently to each direction.
**Usage:** "The outbound SA uses ESP with AES-256: the inbound SA uses the reverse."
**Related:** Inbound, outbound, direction, SA

### IPsec SA SPI Outbound
**Meaning:** Outbound Security Parameter Index, uniquely identifying the outbound SA for the traffic flow.
**Usage:** "The outbound SPI is 0x12345678: the receiver matches it on inbound packets."
**Related:** Outbound, SPI, uniquely identifying, receiver

### IPsec SA SPI Inbound
**Meaning:** Inbound Security Parameter Index, uniquely identifying the inbound SA for the traffic flow.
**Usage:** "The inbound SPI is 0x87654321: the sender matches it on outbound packets."
**Related:** Inbound, SPI, uniquely identifying, sender

### IPsec SA Replay Window
**Meaning:** Size of the anti-replay window, typically 32 or 64 entries, tracking recent sequence numbers.
**Usage:** "The replay window is 64 entries: sequence numbers outside are rejected."
**Related:** Anti-replay, window, entries, sequence numbers, rejected

### IPsec SA Replay Protection
**Meaning:** Ensuring each packet is processed only once, using the sequence number and replay window.
**Usage:** "Replay protection rejects duplicate sequence numbers: the packet is dropped."
**Related:** Anti-replay, duplicate, sequence number, protection

### IPsec SA Replay Timeout
**Meaning:** Time window within which a replayed packet must arrive to be considered valid.
**Usage:** "The replay timeout is 60 seconds: packets arriving after are rejected."
**Related:** Anti-replay, timeout, valid, packets

### IPsec SA Replay Detection
**Meaning:** Process of detecting replayed packets by checking the sequence number against the received set.
**Usage:** "Replay detection checks the sequence number: the packet is accepted or rejected."
**Related:** Anti-replay, detection, sequence number, accepted

### IPsec SA Replay Memory
**Meaning:** Data structure storing recently seen sequence numbers, typically implemented as a sliding window.
**Usage:** "The replay memory stores the last 64 sequence numbers: new packets are checked against it."
**Related:** Anti-replay, memory, sliding window, sequence numbers

### IPsec SA Replay Index
**Meaning:** Index within the replay memory tracking the most recent sequence numbers, often circular.
**Usage:** "The replay index wraps around: the oldest entry is overwritten."
**Related:** Anti-replay, circular, overwrite, oldest entry

---
(continues on next page)