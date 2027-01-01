# Data Center Hardware

Physical servers, racks, power, cooling and remote hardware management.

### bare metal server (dedicated server)
**Meaning:** A physical machine rented or owned by one customer, without a hypervisor shared with others. It gives full, predictable performance and hardware access, but takes longer to provision and replace than a virtual machine.
**Usage:** "Move the database to a bare metal server, the noisy neighbours on the VM host cost us more than the rent."
**Related:** virtual machine, noisy neighbor, colocation, BMC
**Plain:** A whole real computer for one customer alone instead of a slice of a shared one.
**Simple:** Renting a detached house instead of a flat in a tower block.

### colocation (colo)
**Meaning:** Placing your own servers in someone else's data centre, which supplies space, power, cooling and network connections. You keep control and responsibility for the hardware, including driving there or paying for remote hands when a part fails.
**Usage:** "At this traffic, two racks in colocation pay for themselves within a year."
**Related:** bare metal server, rack unit, cloud repatriation, remote hands
**Plain:** You own the computers, but they stand in a professional building with power, cooling and fast internet.
**Simple:** Keeping your own horse at a riding stable that provides the box, water and fences.

### VPS (virtual private server)
**Meaning:** A virtual machine rented at a fixed monthly price with root access, usually from a hosting provider. It is simpler and more predictable in cost than a large cloud, but updates, backups and failover are your own job.
**Usage:** "A small VPS with Docker Compose is plenty for this side project."
**Related:** virtual machine, bare metal server, Docker Compose, IaaS / PaaS / SaaS
**Plain:** A rented computer that exists as part of a larger one, for a fixed price per month.
**Simple:** A rented studio flat: your own door and keys, but you do the cleaning.

### rack unit (U, 19-inch rack, 1U server)
**Meaning:** The standard height of equipment in a server rack, 1.75 inches or 44.45 millimetres. A 1U server fills one slot and a full rack commonly has 42 of them, although power and cooling usually run out before the space does.
**Usage:** "The storage shelf takes four rack units, but the rack is already at its power limit."
**Related:** colocation, PDU, server, patch panel
**Plain:** A fixed unit of height, so equipment from every maker fits into the same cabinets.
**Simple:** Baking trays that slide into any standard oven, some one shelf high, some two.

### BMC (baseboard management controller, IPMI, iDRAC, iLO)
**Meaning:** A small independent computer on a server mainboard that offers remote power control, sensors, console and virtual media even when the machine is off or crashed. IPMI is the older standard for it. It must never be reachable from the internet, because access means full control.
**Usage:** "SSH is dead, so open the BMC console and watch where the boot hangs."
**Related:** out-of-band management, Redfish, UEFI, PXE Boot
**Plain:** A tiny second computer inside a server that lets you switch it on, restart it and see its screen from afar.
**Simple:** A building caretaker with his own phone line who answers even when the power is out.

### Redfish (DMTF Redfish API)
**Meaning:** A standard REST API with JSON for managing server hardware such as power state, firmware, sensors and boot order. It is the modern successor to IPMI and works across vendors, though each adds its own extensions.
**Usage:** "Script the firmware updates against Redfish instead of clicking through forty web consoles."
**Related:** BMC, REST API, bare metal server, network automation
**Plain:** A common language for controlling servers of different makers from a program.
**Simple:** One universal remote that works with every television in the hotel.

### UPS (uninterruptible power supply)
**Meaning:** A battery system that keeps equipment running through short power cuts and smooths voltage problems. It bridges the minutes until a generator starts or the servers shut down cleanly, and its batteries need regular testing and replacement.
**Usage:** "The UPS carried us for six minutes, but nothing told the servers to shut down in time."
**Related:** PDU, high availability, graceful shutdown, battery-backed write cache
**Plain:** A big battery that takes over at once when the power fails, long enough to react safely.
**Simple:** The emergency lights in a cinema: enough to walk out, not to watch the film.

### PDU (power distribution unit, A/B feed)
**Meaning:** The power strip of a server rack, often with per-outlet metering and remote switching. Servers with two power supplies are plugged into two PDUs on separate feeds, and each must be able to carry the full load alone.
**Usage:** "Both power supplies hang on the same PDU, so the redundancy exists only on paper."
**Related:** UPS, rack unit, Single Point of Failure, BMC
**Plain:** A professional power strip for a server cabinet that measures and switches each socket.
**Simple:** Wearing a belt and braces, and checking that either one alone would hold.

### PUE (power usage effectiveness)
**Meaning:** The ratio of a data centre's total energy use to the energy that reaches the computing equipment. A value of 1.0 would mean no overhead for cooling and power conversion. It says nothing about whether the servers do useful work.
**Usage:** "Their PUE of 1.2 looks great, but half the servers behind it are idle."
**Related:** hot aisle and cold aisle, FinOps, rightsizing, data center tier
**Plain:** It shows how much extra energy a computer centre needs for cooling and other things besides the computers.
**Simple:** How much petrol goes to the air conditioning compared with actually moving the car.

