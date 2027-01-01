# Networking basics

Basic words of computer networks.

### network
**Meaning:** Two or more devices connected by cable or radio that can exchange data using shared protocols, from two laptops to a company's many sites. Routers join separate networks together.
**Usage:** "Is the new printer on the same network as the office laptops?"
**Related:** host, router, protocol, subnet
**Plain:** A group of computers and gadgets linked so they can send things to each other.
**Simple:** The streets of a town connect the houses, so you can walk from any one to another.

### internet
**Meaning:** The worldwide system of independently run networks that connect to each other and speak IP. Providers, companies and universities operate their own parts and exchange routes with BGP, and no single owner controls it.
**Usage:** "The database shouldn't be reachable from the internet, only from our private network."
**Related:** IP, BGP, ISP, World Wide Web
**Plain:** The huge connection of networks all over the world. Websites, email and video calls all travel across it.
**Simple:** Road networks of many countries joined at the borders, so a truck can drive from one to the next.

### host (network host)
**Meaning:** Any device with its own address on a network that sends or receives data, such as a computer, server, phone or printer. In subnet math, the host part of an address identifies the device within its network.
**Usage:** "That subnet only has room for 62 hosts, we'll run out."
**Related:** IP address, node, hostname, subnet
**Plain:** Any gadget on a network that has its own address and can talk to others.
**Simple:** Every house on a street with its own number counts, whether it's a mansion or a shed.

### node
**Meaning:** Any point in a network that takes part in moving or exchanging data, including end devices, switches and routers. Diagrams and routing algorithms treat the network as nodes joined by links.
**Usage:** "If that node fails, is there another path between the two sites?"
**Related:** link, host, topology, router
**Plain:** One spot in a network, such as a computer or a box that passes data along.
**Simple:** A station on a subway map: some are where you get off, others are where lines cross.

### server (network server)
**Meaning:** A program, or the machine running it, that listens on an IP address and port and answers requests from clients. One physical machine can run many servers, each on its own port.
**Usage:** "The server only listens on the private interface, so you need the VPN to reach it."
**Related:** client, port, listening socket, client-server model
**Plain:** A computer or program that waits for others to ask for something and then provides it.
**Simple:** A ticket counter that stays open, waiting for whoever walks up next.

### client (network client)
**Meaning:** The device or program that initiates a connection to a server and asks for a service. It usually uses a temporary port chosen by the operating system, and the server sees its address or that of a gateway in between.
**Usage:** "The server logs show the client opening a new connection for every request."
**Related:** server, ephemeral port, request, connection
**Plain:** The side that starts the conversation, like your phone or browser asking a website for a page.
**Simple:** The person who dials is the client. The one who picks up is the server.

### client-server model
**Meaning:** A design where central servers offer services and many clients connect to use them. It makes control, updates and security simpler, but the server has to scale and can become a single point of failure.
**Usage:** "We kept it client-server, syncing phones directly would have been a nightmare."
**Related:** peer-to-peer, server, load balancing, single point of failure
**Plain:** Many devices ask one central computer for things, instead of sharing directly among themselves.
**Simple:** Everyone in a class hands questions to one teacher, who gives out the answers.

### peer-to-peer (P2P)
**Meaning:** A design where devices exchange data directly and each can act as both client and server. Home routers with NAT make direct connections harder, so hole punching or a relay server is often needed.
**Usage:** "The call goes peer-to-peer when it can and falls back to a relay otherwise."
**Related:** NAT traversal, hole punching, TURN, client-server model
**Plain:** Devices talk straight to each other, without a central computer passing everything along.
**Simple:** Trading cards directly with a classmate instead of going through a shop.

### packet
**Meaning:** A limited-size unit of data sent across a network, made of headers with addressing and control information followed by the payload. Large messages are split into many packets, which can take different paths or get lost.
**Usage:** "Capture the packets and check whether the request ever leaves the machine."
**Related:** header, payload, MTU, frame
**Plain:** A small labeled chunk of data. Big things like photos are cut into many chunks and put back together on arrival.
**Simple:** Moving a bookshelf in many small boxes, each with the new address written on it.

### protocol
**Meaning:** An agreed set of rules for how devices communicate: the message format, the order of steps and what to do on errors. IP, TCP, DNS and HTTP are examples that build on one another.
**Usage:** "Both ends have to speak the same protocol version, or the handshake fails."
**Related:** RFC, handshake, protocol stack, TCP/IP
**Plain:** A shared rulebook so that devices from different makers understand each other.
**Simple:** On a radio you say "over" when done, so the other person knows it's their turn.

### header (protocol header)
**Meaning:** The control information a protocol puts in front of the data it carries, such as source and destination addresses, ports, length and flags. Each layer adds its own, which takes up part of every packet.
**Usage:** "The VPN adds another header, so lower the MTU or large packets will stall."
**Related:** payload, encapsulation, MTU, TCP flags
**Plain:** The label at the front of a chunk of data that says where it goes and how to handle it.
**Simple:** The shipping label on a box: the carrier reads it without opening the box.

### payload
**Meaning:** The data a packet or frame actually carries, after its headers. What counts as payload depends on the layer: a whole TCP segment is the payload of an IP packet.
**Usage:** "The headers look right, but the payload is empty in this capture."
**Related:** header, encapsulation, MTU, maximum segment size
**Plain:** The real content inside a piece of network data, without the addressing labels around it.
**Simple:** The letter inside the envelope, as opposed to the address and stamp outside.

### encapsulation
**Meaning:** Wrapping data from one layer inside the header, and sometimes trailer, of the layer below: application data goes into a TCP segment, then an IP packet, then an Ethernet frame. The receiver unwraps in reverse order. Tunnels repeat the idea.
**Usage:** "With VXLAN the whole frame gets encapsulated in UDP, so count that overhead."
**Related:** header, OSI model, tunneling, payload
**Plain:** Before data is sent, each part of the system adds its own wrapper around it, and the receiver removes them one by one.
**Simple:** A gift in a box, the box in a mailer, the mailer in a sack on the truck.

### open port vs closed port
**Meaning:** A port is open when a program listens on it and accepts traffic. It is closed when the host is reachable but nothing listens, so TCP answers with a reset. A firewall that stays silent makes it look filtered instead.
**Usage:** "Port 22 is open and 80 is closed, so the web server isn't running."
**Related:** port scan, listening socket, firewall, TCP reset
**Plain:** An open port is a numbered door with a program behind it. A closed one has nobody there.
**Simple:** In an office hallway, some doors have someone who answers, and others lead to empty rooms.

### connection
**Meaning:** An agreed exchange between two endpoints in which both keep state, such as TCP sequence numbers, identified by the addresses and ports on each side. It is opened, used and closed, unlike sending independent UDP datagrams.
**Usage:** "Reuse the connection, setting up a new one for every query costs a round trip each time."
**Related:** TCP, handshake, socket, connection state
**Plain:** An ongoing conversation between two devices, where both sides keep track of what has been said.
**Simple:** A phone call, which you dial, talk in and hang up, unlike dropping off a single postcard.

### session (network session)
**Meaning:** A series of related traffic between two endpoints tracked as one unit from start to end. Firewalls and NAT devices keep a session table to let replies back in, and expire idle entries.
**Usage:** "The firewall's session table is full, new connections are getting dropped."
**Related:** connection tracking, stateful firewall, NAT, idle timeout
**Plain:** Everything that belongs to one exchange between two devices, which equipment in between remembers until it ends.
**Simple:** A restaurant tab stays open and collects every order of one table until it's paid.

