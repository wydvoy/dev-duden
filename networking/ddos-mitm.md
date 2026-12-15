### Volumetric DDoS
**Meaning:** Attack flooding the target with overwhelming traffic volume (bits/second) to saturate bandwidth and cripple availability.
**Usage:** "The 1 Tbps UDP flood took the ISP link offline: volumetric DDoS at scale."
**Related:** UDP flood, ICMP flood, bandwidth saturation, bits-per-second

### Protocol DDoS
**Meaning:** Attack exploiting weaknesses in network protocols (e.g., DNS amplification, NXDOMAIN exhaustion) to consume resources.
**Usage:** "The attacker used DNS amplification with a 50x multiplier: protocol-level DDoS."
**Related:** Amplification, NXDOMAIN, protocol exploit, resource exhaustion

### Application DDoS
**Meaning:** Attack targeting application-layer endpoints (HTTP/HTTPS floods, slowloris, slow post) to exhaust app resources.
**Usage:** "The HTTP GET flood keeps the connection pool saturated: application DDoS."
**Related:** Slowloris, HTTP slow read, application exhaustion, req/sec

### Botnet
**Meaning:** Network of compromised devices (bots) coordinated to launch coordinated attacks, often via C2 channels.
**Usage:** "The botnet of 100k IoT devices amplified the attack: distributed and hard to stop."
**Related:** C2, malware, zombie, herder, command-and-control

### Amplification
**Meaning:** Attack technique sending small queries with spoofed source IPs to receivers that respond with much larger packets, magnifying the traffic.
**Usage:** "DNS amplification with open resolvers gives the attacker 50x traffic multiplication."
**Related:** Smurf, NTP amplification, SSDP, spoofed source, bandwidth

### NXDOMAIN Flood
**Meaning:** Protocol DDoS sending queries for non-existent domain names, exhausting resolver resources.
**Usage:** "The NXDOMAIN flood queries random subdomains: the resolver's cache thrashes."
**Related:** Query, non-existent, resolver, cache, exhaustion

### DNS Water Torture
**Meaning:** Continuous queries for a single domain name, exhausting the authoritative server's resources.
**Usage:** "The water torture attack queries one name: the server's resources are depleted."
**Related:** Single domain, authoritative, depletion, persistent

### NTP Amplification
**Meaning:** Using public NTP servers to amplify traffic, sending small requests with spoofed source IPs.
**Usage:** "NTP amplification 20x: the attacker sends monlist requests with spoofed IPs."
**Related:** UDP, monlist, spoofed source, bandwidth, server

### SSDP Amplification
**Meaning:** Using Simple Service Discovery Protocol devices to amplify traffic, sending M-SEARCH requests with spoofed IPs.
**Usage:** "SSDP amplification 30x: the attacker sends M-SEARCH with spoofed source IP."
**Related:** UDP, M-SEARCH, spoofed source, bandwidth, devices

### CLDAP Amplification
**Meaning:** Using Connectionless LDAP (UDP 137/389) to amplify traffic, sending small requests with spoofed IPs.
**Usage:** "CLDAP amplification 55x: the attacker sends tiny requests with spoofed IPs."
**Related:** UDP, LDAP, spoofed source, bandwidth, servers

### Memcached Amplification
**Meaning:** Using misconfigured Memcached servers to amplify traffic, sending small stats requests with spoofed IPs.
**Usage:** "Memcached amplification 500x: the attacker sends a 60-byte stats request."
**Related:** UDP, stats, spoofed source, bandwidth, servers

### Botnet C2
**Meaning:** Command-and-control infrastructure used by botnet operators to coordinate attacks and manage infected devices.
**Usage:** "The botnet C2 uses HTTPS: the traffic blends with legitimate web traffic."
**Related:** Botnet, malware, coordination, management, infrastructure

### Low-and-Slow DDoS
**Meaning:** Attack sending traffic at a low rate to avoid detection while still exhausting resources over time.
**Usage:** "The low-and-slow attack keeps connections open: the server resources are exhausted gradually."
**Related:** Slow rate, evasion, resource exhaustion, detection avoidance

### Slowloris
**Meaning:** Application-layer DDoS keeping many HTTP connections open by sending partial requests, exhausting server threads.
**Usage:** "Slowloris opens connections slowly: the server's thread pool is exhausted."
**Related:** HTTP, connection, thread pool, exhaustion, application

