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