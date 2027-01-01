# Security basics

Basic words of defensive security.

### cybersecurity (information security, infosec)
**Meaning:** Protecting systems, networks and data against attacks and misuse. On the defending side it means reducing weaknesses, collecting logs, spotting attacks quickly, containing them and recovering, on the assumption that prevention will sometimes fail.
**Usage:** "Security isn't just the firewall, if we can't detect and respond, we're only half covered."
**Related:** blue team, incident response, CIA triad (confidentiality, integrity, availability), risk (security risk)
**Plain:** Keeping computers and information safe, which includes noticing when someone gets in and stopping them.
**Simple:** A shop uses locks to keep thieves out, cameras to spot them and a plan for what staff do when one shows up.

### blue team
**Meaning:** The defenders: people who monitor logs and alerts, write detections, hunt for intruders, respond to incidents and harden systems. In exercises they are the side facing the red team's simulated attacks.
**Usage:** "The blue team caught the test on the second day, from an odd scheduled task."
**Related:** red team, purple team, SOC, detection engineer
**Plain:** The security people whose job is to defend: watch for attacks, stop them and clean up.
**Simple:** Like the goalkeeper and defenders in soccer: their job is to notice the attack coming and keep the ball out.

### red team
**Meaning:** An authorized group that imitates real attackers to reach agreed goals without being noticed. For defenders, its value is the record of what was done and when, compared against which alerts fired and how the team reacted.
**Usage:** "Ask the red team for their timeline so we can see which steps we never alerted on."
**Related:** blue team, purple team, penetration test, adversary emulation
**Plain:** People hired to attack a company with permission, to find out whether its defenders notice and react.
**Simple:** A surprise fire drill with a twist: someone plays the intruder, and afterwards everyone reviews who noticed what.

### threat
**Meaning:** Anything that could harm systems or data, from criminal groups and insiders to mistakes and outages. Defenders focus on threats with the means, motive and opportunity to affect their organization, and use that to decide what to detect first.
**Usage:** "Our main threats are ransomware crews and stolen logins, so that's where detection work goes first."
**Related:** risk (security risk), vulnerability, threat actor, threat model
**Plain:** Something or someone that could cause damage. It may never happen, but you plan for it.
**Simple:** Burglars in the neighborhood are a threat, and so is a burst pipe. You prepare for the ones likely to reach your house.

### vulnerability
**Meaning:** A weakness in software, configuration or process that an attacker could use. Defenders track which of their systems have it, how exposed they are and whether it is being exploited, and add monitoring while a fix is pending.
**Usage:** "We can't patch until the weekend, so add a detection for exploitation of that vulnerability."
**Related:** exploit, CVE (Common Vulnerabilities and Exposures), vulnerability management, patch
**Plain:** A weak spot in a computer system that an attacker could use to get in or cause harm.
**Simple:** A window latch that doesn't close properly. Until it's repaired, you keep an extra eye on that window.

### exploit
**Meaning:** Code or a technique that uses a vulnerability to make a system do something it shouldn't. Defenders usually spot it through its effects, such as a server process starting a shell, unusual crashes or odd requests in logs.
**Usage:** "The web server spawned a command shell, something just landed an exploit."
**Related:** vulnerability, payload, proof-of-concept exploit (PoC), zero-day
**Plain:** The method or program an attacker uses to take advantage of a weak spot.
**Simple:** If a loose window latch is the weak spot, the exploit is the trick of jiggling it open. You notice because the window is suddenly open.

### risk (security risk)
**Meaning:** The chance that a threat uses a weakness, combined with the damage that would follow. Security teams use it to rank patching, detection work and alerts, so effort goes where an attack is both likely and costly.
**Usage:** "That bug is on an isolated test box, the risk is low, fix the VPN one first."
**Related:** threat, vulnerability, risk assessment, risk register
**Plain:** How likely something bad is, together with how bad it would be.
**Simple:** A leak above the bathtub and one above the computer may be equally likely, but you fix the one above the computer first.

### attack surface
**Meaning:** Every point an attacker could try to reach or abuse: exposed services, accounts, devices, applications, cloud resources and people. Each part needs an owner, hardening and logging, and anything nobody knows about goes unmonitored.
**Usage:** "That forgotten test server is still part of our attack surface, and it sends no logs."
**Related:** attack vector (entry point), security hardening, external attack surface management (EASM), asset inventory
**Plain:** All the places where someone could try to break in.
**Simple:** A house with ten doors and windows has more spots to guard than a shed with one door.

### attack vector (entry point)
**Meaning:** The route an attacker used or could use to get in, such as a phishing mail, a stolen password, an exposed service or a USB stick. Finding it during an incident is needed to close it and stop reinfection.
**Usage:** "We cleaned the host, but until we know the entry point they can just come back."
**Related:** initial access, root cause, attack surface, phishing
**Plain:** The way an attacker gets in.
**Simple:** After finding mice in the pantry, you look for the hole they came through. Trapping mice without closing it never ends.

### CIA triad (confidentiality, integrity, availability)
**Meaning:** Three properties security protects: only the right people can read data, data isn't changed without permission, and systems are usable when needed. Incident severity is often judged by which of these were affected and how badly.
**Usage:** "Encryption hit availability, and since they copied the files first, confidentiality too."
**Related:** incident severity, data breach, ransomware
**Plain:** Three promises to keep: secrets stay secret, information stays correct, and things work when you need them. CIA here has nothing to do with the spy agency.
**Simple:** A medical record must be private, must list the right blood type, and must be readable when the doctor needs it.

### defense in depth (layered security)
**Meaning:** Placing several independent controls along an attacker's path, such as mail filtering, MFA, endpoint protection, segmentation and monitoring, so that when one misses an attack another can block or at least reveal it.
**Usage:** "The mail filter missed it, but the EDR blocked the script, that's why we layer."
**Related:** security control (preventive, detective, corrective), zero trust, network segmentation
**Plain:** Using several protections one behind the other, so a single failure doesn't let an attacker win.
**Simple:** A bike with a lock, a registration number and parked under a camera: a thief has to beat all three.

