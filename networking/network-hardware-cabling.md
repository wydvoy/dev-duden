# Network hardware and cabling

Cables, connectors and network devices.

### patch cable
**Meaning:** A short, flexible ready-made cable for connecting devices to wall sockets, or patch panel ports to switches. Its stranded wires bend well but carry signals less far than solid installation cable.
**Usage:** "Grab a one meter patch cable, we're re-patching port 14."
**Related:** patch panel, twisted pair cable (Cat 5e, Cat 6, Cat 6A, RJ45), crimping, IDF and MDF (wiring closets)
**Plain:** It is a short cable with plugs on both ends for the last little hop between devices or sockets.
**Simple:** The extension lead between the wall and your lamp, as opposed to the wiring hidden inside the wall.

### patch panel
**Meaning:** A rack-mounted strip of ports where permanent building cables are terminated. Short patch cables then link chosen ports to a switch, so connections change without touching the fixed wiring.
**Usage:** "Label the patch panel, nobody knows which port goes to the meeting room."
**Related:** patch cable, network rack (19-inch rack), IDF and MDF (wiring closets)
**Plain:** It is a board of sockets where all the cables from the walls end up, ready to be connected as needed.
**Simple:** An old telephone switchboard: every room's line ends in a socket, and short cords decide what connects.

### crossover cable
**Meaning:** An Ethernet cable that swaps the transmit and receive pairs so two similar devices, such as two PCs, can connect directly. Auto MDI-X on modern ports makes it largely unnecessary.
**Usage:** "You don't need a crossover cable, both ports sort it out themselves."
**Related:** T568A and T568B, patch cable, twisted pair cable (Cat 5e, Cat 6, Cat 6A, RJ45)
**Plain:** A special cable that crosses the sending and receiving wires, once needed to link two computers directly.
**Simple:** Two tin-can phones need one person's mouthpiece to lead to the other's earpiece.

### T568A and T568B
**Meaning:** Two standard color orders for wiring the eight conductors of twisted pair connectors and jacks. They swap the green and orange pairs. Use the same one at both ends for a straight-through cable.
**Usage:** "The building is wired to T568B, crimp your ends the same way."
**Related:** crimping, crossover cable, patch panel, cable tester
**Plain:** They are two agreed orders for the colored wires inside a network plug.
**Simple:** Two ways to arrange crayons in a box. Either works, as long as both ends of the cable match.

### crimping
**Meaning:** Fixing a connector such as an RJ45 plug onto a cable with a crimp tool, which presses the contacts into the wires and clamps the jacket. Wire order and untwisted length affect whether the link works well.
**Usage:** "I crimped it twice and pin 3 still has no contact."
**Related:** T568A and T568B, cable tester, patch cable
**Plain:** It means squeezing a plug onto the end of a network cable with special pliers.
**Simple:** Like clamping the metal tip onto a shoelace, except eight tiny wires must each land in the right slot.

### cable tester
**Meaning:** A tool that checks a network cable for open, shorted, swapped or split wires. Simple models check continuity and pin order, while certifiers also measure whether the run meets its category's performance.
**Usage:** "The cheap cable tester says it's fine, but that doesn't prove it'll do ten gigabit."
**Related:** crimping, T568A and T568B, OTDR (optical time-domain reflectometer), link light (port LED)
**Plain:** A small gadget that shows whether every wire in a cable is connected in the right place.
**Simple:** Checking each colored light on a string one by one to find the broken or misplaced one.

### shielded vs unshielded cable (STP, UTP)
**Meaning:** Unshielded twisted pair relies on the twisting to resist interference and suits most rooms. Shielded cable adds foil or braid for electrically noisy places, and needs compatible, properly grounded connectors to help.
**Usage:** "The run goes past the motors, pull shielded cable there."
**Related:** twisted pair cable (Cat 5e, Cat 6, Cat 6A, RJ45), Cat 8 and cable categories, fiber optic cable
**Plain:** Some network cables have an extra metal wrapping that protects the signal from electrical noise. STP means shielded twisted pair, UTP unshielded.
**Simple:** A conversation next to machinery needs a soundproof booth. In a quiet office, ordinary walls do.

### cable length limit (100 meter limit)
**Meaning:** Twisted pair Ethernet is specified for channels up to 100 meters, including patch cables, and some speeds or categories allow less. Beyond that, add a switch or use fiber.
**Usage:** "The gate camera is 140 meters out, copper won't do it, run fiber."
**Related:** twisted pair cable (Cat 5e, Cat 6, Cat 6A, RJ45), repeater, fiber optic cable, media converter
**Plain:** A normal network cable only works reliably up to about 100 meters.
**Simple:** Shouting across a yard works. Across several fields you need someone to pass the message on, or a phone.

