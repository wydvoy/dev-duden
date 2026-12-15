# Forensics

### Digital forensics
**Meaning:** The disciplined recovery and analysis of digital evidence to reconstruct events, scope compromise, and support decisions or legal process.
**Usage:** "Digital forensics answered who ran what, even though the SOC had already contained it."
**Related:** forensic image, timeline analysis, chain of custody

### Forensic acquisition (imaging)
**Meaning:** Creating a verified copy of storage or memory while preserving the original evidence unchanged.
**Usage:** "Forensic acquisition ran all night so the user could keep working on a loaner."
**Related:** bit-by-bit image, write blocker, hashing

### Bit-by-bit image (disk image)
**Meaning:** A complete sector-level copy of a drive, including unallocated space, as opposed to a logical file copy.
**Usage:** "The bit-by-bit image captured deleted files a file copy would have missed."
**Related:** forensic acquisition, unallocated space, carving

### Write blocker
**Meaning:** Hardware or software preventing an investigator's tools from modifying the source evidence during imaging.
**Usage:** "A write blocker plus hashing is the minimum before anyone touches that disk."
**Related:** forensic acquisition, evidence handling, integrity

### Hash verification (forensic)
**Meaning:** Comparing acquisition and analysis hashes to prove evidence copies stayed bit-identical throughout handling.
**Usage:** "Hash verification at every handoff closes the 'did you alter it?' argument."
**Related:** evidence hashing, chain of custody, forensic image

### Order of volatility
**Meaning:** The principle of collecting the most ephemeral evidence first: registers and caches, RAM, network state, then disk.
**Usage:** "Order of volatility put memory capture ahead of the disk image in the plan."
**Related:** volatile data acquisition, live response, RAM image

### Volatile data acquisition
**Meaning:** Capturing data that vanishes on reboot or shutdown, such as RAM, running processes, and network connections.
**Usage:** "Volatile data acquisition happened before isolation, without alerting the malware."
**Related:** order of volatility, memory forensics, live response

### Live forensics (live response)
**Meaning:** Evidence collection and initial analysis on a running system, balancing preservation against investigation speed.
**Usage:** "Live forensics found the injected process that a powered-off disk would never show."
**Related:** volatile data acquisition, dead-disk forensics, triage

### Dead-disk forensics (offline analysis)
**Meaning:** Analysis of a forensic image from a powered-off system, losing whatever lived only in memory.
**Usage:** "Dead-disk forensics proved persistence, but the C2 session was gone with RAM."
**Related:** forensic image, memory forensics, timeline analysis

### Disk forensics
**Meaning:** Examining storage media (file systems, deleted content, artefacts) for evidence of activity and compromise.
**Usage:** "Disk forensics recovered the staged archive from unallocated space."
**Related:** NTFS artefacts, carving, deleted-file recovery

### Memory forensics
**Meaning:** Analysing a RAM image for processes, injected code, credentials, network connections, and malware with no disk footprint.
**Usage:** "Memory forensics found the reflective loader that disk scanning called clean."
**Related:** RAM image, process injection, volatile data

### RAM image (memory dump)
**Meaning:** A capture of physical memory contents at a point in time for offline analysis.
**Usage:** "The RAM image showed the decrypted configuration the malware kept only in memory."
**Related:** memory forensics, volatile data acquisition, acquisition hash

### Fileless malware evidence
**Meaning:** Traces of attacks living in memory, registry, or WMI rather than as files on disk.
**Usage:** "Fileless malware evidence was a script block in memory and a WMI subscription."
**Related:** memory forensics, anti-forensics, persistence

### Timeline analysis (super timeline)
**Meaning:** Merging timestamps from many artefact sources into one chronological reconstruction of events.
**Usage:** "Timeline analysis lined the logon, the prefetch, and the file write into one story."
**Related:** MACB times, event timeline, artefact

### Event timeline (incident chronology)
**Meaning:** The ordered sequence of significant events in an investigation, with sources cited per entry.
**Usage:** "The event timeline shows access preceded the alert by six days."
**Related:** timeline analysis, first-seen, scoping

### MACB times (timestamp analysis)
**Meaning:** Modified, Accessed, Changed, and Birth timestamps on files, read together to detect tampering or backdating.
**Usage:** "MACB times exposed timestomping: birth after modification is impossible normally."
**Related:** timestomping, NTFS artefacts, timeline analysis

### Forensic artefact (artifact)
**Meaning:** Any residual evidence of activity (a log line, prefetch entry, registry value) left by systems or malware.
**Usage:** "Prefetch is an artefact, not proof by itself; corroborate it with event logs."
**Related:** timeline analysis, registry, prefetch

### Windows Registry
**Meaning:** The Windows configuration database whose hives record settings, execution, persistence, and user activity.
**Usage:** "The Windows Registry told us persistence was set months before the first alert."
**Related:** registry hive, Run key, Amcache

### Registry hive
**Meaning:** A single registry database file, such as SYSTEM, SOFTWARE, or SAM, containing a subtree of keys and values.
**Usage:** "Load the hive read-only into the viewer so timestamps stay intact."
**Related:** Windows Registry, forensic image, persistence

