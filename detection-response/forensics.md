# Forensics

### Digital forensics
**Meaning:** The disciplined recovery and analysis of digital evidence to reconstruct events, scope compromise, and support decisions or legal process.
**Usage:** "Digital forensics answered who ran what, even though the SOC had already contained it."
**Related:** forensic image, timeline analysis, chain of custody
**Plain:** Experts find and examine digital evidence to understand what happened, how bad it was, and what to do next. They look for clues in files, messages, and system logs.
**Simple:** A detective checks a phone's messages and files to find out who sent a secret photo and when.

### Forensic acquisition (imaging)
**Meaning:** Creating a verified copy of storage or memory while preserving the original evidence unchanged.
**Usage:** "Forensic acquisition ran all night so the user could keep working on a loaner."
**Related:** bit-by-bit image, write blocker, hashing
**Plain:** Making a checked copy of a storage drive or memory for investigation, while keeping the original evidence exactly as it was.
**Simple:** Police photocopy a diary page by page and confirm the copy matches, without ever writing in the original.

### Bit-by-bit image (disk image)
**Meaning:** A complete sector-level copy of a drive, including unallocated space, as opposed to a logical file copy.
**Usage:** "The bit-by-bit image captured deleted files a file copy would have missed."
**Related:** forensic acquisition, unallocated space, carving
**Plain:** A complete copy of every tiny storage block on a drive, including empty-looking space where deleted data may remain, unlike copying just the visible files.
**Simple:** Copying a notebook includes the blank-looking pages, where faint marks of erased pencil writing still show.

### Write blocker
**Meaning:** Hardware or software preventing an investigator's tools from modifying the source evidence during imaging.
**Usage:** "A write blocker plus hashing is the minimum before anyone touches that disk."
**Related:** forensic acquisition, evidence handling, integrity
**Plain:** A device or software placed between an investigator's tools and the evidence drive, stopping anything on the drive from being changed while it is copied.
**Simple:** A clear case over a museum letter: you can read and photograph it, but nobody can write on it.

### Hash verification (forensic)
**Meaning:** Comparing acquisition and analysis hashes to prove evidence copies stayed bit-identical throughout handling.
**Usage:** "Hash verification at every handoff closes the 'did you alter it?' argument."
**Related:** evidence hashing, chain of custody, forensic image
**Plain:** Calculating a fingerprint (hash) of evidence when it is copied and again later, then comparing. Matching fingerprints prove the copy hasn't changed by even one bit.
**Simple:** You photograph a finished jigsaw when collected and again in court; the photos match exactly, so no piece moved.

### Order of volatility
**Meaning:** The principle of collecting the most ephemeral evidence first: registers and caches, RAM, network state, then disk.
**Usage:** "Order of volatility put memory capture ahead of the disk image in the plan."
**Related:** volatile data acquisition, live response, RAM image
**Plain:** The rule of collecting the most short-lived evidence first: the processor's quick storage, then working memory, then network state, and finally the disk.
**Simple:** At a scene, you photograph footprints in melting snow first, then the furniture that won't change.

### Volatile data acquisition
**Meaning:** Capturing data that vanishes on reboot or shutdown, such as RAM, running processes, and network connections.
**Usage:** "Volatile data acquisition happened before isolation, without alerting the malware."
**Related:** order of volatility, memory forensics, live response
**Plain:** Capturing information that disappears when a computer restarts or shuts down, such as working memory, running programs and current network connections.
**Simple:** Copying down what's on a whiteboard before the cleaner wipes it at closing time.

### Live forensics (live response)
**Meaning:** Evidence collection and initial analysis on a running system, balancing preservation against investigation speed.
**Usage:** "Live forensics found the injected process that a powered-off disk would never show."
**Related:** volatile data acquisition, dead-disk forensics, triage
**Plain:** Collecting evidence and starting analysis on a computer that is still running, trading off keeping evidence untouched against moving quickly.
**Simple:** A detective questions guests while the party is still going, knowing every step slightly changes the room.

### Dead-disk forensics (offline analysis)
**Meaning:** Analysis of a forensic image from a powered-off system, losing whatever lived only in memory.
**Usage:** "Dead-disk forensics proved persistence, but the C2 session was gone with RAM."
**Related:** forensic image, memory forensics, timeline analysis
**Plain:** Analysing a copy of a drive from a computer that has been switched off. Anything that existed only in working memory is lost.
**Simple:** Studying a house after the party ends: the furniture is all there, but nobody can tell you what was said.

### Disk forensics
**Meaning:** Examining storage media (file systems, deleted content, artefacts) for evidence of activity and compromise.
**Usage:** "Disk forensics recovered the staged archive from unallocated space."
**Related:** NTFS artefacts, carving, deleted-file recovery
**Plain:** Examining storage drives, including how files are organized, deleted content and leftover traces, to find evidence of activity or a break-in.
**Simple:** Sifting through a filing cabinet, including the shredder bin, to piece together what someone did.

### Memory forensics
**Meaning:** Analysing a RAM image for processes, injected code, credentials, network connections, and malware with no disk footprint.
**Usage:** "Memory forensics found the reflective loader that disk scanning called clean."
**Related:** RAM image, process injection, volatile data
**Plain:** Analysing a copy of a computer's working memory to find running programs, sneaked-in code, passwords, connections and malware that never saved anything to the drive.
**Simple:** Reading the scribbles on a whiteboard before it's wiped, finding plans that were never written in any notebook.

### RAM image (memory dump)
**Meaning:** A capture of physical memory contents at a point in time for offline analysis.
**Usage:** "The RAM image showed the decrypted configuration the malware kept only in memory."
**Related:** memory forensics, volatile data acquisition, acquisition hash
**Plain:** A snapshot of everything in a computer's working memory at one moment, saved so it can be studied later.
**Simple:** Taking a photo of a busy whiteboard so you can study it at home after it's erased.

### Fileless malware evidence
**Meaning:** Traces of attacks living in memory, registry, or WMI rather than as files on disk.
**Usage:** "Fileless malware evidence was a script block in memory and a WMI subscription."
**Related:** memory forensics, anti-forensics, persistence
**Plain:** Signs of an attack that lives in working memory, the Windows settings database, or a Windows management feature, rather than as normal files on the drive.
**Simple:** A thief leaves no tools behind, but notes on the whiteboard and a new line in the house rulebook give them away.

### Timeline analysis (super timeline)
**Meaning:** Merging timestamps from many artefact sources into one chronological reconstruction of events.
**Usage:** "Timeline analysis lined the logon, the prefetch, and the file write into one story."
**Related:** MACB times, event timeline, artefact
**Plain:** Combining timestamps from many different sources of evidence into one ordered timeline that reconstructs what happened.
**Simple:** Lining up door logs, phone calls and receipts on one wall calendar to replay the whole day minute by minute.