### security control (preventive, detective, corrective)
**Meaning:** A measure that reduces risk. Preventive controls stop an action, such as blocking or MFA. Detective controls reveal it, such as logging and alerts. Corrective controls repair the damage, such as restoring from backup.
**Usage:** "We only have preventive controls on that system, nothing detective, so we'd never know."
**Related:** defense in depth (layered security), compensating control, risk (security risk)
**Plain:** Anything put in place to keep things safe. Some stop problems, some notice them, and some fix things afterwards.
**Simple:** Against fire: no candles near curtains prevents, a smoke alarm detects, and an extinguisher corrects.

### compensating control
**Meaning:** A substitute safeguard used when the proper fix or required control isn't possible, such as isolating an unpatchable system and alerting on all connections to it. It should address the same risk, be documented and be reviewed regularly.
**Usage:** "The vendor won't patch that machine, so the compensating control is its own VLAN plus extra alerting."
**Related:** security control (preventive, detective, corrective), risk acceptance, network segmentation, virtual patching
**Plain:** A backup protection for when the ideal one can't be used.
**Simple:** The broken back door can't be replaced until next month, so you bar it and aim a camera at it.

### security posture
**Meaning:** The overall state of an organization's defenses at a given time: how well systems are patched and configured, what is monitored, and how ready the team is to respond. Assessments and metrics are used to track it.
**Usage:** "Our posture improved a lot once every laptop had the agent and MFA was enforced."
**Related:** vulnerability management, visibility (security visibility), security hardening
**Plain:** A general picture of how well protected an organization is right now.
**Simple:** Like a health check-up: not one single number, but weight, blood pressure and habits that together say how fit you are.

### assume breach
**Meaning:** A planning stance that treats an attacker as possibly already inside. It shifts effort toward watching internal movement, limiting access, segmenting networks, keeping logs long enough and hunting, instead of trusting the perimeter.
**Usage:** "Assume breach: if this laptop is owned right now, what would we see it do?"
**Related:** zero trust, threat hunting, least privilege, lateral movement
**Plain:** Planning as if an intruder has already got in, so you're ready to spot and limit them.
**Simple:** A store that puts cameras inside the aisles, not just at the door, because it expects some shoplifters to get in.

### zero trust
**Meaning:** A model where no user or device is trusted just for being on the internal network, and each access is checked against identity, device health and context. For defenders, every such decision also produces logs that reveal misuse.
**Usage:** "With zero trust, a stolen password from an unmanaged device gets denied, and we see the attempt."
**Related:** least privilege, conditional access, MFA (multi-factor authentication), assume breach
**Plain:** Nobody is trusted automatically, even inside the company. Each request is checked.
**Simple:** An office where every room asks for your badge, and each swipe is noted, not just the front door.

### zero-day
**Meaning:** A vulnerability attackers exploit before the vendor has released a fix, or the attack using it. Since no patch and often no signature exists yet, defenders rely on behavior detection, reducing exposure and applying vendor workarounds.
**Usage:** "There's no patch yet for that zero-day, so take the portal off the internet and hunt for odd child processes."
**Related:** N-day vulnerability, exploit, virtual patching, behavior-based detection
**Plain:** A weak spot being attacked before its maker has a repair ready, so defenders have had zero days to fix it.
**Simple:** A lock trick nobody has heard of yet. You can't change the lock today, so you listen for someone rattling the door.

### N-day vulnerability
**Meaning:** A flaw that is publicly known and usually patched, which attackers still use against systems that haven't been updated. Exploit code is often available, so the window between patch release and installation is a busy time.
**Usage:** "This isn't a zero-day, it's an N-day on a box nobody patched since spring."
**Related:** zero-day, patch management, KEV catalog (Known Exploited Vulnerabilities, CISA KEV)
**Plain:** An old, already announced weak spot. The fix exists, but not everyone has installed it. The N stands for the number of days since it became known.
**Simple:** A car model is recalled for a faulty lock, and thieves go looking for owners who never visited the garage.

### CVE (Common Vulnerabilities and Exposures)
**Meaning:** The public numbering system for disclosed vulnerabilities, with IDs like CVE-year-number. Defenders use the ID to connect advisories, scanner findings, detection rules and reports of active exploitation about the same flaw.
**Usage:** "Search the SIEM and the scanner for that CVE and tell me which hosts are affected."
**Related:** CVSS (Common Vulnerability Scoring System), KEV catalog (Known Exploited Vulnerabilities, CISA KEV), security advisory
**Plain:** A catalog number for a known weak spot in software, so everyone means the same problem when they talk about it.
**Simple:** Like an ISBN on a book: one number, and the shop, the review and your shelf list all point to the same thing.

### CVSS (Common Vulnerability Scoring System)
**Meaning:** A standard that scores a vulnerability's technical severity from 0 to 10, based on factors such as how it can be reached and what it affects. The base score doesn't say whether anyone is exploiting it or how important your system is.
**Usage:** "It's a 9.8, but it's not exposed, so check KEV and our inventory before we panic."
**Related:** EPSS (Exploit Prediction Scoring System), CVE (Common Vulnerabilities and Exposures), vulnerability management
**Plain:** A 0 to 10 rating of how serious a software weakness is. Higher means worse in principle, not necessarily more urgent for you.
**Simple:** A storm's strength rating says how violent it is, not whether it's heading toward your town.