### Run key (registry persistence)
**Meaning:** A common autostart registry location where values pointing to programs execute at user logon.
**Usage:** "The Run key pointed to a renamed copy in the user's profile folder."
**Related:** autostart locations, persistence, registry hive

### Windows Event Logs
**Meaning:** Structured Windows logs (Security, System, Application, and provider channels) recording logons, services, and process creation.
**Usage:** "Windows Event Logs retained the failed logons the SIEM had already aged out."
**Related:** event ID, log clearing, timeline analysis

### Event ID (Windows)
**Meaning:** A numeric code identifying an event type in Windows logs, such as logon success, failure, or process creation.
**Usage:** "Event ID 4625 spikes preceded the one successful 4624 that mattered."
**Related:** Windows Event Logs, authentication logs, triage

### Prefetch
**Meaning:** Windows files recording recently executed programs, their run counts, and last execution times.
**Usage:** "Prefetch proved the credential tool ran twice, even after its file was deleted."
**Related:** Amcache, Shimcache, execution evidence

### Amcache (Amcache.hve)
**Meaning:** A registry hive inventorying executed applications and installed programs with SHA-1 hashes and paths.
**Usage:** "Amcache linked the deleted tool to the user's session by its recorded path."
**Related:** Prefetch, Shimcache, execution evidence

### Shimcache (AppCompatCache)
**Meaning:** A Windows artefact recording executable paths and timestamps for compatibility handling, including deleted files.
**Usage:** "Shimcache placed the tool's path on the host although the file was long gone."
**Related:** Amcache, Prefetch, timeline analysis

### UserAssist
**Meaning:** A registry artefact recording programs a user launched from the shell, with run counts and timestamps.
**Usage:** "UserAssist showed the user, not the service, started the suspicious utility."
**Related:** Windows Registry, execution evidence, shell artefacts

### Shellbags
**Meaning:** Registry records of folder views and navigation in Windows Explorer, revealing folders accessed, even if deleted.
**Usage:** "Shellbags revealed the archive folder the attacker browsed and later removed."
**Related:** UserAssist, RecentFiles, deleted evidence

### Jump lists (AutomaticDestinations)
**Meaning:** Windows artefacts storing pinned and recent files per application, with paths and access timestamps.
**Usage:** "A jump list entry proved the staged document was opened, not merely copied."
**Related:** RecentFiles, LNK files, shell artefacts

### LNK files (Windows shortcuts)
**Meaning:** Shortcut files recording target paths, arguments, and metadata, often left by phishing attachments and execution.
**Usage:** "The LNK file's argument string was the whole download command."
**Related:** jump lists, RecentFiles, initial access

### Browser artefacts
**Meaning:** History, cache, downloads, cookies, and session data in browser profiles evidencing web activity and downloads.
**Usage:** "Browser artefacts dated the payload download to minutes after the email arrived."
**Related:** download zone identifier, timeline analysis, artefacts

### Email header forensics
**Meaning:** Analysing Received chains, authentication results, and originating infrastructure in message headers.
**Usage:** "Email header forensics showed the invoice mail failed SPF from a lookalike domain."
**Related:** phishing analysis, authentication results, initial access

### $MFT (Master File Table)
**Meaning:** The NTFS index of every file, including deleted ones, with names, sizes, timestamps, and data locations.
**Usage:** "The $MFT entry survived deletion and gave us the original filename."
**Related:** NTFS artefacts, deleted-file recovery, MACB times

### NTFS artefacts (file-system metadata)
**Meaning:** File-system records ($MFT, $LogFile, $UsnJrnl) evidencing creation, modification, renaming, and deletion.
**Usage:** "NTFS artefacts reconstructed the rename chain the attacker used to hide the tool."
**Related:** $MFT, timeline analysis, timestomping

### Timestomping
**Meaning:** Deliberately altering file timestamps to disguise when activity occurred or to blend with older files.
**Usage:** "Timestomping detection used birth-time inconsistencies and the USN journal."
**Related:** anti-forensics, MACB times, NTFS artefacts

### Anti-forensics
**Meaning:** Techniques destroying, hiding, or falsifying evidence, such as log clearing, wiping, and timestomping.
**Usage:** "Anti-forensics raised the priority: someone who clears logs knows they are caught."
**Related:** log clearing, timestomping, evidence gaps

### Log clearing (event log tampering)
**Meaning:** Deleting or altering log entries to hide activity, itself a high-signal forensic finding.
**Usage:** "Log clearing at 02:00 left a Security log restart event staring at us."
**Related:** anti-forensics, telemetry gap, Windows Event Logs

### Deleted-file recovery
**Meaning:** Recovering content or metadata of deleted files from unallocated space, journals, or backups.
**Usage:** "Deleted-file recovery brought back the script the attacker wiped after running it."
**Related:** unallocated space, $MFT, carving

