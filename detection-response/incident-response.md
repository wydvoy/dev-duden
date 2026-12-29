# Incident Response

### Incident response (IR)
**Meaning:** The organised process of preparing for, detecting, containing, eradicating, and learning from security incidents.
**Usage:** "Incident response owns the host now; the SOC hands over evidence and steps back."
**Related:** incident commander, CSIRT, PIR
**Plain:** The organised way a team prepares for security problems, spots them, stops them spreading, removes them, and learns from them afterwards.
**Simple:** A school's fire drill plan: practise exits, sound the alarm, close doors, put out the fire, then discuss what went wrong.

### Incident response plan
**Meaning:** A documented plan defining roles, severity levels, communications, and procedures before an incident occurs.
**Usage:** "The incident response plan names who can approve isolating a production server at 2 a.m."
**Related:** IR playbook, tabletop exercise, escalation
**Plain:** A written plan, made in advance, that sets who does what, how serious problems are ranked, who must be told and what steps to follow during a security problem.
**Simple:** A family's emergency card on the fridge lists who calls whom, where to meet, and who grabs the pet.

### IR lifecycle (NIST phases)
**Meaning:** The classic cycle of preparation, detection and analysis, containment, eradication, recovery, and lessons learned.
**Usage:** "We skipped straight to containment, which the IR lifecycle allows when damage is live."
**Related:** preparation, containment, lessons learned
**Plain:** The standard stages of handling a security problem: prepare, detect and analyse, contain, remove the cause, recover, then learn lessons.
**Simple:** Handling a flooded kitchen: keep towels ready, notice water, turn off the tap, fix the pipe, mop up, then talk about it.

### Preparation phase
**Meaning:** Building plans, tooling, access, and training so responders can act immediately when an incident starts.
**Usage:** "Preparation is why we already have EDR isolation rights negotiated with the cloud team."
**Related:** IR plan, tabletop, tooling
**Plain:** Getting plans, tools, access rights and training ready ahead of time, so responders can act at once when a problem starts.
**Simple:** A goalkeeper studies past penalties, stretches and knows the team signals before the match, so they react instantly when the shot comes.

### Detection and analysis phase
**Meaning:** Confirming an incident is real, scoping impact, and judging severity before containment decisions.
**Usage:** "Detection and analysis confirmed finance data access, so severity went to one."
**Related:** triage, scoping, severity
**Plain:** Checking that a security problem is real, working out what it affects, and judging how serious it is before deciding how to stop it.
**Simple:** A parent hears a crash, checks it was really a vase, sees which room has glass, then decides how worried to be.

### Containment phase
**Meaning:** Limiting an incident's spread and damage while investigation continues, short- and long-term.
**Usage:** "Containment phase starts now: isolate the VLAN, keep the host powered for memory capture."
**Related:** short-term containment, eradication, isolation
**Plain:** Limiting how far a security problem spreads and how much damage it does while the investigation continues, using quick fixes first and sturdier ones later.
**Simple:** A leaking pipe: put a bucket under it now, then wrap the pipe properly until the plumber arrives.

### Eradication phase
**Meaning:** Removing the attacker's presence (malware, accounts, persistence) from affected systems.
**Usage:** "Eradication means rebuilding, not just deleting the one file we found."
**Related:** recovery, persistence, reimage
**Plain:** Removing everything the attacker left behind, such as harmful programs, accounts they created, and settings that let them come back.
**Simple:** After finding ants, you clean every crumb, seal the cracks and toss the infested cereal, not just squash the ants you saw.

### Recovery phase
**Meaning:** Restoring affected systems and services to normal operation with heightened monitoring.
**Usage:** "Recovery phase includes watching for re-entry for thirty days after rebuild."
**Related:** eradication, validation, return to service
**Plain:** Bringing affected systems and services back to normal use, while watching them more closely than usual.
**Simple:** After a broken arm heals, the cast comes off, but the doctor schedules extra check-ups for a while.

### Lessons learned phase
**Meaning:** Reviewing what happened, what worked, and what must change to prevent recurrence and improve response.
**Usage:** "The lessons learned phase produced four tracked action items, not a blame list."
**Related:** PIR, postmortem, action items
**Plain:** After a problem happens, people look at what went right and wrong. They decide what to change so it doesn't happen again.
**Simple:** After a game, players talk about what went wrong and agree to practice passing better next time.

### Severity 1 (SEV-1, critical)
**Meaning:** The highest incident severity: major impact, active damage, or imminent business-critical compromise.
**Usage:** "Declare a severity 1 and page leadership; the domain controllers are being encrypted."
**Related:** severity 2, incident commander, bridge
**Plain:** The most serious level for a security problem: major harm, damage happening right now, or a break-in about to hit systems the business cannot run without.
**Simple:** The whole school's power goes out during exams, so the principal is called at once and every teacher drops everything.

### Severity 2 (SEV-2, major)
**Meaning:** A serious incident with significant impact or confirmed compromise of important systems.
**Usage:** "Severity 2 keeps the normal bridge, with updates every two hours."
**Related:** severity 1, severity 3, escalation
**Plain:** A serious security problem with large effects, or one where important systems are confirmed to be broken into.
**Simple:** A school's main printer is jammed on report-card day: serious and urgent, but classes still run.

