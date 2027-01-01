# Endpoint Telemetry

### Endpoint Detection and Response (EDR)
**Meaning:** Endpoint agents and cloud analytics that record rich process, file, network, and behaviour telemetry and support investigation and response.
**Usage:** "EDR is why we have the process tree, not just the antivirus verdict."
**Related:** endpoint telemetry, sensor, behavioural detection
**Plain:** Security software on each computer that records detailed activity, such as programs, files and network use, and sends it for analysis. Teams use it to investigate and respond to attacks.
**Simple:** A camera in every room records who did what, so after a break-in you can rewind and lock the right doors.

### Endpoint telemetry
**Meaning:** The detailed security events generated on endpoints (process, file, registry, network, user) forwarded for detection.
**Usage:** "Endpoint telemetry volume tripled when we enabled image-load events."
**Related:** EDR, Sysmon, ETW
**Plain:** The detailed security records produced on each computer or phone, covering programs, files, settings, network use and users, sent elsewhere so they can be checked for threats.
**Simple:** Every room keeps a diary of who came in, what they touched and who they called, and the diaries get sent to the guard office.

### Endpoint sensor (agent)
**Meaning:** The software on a device collecting telemetry and enforcing policy, typically as a kernel-aware service.
**Usage:** "The sensor stayed silent for six hours; check its health before trusting the clean result."
**Related:** telemetry pipeline, sensor health, coverage gap
**Plain:** The software installed on a device that collects activity records and enforces security settings, usually running deep inside the operating system.
**Simple:** A tiny guard living inside your laptop, writing down everything it sees and stopping anything the rulebook forbids.

### Telemetry pipeline (sensor forwarding)
**Meaning:** The path by which endpoint events are buffered, compressed, sent, indexed, and made searchable.
**Usage:** "The telemetry pipeline lagged during the outage, so hunts used stale data."
**Related:** sensor, offline buffering, ingestion
**Plain:** The route activity records travel from each device: they are held briefly, packed smaller, sent, sorted, and finally made searchable for defenders.
**Simple:** Letters are collected, bundled, trucked to the post office, sorted, and filed so anyone can look one up later.

### Process-creation event
**Meaning:** A telemetry record of a new process starting, capturing image, parent, command line, user, and integrity level.
**Usage:** "One process-creation event with its parent chain replaced a week of log archaeology."
**Related:** process tree, command-line telemetry, Sysmon ID 1
**Plain:** A record made whenever a program starts. It notes the program's file, what started it, its full startup instructions, which user ran it, and its trust level.
**Simple:** A guest book entry: who arrived, who invited them, what they said at the door, and which badge they wore.

### Process tree (process lineage)
**Meaning:** The parent-child hierarchy of processes at a moment, revealing how execution reached a suspicious leaf process.
**Usage:** "The process tree showed Office to shell to rundll32 in one view."
**Related:** process-creation event, PPID spoofing, behavioural detection
**Plain:** A family tree of running programs at one moment, showing which program started which. It reveals how a suspicious program at the end of a chain came to run.
**Simple:** Tracing who invited whom at a party: the host invited Sam, Sam brought a stranger, and the stranger broke the window.

### Parent-process (PPID) spoofing
**Meaning:** Malware forging its parent identifier in telemetry to disguise its true ancestry and evade lineage rules.
**Usage:** "PPID spoofing detection compares the claimed parent with actual creation records."
**Related:** process tree, timestomping, anti-forensics
**Plain:** Malicious software fakes the record of which program started it. Its true origin is hidden, fooling rules that check the family tree of programs.
**Simple:** A gate-crasher tells the doorman, 'The host invited me,' when really a stranger snuck them in the back.

### Command-line telemetry
**Meaning:** Capture of full process arguments, which often contain the entire attack: download URL, flags, encoded script.
**Usage:** "Without command-line telemetry that detection is blind; with it, it is trivial."
**Related:** process-creation event, PowerShell telemetry, Sysmon
**Plain:** Recording the full startup instructions each program receives. These often reveal the whole attack, such as the web address something was downloaded from and any hidden script.
**Simple:** A shop records the full phone order, not just who called, so the odd request 'deliver every key to this address' is on file.