### hot aisle and cold aisle (aisle containment)
**Meaning:** A data centre layout in which rack fronts face each other across an aisle of cool supply air and the backs blow into a separate hot aisle. Containment walls stop both from mixing. A server mounted the wrong way round sucks in hot air.
**Usage:** "That switch overheats because it exhausts into the cold aisle."
**Related:** PUE, rack unit, liquid cooling, thermal throttling
**Plain:** Cold air comes in on one side of the cabinets and warm air leaves on the other, so they never mix.
**Simple:** A one-way system in a canteen kitchen: clean plates in here, dirty plates out there.

### liquid cooling (direct-to-chip, immersion cooling)
**Meaning:** Removing heat from servers with fluid instead of air, either through cold plates on the chips or by submerging the whole machine in a non-conductive liquid. Dense GPU racks produce more heat than air can practically carry away.
**Usage:** "The new GPU racks need liquid cooling, so that hall can't take them without new pipework."
**Related:** hot aisle and cold aisle, PUE, thermal throttling, GPU
**Plain:** Computers that get very hot are cooled with a liquid instead of fans.
**Simple:** Cooling a burnt finger under running water instead of blowing on it.

### data center tier (Uptime Institute Tier I to IV)
**Meaning:** A classification of how much redundancy a data centre's power and cooling have, from Tier I with single paths to Tier IV, which tolerates a fault without interruption. It rates the building only, not the software running inside.
**Usage:** "A Tier III data centre can be serviced without downtime, but it won't save an app on one server."
**Related:** high availability, nines of availability, UPS, Availability zone
**Plain:** A rating from one to four of how well a computer centre withstands failures and maintenance.
**Simple:** Hotel stars for the building's power and cooling, which say nothing about the guests.

### DPU (data processing unit, SmartNIC)
**Meaning:** A network card with its own processors that takes over networking, storage and security work from the host CPU. Clouds use such cards to keep their control software off the machines that customers rent.
**Usage:** "Moving the virtual switch onto the DPU gave the tenants back two cores per host."
**Related:** network interface card, SR-IOV, virtual switch, NVMe over Fabrics
**Plain:** A network card with a small computer on it that relieves the main processor of routine work.
**Simple:** Hiring a receptionist so the surgeon no longer has to answer the phone.

### KVM switch (KVM over IP)
**Meaning:** A device that connects one keyboard, video screen and mouse to several computers, or makes them available over the network. It is unrelated to the Linux hypervisor KVM. Networked models give remote control even of machines without a BMC.
**Usage:** "The old box has no BMC, so plug in the KVM over IP before you change its BIOS settings."
**Related:** BMC, out-of-band management, Hardware Virtual Machine, RDP
**Plain:** One set of keyboard, screen and mouse operates several computers, also from a distance.
**Simple:** One steering wheel that you can plug into any of the cars in the garage.

### server (physical server, server machine)
**Meaning:** A computer built to run services continuously, usually without a screen, with ECC memory, redundant parts and remote management. It is normally mounted in a rack and administered over the network.
**Usage:** "That server has been up since spring, plan a reboot before we patch the firmware."
**Related:** rack (server rack, cabinet), data center (data centre), ECC memory (error-correcting code RAM), out-of-band management (management network)
**Plain:** A sturdy computer that stays on day and night to provide something to other computers, such as a website or files.
**Simple:** Like a refrigerator, it runs all the time, and you mostly notice it when it stops.

### blade server (blade chassis)
**Meaning:** A thin server module that slides into a shared enclosure, the chassis, which supplies power, cooling and often network switching for all blades. It saves space and cabling but ties you to one vendor's chassis.
**Usage:** "We can't just move that blade, it only fits that chassis generation."
**Related:** rack (server rack, cabinet), server (physical server, server machine), rack power density (kW per rack)
**Plain:** Several slim computers sharing one box that gives them all electricity and cooling.
**Simple:** Drawers in one cabinet: each holds its own things, but they all rely on the same frame.

### rack (server rack, cabinet)
**Meaning:** A standard frame, most often 19 inches wide, that holds servers, switches and power strips stacked in height units called U. A closed version with doors is usually called a cabinet.
**Usage:** "We have six free U in that rack, but the power budget is already used up."
**Related:** rack power density (kW per rack), top-of-rack switch (ToR), patch panel (structured cabling)
**Plain:** A tall metal shelf made so computer equipment can be screwed in neatly one above the other.
**Simple:** A tray trolley with evenly spaced rails, where every tray of the standard size slides into place.

### data center
**Meaning:** A facility built to house many servers, with redundant power, cooling, network links, fire protection and controlled access. Operators rent space in it by the rack, cage or hall, or run it for themselves.
**Usage:** "We moved the database to a second data center so a power outage doesn't take everything down."
**Related:** N+1 redundancy (2N), carrier-neutral facility, edge data center (micro data center)
**Plain:** A specially equipped building full of computers that keeps them powered, cool, connected and protected.
**Simple:** A hospital for machines: backup power, controlled temperature, staff on call and no walking in without permission.

