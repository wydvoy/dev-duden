### NAT (Network Address Translation)
**Meaning:** Technique translating private source addresses to a public address at the gateway, conserving IPv4 address space.
**Usage:** "The router performs NAT: internal hosts use 10.0.0.0/8 but appear as 203.0.113.5."
**Related:** PAT, overload, inside/outside, static NAT

### PAT (Port Address Translation)
**Meaning:** NAT variant mapping multiple private addresses to a single public address using distinct port numbers.
**Usage:** "PAT on the firewall lets 50 users share one public IP with unique source ports."
**Related:** NAT, overload, port mapping, many-to-one

### Port Forwarding
**Meaning:** Inbound traffic directed to a specific internal host based on destination port number.
**Usage:** "Forward port 443 to the internal web server: the firewall rule."
**Related:** Static NAT, DMZ, port trigger, hairpinning

### ACL (Access Control List)
**Meaning:** Ordered set of permit/deny rules filtering traffic based on source, destination, protocol, or port.
**Usage:** "The ACL denies outbound SSH from the guest Wi-Fi subnet."
**Related:** Permit, deny, standard/extended, numbered, stateless

### WAF (Web Application Firewall)
**Meaning:** Specialized firewall inspecting HTTP/80 traffic for application-layer attacks like SQL injection or XSS.
**Usage:** "The WAF blocked the malicious payload before it reached the app server."
**Related:** OWASP, rule set, rate limiting, virtual patching

### IDS (Intrusion Detection System)
**Meaning:** Monitor that observes network traffic and alerts on suspicious activity without blocking.
**Usage:** "The IDS raised an alert on the known C2 beacon pattern."
**Related:** Signature-based, anomaly-based, false positive, alert

### IPS (Intrusion Prevention System)
**Meaning:** Active security device that detects and blocks suspicious traffic in real time.
**Usage:** "The IPS dropped the exploit attempt: signature match in the packet payload."
**Related:** IDS, prevention, reactive, signature, inline

### Stateful Inspection
**Meaning:** Firekeeping track of connection state to determine if a packet is part of an established conversation.
**Usage:** "Stateful inspection allows the return packet: the SYN-ACK was seen earlier."
**Related:** Session tracking, context, dynamic, compared to stateless

### Extended ACL
**Meaning:** ACL filtering on source/destination IP, protocol, and port numbers for granular control.
**Usage:** "Extended ACL 101 permits TCP 22 from the management subnet only."
**Related:** Standard ACL, number, interface, inbound/outbound

### Named ACL
**Meaning:** ACL identified by a descriptive name rather than a number, easier to manage and modify.
**Usage:** "The named ACL 'block-guest' denies the guest subnet from the core network."
**Related:** Numbered ACL, name, identifier, manageability

### PACL (Port ACL)
**Meaning:** ACL applied to a specific interface port, filtering traffic entering or leaving that port.
**Usage:** "The PACL on the switchport blocks the unauthorized device: port security."
**Related:** Interface, port, inbound/outbound, security

### VACL (VLAN ACL)
**Meaning:** ACL applied to all traffic within a VLAN, regardless of source/destination port.
**Usage:** "The VACL on VLAN 10 forces traffic to the IDS: mirroring."
**Related:** VLAN, all traffic, monitoring, traffic mirroring

### Rogue Device Detection
**Meaning:** Feature identifying unauthorized devices connected to the network, often via DHCP snooping.
**Usage:** "Rogue device detection found the unauthorized switch: port shutdown."
**Related:** DHCP snooping, unauthorized, port security, detection

### DHCP Snooping
**Meaning:** Feature untrusting DHCP messages from unapproved sources, building a binding table for security.
**Usage:** "DHCP snooping binds the MAC-IP pair: prevents DHCP spoofing."
**Related:** Binding table, untrusted, spoofing, trusted

### Dynamic ARP Inspection
**Meaning:** Validating ARP packets against a DHCP snooping binding table, preventing ARP spoofing.
**Usage:** "DAI drops the ARP response: the MAC-IP mismatch is untrusted."
**Related:** ARP, binding table, spoofing, validation

### IP Source Guard
**Meaning:** Port security feature restricting IP traffic to source addresses authorized by DHCP snooping or static binding.
**Usage:** "IP Source Guard filters the traffic: only the authorized source IP is allowed."
**Related:** DHCP snooping, binding, source IP, port security

### CoPP (Control Plane Policing)
**Meaning:** Rate-limiting traffic to the control plane, protecting the router/switch CPU from flood attacks.
**Usage:** "CoPP rate-limits the SSH access: the CPU stays available under flood."
**Related:** Control plane, rate-limit, flood, CPU protection

