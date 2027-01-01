### IPsec
**Meaning:** Suite of protocols securing IP communications by authenticating and encrypting each IP packet in a data stream.
**Usage:** "Site-to-site VPN uses IPsec with ESP and AH: AH provides integrity, ESP provides encryption."
**Related:** AH, ESP, IKE, SA
**Plain:** IPsec is a set of rules that protects network traffic by checking where each packet came from and encrypting it, so it can't be read or changed on the way.
**Simple:** Every letter between two offices travels in a locked, sealed box that only the other office can open and verify.

### AH (Authentication Header)
**Meaning:** IPsec protocol providing connectionless integrity and authentication of IP packets, but no confidentiality.
**Usage:** "AH ensures the packet wasn't tampered with: but the payload is still plaintext."
**Related:** IPsec, ESP, integrity, authentication
**Plain:** The Authentication Header proves a packet came from the expected sender and wasn't changed on the way. It does not hide the contents, so anyone can still read them.
**Simple:** A postcard with a tamper-proof seal: you know nobody changed it, but the mail carrier can still read it.

### ESP (Encapsulating Security Payload)
**Meaning:** IPsec protocol providing confidentiality (encryption), authentication, and optional connectionless integrity.
**Usage:** "ESP encrypts the payload: the packet provides confidentiality and authentication."
**Related:** IPsec, confidentiality, encryption, SA
**Plain:** ESP encrypts a packet's contents so others can't read them, and can also check who sent it and that it wasn't changed.
**Simple:** A letter in a locked, sealed envelope: nobody can read it, and you can tell if someone opened it.

### IKE (Internet Key Exchange)
**Meaning:** Protocol automatically establishing Security Associations (SAs) for IPsec, using Diffie-Hellman or ECDH.
**Usage:** "IKE Phase 1 creates the secure channel: Phase 2 negotiates the IPsec SAs."
**Related:** Key exchange, SA, Phase 1/Phase 2, DH
**Plain:** IKE lets two devices agree automatically on the keys and settings for an IPsec connection, using a key exchange method so the secret never travels across the network.
**Simple:** Two office managers meet, agree on lock types and swap keys safely, so staff can send locked boxes between offices.

### SA (Security Association)
**Meaning:** Defined set of security parameters (protocol, SPI, keys, SA direction) for securing traffic with IPsec.
**Usage:** "The outbound SA uses ESP with AES-GCM: the packet is encrypted and authenticated."
**Related:** IPsec, ESP, AH, keys
**Plain:** A security association is an agreed bundle of settings, such as the protection method, keys and an ID number, for protecting traffic going one way between two devices.
**Simple:** Two friends agree: "Letters from me to you use the blue lock and this key, labelled box number 7."

### Transform Set
**Meaning:** Combination of IPsec security protocols and algorithms (e.g., ESP-AES256-SHA256) applied to a data stream.
**Usage:** "The transform set defines ESP-AES256-SHA256: the packet is encrypted and authenticated."
**Related:** IPsec, algorithm, ESP, AH
**Plain:** A transform set is a named combination of protection methods, such as which encryption and which checking method, applied to the traffic.
**Simple:** A recipe card: "wrap in foil, then a sealed bag," which every parcel follows before shipping.

### Phase 1
**Meaning:** First IKE phase creating a bidirectional authenticated channel (ISAKMP SA) between peers.
**Usage:** "Phase 1 negotiates the IKE SA: the channel is encrypted with AES-256."
**Related:** IKE, bidirectional, authenticated, channel
**Plain:** Phase 1 is the first step of IKE. Two devices prove who they are and build a protected two-way channel to use for the next negotiation step.
**Simple:** Two spies first check each other's ID and set up a secret phone line before discussing any plans.

### Phase 2
**Meaning:** Second IKE phase negotiating IPsec SAs (transform sets, SPIs, keys) for protecting data traffic.
**Usage:** "Phase 2 negotiates the IPsec SAs: the data traffic is protected."
**Related:** IKE, IPsec, SAs, transform set
**Plain:** Phase 2 is the second step of IKE. Using the protected channel from Phase 1, the two devices agree on the settings and keys that will protect the actual data.
**Simple:** Over their secret phone line, the spies agree which lock and key to use for every package they'll swap.

### IKEv1
**Meaning:** First version of the Internet Key Exchange protocol, widely deployed but with known limitations.
**Usage:** "IKEv1 is still seen on legacy devices: IKEv2 is preferred for new deployments."
**Related:** IKE, version, interoperability, legacy
**Plain:** IKEv1 is the first version of the protocol devices use to agree on IPsec keys and settings. It is still widely used but has known limitations.
**Simple:** An old car that still runs, but lacks features newer models have, so most people buy the newer model.

### IKEv2
**Meaning:** Second version of IKE, more secure, with NAT-Detection, MORE, and improved key exchange.
**Usage:** "IKEv2 supports MORE and NAT-Detection: the connection is more robust."
**Related:** IKE, version, MORE, NAT-D
**Plain:** IKEv2 is the second version of the protocol for agreeing on IPsec keys and settings. It is more secure, handles home routers that share one address, and improves key exchange.
**Simple:** A newer lock model is harder to break and still works when many houses share one front door.

### NAT-D (NAT detection payload)
**Meaning:** The IKE payload used to find out whether a NAT device sits between two VPN peers. Each side sends hashes of the addresses and ports it sees; if they don't match on the other end, the peers switch to NAT traversal and wrap ESP in UDP port 4500.
**Usage:** "The NAT-D hashes don't match, so there is a NAT in between and the tunnel moves to port 4500."
**Related:** IKE, NAT traversal, ESP, IKE Keepalive
**Plain:** A check at the start of a VPN connection that shows whether a router on the way rewrites addresses. If so, both sides switch to a method that passes through it.
**Simple:** Both people write down the return address they expect. If the envelope shows another one, someone relabeled it on the way.

### Quick Mode
**Meaning:** IKE Phase 2 exchange negotiating IPsec SAs, following Main Mode or Aggressive Mode Phase 1.
**Usage:** "Quick Mode negotiates the IPsec SA: the SPI is chosen and keys are derived."
**Related:** IKE, Phase 2, SA, SPI
**Plain:** Quick Mode is the IKE Phase 2 exchange. After Phase 1 has set up a protected channel, it agrees on the IPsec settings and keys for the actual data.
**Simple:** After the spies' secret phone line is up, a quick call settles which lock and key to use for each package.

### Main Mode
**Meaning:** IKE Phase 1 exchange using three messages to authenticate both peers and establish the ISAKMP SA.
**Usage:** "Main Mode provides full authentication: the identity of both peers is verified."
**Related:** IKE, Phase 1, authentication, three messages
**Plain:** Main Mode is a Phase 1 exchange of IKE that uses more messages to fully check both devices' identities, while keeping those identities hidden, before building the protected channel.
**Simple:** Two spies exchange passwords slowly in a back room, so nobody overhears who either of them is.

