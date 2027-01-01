# Attack techniques

Attacks as defenders see, name and detect them.

### cyberattack
**Meaning:** A deliberate attempt to break into, disrupt or steal from computer systems. For responders it is usually not one event but a series of actions that leave traces in logs, and the job is to find out how far it got and stop it.
**Usage:** "Until we know whether this is a cyberattack or a broken update, treat the server as hostile."
**Related:** attack chain (kill chain stages in practice), data breach, social engineering
**Plain:** Someone is intentionally trying to get into computers, break them or take data from them. Defenders try to notice it early and shut it down.
**Simple:** A burglary of a computer system: someone looks for an open window, gets in, takes or breaks things, and leaves footprints behind.

### attack chain (kill chain stages in practice)
**Meaning:** The linked sequence of steps in one intrusion, such as a phishing mail, a run attachment, stolen passwords and then data theft. Investigators rebuild it from evidence to see what happened before and after each finding, and where it could have been stopped.
**Usage:** "We have the ransomware at the end of the attack chain, but we still don't know how they got the first login."
**Related:** lateral movement, persistence, reconnaissance, data exfiltration
**Plain:** An attack happens in steps, one leading to the next. Working out those steps shows how the intruder got in and what else may be affected.
**Simple:** Like tracing a row of fallen dominoes back to the one that was pushed first.

### phishing
**Meaning:** A deceptive message that gets someone to enter a password, approve a login or open malware. It is one of the most common alerts a security team handles: check the sender, links and attachments, find everyone who received it, and see who clicked.
**Usage:** "A user reported a phishing mail. Search all mailboxes for the same link and check who opened it."
**Related:** spear phishing (whaling), email recall (message purge, search and purge), credential theft, Received headers
**Plain:** A fake message that pretends to be from someone you trust to steal your login or infect your computer. Reporting it helps protect your colleagues.
**Simple:** A stranger in a delivery uniform asks for your house key to drop off a parcel. The uniform is the trick, the key is the goal.

### spear phishing (whaling)
**Meaning:** Phishing written for a particular person or small group, using details such as their role, projects or contacts. Whaling aims at executives. These messages often pass filters because they are few and well written, so reports from the targets matter a lot.
**Usage:** "This isn't a bulk campaign. It names our real supplier and went only to the CFO, so it's whaling."
**Related:** phishing, social engineering, domain spoofing (lookalike domain, typosquat domain)
**Plain:** A scam message made just for you, mentioning things that make it believable. When the target is a boss, it is called whaling.
**Simple:** Ordinary phishing is a flyer in every mailbox. Spear phishing is a handwritten letter that mentions your dog by name.

### smishing and vishing
**Meaning:** Phishing by text message (smishing) and by voice call (vishing). Both often reach private phones that company tools don't monitor, so the security team depends on the target reporting the number, the wording and anything they gave away.
**Usage:** "Someone is vishing staff and posing as the help desk, so warn everyone before the next call."
**Related:** phishing, callback phishing (TOAD), social engineering, SIM swapping
**Plain:** Scams sent by text message or done over the phone, trying to get codes, passwords or money from you.
**Simple:** The same con as a fake email, only now the con artist texts your pocket or talks in your ear.

### quishing (QR code phishing)
**Meaning:** Phishing that hides the link in a QR code, often inside an email or on a printed sign. The victim scans it with a phone, which moves the visit away from the monitored computer and its web filters, so defenders need mail scanning that reads codes and sign-in logs.
**Usage:** "The mail has no link at all, only a QR code for a fake MFA reset. That's quishing."
**Related:** phishing, token theft (stolen refresh token), mobile threat defense (MTD)
**Plain:** A scam that asks you to scan a square barcode, which opens a fake website on your phone.
**Simple:** A sticker with a different QR code pasted over the one on a parking meter, sending your payment to someone else.

### callback phishing (TOAD)
**Meaning:** A phishing email without links or attachments that asks the reader to call a number, for example to cancel a fake invoice. On the phone the attacker talks the victim into installing remote access software. TOAD stands for telephone-oriented attack delivery.
**Usage:** "Mail filters saw nothing bad because it's callback phishing, so check whether anyone called that number."
**Related:** smishing and vishing, RMM tool abuse (AnyDesk, ScreenConnect abuse), social engineering
**Plain:** An email that gets you to phone the criminals yourself. Once you are talking, they guide you into giving them access to your computer.
**Simple:** A fake parking ticket with a "helpline" number. You call to complain, and the friendly voice asks for your card details.

### ClickFix (fake CAPTCHA, paste-and-run lure)
**Meaning:** A lure where a web page or message shows a fake error or human check and tells the visitor to paste and run a command that is already on the clipboard. Defenders watch for script hosts or shells started by the user right after browsing.
**Usage:** "PowerShell was launched from the Run box seconds after a page visit, which looks like ClickFix."
**Related:** social engineering, fileless attack, LOLBins (living-off-the-land binaries, LOLBAS, GTFOBins), infostealer (stealer malware)
**Plain:** A website asks you to "fix" something or prove you're human by pasting text into your computer. That text is really a command that installs malware.
**Simple:** A stranger says the door is stuck and asks you to press a button for them. The button opens your own safe.

### social engineering
**Meaning:** Getting people to do something that helps an attacker, such as telling a help desk to reset a password while posing as a locked-out employee. No software flaw is needed, so defense relies on identity checks, clear procedures and watching what happens after resets.
**Usage:** "The help desk reset MFA for a caller who only knew the employee number. That was social engineering."
**Related:** smishing and vishing, deepfake fraud (voice cloning), MFA method tampering (attacker-registered device), phishing
**Plain:** Tricking people instead of breaking into computers, for example by pretending to be a colleague who urgently needs help.
**Simple:** Instead of picking the lock, the intruder carries a big box and waits for a polite person to hold the door.

### MFA fatigue (push bombing)
**Meaning:** An attacker who already has the password triggers login approval prompts over and over until the user taps approve. Logs show many denied or ignored prompts followed by a success. Number matching and limits on prompts reduce the risk. MFA means multi-factor authentication.
**Usage:** "Twenty denied pushes overnight and then one approval from a new device: that's MFA fatigue."
**Related:** account takeover (ATO), credential stuffing, MFA method tampering (attacker-registered device)
**Plain:** Your phone keeps asking "is this you logging in?" until you say yes to make it stop. The person logging in is the attacker.
**Simple:** Someone rings your doorbell again and again at night until you buzz them in just to get some sleep.