### Cat 8 and cable categories
**Meaning:** Ratings for twisted pair cabling that state its tested frequency and supported speeds, such as Cat 5e for gigabit, Cat 6A for 10 gigabit over 100 meters and Cat 8 for 25 or 40 gigabit over about 30 meters.
**Usage:** "Skip Cat 8 for the office, Cat 6A covers everything we'll plug in."
**Related:** twisted pair cable (Cat 5e, Cat 6, Cat 6A, RJ45), Ethernet speeds (1G, 2.5G, 10G, 100G), cable length limit (100 meter limit)
**Plain:** Cat means category. The number on a cable tells how fast it can carry data, and higher isn't always needed.
**Simple:** Road classes: a highway allows higher speed, but your bicycle won't go faster on it.

### fiber optic cable
**Meaning:** Cable with thin glass or plastic cores that carry data as light. It spans far longer distances than copper at high speeds and is immune to electrical interference, but bends and dirty connector ends cause loss.
**Usage:** "The fiber between the buildings was bent too tightly in the cabinet."
**Related:** single-mode vs multimode fiber, LC, SC and MPO connectors, fiber splicing, media converter
**Plain:** A cable that sends information as flashes of light through glass, very fast and very far.
**Simple:** Signaling with a flashlight down a mirrored tube: the light bounces along and comes out at the other end.

### single-mode vs multimode fiber
**Meaning:** Single-mode fiber has a very thin core that carries one light path over many kilometers. Multimode has a wider core, works with cheaper optics and suits short runs. Transceivers must match the fiber type.
**Usage:** "These optics are single-mode and the riser is multimode, no link."
**Related:** fiber optic cable, LC, SC and MPO connectors, optical power budget (dBm loss)
**Plain:** One kind of glass cable is thin and made for long distances, the other is thicker and cheaper to use over short ones.
**Simple:** A narrow straight pipe keeps a signal tidy for miles. In a wide one it bounces around and blurs sooner.

### LC, SC and MPO connectors
**Meaning:** Common fiber plug types. LC is small and typical on transceivers, SC is a larger push-pull plug, and MPO holds many fibers in one connector for high-speed parallel links.
**Usage:** "The panel is SC and the switch optics are LC, order the hybrid patch cords."
**Related:** fiber optic cable, single-mode vs multimode fiber, patch panel, DAC cable (direct attach copper, twinax)
**Plain:** These are different plug shapes for glass network cables. The plug has to fit the socket.
**Simple:** Like USB plug shapes: same job, different sizes, and one with many lanes in a single wide head.

### fiber splicing
**Meaning:** Joining two optical fibers permanently, most often by fusion, where an electric arc melts the aligned ends together. It gives very low loss and is used to repair breaks and terminate runs.
**Usage:** "The digger cut the line, the crew is splicing it now."
**Related:** fiber optic cable, OTDR (optical time-domain reflectometer), optical power budget (dBm loss)
**Plain:** It is welding two hair-thin glass threads into one so light passes through the joint.
**Simple:** Like melting two ends of a glass rod together, done by a machine that lines them up more precisely than any hand.

### optical power budget (dBm loss)
**Meaning:** The loss an optical link can tolerate: transmitter output minus receiver sensitivity. Fiber length, splices, connectors and splitters each use part of it, and too little received light causes errors or no link.
**Usage:** "We're receiving minus 27 dBm, that's under what the optic can handle."
**Related:** single-mode vs multimode fiber, fiber splicing, OTDR (optical time-domain reflectometer), media converter
**Plain:** Light fades along the way. The budget is how much fading is allowed before the other end can't read it.
**Simple:** A water bucket with small leaks at every joint must still arrive with enough water to use.

### OTDR (optical time-domain reflectometer)
**Meaning:** A test instrument that sends light pulses into a fiber and measures reflections over time. The trace shows length and the position of breaks, bends, splices and bad connectors.
**Usage:** "The OTDR shows an event at 2.3 kilometers, that's about where the road works are."
**Related:** fiber splicing, fiber optic cable, optical power budget (dBm loss), cable tester
**Plain:** A device that finds where a glass cable is damaged, without digging along its whole length.
**Simple:** Shouting into a cave and timing the echo tells you how far away the wall is.