### endpoint (network endpoint)
**Meaning:** The place where traffic starts or ends: a device such as a laptop or server, or more narrowly an IP address and port that a program talks to. The two ends of a tunnel are also called endpoints.
**Usage:** "Put the other office's public IP as the tunnel endpoint."
**Related:** host, socket, port, tunnel
**Plain:** One of the two ends of a network conversation, either a device or a specific address on it.
**Simple:** The two tin cans at either end of a string phone.

### bandwidth
**Meaning:** The maximum amount of data a link can carry per second, usually stated in bits such as Mbps or Gbps. It is shared by everything using the link and is an upper limit, not what a transfer necessarily reaches.
**Usage:** "The nightly backup eats all the bandwidth, schedule it later or rate limit it."
**Related:** throughput, latency, bottleneck, quality of service
**Plain:** How much data a connection can move in a given time at most.
**Simple:** The number of lanes on a road: more lanes let more cars through at once, without making any car faster.

### throughput
**Meaning:** The data rate a connection actually achieves, measured over time. It is lower than the bandwidth because of protocol overhead, loss, latency, window sizes and slow endpoints.
**Usage:** "The link is a gigabit, but we only get a third of that throughput over the long distance."
**Related:** bandwidth, goodput, TCP window, iperf3
**Plain:** The speed you really get, as opposed to the speed written on the contract or cable.
**Simple:** A road may be built for many cars per hour, but what counts is how many actually arrive.

### bits vs bytes (Mbps vs MB/s)
**Meaning:** Network speeds are given in bits per second, while file sizes and download windows usually use bytes. One byte is eight bits, so a 100 Mbps line moves at most 12.5 MB per second, a bit less after overhead.
**Usage:** "You're getting 11 megabytes a second on a 100 megabit line, that's basically full speed."
**Related:** bandwidth, throughput, megabit, protocol overhead
**Plain:** A small b means bits and a big B means bytes, which are eight times larger. Internet plans use the small one.
**Simple:** Like a price in cents compared with one in larger coins: the same amount with very different-looking numbers.

### download and upload
**Meaning:** Download is data moving from a server or the internet to your device, upload is data going from your device outward. Home connections often give them different speeds, and a busy upload can slow downloads too.
**Usage:** "Download is fine, but the upload is so small that the video call keeps freezing."
**Related:** asymmetric connection, bandwidth, speed test, bufferbloat
**Plain:** Downloading is receiving files or video, uploading is sending your own things out.
**Simple:** Getting a parcel delivered is downloading, and taking one to the shipping counter is uploading.

### symmetric vs asymmetric connection
**Meaning:** A symmetric line has equal download and upload rates, common with business fiber and leased lines. An asymmetric one, typical for DSL and cable, gives much more download than upload, which matters for hosting, backups and video calls.
**Usage:** "We need a symmetric line, the offsite backups take all night on this upload."
**Related:** upload, DSL, leased line, fiber
**Plain:** Some connections send as fast as they receive, while many home ones receive far faster than they send.
**Simple:** A highway with equal lanes each way, compared with one that has eight lanes in and one out.

### round-trip time (RTT)
**Meaning:** The time for a packet to reach the other side and for the reply to come back. It bounds how fast handshakes and request-response protocols can go, and distance sets a floor that more bandwidth cannot lower.
**Usage:** "At 150 milliseconds RTT, those twenty sequential queries add up to three seconds."
**Related:** latency, ping, TCP handshake, bandwidth-delay product
**Plain:** How long it takes to send a message and hear back.
**Simple:** Shouting across a canyon and timing how long until the echo returns.

### ping time
**Meaning:** The round-trip delay to a server, shown in milliseconds by ping or a game's overlay. Low values matter for games, calls and remote desktops, while large file downloads depend more on bandwidth.
**Usage:** "Pick the Frankfurt server, my ping time there is a third of the other one."
**Related:** round-trip time, latency, jitter, game server region
**Plain:** A number showing how quickly a server reacts to you. Lower means your actions show up sooner.
**Simple:** The pause between asking a question on a long-distance video call and hearing the answer.

### network congestion
**Meaning:** More traffic arrives at a link or device than it can forward, so queues grow, delay rises and packets are dropped. TCP congestion control responds by sending more slowly, and prioritization protects sensitive traffic.
**Usage:** "Latency climbs every evening, that's congestion on the provider's side."
**Related:** congestion control, bufferbloat, packet loss, quality of service
**Plain:** Too much data is trying to use the same connection, so everything slows down or gets lost.
**Simple:** Rush hour: the road is fine, there are just more cars than it can take.

### timeout (connection timeout)
**Meaning:** A limit on how long to wait for a connection or reply before giving up. Without one, a silent host can keep a request hanging for minutes, and separate limits for connecting and reading are common.
**Usage:** "Set the connect timeout to a few seconds, the default leaves users staring at a spinner."
**Related:** connection timed out, retry, exponential backoff, keepalive
**Plain:** The moment a program stops waiting for an answer and reports a failure.
**Simple:** You wait ten minutes for a friend at the corner, then leave instead of standing there all day.

### IP subnet (subnetting)
**Meaning:** A block of IP addresses sharing the same prefix, treated as one local network. Subnetting splits a larger range into smaller ones, for example per department or security zone, with routers passing traffic between them.
**Usage:** "Put the cameras in their own subnet so the firewall can keep them away from the servers."
**Related:** subnet mask, CIDR notation, VLAN, router
**Plain:** Dividing a big set of network addresses into smaller groups that can be managed and protected separately.
**Simple:** Splitting a large office floor into rooms, each with its own door.

### CIDR notation (/24)
**Meaning:** A way of writing a network as an address followed by a slash and the number of leading bits that identify the network. In 192.168.1.0/24, 24 bits are fixed and the remaining 8 give 256 addresses.
**Usage:** "Open it for 10.0.5.0/24 only, not the whole /16."
**Related:** subnet mask, prefix length, supernet, IPv4 address
**Plain:** A short way to write a range of addresses. The number after the slash sets its size: bigger number, smaller range.
**Simple:** A phone number pattern: the more digits are fixed, the fewer different numbers fit it.

### static IP vs dynamic IP
**Meaning:** A static address stays the same, while a dynamic one is assigned for a limited lease, usually by DHCP, and may change. Servers and printers want stable addresses, which a DHCP reservation can also provide.
**Usage:** "Give the NAS a DHCP reservation, then it's effectively static and you manage it in one place."
**Related:** DHCP, DHCP reservation, dynamic DNS, IP address conflict
**Plain:** A static address never changes. A dynamic one is handed out for a while and can differ next time.
**Simple:** Your own reserved parking spot, compared with whichever space is free when you arrive.

### IPv4 exhaustion
**Meaning:** The 32-bit IPv4 space has only about 4.3 billion addresses, and the free pools for new allocations have run out. Networks cope with NAT, carrier-grade NAT and buying address blocks, while IPv6 is the long-term answer.
**Usage:** "Because of IPv4 exhaustion, the cloud provider now charges for public addresses."
**Related:** IPv6, NAT, carrier-grade NAT, regional internet registry
**Plain:** The old style of internet address has nearly no unused numbers left, so people share them or move to the newer style.
**Simple:** A town that ran out of license plate combinations and had to start a longer format.

### hostname
**Meaning:** A human-readable name for a device on a network, such as web01 or printer-2. Combined with a domain it forms a fully qualified name that DNS can resolve to an address.
**Usage:** "Use the hostname in the config, the IP will change when we move the machine."
**Related:** DNS, fully qualified domain name, IP address, mDNS
**Plain:** A computer's nickname on the network, easier to remember than its number.
**Simple:** Calling a colleague by name instead of by their desk number.

