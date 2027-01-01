# Protocol Reverse Engineering

Recovering undocumented wire formats, state machines and cryptography from captures and endpoints.

### protocol reverse engineering (protocol RE)
**Meaning:** Determining an unknown communication protocol's message format, sequencing and crypto from traffic and binaries.
**Usage:** "Protocol RE took it from opaque blobs to a documented state machine."
**Related:** packet analysis, message format, state machine, black-box testing
**Plain:** Working out how an unknown communication method works, its message layout, order of messages and encryption, by studying recorded traffic and the programs that use it.
**Simple:** Listening to two walkie-talkies chatting in code, you figure out which beeps mean hello, which mean yes, and in what order.

### packet capture (pcap)
**Meaning:** A recorded sequence of network packets with timestamps, analyzable offline.
**Usage:** "The pcap showed the handshake as four tiny fixed-size packets."
**Related:** Wireshark, traffic replay, capture file
**Plain:** A packet capture is a recording of network messages with the time each arrived, saved so it can be studied later.
**Simple:** Like recording every text in a group chat with timestamps, then scrolling back through it afterward.

### Wireshark
**Meaning:** The standard packet analyzer with deep protocol dissectors and follow-stream views.
**Usage:** "Wireshark's follow-TCP-stream stitched the fragmented messages together."
**Related:** pcap, dissector, protocol RE
**Plain:** Wireshark is a widely used program that shows recorded network traffic, breaks messages into labeled parts and can stitch a whole conversation back together.
**Simple:** Like a magnifying glass for internet traffic: every message shows up with its parts named, and you can replay a whole chat.

### dissector
**Meaning:** A parser that decodes captured bytes into a protocol's fields and values.
**Usage:** "Writing a Wireshark dissector made the custom header legible."
**Related:** Wireshark, protocol grammar, field decoding
**Plain:** A dissector reads raw captured bytes and translates them into the named parts of a message and their values.
**Simple:** A decoder ring turns a string of numbers into words: "sender", "command", "temperature 21".

### message format
**Meaning:** The layout of fields in a protocol message: header, length, type, payload, trailer/checksum.
**Usage:** "The message format is magic(2) + type(1) + length(2) + payload + CRC(2)."
**Related:** header, TLV, framing, length field
**Plain:** A message format is the fixed layout of a message's parts: a start section, its size, its kind, the content, and often an ending check value.
**Simple:** A shipping label: sender at top, weight box, package type, then contents, with a barcode at the bottom.

### framing
**Meaning:** How message boundaries are determined on a byte stream (length prefix, delimiter, or fixed size).
**Usage:** "Framing is length-prefixed big-endian; delimiters never appear in payloads."
**Related:** message format, stream vs. datagram, delimiter
**Plain:** Framing is how a receiver tells where one message ends and the next begins in a continuous flow of bytes, using a stated length, a separator mark or a fixed size.
**Simple:** Reading a long ribbon of letters, you know words end at each dot, so you can split them apart.

### length field
**Meaning:** A header field stating the size of the following payload (or whole message).
**Usage:** "The length field counts only the payload, not the header."
**Related:** framing, header, TLV
**Plain:** A length field is a number near the start of a message saying how big the following content, or the whole message, is.
**Simple:** A box labeled "contains 12 cookies" so you know when you have taken them all out.

### TLV (type-length-value)
**Meaning:** A encoding where each field carries its type, length and value.
**Usage:** "TLV chunks make the format extensible without a version bump."
**Related:** message format, header, extensibility
**Plain:** TLV stores each piece of data as three parts: what kind it is, how long it is, and the data itself, so readers can skip kinds they don't understand.
**Simple:** Each envelope says "photo, 3 pages" then holds the pages. Don't want photos? Skip three pages.

### header (protocol header)
**Meaning:** The leading bytes of a message: magic, version, type, flags, length, sequence.
**Usage:** "The header's sequence byte increments even on retransmits."
**Related:** message format, magic, flags
**Plain:** A protocol header is the opening section of a message, holding details such as an identifying mark, version, message kind, settings, size and a counting number.
**Simple:** The top of a letter: who it's for, the date, the letter number, before the actual message begins.

### magic bytes (protocol magic / sync word)
**Meaning:** A constant prefix identifying a protocol or message type.
**Usage:** "The magic word `A5 3C` opens every frame from this device."
**Related:** header, signature, framing
**Plain:** Magic bytes are a fixed sequence at the start of a message that identifies which protocol or kind of message it is.
**Simple:** Every secret-club note starts with the same doodle, so members instantly know it's a club note.

### opcode (message type / command)
**Meaning:** A field selecting which operation a message requests or reports.
**Usage:** "Opcode 0x12 reads the sensor; 0x13 writes it. Everything else is reserved."
**Related:** command set, message type, dispatch
**Plain:** An opcode is a part of a message that says which action it is asking for or reporting.
**Simple:** A remote's buttons: button 1 means volume up, button 2 means volume down; the TV checks which number it got.

### command set
**Meaning:** The full inventory of opcodes/operations a protocol exposes.
**Usage:** "Fuzzing revealed three undocumented opcodes beyond the manual's list."
**Related:** opcode, enumeration, black-box
**Plain:** A command set is the complete list of operations a protocol offers, every action a message can request.
**Simple:** The full menu of a drink machine: every button and what each one makes.

### payload
**Meaning:** The meaningful content of a message after its header (and before trailer/checksum).
**Usage:** "The payload is a fixed 12-byte struct; only bytes 4-7 vary."
**Related:** message format, header, trailer
**Plain:** The payload is the useful content of a message, the part after the header and before any ending check bytes.
**Simple:** In a parcel, the payload is the gift inside, not the label or the tape.

### trailer / footer
**Meaning:** Trailing bytes after the payload, usually a checksum/CRC or terminator.
**Usage:** "The trailer is a CRC-16 over header plus payload, low byte first."
**Related:** checksum, CRC, message format
**Plain:** A trailer is the bytes at the end of a message, after the content, usually a check value or an end marker.
**Simple:** The "The End" page at the back of a book, or a seal stamped on the last page.

### checksum (protocol checksum)
**Meaning:** A short integrity value (sum, XOR, CRC) verifying a message was not corrupted.
**Usage:** "Recompute the checksum after editing the capture or the replay is rejected."
**Related:** CRC, trailer, integrity
**Plain:** A checksum is a short value calculated from a message's contents and sent with it, so the receiver can recompute it and notice if the message got damaged.
**Simple:** You add up the digits of an order number and write the total beside it. A smudged digit makes the totals disagree.

### CRC (cyclic redundancy check)
**Meaning:** A polynomial-based checksum common in serial/radio protocols.
**Usage:** "CRC-16/MODBUS with reflected bits matched every third frame."
**Related:** checksum, polynomial, error detection
**Plain:** A CRC is a kind of checksum calculated with a specific mathematical recipe, often used by cable and radio links to detect damaged messages.
**Simple:** A radio message ends with a code computed from its words. One crackled word, and the code no longer fits.

### sequence number
**Meaning:** A counter identifying message order and detecting loss/duplication.
**Usage:** "The sequence number skips after a reconnect: the session restarted."
**Related:** header, handshake, state machine
**Plain:** A sequence number is a counter on each message showing its order, so missing or repeated messages can be spotted.
**Simple:** Numbered pages of a letter: if page 3 is missing or page 4 arrives twice, you notice.

