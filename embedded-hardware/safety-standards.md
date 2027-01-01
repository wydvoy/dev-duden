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

### certification (product compliance)
**Meaning:** Showing that a device meets the legal and market requirements for where it is sold, such as for radio, electromagnetic compatibility and electrical safety. Depending on the rule, it means self-declaration or testing and approval by an accredited body.
**Usage:** "Use a pre-certified radio module, it makes certification much cheaper."
**Related:** CE marking, FCC certification (Part 15), declaration of conformity (DoC), test laboratory (notified body)
**Plain:** The official checks and paperwork a gadget needs before it may legally be sold.
**Simple:** A car needs to pass its approval before it goes on the road, however well its builder thinks it drives.

### CE marking
**Meaning:** The mark by which a manufacturer declares that a product meets the applicable EU requirements. It is not a quality seal or a general third-party approval, and many products are self-assessed with supporting technical documentation.
**Usage:** "We can't just print CE on the label, we need the test reports and the declaration first."
**Related:** declaration of conformity (DoC), technical file (technical documentation), EMC Directive (emissions and immunity), UKCA marking
**Plain:** The CE letters on a product are the maker's promise that it follows the European rules that apply to it.
**Simple:** Signing your tax return: you state it is correct, keep the proof and answer for it if someone checks.

### FCC certification (Part 15)
**Meaning:** US rules from the Federal Communications Commission for devices that emit radio frequency energy. Part 15 covers unlicensed transmitters, which generally need certification, and unintentional emitters such as digital electronics, which follow lighter procedures.
**Usage:** "The module has its own FCC ID, so put it on our label and keep its antenna setup."
**Related:** certification (product compliance), radio interference (coexistence), antenna (PCB antenna, external antenna)
**Plain:** American rules making sure electronics, especially wireless ones, don't disturb other radio users.
**Simple:** You may play music at home, but there are limits so that neighbors can still hear their own.

### UKCA marking
**Meaning:** The UK Conformity Assessed mark for products placed on the market in Great Britain, introduced after Brexit. For many product categories CE marking is also still accepted, and Northern Ireland follows different arrangements.
**Usage:** "Check whether CE is enough for Great Britain for this category before redoing the label."
**Related:** CE marking, declaration of conformity (DoC), certification (product compliance)
**Plain:** A British mark showing that a product meets the rules for sale in England, Scotland and Wales.
**Simple:** A country issuing its own parking permit, while for many cars still accepting the neighbor's.

### UL listing
**Meaning:** A mark showing that the safety organization UL has tested representative samples against its standards and inspects ongoing production. It is generally not required by federal law in the US, but retailers, insurers and installers often ask for it.
**Usage:** "Buy a UL listed power supply and we avoid testing the mains side ourselves."
**Related:** certification (product compliance), Low Voltage Directive, IEC 60601
**Plain:** A sign that an independent organization has checked a product for dangers such as fire and electric shock.
**Simple:** A building inspector's sticker: someone other than the builder looked, and comes back to look again.

### declaration of conformity (DoC)
**Meaning:** A signed document in which the manufacturer identifies the product, lists the laws and standards it meets and takes responsibility. EU CE marking requires one, and it must be kept and made available to authorities.
**Usage:** "The distributor wants the DoC before they list the product."
**Related:** CE marking, technical file (technical documentation), certification (product compliance)
**Plain:** A formal signed statement saying "this product follows these rules, and we answer for it".
**Simple:** A signed permission slip: one page that says who is responsible and for what.

### technical file (technical documentation)
**Meaning:** The collected evidence supporting a product's conformity, such as description, schematics, parts list, risk assessment, applied standards and test reports. In the EU it must usually be kept for years and shown to authorities on request.
**Usage:** "Save this test report in the technical file with the exact board revision."
**Related:** declaration of conformity (DoC), CE marking, requirements traceability
**Plain:** A folder with all the proof that a product was designed and tested properly.
**Simple:** A shoebox of receipts kept after the tax return, ready in case someone asks how you got your numbers.

