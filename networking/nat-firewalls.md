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