### EPSS (Exploit Prediction Scoring System)
**Meaning:** A model from FIRST that estimates the probability, from 0 to 1, that a published vulnerability will see exploitation activity in the next 30 days. Teams combine it with severity and asset importance to order their patching.
**Usage:** "Sort the backlog by EPSS first, half those criticals will probably never be touched."
**Related:** CVSS (Common Vulnerability Scoring System), KEV catalog (Known Exploited Vulnerabilities, CISA KEV), vulnerability management
**Plain:** A forecast of how likely attackers are to use a particular weak spot soon.
**Simple:** Like a rain forecast: a 90 percent chance means take the umbrella today, 2 percent can wait.

### KEV catalog (Known Exploited Vulnerabilities, CISA KEV)
**Meaning:** A public list kept by CISA, the US cybersecurity agency, of CVEs with evidence of real-world exploitation, each with required action and a due date for US federal agencies. Many organizations use it to decide what to patch and hunt first.
**Usage:** "It just got added to KEV, so it moves to the top and we check logs for past exploitation."
**Related:** CVE (Common Vulnerabilities and Exposures), EPSS (Exploit Prediction Scoring System), exploited in the wild
**Plain:** An official list of software weaknesses that attackers are known to be using for real.
**Simple:** Of all the broken locks in town, this is the list of the ones burglars have actually been opening.

### vulnerability management
**Meaning:** The ongoing cycle of finding assets, scanning for weaknesses, ranking them by exposure and exploitation, getting them fixed and verifying the fix. It also tells the SOC which unpatched systems need closer watching.
**Usage:** "Vulnerability management says that server stays unpatched until Friday, so raise its alert priority."
**Related:** vulnerability scanner (Nessus, Qualys, OpenVAS), patch management, asset inventory, exposure management (CTEM)
**Plain:** A routine for finding weak spots, deciding which matter most, fixing them and checking that the fix worked.
**Simple:** Like a building's maintenance round: inspect, list the faults, repair the dangerous ones first, then look again.

### vulnerability scanner (Nessus, Qualys, OpenVAS)
**Meaning:** A tool that probes systems and reports known flaws and weak settings. Its scans look like reconnaissance, so analysts need to know scanner addresses and schedules to tell them from real attackers, without ignoring those hosts completely.
**Usage:** "That port sweep at 2 a.m. is our Nessus box, check it matches the schedule and close it."
**Related:** vulnerability management, false positive, reconnaissance, allowlist
**Plain:** A program that checks computers for known weak spots. Because it pokes at many doors, it can set off alarms itself.
**Simple:** A night guard trying every door handle looks like a burglar on camera, unless you know when the rounds are.

### vulnerability scan vs penetration test
**Meaning:** A scan is an automated check that lists possible known weaknesses across many systems. A penetration test is people with permission actually exploiting and chaining weaknesses to show real impact, which also gives defenders activity to detect.
**Usage:** "The scan found forty mediums, the pentest showed how three of them add up to domain admin."
**Related:** vulnerability scanner (Nessus, Qualys, OpenVAS), red team, attack path
**Plain:** A scan is a program making a list of possible weak spots. A penetration test is experts trying to break in for real, with permission.
**Simple:** One is a checklist saying a window looks loose. The other is someone climbing through it and reaching the safe.

### exposure management (CTEM)
**Meaning:** A continuous program for finding what attackers can actually reach and abuse, including flaws, misconfigurations and excess access, then validating and fixing by priority. CTEM, continuous threat exposure management, is a name Gartner coined for such a cycle.
**Usage:** "Exposure management isn't just CVEs, that open storage bucket counts too."
**Related:** vulnerability management, attack path, external attack surface management (EASM)
**Plain:** Regularly checking what an outsider could really get at, and closing the most dangerous openings first.
**Simple:** Walking around your own house as a burglar would: the open garage matters more than a loose tile on the roof.

### external attack surface management (EASM)
**Meaning:** Continuously discovering an organization's internet-facing assets from the outside, such as domains, IP addresses, certificates and cloud services, including forgotten ones. Findings go to owners for removal, fixing or monitoring.
**Usage:** "EASM found a login page on an old marketing subdomain that nobody claims."
**Related:** attack surface, shadow IT, certificate transparency (crt.sh), asset inventory
**Plain:** Looking at a company from the internet, as a stranger would, to find every system that is visible, including ones everyone forgot.
**Simple:** Walking along the street side of your property and finding a back gate you didn't know was there.

### security advisory
**Meaning:** A notice from a vendor or project describing a vulnerability, which versions are affected, how severe it is and how to fix or work around it. Good advisories also say whether it is being exploited and what to look for.
**Usage:** "Read the advisory again, it lists a log entry that shows if someone already tried it."
**Related:** CVE (Common Vulnerabilities and Exposures), patch, workaround, threat bulletin (flash alert, CISA advisory)
**Plain:** An official warning from a software maker saying what's broken, who is affected and what to do about it.
**Simple:** A product recall letter: which model, what can go wrong and where to get it fixed.

### security hardening
**Meaning:** Reducing what an attacker can use by removing unneeded software and services, closing ports, changing default settings, tightening permissions and turning on logging. It also makes unusual activity stand out more clearly.
**Usage:** "Once we disabled the legacy protocols during hardening, half the noisy alerts disappeared too."
**Related:** CIS Benchmarks, attack surface, least privilege, security baseline
**Plain:** Tightening up a system: switching off what isn't needed and changing weak default settings.
**Simple:** Before going on vacation you lock the windows, remove the spare key under the mat and unplug what you don't use.

### CIS Benchmarks
**Meaning:** Secure configuration guides published by the Center for Internet Security for operating systems, cloud platforms, applications and devices. Each recommendation explains how to check and set it, so teams can audit drift and find hosts with weak logging.
**Usage:** "Run the benchmark check on the new image, the audit policy settings matter most to us."
**Related:** security hardening, CIS Controls, configuration drift, security baseline
**Plain:** Step-by-step lists of recommended safe settings for computers and software. CIS is the Center for Internet Security.
**Simple:** A checklist a pilot runs before takeoff, but for the switches and settings of a server.