### Severity 3 (SEV-3, minor)
**Meaning:** A limited incident with contained impact handled by the responding team under standard process.
**Usage:** "One workstation, no lateral movement: severity 3, one handler, no bridge."
**Related:** severity 2, downgrade, closure criteria
**Plain:** A limited security problem with contained effects, handled by the responding team using its normal routine.
**Simple:** One classroom's projector stops working, so the usual tech helper fixes it without calling an assembly.

### Severity matrix (severity definitions)
**Meaning:** A table mapping impact, spread, and data sensitivity to severity levels and required actions.
**Usage:** "The severity matrix says any domain-admin compromise is automatically SEV-1."
**Related:** severity 1, impact assessment, SLA
**Plain:** A table that matches how much harm, how far a problem spread and how sensitive the data is to a severity level and the actions that level requires.
**Simple:** A hospital chart: a scraped knee waits, a broken arm goes next, a stopped heart gets every doctor at once.

### Incident commander (IC)
**Meaning:** The single owner of incident decisions, priorities, and communications during a major response.
**Usage:** "The incident commander approved isolation over the business owner's objection."
**Related:** comms lead, bridge, decision log
**Plain:** The one person who makes the final calls on decisions, priorities and communication during a major security response.
**Simple:** During a kitchen rush, the head chef alone decides which orders go first and what the servers tell customers.

### Incident handler (responder)
**Meaning:** A practitioner executing investigation, containment, and eradication tasks under the commander.
**Usage:** "Two handlers are on forensics; the third is resetting credentials fleet-wide."
**Related:** Tier 3 analyst, CSIRT, scoping
**Plain:** A team member who does the hands-on investigation, stopping and clean-up work, following the incident leader's direction.
**Simple:** Firefighters holding hoses and searching rooms, while the captain outside decides where they go.

### CSIRT / CERT (response team)
**Meaning:** The designated computer security incident response team accountable for incidents across an organisation.
**Usage:** "CSIRT takes the incident; the SOC keeps hunting for related alerts."
**Related:** IR team, incident handler, escalation
**Plain:** The official team responsible for handling computer security problems across a whole organisation.
**Simple:** A school's emergency team that steps in whenever any classroom has a crisis, no matter which building.

### Communications lead
**Meaning:** The responder owning internal and external messaging, stakeholder updates, and holding statements.
**Usage:** "The comms lead sent the first stakeholder update before rumours filled the gap."
**Related:** incident commander, stakeholder notification, spokesperson
**Plain:** The responder in charge of all messages during a security problem: updates for staff, leaders and outsiders, plus short prepared statements.
**Simple:** During a delayed flight, one gate agent makes every announcement, so passengers hear one clear story instead of rumours.

### Stakeholder notification
**Meaning:** Timed updates to executives, legal, affected teams, and regulators according to severity and law.
**Usage:** "Stakeholder notification at declaration, then hourly until containment."
**Related:** communications lead, regulatory notification, bridge
**Plain:** Giving leaders, lawyers, affected teams and regulators updates at set times, depending on how serious the problem is and what the law requires.
**Simple:** During a snowstorm, the school texts parents when buses stop, then every hour until roads reopen.

### Incident bridge (war room)
**Meaning:** The live coordination call or room where responders, owners, and leaders align during a major incident.
**Usage:** "Join the bridge now; decisions are being made on snapshot versus isolate."
**Related:** incident commander, decision log, comms lead
**Plain:** The live call or room where responders, system owners and leaders work together and agree on decisions during a major security problem.
**Simple:** When the stage lights fail before a concert, everyone crowds into the control booth to decide what to do.

### Decision log
**Meaning:** A timestamped record of key choices, who made them, and why, kept throughout the incident.
**Usage:** "Log why we delayed isolation; the PIR will ask."
**Related:** chain of custody, incident timeline, PIR
**Plain:** A record, with times, of the key choices made during a security problem, who made each one and why.
**Simple:** A ship's captain writes in a logbook: 3 p.m., turned north, my call, because the storm was building.

### Incident declaration
**Meaning:** The formal decision that an event is an incident at a stated severity, triggering the response plan.
**Usage:** "Incident declaration happened at 09:40 once exfiltration was confirmed."
**Related:** severity matrix, triage, escalation
**Plain:** The official decision that an event counts as a security problem at a stated seriousness level, which starts the response plan.
**Simple:** A referee blows the whistle and calls a foul, and the set routine for a free kick begins.

### Scoping (determining incident scope)
**Meaning:** Establishing which hosts, accounts, data, and time range the compromise actually touches.
**Usage:** "Scoping expanded to twelve hosts once the token-replay hunt finished."
**Related:** pivoting, impact assessment, containment
**Plain:** Working out exactly which computers, accounts, data and time period a security break-in really affected.
**Simple:** After a spilled drink, you check which papers, books and days of notes got wet before cleaning anything.

