# SOAR and Automation

### Security Orchestration, Automation and Response (SOAR)
**Meaning:** Platforms and practices that connect security tools and automate repeatable response steps with human oversight where needed.
**Usage:** "SOAR closed the duplicate tickets and enriched the rest before a human saw them."
**Related:** playbook, orchestration, automated containment
**Plain:** Tools and practices that link security tools together and automatically run repeatable response steps, with a person still approving where needed.
**Simple:** A smart home app that, when smoke is detected, turns on lights, unlocks doors and texts you, but asks before calling firefighters.

### Orchestration
**Meaning:** Coordinating multiple tools through a shared workflow so data and actions pass between them in sequence.
**Usage:** "Orchestration links the SIEM alert to EDR isolation and the identity provider in one flow."
**Related:** SOAR, connector, automation vs orchestration
**Plain:** Coordinating several tools through one shared workflow, so information and actions pass between them in order.
**Simple:** A relay race: each runner hands the baton to the next in a set order until the finish line.

### Playbook (SOAR playbook)
**Meaning:** A coded workflow of triggers, conditions, tool actions, and approvals executed when an alert or case arrives.
**Usage:** "The phishing playbook pulls the mail, hunts the URL, and only then asks a human."
**Related:** workflow, approval gate, runbook
**Plain:** A set of steps written as a program that runs when an alert or case arrives, listing what starts it, conditions to check, tool actions and approvals.
**Simple:** A doorbell app: when someone rings, check the camera; if it's a courier, unlock the box; if unknown, ask you first.

### Workflow (automation workflow)
**Meaning:** The ordered steps of an automated process, including branches, retries, and error handling.
**Usage:** "The workflow branches: known scanner, auto-close; anything else, enrich and assign."
**Related:** playbook, conditional automation, dry run
**Plain:** The ordered steps of an automatic process, including choices between paths, tries again after failures, and what to do when something goes wrong.
**Simple:** A washing machine: fill, wash, drain; if the drain clogs, try again, then stop and beep.

### Automated enrichment
**Meaning:** Systems automatically adding context (identity, assets, reputation, related alerts) to a case at creation.
**Usage:** "Automated enrichment showed the host was a jump box before the analyst opened it."
**Related:** enrichment, reputation check, case management
**Plain:** Systems automatically attach helpful background, such as who the user is, which device, how trustworthy an address is, and related alerts, to a case as soon as it is created.
**Simple:** A delivery app shows the order, the customer's past ratings and a map pin the moment a new order pops up.

### Auto-triage (automated triage)
**Meaning:** Rules or models that classify, deduplicate, prioritise, or close alerts before human review.
**Usage:** "Auto-triage handled the password-spray noise and left only the successes."
**Related:** alert triage, false positive, approval gate
**Plain:** Rules or models that sort, merge duplicates, rank or close alerts before a person looks at them.
**Simple:** An email inbox automatically moves spam away, groups duplicates and stars urgent messages before you open it.

### Automated containment
**Meaning:** Pre-approved actions (isolate, disable, block) executed automatically on high-confidence detections.
**Usage:** "Automated containment isolated the host in eight seconds, before the beacon's next cycle."
**Related:** auto-isolation, high-fidelity detection, approval gate
**Plain:** Pre-approved actions, such as cutting a computer off, turning off an account or blocking an address, that run automatically when a detection is very likely to be real.
**Simple:** A smoke detector that, sensing clear smoke, closes the fire doors itself without waiting for anyone.

### Host auto-isolation (auto-quarantine)
**Meaning:** EDR-driven automatic network isolation of an endpoint meeting defined malicious criteria.
**Usage:** "Host auto-isolation fired on ransomware behaviour, not on a single hash match."
**Related:** automated containment, host isolation, guardrails
**Plain:** Security software on a computer automatically cuts that computer off from the network when it meets set signs of harmful activity.
**Simple:** A phone that loses wifi the moment it detects a virus-filled app, so it can't infect other phones.

### Connector (integration)
**Meaning:** A built component that lets SOAR call a tool's API to read data or perform actions.
**Usage:** "The mail connector can purge messages but cannot read mailbox contents: by design."
**Related:** API integration, orchestration, least privilege
**Plain:** A ready-made piece that lets the automation platform talk to another tool, so it can read that tool's data or tell it to act.
**Simple:** A universal remote with the right code for your TV, so it can both check the channel and change it.

