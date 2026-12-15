# Incident Response

### Incident response (IR)
**Meaning:** The organised process of preparing for, detecting, containing, eradicating, and learning from security incidents.
**Usage:** "Incident response owns the host now; the SOC hands over evidence and steps back."
**Related:** incident commander, CSIRT, PIR

### Incident response plan
**Meaning:** A documented plan defining roles, severity levels, communications, and procedures before an incident occurs.
**Usage:** "The incident response plan names who can approve isolating a production server at 2 a.m."
**Related:** IR playbook, tabletop exercise, escalation

### IR lifecycle (NIST phases)
**Meaning:** The classic cycle of preparation, detection and analysis, containment, eradication, recovery, and lessons learned.
**Usage:** "We skipped straight to containment, which the IR lifecycle allows when damage is live."
**Related:** preparation, containment, lessons learned

### Preparation phase
**Meaning:** Building plans, tooling, access, and training so responders can act immediately when an incident starts.
**Usage:** "Preparation is why we already have EDR isolation rights negotiated with the cloud team."
**Related:** IR plan, tabletop, tooling

### Detection and analysis phase
**Meaning:** Confirming an incident is real, scoping impact, and judging severity before containment decisions.
**Usage:** "Detection and analysis confirmed finance data access, so severity went to one."
**Related:** triage, scoping, severity

### Containment phase
**Meaning:** Limiting an incident's spread and damage while investigation continues, short- and long-term.
**Usage:** "Containment phase starts now: isolate the VLAN, keep the host powered for memory capture."
**Related:** short-term containment, eradication, isolation

### Eradication phase
**Meaning:** Removing the attacker's presence (malware, accounts, persistence) from affected systems.
**Usage:** "Eradication means rebuilding, not just deleting the one file we found."
**Related:** recovery, persistence, reimage

### Recovery phase
**Meaning:** Restoring affected systems and services to normal operation with heightened monitoring.
**Usage:** "Recovery phase includes watching for re-entry for thirty days after rebuild."
**Related:** eradication, validation, return to service

### Lessons learned phase
**Meaning:** Reviewing what happened, what worked, and what must change to prevent recurrence and improve response.
**Usage:** "The lessons learned phase produced four tracked action items, not a blame list."
**Related:** PIR, postmortem, action items

### Severity 1 (SEV-1, critical)
**Meaning:** The highest incident severity: major impact, active damage, or imminent business-critical compromise.
**Usage:** "Declare a severity 1 and page leadership; the domain controllers are being encrypted."
**Related:** severity 2, incident commander, bridge

### Severity 2 (SEV-2, major)
**Meaning:** A serious incident with significant impact or confirmed compromise of important systems.
**Usage:** "Severity 2 keeps the normal bridge, with updates every two hours."
**Related:** severity 1, severity 3, escalation

### Severity 3 (SEV-3, minor)
**Meaning:** A limited incident with contained impact handled by the responding team under standard process.
**Usage:** "One workstation, no lateral movement: severity 3, one handler, no bridge."
**Related:** severity 2, downgrade, closure criteria

### Severity matrix (severity definitions)
**Meaning:** A table mapping impact, spread, and data sensitivity to severity levels and required actions.
**Usage:** "The severity matrix says any domain-admin compromise is automatically SEV-1."
**Related:** severity 1, impact assessment, SLA

### Incident commander (IC)
**Meaning:** The single owner of incident decisions, priorities, and communications during a major response.
**Usage:** "The incident commander approved isolation over the business owner's objection."
**Related:** comms lead, bridge, decision log

### Incident handler (responder)
**Meaning:** A practitioner executing investigation, containment, and eradication tasks under the commander.
**Usage:** "Two handlers are on forensics; the third is resetting credentials fleet-wide."
**Related:** Tier 3 analyst, CSIRT, scoping

### CSIRT / CERT (response team)
**Meaning:** The designated computer security incident response team accountable for incidents across an organisation.
**Usage:** "CSIRT takes the incident; the SOC keeps hunting for related alerts."
**Related:** IR team, incident handler, escalation

### Communications lead
**Meaning:** The responder owning internal and external messaging, stakeholder updates, and holding statements.
**Usage:** "The comms lead sent the first stakeholder update before rumours filled the gap."
**Related:** incident commander, stakeholder notification, spokesperson

### Stakeholder notification
**Meaning:** Timed updates to executives, legal, affected teams, and regulators according to severity and law.
**Usage:** "Stakeholder notification at declaration, then hourly until containment."
**Related:** communications lead, regulatory notification, bridge