### Aggressive Mode
**Meaning:** IKE Phase 1 exchange using fewer messages (one instead of three), trading security for speed.
**Usage:** "Aggressive Mode completes Phase 1 in one round-trip: less secure but faster."
**Related:** IKE, Phase 1, one round-trip, faster
**Plain:** Aggressive Mode finishes IKE Phase 1 with fewer messages than Main Mode. It is faster, but gives up some protection, such as revealing identity details more openly.
**Simple:** Two spies shout their names and passwords across a busy café to save time; it's quick, but others may hear.

### IKED (IKE Daemon)
**Meaning:** Background process implementing the IKE protocol, typically on routers and firewalls.
**Usage:** "The iked daemon handles IKE: the IPsec SAs are established automatically."
**Related:** IKE, daemon, router, automation
**Plain:** The IKE daemon is a background program, usually on routers and firewalls, that runs IKE: it talks to other devices and sets up IPsec connections automatically.
**Simple:** A building's night receptionist who quietly greets visitors, checks their passes and hands out keys without anyone asking.

### IPsec Tunnel Mode
**Meaning:** IPsec mode where the entire original IP packet is encapsulated within a new IP packet, keeping the original header hidden.
**Usage:** "Tunnel mode encapsulates the original packet: the inner header is protected."
**Related:** Tunnel mode, original packet, inner header, confidentiality
**Plain:** In tunnel mode, IPsec wraps the whole original packet, including its address label, inside a new packet. The original addresses stay hidden while the packet travels.
**Simple:** You put a whole addressed envelope inside a bigger locked envelope with a new address, so nobody sees the original address.

### IPsec Transport Mode
**Meaning:** IPsec mode where only the IP payload is encrypted and authenticated, leaving the original IP header exposed.
**Usage:** "Transport mode protects the payload: the original header is visible."
**Related:** Transport mode, payload, original header, exposure
**Plain:** In transport mode, IPsec protects only the contents of a packet. The original address label stays visible so it can be routed normally.
**Simple:** The letter inside is locked away, but the envelope still shows who it's from and where it's going.

### IPsec Gateway
**Meaning:** Device at the boundary of a security domain that terminates or initiates IPsec tunnels.
**Usage:** "The IPsec gateway terminates the site-to-site tunnel: the traffic is decrypted."
**Related:** Device, boundary, terminate, initiate
**Plain:** An IPsec gateway sits at the edge of a network and starts or ends protected tunnels, encrypting traffic leaving and decrypting traffic coming in.
**Simple:** A border checkpoint where outgoing trucks get sealed and incoming sealed trucks are opened and checked.

### IPsec Headend
**Meaning:** Central device terminating multiple IPsec tunnels, often in a hub-and-spoke or full-mesh topology.
**Usage:** "The headend manages 50 spoke tunnels: the traffic is decrypted and forwarded."
**Related:** Gateway, central, tunnels, hub-and-spoke
**Plain:** An IPsec headend is a central device that ends many protected tunnels from other sites, often as the hub that branch offices all connect to.
**Simple:** A central post office that receives sealed bags from every branch office, opens them, and sends the mail on.

### Crypto ACL
**Meaning:** Access control list defining which traffic should be protected by IPsec, often used to select interesting traffic.
**Usage:** "The crypto ACL permits only the subnet: other traffic is sent in the clear."
**Related:** ACL, interesting traffic, select, IPsec
**Plain:** A crypto access list is a set of rules that picks which traffic must be protected by IPsec. Traffic that doesn't match is sent without that protection.
**Simple:** A mailroom rule: "anything for head office goes in a locked box"; everything else goes in normal envelopes.

### Interesting Traffic
**Meaning:** Traffic matching the crypto ACL that triggers IPsec SA establishment and encryption.
**Usage:** "Only the interesting traffic triggers the IPsec SA: the rest flows unprotected."
**Related:** Crypto ACL, trigger, SA, unprotected
**Plain:** Interesting traffic is traffic that matches the crypto access list. When it appears, it triggers setting up the IPsec connection and gets encrypted.
**Simple:** A letter addressed to head office makes the mailroom fetch the locked box; ordinary letters don't.

### SA Lifetime
**Meaning:** Time or byte limit after which an IPsec SA is expired and re-keyed, preventing long-term key usage.
**Usage:** "The SA lifetime is 1 hour or 4096 MB: whichever comes first."
**Related:** Lifetime, re-key, byte limit, expiration
**Plain:** An SA lifetime is a time or data limit on a security association. When it's reached, the association expires and new keys are made, so no key is used for too long.
**Simple:** A hotel key card works only until checkout, or after a set number of uses, then you must get a new one.

### Rekey
**Meaning:** Process of generating new IPsec SA keys, typically triggered by SA lifetime expiration or manual initiation.
**Usage:** "The rekey generates new ESP keys: the old keys are discarded."
**Related:** SA lifetime, new keys, old keys, discard
**Plain:** Rekeying creates fresh keys for an IPsec connection, usually because the old ones reached their lifetime limit, or because someone started it by hand. The old keys are then thrown away.
**Simple:** Every month the office changes its door codes and gives staff new ones, so old codes stop working.

### Dead Peer Detection
**Meaning:** Mechanism detecting when an IPsec peer becomes unresponsive, tearing down the tunnel and triggering re-key.
**Usage:** "DPD detects the dead peer: the tunnel is torn down and re-keyed."
**Related:** Peer, unresponsive, tunnel, re-key
**Plain:** Dead peer detection notices when the device at the other end of an IPsec tunnel has stopped answering. The tunnel is then taken down and set up again with fresh keys.
**Simple:** On a walkie-talkie you ask "still there?"; with no reply, you hang up and try to reconnect.

### Manual SA
**Meaning:** IPsec Security Association configured manually (keys and SPIs), not negotiated via IKE.
**Usage:** "Manual SA is used for testing: the keys are configured on both peers."
**Related:** IKE, negotiated, manual, configured
**Plain:** A manual SA is an IPsec security association whose keys and ID numbers someone types in on both devices, instead of letting IKE negotiate them.
**Simple:** Instead of agreeing on a lock code by phone, you write the code on paper and hand-deliver it to both offices.

### IPsec Proposal
**Meaning:** List of security parameters (encryption, authentication, protocol) proposed during IKE Phase 2 Quick Mode.
**Usage:** "The proposal includes ESP-AES256-SHA256: the peer accepts or rejects."
**Related:** IKE, Phase 2, encryption, authentication
**Plain:** An IPsec proposal is a list of security settings, such as the encryption and checking methods, that one side offers during IKE Phase 2. The other side accepts or rejects it.
**Simple:** You offer your friend a list: "Let's use the blue lock or the red lock," and they pick one or say no.

### IPsec Policy
**Meaning:** Administrative configuration defining which traffic is protected, by which IPsec parameters, and on which interfaces.
**Usage:** "The IPsec policy applies ESP to the LAN subnet: the traffic is encrypted."
**Related:** Configuration, which traffic, parameters, interfaces
**Plain:** An IPsec policy is the configured rule set saying which traffic is protected, with which IPsec settings, and on which network connections.
**Simple:** An office rulebook: "Mail to the branch office goes in locked boxes using lock type B, sent from the back door."