### gateway (network gateway)
**Meaning:** A device that connects one network to another and passes traffic between them. On a home or office network the default gateway is the router that receives everything addressed outside the local subnet.
**Usage:** "You can ping your neighbors but nothing else, so check the gateway setting."
**Related:** router, default route, NAT, subnet
**Plain:** The exit door of your local network: anything going elsewhere is handed to it first.
**Simple:** The one bridge off an island. Every car leaving the island has to cross it.

### wired vs wireless connection
**Meaning:** Wired links over copper or fiber give steady speed and low delay. Wireless links such as Wi-Fi allow movement without cables, but share airtime and suffer from distance, walls and interference.
**Usage:** "For the demo, plug in with a cable instead of trusting the conference Wi-Fi."
**Related:** Ethernet, Wi-Fi, interference, jitter
**Plain:** A cable is usually more reliable, while radio is more convenient because nothing is plugged in.
**Simple:** Talking through a tube straight to one person, compared with talking across a noisy room.

### intranet and extranet
**Meaning:** An intranet is an organization's private network and internal sites, reachable only by its members. An extranet opens selected parts to outside partners or customers through controlled, authenticated access.
**Usage:** "The docs live on the intranet, suppliers get their order status through the extranet."
**Related:** VPN, firewall, DMZ, access control
**Plain:** An intranet is a private web for a company's own people. An extranet lets chosen outsiders into one part of it.
**Simple:** The staff room is the intranet. The meeting room where visitors are invited in is the extranet.

### MAN, PAN and CAN (network sizes)
**Meaning:** Network types named by reach: a PAN connects personal devices within a few meters, a CAN links the buildings of a campus and a MAN spans a city. They sit around the more familiar LAN and WAN.
**Usage:** "Headphones and watch form a PAN, the university's buildings are a CAN."
**Related:** LAN, WAN, Bluetooth, Metro Ethernet
**Plain:** Labels for how far a network stretches: around one person, a group of buildings, or a whole city.
**Simple:** Like distances you cover at your desk, across school grounds or across town.

### home network
**Meaning:** The network in a household, usually one box acting as router, switch, Wi-Fi access point, DHCP server and firewall, connected to a modem or fiber terminal, with all devices sharing one public connection.
**Usage:** "My home network has the consoles on cable and everything else on Wi-Fi."
**Related:** router, Wi-Fi, NAT, DHCP
**Plain:** All the gadgets at home connected through one box, which gets them onto the internet.
**Simple:** A household with one front door that everyone uses to come and go.

### broadband
**Meaning:** A general term for fast, always-on internet access over fiber, cable, DSL, mobile radio or satellite, as opposed to dial-up. The minimum speed that counts as broadband differs between countries and changes over time.
**Usage:** "The site has no fiber yet, just whatever broadband the cable company offers."
**Related:** DSL, cable internet, FTTH, ISP
**Plain:** A fast internet connection that is always on, whatever kind of line brings it in.
**Simple:** Running water from the tap, ready anytime, instead of walking to a well for each bucket.

### DSL (digital subscriber line)
**Meaning:** Internet access over existing copper telephone lines, using frequencies above those for voice. Speed falls with distance to the provider's equipment, and variants such as ADSL and VDSL differ in rates and reach.
**Usage:** "We're far from the street cabinet, so the DSL sync rate is low."
**Related:** VDSL, modem, asymmetric connection, last mile
**Plain:** Internet that comes through the old telephone wire, while the phone can still be used.
**Simple:** Two conversations on one wire, one in a normal voice and one pitched so high you can't hear it.

### cable internet (DOCSIS)
**Meaning:** Internet over the coaxial cable network built for television, using the DOCSIS standard between the modem and the provider. Neighbors share capacity on the same segment, so speeds can drop at busy hours.
**Usage:** "Cable is fast at noon and slower in the evening, the segment is shared."
**Related:** DOCSIS, cable modem, shared medium, asymmetric connection
**Plain:** Internet through the TV cable. People in your area share it, so it can slow down when everyone is online.
**Simple:** One water pipe for the whole street: pressure drops when everybody showers at once.

### fiber to the home (FTTH, GPON)
**Meaning:** An optical fiber running all the way into the building. In GPON, a passive splitter shares one fiber from the provider among several homes, and an optical network terminal converts the light signal to Ethernet.
**Usage:** "FTTH is installed, the ONT is on the wall and our router plugs into it."
**Related:** optical fiber, ONT, passive optical network, broadband
**Plain:** A thin glass strand brings the internet as light right into your home, which allows very high speeds.
**Simple:** A water main connected inside your house, instead of a hose from the street corner.

### satellite internet (Starlink, GEO and LEO)
**Meaning:** Internet relayed by satellites to a dish at the user's site. Geostationary satellites sit very high, adding about half a second or more of round-trip delay, while low Earth orbit constellations such as Starlink are far closer and much quicker.
**Usage:** "On a geostationary link the calls are painful, a LEO service would feel almost normal."
**Related:** latency, ground station, low Earth orbit, WAN failover
**Plain:** Internet from space, useful where no cables reach. The lower the satellite, the shorter the wait.
**Simple:** A ball bounced off a low ceiling comes back sooner than one bounced off a high hall roof.

### dial-up
**Meaning:** Early consumer internet access in which a modem called the provider over the telephone network and sent data as audio tones. It topped out around 56 kbit/s and occupied the phone line while connected.
**Usage:** "Keep the payload small, as if someone were still on dial-up."
**Related:** modem, baud, DSL, broadband
**Plain:** The old way of getting online by having the computer make a phone call. It was very slow.
**Simple:** Describing a picture over the phone, one detail at a time, while nobody else can call.

### fixed wireless access (FWA)
**Meaning:** Home or office internet delivered by radio, often the 4G or 5G mobile network, to a stationary router or outdoor antenna instead of a cable. Speed depends on signal quality and how busy the cell is.
**Usage:** "No fiber out there, so we put in FWA with an antenna on the roof."
**Related:** 5G, LTE, CPE, WAN failover
**Plain:** Internet for a building that arrives over mobile radio, so no line has to be laid to the house.
**Simple:** Like a mobile phone signal feeding a box that gives your whole home Wi-Fi.

### speed test
**Meaning:** A measurement of download rate, upload rate and delay between your device and a test server. Results depend on the server chosen, Wi-Fi quality and other traffic, so repeat it over a cable before blaming the line.
**Usage:** "Run a speed test wired and send the provider the results."
**Related:** throughput, bandwidth, latency, iperf3
**Plain:** A quick check that shows how fast your internet connection is right now.
**Simple:** Timing a lap to see how fast you actually run, not how fast your shoes claim.

### data cap (fair use limit)
**Meaning:** A limit on how much data a plan includes in a billing period, after which the provider throttles the speed or charges extra. It matters for mobile backup lines, video and large updates.
**Usage:** "Don't let the backups run over the LTE line, we'll hit the data cap in a day."
**Related:** throttling, mobile data, traffic, fixed wireless access
**Plain:** A monthly allowance of data. Use it all up and the connection gets slow or costs more.
**Simple:** A bus pass with a set number of rides for the month.

### captive portal
**Meaning:** A web page that a public network shows before granting internet access, asking you to accept terms or log in. Until then traffic is redirected or blocked, which can confuse apps, HTTPS connections and VPNs.
**Usage:** "The VPN won't connect because the hotel's captive portal is still waiting for a click."
**Related:** hotspot, HTTP redirect, Wi-Fi, guest network
**Plain:** The sign-in page that pops up on hotel or café Wi-Fi before the internet works.
**Simple:** A receptionist who asks you to sign the guest book before opening the inner door.

