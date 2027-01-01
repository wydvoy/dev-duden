# Network programming

Sockets and the code that talks over a network.

### bind() (bind a port)
**Meaning:** The socket call that attaches a local address and port to a socket. Binding to 127.0.0.1 accepts only local connections, 0.0.0.0 all IPv4 interfaces, and an occupied port fails with an address-in-use error.
**Usage:** "bind fails with address already in use, the old process is still running."
**Related:** listen() and accept(), opening a port, socket timeout, too many open files (EMFILE)
**Plain:** A program claims a numbered door on the computer so incoming traffic for that number reaches it.
**Simple:** Putting your name on mailbox 8080. A second tenant can't claim the same box.

### listen() and accept()
**Meaning:** listen() marks a bound TCP socket as ready for incoming connections, with a backlog queue. accept() takes the next connection from it and returns a new socket for that client, leaving the original listening.
**Usage:** "The loop only calls accept once, so the second client just sits in the backlog."
**Related:** bind() (bind a port), thread-per-connection, select, poll and epoll, blocking vs non-blocking socket
**Plain:** A server first announces it is open, then takes callers one by one, giving each their own line.
**Simple:** A host opens the door, then leads each arriving guest to their own table and returns to the door.

### send() and recv() (partial reads)
**Meaning:** Socket calls that write and read bytes. Either may transfer fewer than requested, so code must loop until done and handle zero from recv() on TCP as the peer closing.
**Usage:** "It works on localhost but truncates in production, you're assuming recv returns the whole message."
**Related:** TCP is a byte stream (message boundaries), message framing (length prefix), socket buffer (SO_SNDBUF, SO_RCVBUF), half-close (shutdown)
**Plain:** The commands for sending and receiving may handle only part of the data at a time, so programs must keep going until finished.
**Simple:** Filling a jug from a sputtering tap: one turn may not fill it, so you check and keep filling.

### TCP is a byte stream (message boundaries)
**Meaning:** TCP delivers bytes reliably and in order but keeps no record of how they were grouped when sent. One send may arrive as several reads, and several sends as one.
**Usage:** "Two JSON objects arrived glued together, TCP doesn't preserve message boundaries."
**Related:** message framing (length prefix), send() and recv() (partial reads), binary protocol vs text protocol
**Plain:** The connection delivers all the data in order, but not in the same chunks you sent it. The program must find where each message ends.
**Simple:** Water poured in cup by cup flows out of the hose as one stream, with no sign of the cups.

### message framing (length prefix)
**Meaning:** A protocol's way of marking where each message ends on a stream, such as a fixed-size length field before the body or a delimiter. Receivers should limit the accepted length.
**Usage:** "Send a four byte length first, then read exactly that many bytes."
**Related:** TCP is a byte stream (message boundaries), send() and recv() (partial reads), binary protocol vs text protocol, network byte order (big-endian, htons)
**Plain:** Each message says how long it is or ends with a marker, so the receiver can separate them.
**Simple:** "The next 12 letters are one message", said before dictating, so the listener knows when to stop.

### blocking vs non-blocking socket
**Meaning:** A blocking socket call pauses the thread until it can proceed. A non-blocking one returns at once, reporting that it would block, so the program must wait for readiness and retry.
**Usage:** "The whole server stalls because one recv is still blocking."
**Related:** select, poll and epoll, asynchronous networking (async I/O), thread-per-connection, socket timeout
**Plain:** One kind of call waits until data arrives. The other answers "nothing yet" right away so the program can do something else.
**Simple:** Standing at the mailbox until the letter comes, versus peeking in and going back to your chores.

### select, poll and epoll
**Meaning:** System calls that wait on many sockets at once and report which are ready. select has a fixed descriptor limit, poll removes it but still scans everything, and Linux epoll scales well by returning only ready ones.
**Usage:** "With thousands of idle clients, switch from select to epoll."
**Related:** kqueue and IOCP, reactor pattern, blocking vs non-blocking socket, C10K problem
**Plain:** These let one program watch many connections and be told which need attention.
**Simple:** Instead of asking every table in turn, a waiter watches the call lights and goes where one is lit.