### API-driven response
**Meaning:** Response actions performed through tool APIs (EDR, identity provider, firewall) rather than manual consoles.
**Usage:** "API-driven response revoked the tokens while the analyst was still reading the alert."
**Related:** connector, orchestration, automation
**Plain:** Carrying out response actions by sending instructions directly to tools through their programming interfaces (built-in ways for programs to talk), instead of someone clicking in each tool's screen.
**Simple:** Telling a smart speaker to lock the door, dim lights and stop music, instead of walking to each switch.

### Approval gate (human-in-the-loop)
**Meaning:** A mandatory human approval step before consequential automated actions, such as disabling executive accounts.
**Usage:** "Disabling a domain admin sits behind an approval gate, however sure the detection is."
**Related:** human-in-the-loop, automated containment, blast radius
**Plain:** A required step where a person must approve before automation takes a serious action, such as disabling a senior leader's account.
**Simple:** A kid's game asks a parent to type a code before buying anything with real money.

### Human-in-the-loop (HITL)
**Meaning:** Keeping a person authorising, reviewing, or able to halt automation at defined decision points.
**Usage:** "Human-in-the-loop is mandatory for account disablement; isolation can be automatic."
**Related:** approval gate, oversight, SOAR metrics
**Plain:** Keeping a person who can approve, review or stop automation at set decision points.
**Simple:** A self-checkout machine pauses and waits for staff when you scan a bottle of wine.

### Conditional automation (policy-based automation)
**Meaning:** Automation that acts only when explicit conditions (severity, fidelity, asset type) are met.
**Usage:** "Conditional automation isolates servers instantly but only pages for workstations."
**Related:** workflow, approval gate, guardrails
**Plain:** Automation that acts only when clear, preset conditions are met, such as seriousness, how reliable the alert is, or the type of device involved.
**Simple:** A sprinkler waters the garden only if the soil is dry and it's not raining.

### Automation blast radius
**Meaning:** The potential scope of harm if a faulty or mis-aimed automation acts at machine speed across many systems.
**Usage:** "A bad regex in that playbook had an automation blast radius of every domain controller."
**Related:** guardrails, rollback, approval gate
**Plain:** How much could go wrong if faulty or wrongly aimed automation acts very fast across many systems at once.
**Simple:** One wrong tap in a group chat sends an embarrassing photo to all two hundred members before you can stop it.

### Automation guardrails
**Meaning:** Limits (scope caps, rate limits, asset exclusions, kill switches) bounding what automation may do.
**Usage:** "Guardrails cap auto-isolation at fifty hosts an hour before it demands a human."
**Related:** blast radius, approval gate, conditional automation
**Plain:** Limits on what automation is allowed to do, such as caps on how many things it touches, speed limits, protected exclusions and emergency off-switches.
**Simple:** A robot vacuum with no-go zones around the dog bowl, a max cleaning time and a big stop button.

### Kill switch (automation halt)
**Meaning:** A single control instantly stopping a playbook or all automation when it malfunctions.
**Usage:** "Hit the kill switch: the workflow is isolating the print servers."
**Related:** guardrails, rollback, incident commander
**Plain:** One control that instantly stops a single automated routine, or all automation, when it misbehaves.
**Simple:** The big red stop button on a treadmill that halts the belt the moment you hit it.

### Rollback (automation reversal)
**Meaning:** Undoing or compensating for an automated action, such as un-isolating a host or unblocking an IP.
**Usage:** "Rollback restored the wrongly blocked vendor IP within a minute of the call."
**Related:** kill switch, audit trail, containment
**Plain:** Undoing an automated action, or making up for it, such as reconnecting a computer that was cut off or unblocking an address.
**Simple:** The parental filter wrongly blocked a homework site, so a parent taps once and the site opens again.

### Idempotency (playbook safety)
**Meaning:** Designing steps so running them twice has the same effect as once, preventing duplicate or destructive repeats.
**Usage:** "Idempotency checks stopped the playbook disabling the account three times and paging thrice."
**Related:** workflow, retries, deduplication
**Plain:** A step is built so that running it twice changes things exactly as much as running it once. Accidental repeats can't double an action, like disabling an account again or sending extra alerts.
**Simple:** Pressing an elevator's call button five times still brings the elevator just once.