### session (protocol session)
**Meaning:** One logical conversation between peers, with its own state and keys.
**Usage:** "A new session renegotiates keys and resets the sequence."
**Related:** handshake, state machine, renegotiation
**Plain:** A protocol session is one complete conversation between two sides, with its own progress and its own secret keys.
**Simple:** One phone call: it starts, both sides agree on a code word, chat, then hang up. Next call, new code word.

### handshake
**Meaning:** The opening exchange establishing version, features, keys and parameters.
**Usage:** "The handshake carries the randoms from which both sides derive the session key."
**Related:** session, key exchange, negotiation
**Plain:** A handshake is the opening exchange where two sides agree on version, features, secret keys and settings before real messages begin.
**Simple:** Two spies meet: "Speak English?" "Yes." "Use code B?" "Agreed." Only then do they share news.

### key exchange
**Meaning:** The method (Diffie-Hellman, pre-shared, RSA) by which peers agree on session keys.
**Usage:** "Key exchange is plain DH with no authentication: later messages fall to a MITM."
**Related:** handshake, crypto identification, shared secret
**Plain:** Key exchange is how two sides arrive at shared secret keys for a session, through a math method, a pre-agreed secret, or another scheme.
**Simple:** Two friends agree on a secret word for passing notes, without anyone watching able to learn it.

### state machine (protocol state machine)
**Meaning:** The set of states (idle, negotiating, authenticated, streaming) and valid transitions between them.
**Usage:** "The state machine forbids `START` before `AUTH`, which the fuzzer keeps hitting."
**Related:** session, transition, protocol RE
**Plain:** A protocol state machine lists the stages a conversation can be in, such as idle or logged in, and which moves between stages are allowed.
**Simple:** A vending machine: you can't pick a drink before paying. Insert coin, then choose, then collect.

### transition (state transition)
**Meaning:** A move between protocol states triggered by a message or event.
**Usage:** "That transition only fires after a successful challenge response."
**Related:** state machine, message, trigger
**Plain:** A state transition is a move from one stage of a conversation to another, caused by a particular message or event.
**Simple:** A traffic light switches from red to green only when its timer or a waiting car triggers it.

### challenge-response
**Meaning:** Authentication where one side sends random data the other must transform with a secret.
**Usage:** "Challenge-response means replaying yesterday's packet fails: the nonce moved."
**Related:** nonce, authentication, handshake
**Plain:** Challenge-response proves identity: one side sends fresh random data, and the other must transform it with a shared secret and send back the result.
**Simple:** A guard says a random number; you answer with that number plus your secret number. Tomorrow's number is different.

### nonce
**Meaning:** A fresh random value used once to prevent replay and bind a session.
**Usage:** "The nonce in byte 8 changes per session and never repeats in the capture."
**Related:** challenge-response, replay protection, random
**Plain:** A nonce is a fresh random value used only once, so an old message can't be reused and each session is tied to its own value.
**Simple:** A ticket with a unique number torn off at the door; the same ticket shown twice gets rejected.

### replay protection
**Meaning:** Mechanisms (nonces, counters, timestamps) ensuring old messages cannot be resent usefully.
**Usage:** "Replay protection is just a monotonic counter: increment it and replay works."
**Related:** nonce, sequence number, MITM
**Plain:** Replay protection uses one-time values, counters or timestamps so that resending an old, recorded message has no effect.
**Simple:** Each movie ticket gets punched at the door, so reusing yesterday's ticket won't get you in.

### traffic replay
**Meaning:** Resending captured messages to an endpoint to reproduce behavior or test responses.
**Usage:** "Traffic replay reproduced the crash without the original hardware."
**Related:** pcap, black-box testing, fuzzing
**Plain:** Recorded messages are sent again to a device or service to reproduce its behavior or see how it responds.
**Simple:** You record yourself saying "lights on" to a smart speaker, play the recording back, and watch what happens.

### black-box testing (protocol black-box)
**Meaning:** Probing an endpoint only through its interface, without source or disassembly.
**Usage:** "Black-box testing mapped the command set by trying every opcode."
**Related:** fuzzing, enumeration, protocol RE
**Plain:** Testing a service or device only by sending it messages and watching replies, without seeing its source code or inner workings.
**Simple:** You press every button on a mystery gadget to learn what each does, without opening the case.

### fuzzing (protocol fuzzing)
**Meaning:** Feeding mutated/random inputs to find crashes, states or undocumented behavior.
**Usage:** "Protocol fuzzing found an opcode that resets the device."
**Related:** mutation fuzzing, coverage, black-box
**Plain:** Fuzzing sends a device or program many altered or random inputs to find crashes, hidden behaviors or unexpected stages.
**Simple:** A kid mashes random buttons on a toy until it does something its manual never mentioned.

### mutation fuzzing
**Meaning:** Fuzzing by mutating valid seeds (captures) rather than generating from scratch.
**Usage:** "Mutation fuzzing flipped length bytes and found the overflow."
**Related:** fuzzing, seed corpus, coverage
**Plain:** Mutation fuzzing starts from real, valid messages and changes them slightly, instead of building inputs from nothing.
**Simple:** You take a working cake recipe and swap one ingredient at a time to see which change ruins the cake.

### generation-based fuzzing
**Meaning:** Building inputs from a grammar/model of the protocol instead of mutating captures.
**Usage:** "Generation-based fuzzing reached the authenticated states mutation never found."
**Related:** grammar, state machine, model-based
**Plain:** Generation-based fuzzing builds test inputs from a description of the protocol's rules, rather than altering recorded messages.
**Simple:** Instead of scribbling on old forms, you fill in fresh forms following the rules, with odd but allowed answers.

### seed corpus
**Meaning:** Interesting and valid inputs kept as starting points for mutation fuzzing.
**Usage:** "Grow the seed corpus with every input that reaches a new state."
**Related:** mutation fuzzing, coverage, replay
**Plain:** A seed corpus is a collection of interesting, valid inputs kept as starting points that a fuzzer then alters.
**Simple:** A box of favorite Lego builds you keep, then modify piece by piece to try new designs.

### coverage-guided fuzzing
**Meaning:** Fuzzing steered by which code/branches the input reaches in the target.
**Usage:** "Coverage-guided fuzzing doubled the states reached in an hour."
**Related:** code coverage, feedback, fuzzing
**Plain:** Coverage-guided fuzzing watches which parts of the target's code each input reaches and favors inputs that reach new parts.
**Simple:** Exploring a maze, you keep the paths that opened new rooms and try more variations of those.

### stateful fuzzing (protocol state fuzzing)
**Meaning:** Fuzzing multi-message sequences respecting (and violating) session state.
**Usage:** "Stateful fuzzing sent `WRITE` before `AUTH` and the parser accepted it."
**Related:** state machine, sequence fuzzing, session
**Plain:** Stateful fuzzing sends whole sequences of messages, sometimes following the expected order of a conversation and sometimes breaking it on purpose.
**Simple:** Testing a vending machine, you sometimes pay then choose, and sometimes choose first, to see if it still serves a drink.

### differential analysis (message diffing)
**Meaning:** Comparing many captures to isolate which bytes vary, correlate or stay constant.
**Usage:** "Differential analysis showed bytes 10-11 are a timestamp, not crypto."
**Related:** traffic analysis, correlation, constant field
**Plain:** Many recorded messages are compared side by side to find which bytes change, which change together and which never change.
**Simple:** Comparing ten receipts from one shop: the shop name never changes, the date always does, the total varies.

