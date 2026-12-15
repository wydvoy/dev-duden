# Endpoint Telemetry

### Endpoint Detection and Response (EDR)
**Meaning:** Endpoint agents and cloud analytics that record rich process, file, network, and behaviour telemetry and support investigation and response.
**Usage:** "EDR is why we have the process tree, not just the antivirus verdict."
**Related:** endpoint telemetry, sensor, behavioural detection

### Endpoint telemetry
**Meaning:** The detailed security events generated on endpoints (process, file, registry, network, user) forwarded for detection.
**Usage:** "Endpoint telemetry volume tripled when we enabled image-load events."
**Related:** EDR, Sysmon, ETW

### Endpoint sensor (agent)
**Meaning:** The software on a device collecting telemetry and enforcing policy, typically as a kernel-aware service.
**Usage:** "The sensor stayed silent for six hours; check its health before trusting the clean result."
**Related:** telemetry pipeline, sensor health, coverage gap

### Telemetry pipeline (sensor forwarding)
**Meaning:** The path by which endpoint events are buffered, compressed, sent, indexed, and made searchable.
**Usage:** "The telemetry pipeline lagged during the outage, so hunts used stale data."
**Related:** sensor, offline buffering, ingestion

### Process-creation event
**Meaning:** A telemetry record of a new process starting, capturing image, parent, command line, user, and integrity level.
**Usage:** "One process-creation event with its parent chain replaced a week of log archaeology."
**Related:** process tree, command-line telemetry, Sysmon ID 1

### Process tree (process lineage)
**Meaning:** The parent-child hierarchy of processes at a moment, revealing how execution reached a suspicious leaf process.
**Usage:** "The process tree showed Office to shell to rundll32 in one view."
**Related:** process-creation event, PPID spoofing, behavioural detection

### Parent-process (PPID) spoofing
**Meaning:** Malware forging its parent identifier in telemetry to disguise its true ancestry and evade lineage rules.
**Usage:** "PPID spoofing detection compares the claimed parent with actual creation records."
**Related:** process tree, timestomping, anti-forensics

### Command-line telemetry
**Meaning:** Capture of full process arguments, which often contain the entire attack: download URL, flags, encoded script.
**Usage:** "Without command-line telemetry that detection is blind; with it, it is trivial."
**Related:** process-creation event, PowerShell telemetry, Sysmon

### Image-load event (module load)
**Meaning:** A record of a DLL or driver being loaded into a process, exposing injection and malicious library use.
**Usage:** "The image-load event caught the unsigned DLL sideloaded into the signed application."
**Related:** Sysmon ID 7, DLL sideloading, memory scanning

### File-creation event
**Meaning:** Telemetry recording a file being created or written, with path, process, and often hash.
**Usage:** "A file-creation event in the user profile, seconds after the macro ran, scoped the host."
**Related:** Sysmon ID 11, file-write telemetry, staging

### File-write and rename telemetry
**Meaning:** Events tracking content modification, renaming, and moving, used to spot encryption, staging, and hiding.
**Usage:** "Rename telemetry uncovered the tool cycling through innocuous filenames."
**Related:** file-creation event, ransomware behaviour, timestomping

### Registry-set event
**Meaning:** Telemetry for registry values being created or modified, a key window into persistence and configuration theft.
**Usage:** "A registry-set event at logon told us the persistence mechanism before Autoruns did."
**Related:** Run key, Sysmon ID 13, persistence

### Network-connection event (endpoint)
**Meaning:** A per-process record of outbound or inbound connections with addresses, ports, and process attribution.
**Usage:** "Network-connection events tied the beacon to the injected process, not the browser."
**Related:** Sysmon ID 3, DNS telemetry, C2

### DNS query telemetry (endpoint)
**Meaning:** Per-process DNS lookups recorded on the endpoint, attributing domains to the querying program.
**Usage:** "Endpoint DNS telemetry proved the malware, not the browser, resolved the C2 name."
**Related:** Sysmon ID 22, DNS hunting, network-connection event

### Sysmon
**Meaning:** A Windows Sysinternals driver and service recording detailed endpoint events to the Windows event log for security monitoring.
**Usage:** "Sysmon gives us process, network, and image-load detail the default logs never had."
**Related:** Sysmon config, ETW, Windows Event Logs

### Sysmon configuration
**Meaning:** The ruleset defining which Sysmon event types and includes or excludes are recorded, balancing fidelity against volume.
**Usage:** "Our Sysmon configuration logs process access only against sensitive targets."
**Related:** Sysmon, telemetry tuning, volume

### Sysmon Event ID 1 (ProcessCreate)
**Meaning:** Sysmon's process-creation event with hashes, parent, command line, and user, the workhorse of endpoint detection.
**Usage:** "Anchor the hunt on Sysmon Event ID 1; everything else hangs off the process."
**Related:** process-creation event, command-line telemetry, Sysmon

