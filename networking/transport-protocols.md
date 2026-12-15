### TCP (Transmission Control Protocol)
**Meaning:** Connection-oriented transport protocol providing reliable, in-order delivery of byte streams with flow control, sequencing, and congestion control.
**Usage:** "Let's use TCP for the session state sync: we can't afford packet loss."
**Related:** UDP, QUIC, SCTP, ports/sockets, MTU, MSS, window scaling

### TCP Handshake
**Meaning:** Three-way handshake (SYN, SYN-ACK, ACK) that establishes a reliable connection before data transfer.
**Usage:** "The firewall logs show the TCP handshake completed in 24ms."
**Related:** SYN flood, SYN-ACK, ACK, connection state, three-way handshake

### SYN Flag
**Meaning:** Synchronize flag sent at the start of a TCP connection to initiate communication and negotiate parameters.
**Usage:** "Watch for half-open connections when SYN packets flood the interface."
**Related:** ACK flag, SYN-ACK, flags, handshake, sequence numbers

### SYN-ACK Flag
**Meaning:** Synchronize-Acknowledge flag sent from server to client in response to a SYN, confirming receipt and completing the second handshake step.
**Usage:** "The SYN-ACK round-trip time measures server responsiveness."
**Related:** SYN flag, ACK flag, handshake, server response

### ACK Flag
**Meaning:** Acknowledge flag confirming receipt of data or a connection establishment step, advancing the sequence number.
**Usage:** "The client didn't send an ACK, so the server will retransmit."
**Related:** SYN flag, SYN-ACK, sequence numbers, reliability

### FIN Flag
**Meaning:** Finish flag signaling that a sender has finished transmitting data and requests orderly connection termination.
**Usage:** "The FIN-WAIT-2 state persisted because the client never sent FIN."
**Related:** ACK, connection termination, states, half-close

### TCP Window
**Meaning:** Flow control field in the TCP header indicating the number of bytes the receiver is willing to accept.
**Usage:** "The window size shrank to zero, triggering a pause in transmission."
**Related:** Window scaling, flow control, receiver advertised window, MSS

### Retransmission
**Meaning:** Re-sending of data segments not acknowledged within the timeout, governed by exponential backoff.
**Usage:** "Three retransmissions later, the connection still failed."
**Related:** RTO, exponential backoff, timeout, fast retransmit

### UDP (User Datagram Protocol)
**Meaning:** Connectionless transport protocol offering minimal overhead with no reliability, ordering, or flow control guarantees.
**Usage:** "Stream video over UDP: loss is acceptable but latency matters."
**Related:** TCP, QUIC, ports/sockets, checksum, loss

### QUIC
**Meaning:** UDP-based transport protocol providing reliable, ordered delivery with TLS built-in and multiplexed streams.
**Usage:** "QUIC reduces connection establishment latency compared to TCP+TLS."
**Related:** UDP, TLS, multiplexing, 0-RTT, loss recovery

### SCTP (Stream Control Transmission Protocol)
**Meaning:** Transport protocol combining features of TCP and UDP with message orientation, multi-homing, and multi-streaming.
**Usage:** "Use SCTP for signaling: multi-homing prevents single points of failure."
**Related:** TCP, UDP, multi-homing, streams, checksum

### Port/Socket
**Meaning:** 16-bit port number combined with IP address uniquely identifies a transport endpoint for network communication.
**Usage:** "The app listens on port 8080: that's our HTTP socket."
**Related:** IP address, well-known ports, ephemeral ports, bind()

### MTU (Maximum Transmission Unit)
**Meaning:** Largest packet size that can be transmitted over a link without fragmentation.
**Usage:** "The PPPoE MTU of 1492 means larger frames need fragmentation."
**Related:** MSS, fragmentation, path MTU discovery

### MSS (Maximum Segment Size)
**Meaning:** largest amount of data that a computer or communications device can receive in a single TCP segment.
**Usage:** "MSS of 1460 bytes fits within a 1500-byte Ethernet frame with headers."
**Related:** MTU, headers, fragmentation, window scaling

### Latency
**Meaning:** Round-trip time or one-way delay experienced by a packet traveling from source to destination.
**Usage:** "The cross-continent link has 120ms latency: expect sluggish UI."
**Related:** Jitter, loss, RTT, ping, round-trip time

### Jitter
**Meaning:** Variation in packet arrival timing, caused by queuing, routing changes, or load fluctuations.
**Usage:** "Audio over IP sounds garbled: the jitter exceeds 30ms."
**Related:** Latency, loss, playout buffer, smoothing

### Packet Loss
**Meaning:** Percentage of transmitted packets that fail to reach their destination, degrading quality or performance.
**Usage:** "Even 2% packet loss VoIP becomes unintelligible."
**Related:** Retransmission, jitter, latency, goodput

### Nagle's Algorithm
**Meaning:** TCP algorithm that buffers small sends to reduce the number of packets on the network, potentially increasing latency for interactive traffic.
**Usage:** "Disable Nagle's for real-time SSH: the latency suffers otherwise."
**Related:** TCP_NODELAY, small packets, latency, ACK delay

