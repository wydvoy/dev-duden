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
**Meaning:** The part of the internet made up of networks whose routers hold the full global routing table and need no default route. The size of that table is a common measure of the internet's growth.
**Usage:** "Our edge routers sit in the default free zone, so they need memory for the full table."
**Related:** BGP, full table, IP transit, default route
**Plain:** The set of internet backbone routers that hold a full list of routes to every address and never rely on a catch-all default route.
**Simple:** A taxi driver who knows every street in the city by heart, never saying "I'll just head downtown and ask."

### IRDP (Internet Router Discovery Protocol)
**Meaning:** An old ICMP extension with which hosts find a router on their local network by listening to its advertisements or asking for them. DHCP made it largely obsolete in IPv4, and in IPv6 router advertisements do this job.
**Usage:** "Turn IRDP off on that interface, all our hosts get their gateway from DHCP."
**Related:** ICMP, default gateway, DHCP, ICMPv6 Router Advertisement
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

### administrative distance
**Meaning:** A router's ranking of how trustworthy each source of routes is, used when two sources offer the same prefix: lower wins, for example connected 0, static 1, eBGP 20, OSPF 110, RIP 120. Metrics only compare routes within one protocol.
**Usage:** "The static route wins over OSPF because of its lower administrative distance."
**Related:** routing metric, routing table, OSPF (Open Shortest Path First), static route
**Plain:** A trust score routers use when different sources suggest a path to the same place. The source with the lowest score is believed.
**Simple:** When a friend and a paper map disagree, you trust the satnav first, the map second, the friend last.

### AS path (BGP AS_PATH)
**Meaning:** The BGP attribute listing the autonomous systems a route has passed through. It prevents loops, since a router rejects routes containing its own AS number, and shorter paths are generally preferred; operators prepend their AS to make a path look longer.
**Usage:** "We prepended our AS three times on the backup link so inbound traffic prefers the primary."
**Related:** BGP (Border Gateway Protocol), autonomous system (AS), BGP community, eBGP vs iBGP
**Plain:** The list of networks a route announcement has travelled through on the internet. Routers use it to avoid loops and usually prefer shorter lists.
**Simple:** A parcel's tracking history lists each depot it passed; you'd pick the route with fewer depots.

### BGP community
**Meaning:** A tag attached to BGP routes that signals policy to other routers, such as do-not-export, blackhole this prefix or set local preference. Standard communities are two 16-bit values; large communities fit 32-bit AS numbers.
**Usage:** "Tag the prefix with the provider's blackhole community to drop the DDoS upstream."
**Related:** BGP (Border Gateway Protocol), AS path (BGP AS_PATH), route map, blackholing
**Plain:** A label attached to internet route announcements that tells other networks how to treat them, for example "don't pass this on".
**Simple:** A sticker on a parcel saying "do not forward" or "deliver by hand" that every depot respects.

### BGP hijack / route leak
**Meaning:** Two BGP failures: a hijack is announcing address space you do not own, by mistake or malice, so traffic goes to you; a route leak is passing on routes in violation of policy, for example re-announcing one provider's routes to another, pulling traffic through the wrong network.
**Usage:** "The outage was a route leak: a small ISP re-announced a full table to its upstream."
**Related:** RPKI / ROV (route origin validation), BGP (Border Gateway Protocol), AS path (BGP AS_PATH), BGP Hijacking DDoS
**Plain:** Mistakes or attacks where an internet network claims addresses it doesn't own, or passes on routes it shouldn't, so traffic gets lost or sent through the wrong place.
**Simple:** A shop wrongly lists your address as its own, so the post office sends your mail there.

### broadcast domain / collision domain
**Meaning:** A broadcast domain is the set of hosts that receive each other's layer 2 broadcasts, bounded by routers or VLANs; a collision domain is a shared medium where simultaneous transmissions collide, which full-duplex switch ports eliminated.
**Usage:** "Splitting the flat network into VLANs shrinks each broadcast domain and cuts the ARP noise."
**Related:** VLAN, unicast / broadcast / multicast, switch, ARP
**Plain:** A broadcast domain is the group of devices that all hear a message shouted to everyone; a collision domain is a group sharing one line where talking at once garbles both.
**Simple:** Everyone in one room hears an announcement; on an old party line, two callers speaking together drown each other out.

### CGNAT (carrier-grade NAT)
**Meaning:** Large-scale NAT run by an ISP so many customers share a pool of public IPv4 addresses, often using the 100.64.0.0/10 range internally. It breaks inbound connections and port forwarding, and complicates abuse tracking.
**Usage:** "Port forwarding can't work here; the customer is behind CGNAT with a 100.64 address."
**Related:** NAT (Network Address Translation), IPv4 exhaustion, NAT traversal, dual stack
**Plain:** When an internet provider makes many homes share the same public internet address, because addresses have run out. It stops others from connecting in to your devices.
**Simple:** A whole apartment block sharing one street address, so a courier can't find your flat without help.

### data plane vs control plane (networking)
**Meaning:** The split inside network devices between the data (forwarding) plane, which moves each packet at line rate using tables, and the control plane, which runs routing protocols and builds those tables. Software-defined networking moves the control plane to central controllers.
**Usage:** "The control plane is still converging, but the data plane keeps forwarding on the old FIB."
**Related:** SDN (software-defined networking), routing table, CoPP (Control Plane Policing), FIB
**Plain:** Network gear has two jobs: quickly passing traffic along using a lookup table, and separately working out what that table should say.
**Simple:** Delivery drivers follow their route sheets all day, while the planning office decides tomorrow's routes.

### data center network fabric
**Meaning:** The switching network that interconnects servers in a data centre, usually a spine-leaf design with many equal-cost paths, high east-west bandwidth and an EVPN-VXLAN or routed underlay, managed as one system.
**Usage:** "The fabric has 3:1 oversubscription at the leaves, so rack-to-rack jobs saturate."
**Related:** spine-leaf topology (Clos), ECMP (equal-cost multi-path), VXLAN, fat-tree topology
**Plain:** The web of switches and cables inside a data centre that links every server to every other one, built so traffic has many fast routes.
**Simple:** A city with a dense grid of roads so you can get from any house to any other by many short routes.

### DHCPv6
**Meaning:** The IPv6 version of DHCP, which hands out addresses (stateful) or just options like DNS servers (stateless) to hosts, and supports prefix delegation to routers. Hosts learn whether to use it from flags in router advertisements.
**Usage:** "The ISP uses DHCPv6 prefix delegation to give the router a /56."
**Related:** SLAAC, DHCP, NDP (Neighbor Discovery Protocol), IPv6
**Plain:** The service that automatically hands out network settings, and sometimes addresses, to devices using the newer internet address format (IPv6).
**Simple:** A hotel reception desk that gives each new guest a room number and the Wi-Fi password.

### DSCP marking
**Meaning:** Setting the six-bit Differentiated Services Code Point in the IP header to label a packet's traffic class, such as EF for voice, so routers apply matching queueing and priority. Marks are often reset at trust boundaries like the internet edge.
**Usage:** "Mark voice as EF, but the provider bleaches DSCP at the edge, so it only helps inside the WAN."
**Related:** QoS (Quality of Service), IP header fields, traffic shaping vs policing, jitter
**Plain:** A label stamped on network traffic saying how urgent it is, so routers can let important things like voice calls go first.
**Simple:** A "priority" sticker on a parcel so sorting staff handle it before regular post.

### dual stack
**Meaning:** Running IPv4 and IPv6 side by side on the same hosts, networks and services, so clients can use either. The usual IPv6 transition approach; clients prefer IPv6 with Happy Eyeballs falling back quickly to IPv4.
**Usage:** "The load balancer is dual stack, so publish both an A and an AAAA record."
**Related:** IPv6, NAT64 / DNS64, Happy Eyeballs, AAAA Record
**Plain:** Running the old and new internet address systems at the same time on the same equipment, so everyone can connect whichever one they have.
**Simple:** A shop accepting both cash and card while customers switch over to paying by phone.

### eBGP vs iBGP
**Meaning:** BGP sessions between different autonomous systems (eBGP) versus within one autonomous system (iBGP). They follow different rules: eBGP changes the next hop and AS path, iBGP does not re-advertise routes learned from iBGP peers, so it needs a full mesh or route reflectors.
**Usage:** "Add the new edge router as a route reflector client instead of extending the iBGP full mesh."
**Related:** BGP (Border Gateway Protocol), autonomous system (AS), AS path (BGP AS_PATH), IGP vs EGP
**Plain:** Two flavours of the internet's main routing protocol: one connects separate organisations' networks, the other shares those routes inside a single organisation.
**Simple:** Ambassadors talk between countries, while ministries inside each country pass the news along to each other.

### ECMP (equal-cost multi-path)
**Meaning:** Routing that installs several next hops with the same best cost for one destination and spreads traffic across them, usually by hashing flow fields so each flow stays on one path and packets do not reorder.
**Usage:** "One elephant flow can still max out a single link because ECMP hashes per flow, not per packet."
**Related:** load balancing, spine-leaf topology (Clos), routing metric, link aggregation (LACP, port channel, bonding)
**Plain:** When several equally good routes exist, the router uses all of them, sending different conversations down different routes to share the load.
**Simple:** Supermarket staff send each shopper to one of several equally short checkout lines.

