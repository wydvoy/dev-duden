### Volumetric DDoS
**Meaning:** Attack flooding the target with overwhelming traffic volume (bits/second) to saturate bandwidth and cripple availability.
**Usage:** "The 1 Tbps UDP flood took the ISP link offline: volumetric DDoS at scale."
**Related:** UDP flood, ICMP flood, bandwidth saturation, bits-per-second
**Plain:** An attack that floods a target with so much traffic that its internet connection fills up, so real users can no longer get through.
**Simple:** Thousands of fake cars jam the only road to a store, so real shoppers can't reach the door.

### Protocol DDoS
**Meaning:** Attack exploiting weaknesses in network protocols (e.g., DNS amplification, NXDOMAIN exhaustion) to consume resources.
**Usage:** "The attacker used DNS amplification with a 50x multiplier: protocol-level DDoS."
**Related:** Amplification, NXDOMAIN, protocol exploit, resource exhaustion
**Plain:** An attack that abuses weaknesses in the rules computers use to talk over a network, using up a server's resources so it can't serve real users.
**Simple:** Someone keeps asking a librarian for books that don't exist, so she spends all day searching and helps no one else.

### Application DDoS
**Meaning:** Attack targeting application-layer endpoints (HTTP/HTTPS floods, slowloris, slow post) to exhaust app resources.
**Usage:** "The HTTP GET flood keeps the connection pool saturated: application DDoS."
**Related:** Slowloris, HTTP slow read, application exhaustion, req/sec
**Plain:** An attack aimed at a website or app itself, sending floods of requests or deliberately slow ones until the app runs out of resources to handle real visitors.
**Simple:** A crowd orders and reorders at one coffee counter nonstop, and the barista never gets to real customers.

### Botnet
**Meaning:** Network of compromised devices (bots) coordinated to launch coordinated attacks, often via C2 channels.
**Usage:** "The botnet of 100k IoT devices amplified the attack: distributed and hard to stop."
**Related:** C2, malware, zombie, herder
**Plain:** A network of hacked devices, each called a bot, controlled together to carry out coordinated attacks, often taking orders from a central control point.
**Simple:** Hundreds of hijacked smart fridges and cameras all obey one hidden puppet master and act at the same moment.

### Amplification
**Meaning:** Attack technique sending small queries with spoofed source IPs to receivers that respond with much larger packets, magnifying the traffic.
**Usage:** "DNS amplification with open resolvers gives the attacker 50x traffic multiplication."
**Related:** Smurf, NTP amplification, spoofed source, bandwidth
**Plain:** An attack trick where the attacker sends small requests while faking the victim's address, so other servers send much larger replies to the victim, multiplying the traffic.
**Simple:** Someone fills out mail-order forms with your address, and trucks of catalogs pile up at your door.

### NXDOMAIN Flood
**Meaning:** Protocol DDoS sending queries for non-existent domain names, exhausting resolver resources.
**Usage:** "The NXDOMAIN flood queries random subdomains: the resolver's cache thrashes."
**Related:** non-existent, resolver, cache, exhaustion
**Plain:** An attack that floods a lookup server, which turns website names into addresses, with questions about names that don't exist, wearing out its resources.
**Simple:** Pranksters phone a directory service all day asking for people who don't exist, tying up every operator.

### DNS Water Torture
**Meaning:** Continuous queries for a single domain name, exhausting the authoritative server's resources.
**Usage:** "The water torture attack queries one name: the server's resources are depleted."
**Related:** Single domain, authoritative, depletion, persistent
**Plain:** An attack sending nonstop lookups for made-up names under one website, overloading the server responsible for answering about that website's names.
**Simple:** Callers ask one company's front desk for thousands of made-up employees, until the receptionist can't answer real calls.

### NTP Amplification
**Meaning:** Using public NTP servers to amplify traffic, sending small requests with spoofed source IPs.
**Usage:** "NTP amplification 20x: the attacker sends monlist requests with spoofed IPs."
**Related:** UDP, monlist, spoofed source, bandwidth
**Plain:** An attack that abuses public time-keeping servers: small requests with a faked return address make those servers send much larger replies to the victim.
**Simple:** A prank caller asks many talking clocks for long reports, giving your number, and your phone rings endlessly.

### SSDP Amplification
**Meaning:** Using Simple Service Discovery Protocol devices to amplify traffic, sending M-SEARCH requests with spoofed IPs.
**Usage:** "SSDP amplification 30x: the attacker sends M-SEARCH with spoofed source IP."
**Related:** UDP, M-SEARCH, spoofed source, bandwidth
**Plain:** An attack that abuses devices which announce themselves on home networks: small requests with a faked return address make them send much larger replies to the victim.
**Simple:** Someone shouts “who's here?” using your name, and every printer and TV answers loudly at your house.

### CLDAP Amplification
**Meaning:** Using Connectionless LDAP (UDP 137/389) to amplify traffic, sending small requests with spoofed IPs.
**Usage:** "CLDAP amplification 55x: the attacker sends tiny requests with spoofed IPs."
**Related:** UDP, LDAP, spoofed source, bandwidth
**Plain:** An attack that abuses directory servers answering without a set-up conversation: small requests with a faked return address trigger much larger replies to the victim.
**Simple:** One short postcard signed with your name makes an office mail you a giant phone book.

### Memcached Amplification
**Meaning:** Using misconfigured Memcached servers to amplify traffic, sending small stats requests with spoofed IPs.
**Usage:** "Memcached amplification 500x: the attacker sends a 60-byte stats request."
**Related:** UDP, stats, bandwidth, servers
**Plain:** An attack that abuses poorly set-up memory-storage servers, which can answer a tiny request with a huge reply, sending those replies toward a victim via a faked address.
**Simple:** A one-word note with your address tricks a warehouse into shipping you a mountain of boxes.

### Botnet C2
**Meaning:** Command-and-control infrastructure used by botnet operators to coordinate attacks and manage infected devices.
**Usage:** "The botnet C2 uses HTTPS: the traffic blends with legitimate web traffic."
**Related:** Botnet, malware, coordination, infrastructure
**Plain:** The hidden control system attackers use to send orders to the hacked devices in a botnet and manage them.
**Simple:** A hidden radio tower sends orders, and thousands of hijacked gadgets everywhere obey at once.