### Impact assessment
**Meaning:** Judging operational, financial, data, and reputational harm to set severity and priorities.
**Usage:** "Impact assessment found payroll data, which changed the legal notifications."
**Related:** severity matrix, scoping, stakeholder notification
**Plain:** Judging how much harm a security problem caused to operations, money, data and reputation, to set its seriousness and priorities.
**Simple:** After a hailstorm, you check the car: dents cost money, a cracked windshield stops you driving, so that gets fixed first.

### Initial access (initial access vector)
**Meaning:** How the attacker first entered (phishing, exposed service, valid account, or flaw) starting the incident clock.
**Usage:** "Initial access was a phished VPN credential with no MFA push fatigue limit."
**Related:** foothold, persistence, root cause
**Plain:** How an attacker first got in, such as a fake email, an exposed service, a stolen working account or a software flaw. It marks the start of the incident.
**Simple:** The thief got into the house through the unlocked back window, which tells you when and where the break-in started.

### Foothold
**Meaning:** The attacker's first established presence inside the environment from which further actions proceed.
**Usage:** "Burn the foothold only after capturing memory; it is our best evidence."
**Related:** initial access, persistence, containment
**Plain:** The attacker's first firm position inside the systems, from which they carry out further actions.
**Simple:** A climber hammers in the first anchor on a cliff, then uses it to move higher.

### Root cause
**Meaning:** The underlying condition or failure that allowed the incident, distinct from the attacker's immediate actions.
**Usage:** "Root cause was an unpatched gateway, not the analyst who missed the first alert."
**Related:** PIR, eradication, lessons learned
**Plain:** The underlying weakness or failure that let the security problem happen, separate from what the attacker did directly.
**Simple:** Rain soaked the carpet, but the real cause was a cracked roof tile that let it in.

### Host isolation (endpoint isolation)
**Meaning:** Cutting a compromised endpoint off from the network while keeping it powered for investigation.
**Usage:** "Host isolation went through EDR in seconds, and the beacon stopped."
**Related:** containment, network isolation, memory capture
**Plain:** Cutting one broken-into computer off from the network while leaving it switched on, so it can still be investigated.
**Simple:** A sick child stays in the nurse's room, away from classmates, but awake so the nurse can ask questions.

### Network isolation (segmentation)
**Meaning:** Firewall or VLAN changes that wall off affected segments from the rest of the environment.
**Usage:** "Network isolation of the lab VLAN stopped the spread without touching production."
**Related:** host isolation, containment, segmentation
**Plain:** Changing firewall or network settings to wall off affected parts of the network from everything else.
**Simple:** Closing the fire doors between hallways so smoke from one wing can't drift into the rest of the school.

### Short-term containment
**Meaning:** Immediate, reversible steps (isolate, disable, block) that stop damage while evidence is gathered.
**Usage:** "Short-term containment first; we can argue about rebuilds after the snapshot."
**Related:** containment, long-term containment, isolation
**Plain:** Quick, undoable steps, such as cutting a computer off, turning off an account or blocking an address, that stop damage while evidence is collected.
**Simple:** Throw a lid on a pan fire right away; decide later whether the stove needs replacing.

### Long-term containment
**Meaning:** Durable controls (new credentials, patched flaws, segmented access) keeping the attacker out during recovery.
**Usage:** "Long-term containment meant forcing a password reset plus phishing-resistant MFA."
**Related:** short-term containment, eradication, recovery
**Plain:** Lasting protections, such as new passwords, fixed flaws and tighter access, that keep the attacker out while systems are being restored.
**Simple:** After a break-in, you change all the locks and add a sturdier door while the house is being repaired.

### Account disablement
**Meaning:** Disabling compromised user or service accounts to cut attacker access immediately.
**Usage:** "Account disablement for the service account broke nothing except the attacker's tunnel."
**Related:** credential reset, token revocation, containment
**Plain:** Turning off user or program accounts that were broken into, to cut off the attacker's access immediately.
**Simple:** A gym deactivates a stolen membership card, so it stops opening the front door.

### Credential reset (forced password reset)
**Meaning:** Invalidating and reissuing credentials for accounts known or suspected compromised.
**Usage:** "Credential reset ran before the host rebuild, in case the attacker had more accounts."
**Related:** account disablement, session revocation, long-term containment
**Plain:** Cancelling the current passwords or keys for accounts known or suspected to be broken into, and issuing new ones.
**Simple:** After someone saw your locker code, the school gives you a new code and the old one stops working.

### Session and token revocation
**Meaning:** Killing active sessions, refresh tokens, and cookies so stolen access cannot be replayed.
**Usage:** "Session and token revocation mattered more than the password change for SSO."
**Related:** credential reset, token theft, containment
**Plain:** Ending all signed-in sessions and saved login passes so stolen access can't be reused, even if the password was already changed.
**Simple:** Changing your house key doesn't help if the thief already has a guest wristband, so the hotel cancels every active wristband too.