### io_uring (network I/O)
**Meaning:** A Linux interface where a program puts I/O requests into a shared submission queue and reads results from a completion queue. For networking it reduces system calls and supports multishot accept and receive.
**Usage:** "Moving the proxy to io_uring cut syscall overhead noticeably."
**Related:** select, poll and epoll, kqueue and IOCP, asynchronous networking (async I/O), reactor pattern
**Plain:** A newer Linux way to hand the system a batch of network jobs and collect the results later.
**Simple:** Drop a stack of order slips in a tray and pick up finished orders from another, without calling the clerk each time.

### kqueue and IOCP
**Meaning:** The scalable event mechanisms on other systems. kqueue, on BSD and macOS, mainly reports readiness and other events, while Windows I/O completion ports report operations that have already finished.
**Usage:** "The library hides it, but underneath it's kqueue on the Mac and IOCP on Windows."
**Related:** select, poll and epoll, io_uring (network I/O), Winsock, reactor pattern
**Plain:** The Mac, BSD and Windows versions of "tell me which of my many connections needs me".
**Simple:** One buzzer says "your food can be collected", another says "your food is already on your table".

### C10K problem
**Meaning:** The classic challenge of handling ten thousand concurrent connections on one server. It pushed designs away from one process or thread per client toward event-driven I/O, and today's targets are far higher.
**Usage:** "Thread per client was fine at a hundred users, now we're meeting the C10K problem."
**Related:** select, poll and epoll, thread-per-connection, reactor pattern, asynchronous networking (async I/O)
**Plain:** C10K means ten thousand connections. It asks how one machine can serve that many at the same time.
**Simple:** One waiter per table works in a small café, but not in a hall with ten thousand tables.

### connection pool
**Meaning:** A set of already open connections that code borrows and returns instead of opening new ones, saving TCP and TLS handshakes. Size limits and idle timeouts must fit what the server and network allow.
**Usage:** "The client creates a new connection per request, turn on pooling."
**Related:** connection leak, socket timeout, latency budget (network calls), heartbeat (keepalive message)
**Plain:** Programs keep a few connections open and share them, which is faster than reconnecting each time.
**Simple:** A stand of shared shopping carts: take one, use it, return it for the next person.

### connection leak
**Meaning:** Code opening or borrowing connections and not closing or returning them, often on error paths. The pool or system limit fills up and new requests wait or fail.
**Usage:** "CLOSE_WAIT keeps climbing, we have a connection leak in the error branch."
**Related:** connection pool, too many open files (EMFILE), socket timeout, half-close (shutdown)
**Plain:** A program keeps opening lines and forgets to hang them up, until none are left.
**Simple:** People keep taking umbrellas from the stand and never bring them back, until the stand is empty.

### too many open files (EMFILE)
**Meaning:** An error when a process hits its limit of open file descriptors, which includes sockets. Raise the limit if the load is legitimate, and check for leaks if the count only ever grows.
**Usage:** "accept is failing with EMFILE, check ulimit and look for unclosed sockets."
**Related:** connection leak, connection pool, listen() and accept(), C10K problem
**Plain:** A program may only hold a certain number of files and connections open at once, and it has run out.
**Simple:** A waiter can only carry so many plates. Until some are put down, no more can be picked up.

### socket buffer (SO_SNDBUF, SO_RCVBUF)
**Meaning:** Kernel memory holding data waiting to be sent or not yet read by the application, adjustable per socket. Full send buffers block or delay writes, and small buffers can limit throughput on long, fast paths.
**Usage:** "Transfers across the ocean are slow, check whether the receive buffer caps the window."
**Related:** flow control, backpressure, send() and recv() (partial reads), blocking vs non-blocking socket
**Plain:** Waiting areas in the operating system for data on its way out or not yet picked up.
**Simple:** An outbox and an inbox tray. A full outbox means you must wait before adding more letters.

### socket timeout
**Meaning:** A limit on how long a connect, read or write may wait before failing. Without one, a call to an unresponsive peer can hang for a very long time or forever and tie up resources.
**Usage:** "Set a connect and a read timeout on that client, one dead host froze the worker."
**Related:** connection pool, heartbeat (keepalive message), NAT timeout, circuit breaker
**Plain:** A maximum waiting time, after which the program gives up on the other side.
**Simple:** You hang up after a minute of ringing instead of holding the phone all day.

