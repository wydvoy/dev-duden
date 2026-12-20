### BGP (Border Gateway Protocol)
**Meaning:** Exterior gateway protocol that exchanges routing information between autonomous systems on the internet.
**Usage:** "BGP is the protocol that makes the internet route between ASes."
**Related:** ASN, path attributes, route reflection, confederation
**Plain:** The protocol large networks, such as internet providers, use to tell each other which addresses they can reach. This is how traffic finds its way between separate networks across the internet.
**Simple:** Neighboring countries' post offices share lists of which towns they deliver to, so a letter can cross several borders to reach anyone.

### ASN (Autonomous System Number)
**Meaning:** Unique identifier for a network or organization under single administration, used in BGP routing.
**Usage:** "Our ASN is 64512: we announce our prefixes to upstreams."
**Related:** BGP, autonomous system, IGP, routing
**Plain:** A unique number given to a network run by one organization. Other networks use it to know who owns which addresses when sharing routes.
**Simple:** Every bus company in a country has its own company number, so stations know which company runs each route.

### IXP (Internet Exchange Point)
**Meaning:** Physical infrastructure where multiple networks exchange traffic via BGP, reducing transit costs and improving routing efficiency.
**Usage:** "The NYC IXP provides 100Gbps of peering capacity for local traffic exchange."
**Related:** Peering, settlement-free, interconnection, L2 switch
**Plain:** A physical building where many networks plug into shared equipment to swap traffic directly. This avoids paying another provider to carry it and often shortens the path.
**Simple:** A farmers' market where growers trade produce face to face instead of shipping through a far-away warehouse.

### Peering
**Meaning:** Bilateral agreement between networks to exchange traffic directly, often at IXPs, without paying for transit.
**Usage:** "We established peering with the content provider at the LA IXP."
**Related:** Settlement-free, IXP, transit, peering policy
**Plain:** Two networks agree to pass traffic straight to each other, often at an exchange point, instead of paying a third provider to carry it.
**Simple:** Two neighbors share one fence gate so they can visit each other directly, instead of walking around the block.

### OSPF (Open Shortest Path First)
**Meaning:** Interior gateway protocol using link-state advertising to calculate shortest-path tree within an autonomous system.
**Usage:** "OSPF area 0 is the backbone: all other areas connect to it."
**Related:** Dijkstra, SPF, area, link-state
**Plain:** Routers inside one organization's network share details about their links with each other. Each router builds a full map and works out the shortest paths to every destination.
**Simple:** Every taxi driver in a town shares which roads are open, so each one can work out the fastest route on the same map.

### IS-IS (Integrated Intermediate System-to-Intermediate System)
**Meaning:** Link-state interior gateway protocol originally designed for IP, widely used in large ISP and enterprise networks.
**Usage:** "IS-IS floods LSPs across the backbone: it scales to service provider networks."
**Related:** CLNS, LSP, area, level 1/level 2
**Plain:** A routing protocol where routers in one network share details about their links so each builds a full map. Large internet providers commonly use it.
**Simple:** All the bus depots in a huge city share which streets they serve, so every depot holds the same full map.

### VLAN (Virtual LAN)
**Meaning:** Logical grouping of devices on the same switch as if they were on separate physical networks, isolated at Layer 2.
**Usage:** "Put the VoIP phones on VLAN 10: separate from the data VLAN."
**Related:** 802.1Q, tagging, broadcast domain, segmentation
**Plain:** Devices plugged into the same switch are split into separate groups that behave like separate networks. Devices in different groups can't talk directly.
**Simple:** One office floor uses colored desk zones: the blue team and green team sit in the same room but share separate private chats.

### STP (Spanning Tree Protocol)
**Meaning:** Layer 2 protocol that prevents bridge loops by blocking redundant paths and creating a spanning tree.
**Usage:** "STP reconverged in 30 seconds after the link failure."
**Related:** Root bridge, port cost, blocking, forwarding
**Plain:** Switches connected in a loop could pass data around forever. This protocol finds extra links and switches them off, leaving one path, and turns one back on if the active link fails.
**Simple:** In a maze of hallways, some doors are locked so you can't walk in circles. If one hallway closes, a locked door opens.