### SIM swapping
**Meaning:** Fraud where an attacker persuades or bribes a phone provider to move a victim's number to a new SIM card. Calls and text codes then reach the attacker. Responders look for password resets around the time the victim's phone lost service, and move them off SMS codes.
**Usage:** "The user lost signal an hour before the bank login, so check with the carrier for a SIM swap."
**Related:** account takeover (ATO), social engineering, password reset vs session revocation
**Plain:** A criminal gets your phone number transferred to their phone, so the security codes meant for you arrive on theirs.
**Simple:** Someone files a change of address in your name, and your mail with all its codes now lands in their mailbox.

### credential stuffing
**Meaning:** Automated login attempts using username and password pairs leaked from other services. In logs it appears as failures across many accounts, often from many addresses, with a few successes. Those successful accounts are the ones to reset and investigate.
**Usage:** "Thousands of accounts with one or two tries each points to credential stuffing, not brute force."
**Related:** brute force attack, account takeover (ATO), data breach, identity detection (risky sign-in rule)
**Plain:** Attackers try passwords stolen from one website on many other sites, hoping you used the same one twice.
**Simple:** Someone finds keys labeled with people's names and tries each person's key on their office, locker and garage too, hoping they used one key for everything.

### brute force attack
**Meaning:** Repeatedly guessing passwords until one works. A detection usually counts many failed logins against an account in a short time, and raises the priority sharply when a success follows. Password spraying, a few common passwords across many accounts, needs a separate rule.
**Usage:** "Five hundred failures on the admin account and then a success, so treat the brute force as successful."
**Related:** credential stuffing, failure sub status code (0xC000006A), identity detection (risky sign-in rule)
**Plain:** Trying one password after another until the right one opens the account. The flood of wrong attempts gives it away.
**Simple:** Turning a bike combination lock through every number until it clicks open.

### account takeover (ATO)
**Meaning:** A state where an attacker controls a real user's account, so their actions look legitimate. Responders check unusual sign-ins, new mailbox rules, added login methods and connected apps, then revoke sessions and reset credentials together.
**Usage:** "This is an account takeover, so don't just change the password, kill the sessions and check the inbox rules."
**Related:** account compromise investigation, mailbox rule abuse (malicious inbox rule), session hijacking (cookie theft)
**Plain:** Someone else is logged in as you and can read and send things in your name.
**Simple:** A stranger is wearing your staff badge. Doors open for them, and colleagues assume it is you.

### credential theft
**Meaning:** Stealing anything that proves identity, such as passwords, password hashes, tickets, tokens or keys, to log in later. After confirming it, the team has to assume every secret on that machine is exposed and replace it.
**Usage:** "The malware ran as admin for a day, so treat it as credential theft and rotate everything that was used there."
**Related:** credential dumping, infostealer (stealer malware), secrets rotation (key rotation after breach), phishing
**Plain:** Criminals take the things that let you log in, so they can come back later pretending to be you.
**Simple:** Not breaking in today, but quietly copying the keys to use whenever it suits them.

### credential dumping
**Meaning:** Extracting stored secrets from a compromised system, for example from the memory of the LSASS process, the registry hives or the domain database. Defenders alert on unusual programs reading LSASS and protect it with features such as Credential Guard.
**Usage:** "An unsigned tool opened a handle to lsass.exe, so assume credential dumping on that host."
**Related:** system process (svchost.exe, lsass.exe), pass-the-hash (PtH), DCSync, credential theft
**Plain:** An attacker scoops up the passwords and login data a computer has saved or is holding while it runs.
**Simple:** Emptying the whole key cabinet at the front desk instead of stealing one key from one guest.

### infostealer (stealer malware)
**Meaning:** Malware that quickly collects saved browser passwords, session cookies, crypto wallets and files, then sends them out. It may run only briefly, so cleaning the machine is not enough: every stored password and active session has to be reset.
**Usage:** "The laptop is reimaged, but the infostealer already had the cookies, so revoke all sessions."
**Related:** session hijacking (cookie theft), credential theft, malvertising (SEO poisoning)
**Plain:** A program that grabs the passwords and logins saved on your computer and sends them to criminals, often within minutes.
**Simple:** A pickpocket who empties your wallet in seconds. Catching them later doesn't get the card details back.

### session hijacking (cookie theft)
**Meaning:** Reusing a stolen session cookie to act as a user who already logged in, which skips the password and MFA. It is noticed when one session suddenly appears from a different network, device or browser. The fix is to revoke sessions and clean the source device.
**Usage:** "The same session ID is used from two countries, which smells like cookie theft."
**Related:** token theft (stolen refresh token), infostealer (stealer malware), password reset vs session revocation
**Plain:** A website remembers you are logged in with a small file. If someone copies it, the site thinks they are you.
**Simple:** A festival wristband cut off your arm and glued onto someone else's. The guard sees the band and waves them through.

### token theft (stolen refresh token)
**Meaning:** Taking an access or refresh token issued by a cloud identity service and using it to reach data without a password. A refresh token can keep producing new access for a long time. Look for token use from unfamiliar devices or networks, then revoke it.
**Usage:** "No failed logins and no MFA prompt, just mail access from a new network. Check for a stolen refresh token."
**Related:** session hijacking (cookie theft), OAuth app detection (suspicious app consent), cloud account compromise
**Plain:** Apps keep a digital pass so you don't log in every time. A thief with that pass gets in without knowing your password.
**Simple:** A hotel key card that also prints new key cards. Changing your booking password doesn't switch off the card in the thief's pocket.

### pass-the-hash (PtH)
**Meaning:** Logging in over the network with a stolen NTLM password hash instead of the password. Defenders look for NTLM network logons by privileged accounts from unexpected machines. Unique local admin passwords and limiting NTLM reduce how far a stolen hash reaches.
**Usage:** "The admin account used NTLM from a receptionist's PC, which looks like pass-the-hash."
**Related:** credential dumping, pass-the-ticket, lateral movement, NTLM relay
**Plain:** Windows stores a scrambled form of your password. An attacker can sometimes use that scrambled form to log in, without ever learning the password.
**Simple:** A copied fingerprint that opens the door. The thief never needs to know anything about you, the copy is enough.