### DAC cable (direct attach copper, twinax)
**Meaning:** A short copper cable with transceiver-shaped ends permanently attached, plugged into SFP or QSFP ports. It is a cheap, low-power way to connect equipment within a rack or to the next one.
**Usage:** "It's two meters between the server and the switch, just use a DAC."
**Related:** network rack (19-inch rack), LC, SC and MPO connectors, Ethernet speeds (1G, 2.5G, 10G, 100G)
**Plain:** A ready-made short cable for linking servers and switches at high speed, with the plugs built on.
**Simple:** For two neighbors, a string between windows is cheaper than setting up radio equipment.

### media converter
**Meaning:** A small device that passes Ethernet between different media, typically copper on one side and fiber on the other. It extends reach to equipment that lacks an optical port.
**Usage:** "Put a media converter at the barn end, the old switch only has copper."
**Related:** fiber optic cable, cable length limit (100 meter limit), repeater
**Plain:** A little box that translates between ordinary network cable and glass cable.
**Simple:** A travel plug adapter: it lets two things with different connections work together.

### DWDM and CWDM (wavelength multiplexing)
**Meaning:** Sending several independent links over one fiber by using different light wavelengths. Coarse multiplexing spaces them widely and is cheaper, while dense multiplexing packs many more channels for high-capacity long routes.
**Usage:** "We're out of fiber pairs, add CWDM and run four links on the one we have."
**Related:** dark fiber, fiber optic cable, single-mode vs multimode fiber, optical power budget (dBm loss)
**Plain:** One glass fiber carries several connections at once, each using its own color of light.
**Simple:** Several radio stations share the air by broadcasting on different frequencies.

### dark fiber
**Meaning:** Installed optical fiber that is leased or owned without any active service on it. The customer adds their own equipment, chooses speeds and wavelengths, and is responsible for running the link.
**Usage:** "We lease dark fiber between the sites and upgrade speed by swapping optics."
**Related:** DWDM and CWDM (wavelength multiplexing), submarine cable (undersea cable), optical power budget (dBm loss)
**Plain:** You rent the bare glass line and supply the equipment that shines light through it yourself.
**Simple:** Renting an empty railway track and running your own trains on it.

### submarine cable (undersea cable)
**Meaning:** Fiber cable laid on the seabed that carries most traffic between continents, with powered repeaters along long routes. Damage from anchors or quakes can slow or reroute whole regions until a repair ship fixes it.
**Usage:** "Latency to that region doubled, a submarine cable is out and traffic is going the long way."
**Related:** fiber optic cable, dark fiber, repeater, point of presence (PoP)
**Plain:** Cables on the ocean floor that carry internet traffic between continents.
**Simple:** A bridge across the ocean for data. If one closes, everyone detours over the others.

### Ethernet speeds (1G, 2.5G, 10G, 100G)
**Meaning:** Standard link rates in gigabits per second. 1G is typical for office devices, 2.5G appears on newer home gear and access points, and 10G to 100G and above serve uplinks, servers and data centers.
**Usage:** "The access point has a 2.5G port but the switch only does 1G."
**Related:** link speed (negotiated link rate), Cat 8 and cable categories, wire speed (line rate), uplink port
**Plain:** The numbers say how much data a cable connection can carry each second. G means gigabit, a billion bits.
**Simple:** Pipes of different widths: a garden hose is fine for one tap, a water main feeds the whole street.

### link speed (negotiated link rate)
**Meaning:** The rate two connected ports agree on through autonegotiation, limited by the weaker port and the cable. A damaged pair can make a gigabit link fall back to 100 megabits.
**Usage:** "The NIC negotiated only 100 megabits, swap the cable."
**Related:** Ethernet speeds (1G, 2.5G, 10G, 100G), link light (port LED), cable tester
**Plain:** The speed both ends of a cable settled on when they connected.
**Simple:** Two walkers holding hands go at the slower one's pace, and slower still on a bad path.

### hub (Ethernet hub)
**Meaning:** An old device that repeats every incoming signal to all other ports, so all connected devices share the bandwidth and can see each other's traffic. Switches have replaced it.
**Usage:** "Someone dug out an old hub and now the whole desk cluster is slow."
**Related:** repeater, bridge (network bridge), unmanaged vs managed switch, MAC address table (CAM table)
**Plain:** An outdated box that copies everything it hears to everyone connected to it.
**Simple:** A person who reads every letter aloud to the whole room instead of handing it to its owner.