### GRE over IPsec
**Meaning:** GRE tunnel encapsulated within IPsec, providing the flexibility of GRE with the security of IPsec.
**Usage:** "GRE over IPsec carries the routing traffic: IPsec provides the security on top."
**Related:** GRE, IPsec, tunneling, security
**Plain:** GRE over IPsec puts a flexible GRE tunnel, which can carry many kinds of traffic, inside an IPsec tunnel, which adds encryption and tamper checks.
**Simple:** A moving box that fits anything gets sealed inside a locked crate before the truck leaves.

### L2TP over IPsec
**Meaning:** L2TP tunnel secured by IPsec, providing the PPP emulation of L2TP with IPsec encryption and authentication.
**Usage:** "L2TP over IPsec: the PPP session is encrypted and authenticated."
**Related:** L2TP, encryption, authentication, security
**Plain:** A tunnel that carries a pretend direct phone-line style link (L2TP) between two computers, wrapped in IPsec, which scrambles the traffic and checks who sent it.
**Simple:** You mail a letter inside a locked box. The letter is the conversation; the box keeps strangers from reading it or swapping it.

### SSL-VPN
**Meaning:** VPN solution using SSL/TLS to provide secure remote access, typically via a web browser without native client software.
**Usage:** "The SSL-VPN portal provides web-based access: no client required."
**Related:** SSL/TLS, remote access, web browser, no client
**Plain:** A private network link that uses the same secure locking that web pages use, so a remote worker can often reach office tools through a normal web browser without installing extra software.
**Simple:** At home, you open your browser, log in to the office page, and your work files appear, with no special app installed.

### IPsec-NAT Traversal
**Meaning:** Technique allowing IPsec packets to traverse NAT devices, often using UDP encapsulation of ESP.
**Usage:** "NAT traversal encapsulates ESP in UDP: the NAT device allows the passage."
**Related:** NAT, ESP, UDP, traversal
**Plain:** A trick that lets IPsec's protected traffic pass through home routers that share one public address, by wrapping each locked packet inside an ordinary, simpler message type the router knows how to forward.
**Simple:** A guard only lets standard envelopes through, so you slip your locked box inside a plain envelope and it gets past.

### XAUTH (Extended Authentication)
**Meaning:** IKE extension prompting for additional user credentials (e.g., password, OTP) after the initial IKE authentication.
**Usage:** "XAUTH prompts for the password: the user enters credentials after IKE Main Mode."
**Related:** IKE, authentication, credentials, OTP
**Plain:** An add-on to IKE (the setup talk before a secure tunnel opens) that, after the two machines trust each other, asks the person for an extra login such as a password or one-time code.
**Simple:** Your laptop's key opens the building door, then a second screen still asks you to type your own password before letting you in.

### EAP-TLS
**Meaning:** EAP method using certificates for authentication, often used in wireless and VPN contexts.
**Usage:** "EAP-TLS uses client and server certificates: strong mutual authentication."
**Related:** EAP, certificates, mutual, authentication
**Plain:** A way to log in where both sides show digital certificates (signed ID cards) instead of typing passwords, often used for Wi-Fi and private network links.
**Simple:** Your phone joins office Wi-Fi by showing a stored badge, and the Wi-Fi shows its own badge back, with nobody typing a password.

### IKE POLICY
**Meaning:** Set of parameters (encryption, hash, DH group, lifetime) proposed by an IKE implementation during Phase 1/Phase 2.
**Usage:** "The IKE policy proposes AES-256, SHA256, and 2048-bit MODP: the peer matches."
**Related:** Phase 1/Phase 2, parameters, peer, match
**Plain:** The list of settings one side offers when setting up a secure tunnel: which scrambling method, which checking method, which key-making method, and how long the agreement lasts.
**Simple:** Before a trade, you write down your terms: cash only, sealed envelope, deal valid for one day. The other person agrees or walks away.

### IKE PROPOSAL
**Meaning:** Specific combination of cryptographic algorithms and parameters offered during IKE negotiation.
**Usage:** "The IKE proposal includes AES-128, SHA1, and 1536-bit MODP: the peer selects."
**Related:** Algorithm, encryption, hash, negotiation
**Plain:** One exact bundle of locking methods and settings that one side offers while two machines negotiate a secure tunnel. The other side picks a bundle it also supports.
**Simple:** A waiter offers set menus. You pick menu two because you can eat everything in it; nothing gets mixed between menus.

### IKE AUTH
**Meaning:** IKE authentication phase verifying the identities of both peers, using pre-shared keys or certificates.
**Usage:** "IKE AUTH verifies the identities: the pre-shared key is validated."
**Related:** Authentication, identity, PSK, certificate
**Plain:** The step in setting up a secure tunnel where both machines prove who they are, either with a shared secret both already know or with certificates (signed digital ID cards).
**Simple:** Two spies meet and each says the agreed password before talking. If either gets it wrong, the meeting ends.

### IKE SA
**Meaning:** ISAKMP Security Association, protecting the IKE control channel itself, established in Phase 1.
**Usage:** "The IKE SA protects the IKE messages: the channel is secure."
**Related:** ISAKMP, control channel, Phase 1, protected
**Plain:** The first agreement two machines make, which protects their own setup conversation. Only after this private channel exists do they negotiate how to protect the real data.
**Simple:** Two people first step into a closed room, then discuss how to send packages safely, so nobody overhears the plan itself.

### Child SA
**Meaning:** IPsec Security Association protecting the actual data traffic, established in Phase 2 Quick Mode.
**Usage:** "The Child SA protects the data: the ESP header and payload are encrypted."
**Related:** IPsec, data traffic, Phase 2, encrypted
**Plain:** The agreement, made after the setup channel is protected, that actually locks the real data flowing between two machines, deciding how each packet is scrambled and checked.
**Simple:** Once two friends agree on a secret code in private, every note they pass in class is written in that code.

### IKE Lifetime
**Meaning:** Duration or byte limit for which an IKE SA remains valid, after which a new Phase 1 exchange is needed.
**Usage:** "The IKE lifetime is 8 hours: after that, a new Main Mode starts."
**Related:** Phase 1, duration, byte limit, new exchange
**Plain:** How long, in time or amount of data, the first setup agreement between two machines stays valid. When it runs out, they must redo that setup to keep talking securely.
**Simple:** A guest wristband works until midnight. After that, you must go back to the front desk and get a new one.

### IKE Keepalive
**Meaning:** Short payload sent periodically on the IKE SA to detect peer liveness, preventing stale SAs.
**Usage:** "The IKE keepalive detects the dead peer: the tunnel is torn down."
**Related:** Peer, liveness, tunnel, stale
**Plain:** A small message sent regularly over the secure setup channel to check the other machine is still there, so dead connections get noticed and cleaned up instead of lingering.
**Simple:** On a walkie-talkie you say "still there?" every few minutes. When nobody answers, you stop waiting and switch off.