### Incident bridge (war room)
**Meaning:** The live coordination call or room where responders, owners, and leaders align during a major incident.
**Usage:** "Join the bridge now; decisions are being made on snapshot versus isolate."
**Related:** incident commander, decision log, comms lead

### Decision log
**Meaning:** A timestamped record of key choices, who made them, and why, kept throughout the incident.
**Usage:** "Log why we delayed isolation; the PIR will ask."
**Related:** chain of custody, incident timeline, PIR

### Incident declaration
**Meaning:** The formal decision that an event is an incident at a stated severity, triggering the response plan.
**Usage:** "Incident declaration happened at 09:40 once exfiltration was confirmed."
**Related:** severity matrix, triage, escalation

### Scoping (determining incident scope)
**Meaning:** Establishing which hosts, accounts, data, and time range the compromise actually touches.
**Usage:** "Scoping expanded to twelve hosts once the token-replay hunt finished."
**Related:** pivoting, impact assessment, containment

### Impact assessment
**Meaning:** Judging operational, financial, data, and reputational harm to set severity and priorities.
**Usage:** "Impact assessment found payroll data, which changed the legal notifications."
**Related:** severity matrix, scoping, stakeholder notification

### Initial access (initial access vector)
**Meaning:** How the attacker first entered (phishing, exposed service, valid account, or flaw) starting the incident clock.
**Usage:** "Initial access was a phished VPN credential with no MFA push fatigue limit."
**Related:** foothold, persistence, root cause

### Foothold
**Meaning:** The attacker's first established presence inside the environment from which further actions proceed.
**Usage:** "Burn the foothold only after capturing memory; it is our best evidence."
**Related:** initial access, persistence, containment

### Root cause
**Meaning:** The underlying condition or failure that allowed the incident, distinct from the attacker's immediate actions.
**Usage:** "Root cause was an unpatched gateway, not the analyst who missed the first alert."
**Related:** PIR, eradication, lessons learned

### Host isolation (endpoint isolation)
**Meaning:** Cutting a compromised endpoint off from the network while keeping it powered for investigation.
**Usage:** "Host isolation went through EDR in seconds, and the beacon stopped."
**Related:** containment, network isolation, memory capture

### Network isolation (segmentation)
**Meaning:** Firewall or VLAN changes that wall off affected segments from the rest of the environment.
**Usage:** "Network isolation of the lab VLAN stopped the spread without touching production."
**Related:** host isolation, containment, segmentation

### Short-term containment
**Meaning:** Immediate, reversible steps (isolate, disable, block) that stop damage while evidence is gathered.
**Usage:** "Short-term containment first; we can argue about rebuilds after the snapshot."
**Related:** containment, long-term containment, isolation

### Long-term containment
**Meaning:** Durable controls (new credentials, patched flaws, segmented access) keeping the attacker out during recovery.
**Usage:** "Long-term containment meant forcing a password reset plus phishing-resistant MFA."
**Related:** short-term containment, eradication, recovery

### Account disablement
**Meaning:** Disabling compromised user or service accounts to cut attacker access immediately.
**Usage:** "Account disablement for the service account broke nothing except the attacker's tunnel."
**Related:** credential reset, token revocation, containment

### Credential reset (forced password reset)
**Meaning:** Invalidating and reissuing credentials for accounts known or suspected compromised.
**Usage:** "Credential reset ran before the host rebuild, in case the attacker had more accounts."
**Related:** account disablement, session revocation, long-term containment

### Session and token revocation
**Meaning:** Killing active sessions, refresh tokens, and cookies so stolen access cannot be replayed.
**Usage:** "Session and token revocation mattered more than the password change for SSO."
**Related:** credential reset, token theft, containment

### Indicator blocking (blocklisting)
**Meaning:** Blocking known malicious domains, IPs, or hashes at proxy, DNS, firewall, or EDR layers.
**Usage:** "Indicator blocking bought time, but the attacker rotated domains within an hour."
**Related:** IOC, containment, short-term containment

### Evidence handling
**Meaning:** Collecting, preserving, and documenting potential evidence so it stays reliable and admissible.
**Usage:** "Evidence handling starts with the memory image before anyone reboots that server."
**Related:** chain of custody, hashing, legal hold

### Chain of custody
**Meaning:** A documented record of who collected, handled, transformed, and stored evidence, and when.
**Usage:** "Chain of custody has a gap for Friday night; legal will ask about it."
**Related:** evidence handling, hashing, legal hold

### Evidence hashing (integrity hash)
**Meaning:** Computing cryptographic hashes of collected images and files to prove they were not altered.
**Usage:** "Evidence hashing at acquisition let us prove the image matched the disk later."
**Related:** chain of custody, forensic image, preservation