### Route Table
**Meaning:** Data structure on a router or host listing the next-hop or exit interface for each destination network.
**Usage:** "The main route table sends 0.0.0.0/0 to the default gateway."
**Related:** Kernel routing, gateway, interface, metric
**Plain:** A list kept by a router or computer that says, for each destination network, where to send traffic next. Anything not listed goes to a default route.
**Simple:** A train station board shows which platform each destination leaves from, with "all other trips: platform 1" at the bottom.

### VRF (Virtual Routing and Forwarding)
**Meaning:** Independent routing table instance, allowing overlapping IP domains within a single device.
**Usage:** "The customer VRF isolates the tenant's routes from the global table."
**Related:** VRF-lite, MPLS VPN, isolation, route distinguisher
**Plain:** One router keeps several separate route lists, each working on its own. Different customers can even use the same addresses without clashing.
**Simple:** One apartment building has two "Flat 5"s in different wings, and each wing's mailroom delivers only to its own flats.

### Anycast
**Meaning:** Addressing scheme where multiple nodes share the same IP address, traffic routed to the nearest or best node.
**Usage:** "Anycast DNS delivers the query to the geographically closest replica."
**Related:** Unicast, multicast, anycast routing, anycast prefix
**Plain:** Several servers in different places share the same address. The network delivers each request to whichever one is nearest or best by its routing rules.
**Simple:** You call a pizza chain's single number and get connected to the branch closest to your home.

### MPLS (Multiprotocol Label Switching)
**Meaning:** Packet-forwarding technique using short labels instead of long network addresses to speed up transit.
**Usage:** "MPLS TE tunnels route traffic around congestion: fast reroute in under 50ms."
**Related:** Label, LSP, tag swap, RSVP-TE
**Plain:** Routers forward data using short labels attached to it instead of reading the full destination address each time, making forwarding along set paths quick.
**Simple:** Luggage gets a short airport code tag at check-in, so baggage handlers just read the tag instead of the full address.

### SDN (Software-Defined Networking)
**Meaning:** Network control plane separated from the data plane, programmatically configuring forwarding behavior.
**Usage:** "The SDN controller pushes flow rules to the switches: policy-based routing."
**Related:** Controller, southbound API, OpenFlow, orchestration
**Plain:** A central program decides how traffic should flow and sends instructions to the switches, which just carry them out. Deciding and forwarding are split apart.
**Simple:** A traffic control center sets every light in the city from one room, while the lights simply follow its orders.

### LSP (Label-Switched Path)
**Meaning:** Virtual path through an MPLS network, labeled packets forwarded based on the label swapping operation.
**Usage:** "The LSP carries the customer's traffic through the MPLS core: hop-by-hop forwarding."
**Related:** MPLS, label, swap, core
**Plain:** A set path through a label-based network. At each router, the label on the data is swapped for a new one that tells the next router where to send it.
**Simple:** A relay race route where each runner hands the baton to the next with a fresh note saying where to run.

### Tag Swap
**Meaning:** MPLS operation where the incoming label is replaced with an outgoing label at each LSR.
**Usage:** "The LSR performs a tag swap: the outgoing label directs the packet to the next hop."
**Related:** LSR, label, incoming, forwarding
**Plain:** In a label-based network, each router replaces the incoming label on a piece of data with a new outgoing label before passing it on.
**Simple:** At each checkpoint in a scavenger hunt, you hand in your card and get a new one pointing to the next stop.

### FEC (Forwarding Equivalence Class)
**Meaning:** Group of packets that are forwarded similarly through the MPLS network, often based on destination.
**Usage:** "The FEC determines the label: packets with the same destination share the FEC."
**Related:** Label, MPLS, destination, classification
**Plain:** A group of data pieces that will all be treated the same way and sent along the same path, often because they share a destination. The group decides which label they get.
**Simple:** All parcels headed for the same city go in the same colored bin and leave on the same truck.