### CIS Controls
**Meaning:** A prioritized list of defensive practices from the Center for Internet Security, starting with asset and software inventories and including log management, monitoring and incident response. Implementation groups help smaller teams pick what to do first.
**Usage:** "We don't even have a full inventory, so start at CIS Control 1 before buying more tools."
**Related:** CIS Benchmarks, asset inventory, security posture
**Plain:** A to-do list of the most useful security basics, in a sensible order.
**Simple:** Like a fitness plan that starts with walking and sleep before anyone signs you up for a marathon.

### ISO 27001
**Meaning:** The international standard for an information security management system: defining scope, assessing risks, choosing controls, assigning responsibility and improving over time. Auditors expect evidence, including that incidents are reported, handled and reviewed.
**Usage:** "The ISO 27001 audit is next month, make sure every incident ticket has its review attached."
**Related:** compliance (SOC 2, PCI DSS, HIPAA), risk assessment, security policy, audit log (audit trail)
**Plain:** A widely recognized rulebook for managing information security in an organized way. A company can be certified against it.
**Simple:** Like a hygiene certificate for a food business: inspectors check that you have rules, follow them and can show it.

### compliance (SOC 2, PCI DSS, HIPAA)
**Meaning:** Meeting the rules that apply to an organization, many of which expect logging, monitoring, access control and incident handling. SOC 2 is an attestation report on controls, PCI DSS covers card data and HIPAA covers US health information.
**Usage:** "Compliance needs proof that someone reviewed those alerts, closing them silently won't cut it."
**Related:** PCI DSS, ISO 27001, GRC (governance, risk and compliance), log retention
**Plain:** Following the official rules about protecting data, and being able to prove it. Despite the name, SOC 2 is not about a security operations center.
**Simple:** A restaurant must not only keep the fridge cold but also keep the temperature chart that shows it did.

### PCI DSS
**Meaning:** The Payment Card Industry Data Security Standard, required of businesses that store, process or transmit card data. For a SOC it matters because it demands audit logging, regular log review, protected log retention and a tested incident response plan.
**Usage:** "Those are cardholder systems, PCI DSS says we keep a year of logs, three months readily available."
**Related:** compliance (SOC 2, PCI DSS, HIPAA), log retention, audit log (audit trail), network segmentation
**Plain:** The security rules for anyone handling payment cards, including keeping records of what happens on those systems and checking them.
**Simple:** A shop that accepts cards has to keep a tamper-proof diary of who touched the till system, and actually read it.

### security policy
**Meaning:** A written, approved set of rules on how systems and data may be used and protected. It gives analysts the basis for calling something a violation, and says who may take actions such as inspecting or disabling accounts.
**Usage:** "Installing that remote tool isn't malware, but it breaks policy, so it still goes in a ticket."
**Related:** acceptable use policy, incident response plan, compliance (SOC 2, PCI DSS, HIPAA)
**Plain:** The written rules for what is and isn't allowed with a company's computers and information.
**Simple:** House rules for a shared flat: without them, nobody can say whether leaving the front door unlocked broke anything.

### CISO (chief information security officer)
**Meaning:** The executive accountable for an organization's security program. In a major incident the CISO is kept informed, takes or escalates decisions with business impact, and speaks to leadership, regulators or customers together with legal and communications.
**Usage:** "Shutting down the order system is a business call, page the CISO before we pull the plug."
**Related:** crisis management (crisis team), incident commander, GRC (governance, risk and compliance)
**Plain:** The chief information security officer is the top person responsible for security in a company.
**Simple:** Like a fire chief who doesn't hold every hose but decides when to evacuate the whole building and answers for it.

### security engineer
**Meaning:** Someone who builds and maintains the defenses analysts work with, such as log pipelines, SIEM and EDR deployments, integrations and hardening. When data stops arriving or a tool misbehaves, they are the one who fixes it.
**Usage:** "The firewall logs stopped at noon, can a security engineer check the forwarder?"
**Related:** detection engineer, security automation, SIEM, security hardening
**Plain:** The person who sets up and looks after the technical tools that protect a company.
**Simple:** The guard watches the camera screens. The security engineer installs the cameras and fixes the one that went black.

### detection engineer
**Meaning:** A specialist who turns attacker behaviors into detection rules, tests them against real and simulated data, tunes out noise and maintains them like code. They work from hunting results, threat intelligence and analyst feedback.
**Usage:** "This rule fires on every software update, send it back to the detection engineer with examples."
**Related:** detection rule, detection as code, false positive, threat hunting
**Plain:** The person who writes the rules that make security alarms go off, and keeps them from going off for nothing.
**Simple:** Someone adjusting a smoke detector so it catches real fires without screaming every time you make toast.

### CTI analyst (threat intelligence analyst)
**Meaning:** An analyst who studies attackers and campaigns and turns reports and data into guidance others can act on, such as techniques to detect, indicators to search and risks to brief leadership on. CTI means cyber threat intelligence.
**Usage:** "Ask the CTI analyst whether this loader is tied to any group that targets our sector."
**Related:** threat intelligence, MITRE ATT&CK, attribution, threat advisory
**Plain:** Someone who researches who is attacking and how, then tells the defenders what to watch for.
**Simple:** A scout who watches the other team's matches so your coach knows which moves to expect.

### security awareness training (phishing simulation)
**Meaning:** Teaching staff to recognize and report suspicious messages and behavior, often with harmless fake phishing mails. For a SOC the useful outcome is fast reporting, so report rates matter as much as click rates.
**Usage:** "It's a simulation mail, mark the report as test and thank the user for sending it in."
**Related:** phishing, report phishing button, social engineering
**Plain:** Lessons that help employees spot scams and tell the security team. Practice fake scam emails are part of it.
**Simple:** A fire drill for your inbox: a pretend scam arrives, and the goal is that people raise the alarm.

