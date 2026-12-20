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
**Meaning:** Sysmon's module-load event recording DLLs and drivers loaded by a process, including paths and signatures.
**Usage:** "Sysmon Event ID 7 is how we proved DLL sideloading into the legitimate binary."
**Related:** image-load event, DLL sideloading, Sysmon
**Plain:** Sysmon's record of a program loading an add-on code file or driver, including the file's location and whether it is digitally signed by its maker.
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
**Meaning:** Detailed logs of code blocks executed by PowerShell, emitted before obfuscation is unwound, crucial for detection.
**Usage:** "Script-block events gave us the readable payload the command line hid."
**Related:** AMSI, command-line telemetry, Sysmon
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