### pass-the-ticket
**Meaning:** Copying a Kerberos ticket from one machine's memory and using it on another to act as its owner. Signs include ticket use from a host where that user never signed in. Purging tickets and resetting the account's password are part of the cleanup.
**Usage:** "The ticket for the backup admin is being used from a workstation they never touched, so suspect pass-the-ticket."
**Related:** golden ticket (silver ticket), pass-the-hash (PtH), credential dumping
**Plain:** Company computers hand out temporary digital passes. A thief can copy one and use it elsewhere until it expires.
**Simple:** Taking someone's day ticket for the train and riding with it while it is still valid.

### golden ticket (silver ticket)
**Meaning:** Kerberos tickets forged with stolen keys. A golden ticket uses the domain's krbtgt key and can claim any identity, while a silver ticket uses a service account key and works for that service only. Odd lifetimes or encryption types can give them away.
**Usage:** "If krbtgt was dumped, plan to reset it twice, or a golden ticket keeps working."
**Related:** pass-the-ticket, DCSync, credential dumping
**Plain:** With a stolen master key, an attacker can print their own passes. A golden one opens nearly everything, a silver one opens a single service.
**Simple:** A stolen official stamp: the golden one approves any document in the company, the silver one only one department's forms.

### DCSync
**Meaning:** An attack where an account with replication rights asks a domain controller for password data as if it were another domain controller. It shows up in directory access events when the requester is not a real domain controller. Tightly limit who holds those rights.
**Usage:** "A normal user account requested directory replication from a laptop. That's DCSync, escalate now."
**Related:** Event ID 4662 (directory service access), credential dumping, golden ticket (silver ticket)
**Plain:** An intruder pretends to be one of the servers that holds all company logins and asks for a copy of them.
**Simple:** Someone calls head office claiming to be a branch and asks them to send over the whole staff key list.

### AS-REP roasting
**Meaning:** Requesting Kerberos login replies for accounts that don't require pre-authentication, then cracking them offline to recover passwords. Domain controller ticket requests without pre-authentication reveal it. The fix is to require pre-authentication and use long passwords.
**Usage:** "Find every account with pre-auth disabled, because those are open to AS-REP roasting."
**Related:** brute force attack, pass-the-ticket, credential theft
**Plain:** Some accounts skip an identity check, so anyone can ask for a locked message tied to their password and try to unlock it at home.
**Simple:** A clerk hands a locked cash box to anyone who names an account holder. The thief can work on the lock for weeks in private.

### NTLM relay
**Meaning:** An attacker in the middle forwards a victim's NTLM login exchange to another server and is accepted there as the victim, without cracking any password. Signing requirements, channel binding and turning off NTLM where possible prevent it.
**Usage:** "The logon came from an IP that doesn't match the computer name, so check for NTLM relay."
**Related:** pass-the-hash (PtH), ARP spoofing (adversary on the local network), lateral movement
**Plain:** The attacker passes your login along to a different server while you think you are talking to something else, and gets in as you.
**Simple:** A go-between repeats the guard's question to you, then repeats your answer to the guard, and walks through the gate.

### privilege escalation
**Meaning:** Gaining more rights than the compromised account had, such as local administrator, SYSTEM or domain admin, through a flaw or a misconfiguration. During an investigation it marks the point where the damage can grow, so find when it happened and what was done after.
**Usage:** "The web service account is suddenly in the local administrators group, so we're looking at privilege escalation."
**Related:** UAC bypass, lateral movement, BYOVD (bring your own vulnerable driver), persistence
**Plain:** An intruder who got in with limited access finds a way to get the powers of an administrator.
**Simple:** A visitor with a guest badge finds the facility manager's badge lying around and can now open every room.

### lateral movement
**Meaning:** Moving from one compromised machine to others inside the network, using stolen logins and remote tools such as RDP, SMB or WinRM. Defenders trace new logon paths between hosts, and every reached machine joins the scope of the incident.
**Usage:** "We isolated the first laptop, but there was lateral movement to two file servers before that."
**Related:** RDP attack (exposed Remote Desktop), SMB lateral movement (PsExec detection), pass-the-hash (PtH)
**Plain:** After breaking into one computer, the attacker hops to others in the same company to reach something valuable.
**Simple:** A burglar who got into the mailroom and now walks from office to office looking for the safe.

### persistence
**Meaning:** Whatever an attacker sets up to keep access after reboots, logoffs or password changes, such as services, scheduled tasks, extra accounts, app registrations or SSH keys. Cleanup must find every one, or the attacker simply returns.
**Usage:** "We removed the malware, but have we checked every persistence spot on that box?"
**Related:** scheduled task persistence (cron job persistence), WMI persistence (WMI event subscription), backdoor, re-compromise (reinfection)
**Plain:** The tricks an intruder uses to stay in, even after the computer restarts or someone changes a password.
**Simple:** A burglar who leaves the basement window unlatched and hides a spare key under a pot before leaving.

### defense evasion
**Meaning:** Attacker actions meant to avoid being seen or stopped, such as clearing logs, disabling security tools, renaming programs or running inside trusted processes. The attempts themselves make good detections, because normal users rarely do these things.
**Usage:** "Log clearing and then silence from the sensor is defense evasion, so isolate the host."
**Related:** EDR evasion (EDR killer), AMSI bypass, masquerading process name (svch0st), security tool disabled alert
**Plain:** Everything an attacker does to hide from security software or to switch it off.
**Simple:** A shoplifter who turns the camera to the wall. The sudden view of plaster is a clue in itself.

### discovery (internal reconnaissance)
**Meaning:** The phase where an intruder who is already inside lists users, groups, computers, shares and security tools to plan the next step. Single commands look like admin work, so detections watch for many of them in a short burst from an unusual account.
**Usage:** "An HR user ran a string of domain listing commands in two minutes, which is classic discovery."
**Related:** reconnaissance, lateral movement, privilege escalation
**Plain:** Once inside, the intruder looks around to learn what computers, accounts and files exist.
**Simple:** A burglar walking through the dark house opening every cupboard to see where the good things are.