### repeater
**Meaning:** A device that receives a weakened signal and sends out a fresh copy to extend its reach, without looking at addresses. Wireless repeaters do this over radio, often at the cost of throughput.
**Usage:** "The Wi-Fi repeater gives you more bars but half the speed."
**Related:** hub (Ethernet hub), cable length limit (100 meter limit), submarine cable (undersea cable)
**Plain:** A box that boosts a fading network signal so it travels farther.
**Simple:** A relay runner takes the baton and sets off again with fresh legs.

### bridge (network bridge)
**Meaning:** A device or software function that joins network segments at the link layer into one local network, learning which MAC addresses are on each side and forwarding frames only where needed.
**Usage:** "Bridge the two interfaces so the camera and the PC end up in one network."
**Related:** Linux bridge, MAC address table (CAM table), bridge mode (modem mode), repeater
**Plain:** It connects two parts of a local network so they behave like one.
**Simple:** Knocking a doorway between two rooms, so people in both are now in the same party.

### unmanaged vs managed switch
**Meaning:** An unmanaged switch forwards traffic with nothing to configure. A managed switch lets you set VLANs, link aggregation, port security and monitoring, and see statistics, at higher cost and effort.
**Usage:** "You can't tag VLANs on that, it's an unmanaged switch."
**Related:** smart switch (web-managed switch), VLAN for IoT devices (IoT segmentation), switch stack (stacking)
**Plain:** A switch connects many wired devices. The simple kind just works, the other kind can be adjusted and watched.
**Simple:** A basic power strip versus one where you can control and measure every socket.

### smart switch (web-managed switch)
**Meaning:** A switch between unmanaged and fully managed, offering a subset of settings such as VLANs and port mirroring through a web page, usually without a full command line.
**Usage:** "A smart switch is enough for home, I only need two VLANs."
**Related:** unmanaged vs managed switch, chassis switch (line card), uplink port
**Plain:** A network switch with a few basic settings you can change in your browser.
**Simple:** A washing machine with a handful of programs, not a full engineering panel.

### switch stack (stacking)
**Meaning:** Several physical switches joined by dedicated or high-speed links so they act as one logical switch with a single management address. Links to different members can be aggregated for redundancy.
**Usage:** "Add a third member to the stack and split the server's links across two of them."
**Related:** chassis switch (line card), unmanaged vs managed switch, backplane (switching capacity)
**Plain:** A few switches are linked so you manage them as if they were one big one.
**Simple:** Several tables pushed together into one long table, served by one waiter.

### chassis switch (line card)
**Meaning:** A large modular switch: a frame with slots for line cards that provide ports, plus supervisor modules, fabric and power supplies that can be added or replaced, often while running.
**Usage:** "One line card failed, swap it, the rest of the chassis keeps forwarding."
**Related:** backplane (switching capacity), switch stack (stacking), access, distribution and core layer
**Plain:** A big switch built like a cabinet with pluggable boards, so parts can be added or swapped.
**Simple:** A shelving frame with drawers you can slide in and out without moving the whole unit.

### backplane (switching capacity)
**Meaning:** The internal connection or fabric that carries traffic between a switch's ports or modules. Its capacity, together with the forwarding chips, limits how much the switch can move at once.
**Usage:** "The backplane can't carry all 48 ports at full speed both ways."
**Related:** chassis switch (line card), wire speed (line rate), oversubscription, ASIC (forwarding ASIC)
**Plain:** The inner highway of a switch. It sets how much data can cross the box at the same time.
**Simple:** A building has many doors but one central corridor, and its width limits how many people can cross at once.

### store-and-forward vs cut-through switching
**Meaning:** Store-and-forward receives the whole frame and checks it before sending it on. Cut-through starts forwarding once the destination is read, which lowers delay but can pass on damaged frames.
**Usage:** "The trading network uses cut-through switches to shave microseconds."
**Related:** CRC (cyclic redundancy check), wire speed (line rate), ASIC (forwarding ASIC)
**Plain:** A switch either reads the full message and checks it first, or starts passing it on as soon as it sees where it goes.
**Simple:** Reading a whole parcel label and inspecting the box, or tossing it onto the truck once you've seen the city.

### ASIC (forwarding ASIC)
**Meaning:** A chip designed for one job, here looking up and moving packets in switches and routers at very high rates. Features it does not support fall back to the much slower CPU or are unavailable.
**Usage:** "That rule type isn't done in the ASIC, it gets punted to the CPU and everything crawls."
**Related:** TCAM, wire speed (line rate), white box switch (SONiC), SmartNIC and DPU
**Plain:** ASIC (application-specific integrated circuit) is a chip built for a single task. In network gear it passes data along extremely fast.
**Simple:** A dedicated coin sorting machine beats a clever person at sorting coins, and can do nothing else.

