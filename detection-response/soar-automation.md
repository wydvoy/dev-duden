# SOAR and Automation

### Security Orchestration, Automation and Response (SOAR)
**Meaning:** Platforms and practices that connect security tools and automate repeatable response steps with human oversight where needed.
**Usage:** "SOAR closed the duplicate tickets and enriched the rest before a human saw them."
**Related:** playbook, orchestration, automated containment

### Orchestration
**Meaning:** Coordinating multiple tools through a shared workflow so data and actions pass between them in sequence.
**Usage:** "Orchestration links the SIEM alert to EDR isolation and the identity provider in one flow."
**Related:** SOAR, connector, automation vs orchestration

### Playbook (SOAR playbook)
**Meaning:** A coded workflow of triggers, conditions, tool actions, and approvals executed when an alert or case arrives.
**Usage:** "The phishing playbook pulls the mail, hunts the URL, and only then asks a human."
**Related:** workflow, approval gate, runbook

### Workflow (automation workflow)
**Meaning:** The ordered steps of an automated process, including branches, retries, and error handling.
**Usage:** "The workflow branches: known scanner, auto-close; anything else, enrich and assign."
**Related:** playbook, conditional automation, dry run

### Automated enrichment
**Meaning:** Systems automatically adding context (identity, assets, reputation, related alerts) to a case at creation.
**Usage:** "Automated enrichment showed the host was a jump box before the analyst opened it."
**Related:** enrichment, reputation check, case management

### Auto-triage (automated triage)
**Meaning:** Rules or models that classify, deduplicate, prioritise, or close alerts before human review.
**Usage:** "Auto-triage handled the password-spray noise and left only the successes."
**Related:** alert triage, false positive, approval gate

### Automated containment
**Meaning:** Pre-approved actions (isolate, disable, block) executed automatically on high-confidence detections.
**Usage:** "Automated containment isolated the host in eight seconds, before the beacon's next cycle."
**Related:** auto-isolation, high-fidelity detection, approval gate

### Host auto-isolation (auto-quarantine)
**Meaning:** EDR-driven automatic network isolation of an endpoint meeting defined malicious criteria.
**Usage:** "Host auto-isolation fired on ransomware behaviour, not on a single hash match."
**Related:** automated containment, host isolation, guardrails

### Connector (integration)
**Meaning:** A built component that lets SOAR call a tool's API to read data or perform actions.
**Usage:** "The mail connector can purge messages but cannot read mailbox contents: by design."
**Related:** API integration, orchestration, least privilege

### API-driven response
**Meaning:** Response actions performed through tool APIs (EDR, identity provider, firewall) rather than manual consoles.
**Usage:** "API-driven response revoked the tokens while the analyst was still reading the alert."
**Related:** connector, orchestration, automation

### Approval gate (human-in-the-loop)
**Meaning:** A mandatory human approval step before consequential automated actions, such as disabling executive accounts.
**Usage:** "Disabling a domain admin sits behind an approval gate, however sure the detection is."
**Related:** human-in-the-loop, automated containment, blast radius

### Human-in-the-loop (HITL)
**Meaning:** Keeping a person authorising, reviewing, or able to halt automation at defined decision points.
**Usage:** "Human-in-the-loop is mandatory for account disablement; isolation can be automatic."
**Related:** approval gate, oversight, SOAR metrics

### Conditional automation (policy-based automation)
**Meaning:** Automation that acts only when explicit conditions (severity, fidelity, asset type) are met.
**Usage:** "Conditional automation isolates servers instantly but only pages for workstations."
**Related:** workflow, approval gate, guardrails

### Automation blast radius
**Meaning:** The potential scope of harm if a faulty or mis-aimed automation acts at machine speed across many systems.
**Usage:** "A bad regex in that playbook had an automation blast radius of every domain controller."
**Related:** guardrails, rollback, approval gate

### Automation guardrails
**Meaning:** Limits (scope caps, rate limits, asset exclusions, kill switches) bounding what automation may do.
**Usage:** "Guardrails cap auto-isolation at fifty hosts an hour before it demands a human."
**Related:** blast radius, approval gate, conditional automation

### Kill switch (automation halt)
**Meaning:** A single control instantly stopping a playbook or all automation when it malfunctions.
**Usage:** "Hit the kill switch: the workflow is isolating the print servers."
**Related:** guardrails, rollback, incident commander

### Rollback (automation reversal)
**Meaning:** Undoing or compensating for an automated action, such as un-isolating a host or unblocking an IP.
**Usage:** "Rollback restored the wrongly blocked vendor IP within a minute of the call."
**Related:** kill switch, audit trail, containment

### Idempotency (playbook safety)
**Meaning:** Designing steps so running them twice has the same effect as once, preventing duplicate or destructive repeats.
**Usage:** "Idempotency checks stopped the playbook disabling the account three times and paging thrice."
**Related:** workflow, retries, deduplication

### Dry run (simulation mode)
**Meaning:** Executing a playbook's logic without performing real actions, to preview what it would do.
**Usage:** "Dry run showed it would have isolated the CEO's laptop, so we tightened the conditions."
**Related:** playbook testing, validation, guardrails

### Playbook testing
**Meaning:** Testing workflows against simulated alerts in a lab or staged environment before production use.
**Usage:** "Playbook testing caught a connector returning hostnames instead of asset IDs."
**Related:** dry run, validation, deployment