### EIGRP (Enhanced Interior Gateway Routing Protocol)
**Meaning:** A Cisco-developed interior routing protocol, an advanced distance-vector design using the DUAL algorithm to keep loop-free backup routes (feasible successors) for fast convergence. Published as an informational RFC but mostly found in Cisco networks.
**Usage:** "EIGRP has a feasible successor, so failover to the backup link was sub-second."
**Related:** OSPF (Open Shortest Path First), link-state vs distance-vector routing, IGP vs EGP, routing metric
**Plain:** A routing method, mainly on Cisco equipment, that lets routers in one organisation share paths and keep a ready backup route for fast switch-over.
**Simple:** A courier who always knows a second safe road, so a closed bridge barely slows them down.

### EVPN (Ethernet VPN)
**Meaning:** A BGP-based control plane that advertises MAC and IP addresses for layer 2 and layer 3 VPN overlays, most often over VXLAN in data centres. It replaces flood-and-learn with learned routes and supports multihoming.
**Usage:** "With EVPN the leaves learn MACs over BGP, so we stopped flooding unknown unicast across the fabric."
**Related:** VXLAN, BGP (Border Gateway Protocol), overlay vs underlay network, data center network fabric
**Plain:** A way for data centre switches to share, using the internet's routing protocol, which devices live where, so separate sites act like one local network.
**Simple:** A shared building directory telling every receptionist which floor each employee sits on, so nobody shouts down corridors.

### FHRP (first-hop redundancy protocol: VRRP, HSRP)
**Meaning:** Protocols that let two or more routers share a virtual IP and MAC address as hosts' default gateway, so a standby takes over if the active one fails. VRRP is the open standard, HSRP and GLBP are Cisco's.
**Usage:** "Hosts point at the VRRP virtual IP, so losing one core router barely dropped a ping."
**Related:** default gateway, high availability, failover, virtual IP (VIP)
**Plain:** A setup where two routers share one gateway address that computers use to reach the outside, and the spare takes over instantly if the main one fails.
**Simple:** A shop's phone number rings at two desks; if one assistant is away, the other answers.

### hop count
**Meaning:** The number of routers a packet passes through between source and destination, visible in traceroute output and used as the metric in RIP. It says little about latency, since one hop may cross an ocean.
**Usage:** "It's only six hops, but one of them is a transatlantic link."
**Related:** traceroute, TTL / hop limit (IP), RIP (Routing Information Protocol), routing metric
**Plain:** How many routers, or stops, a piece of data passes through on its way to its destination.
**Simple:** Counting how many train changes a journey needs, which says nothing about how long each ride is.

### IGP vs EGP
**Meaning:** Interior gateway protocols such as OSPF, IS-IS and EIGRP route within one organisation's network (autonomous system); exterior gateway protocols, today only BGP, route between autonomous systems.
**Usage:** "OSPF is our IGP for internal prefixes; BGP carries the internet routes."
**Related:** OSPF (Open Shortest Path First), BGP (Border Gateway Protocol), eBGP vs iBGP, autonomous system (AS)
**Plain:** Routing methods split into two kinds: ones used inside a single organisation's network, and the one used between different organisations across the internet.
**Simple:** Local streets are planned by the city, while motorways linking cities follow national rules.

### inter-VLAN routing (router on a stick, SVI)
**Meaning:** Routing traffic between VLANs, either with one router interface trunked to the switch carrying subinterfaces per VLAN (router on a stick) or with switch virtual interfaces on a layer 3 switch.
**Usage:** "The VLANs can't talk because nobody set up inter-VLAN routing on the core switch."
**Related:** VLAN, layer 3 switch, trunk port, default gateway
**Plain:** Letting separate sections of a network, which are kept apart for tidiness and safety, exchange traffic through a router.
**Simple:** Separate departments on separate floors can still send each other mail through the central mailroom.

### IP fragmentation
**Meaning:** Splitting an IP packet larger than the next link's MTU into fragments that are reassembled at the destination. IPv6 routers never fragment, and oversized IPv4 packets with the Don't Fragment bit set are dropped with an ICMP error, which Path MTU Discovery relies on.
**Usage:** "The VPN breaks large responses because ICMP is blocked and the DF bit is set, so PMTUD fails."
**Related:** MTU, Path MTU discovery, IP header fields, MSS clamping
**Plain:** Breaking a piece of internet data into smaller parts when it is too big for one stretch of network, then putting it back together at the destination.
**Simple:** A sofa too wide for the door gets taken apart, carried through in pieces, and rebuilt inside.

### IGMP / PIM (multicast routing)
**Meaning:** The protocols behind IP multicast: hosts use IGMP (MLD on IPv6) to join and leave multicast groups on their local network, and routers use PIM to build distribution trees so streams reach only networks with interested receivers.
**Usage:** "The IPTV stream stops at the core because PIM isn't enabled on that interface."
**Related:** unicast / broadcast / multicast, multicast streaming (IP multicast), Multicast Filtering, IGMP snooping
**Plain:** The rules that let devices sign up for a group stream, like live TV, and let routers deliver that stream only to the parts of the network where someone signed up.
**Simple:** A newsletter sent only to streets where somebody subscribed, with each street getting one copy to share.

### IPv6 link-local address (fe80::)
**Meaning:** An IPv6 address in fe80::/10 that every IPv6 interface configures automatically and that is only valid on its own link. Neighbour discovery and routing protocols use it, and since it is ambiguous across interfaces you add a zone index like %eth0.
**Usage:** "ping fe80::1%eth0, the zone index tells the kernel which link you mean."
**Related:** NDP (Neighbor Discovery Protocol), SLAAC, IPv6, APIPA
**Plain:** An address a device gives itself automatically, usable only to talk to other devices on the same local network segment, never across the wider internet.
**Simple:** A nickname only used within your household; it means nothing to anyone outside the house.

### layer 3 switch (multilayer switch)
**Meaning:** A switch that also routes between VLANs and subnets in hardware, at wire speed, usually via switch virtual interfaces. Common at the core and distribution layers of campus networks.
**Usage:** "Move the gateway to the layer 3 switch so inter-VLAN traffic doesn't hairpin through the firewall."
**Related:** inter-VLAN routing (router on a stick, SVI), router, switch, VLAN
**Plain:** A network switch that can also do a router's job of passing traffic between separate network sections, very quickly.
**Simple:** A post office counter that both sorts local mail and forwards letters to other towns.

### link aggregation (LACP, port channel, bonding)
**Meaning:** Combining several physical links into one logical link for more bandwidth and redundancy, negotiated with LACP (IEEE 802.3ad, now 802.1AX). Each flow is hashed onto one member link, so a single flow never exceeds one link's speed.
**Usage:** "Bond both 25G ports with LACP so a single cable failure doesn't take the host down."
**Related:** ECMP (equal-cost multi-path), network interface card (NIC), high availability, switch
**Plain:** Joining several network cables between two devices so they act as one bigger, sturdier connection. If one cable fails, traffic keeps flowing over the others.
**Simple:** Opening extra lanes on a bridge: more cars cross, and one closed lane doesn't stop traffic.

### link-state vs distance-vector routing
**Meaning:** The two classic families of interior routing protocols: in link-state protocols such as OSPF and IS-IS every router floods its links and computes shortest paths over the whole map; in distance-vector protocols such as RIP routers share only their distances to destinations with neighbours.
**Usage:** "Link-state converges faster because each router sees the full topology, not just neighbours' claims."
**Related:** OSPF (Open Shortest Path First), RIP (Routing Information Protocol), Dijkstra's algorithm, EIGRP (Enhanced Interior Gateway Routing Protocol)
**Plain:** Two ways routers learn paths: either each one builds a full map of the network, or each just hears from neighbours how far away places are.
**Simple:** One traveller studies the full city map; another just asks nearby people "how far to the station from here?"

### NAT64 / DNS64
**Meaning:** An IPv6 transition pair: DNS64 synthesises AAAA records for IPv4-only names by embedding the IPv4 address in a prefix such as 64:ff9b::/96, and NAT64 translates the resulting IPv6 packets to IPv4. Lets IPv6-only networks reach IPv4 servers.
**Usage:** "The app broke on the IPv6-only network because it hardcoded an IPv4 literal that DNS64 can't help with."
**Related:** dual stack, AAAA Record, NAT (Network Address Translation), IPv6
**Plain:** Tools that let devices that only speak the new internet address format reach websites that only have old-format addresses, by translating between the two.
**Simple:** An interpreter who rewrites your address book into a format your new phone understands and translates calls both ways.

### NDP (Neighbor Discovery Protocol)
**Meaning:** The ICMPv6-based protocol IPv6 hosts use to find neighbours' link-layer addresses, discover routers and prefixes through router advertisements, detect duplicate addresses and check reachability. It replaces ARP and parts of DHCP from IPv4.
**Usage:** "Router advertisements via NDP carry the prefix, so hosts configure themselves with SLAAC."
**Related:** ARP, SLAAC, IPv6 link-local address (fe80::), DHCPv6
**Plain:** The way devices on a modern (IPv6) network find each other's hardware addresses and learn which router to use, replacing an older lookup method.
**Simple:** New neighbours knock on doors to learn who lives where and where the bus stop is.

