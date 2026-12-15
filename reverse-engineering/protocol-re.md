# Protocol Reverse Engineering

Recovering undocumented wire formats, state machines and cryptography from captures and endpoints.

### protocol reverse engineering (protocol RE)
**Meaning:** Determining an unknown communication protocol's message format, sequencing and crypto from traffic and binaries.
**Usage:** "Protocol RE took it from opaque blobs to a documented state machine."
**Related:** packet analysis, message format, state machine, black-box testing

### packet capture (pcap)
**Meaning:** A recorded sequence of network packets with timestamps, analyzable offline.
**Usage:** "The pcap showed the handshake as four tiny fixed-size packets."
**Related:** Wireshark, traffic replay, capture file

### Wireshark
**Meaning:** The standard packet analyzer with deep protocol dissectors and follow-stream views.
**Usage:** "Wireshark's follow-TCP-stream stitched the fragmented messages together."
**Related:** pcap, dissector, protocol RE

### dissector
**Meaning:** A parser that decodes captured bytes into a protocol's fields and values.
**Usage:** "Writing a Wireshark dissector made the custom header legible."
**Related:** Wireshark, protocol grammar, field decoding

### message format
**Meaning:** The layout of fields in a protocol message: header, length, type, payload, trailer/checksum.
**Usage:** "The message format is magic(2) + type(1) + length(2) + payload + CRC(2)."
**Related:** header, TLV, framing, length field

### framing
**Meaning:** How message boundaries are determined on a byte stream (length prefix, delimiter, or fixed size).
**Usage:** "Framing is length-prefixed big-endian; delimiters never appear in payloads."
**Related:** message format, stream vs. datagram, delimiter

### length field
**Meaning:** A header field stating the size of the following payload (or whole message).
**Usage:** "The length field counts only the payload, not the header."
**Related:** framing, header, TLV

### TLV (type-length-value)
**Meaning:** A encoding where each field carries its type, length and value.
**Usage:** "TLV chunks make the format extensible without a version bump."
**Related:** message format, header, extensibility

### header (protocol header)
**Meaning:** The leading bytes of a message: magic, version, type, flags, length, sequence.
**Usage:** "The header's sequence byte increments even on retransmits."
**Related:** message format, magic, flags

### magic bytes (protocol magic / sync word)
**Meaning:** A constant prefix identifying a protocol or message type.
**Usage:** "The magic word `A5 3C` opens every frame from this device."
**Related:** header, signature, framing

### opcode (message type / command)
**Meaning:** A field selecting which operation a message requests or reports.
**Usage:** "Opcode 0x12 reads the sensor; 0x13 writes it. Everything else is reserved."
**Related:** command set, message type, dispatch

### command set
**Meaning:** The full inventory of opcodes/operations a protocol exposes.
**Usage:** "Fuzzing revealed three undocumented opcodes beyond the manual's list."
**Related:** opcode, enumeration, black-box

### payload
**Meaning:** The meaningful content of a message after its header (and before trailer/checksum).
**Usage:** "The payload is a fixed 12-byte struct; only bytes 4-7 vary."
**Related:** message format, header, trailer

### trailer / footer
**Meaning:** Trailing bytes after the payload, usually a checksum/CRC or terminator.
**Usage:** "The trailer is a CRC-16 over header plus payload, low byte first."
**Related:** checksum, CRC, message format

### checksum (protocol checksum)
**Meaning:** A short integrity value (sum, XOR, CRC) verifying a message was not corrupted.
**Usage:** "Recompute the checksum after editing the capture or the replay is rejected."
**Related:** CRC, trailer, integrity

### CRC (cyclic redundancy check)
**Meaning:** A polynomial-based checksum common in serial/radio protocols.
**Usage:** "CRC-16/MODBUS with reflected bits matched every third frame."
**Related:** checksum, polynomial, error detection

### sequence number
**Meaning:** A counter identifying message order and detecting loss/duplication.
**Usage:** "The sequence number skips after a reconnect: the session restarted."
**Related:** header, handshake, state machine

### session (protocol session)
**Meaning:** One logical conversation between peers, with its own state and keys.
**Usage:** "A new session renegotiates keys and resets the sequence."
**Related:** handshake, state machine, renegotiation