### Security+ (CompTIA Security+)
**Meaning:** A vendor-neutral entry-level security certification from CompTIA, covering threats, architecture, operations, risk and incident handling basics. Job ads for junior SOC analysts often list it.
**Usage:** "I passed Security+ and now I'm applying for tier 1 SOC jobs."
**Related:** CySA+ and BTL1 (blue team certifications), SOC tier model, home lab (SOC home lab)
**Plain:** A beginner's certificate showing you know the basics of computer security. CompTIA is the organization that runs the exam.
**Simple:** Like a driver's theory test: it shows you know the rules, not that you're already an experienced driver.

### CySA+ and BTL1 (blue team certifications)
**Meaning:** Two certifications aimed at defensive analysts. CompTIA CySA+ tests analysis, vulnerability management and incident response. Blue Team Level 1 (BTL1) is a hands-on exam built around investigating phishing, forensics, SIEM data and incidents.
**Usage:** "After Security+, I'd do BTL1 for the practical side before aiming for tier 2."
**Related:** Security+ (CompTIA Security+), GCIH and GCFA (GIAC certifications), TryHackMe and LetsDefend (blue team labs)
**Plain:** Certificates for people who want to work as defenders, with more practical tasks than a pure beginner exam.
**Simple:** After the theory test comes the road test: now you show you can actually handle the car.

### GCIH and GCFA (GIAC certifications)
**Meaning:** Certifications from GIAC, the certification body linked to SANS training. GCIH is about handling incidents and understanding attacker techniques. GCFA is about advanced forensic analysis and incident investigation, including memory and timeline work.
**Usage:** "The team budget covers one GIAC exam a year, I'm going for GCFA after the forensics course."
**Related:** SANS incident handler's handbook, digital forensics, CySA+ and BTL1 (blue team certifications)
**Plain:** Well-regarded certificates for people who handle attacks and investigate what happened on computers.
**Simple:** Like specialist training for a paramedic or a crime scene investigator, beyond the general first aid course.

### TryHackMe and LetsDefend (blue team labs)
**Meaning:** Online training platforms with guided exercises. Both offer defensive practice where learners work through simulated alerts, logs and investigations in a browser, which helps beginners build SOC habits without real company data.
**Usage:** "Do a few alert triage rooms before your first shift, it helps with writing case notes."
**Related:** home lab (SOC home lab), CTF (capture the flag, blue team CTF), alert triage
**Plain:** Websites where you can practice being a security defender on made-up cases.
**Simple:** A flight simulator for security work: you get realistic alarms and can make mistakes without crashing anything.

### home lab (SOC home lab)
**Meaning:** A few virtual machines at home used to practice defense: generate activity on a test system, collect its logs in a free SIEM, write detections and investigate the alerts, all kept separate from real networks.
**Usage:** "In my home lab I forward Sysmon logs to a SIEM and test my own rules."
**Related:** Sysmon, SIEM, malware lab (isolated analysis VM), detection rule
**Plain:** A small practice network on your own computer where you can learn how attacks show up in records.
**Simple:** Like a practice workbench in the garage: break things, fix them and learn, without touching the family car.

### CTF (capture the flag, blue team CTF)
**Meaning:** A competition where players solve security puzzles for points. Blue team versions give disk images, memory dumps, packet captures or SIEM data, and ask questions such as how the attacker got in and what was stolen.
**Usage:** "Saturday's blue team CTF had a great pcap challenge, I learned more there than from the course."
**Related:** digital forensics, packet capture, TryHackMe and LetsDefend (blue team labs)
**Plain:** A security puzzle game. In the defender version you play detective with records from a staged attack.
**Simple:** A murder mystery evening, except the clues are log files and the culprit is a pretend hacker.

### event vs alert vs incident
**Meaning:** An event is any recorded activity. An alert is a notification that some events matched a rule or looked suspicious. An incident is a confirmed or strongly suspected case of harm or policy violation that needs a response.
**Usage:** "Millions of events, a few hundred alerts, and this week exactly one incident."
**Related:** detection rule, alert triage, incident declaration
**Plain:** An event is something that happened, an alert says "look at this", and an incident means there really is a problem.
**Simple:** A door opening is an event. The alarm beeping at 3 a.m. is an alert. Finding the TV gone is an incident.

### malicious vs suspicious
**Meaning:** Malicious means the evidence shows harmful intent or effect. Suspicious means something is unusual enough to check but could still be legitimate. Analysts keep the two apart in notes so that containment and reporting match what is actually known.
**Usage:** "Don't write malicious yet, it's suspicious until we know who ran that script and why."
**Related:** true positive, false positive, alert triage, verdict
**Plain:** "Malicious" means proven bad. "Suspicious" means it looks odd and someone should check.
**Simple:** A stranger looking into cars is suspicious. A stranger smashing a window and taking a bag is malicious.

### IOC vs IOA (indicator of attack)
**Meaning:** An indicator of compromise is a trace such as a hash, domain or file path that points to known bad activity. An indicator of attack describes behavior in progress, such as Office spawning a shell, and works even with new tools.
**Usage:** "The IOC list is already stale, write IOA style rules on what they actually do."
**Related:** IOC, TTPs, Pyramid of Pain, behavior-based detection
**Plain:** An IOC is a known fingerprint of an attack. An IOA is the sight of someone doing something that attackers do.
**Simple:** Police can look for a particular stolen car's plate, or for anyone trying door handles along a street, whatever they drive.

### authentication vs authorization
**Meaning:** Authentication proves who someone is, authorization decides what they may do. They show up differently in logs: failed or odd sign-ins point to attacks on identity, while denied actions or sudden permission changes point to misuse of access.
**Usage:** "Login succeeded, so authentication is fine, the alert is about why that user can read payroll."
**Related:** authentication logs (login logs), MFA (multi-factor authentication), least privilege, privilege escalation
**Plain:** Authentication is showing who you are. Authorization is what you're allowed to do once you're in.
**Simple:** Your hotel key proves you're a guest. It still only opens your own room, and trying other doors gets noticed.