### Event timeline (incident chronology)
**Meaning:** The ordered sequence of significant events in an investigation, with sources cited per entry.
**Usage:** "The event timeline shows access preceded the alert by six days."
**Related:** timeline analysis, first-seen, scoping
**Plain:** The ordered list of key events found during an investigation, with each entry noting where its evidence came from.
**Simple:** A detective's list: 9:02 door opened (camera), 9:05 safe opened (alarm log), 9:10 car left (neighbor).

### MACB times (timestamp analysis)
**Meaning:** Modified, Accessed, Changed, and Birth timestamps on files, read together to detect tampering or backdating.
**Usage:** "MACB times exposed timestomping: birth after modification is impossible normally."
**Related:** timestomping, NTFS artefacts, timeline analysis
**Plain:** Four timestamps on a file: when its contents changed, when it was last read, when its details changed, and when it was created. Read together, they can reveal tampering or faked dates.
**Simple:** A letter is dated last year, but the paper's factory stamp says this month. The mismatch shows it was backdated.

### Forensic artefact (artifact)
**Meaning:** Any residual evidence of activity (a log line, prefetch entry, registry value) left by systems or malware.
**Usage:** "Prefetch is an artefact, not proof by itself; corroborate it with event logs."
**Related:** timeline analysis, registry, prefetch
**Plain:** Any leftover trace of activity, such as a log line, a record of a program starting, or a settings value, left behind by systems or malicious software.
**Simple:** Muddy footprints, a moved chair and a warm coffee cup, all hints someone was in the room.

### Windows Registry
**Meaning:** The Windows configuration database whose hives record settings, execution, persistence, and user activity.
**Usage:** "The Windows Registry told us persistence was set months before the first alert."
**Related:** registry hive, Run key, Amcache
**Plain:** Windows' settings database. Its files record settings, which programs ran, what starts automatically, and what users did.
**Simple:** A house's master notebook listing every rule, which appliances switch on at dawn, and who used what.

### Registry hive
**Meaning:** A single registry database file, such as SYSTEM, SOFTWARE, or SAM, containing a subtree of keys and values.
**Usage:** "Load the hive read-only into the viewer so timestamps stay intact."
**Related:** Windows Registry, forensic image, persistence
**Plain:** One file of the Windows settings database, such as SYSTEM, SOFTWARE or SAM, holding one branch of its keys and values.
**Simple:** One binder from the house's notebook set: one for appliances, one for residents, one for passwords.

### Run key (registry persistence)
**Meaning:** A common autostart registry location where values pointing to programs execute at user logon.
**Usage:** "The Run key pointed to a renamed copy in the user's profile folder."
**Related:** autostart locations, persistence, registry hive
**Plain:** A common place in the Windows settings database where listed programs start automatically when a user logs in. Attackers use it to keep their program coming back.
**Simple:** A fridge note says: 'Every morning, switch on the coffee machine.' A sneaky guest adds: 'and unlock the back door.'

### Windows Event Logs
**Meaning:** Structured Windows logs (Security, System, Application, and provider channels) recording logons, services, and process creation.
**Usage:** "Windows Event Logs retained the failed logons the SIEM had already aged out."
**Related:** event ID, log clearing, timeline analysis
**Plain:** Windows' organized records, split into channels such as Security, System and Application, that note logins, background services and programs starting.
**Simple:** A building's set of logbooks: one at the front desk for visitors, one for the boiler room, one for each shop.

### Event ID (Windows)
**Meaning:** A numeric code identifying an event type in Windows logs, such as logon success, failure, or process creation.
**Usage:** "Event ID 4625 spikes preceded the one successful 4624 that mattered."
**Related:** Windows Event Logs, authentication logs, triage
**Plain:** A number that labels each type of event in Windows logs, such as a successful login, a failed login, or a program starting.
**Simple:** A hotel uses code 1 for check-in, 2 for a wrong key card, 3 for room service, so staff can scan logs quickly.

### Prefetch
**Meaning:** Windows files recording recently executed programs, their run counts, and last execution times.
**Usage:** "Prefetch proved the credential tool ran twice, even after its file was deleted."
**Related:** Amcache, Shimcache, execution evidence
**Plain:** Windows files that record recently run programs, how many times each ran, and when each last ran.
**Simple:** A coffee machine's screen shows which drinks were made recently, how many of each, and when the last one was.

### Amcache (Amcache.hve)
**Meaning:** A registry hive inventorying executed applications and installed programs with SHA-1 hashes and paths.
**Usage:** "Amcache linked the deleted tool to the user's session by its recorded path."
**Related:** Prefetch, Shimcache, execution evidence
**Plain:** A Windows settings-database file listing apps that ran and programs installed, with their locations and a SHA-1 fingerprint (a code that identifies each file).
**Simple:** A shop's stock book lists every product that passed through, its shelf, and its unique barcode.

### Shimcache (AppCompatCache)
**Meaning:** A Windows artefact recording executable paths and timestamps for compatibility handling, including deleted files.
**Usage:** "Shimcache placed the tool's path on the host although the file was long gone."
**Related:** Amcache, Prefetch, timeline analysis
**Plain:** A Windows record of program file locations and timestamps, kept to help older programs run. It can still list programs whose files were deleted.
**Simple:** A school's sign-in sheet still lists a visitor's name and time, even after the visitor has left town.

### UserAssist
**Meaning:** A registry artefact recording programs a user launched from the shell, with run counts and timestamps.
**Usage:** "UserAssist showed the user, not the service, started the suspicious utility."
**Related:** Windows Registry, execution evidence, shell artefacts
**Plain:** A record in the Windows settings database of programs a user opened from the desktop or Start menu, with how many times and when.
**Simple:** A TV remembers which channels you picked from its menu, how often, and when you last watched each.

### Shellbags
**Meaning:** Registry records of folder views and navigation in Windows Explorer, revealing folders accessed, even if deleted.
**Usage:** "Shellbags revealed the archive folder the attacker browsed and later removed."
**Related:** UserAssist, RecentFiles, deleted evidence
**Plain:** Records in the Windows settings database of how folders were viewed in File Explorer. They reveal which folders a user opened, even after those folders were deleted.
**Simple:** A guestbook notes how you arranged each room's chairs, proving you visited a room even after it was knocked down.

### Jump lists (AutomaticDestinations)
**Meaning:** Windows artefacts storing pinned and recent files per application, with paths and access timestamps.
**Usage:** "A jump list entry proved the staged document was opened, not merely copied."
**Related:** RecentFiles, LNK files, shell artefacts
**Plain:** Windows keeps a list, for each app, of files you pinned or opened recently, with where they live and when they were used. Investigators read it to see which files were opened.
**Simple:** Right-click a music app and see your last five songs. A detective checks that list to learn which songs you actually played.

