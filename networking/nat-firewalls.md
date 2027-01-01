### NAT (Network Address Translation)
**Meaning:** Technique translating private source addresses to a public address at the gateway, conserving IPv4 address space.
**Usage:** "The router performs NAT: internal hosts use 10.0.0.0/8 but appear as 203.0.113.5."
**Related:** PAT, overload, inside/outside, static NAT
**Plain:** A router swaps the private addresses of devices inside a home or office for one public address on the way out, and swaps them back for replies. Many devices share fewer public addresses.
**Simple:** Everyone in an apartment block mails letters with the building's address. The doorman sorts replies back to the right flats.

### PAT (Port Address Translation)
**Meaning:** NAT variant mapping multiple private addresses to a single public address using distinct port numbers.
**Usage:** "PAT on the firewall lets 50 users share one public IP with unique source ports."
**Related:** NAT, overload, port mapping, many-to-one
**Plain:** A kind of address translation where many inside devices share one public address. The router tells their traffic apart by giving each connection a different port number.
**Simple:** A hotel has one phone number. Each guest's call goes out with a different extension, so callbacks reach the right room.

### Port Forwarding
**Meaning:** Inbound traffic directed to a specific internal host based on destination port number.
**Usage:** "Forward port 443 to the internal web server: the firewall rule."
**Related:** Static NAT, DMZ, port trigger, hairpinning
**Plain:** A router rule sending incoming traffic for a certain port number to a specific device inside the network.
**Simple:** Mail marked "Apartment 4" at the building door is always carried up to Apartment 4, while other mail goes elsewhere.

### ACL (Access Control List)
**Meaning:** Ordered set of permit/deny rules filtering traffic based on source, destination, protocol, or port.
**Usage:** "The ACL denies outbound SSH from the guest Wi-Fi subnet."
**Related:** Permit, deny, standard/extended, numbered
**Plain:** An ordered list of allow and block rules a network device checks against traffic by source, destination, type or port. The first matching rule decides what happens.
**Simple:** A bouncer reads a list from the top: "Staff: in. Guests after midnight: out. Everyone else: in." The first match decides.

### WAF (Web Application Firewall)
**Meaning:** Specialized firewall inspecting HTTP/80 traffic for application-layer attacks like SQL injection or XSS.
**Usage:** "The WAF blocked the malicious payload before it reached the app server."
**Related:** OWASP, rule set, rate limiting, virtual patching
**Plain:** A filter in front of a website that inspects incoming web requests for known attack patterns, such as tricks aimed at its database, and blocks them before they reach the site.
**Simple:** A mailroom clerk opens each letter to a company and throws out any containing suspicious instructions before they reach the staff.

### IDS (Intrusion Detection System)
**Meaning:** Monitor that observes network traffic and alerts on suspicious activity without blocking.
**Usage:** "The IDS raised an alert on the known C2 beacon pattern."
**Related:** Signature-based, anomaly-based, false positive, alert
**Plain:** A monitor that watches network traffic and raises an alert when it sees suspicious activity. It only warns and does not block anything itself.
**Simple:** A security camera spots someone trying door handles and beeps the guard. The camera itself doesn't lock any doors.

### IPS (Intrusion Prevention System)
**Meaning:** Active security device that detects and blocks suspicious traffic in real time.
**Usage:** "The IPS dropped the exploit attempt: signature match in the packet payload."
**Related:** IDS, prevention, reactive, signature
**Plain:** A security device that sits in the path of network traffic, spots suspicious activity and blocks it as it happens, rather than only raising an alert.
**Simple:** A guard at the door checks each visitor and turns away anyone carrying a crowbar, right there on the spot.

### Stateful Inspection
**Meaning:** Firekeeping track of connection state to determine if a packet is part of an established conversation.
**Usage:** "Stateful inspection allows the return packet: the SYN-ACK was seen earlier."
**Related:** Session tracking, context, dynamic, compared to stateless
**Plain:** A firewall remembers which conversations were started from inside. Incoming messages that belong to one of those conversations are let in; unexpected ones are blocked.
**Simple:** A doorman remembers you ordered a pizza, so the delivery person gets in. An unexpected stranger is turned away.

### Extended ACL
**Meaning:** ACL filtering on source/destination IP, protocol, and port numbers for granular control.
**Usage:** "Extended ACL 101 permits TCP 22 from the management subnet only."
**Related:** Standard ACL, number, interface, inbound/outbound
**Plain:** A rule list that filters traffic by both sender and destination address, plus the kind of traffic and port, allowing very precise allow or block decisions.
**Simple:** A guard's list says: "Only the IT team, only to the server room, only through the side door."

### Named ACL
**Meaning:** ACL identified by a descriptive name rather than a number, easier to manage and modify.
**Usage:** "The named ACL 'block-guest' denies the guest subnet from the core network."
**Related:** Numbered ACL, name, identifier, manageability
**Plain:** A rule list identified by a descriptive name instead of a number, making it easier to recognize and edit.
**Simple:** A folder labelled "Guest rules" is easier to find and update than one labelled "Folder 101".

### PACL (Port ACL)
**Meaning:** ACL applied to a specific interface port, filtering traffic entering or leaving that port.
**Usage:** "The PACL on the switchport blocks the unauthorized device: port security."
**Related:** Interface, port, inbound/outbound, security
**Plain:** A rule list attached to one specific socket on a switch, checking traffic that passes through that socket.
**Simple:** A rule taped beside one office door: "Only staff badges here." Other doors keep their own rules.

### VACL (VLAN ACL)
**Meaning:** ACL applied to all traffic within a VLAN, regardless of source/destination port.
**Usage:** "The VACL on VLAN 10 forces traffic to the IDS: mirroring."
**Related:** VLAN, all traffic, monitoring, traffic mirroring
**Plain:** A rule list applied to all traffic inside one separated section of a network (VLAN), no matter which socket it uses.
**Simple:** A rule posted for the whole third floor applies to every room on it, whichever door you came through.

### Rogue Device Detection
**Meaning:** Feature identifying unauthorized devices connected to the network, often via DHCP snooping.
**Usage:** "Rogue device detection found the unauthorized switch: port shutdown."
**Related:** DHCP snooping, unauthorized, port security, detection
**Plain:** A feature that spots devices plugged into the network without permission, often by noticing unapproved equipment handing out addresses.
**Simple:** A teacher notices an extra laptop on the class network nobody signed in, and flags it.

### DHCP Snooping
**Meaning:** Feature untrusting DHCP messages from unapproved sources, building a binding table for security.
**Usage:** "DHCP snooping binds the MAC-IP pair: prevents DHCP spoofing."
**Related:** Binding table, untrusted, spoofing, trusted
**Plain:** A switch feature that ignores address-assigning messages (DHCP) from unapproved sources and keeps a table of which device got which address on which socket.
**Simple:** Only the front desk may hand out locker keys. The guard ignores anyone else offering keys and logs who got which locker.

### Dynamic ARP Inspection
**Meaning:** Validating ARP packets against a DHCP snooping binding table, preventing ARP spoofing.
**Usage:** "DAI drops the ARP response: the MAC-IP mismatch is untrusted."
**Related:** ARP, binding table, spoofing, validation
**Plain:** A switch checks each local address announcement (ARP) against its table of approved device-address pairs and drops any that don't match, blocking fake announcements.
**Simple:** A guard compares each "I live in room 5" claim with the official room list and stops anyone whose claim doesn't match.