### IKE NAT Traversal
**Meaning:** UDP encapsulation of IKE messages allowing IKE to traverse NAT devices, similar to IPsec NAT-D.
**Usage:** "IKE NAT traversal uses UDP encapsulation: the NAT device forwards the packets."
**Related:** NAT, UDP, traversal, IKE
**Plain:** A way to let the setup messages for a secure tunnel pass through a home router that shares one public address, by wrapping them in a simple message type the router forwards normally.
**Simple:** A school office only forwards mail in its standard envelope, so you tuck your special note inside one and it gets delivered.

### IPsec SPI (Security Parameter Index)
**Meaning:** 32-bit value in the IPsec header identifying which SA should be used to process the packet.
**Usage:** "The SPI is chosen during IKE: the receiver uses it to look up the SA."
**Related:** IPsec, SA, 32-bit, receiver
**Plain:** A number in each protected packet that tells the receiver which agreed set of keys and settings to use for unlocking it, since one machine may hold several such agreements.
**Simple:** A locker number on a parcel tells the clerk which locker key to grab from a wall full of keys.

### IPsec Sequence Number
**Meaning:** 32-bit field in ESP providing anti-replay protection, ensuring packets are processed in order.
**Usage:** "The sequence number prevents replay: the receiver tracks the highest number seen."
**Related:** ESP, anti-replay, order, protection
**Plain:** A counter in each protected packet that goes up by one every time. The receiver uses it to spot copies of old packets that someone tries to send again.
**Simple:** Concert tickets are numbered. When ticket 57 shows up a second time, the door staff know it is a copy.

### IPsec Anti-Replay
**Meaning:** Mechanism rejecting out-of-order or duplicate ESP packets, using the sequence number field.
**Usage:** "Anti-replay rejects the old sequence number: the packet is dropped."
**Related:** ESP, sequence number, out-of-order, duplicate
**Plain:** A check where the receiver throws away protected packets that repeat an already-seen number or are too old, so a recorded packet sent again later is ignored.
**Simple:** A ride turnstile remembers each ticket number it has scanned. A photocopy of yesterday's ticket gets stuck at the gate.

### IPsec PFS (Perfect Forward Secrecy)
**Meaning:** IPsec feature ensuring that compromise of long-term keys does not disclose past session keys, using Diffie-Hellman exchange.
**Usage:** "PFS ensures: even if the long-term key is compromised, past session keys remain safe."
**Related:** Long-term key, session key, compromise, Diffie-Hellman
**Plain:** A setting that makes fresh, separate keys for each session, so if someone later steals the main long-term key, they still cannot unlock conversations recorded in the past.
**Simple:** You change the lock each week and destroy old keys. A thief who steals today's master key can't open last month's diary box.

### IPsec DH Group
**Meaning:** Diffie-Hellman group identifier used for key exchange in IKE, determining the strength of the exchanged secret.
**Usage:** "The DH group is 14 (2048-bit MODP): a balance of security and performance."
**Related:** Key exchange, group, strength, performance
**Plain:** A number that picks which math recipe two machines use to agree on a shared secret over an open line. Bigger groups make the secret harder to crack but take more work.
**Simple:** Choosing a padlock size: a small one is quick to snap on, a heavy one takes longer but is much harder to break.

### IPsec Cipher
**Meaning:** Symmetric encryption algorithm used within ESP, such as AES-128, AES-256, ChaCha20.
**Usage:** "The cipher is AES-256-GCM: the payload is encrypted with authenticated encryption."
**Related:** Encryption, algorithm, ESP, AES
**Plain:** The method used to scramble the actual data inside protected packets, with the same secret key used to lock and unlock it. Examples are AES and ChaCha20.
**Simple:** Two friends use the same secret letter-shifting rule to write and read notes. Anyone else just sees nonsense.

### IPsec Auth
**Meaning:** Authentication algorithm used within ESP or AH, such as SHA-256, SHA-384, SHA-512, or HMAC-MD5.
**Usage:** "The auth is HMAC-SHA256: the packet integrity is verified."
**Related:** Authentication, algorithm, ESP, AH
**Plain:** The method used to check that a protected packet really came from the other side and was not changed on the way, by attaching a fingerprint made with a shared secret.
**Simple:** You seal a letter with a wax stamp only you and your friend have. A broken or wrong stamp shows tampering.

### IPsec Key
**Meaning:** Secret value used by the IPsec cipher and auth algorithms, negotiated via IKE or configured manually.
**Usage:** "The key is derived during IKE: the encryption and auth use the same key material."
**Related:** Derived, IKE, encryption, auth
**Plain:** The secret value that the scrambling and checking methods use. Two machines either agree on it automatically during setup or an admin types it into both by hand.
**Simple:** Two friends share a secret word. With it they can scramble and check notes; without it, the notes are gibberish.

### IPsec SA Direction
**Meaning:** Distinguishing inbound from outbound SAs, as IPsec applies differently to each direction.
**Usage:** "The outbound SA uses ESP with AES-256: the inbound SA uses the reverse."
**Related:** Inbound, outbound, direction, SA
**Plain:** Secure-tunnel agreements work in one direction only, so each machine keeps one for traffic going out and a separate one for traffic coming in.
**Simple:** Two neighbors pass notes using two baskets on ropes: one basket only goes left to right, the other only comes back.

### IPsec SA SPI Outbound
**Meaning:** Outbound Security Parameter Index, uniquely identifying the outbound SA for the traffic flow.
**Usage:** "The outbound SPI is 0x12345678: the receiver matches it on inbound packets."
**Related:** Outbound, SPI, uniquely identifying, receiver
**Plain:** The tag number a machine stamps on packets it sends, telling the other side which one-direction agreement to use for unlocking that traffic.
**Simple:** You write the other person's locker number on each parcel you send, so they know which key opens it.

### IPsec SA SPI Inbound
**Meaning:** Inbound Security Parameter Index, uniquely identifying the inbound SA for the traffic flow.
**Usage:** "The inbound SPI is 0x87654321: the sender matches it on outbound packets."
**Related:** Inbound, SPI, uniquely identifying, sender
**Plain:** The tag number a machine expects on packets it receives, so it can quickly find which of its one-direction agreements unlocks that incoming traffic.
**Simple:** Your mailbox has number 12. Anything arriving marked 12 goes straight to you, and you know which key to use.

### IPsec SA Replay Window
**Meaning:** Size of the anti-replay window, typically 32 or 64 entries, tracking recent sequence numbers.
**Usage:** "The replay window is 64 entries: sequence numbers outside are rejected."
**Related:** Anti-replay, window, entries, sequence numbers
**Plain:** The size of the range of recent packet numbers the receiver keeps track of. Numbers that fall too far behind that range are rejected as possible replays.
**Simple:** A bouncer remembers only the most recent wristband numbers he has seen. A number older than everything on his list gets turned away.

### IPsec SA Replay Protection
**Meaning:** Ensuring each packet is processed only once, using the sequence number and replay window.
**Usage:** "Replay protection rejects duplicate sequence numbers: the packet is dropped."
**Related:** Anti-replay, duplicate, sequence number, protection
**Plain:** Making sure each protected packet is accepted only once, by checking its counter number against the range of numbers already seen and dropping any repeats.
**Simple:** A coupon gets stamped "used" at the checkout. Handing in the same coupon again does nothing.