### Management Plane Protection
**Meaning:** Hierarchical set of features (CoPP, PACL, DAI) securing the management plane of a device.
**Usage:** "MPP separates management traffic: the CLI is isolated from data plane floods."
**Related:** Management, CoPP, PACL, DAI, isolation

### Egress Filtering
**Meaning:** Outbound traffic controls limiting what internal hosts can send to external destinations.
**Usage:** "Egress filtering prevents infected hosts from calling back to the C2 server."
**Related:** Ingress, policy, outbound, perimeter

### Ingress Filtering
**Meaning:** Inbound traffic controls verifying that source addresses are authorized for the network segment.
**Usage:** "Ingress filtering drops packets with source addresses from other subnets: anti-spoofing."
**Related:** Anti-spoofing, source validation, inbound, perimeter

### Unicast Reverse Path Forwarding
**Meaning:** Checking that the source address of a packet can be reached via the incoming interface, preventing spoofing.
**Usage:** "uRPF verifies the source: the packet is dropped if the reverse path fails."
**Related:** Source validation, spoofing, anti-spoofing, interface

### BCP38 (Best Current Practice 38)
**Meaning:** Network anti-spoofing framework recommending ISPs filter customer traffic to prevent IP source address spoofing.
**Usage:** "ISPs implement BCP38: customer traffic is filtered for spoofed sources."
**Related:** Anti-spoofing, source validation, ISP, egress

### BCP84 (Best Current Practice 84)
**Meaning:** Framework for network operators to deploy anti-spoofing and anti-flooding mitigations at the network edge.
**Usage:** "BCP84 guides the deployment of uRPF and CoPP at the network edge."
**Related:** Anti-spoofing, flood mitigation, edge deployment, best current practice

### Port Security
**Meaning:** Switch feature restricting which MAC addresses can learn on a given port, preventing MAC flooding.
**Usage:** "Port security allows only the authorized MAC: the port shuts down on violation."
**Related:** MAC, learning, violation, shutdown, sticky

### Storm Control
**Meaning:** Feature suppressing traffic bursts (broadcast, multicast, unknown unicast) that would flood the network.
**Usage:** "Storm control suppresses the broadcast storm: the threshold is 20% of link bandwidth."
**Related:** Broadcast, multicast, threshold, link, suppression

### Multicast Filtering
**Meaning:** Controlling multicast traffic distribution, preventing unnecessary flooding of multicast streams.
**Usage:** "IGMP snooping forwards multicast only to interested receivers: efficient distribution."
**Related:** IGMP, multicast, receivers, distribution, snooping

### GVRP (GARP VLAN Registration Protocol)
**Meaning:** Protocol allowing switches to dynamically learn and propagate VLAN information, automating VLAN propagation.
**Usage:** "GVRP dynamically propagates the VLAN: the switch learns without manual config."
**Related:** VLAN, dynamic, propagation, GARP, automation

### MSTP (Multiple Spanning Tree Protocol)
**Meaning:** IEEE 802.1s extending STP to multiple VLANs, reducing convergence time and supporting load balancing.
**Usage:** "MSTP maps VLANs to instances: multiple spanning trees run concurrently."
**Related:** STP, VLAN, instance, convergence, load balancing

### RSTP (Rapid Spanning Tree Protocol)
**Meaning:** IEEE 802.1w improving STP convergence time, rapidly transitioning ports to forwarding state.
**Usage:** "RSTP reconverges in under 1 second: STP takes 30 seconds or more."
**Related:** STP, convergence, port state, 802.1w

### BPDU Guard
**Meaning:** Feature disabling a port receiving BPDU frames, preventing accidental participation in STP.
**Usage:** "BPDU guard shuts down the port: the connected device should use edge ports."
**Related:** STP, port, disable, edge, protection

### PortFast
**Meaning:** Feature bringing a port immediately to forwarding state, bypassing STP listening/learning states.
**Usage:** "PortFast on the workstation port: the PC connects instantly."
**Related:** STP, listening, learning, instant forwarding

### UplinkFast
**Meaning:** Feature quickly re-routing traffic upon a link failure in the spanning tree, prioritizing uplinks.
**Usage:** "UplinkFast transitions the backup port: the uplink failure is repaired quickly."
**Related:** STP, convergence, backup, prioritization

### BackboneFast
**Meaning:** Feature quickly detecting a core link failure and triggering faster spanning tree convergence.
**Usage:** "BackboneFast detects the core link failure: the spanning tree reconverges quickly."
**Related:** STP, convergence, core link, detection