### Indicator blocking (blocklisting)
**Meaning:** Blocking known malicious domains, IPs, or hashes at proxy, DNS, firewall, or EDR layers.
**Usage:** "Indicator blocking bought time, but the attacker rotated domains within an hour."
**Related:** IOC, containment, short-term containment
**Plain:** Blocking known harmful website names, network addresses or file fingerprints at the network and device protections.
**Simple:** A school adds a known troublemaker's name and photo to the front desk's do-not-admit list.

### Evidence handling
**Meaning:** Collecting, preserving, and documenting potential evidence so it stays reliable and admissible.
**Usage:** "Evidence handling starts with the memory image before anyone reboots that server."
**Related:** chain of custody, hashing, legal hold
**Plain:** Collecting, protecting and recording possible evidence so it stays trustworthy and can be used in court.
**Simple:** A referee bags the disputed ball, labels it, and locks it away so nobody can swap it before the hearing.

### Chain of custody
**Meaning:** A documented record of who collected, handled, transformed, and stored evidence, and when.
**Usage:** "Chain of custody has a gap for Friday night; legal will ask about it."
**Related:** evidence handling, hashing, legal hold
**Plain:** A written record of who collected, handled, changed and stored each piece of evidence, and when.
**Simple:** A lost wallet passes from finder to guard to police, and each person signs and dates the form.

### Evidence hashing (integrity hash)
**Meaning:** Computing cryptographic hashes of collected images and files to prove they were not altered.
**Usage:** "Evidence hashing at acquisition let us prove the image matched the disk later."
**Related:** chain of custody, forensic image, preservation
**Plain:** Creating a unique fingerprint of collected copies and files, calculated from their contents, to prove later that they were not changed.
**Simple:** You weigh a sealed jar of coins and write the exact weight on it, so any later difference shows tampering.

### Legal hold (litigation hold)
**Meaning:** An instruction to preserve relevant data and suspend deletion for legal or regulatory reasons.
**Usage:** "Legal hold covers mailboxes and logs touching the affected accounts."
**Related:** evidence handling, retention, regulatory notification
**Plain:** An instruction to keep all relevant data and stop any automatic deletion, because of legal or regulatory needs.
**Simple:** A teacher tells everyone not to throw out any test papers because a parent is disputing a grade.

### Volatile evidence loss (reboot risk)
**Meaning:** The destruction of memory-only evidence (processes, connections, keys) caused by reboot or shutdown.
**Usage:** "Volatile evidence loss is why nobody touched that host until forensics arrived."
**Related:** memory capture, order of volatility, evidence handling
**Plain:** Losing evidence that exists only in a computer's working memory, such as running programs, open connections and keys, when the machine restarts or shuts down.
**Simple:** Footprints in fresh snow vanish once someone shovels the path, so you photograph them before anyone touches a shovel.

### Memory capture (live response acquisition)
**Meaning:** Collecting RAM contents from a live system before containment or reboot destroys them.
**Usage:** "Memory capture first, host isolation second: the sequence is in the playbook."
**Related:** volatile evidence, live response, forensics
**Plain:** Copying the contents of a running computer's working memory before isolating it or restarting it destroys that information.
**Simple:** Snap a photo of the whiteboard before the janitor wipes it clean at the end of the day.

### Reimage (rebuild from gold image)
**Meaning:** Wiping and reinstalling a system from a known-good image to guarantee eradication.
**Usage:** "Reimage, don't clean: cleaning leaves doubt about persistence we never saw."
**Related:** eradication, recovery, gold image
**Plain:** Erasing a system completely and reinstalling it from a known-good master copy, so nothing the attacker left can remain.
**Simple:** Instead of picking mould out of a cake, you bin it and bake a new one from the trusted recipe.

### Eradication verification (clean check)
**Meaning:** Confirming with hunts, scans, and log review that attacker presence is actually gone.
**Usage:** "Eradication verification ran the full hunt suite on rebuilt hosts before reconnect."
**Related:** eradication, recovery, validation
**Plain:** Checking with searches, scans and log reviews that the attacker is truly gone from the systems.
**Simple:** After clearing mice from a house, you set new traps and check for droppings for days before calling it done.

### Return to service (service restoration)
**Meaning:** Putting recovered systems back into production under agreed criteria and monitoring.
**Usage:** "Return to service needs the commander's sign-off and a rollback plan."
**Related:** recovery phase, validation, monitoring
**Plain:** Putting recovered systems back into everyday use once agreed conditions are met, while keeping watch on them.
**Simple:** A repaired roller coaster reopens only after the inspector signs off, with staff watching the first few rides.

### Recovery validation
**Meaning:** Testing that restored services function correctly and securely before users depend on them.
**Usage:** "Recovery validation caught a broken trust relationship the rebuild introduced."
**Related:** return to service, eradication verification, testing
**Plain:** Testing that restored services work correctly and safely before people start relying on them again.
**Simple:** After fixing your bike's brakes, you test them on a quiet street before riding to school.

### Post-incident review (PIR)
**Meaning:** A structured review after closure examining timeline, decisions, impact, and improvements.
**Usage:** "The PIR is scheduled within five days while memories are fresh."
**Related:** lessons learned, root cause, action items
**Plain:** A structured meeting after a security problem is closed, going over what happened when, the decisions made, the harm, and what to improve.
**Simple:** After a lost football match, the team watches the replay together and lists three things to practise.