### network address / broadcast address
**Meaning:** The first and last addresses of an IPv4 subnet: the network address, with all host bits zero, identifies the subnet itself, and the broadcast address, with all host bits one, reaches every host. Neither is normally assigned to a host, except on /31 links.
**Usage:** "A /29 has eight addresses, but minus network and broadcast you get six usable hosts."
**Related:** subnet, CIDR, subnet mask, unicast / broadcast / multicast
**Plain:** In each block of network addresses, the first one names the whole block and the last one means "everyone in this block", so neither is given to a single device.
**Simple:** On a street, the street name means the whole street and a flyer to "all houses" reaches everyone; no house uses those labels.

### network interface card (NIC, network adapter)
**Meaning:** The hardware, a card or chip, that connects a computer to a network, with its own MAC address and often offloads such as checksums, segmentation and multiple receive queues. Virtual machines and containers get virtual NICs.
**Usage:** "The VM has two NICs, one on the app subnet and one on management."
**Related:** MAC address, ethtool, link aggregation (LACP, port channel, bonding), SR-IOV
**Plain:** The part of a computer that physically plugs it into a network, by cable or wireless.
**Simple:** The socket and plug that connects your home's wiring to the power grid, but for data.

### network topology (star, mesh, ring, bus)
**Meaning:** The physical or logical arrangement of nodes and links in a network: star connects everything to a central node, mesh links nodes to many peers, ring passes traffic around a loop, bus shares one medium. It drives cost, resilience and failure modes.
**Usage:** "It's a star topology, so the core switch is a single point of failure."
**Related:** spine-leaf topology (Clos), mesh topology, single point of failure (SPOF), LLDP / CDP (neighbor discovery)
**Plain:** The shape of a network: how devices are wired together, such as all to one hub, each to many others, or in a circle.
**Simple:** Bike spokes meeting at a hub versus a spider web of connections versus children holding hands in a circle.

### overlay vs underlay network
**Meaning:** An overlay is a virtual network built on top of another by encapsulating traffic, such as VXLAN, GRE or WireGuard tunnels; the underlay is the physical or routed network that carries the encapsulated packets. Problems in either can look like the other.
**Usage:** "Pods talk over the VXLAN overlay, but the drops were really an MTU issue in the underlay."
**Related:** VXLAN, EVPN (Ethernet VPN), tunnel, CNI (Container Network Interface)
**Plain:** An overlay is a pretend network drawn on top of a real one; the underlay is the real wiring carrying it underneath.
**Simple:** Shipping containers move between companies on their own schedule, but they ride on ordinary trucks and roads.

### PoE (Power over Ethernet)
**Meaning:** Delivering electrical power alongside data over standard Ethernet cabling, from a PoE switch or injector to devices such as IP phones, Wi-Fi access points and cameras. IEEE 802.3af, at and bt define increasing power budgets up to around 90 W.
**Usage:** "The new access points need PoE+, and the switch's power budget is already maxed out."
**Related:** network interface card (NIC), switch, wireless access point, IoT
**Plain:** Sending electricity through the same network cable that carries data, so devices like cameras and Wi-Fi boxes need no separate power socket.
**Simple:** A doorbell that runs on the same wire that carries its chime, so no plug is needed.

### RIP (Routing Information Protocol)
**Meaning:** One of the oldest interior routing protocols, a distance-vector design that uses hop count as its metric with a maximum of 15 and sends periodic updates. Simple but slow to converge, now mostly found in labs and small legacy networks.
**Usage:** "RIP marked the route unreachable at 16 hops, which is why the far branch vanished."
**Related:** link-state vs distance-vector routing, hop count, OSPF (Open Shortest Path First), routing loop
**Plain:** An old, simple way for routers to share routes by telling neighbours how many stops away each destination is.
**Simple:** Passing directions by word of mouth: "the bakery is three streets away from me".

### routing loop
**Meaning:** A fault where routers forward packets in a circle between them, typically due to inconsistent routing tables during convergence or a misconfiguration, until the packets' TTL expires. Shows as repeating hops in traceroute.
**Usage:** "Traceroute bounces between the same two routers; the static routes created a routing loop."
**Related:** TTL / hop limit (IP), traceroute, routing table, spanning tree protocol (STP)
**Plain:** A mistake where routers keep sending traffic around in a circle between each other, so it never arrives and eventually expires.
**Simple:** Two receptionists each sure the other handles your parcel, so it bounces between desks forever.

### routing metric
**Meaning:** The cost a routing protocol assigns to a path to choose among routes it learned itself: hop count in RIP, interface cost from bandwidth in OSPF, composite bandwidth and delay in EIGRP. Lowest metric wins within the protocol.
**Usage:** "Raise the OSPF cost on the backup link so its metric is higher and traffic prefers the fibre."
**Related:** administrative distance, hop count, OSPF (Open Shortest Path First), ECMP (equal-cost multi-path)
**Plain:** A score that routers give each possible path, like distance or speed, to decide which route is best.
**Simple:** A satnav weighing distance, traffic and tolls to rate each route and pick the lowest score.

### RPKI / ROV (route origin validation)
**Meaning:** Resource Public Key Infrastructure lets address holders sign Route Origin Authorizations stating which AS may originate their prefixes; routers doing route origin validation drop BGP announcements that contradict them, blocking many hijacks and leaks.
**Usage:** "Once we published ROAs, the hijacked announcement was marked invalid by networks doing ROV."
**Related:** BGP hijack / route leak, BGP (Border Gateway Protocol), AS path (BGP AS_PATH), PKI
**Plain:** A signed record proving which network is allowed to announce a given block of internet addresses, so other networks can reject false claims.
**Simple:** A land registry certificate showing who owns a plot, so a stranger can't put up a "mine" sign.

### SLAAC (stateless address autoconfiguration)
**Meaning:** The IPv6 mechanism where hosts build their own global addresses from the prefix in router advertisements plus a self-generated interface identifier, without a DHCP server. Privacy extensions use random, rotating identifiers.
**Usage:** "Hosts get addresses through SLAAC, so DHCPv6 only hands out the DNS servers."
**Related:** DHCPv6, NDP (Neighbor Discovery Protocol), IPv6 link-local address (fe80::), IPv6
**Plain:** A way devices on a modern (IPv6) network give themselves an address automatically, by taking the area code the router announces and adding their own unique part.
**Simple:** Moving to a street, you learn its name from the sign and pick a house number nobody else uses.

### spine-leaf topology (Clos)
**Meaning:** A two-tier data centre design where every leaf switch connects to every spine switch, so any two servers are the same small number of hops apart and capacity grows by adding spines. Derived from Clos switching networks and usually run with ECMP.
**Usage:** "Add two more spines to cut oversubscription without touching the leaves."
**Related:** data center network fabric, ECMP (equal-cost multi-path), fat-tree topology, network topology (star, mesh, ring, bus)
**Plain:** A data centre wiring pattern where every rack's switch connects to every central switch, so any server reaches any other through the same short number of steps.
**Simple:** Every village has a road to every motorway junction, so any trip is village, junction, village.

### traffic shaping vs policing
**Meaning:** Two ways to enforce a rate limit: shaping buffers excess packets and sends them later to smooth traffic, adding delay; policing drops or re-marks packets over the rate immediately, which is cheap but causes loss and TCP backoff.
**Usage:** "The provider polices at 100 Mbit/s, so shape to 95 on our side to avoid the drops."
**Related:** QoS (Quality of Service), token bucket, rate limiting, DSCP marking
**Plain:** Two ways to keep traffic under a speed limit: shaping makes extra traffic wait its turn, policing simply throws the extra away.
**Simple:** A motorway on-ramp light holding cars back, versus a bouncer turning away anyone past the room's limit.

### TTL / hop limit (IP)
**Meaning:** An IP header counter set by the sender and decremented by each router; when it reaches zero the packet is dropped and an ICMP Time Exceeded is returned. It stops looping packets and is what traceroute exploits. IPv6 calls it hop limit.
**Usage:** "Traceroute sends probes with TTL 1, 2, 3 and so on to make each hop answer."
**Related:** traceroute, routing loop, IP header fields, hop count
**Plain:** A countdown number on each piece of internet data, reduced at every router; when it hits zero the data is thrown away so it can't wander forever.
**Simple:** A bus ticket valid for five stops: once used up, you must get off wherever you are.

### VXLAN (Virtual Extensible LAN)
**Meaning:** An overlay that encapsulates layer 2 Ethernet frames in UDP (port 4789) with a 24-bit network identifier, allowing about 16 million segments over a routed layer 3 underlay. Used in data centre fabrics, often with EVPN, and by container networks.
**Usage:** "Lower the pod MTU by 50 bytes to leave room for the VXLAN header."
**Related:** overlay vs underlay network, EVPN (Ethernet VPN), VLAN, MTU
**Plain:** A way to build many separate virtual local networks that stretch across a large data centre by wrapping their traffic inside ordinary internet packets.
**Simple:** Putting a sealed envelope for one office inside a courier bag, so it crosses town and arrives unopened.

### CIDR aggregation (route summarization, supernetting)
**Meaning:** Combining several adjacent prefixes into one shorter prefix, so that routers advertise and store a single route. It keeps routing tables small but needs address blocks that were planned contiguously.
**Usage:** "Give each region one contiguous block so route summarization leaves a single entry on the core."
**Related:** CIDR block, longest prefix match, VLSM, Route Table
**Plain:** Many neighbouring address ranges are announced as one big range. That keeps the lists in network devices short.
**Simple:** Writing "all of Mill Street" on the delivery plan instead of listing forty house numbers.