### Dry run (simulation mode)
**Meaning:** Executing a playbook's logic without performing real actions, to preview what it would do.
**Usage:** "Dry run showed it would have isolated the CEO's laptop, so we tightened the conditions."
**Related:** playbook testing, validation, guardrails
**Plain:** An automated response plan runs through its decisions without actually doing anything. Teams see what it would have done, so they can fix mistakes before it acts for real.
**Simple:** A robot vacuum draws its cleaning path on your phone map first, without moving, so you spot it heading into the cat bowl.

### Playbook testing
**Meaning:** Testing workflows against simulated alerts in a lab or staged environment before production use.
**Usage:** "Playbook testing caught a connector returning hostnames instead of asset IDs."
**Related:** dry run, validation, deployment
**Plain:** A team tries an automated response plan against fake warnings in a practice setup. Problems show up there before the plan handles real warnings at work.
**Simple:** During a practice fire drill with a pretend alarm, staff discover one hallway door is locked.

### Automation vs orchestration (distinction)
**Meaning:** Automation lets a tool act alone; orchestration sequences several tools and people into one process.
**Usage:** "Blocking the IP is automation; alert-to-isolation-to-ticket is orchestration."
**Related:** orchestration, SOAR, workflow
**Plain:** Automation means a single tool does one task on its own. Orchestration links several tools and people into one ordered process, passing the work from step to step.
**Simple:** A dishwasher washing plates by itself is automation. A restaurant passing one order from waiter to cook to server is orchestration.

### Automated case creation (ticket automation)
**Meaning:** Creating and enriching tickets automatically from alerts with correct assignment and templates.
**Usage:** "Ticket automation attached the timeline and evidence links before assignment."
**Related:** case management, auto-triage, enrichment
**Plain:** When a warning arrives, software opens a ticket (a tracked work item) on its own, fills in useful details from a template, and assigns it to the right person.
**Simple:** A pizza order instantly appears on the kitchen screen with toppings, address and the cook's name already filled in.

### Automated notification and escalation
**Meaning:** Paging, emailing, or reminding owners on timers and severity thresholds without analyst effort.
**Usage:** "Automated escalation reminded the owner twice, then paged their manager."
**Related:** escalation path, SLA, approval gate
**Plain:** Software contacts the people responsible by page, email or reminder. Timers and how serious the problem is decide when and whom it contacts, with no analyst sending anything by hand.
**Simple:** Your library app texts a reminder when a book is due, then a stronger one when it's late, without any librarian typing.

### Reputation-check automation
**Meaning:** Automatic queries to intelligence and reputation services for domains, IPs, hashes, and URLs in a case.
**Usage:** "Reputation-check automation scored the domain malicious before the ticket even opened."
**Related:** threat intelligence, enrichment, IOC
**Plain:** Software automatically asks outside lookup services whether the web addresses, network addresses and file fingerprints in a case are known to be bad.
**Simple:** Before you buy from a new online shop, your browser checks a list and shows a red badge: reported scam site.

### Account-disable automation
**Meaning:** Automated disabling of accounts on defined triggers, commonly HR departure or confirmed takeover signals.
**Usage:** "Account-disable automation runs on HR leaver events, with a manager override window."
**Related:** account disablement, approval gate, identity lifecycle
**Plain:** Software switches off user accounts on its own when set triggers happen, most often when someone leaves the company or signs of a stolen account are confirmed.
**Simple:** On an employee's last day, their office keycard stops opening doors at five, without anyone at the front desk doing anything.

### Email purge automation (mailbox remediation)
**Meaning:** Searching for and removing delivered phishing messages from mailboxes automatically or semi-automatically.
**Usage:** "Email purge automation removed the phish from sixty inboxes in four minutes."
**Related:** phishing response, connector, approval gate
**Plain:** Software finds fake, harmful emails (phishing) that already reached people and removes them from their mailboxes, either fully automatically or with a person approving.
**Simple:** A scam email lands in everyone's inbox; minutes later it vanishes from all of them before most people open it.