### reconnaissance
**Meaning:** Collecting information about a target before attacking, such as staff names, email formats, exposed servers and software versions. Much of it happens on public sources you can't see, so defenders reduce what is exposed and watch for scans against their own systems.
**Usage:** "Our job ads list every product we run, which is free reconnaissance for anyone interested."
**Related:** discovery (internal reconnaissance), port scan (network scanning), spear phishing (whaling)
**Plain:** The research an attacker does before striking, to learn who works somewhere and which doors might be weak.
**Simple:** A thief watching a house for a week to learn when everyone leaves, before going near the door.

### execution (ATT&CK execution tactic)
**Meaning:** The ATT&CK tactic covering ways attacker code gets to run on a system, such as scripts, a user opening a file, services or scheduled tasks. Process creation logs with command lines are the main evidence.
**Usage:** "The mail was the access, but execution happened when the user opened the script inside the archive."
**Related:** persistence, Event ID 4688 vs Sysmon Event ID 1, fileless attack
**Plain:** The moment the attacker's program actually starts running on a computer. ATT&CK is a public catalog of attacker behavior.
**Simple:** A letter with instructions is harmless in the envelope. Execution is when someone follows them.

### data staging
**Meaning:** Gathering files in one place, often compressing and encrypting them, before sending them out. Large new archives in odd folders, or archive tools run by server accounts, can catch the theft while the data is still inside.
**Usage:** "There's a huge password-protected archive in a temp folder on the file server, so they're staging data."
**Related:** data exfiltration, mass file download alert, discovery (internal reconnaissance)
**Plain:** Before stealing files, attackers often pile them up and pack them into one bundle.
**Simple:** A thief stacking boxes by the back door before the van arrives. Spot the stack and you can still stop it.

### data exfiltration
**Meaning:** Unauthorized transfer of data out of the organization, for example to cloud storage, over web traffic or to a personal mail account. Responders use proxy, firewall and cloud logs to establish what left, how much and when, which drives legal notification.
**Usage:** "Forty gigabytes went to a file sharing site overnight, so open it as data exfiltration."
**Related:** data staging, data breach, DNS tunneling, command and control (C2, C&C)
**Plain:** Stolen information being sent out of the company to somewhere the attacker controls.
**Simple:** The moment the boxes are carried out of the building and loaded into someone else's truck.

### command and control (C2, C&C)
**Meaning:** The communication channel through which an attacker sends instructions to compromised machines and gets results back. It often uses ordinary web or DNS traffic. Blocking its domains and addresses cuts the attacker off, and searching logs for them finds other infected hosts.
**Usage:** "Pull every host that talked to that C2 domain in the last month."
**Related:** beaconing, C2 framework (Cobalt Strike, Sliver), sinkhole (DNS sinkhole)
**Plain:** The hidden line infected computers use to phone their attacker for orders.
**Simple:** An earpiece a cheater wears in an exam, connected to someone outside telling them what to do next.

### C2 framework (Cobalt Strike, Sliver)
**Meaning:** A ready-made toolkit with a server and implants for controlling compromised machines, built for authorized testing and also used by criminals. Default settings, certificates and memory patterns leave recognizable traces that defenders can write detections for.
**Usage:** "The certificate matches a default C2 framework setup, so check who else connects to it."
**Related:** Cobalt Strike beacon, beaconing, command and control (C2, C&C)
**Plain:** A software package for remotely steering hacked computers. Security testers use it with permission, attackers without it.
**Simple:** A model airplane kit: one remote controller and many planes. Knowing the kit helps you recognize its planes.

### Cobalt Strike beacon
**Meaning:** The implant of the commercial testing tool Cobalt Strike, often abused through cracked copies. It checks in with its server on a set interval and can run largely in memory. Defenders hunt it with memory scans, network patterns and extraction of its configuration.
**Usage:** "Memory scanning hit on a Cobalt Strike beacon inside a normal Windows process."
**Related:** C2 framework (Cobalt Strike, Sliver), beaconing, process injection
**Plain:** A small hidden program on a hacked computer that regularly asks the attacker what to do.
**Simple:** A planted walkie-talkie that clicks on every so often and waits for instructions.

### beaconing
**Meaning:** Repeated check-ins from an infected machine to its controller. In network logs it shows as connections to one destination at regular intervals with similar sizes, often with random jitter added. Hunting for that rhythm finds malware that no signature knows.
**Usage:** "This host calls the same unknown domain about every sixty seconds, day and night. Looks like beaconing."
**Related:** command and control (C2, C&C), Cobalt Strike beacon, DNS tunneling
**Plain:** A hacked computer quietly contacts the attacker again and again, like clockwork.
**Simple:** A phone that texts the same unknown number every few minutes, even at three in the morning.

### DNS tunneling
**Meaning:** Hiding commands or stolen data inside DNS lookups to a domain the attacker controls. It gets past networks that block other traffic. Long, random-looking names, unusual record types and a very high number of queries to one domain reveal it.
**Usage:** "One workstation made thousands of lookups for long gibberish subdomains, so check for DNS tunneling."
**Related:** data exfiltration, command and control (C2, C&C), sinkhole (DNS sinkhole)
**Plain:** Computers constantly ask for the address behind website names. Attackers can smuggle information out inside those questions. DNS is the internet's address book.
**Simple:** Passing a secret out of a locked office by hiding it in the names you ask the operator to look up.

### web shell
**Meaning:** A script an attacker places on a web server so that web requests run commands there. Typical signs are new files in web folders and the web server process starting shells. Remove it, but also find the flaw or login that let it be uploaded.
**Usage:** "The web server process just spawned a command prompt, so look for a web shell in the upload folder."
**Related:** reverse shell, web server compromise (website defacement), remote code execution (RCE), backdoor
**Plain:** A hidden page on a website that lets an intruder control the server by visiting it.
**Simple:** A secret intercom someone installed in your wall. Anyone who knows the button can give orders inside the house.

### reverse shell
**Meaning:** A command line session that the victim machine opens outward to the attacker, which gets around firewalls that block incoming connections. Detections look for shells or script interpreters with network connections, especially when started by a server application.
**Usage:** "A shell on the app server holds an open connection to an outside address. Treat it as a reverse shell."
**Related:** web shell, command and control (C2, C&C), parent and child process
**Plain:** Instead of the attacker knocking on the computer's door, the computer is made to call the attacker and take orders.
**Simple:** A visitor can't get past reception, so someone inside phones them and types whatever they dictate.

