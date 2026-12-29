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