### MFA (multi-factor authentication)
**Meaning:** Requiring a second proof of identity besides the password. Defenders watch for repeated rejected prompts, new authentication methods and sessions reused without a prompt, since attackers target all three. Passkeys and security keys resist phishing best.
**Usage:** "Twenty denied push prompts then one approval at night, call that user now."
**Related:** MFA fatigue, session hijacking, passkey, conditional access
**Plain:** Multi-factor authentication means logging in needs two kinds of proof, such as a password and your phone.
**Simple:** A bank card plus a PIN. If your phone keeps asking "is this you?" when you're doing nothing, someone else has the password.

### least privilege
**Meaning:** Giving each user, service and tool only the access needed for its job. It limits how far a stolen account can reach, and makes attempts to do more stand out as clear alerts.
**Usage:** "The compromised account had only read access, least privilege really saved us there."
**Related:** privileged account (admin account), service account, lateral movement, access review
**Plain:** Everyone gets just the keys they need and no more.
**Simple:** The dog walker gets a key to the front door, not to the safe. If they're found at the safe, something is wrong.

### privileged account (admin account)
**Meaning:** A login with rights to change systems, security settings or other accounts. Because its misuse causes the most damage, its use should be separate from daily work, protected with strong MFA and alerted on when it appears somewhere unusual.
**Usage:** "A domain admin just logged on to a reception PC, that should never happen."
**Related:** least privilege, privilege escalation, tiered administration, PAM
**Plain:** An account with extra powers, like installing software or managing other people's accounts.
**Simple:** The building's master key. You don't carry it to lunch, and you notice quickly when it's used at midnight.

### service account
**Meaning:** An account used by a program or scheduled job instead of a person. It behaves predictably, from the same hosts at regular times, so an interactive login or a new source machine is a strong sign of abuse.
**Usage:** "Why is the backup service account logging in over RDP? That account never has a human behind it."
**Related:** privileged account (admin account), service account hunting, Kerberoasting, secrets management
**Plain:** A login used by software, not by a person.
**Simple:** A milk delivery robot has a gate code. If that code is suddenly typed by hand at night, you'd wonder who's there.

### encryption (TLS visibility)
**Meaning:** Encryption keeps traffic private, including an attacker's, so network sensors often see only metadata such as addresses, certificates, sizes and timing. Defenders add endpoint telemetry or, where policy allows, decrypt at a proxy.
**Usage:** "It's all TLS, so we only get the destination and certificate, check the endpoint for the rest."
**Related:** TLS, TLS inspection, JA4+ (network fingerprints), EDR
**Plain:** Encryption scrambles data so outsiders can't read it. That also stops security tools from reading what an attacker sends. TLS is the scrambling used on websites.
**Simple:** A sealed envelope: the mail carrier sees who sends it, who gets it and how thick it is, but not the letter.

### firewall
**Meaning:** A filter that allows or blocks network connections by rules. For a SOC it is also a major log source: allowed outbound connections show where hosts talked to, and bursts of denied ones can reveal scanning or an infected machine.
**Usage:** "Pull the firewall logs for that IP, allowed and denied, for the last week."
**Related:** egress filtering, NetFlow (IPFIX, flow records), network segmentation
**Plain:** A gatekeeper for network traffic that decides what may pass and notes it down.
**Simple:** A doorman with a guest list who also writes down everyone who tried to get in or walked out.

### IDS vs IPS (intrusion detection, intrusion prevention)
**Meaning:** An intrusion detection system watches a copy of traffic or activity and alerts. An intrusion prevention system sits in the path and can drop what matches. IPS stops more, but a false positive can break legitimate traffic.
**Usage:** "Run the new signatures in detect mode first, then switch them to block."
**Related:** network sensor, signature, false positive, SPAN port (mirror port, network TAP)
**Plain:** An IDS raises the alarm about an attack. An IPS also tries to stop it.
**Simple:** A camera that alerts the guard versus a turnstile that refuses to let the person through.

### WAF (web application firewall)
**Meaning:** A filter in front of a web application that inspects requests and blocks or logs common attack patterns, such as injection attempts. Its events show who is probing the app, but a blocked request doesn't prove nothing else got through.
**Usage:** "The WAF shows one address hammering the search field, check whether anything got a 200."
**Related:** application logs (web server access logs), SQL injection, virtual patching, rate limiting
**Plain:** A web application firewall checks what visitors send to a website and blocks requests that look like attacks.
**Simple:** A mailroom that opens every order form and bins the ones with forged instructions scribbled on them.

### VPN (virtual private network)
**Meaning:** An encrypted tunnel that lets remote users reach the internal network. Attackers often log in with stolen passwords or exploit the gateway itself, so defenders watch for new locations, odd hours, failed bursts and unpatched appliances.
**Usage:** "Same user on the VPN from two countries within ten minutes, kill both sessions."
**Related:** impossible travel, MFA (multi-factor authentication), authentication logs (login logs)
**Plain:** A virtual private network is a protected connection that lets you work on the company network from elsewhere.
**Simple:** A private tunnel from your home into the office. Anyone holding your entry pass can walk through it too.

### DMZ (demilitarized zone)
**Meaning:** A separate network segment for systems reachable from the internet, such as web and mail servers, with tight rules toward the internal network. Those servers rarely need to start connections outward or inward, so new ones deserve an alert.
**Usage:** "A DMZ web server opening a connection to the file server is a page, not a ticket."
**Related:** network segmentation, firewall, web shell, egress filtering
**Plain:** A buffer area of the network for the public-facing servers, kept apart from everything private.
**Simple:** A shop's front counter area: the public can come in, but staff going from there to the back office is controlled and watched.