### Slow POST
**Meaning:** Application-layer DDoS sending POST data very slowly, exhausting server resources waiting for the complete request.
**Usage:** "Slow POST sends headers slowly: the server waits for the body, exhausting workers."
**Related:** HTTP, body, workers, exhaustion, application

### HTTPS DDoS
**Meaning:** Application-layer DDoS targeting HTTPS endpoints, exploiting the cost of TLS handshake and encryption.
**Usage:** "The HTTPS DDoS forces the server to perform many expensive TLS handshakes."
**Related:** TLS, handshake, encryption, server cost, resource

### TLS Handshake Flood
**Meaning:** DDoS sending rapid TLS handshake requests, exhausting server cryptographic capacity.
**Usage:** "The handshake flood overwhelms the server: the CPU is maxed on crypto."
**Related:** CPU, crypto, handshake, exhaustion, resource

### Connection Flood
**Meaning:** DDoS opening many TCP/UDP connections without sending data, exhausting connection table resources.
**Usage:** "The connection flood fills the connection table: new legitimate connections are dropped."
**Related:** Table, entries, legitimate, dropped, new

### TCP SYN Flood
**Meaning:** Volumetric DDoS sending TCP SYN packets without completing the handshake, filling the backlog queue.
**Usage:** "The SYN flood sends packets faster than the server can ACK: the queue fills."
**Related:** SYN, handshake, backlog, queue, legitimate

### UDP Flood
**Meaning:** Volumetric DDoS sending a flood of UDP datagrams to random ports, forcing the target to send ICMP port unreachable.
**Usage:** "The UDP flood sends packets to random ports: the target responds with ICMP."
**Related:** UDP, port, ICMP, port unreachable, respond

### ICMP Flood
**Meaning:** Volumetric DDoS sending a flood of ICMP echo (ping) packets, overwhelming the target's bandwidth or processing.
**Usage:** "The ICMP flood saturates the link: the bandwidth is consumed by echo requests."
**Related:** Echo, ping, bandwidth, processing, overwhelming

### BGP Hijacking DDoS
**Meaning:** Redirecting traffic via BGP hijacking to send it through the attacker's infrastructure for DDoS amplification.
**Usage:** "The BGP hijack redirected the /24: the traffic flows through the attacker's AS."
**Related:** BGP, routing, AS, hijack, redirection

### NXDOMAIN Amplification
**Meaning:** Attack using DNS servers that respond to NXDOMAIN queries with large responses, amplifying the traffic.
**Usage:** "The NXDOMAIN response is large: the attacker spoofs the source IP."
**Related:** DNS, response, spoofed, amplification, large

### DNS Response Flood
**Meaning:** Attack flooding the target with DNS responses, even if they are legitimate, to consume bandwidth.
**Usage:** "The response flood sends large DNS replies: the link bandwidth is consumed."
**Related:** DNS, responses, bandwidth, consumption, legitimate

### DNS Query Flood
**Meaning:** Attack flooding the target with DNS queries, overwhelming the resolver's capacity to respond.
**Usage:** "The query flood sends thousands of queries per second: the resolver can't keep up."
**Related:** Queries, per second, resolver, capacity, overwhelmed

### NTP DDoS
**Meaning:** Using Network Time Protocol servers in amplification mode to flood the target with traffic.
**Usage:** "The NTP DDoS uses monlist: the attacker gets a large response with spoofed IP."
**Related:** UDP, monlist, spoofed, amplification, traffic

### SSDP DDoS
**Meaning:** Using Simple Service Discovery Protocol devices in amplification mode to flood the target.
**Usage:** "The SSDP DDoS uses M-SEARCH: the attacker gets a large response with spoofed IP."
**Related:** UDP, M-SEARCH, spoofed, amplification, traffic

### CLDAP DDoS
**Meaning:** Using Connectionless LDAP servers in amplification mode to flood the target with traffic.
**Usage:** "The CLDAP DDoS uses tiny requests: the attacker gets a large response with spoofed IP."
**Related:** UDP, LDAP, tiny requests, spoofed, amplification, traffic

### Memcached DDoS
**Meaning:** Using misconfigured Memcached servers in amplification mode to flood the target with traffic.
**Usage:** "The Memcached DDoS uses stats: the attacker gets a large response with spoofed IP."
**Related:** UDP, stats, spoofed, amplification, traffic, servers