### hotspot (tethering)
**Meaning:** A phone or router sharing its mobile data connection with other devices over Wi-Fi, USB or Bluetooth. It usually adds another layer of NAT and counts against the mobile plan's data.
**Usage:** "The office line is down, I'm tethering off my phone for now."
**Related:** mobile data, NAT, data cap, Wi-Fi
**Plain:** Your phone lends its internet connection to your laptop or other gadgets.
**Simple:** Letting a friend charge from your power bank when they have no socket.

### traffic (network traffic)
**Meaning:** The data moving across a network or link during some period, measured in volume, rate or packet counts. It is studied by source, destination and protocol to plan capacity and to spot problems or attacks.
**Usage:** "Most of the traffic on that link is video calls and cloud sync."
**Related:** bandwidth, flow records, top talkers, packet capture
**Plain:** All the data traveling through a network, much like vehicles on roads.
**Simple:** Counting the cars on a bridge to learn when it is busy and who is crossing.

### inbound vs outbound traffic
**Meaning:** Inbound traffic enters a network or host, outbound traffic leaves it. Firewalls usually block unsolicited inbound connections but allow outbound ones and their replies, and many clouds charge mainly for outbound data.
**Usage:** "Outbound works fine, we just need an inbound rule for the webhook."
**Related:** firewall rule, stateful firewall, egress, port forwarding
**Plain:** Inbound is what comes in to you, outbound is what you send out. Security rules treat them differently.
**Simple:** Your staff may go out and return freely, but strangers cannot walk in uninvited.

### routing
**Meaning:** Choosing the path packets take from one network to another. Each router looks up the destination address in its table and passes the packet to the next hop, using routes set by hand or learned through routing protocols.
**Usage:** "The ping fails because there's no routing back from their side."
**Related:** router, routing table, next hop, BGP
**Plain:** Deciding which way data should go to reach a computer on another network.
**Simple:** At each junction a traveler reads the sign for their destination and takes that road.

### switching
**Meaning:** Moving Ethernet frames inside a local network to the right port based on hardware addresses. A switch learns which address sits behind which port and floods a frame when it does not yet know.
**Usage:** "That's a switching problem, both hosts are in the same VLAN."
**Related:** switch, MAC address table, VLAN, routing
**Plain:** A box in the local network sends each piece of data only to the socket where the right device is plugged in.
**Simple:** An office mail clerk who learns who sits at which desk and stops asking around.

### forwarding
**Meaning:** The action of moving each incoming packet to the correct outgoing interface, based on tables already built by routing or address learning. Devices do it very quickly, often in dedicated hardware.
**Usage:** "The route is in the table, but forwarding is still dropping it, check the ACL."
**Related:** routing, forwarding table, data plane, next hop
**Plain:** Actually passing a piece of data along, once it is already known which way it should go.
**Simple:** A conveyor diverter pushing each suitcase onto the belt marked for its flight.

### hop
**Meaning:** One step on a packet's path, from one router to the next. Each router lowers the packet's TTL, and tracing tools list the hops between source and destination.
**Usage:** "Everything is fine up to hop six, then the latency jumps."
**Related:** traceroute, TTL, next hop, router
**Plain:** Each time data passes from one network station to the next counts as one hop.
**Simple:** Changing trains: each leg between two stations is one step of the journey.

### broadcast
**Meaning:** A transmission delivered to every device in the local network segment, such as an ARP question or a DHCP request. Routers do not forward it, and too much of it loads every host.
**Usage:** "The new client finds the DHCP server by broadcast, so it has to be in the same segment or use a relay."
**Related:** broadcast address, ARP, broadcast domain, multicast
**Plain:** One message sent to everybody on the local network at once.
**Simple:** Calling "who has the spare key?" across the office, so everyone hears and one person answers.

### backbone
**Meaning:** The high-capacity core links that connect the major parts of a network, such as buildings on a campus or cities for a provider. It carries combined traffic, so it is built with extra capacity and redundancy.
**Usage:** "The floor switches are gigabit, the backbone between buildings is fiber at ten times that."
**Related:** core switch, uplink, optical fiber, redundancy
**Plain:** The big main lines of a network that everything else feeds into.
**Simple:** The highways that smaller streets lead onto.

### last mile
**Meaning:** The final stretch of a provider's network to the customer's premises, by copper, cable, fiber or radio. It is often the slowest and most expensive part to upgrade.
**Usage:** "The provider's core is fine, our problem is the copper on the last mile."
**Related:** DSL, FTTH, fixed wireless access, ISP
**Plain:** The last piece of line between the provider and your home, which often limits how fast you can go.
**Simple:** A fast train to your town, then a slow walk to your door.

### network edge
**Meaning:** The outer part of a network where users and devices attach, or where it meets other networks. Access control, firewalls and content caches are often placed there, close to where traffic enters.
**Usage:** "Block that traffic at the network edge instead of letting it reach the core."
**Related:** access switch, edge router, firewall, CDN
**Plain:** The border of a network, where devices plug in and where it connects to the outside world.
**Simple:** The entrance gates of a stadium, where tickets are checked before anyone reaches the seats.

### virtual network
**Meaning:** A network defined in software on top of shared physical equipment, with its own addresses, subnets and rules. VLANs, overlay tunnels and cloud private networks are common forms.
**Usage:** "Staging sits in its own virtual network and can't see production at all."
**Related:** VLAN, overlay network, VPC, software-defined networking
**Plain:** A separate network that exists through settings, although it shares the same cables and boxes with others.
**Simple:** Painted lanes on one big floor that keep two kinds of traffic apart without building walls.

### latency vs bandwidth
**Meaning:** Latency is how long data takes to arrive, bandwidth is how much can be carried per second. Adding bandwidth does little for many small sequential requests, where round trips dominate.
**Usage:** "A fatter pipe won't help, the page makes eighty requests one after another."
**Related:** round-trip time, throughput, bandwidth-delay product, connection reuse
**Plain:** One is the wait before something arrives, the other is how much can arrive at once. They are not the same speed.
**Simple:** A cargo ship carries huge amounts but takes weeks. A bike courier carries little but arrives today.

### full duplex vs half duplex
**Meaning:** Full duplex lets both ends send and receive at the same time, as on modern switched Ethernet. Half duplex makes them take turns, as on Wi-Fi channels and old hubs. Mismatched settings on a link cause errors and poor speed.
**Usage:** "One side negotiated half duplex, that explains the collisions."
**Related:** auto-negotiation, late collision, duplex mismatch, Ethernet
**Plain:** Either both sides can talk at once, or they have to wait for each other to finish.
**Simple:** A telephone lets both talk together. A walkie-talkie lets only one talk at a time.

### simplex
**Meaning:** Communication that runs in one direction only, from sender to receiver, with no return channel on that path. Broadcast radio is an example, and a fiber pair consists of two one-way strands.
**Usage:** "The sensor feed is simplex, the receiver can't ask for anything to be sent again."
**Related:** half duplex, full duplex, broadcast, data diode
**Plain:** Information only travels one way, and the receiver cannot answer back.
**Simple:** A public announcement speaker: you hear it, but it can't hear you.

### network segmentation
**Meaning:** Dividing a network into separate zones with controlled traffic between them, using subnets, VLANs and firewall rules. It limits how far a fault, broadcast flood or intruder can spread.
**Usage:** "With proper segmentation, that infected laptop couldn't have reached the payment systems."
**Related:** VLAN, firewall, DMZ, zero trust
**Plain:** Splitting a network into walled-off sections, so trouble in one stays there.
**Simple:** Watertight compartments in a ship: one leaking room doesn't sink the whole vessel.