### LNK files (Windows shortcuts)
**Meaning:** Shortcut files recording target paths, arguments, and metadata, often left by phishing attachments and execution.
**Usage:** "The LNK file's argument string was the whole download command."
**Related:** jump lists, RecentFiles, initial access
**Plain:** Shortcut files on Windows point to another file or program and also store the extra settings to start it with. Investigators study them because harmful email attachments often leave them behind.
**Simple:** A desktop icon for a game remembers where the game lives and which level to open. Finding it shows what someone launched.

### Browser artefacts
**Meaning:** History, cache, downloads, cookies, and session data in browser profiles evidencing web activity and downloads.
**Usage:** "Browser artefacts dated the payload download to minutes after the email arrived."
**Related:** download zone identifier, timeline analysis, artefacts
**Plain:** A web browser saves your history, temporary copies of pages, downloads, cookies (small saved notes from websites) and open sessions. Investigators use these to show what someone visited and downloaded.
**Simple:** Your browser's history shows you opened a shopping site at noon and saved a coupon file a minute later.

### Email header forensics
**Meaning:** Analysing Received chains, authentication results, and originating infrastructure in message headers.
**Usage:** "Email header forensics showed the invoice mail failed SPF from a lookalike domain."
**Related:** phishing analysis, authentication results, initial access
**Plain:** Investigators read the hidden routing details at the top of an email: the servers it passed through, whether sender checks passed, and where it really came from.
**Simple:** A parcel's stamps show it passed through three post offices, and the first one isn't in the town the return address claims.

### $MFT (Master File Table)
**Meaning:** The NTFS index of every file, including deleted ones, with names, sizes, timestamps, and data locations.
**Usage:** "The $MFT entry survived deletion and gave us the original filename."
**Related:** NTFS artefacts, deleted-file recovery, MACB times
**Plain:** A Windows disk format keeps one master index of every file, even deleted ones, listing names, sizes, times and where the contents sit on the disk.
**Simple:** A library card catalog still holds a card for a book thrown away, showing its title and which shelf it used to sit on.

### NTFS artefacts (file-system metadata)
**Meaning:** File-system records ($MFT, $LogFile, $UsnJrnl) evidencing creation, modification, renaming, and deletion.
**Usage:** "NTFS artefacts reconstructed the rename chain the attacker used to hide the tool."
**Related:** $MFT, timeline analysis, timestomping
**Plain:** Records kept by the Windows disk format, such as its master file list and change logs. Together they show when files were created, changed, renamed or deleted.
**Simple:** A school's sign-out sheet shows a book was borrowed, renamed on its label, then returned, each step with a time.

### Timestomping
**Meaning:** Deliberately altering file timestamps to disguise when activity occurred or to blend with older files.
**Usage:** "Timestomping detection used birth-time inconsistencies and the USN journal."
**Related:** anti-forensics, MACB times, NTFS artefacts
**Plain:** Someone deliberately changes the dates stored on a file so it hides when they really did something, or so the file looks as old as the files around it.
**Simple:** A student scribbles last month's date on homework finished this morning, so it blends in with the old worksheets in the folder.

### Anti-forensics
**Meaning:** Techniques destroying, hiding, or falsifying evidence, such as log clearing, wiping, and timestomping.
**Usage:** "Anti-forensics raised the priority: someone who clears logs knows they are caught."
**Related:** log clearing, timestomping, evidence gaps
**Plain:** Methods attackers use to destroy, hide or fake evidence, such as erasing activity records, wiping disks or changing file dates, so investigators struggle to learn what happened.
**Simple:** A burglar wipes fingerprints, unplugs the doorbell camera, and changes the clock so the recording looks like a different night.

### Log clearing (event log tampering)
**Meaning:** Deleting or altering log entries to hide activity, itself a high-signal forensic finding.
**Usage:** "Log clearing at 02:00 left a Security log restart event staring at us."
**Related:** anti-forensics, telemetry gap, Windows Event Logs
**Plain:** Someone deletes or changes entries in a computer's activity records to hide what they did. The gap or the clearing itself is often a strong clue for investigators.
**Simple:** A shop's visitor book has a page torn out. Nobody knows who came, but everyone now knows someone wanted it hidden.

### Deleted-file recovery
**Meaning:** Recovering content or metadata of deleted files from unallocated space, journals, or backups.
**Usage:** "Deleted-file recovery brought back the script the attacker wiped after running it."
**Related:** unallocated space, $MFT, carving
**Plain:** Bringing back the contents or details of deleted files from leftover disk space, change logs or backups.
**Simple:** You tear a sketch out of a notebook, but its pencil marks pressed through onto the next page, so a friend can still read them.

### Unallocated space
**Meaning:** Disk areas not assigned to active files, where deleted data lingers until overwritten.
**Usage:** "Search unallocated space before concluding the archive is unrecoverable."
**Related:** deleted-file recovery, bit-by-bit image, carving
**Plain:** Parts of a disk not currently assigned to any file. Data from deleted files stays there until something new is written over it.
**Simple:** Erasing a whiteboard name from the seating chart doesn't wipe the faint writing in that box until someone writes a new name over it.

### File carving
**Meaning:** Extracting files from raw media by signatures and structure, without relying on file-system metadata.
**Usage:** "File carving recovered fragments of the database dump from free clusters."
**Related:** unallocated space, deleted-file recovery, disk forensics
**Plain:** Pulling whole files out of raw disk data by spotting the patterns that mark where a file type starts and how it is built, without using the disk's file index.
**Simple:** With a photo album's index lost, you still find every photo by spotting the white borders that mark where each picture begins.

### SRUM (System Resource Usage Monitor)
**Meaning:** Windows database recording per-application and per-user network and energy usage over time.
**Usage:** "SRUM showed which process sent two gigabytes that night."
**Related:** browser artefacts, execution evidence, timeline analysis
**Plain:** A Windows database that records, over time, how much network data and battery power each app and each user used.
**Simple:** A phone's battery screen shows one game used most of the power and data overnight while you slept.

### BAM/DAM (Background Activity Moderator)
**Meaning:** Windows artefacts recording execution paths and last-run times for applications and services.
**Usage:** "BAM corroborated execution times when Prefetch had already rotated away."
**Related:** Prefetch, Amcache, execution evidence
**Plain:** Windows records that list which programs and services ran, where they are stored, and when each last ran. Investigators use them to confirm a program was started.
**Simple:** A gym's door log shows your card opened the weights room at 7 p.m. last Tuesday.

### PowerShell artefacts (PSReadLine history)
**Meaning:** Command history, module and script-block logs evidencing interactive and scripted PowerShell use.
**Usage:** "PowerShell artefacts preserved the download cradle the memory scan missed."
**Related:** script-block logging, command history, execution evidence
**Plain:** Saved command history and logs showing what was typed or run in PowerShell, a Windows tool for giving the computer text commands and scripts.
**Simple:** A waiter's order pad lists every order written during the shift, in order, so you can read exactly what was asked for.