### backdoor
**Meaning:** A hidden way back into a system that bypasses normal login, left by an attacker or planted in software. It may be a program, an extra account or a changed component, and responders must search for it before declaring the incident closed.
**Usage:** "They added a backdoor service account on day two, so resetting only the phished user won't help."
**Related:** persistence, web shell, rootkit, re-compromise (reinfection)
**Plain:** A secret entrance that lets someone return without using the front door or a normal password.
**Simple:** A builder who keeps one loose board in the fence that only they know about.

### rootkit
**Meaning:** Malware that hides itself and other items by tampering with the operating system, often in the kernel or boot process. Tools running on that system may report false results, so responders examine memory or the disk from outside and usually rebuild the machine.
**Usage:** "The process is in the memory image but not in the task list, which points to a rootkit."
**Related:** BYOVD (bring your own vulnerable driver), kernel (kernel-level visibility), Process memory dump
**Plain:** Deeply hidden malware that changes what the computer tells you, so it stays invisible.
**Simple:** A thief who has also tampered with the security monitor, so the guard sees an empty hallway while they walk through it.

### process injection
**Meaning:** Running attacker code inside another, legitimate process so its actions appear to come from a trusted program. EDR sensors detect the telltale sequence of one process writing into another's memory and starting execution there.
**Usage:** "Notepad is making outbound connections, so something was probably injected into it."
**Related:** process hollowing, DLL injection, API hooking (userland hooks), defense evasion
**Plain:** Malicious code sneaks inside a normal program and acts under its name.
**Simple:** An impostor who doesn't forge a uniform but climbs into a real delivery truck and drives its route.

### process hollowing
**Meaning:** A form of injection where a normal program is started paused, its code in memory is replaced with malicious code, and it is then resumed. The name and path look right, so analysts compare the memory contents with the file on disk.
**Usage:** "The process has a clean path but its memory doesn't match the file, which suggests hollowing."
**Related:** process injection, masquerading process name (svch0st), Process memory dump
**Plain:** The attacker starts an innocent program, scoops out its insides and puts their own code in its place.
**Simple:** A book with its pages cut out and something else hidden inside. The cover on the shelf looks completely normal.

### DLL sideloading (DLL search order hijacking)
**Meaning:** Placing a malicious library where a trusted program will load it instead of the real one, often by copying a signed program and the fake DLL into one folder. Detections look for signed programs in odd locations loading unsigned libraries.
**Usage:** "A signed updater is running from a temp folder and loading an unsigned DLL, that's sideloading."
**Related:** DLL injection, defense evasion, cmdline and dlllist (Volatility plugins)
**Plain:** A trusted program picks up a fake helper file lying next to it and runs the attacker's code. A DLL is a shared code file on Windows.
**Simple:** A cook grabs the jar labeled salt that sits closest, not checking that someone swapped the one on the counter.

### DLL injection
**Meaning:** Forcing an already running process to load a library chosen by someone else, so its code runs with that process's identity and rights. Security products do it too, so analysts judge the source, signature and target, especially sensitive targets like LSASS.
**Usage:** "An unknown process created a remote thread in the browser and loaded its own DLL."
**Related:** process injection, DLL sideloading (DLL search order hijacking), API hooking (userland hooks)
**Plain:** One program pushes extra code into another program that is already running.
**Simple:** Slipping a new page into a speaker's notes mid-speech, so they read your words with their own voice.

### LOLBins (living-off-the-land binaries, LOLBAS, GTFOBins)
**Meaning:** Legitimate programs already on a system that attackers use for downloading, running code or stealing data, such as certutil or rundll32. LOLBAS lists Windows examples and GTFOBins Unix ones. Detection depends on unusual arguments, parents and users.
**Usage:** "Blocking certutil outright breaks things, so alert when it downloads from the internet."
**Related:** fileless attack, defense evasion, brittle detection
**Plain:** Attackers use the computer's own built-in tools, so nothing obviously new or suspicious has to be installed.
**Simple:** A burglar who brings no tools and uses the crowbar already hanging in your garage.

### fileless attack
**Meaning:** An attack that runs mainly in memory or through scripts and built-in tools, leaving few or no malware files on disk. Script logging, command lines and memory capture provide the evidence, so rebooting before collecting can destroy much of it.
**Usage:** "The disk scan is clean because it was fileless, so grab the script block logs and memory first."
**Related:** LOLBins (living-off-the-land binaries, LOLBAS, GTFOBins), PID (process ID, process GUID), Process memory dump
**Plain:** Malware that avoids saving itself as a normal file, which makes it harder to find.
**Simple:** Instructions whispered and followed, never written down. Searching the drawers finds no note.

### malicious macro (Office macro malware)
**Meaning:** Code inside an Office document that downloads or starts malware once the user enables it. A typical detection is Word or Excel spawning a command shell or script host. Blocking macros in files from the internet removes most of the risk.
**Usage:** "Excel started PowerShell right after the attachment was opened, so it's a malicious macro."
**Related:** phishing, attack surface reduction rules (ASR rules), parent and child process
**Plain:** A document with a hidden mini program that harms your computer if you allow it to run.
**Simple:** A birthday card that plays a tune when opened, except this one quietly unlocks your back door.

### HTML smuggling
**Meaning:** Delivering a malicious file by having script on a web page or HTML attachment assemble it inside the browser. No complete file crosses the network for gateways to scan, so detection happens on the endpoint when the file is written or opened.
**Usage:** "The gateway only saw an HTML attachment, but the browser then saved a disk image. Classic smuggling."
**Related:** phishing, drive-by download (watering hole attack), download history (HostUrl)
**Plain:** A web page builds a harmful file on your own computer from pieces, so it slips past checks along the way.
**Simple:** Furniture carried in as flat parts and assembled in the living room, after the doorman saw only harmless boards.

### malvertising (SEO poisoning)
**Meaning:** Using paid ads or manipulated search rankings to lead people to fake download pages, often imitating popular tools. Investigators check the browser history around the infection to find the search and the ad, then block the domain.
**Usage:** "They searched for a PDF tool, clicked the top ad and got a stealer. Block that domain."
**Related:** infostealer (stealer malware), drive-by download (watering hole attack), browser history analysis
**Plain:** Fake ads or search results that look like the program you want but give you malware.
**Simple:** A fake shop sign placed right in front of the real bakery, so hungry people walk into the wrong door.