### server room
**Meaning:** A room in a company's own building set aside for servers and network equipment, with extra cooling, backup power and locked access, usually at a far smaller scale than a data center.
**Usage:** "The server room hits thirty degrees every time the office air conditioning shuts off for the weekend."
**Related:** data center (data centre), rack (server rack, cabinet), CRAC unit (computer room air conditioning)
**Plain:** A locked room at the office where the company's own computers live.
**Simple:** A home pantry compared with a wholesale warehouse: the same idea of storage, much smaller and simpler.

### homelab
**Meaning:** Servers and network gear run at home to learn, experiment or self-host services, from a single old PC to a small rack. Power use, noise and having no one else on call shape the design.
**Usage:** "I try the upgrade in my homelab before I touch anything at work."
**Related:** self-hosting, mini PC server (NUC), virtualization
**Plain:** A hobby setup of computers at home for practicing and running your own services.
**Simple:** A balcony garden: small, your own, a good place to learn, and nobody minds if one plant dies.

### mini PC server (NUC)
**Meaning:** A very small computer used as a low-power server at home or at the edge. NUC is the product line name that became shorthand for the form. Most lack ECC memory, redundant power and full remote management.
**Usage:** "Three mini PCs make a quiet little cluster and barely show up on the power bill."
**Related:** homelab, edge data center (micro data center), high availability cluster
**Plain:** A tiny computer, about the size of a paperback book, that can run services all day using little electricity.
**Simple:** A small scooter instead of a truck: cheap to run and fine for light loads.

### ECC memory (error-correcting code RAM)
**Meaning:** RAM that stores extra check bits so the memory controller can correct single-bit errors and detect many larger ones. It needs support from both processor and mainboard, and corrected errors are logged.
**Usage:** "The log shows corrected ECC errors on one module, swap it before it gets worse."
**Related:** DIMM (RDIMM, memory channel population), machine check exception (MCE, EDAC errors), bit flip
**Plain:** Server memory that notices when a stored value has accidentally changed and can usually repair it.
**Simple:** The check digit on a bank account number that catches a typo, except this one can also fix it.

### DIMM (RDIMM, memory channel population)
**Meaning:** A memory module that plugs into a server slot. Registered modules (RDIMMs) buffer signals so more capacity fits, and filling channels evenly, as the board manual describes, gives full memory bandwidth.
**Usage:** "You put all four DIMMs on two channels, move them and you'll get your bandwidth back."
**Related:** ECC memory (error-correcting code RAM), CPU socket (dual-socket server), memory bandwidth
**Plain:** The memory sticks of a server. Which slots you use affects how fast the memory works.
**Simple:** Supermarket checkouts: eight customers move faster spread across four open tills than queued at two.

### CPU socket (dual-socket server)
**Meaning:** The slot on a mainboard that holds one processor. A dual-socket server has two processors, each with its own memory, so software runs fastest when it uses memory attached to its own socket.
**Usage:** "On the dual-socket box, pin the database to one socket and watch the latency drop."
**Related:** NUMA, CPU core and thread (SMT, Hyper-Threading), PCIe lanes and slots (riser card)
**Plain:** The place where a processor chip is plugged in. Some servers have two, which gives them two processors.
**Simple:** Two desks with their own filing cabinets: fetching from your colleague's cabinet works, but takes longer.

### Intel Xeon and AMD EPYC
**Meaning:** The two common x86 server processor families. Compared with desktop chips they offer many cores, many memory channels and PCIe lanes, ECC support and multi-socket or very high core count options.
**Usage:** "Check whether the license is per core before you order the biggest EPYC or Xeon."
**Related:** CPU socket (dual-socket server), CPU core and thread (SMT, Hyper-Threading), ECC memory (error-correcting code RAM)
**Plain:** The two main brands of processors made for servers rather than for home computers.
**Simple:** Buses and family cars both drive, but a bus is built to carry many people all day.

### CPU core and thread (SMT, Hyper-Threading)
**Meaning:** A core is a physical processing unit. With simultaneous multithreading, which Intel calls Hyper-Threading, one core presents two or more hardware threads that share its resources, so two threads are worth less than two cores.
**Usage:** "The VM has 32 vCPUs, but that is only 16 physical cores with Hyper-Threading."
**Related:** vCPU, CPU socket (dual-socket server), CPU pinning
**Plain:** A core does the actual computing. Some cores can juggle two tasks at once, which helps but doesn't double the speed.
**Simple:** One cashier serving two lanes fills the idle moments, but is still not two cashiers.

### hot-swap (hot-pluggable drive)
**Meaning:** Replacing a part such as a disk, fan or power supply while the server stays running. The hardware and software must both support it, and a failed disk needs redundancy such as RAID to avoid data loss.
**Usage:** "Bay three is blinking amber, it's hot-swap, so just pull it and push the new disk in."
**Related:** RAID, redundant power supply (PSU, 1+1), spare parts pool (cold spare)
**Plain:** Changing a broken part without switching the computer off.
**Simple:** Changing one light bulb in a chandelier while the others stay lit.