### Pseudo-wire
**Meaning:** Emulation of a wired connection (Ethernet, TDM) over a packet-switched network using MPLS.
**Usage:** "The pseudo-wire emulates the leased line: site-to-site emulation over IP."
**Related:** Emulation, emulated service, MPLS, Ethernet
**Plain:** A shared data network imitates a direct cable between two places. Traffic goes in one end and comes out the other as if a real wire connected them.
**Simple:** Two offices send data through a shared internet line, yet it behaves like one private cable: whatever enters one end comes out the other.

### VPLS (Virtual Private LAN Service)
**Meaning:** MPLS-based service that emulates a LAN across a service provider network, connecting multiple sites.
**Usage:** "VPLS connects the branch offices as if they were on the same local network."
**Related:** Ethernet, multipoint, MPLS, site connection
**Plain:** A provider service that joins several distant sites so their devices act as if they were plugged into one local network together.
**Simple:** Three branch offices in different cities print to each other's printers as if everyone sat in the same room.

### VLL (Virtual Leased Line)
**Meaning:** Point-to-point MPLS service emulating a leased line between two sites.
**Usage:** "VLL provides a deterministic, emulated point-to-point link over the provider network."
**Related:** Point-to-point, MPLS, leased line, emulation
**Plain:** A provider service that imitates a private cable between exactly two sites, carried over the provider's shared network.
**Simple:** Two friends in different cities get a pretend direct phone line: pick up and you're always connected to only each other.

### BGP Route Reflector
**Meaning:** Router that reduces the number of BGP peerings in a large AS by reflecting routes to client routers.
**Usage:** "The route reflector eliminates full mesh: clients learn routes from the reflector."
**Related:** AS, mesh, client, scoping
**Plain:** Normally every router in a large network must connect to every other to share routes. A route reflector collects routes and passes them on, so each router only connects to it.
**Simple:** Instead of every classmate texting every other classmate, they all text the class rep, who forwards each message to everyone.

### Confederations
**Meaning:** BGP scalability technique dividing a large AS into smaller sub-ASs, reducing iBGP mesh complexity.
**Usage:** "The AS is divided into confederations: internal routes stay within the group."
**Related:** iBGP, sub-AS, hierarchy, scalability
**Plain:** A large network is split into smaller sub-networks that look like one from outside. Routers only need full connections within their own group, cutting the number of connections needed.
**Simple:** A huge school splits into houses. Students organize within their house, but outsiders still see one school.

### Route Dampening
**Meaning:** BGP mechanism that suppresses flapping routes, assigning a penalty that decays over time.
**Usage:** "Route dampening suppresses the flapping prefix: the penalty decays."
**Related:** Penalty, history, history state, convergence
**Plain:** When a route keeps appearing and disappearing, routers give it penalty points and stop using it. The points fade over time, and the route returns once it stays steady.
**Simple:** A friend who keeps cancelling plans stops getting invites for a while, until they've been reliable again.

### MED (Multi-Exit Discriminator)
**Meaning:** BGP attribute sent from one AS to another, indicating the preferred entry point into the AS.
**Usage:** "The MED value influences the incoming path: lower is preferred."
**Related:** Incoming path, exit, attribute, preference
**Plain:** A value one network attaches to its routes to tell a neighboring network which of several connection points it would prefer traffic to arrive through. Lower values are preferred.
**Simple:** A shop with two entrances puts a sign at the bus stop: "Please use the side door."

### LOCAL_PREF
**Meaning:** BGP attribute indicating the preferred exit point within an AS, set locally and propagated to iBGP peers.
**Usage:** "The LOCAL_PREF is 100: the outbound path is preferred."
**Related:** Outbound path, attribute, weight, internal
**Plain:** A value set inside one network to choose which way its traffic should leave when there are several exits. All routers in that network share it, and higher is preferred.
**Simple:** A company tells all its drivers, "Always leave the city by the north bridge," even though other bridges exist.