### Automation vs orchestration (distinction)
**Meaning:** Automation lets a tool act alone; orchestration sequences several tools and people into one process.
**Usage:** "Blocking the IP is automation; alert-to-isolation-to-ticket is orchestration."
**Related:** orchestration, SOAR, workflow

### Automated case creation (ticket automation)
**Meaning:** Creating and enriching tickets automatically from alerts with correct assignment and templates.
**Usage:** "Ticket automation attached the timeline and evidence links before assignment."
**Related:** case management, auto-triage, enrichment

### Automated notification and escalation
**Meaning:** Paging, emailing, or reminding owners on timers and severity thresholds without analyst effort.
**Usage:** "Automated escalation reminded the owner twice, then paged their manager."
**Related:** escalation path, SLA, approval gate

### Reputation-check automation
**Meaning:** Automatic queries to intelligence and reputation services for domains, IPs, hashes, and URLs in a case.
**Usage:** "Reputation-check automation scored the domain malicious before the ticket even opened."
**Related:** threat intelligence, enrichment, IOC

### Account-disable automation
**Meaning:** Automated disabling of accounts on defined triggers, commonly HR departure or confirmed takeover signals.
**Usage:** "Account-disable automation runs on HR leaver events, with a manager override window."
**Related:** account disablement, approval gate, identity lifecycle

### Email purge automation (mailbox remediation)
**Meaning:** Searching for and removing delivered phishing messages from mailboxes automatically or semi-automatically.
**Usage:** "Email purge automation removed the phish from sixty inboxes in four minutes."
**Related:** phishing response, connector, approval gate

### IOC sweep automation (retro-hunt automation)
**Meaning:** Automatically searching past telemetry for a new indicator across endpoints, DNS, and mail.
**Usage:** "The IOC sweep automation found two quiet hosts before the advisory even circulated."
**Related:** retroactive search, threat hunting, TIP

### Firewall block automation
**Meaning:** Pushing malicious IPs or domains to edge controls automatically, usually with short expiry.
**Usage:** "Firewall block automation expires in twenty-four hours unless an analyst extends it."
**Related:** indicator blocking, guardrails, expiry

### Auto-close with conditions (auto-disposition)
**Meaning:** Closing alerts automatically only when explicit benign criteria are met and logged.
**Usage:** "Auto-close with conditions handled the scanner alerts and kept an audit sample."
**Related:** auto-triage, false positive, audit trail

### ChatOps (response in chat)
**Meaning:** Running and approving response actions from team chat via bot commands and prompts.
**Usage:** "ChatOps let the approver isolate the host from the bridge chat in one tap."
**Related:** approval gate, incident bridge, bot commands

### Automation identity (SOAR service account)
**Meaning:** A dedicated, privileged automation account whose actions are attributable, scoped, and auditable separately from humans.
**Usage:** "Every SOAR action runs as the automation identity, so the audit trail is unambiguous."
**Related:** least privilege, connector, audit trail

### Least-privilege automation
**Meaning:** Granting playbooks only the specific tool permissions each step needs, never broad standing admin rights.
**Usage:** "Least-privilege automation lets the mail playbook purge mail but not change forwarding rules."
**Related:** automation identity, connector, guardrails

### Automation audit trail
**Meaning:** Immutable logging of every automated action, trigger, approver, and result for review and rollback.
**Usage:** "The automation audit trail proved the block came from the playbook, not an analyst."
**Related:** decision log, chain of custody, rollback

### Playbook maintenance (automation sprawl)
**Meaning:** The ongoing cost of updating hundreds of workflows as tools, APIs, and processes change, risking stale automation.
**Usage:** "Playbook maintenance killed us: forty workflows broke in one vendor upgrade."
**Related:** testing, sprawl, ownership

### Playbook ownership
**Meaning:** Named accountability for each workflow's logic, testing, exclusions, and performance after changes.
**Usage:** "Playbook ownership means someone answers when the phishing flow silently stops purging."
**Related:** maintenance, metrics, governance

### SOAR metrics
**Meaning:** Measures such as actions automated, time saved, error and rollback rates, and approval wait times.
**Usage:** "SOAR metrics show containment time down, but rollback rate up: fidelity needs work."
**Related:** MTTR, guardrails, approval gate

### SIEM-triggered automation
**Meaning:** Workflows launched directly by SIEM alerts, correlation results, or risk-score thresholds.
**Usage:** "SIEM-triggered automation enriched the case before the alert finished firing."
**Related:** correlation rule, playbook, auto-triage

### EDR action integration
**Meaning:** SOAR calling EDR actions (isolate, kill process, collect file) as workflow steps.
**Usage:** "EDR action integration let one playbook isolate, snapshot memory, and open the ticket."
**Related:** connector, automated containment, orchestration

### Phishing response automation
**Meaning:** End-to-end workflow reporting a suspected phish through mailbox purge, URL detonation, and user notification.
**Usage:** "Phishing response automation closes the loop from user report to purge in minutes."
**Related:** email purge automation, detonation, ChatOps

### Defender's dilemma (automation trust)
**Meaning:** The tension between automating for speed and retaining human judgement where context or blast radius demands it.
**Usage:** "The defender's dilemma here: auto-isolate fast, but never auto-disable the CFO."
**Related:** approval gate, guardrails, fidelity