### redundant power supply (PSU, 1+1)
**Meaning:** Two power supply units in a server, each able to carry the full load, so one can fail or be replaced without downtime. The protection only counts if they are fed from separate circuits.
**Usage:** "Both PSUs are plugged into the same power strip, that defeats the point."
**Related:** hot-swap (hot-pluggable drive), N+1 redundancy (2N), ATS (automatic transfer switch)
**Plain:** A server has two power plugs and boxes, so if one stops working the other keeps it running.
**Simple:** A plane with two engines that can fly on one, as long as they don't share a fuel line.

### N+1 redundancy (2N)
**Meaning:** A way of sizing spare capacity. N is the number of units the load needs, N+1 adds one spare, and 2N duplicates the whole set, often as two independent power or cooling paths.
**Usage:** "Cooling is N+1, but power is 2N, so we can take a whole feed down for maintenance."
**Related:** redundant power supply (PSU, 1+1), diesel generator (backup generator), single point of failure
**Plain:** Planning how many spares to have: either one extra, or a complete second set of everything needed.
**Simple:** Three buses are needed for a school trip. N+1 books a fourth, 2N books six.

### diesel generator (backup generator)
**Meaning:** An engine that powers a facility during a grid outage. It takes a short while to start, so UPS batteries carry the load in between, and it needs regular test runs and fresh fuel.
**Usage:** "The generator test failed this month, so the UPS is the only thing between us and a blackout."
**Related:** UPS, ATS (automatic transfer switch), N+1 redundancy (2N)
**Plain:** A backup power station running on fuel that takes over when the normal electricity fails.
**Simple:** During a power cut you grab a flashlight for the first minute, then fetch the camping stove and lamps.

### ATS (automatic transfer switch)
**Meaning:** A device that moves an electrical load from its primary power source to a backup, such as a second feed or a generator, when the primary fails. Small rack versions serve equipment with only one power plug.
**Usage:** "The old switch has one power cord, so put it behind a rack ATS with both feeds."
**Related:** diesel generator (backup generator), UPS, redundant power supply (PSU, 1+1)
**Plain:** An automatic switch that changes to a second source of electricity when the first one drops out.
**Simple:** A stair light that flips to its battery by itself when the power in the house goes out.

### power capping (TDP, power budget)
**Meaning:** Limiting how much electricity a processor, server or rack may draw, usually through firmware or management settings, so the total stays within the circuit's budget. TDP is a chip's thermal design figure, not a strict power maximum.
**Usage:** "We capped each node at 500 watts so a full load test can't trip the breaker."
**Related:** rack power density (kW per rack), thermal throttling (server CPU throttling), BMC
**Plain:** Setting a ceiling on a machine's electricity use, even if that makes it a bit slower.
**Simple:** A household agrees never to run the oven, kettle and dryer at once, so the fuse holds.

### rack power density (kW per rack)
**Meaning:** How many kilowatts the equipment in one rack draws, which must stay within what the facility can deliver and cool there. Dense GPU hardware can reach the limit long before the rack is full.
**Usage:** "We only fit two GPU servers per rack, the kW limit is reached before the space runs out."
**Related:** power capping (TDP, power budget), GPU server (accelerator node), CRAC unit (computer room air conditioning)
**Plain:** The amount of electricity one shelf unit of computers uses, which decides how much you can put in it.
**Simple:** A suitcase can have room left and still be over the airline's weight limit.

### CRAC unit (computer room air conditioning)
**Meaning:** A cooling unit made for computer rooms that keeps temperature and humidity in range around the clock. It uses a refrigerant circuit, while its chilled water counterpart is usually called a CRAH unit.
**Usage:** "One CRAC unit is down, watch the inlet temperatures in row four."
**Related:** raised floor, free cooling (economizer), hot aisle and cold aisle
**Plain:** A special air conditioner that keeps server rooms from overheating.
**Simple:** The cooling in a supermarket fridge aisle, which has to run all night and all year, not only on hot days.

### raised floor
**Meaning:** A floor of removable tiles set above the building's slab. The space underneath can carry cables and deliver cold air, which comes up through perforated tiles in front of the racks.
**Usage:** "Someone moved a perforated tile to the hot aisle, no wonder that rack is running warm."
**Related:** CRAC unit (computer room air conditioning), hot aisle and cold aisle, rack (server rack, cabinet)
**Plain:** A second floor with a gap below it for wires and cool air.
**Simple:** A stage with trapdoors: everything messy runs underneath, and you lift a panel to reach it.

### free cooling (economizer)
**Meaning:** Removing heat using cold outside air or water so that compressors can run less or not at all. An economizer is the equipment that switches to this mode, and the savings depend heavily on climate.
**Usage:** "From autumn to spring the site runs on free cooling, which is why the power bill drops."
**Related:** CRAC unit (computer room air conditioning), PUE, liquid cooling
**Plain:** Using cool weather to cool the computers instead of running energy-hungry refrigeration.
**Simple:** Opening the window on a cold night instead of switching on the air conditioner.