### IP Source Guard
**Meaning:** Port security feature restricting IP traffic to source addresses authorized by DHCP snooping or static binding.
**Usage:** "IP Source Guard filters the traffic: only the authorized source IP is allowed."
**Related:** DHCP snooping, binding, source IP, port security
**Plain:** A switch feature letting traffic through a socket only if its sender address is one approved for that socket, from the address table or a fixed setting.
**Simple:** Letters leaving a mailbox must show that box's own return address. Any other return address gets stopped.

### CoPP (Control Plane Policing)
**Meaning:** Rate-limiting traffic to the control plane, protecting the router/switch CPU from flood attacks.
**Usage:** "CoPP rate-limits the SSH access: the CPU stays available under flood."
**Related:** Control plane, rate-limit, flood, CPU protection
**Plain:** A router or switch caps how much traffic reaches its own processor (the part that handles its internal decisions), so a flood can't overload it and it keeps working.
**Simple:** A manager's assistant lets only a few calls per minute through to the manager, so the manager can keep running the shop.

### Management Plane Protection
**Meaning:** Hierarchical set of features (CoPP, PACL, DAI) securing the management plane of a device.
**Usage:** "MPP separates management traffic: the CLI is isolated from data plane floods."
**Related:** Management, CoPP, PACL, isolation
**Plain:** A set of features that protect the parts of a network device used to control and configure it, keeping admin access available and limited to approved sources.
**Simple:** The shop's office door stays locked and reachable only from the back hall, so a crowded shop floor can't block the manager.

### Egress Filtering
**Meaning:** Outbound traffic controls limiting what internal hosts can send to external destinations.
**Usage:** "Egress filtering prevents infected hosts from calling back to the C2 server."
**Related:** Ingress, policy, outbound, perimeter
**Plain:** Rules controlling what traffic devices inside a network may send out to the internet, so an infected device can't freely contact outside servers.
**Simple:** An office mailroom checks outgoing letters and stops ones addressed to unknown places.

### Ingress Filtering
**Meaning:** Inbound traffic controls verifying that source addresses are authorized for the network segment.
**Usage:** "Ingress filtering drops packets with source addresses from other subnets: anti-spoofing."
**Related:** Anti-spoofing, source validation, inbound, perimeter
**Plain:** Rules that check incoming traffic and drop messages whose sender address doesn't belong to where they came from, stopping faked sender addresses.
**Simple:** A letter postmarked from your own town claims to be from overseas. The sorter spots the mismatch and bins it.

### Unicast Reverse Path Forwarding
**Meaning:** Checking that the source address of a packet can be reached via the incoming interface, preventing spoofing.
**Usage:** "uRPF verifies the source: the packet is dropped if the reverse path fails."
**Related:** Source validation, spoofing, anti-spoofing, interface
**Plain:** A router checks whether it would send replies to a message's sender back out the same connection the message arrived on. If not, the sender address is likely faked and the message is dropped.
**Simple:** A guard at the north gate sees a visitor claiming to live south of town. That doesn't add up, so they're turned away.

### BCP38 (Best Current Practice 38)
**Meaning:** Network anti-spoofing framework recommending ISPs filter customer traffic to prevent IP source address spoofing.
**Usage:** "ISPs implement BCP38: customer traffic is filtered for spoofed sources."
**Related:** Anti-spoofing, source validation, ISP, egress
**Plain:** A widely recommended practice that internet providers filter their customers' outgoing traffic, dropping messages with sender addresses the customer doesn't own.
**Simple:** The post office refuses to send your letter if the return address isn't yours.

### BCP84 (Best Current Practice 84)
**Meaning:** Framework for network operators to deploy anti-spoofing and anti-flooding mitigations at the network edge.
**Usage:** "BCP84 guides the deployment of uRPF and CoPP at the network edge."
**Related:** Anti-spoofing, flood mitigation, edge deployment, best current practice
**Plain:** A recommended practice for network operators to filter traffic at their network's edge, dropping packets whose sender address could not really come from that direction.
**Simple:** Every entrance of a building checks that visitors' badges match where they say they're from, and turns away mismatches.

### Port Security
**Meaning:** Switch feature restricting which MAC addresses can learn on a given port, preventing MAC flooding.
**Usage:** "Port security allows only the authorized MAC: the port shuts down on violation."
**Related:** MAC, learning, violation, shutdown
**Plain:** A switch feature limiting which device IDs (MAC addresses) may use a given socket. An unknown device can be blocked or shut the socket down.
**Simple:** A parking spot allows only the car with plate ABC. If any other car pulls in, the barrier locks and nobody can park there.

### Storm Control
**Meaning:** Feature suppressing traffic bursts (broadcast, multicast, unknown unicast) that would flood the network.
**Usage:** "Storm control suppresses the broadcast storm: the threshold is 20% of link bandwidth."
**Related:** Broadcast, threshold, link, suppression
**Plain:** A switch feature that holds back sudden bursts of traffic sent to many devices at once once they pass a set level, so they can't flood the network.
**Simple:** A school intercom cuts off anyone shouting announcements nonstop, so classrooms can still hear each other.

### Multicast Filtering
**Meaning:** Controlling multicast traffic distribution, preventing unnecessary flooding of multicast streams.
**Usage:** "IGMP snooping forwards multicast only to interested receivers: efficient distribution."
**Related:** IGMP, multicast, receivers, distribution
**Plain:** Controlling where group broadcasts (multicast, one stream sent to many) go, so they reach only devices that want them instead of every device.
**Simple:** A radio station's concert is piped only into rooms that asked for it, not blasted through every room in the hotel.

### GVRP (GARP VLAN Registration Protocol)
**Meaning:** Protocol allowing switches to dynamically learn and propagate VLAN information, automating VLAN propagation.
**Usage:** "GVRP dynamically propagates the VLAN: the switch learns without manual config."
**Related:** VLAN, dynamic, propagation, automation
**Plain:** A protocol letting switches tell each other which separated network sections (VLANs) exist, so each switch learns them automatically instead of being set up by hand.
**Simple:** One office adds a new team name to its board, and the other offices' boards update themselves.

### MSTP (Multiple Spanning Tree Protocol)
**Meaning:** IEEE 802.1s extending STP to multiple VLANs, reducing convergence time and supporting load balancing.
**Usage:** "MSTP maps VLANs to instances: multiple spanning trees run concurrently."
**Related:** STP, VLAN, instance, load balancing
**Plain:** An extension of loop-prevention (spanning tree, which shuts spare cable paths) that runs several separate loop-free layouts, each covering a group of VLANs, so different groups can use different spare links.
**Simple:** A city closes some side streets to stop drivers circling, but buses and cars get different closures, so both roads stay busy.

### RSTP (Rapid Spanning Tree Protocol)
**Meaning:** IEEE 802.1w improving STP convergence time, rapidly transitioning ports to forwarding state.
**Usage:** "RSTP reconverges in under 1 second: STP takes 30 seconds or more."
**Related:** STP, convergence, port state, 802.1w
**Plain:** A faster version of loop-prevention (spanning tree) for switches. When a link changes, ports switch to passing traffic much more quickly than in the original method.
**Simple:** A road closes, and a detour sign goes up almost at once instead of after a long wait.

