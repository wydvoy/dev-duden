### TCP (Transmission Control Protocol)
**Meaning:** Connection-oriented transport protocol providing reliable, in-order delivery of byte streams with flow control, sequencing, and congestion control.
**Usage:** "Let's use TCP for the session state sync: we can't afford packet loss."
**Related:** UDP, QUIC, SCTP, MTU
**Plain:** TCP sets up a connection, then delivers data reliably and in order. It numbers each piece, resends lost ones, and slows down when the receiver or network is overwhelmed.
**Simple:** You mail a book one numbered page at a time; your friend says which pages arrived, and you resend any missing ones.

### TCP Handshake
**Meaning:** Three-way handshake (SYN, SYN-ACK, ACK) that establishes a reliable connection before data transfer.
**Usage:** "The firewall logs show the TCP handshake completed in 24ms."
**Related:** SYN flood, SYN-ACK, ACK, three-way handshake
**Plain:** Before sending data, two computers exchange three messages: "Can we talk?", "Yes, can we talk?", and "Yes." Only then is the connection ready.
**Simple:** On a walkie-talkie: "Hey, you there?" "Yes, I'm here, you there?" "Yes." Now the conversation starts.

### SYN Flag
**Meaning:** Synchronize flag sent at the start of a TCP connection to initiate communication and negotiate parameters.
**Usage:** "Watch for half-open connections when SYN packets flood the interface."
**Related:** ACK flag, SYN-ACK, flags, handshake
**Plain:** The SYN flag marks the first message a computer sends to start a TCP connection. It asks to begin and shares the starting number for counting the data.
**Simple:** Knocking on a friend's door and saying "Can we talk? I'll start counting my questions from 1."

### SYN-ACK Flag
**Meaning:** Synchronize-Acknowledge flag sent from server to client in response to a SYN, confirming receipt and completing the second handshake step.
**Usage:** "The SYN-ACK round-trip time measures server responsiveness."
**Related:** SYN flag, ACK flag, handshake, server response
**Plain:** The server answers a connection request with a SYN-ACK: it confirms it received the request and asks to set up its own side. This is the second of three setup steps.
**Simple:** Your friend opens the door: "I heard you knock, and yes, let's talk."

### ACK Flag
**Meaning:** Acknowledge flag confirming receipt of data or a connection establishment step, advancing the sequence number.
**Usage:** "The client didn't send an ACK, so the server will retransmit."
**Related:** SYN flag, SYN-ACK, sequence numbers, reliability
**Plain:** The ACK flag confirms that data or a setup step arrived. It tells the sender which number to expect next, so the sender knows what got through.
**Simple:** Your friend texts back "got messages 1 to 5, send 6 next."

### FIN Flag
**Meaning:** Finish flag signaling that a sender has finished transmitting data and requests orderly connection termination.
**Usage:** "The FIN-WAIT-2 state persisted because the client never sent FIN."
**Related:** ACK, connection termination, states, half-close
**Plain:** The FIN flag says "I've finished sending." It starts a polite, step-by-step closing of the connection, rather than just cutting it off.
**Simple:** At the end of a phone call you say "That's all from me," and wait for the other person to say goodbye too.

### TCP Window
**Meaning:** Flow control field in the TCP header indicating the number of bytes the receiver is willing to accept.
**Usage:** "The window size shrank to zero, triggering a pause in transmission."
**Related:** Window scaling, flow control, receiver advertised window, MSS
**Plain:** The window is a number in each TCP message telling the sender how many more bytes the receiver can accept right now. If it drops to zero, the sender pauses.
**Simple:** A friend helping you unpack says "my hands can hold three more boxes," then "stop, I'm full," until they set some down.

### Retransmission
**Meaning:** Re-sending of data segments not acknowledged within the timeout, governed by exponential backoff.
**Usage:** "Three retransmissions later, the connection still failed."
**Related:** RTO, exponential backoff, timeout, fast retransmit
**Plain:** If a piece of data isn't confirmed as received in time, the sender sends it again. Each time it fails, the sender waits longer before the next try.
**Simple:** You text a friend and hear nothing, so you text again, waiting a little longer each time before resending.

### UDP (User Datagram Protocol)
**Meaning:** Connectionless transport protocol offering minimal overhead with no reliability, ordering, or flow control guarantees.
**Usage:** "Stream video over UDP: loss is acceptable but latency matters."
**Related:** TCP, QUIC, checksum, loss
**Plain:** UDP sends data without setting up a connection first. It is fast and light, but doesn't promise delivery, order, or pacing, so pieces can be lost or arrive jumbled.
**Simple:** Shouting updates across a noisy playground: quick, but some words get lost and nobody asks you to repeat them.

### QUIC
**Meaning:** UDP-based transport protocol providing reliable, ordered delivery with TLS built-in and multiplexed streams.
**Usage:** "QUIC reduces connection establishment latency compared to TCP+TLS."
**Related:** UDP, TLS, multiplexing, 0-RTT
**Plain:** QUIC is a newer way to send data that builds encryption in from the start. It delivers reliably and in order, and runs several independent streams in one connection.
**Simple:** One delivery van with separate locked boxes: a late parcel in one box doesn't hold up the others.