### handshake
**Meaning:** The opening exchange establishing version, features, keys and parameters.
**Usage:** "The handshake carries the randoms from which both sides derive the session key."
**Related:** session, key exchange, negotiation

### key exchange
**Meaning:** The method (Diffie-Hellman, pre-shared, RSA) by which peers agree on session keys.
**Usage:** "Key exchange is plain DH with no authentication: later messages fall to a MITM."
**Related:** handshake, crypto identification, shared secret

### state machine (protocol state machine)
**Meaning:** The set of states (idle, negotiating, authenticated, streaming) and valid transitions between them.
**Usage:** "The state machine forbids `START` before `AUTH`, which the fuzzer keeps hitting."
**Related:** session, transition, protocol RE

### transition (state transition)
**Meaning:** A move between protocol states triggered by a message or event.
**Usage:** "That transition only fires after a successful challenge response."
**Related:** state machine, message, trigger

### challenge-response
**Meaning:** Authentication where one side sends random data the other must transform with a secret.
**Usage:** "Challenge-response means replaying yesterday's packet fails: the nonce moved."
**Related:** nonce, authentication, handshake

### nonce
**Meaning:** A fresh random value used once to prevent replay and bind a session.
**Usage:** "The nonce in byte 8 changes per session and never repeats in the capture."
**Related:** challenge-response, replay protection, random

### replay protection
**Meaning:** Mechanisms (nonces, counters, timestamps) ensuring old messages cannot be resent usefully.
**Usage:** "Replay protection is just a monotonic counter: increment it and replay works."
**Related:** nonce, sequence number, MITM

### traffic replay
**Meaning:** Resending captured messages to an endpoint to reproduce behavior or test responses.
**Usage:** "Traffic replay reproduced the crash without the original hardware."
**Related:** pcap, black-box testing, fuzzing

### black-box testing (protocol black-box)
**Meaning:** Probing an endpoint only through its interface, without source or disassembly.
**Usage:** "Black-box testing mapped the command set by trying every opcode."
**Related:** fuzzing, enumeration, protocol RE

### fuzzing (protocol fuzzing)
**Meaning:** Feeding mutated/random inputs to find crashes, states or undocumented behavior.
**Usage:** "Protocol fuzzing found an opcode that resets the device."
**Related:** mutation fuzzing, coverage, black-box

### mutation fuzzing
**Meaning:** Fuzzing by mutating valid seeds (captures) rather than generating from scratch.
**Usage:** "Mutation fuzzing flipped length bytes and found the overflow."
**Related:** fuzzing, seed corpus, coverage

### generation-based fuzzing
**Meaning:** Building inputs from a grammar/model of the protocol instead of mutating captures.
**Usage:** "Generation-based fuzzing reached the authenticated states mutation never found."
**Related:** grammar, state machine, model-based

### seed corpus
**Meaning:** Interesting and valid inputs kept as starting points for mutation fuzzing.
**Usage:** "Grow the seed corpus with every input that reaches a new state."
**Related:** mutation fuzzing, coverage, replay

### coverage-guided fuzzing
**Meaning:** Fuzzing steered by which code/branches the input reaches in the target.
**Usage:** "Coverage-guided fuzzing doubled the states reached in an hour."
**Related:** code coverage, feedback, fuzzing

### stateful fuzzing (protocol state fuzzing)
**Meaning:** Fuzzing multi-message sequences respecting (and violating) session state.
**Usage:** "Stateful fuzzing sent `WRITE` before `AUTH` and the parser accepted it."
**Related:** state machine, sequence fuzzing, session

### differential analysis (message diffing)
**Meaning:** Comparing many captures to isolate which bytes vary, correlate or stay constant.
**Usage:** "Differential analysis showed bytes 10-11 are a timestamp, not crypto."
**Related:** traffic analysis, correlation, constant field

### constant field
**Meaning:** Bytes identical across captures (magic, version, fixed flags) versus varying fields.
**Usage:** "The constant field at offset 3 is the length of the fixed header."
**Related:** differential analysis, header, magic

### entropy analysis (protocol)
**Meaning:** Measuring randomness per byte offset to spot encryption/compression boundaries.
**Usage:** "Entropy analysis cut the message at byte 16: everything after is encrypted."
**Related:** crypto identification, encrypted payload, structure