### graceful shutdown of connections
**Meaning:** A server stopping by first refusing new connections, then finishing or politely ending active ones within a deadline before exiting. Clients are told to reconnect elsewhere, for example with an HTTP/2 GOAWAY frame.
**Usage:** "Handle SIGTERM and drain requests, or every deploy cuts people off."
**Related:** connection draining, half-close (shutdown), listen() and accept(), health check (load balancer probe)
**Plain:** Before a server stops, it finishes what it is doing instead of cutting everyone off.
**Simple:** A barber stops taking new customers but finishes the haircut in the chair before closing.

### half-close (shutdown)
**Meaning:** Closing only one direction of a TCP connection, typically with shutdown() on the write side. The peer sees end of data but can still send its reply, which you keep reading.
**Usage:** "Call shutdown on the write side so the server knows the upload is complete, then read the response."
**Related:** send() and recv() (partial reads), graceful shutdown of connections, TCP is a byte stream (message boundaries), connection leak
**Plain:** One side says "I'm done talking" but keeps listening.
**Simple:** Saying "over" on a walkie-talkie for the last time, then staying tuned for the answer.

### network byte order (big-endian, htons)
**Meaning:** The agreed order for multi-byte numbers in Internet protocol headers: most significant byte first. Functions such as htons and ntohl convert between it and the machine's own order.
**Usage:** "The port shows up as 36895 because you forgot htons."
**Related:** binary protocol vs text protocol, message framing (length prefix), serialization (wire format), bind() (bind a port)
**Plain:** Computers store numbers in different byte orders, so networks agree on one: the biggest part first.
**Simple:** Agreeing to write dates year first, so nobody mistakes the day for the month.

### binary protocol vs text protocol
**Meaning:** A binary protocol encodes fields as compact bytes that are efficient to parse. A text protocol uses readable lines such as early HTTP, which is easy to inspect by hand but bulkier.
**Usage:** "Keep it text while we're debugging, we can go binary once the format settles."
**Related:** serialization (wire format), message framing (length prefix), Protocol Buffers on the wire, network byte order (big-endian, htons)
**Plain:** Messages between programs can be readable words or tightly packed codes that only software reads comfortably.
**Simple:** A handwritten note anyone can read versus a barcode that is quicker for a scanner.

### serialization (wire format)
**Meaning:** Turning in-memory objects into a defined sequence of bytes for sending, and back again on arrival. The wire format must handle types, byte order and version changes between sender and receiver.
**Usage:** "We added a field and old clients choke, the wire format isn't forward compatible."
**Related:** Protocol Buffers on the wire, binary protocol vs text protocol, network byte order (big-endian, htons), message framing (length prefix)
**Plain:** Data is packed into a standard form for travel and unpacked on the other side.
**Simple:** Taking a shelf apart into a flat box with instructions, so it can be shipped and rebuilt.

### Protocol Buffers on the wire
**Meaning:** Google's binary encoding, where each field is sent as a field number, wire type and value, not a name. Unknown fields can be skipped, so reusing a field number for something else breaks compatibility.
**Usage:** "Reserve the old field number, otherwise old clients will misread the new value."
**Related:** serialization (wire format), binary protocol vs text protocol, RPC (remote procedure call), message framing (length prefix)
**Plain:** A compact way to send structured data, where fields are identified by numbers both sides agree on.
**Simple:** A form filled in as "3: Berlin" because both sides know box 3 means city.

### checksum
**Meaning:** A small value computed from data and sent along so the receiver can detect accidental damage, as in IPv4, TCP and UDP headers. It does not protect against deliberate tampering.
**Usage:** "The capture shows bad checksums only on outgoing packets, that's just NIC offloading."
**Related:** CRC (cyclic redundancy check), TCP is a byte stream (message boundaries), store-and-forward vs cut-through switching
**Plain:** A short number calculated from the data. If it no longer matches on arrival, something got damaged.
**Simple:** Counting the items in a parcel and writing the total on the box, so a missing one is noticed.