### Legal hold (litigation hold)
**Meaning:** An instruction to preserve relevant data and suspend deletion for legal or regulatory reasons.
**Usage:** "Legal hold covers mailboxes and logs touching the affected accounts."
**Related:** evidence handling, retention, regulatory notification

### Volatile evidence loss (reboot risk)
**Meaning:** The destruction of memory-only evidence (processes, connections, keys) caused by reboot or shutdown.
**Usage:** "Volatile evidence loss is why nobody touched that host until forensics arrived."
**Related:** memory capture, order of volatility, evidence handling

### Memory capture (live response acquisition)
**Meaning:** Collecting RAM contents from a live system before containment or reboot destroys them.
**Usage:** "Memory capture first, host isolation second: the sequence is in the playbook."
**Related:** volatile evidence, live response, forensics

### Reimage (rebuild from gold image)
**Meaning:** Wiping and reinstalling a system from a known-good image to guarantee eradication.
**Usage:** "Reimage, don't clean: cleaning leaves doubt about persistence we never saw."
**Related:** eradication, recovery, gold image

### Eradication verification (clean check)
**Meaning:** Confirming with hunts, scans, and log review that attacker presence is actually gone.
**Usage:** "Eradication verification ran the full hunt suite on rebuilt hosts before reconnect."
**Related:** eradication, recovery, validation

### Return to service (service restoration)
**Meaning:** Putting recovered systems back into production under agreed criteria and monitoring.
**Usage:** "Return to service needs the commander's sign-off and a rollback plan."
**Related:** recovery phase, validation, monitoring

### Recovery validation
**Meaning:** Testing that restored services function correctly and securely before users depend on them.
**Usage:** "Recovery validation caught a broken trust relationship the rebuild introduced."
**Related:** return to service, eradication verification, testing

### Post-incident review (PIR)
**Meaning:** A structured review after closure examining timeline, decisions, impact, and improvements.
**Usage:** "The PIR is scheduled within five days while memories are fresh."
**Related:** lessons learned, root cause, action items

### Blameless postmortem
**Meaning:** A review culture analysing system and process failures without attributing personal blame.
**Usage:** "Blameless postmortem norms got us the honest timeline nobody volunteers otherwise."
**Related:** PIR, root cause, safety culture

### Action items (remediation tracking)
**Meaning:** Owned, dated improvements arising from the PIR, tracked until verified complete.
**Usage:** "Every action item needs an owner and a date, or it is just a wish."
**Related:** PIR, lessons learned, backlog

### Incident timeline (response timeline)
**Meaning:** The chronological reconstruction of attacker actions and defender decisions for the incident.
**Usage:** "Build the incident timeline from four sources before the PIR, not during it."
**Related:** decision log, forensics timeline, scoping

### Tabletop exercise
**Meaning:** A discussion-based simulation walking leaders and responders through a hypothetical incident and the plan.
**Usage:** "The tabletop exposed that nobody knew who could approve a shutdown."
**Related:** preparation, simulation, IR plan

### IR simulation (drill, game day)
**Meaning:** A live or semi-live rehearsal injecting realistic alerts and complications into the response process.
**Usage:** "An IR simulation measured our isolation time without touching real production."
**Related:** tabletop exercise, preparation, metrics

### IR playbook
**Meaning:** A scenario-specific response procedure (ransomware, account takeover) with steps, owners, and approvals.
**Usage:** "Follow the IR playbook for account takeover: revoke tokens before resetting passwords."
**Related:** runbook, SOAR playbook, preparation

### Regulatory notification
**Meaning:** Notifying regulators, and where required affected individuals, within legal deadlines after personal-data breaches.
**Usage:** "Regulatory notification clock started at awareness, not at containment."
**Related:** legal hold, stakeholder notification, communications lead

### Attacker communications handling
**Meaning:** Controlled handling of ransom or extortion messages through legal and leadership, preserving evidence and options.
**Usage:** "Attacker communications go straight to legal; nobody replies from the SOC mailbox."
**Related:** extortion, preservation, incident commander

### Severity downgrade (de-escalation)
**Meaning:** Reducing incident severity as containment succeeds and impact is bounded.
**Usage:** "Severity downgrade to three once scoping showed a single host and no exfiltration."
**Related:** severity matrix, closure criteria, bridge

### Incident closure criteria
**Meaning:** Agreed conditions (eradicated, recovered, monitored, actions owned) for formally closing an incident.
**Usage:** "Closure criteria include thirty days of clean hunts, not just a rebuilt laptop."
**Related:** downgrade, PIR, action items