### Scheduled-task artefacts
**Meaning:** Task Scheduler records and files evidencing creation, action, schedule, and run history of tasks.
**Usage:** "Scheduled-task artefacts dated persistence to the minute of initial access."
**Related:** autostart locations, persistence, Windows Event Logs
**Plain:** Windows records and files about scheduled tasks (jobs set to run automatically), showing when each was created, what it does, its schedule and when it ran.
**Simple:** A phone's alarm list shows who set a 3 a.m. alarm, when they set it, and every morning it rang.

### Service-creation artefacts
**Meaning:** Evidence of new Windows services (event logs and registry keys) revealing installed persistence or tools.
**Usage:** "Service-creation artefacts named the driver service the attacker registered."
**Related:** persistence, registry, event ID
**Plain:** Traces, in Windows logs and settings, showing a new background service (a program that runs without a window) was installed. They can reveal tools an attacker set up to stay on the machine.
**Simple:** A building's front desk log shows a new cleaner was added to the staff list last night, with their name and keycard.

### WMI repository artefacts
**Meaning:** Records in the WMI repository evidencing permanent event subscriptions used for fileless persistence.
**Usage:** "WMI repository artefacts exposed the subscription rebooting the payload hourly."
**Related:** fileless malware, persistence, anti-forensics
**Plain:** Records stored in a Windows management database that show permanent triggers set up to run something when an event happens, a way attackers stay hidden without leaving ordinary files.
**Simple:** A smart home app shows a hidden rule: whenever the lights turn on, the back door unlocks. Nobody remembers creating it.

### Autostart locations (ASEPs)
**Meaning:** The full set of places programs auto-launch from (Run keys, tasks, services, shell folders, WMI) surveyed for persistence.
**Usage:** "Check every autostart location; checking only Run keys misses half the persistence."
**Related:** Run key, scheduled tasks, Autoruns concept
**Plain:** The full list of places Windows can start programs from automatically, such as startup settings, scheduled jobs and services. Investigators check all of them for anything set to come back after a restart.
**Simple:** Checking every alarm, reminder and calendar alert on a phone to find what keeps turning the music on each morning.

### Entropy analysis
**Meaning:** Measuring file randomness to spot packed, encrypted, or encoded content typical of malware and staged data.
**Usage:** "Entropy analysis flagged an encrypted archive masquerading as a spreadsheet."
**Related:** packed malware, encoding, staging
**Plain:** Measuring how random a file's contents look. Very random contents suggest the file is scrambled or squeezed, which is common for hidden harmful programs and data prepared to steal.
**Simple:** A word list that should read like a recipe instead looks like random letter soup, so you suspect it's a coded message.

### Memory scanning (live malware scan)
**Meaning:** Scanning RAM images or live memory for known malware patterns, injected code, and hidden processes.
**Usage:** "Memory scanning found the unpacked payload that never touched disk."
**Related:** memory forensics, YARA, process injection
**Plain:** Searching a computer's working memory, live or from a saved copy, for known harmful program patterns, code slipped into other programs, and hidden running programs.
**Simple:** A teacher scans the whole classroom mid-lesson, not just the backpacks, and spots a note being passed under a desk.

### Process injection evidence
**Meaning:** Artefacts of code forced into another process: remote threads, unbacked executable memory, hollowed processes.
**Usage:** "Process injection evidence was the thread into the browser process from Office."
**Related:** memory forensics, hollowing, behavioural detection
**Plain:** Traces showing code was forced into another running program, such as a new thread started from outside, or running code with no matching file on disk.
**Simple:** A puppet show where an extra hand appears inside a puppet that the puppeteer never put there.

### Credential-dumping artefacts
**Meaning:** Forensic traces of LSASS access or shadow-copy theft used to extract passwords and tickets.
**Usage:** "Credential-dumping artefacts included the access event and the deleted dump file."
**Related:** LSASS access, privilege escalation, persistence
**Plain:** Traces left when someone reaches into the Windows part that holds sign-in secrets, or copies saved disk snapshots, to pull out passwords and access passes.
**Simple:** A hotel safe's log shows it was opened at midnight, and the guest-card printer shows one extra copy of every room key.

### Execution evidence (program execution artefacts)
**Meaning:** The combined artefacts (Prefetch, Amcache, Shimcache, UserAssist, BAM) proving a program ran and when.
**Usage:** "Execution evidence from three sources agreed on the run time to the minute."
**Related:** Prefetch, Amcache, SRUM
**Plain:** The combined Windows records, from several separate sources, that together prove a program ran and when it ran.
**Simple:** A movie ticket stub, a snack receipt and a parking stamp all show you were at the cinema at 8 p.m.

### Forensic triage (targeted collection)
**Meaning:** Rapid, selective collection of key artefacts to answer scoping questions before full imaging.
**Usage:** "Forensic triage on all twelve hosts took an hour and scoped the incident."
**Related:** targeted acquisition, live response, scoping
**Plain:** Quickly collecting only the most important records from computers to learn how widespread a problem is, before making full copies of whole disks.
**Simple:** After a kitchen fire alarm, you check each room's smoke detector first, instead of searching every cupboard in the house.

### Targeted acquisition (selective imaging)
**Meaning:** Collecting only specified files, artefacts, or regions rather than a full disk image, for speed or privacy.
**Usage:** "Targeted acquisition respected the legal hold while still capturing execution traces."
**Related:** forensic triage, forensic acquisition, privacy scoping
**Plain:** Collecting only chosen files, records or parts of a disk instead of copying the whole disk, to save time or to protect privacy.
**Simple:** Instead of photocopying an entire diary, you copy only the pages from the week in question.

### Remote acquisition
**Meaning:** Collecting forensic images or artefacts from a remote host over the network without physical access.
**Usage:** "Remote acquisition imaged the branch server while the site stayed unreachable."
**Related:** forensic acquisition, volatile data, live response
**Plain:** Collecting copies of disks or records from a computer over the network, without anyone needing to touch the machine in person.
**Simple:** A cousin far away shares their phone screen so you can save the photos you need without visiting.

### Cloud forensics (acquisition challenges)
**Meaning:** Evidence gathering in cloud environments where provider APIs, tenancy, and ephemeral resources replace disks.
**Usage:** "Cloud forensics depended on exported audit logs because the instance had terminated."
**Related:** audit logs, volatile data, chain of custody
**Plain:** Gathering evidence from cloud services, where there may be no physical disk. Investigators depend on the provider's tools, shared machines and resources that can vanish quickly.
**Simple:** A pop-up shop closes for good after one day, so you rely on the mall's entry records to know who visited.

### Detonation (sandbox analysis)
**Meaning:** Executing suspicious files in an isolated sandbox to observe behaviour without risking production systems.
**Usage:** "Detonation revealed the document macro downloading the second stage."
**Related:** malware analysis, behavioural detection, entropy analysis
**Plain:** Running a suspicious file inside a sealed-off test computer to watch what it does, without putting real systems at risk.
**Simple:** Opening a mystery box inside a glass tank so whatever jumps out can't escape into the room.