### CRC (cyclic redundancy check)
**Meaning:** An error detection code based on polynomial division, stronger than a simple sum against burst errors. Ethernet frames carry a CRC-32, and interfaces drop and count frames where it fails.
**Usage:** "CRC errors are climbing on that port, suspect the cable or transceiver."
**Related:** checksum, store-and-forward vs cut-through switching, cable tester, link speed (negotiated link rate)
**Plain:** A mathematical check added to each network packet to catch damage on the way.
**Simple:** Like the check digit on a bank account number that catches a typo, but much harder to fool by accident.

### heartbeat (keepalive message)
**Meaning:** A small message sent at intervals to show a connection or peer is still alive. Missing several means it is treated as dead, and regular traffic also stops NATs from forgetting idle connections.
**Usage:** "Send a ping every 30 seconds or the proxy closes the WebSocket."
**Related:** NAT timeout, socket timeout, connection pool, health check (load balancer probe)
**Plain:** A regular "I'm still here" signal between two computers.
**Simple:** On a long phone call, an occasional "mm-hm" tells the other person the line hasn't dropped.

### backpressure
**Meaning:** A slow receiver causing the sender to slow down instead of letting data pile up without limit. On a socket it shows up as writes blocking or buffers filling, which the application should respect.
**Usage:** "Memory balloons because we keep writing and ignore backpressure from the slow client."
**Related:** flow control, socket buffer (SO_SNDBUF, SO_RCVBUF), blocking vs non-blocking socket
**Plain:** When the receiving side can't keep up, the sending side has to ease off.
**Simple:** When the sink drains slowly, you turn down the tap before it overflows.

### flow control
**Meaning:** A mechanism by which a receiver limits how much a sender may transmit before waiting. TCP advertises a receive window, HTTP/2 and QUIC add windows per stream, and Ethernet has pause frames.
**Usage:** "The window is zero, the receiving app has stopped reading."
**Related:** backpressure, socket buffer (SO_SNDBUF, SO_RCVBUF), TCP is a byte stream (message boundaries)
**Plain:** The receiver tells the sender how much more it can take right now.
**Simple:** Someone stacking bricks calls out "three more", and the person tossing them waits for the next call.

### retry storm
**Meaning:** Many clients or layers retrying failed requests at once, multiplying load on a service that is already struggling and keeping it down. Limited retries, backoff, jitter and circuit breakers reduce it.
**Usage:** "The database recovered, but the retry storm knocked it over again."
**Related:** jitter in retries (randomized backoff), circuit breaker, idempotent request, latency budget (network calls)
**Plain:** When something fails, everyone tries again at once and the extra rush makes it worse.
**Simple:** A door jams, and the whole crowd keeps pushing harder, so nobody can open it.

### jitter in retries (randomized backoff)
**Meaning:** Adding randomness to the growing delays between retries so clients that failed together do not return in synchronized waves. It is used with a cap on delay and on attempts.
**Usage:** "Backoff alone isn't enough, add jitter so they don't all reconnect on the same second."
**Related:** retry storm, circuit breaker, idempotent request
**Plain:** Each program waits a slightly random time before trying again, so they don't all knock at once.
**Simple:** After a fire drill, people returning at staggered moments don't jam the entrance.

### circuit breaker
**Meaning:** A client-side guard that, after repeated failures, stops calling a service for a while and fails fast. It then lets a few trial requests through and closes again if they succeed.
**Usage:** "The payment service is down, the breaker is open so checkout fails quickly instead of hanging."
**Related:** retry storm, socket timeout, latency budget (network calls), health check (load balancer probe)
**Plain:** After several failed calls, a program stops trying for a while to give the other side a break.
**Simple:** After calling a closed shop three times, you stop redialing and try once more in an hour.

### idempotent request
**Meaning:** A request whose repetition has the same effect as sending it once, such as setting a value or deleting a given item. This makes retries safe when a reply is lost, and unique request keys can provide it for other operations.
**Usage:** "Send an idempotency key with the payment, so a retry can't charge twice."
**Related:** retry storm, jitter in retries (randomized backoff), REST over HTTP, replay attack
**Plain:** Doing the same request twice changes nothing more than doing it once.
**Simple:** Pressing the elevator button again doesn't call a second elevator.