### 802.1X
**Meaning:** Port-based network access control, authenticating devices before granting network access.
**Usage:** "802.1X with RADIUS authenticates the supplicant: access is granted upon success."
**Related:** Authentication, supplicant, RADIUS, port-based

### MAC Authentication Bypass
**Meaning:** Fallback method authenticating a device by its MAC address when 802.1X is not supported.
**Usage:** "MAB uses the MAC address: the server authenticates and grants access."
**Related:** 802.1X, fallback, MAC, authentication

### Web Authentication
**Meaning:** Browser-based authentication where the user is redirected to a login page upon first HTTP access.
**Usage:** "WebAuth redirects to the captive portal: the user enters credentials in the browser."
**Related:** Captive portal, browser, credentials, redirect

### 802.1Q
**Meaning:** VLAN tagging standard, inserting a 4-byte tag into the Ethernet frame to identify the VLAN.
**Usage:** "The switch inserts 802.1Q tags: the VLAN is identified by the tag."
**Related:** Tagging, Ethernet, VLAN, identifier

### QinQ (802.1Q Double Tagging)
**Meaning:** stacking two 802.1Q tags to create a service provider VLAN over a customer VLAN.
**Usage:** "QinQ provides service provider transparency: the customer VLAN is stacked."
**Related:** 802.1Q, service provider, customer, double tag

### Private VLAN
**Meaning:** VLAN segmentation isolating ports within the same VLAN, restricting communication to specific ports.
**Usage:** "Community ports can communicate with the promiscuous port: isolated otherwise."
**Related:** Isolated, community, promiscuous, port restriction

### Isolated Port
**Meaning:** PVLAN port that can only communicate with the promiscuous port, not other isolated ports.
**Usage:** "The isolated port receives traffic only from the promiscuous: security boundary."
**Related:** PVLAN, promiscuous, community, restriction

### Community Port
**Meaning:** PVLAN port that can communicate with other ports in the same community and the promiscuous port.
**Usage:** "Community ports talk to each other and the promiscuous: isolation is partial."
**Related:** PVLAN, isolated, promiscuous, community

### VRF-Lite
**Meaning:** VRF implementation without MPLS, using separate routing tables for different customer sites.
**Usage:** "VRF-Lite isolates the customer routes: the global table is unseen."
**Related:** VRF, MPLS, routing table, isolation

### MPLS VPN
**Meaning:** Virtual private network running over an MPLS network, using labeled paths for site connectivity.
**Usage:** "The MPLS VPN connects the branch offices: labels route the traffic through the core."
**Related:** VRF, labels, core, site connectivity

### Label Distribution Protocol
**Meaning:** Protocol that distributes labels between LSRs in an MPLS network, establishing the LSPs.
**Usage:** "LDP discovers neighbors and distributes labels: the LSPs are established."
**Related:** LSR, label, LSP, establishment, neighbors

### LDP (Label Distribution Protocol)
**Meaning:** Protocol standard for distributing labels in MPLS networks, often used for traffic engineering.
**Usage:** "LDP is enabled on the link: the labels are distributed dynamically."
**Related:** MPLS, label, LSP, dynamic, distribution

### RSVP-TE (Resource Reservation Protocol - Traffic Engineering)
**Meaning:** Protocol signaling resource reservations across the network, used to establish MPLS TE LSPs.
**Usage:** "RSVP-TE reserves the bandwidth: the TE LSP is established with guaranteed resources."
**Related:** RSVP, bandwidth, LSP, traffic engineering, signaling

### CR-LDP (Constrained-Routes LDP)
**Meaning:** LDP extension constraining labels based on routing policies, often used in carrier networks.
**Usage:** "CR-LDP constrains the label: the path is restricted by policy."
**Related:** LDP, constraint, policy, label, routing

### Segment Routing
**Meaning:** MPLS data plane optimization where the packet header contains the segment list, eliminating path state.
**Usage:** "Segment routing eliminates LSP state: the segment list guides the packet."
**Related:** MPLS, data plane, segment list, path state, elimination

### SR-MPLS (Segment Routing MPLS)
**Meaning:** Segment routing over MPLS, using the MPLS label stack to encode the segment list.
**Usage:** "SR-MPLS uses the label stack: the packet follows the segment list."
**Related:** Segment routing, MPLS, label stack, packet forward

### Segment Routing IPv6
**Meaning:** Segment routing over the IPv6 data plane, using the IPv6 header to encode the segment list.
**Usage:** "SRv6 uses the IPv6 header: the segment list is in the routing extension headers."
**Related:** Segment routing, IPv6, header, segment list, routing extension

---
(continues on next page)