### VLSM (variable-length subnet masking)
**Meaning:** Dividing one address block into subnets of different sizes, so that a two-host link gets a tiny subnet and an office floor a large one. It avoids the waste of giving every segment the same size.
**Usage:** "With VLSM we carve a /30 for each router link and still have a /23 left for the Wi-Fi."
**Related:** subnet mask, CIDR aggregation, Subnet, IPAM
**Plain:** An address range is cut into pieces of different sizes, each fitting its purpose.
**Simple:** Cutting a cake into slices to match each guest's appetite instead of equal ones.

### NTP (Network Time Protocol, chrony)
**Meaning:** A protocol that keeps computer clocks in sync with reference servers, typically to within milliseconds. Drifting clocks break certificate checks, one-time codes, log correlation and anything that compares timestamps between machines.
**Usage:** "Logins fail on that host because NTP was blocked and its clock is four minutes off."
**Related:** PTP, UDP, Certificate, time zone
**Plain:** Computers regularly ask a trusted time source for the correct time. If their clocks drift apart, logins and logs go wrong.
**Simple:** Everyone in the heist film saying "synchronise watches" before they split up.

### PTP (Precision Time Protocol, IEEE 1588)
**Meaning:** A time synchronisation protocol for local networks that reaches sub-microsecond accuracy by timestamping packets in network hardware. It is used in trading, telecoms, broadcast and industrial control, where NTP is too coarse.
**Usage:** "The capture nodes need PTP with hardware timestamps, because NTP jitter is larger than what we measure."
**Related:** NTP, network interface card, Jitter, Latency
**Plain:** A far more exact way to keep clocks on one network in step, using support built into the hardware.
**Simple:** NTP is a wall clock; PTP is the photo-finish camera at the hundred metre line.

### DHCP lease (lease time, DHCP reservation)
**Meaning:** The limited period for which a DHCP server assigns an IP address to a device, which renews it while connected. A reservation ties a fixed address to a MAC address. Long leases can exhaust the pool on networks with many short visits.
**Usage:** "Drop the guest Wi-Fi DHCP lease to an hour, we ran out of addresses by lunchtime."
**Related:** DHCP, IP address, MAC address, DHCP relay
**Plain:** A device only borrows its network address for a set time and must renew it. Important devices can always get the same one.
**Simple:** A gym locker you may use for the day, while staff have lockers with their names on.

### DHCP relay (IP helper)
**Meaning:** A router function that forwards DHCP broadcasts from one subnet to a server in another. Without it, every VLAN would need its own DHCP server, because broadcasts do not cross routers.
**Usage:** "Clients in the new VLAN get no address because nobody configured the DHCP relay on its gateway."
**Related:** DHCP, DHCP lease, VLAN, broadcast domain
**Plain:** A helper passes a new device's request for an address on to a server in another part of the network.
**Simple:** A teacher carrying a pupil's note to the office because pupils may not leave the classroom.

### APIPA (169.254.0.0/16, IPv4 link-local address)
**Meaning:** The range from which a device picks its own IPv4 address when no DHCP server answers. Seeing a 169.254 address on a client nearly always means DHCP failed. Clouds also use one address of the range for instance metadata.
**Usage:** "The laptop has a 169.254 address, so it never reached DHCP. Check the port's VLAN."
**Related:** DHCP, private IP address, Metadata service, IPv6 link-local address
**Plain:** An emergency address a device gives itself when nobody hands it a proper one. It usually signals a network problem.
**Simple:** Writing your own name badge with a marker because the registration desk is empty.

### gratuitous ARP (GARP)
**Meaning:** An ARP message that a host broadcasts unasked to announce its own IP and MAC address mapping. Failover systems send it so that neighbours and switches immediately direct a moved virtual IP to the new machine.
**Usage:** "Failover took a minute because the firewall ignored the gratuitous ARP and kept the old MAC."
**Related:** ARP, FHRP, Failover, MAC address
**Plain:** A device announces to everyone nearby which address now belongs to it, without being asked.
**Simple:** Shouting across the office "I have moved to desk 12" before anyone goes to the old one.

### unique local address (ULA, fc00::/7)
**Meaning:** The IPv6 counterpart of private IPv4 addresses, meant for traffic inside a site and not routed on the internet. In practice addresses start with fd followed by a random site prefix, so that merged networks are unlikely to collide.
**Usage:** "Use a unique local address for the database subnet so it stays stable if the provider prefix changes."
**Related:** private IP address, IPv6, IPv6 link-local address, SLAAC
**Plain:** Internal addresses for the newer internet standard that only work within your own network.
**Simple:** Extension numbers that work inside the company but cannot be dialled from outside.

### IPv6 prefix delegation (DHCPv6-PD)
**Meaning:** A mechanism by which a provider assigns a whole IPv6 prefix to a customer's router, which then splits it into subnets for the networks behind it. If the provider changes the prefix, all public addresses behind the router change too.
**Usage:** "The ISP only delegates a /64, so prefix delegation leaves nothing for a separate guest network."
**Related:** DHCPv6, SLAAC, IPv6, Subnet
**Plain:** The provider hands your router a whole block of addresses to share out among your devices.
**Simple:** The council assigns you a street, and you number the houses on it yourself.

### IPv6 privacy extensions (temporary addresses)
**Meaning:** A feature where a host uses randomly generated, regularly replaced IPv6 addresses for outgoing connections, so it cannot be tracked by a constant interface identifier. It makes address-based allowlists for client devices unreliable.
**Usage:** "Don't allowlist that laptop by IPv6 address, privacy extensions will rotate it by tomorrow."
**Related:** SLAAC, IPv6, MAC address, allowlist
**Plain:** Your device regularly changes its visible address so that websites cannot recognise it by that address.
**Simple:** Using a new forwarding address every day so no shop can build a file on you.

### 464XLAT (CLAT, PLAT)
**Meaning:** A technique that lets IPv4-only apps work on an IPv6-only network. The device translates IPv4 packets to IPv6 and the provider translates them back to IPv4 at the edge. Many mobile networks rely on it.
**Usage:** "The phone has no IPv4 address at all, the old app only works through 464XLAT."
**Related:** NAT64 / DNS64, dual stack, IPv6, CGNAT
**Plain:** Old apps speak only the older address format, so the phone and the provider translate for them in both directions.
**Simple:** Two interpreters at either end of the line so two callers never notice the language in between.

### policy-based routing (PBR, policy routing)
**Meaning:** Choosing the next hop by criteria such as source address, port or application instead of only the destination. It can send guest traffic out over a cheaper line, but it makes paths harder to predict and debug.
**Usage:** "Policy-based routing pushes the backup traffic over the second uplink, whatever the routing table says."
**Related:** Route Table, static route, asymmetric routing, SD-WAN
**Plain:** Traffic is sent along different paths depending on who sends it or what it is, not only where it goes.
**Simple:** Lorries and cars heading to the same town are signposted onto different roads.

### asymmetric routing (asymmetric path)
**Meaning:** A situation where packets of one connection take a different path in each direction. It is common and harmless on the internet, but stateful firewalls and NAT devices drop traffic when they see only half of the conversation.
**Usage:** "The SYN goes out through one firewall and the reply returns through the other, classic asymmetric routing."
**Related:** stateless vs stateful firewall, ECMP, policy-based routing, Unicast Reverse Path Forwarding
**Plain:** Data travels there one way and back another. Security devices that see only one half may block it.
**Simple:** A doorman who never saw you leave refuses to let you back in.

### route redistribution
**Meaning:** Importing routes from one routing protocol or source into another, for example static routes into OSPF. Redistribution in both directions without filters or tags can create routing loops.
**Usage:** "Tag the routes at redistribution so they can't leak back from BGP into OSPF."
**Related:** OSPF, BGP, routing loop, route map
**Plain:** Routes learned by one system are passed on to another that speaks a different protocol. Without care they circulate forever.
**Simple:** A rumour translated for the next village, then retold to the first one as fresh news.

### route map and prefix list (routing policy)
**Meaning:** Router configuration that filters routes and changes their attributes. A prefix list matches address ranges, and a route map applies permit, deny and set rules to the matches. On BGP sessions they are the main guard against leaking routes.
**Usage:** "Put a prefix list on every customer session so they can only announce their own blocks."
**Related:** BGP, BGP hijack / route leak, LOCAL_PREF, route redistribution
**Plain:** Rules that decide which routes a router accepts or passes on, and how much it likes them.
**Simple:** A guest list plus instructions for the bouncer about who gets the good tables.

### OSPF area (area 0, backbone area)
**Meaning:** A subdivision of an OSPF network whose routers share a detailed topology only among themselves. Other areas receive summaries through the backbone, area 0, which limits recalculation when a link fails.
**Usage:** "Put each branch in its own OSPF area so a flapping link there doesn't trigger recalculation everywhere."
**Related:** OSPF, CIDR aggregation, link-state vs distance-vector routing
**Plain:** A large network is divided into districts. Each knows its own streets in detail and only the main roads of the others.
**Simple:** A tram map detailed for your own district, with neighbouring districts shown as single stops.