### Unallocated space
**Meaning:** Disk areas not assigned to active files, where deleted data lingers until overwritten.
**Usage:** "Search unallocated space before concluding the archive is unrecoverable."
**Related:** deleted-file recovery, bit-by-bit image, carving

### File carving
**Meaning:** Extracting files from raw media by signatures and structure, without relying on file-system metadata.
**Usage:** "File carving recovered fragments of the database dump from free clusters."
**Related:** unallocated space, deleted-file recovery, disk forensics

### SRUM (System Resource Usage Monitor)
**Meaning:** Windows database recording per-application and per-user network and energy usage over time.
**Usage:** "SRUM showed which process sent two gigabytes that night."
**Related:** browser artefacts, execution evidence, timeline analysis

### BAM/DAM (Background Activity Moderator)
**Meaning:** Windows artefacts recording execution paths and last-run times for applications and services.
**Usage:** "BAM corroborated execution times when Prefetch had already rotated away."
**Related:** Prefetch, Amcache, execution evidence

### PowerShell artefacts (PSReadLine history)
**Meaning:** Command history, module and script-block logs evidencing interactive and scripted PowerShell use.
**Usage:** "PowerShell artefacts preserved the download cradle the memory scan missed."
**Related:** script-block logging, command history, execution evidence

### Scheduled-task artefacts
**Meaning:** Task Scheduler records and files evidencing creation, action, schedule, and run history of tasks.
**Usage:** "Scheduled-task artefacts dated persistence to the minute of initial access."
**Related:** autostart locations, persistence, Windows Event Logs

### Service-creation artefacts
**Meaning:** Evidence of new Windows services (event logs and registry keys) revealing installed persistence or tools.
**Usage:** "Service-creation artefacts named the driver service the attacker registered."
**Related:** persistence, registry, event ID

### WMI repository artefacts
**Meaning:** Records in the WMI repository evidencing permanent event subscriptions used for fileless persistence.
**Usage:** "WMI repository artefacts exposed the subscription rebooting the payload hourly."
**Related:** fileless malware, persistence, anti-forensics

### Autostart locations (ASEPs)
**Meaning:** The full set of places programs auto-launch from (Run keys, tasks, services, shell folders, WMI) surveyed for persistence.
**Usage:** "Check every autostart location; checking only Run keys misses half the persistence."
**Related:** Run key, scheduled tasks, Autoruns concept

### Entropy analysis
**Meaning:** Measuring file randomness to spot packed, encrypted, or encoded content typical of malware and staged data.
**Usage:** "Entropy analysis flagged an encrypted archive masquerading as a spreadsheet."
**Related:** packed malware, encoding, staging

### Memory scanning (live malware scan)
**Meaning:** Scanning RAM images or live memory for known malware patterns, injected code, and hidden processes.
**Usage:** "Memory scanning found the unpacked payload that never touched disk."
**Related:** memory forensics, YARA, process injection

### Process injection evidence
**Meaning:** Artefacts of code forced into another process: remote threads, unbacked executable memory, hollowed processes.
**Usage:** "Process injection evidence was the thread into the browser process from Office."
**Related:** memory forensics, hollowing, behavioural detection

### Credential-dumping artefacts
**Meaning:** Forensic traces of LSASS access or shadow-copy theft used to extract passwords and tickets.
**Usage:** "Credential-dumping artefacts included the access event and the deleted dump file."
**Related:** LSASS access, privilege escalation, persistence

### Execution evidence (program execution artefacts)
**Meaning:** The combined artefacts (Prefetch, Amcache, Shimcache, UserAssist, BAM) proving a program ran and when.
**Usage:** "Execution evidence from three sources agreed on the run time to the minute."
**Related:** Prefetch, Amcache, SRUM

### Forensic triage (targeted collection)
**Meaning:** Rapid, selective collection of key artefacts to answer scoping questions before full imaging.
**Usage:** "Forensic triage on all twelve hosts took an hour and scoped the incident."
**Related:** targeted acquisition, live response, scoping

### Targeted acquisition (selective imaging)
**Meaning:** Collecting only specified files, artefacts, or regions rather than a full disk image, for speed or privacy.
**Usage:** "Targeted acquisition respected the legal hold while still capturing execution traces."
**Related:** forensic triage, forensic acquisition, privacy scoping

### Remote acquisition
**Meaning:** Collecting forensic images or artefacts from a remote host over the network without physical access.
**Usage:** "Remote acquisition imaged the branch server while the site stayed unreachable."
**Related:** forensic acquisition, volatile data, live response

### Cloud forensics (acquisition challenges)
**Meaning:** Evidence gathering in cloud environments where provider APIs, tenancy, and ephemeral resources replace disks.
**Usage:** "Cloud forensics depended on exported audit logs because the instance had terminated."
**Related:** audit logs, volatile data, chain of custody

### Detonation (sandbox analysis)
**Meaning:** Executing suspicious files in an isolated sandbox to observe behaviour without risking production systems.
**Usage:** "Detonation revealed the document macro downloading the second stage."
**Related:** malware analysis, behavioural detection, entropy analysis