### TCAM
**Meaning:** Ternary content-addressable memory: hardware that compares a value against all entries at once, with wildcard bits. Switches and routers use it for routes and filter rules, and its limited size caps how many fit.
**Usage:** "The TCAM is full, so the new ACL entries weren't programmed."
**Related:** ASIC (forwarding ASIC), MAC address table (CAM table), firewall rule
**Plain:** A very fast special memory that finds a matching rule in one step. It is small and expensive.
**Simple:** Ask a whole classroom "whose number starts with 49?" and all matching hands go up at once.

### MAC address table (CAM table)
**Meaning:** A switch's learned map of which MAC address is reachable through which port and VLAN. Unknown destinations are flooded to all ports in the VLAN, and entries age out when unused.
**Usage:** "Check the MAC table to find which port that unknown device hangs on."
**Related:** TCAM, bridge (network bridge), OUI (vendor prefix), ARP spoofing
**Plain:** A switch remembers which device is plugged into which socket, using each device's hardware address.
**Simple:** A doorman learns who lives behind which door by watching where they come out.

### wire speed (line rate)
**Meaning:** Handling traffic as fast as the port's physical rate allows, even with small packets. Claims of wire speed depend on packet size and on which features, such as filtering or encryption, are switched on.
**Usage:** "It routes at line rate until you enable inspection."
**Related:** ASIC (forwarding ASIC), backplane (switching capacity), bits, packets and requests per second, oversubscription
**Plain:** The device keeps up with the cable's full speed and doesn't become the slow point.
**Simple:** A cashier who scans items as fast as the conveyor belt can deliver them.

### oversubscription
**Meaning:** Connecting more port bandwidth to a switch or link than its uplinks can carry at once, on the assumption that not everyone is busy together. It is stated as a ratio and causes congestion when the assumption fails.
**Usage:** "48 gigabit ports on one 10 gig uplink is nearly 5 to 1 oversubscription, fine for desks."
**Related:** uplink port, backplane (switching capacity), access, distribution and core layer
**Plain:** More connections are sold or plugged in than could all run at full speed together, because they rarely do.
**Simple:** A road from a large estate copes most of the day, then jams when everyone leaves for work at eight.

### uplink port
**Meaning:** A port that connects a switch or router toward the next level of the network, often faster than the ports for end devices. Its capacity is shared by everything behind that device.
**Usage:** "Use the SFP+ port as the uplink, not one of the copper access ports."
**Related:** oversubscription, access, distribution and core layer, Ethernet speeds (1G, 2.5G, 10G, 100G)
**Plain:** The connection that leads from a switch up toward the rest of the network and the internet.
**Simple:** The single staircase from one floor down to the exit, which everyone on that floor shares.

### access, distribution and core layer
**Meaning:** A classic campus network design. Access switches connect end devices, distribution switches gather them and apply routing and policy, and the core moves traffic quickly between distribution blocks. Small sites often merge the upper two.
**Usage:** "The access switches are fine, the bottleneck is at distribution."
**Related:** uplink port, IDF and MDF (wiring closets), oversubscription, chassis switch (line card)
**Plain:** Big company networks are built in three levels: where devices plug in, where those meet, and a fast center.
**Simple:** Side streets lead to main roads, and main roads lead to the highway.

### network rack (19-inch rack)
**Meaning:** A standard frame or cabinet for mounting equipment 19 inches wide, with height counted in rack units (U). Good mounting, airflow and labeled cabling keep switches, servers and patch panels serviceable.
**Usage:** "The switch is 1U, there's room above the patch panel in the rack."
**Related:** patch panel, UPS for network gear, IDF and MDF (wiring closets), DAC cable (direct attach copper, twinax)
**Plain:** A metal cabinet with standard spacing where network devices are screwed in one above another.
**Simple:** A bookshelf where every book is the same width, so any of them fits any shelf.

### IDF and MDF (wiring closets)
**Meaning:** The main distribution frame is the central room where outside lines and the core equipment sit. Intermediate distribution frames are floor or area closets whose cables serve nearby desks and link back to the main one.
**Usage:** "The fiber from the third floor IDF to the MDF is down."
**Related:** patch panel, network rack (19-inch rack), access, distribution and core layer, uplink port
**Plain:** They are the equipment rooms of a building: one main room and smaller ones on each floor where cables meet.
**Simple:** A building's main fuse room, plus a small fuse box on every floor.