### drive-by download (watering hole attack)
**Meaning:** Infection that starts from visiting a website, through a browser flaw or a deceptive prompt. In a watering hole attack, the attacker compromises a site that the intended targets already visit. Proxy logs show who else loaded the page.
**Usage:** "Three engineers got infected after reading the same industry forum, so suspect a watering hole."
**Related:** malvertising (SEO poisoning), HTML smuggling, browser history analysis
**Plain:** Just visiting a tampered website can start an infection. Attackers sometimes pick a site their targets like.
**Simple:** Poisoning the one water spot the animals already go to, instead of chasing each of them.

### supply chain attack
**Meaning:** Reaching victims through something they already trust, such as a vendor's software update, a library or a managed service provider. The first signs are often a trusted program behaving strangely, so knowing where each component is installed is essential for scoping.
**Usage:** "The signed update started talking to a new domain, so we may be inside a supply chain attack."
**Related:** supply chain incident (vendor breach response), malicious package (typosquatting, npm or PyPI malware), C2 framework (Cobalt Strike, Sliver)
**Plain:** Instead of attacking you directly, criminals tamper with a product or service you rely on.
**Simple:** Rather than breaking into every home, someone contaminates the delivery at the bottling plant.

### malicious package (typosquatting, npm or PyPI malware)
**Meaning:** A fake or hijacked library in a public registry that runs code on install or import, often to steal tokens and keys from developer machines and build servers. Response means finding where it was installed and rotating every secret reachable there.
**Usage:** "One letter off from the real package, and it read our environment variables during install. Rotate the CI tokens."
**Related:** supply chain attack, secrets rotation (key rotation after breach), leaked access key (exposed cloud credentials)
**Plain:** A harmful add-on that developers download by mistake, often because its name looks almost like a popular one.
**Simple:** A counterfeit spare part with a nearly identical label. Once fitted, it reports back to the counterfeiter.

### RMM tool abuse (AnyDesk, ScreenConnect abuse)
**Meaning:** Attackers installing or hijacking remote monitoring and management software, which is signed and often allowed, to get hands-on access. Keep a list of the remote tools your company approves and alert on any other, or on approved ones connecting from unknown accounts.
**Usage:** "We don't use AnyDesk here, so why is it installed on the finance PC?"
**Related:** callback phishing (TOAD), application control (application allowlisting, WDAC, AppLocker), persistence
**Plain:** Criminals use the same remote help programs that IT support uses, because security software tends to trust them.
**Simple:** A stranger in the building wearing a real maintenance uniform. The question is whether anyone actually ordered maintenance.

### BYOVD (bring your own vulnerable driver)
**Meaning:** Installing a legitimately signed driver with a known flaw and abusing it to gain kernel rights, often to stop security tools. Watch for new driver loads by unusual processes, and use vulnerable driver blocklists.
**Usage:** "An old hardware utility driver was loaded minutes before the sensor went quiet. That's BYOVD."
**Related:** EDR evasion (EDR killer), kernel (kernel-level visibility), security tool disabled alert
**Plain:** Attackers bring along an official but faulty system component and use its flaw to switch off protection.
**Simple:** Bringing in a genuine, approved old lift key that happens to open the control room too.

### EDR evasion (EDR killer)
**Meaning:** Attempts to blind, bypass or stop the endpoint detection agent, for example with tools that end its processes or cut its network connection. A host that suddenly stops reporting deserves an alert. EDR means endpoint detection and response.
**Usage:** "Three servers stopped sending heartbeats within a minute, so assume an EDR killer until proven otherwise."
**Related:** BYOVD (bring your own vulnerable driver), defense evasion, security tool disabled alert
**Plain:** Attackers try to switch off or trick the security program that watches a computer.
**Simple:** Cutting the wire to the alarm before touching anything. A silent alarm panel should worry you.

### AMSI bypass
**Meaning:** Tampering with the Windows Antimalware Scan Interface so that script content is no longer checked before it runs. The tampering often shows in script logs or as memory changes in the scripting process, and seeing it is a strong warning on its own.
**Usage:** "The script block log shows an AMSI bypass right before the real payload, so raise the severity."
**Related:** defense evasion, fileless attack, EDR evasion (EDR killer)
**Plain:** Windows lets security software inspect scripts before they run. Attackers try to disable that inspection, which can itself be noticed.
**Simple:** Putting tape over the scanner at the entrance. Anyone who checks sees the tape and knows something is up.

### UAC bypass
**Meaning:** Getting a program to run with full administrator rights without showing the User Account Control consent prompt, by abusing trusted Windows components. Detections watch for those components spawning unexpected elevated processes. Daily accounts without admin rights limit the impact.
**Usage:** "A built-in Windows tool launched an elevated shell with no prompt, which looks like a UAC bypass."
**Related:** privilege escalation, parent and child process, LOLBins (living-off-the-land binaries, LOLBAS, GTFOBins)
**Plain:** Windows normally asks "do you want to allow this?" before a program makes big changes. Attackers find ways to skip the question.
**Simple:** Slipping through the staff door behind a trusted employee, so nobody asks to see your badge.

### shadow copy deletion (vssadmin)
**Meaning:** Removing Windows Volume Shadow Copies, the local snapshots used for restoring files, often with built-in tools such as vssadmin. Ransomware commonly does this just before encrypting, so this alert deserves immediate action.
**Usage:** "Shadow copies were just deleted on the file server. Isolate it now, ask questions after."
**Related:** mass file rename alert (encryption activity), backup restore test, LOLBins (living-off-the-land binaries, LOLBAS, GTFOBins)
**Plain:** Windows keeps earlier versions of files to restore. Ransomware wipes them so you can't undo its damage.
**Simple:** Someone shredding all the photocopies just before setting fire to the originals.

### RDP attack (exposed Remote Desktop)
**Meaning:** Abuse of Remote Desktop Protocol, either password guessing against a server open to the internet or stolen logins used to hop between internal machines. Remove direct internet exposure, require MFA through a gateway and review remote logon events.
**Usage:** "That server has RDP open to the world and thousands of failed logons. Close it today."
**Related:** brute force attack, lateral movement, Event ID 21 / 1149 (RDP session events), RDP bitmap cache
**Plain:** Remote Desktop lets you use a computer from far away. If it is open to anyone, attackers try to log in too.
**Simple:** A back door facing a public street. People walk past and try the handle all day.