### RPC (remote procedure call)
**Meaning:** Calling a function that runs on another machine through generated or library code that looks like a local call. Unlike one, it can be slow, fail partway or time out without revealing whether it ran.
**Usage:** "Don't call that RPC inside a loop, every iteration is a network round trip."
**Related:** Protocol Buffers on the wire, serialization (wire format), idempotent request, latency budget (network calls)
**Plain:** A program asks another computer to do a task as if it were one of its own steps.
**Simple:** Asking a colleague in another office to look something up: easy to say, but they may be slow or not answer.

### REST over HTTP
**Meaning:** An API style where resources have URLs and clients act on them with HTTP methods such as GET, POST, PUT and DELETE, reading status codes and representations, often JSON. Each request carries what the server needs.
**Usage:** "Expose it as REST over HTTP, every team already has a client for that."
**Related:** idempotent request, RPC (remote procedure call), long polling, SSE (Server-Sent Events)
**Plain:** A common way for programs to talk using ordinary web addresses and web actions such as read, create and delete.
**Simple:** Every item has its own shelf label, and you can look at it, add one, replace it or remove it.

### SSE (Server-Sent Events)
**Meaning:** A standard where the server keeps an HTTP response open and sends text events down it. Browsers read it with EventSource and reconnect automatically. Data flows only from server to client.
**Usage:** "Use SSE for the progress updates, we don't need a WebSocket for one direction."
**Related:** long polling, polling (network polling), REST over HTTP, heartbeat (keepalive message)
**Plain:** The server keeps the connection open and pushes news to the page as it happens.
**Simple:** A live score ticker: you tune in once and updates keep appearing, but you can't talk back through it.

### long polling
**Meaning:** The client sends a request and the server holds it open until there is news or a time limit passes, then the client asks again. It gives near-immediate updates using plain HTTP.
**Usage:** "The old clients can't do WebSockets, so we fall back to long polling."
**Related:** polling (network polling), SSE (Server-Sent Events), socket timeout
**Plain:** The program asks "anything new?" and the server waits to answer until there is something.
**Simple:** You wait at the counter until your order is ready instead of walking up every minute to ask.

### polling (network polling)
**Meaning:** A client requesting status at regular intervals to see whether something changed. It is simple and works everywhere, but trades freshness against wasted requests.
**Usage:** "We're polling every second and 99 percent of the answers say nothing changed."
**Related:** long polling, SSE (Server-Sent Events), publish-subscribe (pub/sub messaging), jitter in retries (randomized backoff)
**Plain:** A program keeps asking again and again whether there is any news.
**Simple:** Checking the mailbox every five minutes, even though the letter might come tomorrow.

### publish-subscribe (pub/sub messaging)
**Meaning:** Senders publish messages to named topics and a broker delivers them to every subscriber, so neither side needs to know the other's address. Delivery guarantees and retention depend on the system.
**Usage:** "Publish the order event once, billing and shipping subscribe on their own."
**Related:** message broker, MQTT, polling (network polling), backpressure
**Plain:** Messages are posted under a topic, and everyone who signed up for that topic receives them.
**Simple:** A club newsletter: you write it once, and every member on that list gets a copy.

### MQTT
**Meaning:** A lightweight publish-subscribe protocol over TCP in which clients talk through a broker using hierarchical topics. It offers three quality of service levels and suits sensors and unreliable, low-bandwidth links.
**Usage:** "The sensors publish to MQTT, the dashboard subscribes to the temperature topics."
**Related:** message broker, publish-subscribe (pub/sub messaging), CoAP, heartbeat (keepalive message)
**Plain:** A very small messaging method that lets gadgets send readings to a central hub, which passes them on.
**Simple:** Sensors pin short notes to labeled boards, and whoever follows a board gets each note.

### CoAP
**Meaning:** Constrained Application Protocol: a compact, HTTP-like request and response protocol over UDP for small devices. It adds optional confirmation of messages and can be secured with DTLS.
**Usage:** "The battery sensor speaks CoAP, a gateway translates it to HTTP."
**Related:** MQTT, REST over HTTP, reliable UDP (ENet, KCP), message broker
**Plain:** A slimmed-down version of web requests made for tiny devices with little memory and power.
**Simple:** A postcard instead of a registered letter: short and cheap, with a reply requested only when it matters.