### UPS for network gear
**Meaning:** A battery unit (uninterruptible power supply) that keeps modem, router, switches and access points running through short outages and dips. Runtime depends on the load, and batteries wear out and need testing.
**Usage:** "The lights flickered and the whole office dropped, that switch needs a UPS."
**Related:** network rack (19-inch rack), PoE injector and PoE budget, consumer router (home router)
**Plain:** A backup battery that keeps the internet equipment on when the power goes out for a while.
**Simple:** Like a laptop battery for your router: unplug the wall power and it carries on for a bit.

### PoE injector and PoE budget
**Meaning:** A PoE injector adds power to an Ethernet cable for one device when the switch cannot. The PoE budget is the total wattage a PoE switch can supply across all its ports together.
**Usage:** "The switch is out of PoE budget, the ninth camera won't power up."
**Related:** twisted pair cable (Cat 5e, Cat 6, Cat 6A, RJ45), UPS for network gear, Wi-Fi router vs access point
**Plain:** PoE (Power over Ethernet) sends electricity through the network cable. There is a limit to how much a switch can give out in total.
**Simple:** A power strip has enough sockets for everything, but plug in too many heaters and it can't supply them all.

### powerline adapter
**Meaning:** A pair or more of plug-in units that carry network data over a building's electrical wiring. Real speed varies greatly with wiring quality, circuits and noisy appliances.
**Usage:** "Powerline drops every time the washing machine runs."
**Related:** MoCA, repeater, twisted pair cable (Cat 5e, Cat 6, Cat 6A, RJ45)
**Plain:** These plugs use your home's power wires to carry the internet from one room to another.
**Simple:** Sending messages by tapping on the heating pipes: no new lines needed, but other noises get in the way.

### MoCA
**Meaning:** Multimedia over Coax Alliance: a standard for Ethernet-like networking over existing TV coaxial cable. It is usually faster and steadier than powerline, and a filter at the entry point keeps the signal inside the home.
**Usage:** "Every room already has coax, use MoCA instead of pulling new cable."
**Related:** powerline adapter, media converter, bridge (network bridge)
**Plain:** A way to use the old TV antenna or cable wires in your walls as a network.
**Simple:** Old unused pipes get a new job carrying something else to every room.

### Wi-Fi router vs access point
**Meaning:** A home Wi-Fi router routes between your network and the internet, usually with NAT, DHCP and a firewall, and also provides Wi-Fi. An access point only connects wireless devices to an existing wired network.
**Usage:** "Don't add a second router for coverage, wire in an access point."
**Related:** consumer router (home router), double NAT, bridge mode (modem mode), PoE injector and PoE budget
**Plain:** A router manages your whole home network. An access point just adds wireless coverage to it.
**Simple:** The router is the front desk that runs the building. An access point is an extra intercom in a far room.

### consumer router (home router)
**Meaning:** An all-in-one box for homes that combines routing, NAT, DHCP, a small switch, Wi-Fi and a basic firewall, sometimes with a modem. Keeping its firmware updated and changing default passwords matter for safety.
**Usage:** "Reboot the home router, it has stopped handing out addresses."
**Related:** Wi-Fi router vs access point, router firewall, bridge mode (modem mode), OpenWrt
**Plain:** The box at home that connects all your devices to the internet and to each other.
**Simple:** A multitool: several small tools in one case, each good enough for a household.

### bridge mode (modem mode)
**Meaning:** A setting that turns off routing on a provider's combined box so it only passes the connection to your own router, which then gets the public or provider-assigned address directly. The box's Wi-Fi is often disabled too.
**Usage:** "Put the provider box in bridge mode and let our firewall do the routing."
**Related:** double NAT, consumer router (home router), bridge (network bridge)
**Plain:** The internet company's box stops acting as the boss and just hands the connection through to your own router.
**Simple:** The building's receptionist stops screening your visitors and sends them straight to your own door.

### double NAT
**Meaning:** Two routers in a row each translating addresses, typically a provider box with your own router behind it. Incoming connections then need forwarding on both, which often troubles games, VPNs and hosting.
**Usage:** "The port forward does nothing because you're behind double NAT."
**Related:** bridge mode (modem mode), strict, moderate and open NAT (NAT type), NAT table (translation entry), opening a port
**Plain:** NAT (network address translation) hides devices behind one address. Doing it twice makes it hard for anyone outside to reach you.
**Simple:** A visitor must get past the estate gate and then your building's door, and each needs to be told separately.