### Low-and-Slow DDoS
**Meaning:** Attack sending traffic at a low rate to avoid detection while still exhausting resources over time.
**Usage:** "The low-and-slow attack keeps connections open: the server resources are exhausted gradually."
**Related:** Slow rate, evasion, resource exhaustion, detection avoidance
**Plain:** An attack that sends traffic slowly enough to avoid notice but steadily uses up a server's resources over time.
**Simple:** A slow trickle of guests each takes a restaurant table and lingers for hours, until none are left.

### Slowloris
**Meaning:** Application-layer DDoS keeping many HTTP connections open by sending partial requests, exhausting server threads.
**Usage:** "Slowloris opens connections slowly: the server's thread pool is exhausted."
**Related:** HTTP, connection, thread pool, exhaustion
**Plain:** An attack that opens many web connections and keeps them alive by sending requests a tiny piece at a time, until the server has no free workers left for real visitors.
**Simple:** Customers each start a sentence at the counter and pause forever, keeping every cashier waiting.

### Slow POST
**Meaning:** Application-layer DDoS sending POST data very slowly, exhausting server resources waiting for the complete request.
**Usage:** "Slow POST sends headers slowly: the server waits for the body, exhausting workers."
**Related:** body, workers, exhaustion, application
**Plain:** An attack that sends form data to a website extremely slowly, so the server keeps waiting for the rest and ties up its resources.
**Simple:** Someone dictates a letter one word per hour to a clerk who must wait until it's finished.

