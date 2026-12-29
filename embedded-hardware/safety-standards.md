# Safety Standards

Terms for functional safety standards and certification in embedded systems.

### AUTOSAR (Automotive Open System Architecture)
**Meaning:** A standardized software architecture for automotive ECUs, defining a layered basic software stack, a runtime environment and component interfaces. Classic targets deeply embedded controllers; Adaptive targets high-performance POSIX-based ECUs.
**Usage:** "The supplier delivers an AUTOSAR software component, so we just wire its ports in the RTE."
**Related:** ECU (electronic control unit), CAN bus (Controller Area Network), functional safety, MISRA C
**Plain:** A shared rulebook for how car computer software is organised, so parts from different suppliers can work together.
**Simple:** Like standard plug shapes in a country: any compliant appliance fits any socket.

### ECU (electronic control unit)
**Meaning:** An embedded computer in a vehicle that controls one or more functions, such as engine, brakes or airbags, communicating with other ECUs over buses like CAN, LIN or automotive Ethernet. Modern cars contain dozens, increasingly consolidated into zone or domain controllers.
**Usage:** "The brake ECU rejects the frame because its CAN ID isn't in the matrix."
**Related:** CAN bus (Controller Area Network), LIN bus, AUTOSAR (Automotive Open System Architecture)
**Plain:** A small computer inside a car that runs one job, like the engine or the brakes. A car has many of them talking to each other.
**Simple:** Like separate staff in a restaurant, chef, waiter, cashier, each with one job, passing notes between them.

### functional safety (FuSa)
**Meaning:** The part of overall safety that depends on a system responding correctly to faults, addressed through hazard analysis, safety requirements and integrity levels. Standards such as IEC 61508 and ISO 26262 define the processes and evidence required.
**Usage:** "The watchdog and dual-channel checks are there because functional safety requires us to detect stuck sensors."
**Related:** ISO 26262, MISRA C, Watchdog timer (WDT), DO-178C
**Plain:** Making sure a machine stays safe even when one of its parts or programs fails, by planning for those failures in advance.
**Simple:** Like a lift that automatically brakes if its cable snaps, instead of falling.

### MISRA C
**Meaning:** A set of coding guidelines restricting C to a safer, more analyzable subset, for example banning unchecked casts and undefined behavior. It is widely required in automotive and safety-critical embedded projects and checked with static analysis tools.
**Usage:** "The static analyzer flags rule 10.4; either fix the mixed-type comparison or file a deviation."
**Related:** functional safety, static analysis, AUTOSAR (Automotive Open System Architecture)
**Plain:** A rulebook for writing C programs that avoids risky tricks, used for software in cars and other safety-critical machines.
**Simple:** Like a kitchen banning certain knife habits: you can still cook everything, just with fewer accidents.

### DO-178C
**Meaning:** The guidance used to certify airborne software, assigning design assurance levels A to E by failure severity. Higher levels require more rigorous requirements traceability, reviews and structural coverage such as MC/DC.
**Usage:** "It's DAL A, so every line needs MC/DC coverage and traceability to a requirement."
**Related:** functional safety, MC/DC (modified condition/decision coverage), requirements traceability
**Plain:** The rulebook aircraft software must follow to be approved, with stricter checks for software whose failure could be more dangerous.
**Simple:** Like checking a plane's brakes far more strictly than its reading lights, because a brake failure costs far more.

### IEC 62304 (medical device software lifecycle)
**Meaning:** The international standard defining lifecycle processes for medical device software, scaled by software safety class A, B or C. It covers development planning, risk management links, maintenance and problem resolution.
**Usage:** "The pump firmware is Class C under IEC 62304, so every software unit needs detailed design and documented verification."
**Related:** functional safety, risk management, requirements traceability
**Plain:** A rulebook for how software in medical devices must be planned, built, tested and maintained, with stricter rules for riskier devices.
**Simple:** Like stricter hygiene rules for an operating theatre than for a waiting room.

### Cyber Resilience Act (CRA)
**Meaning:** An EU regulation setting cybersecurity duties for products with digital elements, including connected devices and their firmware. Manufacturers have had to report actively exploited vulnerabilities and severe incidents since 11 September 2026; most other duties apply from 11 December 2027.
**Usage:** "For the Cyber Resilience Act we need a support period and a way to ship security updates."
**Related:** SBOM, OTA, CE Marking, Secure boot
**Plain:** A European law that makes makers of digital products responsible for keeping them secure.
**Simple:** Like the duty to recall a car with faulty brakes, but for software holes in gadgets.

### RoHS (Restriction of Hazardous Substances)
**Meaning:** An EU directive limiting substances such as lead, mercury and cadmium in electronic equipment. It is why most products use lead-free solder, which melts at higher temperatures than leaded solder.
**Usage:** "That connector isn't RoHS compliant, so we can't ship it in the EU."
**Related:** soldering, CE Marking, bill of materials
**Plain:** A European rule that keeps certain poisonous materials out of electronics.
**Simple:** The list of ingredients banned from children's toys.

### pre-certified radio module (modular approval, FCC ID)
**Meaning:** A shielded wireless module that already holds radio approvals such as an FCC modular grant. Using it as specified saves much testing, but the finished product still needs its own checks, and changing the antenna can void the approval.
**Usage:** "Take the pre-certified module, a custom RF design adds months of testing."
**Related:** antenna matching, EMI/EMC, CE Marking, ESP32
**Plain:** A ready-made radio part that has already passed official tests. This saves time and money.
**Simple:** Buying a tested car seat instead of sewing your own and arranging the crash tests.