### OpenWrt
**Meaning:** An open-source Linux-based operating system for routers and embedded network devices, replacing factory firmware on supported hardware. It adds packages, VLANs, VPNs and longer updates, with a risk of bricking during installation.
**Usage:** "The vendor stopped shipping updates, check whether OpenWrt supports that model."
**Related:** consumer router (home router), pfSense and OPNsense, PowerDNS and dnsmasq, MikroTik RouterOS
**Plain:** Free replacement software for a router that gives you more features and control.
**Simple:** Installing a different operating system on an old laptop to get more out of it.

### pfSense and OPNsense
**Meaning:** Two open-source firewall and router systems based on FreeBSD, run on PCs, virtual machines or appliances and configured through a web interface. OPNsense began as a fork of pfSense.
**Usage:** "We replaced the consumer router with a small box running OPNsense."
**Related:** OpenWrt, firewall rule, firewall high availability
**Plain:** Software that turns an ordinary computer into a capable network gatekeeper and router.
**Simple:** Turning a spare PC into the security desk for your whole network.

### MikroTik RouterOS
**Meaning:** The operating system on MikroTik routers and switches, also available for virtual machines. It offers routing, firewall, VPN and traffic shaping through a graphical tool, web interface or command line.
**Usage:** "Export the RouterOS config before you touch the firewall rules."
**Related:** Cisco IOS, Juniper Junos, OpenWrt, firewall rule
**Plain:** The control software on a brand of network devices known for many settings at a low price.
**Simple:** An inexpensive workshop toolbox with a great many tools, as long as you know which is which.

### Cisco IOS
**Meaning:** Cisco's command-line network operating system family on many routers and switches, with modes for viewing and configuring. Changes apply immediately to the running configuration and are lost at reboot unless saved.
**Usage:** "It worked until the reboot, someone forgot to write the config to startup."
**Related:** Juniper Junos, serial port access (console cable), MikroTik RouterOS, unmanaged vs managed switch
**Plain:** The typed-command software that runs many company routers and switches. IOS here stands for Internetwork Operating System, not Apple's phone system.
**Simple:** Writing on a whiteboard takes effect at once, but it is gone after cleaning unless you copy it down.

### Juniper Junos
**Meaning:** The operating system on Juniper network devices. Edits go into a candidate configuration that takes effect only on commit, with support for comparing, rolling back and automatic revert if not confirmed.
**Usage:** "Use commit confirmed, so you get back in if you lock yourself out."
**Related:** Cisco IOS, serial port access (console cable), DNS as code (octoDNS, Terraform)
**Plain:** Router software where you prepare changes first and then apply them all together, with an easy way back.
**Simple:** Editing a draft and pressing publish, with an undo button that restores the previous version.

### white box switch (SONiC)
**Meaning:** Switch hardware sold without a tied operating system, on which you install network software of your choice. SONiC is an open-source, Linux-based example used in large data centers.
**Usage:** "We're testing SONiC on white box switches for the new leaf layer."
**Related:** ASIC (forwarding ASIC), Cisco IOS, NFV (network functions virtualization)
**Plain:** A network switch bought as plain hardware, with the software chosen separately.
**Simple:** Buying a computer without an operating system and installing the one you want.

### SmartNIC and DPU
**Meaning:** Network cards with their own processors or programmable logic that take over work such as encryption, virtual switching, storage protocols or filtering from the host CPU. DPU means data processing unit.
**Usage:** "Offload the vSwitch to the DPU and give those cores back to customers."
**Related:** SR-IOV, RDMA (RoCE, InfiniBand), virtual switch (vSwitch), ASIC (forwarding ASIC)
**Plain:** A network card with its own small computer that handles network chores so the main processor doesn't have to.
**Simple:** An assistant in the mail room who sorts and seals everything, so the manager can keep working.

### SR-IOV
**Meaning:** Single Root I/O Virtualization: a PCI Express feature letting one network card present many virtual functions, each assigned directly to a virtual machine. It cuts overhead but bypasses much of the software switch.
**Usage:** "Enable SR-IOV for the packet processing VM, the vSwitch is the bottleneck."
**Related:** virtual switch (vSwitch), SmartNIC and DPU, Open vSwitch (OVS), RDMA (RoCE, InfiniBand)
**Plain:** One physical network card acts like several, so virtual computers can each use a piece of it directly.
**Simple:** One front door is replaced by several private entrances, so tenants no longer queue at the shared desk.