### crypto identification
**Meaning:** Recognising algorithms from constants, sizes, round structure or library fingerprints.
**Usage:** "Crypto identification flagged AES-GCM from the 12-byte nonce and 16-byte tag."
**Related:** AES, ChaCha20, constants, entropy

### known plaintext / known-ciphertext
**Meaning:** Paired plain and encrypted versions of messages, used to test keystream reuse or structure.
**Usage:** "Known plaintext XOR known ciphertext exposed the reused keystream."
**Related:** keystream reuse, crypto analysis, XOR

### keystream reuse
**Meaning:** Using the same stream-cipher/nonce key stream for two messages, leaking their XOR.
**Usage:** "Keystream reuse between sessions handed us both plaintexts."
**Related:** nonce, known plaintext, XOR

### block size / tag size fingerprints
**Meaning:** Fixed sizes (16-byte AES blocks, 16-byte tags, 32-byte hashes) hinting at algorithms.
**Usage:** "A 16-byte trailing tag after the ciphertext screams AEAD."
**Related:** crypto identification, AEAD, IV

### IV (initialization vector)
**Meaning:** The random value seeding a block/stream cipher mode per message/session.
**Usage:** "The IV is the first 16 bytes; the device reuses it across reboots."
**Related:** CBC, nonce, crypto identification

### AEAD (authenticated encryption)
**Meaning:** Encryption providing confidentiality plus a forgery-proof tag (e.g. AES-GCM, ChaCha20-Poly1305).
**Usage:** "AEAD means flipping a ciphertext bit fails the whole message."
**Related:** tag, GCM, integrity

### authentication tag (MAC)
**Meaning:** A value proving a message's authenticity/integrity, appended by AEAD or HMAC.
**Usage:** "The tag does not verify after we flip one payload byte: good, it's real AEAD."
**Related:** HMAC, AEAD, integrity

### HMAC
**Meaning:** A keyed hash-based message authentication code.
**Usage:** "HMAC-SHA256 with a device key authenticates every command."
**Related:** MAC, hash, authentication

### integrity vs. confidentiality
**Meaning:** A protocol may protect integrity only (CRC/HMAC) while leaving contents readable.
**Usage:** "Integrity-only protection: we can read every byte but cannot forge one."
**Related:** CRC, HMAC, encryption

### serialization format (binary serialization)
**Meaning:** The encoding of structured data on the wire (protobuf, CBOR, custom structs).
**Usage:** "The payload is protobuf; field numbers map straight to the schema."
**Related:** protobuf, CBOR, TLV, message format

### protobuf (Protocol Buffers)
**Meaning:** Google's binary serialization with field tags, wire types and varints.
**Usage:** "Protobuf's varint lengths explained the odd length nibbles."
**Related:** serialization, varint, schema recovery

### varint (variable-length integer)
**Meaning:** An integer encoding using 7 bits per byte with a continuation bit.
**Usage:** "A varint over 60000 spans three bytes, shifting every later field."
**Related:** protobuf, length field, encoding

### endianness (byte order)
**Meaning:** Whether multi-byte values are stored most-significant byte first (big) or last (little).
**Usage:** "Endianness flips after the version byte: headers are big, payloads little."
**Related:** length field, struct layout, encoding

### stream vs. datagram protocol framing
**Meaning:** TCP streams need explicit framing; UDP datagrams carry their own boundaries.
**Usage:** "Stream framing needed a length prefix; the datagram version did not."
**Related:** framing, TCP, UDP

### retransmission
**Meaning:** A sender repeating a message deemed lost, visible as duplicates in the capture.
**Usage:** "Retransmission duplicates share the sequence number: count each once."
**Related:** sequence number, capture analysis, reliability

### fragmentation (message fragmentation)
**Meaning:** Splitting one logical message across multiple physical packets/frames.
**Usage:** "Fragmentation hid the header in the second packet of the burst."
**Related:** framing, reassembly, pcap

### reassembly
**Meaning:** Joining fragments/streams back into complete messages for analysis.
**Usage:** "Reassembly of the TCP stream recovered the full 4 KB record."
**Related:** fragmentation, stream, Wireshark