### SCTP (Stream Control Transmission Protocol)
**Meaning:** Transport protocol combining features of TCP and UDP with message orientation, multi-homing, and multi-streaming.
**Usage:** "Use SCTP for signaling: multi-homing prevents single points of failure."
**Related:** TCP, UDP, multi-homing, checksum
**Plain:** SCTP sends data as separate messages, can use several network paths at once, and carries several streams in one connection, mixing ideas from TCP and UDP.
**Simple:** A courier with two routes to your house; if one road closes, parcels still arrive by the other.

### Port/Socket
**Meaning:** 16-bit port number combined with IP address uniquely identifies a transport endpoint for network communication.
**Usage:** "The app listens on port 8080: that's our HTTP socket."
**Related:** IP address, well-known ports, ephemeral ports, bind()
**Plain:** A port is a number from 0 to 65535 that, together with a computer's address, points to one specific program on it. That pair is the endpoint data is sent to.
**Simple:** An apartment building's street address plus a flat number gets your letter to the right door, not just the right building.

### MTU (Maximum Transmission Unit)
**Meaning:** Largest packet size that can be transmitted over a link without fragmentation.
**Usage:** "The PPPoE MTU of 1492 means larger frames need fragmentation."
**Related:** MSS, fragmentation, path MTU discovery
**Plain:** The MTU is the largest packet a network link can carry in one piece. Anything bigger must be split up or rejected.
**Simple:** A mail slot only fits envelopes up to a certain size; a bigger parcel must be split or won't go through.

### MSS (Maximum Segment Size)
**Meaning:** largest amount of data that a computer or communications device can receive in a single TCP segment.
**Usage:** "MSS of 1460 bytes fits within a 1500-byte Ethernet frame with headers."
**Related:** MTU, headers, fragmentation, window scaling
**Plain:** The maximum segment size is the largest amount of data, not counting headers, that a computer will accept in a single TCP piece.
**Simple:** A friend says "I can only carry five books per trip," so you pack each bag with at most five.

### Latency
**Meaning:** Round-trip time or one-way delay experienced by a packet traveling from source to destination.
**Usage:** "The cross-continent link has 120ms latency: expect sluggish UI."
**Related:** Jitter, loss, RTT, round-trip time
**Plain:** Latency is the delay for data to travel from one computer to another, either one way or there and back.
**Simple:** In an online game you press jump, and your character leaps a moment later because the message had to travel to the server and back.

### Jitter
**Meaning:** Variation in packet arrival timing, caused by queuing, routing changes, or load fluctuations.
**Usage:** "Audio over IP sounds garbled: the jitter exceeds 30ms."
**Related:** Latency, loss, playout buffer, smoothing
**Plain:** Jitter is the uneven timing of data arriving: some pieces come fast, others late. Busy routes, route changes, or traffic spikes cause it.
**Simple:** A video call voice that speeds up and stutters because words arrive in bursts instead of a steady flow.

### Packet Loss
**Meaning:** Percentage of transmitted packets that fail to reach their destination, degrading quality or performance.
**Usage:** "Even 2% packet loss VoIP becomes unintelligible."
**Related:** Retransmission, jitter, latency, goodput
**Plain:** Packet loss is the share of sent data pieces that never reach the destination. The more that go missing, the worse calls, games, or downloads get.
**Simple:** On a video call some words simply vanish, so the other person's sentence comes out choppy.

### Nagle's Algorithm
**Meaning:** TCP algorithm that buffers small sends to reduce the number of packets on the network, potentially increasing latency for interactive traffic.
**Usage:** "Disable Nagle's for real-time SSH: the latency suffers otherwise."
**Related:** TCP_NODELAY, small packets, latency, ACK delay
**Plain:** Nagle's algorithm makes a sender hold back tiny pieces of data and combine them into fewer, bigger packets. This reduces traffic but can add delays for things like typing over a remote connection.
**Simple:** A mail clerk waits to fill a bag before sending, so your single postcard sits a bit longer before leaving.

### Silly Window Syndrome
**Meaning:** Performance pitfall where TCP sends tiny segments because the receiver's advertised window grows slowly.
**Usage:** "The TCP stack avoids silly window syndrome with a minimum segment threshold."
**Related:** Window, MSS, throughput, receiver behavior
**Plain:** Silly window syndrome happens when the receiver keeps announcing tiny bits of free space, so the sender keeps sending tiny packets. Most of each packet becomes overhead and performance drops.
**Simple:** A delivery truck drives across town carrying one envelope at a time because the warehouse only ever frees one shelf slot.

### Path MTU Discovery
**Meaning:** Mechanism that discovers the maximum transmission unit size along the path to avoid fragmentation.
**Usage:** "PMTUD blackhole occurs when the DF bit is set but intermediate routers fragment."
**Related:** MTU, DF bit, fragmentation, blackhole
**Plain:** Path MTU discovery finds the largest packet size that can travel the whole route without being split, so the sender can size its packets to fit every link.
**Simple:** Before moving furniture, you measure every doorway on the way and pick a sofa that fits through the narrowest one.