### Blameless postmortem
**Meaning:** A review culture analysing system and process failures without attributing personal blame.
**Usage:** "Blameless postmortem norms got us the honest timeline nobody volunteers otherwise."
**Related:** PIR, root cause, safety culture
**Plain:** A way of reviewing failures that looks at how systems and processes went wrong, without blaming individual people.
**Simple:** After the class play's curtain falls early, everyone asks why the cue was unclear, not who pulled the rope.

### Action items (remediation tracking)
**Meaning:** Owned, dated improvements arising from the PIR, tracked until verified complete.
**Usage:** "Every action item needs an owner and a date, or it is just a wish."
**Related:** PIR, lessons learned, backlog
**Plain:** Specific improvements from the post-problem review, each with an owner and a due date, followed until they are confirmed done.
**Simple:** A chore chart: fix the gate, Sam, by Friday; buy a new lock, Jo, by Monday. Each gets ticked only when finished.

### Incident timeline (response timeline)
**Meaning:** The chronological reconstruction of attacker actions and defender decisions for the incident.
**Usage:** "Build the incident timeline from four sources before the PIR, not during it."
**Related:** decision log, forensics timeline, scoping
**Plain:** A step-by-step reconstruction, in time order, of what the attacker did and what the defenders decided during the security problem.
**Simple:** Retelling a lost-dog day: gate left open at 9, dog spotted at 10, family searched park at 11, dog found at noon.

### Tabletop exercise
**Meaning:** A discussion-based simulation walking leaders and responders through a hypothetical incident and the plan.
**Usage:** "The tabletop exposed that nobody knew who could approve a shutdown."
**Related:** preparation, simulation, IR plan
**Plain:** A discussion-based practice session where leaders and responders talk through a made-up security problem and how the plan would handle it.
**Simple:** Families sit around a kitchen table and talk through what each person would do if a fire started tonight.

### IR simulation (drill, game day)
**Meaning:** A live or semi-live rehearsal injecting realistic alerts and complications into the response process.
**Usage:** "An IR simulation measured our isolation time without touching real production."
**Related:** tabletop exercise, preparation, metrics
**Plain:** A live or nearly live practice run that feeds realistic alerts and surprise complications into the team's real response process.
**Simple:** A surprise fire drill where one exit is blocked on purpose, so everyone must find another way out.

### IR playbook
**Meaning:** A scenario-specific response procedure (ransomware, account takeover) with steps, owners, and approvals.
**Usage:** "Follow the IR playbook for account takeover: revoke tokens before resetting passwords."
**Related:** runbook, SOAR playbook, preparation
**Plain:** A step-by-step procedure for one specific kind of security problem, listing the actions, who does each one, and who must approve them.
**Simple:** A recipe card just for a burnt dinner: open windows, Dad calls for pizza, Mum decides whether to cancel guests.

### Regulatory notification
**Meaning:** Notifying regulators, and where required affected individuals, within legal deadlines after personal-data breaches.
**Usage:** "Regulatory notification clock started at awareness, not at containment."
**Related:** legal hold, stakeholder notification, communications lead
**Plain:** Telling the authorities, and affected people where required, about a leak of personal information within the deadlines the law sets.
**Simple:** A shop loses its customer list and must tell the authorities and each customer by the legal deadline.

### Attacker communications handling
**Meaning:** Controlled handling of ransom or extortion messages through legal and leadership, preserving evidence and options.
**Usage:** "Attacker communications go straight to legal; nobody replies from the SOC mailbox."
**Related:** extortion, preservation, incident commander
**Plain:** Handling ransom or threat messages from attackers carefully, through lawyers and leaders, while keeping the messages as evidence and keeping all choices open.
**Simple:** A kidnapping note arrives in a film; the family hands it to the detective, keeps a copy, and doesn't reply alone.

### Severity downgrade (de-escalation)
**Meaning:** Reducing incident severity as containment succeeds and impact is bounded.
**Usage:** "Severity downgrade to three once scoping showed a single host and no exfiltration."
**Related:** severity matrix, closure criteria, bridge
**Plain:** Lowering a security problem's seriousness level once stopping it is working and its harm is known to have limits.
**Simple:** A wildfire alert drops from evacuate to stay alert once firefighters have circled the blaze.

### Incident closure criteria
**Meaning:** Agreed conditions (eradicated, recovered, monitored, actions owned) for formally closing an incident.
**Usage:** "Closure criteria include thirty days of clean hunts, not just a rebuilt laptop."
**Related:** downgrade, PIR, action items
**Plain:** Agreed conditions, such as attacker removed, systems restored, monitoring in place and follow-up tasks owned, that must be met before a security problem is officially closed.
**Simple:** A broken-leg patient leaves hospital only when the bone is set, they can walk, and a check-up is booked.