### constant field
**Meaning:** Bytes identical across captures (magic, version, fixed flags) versus varying fields.
**Usage:** "The constant field at offset 3 is the length of the fixed header."
**Related:** differential analysis, header, magic
**Plain:** A constant field is a part of a message that stays identical across all recordings, such as an identifying mark or version, unlike parts that vary.
**Simple:** On every bus ticket, the company logo is the same, while the date and seat number change.

### entropy analysis (protocol)
**Meaning:** Measuring randomness per byte offset to spot encryption/compression boundaries.
**Usage:** "Entropy analysis cut the message at byte 16: everything after is encrypted."
**Related:** crypto identification, encrypted payload, structure
**Plain:** Each position in a message is measured for how random its values look. Sharp changes in randomness hint where encrypted or compressed parts begin.
**Simple:** A letter starts in readable words, then turns into gibberish. You can see exactly where the secret code starts.

### crypto identification
**Meaning:** Recognising algorithms from constants, sizes, round structure or library fingerprints.
**Usage:** "Crypto identification flagged AES-GCM from the 12-byte nonce and 16-byte tag."
**Related:** AES, ChaCha20, constants, entropy
**Plain:** Identifying which encryption or hashing method is in use from clues like known numbers, data sizes, repeated patterns or recognizable code.
**Simple:** Like recognizing a lock brand just from the shape and size of its keyhole.

### known plaintext / known-ciphertext
**Meaning:** Paired plain and encrypted versions of messages, used to test keystream reuse or structure.
**Usage:** "Known plaintext XOR known ciphertext exposed the reused keystream."
**Related:** keystream reuse, crypto analysis, XOR
**Plain:** Pairs of the same message, one readable and one encrypted, studied together to learn how the encryption is built or whether it repeats.
**Simple:** You have a secret note and also know what it says, so you can work out how each letter was swapped.

### keystream reuse
**Meaning:** Using the same stream-cipher/nonce key stream for two messages, leaking their XOR.
**Usage:** "Keystream reuse between sessions handed us both plaintexts."
**Related:** nonce, known plaintext, XOR
**Plain:** Keystream reuse happens when the same encryption key stream encrypts two messages, so combining the two encrypted messages reveals information about both originals.
**Simple:** Two secret notes use the same scramble sheet. Laying them over each other cancels the sheet and exposes what both said.

### block size / tag size fingerprints
**Meaning:** Fixed sizes (16-byte AES blocks, 16-byte tags, 32-byte hashes) hinting at algorithms.
**Usage:** "A 16-byte trailing tag after the ciphertext screams AEAD."
**Related:** crypto identification, AEAD, IV
**Plain:** Certain fixed data sizes, such as chunks or check values of a typical length, hint at which encryption or hashing method a protocol uses.
**Simple:** Spotting a box exactly the size of a pizza, you guess there's pizza inside before opening it.

### IV (initialization vector)
**Meaning:** The random value seeding a block/stream cipher mode per message/session.
**Usage:** "The IV is the first 16 bytes; the device reuses it across reboots."
**Related:** CBC, nonce, crypto identification
**Plain:** An IV is a random starting value mixed into encryption for each message or session, so identical messages don't encrypt to identical results.
**Simple:** Shuffle a deck differently before dealing each game, so the same hand never looks the same twice.

### AEAD (authenticated encryption)
**Meaning:** Encryption providing confidentiality plus a forgery-proof tag (e.g. AES-GCM, ChaCha20-Poly1305).
**Usage:** "AEAD means flipping a ciphertext bit fails the whole message."
**Related:** tag, GCM, integrity
**Plain:** AEAD is encryption that both hides a message and adds a tag that fails to check if anyone changes even a single bit of it.
**Simple:** A sealed, opaque envelope with a wax seal: nobody can read inside, and tampering breaks the seal.

### authentication tag (MAC)
**Meaning:** A value proving a message's authenticity/integrity, appended by AEAD or HMAC.
**Usage:** "The tag does not verify after we flip one payload byte: good, it's real AEAD."
**Related:** HMAC, AEAD, integrity
**Plain:** An authentication tag is a value attached to a message that proves it came from someone holding the key and was not changed.
**Simple:** A signed sticker on a jar lid; if the sticker doesn't match the signature, the jar was opened.

### HMAC
**Meaning:** A keyed hash-based message authentication code.
**Usage:** "HMAC-SHA256 with a device key authenticates every command."
**Related:** MAC, hash, authentication
**Plain:** HMAC is a check value made by mixing a secret key with a message's contents, so only key holders can create a valid one.
**Simple:** Two friends add a secret word before stamping each note; a forger without the word can't make a matching stamp.

### integrity vs. confidentiality
**Meaning:** A protocol may protect integrity only (CRC/HMAC) while leaving contents readable.
**Usage:** "Integrity-only protection: we can read every byte but cannot forge one."
**Related:** CRC, HMAC, encryption
**Plain:** A protocol may only check that messages weren't changed, without hiding their contents, so outsiders can read them but not alter them unnoticed.
**Simple:** A postcard with a tamper-proof seal: anyone can read it, but nobody can change a word unnoticed.

### serialization format (binary serialization)
**Meaning:** The encoding of structured data on the wire (protobuf, CBOR, custom structs).
**Usage:** "The payload is protobuf; field numbers map straight to the schema."
**Related:** protobuf, CBOR, TLV, message format
**Plain:** A serialization format is the agreed way of turning structured data into a sequence of bytes to send, and back again on the other side.
**Simple:** Packing a suitcase by a fixed plan so whoever unpacks knows shirts are on the left, shoes on the right.

### protobuf (Protocol Buffers)
**Meaning:** Google's binary serialization with field tags, wire types and varints.
**Usage:** "Protobuf's varint lengths explained the odd length nibbles."
**Related:** serialization, varint, schema recovery
**Plain:** Protobuf is Google's compact way of turning structured data into bytes, labeling each piece with a field number and storing numbers in variable lengths.
**Simple:** Each item in a box carries a numbered sticker, so the receiver checks the list and knows item 3 is the address.

### varint (variable-length integer)
**Meaning:** An integer encoding using 7 bits per byte with a continuation bit.
**Usage:** "A varint over 60000 spans three bytes, shifting every later field."
**Related:** protobuf, length field, encoding
**Plain:** A varint stores a whole number using as many bytes as needed: each byte holds part of the number plus a flag saying whether more bytes follow.
**Simple:** Writing a number across cards; each card says "more coming" or "last one", so small numbers need one card.

### endianness (byte order)
**Meaning:** Whether multi-byte values are stored most-significant byte first (big) or last (little).
**Usage:** "Endianness flips after the version byte: headers are big, payloads little."
**Related:** length field, struct layout, encoding
**Plain:** Endianness is the order in which the bytes of a multi-byte number are stored: biggest part first (big-endian) or smallest part first (little-endian).
**Simple:** Writing a date as year-month-day versus day-month-year: same date, different order, and you must know which.

### stream vs. datagram protocol framing
**Meaning:** TCP streams need explicit framing; UDP datagrams carry their own boundaries.
**Usage:** "Stream framing needed a length prefix; the datagram version did not."
**Related:** framing, TCP, UDP
**Plain:** Connections that deliver a continuous flow of bytes need extra markers to separate messages, while those sending separate packets keep each message's boundaries automatically.
**Simple:** Speaking nonstop on a phone, you need "over" to end each message. Text messages arrive already separated.