### BPDU Guard
**Meaning:** Feature disabling a port receiving BPDU frames, preventing accidental participation in STP.
**Usage:** "BPDU guard shuts down the port: the connected device should use edge ports."
**Related:** STP, port, disable, edge
**Plain:** A switch feature that shuts a socket if it receives loop-prevention messages (BPDUs), stopping a device plugged in there from joining the switches' layout decisions by accident.
**Simple:** A desk socket meant for a laptop shuts off when someone plugs in another switch, so it can't mess up the office network.

### PortFast
**Meaning:** Feature bringing a port immediately to forwarding state, bypassing STP listening/learning states.
**Usage:** "PortFast on the workstation port: the PC connects instantly."
**Related:** STP, listening, learning, instant forwarding
**Plain:** A switch feature letting a socket start passing traffic immediately, skipping the usual waiting steps of loop-prevention. Meant for sockets connected to single computers.
**Simple:** You plug in your laptop and it's online right away, instead of waiting while the switch double-checks.

### UplinkFast
**Meaning:** Feature quickly re-routing traffic upon a link failure in the spanning tree, prioritizing uplinks.
**Usage:** "UplinkFast transitions the backup port: the uplink failure is repaired quickly."
**Related:** STP, convergence, backup, prioritization
**Plain:** A switch feature that quickly moves traffic to a backup connection toward the main network when the main one fails, instead of waiting for the usual slow recalculation.
**Simple:** Your main road to the city closes, and you take the waiting back road immediately.

### BackboneFast
**Meaning:** Feature quickly detecting a core link failure and triggering faster spanning tree convergence.
**Usage:** "BackboneFast detects the core link failure: the spanning tree reconverges quickly."
**Related:** STP, convergence, core link, detection
**Plain:** A switch feature that notices sooner when a link deeper in the network has failed, so the loop-free layout is rebuilt faster.
**Simple:** A neighbor tells you the highway ahead is closed, so you reroute now instead of discovering it at the barrier.

### 802.1X
**Meaning:** Port-based network access control, authenticating devices before granting network access.
**Usage:** "802.1X with RADIUS authenticates the supplicant: access is granted upon success."
**Related:** Authentication, supplicant, RADIUS, port-based
**Plain:** A network access check: a device plugged into a socket or joining Wi-Fi must prove who it is before the network lets its traffic through.
**Simple:** At a gym entrance, you tap your membership card. Only after it's accepted does the turnstile let you in.

### MAC Authentication Bypass
**Meaning:** Fallback method authenticating a device by its MAC address when 802.1X is not supported.
**Usage:** "MAB uses the MAC address: the server authenticates and grants access."
**Related:** 802.1X, fallback, MAC, authentication
**Plain:** A network lets a device in based on its hardware address (a fixed ID built into its network card). This is the fallback for devices like printers that can't do the usual login check.
**Simple:** An office printer can't type a password, so the door guard checks the serial number stamped on it and waves it through.

### Web Authentication
**Meaning:** Browser-based authentication where the user is redirected to a login page upon first HTTP access.
**Usage:** "WebAuth redirects to the captive portal: the user enters credentials in the browser."
**Related:** Captive portal, browser, credentials, redirect
**Plain:** The first time you open a web page on the network, you are sent to a login page instead. After you sign in through the browser, you can reach other sites.
**Simple:** At a hotel, you open a news site but a hotel sign-in page appears. You type your room number, then the news loads.

### 802.1Q
**Meaning:** VLAN tagging standard, inserting a 4-byte tag into the Ethernet frame to identify the VLAN.
**Usage:** "The switch inserts 802.1Q tags: the VLAN is identified by the tag."
**Related:** Tagging, Ethernet, VLAN, identifier
**Plain:** A standard that adds a small label to each chunk of network data, saying which virtual network (a separate group sharing the same cables) it belongs to. Switches read the label to keep groups apart.
**Simple:** Every envelope in a shared mailroom gets a colored sticker. Red ones go only to sales desks, blue ones only to the warehouse.

### QinQ (802.1Q Double Tagging)
**Meaning:** stacking two 802.1Q tags to create a service provider VLAN over a customer VLAN.
**Usage:** "QinQ provides service provider transparency: the customer VLAN is stacked."
**Related:** 802.1Q, service provider, customer, double tag
**Plain:** An internet provider adds its own network label on top of the label a customer already put on each chunk of data. The provider routes by its outer label and leaves the customer's label untouched.
**Simple:** A courier puts your labeled box inside its own labeled crate. The courier only reads the crate; your label arrives unchanged inside.

### Private VLAN
**Meaning:** VLAN segmentation isolating ports within the same VLAN, restricting communication to specific ports.
**Usage:** "Community ports can communicate with the promiscuous port: isolated otherwise."
**Related:** Isolated, community, promiscuous, port restriction
**Plain:** Ports (the sockets devices plug into) inside one virtual network are split further so devices can't all talk to each other. Each port may only reach certain chosen ports.
**Simple:** Hotel rooms all share one hallway, but each guest's door only opens toward the front desk, never into a neighbor's room.

### Isolated Port
**Meaning:** PVLAN port that can only communicate with the promiscuous port, not other isolated ports.
**Usage:** "The isolated port receives traffic only from the promiscuous: security boundary."
**Related:** PVLAN, promiscuous, community, restriction
**Plain:** In a private virtual network, a device on an isolated port can only talk to the one shared main port, usually the router. It cannot reach any other isolated device.
**Simple:** In an exam hall, each student can raise a hand to the teacher but cannot pass notes to any other student.

### Community Port
**Meaning:** PVLAN port that can communicate with other ports in the same community and the promiscuous port.
**Usage:** "Community ports talk to each other and the promiscuous: isolation is partial."
**Related:** PVLAN, isolated, promiscuous, community
**Plain:** In a private virtual network, devices on community ports can talk to each other within their group and to the shared main port, but not to other groups.
**Simple:** Students at the same table can chat with each other and the teacher, but not with students at other tables.

### VRF-Lite
**Meaning:** VRF implementation without MPLS, using separate routing tables for different customer sites.
**Usage:** "VRF-Lite isolates the customer routes: the global table is unseen."
**Related:** VRF, MPLS, routing table, isolation
**Plain:** One router keeps separate route lists for different customers, so their traffic never mixes. Unlike the bigger provider version, it does this without the label-based forwarding system called MPLS.
**Simple:** One delivery van carries two shops' parcels, but each shop has its own address book, so a parcel never ends up at the wrong shop.

### MPLS VPN
**Meaning:** Virtual private network running over an MPLS network, using labeled paths for site connectivity.
**Usage:** "The MPLS VPN connects the branch offices: labels route the traffic through the core."
**Related:** VRF, labels, core, site connectivity
**Plain:** A private network for a company built on a provider's shared network. Short labels on each chunk of data steer it along set paths between the company's sites, kept apart from other customers.
**Simple:** Three branches of one bakery send orders through a city courier, using special tags that keep their orders separate from every other customer's.

### Label Distribution Protocol
**Meaning:** Protocol that distributes labels between LSRs in an MPLS network, establishing the LSPs.
**Usage:** "LDP discovers neighbors and distributes labels: the LSPs are established."
**Related:** LSR, label, LSP, neighbors
**Plain:** Routers in a label-based network use this to tell their neighbors which short labels they will use for each destination. Agreeing on labels sets up the paths data will follow.
**Simple:** Neighboring post offices agree: bags marked "7" go to the north town, bags marked "8" to the coast. Now bags travel by number.