### Silly Window
**Meaning:** Receiver-side condition where the application reads small amounts of data, causing the TCP window to shrink rapidly.
**Usage:** "Make sure the application reads data in larger chunks: avoid silly window."
**Related:** Window, throughput, application buffering, Nagle
**Plain:** When the receiving app reads only small bits of data at a time, the space it reports as free stays tiny, so the sender is told to send only small amounts.
**Simple:** You eat popcorn one kernel at a time, so a friend refilling your bowl can only ever add one kernel.

### TCP Fast Open
**Meaning:** Extension that allows data in SYN, reducing the round-trips needed for the initial data transfer.
**Usage:** "TFO sends data in the SYN: the server caches the cookie and echoes data."
**Related:** Cookie, data-in-SYN, round-trip reduction, security
**Plain:** TCP Fast Open lets a client that has connected before include data with its very first connection request, saving a round trip before data starts flowing.
**Simple:** A regular customer shouts their order while walking in, instead of waiting to be greeted first.

### Exponential Backoff
**Meaning:** Retransmission timeout doubling after each loss, preventing repeated congestion collision.
**Usage:** "The client waits 100ms, then 200ms, then 400ms: exponential backoff."
**Related:** RTO, timeout, congestion, loss
**Plain:** After each failed attempt, the sender doubles how long it waits before trying again. This stops many senders from crashing into each other over and over.
**Simple:** Your call doesn't go through, so you wait one minute, then two, then four before calling again.

### Congestion Window (cwnd)
**Meaning:** Sender-side state variable limiting the amount of unacknowledged data in flight to avoid network congestion.
**Usage:** "When loss is detected, cwnd is halved: congestion avoidance."
**Related:** Slow start, congestion avoidance, ssthresh, throughput
**Plain:** The congestion window is the sender's own limit on how much data it can have sent but not yet confirmed. It shrinks when the network seems busy and grows when things flow.
**Simple:** A waiter carries only as many plates as the crowded room allows, taking fewer when it's packed and more when it clears.

### Slow Start
**Meaning:** Congestion control phase that rapidly increases the congestion window from a small initial value.
**Usage:** "Slow start doubles cwnd each RTT until the first loss event."
**Related:** cwnd, threshold, congestion, start-up
**Plain:** Slow start begins a connection by sending only a little data, then quickly raises the amount as confirmations come back, until signs of trouble appear.
**Simple:** A new runner starts with a short jog, then doubles the distance each day until their legs start to hurt.

### Tail Drop
**Meaning:** Drop policy that discards packets when the output queue exceeds a configured depth, avoiding memory exhaustion.
**Usage:** "The router's output queue fills: tail drop begins deleting packets."
**Related:** Queue, drop, RED, WRED
**Plain:** When a router's waiting line for outgoing packets is full, it simply throws away any new packets that arrive, so it doesn't run out of memory.
**Simple:** A full bus at the stop: anyone arriving after the last seat is taken is left behind.

### RED (Random Early Detection)
**Meaning:** Drop policy that randomly discards packets before the queue fills, signaling congestion early.
**Usage:** "RED marks packets in proportion to the average queue length: proactive."
**Related:** Queue, drop probability, WRED, congestion signal
**Plain:** Random early detection throws away a few packets at random before the router's waiting line is full. Senders notice and slow down early, before the line overflows.
**Simple:** As a ride's queue grows, staff send a few random people away, so the crowd slows down before the line spills into the street.

### Weighted RED
**Meaning:** RED variant that uses per-class drop probabilities, favoring traffic with lower drop probabilities.
**Usage:** "WRED gives interactive traffic a lower drop probability than bulk transfers."
**Related:** RED, classification, Drop Precedence, QoS
**Plain:** Weighted RED works like random early detection but gives each kind of traffic its own chance of being dropped, so important traffic is less likely to be thrown away.
**Simple:** As the queue grows, staff send away more people without fast passes and fewer with them.

### ECN (Explicit Congestion Notification)
**Meaning:** TCP mechanism allowing routers to mark packets instead of dropping them, signaling congestion to the sender.
**Usage:** "ECN enables marking: the router sets the CE codepoint instead of dropping."
**Related:** Congestion, marking, dropping, CE codepoint
**Plain:** With ECN, a busy router marks packets as "congested" instead of throwing them away. The receiver passes this on, and the sender slows down without losing data.
**Simple:** A busy restaurant hands you a note saying "we're swamped, please order slower" instead of refusing your order.

### CE (Congestion Experienced)
**Meaning:** ECN codepoint value indicating the packet has experienced congestion, used by ECN-enabled flows.
**Usage:** "The CE codepoint is set: the packet has traversed a congested link."
**Related:** Codepoint, congested, link, packet marking
**Plain:** CE is the mark a router sets on a packet to say it passed through a congested spot. Senders that understand the mark slow down in response.
**Simple:** A parcel arrives with a sticker saying "delayed by traffic," so the sender ships the next ones more slowly.