### retransmission
**Meaning:** A sender repeating a message deemed lost, visible as duplicates in the capture.
**Usage:** "Retransmission duplicates share the sequence number: count each once."
**Related:** sequence number, capture analysis, reliability
**Plain:** Retransmission is a sender resending a message it believes was lost, which shows up as duplicates in a recording.
**Simple:** You text a friend twice because the first seemed not to send; now they see the same message two times.

### fragmentation (message fragmentation)
**Meaning:** Splitting one logical message across multiple physical packets/frames.
**Usage:** "Fragmentation hid the header in the second packet of the burst."
**Related:** framing, reassembly, pcap
**Plain:** Fragmentation splits one complete message into several smaller packets that are sent separately.
**Simple:** A long letter is mailed as three envelopes, each holding a few pages.

### reassembly
**Meaning:** Joining fragments/streams back into complete messages for analysis.
**Usage:** "Reassembly of the TCP stream recovered the full 4 KB record."
**Related:** fragmentation, stream, Wireshark
**Plain:** Reassembly puts split pieces back together in order to rebuild complete messages for study.
**Simple:** Receiving three envelopes of pages, you sort them by page number and read the full letter.

### tunnel / encapsulation
**Meaning:** Carrying one protocol inside another's payload (e.g. TLS in TCP, custom in UDP).
**Usage:** "The tunnel's inner header is the real protocol; outer is just transport."
**Related:** encapsulation, nesting, peer
**Plain:** Tunneling carries one kind of communication inside the content of another kind, like a message wrapped within a second message.
**Simple:** A sealed letter placed inside another envelope; the outer one gets it delivered, the inner one holds the real message.

### peer (endpoint)
**Meaning:** One side of a communication (host/device/client/server).
**Usage:** "Treat the device as the peer: send it valid frames and watch it answer."
**Related:** session, black-box, endpoint
**Plain:** A peer is one side of a communication, such as a device, computer, app or server talking with another.
**Simple:** In a walkie-talkie chat, your friend's handset is the other side you talk to.

### MITM (man-in-the-middle) position
**Meaning:** A vantage point between peers that can observe and alter traffic.
**Usage:** "From a MITM position we could swap the unauthenticated key exchange."
**Related:** key exchange, replay, interception
**Plain:** A man-in-the-middle position is a spot between two communicating sides from which someone can watch, and possibly change, the messages passing through.
**Simple:** A classmate passing notes between two friends could read them, or rewrite them, before handing them on.

### protocol grammar (inferred grammar)
**Meaning:** The recovered rules for well-formed messages and sequences, used for tooling/fuzzing.
**Usage:** "The inferred grammar is a table, not a parser: good enough for the fuzzer."
**Related:** generation-based fuzzing, state machine, dissector
**Plain:** A protocol grammar is the set of rules, worked out from study, describing which messages and orders are valid, used to build tools and tests.
**Simple:** From many example sentences, you write down which word orders are allowed in a made-up language.

### dissector development
**Meaning:** Writing a decoder (e.g. Wireshark/tshark) from the inferred format.
**Usage:** "Dissector development took an afternoon once the header table was stable."
**Related:** dissector, Wireshark, message format
**Plain:** Dissector development is writing a decoder, often for a tool like Wireshark, that turns captured bytes into named parts using the format that was worked out.
**Simple:** After figuring out a secret alphabet, you build a decoder wheel so anyone can read the notes instantly.

### oracle (protocol oracle)
**Meaning:** An endpoint/function that tells you whether a guess (key, byte, message) is correct.
**Usage:** "The error-code oracle leaked the correct byte one query at a time."
**Related:** side channel, timing, black-box
**Plain:** A protocol oracle is a device or function that reveals whether a guess, such as a key, byte or message, is right.
**Simple:** A lock that clicks differently when one digit is right, letting someone find the code one digit at a time.

### length-extension / truncated MAC issues
**Meaning:** Crypto pitfalls (length extension on naive hashes, truncated tags) weakening authentication.
**Usage:** "A truncated 4-byte tag is brute-forceable online: the oracle accepts guesses."
**Related:** HMAC, tag, oracle
**Plain:** Careless ways of building a message's check tag let forgeries pass. A naively built tag may let someone tack on extra data with a matching tag, and a too-short tag can be guessed by trial.
**Simple:** A wax seal so tiny that someone can try a few fakes until one passes as real.

### proprietary transport (serial / radio framing)
**Meaning:** Custom framing over UART, SPI, CAN, BLE or radio links with its own sync/checksum rules.
**Usage:** "The radio framing adds preamble and CRC on top of our message format."
**Related:** UART, CAN, BLE, framing
**Plain:** Custom ways of marking message start, end and checks on cable, short-range wireless or radio connections, rather than standard internet rules.
**Simple:** Two toy walkie-talkies use their own beep to start each message and their own tone to end it.

### BLE GATT (protocol RE sense)
**Meaning:** Bluetooth LE characteristics/properties discovered and read/written as the protocol surface.
**Usage:** "BLE GATT enumeration found a writable characteristic holding the key."
**Related:** characteristic, enumeration, radio
**Plain:** In Bluetooth Low Energy, devices expose named values that can be read or written; studying these values reveals how the device communicates.
**Simple:** A smart lamp shows a list of slots: one for brightness, one for color. Writing a slot changes the lamp.

### Modbus (protocol RE sense)
**Meaning:** A simple master/slave industrial protocol whose function codes and registers are the format.
**Usage:** "Modbus RE is just mapping register ranges to meaning."
**Related:** industrial protocol, register, function code
**Plain:** Modbus is a simple factory-equipment protocol where one controller asks devices to read or write numbered storage slots using numbered commands.
**Simple:** A foreman shouts "slot 5, read!" and a machine answers with the number stored there.

### replay attack
**Meaning:** Resending a captured valid message to achieve its effect again.
**Usage:** "A replay attack opened the lock because the command had no counter."
**Related:** replay protection, nonce, traffic replay
**Plain:** A replay attack resends a recorded, valid message so that its action happens again.
**Simple:** Someone records the beep of a garage remote, plays it later, and the garage door opens again.

### downgrade (protocol downgrade)
**Meaning:** Forcing peers to a weaker version/crypto than they would negotiate normally.
**Usage:** "A downgrade to the v1 header skipped the HMAC entirely."
**Related:** version negotiation, handshake, fallback
**Plain:** A downgrade tricks two sides into using an older or weaker version or encryption than they would normally pick.
**Simple:** Two people could speak in code, but a listener convinces them to switch to plain words.

### version negotiation
**Meaning:** The handshake exchange selecting protocol version/features.
**Usage:** "Version negotiation is a single byte; set it to 1 and old crypto applies."
**Related:** handshake, downgrade, version field
**Plain:** Version negotiation is the part of the opening exchange where both sides pick which protocol version and features to use.
**Simple:** Two players agree on house rules before a card game: "New rules?" "Yes, new rules."

### keepalive / heartbeat
**Meaning:** Periodic empty/small messages proving a peer/connection is still alive.
**Usage:** "The heartbeat every 5 s is the most frequent frame in the capture."
**Related:** session, timing, framing
**Plain:** A keepalive is a small message sent regularly to show the other side and the connection are still working.
**Simple:** During a long silence on a call, you say "still there?" every so often so nobody hangs up.