### IOC sweep automation (retro-hunt automation)
**Meaning:** Automatically searching past telemetry for a new indicator across endpoints, DNS, and mail.
**Usage:** "The IOC sweep automation found two quiet hosts before the advisory even circulated."
**Related:** retroactive search, threat hunting, TIP
**Plain:** When a new sign of attack becomes known, such as a bad web address, software automatically searches older records from computers, address lookups and email for it.
**Simple:** After a recall notice for a bad batch of milk, the store checks last month's receipts to find who already bought it.

### Firewall block automation
**Meaning:** Pushing malicious IPs or domains to edge controls automatically, usually with short expiry.
**Usage:** "Firewall block automation expires in twenty-four hours unless an analyst extends it."
**Related:** indicator blocking, guardrails, expiry
**Plain:** Software automatically adds harmful network or web addresses to the blocking rules at the network's edge. These blocks usually last only a short time.
**Simple:** A club bouncer gets a photo of a troublemaker and turns them away at the door, but the ban lasts only tonight.

### Auto-close with conditions (auto-disposition)
**Meaning:** Closing alerts automatically only when explicit benign criteria are met and logged.
**Usage:** "Auto-close with conditions handled the scanner alerts and kept an audit sample."
**Related:** auto-triage, false positive, audit trail
**Plain:** Software closes a warning by itself only when it meets clearly defined signs of being harmless, and it records why. Anything that doesn't match stays open for a person.
**Simple:** Your inbox files receipts from your usual shop straight into Done, noting why, but leaves every unknown sender's message for you.

### ChatOps (response in chat)
**Meaning:** Running and approving response actions from team chat via bot commands and prompts.
**Usage:** "ChatOps let the approver isolate the host from the bridge chat in one tap."
**Related:** approval gate, incident bridge, bot commands
**Plain:** A team runs and approves response actions straight from its group chat, by typing commands to a bot or tapping the bot's prompts.
**Simple:** In the team chat, a bot asks 'Lock the stolen laptop?' A manager taps Yes, and the laptop locks right away.

### Automation identity (SOAR service account)
**Meaning:** A dedicated, privileged automation account whose actions are attributable, scoped, and auditable separately from humans.
**Usage:** "Every SOAR action runs as the automation identity, so the audit trail is unambiguous."
**Related:** least privilege, connector, audit trail
**Plain:** Automated workflows act through their own dedicated account with strong but limited permissions. Each action is recorded under that account, separate from people, so it's clear what the automation did.
**Simple:** The building's cleaning robot uses its own keycard, so the door log says 'Robot' instead of a staff member's name.

### Least-privilege automation
**Meaning:** Granting playbooks only the specific tool permissions each step needs, never broad standing admin rights.
**Usage:** "Least-privilege automation lets the mail playbook purge mail but not change forwarding rules."
**Related:** automation identity, connector, guardrails
**Plain:** Each automated step gets only the exact permissions it needs for its job, never broad, permanent administrator power over everything.
**Simple:** A dog walker gets a key to the front door only, not the safe, the car or the garage.

### Automation audit trail
**Meaning:** Immutable logging of every automated action, trigger, approver, and result for review and rollback.
**Usage:** "The automation audit trail proved the block came from the playbook, not an analyst."
**Related:** decision log, chain of custody, rollback
**Plain:** Every automated action is recorded in a log that can't be changed, including what started it, who approved it and what happened, so it can be reviewed or undone later.
**Simple:** A shared document's history shows each change, who made it and when, and lets you restore any earlier version.

### Playbook maintenance (automation sprawl)
**Meaning:** The ongoing cost of updating hundreds of workflows as tools, APIs, and processes change, risking stale automation.
**Usage:** "Playbook maintenance killed us: forty workflows broke in one vendor upgrade."
**Related:** testing, sprawl, ownership
**Plain:** Automated workflows must keep being updated as the tools and processes they connect change. With hundreds of them, that work piles up, and neglected ones quietly become outdated or break.
**Simple:** After a phone update, half your saved shortcuts stop working, and someone has to fix each one by hand.