### BFD (Bidirectional Forwarding Detection)
**Meaning:** A lightweight protocol in which two routers exchange frequent small packets to detect a dead path quickly, often in under a second. Routing protocols subscribe to it instead of waiting for their own slower timers.
**Usage:** "Without BFD the BGP session needed the full hold time before it noticed the circuit was dead."
**Related:** BGP, OSPF, Failover, eBGP vs iBGP
**Plain:** Two devices constantly check that the link between them is alive, so a break is noticed almost at once.
**Simple:** Two climbers tugging the rope every few seconds instead of shouting once every few minutes.

### IP transit (transit provider, tier 1 network)
**Meaning:** A paid service in which a network carries a customer's traffic to and from the whole internet. Peering, by contrast, covers only the two networks and their customers. Tier 1 networks reach everything through peering without buying transit.
**Usage:** "Half our IP transit bill is traffic to one CDN, so let's peer with them at the exchange."
**Related:** Peering, IXP, ASN, BGP
**Plain:** A smaller network pays a larger one to connect it with the rest of the internet.
**Simple:** Peering is swapping goods with a neighbour. Transit is paying a freight company that delivers worldwide.

### looking glass (BGP looking glass)
**Meaning:** A public web page or server that lets outsiders run read-only commands such as ping, traceroute and BGP route lookups from inside another operator's network. It shows how others see your prefix.
**Usage:** "Their looking glass still shows the old AS path, so the withdrawal hasn't reached them."
**Related:** BGP, AS path, traceroute, ASN
**Plain:** A page where a network operator lets you look at the internet from its point of view.
**Simple:** Phoning a friend across the valley to ask whether your lighthouse is visible from there.

### bogon (martian address)
**Meaning:** An address that should never appear as a source on the public internet, such as private, reserved or unallocated ranges. Operators filter bogons at the border, but outdated lists block address space that has since been assigned.
**Usage:** "Drop bogons at the edge, but use a maintained feed, not the list from 2012."
**Related:** Ingress Filtering, private IP address, IP spoofing, BCP38
**Plain:** A sender address that cannot be genuine on the internet, so its traffic is thrown away.
**Simple:** A letter whose return address is a street that was never built.

### east-west and north-south traffic
**Meaning:** East-west traffic flows between servers inside a data centre or cluster, and north-south traffic enters or leaves it. Microservices shifted most volume to east-west, which perimeter firewalls never see.
**Usage:** "Our firewall only inspects north-south traffic, so a compromised pod can roam east-west freely."
**Related:** microsegmentation, spine-leaf topology, service mesh, zero trust
**Plain:** One kind of traffic stays between machines inside the building, the other passes through the front door.
**Simple:** Colleagues walking between offices versus visitors coming through reception.

### jumbo frame (MTU 9000)
**Meaning:** An Ethernet frame with a payload above the usual 1500 bytes, commonly 9000. It lowers per-packet overhead for storage and cluster traffic, but every device on the segment must support the same size or large packets vanish.
**Usage:** "Small pings work and big transfers hang, so one switch in the path isn't set for jumbo frames."
**Related:** MTU, Path MTU Discovery, iSCSI, Ethernet
**Plain:** Larger data packages mean less wrapping per item, but every station on the way must be able to handle them.
**Simple:** Moving house with a lorry instead of a car, until you reach the low bridge.

### autonegotiation and duplex mismatch
**Meaning:** Autonegotiation lets two Ethernet ports agree on speed and duplex mode. If one side is fixed by hand and the other negotiates, one may use half and the other full duplex, giving a link that works but is slow and full of errors.
**Usage:** "The port shows late collisions at any load, so check for a duplex mismatch before swapping the cable."
**Related:** Ethernet, ethtool, switch, Packet Loss
**Plain:** Two connected devices agree on how fast they talk and whether both may talk at once. If they disagree, the link crawls.
**Simple:** One caller uses a phone, the other a walkie-talkie, and they keep cutting each other off.

### SFP module (transceiver, SFP+, QSFP)
**Meaning:** A small pluggable transceiver that gives a switch, router or network card its physical interface, such as fibre or copper. The form factor hints at the speed class, and some vendors refuse modules that are not coded for their brand.
**Usage:** "The link is down because one end has a single-mode SFP and the other a multi-mode one."
**Related:** switch, Ethernet, network interface card, twisted pair cable
**Plain:** A small plug-in piece that decides which kind of cable a network device can use.
**Simple:** An interchangeable camera lens: same body, different glass for different distances.

### twisted pair cable (Cat 5e, Cat 6, Cat 6A, RJ45)
**Meaning:** Copper network cable whose wire pairs are twisted to cancel interference, graded in categories by the speed and distance they support. Runs are normally limited to 100 metres, and Cat 6A carries 10 gigabit over that full length.
**Usage:** "The office is wired with Cat 5e, so 10 gigabit to the desks means pulling new cable."
**Related:** Ethernet, PoE, SFP module, switch
**Plain:** The ordinary network cable. Its category tells you how fast and how far it can carry data.
**Simple:** Like water pipes sold in standard widths: the wider grade lets more through over the same distance.

### modem, ONT and router (home internet equipment)
**Meaning:** The modem or optical network terminal (ONT) converts the provider's signal on cable, telephone line or fibre into Ethernet, while the router shares that connection and separates the home network. Many providers combine them in one box, which can cause double NAT behind your own router.
**Usage:** "Put the provider box in bridge mode so it acts as a modem only and our router gets the public address."
**Related:** router, NAT, PPPoE, ISP
**Plain:** One device translates the signal from the street, the other distributes the internet around the home.
**Simple:** The modem is the water main connection, the router is the plumbing that feeds every tap.

### ISP (internet service provider)
**Meaning:** A company that sells access to the internet and assigns customers their addresses. It controls the last mile and its own peering, so a site can be slow for the customers of one provider and fine for everyone else.
**Usage:** "Only customers of one ISP are affected, so look at the peering before you touch the servers."
**Related:** IP transit, Peering, CGNAT, modem
**Plain:** The company that connects your home or office to the internet.
**Simple:** The company that maintains the road from your driveway to the motorway.

### PPPoE (Point-to-Point Protocol over Ethernet)
**Meaning:** A protocol many DSL and some fibre providers use to log a customer in with a username and password over Ethernet. Its 8 byte header lowers the usual MTU to 1492, which breaks some connections when path MTU discovery is blocked.
**Usage:** "Set the MTU to 1492 on the PPPoE interface or some sites will hang after the handshake."
**Related:** MTU, Path MTU Discovery, ISP, modem
**Plain:** A way for your router to log in at the internet provider. It uses a little of the space in each data package.
**Simple:** Stapling an entry pass to every letter, which leaves slightly less room for the letter itself.

### IPAM (IP address management, NetBox)
**Meaning:** Planning and recording which subnets and addresses are in use, by whom and for what, in a dedicated tool instead of a spreadsheet. As a source of truth it feeds automation and prevents overlapping ranges.
**Usage:** "Request the range through IPAM, because the last hand-picked VPC block overlapped with the office."
**Related:** CIDR block, Subnet, network automation, VPC peering
**Plain:** A central register of which network addresses are taken and which are free.
**Simple:** The seating plan of a theatre, so the same seat is never sold twice.

### network automation (NetDevOps, network as code)
**Meaning:** Generating and deploying device configuration from versioned data and templates with tools such as Ansible or Nornir, instead of typing commands on each device. Changes become reviewable and repeatable, but a wrong template hits every device at once.
**Usage:** "With network automation, adding a VLAN is a pull request, not an evening of SSH sessions."
**Related:** Infrastructure as Code, IPAM, NETCONF and YANG, Ansible
**Plain:** Network devices are configured by programs from a central description instead of by hand, one after another.
**Simple:** Sending one recipe to all branches instead of phoning every cook.

### NETCONF and YANG (RESTCONF)
**Meaning:** NETCONF is a protocol for reading and changing network device configuration as structured data with transactions, and YANG is the language that models this data. RESTCONF offers the same models over HTTP. Scripts no longer need to parse command-line output.
**Usage:** "Use NETCONF with candidate commit, so a half-applied change never reaches the router."
**Related:** network automation, gNMI, SNMP, SDN
**Plain:** A standard way for programs to read and change network device settings, with a fixed description of every setting.
**Simple:** A form with labelled boxes instead of a handwritten letter that someone has to interpret.

### gNMI (streaming telemetry)
**Meaning:** A gRPC-based interface for configuring network devices and subscribing to their state. Devices push updates as values change, which gives finer resolution than polling counters over SNMP every few minutes.
**Usage:** "SNMP polling missed the burst, so we subscribe to the interface counters over gNMI."
**Related:** gRPC, SNMP, NETCONF and YANG, microburst
**Plain:** Network devices report their state continuously by themselves instead of waiting to be asked.
**Simple:** A live sports ticker instead of phoning the stadium every five minutes for the score.

### out-of-band management (OOB, console server)
**Meaning:** Administrative access to devices over a separate path, such as a dedicated management network or a mobile-connected console server. It still works when the production network is down, for instance after a bad routing change.
**Usage:** "We locked ourselves out with that firewall rule and only got back in through out-of-band management."
**Related:** BMC, Management Plane Protection, Bastion host, SSH
**Plain:** A separate emergency entrance for administrators that works even when the normal network has failed.
**Simple:** The fire service key for the lift, which works when the normal buttons do not.