### redundancy (network redundancy)
**Meaning:** Having extra links, devices, power supplies or providers so traffic still flows when one fails. It only helps if the spares do not share a hidden weak point and are tested.
**Usage:** "Two uplinks in the same cable duct aren't real redundancy."
**Related:** failover, single point of failure, high availability, link aggregation
**Plain:** Keeping a spare of important network parts, so one breakdown does not cut everyone off.
**Simple:** A spare tire in the car, as long as it actually has air in it.

### failover (network failover)
**Meaning:** Automatically moving traffic to a standby line or device when the active one stops working. It needs a way to detect the failure, and existing connections may drop if state or the public address is not carried over.
**Usage:** "Pull the primary cable and time how long the failover takes."
**Related:** redundancy, VRRP, high availability, health check
**Plain:** When the main connection or box fails, a backup takes over by itself.
**Simple:** A backup generator that starts when the power goes out.

### high availability (HA pair)
**Meaning:** Designing so service continues through failures, often with two firewalls or routers configured as a pair that share a virtual address and synchronize state. If the active one dies, the other takes over.
**Usage:** "The firewalls run as an HA pair, so we can upgrade one while the other carries traffic."
**Related:** failover, virtual IP, VRRP, split brain
**Plain:** Two devices work as a team and look like one, so if one breaks, people hardly notice.
**Simple:** A pilot and co-pilot: either one can fly the plane.

### single point of failure (SPOF)
**Meaning:** One cable, device, provider or service whose failure stops everything behind it. Network diagrams are reviewed for these, including less obvious ones such as a shared power feed or a lone DNS server.
**Usage:** "That one core switch is a SPOF, if it dies the whole building is offline."
**Related:** redundancy, failover, high availability, network diagram
**Plain:** A single thing that, if it breaks, takes everything else down with it.
**Simple:** One bridge is the only way into a village. Close it and nobody gets in.

### load balancing
**Meaning:** Spreading connections or traffic over several servers or links, so none is overloaded and a failed one can be skipped. Decisions may rotate, count open connections or hash addresses so a client stays on one path.
**Usage:** "With load balancing across three nodes, we can restart one without downtime."
**Related:** load balancer, round robin, health check, sticky sessions
**Plain:** Sharing the work among several computers or connections instead of piling it all on one.
**Simple:** Opening more checkout lanes and pointing each new shopper to the shortest line.

### load balancer
**Meaning:** A device or program that receives incoming connections and distributes them to a pool of backend servers, skipping ones that fail health checks. Layer 4 balancers work on addresses and ports, layer 7 ones also read requests such as URLs.
**Usage:** "The load balancer marked both backends unhealthy, that's why everyone gets a 503."
**Related:** reverse proxy, health check, virtual IP, load balancing
**Plain:** A traffic director in front of several servers that decides which one handles each visitor.
**Simple:** A restaurant host seating guests at whichever waiter's tables have room.

### whois (RDAP)
**Meaning:** Lookups of registration data for domains and IP address blocks, such as the responsible organization, registrar and abuse contact. RDAP is the newer protocol with structured answers that is replacing classic WHOIS. Personal details are often hidden.
**Usage:** "Do a whois on that address range and find the abuse contact."
**Related:** domain registrar, regional internet registry, autonomous system, abuse contact
**Plain:** A public lookup that tells you which organization is registered behind a web address or a range of numbers.
**Simple:** Checking public property records to see who owns a piece of land.

### best effort delivery
**Meaning:** The service model of IP: the network tries to deliver each packet but guarantees neither arrival, order nor timing. Reliability, where needed, is added by protocols such as TCP or by the application.
**Usage:** "IP is best effort, so don't assume every datagram shows up."
**Related:** IP, TCP, UDP, packet loss
**Plain:** The network does its best to deliver your data but promises nothing. Others must check and resend.
**Simple:** Dropping a plain postcard in the mailbox: it usually arrives, but you get no receipt.

### quality of service (QoS)
**Meaning:** Rules that treat kinds of traffic differently on busy links, for example giving voice priority and limiting bulk transfers. Packets are classified, often marked with DSCP, and queued accordingly. It does not create extra bandwidth.
**Usage:** "Turn on QoS so the calls stop breaking up whenever someone uploads."
**Related:** DSCP, traffic shaping, queue, jitter
**Plain:** Telling network equipment which data is urgent, so calls go first and big downloads wait a moment.
**Simple:** An ambulance gets to pass while other cars pull over.

### SLA (service level agreement)
**Meaning:** A contract in which a provider commits to measurable targets, such as availability, latency, loss and time to repair, with remedies like credits when it misses them. Check how each figure is measured.
**Usage:** "The SLA promises a four hour repair time, start the clock by opening a ticket."
**Related:** uptime, mean time to repair, leased line, SLO
**Plain:** A provider's written promise about how reliable its service will be and what happens if it isn't.
**Simple:** A delivery guarantee: arrive late and you get some money back.

### uptime (network availability)
**Meaning:** The share of time a link, device or service is working, often quoted as a percentage such as 99.9, which still allows almost nine hours of downtime a year. On a single device it also means time since the last restart.
**Usage:** "The router's uptime is three minutes, so it rebooted, it didn't just lose the link."
**Related:** SLA, downtime, redundancy, monitoring
**Plain:** How much of the time something is up and working.
**Simple:** A shop meant to be open all year that counts every hour its door was stuck shut.

### maintenance window
**Meaning:** An agreed time slot, usually when traffic is low, for changes that might disrupt the network, such as upgrades or routing work. Users are told in advance and a rollback plan is ready.
**Usage:** "We'll swap the core switch in Sunday's maintenance window."
**Related:** change management, rollback, downtime, commit confirmed
**Plain:** A planned time for risky work on the network, chosen so it bothers as few people as possible.
**Simple:** Road crews repaving a busy street at night.

### network diagram
**Meaning:** A drawing of devices and how they connect. Physical diagrams show cables, ports and rack locations, logical ones show subnets, VLANs, routing and addresses. It is only useful when kept current.
**Usage:** "The network diagram still shows the old firewall, update it before someone trusts it."
**Related:** topology, IP address plan, documentation, VLAN
**Plain:** A map of the network showing what is connected to what.
**Simple:** A subway map: it shows the stations and lines so you can find where a problem sits.

### cache (network cache)
**Meaning:** Temporarily stored answers kept close to where they are needed, such as DNS records, ARP entries or web content at a proxy. It saves round trips, but an old entry can keep pointing somewhere outdated until it expires.
**Usage:** "Half the users still hit the old server, their DNS cache hasn't expired yet."
**Related:** TTL, DNS cache, ARP cache, CDN
**Plain:** A short-term memory of recent answers, so the same question doesn't have to travel across the network again.
**Simple:** A phone's recent calls list: quick to use, but wrong if the person changed their number.

### token (network authentication token)
**Meaning:** A piece of data that proves a client's identity or right to access, sent with requests or a login instead of the password each time. It should travel only encrypted, expire and be revocable.
**Usage:** "The VPN token expired overnight, log in again and it'll reconnect."
**Related:** authentication, session, TLS, RADIUS
**Plain:** A temporary digital pass that shows you already proved who you are.
**Simple:** A festival wristband: show it at each gate instead of buying a ticket again.

### event (network event)
**Meaning:** A recorded change or occurrence on the network, such as a link going down, a lost routing neighbor or a failed login. Monitoring systems collect and correlate events, so one fault does not look like fifty.
**Usage:** "There's a link down event at 02:14, right before all the alerts start."
**Related:** syslog, SNMP trap, alert, event correlation
**Plain:** Something that happened on the network and was noted down with the time.
**Simple:** An entry in a building's logbook: "2:14, back door opened".