### flow-control field
**Meaning:** Header bits/values limiting how much a peer may send before acknowledgment.
**Usage:** "The flow-control field caps us at eight outstanding requests."
**Related:** header, window, acknowledgment
**Plain:** A flow-control field is a value in a message's header that limits how much one side may send before getting an acknowledgment.
**Simple:** A waiter says "I can carry three plates"; the kitchen hands over three, then waits until the waiter comes back.

### acknowledgment (ACK)
**Meaning:** A message confirming receipt, often carrying the peer's next expected sequence.
**Usage:** "The ACK's number is the next sequence the sender should use."
**Related:** sequence number, reliability, flow control
**Plain:** A short reply that tells the sender a message arrived. It often also says which numbered piece the receiver expects to get next.
**Simple:** You text a friend part three of a story. They reply: “Got it, send part four.”

### negative acknowledgment (NACK)
**Meaning:** A message requesting retransmission of specific missing/corrupt data.
**Usage:** "A NACK burst follows every dropped frame in the capture."
**Related:** ACK, retransmission, reliability
**Plain:** A reply asking the sender to send certain pieces again because they went missing or arrived damaged.
**Simple:** A friend reads your mailed chapters and writes back: “Page five was torn, please send it again.”

### ASN.1 / DER (Abstract Syntax Notation One, Distinguished Encoding Rules)
**Meaning:** ASN.1 is a schema language for describing data structures, and DER is its canonical binary tag-length-value encoding. Together they define X.509 certificates, PKCS keys and many telecom protocols.
**Usage:** "The blob starts with 0x30 0x82, so it's a DER SEQUENCE; run it through an ASN.1 parser."
**Related:** X.509 certificate, TLV (type-length-value), PEM, protocol reverse engineering
**Plain:** A standard way to describe data and pack it into bytes, used for digital certificates and phone network messages.
**Simple:** Like a strict form layout where every answer starts with its box number and how long it is.

### BLE sniffing (Bluetooth Low Energy sniffing)
**Meaning:** Capturing Bluetooth Low Energy packets over the air with dedicated hardware, such as nRF sniffers or Ubertooth, or via the phone's HCI snoop log, to reverse engineer device protocols, GATT services and pairing.
**Usage:** "Turn on the HCI snoop log and pair the lock; we'll see which GATT characteristic unlocks it."
**Related:** Bluetooth / BLE, GATT, Wireshark, protocol reverse engineering
**Plain:** Listening in on the short-range wireless messages between gadgets like fitness bands and phones, to understand how they talk.
**Simple:** Like holding a radio scanner near two walkie-talkies to note down what they say to each other.

### Charles Proxy / Fiddler (HTTP debugging proxies)
**Meaning:** Desktop HTTP and HTTPS proxies that sit between an app and the network, decrypt TLS using an installed root certificate, and let you inspect, replay, rewrite and throttle requests. Common for debugging and reversing mobile and desktop API traffic.
**Usage:** "Route the phone through Charles and you'll see the app hits a hidden v2 endpoint on login."
**Related:** mitmproxy, Burp Suite (Mobile Proxying), certificate pinning, man-in-the-middle (MITM)
**Plain:** Programs that sit between an app and the internet, showing every message the app sends and receives, even encrypted ones, once you trust their certificate.
**Simple:** Like a mail room that opens, reads and reseals every letter before passing it on.

### raw protobuf decoding (schemaless protobuf decoding)
**Meaning:** Reading Protocol Buffers bytes without the .proto file by parsing the wire format directly: each field's number and wire type are recovered, then types and meaning are inferred from values, for example with protoc --decode_raw.
**Usage:** "No .proto in the APK, so decode_raw the response and map field 3 to the user ID by hand."
**Related:** Protocol Buffers (protobuf), wire format, protocol reverse engineering, gRPC
**Plain:** Working out the contents of a compact data message without its official description, by reading the numbered pieces and guessing what each one means.
**Simple:** Like reading a form where the labels were cut off, guessing "box 3" is a phone number because it looks like one.

### SDR (software-defined radio)
**Meaning:** Radio hardware that digitises a wide band of radio frequencies so demodulation and decoding happen in software, letting one device capture, analyse and transmit many protocols. Used to reverse key fobs, sensors and other RF links.
**Usage:** "Capture the remote's signal with the SDR, then use URH to recover the bit pattern."
**Related:** RF (Radio Frequency), rolling code (hopping code), protocol reverse engineering, demodulation
**Plain:** A radio whose tuning and decoding are done by a computer program, so one device can listen to, and send, many kinds of wireless signals.
**Simple:** Like a universal remote that can learn any TV's language instead of being built for one brand.

### USB sniffing (usbmon, USBPcap)
**Meaning:** Capturing the packets exchanged between a host and a USB device, using software capture such as Linux usbmon or Windows USBPcap viewed in Wireshark, or a hardware analyser, to reverse a device's control and data protocol.
**Usage:** "Sniff the vendor app with USBPcap and replay the control transfers from a Python script."
**Related:** USB descriptor, Wireshark, protocol reverse engineering, USB device/host/OTG
**Plain:** Recording the messages a computer and a plugged-in gadget send each other over the cable, to learn how to control the gadget yourself.
**Simple:** Like tapping a phone line to learn the exact words needed to order from a shop.

### CBOR (Concise Binary Object Representation)
**Meaning:** A compact binary data format standardised in RFC 8949 with a JSON-like data model plus binary strings and tags. It is used in constrained IoT protocols such as CoAP, in WebAuthn and in COSE security messages.
**Usage:** "The WebAuthn attestation object is CBOR, so decode it before you look for the public key."
**Related:** MessagePack, JSON, CoAP, WebAuthn
**Plain:** A way of packing data into very few bytes, like a shorthand version of the common JSON text format, popular on small connected gadgets.
**Simple:** Like writing a shopping list in shorthand codes so it fits on a tiny sticky note.

### MessagePack (msgpack)
**Meaning:** A compact binary serialisation format with a JSON-like data model of maps, arrays, strings and numbers, where small values are encoded in one or two bytes. Used in RPC systems, caches and game networking.
**Usage:** "The websocket frames look like garbage because they're MessagePack; decode them and they're just JSON-style maps."
**Related:** CBOR (Concise Binary Object Representation), JSON, serialization, Protocol Buffers (protobuf)
**Plain:** A way of packing structured data, like the common JSON format, into fewer bytes so it travels and stores more efficiently.
**Simple:** Like folding clothes tightly to fit the same outfit into a smaller bag.

### Netzob
**Meaning:** An open-source tool for reverse engineering unknown communication protocols that infers message formats by aligning and clustering captured messages, and infers the protocol state machine, which can then drive simulation or fuzzing.
**Usage:** "Feed the pcap to Netzob and it splits the messages into fields and guesses the length and type bytes."
**Related:** protocol reverse engineering, differential analysis (message diffing), state machine, fuzzing
**Plain:** A free tool that studies recorded messages between devices and guesses their structure and the order they are sent in.
**Simple:** Like comparing many letters from the same office to work out their standard template.