### Priority Flow Control (PFC)
**Meaning:** Data Center Bridging extension that provides per-class flow control, pausing traffic for a specific class without affecting other classes.
**Usage:** "PFC pauses lossless storage traffic: the CEE standard for data center bridging."
**Related:** Data Center Bridging, priority, flow control, lossless
**Plain:** Priority flow control lets one link pause one kind of traffic when the receiver is full, while other kinds keep flowing. It is used in data centers to avoid losing important data.
**Simple:** A traffic light stops only the truck lane while the car and bike lanes keep moving.

### Enhanced Transmission Selection (ETS)
**Meaning:** Data Center Bridging allocation of bandwidth to different traffic classes, providing guaranteed minimum rates.
**Usage:** "ETS allocates 50% of bandwidth to storage traffic: the remaining is shared by other classes."
**Related:** Data Center Bridging, bandwidth allocation, minimum rates, QoS
**Plain:** Enhanced transmission selection splits a link's capacity between kinds of traffic, giving each kind a guaranteed minimum share. Unused share can be borrowed by the others.
**Simple:** A road with a reserved bus lane: buses always get through, but cars may use it when no bus is coming.

### Packet Grooming
**Meaning:** Selectively removing unnecessary packets from a stream to reduce overhead, often used in wireless backhaul optimization.
**Usage:** "Packet grooming removes retransmissions before forwarding over the satellite link."
**Related:** Wireless, backhaul, optimization, retransmission
**Plain:** Packet grooming removes packets that aren't needed from a stream before sending it on, cutting waste. It is often used on costly wireless or satellite links.
**Simple:** Before posting a stack of letters, you pull out the duplicates so you pay for fewer stamps.

### Selective Retransmission
**Meaning:** TCP mechanism that retransmits only missing segments rather than the entire window, improving efficiency.
**Usage:** "Selective retransmission (SACK) improves throughput: the receiver acknowledges non-contiguous blocks."
**Related:** TCP, SACK, efficiency, recovery
**Plain:** With selective retransmission, the receiver says exactly which pieces it got, so the sender resends only the missing ones instead of everything after the gap.
**Simple:** Your friend says "I got pages 1 to 4 and 6," so you resend only page 5.

### connection-oriented vs connectionless
**Meaning:** A connection-oriented protocol such as TCP sets up a session first and then provides ordered, reliable delivery. A connectionless protocol such as UDP sends independent datagrams with no setup and no delivery guarantee.
**Usage:** "Metrics go over UDP because connectionless sends are cheap and losing a few is fine."
**Related:** TCP, UDP, handshake, datagram
**Plain:** Some network methods set up a conversation first and make sure everything arrives in order. Others just send messages and hope they arrive.
**Simple:** A phone call where you both confirm you can hear each other, versus mailing postcards.

### ephemeral port
**Meaning:** A temporary source port the operating system assigns to the client side of an outgoing connection, from a configured range (49152 to 65535 by default per IANA; Linux commonly uses 32768 to 60999). Busy proxies can exhaust them.
**Usage:** "The NAT gateway ran out of ephemeral ports under the load test."
**Related:** port, well-known ports, TIME_WAIT, NAT
**Plain:** A short-term port number a computer picks for its own end of an outgoing connection, then frees when done.
**Simple:** A ticket number at the deli counter, given to you for this visit and reused later.

### TCP connection teardown (four-way close, FIN/ACK)
**Meaning:** The normal way a TCP connection ends: each side sends a FIN when it has finished sending and the other side acknowledges it, giving four steps in total. The side closing first then waits in TIME_WAIT.
**Usage:** "The server never sends its FIN, so the socket hangs in CLOSE_WAIT."
**Related:** TCP Handshake, TCP connection states, TCP RST, TIME_WAIT
**Plain:** The polite way two computers end a network connection: each side says it is done and the other confirms.
**Simple:** Ending a phone call: "I'm done, bye." "OK, bye from me too." "Bye." Then both hang up.

### head-of-line blocking (HOL blocking)
**Meaning:** A situation where the first item in a queue is stuck and everything behind it must wait, even if it could proceed. In TCP one lost packet stalls all streams sharing the connection, which HTTP/3 avoids by using QUIC.
**Usage:** "HTTP/2 helped, but over lossy mobile links TCP head-of-line blocking still stalls every stream."
**Related:** HTTP/2, QUIC, multiplexing, TCP
**Plain:** When one slow or lost item at the front of a line holds up everything behind it.
**Simple:** At the supermarket, one customer's price check stops the whole queue, even people with a single item.

### sliding window (TCP flow control)
**Meaning:** TCP's mechanism letting a sender have several unacknowledged bytes in flight, up to the receiver's advertised window. As acknowledgements arrive the window slides forward, keeping the link busy without overrunning the receiver.
**Usage:** "Throughput was capped because the receive window was too small for the long round trip."
**Related:** TCP congestion control, congestion window, ACK, round-trip time
**Plain:** A rule that lets a sender transmit several pieces of data before waiting for replies, while never sending more than the receiver can hold.
**Simple:** Dealing cards to a friend: you can hand over five before they say "got them", never more than their hand holds.