### Radio Equipment Directive (RED, EN 18031)
**Meaning:** The EU law for radio equipment, covering safety, electromagnetic compatibility and efficient spectrum use. Added cybersecurity requirements apply to many connected radio devices, and the EN 18031 series provides standards for meeting them.
**Usage:** "Because of the RED security rules we can't ship with a shared default password."
**Related:** CE marking, ETSI EN 303 645, hard-coded password (default credentials), EMC Directive (emissions and immunity)
**Plain:** European rules for anything that sends or receives radio, including some protection against hackers.
**Simple:** A new wireless baby monitor must not only stay on its channel but also keep strangers from listening in.

### EMC Directive (emissions and immunity)
**Meaning:** The EU law on electromagnetic compatibility. A device must not emit disturbances that upset other equipment, and it must keep working under the disturbances expected in its environment, such as static discharge and radio fields.
**Usage:** "We failed the emissions test, the switching regulator's layout is the suspect."
**Related:** CE marking, radio interference (coexistence), electrostatic discharge, Radio Equipment Directive (RED, EN 18031)
**Plain:** Electronics must neither disturb their neighbors electrically nor fall over when slightly disturbed themselves. EMC means electromagnetic compatibility.
**Simple:** A good office colleague doesn't shout and can still concentrate when others talk.

### Low Voltage Directive
**Meaning:** The EU safety law for electrical equipment rated between 50 and 1000 V AC or 75 and 1500 V DC. It addresses dangers such as electric shock, overheating and fire in mains-powered products.
**Usage:** "Using a certified external adapter keeps our board out of the Low Voltage Directive's range."
**Related:** CE marking, UL listing, isolation
**Plain:** European safety rules for things that run on household or similar voltages, despite the word "low".
**Simple:** A kettle must be built so that you can't touch anything live, even when it is wet and you are sleepy.

### REACH
**Meaning:** The EU regulation on Registration, Evaluation, Authorization and Restriction of Chemicals. Makers of electronics must know whether parts contain restricted substances or substances of very high concern, and pass on that information.
**Usage:** "Ask the connector supplier for their REACH statement."
**Related:** RoHS, technical file (technical documentation), bill of materials
**Plain:** European rules about dangerous chemicals, which also cover what is inside products like electronics.
**Simple:** An ingredient list for gadgets: if something worrying is in a part, the buyer has to be told.

### WEEE (e-waste marking)
**Meaning:** The EU rules on waste electrical and electronic equipment. Producers must register and help finance collection and recycling, and products carry the crossed-out wheeled bin symbol to show they don't belong in household waste.
**Usage:** "Add the crossed-out bin to the type label and register for WEEE before selling."
**Related:** REACH, RoHS, CE marking
**Plain:** Old electronics must be collected separately and recycled, and makers have to contribute.
**Simple:** A deposit bottle idea for gadgets: they are meant to go back, not into the kitchen trash.

### test laboratory (notified body)
**Meaning:** A test laboratory measures products against standards. A notified body is an organization officially designated by an EU country to assess conformity where a law requires or allows third-party involvement. Not every test lab is one.
**Usage:** "Book the lab early for a pre-scan, their calendar is full for weeks."
**Related:** certification (product compliance), EMC Directive (emissions and immunity), technical file (technical documentation)
**Plain:** Independent experts who test whether a device meets the rules, some of them officially appointed to give approvals.
**Simple:** Many mechanics can check your brakes, but only certain stations may issue the official roadworthiness sticker.

### IEC 61508
**Meaning:** The basic international standard for functional safety of electrical, electronic and programmable safety systems. It defines a development lifecycle and safety integrity levels, SIL 1 to 4, and many industry standards are derived from it.
**Usage:** "The customer asks for SIL 2, so our process has to follow IEC 61508."
**Related:** ISO 26262, ISO 13849 (performance level), safety case (safety manual), tool qualification (qualified compiler)
**Plain:** A master rulebook for electronics whose job is to prevent accidents, with grades for how dependable they must be.
**Simple:** The bigger the possible harm from a failing gas shut-off, the stricter the checklist for building it.

### ISO 26262
**Meaning:** The functional safety standard for electrical and electronic systems in road vehicles, adapted from IEC 61508. It covers hazard analysis, ASIL classification, development, verification and production for parts whose failure could cause harm.
**Usage:** "The steering controller falls under ISO 26262, every requirement needs a test."
**Related:** ASIL (automotive safety integrity level), IEC 61508, V-model, requirements traceability
**Plain:** The safety rulebook for the electronics in cars, such as braking and steering.
**Simple:** A failing car radio is annoying, failing brakes are dangerous, and the standard sets the care each deserves.