### Sysmon Event ID 3 (NetworkConnect)
**Meaning:** Sysmon's per-process TCP/UDP connection event with destination, port, and initiating image and user.
**Usage:** "Sysmon Event ID 3 attributed the callback to the rundll32 that should never phone home."
**Related:** network-connection event, DNS telemetry, C2

### Sysmon Event ID 7 (ImageLoad)
**Meaning:** Sysmon's module-load event recording DLLs and drivers loaded by a process, including paths and signatures.
**Usage:** "Sysmon Event ID 7 is how we proved DLL sideloading into the legitimate binary."
**Related:** image-load event, DLL sideloading, Sysmon

### Sysmon Event ID 10 (ProcessAccess)
**Meaning:** Sysmon's cross-process access event capturing granted access rights, used to spot credential dumping and injection.
**Usage:** "Sysmon Event ID 10 on lsass with VM_READ rights is a page, not a ticket."
**Related:** credential dumping, process injection, Sysmon

### Sysmon Event ID 11 (FileCreate)
**Meaning:** Sysmon's file-creation event recording target filename, image, and user for newly written files.
**Usage:** "Sysmon Event ID 11 in a temporary profile folder completed the execution story."
**Related:** file-creation event, staging, Sysmon

### Sysmon Event ID 22 (DNSQuery)
**Meaning:** Sysmon's DNS query event attributing each lookup to its process, including query name, status, and type.
**Usage:** "Sysmon Event ID 22 separated the browser's lookups from the implant's DGA queries."
**Related:** DNS query telemetry, DGA, Sysmon

### Sysmon Event ID 8 (CreateRemoteThread)
**Meaning:** Sysmon's remote-thread creation event, a strong signal of process injection.
**Usage:** "Sysmon Event ID 8 from Word into explorer.exe told the whole injection story."
**Related:** process injection, ProcessAccess, memory forensics

### Sysmon Event ID 6 (DriverLoad)
**Meaning:** Sysmon's driver-load event recording kernel modules, used to spot vulnerable or malicious drivers.
**Usage:** "Sysmon Event ID 6 caught a signed-but-vulnerable driver loaded for exploitation."
**Related:** kernel telemetry, BYOVD, image load

### ETW (Event Tracing for Windows)
**Meaning:** Windows' built-in high-speed logging framework that providers emit events to and consumers session-collect.
**Usage:** "ETW feeds both Sysmon-style tooling and the EDR's own sensor under the hood."
**Related:** ETW provider, Sysmon, kernel callbacks

### ETW provider (manifested provider)
**Meaning:** A component publishing a category of ETW events (process, file, network, threat-intelligence) for defenders to consume.
**Usage:** "Subscribe to the threat-intelligence ETW provider and injection performs lose their cover."
**Related:** ETW, threat-intelligence provider, telemetry sources

### Threat-Intelligence ETW provider (TI ETW)
**Meaning:** A protected Windows ETW source exposing process allocation, protection changes, and injection-relevant kernel activity.
**Usage:** "TI ETW is why memory-protection changes by remote processes now alert us directly."
**Related:** ETW provider, process injection, kernel callbacks

### Kernel callbacks (notify routines)
**Meaning:** Kernel notifications for process, thread, image, and object creation that EDR sensors register to observe activity early.
**Usage:** "Kernel callbacks let the sensor see image loads before user-mode hooks could be blinded."
**Related:** ETW, driver telemetry, sensor internals

### File-system minifilter (filter driver telemetry)
**Meaning:** A file-system filter driver intercepting creates, writes, and renames so sensors can scan and log synchronously.
**Usage:** "Minifilter telemetry captures the write even if the file is deleted a second later."
**Related:** file-creation event, kernel callbacks, real-time protection

### Sensor health (agent heartbeat)
**Meaning:** Signals that an endpoint sensor runs, is connected, and is forwarding complete telemetry on schedule.
**Usage:** "Sensor health showed green while policy had silently stopped image loads fleet-wide."
**Related:** coverage gap, telemetry pipeline, tampering

### Agent coverage gap (sensor blind spot)
**Meaning:** Devices, operating systems, or modes without a working sensor, leaving activity invisible to detections.
**Usage:** "The agent coverage gap on legacy servers is exactly where the attacker lived."
**Related:** telemetry gap, unsupported OS, VDI blind spots

### Legacy / unsupported OS blind spot
**Meaning:** Outdated systems that cannot run current sensors, requiring compensating network monitoring instead.
**Usage:** "That legacy blind spot cannot take an agent; we cover it from the network tap."
**Related:** agent coverage gap, compensating controls, network telemetry

### VDI blind spot (virtual desktop telemetry)
**Meaning:** Gaps or duplication issues in telemetry from non-persistent virtual desktops and pooled sessions.
**Usage:** "The VDI blind spot was session hosts sharing one machine identity in every alert."
**Related:** agent coverage gap, entity resolution, sensor health

### Endpoint Security Framework (ESF, macOS)
**Meaning:** Apple's framework authorising security clients to receive process, file, network, and authenticity events on macOS.
**Usage:** "ESF is the macOS counterpart to what Sysmon does on Windows."
**Related:** EDR, macOS telemetry, auditd