### TCP congestion control (CUBIC, BBR)
**Meaning:** Sender-side algorithms that limit how much unacknowledged data TCP puts on the network, growing the congestion window when things go well and backing off on loss or rising delay. CUBIC is the common default; BBR models bandwidth and round-trip time.
**Usage:** "Switching the CDN edges to BBR improved throughput on lossy long-haul links."
**Related:** Congestion Window (cwnd), sliding window, congestion collapse, ECN
**Plain:** Rules that make a computer slow down its sending when the network gets crowded and speed up when it clears, so the internet doesn't jam.
**Simple:** Drivers easing off the accelerator when traffic thickens and speeding up when the road clears.

### TCP connection states (TIME_WAIT, CLOSE_WAIT)
**Meaning:** The states a TCP socket passes through, such as LISTEN, ESTABLISHED, FIN_WAIT, CLOSE_WAIT and TIME_WAIT. Many CLOSE_WAIT sockets usually mean an app isn't closing connections; many TIME_WAIT sockets come from short-lived connections.
**Usage:** "Thousands of sockets stuck in CLOSE_WAIT means our code never closes the HTTP client."
**Related:** four-way close, ephemeral port, TCP RST, connection pool
**Plain:** The stages a network connection goes through, from waiting to connected to closing. Connections stuck in one stage often point to a bug.
**Simple:** An order tracker showing "placed, packed, shipped, delivered"; hundreds stuck on "packed" means something's wrong in the warehouse.

### TCP RST (connection reset)
**Meaning:** A TCP segment with the reset flag that aborts a connection immediately, without the normal close. It is sent when a port is closed, a process crashes, or a firewall or load balancer kills an idle connection, and apps see "connection reset by peer".
**Usage:** "The 'connection reset by peer' errors line up with the load balancer's idle timeout."
**Related:** four-way close, TCP connection states, idle timeout, firewall
**Plain:** A signal that abruptly cuts off a network connection instead of closing it politely. Apps report it as "connection reset".
**Simple:** Hanging up mid-sentence instead of saying goodbye.

### well-known ports (system ports, 0 to 1023)
**Meaning:** Port numbers 0 to 1023 assigned by IANA to standard services, such as 22 for SSH, 53 for DNS, 80 for HTTP and 443 for HTTPS. On Unix-like systems binding to them traditionally requires elevated privileges.
**Usage:** "Run the app on 8080 and let the proxy listen on 443, so it doesn't need root."
**Related:** ephemeral port, port, HTTPS, firewall
**Plain:** Standard numbered doors that common services always use, like 443 for secure websites, so clients know where to knock.
**Simple:** Like emergency numbers: everyone knows which number reaches the fire service without looking it up.

### AQM (active queue management: CoDel, fq_codel)
**Meaning:** Router and host queueing disciplines that drop or mark packets early, based on queueing delay, to keep buffers short and latency low under load. CoDel targets sojourn time; fq_codel adds per-flow fair queueing and is the Linux default on many systems.
**Usage:** "Turning on fq_codel at the home router fixed video calls during big uploads."
**Related:** bufferbloat, ECN (Explicit Congestion Notification), traffic shaping vs policing, TCP congestion control (CUBIC, BBR)
**Plain:** Smart traffic handling in routers that throws away or flags a little data early when a queue builds up, so waiting times stay short for everyone.
**Simple:** A café that stops taking orders briefly when the line gets too long, so drinks still come quickly.

### bufferbloat
**Meaning:** High and variable latency caused by oversized buffers in routers and modems that fill up under load, because loss-based congestion control keeps them full. Symptoms: calls and games lag whenever someone uploads or downloads.
**Usage:** "Ping jumps from 15 to 600 ms during the upload, classic bufferbloat."
**Related:** AQM (active queue management: CoDel, fq_codel), latency, TCP congestion control (CUBIC, BBR), jitter
**Plain:** When network equipment holds too much waiting data in its queues, so everything gets delayed while the connection is busy, making calls and games lag.
**Simple:** A shop with an endless queue: nobody is turned away, but everyone waits ages.

### delayed ACK
**Meaning:** A TCP receiver optimisation that waits briefly, up to around 40 to 200 ms, before acknowledging data, hoping to combine the ACK with a reply or acknowledge two segments at once. Combined with Nagle's algorithm it can cause notable latency stalls.
**Usage:** "The 40 ms stalls are Nagle fighting delayed ACK; set TCP_NODELAY on the client."
**Related:** Nagle's algorithm, TCP_NODELAY, duplicate ACK, TCP header fields (flags, window, options)
**Plain:** The receiving computer waits a moment before confirming it got data, hoping to bundle the confirmation with something else and save effort.
**Simple:** Waiting to reply "got it" until you have a second message to answer in the same text.

### duplicate ACK
**Meaning:** A TCP acknowledgement repeating the same sequence number because the receiver got a segment out of order, signalling a gap. Three duplicate ACKs trigger fast retransmit of the missing segment.
**Usage:** "Wireshark shows a burst of duplicate ACKs, then a fast retransmission; a packet was lost at the edge."
**Related:** fast retransmit / fast recovery, SACK, packet loss, TCP header fields (flags, window, options)
**Plain:** When the receiver keeps repeating "I still only have up to part 10", telling the sender part 11 went missing.
**Simple:** Your friend keeps texting "got page 4" while new pages arrive, so you resend page 5.