### LDP (Label Distribution Protocol)
**Meaning:** Protocol standard for distributing labels in MPLS networks, often used for traffic engineering.
**Usage:** "LDP is enabled on the link: the labels are distributed dynamically."
**Related:** MPLS, label, LSP, dynamic
**Plain:** A standard way for routers in a label-based network to share which short labels mean which destinations. The labels are handed out automatically as routers discover each other.
**Simple:** New post offices open and instantly swap lists of which bag numbers mean which towns, so mail keeps flowing without anyone writing them by hand.

### RSVP-TE (Resource Reservation Protocol - Traffic Engineering)
**Meaning:** Protocol signaling resource reservations across the network, used to establish MPLS TE LSPs.
**Usage:** "RSVP-TE reserves the bandwidth: the TE LSP is established with guaranteed resources."
**Related:** RSVP, bandwidth, LSP, traffic engineering
**Plain:** Routers send messages along a chosen path to reserve capacity for some traffic ahead of time. Once each router agrees, a labeled path with that reserved room is set up.
**Simple:** Before a parade, organizers call each street on the route and book a lane. Once every street agrees, the parade route is set.

### CR-LDP (Constrained-Routes LDP)
**Meaning:** LDP extension constraining labels based on routing policies, often used in carrier networks.
**Usage:** "CR-LDP constrains the label: the path is restricted by policy."
**Related:** LDP, constraint, policy, label
**Plain:** An add-on to the label-sharing method that sets up labeled paths following extra rules, such as required bandwidth or approved routes, instead of just the shortest way.
**Simple:** A truck driver must avoid low bridges, so the dispatcher plans a route following only roads tall enough, not simply the shortest.

### Segment Routing
**Meaning:** MPLS data plane optimization where the packet header contains the segment list, eliminating path state.
**Usage:** "Segment routing eliminates LSP state: the segment list guides the packet."
**Related:** MPLS, data plane, segment list, path state
**Plain:** The sender writes the list of stops the packet should pass through into the packet itself. Routers along the way follow that list, so they don't need to remember each path.
**Simple:** A delivery note says "bakery, then library, then park." Each driver just reads the next stop on the note.

### SR-MPLS (Segment Routing MPLS)
**Meaning:** Segment routing over MPLS, using the MPLS label stack to encode the segment list.
**Usage:** "SR-MPLS uses the label stack: the packet follows the segment list."
**Related:** Segment routing, MPLS, label stack, packet forward
**Plain:** Segment routing where the list of stops is written as a stack of short labels on the packet. Each router reads the top label, acts on it, and removes it.
**Simple:** A parcel carries a stack of sticky notes, one per stop. At each stop, the top note is read and peeled off.

### Segment Routing IPv6
**Meaning:** Segment routing over the IPv6 data plane, using the IPv6 header to encode the segment list.
**Usage:** "SRv6 uses the IPv6 header: the segment list is in the routing extension headers."
**Related:** Segment routing, IPv6, header, segment list
**Plain:** Segment routing where the list of stops is written into the address section (header) of IPv6, the newer internet address format, instead of into separate labels.
**Simple:** Instead of sticky notes, the full route is printed right on the envelope's address area, and each post office checks the next line.

---
(continues on next page)

### DMZ (demilitarized zone, perimeter network)
**Meaning:** A separate network segment between the internet and the internal network that hosts public-facing services such as web or mail servers. Firewalls limit traffic in both directions, so a compromised public server cannot freely reach internal systems.
**Usage:** "Put the reverse proxy in the DMZ and only let it talk to the app servers on port 8443."
**Related:** firewall, network segmentation, reverse proxy, VLAN
**Plain:** A separate area of a company network for servers the public can reach. It is walled off so an attacker who gets in there can't reach everything else.
**Simple:** A shop's front counter: customers come to it, but a locked door keeps them out of the stockroom.

### firewall (network firewall, host firewall)
**Meaning:** A device or software that allows or blocks network traffic according to rules on addresses, ports, protocols and connection state. Network firewalls protect whole segments; host firewalls run on a single machine.
**Usage:** "The deploy failed because the firewall drops outbound traffic to the package mirror."
**Related:** iptables, security group, stateful inspection, DMZ
**Plain:** A gatekeeper for network traffic that lets some connections through and blocks others according to a list of rules.
**Simple:** A building security guard with a guest list: names on the list get in, everyone else is turned away.

### iptables
**Meaning:** The classic Linux command-line tool for configuring netfilter packet filtering and NAT rules, organised into tables (filter, nat, mangle) and chains (INPUT, OUTPUT, FORWARD). It is largely superseded by nftables but still widely used.
**Usage:** "Run iptables -L -n -v to see which rule is dropping the packets."
**Related:** nftables, netfilter, firewall, NAT
**Plain:** A Linux tool for writing rules that decide which network traffic a machine accepts, drops, or redirects.
**Simple:** A list of mail-sorting rules: "bills to the desk, flyers to the bin", checked top to bottom for each letter.

### nftables
**Meaning:** The modern Linux netfilter framework and nft command that replaces iptables, ip6tables, arptables and ebtables with one rule language. It supports sets, maps and atomic rule updates.
**Usage:** "We migrated the host rules to nftables and replaced fifty IP rules with one set."
**Related:** iptables, netfilter, firewall, NAT
**Plain:** The newer Linux system for firewall rules. It replaces several older tools with one simpler, faster way to write rules.
**Simple:** Swapping four separate rulebooks for one well-organised binder with lists you can look things up in.

### stateless vs stateful firewall
**Meaning:** A stateless firewall judges each packet alone using fixed rules on addresses and ports. A stateful firewall tracks connections, so return traffic for an established session is allowed automatically and unsolicited packets can be dropped.
**Usage:** "Network ACLs are stateless, so you need an explicit rule for the return ports too."
**Related:** stateful inspection, firewall, connection tracking, network ACL
**Plain:** A simple firewall checks each piece of traffic on its own. A smarter one remembers ongoing conversations and lets replies back in automatically.
**Simple:** A guard who checks every visitor's badge each time, versus one who remembers you left five minutes ago and lets you back in.

### zero trust (zero trust network, ZTNA)
**Meaning:** A security model that grants no trust based on network location: every request is authenticated, authorized and encrypted, using user and device identity and least privilege. It replaces the idea of a trusted internal network behind a perimeter.
**Usage:** "With zero trust, being on the office Wi-Fi doesn't get you into the admin panel."
**Related:** least privilege, mTLS, VPN, identity provider
**Plain:** A security approach where nothing is trusted just because it is inside the company network. Every person and device has to prove who they are, every time.
**Simple:** Every room in the office needs your badge, not just the front door.

### fail2ban
**Meaning:** An intrusion prevention daemon that watches log files for repeated failures, such as bad SSH logins, and temporarily bans the offending IP addresses by adding firewall rules.
**Usage:** "fail2ban banned 300 IPs overnight for SSH brute-forcing, but key-only auth is the real fix."
**Related:** brute-force attack, SSH, iptables, rate limiting
**Plain:** A tool that watches a server's records for someone guessing passwords again and again, then blocks that address for a while.
**Simple:** A building guard who sees the same stranger try ten wrong door codes and bars them from the lobby for an hour.