### bash history (shell history)
**Meaning:** The file, such as ~/.bash_history, where a Unix shell saves commands a user typed. Investigators check it early in Linux incidents, but it is written on exit, can be disabled and is easy for attackers to wipe.
**Usage:** "The bash history was cleared at 02:14, which itself tells us when they left."
**Related:** PowerShell artefacts (PSReadLine history), anti-forensics, Linux forensics
**Plain:** A file that keeps a list of commands someone typed into a Linux or Mac text terminal, useful for seeing what an intruder did.
**Simple:** Like the call log on a phone, unless someone deleted it.

### DFIR (digital forensics and incident response)
**Meaning:** The combined discipline of handling security incidents and analyzing digital evidence: collecting and preserving disk, memory, log and network artifacts, reconstructing what happened, and containing and recovering from the incident.
**Usage:** "Bring in the DFIR team before anyone reimages that server."
**Related:** Incident response (IR), Order of volatility, Timeline analysis, chain of custody
**Plain:** The work of investigating cyber attacks: gathering computer evidence, figuring out what happened, and helping clean up and recover.
**Simple:** Like detectives and firefighters in one team: put out the fire, then work out who started it.

### PCAP analysis (network traffic forensics)
**Meaning:** Inspecting recorded network traffic in tools such as Wireshark, tshark or Zeek to reconstruct connections, extract files and spot malicious activity like command-and-control traffic, exfiltration or exploit attempts.
**Usage:** "PCAP analysis shows the beacon every 60 seconds to that IP, with identical payload sizes."
**Related:** packet capture (pcap), Wireshark, Zeek (network security monitor), beaconing
**Plain:** Looking through a recording of a network's traffic to see what computers said to each other, and spotting anything suspicious.
**Simple:** Like replaying a security camera recording of every car that came and went through a gate.

### Volatility (memory forensics framework)
**Meaning:** The standard open-source framework for analyzing memory dumps from Windows, Linux and macOS, using plugins such as pslist, netscan and malfind to list processes, network connections and injected code.
**Usage:** "Volatility's malfind shows injected code in explorer.exe that never touched disk."
**Related:** Memory forensics, Fileless malware evidence, Order of volatility
**Plain:** A free tool investigators use to examine a snapshot of a computer's memory, revealing running programs and hidden harmful code.
**Simple:** Like freezing a busy room and examining everyone in it, including people who never left footprints.

### auth.log / secure log
**Meaning:** The Linux text log that records authentication events such as SSH logins, sudo use and PAM messages; Debian and Ubuntu write /var/log/auth.log, while Red Hat-family systems write /var/log/secure. On systemd hosts the same events also live in the journal.
**Usage:** "Grep auth.log for 'Accepted publickey' around the incident window to see who really logged in."
**Related:** Syslog, journalctl, Brute force (password guessing), wtmp / btmp / lastlog
**Plain:** A file on Linux computers that records who logged in, who failed, and who used admin powers. Investigators read it to see who accessed a machine.
**Simple:** A building's key-card log showing every door swipe, failed swipe and master-key use.

### Autoruns
**Meaning:** A free Sysinternals tool that lists every Windows autostart location, including run keys, services, scheduled tasks, drivers and shell extensions, with signature and reputation checks. Investigators use it to spot persistence mechanisms.
**Usage:** "Hide signed Microsoft entries in Autoruns and the unsigned DLL in the Winlogon key jumps out."
**Related:** autostart locations (ASEPs), registry run key, scheduled task, persistence hunting
**Plain:** A free Windows tool that shows every program set to start automatically. It helps find malware hiding so it restarts each time the computer boots.
**Simple:** Checking every alarm clock in a house to find one someone secretly set to go off every morning.

### EVTX (Windows event log file format)
**Meaning:** The binary XML-based file format Windows uses to store event logs, such as Security.evtx, under System32\winevt\Logs. Forensic tools parse EVTX files offline to rebuild activity, even recovering records from partially cleared or damaged logs.
**Usage:** "Pull the EVTX files from the image and run them through a parser instead of trusting the live Event Viewer."
**Related:** Windows Event Logs, Eric Zimmerman tools (EZ Tools), Timeline analysis (super timeline), Log clearing (event log tampering)
**Plain:** The file type Windows uses to save its activity records. Investigators copy these files and read them with special tools to see what happened.
**Simple:** The bound notebook a security guard writes in, which you can take away and read later.

### EXIF and metadata analysis (document metadata analysis)
**Meaning:** Examining embedded metadata in images and documents, such as EXIF camera data, GPS coordinates, author names, software versions and timestamps, to establish origin, authorship and timing. Metadata can be stripped or forged, so it is corroborated with other evidence.
**Usage:** "The phishing PDF's metadata shows the same author name as last month's campaign."
**Related:** Timestomping, Timeline analysis (super timeline), Attribution, Digital forensics
**Plain:** Looking at hidden details saved inside photos and documents, like when, where and on what device they were made, to learn where a file came from.
**Simple:** Reading the date stamp and shop name printed on the back of an old photo print.

### file signature analysis (magic byte analysis)
**Meaning:** Comparing a file's header bytes (its magic number) with its extension to find files whose real type is disguised, such as an executable renamed to .jpg. Forensic and email-security tools rely on it rather than trusting names.
**Usage:** "File signature analysis flagged 'invoice.pdf' as a PE: MZ header, not %PDF."
**Related:** magic number, carving (data carving), PE format (Portable Executable), Digital forensics
**Plain:** Checking the first few bytes inside a file to learn what kind of file it really is, instead of trusting its name, which can be faked.
**Simple:** A box labelled "books" that you open and find full of fireworks; the contents, not the label, tell the truth.

### FTK Imager
**Meaning:** A free Windows tool for creating forensic images of disks, partitions and memory, and for previewing evidence with hash verification. It is widely used for first-response acquisition.
**Usage:** "Grab a RAM capture with FTK Imager first, then image the disk."
**Related:** Forensic acquisition (imaging), Bit-by-bit image (disk image), Hash verification (forensic), memory acquisition (RAM capture, WinPmem, LiME, DumpIt)
**Plain:** A free program investigators use to make exact copies of a computer's drives and memory, with checks that prove the copy matches the original.
**Simple:** A photocopier for evidence that also stamps each copy with proof it matches the original.

### KAPE (Kroll Artifact Parser and Extractor)
**Meaning:** A free Windows triage tool that collects targeted forensic artefacts, such as registry hives, event logs and browser history, from live or mounted systems in minutes, then runs parsers over them. It trades full imaging for speed.
**Usage:** "Run KAPE with the triage target on the twelve hosts tonight instead of waiting for full images."
**Related:** Eric Zimmerman tools (EZ Tools), Forensic acquisition (imaging), Registry hive, DFIR (digital forensics and incident response)
**Plain:** A free tool that quickly grabs the most useful evidence files from a computer and sorts them, so investigators can start without copying the whole drive.
**Simple:** Grabbing the receipts, diary and phone from a desk rather than moving the whole office.