### business email compromise (BEC)
**Meaning:** Fraud in which attackers take over or impersonate a business email account, such as an executive's or supplier's, to trick staff into wiring money, changing bank details or sending sensitive data. It often uses no malware at all.
**Usage:** "The 'new bank details' email came from the supplier's real, compromised mailbox: textbook BEC."
**Related:** phishing, account takeover, mailbox rule abuse
**Plain:** A scam where criminals take over or fake a company's email to trick employees into sending money or private information.
**Simple:** An email that looks exactly like it's from your boss, urgently asking you to pay a new supplier.

### patch management
**Meaning:** The process of tracking, testing, prioritizing and deploying software and firmware updates across systems, usually ranked by vulnerability severity and exploitation. It is a core remediation step after incidents and a key preventive control.
**Usage:** "Patch management missed the VPN appliance, and that's exactly how they got in."
**Related:** vulnerability management, CVE (Common Vulnerabilities and Exposures), remediation
**Plain:** The routine of keeping all of an organization's software updated with fixes, especially security fixes, in a careful and planned way.
**Simple:** Like a building manager regularly replacing worn locks before burglars find them.

### after-action report (AAR)
**Meaning:** A written review produced after an incident or exercise that records what happened, what went well, what failed and the concrete improvements with owners and deadlines. It turns lessons learned into tracked work.
**Usage:** "The AAR from the tabletop has six action items; two are logging gaps we still haven't closed."
**Related:** Lessons learned phase, postmortem (post-incident review, retro), Tabletop exercise, Incident response plan
**Plain:** A written summary made after an incident or practice drill, listing what went well, what went wrong and what to fix next.
**Simple:** After a school fire drill, the teachers write down which exits jammed and who will fix them.

### compromise assessment
**Meaning:** A proactive investigation, usually combining endpoint sweeps, log review and threat hunting, to determine whether an environment is already breached or has been in the past. It is often run before an acquisition, after a near miss or when a threat is suspected but unconfirmed.
**Usage:** "Before the merger closes, we want a compromise assessment on their domain controllers."
**Related:** Threat hunting, Dwell time, Indicator of compromise (IOC), DFIR (digital forensics and incident response)
**Plain:** A check-up to find out whether attackers are already hiding inside an organisation's systems, even if no alarm has gone off.
**Simple:** Having a house inspected for termites before buying it, even though no damage is visible yet.

### DKIM (DomainKeys Identified Mail)
**Meaning:** An email authentication method where the sending server signs selected headers and the body, and receivers verify the signature with a public key published in the sender domain's DNS. It proves the domain authorised the message and that signed parts were not altered.
**Usage:** "DKIM passed for the vendor's domain, so the invoice wasn't spoofed; their mailbox was compromised."
**Related:** SPF (Sender Policy Framework), DMARC (Domain-based Message Authentication, Reporting and Conformance), business email compromise (BEC), Signature verification
**Plain:** A way for email to carry a hidden digital seal from the sending organisation. The receiver checks the seal to confirm the email really came from that organisation and wasn't changed.
**Simple:** A wax seal on a letter: if it's intact and matches the sender's stamp, nobody tampered with it.

### DMARC (Domain-based Message Authentication, Reporting and Conformance)
**Meaning:** A DNS-published email policy that requires SPF or DKIM to pass and align with the visible From domain, tells receivers whether to accept, quarantine or reject failing mail, and sends aggregate and failure reports back to the domain owner.
**Usage:** "Move DMARC from p=none to p=reject once the reports show all our senders aligned."
**Related:** SPF (Sender Policy Framework), DKIM (DomainKeys Identified Mail), phishing (spear phishing), business email compromise (BEC)
**Plain:** A rule an organisation publishes telling other email systems what to do with messages that pretend to come from it but fail checks, and asking for reports back.
**Simple:** A company telling the post office: "if a letter claims to be from us without our seal, bin it and tell us."

### NIST SP 800-61 (Computer Security Incident Handling Guide)
**Meaning:** A US NIST special publication on building and running incident response. Its classic four-phase lifecycle (preparation; detection and analysis; containment, eradication and recovery; post-incident activity) is still widely used, while Revision 3 (2025) reorganises the guidance around NIST CSF 2.0.
**Usage:** "Our IR plan follows the 800-61 lifecycle, so auditors map it straight to the controls."
**Related:** Incident response plan, PICERL (SANS incident response model), Containment phase, Lessons learned phase
**Plain:** A free US government guide on how organisations should prepare for, handle and learn from security incidents.
**Simple:** The official first-aid manual that tells every workplace how to prepare, treat, and review an injury.

### ransomware response
**Meaning:** The incident response process specific to ransomware: isolating affected systems, scoping encryption and data theft, preserving evidence, checking backup integrity, handling legal, regulatory and extortion decisions, then rebuilding and restoring safely.
**Usage:** "Ransomware response step one: pull the hypervisor hosts off the network before the backups get hit."
**Related:** ransomware, immutable backup, Containment phase, Volume Shadow Copies (VSS, Volume Shadow Copy Service)
**Plain:** The set of steps an organisation follows when ransomware locks its files: stop the spread, see what was hit or stolen, decide on next steps and restore from backups.
**Simple:** After a flood, you shut off the water, check what's ruined, call insurance, then dry and rebuild room by room.