### fast retransmit / fast recovery
**Meaning:** TCP loss recovery where a sender resends a segment after three duplicate ACKs instead of waiting for the retransmission timeout, then cuts its congestion window (halving it in classic Reno) and keeps sending rather than restarting from slow start.
**Usage:** "The losses are recovered by fast retransmit, so they cost a round trip, not a one-second timeout."
**Related:** duplicate ACK, retransmission timeout (RTO), TCP congestion control (CUBIC, BBR), SACK
**Plain:** A quick fix in internet data transfer: when the receiver signals a missing piece, the sender resends it right away and only slows down a little.
**Simple:** When a page is clearly missing from a fax, you resend just that page now rather than waiting an hour.

### half-open connection
**Meaning:** A TCP connection one side still believes is open after the other side crashed, rebooted or lost its state, often behind a NAT or firewall that timed out the flow. Writes eventually fail with a reset; idle connections need keepalives to notice.
**Usage:** "The pool held half-open connections after the firewall failover, so the first query on each one hung."
**Related:** TCP keepalive, connection pool, NAT (Network Address Translation), RST (TCP reset)
**Plain:** A network connection that one side thinks is still alive, while the other side has already forgotten it, so messages silently go nowhere.
**Simple:** Talking on the phone without realising the other person hung up minutes ago.

### listen backlog (accept queue)
**Meaning:** The kernel queue of fully established TCP connections waiting for the application to call accept(), sized by the listen backlog argument and capped by somaxconn on Linux. When full, new connections are dropped or reset.
**Usage:** "The SYNs are fine, but the accept queue overflows because the app accepts too slowly; raise somaxconn and add workers."
**Related:** ss / netstat, SYN flood, three-way handshake, socket
**Plain:** The waiting line of new connections a server has accepted at the network level but its program hasn't picked up yet. If the line fills, new visitors get turned away.
**Simple:** Callers on hold waiting for a free agent; when the hold queue is full, new callers get a busy tone.

### Multipath TCP (MPTCP)
**Meaning:** A TCP extension that lets one connection use several network paths at once, such as Wi-Fi and cellular, through subflows, for higher throughput or seamless failover. Supported in the Linux kernel and used by some mobile operating systems.
**Usage:** "With MPTCP the session survives leaving Wi-Fi because the cellular subflow takes over."
**Related:** QUIC connection migration, TCP, link aggregation (LACP, port channel, bonding), ECMP (equal-cost multi-path)
**Plain:** A way for one internet connection to use several networks at once, like Wi-Fi and mobile data, so it's faster and doesn't drop when one fails.
**Simple:** Reading a book by passing pages through two windows; if one shuts, pages keep coming through the other.

### port exhaustion (ephemeral port exhaustion)
**Meaning:** Running out of local ephemeral ports for outbound connections to one destination, often because many short-lived connections sit in TIME_WAIT or a NAT gateway shares too few ports. New connections then fail.
**Usage:** "The NAT gateway hit port exhaustion to the payments API; reuse connections with keep-alive."
**Related:** ephemeral port, TIME_WAIT, connection pool, CGNAT (carrier-grade NAT)
**Plain:** A computer runs out of free connection slots for talking to another server, usually from opening too many short connections, so new ones fail.
**Simple:** A car park with plenty of visitors but every space taken by cars waiting to leave.

### QUIC connection migration
**Meaning:** QUIC's ability to keep a connection alive when the client's IP address or port changes, such as moving from Wi-Fi to mobile data, because connections are identified by connection IDs rather than the address and port tuple.
**Usage:** "Connection migration means the download keeps going when the phone leaves the office Wi-Fi."
**Related:** QUIC, Multipath TCP (MPTCP), NAT rebinding, HTTP/3
**Plain:** A feature of a modern web protocol that keeps your connection going even when your phone switches networks, instead of starting over.
**Simple:** A phone call that carries on as you walk from home Wi-Fi onto mobile data.

### raw socket
**Meaning:** A socket type that sends and receives packets with headers the program builds or reads itself, bypassing normal TCP or UDP processing. Used by ping, traceroute, packet crafting and scanners; it usually requires root or CAP_NET_RAW.
**Usage:** "The scanner needs CAP_NET_RAW because it crafts SYN packets on a raw socket."
**Related:** socket, packet capture, TCP header fields (flags, window, options), IP header fields
**Plain:** A low-level way for a program to build and send network messages entirely by hand, including the address labels normally filled in automatically.
**Simple:** Writing an envelope's every stamp and postmark yourself instead of handing a letter to the post office.