### malfind (Volatility plugin)
**Meaning:** A Volatility plugin that scans process memory for regions that are executable, writable and not backed by a file on disk, a pattern typical of injected code or shellcode. Results need review because some legitimate software, like JIT engines, looks similar.
**Usage:** "malfind shows an RWX region with an MZ header inside svchost; that's injected."
**Related:** Volatility (memory forensics framework), Code injection, process hollowing, VAD (Virtual Address Descriptor, VAD tree)
**Plain:** A tool feature that searches a computer's memory for suspicious hidden code that was slipped into a running program instead of loaded from a file.
**Simple:** Finding a page glued into a library book that isn't listed in its table of contents.

### memory acquisition (RAM capture, WinPmem, LiME, DumpIt)
**Meaning:** Capturing the contents of physical RAM from a live system into a file for later analysis, using tools such as WinPmem or DumpIt on Windows and LiME or AVML on Linux. It preserves evidence like running processes, network connections and keys that disappear on shutdown.
**Usage:** "Do the memory acquisition before anyone reboots it, or the injected payload is gone."
**Related:** Memory forensics, Order of volatility, Volatility (memory forensics framework), FTK Imager
**Plain:** Copying everything in a computer's short-term memory to a file before it is switched off, because that information vanishes when power is lost.
**Simple:** Photographing a whiteboard before the cleaner wipes it at the end of the day.

### mobile forensics
**Meaning:** The acquisition and analysis of data from phones and tablets, such as messages, app databases, location history and logs, using logical, file-system or physical extraction. Encryption, secure enclaves and frequent OS updates make access methods device- and version-specific.
**Usage:** "Mobile forensics got a full file-system extraction, so we have the chat app's SQLite database."
**Related:** Digital forensics, Forensic acquisition (imaging), KnowledgeC database (knowledgeC.db), Chain of custody
**Plain:** Recovering and examining data from phones and tablets, like messages, photos and location history, for an investigation.
**Simple:** Going through someone's diary, photo album and travel tickets, all packed into one pocket-sized device.

### MRU lists (most recently used lists, RecentDocs, RunMRU)
**Meaning:** Windows registry keys, mostly in a user's NTUSER.DAT hive, that record recently opened files, typed Run commands and dialog paths in order of use. They show what a specific user accessed and roughly when.
**Usage:** "RunMRU has 'powershell -enc' typed by hand, so this wasn't just a script."
**Related:** NTUSER.DAT (user registry hive), Registry hive, Shellbags, jump list (Windows)
**Plain:** Lists Windows keeps of the files and commands a person used most recently. Investigators read them to see what someone opened or typed.
**Simple:** The "recently played" list on a music app, showing exactly what someone listened to last.

### NTUSER.DAT (user registry hive)
**Meaning:** The per-user Windows registry hive file stored in each profile folder, holding that user's settings and many activity artefacts such as MRU lists, UserAssist, typed paths and run keys. It is one of the first files collected in a user-focused investigation.
**Usage:** "Parse the suspect's NTUSER.DAT; UserAssist will show what they launched."
**Related:** Registry hive, MRU lists (most recently used lists, RecentDocs, RunMRU), Windows Registry, KAPE (Kroll Artifact Parser and Extractor)
**Plain:** A hidden file in each Windows user's folder that stores their personal settings and traces of what they did on the computer.
**Simple:** A personal locker holding someone's settings, notes and a log of what they used each day.

### plaso (log2timeline)
**Meaning:** An open-source Python framework whose log2timeline tool extracts timestamps from many artefact types, such as file systems, registry, event logs and browser history, into a single storage file, which psort then filters and exports as a super timeline.
**Usage:** "Run plaso over the image overnight and filter the super timeline to the two hours around the alert."
**Related:** Timeline analysis (super timeline), The Sleuth Kit and Autopsy (TSK), Digital forensics, EVTX (Windows event log file format)
**Plain:** A free tool that collects every dated event it can find on a computer and lines them up in one long timeline for investigators.
**Simple:** Taping every receipt, ticket and diary entry from a week onto one long wall in time order.

### pslist / psscan (Volatility process plugins)
**Meaning:** Two Volatility plugins for listing processes in a memory image: pslist walks the kernel's active process list, while psscan scans memory for process structures. A process seen by psscan but not pslist may be hidden by a rootkit or recently exited.
**Usage:** "psscan shows a process pslist doesn't; either it exited or someone unlinked it."
**Related:** Volatility (memory forensics framework), DKOM (Direct Kernel Object Manipulation), rootkit, Memory forensics
**Plain:** Two ways to list the programs that were running, from a saved copy of memory. Comparing them can reveal programs that were deliberately hidden.
**Simple:** Checking both the guest list and the actual faces in the room; anyone present but not listed slipped in.

### steganography
**Meaning:** Hiding data inside ordinary-looking carrier files, such as images, audio or video, by subtly altering bits so the presence of the message is concealed, not just its content. Attackers use it to smuggle payloads or exfiltrate data past filters.
**Usage:** "The PNG decoded fine, but the payload was hidden in the low bits via steganography."
**Related:** Anti-forensics, exfiltration, file signature analysis (magic byte analysis), Digital forensics
**Plain:** Hiding a secret message inside a normal-looking picture or sound file so nobody even suspects a message is there.
**Simple:** Writing a note in invisible ink between the lines of an ordinary postcard.

### The Sleuth Kit and Autopsy (TSK)
**Meaning:** The Sleuth Kit is an open-source library and set of command-line tools for analysing disk images and file systems such as NTFS, FAT, ext and HFS+; Autopsy is its graphical front end adding case management, keyword search, timelines and modules.
**Usage:** "Load the image into Autopsy and let keyword search run while you check the deleted files with fls."
**Related:** Digital forensics, Bit-by-bit image (disk image), carving (data carving), plaso (log2timeline)
**Plain:** Free tools for looking inside copies of hard drives, including deleted files. One part is typed commands; the other is a point-and-click program built on top.
**Simple:** A magnifying glass set and an organised case binder for going through a drive's contents.

### USN journal ($UsnJrnl, NTFS change journal)
**Meaning:** An NTFS metadata file that records changes to files and folders, such as creation, rename, deletion and data overwrite, with timestamps and reason codes. It often reveals activity, like a dropped tool later deleted, that no longer exists on disk.
**Usage:** "The USN journal shows mimi.exe created, renamed to svc.exe, then deleted within five minutes."
**Related:** $MFT (Master File Table), NTFS artefacts (file-system metadata), $LogFile (NTFS transaction log), Timeline analysis (super timeline)
**Plain:** A hidden running list Windows keeps of files being created, renamed or deleted. It can show files that existed even after they were removed.
**Simple:** A library's returns ledger that still lists a book long after it was thrown away.