### interface (network interface)
**Meaning:** A point where a device connects to a network, either a physical port or Wi-Fi radio, or a virtual one such as loopback, a VLAN or a tunnel. Each can have its own addresses, state and counters.
**Usage:** "The server has two interfaces, make sure the database only listens on the internal one."
**Related:** network interface card, loopback, IP address, MAC address
**Plain:** A connection point of a computer to a network, which can be a real socket or one that exists only in software.
**Simple:** The doors of a building, each leading to a different street.

### queue (packet queue)
**Meaning:** Packets waiting inside a device or host for their turn to be sent on a link. A short queue absorbs bursts, a long full one adds delay, and once it overflows packets are dropped.
**Usage:** "Latency explodes during uploads because the modem's queue is huge."
**Related:** buffer, bufferbloat, tail drop, quality of service
**Plain:** A waiting line for pieces of data when more arrive than can leave at once.
**Simple:** Cars lining up at a toll booth: a few wait briefly, and a very long line means a long delay.

### buffer (network buffer)
**Meaning:** Memory in a network device or operating system that holds data between receiving it and sending or processing it. Too little drops packets during bursts, while oversized buffers can add long delays.
**Usage:** "Increase the socket receive buffer, we're losing UDP packets during the spikes."
**Related:** queue, bufferbloat, socket buffer, packet drops
**Plain:** A small holding space where data waits when it arrives faster than it can be handled.
**Simple:** A sink that holds water while it pours in faster than the drain takes it.

### thread (connection thread)
**Meaning:** In a thread-per-connection server, a worker assigned to handle one connection, blocking while it waits for data. It is simple to write, but thousands of idle connections cost much memory and scheduling.
**Usage:** "Every slow client ties up a connection thread, and the pool is exhausted by noon."
**Related:** thread pool, multithreading, event loop, blocking I/O
**Plain:** A helper inside a server program that looks after one visitor at a time.
**Simple:** A shop assistant who stays with one customer until they leave, even while the customer is just browsing.

### multithreading (threaded server)
**Meaning:** A server design that handles several connections at once by running them on multiple threads, often from a fixed pool. A slow client then does not stall the others, but shared data needs locking and the pool size limits concurrency.
**Usage:** "The single-threaded server froze on one slow upload, so we made it multithreaded with a pool."
**Related:** thread pool, event loop, mutex, accept
**Plain:** The server looks after many visitors at the same time by giving the work to several helpers working side by side.
**Simple:** A bank with several tellers: one customer with a long request doesn't hold up the whole line.

### event loop (non-blocking I/O)
**Meaning:** A design where one thread watches many sockets and handles whichever is ready to read or write, without waiting on any single one. It relies on facilities like epoll or kqueue, and one slow handler delays everything.
**Usage:** "Don't do that heavy hashing in the event loop, every other connection will stall."
**Related:** non-blocking socket, epoll, asynchronous I/O, thread pool
**Plain:** One worker keeps checking which connection needs attention and serves it briefly, instead of waiting on each one.
**Simple:** A single waiter serving many tables, going wherever a hand is raised, never standing by while someone chews.

### state (connection state)
**Meaning:** What an endpoint or device remembers about a connection, such as whether TCP is in LISTEN, ESTABLISHED or TIME_WAIT, plus sequence numbers and timers. Firewalls and NAT keep their own copy.
**Usage:** "Thousands of sockets are stuck in CLOSE_WAIT, the app never closes them."
**Related:** TCP state machine, TIME_WAIT, stateful firewall, netstat
**Plain:** The notes a computer keeps about each conversation, like whether it is starting, running or ending.
**Simple:** A waiter remembering which tables have ordered, which are eating and which want the bill.

### profile (network profile)
**Meaning:** Saved settings for a particular network, such as a Wi-Fi name with its password, or in Windows the public, private or domain category that decides which firewall rules and sharing options apply.
**Usage:** "The network is set to the public profile, that's why file sharing is blocked."
**Related:** Windows Firewall, Wi-Fi, SSID, network discovery
**Plain:** Remembered settings for a place you connect, including how much the computer should trust it.
**Simple:** You behave differently at home than in a crowded station, and your computer does too.

### build (firmware build)
**Meaning:** The exact software version running on a router, switch or access point, including its build number. Bugs and security fixes are tied to it, so support and vulnerability checks ask for it first.
**Usage:** "Which firmware build is on that switch? The crash is fixed in a later one."
**Related:** firmware update, release notes, vulnerability, show commands
**Plain:** The precise edition of the software inside a network device.
**Simple:** The printing number of a textbook: a known typo may be fixed in a later printing.

### router login page (192.168.1.1)
**Meaning:** The router's built-in web interface, opened by typing its local address in a browser. 192.168.1.1 and 192.168.0.1 are common, but the default gateway in your network settings shows the real one.
**Usage:** "Log into the router at the gateway address and check the port forwarding."
**Related:** default gateway, default router password, web interface, factory reset
**Plain:** A settings page for your Wi-Fi box that you open in a web browser from home.
**Simple:** The control panel of your home's heating, except you reach it by typing a number into the browser.

### default router password
**Meaning:** The administrator login a router ships with, sometimes identical across a model and publicly documented. Change it during setup, keep remote administration off unless needed, and check for unknown settings if it was left unchanged.
**Usage:** "It still has the default router password, change that before anything else."
**Related:** factory reset, router login page, credential, remote management
**Plain:** The password the box had when you bought it. Others may know it, so pick your own right away.
**Simple:** A new suitcase lock set to 000: fine in the shop, useless on a trip.

### DHCP server
**Meaning:** The service that automatically leases IP addresses to devices and tells them the subnet mask, gateway and DNS servers. In homes it runs in the router, and a second unintended one on a network causes confusion.
**Usage:** "Someone plugged in an old router, and now two DHCP servers are handing out addresses."
**Related:** DHCP lease, address pool, default gateway, rogue DHCP
**Plain:** The part of the network that gives each new device its address and settings, so you don't type them in.
**Simple:** A coat check handing you a numbered ticket when you arrive, and taking it back later.

### what is my IP (public IP lookup)
**Meaning:** Asking an outside service which address your requests come from. It shows the public address of your router, VPN or provider's NAT, not the private one on your device.
**Usage:** "Check what is my IP before and after connecting the VPN, it should change."
**Related:** public IP, NAT, VPN, carrier-grade NAT
**Plain:** Finding the address websites see when you visit them.
**Simple:** Asking a friend what number showed on their phone when you called.

### IP geolocation
**Meaning:** Estimating where an address is used from databases of address block assignments and measurements. The country is usually right, the city is often off, and VPNs or mobile networks can place a user far away.
**Usage:** "Don't block the order just because IP geolocation says another city."
**Related:** public IP, VPN, geoblocking, whois
**Plain:** Guessing where someone is from their internet address. It is a rough guess, not a precise location.
**Simple:** A phone area code hints at a region, but the caller may have moved away.

### IP ban
**Meaning:** Refusing connections or requests from a particular address or range to stop abuse. Because many users can share one address through NAT and addresses get reassigned, it can hit innocent people and is easy to sidestep.
**Usage:** "The IP ban locked out the whole school, they all come through one address."
**Related:** rate limiting, firewall rule, NAT, blocklist
**Plain:** A service stops answering a certain internet address. Everyone sharing that address is shut out too.
**Simple:** Barring one house number from a shop, even though several families live there.

### lag (network lag)
**Meaning:** A noticeable delay between an action and its result caused by the connection, felt in games, calls and remote desktops. High latency, jitter and packet loss all contribute, and a slow computer can look similar.
**Usage:** "I'm getting lag on the remote desktop, is someone saturating the uplink?"
**Related:** latency, jitter, packet loss, ping
**Plain:** The annoying wait before what you do shows up, because data is slow getting there and back.
**Simple:** On a bad video call you both start talking at once, because each hears the other late.