### message broker
**Meaning:** A server that accepts messages from producers and delivers them to consumers through queues or topics, often storing them until processed. It decouples the two sides but must itself be kept available.
**Usage:** "If the worker is down the jobs just wait in the broker."
**Related:** publish-subscribe (pub/sub messaging), MQTT, backpressure, RPC (remote procedure call)
**Plain:** A middleman program that takes messages and hands them on when the receiver is ready.
**Simple:** A parcel locker: the sender drops it off, and the recipient collects it later without meeting.

### WebRTC (networking view)
**Meaning:** Browser and app technology for direct audio, video and data between peers. It finds a path with ICE, using STUN and TURN, encrypts everything and mostly runs over UDP, while signaling to set it up is left to the application.
**Usage:** "The call connects at home but not on the corporate network, they block UDP and we have no TURN."
**Related:** STUN, TURN and ICE, UDP hole punching (NAT traversal), full cone, restricted and symmetric NAT
**Plain:** It lets two browsers send video or data to each other, directly when possible and through a relay when not.
**Simple:** Two people meet through a mutual friend, swap numbers, then talk to each other without the friend.

### STUN, TURN and ICE
**Meaning:** STUN lets a device learn its public address and port. TURN relays traffic when no direct path works. ICE gathers the candidate paths, tests them and picks a working one.
**Usage:** "STUN alone isn't enough for symmetric NAT, budget for TURN bandwidth."
**Related:** UDP hole punching (NAT traversal), WebRTC (networking view), full cone, restricted and symmetric NAT, NAT table (translation entry)
**Plain:** Three helpers that let two devices behind home routers find a way to reach each other.
**Simple:** Ask a friend what your number looks like from outside, try calling directly, and if that fails, pass messages through them.

### UDP hole punching (NAT traversal)
**Meaning:** Two peers behind NAT learn each other's public address and port from a server, then send UDP packets to each other so both routers create mappings that let the other's packets in. Some NAT types defeat it.
**Usage:** "Hole punching works for most players, the rest go through the relay."
**Related:** reliable UDP (ENet, KCP), NAT timeout, NAT table (translation entry)
**Plain:** A trick that lets two devices behind home routers open a direct connection by both reaching out at once.
**Simple:** Two neighbors each open their own door to call the other, so both doors happen to be open.

### reliable UDP (ENet, KCP)
**Meaning:** Libraries that add acknowledgements, resending and ordering on top of UDP, often per channel or message, so lost old data need not stall newer traffic. ENet and KCP are common choices, especially in games.
**Usage:** "Send chat on the reliable channel and positions unreliably."
**Related:** netcode latency (lag compensation), UDP hole punching (NAT traversal), flow control, message framing (length prefix)
**Plain:** UDP (user datagram protocol) sends quickly without guarantees. These add guarantees only where they are wanted.
**Simple:** Important documents go by signed delivery, and today's weather note is just dropped in the box.

### netcode latency (lag compensation)
**Meaning:** Techniques that hide network delay in multiplayer games: clients predict their own movement and interpolate others, while the server can rewind positions to judge a shot as the shooter saw it.
**Usage:** "I got hit behind the wall, that's lag compensation favoring the shooter."
**Related:** reliable UDP (ENet, KCP), latency budget (network calls), UDP hole punching (NAT traversal)
**Plain:** Messages between players take time. Games use tricks so play still feels immediate and fair.
**Simple:** A referee checks the replay from the moment the player kicked, not when the news reached the referee.

### Winsock
**Meaning:** Windows Sockets, the Windows programming interface for networking. It resembles BSD sockets but needs WSAStartup before use, closesocket to close and WSAGetLastError for errors.
**Usage:** "The port builds on Windows but every socket call fails, you never called WSAStartup."
**Related:** kqueue and IOCP, bind() (bind a port), blocking vs non-blocking socket
**Plain:** The toolkit Windows programs use to talk over the network.
**Simple:** The same kind of power tool as on other systems, but with its own on switch you must press first.