### ASIL (automotive safety integrity level)
**Meaning:** A risk classification in ISO 26262 from ASIL A to D, with D the most demanding, based on severity of harm, exposure to the situation and controllability by the driver. Items with no safety requirement are rated QM.
**Usage:** "The dashboard warning is ASIL B, the airbag logic is much higher."
**Related:** ISO 26262, IEC 61508, safety case (safety manual)
**Plain:** A letter grade for how careful engineers must be with a car function, based on how bad its failure could be.
**Simple:** Like climbing difficulty grades: the higher the letter, the more safety gear and checking you need.

### ISO 13849 (performance level)
**Meaning:** A standard for the safety-related parts of machine control systems. It rates each safety function with a performance level from a to e, derived from the architecture, component failure data, diagnostics and protection against common causes.
**Usage:** "The guard door circuit must reach performance level d, so one switch and a normal relay won't do."
**Related:** IEC 61508, safety relay, light curtain, emergency stop (E-stop)
**Plain:** Rules for how dependable a machine's protective circuits must be, graded from a to e.
**Simple:** A garden shredder and a huge press both need protection, but the press needs a far more failure-proof kind.

### ISO/SAE 21434 (UNECE R155)
**Meaning:** ISO/SAE 21434 is the engineering standard for cybersecurity of road vehicles across their lifecycle. UN Regulation R155 requires manufacturers in participating markets to have a certified cybersecurity management system for vehicle type approval.
**Usage:** "The carmaker wants a threat analysis following ISO/SAE 21434 for our control unit."
**Related:** ISO 26262, attack surface of a device, secure boot, AUTOSAR
**Plain:** Rules that require carmakers and their suppliers to protect vehicles against hacking.
**Simple:** Crash safety protects against accidents. These rules protect against someone deliberately breaking in through the car's connections.

### ISO 14971 (medical risk management)
**Meaning:** The standard for managing risk in medical devices. Manufacturers identify hazards, estimate and evaluate risks, add controls, check that they work and keep monitoring after the product is on the market.
**Usage:** "Add the battery swelling case to the ISO 14971 risk file with its mitigation."
**Related:** IEC 60601, safety case (safety manual), requirements traceability
**Plain:** A method for medical device makers to think through what could go wrong and reduce the danger.
**Simple:** Before giving patients a pump, you list how it could overdose them and what stops each of those.

### IEC 60601
**Meaning:** A family of standards for the safety and essential performance of medical electrical equipment. The general part, 60601-1, covers things like isolation and leakage current, and further parts address EMC and particular device types.
**Usage:** "The power supply needs IEC 60601 isolation, an ordinary industrial one isn't enough."
**Related:** ISO 14971 (medical risk management), isolation, certification (product compliance)
**Plain:** Safety rules for electrical medical equipment, stricter because patients may be connected to it and unable to react.
**Simple:** A tingle from a toaster makes you pull away. A sleeping patient wired to a monitor cannot.

### ETSI EN 303 645
**Meaning:** A European standard with baseline cybersecurity provisions for consumer IoT devices, such as no universal default passwords, a way to report vulnerabilities, software updates and secure storage of credentials.
**Usage:** "We use ETSI EN 303 645 as our checklist before each consumer product release."
**Related:** hard-coded password (default credentials), Radio Equipment Directive (RED, EN 18031), attack surface of a device
**Plain:** A list of basic security habits that smart home gadgets should follow.
**Simple:** The smart-device version of locking the front door and not using a key that every house on the street shares.

### AEC-Q100 (automotive grade parts)
**Meaning:** An Automotive Electronics Council qualification of stress tests for integrated circuits used in vehicles, covering temperature, humidity, lifetime and electrical stress, with grades by operating temperature. Related documents cover other component types.
**Usage:** "That sensor chip isn't AEC-Q100 qualified, the customer will reject it."
**Related:** temperature grade (industrial, automotive), temperature cycling (climate chamber), ISO 26262
**Plain:** A tough set of tests a chip passes before it is considered fit for use in cars.
**Simple:** Hiking boots tested through heat, frost and miles of walking before someone takes them up a mountain.