### ARP Poisoning DDoS
**Meaning:** Using ARP spoofing to redirect traffic within a local network, enabling MITM and traffic interception.
**Usage:** "The ARP poisoning redirects the default gateway: the traffic flows through the attacker."
**Related:** MITM, gateway, local network, interception, poisoning

### ARP Flood
**Meaning:** Sending a high volume of ARP replies to associate the attacker's MAC with the gateway's IP.
**Usage:** "The ARP flood associates the attacker's MAC: all traffic passes through their machine."
**Related:** Gateway, MAC, association, traffic, pass through

### MAC Flood
**Meaning:** Sending a high volume of frames with different source MAC addresses to a switch, forcing it to flood all traffic.
**Usage:** "The MAC flood forces the switch to flood: all ports receive all frames."
**Related:** Switch, flood, frames, all ports, receive

### CAM Table Overflow
**Meaning:** Switch CAM table overflowed by MAC flood, causing the switch to behave as a hub and flood all traffic.
**Usage:** "The CAM table overflow: the switch floods all frames to all ports."
**Related:** Table, overflow, flood, all ports, behave as hub

### VLAN Hopping
**Meaning:** Technique exploiting switch misconfiguration to send traffic to an unintended VLAN, bypassing segmentation.
**Usage:** "VLAN hopping sends traffic to the default VLAN: the host is on a different VLAN than expected."
**Related:** Switch, misconfiguration, unintended, segmentation, bypass

### Double Tagging Attack
**Meaning:** VLAN hopping attack tagging a frame with two 802.1Q tags, causing the switch to strip the outer tag and deliver to the inner VLAN.
**Usage:** "Double tagging delivers the frame to the inner VLAN: the attacker receives the traffic."
**Related:** 802.1Q, two tags, outer, inner, attacker

### Switched Port Analyzer (SPAN)
**Meaning:** Port mirroring feature copying switch traffic to a monitoring port for analysis, often used by IDS/IPS.
**Usage:** "SPAN mirrors the traffic to the IDS port: the sensor sees all packets."
**Related:** Mirroring, monitoring, IDS/IPS, all packets