### proxy server
**Meaning:** A server that relays web requests for users and logs them, typically with user, URL, size and category. Analysts use those logs to see who clicked a phishing link, what was downloaded and which hosts keep calling a suspicious domain.
**Usage:** "Search the proxy logs for that domain and list every user who reached it."
**Related:** URL analysis (link inspection), firewall, beaconing, DNS logs
**Plain:** A middleman for web browsing that passes requests along and keeps a record of them.
**Simple:** A school office that places every phone call for students, so its notebook shows who rang which number.

### Active Directory (AD)
**Meaning:** Microsoft's directory service for Windows networks, holding users, computers, groups and permissions. Attackers aim to control it, so defenders audit group changes, unusual logons, replication requests and misconfigurations that open paths to admin rights.
**Usage:** "Someone added an account to Domain Admins outside a change window, check AD right now."
**Related:** domain controller (DC), Kerberos, group policy, BloodHound
**Plain:** The central address book and key cabinet of a Windows company network: who exists and what they may access.
**Simple:** Whoever controls the school's master register and key cupboard can make themselves head teacher. That's why changes there are watched.

### domain controller (DC)
**Meaning:** A server that runs Active Directory and handles logons for the domain. It produces some of the most valuable security events, and a compromised one means the whole domain can no longer be trusted.
**Usage:** "Make sure every DC is forwarding its security log, we're missing one."
**Related:** Active Directory (AD), Windows Event Collector (WEC), Kerberos, DCSync
**Plain:** The main server that checks logins in a Windows company network.
**Simple:** The front desk that issues every visitor badge. If a crook takes over that desk, no badge can be believed.

### Microsoft Entra ID (Azure AD)
**Meaning:** Microsoft's cloud identity service, formerly Azure Active Directory. Its sign-in and audit logs show where accounts log in from, which protections applied and which apps gained permissions, key evidence for account takeover.
**Usage:** "Check Entra ID for risky sign-ins and any new app consent on that mailbox owner."
**Related:** Entra ID audit log, conditional access, MFA (multi-factor authentication), OAuth consent
**Plain:** Microsoft's online login service for companies. Its records show who signed in, from where and whether it looked odd.
**Simple:** A building's badge system in the cloud that notes each entry and flags a badge used from another city.

### identity provider (IdP, Okta)
**Meaning:** A central service that authenticates users and passes that proof to many applications, such as Okta. One stolen session can open all of them, so its sign-in, factor change and admin logs are watched closely.
**Usage:** "Revoke the user's sessions in the IdP first, then reset the password and factors."
**Related:** single sign-on, MFA (multi-factor authentication), session hijacking, authentication logs (login logs)
**Plain:** One login service that lets you into many work apps. That's convenient, and also why attackers want it.
**Simple:** One wristband for every ride at a fun park. Whoever snatches your band rides everything.

### Kerberos
**Meaning:** The main authentication protocol in Active Directory, based on tickets issued by the domain controller. Ticket request events can reveal password guessing, Kerberoasting or forged tickets, for example through weak encryption types or unusual request volume.
**Usage:** "One workstation requested tickets for fifty service accounts in a minute, that smells like Kerberoasting."
**Related:** Kerberoasting, golden ticket, domain controller (DC), NTLM
**Plain:** The system Windows company networks use to log you in with temporary digital tickets, so your password isn't sent around.
**Simple:** At a fair you pay once at the booth and get tickets for rides. A clerk noticing one person demanding hundreds gets suspicious.

### NTLM
**Meaning:** An older Windows challenge-response authentication protocol, still used when Kerberos can't be. It is open to relay and pass-the-hash abuse, so teams log where it is used, treat unexpected use as a lead and work to turn it off.
**Usage:** "Before we disable NTLM, audit which old apps still depend on it."
**Related:** Kerberos, pass-the-hash, NTLM relay, Active Directory (AD)
**Plain:** An old way Windows checks passwords that is easier to abuse than newer methods.
**Simple:** An old style of door lock still fitted on a few side doors. You note who uses those doors and plan to replace the locks.

### hash (MD5, SHA-256 file hash)
**Meaning:** A fixed-length fingerprint computed from a file's contents. Analysts use it to name a sample, look it up in threat intelligence and find it across machines. Changing one byte changes it, and MD5 is too weak to prove integrity.
**Usage:** "Give me the SHA-256, I'll check whether any other host has that file."
**Related:** IOC, VirusTotal, sample (malware specimen), prevalence (file or domain prevalence)
**Plain:** A short code calculated from a file that works like its fingerprint. The same file always gives the same code.
**Simple:** Two photos look identical, but if their fingerprint codes differ, something in one of them was changed.

### IP address (source and destination IP)
**Meaning:** The network address shown in most alerts: source for where traffic came from, destination for where it went. It helps pivot between logs, but NAT, DHCP, VPNs and shared hosting mean it doesn't reliably identify one person or machine.
**Usage:** "That source IP is our NAT gateway, I need the internal address from before translation."
**Related:** NAT, DHCP logs, ASN (autonomous system number), geolocation
**Plain:** IP stands for Internet Protocol. The address is a number saying where data comes from and where it's going.
**Simple:** A return address on a parcel helps trace it, but it may be a shared post box or simply not the real sender.

### port number (network port)
**Meaning:** A number from 0 to 65535 that says which service a connection is for, such as 443 for HTTPS or 3389 for RDP. It is a hint only, since any program can use any port, so analysts check the actual protocol.
**Usage:** "It's on port 443, but that traffic isn't TLS at all, which is odd."
**Related:** IP address (source and destination IP), protocol mismatch, firewall, RDP
**Plain:** A number that tells a computer which program or service should receive a connection.
**Simple:** Apartment numbers in one building: 443 usually houses the web, but nothing stops someone else moving in there.