### IPsec SA Replay Detection
**Meaning:** Process of detecting replayed packets by checking the sequence number against the received set.
**Usage:** "Replay detection checks the sequence number: the packet is accepted or rejected."
**Related:** Anti-replay, detection, sequence number, accepted
**Plain:** The check that looks at each arriving packet's counter number, compares it with numbers already received, and decides whether to accept it or drop it as a repeat.
**Simple:** A teacher checks each homework number against the list already handed in. A repeat gets returned instead of graded.

### IPsec SA Replay Memory
**Meaning:** Data structure storing recently seen sequence numbers, typically implemented as a sliding window.
**Usage:** "The replay memory stores the last 64 sequence numbers: new packets are checked against it."
**Related:** Anti-replay, memory, sliding window, sequence numbers
**Plain:** The small memory where the receiver stores recently seen packet numbers, usually as a sliding range that moves forward as newer numbers arrive.
**Simple:** A whiteboard lists the last ten raffle numbers called. Each new number pushes the oldest one off the bottom.

### IPsec SA Replay Index
**Meaning:** Index within the replay memory tracking the most recent sequence numbers, often circular.
**Usage:** "The replay index wraps around: the oldest entry is overwritten."
**Related:** Anti-replay, circular, overwrite, oldest entry
**Plain:** A pointer inside the stored list of recent packet numbers that marks where the newest one goes. When it reaches the end, it loops back and overwrites the oldest entry.
**Simple:** A clock hand moves around twelve slots, writing each new number in the next slot and erasing whatever old number was there.

---
(continues on next page)

### OpenVPN
**Meaning:** An open-source VPN protocol and software that tunnels traffic over UDP or TCP, using TLS for authentication and key exchange. It traditionally runs in user space (a kernel data-channel module now exists) and is often slower than WireGuard.
**Usage:** "The legacy office still uses OpenVPN over TCP 443 because UDP is blocked there."
**Related:** VPN, WireGuard, TLS, remote access VPN
**Plain:** Free software for creating a secure private connection over the internet, often used to reach a company network from home.
**Simple:** A private, locked tunnel through a busy city, so your car's journey can't be seen from the street.

### remote access VPN (client VPN)
**Meaning:** A VPN where individual users' devices run a client that connects to a gateway, putting them on the organisation's network as if they were on site. It authenticates each user, often with MFA.
**Usage:** "Contractors get remote access VPN profiles that only route to the staging subnets."
**Related:** VPN, site-to-site VPN, zero trust, OpenVPN
**Plain:** A secure connection from one person's laptop or phone to their work network, so they can use internal systems from anywhere.
**Simple:** A personal key card that lets you into the office building from home through a private tunnel.

### site-to-site VPN
**Meaning:** A permanent encrypted tunnel, often IPsec, between gateways of two networks, such as an office and a cloud VPC, so hosts on either side reach each other without running VPN clients themselves.
**Usage:** "The on-prem database is reachable from the VPC over the site-to-site VPN."
**Related:** VPN, IPsec, remote access VPN, static route
**Plain:** A permanent secure link joining two whole networks, such as two offices, so their computers can talk as if in one building.
**Simple:** A private covered bridge between two buildings, so staff walk across without going outside.

### SSH tunneling (SSH local/remote/dynamic forwarding, -L/-R/-D)
**Meaning:** Forwarding network ports through an encrypted SSH connection: -L exposes a remote service on a local port, -R exposes a local service on the remote host, and -D creates a SOCKS proxy.
**Usage:** "Use ssh -L 5433:db:5432 bastion to reach the database from your laptop."
**Related:** SSH, Port Forwarding, bastion host, SOCKS proxy
**Plain:** Sending other network traffic through a secure remote-login connection, to reach a service that isn't directly reachable.
**Simple:** Passing notes to a friend through a trusted courier who already has a pass into the building.

### VPN (virtual private network)
**Meaning:** An encrypted tunnel over a public network that carries traffic as if the endpoints were on the same private network. It is used for remote access, linking sites, and hiding traffic from local networks.
**Usage:** "You need to be on the VPN to reach the internal dashboards."
**Related:** WireGuard, OpenVPN, IPsec, zero trust
**Plain:** A secure, private connection over the public internet, making your device act as if it were inside another network.
**Simple:** A sealed pneumatic tube running through a crowded street, so nobody along the way can see what's inside.

### WireGuard
**Meaning:** A modern, minimal VPN protocol built into the Linux kernel and available on all major platforms, using fixed modern cryptography and public key peers over UDP. It is small, fast and simple to configure.
**Usage:** "We replaced the IPsec mesh with WireGuard and the config fits on one screen."
**Related:** VPN, OpenVPN, IPsec, public key cryptography
**Plain:** A newer, simpler and faster way to build secure private connections between computers.
**Simple:** A modern lock with one key type, replacing a complicated old lock with dozens of settings.

### DMVPN (Dynamic Multipoint VPN)
**Meaning:** A hub-and-spoke VPN design, mainly on Cisco routers, combining mGRE tunnels, NHRP address resolution and IPsec. Spokes register with the hub and can build direct spoke-to-spoke tunnels on demand without configuring each pair.
**Usage:** "With DMVPN the branch offices talk directly once NHRP resolves the peer, so traffic stops hairpinning through headquarters."
**Related:** GRE (Generic Routing Encapsulation), IPsec, site-to-site VPN
**Plain:** A way to connect many branch office networks securely through a central site, where branches can also open direct private links to each other when needed.
**Simple:** Branch offices all know headquarters' number, ask it for another branch's number, then call each other directly.

### Geneve (Generic Network Virtualization Encapsulation)
**Meaning:** A UDP-based overlay encapsulation protocol for network virtualization that carries a virtual network ID plus extensible type-length-value options. It was designed to unify and succeed earlier overlays such as VXLAN and NVGRE, and is used by cloud networks and SDN platforms.
**Usage:** "The cloud's virtual network uses Geneve, so you'll see UDP 6081 between hypervisors in the capture."
**Related:** tunnel / encapsulation, GRE (Generic Routing Encapsulation), overlay
**Plain:** A method of wrapping network traffic from virtual machines inside ordinary packets so many separate virtual networks can share the same physical network, with room for extra labels.
**Simple:** Putting each customer's letters in a labeled outer envelope so one courier can carry mail for many companies without mixing it.

### GRE (Generic Routing Encapsulation)
**Meaning:** A simple tunneling protocol that wraps packets of almost any network protocol inside IP packets, creating a virtual point-to-point link. GRE adds no encryption, so it is often combined with IPsec.
**Usage:** "We run OSPF across a GRE tunnel because plain IPsec won't carry the multicast routing traffic."
**Related:** GRE over IPsec, tunnel / encapsulation, IPsec, VPN (virtual private network)
**Plain:** A basic way to wrap one network's traffic inside regular internet packets so two distant networks act as if directly connected. It does not hide or protect the contents.
**Simple:** Putting a letter inside a second envelope addressed to a far office, which opens it and delivers the inner letter locally.