### HTTPS DDoS
**Meaning:** Application-layer DDoS targeting HTTPS endpoints, exploiting the cost of TLS handshake and encryption.
**Usage:** "The HTTPS DDoS forces the server to perform many expensive TLS handshakes."
**Related:** TLS, handshake, encryption, resource
**Plain:** An attack aimed at secure websites, taking advantage of how much work the server does to set up and run encryption (scrambling data so others can't read it).
**Simple:** Each visitor demands a new locked box with a special key, and the locksmith is swamped making them.

### TLS Handshake Flood
**Meaning:** DDoS sending rapid TLS handshake requests, exhausting server cryptographic capacity.
**Usage:** "The handshake flood overwhelms the server: the CPU is maxed on crypto."
**Related:** CPU, handshake, exhaustion, resource
**Plain:** An attack that rapidly starts many secure-connection setups, each requiring heavy scrambling math, until the server's capacity for that math is used up.
**Simple:** Strangers keep asking a guard to check fancy passes, and the guard spends all day checking.

### Connection Flood
**Meaning:** DDoS opening many TCP/UDP connections without sending data, exhausting connection table resources.
**Usage:** "The connection flood fills the connection table: new legitimate connections are dropped."
**Related:** Table, legitimate, dropped, new
**Plain:** An attack that opens a huge number of connections to a server without sending anything useful, filling the server's list of open connections.
**Simple:** Pranksters call a help line and say nothing, until every phone line is tied up.

### TCP SYN Flood
**Meaning:** Volumetric DDoS sending TCP SYN packets without completing the handshake, filling the backlog queue.
**Usage:** "The SYN flood sends packets faster than the server can ACK: the queue fills."
**Related:** SYN, handshake, backlog, queue
**Plain:** An attack that sends many requests to start a connection but never finishes the setup steps, filling the server's waiting list so real visitors can't connect.
**Simple:** People reserve every table at a restaurant and never show, so real diners are turned away.

### UDP Flood
**Meaning:** Volumetric DDoS sending a flood of UDP datagrams to random ports, forcing the target to send ICMP port unreachable.
**Usage:** "The UDP flood sends packets to random ports: the target responds with ICMP."
**Related:** UDP, port, ICMP, port unreachable
**Plain:** An attack that floods a target with messages to random entry points (ports), forcing it to keep checking each one and reply that nothing is there.
**Simple:** Letters arrive for hundreds of made-up apartment numbers, and the doorman must answer each with “no such apartment.”

### ICMP Flood
**Meaning:** Volumetric DDoS sending a flood of ICMP echo (ping) packets, overwhelming the target's bandwidth or processing.
**Usage:** "The ICMP flood saturates the link: the bandwidth is consumed by echo requests."
**Related:** Echo, ping, bandwidth, processing
**Plain:** An attack that floods a target with “ping” messages, which normally check whether a computer is reachable, overwhelming its connection or processing.
**Simple:** Someone rings your doorbell nonstop, and you're stuck answering instead of doing anything else.

### BGP Hijacking DDoS
**Meaning:** Redirecting traffic via BGP hijacking to send it through the attacker's infrastructure for DDoS amplification.
**Usage:** "The BGP hijack redirected the /24: the traffic flows through the attacker's AS."
**Related:** BGP, routing, AS, hijack
**Plain:** Attackers falsely announce that they own a route to certain internet addresses, so traffic gets diverted through their equipment and can be used to boost an attack.
**Simple:** Someone swaps road signs so all city traffic detours through their street.

### NXDOMAIN Amplification
**Meaning:** Attack using DNS servers that respond to NXDOMAIN queries with large responses, amplifying the traffic.
**Usage:** "The NXDOMAIN response is large: the attacker spoofs the source IP."
**Related:** DNS, response, amplification, large
**Plain:** An attacker sends lookups for names that don't exist to name-lookup servers (DNS), faking the victim as sender. The servers' large "no such name" replies all land on the victim, multiplying the traffic.
**Simple:** Someone mails short notes asking shops about made-up products, signed with your address. Your mailbox overflows with long "we don't have that" letters.

### DNS Response Flood
**Meaning:** Attack flooding the target with DNS responses, even if they are legitimate, to consume bandwidth.
**Usage:** "The response flood sends large DNS replies: the link bandwidth is consumed."
**Related:** DNS, responses, bandwidth, legitimate
**Plain:** An attack that buries a target under a huge stream of replies from name-lookup servers (DNS). Even if each reply is genuine, together they use up the target's connection capacity.
**Simple:** Thousands of strangers phone your house at once, each just reading out a real phone number. Your line stays busy, so friends can't get through.

### DNS Query Flood
**Meaning:** Attack flooding the target with DNS queries, overwhelming the resolver's capacity to respond.
**Usage:** "The query flood sends thousands of queries per second: the resolver can't keep up."
**Related:** Queries, per second, resolver, capacity
**Plain:** An attack that sends far more name-lookup questions (DNS queries) than a lookup server can handle. The server falls behind and stops answering real users.
**Simple:** A help desk gets a thousand questions per minute from a crowd. The clerk can't keep up, and your real question never gets answered.

### NTP DDoS
**Meaning:** Using Network Time Protocol servers in amplification mode to flood the target with traffic.
**Usage:** "The NTP DDoS uses monlist: the attacker gets a large response with spoofed IP."
**Related:** UDP, monlist, spoofed, amplification
**Plain:** An attack that tricks time-keeping servers (NTP, which tell computers the time) into sending large replies to a victim. A small faked request produces a much bigger reply aimed at the target.
**Simple:** Someone asks a clock shop for a full catalogue, giving your address. Heavy catalogues from many shops pile up at your door.

### SSDP DDoS
**Meaning:** Using Simple Service Discovery Protocol devices in amplification mode to flood the target.
**Usage:** "The SSDP DDoS uses M-SEARCH: the attacker gets a large response with spoofed IP."
**Related:** UDP, M-SEARCH, spoofed, amplification
**Plain:** An attack that tricks home devices which announce themselves on a network (SSDP, used by printers and TVs) into sending large replies to a victim, multiplying the traffic aimed at it.
**Simple:** Someone shouts "who's there?" into many houses, using your name. Every TV and printer answers you at length, and your phone line jams.

### CLDAP DDoS
**Meaning:** Using Connectionless LDAP servers in amplification mode to flood the target with traffic.
**Usage:** "The CLDAP DDoS uses tiny requests: the attacker gets a large response with spoofed IP."
**Related:** UDP, LDAP, tiny requests, amplification
**Plain:** An attack that misuses directory servers answering without a connection (CLDAP, a lookup service for user and computer records). Tiny faked requests make them send much larger replies to the victim.
**Simple:** A prankster asks many libraries for full staff lists, giving your address. Your porch fills with thick envelopes you never asked for.

### Memcached DDoS
**Meaning:** Using misconfigured Memcached servers in amplification mode to flood the target with traffic.
**Usage:** "The Memcached DDoS uses stats: the attacker gets a large response with spoofed IP."
**Related:** UDP, stats, spoofed, amplification
**Plain:** An attack that misuses badly set-up memory caching servers (Memcached, which keep data ready for apps). A tiny faked request triggers a huge reply sent to the victim.
**Simple:** A one-word note to a warehouse, signed with your name, makes them ship you a truckload of boxes. Your driveway is blocked.

### ARP Poisoning DDoS
**Meaning:** Using ARP spoofing to redirect traffic within a local network, enabling MITM and traffic interception.
**Usage:** "The ARP poisoning redirects the default gateway: the traffic flows through the attacker."
**Related:** MITM, gateway, local network, poisoning
**Plain:** An attacker on a local network sends false address announcements (ARP) so other computers send their traffic through the attacker's machine. The attacker can then read or block that traffic.
**Simple:** Someone changes the label on the office mail slot to their own desk. Everyone's letters now pass through their hands first.

### ARP Flood
**Meaning:** Sending a high volume of ARP replies to associate the attacker's MAC with the gateway's IP.
**Usage:** "The ARP flood associates the attacker's MAC: all traffic passes through their machine."
**Related:** Gateway, MAC, association, traffic
**Plain:** An attacker sends many false address announcements (ARP replies) claiming their machine is the network's exit point (gateway). Other computers then send their traffic to the attacker instead.
**Simple:** Someone keeps shouting "I'm the front door!" in a crowded hall. Guests believe it and walk toward that person instead of the real door.

### MAC Flood
**Meaning:** Sending a high volume of frames with different source MAC addresses to a switch, forcing it to flood all traffic.
**Usage:** "The MAC flood forces the switch to flood: all ports receive all frames."
**Related:** Switch, flood, frames, all ports
**Plain:** An attacker sends a network switch (a box that routes traffic between cables) many messages with fake device IDs. Its memory fills, so it starts sending all traffic to every connected device.
**Simple:** A mail sorter gets thousands of fake names. Overwhelmed, the sorter copies every letter into every mailbox in the building.

### CAM Table Overflow
**Meaning:** Switch CAM table overflowed by MAC flood, causing the switch to behave as a hub and flood all traffic.
**Usage:** "The CAM table overflow: the switch floods all frames to all ports."
**Related:** Table, overflow, flood, all ports
**Plain:** A network switch's list of which device sits on which socket gets filled with fake entries. With no room left, the switch sends every message out of every socket.
**Simple:** A receptionist's address book is crammed with fake names. Unable to look anyone up, the receptionist reads every message aloud to the whole office.

### VLAN Hopping
**Meaning:** Technique exploiting switch misconfiguration to send traffic to an unintended VLAN, bypassing segmentation.
**Usage:** "VLAN hopping sends traffic to the default VLAN: the host is on a different VLAN than expected."
**Related:** Switch, misconfiguration, unintended, segmentation
**Plain:** A misconfigured switch lets traffic jump from one separated section of a network (VLAN) into another it shouldn't reach, breaking the separation between groups.
**Simple:** An office keeps guests on a separate floor. A badly set elevator lets a guest step out on the staff floor.

### Double Tagging Attack
**Meaning:** VLAN hopping attack tagging a frame with two 802.1Q tags, causing the switch to strip the outer tag and deliver to the inner VLAN.
**Usage:** "Double tagging delivers the frame to the inner VLAN: the attacker receives the traffic."
**Related:** 802.1Q, outer, inner, attacker
**Plain:** A message carries two section labels (VLAN tags). The first switch removes the outer label, and the next switch obeys the hidden inner one, delivering the message to a section it shouldn't reach.
**Simple:** A parcel has two address stickers, one over the other. The first post office peels off the top; the parcel goes to the hidden address.

### Switched Port Analyzer (SPAN)
**Meaning:** Port mirroring feature copying switch traffic to a monitoring port for analysis, often used by IDS/IPS.
**Usage:** "SPAN mirrors the traffic to the IDS port: the sensor sees all packets."
**Related:** Mirroring, monitoring, IDS/IPS, all packets
**Plain:** A switch feature that copies traffic from chosen sockets to a separate monitoring socket. A security monitor plugged in there can watch the traffic without being in its path.
**Simple:** A store camera feeds a copy of every checkout lane to a guard's screen. Shoppers pass as normal while the guard watches.

### MTU Blackhole
**Meaning:** Path MTU Discovery failure where packets are dropped because the DF (Don't Fragment) bit is set, causing connectivity loss.
**Usage:** "The MTU blackhole: packets are dropped and the connection fails silently."
**Related:** DF bit, fragmentation, silent, connectivity loss
**Plain:** A message is too big for part of the route and is marked "do not split", so it gets dropped. The warning that should tell the sender to shrink it never arrives, so the connection silently fails.
**Simple:** A tall truck is turned away at a low bridge, but nobody tells the driver. Deliveries just stop arriving with no explanation.

### ICMP Rate Limiting
**Meaning:** Controlling the rate of ICMP messages sent by a device, preventing ICMP flood attacks.
**Usage:** "ICMP rate limiting caps the responses: the flood is throttled."
**Related:** ICMP, rate, throttle, flood
**Plain:** A device caps how many network status messages (ICMP, like ping replies) it sends in a given time. This stops a flood of such requests from overwhelming it.
**Simple:** A shop clerk answers only so many "are you open?" calls a minute. A prank call storm can't stop the clerk from working.

### TCP Rate Limiting
**Meaning:** Controlling the rate of TCP connections accepted by a server, preventing connection flood attacks.
**Usage:** "TCP rate limiting caps new connections: the flood is absorbed."
**Related:** Connections, cap, flood, server
**Plain:** A server caps how quickly it accepts new connections. When too many arrive at once, extra ones are slowed or refused, so a connection flood can't use up all its capacity.
**Simple:** A club bouncer lets in only a few people per minute. A mob at the door can't pack the room all at once.

### UDP Rate Limiting
**Meaning:** Controlling the rate of UDP packets processed by a device, preventing UDP flood attacks.
**Usage:** "UDP rate limiting caps the packets: the flood is mitigated."
**Related:** Packets, cap, flood, device
**Plain:** A device caps how many fast, connection-free messages (UDP packets) it processes in a given time. Excess messages are dropped, so a flood can't overwhelm it.
**Simple:** A mailroom handles only a set number of postcards an hour. When a bulk dump arrives, the extras go in the bin.

### ICMP Redirect
**Meaning:** ICMP message informing a host of a better route to a destination, potentially exploited for routing manipulation.
**Usage:** "The ICMP redirect changes the route: the host sends traffic through the attacker."
**Related:** Route, manipulation, host, traffic
**Plain:** A network message telling a computer there's a better path to some destination. The computer then changes its route, so a fake one could steer traffic somewhere unwanted.
**Simple:** A sign says "faster route: turn left". Drivers follow it, so a fake sign could send them down the wrong street.

### ICMP Timestamp
**Meaning:** ICMP message returning the timestamp of the echo request, used for clock synchronization and network measurement.
**Usage:** "The ICMP timestamp returns the round-trip time: the client measures latency."
**Related:** Round-trip, latency, client, synchronization
**Plain:** A network message asking another device for its current time. The reply carries timestamps, so the sender can compare clocks and measure how long messages take to travel.
**Simple:** You text a friend "what time is it?" and note when the answer arrives. Now you know their clock and how slow texting is.

### ICMP Echo
**Meaning:** ICMP message type 8 (echo request) and type 0 (echo reply), commonly used for ping.
**Usage:** "The ICMP echo request: the client queries the host's availability."
**Related:** Ping, request, reply, availability
**Plain:** A pair of network messages: one computer sends an "echo request" and the other sends back an "echo reply". This is what the ping tool uses to check that a device is reachable.
**Simple:** You shout "hello?" into a dark room. Someone shouts "hello!" back, so you know they're there.

### ICMPv6
**Meaning:** ICMP for IPv6, replacing ARP with Neighbor Discovery and providing error reporting and diagnostics.
**Usage:** "ICMPv6 Neighbor Discovery replaces ARP: the router learns the host's MAC."
**Related:** IPv6, ARP replacement, Neighbor Discovery, MAC
**Plain:** The network status and error message system for the newer internet addressing (IPv6). It reports problems and lets devices find their neighbors, replacing the older neighbor-lookup method (ARP).
**Simple:** New neighbors knock on doors to learn who lives where, and leave a note if a delivery fails.

### ICMPv6 Router Solicitation
**Meaning:** ICMPv6 message type 32, requesting that a router send Router Advertisements.
**Usage:** "The router solicitation: the host requests the router's address."
**Related:** Router, advertisement, address, host
**Plain:** A message a device sends on joining an IPv6 network, asking any router (the box connecting the network onward) to announce itself and its settings right away.
**Simple:** You walk into a hotel lobby and call out "who's at the front desk?" The clerk waves and hands you the Wi-Fi details.

### ICMPv6 Router Advertisement
**Meaning:** ICMPv6 message type 33, advertising router and network configuration parameters to hosts.
**Usage:** "The router advertisement: the host learns the network prefix and settings."
**Related:** Network, prefix, settings, host
**Plain:** A message a router sends on an IPv6 network announcing itself and network settings, such as the address range, so devices can configure themselves.
**Simple:** A tour guide holds up a sign: "I'm your guide, our group is Blue." Tourists join and pin on blue badges.

### ICMPv6 Redirect
**Meaning:** ICMPv6 message informing a host of a better first-hop IPv6 router, similar to ICMP Redirect for IPv4.
**Usage:** "The ICMPv6 redirect: the host updates the default gateway."
**Related:** First-hop, router, host, update
**Plain:** An IPv6 network message telling a device that a different nearby router is a better first stop for a destination. It works like the older ICMP Redirect.
**Simple:** The first clerk you ask says, "For returns, go to the desk on your left." Next time, you head there directly.

### Smurf Attack
**Meaning:** Classic DDoS using ICMP broadcast addresses, sending ping requests to all hosts on the subnet with spoofed source IP.
**Usage:** "The Smurf attack sends to the broadcast address: all hosts reply to the spoofed IP."
**Related:** ICMP broadcast, all hosts, spoofed IP, reply
**Plain:** An old attack that sends ping requests to a whole network's "everyone" address while faking the victim as sender. Every device replies at once, flooding the victim.
**Simple:** Someone shouts "call this number back!" in a crowded stadium, giving your number. Thousands of phones ring yours at once.

### Fraggle Attack
**Meaning:** DDoS using UDP broadcast addresses, sending spoofed UDP packets to amplify traffic across the subnet.
**Usage:** "The Fraggle attack sends to the UDP broadcast: all hosts reply to the spoofed IP."
**Related:** UDP broadcast, all hosts, spoofed IP, amplification
**Plain:** Like a Smurf attack but with connection-free messages (UDP). Faked messages sent to a whole network's "everyone" address make every device reply to the victim.
**Simple:** A note pinned on every apartment door says "reply to this address", listing yours. Your mailbox drowns in replies.

### Land Attack
**Meaning:** DDoS sending a TCP SYN packet with the source and destination IP set to the same victim IP, causing the system to loop.
**Usage:** "The Land attack sends SYN with equal IPs: the system loops on itself."
**Related:** SYN, equal IPs, loop, system
**Plain:** An attack sending a connection request whose sender and receiver are both the victim's own address. Older systems tried to answer themselves and got stuck in a loop.
**Simple:** A letter arrives addressed from you, to you, asking you to reply. You reply to yourself, and the replies keep coming.

### Teardrop Attack
**Meaning:** DDoS sending fragmented IP packets with overlapping offsets, causing the target's OS to crash when reassembling.
**Usage:** "The Teardrop attack sends overlapping fragments: the OS crashes on reassembly."
**Related:** Fragmented, offsets, reassembly, crash
**Plain:** An attack sending a message split into pieces whose positions overlap. When an older operating system tried to put the pieces back together, the mismatch made it crash.
**Simple:** Puzzle pieces say they all belong in the same corner. Someone trying to assemble it gets stuck and flips the table.

### Ping of Death
**Meaning:** Sending a ping packet larger than the maximum IP packet size, causing buffer overflow and system crash.
**Usage:** "The Ping of Death sends oversized packets: the target buffer overflows."
**Related:** Oversized, buffer, overflow, target
**Plain:** An old attack sending a ping message bigger than the allowed maximum size. When the receiving system rebuilt it, the oversized data overflowed its memory space and crashed it.
**Simple:** Someone pours a gallon of water into a cup. It spills everywhere and shorts out the coffee machine.

### DrDoS (Distributed Reflection DDoS)
**Meaning:** DDoS attack using reflection techniques, sending requests to third-party servers with spoofed source IPs.
**Usage:** "The DrDr attack uses reflection: the third-party servers reply to the spoofed IP."
**Related:** Reflection, third-party, spoofed, amplification
**Plain:** An attack sending requests to many innocent servers while faking the victim as sender. All those servers reply to the victim, so the flood seems to come from them.
**Simple:** A prankster orders pizzas from fifty shops to your address. Fifty delivery drivers crowd your street.

### DrDoS NTP
**Meaning:** DrDoS using NTP servers in monlist mode to reflect and amplify traffic toward the target.
**Usage:** "The DrDoS NTP uses monlist: the server returns a large list with spoofed IP."
**Related:** NTP, monlist, reflect, amplify
**Plain:** A reflection attack using time-keeping servers (NTP). A faked request asks them for a long list, and each sends that large reply to the victim.
**Simple:** Someone asks many clock shops to mail you their full customer list. Thick envelopes bury your mailbox.

### DrDoS DNS
**Meaning:** DrDoS using DNS servers to reflect and amplify traffic toward the target, often via EDNS or ANY queries.
**Usage:** "The DrDoS DNS uses ANY queries: the server returns large responses with spoofed IP."
**Related:** DNS, ANY, reflect, amplify
**Plain:** A reflection attack using name-lookup servers (DNS). Small faked questions asking for lots of information make them send large answers to the victim.
**Simple:** Someone calls directory services asking them to read out everything, using your number for the callback. Your phone line is tied up for hours.

### DrDoS SSDP
**Meaning:** DrDoS using SSDP devices in M-SEARCH mode to reflect and amplify traffic toward the target.
**Usage:** "The DrDoS SSDP uses M-SEARCH: the device returns a large response with spoofed IP."
**Related:** SSDP, M-SEARCH, reflect, amplify
**Plain:** A reflection attack using devices that announce themselves on a network (SSDP). A faked "who's there?" search makes each one send a large reply to the victim.
**Simple:** A prankster rings every smart TV with "describe yourself", giving your name. Long answers pour in to you.

### DrDoS CLDAP
**Meaning:** DrDoS using CLDAP servers in reflected mode to amplify traffic toward the target.
**Usage:** "The DrDoS CLDAP uses tiny requests: the server returns a large response with spoofed IP."
**Related:** CLDAP, tiny requests, reflect, amplify
**Plain:** A reflection attack using directory servers that answer without a connection (CLDAP). Tiny faked requests make each one send a much larger reply to the victim.
**Simple:** A one-line request to many record offices makes each mail you a thick folder. Your doorstep disappears under paper.

### DrDoS Memcached
**Meaning:** DrDoS using misconfigured Memcached servers in reflected mode to amplify traffic toward the target.
**Usage:** "The DrDoS Memcached uses stats: the server returns a large response with spoofed IP."
**Related:** Memcached, stats, reflect, amplify
**Plain:** A reflection attack using badly set-up memory caching servers (Memcached). A tiny faked request makes each server send a huge reply to the victim.
**Simple:** A note to several warehouses saying "send everything you have", signed with your name. Trucks line up outside your house.

---
(continues on next page)

### DDoS (distributed denial of service)
**Meaning:** An attack that overwhelms a target's bandwidth, protocol state or application resources with traffic from many sources, often a botnet or reflectors, so legitimate users can't be served. Defences include scrubbing, rate limiting, anycast and CDNs.
**Usage:** "It's a DDoS, not a traffic spike; the requests come from thousands of IPs with the same pattern."
**Related:** Botnet, Volumetric DDoS, Amplification, Application DDoS
**Plain:** DDoS (distributed denial of service) is flooding a website or service with fake traffic from many computers at once so real users can't get through.
**Simple:** Thousands of people crowding a shop doorway so real customers can't get in.

### bandwidth amplification factor (BAF, amplification factor)
**Meaning:** The ratio between the size of the response a reflector sends to the victim and the size of the spoofed request the attacker sends, measuring how strongly a protocol multiplies attack traffic.
**Usage:** "Memcached had an amplification factor in the tens of thousands, far worse than DNS."
**Related:** Amplification, DrDoS (Distributed Reflection DDoS), DNS Amplification, IP spoofing
**Plain:** A number saying how many times bigger the reply is than the request in an attack, showing how much an attacker's traffic can be multiplied.
**Simple:** Whispering a question into a megaphone that answers someone else with a full shout.

### BGP Flowspec
**Meaning:** A BGP extension that distributes traffic flow specifications, matching fields like source, destination, ports and protocol, with actions such as drop, rate limit or redirect, letting operators push DDoS filters to routers quickly.
**Usage:** "Push a Flowspec rule to rate-limit UDP from port 123 at the edge instead of blackholing the whole prefix."
**Related:** BGP (Border Gateway Protocol), RTBH (remote triggered blackhole), scrubbing center, Access Control List (ACL)
**Plain:** A way for network operators to send filtering rules to all their routers at once, telling them to block or slow specific harmful traffic.
**Simple:** Radioing every security guard at once with a description of who not to let in, instead of visiting each door.

### deauthentication attack (Wi-Fi deauth attack)
**Meaning:** A wireless attack that sends forged 802.11 deauthentication frames to disconnect clients from an access point, used for denial of service or to capture handshakes; 802.11w protected management frames mitigate it.
**Usage:** "Enable PMF on the SSID so forged deauth frames stop kicking laptops off."
**Related:** 802.11w (PMF), evil twin, WPA3 (Wi-Fi Protected Access 3), PMKID (Pairwise Master Key Identifier)
**Plain:** A Wi-Fi attack where someone sends fake "disconnect" messages that kick devices off a wireless network, often to trap them or break service.
**Simple:** Someone shouting fake "party's over, everyone out!" at a door, so guests leave though the host never said it.

### DHCP starvation and rogue DHCP server
**Meaning:** LAN attacks on address assignment: starvation floods DHCP requests with fake MAC addresses to exhaust the address pool, and a rogue server then answers clients with attacker-chosen gateway or DNS settings; DHCP snooping mitigates both.
**Usage:** "Turn on DHCP snooping so only the uplink port can answer with offers."
**Related:** DHCP (Dynamic Host Configuration Protocol), MAC Flood, ARP Poisoning DDoS, man-in-the-middle attack (MITM)
**Plain:** Attacks on a local network's address handout: one grabs all addresses so real devices get none, another hands out fake settings to spy on traffic.
**Simple:** Taking every numbered ticket at the deli, then handing out your own tickets that send people to your counter.

### evil twin (rogue access point)
**Meaning:** A malicious Wi-Fi access point that imitates a legitimate network name to lure clients into connecting, letting the attacker intercept traffic or harvest credentials through fake login portals.
**Usage:** "The 'Airport_Free_WiFi' was an evil twin with a stronger signal than the real one."
**Related:** deauthentication attack, man-in-the-middle attack (MITM), SSID (Service Set Identifier), WPA3 (Wi-Fi Protected Access 3)
**Plain:** A fake Wi-Fi network named like a real one, set up to trick people into connecting so the attacker can see what they send.
**Simple:** A fake bus stop sign placed by a stranger who then offers rides in their own car.

### HTTP flood (layer 7 flood)
**Meaning:** An application-layer DDoS sending huge numbers of valid-looking HTTP GET or POST requests, often from botnets to expensive endpoints, exhausting server or database capacity while evading simple volumetric filters.
**Usage:** "The HTTP flood targets the search endpoint; add a rate limit and a challenge for that path."
**Related:** Application DDoS, rate limiting, Web Application Firewall (WAF), Botnet
**Plain:** An attack where many computers send endless normal-looking requests to a website, overwhelming it so real visitors can't get through.
**Simple:** Thousands of fake customers queueing at a shop asking for quotes, so real customers can't reach the counter.

### HTTP/2 Rapid Reset (CVE-2023-44487)
**Meaning:** A 2023 DDoS technique that opens HTTP/2 streams and immediately cancels them with RST_STREAM, bypassing concurrent stream limits so servers do work for far more requests per connection than intended.
**Usage:** "Patch the proxy for Rapid Reset; it now closes connections that cancel too many streams."
**Related:** HTTP/2, HTTP flood, Application DDoS, multiplexing
**Plain:** An attack that opens and instantly cancels huge numbers of web requests on one connection, forcing the server into wasted work at enormous speed.
**Simple:** Ordering meals and cancelling each one instantly, thousands of times, while the kitchen keeps starting dishes.

### IP spoofing (source address spoofing)
**Meaning:** Forging the source IP address in packets to hide the sender or impersonate another host; it enables reflection attacks and is mitigated by ingress filtering such as BCP 38 and reverse path checks.
**Usage:** "Most of this flood is spoofed, so blocking source IPs won't help; filter at the provider."
**Related:** DrDoS (Distributed Reflection DDoS), TCP SYN Flood, ingress filtering (BCP 38), Smurf Attack
**Plain:** Faking the sender's address on network messages so they look like they come from someone else.
**Simple:** Mailing a letter with someone else's return address, so any reply goes to them, not you.

### LLMNR and NBT-NS poisoning
**Meaning:** A local network attack where the attacker answers Windows fallback name-resolution broadcasts from LLMNR and NetBIOS Name Service, tricking hosts into connecting and sending NTLM authentication hashes; disabling these protocols mitigates it.
**Usage:** "The pentest captured hashes via LLMNR poisoning; disable LLMNR and NBT-NS by group policy."
**Related:** NTLM, man-in-the-middle attack (MITM), DNS spoofing, pass-the-hash
**Plain:** When a Windows computer can't find a name and asks the whole local network, an attacker answers "that's me" and collects login secrets.
**Simple:** Shouting "Is anyone here Sam?" in an office, and a stranger answers yes and takes the parcel.

### RTBH (remote triggered blackhole)
**Meaning:** A DDoS mitigation where an operator announces the attacked destination prefix with a BGP blackhole community, making upstream routers drop all its traffic; it protects the rest of the network but takes the target offline.
**Usage:** "Trigger RTBH for the /32 under attack so the flood stops saturating the shared uplink."
**Related:** BGP Flowspec, BGP (Border Gateway Protocol), scrubbing center, null route
**Plain:** A last-resort defence where a network tells its providers to throw away all traffic to an address under attack, sacrificing that one address to protect the rest.
**Simple:** Closing one flooded road completely so the water doesn't spread into the whole town.

### scrubbing center (DDoS scrubbing)
**Meaning:** A provider facility that receives a customer's traffic, rerouted by BGP or DNS during an attack, filters out malicious packets and forwards only clean traffic back to the origin.
**Usage:** "Divert the prefix to the scrubbing center via BGP and return clean traffic through the GRE tunnel."
**Related:** BGP Flowspec, RTBH (remote triggered blackhole), Volumetric DDoS, Anycast
**Plain:** A security company's site that receives a website's traffic during an attack, throws away the harmful part and passes on only the genuine visitors.
**Simple:** A water treatment plant: dirty river water goes in, only clean water comes out to your tap.

### SYN cookies
**Meaning:** A SYN flood defence where the server stores no state for half-open TCP connections and instead encodes connection details in the initial sequence number, rebuilding state only when a valid ACK returns.
**Usage:** "SYN cookies kicked in under the flood, so the backlog never filled and real clients still connected."
**Related:** TCP SYN Flood, TCP three-way handshake, Protocol DDoS, TCP Rate Limiting
**Plain:** A trick that lets a server answer connection requests without remembering them, so a flood of fake requests can't fill up its memory.
**Simple:** A coat check giving a ticket with your details encoded, so it needn't keep a list for people who never return.

### DoS (denial of service)
**Meaning:** Making a service slow or unavailable to real users, here from a single source, by exhausting bandwidth, connections or processing or by triggering a crash. Rate limits, timeouts, patching and blocking the source help against it.
**Usage:** "One address keeps opening connections and never finishing them, that's a plain DoS and easy to block."
**Related:** DDoS mitigation service, traffic spike vs DDoS, IP blocking limits, socket timeout
**Plain:** DoS (denial of service) means someone deliberately keeps a website or service so busy that others can't use it.
**Simple:** One person keeps calling a pizza shop and staying silent, so hungry customers only get the busy tone.

### traffic spike vs DDoS
**Meaning:** Telling a sudden rush of real visitors from a distributed attack. Real spikes usually follow an event and browse normally, while attacks tend to show odd request patterns, repeated targets or sources with no interest in the content.
**Usage:** "Check the referrers before blocking anything, this might just be the launch post going viral."
**Related:** bits, packets and requests per second, bot management (challenge page), DDoS mitigation service
**Plain:** A busy site isn't always under attack. DDoS (distributed denial of service) is a flood from many machines meant to knock it over.
**Simple:** A crowd buying concert tickets versus a crowd standing in the doorway buying nothing.

### bits, packets and requests per second
**Meaning:** The three usual ways to size attacks and traffic. Bits per second fill links, packets per second strain routers and firewalls, and requests per second exhaust web applications, so a small figure in one can still be severe in another.
**Usage:** "It's only a few hundred megabits, but the packets per second are killing the firewall."
**Related:** DDoS mitigation service, traffic spike vs DDoS, wire speed (line rate)
**Plain:** Traffic can be measured by amount of data, number of small parcels or number of questions asked. Each overwhelms something different.
**Simple:** A mail room can be swamped by one huge crate, by thousands of tiny envelopes or by letters that each need research.

### DDoS mitigation service
**Meaning:** A provider that receives your traffic, filters out attack traffic across its large network and passes on the rest. It is reached through DNS proxying or BGP route announcements.
**Usage:** "Our uplink is full before the traffic even hits the firewall, we need upstream DDoS mitigation."
**Related:** always-on vs on-demand mitigation, origin IP exposure, anycast load balancing, Cloudflare proxy (orange cloud)
**Plain:** A company stands in front of your service and throws away the fake flood of traffic, so real visitors still get through.
**Simple:** A water treatment plant takes in the whole muddy river and sends only clean water down your pipe.

### always-on vs on-demand mitigation
**Meaning:** Two ways to use attack filtering. Always-on sends all traffic through the scrubbing provider permanently, while on-demand redirects it only once an attack is detected, which saves cost or delay but leaves a gap at the start.
**Usage:** "On-demand is cheaper, but can we live with the minutes until it kicks in?"
**Related:** DDoS mitigation service, anycast load balancing, traffic spike vs DDoS
**Plain:** Either the protection filters your traffic all the time, or it is switched in only when trouble starts.
**Simple:** A guard who is always at the door, versus one you phone after the trouble has begun.

### booter (stresser service)
**Meaning:** A paid service that launches denial-of-service attacks for its customers, often posing as a load testing tool. Using one against systems without permission is illegal, and authorities have seized such sites.
**Usage:** "The log pattern looks like a cheap booter, short bursts every time our match starts."
**Related:** DoS (denial of service), DDoS mitigation service, ransom DDoS, Mirai
**Plain:** A booter is an illegal service where someone pays to have another person's connection or website flooded and knocked offline.
**Simple:** Like paying a gang to crowd a rival's shop entrance: hiring them is an offense too.

### Mirai
**Meaning:** Malware that took over badly secured IoT devices such as cameras and routers, mainly through default logins, and used them as a DDoS botnet. Its published code spawned many variants. Changing default passwords, updating firmware and closing remote access counter it.
**Usage:** "Telnet open with factory credentials is exactly how Mirai variants get in."
**Related:** DDoS mitigation service, VLAN for IoT devices (IoT segmentation), booter (stresser service)
**Plain:** Mirai is harmful software that hijacks poorly protected smart devices and makes them flood targets all together.
**Simple:** Thousands of doorbells still using the factory code get secretly taught to all ring one person's house at once.

### carpet bombing DDoS
**Meaning:** A DDoS pattern that spreads traffic across many addresses in a target's range, so no single address crosses a detection threshold even though the shared links fill up. Detection has to look at whole prefixes.
**Usage:** "Per-host alerts stayed quiet, it was carpet bombing across the entire /24."
**Related:** DDoS mitigation service, bits, packets and requests per second, IP blocking limits
**Plain:** Instead of hammering one target, the flood is spread thinly over a whole block of addresses so it is harder to notice.
**Simple:** Every house on a street gets a little too much junk mail, and together it buries the mail carrier.

### ransom DDoS
**Meaning:** Extortion where attackers threaten, sometimes after a short demonstration attack, to flood a service unless paid. The usual response is to keep records, alert the DDoS provider and authorities, and not pay.
**Usage:** "We got a ransom DDoS mail, forward it to security and switch mitigation to always-on."
**Related:** DDoS mitigation service, booter (stresser service), always-on vs on-demand mitigation
**Plain:** Criminals demand money and threaten to knock your website offline if you don't pay.
**Simple:** A caller demands cash or says a mob will block your shop door. Paying may only invite the next call.

### origin IP exposure
**Meaning:** The real address of a server behind a CDN or protection proxy becoming known, for example through old DNS records or outgoing mail, so attackers can bypass the filter. Allow only the proxy's addresses and change the exposed IP.
**Usage:** "The proxy is fine, they're hitting the origin directly, lock the firewall to the CDN ranges."
**Related:** Cloudflare proxy (orange cloud), content delivery network (CDN), DDoS mitigation service, allowlist and blocklist
**Plain:** The hidden home address of your server leaks, so people can go around the protection standing in front of it.
**Simple:** You use a post office box for privacy, but an old letterhead still shows your street address.

### bot management (challenge page)
**Meaning:** Judging whether a request comes from a person's browser or an automated client, using signals such as behavior and browser properties, then allowing, limiting, challenging or blocking it. Legitimate bots and API clients need exceptions.
**Usage:** "The mobile app gets the challenge page and can't solve it, exclude the API path."
**Related:** traffic spike vs DDoS, DDoS mitigation service, IP reputation list, IP blocking limits
**Plain:** A website checks whether a visitor is a human or a program, sometimes showing a short check before letting them in.
**Simple:** A bouncer waves regular-looking guests through and asks the odd one a quick question.

### IP blocking limits
**Meaning:** Why banning addresses often fails: attacks come from huge numbers of sources that change, some traffic has forged addresses, and many real users can share one address. Rate limits and behavior-based filtering are needed too.
**Usage:** "Stop adding IPs by hand, half of those are carrier NAT with real customers behind them."
**Related:** IP reputation list, geo-blocking (country block), bot management (challenge page), DDoS mitigation service
**Plain:** Blocking a network address helps less than expected, because attackers use many and innocent people may share the same one.
**Simple:** Banning license plates fails when troublemakers keep swapping cars and some arrive on the public bus.

### eavesdropping (packet sniffing attack)
**Meaning:** Secretly capturing network traffic to read what others send, for example on open Wi-Fi or a mirrored switch port. Encryption such as TLS or a VPN keeps contents unreadable, though addresses and timing remain visible.
**Usage:** "That tool still uses plain HTTP, anyone sniffing the network can read the login."
**Related:** on-path attacker, ARP spoofing, session hijacking (stolen session), captive portal phishing
**Plain:** Someone quietly listens in on network traffic. If it is encrypted, they see that you are talking but not what you say.
**Simple:** Reading a postcard on its way is easy. A sealed envelope still shows the address but hides the message.

### ARP spoofing
**Meaning:** Sending false ARP messages on a local network so other devices send traffic for an address, often the gateway's, to the wrong machine. Dynamic ARP inspection on managed switches and encrypted protocols defend against it.
**Usage:** "The gateway's MAC keeps flipping between two values, looks like ARP spoofing."
**Related:** on-path attacker, MAC address table (CAM table), eavesdropping (packet sniffing attack), unmanaged vs managed switch
**Plain:** ARP (address resolution protocol) is how local devices find each other. Faking its answers tricks them into sending data to an intruder.
**Simple:** Someone swaps the name plate on an office door, and the post for the manager lands on their desk.

### session hijacking (stolen session)
**Meaning:** Taking over someone's logged-in session, usually by obtaining the session cookie or token, so the service treats the intruder as that user. HTTPS, protected cookies, short lifetimes and alerts on sudden client changes limit it.
**Usage:** "The same session is active from two continents, revoke it and check how the token leaked."
**Related:** eavesdropping (packet sniffing attack), on-path attacker, replay attack, captive portal phishing
**Plain:** After you log in, the site remembers you with a secret ticket. Whoever steals that ticket can act as you.
**Simple:** Someone copies your festival wristband and walks in as you without ever buying a ticket.

### replay attack
**Meaning:** Capturing a valid message, such as an authentication request or a command, and sending it again later to repeat its effect. Nonces, timestamps with a short window and sequence numbers let the receiver reject repeats.
**Usage:** "The webhook is signed but has no timestamp, so anyone who captured one can replay it."
**Related:** on-path attacker, session hijacking (stolen session), eavesdropping (packet sniffing attack), idempotent request
**Plain:** Someone records a genuine message and sends it again so it gets accepted twice.
**Simple:** Photocopying a signed payment slip and handing it in again. A unique number on each slip stops that.

### on-path attacker
**Meaning:** An attacker positioned on the route between two parties, able to read and possibly change or block their traffic. The term is a neutral replacement for man-in-the-middle. Certificate checks and authenticated encryption expose tampering.
**Usage:** "Don't disable certificate validation, that hands any on-path attacker the whole session."
**Related:** ARP spoofing, eavesdropping (packet sniffing attack), captive portal phishing, DNS hijacking
**Plain:** Someone sits between you and the service you're talking to and can read or alter what passes.
**Simple:** A dishonest messenger who opens your letters and may rewrite them, unless they carry a seal that can't be faked.

### captive portal phishing
**Meaning:** A rogue Wi-Fi network or page that imitates a hotel or airport sign-in screen to collect passwords or card details. Warning signs include requests for email passwords or installs. Avoid entering reused credentials on such pages.
**Usage:** "A Wi-Fi login asking for your work password is captive portal phishing, close it."
**Related:** eavesdropping (packet sniffing attack), on-path attacker, DNS hijacking
**Plain:** A fake "sign in to use the Wi-Fi" page tries to get your password or payment data.
**Simple:** A fake ticket booth set up beside the real entrance, happily taking your card details.