### hairpin NAT (NAT loopback, NAT reflection)
**Meaning:** A router feature that lets a host inside a NAT reach an internal server through the network's own public address, by translating and sending the traffic back into the same interface. Without it, internal clients must use split DNS.
**Usage:** "The game server works from outside but not from the LAN because the router has no hairpin NAT."
**Related:** NAT (Network Address Translation), port forwarding, split-horizon DNS (split DNS), SNAT / DNAT (source and destination NAT)
**Plain:** A home or office router trick that lets a computer inside reach another inside device using the public internet address, with the router turning the traffic straight back in.
**Simple:** Mailing a letter to your own flatmate at your own address, and the post office drops it back through your door.

### implicit deny (default deny)
**Meaning:** The firewall or access-control principle that anything not explicitly allowed by a rule is blocked, often enforced by an invisible final deny rule at the end of every rule list.
**Usage:** "The new port is open on the host but implicit deny on the security group still drops it."
**Related:** allowlist, least privilege, ACL (access control list), NACL (network ACL)
**Plain:** A safety rule meaning everything is blocked unless someone specifically allowed it. If no rule mentions it, the answer is no.
**Simple:** A party with a guest list: if your name is not on it, you do not get in.

### masquerading (IP masquerade)
**Meaning:** A form of source NAT where outgoing packets are rewritten to the current address of the outbound interface, chosen dynamically, so a whole private network shares one public address. Common on Linux with iptables or nftables and on home routers.
**Usage:** "Enable masquerading on eth0 so the containers can reach the internet through the host address."
**Related:** SNAT / DNAT (source and destination NAT), NAT (Network Address Translation), netfilter / conntrack, iptables
**Plain:** A router setting that makes all devices on a private network appear to the internet as the router itself, using whatever public address the router has right now.
**Simple:** Everyone in a house posts letters with the house's return address, and replies get sorted to the right person inside.

### microsegmentation
**Meaning:** Applying fine-grained network policy per workload, service or process, rather than per subnet, so each component can only talk to the specific peers it needs. A core zero-trust technique that limits lateral movement after a breach.
**Usage:** "With microsegmentation the payments pods can reach the database, and nothing else in the cluster can."
**Related:** zero trust, network segmentation, Kubernetes NetworkPolicy, lateral movement
**Plain:** Splitting a network into many tiny walled areas so each program can only talk to the few others it really needs. An intruder in one spot cannot wander around.
**Simple:** Each office has its own keycard rule, so a visitor badge opens the meeting room but not the server room.

### NAC (network access control)
**Meaning:** Systems that decide whether a device may join a network, and with what access, based on identity and posture such as patch level or antivirus status. Typically built on 802.1X, RADIUS and VLAN assignment.
**Usage:** "Unpatched laptops fail the NAC posture check and land on the remediation VLAN."
**Related:** 802.1X, RADIUS, VLAN, zero trust
**Plain:** A gatekeeper for a company network that checks who you are and whether your device is healthy and up to date before letting it connect.
**Simple:** A gym checks your membership card and that you have clean shoes before letting you onto the floor.

### netfilter / conntrack
**Meaning:** Netfilter is the Linux kernel packet-processing framework of hooks that iptables and nftables program; conntrack is its connection-tracking table that records flows so stateful rules and NAT work. A full conntrack table drops new connections.
**Usage:** "The node dropped packets because the conntrack table hit nf_conntrack_max under load."
**Related:** iptables, nftables, stateful firewall, masquerading (IP masquerade)
**Plain:** The part of Linux that inspects every network packet and remembers ongoing conversations, so firewall rules can let replies back in and address rewriting works.
**Simple:** A receptionist logs every visitor who goes in, so when someone comes back out they know who it was.

### NGFW (next-generation firewall)
**Meaning:** A firewall that adds application awareness, user identity, intrusion prevention and often TLS inspection on top of classic port and address filtering, so policy can say which applications and users may do what.
**Usage:** "The NGFW identifies the traffic as file sharing even though it runs over port 443."
**Related:** stateful firewall, IDS / IPS, TLS inspection (TLS interception), deep packet inspection
**Plain:** A smarter network guard that looks at which app and which person a connection belongs to, not just its address, and can spot and block known attacks.
**Simple:** An airport check that asks who you are and what is in your bag, not just which gate you are heading to.

### port knocking
**Meaning:** Keeping a service's port closed until a client sends a secret sequence of connection attempts to other ports, after which the firewall opens the real port for that source address. Seen as an obscurity layer, not a substitute for authentication.
**Usage:** "SSH stays closed until you knock on 7000, 8000 and 9000 in order."
**Related:** fail2ban, firewall, security through obscurity, SSH
**Plain:** A hidden door trick: the server ignores you until you try a secret series of closed doors in the right order, then it opens the real one for you.
**Simple:** A clubhouse door only opens after you knock twice, pause, then knock three times.

### security zone (trust zone)
**Meaning:** A group of interfaces or networks sharing a trust level, such as inside, DMZ and outside, so firewall policy is written between zones rather than per interface.
**Usage:** "Add the new subnet to the DMZ security zone so the existing inter-zone rules apply."
**Related:** DMZ (demilitarized zone), network segmentation, implicit deny (default deny), firewall
**Plain:** Sorting parts of a network into areas by how much they are trusted, like internal, public-facing and internet, then writing rules about what may move between areas.
**Simple:** A hotel has public lobby, guest floors and staff-only areas, with rules for who may pass between them.

### SNAT / DNAT (source and destination NAT)
**Meaning:** Two kinds of address translation: SNAT rewrites the source address of outgoing packets, for example to share a public IP; DNAT rewrites the destination of incoming packets, for example to forward a public port to an internal server.
**Usage:** "We DNAT port 443 on the edge to the ingress controller and SNAT outbound traffic through the gateway."
**Related:** NAT (Network Address Translation), port forwarding, masquerading (IP masquerade), netfilter / conntrack
**Plain:** Two ways a router swaps addresses: one changes the sender's address on traffic going out, the other changes where incoming traffic is delivered inside.
**Simple:** The mailroom stamps the company address on outgoing letters, and routes incoming letters to the right desk.

### Snort / Suricata
**Meaning:** Widely used open-source network intrusion detection and prevention engines that inspect traffic against signature rules, with Suricata adding multithreading and protocol logging. They can run passively as an IDS or inline as an IPS.
**Usage:** "Suricata flagged the beaconing traffic with an emerging-threats rule."
**Related:** IDS / IPS, deep packet inspection, network tap, NGFW (next-generation firewall)
**Plain:** Free tools that watch network traffic for patterns matching known attacks, and can either raise an alarm or block the traffic.
**Simple:** A security camera with a list of known shoplifter tricks that sounds an alarm, or locks the door, when it spots one.

### ufw / firewalld
**Meaning:** Front-end tools that simplify Linux firewall management: ufw (Uncomplicated Firewall) is the Ubuntu default with short allow and deny commands, firewalld is the Fedora and RHEL default organised around zones and services. Both write nftables or iptables rules underneath.
**Usage:** "Just run ufw allow 22/tcp before you enable it, or you'll lock yourself out."
**Related:** iptables, nftables, netfilter / conntrack, security zone (trust zone)
**Plain:** Easy-to-use control panels for the firewall built into Linux, letting you open or close network doors with simple commands.
**Simple:** A TV remote with big labelled buttons instead of opening the back of the set to adjust wires.