### rolling code (hopping code)
**Meaning:** A remote-entry scheme where the transmitter and receiver share a counter-driven algorithm so each button press sends a new code, defeating simple replay. Attacks like RollJam jam and capture an unused code to use later.
**Usage:** "It's a rolling code system, so replaying the capture fails unless we jam the receiver and keep a fresh code."
**Related:** replay attack, SDR (software-defined radio), KeeLoq, one-time password (OTP)
**Plain:** A system for car keys and garage remotes where each button press sends a new code, so recording one press and replaying it does not work.
**Simple:** Like a password that changes every time you use it, so overhearing it once is useless.

### MS-RPC interface reversing (MIDL interface recovery)
**Meaning:** Recovering Microsoft RPC interfaces from binaries by locating the interface UUID, procedure format strings and NDR stubs the MIDL compiler generated, then rebuilding the IDL so each remote procedure can be called or fuzzed.
**Usage:** "RpcView gave us the interface UUID; decompile the NDR format strings to rebuild the IDL for opnum 12."
**Related:** RPC (remote procedure call), IDL (interface definition language), COM (Component Object Model), named pipe
**Plain:** Working out the hidden list of commands a Windows program accepts from other programs, so you can call or test those commands yourself.
**Simple:** Like reconstructing a restaurant's secret menu by studying what the kitchen knows how to cook.

### FlatBuffers and Cap'n Proto (zero-copy serialization)
**Meaning:** Binary formats that lay data out so a program can read fields directly from the buffer without a decoding step. For reversers the signs are offsets, small tables and alignment padding instead of a stream of tagged fields.
**Usage:** "These are offsets into a table, not protobuf tags, so it's probably FlatBuffers."
**Related:** protobuf, serialization format, MessagePack, alignment
**Plain:** Data formats that can be read in place, without unpacking them first.
**Simple:** A bento box: open the lid and take what you want, no unpacking needed.

### CAN bus reversing (DBC file, SavvyCAN)
**Meaning:** Finding out which messages on a vehicle's CAN bus carry which signals, by recording traffic, operating one function and looking for changed bits. Results are stored in a DBC file, which maps IDs and bits to names and units.
**Usage:** "Press the brake ten times and see which ID toggles, then add it to the DBC."
**Related:** CAN bus, differential analysis, packet capture
**Plain:** Working out what the messages between a car's parts mean by using a feature and watching what changes.
**Simple:** Finding the right fuse by turning on the lamp and flipping one at a time.

### Lua dissector (Wireshark Lua plugin)
**Meaning:** A Wireshark protocol decoder written in Lua instead of C. It needs no compiling, so it suits documenting an unknown protocol while you work it out. It runs slower than a built-in dissector.
**Usage:** "Put what we know so far into a Lua dissector so the whole team can read the captures."
**Related:** dissector, Wireshark, message format, dissector development
**Plain:** A short script that teaches a network analysis tool to understand a new language.
**Simple:** Subtitles you add line by line as you learn the foreign film's language.

### network protocol (communication protocol)
**Meaning:** The agreed rules for messages between programs or devices: framing, field meanings, order and error handling. In reversing, these rules are often undocumented and have to be recovered from captures and from the code that builds and parses messages.
**Usage:** "Before writing a client, we need the protocol: how a message starts and how long it is."
**Related:** packet, field (protocol field), protocol specification writing
**Plain:** The rules two programs follow so that they understand each other over a connection.
**Simple:** Listening to a foreign phone call until you work out how they greet, take turns and say goodbye.

### packet
**Meaning:** A unit of data sent over a network, with headers added by the network layers and a payload from the application. When analyzing a capture, remember that one application message may span several packets, or several may share one.
**Usage:** "Don't parse packet by packet, reassemble the stream and then split on the length field."
**Related:** tcpdump, field (protocol field), network protocol (communication protocol)
**Plain:** A small parcel of data traveling across a network.
**Simple:** A long letter cut across several envelopes: put the pieces in order before you try to read the sentences.

### tcpdump
**Meaning:** A command-line tool that captures network packets, filtered by host, port or protocol, and can save them to a pcap file. Reversers use it on servers, test machines and devices to record traffic for later study in a graphical analyzer. Capturing needs permission.
**Usage:** "Run tcpdump on the gateway, save a pcap of the device booting and send it over."
**Related:** packet, request and response matching, TLS interception
**Plain:** A text-based program that records the data going in and out of a computer's network connection.
**Simple:** A tape recorder on the line: it captures everything said, and you replay it later to make sense of it.

### TLS interception
**Meaning:** Decrypting your own test traffic by routing it through a proxy whose certificate the test device trusts. It shows the requests an app really sends. Certificate pinning blocks it, and doing this to other people's traffic without permission is illegal.
**Usage:** "Install the proxy certificate on the test phone, then we can read the HTTPS calls."
**Related:** API endpoint discovery, REST and JSON traffic, session key
**Plain:** Putting a trusted helper in the middle of your own encrypted connection so you can read what your device sends. TLS is the encryption used by secure websites.
**Simple:** You ask an app to hand its sealed letters to your own assistant, who opens, copies and reseals them.

### client and server roles
**Meaning:** Which side of a connection starts the talking and which side answers. Working this out is an early step in protocol analysis: it decides which binary to read, what a compatible replacement must do and who sends first.
**Usage:** "The device connects out to the server, so we have to emulate the listening side."
**Related:** request and response matching, server emulation, open client implementation (compatible client)
**Plain:** One side asks and the other serves. Knowing which is which tells you what you need to imitate.
**Simple:** At a ticket window, the customer walks up and asks while the clerk waits and answers.

### request and response matching
**Meaning:** Pairing each request in a capture with its reply, using order, timing or identifiers such as sequence numbers. Once paired, changing one action and comparing the messages shows which fields carry it.
**Usage:** "Replies come out of order, so match them on the ID in the third field."
**Related:** field (protocol field), packet, client and server roles
**Plain:** Working out which answer belongs to which question in recorded traffic.
**Simple:** Sorting a pile of order slips and receipts by their ticket numbers to see which belong together.

### field (protocol field)
**Meaning:** One meaningful part of a message, such as a type, length, ID or payload, with a position, size and byte order. Reversers find fields by comparing many messages: what stays constant, what counts up and what changes with user input.
**Usage:** "Those two bytes match the remaining size, so that's the length field."
**Related:** timestamp field, network protocol (communication protocol), XOR checksum
**Plain:** One labeled slot inside a message.
**Simple:** On many filled-in forms, the box that always shows a date and the box that holds a name soon become obvious.

### timestamp field
**Meaning:** A value in a message or file recording a time, such as seconds or milliseconds since a fixed start. It is recognizable because it grows steadily between captures and decodes to a plausible date, which makes it an easy anchor when mapping unknown formats.
**Usage:** "These four bytes decode to today's date in Unix time, mark them as the timestamp."
**Related:** field (protocol field), session key, constant lookup (magic constants)
**Plain:** A number that says when something happened, often as a count of seconds from a starting date.
**Simple:** A value that ticks up like a clock between two recordings is probably a clock.

### session key
**Meaning:** A temporary encryption key used for one connection or session, typically derived during a handshake. To decrypt captured traffic in your own analysis, you find where the program creates or uses it and log it, for instance by hooking the crypto function.
**Usage:** "Hook the key derivation and write the session key out, then decrypt the capture."
**Related:** hard-coded key (embedded key), TLS interception, AES
**Plain:** A one-time secret that scrambles a single conversation between two programs.
**Simple:** A new padlock combination agreed for each meeting, so knowing yesterday's doesn't open today's box.