### VoIP (voice over IP)
**Meaning:** Carrying phone calls as packets over data networks. Signaling, often SIP, sets up the call and RTP usually carries the audio. Quality depends more on low delay, jitter and loss than on large bandwidth.
**Usage:** "The VoIP calls sound choppy, check jitter on that link before you blame the phones."
**Related:** SIP, RTP, jitter, quality of service
**Plain:** Phone calls that travel over the internet or office network instead of old telephone lines.
**Simple:** Your voice is cut into tiny recordings, sent off one by one and played back in order.

### SIP trunk
**Meaning:** A provider service that connects a company's phone system to the public telephone network over IP using SIP, replacing physical telephone lines. Capacity is set in simultaneous calls.
**Usage:** "The SIP trunk is down, internal calls work but nothing reaches outside."
**Related:** VoIP, PBX, SIP, codec
**Plain:** An internet-based phone line for a business that carries many calls at once to the regular phone network.
**Simple:** One shared digital pipe in place of a thick bundle of separate telephone wires.

### NAS (network-attached storage)
**Meaning:** A dedicated box with disks that shares files over the network using protocols such as SMB or NFS. Disk redundancy protects against a failed drive, not against deletion, theft or ransomware, so back it up too.
**Usage:** "Copy the build artifacts to the NAS so everyone on the team can grab them."
**Related:** SMB, NFS, RAID, network drive
**Plain:** A small storage computer on your network that several people can save files to.
**Simple:** A shared filing cabinet in the hallway that everyone in the office can open.

### storage area network (Fibre Channel SAN)
**Meaning:** A dedicated network linking servers to shared storage, giving them raw block volumes that behave like local disks. Classic designs use Fibre Channel adapters and switches, usually with two separate fabrics for redundancy.
**Usage:** "The volume lives on the SAN, so the VM can move hosts without copying its disk."
**Related:** Fibre Channel, LUN, iSCSI, multipathing
**Plain:** A separate fast network just for connecting servers to a big shared pool of disks.
**Simple:** A private service corridor between workshops and warehouse, so stock doesn't clog the public halls.

### iSCSI
**Meaning:** A protocol that carries SCSI disk commands over TCP/IP, so a server (the initiator) can use a volume on a storage system (the target) as if it were a local drive. It is often kept on its own network or VLAN.
**Usage:** "The iSCSI target dropped for a second and the filesystem went read-only."
**Related:** SAN, initiator and target, block storage, jumbo frame
**Plain:** A way to use a disk that sits elsewhere on the network as though it were plugged into your computer.
**Simple:** A very long drive cable, made out of the ordinary network.

### network drive (mapped drive)
**Meaning:** A shared folder on another machine attached so it appears as a local drive, for example as Z: in Windows, usually over SMB. It stops working when the network, VPN or login does.
**Usage:** "Your Z: drive shows a red X because you're not on the VPN."
**Related:** SMB, file share, UNC path, NAS
**Plain:** A folder that lives on another computer but shows up in your own file window like a disk.
**Simple:** A shortcut door from your room into a shared storeroom down the hall.

### MAC filtering
**Meaning:** Allowing or blocking devices on a switch or Wi-Fi by their hardware address. Addresses are visible on the air and can be changed in software, so it is an inventory aid more than real security.
**Usage:** "Don't rely on MAC filtering, use proper Wi-Fi encryption and a strong password."
**Related:** MAC address, WPA3, 802.1X, MAC address randomization
**Plain:** A guest list based on each gadget's built-in number. It is easy to fake, so it protects little.
**Simple:** A door guard who trusts name tags that anyone could write themselves.

### parental controls (router)
**Meaning:** Router features that limit online hours, pause devices or block categories of sites, usually per device and often through DNS filtering. Mobile data, VPNs or a changed hardware address can bypass them.
**Usage:** "Set the tablet to go offline at nine in the router's parental controls."
**Related:** DNS filtering, router login page, MAC address, guest network
**Plain:** Settings in the Wi-Fi box that let adults limit when children's devices are online and which sites open.
**Simple:** A timer on the TV socket, plus a list of channels that stay locked.

### IoT network
**Meaning:** The network that smart devices and sensors use, at home or in industry. Because many of them get few updates, they are often placed on a separate VLAN or guest network with restricted access.
**Usage:** "Put the smart plugs on the IoT network so they can't talk to the laptops."
**Related:** network segmentation, VLAN, Zigbee, MQTT
**Plain:** IoT means internet of things: gadgets like smart bulbs and sensors, often kept on a network of their own.
**Simple:** Letting delivery people onto the porch only, not into the whole house.

### subnet calculator
**Meaning:** A tool that takes an address and prefix length and shows the network address, broadcast address, usable host range and mask, or splits a block into smaller subnets. It helps avoid overlaps and arithmetic mistakes.
**Usage:** "Run that /27 through a subnet calculator before you assign the gateway address."
**Related:** CIDR notation, subnet mask, broadcast address, IP address plan
**Plain:** A helper that does the math of which addresses belong to a network range.
**Simple:** Like a date calculator that tells you which days fall in a period, but for address numbers.

### network engineer and network administrator
**Meaning:** Two overlapping job roles. An engineer typically designs and builds networks and plans changes, while an administrator runs them day to day: accounts, monitoring, updates and faults. Small organizations often have one person doing both.
**Usage:** "Ask the network engineer about the redesign, the administrator can add your port today."
**Related:** NOC, change management, CCNA, network documentation
**Plain:** The people who plan, set up and look after an organization's network.
**Simple:** One draws up and installs the plumbing, the other keeps it running and unclogs it.

### CCNA
**Meaning:** Cisco Certified Network Associate, a widely known entry-level certification covering network fundamentals, switching, routing, IP services, security basics and automation. Much of the knowledge carries over to other vendors' equipment.
**Usage:** "She's studying for the CCNA, let her configure the lab switches."
**Related:** Cisco IOS, subnetting, VLAN, OSPF
**Plain:** A well-known beginner's certificate showing that someone understands how networks work.
**Simple:** A driving license for networks: it shows you learned the basics and passed the test.

### IP address plan
**Meaning:** A documented scheme saying which address ranges and VLANs belong to which site and purpose, with room to grow. It prevents overlaps, which become painful when sites are joined by VPN.
**Usage:** "Check the IP address plan first, that range is already used by the branch office."
**Related:** subnetting, CIDR notation, IPAM, VLAN
**Plain:** A written list of which network addresses are meant for what, so nothing gets used twice.
**Simple:** A city numbering its streets and houses in advance, so two homes never share an address.

### leased line
**Meaning:** A dedicated connection rented from a provider between two sites or to the internet, with fixed, usually symmetric bandwidth that is not shared with other customers and an SLA. It costs much more than consumer broadband.
**Usage:** "The two data centers are joined by a leased line, with a VPN over the internet as backup."
**Related:** SLA, symmetric connection, WAN, MPLS
**Plain:** A private line a company rents so it always has the same speed to itself.
**Simple:** Renting your own lane on a highway that no one else may drive in.

### Metro Ethernet
**Meaning:** A provider service that offers Ethernet connections across a city, letting a company join sites or reach the internet with ordinary Ethernet hand-offs. It can be point-to-point or connect several sites as one network.
**Usage:** "The provider delivers Metro Ethernet, so we just get a fiber port and a VLAN tag."
**Related:** Ethernet, MAN, VLAN, leased line
**Plain:** A company's buildings around a city get linked through a provider as if by a very long network cable.
**Simple:** Stretching the office hallway across town, so the other building feels like the next room.