### BGP Prefix
**Meaning:** IP network prefix (e.g., 10.0.0.0/8) advertised in BGP, carrying routing information.
**Usage:** "The /8 prefix is advertised with AS path and MED: the upstreams receive it."
**Related:** Network, advertisement, attribute, AS path
**Plain:** A block of network addresses that a network announces to others, meaning "you can reach these addresses through me," along with route details.
**Simple:** A delivery company announces, "We deliver to every house whose postcode starts with 10."

### BGP Withdraw
**Meaning:** BGP message that removes a previously advertised prefix from the table, indicating it's no longer available.
**Usage:** "The withdraw message removes the prefix: the route is withdrawn from peers."
**Related:** Withdraw, advertisement, removal, unreachable
**Plain:** A message telling neighboring networks that a block of addresses announced earlier can no longer be reached this way, so they should drop that route.
**Simple:** A shop that announced "We deliver downtown" posts an update: "Sorry, no more downtown deliveries."

### BGP Attribute
**Meaning:** Path parameter carried in BGP UPDATE messages, influencing route selection and policy.
**Usage:** "The attributes include NEXT_HOP, MED, LOCAL_PREF, and AS PATH."
**Related:** UPDATE, path, selection, policy
**Plain:** Extra details attached to each route that networks share, such as the next stop and the path taken. Routers use them to decide which route to pick and which rules to apply.
**Simple:** A flight listing shows stops, airline, and price, so you can choose which flight to book.

### BGP Decision Process
**Meaning:** Ordered steps BGP uses to select the best route from multiple candidates, based on attributes.
**Usage:** "The decision process walks the attributes: LOCAL_PREF first, then AS PATH."
**Related:** Selection, attributes, best path, comparison
**Plain:** When a router learns several routes to the same place, it compares their details in a fixed order of checks. The first check that separates them decides the best route.
**Simple:** Picking a flight: cheapest first; if tied, fewest stops; if still tied, earliest departure.

### BGP Route Server
**Meaning:** Scalable iBGP design where routers communicate with a route server, avoiding full mesh requirements.
**Usage:** "The route server collects all routes: spokes connect to the reflector, not each other."
**Related:** iBGP, mesh, reflector, scalable
**Plain:** Instead of every network connecting to every other, each connects to one route server that collects routes and hands them out. This is common at internet exchange points.
**Simple:** At a farmers' market, every stall gives its price list to the front desk, which hands out a combined list to everyone.

### BGP Default Free Zone
**Meaning:** Conceptual area of the internet where BGP routing is fully consistent and no default-free routing exists.
**Usage:** "The DFZ is the backbone of the internet: every prefix has a known route."
**Related:** Internet, routing, consistency, global table
**Plain:** The set of internet backbone routers that hold a full list of routes to every address and never rely on a catch-all default route.
**Simple:** A taxi driver who knows every street in the city by heart, never saying "I'll just head downtown and ask."

### IRDP (Internet Router Discovery Protocol)
**Meaning:** ICMP-based protocol allowing routers to discover each other on a local network, obsolete replaced by ND in IPv6.
**Usage:** "IRDP was used for router discovery: superseded by NDP in IPv6."
**Related:** ICMP, router, discovery, obsolete
**Plain:** An old method where routers announce themselves on a local network so devices can find a router to send traffic through. In IPv6, a newer method replaced it.
**Simple:** In a new building, the elevator rings a bell on each floor, so people learn where it is without asking.

### RD (Route Distinguisher)
**Meaning:** MPLS-VPN identifier prepending to a route to distinguish overlapping VPNv4 addresses.
**Usage:** "The RD separates the customer's routes: different VPNs can share the same prefix."
**Related:** VPNv4, overlap, distinguish, import/export
**Plain:** A provider adds a unique prefix to each customer's routes so identical addresses from different customers don't get confused.
**Simple:** Two customers both have "Flat 5" addresses, so the courier writes "Building A" or "Building B" in front of each.

### RT (Route Target)
**Meaning:** BGP extended community used to import and export routes between VRFs in MPLS VPNs.
**Usage:** "The RT 65000:1 imports the route: the VRF accepts the prefix."
**Related:** VRF, import, export, extended community
**Plain:** A tag on routes in a provider's private networks that decides which customer route lists accept them (import) and which routes get shared (export).
**Simple:** Club flyers carry a colored dot, and each club's noticeboard only pins up flyers with its own color.