### Playbook ownership
**Meaning:** Named accountability for each workflow's logic, testing, exclusions, and performance after changes.
**Usage:** "Playbook ownership means someone answers when the phishing flow silently stops purging."
**Related:** maintenance, metrics, governance
**Plain:** Each automated workflow has a named person responsible for its logic, testing, exceptions and how well it works after changes.
**Simple:** Each school club lists one teacher on its door, so when the chess club stops meeting, everyone knows whom to ask.

### SOAR metrics
**Meaning:** Measures such as actions automated, time saved, error and rollback rates, and approval wait times.
**Usage:** "SOAR metrics show containment time down, but rollback rate up: fidelity needs work."
**Related:** MTTR, guardrails, approval gate
**Plain:** Teams measure their security automation: how many actions it handles, time saved, how often it makes mistakes or must be undone, and how long people take to approve steps.
**Simple:** A café's scoreboard for its coffee robot: cups made, minutes saved, and drinks remade because they came out wrong.

### SIEM-triggered automation
**Meaning:** Workflows launched directly by SIEM alerts, correlation results, or risk-score thresholds.
**Usage:** "SIEM-triggered automation enriched the case before the alert finished firing."
**Related:** correlation rule, playbook, auto-triage
**Plain:** Workflows start directly when the central log system (the tool that gathers and checks security records) raises a warning, links related events, or sees a risk score cross a set level.
**Simple:** When the doorbell camera spots a person, it switches on the porch light and sends a phone notice, all by itself.

### EDR action integration
**Meaning:** SOAR calling EDR actions (isolate, kill process, collect file) as workflow steps.
**Usage:** "EDR action integration let one playbook isolate, snapshot memory, and open the ticket."
**Related:** connector, automated containment, orchestration
**Plain:** An automated workflow tells the protective software on computers to act as one of its steps, such as cutting a computer off the network, stopping a program, or collecting a file.
**Simple:** A home routine tells the smart lock to bolt, the lights to flash, and the camera to save a clip.

### Phishing response automation
**Meaning:** End-to-end workflow reporting a suspected phish through mailbox purge, URL detonation, and user notification.
**Usage:** "Phishing response automation closes the loop from user report to purge in minutes."
**Related:** email purge automation, detonation, ChatOps
**Plain:** One automated workflow handles a reported fake email from start to finish: removing it from mailboxes, safely opening its links to test them, and telling people what happened.
**Simple:** You tap Report on a scam email; it disappears from everyone's inbox, and you get a thank-you message.

### Defender's dilemma (automation trust)
**Meaning:** The tension between automating for speed and retaining human judgement where context or blast radius demands it.
**Usage:** "The defender's dilemma here: auto-isolate fast, but never auto-disable the CFO."
**Related:** approval gate, guardrails, fidelity
**Plain:** Security teams weigh fast automatic responses against keeping a person in charge where the situation needs context or a wrong action could cause wide damage.
**Simple:** A car brakes by itself for a ball rolling out, but leaves the driver to decide whether to swerve onto a busy road.

### security automation
**Meaning:** Using scripts and workflows to do repetitive security work, such as enriching alerts, closing known benign cases and running routine response steps. Actions that could disrupt the business usually keep a human approval.
**Usage:** "Automate the lookups, but keep a human click before anything disables an account."
**Related:** SOAR, playbook, enrichment, human in the loop
**Plain:** Letting computers handle the boring, repeated security chores so people can focus on the hard cases.
**Simple:** A porch light with a motion sensor switches itself on. Deciding whether to call the police is still up to you.

### webhook (alert webhook)
**Meaning:** An HTTP request a security tool sends to a set address the moment something happens, such as a new alert, to start a workflow. The receiving end should verify the sender, or anyone who finds the address could trigger actions.
**Usage:** "Point the SIEM's alert webhook at the SOAR and include the alert ID in the payload."
**Related:** trigger (playbook trigger), SOAR, REST API call (SOAR action), authentication token
**Plain:** An automatic message one program sends another over the web when something happens.
**Simple:** A doorbell between two programs: one presses it when an alarm goes off, and the other comes running to handle it.

### REST API call (SOAR action)
**Meaning:** A web request a workflow step sends to another security tool to read information or change something, such as looking up a hash or blocking a domain. The step checks the status code and response before continuing.
**Usage:** "The block step returned 401, the token for the firewall API expired."
**Related:** API (security tool API), API rate limit (playbook throttling), error branch (failed playbook step), webhook (alert webhook)
**Plain:** A message from one program to another over the web, asking it to fetch something or do something. API means application programming interface.
**Simple:** A slip passed through a counter window: "please block this address". The reply says whether it was done or refused.