### tunnel / encapsulation
**Meaning:** Carrying one protocol inside another's payload (e.g. TLS in TCP, custom in UDP).
**Usage:** "The tunnel's inner header is the real protocol; outer is just transport."
**Related:** encapsulation, nesting, peer

### peer (endpoint)
**Meaning:** One side of a communication (host/device/client/server).
**Usage:** "Treat the device as the peer: send it valid frames and watch it answer."
**Related:** session, black-box, endpoint

### MITM (man-in-the-middle) position
**Meaning:** A vantage point between peers that can observe and alter traffic.
**Usage:** "From a MITM position we could swap the unauthenticated key exchange."
**Related:** key exchange, replay, interception

### protocol grammar (inferred grammar)
**Meaning:** The recovered rules for well-formed messages and sequences, used for tooling/fuzzing.
**Usage:** "The inferred grammar is a table, not a parser: good enough for the fuzzer."
**Related:** generation-based fuzzing, state machine, dissector

### dissector development
**Meaning:** Writing a decoder (e.g. Wireshark/tshark) from the inferred format.
**Usage:** "Dissector development took an afternoon once the header table was stable."
**Related:** dissector, Wireshark, message format

### oracle (protocol oracle)
**Meaning:** An endpoint/function that tells you whether a guess (key, byte, message) is correct.
**Usage:** "The error-code oracle leaked the correct byte one query at a time."
**Related:** side channel, timing, black-box

### length-extension / truncated MAC issues
**Meaning:** Crypto pitfalls (length extension on naive hashes, truncated tags) weakening authentication.
**Usage:** "A truncated 4-byte tag is brute-forceable online: the oracle accepts guesses."
**Related:** HMAC, tag, oracle

### proprietary transport (serial / radio framing)
**Meaning:** Custom framing over UART, SPI, CAN, BLE or radio links with its own sync/checksum rules.
**Usage:** "The radio framing adds preamble and CRC on top of our message format."
**Related:** UART, CAN, BLE, framing

### CAN bus (protocol sense)
**Meaning:** Vehicle/industrial bus frames with 11/29-bit IDs rather than addresses; RE focuses on ID traffic.
**Usage:** "CAN RE starts by logging IDs and correlating them with dashboard actions."
**Related:** bus analysis, arbitration, frame ID

### BLE GATT (protocol RE sense)
**Meaning:** Bluetooth LE characteristics/properties discovered and read/written as the protocol surface.
**Usage:** "BLE GATT enumeration found a writable characteristic holding the key."
**Related:** characteristic, enumeration, radio

### Modbus (protocol RE sense)
**Meaning:** A simple master/slave industrial protocol whose function codes and registers are the format.
**Usage:** "Modbus RE is just mapping register ranges to meaning."
**Related:** industrial protocol, register, function code

### replay attack
**Meaning:** Resending a captured valid message to achieve its effect again.
**Usage:** "A replay attack opened the lock because the command had no counter."
**Related:** replay protection, nonce, traffic replay

### downgrade (protocol downgrade)
**Meaning:** Forcing peers to a weaker version/crypto than they would negotiate normally.
**Usage:** "A downgrade to the v1 header skipped the HMAC entirely."
**Related:** version negotiation, handshake, fallback

### version negotiation
**Meaning:** The handshake exchange selecting protocol version/features.
**Usage:** "Version negotiation is a single byte; set it to 1 and old crypto applies."
**Related:** handshake, downgrade, version field

### keepalive / heartbeat
**Meaning:** Periodic empty/small messages proving a peer/connection is still alive.
**Usage:** "The heartbeat every 5 s is the most frequent frame in the capture."
**Related:** session, timing, framing

### flow-control field
**Meaning:** Header bits/values limiting how much a peer may send before acknowledgment.
**Usage:** "The flow-control field caps us at eight outstanding requests."
**Related:** header, window, acknowledgment

### acknowledgment (ACK)
**Meaning:** A message confirming receipt, often carrying the peer's next expected sequence.
**Usage:** "The ACK's number is the next sequence the sender should use."
**Related:** sequence number, reliability, flow control

### negative acknowledgment (NACK)
**Meaning:** A message requesting retransmission of specific missing/corrupt data.
**Usage:** "A NACK burst follows every dropped frame in the capture."
**Related:** ACK, retransmission, reliability
