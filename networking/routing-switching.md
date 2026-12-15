### BGP (Border Gateway Protocol)
**Meaning:** Exterior gateway protocol that exchanges routing information between autonomous systems on the internet.
**Usage:** "BGP is the protocol that makes the internet route between ASes."
**Related:** ASN, path attributes, route reflection, confederation

### ASN (Autonomous System Number)
**Meaning:** Unique identifier for a network or organization under single administration, used in BGP routing.
**Usage:** "Our ASN is 64512: we announce our prefixes to upstreams."
**Related:** BGP, autonomous system, IGP, routing

### IXP (Internet Exchange Point)
**Meaning:** Physical infrastructure where multiple networks exchange traffic via BGP, reducing transit costs and improving routing efficiency.
**Usage:** "The NYC IXP provides 100Gbps of peering capacity for local traffic exchange."
**Related:** Peering, settlement-free, interconnection, L2 switch

### Peering
**Meaning:** Bilateral agreement between networks to exchange traffic directly, often at IXPs, without paying for transit.
**Usage:** "We established peering with the content provider at the LA IXP."
**Related:** Settlement-free, IXP, transit, peering policy

### OSPF (Open Shortest Path First)
**Meaning:** Interior gateway protocol using link-state advertising to calculate shortest-path tree within an autonomous system.
**Usage:** "OSPF area 0 is the backbone: all other areas connect to it."
**Related:** Dijkstra, SPF, area, link-state, router ID

### IS-IS (Integrated Intermediate System-to-Intermediate System)
**Meaning:** Link-state interior gateway protocol originally designed for IP, widely used in large ISP and enterprise networks.
**Usage:** "IS-IS floods LSPs across the backbone: it scales to service provider networks."
**Related:** CLNS, LSP, area, level 1/level 2, metric

### VLAN (Virtual LAN)
**Meaning:** Logical grouping of devices on the same switch as if they were on separate physical networks, isolated at Layer 2.
**Usage:** "Put the VoIP phones on VLAN 10: separate from the data VLAN."
**Related:** 802.1Q, tagging, broadcast domain, segmentation

### STP (Spanning Tree Protocol)
**Meaning:** Layer 2 protocol that prevents bridge loops by blocking redundant paths and creating a spanning tree.
**Usage:** "STP reconverged in 30 seconds after the link failure."
**Related:** Root bridge, port cost, blocking, forwarding, BPDU

### Route Table
**Meaning:** Data structure on a router or host listing the next-hop or exit interface for each destination network.
**Usage:** "The main route table sends 0.0.0.0/0 to the default gateway."
**Related:** Kernel routing, gateway, interface, metric

### VRF (Virtual Routing and Forwarding)
**Meaning:** Independent routing table instance, allowing overlapping IP domains within a single device.
**Usage:** "The customer VRF isolates the tenant's routes from the global table."
**Related:** VRF-lite, MPLS VPN, isolation, route distinguisher

### Anycast
**Meaning:** Addressing scheme where multiple nodes share the same IP address, traffic routed to the nearest or best node.
**Usage:** "Anycast DNS delivers the query to the geographically closest replica."
**Related:** Unicast, multicast, anycast routing, anycast prefix

### MPLS (Multiprotocol Label Switching)
**Meaning:** Packet-forwarding technique using short labels instead of long network addresses to speed up transit.
**Usage:** "MPLS TE tunnels route traffic around congestion: fast reroute in under 50ms."
**Related:** Label, LSP, tag swap, RSVP-TE, forwarding equivalence class

### SDN (Software-Defined Networking)
**Meaning:** Network control plane separated from the data plane, programmatically configuring forwarding behavior.
**Usage:** "The SDN controller pushes flow rules to the switches: policy-based routing."
**Related:** Controller, southbound API, OpenFlow, northbound, orchestration

### LSP (Label-Switched Path)
**Meaning:** Virtual path through an MPLS network, labeled packets forwarded based on the label swapping operation.
**Usage:** "The LSP carries the customer's traffic through the MPLS core: hop-by-hop forwarding."
**Related:** MPLS, label, swap, hop, core

### Tag Swap
**Meaning:** MPLS operation where the incoming label is replaced with an outgoing label at each LSR.
**Usage:** "The LSR performs a tag swap: the outgoing label directs the packet to the next hop."
**Related:** LSR, label, incoming, outgoing, forwarding

### FEC (Forwarding Equivalence Class)
**Meaning:** Group of packets that are forwarded similarly through the MPLS network, often based on destination.
**Usage:** "The FEC determines the label: packets with the same destination share the FEC."
**Related:** Label, grouping, MPLS, destination, classification

### Pseudo-wire
**Meaning:** Emulation of a wired connection (Ethernet, TDM) over a packet-switched network using MPLS.
**Usage:** "The pseudo-wire emulates the leased line: site-to-site emulation over IP."
**Related:** Emulation, emulated service, MPLS, Ethernet

### VPLS (Virtual Private LAN Service)
**Meaning:** MPLS-based service that emulates a LAN across a service provider network, connecting multiple sites.
**Usage:** "VPLS connects the branch offices as if they were on the same local network."
**Related:** Ethernet, multipoint, MPLS, site connection