### API key handling (secrets vault for playbooks)
**Meaning:** Keeping the credentials that workflows use in a vault or the platform's secret store instead of in playbook code, logs or tickets. Keys get the fewest permissions possible, are rotated and have their use monitored.
**Usage:** "Don't paste the key into the step, reference it from the vault and rotate the old one."
**Related:** secrets management, least privilege, key rotation, API (security tool API)
**Plain:** An API key is like a password for programs. This means storing it somewhere locked instead of writing it into the automation itself.
**Simple:** The cleaner's master key stays in a locked key box and gets signed out, not taped to the door.

### trigger (playbook trigger)
**Meaning:** The condition that starts an automated workflow, such as a new alert of a given type, a reported phishing mail, a webhook or a schedule. A trigger that is too broad runs actions on cases it was never designed for.
**Usage:** "Narrow the trigger to high severity phishing alerts, it's firing on every informational event."
**Related:** playbook, webhook (alert webhook), SOAR, filter condition
**Plain:** The thing that sets an automated routine going.
**Simple:** A sprinkler timer or a rain sensor: it decides when the system starts, so a badly set one waters during a storm.

### artifact extraction (observable extraction)
**Meaning:** Automatically pulling items such as IP addresses, domains, URLs, file hashes and email addresses out of alerts or reported mails, so they can be enriched and searched. Internal and known safe values are filtered out first.
**Usage:** "The parser grabbed our own mail domain as an observable, add it to the exclusion list."
**Related:** observable, enrichment, IOC, regex (regular expression)
**Plain:** Having software pick the useful clues, like web addresses and file fingerprints, out of a message so they can be checked.
**Simple:** Highlighting every phone number and address in a suspicious letter so you can look each one up.

### Cortex XSOAR (Splunk SOAR)
**Meaning:** Commercial security orchestration, automation and response platforms, Cortex XSOAR from Palo Alto Networks and SOAR from Splunk. They connect to many tools, run playbooks on alerts and keep case records with each action taken.
**Usage:** "The phishing playbook in XSOAR pulls the headers, checks the URLs and asks the analyst before purging."
**Related:** SOAR, playbook, Tines (Torq), case management
**Plain:** Products that let security teams write down their response steps once and have software carry them out. SOAR means security orchestration, automation and response.
**Simple:** A stage manager with a script: when the cue comes, lights, sound and curtain happen in the right order.

### Sentinel automation (Logic Apps playbook)
**Meaning:** In Microsoft Sentinel, automation rules handle incidents as they are created or updated, for example by assigning or tagging them, and can run playbooks built on Azure Logic Apps that call other services. Playbooks need their own permissions.
**Usage:** "The automation rule runs the playbook, but the managed identity can't disable users yet."
**Related:** SOAR, playbook, managed identity, KQL operators (where, summarize, join)
**Plain:** Automatic follow-up steps in Microsoft's security monitoring service when it opens a case.
**Simple:** When a new complaint lands, a rule files it to the right person and sends the standard follow-up messages on its own.

### Shuffle (n8n)
**Meaning:** Workflow automation tools that can be self-hosted. Shuffle is an open-source SOAR built for security teams, while n8n is a general, source-available workflow tool. Small teams use them to connect alerts, lookups, chat messages and tickets.
**Usage:** "We built the hash lookup and Slack notification in Shuffle in an afternoon."
**Related:** SOAR, webhook (alert webhook), TheHive (Cortex), low-code playbook
**Plain:** Tools where you link boxes together so that one thing happening sets off the next steps automatically.
**Simple:** A marble run you build yourself: drop in an alert and it rolls past the lookup, the message and the ticket.

### Tines (Torq)
**Meaning:** Commercial no-code and low-code automation platforms used by security teams to build workflows that receive alerts, call APIs, make decisions and notify people, without writing and hosting their own scripts.
**Usage:** "The Tines workflow asks the user in chat and closes the ticket if they confirm."
**Related:** SOAR, low-code playbook, Cortex XSOAR (Splunk SOAR), REST API call (SOAR action)
**Plain:** Services for automating security chores by arranging steps on screen instead of programming them.
**Simple:** Like snapping together building bricks, each brick doing one job, such as "check this address" or "send a message".