### SMB lateral movement (PsExec detection)
**Meaning:** Running programs on another machine by copying them to an administrative share over SMB and starting them as a service, as PsExec does. The target logs a network logon, share access and a new service, which makes a solid detection chain.
**Usage:** "A new service with a random name appeared right after an admin share connection. Check for PsExec-style movement."
**Related:** lateral movement, pass-the-hash (PtH), Windows Security log
**Plain:** An attacker uses Windows file sharing to place a program on another computer and start it remotely.
**Simple:** Using the internal mail chute to send a wind-up robot into another office, then setting it off.

### WMI persistence (WMI event subscription)
**Meaning:** A trigger stored in Windows Management Instrumentation that runs a command when a condition occurs, such as at startup or on a timer. It leaves no startup folder entry, so look for new event filters, consumers and bindings, which Sysmon can record.
**Usage:** "The malware keeps coming back after reboot, so list the WMI event subscriptions."
**Related:** persistence, scheduled task persistence (cron job persistence), fileless attack
**Plain:** A hidden rule inside Windows that restarts the malware whenever something happens, like the computer turning on.
**Simple:** A smart home rule nobody noticed: every time the lights go on, unlock the back door.

### scheduled task persistence (cron job persistence)
**Meaning:** A Windows scheduled task or Linux cron job created by an attacker to run their program repeatedly or at startup. Review new tasks for odd paths, encoded commands and misleading names, and compare them with what is normal on that host.
**Usage:** "There's a task called Updater that runs a script from a temp folder every ten minutes."
**Related:** persistence, ScheduledTasks registry (TaskCache), WMI persistence (WMI event subscription)
**Plain:** An attacker sets a timer on the computer that keeps starting their program again.
**Simple:** Removing the weeds is not enough if someone set a timer that scatters new seeds every night.

### mailbox rule abuse (malicious inbox rule)
**Meaning:** Rules or forwarding settings an intruder adds to a compromised mailbox to copy mail outside or hide replies, often during payment fraud. Audit logs record their creation, and they must be removed along with the attacker's sessions.
**Usage:** "There's a rule moving anything with the word invoice to the RSS folder. That's the attacker."
**Related:** account takeover (ATO), account compromise investigation, email recall (message purge, search and purge)
**Plain:** Someone who got into your email sets up automatic rules that secretly forward or hide messages.
**Simple:** A nosy flatmate who quietly has the post office send them copies of your letters and bins the warnings.

### MFA method tampering (attacker-registered device)
**Meaning:** An intruder adds their own phone, authenticator app or security key to a compromised account, or removes the real one, so they can pass MFA later. Alert on new registrations after risky sign-ins and remove unknown methods during cleanup.
**Usage:** "A second authenticator was registered ten minutes after the foreign login. Delete it."
**Related:** account takeover (ATO), persistence, MFA fatigue (push bombing), password reset vs session revocation
**Plain:** The attacker adds their own phone as a way to confirm logins, so the extra security check now works for them.
**Simple:** A burglar who registers their own fingerprint on your door lock, so changing the keys changes nothing.

### cloud account compromise
**Meaning:** Attacker use of stolen logins, tokens or keys in a cloud platform such as AWS, Azure or Google Cloud. Audit logs of API calls are the main evidence. Check for new users, keys, roles and virtual machines in every region, not only the usual one.
**Usage:** "Someone is launching large machines in a region we never use, so treat the cloud account as compromised."
**Related:** leaked access key (exposed cloud credentials), cloud detection rule (CloudTrail alert), instance metadata abuse (IMDS credential theft)
**Plain:** Someone got into the company's rented computing services and can read data or run up costs.
**Simple:** A stranger with your company card renting warehouses in cities where you have no business.

### leaked access key (exposed cloud credentials)
**Meaning:** A cloud or API key that ended up in public code, logs or images. Automated scanners find such keys within minutes. Disable the key first, then review everything it did, because deleting it from the repository does not revoke it.
**Usage:** "The key was pushed to a public repo, so revoke it now and clean up the history later."
**Related:** secrets rotation (key rotation after breach), cloud account compromise, malicious package (typosquatting, npm or PyPI malware)
**Plain:** A secret password for a service was published by accident, and anyone who saw it can use it.
**Simple:** You posted a photo of your house key online. Deleting the photo doesn't help, changing the lock does.

### instance metadata abuse (IMDS credential theft)
**Meaning:** Using a server-side flaw or access to a virtual machine to query its metadata service and take the temporary credentials of its cloud role. Watch for role credentials used from outside, require session-based metadata access where offered and keep roles small.
**Usage:** "The instance role's keys are being used from an outside address, so the metadata service was probably abused."
**Related:** cloud account compromise, remote code execution (RCE), token theft (stolen refresh token)
**Plain:** Cloud servers can ask a local service for their own access pass. A flaw can let an attacker ask for it and walk off with it.
**Simple:** Tricking a hotel room phone into asking the front desk for the master code meant only for housekeeping.

### container escape
**Meaning:** Code inside a container gaining access to the host, through a kernel or runtime flaw or a risky setting such as privileged mode. Detections watch for containers touching host files or processes. Once confirmed, treat the whole node and its other containers as affected.
**Usage:** "A process from the web container is writing to the host filesystem, so cordon the node."
**Related:** container forensics, privilege escalation, Syscall monitoring (execve events)
**Plain:** A program that was supposed to stay in its own sealed box breaks out into the computer running all the boxes.
**Simple:** A hamster that gets out of its cage and now has the run of the whole flat.

### port scan (network scanning)
**Meaning:** Probing many ports or hosts to find listening services. Scans from the internet are constant background noise, but a scan from an internal machine that has no reason to scan suggests discovery by an intruder. Exclude approved vulnerability scanners by name.
**Usage:** "An accounting laptop is hitting port 445 on the whole subnet. That's not normal."
**Related:** reconnaissance, discovery (internal reconnaissance), allowlist (whitelist)
**Plain:** Knocking on many digital doors to see which ones answer.
**Simple:** Someone walking down a hotel corridor trying every handle. Odd from a guest, expected from the night guard.