### asynchronous networking (async I/O)
**Meaning:** Starting network operations without blocking and continuing when they complete or become ready, through callbacks, futures or async and await. A few threads can then serve many connections.
**Usage:** "One blocking call inside the async handler stalls every other request."
**Related:** reactor pattern, select, poll and epoll, blocking vs non-blocking socket, thread-per-connection
**Plain:** The program doesn't sit waiting for one reply. It gets on with other things and returns when the answer arrives.
**Simple:** You start the washing machine and cook dinner, and go back when it beeps.

### thread-per-connection
**Meaning:** A server design where each client gets a dedicated thread that can use simple blocking calls. It is easy to follow, but memory and scheduling costs grow with the number of connections.
**Usage:** "Thread-per-connection is fine for the internal admin tool, don't overbuild it."
**Related:** C10K problem, asynchronous networking (async I/O), reactor pattern, listen() and accept()
**Plain:** The server assigns one worker to every visitor for as long as they stay.
**Simple:** Every shopper gets a personal assistant. Lovely with ten shoppers, costly with thousands.

### reactor pattern
**Meaning:** An event loop that waits for many sources to become ready and dispatches each event to a handler. Handlers must return quickly, because a slow one delays all the others on that loop.
**Usage:** "The reactor stalls whenever that handler parses the giant file, move it to a worker."
**Related:** select, poll and epoll, asynchronous networking (async I/O), C10K problem, thread-per-connection
**Plain:** One central loop watches for things that happen and hands each to the piece of code that deals with it.
**Simple:** A lone receptionist answers whichever phone rings, handles it briefly and moves to the next.

### latency budget (network calls)
**Meaning:** A total response time target divided among the steps of a request, including every remote call, serialization and queueing. Sequential calls add up, so they show where to parallelize, cache or set deadlines.
**Usage:** "We have 200 milliseconds and this design makes six calls in a row."
**Related:** RPC (remote procedure call), socket timeout, connection pool, circuit breaker
**Plain:** You decide how long an answer may take overall and how much of that each step may use.
**Simple:** With one hour to reach the airport, you allot minutes to the bus, the train and the walk.

### fallacies of distributed computing
**Meaning:** A classic list of eight false assumptions people make about networked programs, such as that the network is reliable, latency is zero, bandwidth is infinite and the network is secure. Code built on them tends to fail once it leaves the developer's machine.
**Usage:** "This client never retries, so we've fallen for the first of the fallacies of distributed computing."
**Related:** latency, bandwidth, timeout, retry
**Plain:** A list of wrong beliefs programmers have about networks, like thinking messages always arrive and arrive instantly.
**Simple:** Planning a trip as if there were never traffic jams, closed roads or flat tires.

### packet loss simulation (chaos test)
**Meaning:** Deliberately dropping, delaying or reordering traffic in a test environment to see how a program behaves on a bad network. On Linux this is often done with tc and its netem module.
**Usage:** "Let's add five percent packet loss in staging and check whether the upload still finishes."
**Related:** netem, chaos engineering, retransmission, packet drops
**Plain:** Testers make the network behave badly on purpose, to find out whether the program copes before real users suffer.
**Simple:** A fire drill: you set off the alarm on a quiet day to see whether everyone knows what to do.

### loopback interface testing
**Meaning:** Running server and client on the same machine and letting them talk through the loopback address, 127.0.0.1 or ::1. It checks protocol logic without network cards or cables, so real delay and loss are missing.
**Usage:** "It passes on loopback, but we still need to try it across two machines."
**Related:** localhost, 127.0.0.1, port, integration test
**Plain:** You test two programs that talk over a network on one computer, by having the computer talk to itself.
**Simple:** Practicing a phone call by playing both roles in one room. The words get checked, but not the phone line.

### URL parsing (scheme, host, port, path)
**Meaning:** Splitting a web address into the parts a network program needs: the scheme picks the protocol, the host is looked up in DNS, the port selects the service and the path is sent to the server. A standard library parser handles edge cases better than string splitting.
**Usage:** "Don't split the URL on colons yourself, an IPv6 address will break that."
**Related:** URL, DNS lookup, port number, query string
**Plain:** A program takes a web address apart to learn which computer to contact, how to talk to it and what to ask for.
**Simple:** Reading a postal address: which city, which building, which door, and then what you came to pick up.