### BGP Large Community
**Meaning:** 32-bit BGP extended community used for wide-scale policy routing, often across multiple ASes.
**Usage:** "The large community 12345:67890:999 marks the route for marketing policy."
**Related:** Extended community, policy, 32-bit, wide-scale
**Plain:** A larger tag that networks attach to routes to signal rules, like where to share them. It has room for longer network numbers, so it works across many networks.
**Simple:** A parcel gets a sticker with three numbers: company, rule code, and note, so every courier along the way knows how to handle it.

### BGP ALG (Address Family Legacy Gateway)
**Meaning:** NOT a standard term: this appears to be a confusion with ALG (Application Layer Gateway) in NAT contexts.
**Usage:** N/A: clarify BGP uses Address Families (IPv4/IPv6), not ALG.
**Related:** Address Family, IPv4, IPv6, BGP

### BGP PIC (Prefix Independent Convergence)
**Meaning:** Fast reroute technique that pre-computes a backup path independent of the primary prefix, enabling sub-50ms convergence.
**Usage:** "PIC enables sub-50ms failover: the backup path is pre-computed."
**Related:** Reroute, backup, convergence, LFA
**Plain:** Routers work out a backup path ahead of time, so when the main path fails they switch over quickly, no matter how many destinations use that path.
**Simple:** A delivery driver already knows a detour before the main road closes, so every delivery switches route at once.

### LFA (Loop-Free Alternate)
**Meaning:** Fast reroute technique computing a backup next-hop that avoids loops, used when the primary link fails.
**Usage:** "LFA provides a backup next-hop: traffic switches without recomputing the full route."
**Related:** Reroute, backup, convergence, loop-free
**Plain:** A router picks a backup next stop in advance that won't send traffic back around in a circle. If the main link fails, it switches straight to that backup.
**Simple:** A cyclist knows a side street that still leads home, so when the main road is blocked, they turn there without going in circles.

### BGP SIP (Stateful Inter-Port)
**Meaning:** NOT a standard BGP term: appears to be a confusion with SIP (Session Initiation Protocol) in VoIP contexts.
**Usage:** N/A: BGP is a routing protocol, not a signaling protocol.
**Related:** SIP, VoIP, signaling, BGP routing

### BPC (BGP PIC Default-free)
**Meaning:** NOT a standard acronym in BGP: PIC and DFZ are separate concepts; this combination is non-standard.
**Usage:** N/A: avoid this non-standard term combination.
**Related:** BGP, PIC, DFZ, separate concepts

---
(continues on next page)

### ARP (Address Resolution Protocol)
**Meaning:** The protocol a host uses on a local IPv4 network to find the MAC address for a given IP address by broadcasting a request. Answers are cached in the ARP table; IPv6 uses Neighbor Discovery instead.
**Usage:** "The gateway's MAC changed but hosts still had the old entry in their ARP cache."
**Related:** MAC address, IPv4, broadcast, Neighbor Discovery
**Plain:** A way for devices on the same local network to find each other's hardware address when they only know the internet (IP) address.
**Simple:** Shouting "Who here is Sam?" in a room, and Sam waving back so you know where to walk.

### default gateway
**Meaning:** The router a host sends packets to when the destination is not on its own local subnet. It is configured manually or by DHCP and usually corresponds to the host's default route.
**Usage:** "The container can reach its neighbors but nothing outside because its default gateway is wrong."
**Related:** default route, router, subnet mask, DHCP
**Plain:** The device your computer sends traffic to when the destination is outside your home or office network, usually the router.
**Simple:** For any letter not addressed to your own street, you drop it at the post office and let them handle it.