### Velociraptor
**Meaning:** An open-source endpoint agent and server for digital forensics and incident response that collects artefacts and runs hunts across many machines using its own query language, VQL. It suits remote triage at fleet scale.
**Usage:** "Kick off a Velociraptor hunt for that scheduled task name across all 4,000 endpoints."
**Related:** osquery, KAPE (Kroll Artifact Parser and Extractor), Threat hunting, DFIR (digital forensics and incident response)
**Plain:** A free tool that lets investigators gather evidence from thousands of computers remotely and search them all at once for signs of an attack.
**Simple:** Sending one detective's checklist to every branch office at once and getting all the answers back by lunch.

### Volume Shadow Copies (VSS, Volume Shadow Copy Service)
**Meaning:** Windows point-in-time snapshots of a volume made by the Volume Shadow Copy Service, used for backups and file restore. Investigators recover earlier file versions from them, and ransomware routinely deletes them, often with vssadmin, before encrypting.
**Usage:** "'vssadmin delete shadows /all /quiet' on a file server is a ransomware alert, full stop."
**Related:** ransomware, backup, immutable backup, Anti-forensics
**Plain:** Automatic snapshots Windows takes of a drive so older versions of files can be brought back. Ransomware usually deletes them first so victims can't recover.
**Simple:** Photos of your bookshelf taken each week; a thief who burns the photos stops you proving what was there.

### wtmp / btmp / lastlog
**Meaning:** Binary Linux and Unix login records: wtmp holds successful logins, logouts and reboots (read with last), btmp holds failed login attempts (lastb), and lastlog keeps each account's most recent login. They support timeline and brute-force analysis but are easily tampered with.
**Usage:** "btmp has 40,000 failed root attempts, and wtmp shows one success from the same IP."
**Related:** auth.log / secure log, Brute force (password guessing), Log clearing (event log tampering), Timeline analysis (super timeline)
**Plain:** Records Linux computers keep of who logged in, who failed to log in, and when each person last signed in.
**Simple:** A building's sign-in book, a list of people turned away at the door, and each tenant's last visit date.

### $LogFile (NTFS transaction log)
**Meaning:** An NTFS metadata file that journals pending changes to file system metadata so the volume can recover after a crash. It holds a short, rolling window of very recent operations, which forensic tools parse to recover detail beyond the USN journal.
**Usage:** "$LogFile only covers a short recent window, so parse it before the box sees any more writes."
**Related:** USN journal ($UsnJrnl, NTFS change journal), $MFT (Master File Table), NTFS artefacts (file-system metadata), Journaling / copy-on-write
**Plain:** A small hidden file Windows uses to record file system changes it is about to make, so it can recover after a crash. It holds traces of very recent activity.
**Simple:** A cook's scribbled to-do list beside the stove, wiped often but showing what was just done.

### DKOM (Direct Kernel Object Manipulation)
**Meaning:** A rootkit technique that edits kernel data structures in memory, for example unlinking a process from the active process list, to hide it from tools that walk those lists. Memory forensics detects it by cross-checking lists against scans of raw memory.
**Usage:** "The process is missing from pslist but present in psscan, a classic DKOM unlink."
**Related:** rootkit, pslist / psscan (Volatility process plugins), Memory forensics, kernel mode (ring 0, supervisor mode, privileged mode)
**Plain:** A trick where malware changes the operating system's internal lists so a malicious program doesn't show up. Investigators catch it by comparing different ways of listing programs.
**Simple:** Tearing your name out of a class register while still sitting in the classroom.

### Eric Zimmerman tools (EZ Tools)
**Meaning:** A widely used free suite of Windows forensic parsers, such as MFTECmd, PECmd, EvtxECmd, RECmd and Timeline Explorer, that turn raw artefacts like the MFT, prefetch, event logs and registry into CSV for analysis.
**Usage:** "Run MFTECmd and PECmd on the triage collection and open both in Timeline Explorer."
**Related:** KAPE (Kroll Artifact Parser and Extractor), $MFT (Master File Table), Prefetch, Registry hive
**Plain:** A free set of tools that read hard-to-understand Windows evidence files and turn them into tables investigators can sort and search.
**Simple:** Translators who turn notes in a dozen strange shorthands into one neat spreadsheet.

### FSEvents (macOS file system events)
**Meaning:** macOS records of file system changes, written by the FSEvents service to the .fseventsd folder on each volume, noting paths and change types such as created, renamed or deleted. Forensic parsers use them to build file activity timelines.
**Usage:** "FSEvents shows the payload created in /tmp and the LaunchAgent plist written right after."
**Related:** USN journal ($UsnJrnl, NTFS change journal), macOS Unified Logs (unified logging system), Timeline analysis (super timeline), Digital forensics
**Plain:** Records a Mac keeps of files being created, changed or deleted. Investigators use them to see what happened to files and roughly when.
**Simple:** A doorman's notebook noting every parcel arriving, moving rooms or being thrown out.

### hiberfil.sys (hibernation file)
**Meaning:** The Windows file that stores a compressed copy of RAM when the system hibernates; with fast startup it holds the kernel session instead. Converted and analysed with memory forensics tools, it can reveal processes, connections and injected code from an earlier point in time.
**Usage:** "No live RAM capture, but hiberfil.sys from yesterday's hibernate gave us the process list."
**Related:** Memory forensics, pagefile.sys (page file), Volatility (memory forensics framework), memory acquisition (RAM capture, WinPmem, LiME, DumpIt)
**Plain:** A Windows file that saves everything in memory to disk when a laptop goes into deep sleep. Investigators can read it later to see what was running.
**Simple:** A frozen snapshot of your desk, kept in a drawer, from the moment you last left the office.

### KnowledgeC database (knowledgeC.db)
**Meaning:** A SQLite database on macOS and older iOS versions that records device and app usage, such as app in focus, screen lock state, media playing and device plug-in events, with timestamps. It helps reconstruct what a user was doing on the device.
**Usage:** "KnowledgeC shows the messaging app in focus at 22:14, matching the suspicious send."
**Related:** mobile forensics, macOS Unified Logs (unified logging system), FSEvents (macOS file system events), Timeline analysis (super timeline)
**Plain:** A hidden file on Apple devices that records which apps were used and when. Investigators use it to rebuild what someone did on the device.
**Simple:** A diary the phone writes itself: "9:05 opened maps, 9:20 played music, 9:30 screen locked."

### macOS Unified Logs (unified logging system)
**Meaning:** Apple's consolidated logging system on macOS and iOS, storing system and app log messages in compressed tracev3 files instead of plain text. Analysts query them with the log show command or parse collected logarchive bundles offline.
**Usage:** "Collect a logarchive and run 'log show --predicate' for the sudo process over the incident window."
**Related:** Syslog, FSEvents (macOS file system events), Endpoint Security Framework (ESF, macOS), KnowledgeC database (knowledgeC.db)
**Plain:** The single system Apple computers and phones use to store all their activity messages. Special commands are needed to read and search it.
**Simple:** One giant shared notebook where every app and the system jot what they did, written in shorthand.