### SPF (Sender Policy Framework)
**Meaning:** An email authentication method where a domain publishes a DNS TXT record listing the servers allowed to send mail for it, which receivers check against the envelope sender. It does not protect the visible From address on its own, which is why DMARC alignment exists.
**Usage:** "Add the new mail provider to the SPF record before the 10-lookup limit bites us."
**Related:** DKIM (DomainKeys Identified Mail), DMARC (Domain-based Message Authentication, Reporting and Conformance), phishing (spear phishing), business email compromise (BEC)
**Plain:** A public list an organisation puts online naming which computers are allowed to send its email, so others can spot fakes.
**Simple:** A company's official list of approved couriers; a parcel from anyone else is suspicious.

### forensic readiness
**Meaning:** Preparing an organisation before any incident so evidence can be collected quickly and reliably: enabling the right logs and retention, syncing clocks, deploying collection tools, and defining evidence-handling procedures. It lowers investigation cost and time.
**Usage:** "Forensic readiness means command-line logging is on and kept for 90 days before we need it."
**Related:** Incident response plan, Evidence handling, log time synchronization (NTP for logs), Log source
**Plain:** Getting set up in advance so that, if something bad happens, the evidence you need already exists and can be gathered quickly.
**Simple:** Installing security cameras before a break-in, not after it.

### illicit consent grant (OAuth consent phishing)
**Meaning:** An attack where a user is tricked into approving a malicious OAuth application's permission request, giving the attacker token-based access to mail, files or other data without stealing the password. Password resets do not remove it; the app grant must be revoked.
**Usage:** "Resetting her password won't help; it's an illicit consent grant, so revoke the app's tokens."
**Related:** OAuth 2.0, Consent screen, phishing (spear phishing), Identity provider (IdP)
**Plain:** A scam where someone is fooled into clicking "Allow" for a fake app, which then gets access to their email or files without needing their password.
**Simple:** Signing a form that lets a stranger collect your mail, thinking it was a delivery receipt.

### IR retainer (incident response retainer)
**Meaning:** A pre-arranged contract with an external incident response firm that guarantees fast engagement, agreed rates and response times when an incident happens. Unused hours are often converted into readiness services like tabletop exercises.
**Usage:** "Call the IR retainer now; their SLA is four hours to have someone on the case."
**Related:** Incident response plan, DFIR (digital forensics and incident response), Tabletop exercise, postmortem (post-incident review, retro)
**Plain:** An agreement signed in advance with outside security experts so they can start helping straight away when an attack happens.
**Simple:** Having a plumber on call with a signed deal, so they come at 2 a.m. without haggling.

### PICERL (SANS incident response model)
**Meaning:** The six-phase incident response model associated with SANS: Preparation, Identification, Containment, Eradication, Recovery and Lessons learned. It is a common alternative to the NIST SP 800-61 lifecycle, splitting the same work into finer steps.
**Usage:** "In PICERL terms we're past containment; eradication means reimaging all three hosts."
**Related:** NIST SP 800-61 (Computer Security Incident Handling Guide), Containment phase, Eradication phase, Lessons learned phase
**Plain:** A six-step plan for handling security incidents: get ready, spot the problem, stop it spreading, remove it, get back to normal, and learn from it.
**Simple:** Handling a kitchen fire: keep an extinguisher, notice smoke, close the door, put it out, clean up, then fix the faulty toaster.

### patient zero (first compromised host)
**Meaning:** The first system or account compromised in an incident. Finding it reveals the entry route and the true start date, so you know which logs and backups can still be trusted.
**Usage:** "The alerts start on Monday, but patient zero was a contractor laptop three weeks earlier."
**Related:** Initial access (initial access vector), Scoping (determining incident scope), Dwell time, Incident timeline (response timeline)
**Plain:** The first computer or account the attacker got into. Everything else spread from there.
**Simple:** Tracing a cold through the office back to the first person who sneezed.

### krbtgt reset (double krbtgt password reset)
**Meaning:** Changing the password of the Active Directory krbtgt account twice, so that forged golden tickets stop working. Two changes are needed because the previous password stays valid; rushing the second one breaks legitimate tickets and replication.
**Usage:** "Do the second krbtgt reset only after replication is done and the old tickets have expired."
**Related:** golden ticket, Kerberos, Credential reset (forced password reset), Eradication phase
**Plain:** Changing the secret that signs all login tickets on a company network. It must be done twice to shut out forged tickets.
**Simple:** The door accepts this year's and last year's stamp, so the stamp must change twice.

### out-of-band communication (OOB comms)
**Meaning:** Coordinating an incident over a channel independent of the affected environment, such as a separate chat tenant or phone tree. Intruders with mailbox or chat access otherwise read the response plan.
**Usage:** "They have an admin mailbox, so move to out-of-band communication before we discuss containment."
**Related:** Incident bridge (war room), Communications lead, business email compromise (BEC)
**Plain:** Using a separate way to talk during an attack, in case the intruder is reading the normal one.
**Simple:** A thief has stolen one of the police radios, so the officers switch to their phones.