### default route (0.0.0.0/0, ::/0)
**Meaning:** The routing table entry matching every destination, written 0.0.0.0/0 for IPv4 or ::/0 for IPv6. Because it is the least specific prefix, it is used only when no other route matches.
**Usage:** "The private subnet's default route points at the NAT gateway."
**Related:** default gateway, longest prefix match, routing table, static route
**Plain:** The catch-all rule in a routing list: "if nothing else matches, send it this way".
**Simple:** A sorting office has bins for known towns, plus one bin labelled "everything else".

### DHCP (Dynamic Host Configuration Protocol)
**Meaning:** A protocol that automatically gives devices an IP address, subnet mask, default gateway and DNS servers when they join a network. Addresses are leased for a limited time through a discover, offer, request, acknowledge exchange.
**Usage:** "The new nodes got no address because the DHCP pool for that VLAN is exhausted."
**Related:** IP address, default gateway, lease, subnet mask
**Plain:** A service that hands out network settings, like an internet address, to devices automatically when they connect, so nobody has to type them in.
**Simple:** A hotel front desk handing each arriving guest a room key for the length of their stay.

### Ethernet (IEEE 802.3)
**Meaning:** The dominant family of wired local-network technologies, defined by IEEE 802.3, that sends data in frames addressed by MAC addresses over copper or fibre at speeds from 10 Mbit/s to hundreds of Gbit/s.
**Usage:** "Plug the test rig into Ethernet; Wi-Fi jitter is skewing the latency numbers."
**Related:** MAC address, switch, frame, LAN
**Plain:** The standard way of connecting computers with network cables in homes, offices and data centres.
**Simple:** The cable that plugs into the back of your router or laptop to give a steady connection.