### routing protocol
**Meaning:** Rules by which routers tell each other which networks they can reach and pick the best paths, such as OSPF and IS-IS inside an organization and BGP between autonomous systems. They adapt when links fail.
**Usage:** "With a routing protocol running, the traffic moves to the other link by itself."
**Related:** OSPF, BGP, IS-IS, routing table
**Plain:** The language routers use to share directions with each other, so paths update on their own.
**Simple:** Neighboring post offices telling each other which towns they can deliver to and which road is closed.

### dynamic routing vs static routing
**Meaning:** Static routes are typed in by hand and stay until changed. Dynamic routing learns paths from neighbors and reacts to failures. Static suits small, simple networks, dynamic pays off once there are many paths.
**Usage:** "For one branch with one uplink a static route is enough, skip OSPF."
**Related:** static route, routing protocol, default route, convergence
**Plain:** Either a person writes the directions into the router, or routers work them out together and adjust by themselves.
**Simple:** A printed paper map compared with a navigation app that reroutes around a closed road.

### route (network route)
**Meaning:** An entry in a routing table saying that packets for a destination prefix go to a given next hop or out of a given interface, often with a metric for preference.
**Usage:** "Add a route to 10.20.0.0/16 via the VPN gateway."
**Related:** routing table, next hop, prefix, metric
**Plain:** One line of directions: to reach these addresses, hand the data to this neighbor.
**Simple:** A sign saying "all northern towns: take the left road".

### RIB and FIB
**Meaning:** The routing information base holds the routes a router has learned from its sources. The forwarding information base holds only the chosen best ones, arranged for fast lookup, often in hardware.
**Usage:** "The prefix is in the RIB but not in the FIB, so the table is probably full."
**Related:** routing table, administrative distance, data plane, control plane
**Plain:** A router keeps a big list of every known way and a short, quick list of the ways it actually uses.
**Simple:** All the recipes in your drawer, compared with the few pinned to the fridge that you actually cook.

### convergence (network convergence)
**Meaning:** The process and time it takes for all routers to reach a consistent view of the network after a change. Until then some traffic can loop or be dropped, and timers and failure detection decide how long that lasts.
**Usage:** "Convergence took forty seconds, tune the timers or turn on BFD."
**Related:** routing protocol, BFD, routing loop, failover
**Plain:** The short period after something changes while all the routers update their directions and agree again.
**Simple:** After a road closes, it takes a while until every taxi driver knows the new way.

### Dijkstra's algorithm (SPF calculation)
**Meaning:** A shortest path algorithm that link-state protocols such as OSPF and IS-IS run on their map of the network, adding up link costs to find the cheapest path from this router to every destination.
**Usage:** "A flapping link keeps triggering SPF, and the CPU on those routers shows it."
**Related:** OSPF, IS-IS, link-state routing, OSPF cost
**Plain:** A step-by-step method each router uses to work out the cheapest way to everywhere else.
**Simple:** Starting at home, you keep settling the nearest unvisited place until you know the best way to each.

### LSA and LSDB
**Meaning:** OSPF routers describe their links in link-state advertisements and flood them within an area. Each router stores them in its link-state database, which should be identical across the area and feeds the path calculation.
**Usage:** "Compare the LSDB on both routers, one seems to be missing that LSA."
**Related:** OSPF, flooding, OSPF area, SPF calculation
**Plain:** Each router announces what it is connected to, and all of them collect these notes into the same network map.
**Simple:** Every member of a hiking club reports the trails near home, and everyone assembles the same full map.

### OSPF neighbor and adjacency
**Meaning:** Routers become OSPF neighbors when their hello messages match on settings such as area, timers and authentication. An adjacency is the closer relationship, reaching the Full state, in which they synchronize their databases.
**Usage:** "The neighbor is stuck in ExStart, check for an MTU mismatch."
**Related:** OSPF hello, LSDB, designated router, MTU mismatch
**Plain:** Routers first notice each other, then, with the ones they need to, swap their full knowledge of the network.
**Simple:** You greet everyone on your street, but only swap house keys with a few.

### DR and BDR (designated router)
**Meaning:** On a shared network such as Ethernet, OSPF elects a designated router and a backup. The other routers form full adjacencies only with these two, which keeps the number of adjacencies and update messages small.
**Usage:** "Set the priority so the core switch becomes DR, not that little branch router."
**Related:** OSPF adjacency, OSPF priority, broadcast network, LSA
**Plain:** One router is picked to collect and pass on updates for the group, with a stand-in ready.
**Simple:** Instead of everyone calling everyone, the class tells one representative, and a deputy listens in.

### OSPF cost
**Meaning:** A number on each interface that OSPF adds up along a path, preferring the lowest total. By default it is derived from bandwidth, so raise the reference bandwidth on fast networks or different links look equal.
**Usage:** "Raise the OSPF cost on the backup link so it's only used when the main one fails."
**Related:** metric, reference bandwidth, SPF calculation, equal-cost multipath
**Plain:** A price tag on each link. Routers choose the path with the cheapest total, which is usually the faster one.
**Simple:** Picking the route with the lowest total toll, even if it passes more booths.

### BGP neighbor (BGP session, peer)
**Meaning:** Another router configured by hand to exchange routes with BGP over a TCP connection on port 179. It is external if it belongs to another autonomous system and internal if it shares yours.
**Usage:** "The BGP neighbor to our provider dropped, so we're down to one upstream."
**Related:** BGP, autonomous system, eBGP, iBGP
**Plain:** A specific other router yours is set up to trade internet directions with.
**Simple:** A named trading partner you agreed to exchange lists with, not just anyone passing by.

### BGP session states (Idle, Active, Established)
**Meaning:** BGP moves through Idle, Connect, Active, OpenSent, OpenConfirm and Established. Only Established exchanges routes. Active means the router is still trying to bring up the session, often held back by addressing, firewall or configuration errors.
**Usage:** "It's flipping between Active and Idle, check that port 179 isn't filtered."
**Related:** BGP neighbor, TCP port 179, ASN mismatch, show commands
**Plain:** Labels showing how far two routers got in setting up their link. Despite its name, "Active" means not working yet.
**Simple:** The stages of a phone call: idle, dialing, ringing, and finally talking.

### full mesh iBGP
**Meaning:** Because a router does not pass routes learned from one internal BGP peer to another, every BGP router in an autonomous system must peer with every other. Route reflectors or confederations avoid the fast growing number of sessions.
**Usage:** "Full mesh is fine with four routers, beyond that we add a route reflector."
**Related:** iBGP, route reflector, BGP confederation, autonomous system
**Plain:** Inside one organization, each of these routers has to talk directly with all the others, which gets unwieldy.
**Simple:** A rule that news may not be passed on secondhand, so everyone must tell everyone personally.

### AS path prepending
**Meaning:** Adding your own autonomous system number to a BGP announcement several times so the path looks longer and others tend to prefer another way in. It only influences inbound traffic, and other networks' policies can override it.
**Usage:** "Prepend twice on the backup provider so most traffic comes in over the main one."
**Related:** AS path, BGP, multihoming, local preference
**Plain:** A trick that makes one route to you look longer, so others are more likely to use the other one.
**Simple:** Listing the same stop several times on a bus route so the line looks longer than it is.

### route flapping
**Meaning:** A route being withdrawn and announced again repeatedly, usually because of an unstable link or session. Each change makes routers recalculate and spread updates, and route dampening can suppress a route that flaps too often.
**Usage:** "That prefix has been flapping all morning, find the unstable link behind it."
**Related:** link flapping, route dampening, convergence, BGP
**Plain:** A direction that keeps appearing and disappearing, making routers redo their work again and again.
**Simple:** A road sign that keeps being put up and taken down, so drivers never know which way to go.

### route filtering
**Meaning:** Rules that decide which routes a router accepts from a neighbor or announces to it, based on prefixes, AS path or communities. It keeps mistakes and false announcements from spreading.
**Usage:** "Without outbound route filtering we could leak one provider's routes to the other."
**Related:** prefix list, route map, route leak, RPKI
**Plain:** A checklist for directions, so only the expected ones are taken in or passed on.
**Simple:** A newspaper editor who prints only reports that pass the check.

### BGP route leak prevention (MANRS)
**Meaning:** Practices that stop a network from passing routes where they should not go, such as strict prefix filters and current contact data. MANRS is an initiative promoting shared routing security norms, which also cover validation such as RPKI and blocking spoofed source addresses.
**Usage:** "Before we add the second transit, let's get our filters in line with MANRS."
**Related:** route leak, RPKI, prefix list, route filtering
**Plain:** Good habits that network operators agree on so wrong directions don't spread across the internet.
**Simple:** Neighbors agreeing to check a notice before passing it on to the next street.

### full table vs partial table
**Meaning:** A router can receive the complete internet routing table from a provider, around a million IPv4 routes, or only a default route plus some prefixes. A full table allows finer path choice but needs much more memory.
**Usage:** "That router can't hold a full table, take a default route and the provider's own prefixes."
**Related:** BGP, default route, FIB, multihoming
**Plain:** Either the router learns directions to every network on the internet, or just a few plus "send the rest this way".
**Simple:** Carrying an atlas of the whole world, compared with a local map and a sign to the airport.