### Image-load event (module load)
**Meaning:** A record of a DLL or driver being loaded into a process, exposing injection and malicious library use.
**Usage:** "The image-load event caught the unsigned DLL sideloaded into the signed application."
**Related:** Sysmon ID 7, DLL sideloading, memory scanning
**Plain:** A record made when a program pulls in an add-on code file or a driver (code that controls hardware or the system's core). It exposes sneaked-in or harmful add-ons.
**Simple:** A chef's log notes every ingredient added to the pot, so one unlabeled jar slipped into the soup gets noticed.

### File-creation event
**Meaning:** Telemetry recording a file being created or written, with path, process, and often hash.
**Usage:** "A file-creation event in the user profile, seconds after the macro ran, scoped the host."
**Related:** Sysmon ID 11, file-write telemetry, staging
**Plain:** A record made when a file is created or written, noting where it is, which program made it, and often a fingerprint of its contents.
**Simple:** A library logs every new book placed on a shelf: which shelf, who put it there, and its unique barcode.

### File-write and rename telemetry
**Meaning:** Events tracking content modification, renaming, and moving, used to spot encryption, staging, and hiding.
**Usage:** "Rename telemetry uncovered the tool cycling through innocuous filenames."
**Related:** file-creation event, ransomware behaviour, timestomping
**Plain:** Records of file contents changing, files being renamed and files being moved. They help spot files being locked up for ransom, gathered for theft, or hidden.
**Simple:** Someone renames the folder 'Taxes' to 'Recipes'. A log of every name change exposes the trick.

### Registry-set event
**Meaning:** Telemetry for registry values being created or modified, a key window into persistence and configuration theft.
**Usage:** "A registry-set event at logon told us the persistence mechanism before Autoruns did."
**Related:** Run key, Sysmon ID 13, persistence
**Plain:** A record made when a value in the Windows settings database (the registry) is added or changed. It shows how attackers make programs restart automatically or steal settings.
**Simple:** A new line appears in the house rulebook: 'Let Bob in every morning.' A log shows who wrote it and when.

### Network-connection event (endpoint)
**Meaning:** A per-process record of outbound or inbound connections with addresses, ports, and process attribution.
**Usage:** "Network-connection events tied the beacon to the injected process, not the browser."
**Related:** Sysmon ID 3, DNS telemetry, C2
**Plain:** A record of each network connection a program makes or receives, with addresses, port numbers (numbered entry points on a computer), and which program was responsible.
**Simple:** A phone bill listing every call, the number, and which person in the house picked up the phone.

### DNS query telemetry (endpoint)
**Meaning:** Per-process DNS lookups recorded on the endpoint, attributing domains to the querying program.
**Usage:** "Endpoint DNS telemetry proved the malware, not the browser, resolved the C2 name."
**Related:** Sysmon ID 22, DNS hunting, network-connection event
**Plain:** Records of website-name lookups made on a device, each tied to the program that asked. This shows exactly which program looked up which internet name.
**Simple:** The house log shows Grandma looked up the pizza place, but the game console looked up a strange number.

### Sysmon
**Meaning:** A Windows Sysinternals driver and service recording detailed endpoint events to the Windows event log for security monitoring.
**Usage:** "Sysmon gives us process, network, and image-load detail the default logs never had."
**Related:** Sysmon config, ETW, Windows Event Logs
**Plain:** A Microsoft tool for Windows that records detailed activity, such as programs starting, network connections and add-on files loading, into the Windows event log for security monitoring.
**Simple:** A detailed diary you add to your computer that notes every app opening and every call it makes.

### Sysmon configuration
**Meaning:** The ruleset defining which Sysmon event types and includes or excludes are recorded, balancing fidelity against volume.
**Usage:** "Our Sysmon configuration logs process access only against sensitive targets."
**Related:** Sysmon, telemetry tuning, volume
**Plain:** The rulebook telling Sysmon which kinds of events to record and which to skip. It balances catching useful detail against producing too many records.
**Simple:** Telling a security camera to record only the front door and the safe, not the hallway everyone walks through.

### Sysmon Event ID 1 (ProcessCreate)
**Meaning:** Sysmon's process-creation event with hashes, parent, command line, and user, the workhorse of endpoint detection.
**Usage:** "Anchor the hunt on Sysmon Event ID 1; everything else hangs off the process."
**Related:** process-creation event, command-line telemetry, Sysmon
**Plain:** Sysmon's record of a program starting, including file fingerprints, what started it, its full instructions and the user. Most endpoint alert rules build on it.
**Simple:** A front-door guest book notes each arrival, who invited them, and what they asked for. Detectives start any search there.

### Sysmon Event ID 3 (NetworkConnect)
**Meaning:** Sysmon's per-process TCP/UDP connection event with destination, port, and initiating image and user.
**Usage:** "Sysmon Event ID 3 attributed the callback to the rundll32 that should never phone home."
**Related:** network-connection event, DNS telemetry, C2
**Plain:** Sysmon's record of one program making a network connection, noting where it connected, which port (numbered entry point), and which program and user started it.
**Simple:** A log entry shows the kitchen timer, of all things, phoned an overseas number at 3 a.m.

### Sysmon Event ID 7 (ImageLoad)
**Meaning:** Sysmon's record of a module, usually a DLL, being loaded into a process, with its path, hashes and signature. It is off by default because of its volume and needs careful filters; driver loads are Event ID 6.
**Usage:** "Sysmon Event ID 7 is how we proved DLL sideloading into the legitimate binary."
**Related:** image-load event, DLL sideloading, Sysmon
**Plain:** Sysmon's record of a program loading an extra code file, including where the file is and whether its maker signed it. It creates so many entries that it must be switched on with care.
**Simple:** A label on every ingredient added to the soup, showing which shelf it came from and whether it has a factory seal.

### Sysmon Event ID 10 (ProcessAccess)
**Meaning:** Sysmon's cross-process access event capturing granted access rights, used to spot credential dumping and injection.
**Usage:** "Sysmon Event ID 10 on lsass with VM_READ rights is a page, not a ticket."
**Related:** credential dumping, process injection, Sysmon
**Plain:** Sysmon's record of one program opening another, including what permissions it got. It helps spot passwords being stolen from memory and code being slipped into other programs.
**Simple:** A log shows the calculator reached into the password keeper's drawer and asked to read everything inside.

### Sysmon Event ID 11 (FileCreate)
**Meaning:** Sysmon's file-creation event recording target filename, image, and user for newly written files.
**Usage:** "Sysmon Event ID 11 in a temporary profile folder completed the execution story."
**Related:** file-creation event, staging, Sysmon
**Plain:** Sysmon's record of a newly written file, noting its name, the program that wrote it, and the user.
**Simple:** A note on the fridge: 'New box appeared in the attic, carried in by the cable guy, 3 p.m.'

### Sysmon Event ID 22 (DNSQuery)
**Meaning:** Sysmon's DNS query event attributing each lookup to its process, including query name, status, and type.
**Usage:** "Sysmon Event ID 22 separated the browser's lookups from the implant's DGA queries."
**Related:** DNS query telemetry, DGA, Sysmon
**Plain:** Sysmon's record of a website-name lookup, tied to the program that made it, with the name looked up, whether it worked, and the lookup type.
**Simple:** Every phone-book lookup in the house is signed: Mom searched for the bakery, the toaster searched for a gibberish name.

### Sysmon Event ID 8 (CreateRemoteThread)
**Meaning:** Sysmon's remote-thread creation event, a strong signal of process injection.
**Usage:** "Sysmon Event ID 8 from Word into explorer.exe told the whole injection story."
**Related:** process injection, ProcessAccess, memory forensics
**Plain:** Sysmon's record of one program starting a new strand of work inside another program. This is a strong sign of code being slipped into that program.
**Simple:** A stranger climbs into a delivery truck and drives it away, while the side still shows the trusted company's logo.

### Sysmon Event ID 6 (DriverLoad)
**Meaning:** Sysmon's driver-load event recording kernel modules, used to spot vulnerable or malicious drivers.
**Usage:** "Sysmon Event ID 6 caught a signed-but-vulnerable driver loaded for exploitation."
**Related:** kernel telemetry, BYOVD, image load
**Plain:** Sysmon's record of a driver (low-level code with deep control of the system) being loaded. It is used to spot harmful drivers or ones with known weaknesses.
**Simple:** A log notes every new mechanic handed the master garage key, so a sketchy one stands out.

### ETW (Event Tracing for Windows)
**Meaning:** Windows' built-in high-speed logging framework that providers emit events to and consumers session-collect.
**Usage:** "ETW feeds both Sysmon-style tooling and the EDR's own sensor under the hood."
**Related:** ETW provider, Sysmon, kernel callbacks
**Plain:** Windows' built-in fast recording system. Parts of Windows and apps send events into it, and tools such as security software collect the events they sign up for.
**Simple:** A town radio where every shop broadcasts its news, and listeners tune in only to the stations they care about.

### ETW provider (manifested provider)
**Meaning:** A component publishing a category of ETW events (process, file, network, threat-intelligence) for defenders to consume.
**Usage:** "Subscribe to the threat-intelligence ETW provider and injection performs lose their cover."
**Related:** ETW, threat-intelligence provider, telemetry sources
**Plain:** A part of Windows or an app that publishes one category of events, such as program, file or network activity, into the Windows recording system for defenders to collect.
**Simple:** One radio station in town broadcasts only traffic news, and the safety office keeps it tuned in.

### Threat-Intelligence ETW provider (TI ETW)
**Meaning:** A protected Windows ETW source exposing process allocation, protection changes, and injection-relevant kernel activity.
**Usage:** "TI ETW is why memory-protection changes by remote processes now alert us directly."
**Related:** ETW provider, process injection, kernel callbacks
**Plain:** A protected Windows event source that reports deep activity such as programs reserving memory, changing memory protections, and other signs of code being slipped into programs.
**Simple:** A guards-only radio channel announces whenever someone swaps what is stored in a locked room's shelves, a sign of tampering.

### Kernel callbacks (notify routines)
**Meaning:** Kernel notifications for process, thread, image, and object creation that EDR sensors register to observe activity early.
**Usage:** "Kernel callbacks let the sensor see image loads before user-mode hooks could be blinded."
**Related:** ETW, driver telemetry, sensor internals
**Plain:** Notices from the core of the operating system whenever programs, threads, add-on files or other objects are created. Security sensors sign up for them to see activity early.
**Simple:** The front desk phones the guard the instant anyone checks in, before they reach any room.

### File-system minifilter (filter driver telemetry)
**Meaning:** A file-system filter driver intercepting creates, writes, and renames so sensors can scan and log synchronously.
**Usage:** "Minifilter telemetry captures the write even if the file is deleted a second later."
**Related:** file-creation event, kernel callbacks, real-time protection
**Plain:** A small driver that sits in the path of file actions, catching creates, writes and renames as they happen so security tools can check and log them right away.
**Simple:** A mail clerk opens every package at the door before it reaches a shelf, noting it even if it's thrown away later.

### Sensor health (agent heartbeat)
**Meaning:** Signals that an endpoint sensor runs, is connected, and is forwarding complete telemetry on schedule.
**Usage:** "Sensor health showed green while policy had silently stopped image loads fleet-wide."
**Related:** coverage gap, telemetry pipeline, tampering
**Plain:** Signals showing that a security sensor on a device is running, connected, and sending all its expected records on time.
**Simple:** A night guard radios in every hour. A missed call, or a call missing details, means something is wrong.

### Agent coverage gap (sensor blind spot)
**Meaning:** Devices, operating systems, or modes without a working sensor, leaving activity invisible to detections.
**Usage:** "The agent coverage gap on legacy servers is exactly where the attacker lived."
**Related:** telemetry gap, unsupported OS, VDI blind spots
**Plain:** Devices, operating systems or situations without a working security sensor, so whatever happens there is invisible to alert rules.
**Simple:** Cameras cover every room except the basement, and that's exactly where the thief hid.

### Legacy / unsupported OS blind spot
**Meaning:** Outdated systems that cannot run current sensors, requiring compensating network monitoring instead.
**Usage:** "That legacy blind spot cannot take an agent; we cover it from the network tap."
**Related:** agent coverage gap, compensating controls, network telemetry
**Plain:** Old systems that can't run current security sensors, so defenders watch their network traffic instead to make up for it.
**Simple:** An old shed can't hold a camera, so a camera watches the path leading to the shed instead.

### VDI blind spot (virtual desktop telemetry)
**Meaning:** Gaps or duplication issues in telemetry from non-persistent virtual desktops and pooled sessions.
**Usage:** "The VDI blind spot was session hosts sharing one machine identity in every alert."
**Related:** agent coverage gap, entity resolution, sensor health
**Plain:** Gaps or double-counted records from virtual desktops that are wiped after each use or shared among users, making activity hard to tie to one machine.
**Simple:** Library computers reset after every visitor and all call themselves 'Computer 1', so nobody can tell which visit caused trouble.

### Endpoint Security Framework (ESF, macOS)
**Meaning:** Apple's framework authorising security clients to receive process, file, network, and authenticity events on macOS.
**Usage:** "ESF is the macOS counterpart to what Sysmon does on Windows."
**Related:** EDR, macOS telemetry, auditd
**Plain:** Apple's macOS framework that lets approved security tools receive events about programs, files, network use and whether software is genuine.
**Simple:** On a Mac, approved guards get a live feed of every app opening and every file being touched.

### auditd (Linux Audit Daemon)
**Meaning:** The Linux kernel audit subsystem and daemon recording system calls and security-relevant events for analysis.
**Usage:** "auditd rules trace execve and connect calls the endpoint sensor also consumes."
**Related:** Linux telemetry, eBPF, Sysmon (analogue)
**Plain:** Linux's built-in audit system plus a helper program that records low-level requests programs make (system calls) and other security events for later review.
**Simple:** A building log notes each time a tenant asks the manager to open a door, post a letter, or start a machine.

### eBPF-based telemetry
**Meaning:** Using extended Berkeley Packet Filter programs to observe syscalls and network events safely in the Linux kernel.
**Usage:** "eBPF-based telemetry gives syscall fidelity without a heavy kernel module."
**Related:** auditd, Linux telemetry, kernel callbacks
**Plain:** Small checked programs run safely inside the core of Linux to watch the requests programs make and network events, without installing a heavy add-on.
**Simple:** Instead of rewiring the building, you clip tiny approved sensors onto the wires to see who flips which switch.

### TLS fingerprint telemetry (JA3/JA4)
**Meaning:** Client-hello fingerprints collected from encrypted traffic to group malware families despite changing domains.
**Usage:** "TLS fingerprint telemetry grouped three domains under one implant family."
**Related:** computed indicator, network telemetry, C2 infrastructure
**Plain:** When software opens an encrypted connection, its opening greeting has a recognizable pattern. Collecting these fingerprints groups related malicious programs even when they switch web addresses.
**Simple:** A prank caller keeps changing numbers but always opens with the same odd greeting, so you know it's the same caller.

### Cloud workload sensor
**Meaning:** An agent or host-level collector protecting virtual machines, containers, and serverless workloads in cloud platforms.
**Usage:** "The cloud workload sensor noticed privilege escalation inside the build runner."
**Related:** container telemetry, EDR, cloud forensics
**Plain:** A security agent or collector that protects computers rented in the cloud, including virtual machines, containers (packaged apps) and short-lived code, by watching their activity.
**Simple:** A guard posted inside each rented storage unit, not just at the facility's main gate.

### Container runtime telemetry
**Meaning:** Events from container runtimes (exec, image pulls, privileged flags, socket mounts) for container security detection.
**Usage:** "Container runtime telemetry flagged a privileged container mounting the host root."
**Related:** cloud workload sensor, eBPF, hardening
**Plain:** Records from the software that runs containers (packaged apps), such as commands run inside, images downloaded, and risky settings like extra privileges or access to the host machine.
**Simple:** A log of every shipping container: what was loaded, who opened it, and whether anyone cut a hole into the ship's hull.

### Detect mode vs prevention mode (sensor blocking)
**Meaning:** Whether an EDR or antivirus sensor only reports malicious behaviour or also blocks it in real time.
**Usage:** "We run prevention mode only on servers; laptops are detect-mostly to avoid breaking work."
**Related:** behavioural blocking, policy, false positives
**Plain:** Whether a security sensor only reports harmful behaviour (detect mode) or also stops it immediately (prevention mode).
**Simple:** One camera only records the thief; another records and also slams the door shut.

### Behavioural blocking (behaviour prevention)
**Meaning:** Stopping a process mid-attack when its behaviour matches malicious patterns, rolling back changes where possible.
**Usage:** "Behavioural blocking killed the encryption loop and quarantined its dropped files."
**Related:** prevention mode, EDR, remediation
**Plain:** Stopping a program partway through an attack when its actions match harmful patterns, and undoing its changes where possible.
**Simple:** An app starts locking every photo one by one. The guard stops it after the third and unlocks those three.

### In-memory scanning (EDR memory scan)
**Meaning:** Scanning process memory on the endpoint for unpacked payloads and injected code that never reached disk.
**Usage:** "In-memory scanning found the payload after the file scan had already passed it."
**Related:** memory forensics, process injection, image load
**Plain:** Checking the working memory of running programs for harmful code that was unpacked or slipped in and never saved as a file.
**Simple:** A guard checks the bag and finds nothing, then checks the coat pockets, where the thief had moved the item.

### AMSI (Antimalware Scan Interface)
**Meaning:** A Windows interface letting applications submit scripts and content to security products for scanning at execution time.
**Usage:** "AMSI telemetry exposed the de-obfuscated script PowerShell actually ran."
**Related:** PowerShell script-block logging, ETW, in-memory scanning
**Plain:** A Windows feature that lets apps hand scripts and other content to security software for checking at the moment they are about to run.
**Simple:** Right before a recipe is cooked, the chef reads it aloud to an inspector, even if it arrived written in secret code.

### PowerShell script-block events
**Meaning:** Windows events, mainly Event ID 4104, that record the code PowerShell is about to run. They are written after each layer of decoding, so scripts hidden with encoding or string tricks usually appear in readable form.
**Usage:** "Script-block events gave us the readable payload the command line hid."
**Related:** PowerShell logging, AMSI, command-line telemetry, Sysmon
**Plain:** Detailed logs of each block of code PowerShell (a Windows scripting tool) actually runs, recorded readably even when the original script was scrambled, so hidden attacks become visible.
**Simple:** A translator writes down what each scrambled note really says, right before anyone acts on it.

### WMI activity telemetry
**Meaning:** Events for WMI providers, queries, and permanent subscriptions used to spot lateral movement and fileless persistence.
**Usage:** "WMI activity telemetry caught the remote process creation the team never logged."
**Related:** fileless persistence, Sysmon, lateral movement
**Plain:** Records of activity in WMI (a Windows management feature), including queries and permanent triggers, used to spot attackers moving between machines or hiding without files.
**Simple:** A log of every remote-control command sent to the office machines, including timers set to start things automatically forever.

### Named-pipe events
**Meaning:** Telemetry for named pipe creation and connections, the IPC channel of choice for malware and lateral movement.
**Usage:** "A named-pipe event paired with remote service creation completed the lateral-movement picture."
**Related:** IPC telemetry, lateral movement, process tree
**Plain:** Records of named pipes (private channels programs use to talk to each other) being created and connected. Malware often uses them, including to spread between machines.
**Simple:** A log of hidden message tubes between offices: who installed each tube and who sent notes through it.

### Local log tampering (sensor log deletion)
**Meaning:** Attacker deletion or truncation of local event logs or sensor queues on the endpoint to erase traces.
**Usage:** "Local log tampering left a retrieval gap we filled from the SIEM's forwarded copy."
**Related:** log clearing, tamper protection, anti-forensics
**Plain:** An attacker deleting or cutting short the event logs or sensor queues stored on a device to erase signs of what they did.
**Simple:** A burglar rips pages out of the visitor book, but a copy had already been sent to head office.

### Tamper protection
**Meaning:** Sensor self-protection preventing unauthorised users and malware from disabling, uninstalling, or reconfiguring the agent.
**Usage:** "Tamper protection stopped the ransomware's usual first move: killing the EDR service."
**Related:** sensor tampering, policy, kernel callbacks
**Plain:** Self-defence built into a security sensor that stops unauthorised people and malware from turning it off, removing it or changing its settings.
**Simple:** A smoke alarm that only the landlord's key can open, so nobody can just pull out the battery.

### Telemetry buffering (offline queue)
**Meaning:** Local storage of events on the sensor while disconnected, forwarded in bulk when connectivity returns.
**Usage:** "Telemetry buffering saved the weekend events from the disconnected branch laptops."
**Related:** telemetry pipeline, sensor health, retention
**Plain:** While a device is offline, its security sensor stores events locally, then sends them all together once the connection returns.
**Simple:** A hiker's step counter keeps counting without signal, then uploads the whole day once back in town.

### Sensor exclusion (EDR exclusion)
**Meaning:** Policy exemptions skipping paths, processes, or hosts from scanning or blocking, necessary for performance but exploitable.
**Usage:** "An over-broad sensor exclusion is where the attacker chose to drop the payload."
**Related:** suppression, policy tuning, blind spot
**Plain:** Settings that tell security software to skip certain folders, programs or devices when scanning or blocking. They help performance, but attackers can abuse them.
**Simple:** Guards skip checking the kitchen to save time. A thief learns this and hides stolen goods in the kitchen.

### Sensor policy (agent policy)
**Meaning:** Centrally managed per-group settings defining which telemetry, detections, and prevention actions a sensor applies.
**Usage:** "Sensor policy pushes by asset group; servers get prevention, labs get detect-only."
**Related:** prevention mode, exclusions, deployment rings
**Plain:** Settings managed from one central place for each group of devices, deciding which records a sensor collects, which alerts it uses, and what it blocks.
**Simple:** Head office sends one rulebook to all cashiers and a stricter one to the vault staff.

### antivirus (AV)
**Meaning:** Security software that scans files and memory to detect and remove malware, traditionally by matching known signatures and increasingly with heuristics and behavior monitoring. It is a baseline control, often complemented by EDR.
**Usage:** "AV flagged the dropper but missed the payload it pulled into memory."
**Related:** Endpoint Detection and Response (EDR), byte pattern signature, AMSI (Antimalware Scan Interface)
**Plain:** A program that checks a computer for known harmful software and removes it.
**Simple:** Like a bouncer with a list of known troublemakers checking everyone at the door.

### audit policy (Advanced Audit Policy)
**Meaning:** Windows settings, usually set by Group Policy, that decide which security events the system records, such as logons, process creation, privilege use or object access. Without the right subcategories enabled, key detection events never get logged.
**Usage:** "Process creation auditing is off in the audit policy, so there are no 4688 events at all."
**Related:** Event ID 4624 / 4625 (logon success / failure), event logging, Group Policy
**Plain:** Settings in Windows that choose which security activities, like logins or programs starting, get written to the security record.
**Simple:** Deciding which doors the security cameras point at; anything outside view is never recorded.

### Event ID 4624 / 4625 (logon success / failure)
**Meaning:** Windows Security log events recording successful (4624) and failed (4625) logons, including account, source address, logon type such as interactive, network or remote desktop, and failure reason. They underpin brute-force and lateral-movement detection.
**Usage:** "Filter 4624 for logon type 10 to see who came in over RDP."
**Related:** audit policy (Advanced Audit Policy), brute-force detection (failed login threshold), lateral movement
**Plain:** Two standard Windows record entries: one written every time someone signs in successfully, one every time a sign-in fails.
**Simple:** Like a building's door log noting every badge that worked and every badge that was refused.

### PowerShell logging (script block logging, module logging, transcription)
**Meaning:** The set of PowerShell audit features: module logging (Event ID 4103) records pipeline execution, script block logging (Event ID 4104) records the code blocks actually run, including decoded or dynamically built code, and transcription saves session input and output to files.
**Usage:** "Turn on script block logging everywhere; the attacker's decoded payload showed up in 4104."
**Related:** PowerShell script-block events, AMSI (Antimalware Scan Interface), audit policy (Advanced Audit Policy)
**Plain:** Settings that make Windows record what PowerShell, a powerful built-in command tool, actually ran, so investigators can see an attacker's commands.
**Simple:** Like recording every phone call made from the office's most powerful phone.

### EPP (endpoint protection platform)
**Meaning:** Preventive security software on laptops and servers that combines antivirus, exploit prevention, firewall and device control to stop threats before they run. It is often bundled with EDR, which focuses on detection, investigation and response after the fact.
**Usage:** "The EPP blocked the dropper, but we still need EDR telemetry to see how it got there."
**Related:** antivirus (AV), Endpoint Detection and Response (EDR), NGAV (next-generation antivirus), Endpoint sensor (agent)
**Plain:** Security software on each computer that tries to stop bad programs from running at all. It is the prevention layer, while other tools investigate what slipped through.
**Simple:** A bouncer at the door who turns away known troublemakers before they get inside the club.

### Event ID 1102 (audit log cleared)
**Meaning:** The Windows Security log event recorded when the security audit log is cleared. Because attackers clear logs to hide their tracks, it is a high-value alert, especially outside planned maintenance.
**Usage:** "We got a 1102 on the file server at 3 a.m.; nobody on the ops team cleared that log."
**Related:** Log clearing (event log tampering), Windows Event Logs, Anti-forensics, Event ID 4624 / 4625 (logon success / failure)
**Plain:** A Windows record that says someone wiped the security history on a computer. Attackers often do this to hide what they did, so it is a warning sign.
**Simple:** A shop's camera footage suddenly erased overnight; the erase itself tells you something suspicious happened.

### Event ID 4688 (process creation)
**Meaning:** The native Windows Security event logged each time a new process starts, including parent process and, if enabled by policy, the full command line. It is a core source for detecting malicious execution when Sysmon is not deployed.
**Usage:** "Turn on command-line auditing so 4688 shows the full PowerShell arguments, not just the executable."
**Related:** Sysmon Event ID 1 (ProcessCreate), Windows Event Logs, Process tree (process lineage), Endpoint telemetry
**Plain:** A Windows record written every time a program starts, showing which program launched it and, if switched on, the exact instructions it was given.
**Simple:** A guest book at the door noting who came in, who brought them, and what they said they came for.

### Event ID 4769 (Kerberos service ticket request)
**Meaning:** The domain controller event logged when a Kerberos service ticket is requested. Bursts of requests for many services, or requests using weak RC4 encryption, are classic signs of Kerberoasting.
**Usage:** "Alert on one account pulling 4769s for fifty SPNs with RC4 in a minute; that's Kerberoasting."
**Related:** Kerberoasting, Kerberos, Windows Event Logs, golden ticket
**Plain:** A record made on the main login server whenever someone asks for a pass to use a network service. Unusual bursts can reveal password-cracking attempts.
**Simple:** A front desk logging every request for a room key; one guest asking for fifty keys at once is suspicious.

### Event ID 7045 (service installed)
**Meaning:** The Windows System log event recorded when a new service is installed. Attackers create services for persistence and remote execution, so unexpected 7045 events, especially with random names or odd paths, are strong indicators.
**Usage:** "Every PsExec run leaves a 7045 for PSEXESVC, so hunt for that on hosts nobody admins."
**Related:** scheduled task, lateral movement via SMB, Windows Event Logs, persistence hunting
**Plain:** A Windows record made when a new background program is set up to run automatically. Attackers often do this to keep their access, so surprise entries matter.
**Simple:** Finding a new name added to the staff roster that no manager remembers hiring.

### HIDS (host-based intrusion detection system)
**Meaning:** Software on an individual host that watches files, logs, processes and configuration for signs of intrusion, often with file integrity monitoring and rule-based log analysis. OSSEC and Wazuh are well-known open-source examples.
**Usage:** "The HIDS flagged a changed sshd_config on the bastion within a minute of the edit."
**Related:** IDS (Intrusion Detection System), Endpoint Detection and Response (EDR), Log source
**Plain:** A watchdog program installed on one computer that looks for signs of a break-in, such as changed system files or strange log entries.
**Simple:** A burglar alarm fitted inside one house, sensing doors and drawers opened that shouldn't be.

### logon type (Windows logon types)
**Meaning:** A numeric field in Windows logon events (4624/4625) that says how a session was created, for example 2 interactive, 3 network, 4 batch, 5 service, 10 remote interactive (RDP). It separates normal access patterns from lateral movement.
**Usage:** "Type 10 logons to the payroll server from a workstation subnet? Nobody should be RDPing there."
**Related:** Event ID 4624 / 4625 (logon success / failure), lateral movement via RDP, Windows Event Logs, Kerberos
**Plain:** A number in Windows login records that tells how someone signed in: at the keyboard, over the network, as a background task, or by remote desktop.
**Simple:** A visitor log noting whether each person walked in, phoned in, or came through the delivery door.

### NGAV (next-generation antivirus)
**Meaning:** Antivirus that adds machine-learning models, behaviour monitoring and exploit prevention on top of signature matching, so it can block unknown or fileless malware. The term is mostly marketing for modern EPP engines.
**Usage:** "NGAV caught the new loader on behaviour alone; no signature existed for it yet."
**Related:** antivirus (AV), EPP (endpoint protection platform), Signature-based detection, machine learning (ML)
**Plain:** Modern virus protection that looks at how a program behaves, not just a list of known viruses, so it can stop brand-new threats.
**Simple:** A guard who stops anyone acting shifty, not only people whose faces are on the wanted posters.

### osquery
**Meaning:** An open-source agent that exposes operating system state, such as processes, users, open ports and installed software, as SQL tables. Teams query whole fleets with it for inventory, compliance checks and threat hunting.
**Usage:** "Run an osquery against the fleet: select hosts where that browser extension ID shows up."
**Related:** Endpoint telemetry, Threat hunting, Endpoint sensor (agent), Velociraptor
**Plain:** A free tool that lets you ask questions about many computers at once, like searching a spreadsheet, such as which machines run a certain program.
**Simple:** Asking every house on a street, in one message, "who has a red car?" and getting a list back.

### Windows Event Forwarding (WEF)
**Meaning:** A built-in Windows feature that pushes selected event logs from many machines to a central collector using subscriptions and Windows Remote Management, without installing a third-party agent. It is a common low-cost way to feed a SIEM.
**Usage:** "We use WEF subscriptions to pull 4688 and 4769 into a collector, then ship that to the SIEM."
**Related:** Windows Event Logs, Log source, Security Information and Event Management (SIEM), Ingestion
**Plain:** A free Windows feature that sends chosen activity records from many computers to one central computer, so they can be reviewed in one place.
**Simple:** Every branch office mailing a copy of its visitor log to head office each day.

### Event ID 4720 (user account created)
**Meaning:** The Windows Security event logged when a local or domain user account is created. Unexpected creations, especially followed by group membership changes, can indicate attacker persistence.
**Usage:** "A 4720 for 'svc_backup2' followed by a Domain Admins add is not a normal Tuesday."
**Related:** Windows Event Logs, persistence hunting, Event ID 4624 / 4625 (logon success / failure), Identity provider (IdP)
**Plain:** A Windows record made when a new user account is created. A surprise new account can mean an attacker made themselves a way back in.
**Simple:** Discovering a spare key to your office was cut, and nobody remembers ordering it.

### Falco
**Meaning:** An open-source runtime security tool for containers, Kubernetes and Linux hosts that watches system calls, usually via eBPF, and fires alerts when rules match suspicious behaviour such as a shell spawning inside a container.
**Usage:** "Falco fired 'Terminal shell in container' on the payments pod, so someone exec'd in."
**Related:** eBPF (Extended Berkeley Packet Filter), Container runtime telemetry, seccomp, Detection rule (analytic)
**Plain:** A free tool that watches what programs inside containers are doing and raises an alert when something looks wrong, like someone opening a command window.
**Simple:** A motion sensor inside a sealed shipping container that alerts you if anyone opens a box.

### Event ID 4672 (special privileges assigned to new logon)
**Meaning:** A Windows Security event written when a logon receives sensitive privileges such as SeDebugPrivilege, which in practice marks administrator-level sessions. It is noisy for SYSTEM, so it is usually joined with 4624 by logon ID.
**Usage:** "Join 4672 to 4624 on the logon ID and list admin sessions outside the jump hosts."
**Related:** Event ID 4624 / 4625 (logon success / failure), logon type (Windows logon types), lateral movement detection
**Plain:** A Windows log entry that shows someone signed in with powerful rights.
**Simple:** The guest book gets a gold star next to every visitor who was handed a master key.

### Event ID 4648 (logon with explicit credentials)
**Meaning:** A Windows Security event logged when a process signs in with credentials typed or supplied separately from the current user, as runas or some scheduled tasks do. It is recorded on the source machine and names the target server, which helps trace lateral movement.
**Usage:** "4648 on the workstation shows it used another account against the file server."
**Related:** Event ID 4624 / 4625 (logon success / failure), lateral movement detection, run as administrator
**Plain:** A log entry showing that a program signed in as someone other than the current user.
**Simple:** You are logged as entering with your own badge, then opening a room with a colleague's.

### Event ID 4698 (scheduled task created)
**Meaning:** A Windows Security event recording a new scheduled task, including its full XML with the command and trigger. It needs the auditing of other object access events enabled, and is a standard source for persistence detection.
**Usage:** "The 4698 XML shows the task runs a script from a temp folder every ten minutes."
**Related:** scheduled task, Scheduled-task artefacts, audit policy (Advanced Audit Policy), persistence hunting
**Plain:** A log entry written when someone sets up a program to run automatically at certain times.
**Simple:** The building log notes that someone booked a nightly visit, with the exact hour and room.

### Event ID 4728 / 4732 (member added to security group)
**Meaning:** Windows Security events for adding a member to a security-enabled global group (4728) or local group (4732); 4756 covers universal groups. Additions to privileged groups such as Domain Admins deserve an immediate alert.
**Usage:** "Alert on 4728 for Domain Admins at any hour, that group changes twice a year."
**Related:** Event ID 4720 (user account created), lateral movement detection, ITDR (Identity Threat Detection and Response)
**Plain:** Log entries that show someone was added to a group with certain rights.
**Simple:** A new name appears on the list of people allowed into the vault.

### Event ID 4740 (account locked out)
**Meaning:** A Windows Security event logged when an account is locked after too many failed logons. It includes the caller computer name, which leads to either an attack source or a device with an old saved password.
**Usage:** "The 4740 caller is the user's old tablet, so this is a stale password and not an attack."
**Related:** brute-force detection (failed login threshold), password spraying detection, Event ID 4624 / 4625 (logon success / failure)
**Plain:** A log entry written when an account is blocked after too many wrong passwords.
**Simple:** The cash machine keeps your card after three wrong PINs, and prints which machine it was.

### Event ID 4768 / 4771 (Kerberos TGT request / pre-authentication failure)
**Meaning:** Domain controller events for a requested ticket-granting ticket (4768) and a failed Kerberos pre-authentication (4771), often a wrong password. Requests without pre-authentication or with weak encryption hint at AS-REP roasting.
**Usage:** "Many accounts with one 4771 each from the same address looks like spraying over Kerberos."
**Related:** Event ID 4769 (Kerberos service ticket request), AS-REP roasting, password spraying detection, Kerberos
**Plain:** Log entries from the central login server: someone asked for a login ticket, or failed the first check.
**Simple:** The ticket booth notes each day pass it sells, and each person who showed the wrong ID.

### Event ID 4776 (NTLM credential validation)
**Meaning:** A Windows Security event logged when a computer validates credentials with NTLM, on the domain controller for domain accounts. It shows the account and source workstation name, and is a good way to find remaining NTLM use.
**Usage:** "List 4776 sources for a month before we switch NTLM off, something old will still depend on it."
**Related:** NTLM (NT LAN Manager), NTLM relay, Event ID 4768 / 4771, pass-the-hash
**Plain:** A log entry showing that the older Windows login method was used to check a password.
**Simple:** A tally of customers still paying by cheque, before the shop stops accepting them.

### Event ID 5140 / 5145 (network share access)
**Meaning:** Windows Security events for file sharing: 5140 records access to a share, 5145 checks each file or folder requested inside it. 5145 is very high volume, but reveals remote tool copies and named pipe access through IPC$.
**Usage:** "5145 is too loud for every server, enable it on the file servers and filter for ADMIN$."
**Related:** lateral movement via SMB, Named-pipe events, PsExec (remote service execution), audit policy (Advanced Audit Policy)
**Plain:** Log entries that show who opened a shared folder over the network, and which files they asked for.
**Simple:** The library records who entered the reading room, and separately every single book they touched.

### SACL auditing (System Access Control List, Event ID 4663)
**Meaning:** Marking chosen files, registry keys or directory objects with a system access control list so Windows logs access attempts, typically as Event ID 4663. Applied narrowly it gives precise alerts; applied broadly it floods the log.
**Usage:** "Put a SACL on that one credentials file and alert on any 4663 for it."
**Related:** audit policy (Advanced Audit Policy), honeytoken, Canary / honey detection, file integrity monitoring (FIM)
**Plain:** Telling Windows to write a log entry whenever someone touches particular files.
**Simple:** Dusting one drawer handle with dye, so whoever opens it leaves a mark.

### Sysmon Event ID 12 / 13 / 14 (RegistryEvent)
**Meaning:** Sysmon events for registry changes: 12 for keys and values created or deleted, 13 for values set, 14 for renames. They are central for spotting persistence and disabled security settings, and need tight filters.
**Usage:** "Sysmon 13 caught the value that switched off the security product."
**Related:** Registry-set event, Run key (registry persistence), Sysmon configuration, COM hijacking
**Plain:** Log entries showing that Windows settings were added, changed, renamed or removed.
**Simple:** A change log for the building's control panel: who added, turned or relabelled a switch.

### Sysmon Event ID 15 (FileCreateStreamHash)
**Meaning:** A Sysmon event recording the creation of a named alternate data stream, including the Zone.Identifier mark that browsers attach to downloads. It helps to show where a file came from and to find data hidden in streams.
**Usage:** "Event 15 has the Zone.Identifier with the download address, so we know the source site."
**Related:** alternate data stream (ADS), Mark of the Web (MOTW), Sysmon Event ID 11 (FileCreate)
**Plain:** A log entry for hidden notes attached to files, such as the note that a file was downloaded.
**Simple:** The courier slip stuck to the bottom of the box, still showing the sender.

### Sysmon Event ID 17 / 18 (PipeEvent)
**Meaning:** Sysmon events for named pipes: 17 when a pipe is created, 18 when a process connects to one. Attack frameworks and remote execution tools often use recognisable pipe names, though these can be changed.
**Usage:** "The pipe name in event 17 matches the default of a known C2 framework."
**Related:** Named-pipe events, named pipe impersonation, C2 framework, PsExec (remote service execution)
**Plain:** Log entries about private channels programs open to talk to each other.
**Simple:** Noticing which walkie-talkie channel was opened, and who tuned in.

### Sysmon Event ID 19 / 20 / 21 (WmiEvent)
**Meaning:** Sysmon events recording the three parts of a WMI subscription: the filter (19), the consumer (20) and the binding between them (21). New permanent subscriptions are rare on most machines, so these events make strong alerts.
**Usage:** "Event 21 bound a consumer that runs a script, and no management tool of ours does that."
**Related:** WMI event subscription (permanent WMI subscription), WMI activity telemetry, WMI repository artefacts
**Plain:** Log entries that show someone set up a rule for running something when an event happens in Windows.
**Simple:** Records of a trap being built: the tripwire, the falling weight, and the string between them.

### Sysmon Event ID 23 / 26 (FileDelete)
**Meaning:** Sysmon events for deleted files. Event 23 also saves a copy of the deleted file in a protected archive folder, while 26 only logs the deletion. The archive can fill disks if filters are loose.
**Usage:** "They deleted the dropper, but event 23 archived it, so we still have the sample."
**Related:** Deleted-file recovery, Sysmon Event ID 11 (FileCreate), artifact removal, Sysmon configuration
**Plain:** Log entries for deleted files. One variant also keeps a copy of what was deleted.
**Simple:** A paper shredder that secretly photocopies each page first.

### Sysmon Event ID 25 (ProcessTampering)
**Meaning:** A Sysmon event raised when a process image is changed in a way typical of hiding techniques such as process hollowing or herpaderping. Some legitimate software, including browsers, can trigger it, so the image needs checking.
**Usage:** "Event 25 on a system process with an odd parent, that points to hollowing."
**Related:** process hollowing, Process injection evidence, In-memory scanning (EDR memory scan)
**Plain:** A log entry warning that a running program was swapped for something else while keeping its name.
**Simple:** The guard's uniform and badge are right, but the person inside has changed.

### CrowdStrike Falcon
**Meaning:** A cloud-managed endpoint security platform with a lightweight sensor for detection, response and prevention, extended with identity, cloud and log modules. A faulty content update in July 2024 crashed about 8.5 million Windows machines, which made staged rollouts of security content a common demand.
**Usage:** "Contain the host in Falcon first, then open a remote session for triage."
**Related:** Endpoint Detection and Response (EDR), XDR (extended detection and response), Host isolation (endpoint isolation), BSOD (blue screen of death, stop error)
**Plain:** A widely used security product for company computers, managed through the cloud. One faulty update caused a worldwide outage in 2024.
**Simple:** A security firm guards thousands of buildings, and one wrong memo locks everybody out on the same morning.

### Microsoft Defender XDR (formerly Microsoft 365 Defender)
**Meaning:** Microsoft's suite that combines signals from Defender for Endpoint, Office 365, Identity and Cloud Apps into shared incidents in one portal. Analysts search the raw events with KQL in advanced hunting.
**Usage:** "The phishing mail, the sign-in and the laptop alert are already one incident in Defender XDR."
**Related:** XDR (extended detection and response), Microsoft Sentinel, Endpoint Detection and Response (EDR)
**Plain:** A Microsoft product that joins warnings from email, accounts and computers into one story.
**Simple:** One detective gets the postal, door and camera reports, instead of three who never talk.

### Wazuh
**Meaning:** An open source security platform with agents and a central server that combines log analysis, file integrity monitoring, vulnerability detection and SIEM-style dashboards. It costs no licence fee, but needs people to run and tune it.
**Usage:** "For the small site we run Wazuh: agents on every host, rules tuned to our own log sources."
**Related:** HIDS (host-based intrusion detection system), Security Information and Event Management (SIEM), file integrity monitoring (FIM), osquery
**Plain:** Free security software that watches many computers and collects their warnings in one place.
**Simple:** A donated alarm system: the equipment is free, the night watch is still yours to staff.

### Tetragon
**Meaning:** An eBPF-based runtime security tool from the Cilium project that observes process, file and network activity in the Linux kernel and can also enforce policy there, for example by killing a process. It adds Kubernetes context such as pod and namespace.
**Usage:** "Tetragon shows which pod opened the connection and can kill the process before it finishes."
**Related:** eBPF-based telemetry, Falco, Container runtime telemetry, Kubernetes
**Plain:** A tool that watches programs from deep inside a Linux system and can stop forbidden actions immediately.
**Simple:** A referee standing on the pitch who can stop play, not a reporter in the stands.

### file integrity monitoring (FIM)
**Meaning:** Recording a trusted baseline of important files, usually by hash, and alerting when their content, owner or permissions change. PCI DSS expects such change detection. Without filtering of planned updates it quickly becomes noise.
**Usage:** "FIM flagged a new PHP file in the web root with no deployment that day."
**Related:** web shell (webshell), Baseline, HIDS (host-based intrusion detection system), Hash verification (forensic)
**Plain:** A system remembers what important files looked like and warns when one changes.
**Simple:** Photographing your desk every evening and comparing it with the photo each morning.

### endpoint device (workstation, server, phone)
**Meaning:** Any laptop, server, phone or virtual machine that runs software and can be attacked. Security teams track each one's owner, role and protection status, because an unknown or unprotected device is a blind spot.
**Usage:** "That IP isn't in the inventory, find out which endpoint it is before we do anything."
**Related:** telemetry (security telemetry), sensor deployment (agent rollout), device group (sensor grouping)
**Plain:** A computer or phone at the end of the network that people or services use, and that needs protection.
**Simple:** Every door and window of a building. Guards need a list of them all, or one stays unwatched.

### telemetry (security telemetry)
**Meaning:** The stream of recorded activity that systems send to security tools: process starts, logins, network connections, file and registry changes. Detections and investigations can only see what telemetry was collected and kept.
**Usage:** "We can't tell what ran there, there's no process telemetry from that server."
**Related:** endpoint device (workstation, server, phone), late-arriving events (ingestion delay), DeTT&CT
**Plain:** The running record computers send out about what they are doing, which security people search for signs of trouble.
**Simple:** A flight recorder that keeps logging while you fly. After an incident you can only read what it was set to record.

### workstation vs server telemetry
**Meaning:** The difference in what normal looks like and what to collect on each machine type. Workstations are noisy with browsers, documents and users, while servers are more predictable, so a new process or an interactive login on a server stands out more.
**Usage:** "Split the rule: PowerShell is routine on admin laptops but odd on the database server."
**Related:** telemetry (security telemetry), device group (sensor grouping), base rate fallacy (rare attacks)
**Plain:** Personal computers and servers behave differently, so the same activity can be normal on one and suspicious on the other.
**Simple:** Footsteps in a busy shopping street mean nothing. Footsteps in a locked server room at night do.

### process (running process)
**Meaning:** One running instance of a program, with its own ID, user, command line and parent. Analysts read these details to decide whether it is legitimate: the right path, signed, started by the expected program and doing expected things.
**Usage:** "The process is a signed Windows binary, but look at its command line and who launched it."
**Related:** parent and child process, PID (process ID, process GUID), system process (svchost.exe, lsass.exe)
**Plain:** A program while it is running. Security staff check who started it and what it was told to do.
**Simple:** A worker in the building: you check their badge, who let them in and what they are carrying.

### PID (process ID, process GUID)
**Meaning:** The number the operating system gives a running process. PIDs get reused, so tools such as Sysmon add a process GUID that stays unique, which lets investigators join the right network, file and child events to one run.
**Usage:** "Filter on the process GUID, not the PID, that number was reused after the reboot."
**Related:** process (running process), parent and child process, logon ID (Logon GUID)
**Plain:** A ticket number for a running program. Numbers get handed out again, so a longer unique one is also kept.
**Simple:** A queue ticket number repeats every day. Add the date and time, and you know exactly which customer it was.

### parent and child process
**Meaning:** The process that started another and the one it started. These chains are among the strongest clues, because a document reader or web server launching a shell is rarely normal, even though each program is legitimate.
**Usage:** "Outlook is the parent of that script host, so the chain started with an email."
**Related:** process (running process), PID (process ID, process GUID), Event ID 4688 vs Sysmon Event ID 1
**Plain:** Programs can start other programs. Knowing who started whom shows how something suspicious began.
**Simple:** A family tree for programs. A calculator that suddenly has a command line as its child raises eyebrows.

### system process (svchost.exe, lsass.exe)
**Meaning:** A core Windows process with a fixed expected path, parent and account. lsass.exe handles logins and holds secrets, and svchost.exe hosts services. Attackers imitate or target them, so deviations from the normal pattern matter.
**Usage:** "That svchost has no services.exe parent and runs from the user profile, it's fake."
**Related:** masquerading process name (svch0st), credential dumping, process injection
**Plain:** Built-in programs Windows needs to run. Malware likes to pretend to be them or to attack them.
**Simple:** The building's own caretakers. Everyone is used to them, which is why an impostor borrows their overalls.

### masquerading process name (svch0st)
**Meaning:** Malware using a file or process name that resembles a trusted one, such as a zero in place of a letter, or the real name in the wrong folder. Checking path, signature and parent exposes it.
**Usage:** "Read it again, that's svch0st with a zero, running out of the downloads folder."
**Related:** system process (svchost.exe, lsass.exe), defense evasion, wildcard matching (contains, startswith)
**Plain:** A harmful program named to look like a normal system file, so people skim past it.
**Simple:** A fake banknote with one letter misspelled. At a glance it passes, on a close look it doesn't.

### kernel (kernel-level visibility)
**Meaning:** The core of the operating system, where security sensors can observe process, file and driver activity that ordinary programs can't easily hide. On Linux, sensors increasingly use eBPF for this. A faulty kernel component can crash the whole machine.
**Usage:** "The sensor gets process events from the kernel, so renaming the tool won't hide the launch."
**Related:** API hooking (userland hooks), BYOVD (bring your own vulnerable driver), rootkit
**Plain:** The innermost part of the computer's software. Security tools that watch from there see much more.
**Simple:** Watching from the control room where every door signal arrives, not from one hallway.

### API hooking (userland hooks)
**Meaning:** A sensor placing its own code in front of system library functions inside each process to see calls such as memory writes. It gives rich detail, but the hooks live in the watched process, so malware can try to remove or avoid them.
**Usage:** "The userland hooks were overwritten, which is why we only have the kernel events."
**Related:** kernel (kernel-level visibility), process injection, EDR evasion (EDR killer)
**Plain:** Security software listens in when a program asks the system to do something. Clever malware may try to unplug that listener.
**Simple:** A microphone inside the room hears every word, but whoever is in the room can also find it and cover it.

### Windows Security log
**Meaning:** The Windows event log that records logons, privilege use, account and group changes and other audited actions. What appears depends on the audit policy, and it can fill up and overwrite itself, so forward it centrally.
**Usage:** "The Security log only goes back a few hours, check what the SIEM collected."
**Related:** Event ID 4634 / 4647 (logoff), failure sub status code (0xC000006A), logon ID (Logon GUID)
**Plain:** Windows' record of who logged in and who changed accounts or rights.
**Simple:** The sign-in book at reception. It only records what the receptionist was told to write down, and old pages get thrown out.

### Event ID 4634 / 4647 (logoff)
**Meaning:** Windows Security events for the end of a session: 4647 when a user starts a logoff and 4634 when a logon session is destroyed. Pairing them with logon events by logon ID estimates how long access lasted, though some are missing.
**Usage:** "There's no 4647, only a 4634, so this may have been a network session closing."
**Related:** logon ID (Logon GUID), Windows Security log, Event ID 21 / 1149 (RDP session events)
**Plain:** Entries that note when someone's login to a Windows computer ended.
**Simple:** The "time out" column in a visitor book, which people sometimes forget to fill in.

### Event ID 4688 vs Sysmon Event ID 1
**Meaning:** Both record a new process. 4688 is built into Windows and needs auditing enabled, plus a setting to include command lines. Sysmon Event ID 1 needs Sysmon installed or turned on, and adds file hashes, the parent command line and a process GUID.
**Usage:** "Without Sysmon we only have 4688, so no hashes, and check that command line logging is on."
**Related:** parent and child process, PID (process ID, process GUID), SwiftOnSecurity Sysmon config (sysmon-modular)
**Plain:** Two ways of noting that a program started. The standard one is basic, and Sysmon, a free Microsoft tool you have to switch on, records more detail.
**Simple:** A basic receipt shows that you bought something. An itemized one shows exactly what, who served you and when.

### Event ID 4657 (registry value modified)
**Meaning:** A Windows Security event logged when a registry value is changed. It appears only when registry auditing is enabled and the key has an audit entry set, so many teams use Sysmon registry events for the common persistence keys.
**Usage:** "No 4657 doesn't mean nothing changed, that key may not be audited at all."
**Related:** persistence, Windows Security log, SwiftOnSecurity Sysmon config (sysmon-modular)
**Plain:** A Windows log entry saying a system setting was changed, recorded only for settings you chose to watch.
**Simple:** A seal on selected cupboards. It tells you when one was opened, but only on the cupboards you sealed.

### Event ID 4670 / 4719 (permissions or audit policy changed)
**Meaning:** 4670 records that permissions on an object were changed, and 4719 that the system audit policy was changed. An unplanned 4719 that turns auditing off is an attempt to stop evidence being recorded and deserves quick review.
**Usage:** "A 4719 removed process auditing on that server outside any change window."
**Related:** security tool disabled alert, defense evasion, Windows Security log
**Plain:** Log entries saying someone changed who may access something, or changed what Windows writes down.
**Simple:** A note that someone changed a room's lock rules, or told the security camera to stop recording.

### Event ID 4724 / 4723 (password reset and change)
**Meaning:** 4723 records an attempt to change an account's own password, which needs the old one. 4724 records an attempt to reset a password, typically by an administrator. Unexpected resets of privileged or service accounts need investigation.
**Usage:** "A 4724 against the backup admin at three in the morning, who did that?"
**Related:** account takeover (ATO), password reset vs session revocation, Windows Security log
**Plain:** Log entries showing whether someone changed their own password or somebody else reset it for them.
**Simple:** Changing your own locker code versus the caretaker overriding it. The second deserves the question "who asked?"

### Event ID 5136 (directory object modified)
**Meaning:** A domain controller event showing an attribute of an Active Directory object being changed, with old or new values. It needs directory change auditing and helps catch edits to group policies, permissions and account settings.
**Usage:** "5136 shows someone added a service principal name to an admin account yesterday."
**Related:** Event ID 4662 (directory service access), privilege escalation, Microsoft Defender for Identity (MDI)
**Plain:** An entry on the company's login server saying that details of a user, group or computer were altered.
**Simple:** The personnel office noting every edit to a staff file, including which line was rewritten.

### Event ID 4662 (directory service access)
**Meaning:** An event logged when an operation is performed on a directory object that is audited. It is used to spot DCSync by looking for replication rights being used by an account that is not a domain controller.
**Usage:** "Filter 4662 for the replication permission GUIDs and drop the real domain controller accounts."
**Related:** DCSync, Event ID 5136 (directory object modified), Windows Security log
**Plain:** A record that someone accessed the company directory in a particular way, useful for catching theft of all passwords.
**Simple:** The archive notes who requested a full copy of the files. Fine for a branch office, alarming for an intern.

### Event ID 21 / 1149 (RDP session events)
**Meaning:** Events from the Terminal Services logs on the target machine. 1149 shows that a remote desktop connection passed the authentication stage, and 21 that a session logon succeeded. Both give the user and usually the source address.
**Usage:** "Event 21 shows a session from an internal server that nobody should be remoting from."
**Related:** RDP attack (exposed Remote Desktop), RDP bitmap cache, Event ID 4634 / 4647 (logoff)
**Plain:** Windows entries that show someone connected to the computer from elsewhere and logged in.
**Simple:** A gate log showing that a car was checked at the barrier, then that the driver actually entered the building.

### logon ID (Logon GUID)
**Meaning:** A value Windows assigns to a logon session and stamps on related events, so actions can be tied to one login. The logon ID is meaningful on one machine until reboot, while the logon GUID can help link events across computers.
**Usage:** "Take the logon ID from the 4624 and pull every event that carries it."
**Related:** Windows Security log, PID (process ID, process GUID), Event ID 4634 / 4647 (logoff)
**Plain:** A tag attached to everything done during one login, so investigators can group it together.
**Simple:** The number on your wristband that appears on every drink you order that evening.

### SID (security identifier)
**Meaning:** The unique value Windows uses for a user, group or computer. It stays the same when the account is renamed, and logs sometimes show only the SID. Well-known ones identify built-in accounts and groups.
**Usage:** "The log shows a bare SID that no longer resolves, so that account was probably deleted."
**Related:** logon ID (Logon GUID), Windows Security log, account compromise investigation
**Plain:** A permanent ID code for each Windows account, which doesn't change when the name does.
**Simple:** Your national ID number stays yours even if you change your last name.

### failure sub status code (0xC000006A)
**Meaning:** The code in a failed Windows logon event that gives the reason. 0xC000006A means the user name exists but the password is wrong, while 0xC0000064 means no such user. The mix helps tell guessing from a stale saved password.
**Usage:** "All the failures are 0xC000006A on one account, probably a phone with the old password."
**Related:** brute force attack, Windows Security log, credential stuffing
**Plain:** A code in the log that says why a login was refused, such as a wrong password or a name that doesn't exist.
**Simple:** A returned letter stamped "no such person" tells you something different from "signature didn't match".

### Sysmon for Linux
**Meaning:** Microsoft's open source port of Sysmon that records process, network and file events on Linux into the system log, using eBPF. It is configured with rules similar to the Windows version, with fewer event types.
**Usage:** "We rolled out Sysmon for Linux so the web hosts report process creation like our Windows boxes do."
**Related:** Syscall monitoring (execve events), Linux syslog files (/var/log), SwiftOnSecurity Sysmon config (sysmon-modular)
**Plain:** A free Microsoft tool that keeps a detailed diary of what happens on a Linux computer.
**Simple:** Adding a dashboard camera to a car that before only counted the miles.

### SwiftOnSecurity Sysmon config (sysmon-modular)
**Meaning:** Two popular community starting points for Sysmon: a single commented configuration file known as SwiftOnSecurity's, and sysmon-modular, which builds a configuration from separate modules. Both need tuning to your own noise.
**Usage:** "Start from sysmon-modular and drop the modules that drown us in events."
**Related:** Event ID 4688 vs Sysmon Event ID 1, Sysmon for Linux, telemetry (security telemetry)
**Plain:** Ready-made settings that tell the Sysmon logging tool what to record and what to ignore.
**Simple:** A preset on a camera: a good first setting that you still adjust for your own lighting.

### Linux syslog files (/var/log)
**Meaning:** Text logs that a syslog service writes, usually under /var/log, such as authentication and system messages. Names differ between distributions, rotated copies matter for older events, and an attacker with root can edit them, so forward them off the host.
**Usage:** "Grab the auth log and its rotated files before they age out."
**Related:** journald (journalctl), ausearch (aureport), Linux forensics
**Plain:** The folder where a Linux computer writes down what happened, including who logged in.
**Simple:** A stack of notebooks in one drawer, with full ones moved to the back and the oldest thrown away.

### journald (journalctl)
**Meaning:** The systemd logging service, which stores structured, binary logs, and journalctl, the command that queries them by unit, time or user. On some systems the journal is kept only in memory, so a reboot loses it.
**Usage:** "Run journalctl for the SSH unit around that time, and check the journal is persistent."
**Related:** Linux syslog files (/var/log), Linux forensics, ext4 journal
**Plain:** A Linux service that collects messages from programs, with a command for searching them.
**Simple:** A searchable digital diary. Depending on the settings, it may be wiped every time the computer restarts.

### ausearch (aureport)
**Meaning:** Commands for the Linux Audit system: ausearch finds specific records by user, key, time or event type, and aureport prints summaries. They only show what audit rules were set to record before the event.
**Usage:** "Use ausearch with our key for the passwd file and see who touched it."
**Related:** Syscall monitoring (execve events), Linux syslog files (/var/log), SELinux denial (AppArmor denied log)
**Plain:** Two tools for looking through Linux's detailed security records, one to search and one to summarize.
**Simple:** One asks the archivist for a specific file, the other asks for the monthly totals.

### Syscall monitoring (execve events)
**Meaning:** Recording requests programs make to the Linux kernel, such as execve for starting a program, with auditd or eBPF sensors. It shows what actually ran and with which arguments, even when shell history was wiped.
**Usage:** "The history file is empty, but the execve events show every command."
**Related:** ausearch (aureport), Sysmon for Linux, kernel (kernel-level visibility)
**Plain:** Watching each time a program asks the operating system to do something, especially to start another program.
**Simple:** The kitchen ticket printer keeps every order, even if the waiter throws away their own notepad.

### SELinux denial (AppArmor denied log)
**Meaning:** A log message saying the mandatory access control system blocked, or would have blocked, an action outside a program's policy. Most are misconfiguration, but a web service denied while reading password files or running shells deserves a look.
**Usage:** "There's an AVC denial for the web server trying to open an outbound connection, why would it?"
**Related:** Linux forensics, ausearch (aureport), container escape
**Plain:** A message that Linux stopped a program from doing something it isn't allowed to do. That can be a mistake or a sign of abuse.
**Simple:** A badge reader noting that the gardener's card was refused at the server room. Probably a wrong turn, worth a question.

### macOS telemetry (TCC and XProtect events)
**Meaning:** Security signals from Macs, including changes in privacy permissions managed by TCC (camera, disk access and similar) and malware blocks by the built-in XProtect. Collect them through an endpoint agent or the system's logs.
**Usage:** "An unknown app just got full disk access, check how that TCC permission was granted."
**Related:** macOS forensics, telemetry (security telemetry), infostealer (stealer malware)
**Plain:** Records from Apple computers about apps asking for private access and about blocked malware.
**Simple:** A note each time someone asks for the key to your diary, and each time the doorman turns away a known troublemaker.

### Microsoft Defender for Endpoint (MDE)
**Meaning:** Microsoft's endpoint detection and response product for Windows, macOS, Linux and mobile devices. It collects device activity, raises alerts and lets analysts hunt with queries, isolate machines and run live response.
**Usage:** "Isolate the device from MDE and start collecting an investigation package."
**Related:** live response session (remote shell in EDR), attack surface reduction rules (ASR rules), custom detection rule (Defender custom detection)
**Plain:** Microsoft's security software that watches computers for attacks and lets the security team act on them remotely.
**Simple:** A guard stationed in every office who reports to one desk and can lock a door on command.

### Microsoft Defender for Identity (MDI)
**Meaning:** A Microsoft service with sensors on domain controllers and other identity servers that detects attacks on Active Directory, such as replication abuse, ticket misuse and reconnaissance, and shows the accounts involved.
**Usage:** "MDI raised a DCSync alert with the source machine already named."
**Related:** DCSync, pass-the-ticket, Event ID 5136 (directory object modified)
**Plain:** Microsoft software that watches the company's login servers for signs that someone is stealing or misusing accounts.
**Simple:** A guard who sits at the key cabinet itself and notices odd requests for keys.

### SentinelOne
**Meaning:** A commercial endpoint security platform whose agent detects threats on the device and can respond automatically by killing processes, quarantining files or isolating the machine, with rollback of some changes on Windows.
**Usage:** "SentinelOne already killed the process, but we still need to find how it got there."
**Related:** quarantine (file quarantine), Microsoft Defender for Endpoint (MDE), Carbon Black
**Plain:** A security program for company computers that can stop suspicious software on its own.
**Simple:** A sprinkler system that reacts at once. Someone still has to find out what started the fire.

### Elastic Defend
**Meaning:** The endpoint protection integration in Elastic Security. Installed through Elastic Agent, it collects process, file and network events into Elasticsearch and can prevent malware and isolate hosts.
**Usage:** "Add Elastic Defend to that agent policy so we get process events from those servers."
**Related:** Elastic detection rules (elastic/detection-rules), sensor deployment (agent rollout), telemetry (security telemetry)
**Plain:** The part of the Elastic security product that sits on computers, records activity and blocks malware.
**Simple:** The sensors of a home alarm, feeding the same central panel where you read the history.

### Carbon Black
**Meaning:** A family of endpoint security products, now owned by Broadcom, known for continuously recording process, file, registry and network activity on each device. Analysts search that history, follow process trees and isolate hosts. It comes in cloud and self-hosted versions.
**Usage:** "The acquired company still runs Carbon Black, so get us access to that console before we scope the incident."
**Related:** Microsoft Defender for Endpoint (MDE), SentinelOne, Elastic Defend
**Plain:** Security software that keeps a running record of what happens on company computers, so a team can look back and see how an attack unfolded.
**Simple:** A security camera that records all the time. After a break-in you can rewind and watch every step, not just the moment the alarm rang.

### live response session (remote shell in EDR)
**Meaning:** A remote command session to a managed device through the EDR sensor, used to list processes, fetch files and run approved scripts, even while the device is isolated. Actions are logged and should be planned so evidence isn't altered.
**Usage:** "Open a live response session and pull that file before the user shuts the lid."
**Related:** Microsoft Defender for Endpoint (MDE), forensic soundness (repeatable method), Process memory dump
**Plain:** The security team types commands on a far-away computer through its security software to investigate it.
**Simple:** A doctor examining a patient by video link while the patient stays in quarantine at home.

### quarantine (file quarantine)
**Meaning:** Moving a malicious or suspicious file into a locked store where it can't run, while keeping it for analysis or restore. It handles that file only, so check what it already did and whether copies exist elsewhere.
**Usage:** "The file is quarantined, but it ran for ten minutes first, so keep investigating."
**Related:** VLAN quarantine (network access control, NAC), SentinelOne, encrypted evidence (password-protected archive)
**Plain:** Security software locks a dangerous file away so it can't do harm, without destroying it.
**Simple:** Putting a suspicious parcel in a sealed box: it can't hurt anyone, and experts can still look at it.

### device group (sensor grouping)
**Meaning:** A set of endpoints that receive the same protection policy, exclusions, update timing or access permissions, such as servers, executives or a pilot ring. Wrong membership can leave a machine with weaker settings than intended.
**Usage:** "That server landed in the default group, so it isn't getting the server policy."
**Related:** sensor deployment (agent rollout), sensor update outage (bad content update), allowlist (whitelist)
**Plain:** Computers sorted into bunches so each bunch can get suitable security settings.
**Simple:** A school sorts pupils into classes, and each class gets its own timetable.

### sensor deployment (agent rollout)
**Meaning:** Installing the security agent across all devices and keeping it updated, healthy and reporting. Compare the sensor list with asset inventory and directory data, because unprotected machines are where attackers work unseen.
**Usage:** "The rollout says complete, but the inventory shows thirty servers that never checked in."
**Related:** endpoint device (workstation, server, phone), device group (sensor grouping), EDR evasion (EDR killer)
**Plain:** Putting the security program onto every company computer and making sure it keeps working.
**Simple:** Fitting smoke detectors in every room, then checking that none are missing or have dead batteries.

### sensor update outage (bad content update)
**Meaning:** An availability incident caused by a faulty agent or detection content update that crashes or blocks many machines at once. Staged rollouts, control over update timing and a tested recovery method limit the damage.
**Usage:** "Machines are boot looping right after the content push, treat it as a sensor update outage, not an attack."
**Related:** sensor deployment (agent rollout), business continuity plan (BCP), full disk encryption (BitLocker recovery key)
**Plain:** A broken update to security software that stops computers from working.
**Simple:** A faulty batch of new locks installed overnight, and in the morning nobody can get into the building.

### attack surface reduction rules (ASR rules)
**Meaning:** Microsoft Defender settings that block risky behaviors often used by malware, such as Office apps creating child processes or credential theft from LSASS. Run them in audit mode first to find legitimate software they would break.
**Usage:** "Put that ASR rule in audit for two weeks and review the hits before blocking."
**Related:** malicious macro (Office macro malware), Microsoft Defender for Endpoint (MDE), application control (application allowlisting, WDAC, AppLocker)
**Plain:** Switches in Windows security that stop programs from doing things attackers often make them do.
**Simple:** A house rule that the delivery person may hand over parcels but never walk into the kitchen.

### application control (application allowlisting, WDAC, AppLocker)
**Meaning:** Allowing only approved programs, scripts or drivers to run and logging or blocking the rest. Windows offers App Control for Business, formerly WDAC, and the older AppLocker. Its block events are useful alerts.
**Usage:** "AppLocker blocked an unsigned executable in a temp folder, who was trying to run that?"
**Related:** allowlist (whitelist), attack surface reduction rules (ASR rules), RMM tool abuse (AnyDesk, ScreenConnect abuse)
**Plain:** Only programs on an approved list may start. Anything else is refused and noted.
**Simple:** A stage door with a cast list: if your name isn't on it, you don't go on, and the porter writes it down.

### USB device events (removable media monitoring)
**Meaning:** Records of drives and other devices being plugged in and of files copied to them. They help investigate data theft and malware arriving on sticks, and device control policies can block unapproved hardware.
**Usage:** "The logs show a new USB drive and a large copy the evening before they resigned."
**Related:** USB history (USBSTOR), data exfiltration, insider incident (HR involvement)
**Plain:** Noting when someone plugs in a memory stick or drive and what goes onto it.
**Simple:** A guard writing down every bag brought in and carried out of the archive.

### MDM (mobile device management)
**Meaning:** A system that enrolls phones and laptops, enforces settings, and can lock or wipe them. For responders it supplies compliance signals such as encryption and system version, plus the remote actions needed for lost devices.
**Usage:** "Check in MDM whether the lost phone was encrypted, then send the wipe."
**Related:** lost or stolen device, mobile threat defense (MTD), full disk encryption (BitLocker recovery key)
**Plain:** Software that lets a company set up, check and, if needed, erase work phones and laptops from a distance.
**Simple:** A car rental firm that can see whether its cars are locked and disable one that goes missing.

### mobile threat defense (MTD)
**Meaning:** A security app for phones and tablets that detects malicious apps, dangerous networks, phishing links and signs of tampering. Its risk signal can be fed to MDM or sign-in policies to block a compromised phone.
**Usage:** "MTD marked the phone as high risk, so conditional access cut off its mail."
**Related:** MDM (mobile device management), quishing (QR code phishing), smishing and vishing
**Plain:** A protective app that warns about dangers on a phone, like harmful apps or fake websites.
**Simple:** A smoke detector for your phone: it doesn't manage the house, it just notices trouble and tells someone.

### IoT and OT monitoring (agentless monitoring)
**Meaning:** Watching cameras, printers, sensors and industrial controllers that can't run a security agent, mainly by observing their network traffic. These devices behave predictably, so a new connection or protocol is a strong signal. OT means operational technology.
**Usage:** "The PLC started talking to an office laptop, and the passive sensor caught it."
**Related:** VLAN quarantine (network access control, NAC), botnet, telemetry (security telemetry)
**Plain:** Keeping an eye on smart gadgets and factory machines from the outside, because you can't install security software on them.
**Simple:** You can't ask a pet how it feels, so you watch its habits and worry when they change.