### thermal throttling (server CPU throttling)
**Meaning:** A processor lowering its clock speed to stay within safe temperatures. On servers it shows up as unexplained slowness and is usually traced to a failed fan, blocked airflow or a hot room.
**Usage:** "Only one node is slow and its logs show thermal throttling, check the fans."
**Related:** power capping (TDP, power budget), IPMI sensor data (SEL, system event log), CRAC unit (computer room air conditioning)
**Plain:** When a chip gets too hot, it slows itself down to avoid damage, so the server feels sluggish.
**Simple:** A cyclist on a hot day eases off the pace to avoid overheating.

### top-of-rack switch (ToR)
**Meaning:** A network switch mounted in a rack that connects the servers in that rack with short cables and links upward to the rest of the network. Two are often used so one can fail.
**Usage:** "The whole rack went dark on the network, it's probably the ToR switch."
**Related:** NIC bonding (link aggregation, LACP), DAC cable (direct attach copper), leaf-spine topology
**Plain:** The box in each rack that all its servers plug into to reach everything else.
**Simple:** The power strip under one desk: everything there plugs into it, and one cable runs to the wall.

### patch panel (structured cabling)
**Meaning:** A fixed field of ports where permanent cables end, so connections are changed with short patch cords. Structured cabling means these runs follow a standard layout and are labeled and documented.
**Usage:** "Patch port 14 on the panel to the switch and please update the label."
**Related:** cross-connect, top-of-rack switch (ToR), NetBox
**Plain:** A neat board of sockets where the long cables stay put, and you only move short ones.
**Simple:** An old telephone switchboard: the wires in the walls never move, the operator just replugs short cords at the front.

### SFP and QSFP (transceiver module)
**Meaning:** Small pluggable modules that give a switch or network card port its optical or copper interface. SFP carries one lane and QSFP four, and some equipment only accepts modules it recognizes.
**Usage:** "The link stays down because the SFP on one end is single-mode and the fiber is multimode."
**Related:** DAC cable (direct attach copper), fiber optic cable, NIC (network interface card)
**Plain:** A swappable plug that fits into a fast network port and decides what kind of cable can be used.
**Simple:** A travel adapter: the device stays the same, and you pick the plug that suits the wall socket.

### DAC cable (direct attach copper)
**Meaning:** A copper cable with transceiver-shaped connectors fixed on both ends, used for short high-speed links, typically within or between neighboring racks. It is cheaper and uses less power than optics.
**Usage:** "It's two meters from server to ToR, just order DAC cables."
**Related:** SFP and QSFP (transceiver module), top-of-rack switch (ToR), fiber optic cable
**Plain:** A short, ready-made cable that connects fast network ports directly, without separate plug-in parts.
**Simple:** Headphones with a built-in cable: cheaper and simpler than separate pieces, but only as long as they come.

### NIC (network interface card)
**Meaning:** A server's network adapter, built into the mainboard or added as a card, with one or more ports. Speed, offload features and driver support matter, and servers often use two ports for redundancy.
**Usage:** "The NIC dropped to one gigabit after the reboot, check the cable and the driver."
**Related:** NIC bonding (link aggregation, LACP), SFP and QSFP (transceiver module), PCIe lanes and slots (riser card)
**Plain:** The part of a computer that connects it to a network.
**Simple:** The mail slot of a house: everything coming in or going out passes through it.

### NIC bonding (link aggregation, LACP)
**Meaning:** Combining several network ports into one logical interface for failover or more total capacity. LACP negotiates the group with the switch, and a single connection still normally uses only one physical link.
**Usage:** "Bond both ports with LACP, but don't expect one copy job to get double speed."
**Related:** NIC (network interface card), top-of-rack switch (ToR), failover
**Plain:** Using two network cables as one, so the server stays connected if one fails and can handle more traffic overall.
**Simple:** A two-lane road carries more cars and stays open if one lane closes, but one car isn't any faster.

### out-of-band management (management network)
**Meaning:** Access to servers and network devices through a path separate from production traffic, usually their management controllers on a dedicated network. It works when the operating system or main network is down.
**Usage:** "I locked myself out with a firewall rule, going in through the management network."
**Related:** iDRAC and iLO console (virtual media), Serial over LAN (serial console), BMC
**Plain:** A spare back entrance to your machines for when the front way is broken.
**Simple:** A spare key left with a trusted neighbor for the day your own lock jams or you lose yours.

### iDRAC and iLO console (virtual media)
**Meaning:** The remote console offered by the management controllers in Dell (iDRAC) and HPE (iLO) servers. It shows the server's screen and takes keyboard input in a browser even without an operating system, and virtual media mounts an ISO image as if it were a local drive.
**Usage:** "Mount the installer ISO through virtual media in iDRAC, nobody has to drive to the site."
**Related:** BMC, out-of-band management (management network), Serial over LAN (serial console)
**Plain:** A window in your browser that shows a distant server's screen and lets you type on it and install its system from far away.
**Simple:** A remote control that also shows you the TV screen, even while the TV itself is frozen.