### NSRL (National Software Reference Library)
**Meaning:** A NIST-maintained collection of hashes of known, published software files. Investigators filter evidence against its reference data set to set aside known files and focus on unknown or modified ones; a match means known, not necessarily benign.
**Usage:** "Filter against NSRL first; that drops 90 percent of the image and leaves the unknowns."
**Related:** Hash (digest), Allowlist (whitelist), Digital forensics, Evidence hashing (integrity hash)
**Plain:** A large public list of fingerprints of normal, known software files. Investigators use it to skip familiar files and focus on the unusual ones.
**Simple:** Crossing off every item in a messy room that's on the shop's standard furniture list, leaving only the odd ones.

### pagefile.sys (page file)
**Meaning:** The Windows file on disk to which the memory manager writes memory pages that are swapped out of RAM. It can hold fragments of processes, commands, URLs and credentials, and is often examined with string searches and carving.
**Usage:** "Strings in pagefile.sys turned up the attacker's full C2 URL long after the process died."
**Related:** hiberfil.sys (hibernation file), Memory forensics, carving (data carving), virtual memory (address space)
**Plain:** A Windows file used as overflow space when memory runs short. Bits of past activity can linger in it and help investigators.
**Simple:** Scrap paper from a busy desk: notes moved there to free space are still readable later.

### Recycle Bin artefacts ($I and $R files)
**Meaning:** Files Windows creates when a user deletes something to the Recycle Bin: the $I file stores the original path, size and deletion time, and the matching $R file holds the content. They show what a user deleted and when.
**Usage:** "The $I file says the spreadsheet was deleted at 17:58, two minutes before the badge-out."
**Related:** Digital forensics, NTUSER.DAT (user registry hive), Timeline analysis (super timeline), Unallocated space
**Plain:** Hidden files Windows keeps for each item in the Recycle Bin, recording where the file came from and when it was deleted.
**Simple:** A note taped to each item in the bin saying which drawer it came from and when it was thrown away.

### VAD (Virtual Address Descriptor, VAD tree)
**Meaning:** A Windows kernel structure, organised as a tree per process, that describes each region of the process's virtual memory, including its protection and any mapped file. Memory forensics walks the VAD tree to spot unbacked executable regions typical of injection.
**Usage:** "The VAD shows an executable private region with no mapped file, so start there."
**Related:** malfind (Volatility plugin), Memory forensics, virtual memory (address space), Code injection
**Plain:** A map Windows keeps for each running program describing every area of its memory, whether it holds code and where it came from. Odd areas can reveal hidden code.
**Simple:** A building floor plan labelling each room's use; a room with no label and a locked door deserves a look.

### E01 format (EnCase evidence file, Expert Witness Format)
**Meaning:** A widely supported forensic disk image format that stores the copied sectors with compression, case notes and built-in checksums plus an acquisition hash. Compared with a raw image it is smaller and can verify itself.
**Usage:** "Take the image as E01, so the hash and case number travel inside the file."
**Related:** Forensic acquisition (imaging), raw image, Hash verification (forensic), FTK Imager
**Plain:** A file type for exact disk copies used as evidence. It also carries case details and a check that nothing changed.
**Simple:** A sealed evidence bag with the label and the tamper strip built in.

### raw image (dd image, .dd, .001)
**Meaning:** A plain sector-by-sector copy of a disk or partition without metadata or compression. Almost every tool can read it, but it is as large as the source and its hash must be documented separately.
**Usage:** "Convert it to a raw image, that old carving tool can't read E01."
**Related:** E01 format, Bit-by-bit image (disk image), Hash verification (forensic), File carving
**Plain:** An exact copy of a disk in the simplest possible form, with no extra information added.
**Simple:** A plain photocopy of every page, blank ones included, with no cover sheet.

### file slack (slack space in forensics)
**Meaning:** The unused area between the end of a file and the end of its last allocated cluster. It may still hold fragments of an earlier file, so examiners search it even though normal file copies leave it out.
**Usage:** "The document is gone, but part of it survived in the file slack of a newer one."
**Related:** Unallocated space, File carving, Deleted-file recovery, Bit-by-bit image (disk image)
**Plain:** Files are stored in fixed-size blocks. The unused end of a block can still contain bits of an older file.
**Simple:** A new short song taped over a long one: at the end you still hear the old one.

### alternate data stream (ADS)
**Meaning:** An NTFS feature that lets a file carry extra named streams that normal directory listings and file sizes do not show. Windows uses one for the Mark of the Web; attackers use them to hide data.
**Usage:** "The text file looks empty, but dir /r shows an alternate data stream with an executable in it."
**Related:** Sysmon Event ID 15 (FileCreateStreamHash), Zone.Identifier, NTFS artefacts (file-system metadata), Mark of the Web (MOTW)
**Plain:** A Windows file can carry a hidden attachment that ordinary file lists do not display.
**Simple:** An envelope with a second pocket sewn inside, which the scales at the post office ignore.

### LaunchAgents and LaunchDaemons artefacts (macOS persistence)
**Meaning:** Property list files that tell macOS launchd what to start: agents run in a user session, daemons run system-wide. They are the first place to look for macOS malware persistence, together with login and background items.
**Usage:** "There is a new plist in LaunchAgents pointing to a hidden folder in the user's home."
**Related:** Autostart locations (ASEPs), persistence hunting, FSEvents (macOS file system events), launchd
**Plain:** Small settings files that tell a Mac which programs to start by itself. Malware often adds one.
**Simple:** The standing order list at a hotel desk, with one wake-up call nobody booked.

### Timesketch
**Meaning:** An open source web tool from Google for collaborative timeline analysis. Investigators upload timelines, for example from plaso, and search, tag and comment on events together.
**Usage:** "Load both hosts into Timesketch and tag every event you can tie to the intruder."
**Related:** plaso (log2timeline), Timeline analysis (super timeline), Event timeline (incident chronology)
**Plain:** A shared web page where investigators arrange events from many computers on one time line.
**Simple:** A detective's wall of dated notes, which the whole team can pin to at once.

### Hayabusa and Chainsaw (EVTX hunting tools)
**Meaning:** Two open source command line tools that search Windows event log files quickly with Sigma rules. They suit triage when logs were exported from hosts and no SIEM data exists.
**Usage:** "No SIEM at that site, so run Hayabusa over the exported logs and start with the critical hits."
**Related:** EVTX (Windows event log file format), Sigma, Windows Event Logs, Forensic triage (targeted collection)
**Plain:** Fast tools that search saved Windows logs for known signs of an attack.
**Simple:** Running a metal detector over the haystack before anyone starts pulling out straw.