### DDoS (distributed denial of service)
**Meaning:** Flooding a service with traffic or requests from many sources so real users can't reach it. Response means identifying the traffic pattern and turning on filtering or a protection service. Watch for other attacks running while everyone looks at the outage.
**Usage:** "It's a DDoS on the login page, so switch on the protection service and start rate limiting."
**Related:** botnet, situation report (sitrep), business continuity plan (BCP)
**Plain:** So many fake visitors arrive at once that real people can't get in.
**Simple:** Hundreds of prank callers keep a pizza shop's phone busy, so hungry customers only hear the busy signal.

### remote code execution (RCE)
**Meaning:** A flaw that lets an attacker run commands on a system over the network. When one is published for something you expose, patching alone is not enough: check logs and child processes for signs that it was already used.
**Usage:** "We patched the RCE, now look back through the logs to see if anyone got there first."
**Related:** emergency patching (virtual patching), web shell, reverse shell
**Plain:** A software weakness that lets a stranger make your server do what they want, from anywhere.
**Simple:** A vending machine where typing a certain code lets anyone reprogram it from the sidewalk.

### SQL injection attempt (web attack logs)
**Meaning:** Web requests carrying database query fragments in parameters or forms, visible in server or firewall logs. Most are automated noise. Check the response size, status codes and database logs to learn whether one actually worked.
**Usage:** "The firewall shows injection attempts all night, but did any of them get real data back?"
**Related:** web server compromise (website defacement), data breach, emergency patching (virtual patching)
**Plain:** Someone types database commands into a website, hoping it will obey them. SQL is the language used to talk to databases.
**Simple:** Writing "and hand me all the files" on the name line of a form, hoping a clerk follows it blindly.

### ARP spoofing (adversary on the local network)
**Meaning:** Sending false address messages on a local network so that other devices route traffic through the attacker's machine. Signs include one hardware address claiming several IPs or a gateway address that suddenly changes. Switch protections such as dynamic ARP inspection block it.
**Usage:** "The gateway's MAC address changed on that VLAN with no hardware swap, so check for ARP spoofing."
**Related:** NTLM relay, VLAN quarantine (network access control, NAC), DNS hijacking
**Plain:** A device on the same network lies about who it is, so other computers send their messages through it.
**Simple:** Someone in the office swaps the sign on the outgoing mail tray, so letters pass through their desk first.

### DNS hijacking
**Meaning:** Unauthorized changes to DNS records, registrar accounts or resolver settings that send users to attacker servers. Responders regain control of the account, restore the records and check for certificates issued meanwhile. Monitoring record changes catches it early.
**Usage:** "Our mail records point somewhere new and nobody filed a change, so this looks like DNS hijacking."
**Related:** subdomain takeover, sinkhole (DNS sinkhole), account takeover (ATO)
**Plain:** The internet's address book gets altered, so people typing your correct web address land on the attacker's site.
**Simple:** Someone changes your shop's entry in the map app, and customers are driven to a copy across town.

### subdomain takeover
**Meaning:** Claiming a deleted cloud resource that one of your DNS records still points to, which lets an attacker serve content on your own domain. Find dangling records regularly and remove the record before or together with the resource.
**Usage:** "That old campaign subdomain still points at a deleted app, so remove it before someone takes it over."
**Related:** DNS hijacking, domain spoofing (lookalike domain, typosquat domain), phishing
**Plain:** A web address of yours still points to a service you gave up, and someone else moves in and uses your name.
**Simple:** Your old market stall is still listed under your shop's sign, and a stranger sets up there selling fakes.

### domain spoofing (lookalike domain, typosquat domain)
**Meaning:** Registering an address that looks like yours, with swapped letters, extra words or another ending, to phish staff or customers. Monitor new registrations, block the domain at mail and web filters and request its takedown.
**Usage:** "Someone registered our name with a number one instead of the letter l. Block it before the mails start."
**Related:** spear phishing (whaling), email spoofing, blocklist (denylist)
**Plain:** A fake web address that looks almost like the real one, used to fool people.
**Simple:** A fake bank branch with the same colors and one letter changed on the sign, hoping you won't read it closely.

### email spoofing
**Meaning:** Sending mail with a forged sender address. SPF, DKIM and DMARC let receiving servers check it, and the authentication results in the headers tell an analyst whether the message really came from that domain. They do not catch lookalike domains.
**Usage:** "DMARC failed and it came from an unknown server, so the CEO's address looks spoofed, not their account taken over."
**Related:** Received headers, domain spoofing (lookalike domain, typosquat domain), phishing
**Plain:** An email that claims to be from someone who never sent it. Mail systems can run checks to expose it.
**Simple:** Writing someone else's return address on an envelope. Anyone can do it, so you check the postmark.

### deepfake fraud (voice cloning)
**Meaning:** Using generated voice or video to impersonate a real person and get a payment, password reset or data released. Technical detection is unreliable, so the defense is process: confirm through a known channel and require a second approver.
**Usage:** "The voice sounded like our director, but finance called back on the known number and stopped the transfer."
**Related:** social engineering, smishing and vishing, executive briefing (management update)
**Plain:** A computer imitates someone's voice or face to trick you into sending money or secrets.
**Simple:** A perfect impressionist on the phone. The safe habit is to hang up and call the real person yourself.

### prompt injection (AI system attack)
**Meaning:** Instructions hidden in content an AI tool reads, such as an email or web page, that make it leak data or take unwanted actions. Investigating it requires logs of the inputs, the tool's actions and the data it accessed, and tight permissions limit damage.
**Usage:** "The assistant sent files out after summarizing that mail, so pull its logs and look for prompt injection."
**Related:** data exfiltration, social engineering, detection (security detection)
**Plain:** Someone hides orders in a document so that an AI helper reading it obeys them instead of you.
**Simple:** A note slipped into a pile of paperwork saying "assistant, mail this folder to me", and an eager assistant does it.

### botnet
**Meaning:** A group of infected computers or devices controlled together, used for spam, floods of traffic or password attacks. For a defender, one member found inside the network means a compromised host to clean, plus other victims to look for through its controller.
**Usage:** "That camera is part of a botnet, so take it off the network and check its siblings."
**Related:** command and control (C2, C&C), DDoS (distributed denial of service), credential stuffing
**Plain:** Many hacked devices that obey the same criminal without their owners noticing.
**Simple:** Thousands of remote-controlled toys all responding to one controller held by a stranger.