### IPC-A-610 (solder quality standard)
**Meaning:** A widely used IPC standard with visual acceptance criteria for assembled circuit boards, including solder joints and component placement. It defines product classes, with class 3 the strictest, for high-reliability equipment.
**Usage:** "Put IPC-A-610 class 2 on the order so the assembler knows what passes."
**Related:** production test, reliability (product reliability), solder joint, failure analysis (root cause on returned boards)
**Plain:** A picture-based rulebook saying what a good or bad soldered board looks like.
**Simple:** A baker's photo chart of acceptable loaves, so two inspectors agree on what counts as burnt.

### requirements traceability
**Meaning:** Keeping links from each requirement to its design, code and tests, and back. It shows that everything required was built and verified, reveals the impact of changes and is expected by safety standards.
**Usage:** "This function has no requirement behind it, the traceability report flags it."
**Related:** V-model, safety case (safety manual), MC/DC coverage, ISO 26262
**Plain:** A trail showing for every promised feature where it was built and how it was checked.
**Simple:** A wedding checklist where each wish links to who arranged it and proof that it was done.

### V-model
**Meaning:** A development model drawn as a V: requirements and design steps go down one side to implementation, and matching tests go up the other, from unit tests to system validation. It is common in automotive, medical and other regulated work.
**Usage:** "On the V-model this integration test belongs to the architecture, not to one function."
**Related:** requirements traceability, ISO 26262, unit test (host-based firmware test), hardware-in-the-loop (HIL)
**Plain:** A plan where every design step has a matching test planned for it, drawn in the shape of a V.
**Simple:** Building a house: the foundation plan gets a foundation check, and the whole-house plan gets a final walkthrough.

### MC/DC coverage
**Meaning:** Modified condition/decision coverage, a test criterion requiring each condition in a decision to be shown to change the outcome on its own. It needs far fewer cases than all combinations and is required for the most critical avionics software.
**Usage:** "Three conditions in that if, MC/DC needs four test cases, not eight."
**Related:** code coverage on target, unit test (host-based firmware test), requirements traceability, ASIL (automotive safety integrity level)
**Plain:** A strict way of testing that proves every part of a yes-or-no rule really makes a difference.
**Simple:** For a door that needs a key and a code, show that leaving out either one alone keeps it shut.

### tool qualification (qualified compiler)
**Meaning:** Building evidence that a development tool, such as a compiler, code generator or test tool, will not introduce errors or hide them unnoticed in safety-related work. The effort depends on the tool's role and the applicable standard.
**Usage:** "We stay on the qualified compiler version, upgrading means redoing the evidence."
**Related:** IEC 61508, ISO 26262, static analysis for firmware (cppcheck, PC-lint), safety case (safety manual)
**Plain:** Proving that the tools used to build safety software can themselves be trusted.
**Simple:** Before weighing medicine, you have the scale checked, because a wrong scale spoils every dose.

### safety case (safety manual)
**Meaning:** A safety case is a structured argument, backed by evidence, that a system is acceptably safe for its use. A safety manual tells integrators the conditions under which a certified component keeps its safety claims.
**Usage:** "The safety manual says we must test the RAM at startup, otherwise the chip's SIL claim doesn't hold."
**Related:** IEC 61508, requirements traceability, self-test (power-on self-test, POST)
**Plain:** The written proof that something is safe enough, plus instructions the user must follow to keep it that way.
**Simple:** A ladder comes with test results and a label: the promise only holds if you set it at the right angle.

### battery transport test (UN 38.3)
**Meaning:** The tests in the UN Manual of Tests and Criteria, section 38.3, that lithium cells and batteries must pass before transport. They simulate conditions such as altitude, temperature changes, vibration, shock and external short circuit.
**Usage:** "The courier won't take the prototypes without a UN 38.3 test summary for the battery."
**Related:** certification (product compliance), vibration and drop test, lithium battery
**Plain:** Checks showing a lithium battery can survive shipping without catching fire. UN means United Nations.
**Simple:** Before a battery may fly, it is shaken, frozen, heated and bumped on the ground.