### Serial over LAN (serial console)
**Meaning:** A feature of server management controllers that redirects the serial port over the network, giving a text console for boot messages, firmware menus and a locked up operating system.
**Usage:** "Open Serial over LAN and capture the kernel panic before it reboots."
**Related:** IPMI, out-of-band management (management network), kernel panic
**Plain:** A text-only window into a server, sent over the network, that works even when normal logins don't.
**Simple:** Ship radio in plain voice: no pictures, but it gets through when fancier links are down.

### remote hands (smart hands)
**Meaning:** A service where data center staff carry out physical tasks for a customer, such as reseating cables, pressing buttons or swapping disks, following written instructions through a ticket.
**Usage:** "Open a remote hands ticket and give them the rack, unit and serial number."
**Related:** RMA (return merchandise authorization), out-of-band management (management network), carrier-neutral facility
**Plain:** Someone at the building does the hands-on work for you, so you don't have to travel there.
**Simple:** Asking a neighbor to water your plants while you're away, with a note saying exactly which ones.

### cross-connect
**Meaning:** A physical cable run inside a data center between two parties, such as a customer's cage and a network carrier, ordered from the facility and usually billed monthly.
**Usage:** "The new uplink is waiting on the cross-connect, the facility needs the paperwork first."
**Related:** carrier-neutral facility, patch panel (structured cabling), peering
**Plain:** A direct cable between your equipment and another company's in the same building.
**Simple:** Two flats in one house run a cable through the wall instead of sending notes by post.

### carrier-neutral facility
**Meaning:** A data center not tied to one network provider, where many carriers and cloud on-ramps are present and customers choose whom to connect to.
**Usage:** "Pick a carrier-neutral site, then we can get a second provider with just a cross-connect."
**Related:** cross-connect, data center (data centre), multihoming
**Plain:** A computer building where you can choose from many internet providers instead of being stuck with one.
**Simple:** An airport served by many airlines, compared with a private strip that only one company flies from.

### hyperscaler
**Meaning:** A cloud operator running data centers at enormous scale, with its own hardware designs, networks and automation, able to add capacity in very large steps across many regions.
**Usage:** "We're not a hyperscaler, three racks don't need a custom provisioning system."
**Related:** cloud region, Open Compute Project (OCP), data center (data centre)
**Plain:** One of the giant companies that rents out computing power from huge data centers around the world.
**Simple:** A power company with many large plants, compared with someone who has a generator in the shed.

### edge data center (micro data center)
**Meaning:** A small site, sometimes a single cabinet with its own power and cooling, placed near users or machines to cut latency or keep working when the link to a central site fails. It usually has no staff.
**Usage:** "Every factory has a micro data center, so the line keeps running if the WAN drops."
**Related:** edge computing, latency, out-of-band management (management network)
**Plain:** A mini computer room close to where it is needed, instead of one big one far away.
**Simple:** A first aid kit on every floor, rather than only a clinic across town.

### server burn-in (stress test)
**Meaning:** Running new or repaired hardware under heavy load for hours or days, exercising CPU, memory and disks, to expose early failures before it carries production work.
**Usage:** "The new nodes are in burn-in until Monday, one already threw memory errors."
**Related:** RMA (return merchandise authorization), ECC memory (error-correcting code RAM), machine check exception (MCE, EDAC errors)
**Plain:** Working a new computer hard on purpose, so weak parts break before anyone depends on it.
**Simple:** Wearing new hiking boots on long walks at home before taking them up a mountain.

### RMA (return merchandise authorization)
**Meaning:** The vendor's approval and reference number for returning faulty hardware under warranty or a support contract. Vendors usually want serial numbers and diagnostic logs, and some send the replacement first.
**Usage:** "Pull the system event log and open an RMA for that disk."
**Related:** spare parts pool (cold spare), IPMI sensor data (SEL, system event log), remote hands (smart hands)
**Plain:** The official permission to send a broken part back to the maker for repair or replacement.
**Simple:** Getting a return slip from an online shop before you mail back a broken kettle.

### hardware refresh cycle
**Meaning:** The planned schedule for replacing servers and network gear, driven by warranty, failure rates, power efficiency and performance. It is budgeted ahead so nothing runs unsupported.
**Usage:** "Those hosts are due in next year's refresh cycle, so don't buy more memory for them."
**Related:** end of life (EOL, end of support), asset inventory (CMDB, asset tag), capacity planning
**Plain:** Replacing equipment on a regular plan before it gets too old to rely on.
**Simple:** A taxi firm swaps its cars after a set number of years instead of waiting for each to break down.