### URL analysis (link inspection)
**Meaning:** Finding out where a reported link really leads without exposing a real user or machine: reading the domain carefully, expanding redirects, checking reputation and age, and loading it in a sandbox or scanning service.
**Usage:** "Run that link through URL analysis before anyone clicks it, the domain is two days old."
**Related:** phishing, urlscan.io, domain reputation, typosquatting
**Plain:** Checking a web link safely to see where it actually goes and whether it's a trap. URL means web address.
**Simple:** Before following a stranger's directions, you look up the address and notice it says "Bank Streeet" with three e's.

### Base64 (encoded data)
**Meaning:** An encoding that writes binary data as letters, digits and a few symbols. It is not encryption and decodes instantly. Analysts meet it in PowerShell commands, mail attachments and scripts, and long blobs on a command line deserve a look.
**Usage:** "Decode that Base64 blob, PowerShell encoded commands are usually UTF-16, so watch the null bytes."
**Related:** CyberChef, obfuscation (obfuscated script), malicious PowerShell script
**Plain:** A way of writing any data as ordinary characters. It looks secret, but anyone can turn it back.
**Simple:** Writing a message in Morse code: unreadable at a glance, yet anyone with the chart can decode it.

### regex (regular expression)
**Meaning:** A pattern language for matching text. Defenders use it to pull fields such as addresses and usernames out of raw logs and to match suspicious command lines in detection rules, taking care that patterns aren't slow or too broad.
**Usage:** "The regex misses the command when there are two spaces, loosen it with \s+."
**Related:** grok pattern (log parsing pattern), YARA, detection rule, field extraction
**Plain:** A regular expression is a compact way to describe text to search for, such as "anything shaped like an email address".
**Simple:** Asking for every word that starts with "un" and ends with "ed", instead of listing each word one by one.

### JSON (log format)
**Meaning:** A text format of named fields and nested values that many cloud services and security tools use for logs. It parses more reliably than free text, but nested arrays may need flattening before rules and searches can use them.
**Usage:** "The logs arrive as JSON, but the user name sits three levels deep, map it in the parser."
**Related:** log parsing, field extraction, normalization, CEF and LEEF (log formats)
**Plain:** A neat way of writing records as labels with values, so programs can read each piece. The letters stand for JavaScript Object Notation.
**Simple:** A filled-in form with labeled boxes is easier to sort than a handwritten paragraph saying the same things.

### API (security tool API)
**Meaning:** The programming interface of a security product, used by scripts and SOAR workflows to fetch alerts, search data and take actions such as isolating a host. Its keys are powerful, so they need narrow scopes and logging.
**Usage:** "Use the EDR's API to pull all open alerts for that host into the case."
**Related:** SOAR, API key handling (secrets vault for playbooks), response action (EDR response action)
**Plain:** An application programming interface lets one program ask another to do things, without a person clicking buttons.
**Simple:** Instead of walking to the guard desk, your script phones it: "lock door three and read me tonight's log."

### Python (security scripting)
**Meaning:** A programming language widely used by defenders to parse logs, query tool APIs, enrich indicators and automate repetitive triage steps. Small scripts often become shared tools, so they deserve version control and careful handling of secrets.
**Usage:** "I wrote a quick Python script that looks up all these hashes and dumps the results to CSV."
**Related:** security automation, API (security tool API), Jupyter notebook (hunting notebook), MSTICPy
**Plain:** A popular, fairly readable programming language that security teams use to make the computer do boring checks for them.
**Simple:** Instead of checking 300 web addresses by hand, you write ten lines once and let them do it during your coffee.

### GRC (governance, risk and compliance)
**Meaning:** The function that keeps security policies, the risk register, audits and regulatory duties in order. In a SOC's work it asks for evidence, tracks accepted risks and helps judge whether an incident must be reported.
**Usage:** "Loop in GRC, if personal data was touched there's a reporting deadline."
**Related:** compliance (SOC 2, PCI DSS, HIPAA), security policy, risk (security risk), breach notification
**Plain:** Governance, risk and compliance is the team that looks after rules, records of risks and proof for auditors.
**Simple:** Not the firefighters, but the people who keep the fire safety rules, note known hazards and file the report afterwards.

### third-party risk (vendor risk)
**Meaning:** Danger arriving through suppliers: their remote access, integrations, software updates or a breach of data they hold for you. Defenders keep track of vendor accounts and connections, monitor them and know how to cut them off quickly.
**Usage:** "The supplier got breached, disable their VPN account and search for anything it did this month."
**Related:** supply chain attack, service account, vendor access, security advisory
**Plain:** The risk that comes from other companies you rely on, if they get hacked or handle your data badly.
**Simple:** You lock your house well, but the cleaning company has a key. If their key box is robbed, your door is at risk.

### shadow IT
**Meaning:** Apps, cloud accounts and devices used for work without the IT or security team's knowledge. They usually have no logging, patching or protection, so attackers can act there unseen until the asset is found and brought under control.
**Usage:** "The leaked data came from a shadow IT file share we never had logs for."
**Related:** asset inventory, attack surface, external attack surface management (EASM), CASB
**Plain:** Technology people use at work without telling the people responsible for keeping it safe. IT means information technology.
**Simple:** A back door someone cut into the office for convenience. The guard doesn't know it exists, so nobody watches it.

### backup (immutable backup)
**Meaning:** Copies used to restore data and systems after an attack. Immutable or offline backups can't be altered or deleted for a set period, even by a stolen admin account, which matters because ransomware crews go after backups first.
**Usage:** "They deleted the online snapshots, but the immutable copy is intact, so we can restore."
**Related:** ransomware, restore test, recovery, air gap
**Plain:** Spare copies of your data. An immutable one can't be changed or erased for a while, not even by someone who breaks in.
**Simple:** Photos sealed in a time-locked safe: a burglar can tear up your albums, but can't touch those until the timer ends.