### IP-in-IP tunnel (IPIP, 6in4)
**Meaning:** Encapsulating one IP packet directly inside another IP header with minimal overhead. IPIP carries IPv4 in IPv4; 6in4 carries IPv6 inside IPv4 so IPv6 traffic can cross networks that only support IPv4.
**Usage:** "The office has no native IPv6, so we use a 6in4 tunnel to a broker until the ISP catches up."
**Related:** GRE (Generic Routing Encapsulation), tunnel / encapsulation, IPv6 (Internet Protocol version 6)
**Plain:** Putting one internet packet inside another so it can travel across a network that could not carry it on its own, such as newer address types crossing older networks.
**Simple:** Shipping a small parcel inside a bigger box with a label the local post office understands.

### mesh VPN (overlay VPN, Tailscale, ZeroTier)
**Meaning:** A VPN where devices connect directly peer to peer instead of through a central gateway, with a coordination service handling identity, key exchange and NAT traversal. Products such as Tailscale (built on WireGuard) and ZeroTier popularized it.
**Usage:** "Put the build agents on the mesh VPN so we can SSH in without opening any inbound ports."
**Related:** WireGuard, VPN (virtual private network), NAT traversal, zero trust (zero trust network, ZTNA)
**Plain:** A private network where your devices link straight to each other wherever they are, with a central service only helping them find and trust each other.
**Simple:** Friends exchange numbers through a shared contact list, then call each other directly instead of through a switchboard.

### SD-WAN (software-defined wide area network)
**Meaning:** An approach to connecting branch sites that uses central software to route traffic across several links, such as broadband, LTE and MPLS, choosing paths per application based on measured latency, loss and policy.
**Usage:** "SD-WAN fails voice traffic over to the LTE link when the broadband loss spikes."
**Related:** MPLS (Multiprotocol Label Switching), site-to-site VPN, LAN / WAN (local area network, wide area network)
**Plain:** A way for companies to connect their offices over several internet connections at once, with central software deciding which connection each kind of traffic should use.
**Simple:** A navigation app that picks the fastest road for each trip and reroutes you when one gets jammed.

### SOCKS proxy (SOCKS5)
**Meaning:** A general-purpose proxy protocol that relays TCP connections, and in SOCKS5 also UDP, between a client and any destination, without understanding the application protocol. SSH dynamic forwarding provides a local SOCKS proxy.
**Usage:** "Run ssh -D 1080 and point the browser at that SOCKS proxy to reach the internal dashboards."
**Related:** Forward Proxy, SSH tunneling (SSH local/remote/dynamic forwarding, -L/-R/-D), SOCKS pivoting
**Plain:** A go-between computer that passes any kind of network connection on your behalf, so the destination sees the go-between instead of you.
**Simple:** Asking a friend to place a phone call for you and relay everything both ways, whatever the topic.

### split tunneling
**Meaning:** A VPN configuration where only selected traffic, such as company subnets, goes through the tunnel while everything else uses the local internet connection. It saves bandwidth but means some traffic bypasses corporate security controls.
**Usage:** "Turn on split tunneling so video calls don't hairpin through the office VPN concentrator."
**Related:** VPN (virtual private network), remote access VPN (client VPN)
**Plain:** With a VPN on, only work-related traffic goes through the secure company connection, while everything else goes straight to the internet as usual.
**Simple:** Sending work mail through the company's courier but posting personal letters at the corner mailbox.

### Tor (onion routing)
**Meaning:** An anonymity network that routes traffic through three volunteer relays, wrapping it in layers of encryption that each relay peels off, so no single relay knows both the sender and the destination. It also hosts .onion services.
**Usage:** "Requests from Tor exit nodes keep tripping the fraud rules, so we flag them separately."
**Related:** Forward Proxy, SOCKS proxy (SOCKS5), VPN (virtual private network)
**Plain:** A free network that hides who you are online by bouncing your traffic through several volunteer computers, each knowing only the step before and after.
**Simple:** A letter in three sealed envelopes passed through three strangers; each opens one and none knows both sender and recipient.

### TUN / TAP interface
**Meaning:** Virtual network interfaces provided by the operating system kernel to user-space programs. TUN works at layer 3 with IP packets, TAP at layer 2 with Ethernet frames; VPN software reads and writes packets through them.
**Usage:** "The VPN client creates a tun0 interface and adds routes pointing the office subnets at it."
**Related:** VPN (virtual private network), WireGuard, OpenVPN
**Plain:** Pretend network cards created by software. A VPN program uses them to catch the computer's network traffic and send it through its secure connection.
**Simple:** A fake mailbox where a courier picks up and drops off your mail instead of the regular post office.

### PPTP (Point-to-Point Tunneling Protocol)
**Meaning:** An early VPN protocol from the 1990s whose authentication and encryption are considered broken. Old routers still offer it, but it should be replaced with WireGuard, OpenVPN or IPsec.
**Usage:** "The old router only speaks PPTP, so replace the router, don't enable it."
**Related:** VPN, WireGuard, L2TP over IPsec, GRE
**Plain:** An outdated technique for private connections that no longer offers real protection.
**Simple:** A diary lock from childhood: it looks like security, but any paperclip opens it.

### AllowedIPs (WireGuard cryptokey routing)
**Meaning:** The WireGuard setting that ties each peer's public key to a list of address ranges. It acts as routing table for outgoing packets and as access filter for incoming ones, so overlapping or missing ranges are the usual reason a tunnel connects but carries no traffic.
**Usage:** "The handshake works but nothing pings, so AllowedIPs is probably missing the remote subnet."
**Related:** WireGuard, split tunneling, Route Table, longest prefix match
**Plain:** A list saying which addresses belong to which partner in the private connection. It steers what goes out and checks what comes in.
**Simple:** A mail room chart naming which courier serves each department, and refusing their parcels from anywhere else.

### exit node (VPN exit)
**Meaning:** The machine in a mesh VPN or the Tor network through which traffic leaves for the public internet. Websites see its address, and its operator can observe traffic that is not encrypted separately.
**Usage:** "Use the office box as exit node while travelling, then the supplier's IP allowlist still works."
**Related:** mesh VPN, Tor, split tunneling, public IP address
**Plain:** The last station of a private connection, from which your traffic enters the open internet under that station's address.
**Simple:** Letters collected from many people and posted in one town all carry that town's postmark.

### localhost tunnel (ngrok, Cloudflare Tunnel)
**Meaning:** A service that makes a local or private server reachable from the internet by keeping an outbound connection to a public relay. No port forwarding is needed, which is handy for webhooks and demos but easily exposes an unprotected development server.
**Usage:** "Open a localhost tunnel so the payment provider can deliver its webhook to my laptop."
**Related:** Port Forwarding, Reverse Proxy, webhook, SSH tunneling
**Plain:** It gives a program running on your own computer a public web address through an outside service.
**Simple:** A friend with a shop window displays your work, so nobody has to come to your basement.