### UPnP / NAT-PMP (automatic port mapping)
**Meaning:** Protocols that let devices on a home network ask the router to open and forward ports automatically: UPnP IGD is widespread, NAT-PMP and its successor PCP come from Apple and the IETF. Convenient for games and calls, but a security risk.
**Usage:** "The console's NAT type is strict because UPnP is disabled on the router."
**Related:** port forwarding, NAT traversal, NAT (Network Address Translation), hairpin NAT (NAT loopback, NAT reflection)
**Plain:** Features that let a game console or app ask your home router to open a door for incoming connections, without you changing router settings by hand.
**Simple:** A guest texts the doorman "let my friend in at 8" and the doorman does it without asking you.

### SASE (Secure Access Service Edge)
**Meaning:** A model that delivers networking such as SD-WAN together with security functions from a provider's cloud locations instead of appliances in each office. Security Service Edge (SSE) is the security part alone: secure web gateway, CASB and zero trust access.
**Usage:** "We're replacing branch firewalls and the VPN with one SASE provider."
**Related:** SD-WAN, zero trust, secure web gateway, CASB
**Plain:** Network access and security come as one service from the cloud, wherever employees are working.
**Simple:** One security company guarding you everywhere you go, instead of a guard at each office door.

### secure web gateway (SWG)
**Meaning:** A proxy that filters employees' outbound web traffic by category, reputation and malware scanning, often decrypting TLS to look inside. Applications with pinned certificates or their own trust store tend to break behind it.
**Usage:** "The build fails only on office machines because the secure web gateway re-signs every certificate."
**Related:** Forward Proxy, TLS inspection, SASE, WAF
**Plain:** A checkpoint that all web traffic of a company passes through, where dangerous or forbidden pages are blocked.
**Simple:** Customs control for everything your office orders from outside.

### CASB (cloud access security broker)
**Meaning:** A control point between a company's users and the cloud applications they use. It reveals unsanctioned apps, enforces rules on sharing and uploads, and works either inline as a proxy or through the APIs of the services.
**Usage:** "The CASB flagged customer exports being uploaded to a private file-sharing account."
**Related:** SASE, secure web gateway, shadow IT, SaaS
**Plain:** It watches which online services employees use and what company data they put there.
**Simple:** A chaperone on the class trip who notes which shops pupils enter and what they carry out.

### RADIUS and TACACS+ (AAA protocols)
**Meaning:** Protocols that let network devices ask a central server who may log in, what they may do and what they did. RADIUS typically handles user access to Wi-Fi and VPN, and TACACS+ is popular for administrators on routers because it can authorise single commands.
**Usage:** "Point the switches at TACACS+ so we can revoke one admin instead of changing a shared password."
**Related:** 802.1X, WPA-Enterprise, LDAP, NAC
**Plain:** Network devices ask one central place whether somebody may come in and what they may do.
**Simple:** Every hotel door asks the front desk whether this key card is still valid.

### MACsec (802.1AE)
**Meaning:** An Ethernet standard that encrypts and authenticates frames hop by hop between directly connected devices at line rate. It protects links such as fibre between buildings but must be decrypted at each switch, unlike end-to-end encryption.
**Usage:** "The dark fibre between both sites runs MACsec, so tapping the cable yields nothing."
**Related:** Ethernet, IPsec, 802.1X, network tap
**Plain:** It encrypts everything on a single cable between two devices. Each device along the way unlocks and locks it again.
**Simple:** An armoured tunnel between two buildings, while people inside each building walk openly.

### firewall rule
**Meaning:** One instruction in a firewall that matches traffic by properties such as source, destination, protocol and port, and says whether to allow or block it. Rules are evaluated as a set, with a default for anything unmatched.
**Usage:** "Add a rule allowing the monitoring server to reach port 9100, nothing else."
**Related:** rule order (first match wins), any-any rule, firewall log
**Plain:** A firewall is a network gatekeeper. Each rule tells it which traffic to let through or stop.
**Simple:** One line on a guard's instructions: "couriers may use the side door between the loading dock and storage".

### allow, deny, drop and reject
**Meaning:** Firewall verdicts. Allow or accept lets traffic pass, drop discards it silently so the sender waits for a timeout, and reject blocks it and sends back an error. Deny is a general word whose exact behavior depends on the product.
**Usage:** "Reject inside the office network so people get an instant error, drop at the internet edge."
**Related:** firewall rule, ICMP blocking, socket timeout
**Plain:** A firewall can let traffic through, silently ignore it, or turn it away and say so.
**Simple:** A visitor is let in, gets no answer at the door however long they knock, or hears "go away".

### rule order (first match wins)
**Meaning:** Many firewalls check rules from top to bottom and apply the first one that matches, so a broad rule placed early can make later, narrower ones useless. Some systems instead use priorities or the most specific match.
**Usage:** "Your allow sits below a block-all for that subnet, move it up."
**Related:** firewall rule, shadowed rule (unused firewall rule), network ACL (NACL)
**Plain:** The order of rules matters: once one fits, the rest are often never read.
**Simple:** "No bags inside" written above "doctors may bring bags" means the doctor is stopped before the exception is read.

### allowlist and blocklist
**Meaning:** An allowlist permits only the listed addresses, names or applications and blocks the rest. A blocklist blocks the listed ones and permits the rest. Allowlists are stricter but need more upkeep.
**Usage:** "The payment provider wants our egress IP on their allowlist."
**Related:** firewall rule, IP reputation list, least privilege network access, geo-blocking (country block)
**Plain:** One list names who is welcome, the other names who is banned.
**Simple:** A wedding guest list lets in only those named. A pub's barred list keeps out only those named.

### any-any rule
**Meaning:** A firewall rule that permits any source to reach any destination, usually on any port. It is often added while troubleshooting and forgotten, which leaves the filter doing almost nothing.
**Usage:** "Who left the temporary any-any rule in production?"
**Related:** firewall rule, least privilege network access, firewall change request, shadowed rule (unused firewall rule)
**Plain:** It is a rule that lets everything through from everywhere, which defeats the point of the gatekeeper.
**Simple:** Propping the front door open to receive one parcel and leaving it that way for a year.

### Windows Defender Firewall
**Meaning:** The firewall built into Windows, with separate domain, private and public profiles. By default it blocks unsolicited incoming connections and can prompt when a program starts listening for them.
**Usage:** "The LAN game can't be joined because you denied the Defender Firewall prompt."
**Related:** firewall rule, opening a port, macOS firewall (Application Firewall)
**Plain:** It is the built-in Windows guard that stops other computers from connecting to yours unless you permit it.
**Simple:** A new program wants to receive visitors, and Windows asks at the door whether that is fine.

### macOS firewall (Application Firewall)
**Meaning:** The built-in macOS filter that decides per application whether incoming connections are accepted. It is managed in System Settings and does not filter outgoing traffic.
**Usage:** "Allow node in the Mac firewall or your phone can't open the dev server."
**Related:** Windows Defender Firewall, application control, router firewall
**Plain:** It is the Mac's built-in guard that controls which apps may be contacted from outside.
**Simple:** A receptionist with a list of which staff may receive visitors. Staff going out are not checked.