### remote access to a home network
**Meaning:** Reaching devices at home from outside. A VPN into the router or a mesh VPN is the safer way, while forwarding ports exposes a service to the whole internet. Carrier-grade NAT can block incoming connections entirely.
**Usage:** "Don't port forward the NAS login, set up a VPN and connect through that."
**Related:** VPN, port forwarding, dynamic DNS, carrier-grade NAT
**Plain:** Using your home computers or storage while you are away, ideally through a private encrypted connection.
**Simple:** Using your own key to get in, instead of leaving a window open.

### smart home hub (network bridge)
**Meaning:** A device that joins low-power gadgets using radios such as Zigbee, Z-Wave or Thread to the home's IP network, passing messages between them so apps can control them.
**Usage:** "The bulbs are Zigbee, so they only show up once the hub is on the network."
**Related:** Zigbee, Z-Wave, Thread, IoT network
**Plain:** A small box that lets smart bulbs and sensors, which speak their own radio language, talk to your phone.
**Simple:** An interpreter standing between two people who speak different languages.

### link-local discovery (finding printers and TVs)
**Meaning:** Devices announcing or asking for services on the local network, with protocols such as mDNS and SSDP, so printers and TVs appear without configuration. The messages normally do not cross routers or VLANs.
**Usage:** "The phone can't see the TV because it's on the guest Wi-Fi, discovery doesn't cross over."
**Related:** mDNS, SSDP, multicast, DNS-SD
**Plain:** How your phone finds the printer or TV by itself, as long as both are on the same local network.
**Simple:** Calling "any printers here?" in a room. Only those in the same room can answer.

### multihoming (two providers)
**Meaning:** Connecting a network to two or more internet providers, so it stays reachable if one fails. Larger networks announce their own address space with BGP, smaller ones often just switch outgoing traffic between lines.
**Usage:** "We're multihomed, but check that both providers don't use the same duct into the building."
**Related:** BGP, autonomous system, WAN failover, redundancy
**Plain:** Having two separate internet companies, so there is a second way out if one goes down.
**Simple:** A house with a front and a back entrance onto different streets.

### WAN failover (LTE backup)
**Meaning:** The router detects that the main internet line is down and sends traffic over a mobile connection instead, switching back later. The public address changes, and incoming services or heavy data use may not work well on the backup.
**Usage:** "The fiber was cut, but WAN failover kicked in and the card terminals kept working."
**Related:** LTE, health check, data cap, multihoming
**Plain:** If the cable internet stops, the router uses the mobile network until the cable works again.
**Simple:** When the tap runs dry, you switch to the bottled water you keep for emergencies.

### proxy server
**Meaning:** A server that makes or receives connections on behalf of others. A forward proxy sits in front of clients and can filter, cache and log their requests, while a reverse proxy sits in front of servers. The far side sees the proxy's address.
**Usage:** "The build fails in the office because npm doesn't know about the proxy server."
**Related:** reverse proxy, HTTP CONNECT, NAT, cache
**Plain:** A middleman computer that passes your requests on, so the other side talks to it instead of to you.
**Simple:** An assistant who makes calls in your name and relays the answers.

### bastion host (jump host)
**Meaning:** A hardened server exposed to a less trusted network as the only entry point to internal machines. Administrators connect to it first and continue from there, which allows strong authentication and logging in one place.
**Usage:** "SSH through the jump host, the database servers have no public address."
**Related:** SSH, ProxyJump, DMZ, firewall
**Plain:** One well-guarded computer you must pass through before you can reach the private ones.
**Simple:** A single staffed entrance to a building, where every visitor signs in before going further.

### air gap
**Meaning:** Keeping a system or network without any physical or wireless connection to other networks. It strongly limits remote attacks, but data carried in on removable media can still bring in malware, and updates take manual work.
**Usage:** "That control network is air gapped, patches go in on a scanned USB drive."
**Related:** network segmentation, data diode, removable media, industrial control system
**Plain:** A computer deliberately left unconnected, so nobody can reach it over a network.
**Simple:** Keeping a recipe only in a notebook in a safe, never on any phone or computer.

### uplink and downlink
**Meaning:** An uplink is a connection from a device toward the core or provider, such as an access switch's link to the distribution switch. A downlink runs toward end devices. In satellite and mobile use they mean sending up and receiving down.
**Usage:** "All 48 ports share one uplink, that's your bottleneck."
**Related:** trunk port, backbone, oversubscription, link aggregation
**Plain:** The uplink leads toward the center and the internet, the downlink leads out to the devices.
**Simple:** Like a tree: toward the trunk is the uplink, out toward the twigs is the downlink.

### network mask mistake
**Meaning:** A wrong subnet mask makes a host misjudge which addresses are local. It then asks ARP for remote hosts directly, or sends local traffic to the gateway, so some destinations work and others mysteriously do not.
**Usage:** "One PC can reach the internet but not half the office, check for a network mask mistake."
**Related:** subnet mask, default gateway, ARP, CIDR notation
**Plain:** The computer has the wrong idea of which neighbors are on its own network, so some messages go the wrong way.
**Simple:** Thinking a house across town is next door, and shouting over the fence instead of mailing it.

### hexadecimal and binary in addressing
**Meaning:** Network addresses are binary numbers. IPv4 is written in decimal bytes, while MAC and IPv6 addresses use hexadecimal, where one digit stands for four bits. Subnet math is easiest to follow in binary.
**Usage:** "Write the mask out in binary and you'll see why .192 means two extra bits."
**Related:** subnet mask, MAC address, IPv6, bit
**Plain:** Computers count with ones and zeros. Hexadecimal is a shorter way of writing them, using digits 0 to 9 and letters A to F.
**Simple:** Like writing "a dozen" instead of drawing twelve marks: the same amount, just shorter.

### RFC (Request for Comments)
**Meaning:** A numbered document series that defines internet protocols and practices, including IP, TCP and many HTTP standards. Not every RFC is a standard, and a published one is never edited but replaced or updated by a newer one.
**Usage:** "Check the RFC before you argue about what the header is allowed to contain."
**Related:** IETF, Internet Standard, protocol, errata
**Plain:** The public written rules of the internet, each with its own number.
**Simple:** A numbered rulebook series where a new edition gets a new number and the old one stays on the shelf.

### IETF, IEEE and IANA
**Meaning:** Three bodies behind networking standards. The IETF writes internet protocols as RFCs, the IEEE standardizes technologies such as Ethernet (802.3) and Wi-Fi (802.11), and IANA coordinates IP address blocks, protocol numbers, ports and the DNS root.
**Usage:** "The IEEE defines the Wi-Fi part, the IETF what runs on top, and IANA hands out the port numbers."
**Related:** RFC, Ethernet, port number, ICANN
**Plain:** One group writes internet rules, one writes cable and radio rules, and one keeps the official lists of numbers.
**Simple:** One committee writes traffic rules, one sets road construction specs, and an office assigns license plates.

### RIR (RIPE NCC, ARIN, APNIC)
**Meaning:** Regional internet registries distribute IP address blocks and autonomous system numbers in their part of the world and keep the registration records. The five are RIPE NCC, ARIN, APNIC, LACNIC and AFRINIC.
**Usage:** "We're in Europe, so the AS number request goes through RIPE NCC or a member of it."
**Related:** IANA, autonomous system, IPv4 exhaustion, whois
**Plain:** Organizations that hand out internet address numbers for large regions and record who holds them.
**Simple:** Regional offices that issue house numbers from a national pool and keep the register.