### tunnel (network tunnel)
**Meaning:** A connection that wraps packets of one network or protocol inside another, so they cross a network that would not otherwise carry or route them. Tunnels may be encrypted, as in a VPN, or not, as with plain GRE.
**Usage:** "Both sites use private addresses, so we route between them through a tunnel."
**Related:** encapsulation, VPN, GRE, SSH port forwarding
**Plain:** Data is packed inside other data so it can travel across a network as if there were a direct private path.
**Simple:** Your car rides on a train through the mountain: the train carries it, and it drives on at the other end.

### VPN client and VPN server
**Meaning:** The client is the software on a device that starts a VPN connection. The server, or gateway, accepts it, checks its identity and forwards its traffic into the protected network or to the internet.
**Usage:** "The client connects fine, but the server isn't pushing the route to the file share."
**Related:** VPN, VPN concentrator, full tunnel, split tunneling
**Plain:** One end is the app on your laptop, the other is the machine that lets you in. VPN means virtual private network.
**Simple:** A walkie-talkie in your hand and the base station at the office that answers it.

### VPN provider (commercial VPN)
**Meaning:** A company that sells access to its VPN servers so a customer's internet traffic appears to come from them. It hides traffic from the local network and the access provider, but the VPN company can see connection details instead.
**Usage:** "A commercial VPN won't help you reach the office, it only moves your exit point."
**Related:** VPN, exit node, logging policy, IP address
**Plain:** A paid service that sends your internet use through its own computers, so websites see its address instead of yours.
**Simple:** A mail forwarding service: others see its address, but the service knows where your mail goes.

### kill switch (VPN kill switch)
**Meaning:** A VPN client or firewall setting that blocks normal internet traffic whenever the tunnel is down, so data does not silently leave over the unprotected connection with your real address.
**Usage:** "No network at all? The VPN dropped and the kill switch is doing its job."
**Related:** VPN, full tunnel, IP leak, always-on VPN
**Plain:** If the protected connection breaks, the internet is cut off until it is back.
**Simple:** A train's brake that grips automatically if the driver lets go.

### always-on VPN
**Meaning:** A configuration where a device builds the VPN connection automatically, often before or right after sign-in, and rebuilds it after network changes. Organizations use it to keep managed devices under the same policies everywhere.
**Usage:** "With always-on VPN the laptop gets updates and policies even at a hotel."
**Related:** VPN client, kill switch, device tunnel, mobile device management
**Plain:** The protected connection turns itself on and stays on, without the user doing anything.
**Simple:** A seat belt that buckles itself whenever you sit down.

### full tunnel
**Meaning:** A VPN setup that sends all of a device's traffic through the tunnel, including ordinary web browsing. It gives central filtering and protection on untrusted networks, at the cost of extra delay and load on the VPN gateway.
**Usage:** "Video calls lag because we force full tunnel and everything hairpins through headquarters."
**Related:** split tunneling, default route, VPN concentrator, hairpinning
**Plain:** Everything your device sends goes through the protected connection first.
**Simple:** Every errand, even buying milk next door, starts with a detour past the office.

### VPN concentrator
**Meaning:** A dedicated device or gateway that terminates large numbers of VPN connections at once, handling authentication, encryption and address assignment. The role is now often filled by firewalls or cloud gateways.
**Usage:** "The concentrator hit its session limit on Monday morning."
**Related:** VPN client and VPN server, IPsec, VPN IP pool, firewall
**Plain:** A central box that lets many remote workers connect securely at the same time.
**Simple:** A stadium entrance with many turnstiles checking tickets at once, instead of a single house door.

### pre-shared key for VPN
**Meaning:** A secret configured in advance on both ends of a VPN and used to authenticate them, common in site-to-site IPsec. A short or widely shared value can be guessed or leaked, so use long random ones or certificates.
**Usage:** "The tunnel stays down because the pre-shared keys on the two firewalls don't match."
**Related:** IPsec, IKE, client certificate, site-to-site VPN
**Plain:** A password both sides already know, which they use to recognize each other.
**Simple:** A club password agreed beforehand: say the right word and the door opens.

### WireGuard peer
**Meaning:** The other end of a WireGuard tunnel, identified by its public key. Each peer entry lists the IP ranges allowed for it and optionally an endpoint address. WireGuard has no fixed client or server roles.
**Usage:** "Add the laptop as a peer with its public key and a single address in AllowedIPs."
**Related:** WireGuard, AllowedIPs, PersistentKeepalive, public key and private key
**Plain:** A partner device in this kind of VPN, known by its public digital key.
**Simple:** A contact in your phone: you save who they are and which messages are expected from them.

### PersistentKeepalive
**Meaning:** A WireGuard peer setting that sends a small packet every given number of seconds, even when idle. It keeps NAT and firewall mappings open so the other side can still reach a device behind a router. A value of 25 is common.
**Usage:** "The phone is only reachable right after it sends something, set PersistentKeepalive to 25."
**Related:** WireGuard peer, NAT, UDP timeout in NAT, keepalive
**Plain:** A regular tiny "still here" message so routers do not forget the connection.
**Simple:** Tapping the computer mouse now and then so the screen doesn't lock.

### WireGuard handshake did not complete
**Meaning:** A log message saying a WireGuard peer got no valid reply to its handshake and will retry. Check that the public keys match, the endpoint address and port are right, UDP is not blocked and clocks have not jumped backwards.
**Usage:** "Handshake did not complete, I bet the UDP port isn't open on the cloud firewall."
**Related:** WireGuard peer, UDP, firewall rule, NAT
**Plain:** One device keeps calling and never gets a proper answer.
**Simple:** You ring a doorbell again and again: wrong house, broken bell, or the people inside don't recognize you.

### wg-quick
**Meaning:** A helper command that brings a WireGuard interface up or down from one configuration file. It creates the interface, sets addresses, MTU, routes and DNS, and can run commands before or after. It ships with wireguard-tools.
**Usage:** "Run wg-quick up wg0 and then check for a recent handshake with wg."
**Related:** WireGuard, AllowedIPs, network interface, systemd service
**Plain:** One command that switches the VPN on with all its settings from a file.
**Simple:** A single scene button that sets lights, blinds and music at once.

### OpenVPN config file (.ovpn)
**Meaning:** A text file with the settings an OpenVPN client needs, such as server address, port, protocol and options, with certificates and keys either referenced or embedded. Because it may contain a private key, treat it like a credential.
**Usage:** "Import the .ovpn file into the client, and please don't mail it around."
**Related:** OpenVPN, client certificate, VPN client and VPN server, TUN / TAP interface
**Plain:** One file that tells the VPN app where to connect and how to prove who you are.
**Simple:** A boarding pass file: it says where you are going and also lets whoever holds it get on.

### tunnel MTU problem
**Meaning:** Tunnel headers reduce the room for data, so full-size packets no longer fit. If path MTU discovery is blocked, small requests work while large pages or transfers hang. Fixes are a lower tunnel MTU or MSS clamping.
**Usage:** "SSH logs in but freezes on a long listing, that's the tunnel MTU."
**Related:** MTU, MSS clamping, path MTU discovery, encapsulation
**Plain:** Wrapping data for the protected connection makes some pieces too big to get through, so they vanish. MTU means the largest packet size allowed.
**Simple:** A parcel fits the truck until you put it in a protective crate, and then the crate won't go through the door.