### router firewall
**Meaning:** Filtering on the home or office router that, by default, blocks connections started from the internet while allowing replies to those started inside. Port forwarding creates deliberate exceptions.
**Usage:** "The server works on Wi-Fi but not from outside, the router firewall has no forward for it."
**Related:** opening a port, port triggering, consumer router (home router), DMZ host (exposed host)
**Plain:** Your router turns away strangers from the internet unless you asked for their reply or made an exception.
**Simple:** A doorman lets in the pizza you ordered and turns away unannounced callers.

### opening a port
**Meaning:** Allowing incoming connections to a particular port number and protocol, through the host firewall and, behind NAT, a forwarding rule on the router. Something must be listening there, and each open port is reachable by others.
**Usage:** "Open TCP 25565 for the game server, and close it again when you're done."
**Related:** firewall rule, router firewall, port triggering, bind() (bind a port)
**Plain:** You let outside computers reach one particular service on your machine through a numbered door.
**Simple:** Unlocking just the serving hatch, not the whole kitchen, and only useful if someone stands behind it.

### port triggering
**Meaning:** A router feature that watches for an outgoing connection on a chosen port and then temporarily forwards related incoming ports to the device that made it. The mapping closes after inactivity.
**Usage:** "Use port triggering so whichever console starts the game gets the ports."
**Related:** opening a port, router firewall, NAT table (translation entry), strict, moderate and open NAT (NAT type)
**Plain:** The router opens a way in only after one of your devices starts something, and closes it later.
**Simple:** The building door buzzes open for a delivery only after a resident has placed an order.

### strict, moderate and open NAT (NAT type)
**Meaning:** Labels game consoles and games use for how easily your connection accepts links from other players. Open connects with almost anyone, moderate with most, and strict mainly only with open ones, which affects matchmaking and voice chat.
**Usage:** "He has strict NAT, that's why he can't join the party chat."
**Related:** UDP hole punching (NAT traversal), double NAT, port triggering, full cone, restricted and symmetric NAT
**Plain:** NAT (network address translation) lets home devices share one internet address. The label says how much that gets in the way of playing together.
**Simple:** Two people behind very fussy doormen can't visit each other. If one door is wide open, they can.

### full cone, restricted and symmetric NAT
**Meaning:** Older categories of NAT behavior. Full cone lets any outside host use a mapping, restricted variants accept only hosts or ports already contacted, and symmetric NAT creates a different mapping per destination, which defeats simple hole punching.
**Usage:** "Both peers sit behind symmetric NAT, so traffic has to go through TURN."
**Related:** UDP hole punching (NAT traversal), NAT table (translation entry), double NAT
**Plain:** Routers differ in how strict they are about who may answer through an opening they made.
**Simple:** One office accepts anyone calling your temporary extension, another only people you rang first, another gives each contact a new extension.

### static NAT (one-to-one NAT)
**Meaning:** A fixed translation that maps one private address to one public address for all ports. It is used to publish an internal server, with firewall rules still deciding what may reach it.
**Usage:** "The mail server has a one-to-one NAT, so outbound mail leaves from its own public IP."
**Related:** NAT table (translation entry), opening a port, DMZ host (exposed host), elastic IP (reserved public IP)
**Plain:** One inside computer is permanently paired with one public internet address.
**Simple:** A direct outside line assigned to one desk, which the switchboard always connects both ways.

### NAT table (translation entry)
**Meaning:** The router's or firewall's list of active translations, linking each inside address and port to the public ones used for it, so replies find their way back. Entries expire when idle, and a full table stops new connections.
**Usage:** "The torrent client filled the NAT table and nobody else can open a connection."
**Related:** NAT timeout, static NAT (one-to-one NAT), port triggering, double NAT
**Plain:** The router keeps a notebook of who inside started which conversation, so answers reach the right device.
**Simple:** A cloakroom ticket list: the number on the returned coat tells the attendant which guest gets it.

### NAT timeout
**Meaning:** A NAT or firewall removing the entry for a connection that has been quiet too long, so later packets are dropped although both ends think it is open. Keepalive messages sent more often than the timeout prevent it.
**Usage:** "The SSH session freezes after a while idle, set ServerAliveInterval."
**Related:** NAT table (translation entry), heartbeat (keepalive message), socket timeout, UDP hole punching (NAT traversal)
**Plain:** If a connection stays silent too long, the router forgets it and replies no longer get through.
**Simple:** A restaurant gives away your table because you've been out of sight too long, though you think it's still yours.

### DMZ host (exposed host)
**Meaning:** A home router setting that sends all unsolicited incoming traffic without another forwarding rule to one internal device. That device is exposed to the internet and is not isolated like a real demilitarized zone.
**Usage:** "Don't put your PC in the DMZ host field to fix one game, forward the port."
**Related:** router firewall, opening a port, static NAT (one-to-one NAT)
**Plain:** The router passes every unknown visitor from the internet to one chosen device.
**Simple:** Telling the doorman "send every stranger to flat 3", while flat 3 still has keys to the shared hallway.

### firewall log
**Meaning:** The record of connections a firewall allowed or blocked, with time, addresses, ports, protocol and often the rule that matched. It is the first place to check whether traffic arrived and what happened to it.
**Usage:** "The firewall log shows no packet at all, so the problem is before us."
**Related:** firewall rule, false positive (firewall alert), shadowed rule (unused firewall rule)
**Plain:** It is the gatekeeper's diary of who tried to get through and whether they were allowed.
**Simple:** A guard's visitor book: if your guest isn't in it, they never reached the gate.

### iptables chains (INPUT, OUTPUT, FORWARD)
**Meaning:** In Linux iptables, ordered rule lists in the filter table for different paths: INPUT for traffic to the machine itself, OUTPUT for traffic it generates and FORWARD for traffic passing through it.
**Usage:** "Docker traffic goes through FORWARD, so your INPUT rule never sees it."
**Related:** nftables table and chain, firewall rule, rule order (first match wins), Docker port mapping (publish port)
**Plain:** Linux keeps separate rule lists for data coming to the computer, leaving it, and merely passing through.
**Simple:** A warehouse has separate checklists for goods it receives, goods it sends and goods just crossing the yard.

### nftables table and chain
**Meaning:** In nftables, the successor to iptables, you define your own tables for an address family and put chains of rules in them. A base chain names the hook, such as input or forward, its priority and default policy.
**Usage:** "The rules are loaded but the chain has no hook, so nothing ever reaches it."
**Related:** iptables chains (INPUT, OUTPUT, FORWARD), firewall rule, rule order (first match wins)
**Plain:** It is the newer Linux way of organizing gatekeeper rules: folders of lists, each plugged in at a chosen point.
**Simple:** A binder of checklists does nothing until a checklist is handed to the guard at a particular gate.

### ICMP blocking
**Meaning:** Filtering the Internet Control Message Protocol, which carries ping and error reports. Blocking all of it can break path MTU discovery, which makes large transfers stall. Allow at least the needed error messages.
**Usage:** "Small requests work but big ones hang, someone is blocking ICMP and breaking MTU discovery."
**Related:** firewall rule, allow, deny, drop and reject, Path MTU Discovery
**Plain:** Networks use small notices to report problems such as "your packet is too big". Blocking them all causes odd failures.
**Simple:** Throwing away every "undeliverable, parcel too large" note, then wondering why the parcel never arrives.