### tier 1, 2 and 3 provider
**Meaning:** An informal ranking. Tier 1 networks reach the whole internet through peering without buying transit, tier 2 networks peer but also buy transit, and tier 3 providers mainly buy transit and serve end customers.
**Usage:** "Our local ISP is basically tier 3, it buys transit from two bigger carriers."
**Related:** IP transit, peering, ISP, backbone
**Plain:** A rough ladder of internet companies: the biggest pay nobody for access, the smallest buy it from others.
**Simple:** Producers, wholesalers and corner shops, each buying from the level above.

### hot-potato and cold-potato routing
**Meaning:** Hot-potato routing hands traffic to the other network at the nearest exit, saving your own capacity. Cold-potato routing carries it on your network as close to the destination as possible, giving more control over quality.
**Usage:** "They do hot-potato routing, so our replies take a different path than the requests."
**Related:** BGP, asymmetric routing, peering, MED
**Plain:** Either a network gets rid of data as quickly as possible, or holds on to it until near the goal.
**Simple:** Handing a parcel to the other courier at the first depot, or driving it almost to the door yourself.

### blackhole route (null route)
**Meaning:** A route that sends matching packets to a null interface, where they are silently discarded. It is used to drop attack traffic, sometimes by asking the upstream provider, and to prevent loops for unused ranges.
**Usage:** "Null route that target address upstream before the flood takes the whole link down."
**Related:** DDoS, remotely triggered blackholing, routing loop, static route
**Plain:** A direction that leads nowhere on purpose: data for those addresses is thrown away.
**Simple:** Marking an address so the mail room drops its letters straight into the shredder.

### floating static route
**Meaning:** A static route given a worse administrative distance than the preferred one, so it stays out of the routing table until the preferred route disappears.
**Usage:** "Add a floating static route over the LTE interface with a higher distance."
**Related:** administrative distance, static route, failover, route tracking
**Plain:** A spare direction that waits in the background and is only used when the usual one is gone.
**Simple:** A spare key under the mat that you only reach for when yours is missing.

### route tracking (IP SLA)
**Meaning:** Tying a static route to an active test, such as pinging a target through the link. If the test fails the router removes the route, even though the interface still looks up. Cisco devices do this with IP SLA and object tracking.
**Usage:** "The port stays up when the provider fails, so we need route tracking."
**Related:** IP SLA, floating static route, failover, health check
**Plain:** The router keeps testing whether a path really works and stops using it when the test fails.
**Simple:** Calling ahead to check a shop is open, instead of assuming it is because the road is clear.

### usable hosts (subnet size)
**Meaning:** The addresses a subnet can assign to devices. In an ordinary IPv4 subnet it is the block size minus two, for the network and broadcast addresses, so a /24 has 254. Cloud platforms often reserve a few more.
**Usage:** "A /28 gives you 14 usable hosts, and the gateway takes one of them."
**Related:** broadcast address, network address, CIDR notation, subnet calculator
**Plain:** How many devices actually fit in a network range, after the special addresses are set aside.
**Simple:** A 16-seat table where two seats are reserved, leaving 14 for guests.

### /31 and /32 networks
**Meaning:** A /32 names exactly one address, used for loopbacks, single-host routes and firewall rules. A /31 holds two addresses for a point-to-point link, with no network or broadcast address wasted.
**Usage:** "Use a /31 on the router link and a /32 for the loopback."
**Related:** point-to-point link, loopback interface, host route, CIDR notation
**Plain:** Tiny address ranges: one for a single device, and one with just two for a direct cable between two routers.
**Simple:** A single-seat booth and a table for exactly two.

### wildcard mask
**Meaning:** A mask used in Cisco access lists and OSPF statements where 0 bits must match and 1 bits are ignored, usually the inverse of the subnet mask. For a /24 it is 0.0.0.255.
**Usage:** "You typed a subnet mask in the ACL, it wants the wildcard mask."
**Related:** subnet mask, access control list, OSPF, CIDR notation
**Plain:** A pattern telling a router which parts of an address it must compare and which it can skip.
**Simple:** A form with some boxes you must fill exactly and others marked "anything goes".

### classful addressing (class A, B, C)
**Meaning:** The early IPv4 scheme where an address's first bits fixed its network size: class A with /8, B with /16 and C with /24. CIDR replaced it with any prefix length, though the names still slip into speech.
**Usage:** "People say class C, but what they mean is a /24."
**Related:** CIDR notation, IPv4 address, subnetting, prefix length
**Plain:** An old system with only a few fixed network sizes, which wasted many addresses.
**Simple:** Shirts sold only in huge, large and small, until made-to-measure arrived.

### reserved address ranges
**Meaning:** IP blocks set aside for special purposes, such as private networks, loopback, link-local, multicast and documentation (for example 192.0.2.0/24). Many of them must not appear as public destinations.
**Usage:** "Use a documentation range in the README, not some random real address."
**Related:** private IP range, loopback, multicast, link-local address
**Plain:** Certain address numbers are kept for special jobs and are not given to ordinary internet users.
**Simple:** Like phone numbers set aside for emergencies or for use in films.

### IPv6 address shortening (::)
**Meaning:** IPv6 addresses may drop leading zeros in each group, and one run of consecutive all-zero groups can be replaced by ::. It may appear only once, or the address would be ambiguous.
**Usage:** "2001:db8::1 is the same address as the long form with all the zeros."
**Related:** IPv6, hexadecimal, loopback, address notation
**Plain:** Long internet addresses can be written shorter by leaving out zeros in a set way.
**Simple:** Writing "1 million" instead of all the zeros, but only one skip is allowed per address.

### global unicast address (GUA)
**Meaning:** A publicly routable IPv6 address for a single interface, currently handed out from the 2000::/3 range. Being routable does not mean it is open, since a firewall still decides what may reach it.
**Usage:** "The phone has a global unicast address, so check the IPv6 firewall rules too."
**Related:** link-local address, unique local address, IPv6 prefix, firewall
**Plain:** A newer-style internet address that is unique worldwide, so traffic can be directed straight to the device.
**Simple:** A full street address with country, not just "the second room upstairs".

### EUI-64 (interface identifier)
**Meaning:** A way of making the 64-bit host part of an IPv6 address from a 48-bit MAC address, by inserting FF:FE in the middle and flipping one bit. Because it can track a device, systems often use random or stable opaque identifiers instead.
**Usage:** "Spot the ff:fe in the middle, that address was built with EUI-64."
**Related:** MAC address, SLAAC, privacy extensions, IPv6
**Plain:** A recipe that builds part of a device's address from its hardware number, which is less private.
**Simple:** Making your username from your passport number: unique, but easy to follow around.

### IPv6 transition (dual stack, tunnels, translation)
**Meaning:** Methods for running IPv4 and IPv6 side by side. Dual stack runs both, tunnels carry one inside the other and translation such as NAT64 lets IPv6-only clients reach IPv4 services.
**Usage:** "We'll go dual stack first, and test that nothing in the app hardcodes IPv4."
**Related:** dual stack, NAT64, tunneling, DNS64
**Plain:** Ways to move to the newer internet addresses while still reaching everything that uses the old ones.
**Simple:** During a currency change you accept both, or exchange one for the other at the counter.

### native VLAN
**Meaning:** On an 802.1Q trunk, the VLAN whose frames are sent without a tag. Both ends must agree, otherwise untagged traffic lands in the wrong network. Using an otherwise unused VLAN for it is a common hardening step.
**Usage:** "The native VLAN differs on the two ends, that's why management traffic leaks across."
**Related:** trunk port, 802.1Q, VLAN tag, VLAN mismatch
**Plain:** The one virtual network on a shared link whose data travels without a label.
**Simple:** In a pile of color-tagged laundry, untagged items go into one agreed basket.

### VLAN tag (VLAN ID)
**Meaning:** A field added to an Ethernet frame by 802.1Q that carries a 12-bit VLAN number from 1 to 4094, so one link can keep several networks apart.
**Usage:** "The frames arrive untagged, the server expects VLAN ID 30."
**Related:** 802.1Q, trunk port, access port, native VLAN
**Plain:** A small number stuck on each piece of data saying which virtual network it belongs to.
**Simple:** Colored wristbands that show which group each person on a shared bus belongs to.

### voice VLAN
**Meaning:** A separate VLAN for desk phones, often on the same switch port as the PC plugged in behind the phone. The phone tags its traffic, which makes it easy to prioritize and keep apart.
**Usage:** "The phone boots but won't register, the port is missing the voice VLAN."
**Related:** VoIP, quality of service, LLDP, access port
**Plain:** Office phones get their own virtual network, so calls can be given priority.
**Simple:** One corridor with a separate marked lane just for urgent messengers.

### VLAN mismatch
**Meaning:** A configuration error where the two ends of a link, or a port and its device, expect different VLANs, tagged or untagged. Hosts then cannot reach their gateway or end up in the wrong network although the link is up.
**Usage:** "Link is up but no DHCP, smells like a VLAN mismatch."
**Related:** trunk port, native VLAN, access port, DHCP
**Plain:** Two connected sockets disagree about which virtual network the traffic belongs to, so nothing arrives properly.
**Simple:** Two people plugged into the same intercom but switched to different channels.