### VLL (Virtual Leased Line)
**Meaning:** Point-to-point MPLS service emulating a leased line between two sites.
**Usage:** "VLL provides a deterministic, emulated point-to-point link over the provider network."
**Related:** Point-to-point, MPLS, leased line, emulation

### BGP Route Reflector
**Meaning:** Router that reduces the number of BGP peerings in a large AS by reflecting routes to client routers.
**Usage:** "The route reflector eliminates full mesh: clients learn routes from the reflector."
**Related:** AS, iBGP, mesh, client, scoping

### Confederations
**Meaning:** BGP scalability technique dividing a large AS into smaller sub-ASs, reducing iBGP mesh complexity.
**Usage:** "The AS is divided into confederations: internal routes stay within the group."
**Related:** iBGP, sub-AS, hierarchy, scalability

### Route Dampening
**Meaning:** BGP mechanism that suppresses flapping routes, assigning a penalty that decays over time.
**Usage:** "Route dampening suppresses the flapping prefix: the penalty decays."
**Related:** Penalty, history, history state, convergence

### MED (Multi-Exit Discriminator)
**Meaning:** BGP attribute sent from one AS to another, indicating the preferred entry point into the AS.
**Usage:** "The MED value influences the incoming path: lower is preferred."
**Related:** Incoming path, exit, attribute, preference

### LOCAL_PREF
**Meaning:** BGP attribute indicating the preferred exit point within an AS, set locally and propagated to iBGP peers.
**Usage:** "The LOCAL_PREF is 100: the outbound path is preferred."
**Related:** Outbound path, attribute, weight, internal

### BGP Prefix
**Meaning:** IP network prefix (e.g., 10.0.0.0/8) advertised in BGP, carrying routing information.
**Usage:** "The /8 prefix is advertised with AS path and MED: the upstreams receive it."
**Related:** Network, advertisement, attribute, AS path

### BGP Withdraw
**Meaning:** BGP message that removes a previously advertised prefix from the table, indicating it's no longer available.
**Usage:** "The withdraw message removes the prefix: the route is withdrawn from peers."
**Related:** Withdraw, advertisement, removal, unreachable

### BGP Attribute
**Meaning:** Path parameter carried in BGP UPDATE messages, influencing route selection and policy.
**Usage:** "The attributes include NEXT_HOP, MED, LOCAL_PREF, and AS PATH."
**Related:** UPDATE, path, selection, policy, influence

### BGP Decision Process
**Meaning:** Ordered steps BGP uses to select the best route from multiple candidates, based on attributes.
**Usage:** "The decision process walks the attributes: LOCAL_PREF first, then AS PATH."
**Related:** Selection, attributes, best path, comparison

### BGP Route Server
**Meaning:** Scalable iBGP design where routers communicate with a route server, avoiding full mesh requirements.
**Usage:** "The route server collects all routes: spokes connect to the reflector, not each other."
**Related:** iBGP, mesh, reflector, scalable, design

### BGP Default Free Zone
**Meaning:** Conceptual area of the internet where BGP routing is fully consistent and no default-free routing exists.
**Usage:** "The DFZ is the backbone of the internet: every prefix has a known route."
**Related:** Internet, routing, consistency, global table

### IRDP (Internet Router Discovery Protocol)
**Meaning:** ICMP-based protocol allowing routers to discover each other on a local network, obsolete replaced by ND in IPv6.
**Usage:** "IRDP was used for router discovery: superseded by NDP in IPv6."
**Related:** ICMP, router, discovery, obsolete, IPv6

### RD (Route Distinguisher)
**Meaning:** MPLS-VPN identifier prepending to a route to distinguish overlapping VPNv4 addresses.
**Usage:** "The RD separates the customer's routes: different VPNs can share the same prefix."
**Related:** VPNv4, overlap, distinguish, import/export

### RT (Route Target)
**Meaning:** BGP extended community used to import and export routes between VRFs in MPLS VPNs.
**Usage:** "The RT 65000:1 imports the route: the VRF accepts the prefix."
**Related:** VRF, import, export, extended community, routing

### BGP Large Community
**Meaning:** 32-bit BGP extended community used for wide-scale policy routing, often across multiple ASes.
**Usage:** "The large community 12345:67890:999 marks the route for marketing policy."
**Related:** Extended community, policy, 32-bit, wide-scale

### BGP ALG (Address Family Legacy Gateway)
**Meaning:** NOT a standard term: this appears to be a confusion with ALG (Application Layer Gateway) in NAT contexts.
**Usage:** N/A: clarify BGP uses Address Families (IPv4/IPv6), not ALG.
**Related:** Address Family, IPv4, IPv6, BGP

### BGP PIC (Prefix Independent Convergence)
**Meaning:** Fast reroute technique that pre-computes a backup path independent of the primary prefix, enabling sub-50ms convergence.
**Usage:** "PIC enables sub-50ms failover: the backup path is pre-computed."
**Related:** Reroute, backup, convergence, sub-50ms, LFA

### LFA (Loop-Free Alternate)
**Meaning:** Fast reroute technique computing a backup next-hop that avoids loops, used when the primary link fails.
**Usage:** "LFA provides a backup next-hop: traffic switches without recomputing the full route."
**Related:** Reroute, backup, convergence, loop-free, protection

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