### east-west firewall (internal firewall)
**Meaning:** Filtering traffic between systems inside a data center or cloud, as opposed to north-south traffic crossing the perimeter. It limits how far an intruder can move after getting into one server.
**Usage:** "The web tier has no business talking to backup servers, block it east-west."
**Related:** least privilege network access, security group, NetworkPolicy, firewall rule
**Plain:** It guards the doors between your own servers, not just the entrance from the internet.
**Simple:** Locked doors between departments, so a visitor who got past reception can't roam the whole building.

### application control
**Meaning:** A firewall capability that identifies the application or service behind a connection from its traffic, not just its port, and allows or blocks it accordingly. Encrypted traffic limits what it can recognize.
**Usage:** "Port 443 is open, but application control blocks the file sharing service."
**Related:** URL filtering, deep inspection bypass (pinned apps), firewall rule
**Plain:** The firewall looks at which program or service is talking, not only which numbered door it uses.
**Simple:** A guard who checks who you actually are, not just that you came through the visitors' entrance.

### URL filtering
**Meaning:** Allowing or blocking web requests by address or by category, such as gambling or malware. Without decrypting HTTPS, a filter typically sees only the host name, not the full path.
**Usage:** "The docs site is miscategorized by URL filtering, file a recategorization request."
**Related:** DNS filtering (protective DNS), application control, deep inspection bypass (pinned apps), allowlist and blocklist
**Plain:** The network stops people from opening certain websites, based on a list sorted by topic.
**Simple:** A library shelves some books behind the counter by subject.

### geo-blocking (country block)
**Meaning:** Refusing traffic according to the country an IP address appears to belong to. Location databases can be wrong and VPNs or proxies get around it, so it reduces noise more than it secures.
**Usage:** "A customer traveling abroad is locked out by our country block."
**Related:** IP reputation list, allowlist and blocklist, IP blocking limits, content delivery network (CDN)
**Plain:** A service turns visitors away based on which country their internet address seems to come from.
**Simple:** A shop refusing callers by their area code, even though phones travel and codes can mislead.

### IP reputation list
**Meaning:** A regularly updated feed of addresses seen sending spam, scanning, hosting malware or attacking, used to block or scrutinize traffic. Addresses get reassigned, so stale entries cause wrong blocks.
**Usage:** "Our new server inherited an address that's still on an IP reputation list."
**Related:** allowlist and blocklist, false positive (firewall alert), IP blocking limits, DNS filtering (protective DNS)
**Plain:** It is a shared list of internet addresses with a bad record, which systems use to decide whom to distrust.
**Simple:** Your new phone number gets flagged as spam because its previous owner made nuisance calls.

### IDS signature vs anomaly detection
**Meaning:** Two ways an intrusion detection system spots trouble. Signatures match known attack patterns precisely but miss new ones, while anomaly detection flags departures from normal behavior and raises more false alarms.
**Usage:** "No signature fired, but the anomaly engine noticed the printer uploading gigabytes."
**Related:** false positive (firewall alert), firewall log, honeypot (network decoy), application control
**Plain:** One method looks for known bad patterns. The other notices when something behaves unlike usual.
**Simple:** A guard with wanted posters versus one who wonders why the cleaner is leaving at 3 a.m. with a server.

### false positive (firewall alert)
**Meaning:** Legitimate traffic that a firewall or intrusion system flags or blocks as dangerous. Confirm it in the logs and fix it with a narrow exception for that signature, source or destination, not by disabling the whole protection.
**Usage:** "The backup job trips the scan signature every night, it's a false positive."
**Related:** firewall log, IDS signature vs anomaly detection, IP reputation list, URL filtering
**Plain:** The network guard raises the alarm about something that is actually harmless.
**Simple:** A smoke detector goes off because of toast. You move the detector, you don't remove it.

### honeypot (network decoy)
**Meaning:** A deliberately attractive but fake system or service that no legitimate user needs, so any contact with it is worth investigating. It must be isolated so it cannot be used to reach real systems.
**Usage:** "Something just logged into the honeypot from the accounting VLAN."
**Related:** IDS signature vs anomaly detection, east-west firewall (internal firewall), firewall log
**Plain:** It is a fake computer set up as bait. Anyone poking at it is probably up to no good.
**Simple:** A dummy safe in the office with an alarm on it: staff know to leave it alone.

### least privilege network access
**Meaning:** Permitting only the connections each system or user actually needs, by source, destination and port, and blocking everything else by default. Unused openings are removed over time.
**Usage:** "The worker only needs the queue and the database, that's all its rules should allow."
**Related:** any-any rule, security group, east-west firewall (internal firewall), firewall change request
**Plain:** Each machine may talk only to those it has a real reason to talk to.
**Simple:** A cleaner gets keys to the rooms they clean, not a master key to the whole building.

### firewall high availability
**Meaning:** Running two or more firewalls so a standby or peer takes over when one fails. The pair shares configuration and often the connection state, so existing sessions survive the switch.
**Usage:** "Failover worked, but state sync was off, so every open connection dropped."
**Related:** VRRP virtual IP (floating IP), keepalived, NAT table (translation entry)
**Plain:** A spare gatekeeper stands ready, already knowing who was allowed in, and steps in if the main one breaks.
**Simple:** A second pilot who has been watching the instruments all along can take the controls without restarting the flight.

### firewall change request
**Meaning:** A documented request to add, change or remove access, stating source, destination, ports, reason, owner and often an expiry date. It is reviewed before being applied, which keeps the rule set explainable.
**Usage:** "I've filed the firewall change request for the new API, it needs security's approval."
**Related:** firewall rule, least privilege network access, shadowed rule (unused firewall rule), DNS as code (octoDNS, Terraform)
**Plain:** Before the gatekeeper's rules change, someone writes down what is needed and why, and another person checks it.
**Simple:** Asking for a new office key with a form that says which door, for whom, why and until when.

### shadowed rule (unused firewall rule)
**Meaning:** A rule that never takes effect because an earlier one matches all its traffic. Related clutter is rules with no hits because the systems are gone. Both confuse reviews and should be removed after checking.
**Usage:** "This rule has zero hits because it's shadowed by the subnet-wide allow above it."
**Related:** rule order (first match wins), firewall log, firewall change request, any-any rule
**Plain:** A rule that is never reached or no longer needed, but still sits in the list confusing everyone.
**Simple:** A sign saying "no red cars" placed after a barrier that already stops all cars.

### deep inspection bypass (pinned apps)
**Meaning:** Excluding certain destinations or apps from TLS decryption at the firewall, because software that pins certificates or uses client certificates fails when the firewall substitutes its own, or because the data is too sensitive to inspect.
**Usage:** "The banking app won't connect, add it to the decryption bypass list."
**Related:** application control, URL filtering, on-path attacker, allowlist and blocklist
**Plain:** Some firewalls open encrypted traffic to check it. Apps that refuse this need to be let through unopened.
**Simple:** Mail staff open parcels to inspect them, but a tamper-sealed one that would be rejected if opened goes through sealed.

### VLAN for IoT devices (IoT segmentation)
**Meaning:** Putting smart home or building devices in their own virtual network, with firewall rules so they reach the internet but not your computers. Casting and discovery features may then need specific exceptions.
**Usage:** "Move the cheap cameras to the IoT VLAN and block them from the office machines."
**Related:** least privilege network access, Mirai, east-west firewall (internal firewall), unmanaged vs managed switch
**Plain:** A VLAN (virtual local network) splits one network into separate rooms, so a weak smart gadget can't reach your laptop.
**Simple:** Houseguests you don't quite trust get the garden room, with no door into the study.