### frame vs packet vs segment (PDU)
**Meaning:** Names for the protocol data unit at different layers: a frame at the link layer (Ethernet), a packet at the network layer (IP), and a segment at the transport layer (TCP; UDP's is usually called a datagram). Each wraps the one above.
**Usage:** "The TCP segment fits, but with the tunnel headers the frame exceeds the MTU."
**Related:** OSI model, encapsulation, MTU, TCP/IP model
**Plain:** Different names for a chunk of data depending on which part of the networking system is handling it. Each layer wraps the previous one in its own envelope.
**Simple:** A letter (segment) goes in an addressed envelope (packet), which goes in a delivery van's crate (frame).

### IP address
**Meaning:** A numeric address that identifies a network interface on an IP network, used to route packets to it. IPv4 addresses are 32 bits (192.0.2.10) and IPv6 addresses are 128 bits (2001:db8::1).
**Usage:** "The service listens on the pod's IP address, not on localhost."
**Related:** IPv4, IPv6, subnet mask, DNS
**Plain:** The number that identifies a device on a network so data can find it, like a postal address for computers.
**Simple:** A house number on a street, so the postman knows exactly which door gets the letter.

### IPv4 (Internet Protocol version 4)
**Meaning:** The fourth version of the Internet Protocol, using 32-bit addresses written as four decimal numbers (203.0.113.7). Its roughly 4.3 billion addresses ran out, which led to widespread NAT and to IPv6.
**Usage:** "We're IPv4-only in that region, so clients there go through the NAT gateway."
**Related:** IPv6, IP address, NAT, private IP address
**Plain:** The original and still most common format for internet addresses, four numbers separated by dots. There aren't enough of them anymore, so they are often shared.
**Simple:** Old phone numbers with too few digits: the region ran out, so offices share one number with extensions.

### IPv6 (Internet Protocol version 6)
**Meaning:** The successor to IPv4 with 128-bit addresses written in hexadecimal groups (2001:db8::1), giving enough addresses that NAT is not needed. It also uses Neighbor Discovery instead of ARP and supports address autoconfiguration.
**Usage:** "The load balancer is dual-stack, so it needs both an A and an AAAA record."
**Related:** IPv4, AAAA record, IP address, Neighbor Discovery
**Plain:** The newer format for internet addresses. They are much longer, so there are enough for every device to have its own.
**Simple:** Switching from short phone numbers to very long ones so every person, gadget and lamp could have one.

### LAN / WAN (local area network, wide area network)
**Meaning:** A LAN connects devices within a limited area such as a home, office or data centre hall, usually via Ethernet and Wi-Fi. A WAN connects networks across cities or countries, typically over leased lines, MPLS or the internet.
**Usage:** "The office LAN is fine; the slowness is on the WAN link to headquarters."
**Related:** Ethernet, router, VPN, MPLS
**Plain:** A LAN is a network in one building, like your home Wi-Fi. A WAN links networks far apart, like offices in different cities.
**Simple:** LAN: the intercom in your house. WAN: the phone line connecting your house to your cousin's in another country.

### longest prefix match
**Meaning:** The rule routers use to pick a route: among all routing table entries that match a destination address, the one with the longest (most specific) prefix wins. A /24 route beats a /16, which beats the default route.
**Usage:** "Traffic went over the VPN because the /24 we pushed wins on longest prefix match."
**Related:** routing table, default route, CIDR, next hop
**Plain:** When several routing rules fit an address, the router uses the most specific one.
**Simple:** Mail for "12 Oak Street, Springfield" goes to the Oak Street carrier, not just to the Springfield bin.

### loopback (localhost, 127.0.0.1, ::1)
**Meaning:** A virtual network interface that sends traffic back to the same machine, addressed as 127.0.0.1 (all of 127.0.0.0/8) or ::1 and usually named localhost. Services bound only to loopback are unreachable from other hosts.
**Usage:** "It works locally because the API binds to 127.0.0.1; bind to 0.0.0.0 so the container port is reachable."
**Related:** IP address, hosts file, network interface, port
**Plain:** A special address that always means "this same computer". Programs use it to talk to each other on one machine.
**Simple:** Writing a note to yourself and dropping it in your own letterbox.

### MAC address (hardware address)
**Meaning:** A 48-bit identifier assigned to a network interface, written as six hex pairs (00:1a:2b:3c:4d:5e), used to deliver frames on the local link. It is not routed beyond the local network and can be randomised for privacy.
**Usage:** "Phones now randomise their MAC address per network, so don't use it as a device ID."
**Related:** ARP, Ethernet, switch, IP address
**Plain:** An ID number tied to a device's network hardware, used to deliver data between devices on the same local network.
**Simple:** The serial number stamped on a laptop: useful inside the office to find it, meaningless as an address abroad.

### next hop
**Meaning:** The neighbouring router, or the directly attached interface, that a router forwards a packet to on the way to its destination. Routing tables pair each prefix with a next hop.
**Usage:** "The route is there, but its next hop is an interface that's down."
**Related:** routing table, router, default gateway, traceroute
**Plain:** The next stop a piece of network traffic is sent to on its journey. Each router only decides the next step, not the whole path.
**Simple:** Asking directions and only being told "go to the next village and ask there".

### OSI model (Open Systems Interconnection, 7 layers)
**Meaning:** A conceptual reference model dividing networking into seven layers: physical, data link, network, transport, session, presentation and application. Real protocols follow TCP/IP more closely, but the layer numbers (L2, L4, L7) are common shorthand.
**Usage:** "That's an L7 load balancer, so it can route on the URL path, not just the port."
**Related:** TCP/IP model, frame vs packet vs segment, load balancer, encapsulation
**Plain:** A teaching diagram that splits networking into seven stacked layers, from cables at the bottom to apps at the top. People use the layer numbers as shorthand.
**Simple:** Like a parcel service split into jobs: packer, labeller, sorter, driver, each needing only to understand its own step.

### private IP address (RFC 1918)
**Meaning:** IPv4 ranges reserved for internal networks and not routed on the public internet: 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. Hosts using them reach the internet through NAT.
**Usage:** "Pick a VPC range that doesn't overlap the office's private IP ranges or the VPN routes will clash."
**Related:** public IP address, NAT, subnet, IPv4
**Plain:** Addresses meant only for use inside a home or company network. They can be reused by everyone because they never appear on the public internet.
**Simple:** Room numbers in a hotel: every hotel has a room 101, which only means something inside that building.

### public IP address
**Meaning:** An IP address that is globally unique and routable on the internet, assigned by a provider or cloud platform. Hosts behind NAT share one or a few public addresses.
**Usage:** "Allowlist the NAT gateway's public IP address on the partner's firewall."
**Related:** private IP address, NAT, IPv4, elastic IP
**Plain:** An internet address that is unique worldwide and reachable from anywhere on the internet.
**Simple:** A building's street address that any courier can find, unlike the room numbers inside.

### router
**Meaning:** A layer-3 device that forwards packets between different networks by looking up each destination address in its routing table. Home routers usually also do NAT, DHCP and Wi-Fi.
**Usage:** "Packets reach the router but it has no route back to the VPN subnet."
**Related:** switch, routing table, default gateway, next hop
**Plain:** A device that connects different networks and decides which way to send each piece of data so it reaches the right place.
**Simple:** A road junction signpost operator, sending each car down the correct road for its destination.

### static route
**Meaning:** A routing table entry configured by hand instead of learned through a dynamic routing protocol such as BGP or OSPF. It is simple and predictable but does not adapt when links fail.
**Usage:** "Add a static route for 10.20.0.0/16 via the VPN gateway."
**Related:** routing table, default route, BGP, next hop
**Plain:** A traffic direction rule typed in by a person, which stays fixed instead of updating automatically.
**Simple:** A permanent road sign versus a satnav that reroutes around traffic jams.

### subnet mask (netmask, prefix length)
**Meaning:** A bitmask, or its CIDR prefix length, that splits an IP address into the network part and the host part. 255.255.255.0, written /24, means the first 24 bits identify the network.
**Usage:** "With a /26 subnet mask you only get 62 usable hosts."
**Related:** subnet, CIDR, IP address, default gateway
**Plain:** A setting that tells a device which part of an address is the network and which part is the individual device.
**Simple:** In a phone number, the area code tells you the region; the rest picks the house.

### switch (network switch)
**Meaning:** A layer-2 device that connects devices on a LAN and forwards each Ethernet frame only to the port where the destination MAC address was learned. Managed switches add VLANs, link aggregation and monitoring.
**Usage:** "All the racks hang off one top-of-rack switch, so that's our single point of failure."
**Related:** router, MAC address, VLAN, Ethernet
**Plain:** A box with many network sockets that links the computers in one place and passes each message only to the device it is meant for.
**Simple:** An office mailroom that puts each envelope directly in the right person's pigeonhole.

### TCP/IP model (Internet protocol suite)
**Meaning:** The layered model the internet actually uses: link, internet (IP), transport (TCP, UDP) and application layers. It is simpler than the OSI model and is named after its two core protocols.
**Usage:** "In TCP/IP model terms, TLS sits between transport and application."
**Related:** OSI model, TCP, IP address, UDP
**Plain:** The set of rules the internet runs on, organised in four layers from the physical connection up to apps like the web.
**Simple:** Postal service layers: roads, sorting by address, guaranteed delivery, and finally the letter you actually read.

### trunk port vs access port
**Meaning:** An access port carries traffic for one VLAN without tags, for end devices. A trunk port carries many VLANs over one link, marking each frame with an 802.1Q tag, typically between switches, routers or hypervisors.
**Usage:** "The hypervisor uplink must be a trunk port, or only the native VLAN gets through."
**Related:** VLAN, switch, 802.1Q, Ethernet
**Plain:** An access port connects one device to one network section. A trunk port carries several separate network sections over one cable, with labels.
**Simple:** One door to a single room, versus a shared corridor where visitors wear coloured badges for different departments.

### unicast / broadcast / multicast
**Meaning:** Delivery modes: unicast sends to one receiver, broadcast to every host on the local segment, and multicast to the group of hosts that subscribed to a group address. IPv6 drops broadcast in favour of multicast.
**Usage:** "Service discovery uses multicast, which the cloud network won't forward."
**Related:** ARP, IP address, anycast, multicast streaming
**Plain:** Three ways of sending: to one device, to every device nearby, or only to the devices that asked to receive it.
**Simple:** A phone call, a loudspeaker announcement, and a group chat only members receive.