### MTU Blackhole
**Meaning:** Path MTU Discovery failure where packets are dropped because the DF (Don't Fragment) bit is set, causing connectivity loss.
**Usage:** "The MTU blackhole: packets are dropped and the connection fails silently."
**Related:** DF bit, fragmentation, silent, connectivity loss

### ICMP Rate Limiting
**Meaning:** Controlling the rate of ICMP messages sent by a device, preventing ICMP flood attacks.
**Usage:** "ICMP rate limiting caps the responses: the flood is throttled."
**Related:** ICMP, rate, throttle, flood, prevention

### TCP Rate Limiting
**Meaning:** Controlling the rate of TCP connections accepted by a server, preventing connection flood attacks.
**Usage:** "TCP rate limiting caps new connections: the flood is absorbed."
**Related:** Connections, cap, flood, absorption, server

### UDP Rate Limiting
**Meaning:** Controlling the rate of UDP packets processed by a device, preventing UDP flood attacks.
**Usage:** "UDP rate limiting caps the packets: the flood is mitigated."
**Related:** Packets, cap, flood, mitigation, device

### ICMP Redirect
**Meaning:** ICMP message informing a host of a better route to a destination, potentially exploited for routing manipulation.
**Usage:** "The ICMP redirect changes the route: the host sends traffic through the attacker."
**Related:** Route, manipulation, host, traffic, through

### ICMP Timestamp
**Meaning:** ICMP message returning the timestamp of the echo request, used for clock synchronization and network measurement.
**Usage:** "The ICMP timestamp returns the round-trip time: the client measures latency."
**Related:** Round-trip, latency, client, measurement, synchronization

### ICMP Echo
**Meaning:** ICMP message type 8 (echo request) and type 0 (echo reply), commonly used for ping.
**Usage:** "The ICMP echo request: the client queries the host's availability."
**Related:** Ping, request, reply, availability, host

### ICMPv6
**Meaning:** ICMP for IPv6, replacing ARP with Neighbor Discovery and providing error reporting and diagnostics.
**Usage:** "ICMPv6 Neighbor Discovery replaces ARP: the router learns the host's MAC."
**Related:** IPv6, ARP replacement, Neighbor Discovery, MAC

### ICMPv6 Router Solicitation
**Meaning:** ICMPv6 message type 32, requesting that a router send Router Advertisements.
**Usage:** "The router solicitation: the host requests the router's address."
**Related:** Router, advertisement, address, host

### ICMPv6 Router Advertisement
**Meaning:** ICMPv6 message type 33, advertising router and network configuration parameters to hosts.
**Usage:** "The router advertisement: the host learns the network prefix and settings."
**Related:** Network, prefix, settings, host

### ICMPv6 Redirect
**Meaning:** ICMPv6 message informing a host of a better first-hop IPv6 router, similar to ICMP Redirect for IPv4.
**Usage:** "The ICMPv6 redirect: the host updates the default gateway."
**Related:** First-hop, router, host, update

### Smurf Attack
**Meaning:** Classic DDoS using ICMP broadcast addresses, sending ping requests to all hosts on the subnet with spoofed source IP.
**Usage:** "The Smurf attack sends to the broadcast address: all hosts reply to the spoofed IP."
**Related:** ICMP broadcast, all hosts, spoofed IP, reply

### Fraggle Attack
**Meaning:** DDoS using UDP broadcast addresses, sending spoofed UDP packets to amplify traffic across the subnet.
**Usage:** "The Fraggle attack sends to the UDP broadcast: all hosts reply to the spoofed IP."
**Related:** UDP broadcast, all hosts, spoofed IP, reply, amplification

### Land Attack
**Meaning:** DDoS sending a TCP SYN packet with the source and destination IP set to the same victim IP, causing the system to loop.
**Usage:** "The Land attack sends SYN with equal IPs: the system loops on itself."
**Related:** SYN, equal IPs, loop, system, itself

### Teardrop Attack
**Meaning:** DDoS sending fragmented IP packets with overlapping offsets, causing the target's OS to crash when reassembling.
**Usage:** "The Teardrop attack sends overlapping fragments: the OS crashes on reassembly."
**Related:** Fragmented, offsets, reassembly, crash, OS

### Ping of Death
**Meaning:** Sending a ping packet larger than the maximum IP packet size, causing buffer overflow and system crash.
**Usage:** "The Ping of Death sends oversized packets: the target buffer overflows."
**Related:** Oversized, buffer, overflow, crash, target

### DrDoS (Distributed Reflection DDoS)
**Meaning:** DDoS attack using reflection techniques, sending requests to third-party servers with spoofed source IPs.
**Usage:** "The DrDr attack uses reflection: the third-party servers reply to the spoofed IP."
**Related:** Reflection, third-party, spoofed, amplification, traffic

### DrDoS NTP
**Meaning:** DrDoS using NTP servers in monlist mode to reflect and amplify traffic toward the target.
**Usage:** "The DrDoS NTP uses monlist: the server returns a large list with spoofed IP."
**Related:** NTP, monlist, reflect, amplify, traffic

### DrDoS DNS
**Meaning:** DrDoS using DNS servers to reflect and amplify traffic toward the target, often via EDNS or ANY queries.
**Usage:** "The DrDoS DNS uses ANY queries: the server returns large responses with spoofed IP."
**Related:** DNS, ANY, reflect, amplify, traffic, servers

### DrDoS SSDP
**Meaning:** DrDoS using SSDP devices in M-SEARCH mode to reflect and amplify traffic toward the target.
**Usage:** "The DrDoS SSDP uses M-SEARCH: the device returns a large response with spoofed IP."
**Related:** SSDP, M-SEARCH, reflect, amplify, traffic, devices

### DrDoS CLDAP
**Meaning:** DrDoS using CLDAP servers in reflected mode to amplify traffic toward the target.
**Usage:** "The DrDoS CLDAP uses tiny requests: the server returns a large response with spoofed IP."
**Related:** CLDAP, tiny requests, reflect, amplify, traffic, servers

### DrDoS Memcached
**Meaning:** DrDoS using misconfigured Memcached servers in reflected mode to amplify traffic toward the target.
**Usage:** "The DrDoS Memcached uses stats: the server returns a large response with spoofed IP."
**Related:** Memcached, stats, reflect, amplify, traffic, servers

---
(continues on next page)