### hard-coded key (embedded key)
**Meaning:** A secret key stored inside the program or firmware. Static analysis can find it near crypto calls, sometimes after undoing simple obfuscation. Anyone with the binary can extract it, so designs should use per-user or per-device secrets kept in protected storage.
**Usage:** "The AES key sits right in the data section, every installation shares it."
**Related:** AES, constant lookup (magic constants), session key
**Plain:** A password built into a program, which anyone determined enough can dig out.
**Simple:** A spare key glued under every doormat of the same model: find one and you can open them all.

### encryption versus encoding
**Meaning:** Encoding, such as Base64 or hex, only rewrites data in another form and needs no secret to undo. Encryption needs a key. Reversers check for encoding and compression first, since data that looks scrambled is often not encrypted at all.
**Usage:** "That isn't encrypted, it's just Base64 of a JSON object."
**Related:** Base64 identification, compression identification, custom encryption
**Plain:** Encoding is a different way of writing the same thing. Encryption locks it so only a key holder can read it.
**Simple:** Morse code can be read by anyone with the chart. A locked diary needs its key.

### AES
**Meaning:** The Advanced Encryption Standard, a widely used block cipher with 16-byte blocks. In binaries it is recognized by its substitution tables and round constants, or by dedicated processor instructions. Finding the mode, key and initialization vector is what actually unlocks the data.
**Usage:** "There's the S-box, so it's AES, now find where the key comes from."
**Related:** constant lookup (magic constants), hard-coded key (embedded key), ChaCha20 (Salsa20)
**Plain:** A very common, strong method for scrambling data with a secret key.
**Simple:** A well-known safe model: experts recognize it at a glance, but still need the combination to open it.

### ChaCha20 (Salsa20)
**Meaning:** A stream cipher, closely related to Salsa20, built from additions, rotations and XOR. In analysis it is often spotted by the text constant "expand 32-byte k" in its setup. With the key and nonce recovered, captured data can be decrypted.
**Usage:** "Found the expand 32-byte k string, this is ChaCha or Salsa."
**Related:** AES, constant lookup (magic constants), session key
**Plain:** A fast method for scrambling data, which leaves a recognizable phrase inside programs that use it.
**Simple:** A lock maker who stamps the same motto on every lock: you know the type before you know the key.

### XOR checksum
**Meaning:** A one-byte or short check value made by XORing all bytes of a message together. It is common in serial and device protocols. To test the guess, XOR a captured message and see whether the result matches the last byte, possibly after skipping a header.
**Usage:** "Last byte equals the XOR of everything after the start marker."
**Related:** CRC parameters (reveng), field (protocol field), serial protocol sniffing
**Plain:** A tiny extra number used to notice if a message got garbled. XOR is a simple way of combining bits.
**Simple:** Flip a switch for every 1 you read. The final switch positions are the check, and one changed bit shows up.

### CRC parameters (reveng)
**Meaning:** A CRC is defined by its width, polynomial, initial value, bit reflection and final XOR. When a protocol's check value is unknown, tools such as CRC RevEng search for parameters that fit several captured message and checksum pairs. Differing message lengths help.
**Usage:** "Give reveng four captured frames of different lengths and it should find the polynomial."
**Related:** XOR checksum, field (protocol field), hash algorithm identification
**Plain:** The settings of a particular error check. CRC stands for cyclic redundancy check, and all settings must be right to reproduce it.
**Simple:** Guessing the exact recipe of a dish from several servings: ingredients, amounts and order must all match.

### API endpoint discovery
**Meaning:** Finding the web addresses and methods an application calls, from captured traffic, strings in the binary or decompiled request code. Code can reveal endpoints that normal use never triggers. Probing them on someone else's servers needs authorization.
**Usage:** "Grep the decompiled app for the base URL and list every path built on it."
**Related:** REST and JSON traffic, TLS interception, attack surface mapping
**Plain:** Listing the internet addresses an app contacts to get its work done.
**Simple:** Reading the speed-dial list in a phone shows who it can call, including numbers you never saw it ring.

### REST and JSON traffic
**Meaning:** Web messages using ordinary HTTP methods and readable JSON bodies. Once decrypted, it is the easiest kind of protocol to recover: paths name resources and fields name themselves. The work is mostly in authentication, tokens and request signatures.
**Usage:** "The JSON is self-explanatory, the only puzzle is the signature header."
**Related:** API endpoint discovery, TLS interception, GraphQL traffic analysis
**Plain:** App messages sent over the web as readable text with labeled values. JSON is a common way to write such data.
**Simple:** Postcards with clearly labeled lines: easy to read, though some carry a special stamp you must work out.

### GraphQL traffic analysis
**Meaning:** Studying apps that send named queries and mutations to a single web address. The operation names, variables and field selections in the traffic or binary reveal the data model. Some apps send only a query hash, so the full text must come from the app.
**Usage:** "Everything goes to one URL, so group the capture by operation name."
**Related:** REST and JSON traffic, API endpoint discovery, TLS interception
**Plain:** Reading app messages that all go to one address, where each message spells out which data it wants.
**Simple:** One counter for every request: you learn what's on offer by reading the order forms, not by counting doors.

### gRPC reversing
**Meaning:** Recovering the services and messages of a program using gRPC, which runs over HTTP/2, usually with Protocol Buffers. The binary often embeds descriptors with names and field types, which can be extracted into .proto files and used to decode captures.
**Usage:** "Dump the embedded descriptors and you get the .proto definitions almost for free."
**Related:** TLS interception, field (protocol field), protocol specification writing
**Plain:** Working out the message formats of a common system programs use to call each other over a network.
**Simple:** The messages are forms with numbered boxes, and the program often carries the blank form with box names inside it.

### WebSocket traffic
**Meaning:** A long-lived, two-way connection that starts as an HTTP request and then carries many small messages. Analysts capture it through a proxy that shows individual messages, then match them to user actions, since there are no separate URLs to guide the way.
**Usage:** "Do one thing in the app at a time and watch which WebSocket frame goes out."
**Related:** request and response matching, REST and JSON traffic, TLS interception
**Plain:** A connection that stays open so a website or app and its server can keep chatting.
**Simple:** An open phone line: you learn what words mean by pressing one button and hearing what gets said.

### MQTT traffic
**Meaning:** A lightweight publish and subscribe protocol common in smart devices, where messages go to named topics through a broker. Analyzing it shows topic structure and command payloads, which can be enough to control your own device locally.
**Usage:** "The plug listens on a topic with its serial number, publish there and it switches."
**Related:** network protocol (communication protocol), tcpdump, server emulation
**Plain:** A simple messaging style where devices post to named channels and others listen in.
**Simple:** A notice board with labeled columns: the lamp reads only its own column and obeys what's pinned there.

### custom TCP protocol
**Meaning:** A self-made message format over TCP. TCP delivers a byte stream without message boundaries, so the analyst must find the framing, such as a length prefix or delimiter, then the message types and fields, and any compression or encryption.
**Usage:** "Find the framing first, until then every packet boundary will mislead you."
**Related:** field (protocol field), packet, UDP game protocol
**Plain:** A private language a program invented for its network messages. TCP keeps the data in order but does not mark where messages end.
**Simple:** A tape of speech with no pauses: first you find where each sentence starts, then what it means.