### VPN obfuscation
**Meaning:** Disguising VPN traffic so that it looks like ordinary HTTPS or random data and is harder to identify. Providers use it where networks block known VPN protocols. It adds overhead and does not strengthen encryption.
**Usage:** "The hotel blocks plain OpenVPN, try the obfuscated mode on port 443."
**Related:** deep packet inspection, SSTP, OpenVPN, VPN
**Plain:** The protected connection is dressed up to look like normal web traffic.
**Simple:** Putting a gift in a plain grocery bag so nobody guesses what is inside.

### TCP over TCP meltdown
**Meaning:** A slowdown when a TCP-based tunnel carries TCP connections. Both layers detect loss and resend with their own timers and back off against each other, so throughput can collapse on lossy paths. UDP-based tunnels avoid this.
**Usage:** "Switch the VPN to UDP, on that flaky link we're getting TCP over TCP meltdown."
**Related:** retransmission timeout, OpenVPN, congestion control, tunnel (network tunnel)
**Plain:** Two layers both try to fix lost data and get in each other's way.
**Simple:** Two helpers both rush to pick up a dropped plate, bump into each other and drop more.

### double VPN (multi-hop)
**Meaning:** Routing traffic through two VPN servers in sequence, so no single server sees both your own address and the sites you visit. It costs speed and latency, and gains little if one company runs both.
**Usage:** "Multi-hop doubled our ping, turn it off unless the threat model needs it."
**Related:** VPN provider (commercial VPN), Tor, latency, encapsulation
**Plain:** Your internet traffic makes two protected stops instead of one before reaching its goal.
**Simple:** Changing taxis halfway so neither driver knows the whole trip.

### subnet router (VPN route advertisement)
**Meaning:** A device in a mesh VPN that advertises a local subnet and forwards traffic into it, so other members reach machines that run no VPN software. The route usually must be approved, and IP forwarding enabled.
**Usage:** "Make the office mini PC a subnet router and you can reach the printer from home."
**Related:** mesh VPN, IP forwarding, route advertisement, site-to-site VPN
**Plain:** One computer acts as the doorway from the private VPN into a whole home or office network.
**Simple:** One neighbor with a gate key lets visitors into the whole courtyard, so the others don't need keys.

### strongSwan and Libreswan
**Meaning:** Two open-source IPsec implementations for Linux and similar systems. They run the IKE daemon that authenticates peers and negotiates keys, and hand the resulting security associations to the kernel for encryption.
**Usage:** "The Linux side runs strongSwan, check its log for the proposal mismatch."
**Related:** IPsec, IKE, security association, site-to-site VPN
**Plain:** Two free programs that set up a common kind of secure network link on Linux.
**Simple:** Two different brands of negotiator who follow the same rulebook and agree the terms before business starts.

### L2TP
**Meaning:** Layer 2 Tunneling Protocol, which carries PPP sessions across an IP network over UDP. It provides no encryption of its own, so VPNs normally run it inside IPsec. Newer protocols have largely replaced it for remote access.
**Usage:** "L2TP without IPsec is just a tunnel, anyone on the path can read it."
**Related:** IPsec, PPP, encapsulation, VPN
**Plain:** An older way to build a private path that needs a second tool to keep it secret.
**Simple:** A transparent tube for messages: it gets them there, but you need locked capsules inside.

### SSTP
**Meaning:** Secure Socket Tunneling Protocol, a Microsoft VPN protocol that carries PPP traffic inside TLS on TCP port 443. It passes most firewalls because it resembles HTTPS, and is mainly used with Windows.
**Usage:** "IPsec is blocked at the client site, so fall back to SSTP."
**Related:** TLS, PPP, VPN, TCP over TCP meltdown
**Plain:** A VPN that travels the same route as secure websites, so it is rarely blocked.
**Simple:** Using the front door everyone uses when the side entrances are locked.

### VPN vs proxy
**Meaning:** A VPN routes traffic at network level, usually for the whole device, through an encrypted tunnel. A proxy relays requests only for programs or protocols set to use it, and does not necessarily encrypt anything.
**Usage:** "Your browser goes through the proxy, but the database client ignores it, you need the VPN."
**Related:** VPN, HTTP proxy, SOCKS, split tunneling
**Plain:** A VPN protects everything your device sends. A proxy passes along only what a particular program gives it.
**Simple:** A private road from your whole house, compared with a messenger who runs errands for one family member.

### VPN vs zero trust access
**Meaning:** A classic VPN puts a user's device on the network, where it can often reach many systems. Zero trust access checks identity and device for each application and grants only that, so one stolen login exposes less.
**Usage:** "Contractors only need the ticket tool, give them zero trust access instead of the VPN."
**Related:** zero trust, least privilege, identity-aware proxy, network segmentation
**Plain:** One gives a key to the building, the other checks you again at each room you are allowed to enter.
**Simple:** A master badge for the whole office, compared with a pass that opens only the room for your meeting.

### autossh and persistent tunnels
**Meaning:** autossh is a tool that starts an SSH session, watches it and restarts it when it dies, keeping port forwards alive. Similar results come from SSH keepalive options with a service manager that restarts the process.
**Usage:** "Run the reverse tunnel with autossh so it comes back after the router reboots."
**Related:** SSH (Secure Shell), reverse tunnel, port forwarding, systemd service
**Plain:** A helper that reconnects a secure link whenever it drops.
**Simple:** Someone who redials the moment a call cuts out, so the line stays open.

### frp and self-hosted tunnels
**Meaning:** frp is an open-source reverse proxy that exposes services behind NAT: a client at home connects out to a server you run publicly, and visitors reach the service through it. Anything exposed this way needs its own authentication.
**Usage:** "No port forwarding possible at home, so I run frp on a small cloud VM."
**Related:** reverse tunnel, NAT traversal, CGNAT, reverse proxy
**Plain:** A way to reach a computer at home through a server of your own on the internet.
**Simple:** A friend with a public shop counter takes requests and passes them through a hatch into your back room.

### VTI and route-based VPN
**Meaning:** A virtual tunnel interface presents an IPsec tunnel as a network interface, so the routing table decides what enters it. This differs from policy-based VPNs that match address pairs, and it allows dynamic routing over the tunnel.
**Usage:** "Use a VTI so we can run BGP over the tunnel instead of editing selectors."
**Related:** IPsec, policy-based VPN, dynamic routing, traffic selector
**Plain:** The protected connection behaves like an extra network cable that traffic can be directed into.
**Simple:** A new road on the map that signs can point to, instead of a guard with a list of allowed trips.

### VPN IP pool
**Meaning:** The range of internal addresses a VPN server hands to connected remote users. It must not overlap the office network or common home subnets, and must be large enough for peak use and known to internal routing.
**Usage:** "New users connect but get no address, the VPN pool is exhausted."
**Related:** DHCP scope (address pool), VPN concentrator, subnet overlap, route
**Plain:** A stock of temporary internal addresses lent to people while they are connected from outside.
**Simple:** A box of numbered visitor badges: one per guest, and when the box is empty nobody else gets in.