### SACK (selective acknowledgment)
**Meaning:** A TCP option that lets the receiver report non-contiguous blocks of data it already holds, so the sender retransmits only the missing segments instead of everything after the first gap.
**Usage:** "With SACK enabled, one lost packet on the long-haul link no longer triggers a whole window of retransmits."
**Related:** TCP (Transmission Control Protocol), TCP congestion control (CUBIC, BBR), packet loss
**Plain:** When some pieces of data arrive and others are lost, the receiver tells the sender exactly which pieces it has. The sender then resends only the missing ones.
**Simple:** A teacher collecting homework says "I have pages 1 to 3 and 5 to 9," so you only reprint page 4.

### SO_REUSEADDR / SO_REUSEPORT
**Meaning:** Socket options that relax port binding rules. SO_REUSEADDR lets a server rebind a port still in TIME_WAIT after a restart; SO_REUSEPORT lets several sockets or processes bind the same port, with the kernel spreading incoming connections between them.
**Usage:** "Set SO_REUSEADDR so the service can restart immediately instead of failing with 'address already in use'."
**Related:** socket API (Berkeley sockets, bind, listen, accept, connect), TCP connection states (TIME_WAIT, CLOSE_WAIT), load balancing
**Plain:** Settings on a network connection point that let a program reuse a port right after restarting, or let several copies of a program share one port.
**Simple:** Being allowed to park in your usual spot straight away, or letting several cashiers take customers from one shared queue.

### socket API (Berkeley sockets, bind, listen, accept, connect)
**Meaning:** The standard programming interface for network communication: create a socket, bind it to an address, listen and accept connections on a server, or connect from a client, then send and receive data. Nearly every networking library sits on top of it.
**Usage:** "The hang is in accept(), so no client is actually reaching the listening socket."
**Related:** Port/Socket, TCP (Transmission Control Protocol), Unix domain socket (UDS, local socket)
**Plain:** The basic set of commands programs use to talk over a network: one side waits for callers, the other side calls, and then both send and receive data.
**Simple:** A phone line: you get a number, wait for calls and pick up, or dial someone else, then talk.

### TCP keepalive (SO_KEEPALIVE)
**Meaning:** An optional TCP mechanism that sends small probe packets on an idle connection and closes it if the peer stops answering. Default timers are often hours, so services usually tune them to detect dead peers or keep NAT entries alive.
**Usage:** "Idle database connections were silently dropped by the NAT, so we lowered the TCP keepalive interval to 60 seconds."
**Related:** TCP (Transmission Control Protocol), keepalive / heartbeat, NAT (Network Address Translation)
**Plain:** When a network connection has been quiet for a while, the computer sends a tiny check message. If nothing answers, it assumes the other side is gone and closes the connection.
**Simple:** During a long silence on a phone call, you ask "Are you still there?" and hang up if nobody answers.

### TCP_NODELAY
**Meaning:** A socket option that disables Nagle's algorithm, so small writes are sent immediately instead of being held back to combine with later data. It reduces latency for interactive or request-response traffic at the cost of more small packets.
**Usage:** "Each RPC had a 40 ms stall until we set TCP_NODELAY on the client socket."
**Related:** Nagle's Algorithm, latency, TCP (Transmission Control Protocol)
**Plain:** A setting that tells the computer to send small pieces of network data right away instead of waiting to bundle them together. Things feel faster, but more tiny messages are sent.
**Simple:** Sending each text message as you type it instead of waiting to put several thoughts into one longer message.

### goodput (throughput vs goodput)
**Meaning:** Goodput is the rate of useful application data delivered, excluding protocol headers, retransmissions and other overhead. Throughput counts all bits on the wire, so goodput is always lower and is the number users actually experience.
**Usage:** "The link shows 900 Mbit/s throughput, but with all the retransmits our goodput is closer to 600."
**Related:** throughput, bandwidth, packet loss
**Plain:** Throughput is everything sent over a connection. Goodput is only the part that is real, useful content, not the extra labels and resent copies.
**Simple:** A delivery truck's full load versus only the goods you ordered, without the boxes, padding and replacement items.

### Unix domain socket (UDS, local socket)
**Meaning:** A socket for communication between processes on the same machine, addressed by a filesystem path instead of an IP and port. It skips the network stack, so it is faster than loopback TCP and can use file permissions for access control.
**Usage:** "Point the app at the database's Unix domain socket instead of localhost TCP and the connection overhead drops."
**Related:** IPC (inter-process communication), socket API (Berkeley sockets, bind, listen, accept, connect)
**Plain:** A way for two programs on the same computer to talk to each other through a special file, without going through the network.
**Simple:** Passing a note to a coworker through an internal mail slot instead of sending it by the postal service.

### 0-RTT (early data, zero round-trip resumption)
**Meaning:** A TLS 1.3 and QUIC feature that lets a returning client send application data in its first flight, saving a round trip. Early data can be replayed by an attacker, so servers should accept it only for requests that are safe to repeat.
**Usage:** "Allow 0-RTT for GET requests only, a replayed payment POST would be a disaster."
**Related:** TLS 1.3, QUIC, Session Resumption, replay attack
**Plain:** A returning visitor can send the request right away without greeting first. Someone could copy that request and send it again.
**Simple:** A regular ordering "the usual" from the doorway instead of waiting to be seated.