### GDPR 72-hour breach notification (Article 33 notification)
**Meaning:** The GDPR duty to report a personal data breach to the supervisory authority without undue delay and, where feasible, within 72 hours of becoming aware, unless a risk to people is unlikely. Details may follow in stages, and high risk also means informing the people affected.
**Usage:** "Send the first notice with what we know now, Article 33 lets us add details after the 72 hours."
**Related:** Regulatory notification, NIS2 incident reporting, Impact assessment, Decision log
**Plain:** EU law gives companies about three days to tell the authorities when personal data has leaked and people could be harmed.
**Simple:** Reporting a car accident promptly with the basic facts, and sending the repair report later.

### NIS2 incident reporting (24/72 hour reporting)
**Meaning:** The staged reporting duty for essential and important entities under the EU NIS2 directive: an early warning within 24 hours of becoming aware of a significant incident, a notification within 72 hours and a final report within one month of that notification.
**Usage:** "The early warning is due in 24 hours, it only has to say whether we suspect an attack and whether other countries could be affected."
**Related:** GDPR 72-hour breach notification, CRA vulnerability reporting, Regulatory notification, CSIRT / CERT (response team)
**Plain:** EU rules make important organisations report serious cyber incidents in steps: a quick warning, then details, then a full report.
**Simple:** A ship sends a short distress call first, a position report next, and the full log later.

### CRA vulnerability reporting (Cyber Resilience Act reporting)
**Meaning:** The EU Cyber Resilience Act duty, applying since 11 September 2026, for makers of products with digital elements to report actively exploited vulnerabilities and severe incidents. Deadlines are 24 hours for a warning and 72 hours for a notification, through ENISA's Single Reporting Platform.
**Usage:** "A customer confirms exploitation in the wild, so the CRA clock for the 24 hour warning is running."
**Related:** NIS2 incident reporting, 0day / N-day, security advisory, Regulatory notification
**Plain:** Companies selling digital products in the EU must quickly report flaws that attackers are already using.
**Simple:** A toy maker must alert the authorities the day it learns children are getting hurt, before the fix exists.

### SEC Form 8-K Item 1.05 (material cybersecurity incident disclosure)
**Meaning:** The US rule requiring listed companies to disclose a cybersecurity incident within four business days after deciding it is material. The clock starts at the materiality decision, which must itself be made without unreasonable delay.
**Usage:** "Legal decides on materiality today, and from then we have four business days for the 8-K."
**Related:** Regulatory notification, Impact assessment, Stakeholder notification, GDPR 72-hour breach notification
**Plain:** Companies on the US stock market must publicly report a serious cyberattack within days of judging it important to investors.
**Simple:** The countdown starts when the referee calls the foul, not when the shirt was pulled.

### cyber insurance
**Meaning:** Insurance that covers costs of security incidents such as forensics, recovery, legal help and business interruption. Policies require controls like MFA, contain exclusions, and often demand early notice and the use of approved response firms.
**Usage:** "Call the cyber insurance hotline before hiring anyone, the policy only pays for approved firms."
**Related:** IR retainer (incident response retainer), ransomware response, Incident response plan
**Plain:** Insurance against the cost of cyberattacks. It pays only if you met the security conditions and followed the rules.
**Simple:** Fire insurance that asks about your smoke detectors, and refuses to pay if they had no batteries.

### ransomware negotiation (ransom negotiation)
**Meaning:** Communication with an extortion group, usually by specialists, to buy time, verify stolen data and possibly reduce the demand. Paying gives no guarantee of deletion or working recovery, and payments to sanctioned groups can be illegal.
**Usage:** "The negotiator asks for proof of data first, which gives us two more days to test the backups."
**Related:** ransomware response, double extortion, decryptor (decryption tool), Attacker communications handling
**Plain:** Specialists talk to the criminals to gain time and facts, whether or not the victim ever pays.
**Simple:** A trained negotiator keeps the kidnapper talking while the others search the building.

### decryptor (decryption tool)
**Meaning:** A program that restores files encrypted by ransomware, supplied by the attackers after payment or released free when researchers or police obtain the keys. It is often slow and can damage files, so work on copies.
**Usage:** "Check whether a free decryptor exists for this family before anyone talks about paying."
**Related:** ransomware, ransomware negotiation, immutable backup, malware family
**Plain:** A tool that unlocks files that ransomware had scrambled. Sometimes experts publish one for free.
**Simple:** The burglar's key fits, but it scratches the lock, so try it on the spare door first.

### NIST CSF (NIST Cybersecurity Framework)
**Meaning:** A voluntary framework from NIST that organises security outcomes. Version 2.0, from 2024, has six functions: Govern, Identify, Protect, Detect, Respond and Recover. It describes what to achieve, not which product or control to use.
**Usage:** "We score well on Protect in the CSF, and badly on Detect and Recover."
**Related:** NIST SP 800-61 (Computer Security Incident Handling Guide), IR lifecycle (NIST phases), MITRE ATT&CK framework
**Plain:** A widely used outline of what good cybersecurity covers, from planning through to recovering after an attack.
**Simple:** A school report with six subjects, showing where you are strong and where you need tutoring.