### Microsoft Graph Security API
**Meaning:** The security part of Microsoft Graph, the shared API for Microsoft's cloud. Scripts and workflows use it to read and update alerts and incidents and run hunting queries, while user and device actions go through related Graph endpoints and permissions.
**Usage:** "Pull the incidents through the Graph security API and sync them to our case system."
**Related:** Advanced hunting (Microsoft Defender hunting tables), Microsoft Entra ID (Azure AD), API (security tool API), OAuth consent
**Plain:** A single programming doorway into Microsoft's security information, so other programs can read and update it.
**Simple:** One reception desk for several departments: ask there for the security files instead of visiting each office.

### response action (EDR response action)
**Meaning:** A containment or cleanup step taken through a security tool, such as isolating a host, killing a process, quarantining a file or collecting a forensic package. An analyst or a workflow starts it, and each one is recorded in the case.
**Usage:** "Isolate the host from the EDR console, it keeps its link to us but nothing else."
**Related:** network containment, quarantine, EDR, remote shell
**Plain:** A button that does something about a threat on a computer, like cutting it off from the network or stopping a program.
**Simple:** The guard can lock one room from the control desk without walking there, trapping the problem inside.

### API rate limit (playbook throttling)
**Meaning:** The cap a service puts on how many requests it accepts in a period. During an alert flood, workflows can hit it and have lookups or actions refused, so playbooks cache results, batch calls and retry with backoff.
**Usage:** "The reputation service returned 429 for half the lookups, add caching before the next flood."
**Related:** exponential backoff, caching, REST API call (SOAR action), alert storm
**Plain:** A tool only answers so many requests at a time. If automation asks too fast, it gets told to wait.
**Simple:** A ticket counter serves ten people a minute. Send a whole busload at once and most get turned back.

### error branch (failed playbook step)
**Meaning:** The path a workflow takes when a step fails, for example because a token expired or a tool is down. It records the failure and hands the case to a human, so nobody assumes a containment step happened when it didn't.
**Usage:** "If the isolate call fails, the error branch has to page the on-call analyst."
**Related:** playbook, retry, human in the loop, monitoring
**Plain:** A backup route in an automated process that tells a person when something went wrong.
**Simple:** If the automatic payment bounces, you get a message. Otherwise you'd think the rent was paid.

### AI triage summary (LLM in the SOC)
**Meaning:** A generated explanation of an alert that gathers related events and suggests a verdict or next steps, using a large language model. It speeds up reading but can be wrong or miss context, and text in attacker-controlled logs can try to steer it.
**Usage:** "The summary says benign, but open the process tree yourself before you close it."
**Related:** alert triage, prompt injection, enrichment, human in the loop
**Plain:** An AI writes a short explanation of a security warning. A person still needs to check it. LLM means large language model.
**Simple:** A helpful intern's summary of a long file: handy to read first, but you don't sign anything without checking the pages.

### low-code playbook
**Meaning:** A response workflow built mostly by arranging and configuring blocks in a visual editor, with small code snippets where needed. Analysts can change it without being developers, but it still needs testing, versioning and review.
**Usage:** "It's low-code, but export it to the repo so we can see who changed the block step."
**Related:** playbook, SOAR, Tines (Torq), detection as code
**Plain:** An automated routine you mostly draw as boxes and arrows instead of typing program code.
**Simple:** Making a flowchart that actually runs: move a box, and the machine follows the new order.

### user confirmation bot (did you do this)
**Meaning:** An automated chat message asking an employee whether they performed an activity that raised an alert, such as a new sign-in. A no or no answer escalates. The reply is weak evidence if the attacker controls that account, so another channel is safer.
**Usage:** "The bot asked about the new MFA device, the user said no, so it opened an incident."
**Related:** alert triage, authentication logs (login logs), security automation, out-of-band communication
**Plain:** An automatic message that asks "was this you?" and alerts the security team if the answer is no or never comes.
**Simple:** Your bank texts about an odd purchase. But if the thief has your phone, their "yes, that was me" means nothing.