### UDP game protocol
**Meaning:** The custom format many games send over UDP, which gives no delivery or ordering guarantees. Games add their own sequence numbers, acknowledgments, reliable channels and often compact bit-packed fields. Analysts identify these layers before the game data makes sense.
**Usage:** "The first field is a sequence number, then an ack bitfield, then the payload."
**Related:** custom TCP protocol, field (protocol field), packet
**Plain:** The quick messaging games use, where some messages may get lost and the game handles that itself. UDP is the basic fast way of sending data.
**Simple:** Numbered postcards: some arrive late or never, so each carries a number and a note of which ones got through.

### Scapy
**Meaning:** A Python library and interactive tool for reading, building and sending packets layer by layer. Reversers describe an unknown protocol as a custom layer, check it against captures and then craft test messages to confirm what each field does.
**Usage:** "Define the header as a Scapy layer and run it over the whole pcap."
**Related:** boofuzz, packet, Python
**Plain:** A programming tool for taking network messages apart and making your own.
**Simple:** A construction set for messages: snap pieces together, send the result and see how the other side reacts.

### boofuzz
**Meaning:** A Python framework for fuzzing network protocols. You describe message structure and sequence, and it sends many mutated variants while monitoring for crashes. It turns a reverse-engineered specification into a stress test of how well software handles bad input, to be run only against systems you may test.
**Usage:** "Model the login message in boofuzz and let it hammer the test device overnight."
**Related:** Scapy, vulnerability research, protocol specification writing
**Plain:** A tool that sends a program lots of slightly broken messages to see whether any of them crashes it.
**Simple:** Testing a vending machine with bent coins and odd sizes to find which one jams it.

### protocol specification writing
**Meaning:** Documenting a recovered protocol so others can implement it without seeing your notes or the original code: message layout, byte order, sequences, errors and open questions. Each statement should be backed by captures or tests, and guesses marked as such.
**Usage:** "Write the spec with example bytes for every message, not just field names."
**Related:** open client implementation (compatible client), interoperability, writeup
**Plain:** Writing down the rules of a program-to-program conversation clearly enough for someone else to follow them.
**Simple:** Turning your notes on an unwritten card game into a rule sheet that strangers can play from.

### open client implementation (compatible client)
**Meaning:** Independent software that speaks a recovered protocol so users aren't tied to the original program. Projects often separate the people who analyze from those who write code, and must respect terms of service, trademarks and law.
**Usage:** "Build the client from our spec only, nobody who read the disassembly writes that code."
**Related:** protocol specification writing, interoperability, server emulation
**Plain:** A home-grown program that can talk to a service just like the official one.
**Simple:** A universal remote made by someone else that works your TV because they learned its signals.

### server emulation
**Meaning:** Rebuilding a server that is closed or unavailable by observing what the client sends and expects, then answering accordingly. Captures made while the real server still ran are very valuable. It is used for preservation and testing, within legal limits.
**Usage:** "Capture everything before the shutdown, we'll need it for the server emulator."
**Related:** client and server roles, request and response matching, protocol specification writing
**Plain:** Writing a stand-in for a company's computer so that a program which depended on it can work again.
**Simple:** An actor learns all the replies a missing shopkeeper gave, so regular customers can carry on as before.

### serial protocol sniffing
**Meaning:** Recording data sent over wires between chips or devices, such as UART, I2C or SPI, with a logic analyzer or adapter tapped onto the lines. It reveals boot messages, sensor commands and memory contents. Voltage levels and speed settings must match.
**Usage:** "Clip onto the TX pin and find the baud rate, there's probably a boot log."
**Related:** XOR checksum, HID report descriptor, logic analyzer
**Plain:** Listening in on the wires inside a gadget to see what its parts say to each other.
**Simple:** Holding a glass to the wall between two rooms, once you know how fast they talk.

### infrared remote decoding
**Meaning:** Capturing the light pulses of a remote control with a receiver and translating their timing into bits, addresses and commands. Many remotes follow known schemes such as NEC or RC5. Decoded signals can then be replayed by your own hardware.
**Usage:** "The pulse lengths look like NEC, so the command byte should be easy to pick out."
**Related:** serial protocol sniffing, GNU Radio, field (protocol field)
**Plain:** Working out what each button on a remote sends as flashes of invisible light.
**Simple:** Noting the long and short flashes of a flashlight signal until you know which pattern means "louder".

### NFC and RFID analysis (Proxmark)
**Meaning:** Studying contactless cards and tags with readers such as the Proxmark: identifying the chip type, reading memory, logging exchanges with a reader and checking how data is protected. Do this only on cards and systems you own or may test.
**Usage:** "Identify the tag type with the Proxmark first, that decides what can be read."
**Related:** serial protocol sniffing, encryption versus encoding, AES
**Plain:** Examining tap-to-use cards and tags to see what they store. NFC and RFID are the radio technologies behind tapping a card.
**Simple:** A special magnifying glass for tap cards: it shows what your gym card actually says when held near the door.

### Zigbee and Thread sniffing
**Meaning:** Recording the radio traffic of smart home devices that use Zigbee or Thread, both based on IEEE 802.15.4, with a suitable USB radio and a packet analyzer. Traffic is encrypted, so decoding contents requires the keys of your own network.
**Usage:** "Put the sniffer on the right channel and capture while the bulb joins."
**Related:** packet, MQTT traffic, session key
**Plain:** Listening to the radio messages between smart lamps, switches and sensors at home.
**Simple:** A scanner tuned to the right channel hears the devices chatter, but needs your network key to understand the words.

### OBD-II and UDS (car diagnostics)
**Meaning:** OBD-II is the standard diagnostic port and set of basic requests in cars, and UDS is a richer service protocol used by control units. Reversers log tool traffic to map request codes to functions. Writing to vehicle systems can be dangerous.
**Usage:** "Log what the dealer tool sends, then match the identifiers to the values on screen."
**Related:** request and response matching, serial protocol sniffing, field (protocol field)
**Plain:** The standard ways a testing device asks a car's computers what is going on.
**Simple:** A doctor's questions for a car: "what's your temperature?", "any complaints stored?", each with a numbered code.

### HID report descriptor
**Meaning:** A compact table a USB or Bluetooth input device supplies to describe its data: which bits are buttons, axes or vendor-specific values. Reversers decode it, then capture reports to learn undocumented features such as lighting or macro commands.
**Usage:** "The descriptor lists a vendor-defined report, that's probably how the lights are set."
**Related:** serial protocol sniffing, field (protocol field), kernel driver
**Plain:** A self-description that a keyboard, mouse or gamepad gives the computer so it can understand its signals. HID means human interface device.
**Simple:** A legend on a map: it tells you that the first mark means a button and the next two mean stick position.

### GNU Radio
**Meaning:** An open source toolkit for building radio receivers and transmitters in software from processing blocks, used with software-defined radio hardware. Reversers use it to find a signal, demodulate it and recover the bits of unknown wireless devices. Transmitting is legally regulated.
**Usage:** "Record the key fob signal, then build a demodulation chain in GNU Radio offline."
**Related:** infrared remote decoding, Zigbee and Thread sniffing, field (protocol field)
**Plain:** A free program that turns a computer and a small receiver into a flexible radio for studying signals.
**Simple:** A radio built from software blocks: swap one block and it understands a different kind of transmission.