### retransmission timeout (RTO)
**Meaning:** The time a TCP sender waits for an acknowledgement before resending data, calculated from measured round-trip times and doubled after each failure. Hitting it is far more expensive than fast retransmit, because the sender falls back to a tiny window.
**Usage:** "The slow requests all cluster just above 200 milliseconds, which smells like a retransmission timeout."
**Related:** Retransmission, fast retransmit / fast recovery, Exponential Backoff, Congestion Window
**Plain:** How long the sender waits for a confirmation before sending again. Each failed attempt makes it wait longer.
**Simple:** Texting "did you get this?" after a minute, then two, then four.

### segmentation offload (TSO, GSO, GRO)
**Meaning:** Letting the network card or a late stage of the kernel split large buffers into packets, and merge received ones, so the stack handles fewer units. Captures on the host may therefore show packets far larger than the MTU.
**Usage:** "Those 60 KB packets in tcpdump are just segmentation offload, on the wire they are normal size."
**Related:** MTU, Checksum Offload, network interface card, tcpdump
**Plain:** The network hardware cuts big chunks of data into small packages, so the processor has less to do.
**Simple:** Handing the baker a whole loaf to slice by machine instead of cutting each slice yourself.

### elephant flow (mice flows)
**Meaning:** A long-lived connection carrying a very large share of the traffic, as opposed to the many short mice flows. Because load balancing usually hashes per connection, two elephant flows on one link can congest it while others sit idle.
**Usage:** "Two backup jobs hashed onto the same uplink, a textbook elephant flow problem."
**Related:** ECMP, link aggregation, receive side scaling, Congestion Window
**Plain:** One huge transfer that uses most of a line while many small ones compete for the rest.
**Simple:** A wide-load transporter on one motorway lane, with all the small cars stuck behind it.

### microburst
**Meaning:** A traffic spike lasting microseconds to milliseconds that fills switch buffers and drops packets, although the average utilisation looks low. Ordinary per-minute graphs do not show it.
**Usage:** "The link averages 20 percent, but a microburst overflows the buffer every time the job fans out."
**Related:** incast, Tail Drop, Packet Loss, gNMI
**Plain:** A very short flood of data that overwhelms a device even though it looks almost idle on average.
**Simple:** A quiet cafe where a whole coach party orders in the same ten seconds.

### incast (TCP incast)
**Meaning:** Congestion that occurs when many servers answer one requester at the same moment and overflow the buffer of its switch port. It is typical of storage clusters and of queries that fan out to many shards.
**Usage:** "Adding shards made it slower: all replies arrive together and we hit incast on the aggregator."
**Related:** microburst, Tail Drop, ECN, fan-out
**Plain:** Many machines reply to one at the same time and its connection cannot take it.
**Simple:** A teacher asks a question and the whole class shouts the answer at once.

### L4S (Low Latency, Low Loss, Scalable throughput)
**Meaning:** An internet architecture, described in RFC 9330, that keeps queues very short by marking packets early with ECN and having senders react in small steps. It targets cloud gaming, calls and other interactive traffic and needs support in sender and bottleneck.
**Usage:** "Enable L4S on the access gateway and the game stream stops spiking when someone uploads."
**Related:** ECN, bufferbloat, AQM, TCP congestion control
**Plain:** A method that keeps waiting lines in the network very short, so calls and games stay responsive during downloads.
**Simple:** Traffic lights that slow cars early and gently, so a jam never forms at the junction.

### SO_LINGER (linger option)
**Meaning:** A socket option controlling what close does with unsent data. With a timeout of zero, closing drops the data and sends a reset instead of the normal shutdown, which avoids TIME_WAIT but can lose the end of a response.
**Usage:** "Clients see connection reset on large replies because someone set SO_LINGER to zero."
**Related:** TCP RST, TCP connection states, socket API, SO_REUSEADDR / SO_REUSEPORT
**Plain:** A setting that decides whether a program waits for its last data to be delivered before hanging up.
**Simple:** Slamming down the phone mid-sentence instead of finishing with goodbye.

### kTLS (kernel TLS)
**Meaning:** An operating system feature that performs TLS encryption of established connections inside the kernel, while the handshake stays in user space. Servers can then send files without copying them through the application, and some network cards take over the encryption.
**Usage:** "With kTLS the file server can use sendfile again, even though everything is encrypted."
**Related:** TLS record layer, segmentation offload, zero-copy, TLS termination
**Plain:** The operating system itself encrypts the data on its way out, which saves needless copying.
**Simple:** The post room seals the envelopes itself instead of sending each one back upstairs first.

### Happy Eyeballs
**Meaning:** An algorithm in which a client tries IPv6 and IPv4 connections nearly in parallel, giving IPv6 a small head start, and uses whichever connects first. It hides broken IPv6 from users, and often from operators too.
**Usage:** "IPv6 has been dead for a week, but Happy Eyeballs quietly fell back so nobody complained."
**Related:** dual stack, IPv6, AAAA Record, TCP Handshake
**Plain:** Your device tries the new and the old kind of address almost together and takes the faster one.
**Simple:** Calling two taxi firms seconds apart and getting into whichever car arrives first.