### Silly Window Syndrome
**Meaning:** Performance pitfall where TCP sends tiny segments because the receiver's advertised window grows slowly.
**Usage:** "The TCP stack avoids silly window syndrome with a minimum segment threshold."
**Related:** Window, MSS, throughput, receiver behavior

### Path MTU Discovery
**Meaning:** Mechanism that discovers the maximum transmission unit size along the path to avoid fragmentation.
**Usage:** "PMTUD blackhole occurs when the DF bit is set but intermediate routers fragment."
**Related:** MTU, DF bit, fragmentation, blackhole, ICMP

### Silly Window
**Meaning:** Receiver-side condition where the application reads small amounts of data, causing the TCP window to shrink rapidly.
**Usage:** "Make sure the application reads data in larger chunks: avoid silly window."
**Related:** Window, throughput, application buffering, Nagle

### TCP Fast Open
**Meaning:** Extension that allows data in SYN, reducing the round-trips needed for the initial data transfer.
**Usage:** "TFO sends data in the SYN: the server caches the cookie and echoes data."
**Related:** Cookie, data-in-SYN, round-trip reduction, security

### Exponential Backoff
**Meaning:** Retransmission timeout doubling after each loss, preventing repeated congestion collision.
**Usage:** "The client waits 100ms, then 200ms, then 400ms: exponential backoff."
**Related:** RTO, timeout, congestion, loss, randomized

### Congestion Window (cwnd)
**Meaning:** Sender-side state variable limiting the amount of unacknowledged data in flight to avoid network congestion.
**Usage:** "When loss is detected, cwnd is halved: congestion avoidance."
**Related:** Slow start, congestion avoidance, ssthresh, throughput

### Slow Start
**Meaning:** Congestion control phase that rapidly increases the congestion window from a small initial value.
**Usage:** "Slow start doubles cwnd each RTT until the first loss event."
**Related:** cwnd, threshold, congestion, start-up

### Tail Drop
**Meaning:** Drop policy that discards packets when the output queue exceeds a configured depth, avoiding memory exhaustion.
**Usage:** "The router's output queue fills: tail drop begins deleting packets."
**Related:** Queue, drop, RED, WRED, buffer

### RED (Random Early Detection)
**Meaning:** Drop policy that randomly discards packets before the queue fills, signaling congestion early.
**Usage:** "RED marks packets in proportion to the average queue length: proactive."
**Related:** Queue, drop probability, WRED, congestion signal

### Weighted RED
**Meaning:** RED variant that uses per-class drop probabilities, favoring traffic with lower drop probabilities.
**Usage:** "WRED gives interactive traffic a lower drop probability than bulk transfers."
**Related:** RED, classification, Drop Precedence, QoS

### ECN (Explicit Congestion Notification)
**Meaning:** TCP mechanism allowing routers to mark packets instead of dropping them, signaling congestion to the sender.
**Usage:** "ECN enables marking: the router sets the CE codepoint instead of dropping."
**Related:** Congestion, marking, dropping, CE codepoint

### CE (Congestion Experienced)
**Meaning:** ECN codepoint value indicating the packet has experienced congestion, used by ECN-enabled flows.
**Usage:** "The CE codepoint is set: the packet has traversed a congested link."
**Related:** Codepoint, congested, link, packet marking

### Priority Flow Control (PFC)
**Meaning:** Data Center Bridging extension that provides per-class flow control, pausing traffic for a specific class without affecting other classes.
**Usage:** "PFC pauses lossless storage traffic: the CEE standard for data center bridging."
**Related:** Data Center Bridging, priority, flow control, lossless

### Enhanced Transmission Selection (ETS)
**Meaning:** Data Center Bridging allocation of bandwidth to different traffic classes, providing guaranteed minimum rates.
**Usage:** "ETS allocates 50% of bandwidth to storage traffic: the remaining is shared by other classes."
**Related:** Data Center Bridging, bandwidth allocation, minimum rates, QoS

### Packet Grooming
**Meaning:** Selectively removing unnecessary packets from a stream to reduce overhead, often used in wireless backhaul optimization.
**Usage:** "Packet grooming removes retransmissions before forwarding over the satellite link."
**Related:** Wireless, backhaul, optimization, retransmission

### Selective Retransmission
**Meaning:** TCP mechanism that retransmits only missing segments rather than the entire window, improving efficiency.
**Usage:** "Selective retransmission (SACK) improves throughput: the receiver acknowledges non-contiguous blocks."
**Related:** TCP, SACK, efficiency, recovery

### Priority Flow Control (PFC)
**Meaning:** Data Center Bridging extension that provides per-class flow control, pausing traffic for a specific class without affecting other classes.
**Usage:** "PFC pauses lossless storage traffic: the CEE standard for data center bridging."
**Related:** Data Center Bridging, priority, flow control, lossless

### Enhanced Transmission Selection (ETS)
**Meaning:** Data Center Bridging allocation of bandwidth to different traffic classes, providing guaranteed minimum rates.
**Usage:** "ETS allocates 50% of bandwidth to storage traffic: the remaining is shared by other classes."
**Related:** Data Center Bridging, bandwidth allocation, minimum rates, QoS
(continues on next page)