### spanning tree root bridge
**Meaning:** The switch that Spanning Tree elects, by lowest bridge ID, as the reference point for all paths. Others keep their best path toward it, so set its priority deliberately on a core switch.
**Usage:** "Some old access switch became root bridge, no wonder traffic takes the long way."
**Related:** Spanning Tree Protocol, bridge priority, blocked port, core switch
**Plain:** One switch is chosen as the center, and the others arrange their paths around it to avoid circles.
**Simple:** A family tree needs one ancestor at the top, from which every line is traced.

### blocked port (STP port states)
**Meaning:** A switch port that Spanning Tree keeps from forwarding data so no loop forms, while it still listens to protocol messages. It can take over if the active path fails. RSTP calls this state discarding.
**Usage:** "The port is blocking on purpose, it's the redundant link."
**Related:** Spanning Tree Protocol, RSTP, root port, switching loop
**Plain:** A connection held in reserve on purpose, so data cannot run in circles.
**Simple:** A gate kept closed on a ring road, opened only if the other way is blocked.

### switching loop (broadcast storm)
**Meaning:** Two or more paths between switches without loop protection let broadcast frames circle and multiply endlessly, since Ethernet frames have no hop limit. Links saturate, address tables thrash and the segment stops working.
**Usage:** "Someone patched two wall sockets together and we got a broadcast storm."
**Related:** Spanning Tree Protocol, broadcast, MAC address table, storm control
**Plain:** Messages go round and round between network boxes, multiplying until nothing else gets through.
**Simple:** A microphone too close to its speaker: the sound feeds itself until there is only screeching.

### MLAG (multi-chassis link aggregation)
**Meaning:** Two physical switches cooperate so that a server or switch can bundle links to both as if they were one device. All links carry traffic and one switch can fail. Vendors implement it under various names.
**Usage:** "Put the server's two ports in an MLAG, then we can reboot either switch."
**Related:** link aggregation, LACP, redundancy, switch stack
**Plain:** Two switches pretend to be one, so a device can use connections to both at once.
**Simple:** Two tellers sharing one line and one account book: either can go on break.

### TRILL and SPB
**Meaning:** Layer 2 technologies that use link-state routing to find paths between switches, so redundant links can carry traffic where Spanning Tree would block them. TRILL comes from the IETF, SPB is IEEE 802.1aq.
**Usage:** "TRILL and SPB show up in exam questions, most new designs we see use VXLAN instead."
**Related:** Spanning Tree Protocol, IS-IS, VXLAN, equal-cost multipath
**Plain:** Smarter ways for switches to find paths, which use the spare cables instead of leaving them idle.
**Simple:** Opening every road with good signs, rather than closing some to stop people driving in circles.

### multicast group (224.0.0.0/4)
**Meaning:** An IP address from the multicast range that receivers join to get a copy of traffic sent to it. The network duplicates packets only where paths split, which suits discovery, routing protocols and video distribution.
**Usage:** "The receivers aren't getting the stream, did they actually join the group?"
**Related:** IGMP, IGMP snooping, PIM, broadcast
**Plain:** A shared address that interested devices subscribe to, so one sent message reaches all of them.
**Simple:** A radio station: it sends once, and only those tuned in receive it.

### IGMP snooping
**Meaning:** A switch feature that watches IGMP membership messages and forwards multicast only to ports with interested receivers instead of flooding every port. It usually relies on a querier to keep memberships fresh.
**Usage:** "The stream stops after a few minutes, check there's an IGMP querier for the snooping."
**Related:** multicast group, IGMP, IGMP querier, flooding
**Plain:** The switch listens for who asked for a broadcast-like stream and sends it only to them.
**Simple:** A paper carrier who notes which houses subscribed instead of leaving a copy at every door.

### directed broadcast
**Meaning:** A packet sent to the broadcast address of a remote subnet, meant to reach all its hosts. Routers block it by default because it has been abused to amplify attacks, though Wake-on-LAN setups sometimes need it.
**Usage:** "Wake-on-LAN from the other subnet fails because directed broadcast is off."
**Related:** broadcast address, Wake-on-LAN, smurf attack, IP helper
**Plain:** A message to everyone on another network, which is usually refused for safety.
**Simple:** A stranger asking to use the loudspeaker in someone else's building: normally the answer is no.

### proxy ARP
**Meaning:** A router answering ARP requests with its own hardware address on behalf of a host elsewhere, so the sender believes the target is local. It can hide wrong subnet masks and complicate troubleshooting.
**Usage:** "It only worked thanks to proxy ARP, the host's mask was wrong all along."
**Related:** ARP, default gateway, subnet mask, ARP table
**Plain:** The router answers for another device, saying "give it to me and I'll pass it on".
**Simple:** A receptionist accepting parcels for someone who works in another building.

### ARP cache (ARP table)
**Meaning:** The list a host or router keeps of recently learned IPv4 to MAC address pairs, so it need not ask before every packet. Entries expire, and a stale or false one misdirects traffic.
**Usage:** "We swapped the server's network card, clear the ARP cache on the router."
**Related:** ARP, MAC address, gratuitous ARP, ARP spoofing
**Plain:** A short memory of which hardware belongs to which local network address.
**Simple:** Remembering which desk a colleague sits at, until they move and you walk to the wrong one.

### DORA (Discover, Offer, Request, Acknowledge)
**Meaning:** The four DHCP messages by which an IPv4 device gets its address. The client broadcasts a Discover, a server sends an Offer, the client sends a Request for that offer, and the server confirms it with an Acknowledge.
**Usage:** "The capture shows Discover after Discover and no Offer, so the server never hears us or never answers."
**Related:** DHCP, DHCP relay, DHCP scope (address pool), broadcast
**Plain:** DORA is the short conversation a device has with the network to receive its address when it connects. DHCP is the system that hands out these addresses.
**Simple:** Asking for a cloakroom number: you call out, the attendant offers one, you say you take it, and the attendant writes it down.

### DHCP scope (address pool)
**Meaning:** The range of IP addresses a DHCP server may hand out in one subnet, together with settings such as lease time, gateway and DNS servers. When every address is leased, new devices get none.
**Usage:** "The guest scope is full, shorten the lease time or make the range bigger."
**Related:** DHCP, DHCP lease, subnet, DHCP reservation
**Plain:** It is the stock of network addresses that can be given to devices. If the stock runs out, the next device cannot get online.
**Simple:** A hotel has rooms 100 to 150 to give away. When all are taken, the next guest is turned away.

### DHCP options (option 82, option 43)
**Meaning:** Extra numbered fields in DHCP messages that carry settings besides the address. Option 43 holds vendor-specific data, often telling access points where their controller is. Option 82 is added by a relay or switch to say which port or circuit a request came from.
**Usage:** "Set option 43 on that scope, otherwise the new access points can't find the controller."
**Related:** DHCP, DHCP relay, DHCP snooping, wireless LAN controller
**Plain:** Along with its address, a device can receive more instructions, and network equipment can add notes about where a request came from.
**Simple:** A welcome packet at a new job: besides your desk number, it says where to report and who to contact.

### PXE boot (network boot)
**Meaning:** A way for a computer to start from the network instead of its own disk. The network card asks DHCP for an address and the location of a boot file, downloads it, usually by TFTP, and runs it.
**Usage:** "Set the new machines to PXE boot and the installer comes straight from the server."
**Related:** DHCP, TFTP, boot server, Wake-on-LAN
**Plain:** A computer can switch on and load its operating system from another machine over the cable. PXE stands for Preboot Execution Environment.
**Simple:** Instead of reading from its own recipe book, a new cook phones head office and gets the instructions for the day.

### NTP stratum
**Meaning:** A number showing how many steps an NTP time server is from a reference clock. A device such as a GPS receiver is stratum 0, the server attached to it is stratum 1, and each further hop adds one. Stratum 16 means not synchronized.
**Usage:** "That box reports stratum 16, so it has lost its time source and nobody should sync from it."
**Related:** NTP, clock drift, reference clock, PTP
**Plain:** It tells how directly a time server gets its time from a very exact clock. NTP is the Network Time Protocol that keeps computer clocks in step.
**Simple:** News passed along: one person saw it happen, the next heard it from them, and each retelling is one step further from the source.

### intent-based networking
**Meaning:** A way of running networks where an operator states the wanted result, such as "finance cannot reach guest devices", and software turns it into device configuration. The system then keeps checking that the live network still matches the stated intent.
**Usage:** "We declare the segmentation policy once and the controller flags any switch that drifts from it."
**Related:** network automation, SDN, configuration drift, network controller
**Plain:** You tell the network what you want to happen, and software works out the settings for each device.
**Simple:** You set a thermostat to 21 degrees instead of turning the heater on and off yourself.

### VRF leaking
**Meaning:** Deliberately copying selected routes between VRFs, which are separate routing tables on one router. It lets otherwise isolated networks reach a shared service such as DNS or the internet. Filters decide which routes cross.
**Usage:** "Leak only the DNS server prefix into the tenant VRF, not the whole management table."
**Related:** VRF, route target, route filtering, network segmentation
**Plain:** Networks that are normally kept apart are allowed to see a few chosen destinations of each other. VRF means virtual routing and forwarding.
**Simple:** Two offices keep separate phone directories but both copy in the number of the shared reception desk.