### RDMA (RoCE, InfiniBand)
**Meaning:** Remote Direct Memory Access: network adapters move data between two machines' memory with little CPU or operating system involvement. It runs over InfiniBand or, as RoCE, over Ethernet that is usually tuned to avoid loss.
**Usage:** "The storage cluster uses RoCE, so check the priority flow control settings."
**Related:** InfiniBand, SmartNIC and DPU, SR-IOV, flow control
**Plain:** One computer places data straight into another's memory, skipping most of the usual processing and delay.
**Simple:** A delivery driver with a key puts groceries straight into your fridge instead of handing them over at the door.

### InfiniBand
**Meaning:** A high-speed, low-latency network technology with its own adapters, switches and cables, separate from Ethernet. A subnet manager configures the fabric, and it is common in compute clusters and AI training.
**Usage:** "Half the nodes don't see each other, is the InfiniBand subnet manager running?"
**Related:** RDMA (RoCE, InfiniBand), DAC cable (direct attach copper, twinax), Ethernet speeds (1G, 2.5G, 10G, 100G)
**Plain:** A special very fast network that links many servers so they can work together as one big machine.
**Simple:** A private express railway between factories, built separately from the public roads.

### serial port access (console cable)
**Meaning:** Managing a switch, router or firewall through its console port with a serial or USB cable and a terminal program. It works without any network configuration, which makes it the way in after lockouts or failed boots.
**Usage:** "The management IP is gone, grab the console cable."
**Related:** Cisco IOS, Juniper Junos, USB network adapter (dongle), link light (port LED)
**Plain:** A direct cable into a network device that lets you type commands to it even when its network is broken.
**Simple:** The physical key that still opens the car when the remote has stopped working.

### link light (port LED)
**Meaning:** The indicator next to a network port showing whether a physical link is up, with blinking for traffic and sometimes color for speed. Meanings differ between devices.
**Usage:** "No link light on port 7, check the cable before anything else."
**Related:** link speed (negotiated link rate), cable tester, patch cable
**Plain:** A tiny lamp by the network socket that shows the cable is connected and data is moving.
**Simple:** The charging light on a phone: a quick glance tells you whether the plug is actually doing something.

### USB network adapter (dongle)
**Meaning:** A small external device that adds an Ethernet port or Wi-Fi radio through USB. Speed depends on the USB version and chip, and some need a driver.
**Usage:** "The laptop has no Ethernet port, bring the USB adapter so you can plug into the switch."
**Related:** link speed (negotiated link rate), twisted pair cable (Cat 5e, Cat 6, Cat 6A, RJ45), MAC randomization
**Plain:** A plug-in stick that gives a computer a network connection it lacks.
**Simple:** A clip-on lens gives your phone camera something it didn't have built in.

### Wake-on-LAN (magic packet)
**Meaning:** Starting a sleeping or powered-down computer with a special frame containing its MAC address, called a magic packet. It must be enabled in firmware and the network card, and usually only works within the local network.
**Usage:** "Send a magic packet to wake the build box before the nightly job."
**Related:** MAC address table (CAM table), OUI (vendor prefix), twisted pair cable (Cat 5e, Cat 6, Cat 6A, RJ45)
**Plain:** You can switch a computer on from across the network by sending it a special wake-up message.
**Simple:** The computer naps with one ear open, listening only for its own name.

### MAC randomization
**Meaning:** Devices using a generated hardware address for Wi-Fi networks instead of the factory one, to make tracking harder. Address-based allowlists, DHCP reservations and device counts can break as a result.
**Usage:** "His phone gets a new lease because MAC randomization is on for our SSID."
**Related:** OUI (vendor prefix), MAC address table (CAM table), allowlist and blocklist
**Plain:** Phones and laptops use a made-up hardware ID on Wi-Fi so they are harder to follow from place to place.
**Simple:** Giving a different nickname at each coffee shop, so nobody can link your visits.

### OUI (vendor prefix)
**Meaning:** The Organizationally Unique Identifier, typically the first three bytes of a MAC address, assigned to a manufacturer. It helps identify unknown devices, though randomized or changed addresses make it unreliable.
**Usage:** "The OUI says it's a printer vendor, that's probably our mystery device."
**Related:** MAC address table (CAM table), MAC randomization, Wake-on-LAN (magic packet)
**Plain:** The first part of a device's hardware address usually reveals who made it.
**Simple:** The country code at the start of a phone number tells you where it was issued.