### end of life (EOL, end of support)
**Meaning:** The point after which a vendor stops providing fixes, security updates or spare parts for a product. Vendors may distinguish end of sale from the later end of support, so check both.
**Usage:** "That OS hits EOL this year, we need the migration on the roadmap now."
**Related:** hardware refresh cycle, patch management, asset inventory (CMDB, asset tag)
**Plain:** The date when the maker stops looking after a product. It still works, but problems no longer get fixed.
**Simple:** An old washing machine that runs fine until it breaks and no one sells the part any more.

### spare parts pool (cold spare)
**Meaning:** Replacement disks, power supplies, modules or whole servers kept on site, unpowered or unused until something fails. It shortens repair time compared with waiting for a delivery.
**Usage:** "We have two cold spare disks on the shelf, swap one in and reorder."
**Related:** hot-swap (hot-pluggable drive), RMA (return merchandise authorization), N+1 redundancy (2N)
**Plain:** A stock of extra parts waiting, so a broken one can be replaced immediately.
**Simple:** The spare tire in a car: it does nothing until the day you badly need it.

### DCIM (data center infrastructure management)
**Meaning:** Software that tracks a facility's physical side: where equipment sits in racks, power and cooling use, sensor readings and free capacity. It helps plan where new hardware can go.
**Usage:** "Check DCIM for a rack with spare power before you order anything."
**Related:** asset inventory (CMDB, asset tag), NetBox, rack power density (kW per rack)
**Plain:** A program that shows what is in the computer building, where it is and how much power and room are left.
**Simple:** A seating plan for a theater that also tells you which seats are still free.

### asset inventory (CMDB, asset tag)
**Meaning:** The record of which hardware and services exist, where they are, who owns them and what they are used for. A configuration management database (CMDB) also tracks relationships, and asset tags link physical items to records.
**Usage:** "Scan the asset tag and update the CMDB, that box moved racks last week."
**Related:** DCIM (data center infrastructure management), NetBox, hardware refresh cycle
**Plain:** An up-to-date list of all the equipment, so nothing gets lost, forgotten or paid for without being used.
**Simple:** A library's catalog sticker on each book, tied to an entry saying which shelf it belongs on.

### NetBox
**Meaning:** An open-source web application for documenting infrastructure, including sites, racks, devices, cabling, IP addresses and VLANs. Teams treat it as the source of truth that automation reads from.
**Usage:** "Don't pick an IP by pinging around, reserve it in NetBox."
**Related:** DCIM (data center infrastructure management), IPAM, source of truth
**Plain:** A shared digital map of your equipment, cables and network addresses.
**Simple:** The wiring plan of a house kept current, so the electrician doesn't have to knock holes to find out.

### NVMe U.2 and EDSFF (server SSD form factors)
**Meaning:** Physical drive shapes for PCIe-attached SSDs in servers. U.2 looks like a 2.5 inch drive, while EDSFF is a newer family of long or short slim formats designed for density and airflow. Bays and backplanes must match.
**Usage:** "This chassis has U.2 bays, the EDSFF drives in the quote won't fit."
**Related:** NVMe, hot-swap (hot-pluggable drive), PCIe lanes and slots (riser card)
**Plain:** The different shapes of fast storage drives for servers. Each server only takes certain shapes.
**Simple:** Batteries come in several sizes, and a strong battery in the wrong size still won't go in.

### HBA (host bus adapter)
**Meaning:** An expansion card that connects a server to disks or a storage network, such as SAS or Fibre Channel, and passes drives through to the operating system without building RAID sets itself.
**Usage:** "For ZFS use a plain HBA, not a RAID controller hiding the disks."
**Related:** RAID controller, SAN, PCIe lanes and slots (riser card)
**Plain:** An add-on card that plugs disks into a server and lets the system see each one directly.
**Simple:** A power strip: it connects things but makes no decisions about them.

### PCIe lanes and slots (riser card)
**Meaning:** PCIe lanes are the data paths between the processor and devices, and a slot's size may exceed the lanes actually wired to it. A riser card turns slots so cards fit a flat server case.
**Usage:** "The card is in an x16 slot that's only wired x8, move it to the other riser."
**Related:** CPU socket (dual-socket server), NIC (network interface card), GPU server (accelerator node)
**Plain:** The connections where extra cards and fast drives plug in. There are only so many, and not all are equally fast.
**Simple:** A highway entrance may look wide, yet only some of its lanes are actually open.

### server firmware update (BIOS update, microcode)
**Meaning:** Installing newer low-level code for the BIOS or UEFI, management controller, network cards, drives or processor. It often fixes hardware bugs and security flaws, and many updates need a planned reboot.
**Usage:** "Drain the node first, the BIOS update reboots it and takes a while."
**Related:** BMC, secure boot (server Secure Boot), maintenance window
**Plain:** Updating the built-in software that makes the hardware itself work, underneath the operating system.
**Simple:** A car dealer updates the engine's control software. The driver's playlists and settings are a separate matter.