### auditd (Linux Audit Daemon)
**Meaning:** The Linux kernel audit subsystem and daemon recording system calls and security-relevant events for analysis.
**Usage:** "auditd rules trace execve and connect calls the endpoint sensor also consumes."
**Related:** Linux telemetry, eBPF, Sysmon (analogue)

### eBPF-based telemetry
**Meaning:** Using extended Berkeley Packet Filter programs to observe syscalls and network events safely in the Linux kernel.
**Usage:** "eBPF-based telemetry gives syscall fidelity without a heavy kernel module."
**Related:** auditd, Linux telemetry, kernel callbacks

### TLS fingerprint telemetry (JA3/JA4)
**Meaning:** Client-hello fingerprints collected from encrypted traffic to group malware families despite changing domains.
**Usage:** "TLS fingerprint telemetry grouped three domains under one implant family."
**Related:** computed indicator, network telemetry, C2 infrastructure

### Cloud workload sensor
**Meaning:** An agent or host-level collector protecting virtual machines, containers, and serverless workloads in cloud platforms.
**Usage:** "The cloud workload sensor noticed privilege escalation inside the build runner."
**Related:** container telemetry, EDR, cloud forensics

### Container runtime telemetry
**Meaning:** Events from container runtimes (exec, image pulls, privileged flags, socket mounts) for container security detection.
**Usage:** "Container runtime telemetry flagged a privileged container mounting the host root."
**Related:** cloud workload sensor, eBPF, hardening

### Detect mode vs prevention mode (sensor blocking)
**Meaning:** Whether an EDR or antivirus sensor only reports malicious behaviour or also blocks it in real time.
**Usage:** "We run prevention mode only on servers; laptops are detect-mostly to avoid breaking work."
**Related:** behavioural blocking, policy, false positives

### Behavioural blocking (behaviour prevention)
**Meaning:** Stopping a process mid-attack when its behaviour matches malicious patterns, rolling back changes where possible.
**Usage:** "Behavioural blocking killed the encryption loop and quarantined its dropped files."
**Related:** prevention mode, EDR, remediation

### In-memory scanning (EDR memory scan)
**Meaning:** Scanning process memory on the endpoint for unpacked payloads and injected code that never reached disk.
**Usage:** "In-memory scanning found the payload after the file scan had already passed it."
**Related:** memory forensics, process injection, image load

### AMSI (Antimalware Scan Interface)
**Meaning:** A Windows interface letting applications submit scripts and content to security products for scanning at execution time.
**Usage:** "AMSI telemetry exposed the de-obfuscated script PowerShell actually ran."
**Related:** PowerShell script-block logging, ETW, in-memory scanning

### PowerShell script-block events
**Meaning:** Detailed logs of code blocks executed by PowerShell, emitted before obfuscation is unwound, crucial for detection.
**Usage:** "Script-block events gave us the readable payload the command line hid."
**Related:** AMSI, command-line telemetry, Sysmon

### WMI activity telemetry
**Meaning:** Events for WMI providers, queries, and permanent subscriptions used to spot lateral movement and fileless persistence.
**Usage:** "WMI activity telemetry caught the remote process creation the team never logged."
**Related:** fileless persistence, Sysmon, lateral movement

### Named-pipe events
**Meaning:** Telemetry for named pipe creation and connections, the IPC channel of choice for malware and lateral movement.
**Usage:** "A named-pipe event paired with remote service creation completed the lateral-movement picture."
**Related:** IPC telemetry, lateral movement, process tree

### Local log tampering (sensor log deletion)
**Meaning:** Attacker deletion or truncation of local event logs or sensor queues on the endpoint to erase traces.
**Usage:** "Local log tampering left a retrieval gap we filled from the SIEM's forwarded copy."
**Related:** log clearing, tamper protection, anti-forensics

### Tamper protection
**Meaning:** Sensor self-protection preventing unauthorised users and malware from disabling, uninstalling, or reconfiguring the agent.
**Usage:** "Tamper protection stopped the ransomware's usual first move: killing the EDR service."
**Related:** sensor tampering, policy, kernel callbacks

### Telemetry buffering (offline queue)
**Meaning:** Local storage of events on the sensor while disconnected, forwarded in bulk when connectivity returns.
**Usage:** "Telemetry buffering saved the weekend events from the disconnected branch laptops."
**Related:** telemetry pipeline, sensor health, retention

### Sensor exclusion (EDR exclusion)
**Meaning:** Policy exemptions skipping paths, processes, or hosts from scanning or blocking, necessary for performance but exploitable.
**Usage:** "An over-broad sensor exclusion is where the attacker chose to drop the payload."
**Related:** suppression, policy tuning, blind spot

### Sensor policy (agent policy)
**Meaning:** Centrally managed per-group settings defining which telemetry, detections, and prevention actions a sensor applies.
**Usage:** "Sensor policy pushes by asset group; servers get prevention, labs get detect-only."
**Related:** prevention mode, exclusions, deployment rings