### TPM (trusted platform module in servers)
**Meaning:** A security chip or firmware function that holds keys and records measurements of the boot process. Servers use it to unlock disk encryption automatically and to prove to a remote system what they booted.
**Usage:** "The disk stopped unlocking after the firmware update because the TPM measurements changed."
**Related:** secure boot (server Secure Boot), remote attestation, disk encryption
**Plain:** A small safe inside the computer that keeps secret keys and only opens if the machine started up as expected.
**Simple:** A key box that stays locked if it notices someone has tampered with the front door.

### secure boot (server Secure Boot)
**Meaning:** A UEFI feature that lets a server start only bootloaders and kernels signed by a trusted key. On Linux servers it can block unsigned third-party kernel modules until they are signed and the key is enrolled.
**Usage:** "The storage driver won't load with Secure Boot on, sign it and enroll the key."
**Related:** TPM (trusted platform module in servers), UEFI, MOK
**Plain:** The server checks a digital signature on the software before starting it, so tampered startup software is refused.
**Simple:** A guard at the door checks each worker's badge before the shift begins.

### IPMI sensor data (SEL, system event log)
**Meaning:** Temperature, fan, voltage and power readings plus the system event log, a record of hardware events kept by the management controller. It survives operating system crashes and is often the first clue to a hardware fault.
**Usage:** "The server rebooted with nothing in syslog, but the SEL shows a power supply failure."
**Related:** BMC, out-of-band management (management network), machine check exception (MCE, EDAC errors)
**Plain:** The server's own health readings and diary of hardware problems, kept even when the main system crashes.
**Simple:** An aircraft flight recorder that still has the story after everything else stopped.

### machine check exception (MCE, EDAC errors)
**Meaning:** A processor's report of a hardware fault, such as bad memory or an internal CPU error. Linux logs these, and the EDAC subsystem counts corrected and uncorrected memory errors. Uncorrectable ones can crash the machine.
**Usage:** "Rising EDAC counts on one DIMM, replace it before we get an uncorrectable MCE."
**Related:** ECC memory (error-correcting code RAM), IPMI sensor data (SEL, system event log), kernel panic
**Plain:** The computer's alarm that a physical part is misbehaving, not the software.
**Simple:** A car's warning light for the engine itself, which no change of driving route will fix.

### GPU server (accelerator node)
**Meaning:** A server built around several graphics processors or other accelerators for AI training, inference or rendering. It needs far more power and cooling than a general server, plus fast links between cards and nodes.
**Usage:** "The accelerator node needs its own rack slot with enough power, we can't just drop it in."
**Related:** rack power density (kW per rack), GPU container (NVIDIA Container Toolkit), PCIe lanes and slots (riser card), liquid cooling
**Plain:** A powerful server packed with graphics chips that do huge amounts of math at once.
**Simple:** A bakery oven compared with a home oven: many trays at once, and it needs much heavier wiring.

### Open Compute Project (OCP)
**Meaning:** An industry organization that publishes open designs and specifications for data center hardware, including servers, racks, power and network cards. Its OCP NIC form factor appears in many ordinary servers.
**Usage:** "Put the network card in the OCP slot, then the regular PCIe slots stay free for the GPUs."
**Related:** hyperscaler, rack (server rack, cabinet), NIC (network interface card)
**Plain:** A group where companies share hardware designs, so parts can be built to common standards.
**Simple:** Furniture makers agreeing on one screw size so their parts fit together.

### embodied carbon (data center sustainability)
**Meaning:** The greenhouse gas emissions from manufacturing, transporting and disposing of hardware and buildings, as opposed to emissions from running them. It is a reason to weigh longer server lifetimes against newer, more efficient models.
**Usage:** "Replacing these early saves power, but count the embodied carbon of the new boxes too."
**Related:** hardware refresh cycle, PUE, operational carbon
**Plain:** The climate cost of making a thing, before it is ever switched on.
**Simple:** A new fuel-saving car still caused pollution in the factory, so swapping a good old one isn't free.

### bare metal provisioning (MAAS, Ironic)
**Meaning:** Installing operating systems on physical servers automatically, typically by powering them on through the management controller and booting an installer over the network. MAAS and OpenStack Ironic are common tools.
**Usage:** "New nodes PXE boot into MAAS and come out installed, nobody plugs in a USB stick."
**Related:** PXE boot, BMC, bootstrap script (provisioning script), cloud-init
**Plain:** Setting up real computers with their system software over the network, without someone sitting at each one.
**Simple:** A school installing the same setup on every new computer at once from a central point.

### secure disk disposal (degaussing, shredding)
**Meaning:** Making data on retired drives unrecoverable through verified overwriting, cryptographic erase or physical destruction. Degaussing works only on magnetic media and not on SSDs, and a certificate usually documents the result.
**Usage:** "Those SSDs go to the shredder, degaussing does nothing to flash."
**Related:** crypto erase, asset inventory (CMDB, asset tag), hardware refresh cycle
**Plain:** Destroying or wiping old drives properly, so nobody can read your data after they leave.
**Simple:** Shredding old bank statements instead of putting them whole into the recycling bin.
