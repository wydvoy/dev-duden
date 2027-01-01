# SRE Incidents

### SLO (Service Level Objective)
**Meaning:** A quantified goal for the level of service a system provides, expressed as a percentage over a time window (e.g. 99.9 percent of requests serve in less than 200 ms).
**Usage:** "The SLO is 99.9 percent success rate over a 30-day window; we track burn rate against the error budget."
**Related:** error budget, SLA, reliability, target
**Plain:** A measurable target a team sets for how well a service should work, written as a percentage over a time period, such as most requests succeeding quickly over a month.
**Simple:** A pizza shop aims for nearly every order this month to arrive within half an hour, and tracks how close it gets.

### Error Budget
**Meaning:** The remaining allowance of unreliability (100 percent minus SLO) that a team can spend on new features without violating the SLA. When exhausted, deployment freezes.
**Usage:** "We have used 80 percent of the error budget this sprint, so we pause non-essential releases."
**Related:** SLO, reliability, deployment gate, burn rate
**Plain:** The small amount of failure a service may have while still meeting its reliability target. Teams can spend it on risky changes; once it runs out, new releases stop.
**Simple:** A kid may stay up late three times a month. After the third late night, bedtime is strict until next month.

### SLA (Service Level Agreement)
**Meaning:** A customer-facing contract that defines the expected level of service, often with penalties if missed. SLOs internally drive SLA commitments.
**Usage:** "The SLA promises 99.9 percent uptime per month; the SLO helps us stay within that commitment."
**Related:** SLO, uptime, penalty, customer
**Plain:** A promise to customers about how well a service will work, often with penalties, like refunds, if it falls short. Internal targets help the team keep that promise.
**Simple:** A delivery service promises your food in time or your next order is free. Missing it costs them money.

### Incident Command System (ICS)
**Meaning:** A structured role-based approach for coordinating response during a production outage. Roles include Incident Commander, Incident Manager, Communications, Scribe and Safety Officer.
**Usage:** "The incident commander opens a bridge assigns a triage lead and sets the update cadence every 15 minutes."
**Related:** severity, post-mortem, runbook, escalation
**Plain:** A way to organize people during an outage by giving each a set role, such as the person in charge, the one sending updates, and the one taking notes.
**Simple:** During a flood at school, one teacher leads, another updates parents, and a third writes down what happened, so nobody gets confused.

### Severity Levels (P1-P4)
**Meaning:** Categorization of incidents by impact and urgency. P1 is customer-facing outage; P2 is major degradation with workarounds; P3 is minor impact; P4 is cosmetic or docs issue. The level decides how fast the incident is escalated.
**Usage:** "The ticket was flagged P1 because users cannot log in."
**Related:** incident, P1/P2/P3/P4, escalation, runbook
**Plain:** Labels that rank problems by how much harm they cause and how urgent they are, from a full outage for customers down to a cosmetic flaw. The label decides how quickly it is escalated.
**Simple:** A hospital sorts patients: a heart attack is seen right now, a broken arm soon, a scraped knee whenever a nurse is free.

### Mitigation vs Root Cause
**Meaning:** Mitigation stops the immediate pain (workaround, rollback); root cause fixes the underlying bug so the symptom does not recur. Both are needed in a post-mortem.
**Usage:** "We applied the cache warm-up as mitigation while the index rebuild fixed the root cause."
**Related:** post-mortem, fix, workaround, recurrence
**Plain:** Two kinds of fixes after something breaks. Mitigation quickly stops the harm, for example by going back to the last working version; fixing the root cause removes the real problem so it stops coming back.
**Simple:** Your roof leaks, so you put a bucket under it tonight. Next week you replace the cracked tile so it never leaks again.

### Incident Timeline
**Meaning:** A chronological log of events during an incident, from detection to resolution, typically documented in a post-mortem.
**Usage:** "The timeline shows the alert fired at 02:14 the dashboard turned red at 02:18 and the on-call joined at 02:22."
**Related:** post-mortem, after-action review, detection, resolution
**Plain:** A record, in time order, of everything that happened during an outage, from when it was first noticed to when it was fixed. It usually goes into the review written afterward.
**Simple:** After a lost dog is found, the family writes: 3 p.m. gate open, 3:10 dog missing, 4:00 neighbor calls, 4:15 dog home.

### Runbook
**Meaning:** A documented set of step-by-step procedures for handling a predictable incident. Runbooks aim to reduce response time and human error.
**Usage:** "The runbook for database failure starts with checking replica lag before escalating to the DBA."
**Related:** incident, procedure, escalation, playbook
**Plain:** A written, step-by-step guide for handling a problem the team expects might happen, so whoever responds can act faster and make fewer mistakes.
**Simple:** A card taped beside the fuse box: "Lights out? 1. Check this switch. 2. Flip it back. 3. Still dark? Call the electrician."

### Post-Mortem
**Meaning:** A blameless analysis of an incident after resolution, documenting what happened, why it happened and action items to prevent recurrence.
**Usage:** "The post-mortem identified the missing health check as the root cause and added it as an action item."
**Related:** blameless, action items, root cause, lessons learned
**Plain:** A written review after a problem is fixed, explaining what happened, why, and what will be done to stop it happening again, without blaming individuals.
**Simple:** After a burnt dinner, the family talks it through: the timer was broken, nobody's fault. They buy a new timer.

### Burn Rate
**Meaning:** The rate at which the error budget is consumed relative to the SLO window. A burn rate above 1 means we are using the budget faster than planned.
**Usage:** "The burn rate is 2.5 we are exhausting the error budget in 10 days instead of 30."
**Related:** SLO, error budget, deployment gate, sprint
**Plain:** How fast a service is using up its allowed amount of failure compared with the planned pace. Above 1 means the allowance will run out before the time period ends.
**Simple:** You get a month of snacks in one jar. Eating two days' worth daily, the jar will be empty halfway through the month.

### Deployment Freeze
**Meaning:** A temporary halt on deploying new code when the error budget is nearly exhausted, to protect reliability until the budget replenishes.
**Usage:** "We triggered a deployment freeze because the burn rate crossed 1.0."
**Related:** SLO, error budget, release, reliability gate
**Plain:** A temporary pause on releasing new code, used when a service has almost used up its allowed failures, to protect reliability until the allowance refills.
**Simple:** After too many broken vases, the parents ban ball games indoors until next month.

### Chaos Experiment
**Meaning:** A controlled, planned injection of failure (e.g. latency, CPU pressure, pod death) to test system resilience.
**Usage:** "The chaos experiment added 200 ms latency to the payment service to verify the circuit breaker trips gracefully."
**Related:** game day, resilience, fault injection, resilience testing
**Plain:** A planned, controlled test that deliberately causes a failure, such as slowing a service or shutting part of it down, to check that the whole system still copes.
**Simple:** You unplug the router on purpose to check that your phone switches over to mobile data by itself.

### Game Day
**Meaning:** A scheduled, team-wide exercise that simulates real-world failure scenarios to validate incident response and system resilience.
**Usage:** "The game day covered a zone outage a database master failover and the backup restore procedure."
**Related:** chaos engineering, drill, resilience, scenario
**Plain:** A scheduled day when a whole team practices handling realistic failures together, checking both how people respond and how well the systems hold up.
**Simple:** A soccer team holds a practice match where the coach suddenly takes off the goalie to see how everyone adjusts.

### Disaster Recovery Drill
**Meaning:** A planned exercise that tests the organization's ability to recover services after a catastrophic event (region outage, data center loss).
**Usage:** "The quarterly DR drill forced a regional failover and verified the RPO RTO targets."
**Related:** disaster recovery, RTO, RPO, failover
**Plain:** A planned practice run testing whether an organization can bring its services back after a major disaster, such as losing a whole data center.
**Simple:** A school pretends the main building is closed and checks whether classes can really restart in the backup gym.

### Alert Fatigue
**Meaning:** A condition where on-call engineers receive so many alerts they begin to ignore or mute them, increasing the risk of missing critical alerts.
**Usage:** "We reduced alert fatigue by adding a 10-minute cooldown and grouping similar alerts."
**Related:** notification, PagerDuty, silencing, threshold
**Plain:** When people on duty get so many warnings that they start ignoring or muting them, making it more likely they miss one that really matters.
**Simple:** A car alarm on your street goes off every night for no reason, so nobody looks up the night a thief really comes.

### Silencing
**Meaning:** Temporarily suppressing alerts during known maintenance or non-critical periods, without stopping the monitoring.
**Usage:** "We silenced the node-pressure alerts during the cluster upgrade to avoid noise."
**Related:** Alertmanager, notification, maintenance, suppression
**Plain:** Temporarily muting warnings during planned work or quiet times, while the system keeps watching and recording as usual.
**Simple:** You mute your smoke alarm while searing steak. It still senses smoke, but it stays quiet until you turn it back on.

### escalation Policy
**Meaning:** A defined chain of contacts who are notified as an incident escalates through severity levels. Often includes escalation timeouts and on-call rotations.
**Usage:** "The escalation policy pages the SRE lead after 10 minutes if the P1 is not resolved."
**Related:** severity, P1/P2/P3, on-call, timeout
**Plain:** A set chain of people to contact as a problem grows more serious or goes unanswered, usually with time limits before the next person is called.
**Simple:** A kid's fever doesn't drop, so the babysitter calls mom. No answer after ten minutes? She calls dad, then grandma.

### War Room (Incident Bridge)
**Meaning:** A dedicated communication channel (Slack, bridge, etc.) where the incident team coordinates in real time during a P1 or P2.
**Usage:** "The war room is open; the IC is running the stand-up every 10 minutes."
**Related:** incident command, communication, P1, bridge
**Plain:** A dedicated chat channel or call where the team handling a serious outage works together live until it is resolved.
**Simple:** When the school bus breaks down, the teachers jump into one group call to decide together how to get every kid home.

### RCA (Root Cause Analysis)
**Meaning:** The analytical process of determining the fundamental reason an incident occurred, often documented in a post-mortem.
**Usage:** "The RCA concluded that the router misconfiguration caused the cascade."
**Related:** post-mortem, root cause, findings, action items
**Plain:** The process of digging into a problem to find the deepest reason it happened, not just the visible symptom, usually written up in the review afterward.
**Simple:** The plant keeps dying. Not enough water? No. The pot has no drainage hole, so the roots rot. That is the real cause.

### Action Item
**Meaning:** A concrete task assigned from a post-mortem to prevent recurrence of the same incident. Action items should be specific measurable and time-bound.
**Usage:** "Add a health check for the upstream service as an action item in the post-mortem."
**Related:** post-mortem, RCA, preventive, ticket
**Plain:** A concrete task, assigned to someone after a problem review, to stop the same problem from happening again. It should be specific, measurable and have a deadline.
**Simple:** After the flood, the note says: "Dad fixes the basement pipe by Friday."

### Recovery Time Objective (RTO)
**Meaning:** The maximum acceptable time to restore services after a failure. An RTO of 2 hours means the system must be back online within 120 minutes.
**Usage:** "The RTO is 1 hour so the DR runbook must restore from backup in under 60 minutes."
**Related:** RPO, downtime, disaster recovery
**Plain:** The longest a service is allowed to stay down after a failure before it must be working again, such as two hours.
**Simple:** A shop decides that if the card reader breaks, a replacement must be working within two hours.

### Recovery Point Objective (RPO)
**Meaning:** The maximum acceptable amount of data loss measured in time. An RPO of 1 hour means we can lose at most 1 hour of data.
**Usage:** "The RPO is 15 minutes so we replicate the database every quarter hour."
**Related:** RTO, data loss, backup frequency
**Plain:** The most data a team accepts losing in a failure, measured as time. One hour means, at worst, only the last hour of changes may be lost.
**Simple:** Your game autosaves every hour. If it crashes, you lose at most one hour of progress.

### Single Point of Failure (SPOF)
**Meaning:** A component whose failure would cause the entire system to go down. SRE work often focuses on eliminating SPOFs.
**Usage:** "The single database master is a SPOF; we are adding a replica with automated failover."
**Related:** reliability, redundancy, high availability
**Plain:** One part of a system that, if it breaks, takes the whole system down with it because nothing can take over. Reliability work often aims to remove these.
**Simple:** A string of old holiday lights goes completely dark because one bulb burned out.

### Failover
**Meaning:** The automatic or manual switch to a standby component (secondary database standby host) when the primary fails.
**Usage:** "The database failover completed in 90 seconds meeting the RTO."
**Related:** standby, SPOF, RTO, disaster recovery
**Plain:** Switching, automatically or by hand, to a backup part, such as a spare database, when the main one fails, so the service keeps running.
**Simple:** The power goes out at a hospital, and a backup generator kicks in so the machines keep running.

### Active-Active Topology
**Meaning:** A deployment pattern where multiple instances serve traffic simultaneously and can take over if one fails. No active-passive switchover needed.
**Usage:** "We run the API in an active-active topology across two regions so a region outage does not interrupt service."
**Related:** redundancy, multi-region deployment, traffic management
**Plain:** Multiple copies of a system run at the same time, sharing work. If one fails, others keep working without needing to switch roles.
**Simple:** Two servers handle website traffic together. If one crashes, the other keeps serving visitors without stopping.

### Blast Radius
**Meaning:** The scope of impact when a component fails. Smaller blast radius is a design goal in resilient systems.
**Usage:** "The blast radius is limited to one AZ because the state is replicated across zones."
**Related:** availability zone, failure domain, resilience
**Plain:** How much of a system is affected when one part fails. Resilient designs aim to keep it small, so a failure hurts as little as possible.
**Simple:** A ship has sealed compartments. If one floods, water stays there and the rest of the ship stays dry.

### Incident Metrics (MTTR MTBF MTTA)
**Meaning:** Mean Time to Respond (MTTR Mean Time to Acknowledge Mean Time to Recovery) and Mean Time Between Failures (MTBF) are common reliability metrics.
**Usage:** "Our MTTR for P1 incidents is under 30 minutes our MTBF is 45 days."
**Related:** reliability, incident management, recovery time
**Plain:** Common averages for judging reliability: how long it takes to notice a problem, to respond to it, and to recover, plus the typical time between failures.
**Simple:** A bike shop tracks how often your bike breaks, how fast they answer your call, and how long repairs take.

### Ticket Triage
**Meaning:** The process of reviewing an incoming incident ticket assigning severity and routing it to the right team or individual.
**Usage:** "The SRE on-call triaged the ticket within 5 minutes and assigned it to the database team."
**Related:** incident severity, routing, on-call rotation
**Plain:** Reviewing each newly reported problem, deciding how serious it is, and sending it to the right team or person.
**Simple:** A school nurse looks at each kid who walks in, decides who needs help first, and sends one to the doctor.

### Runbook Automation
**Meaning:** Automating the steps in a runbook so that routine incidents can be resolved without manual intervention.
**Usage:** "We automated the runbook step that drains the node before termination so the operator just confirms."
**Related:** CI/CD, runbook, incident response
**Plain:** Turning the written steps for handling a routine problem into an automatic process, so it gets fixed without a person doing each step.
**Simple:** A sprinkler system notices dry soil and waters the lawn itself, instead of someone following a watering checklist.

### PagerDuty / On-Call Rotation
**Meaning:** A rotation schedule and alerting platform that ensures someone is always responsible for responding to incidents.
**Usage:** "The PagerDuty escalation chain pages the SRE lead then the platform team after 15 minutes."
**Related:** severity, escalation, on-call schedule
**Plain:** A schedule, plus a tool that sends the warnings, that makes sure someone is always responsible for responding to problems, with the duty passing between team members.
**Simple:** Roommates take turns being in charge of the dog each week, so someone always answers when it whines at night.

### Post-Incident Review (PIR)
**Meaning:** A structured review after the incident is fully resolved focusing on process improvements rather than technical root cause alone.
**Usage:** "The PIR identified that the on-call rotation needed more overlap for better handoff."
**Related:** post-mortem, process improvement, handoff
**Plain:** A structured review held after a problem is fully fixed, focused on improving how the team works, not only on the technical cause.
**Simple:** After a messy school trip, teachers meet and decide on clearer meeting spots and a better headcount routine.

### cascading failure
**Meaning:** A failure that spreads because one overloaded or broken component shifts load or errors onto others, which then fail too. Retries, missing timeouts and shared dependencies are common amplifiers.
**Usage:** "One slow cache node caused a cascading failure: callers retried, the database saturated and everything went down."
**Related:** circuit breaker, retry storm, backpressure, load shedding
**Plain:** When one part of a system breaks and the extra work or errors it causes make other parts break too, one after another.
**Simple:** Like dominoes: one falls, pushes the next, and soon the whole row is down.

### high availability (HA)
**Meaning:** Designing a system to stay usable despite component failures, using redundancy, health checks and automatic failover with no single point of failure. It is usually expressed as an uptime target such as 99.99%.
**Usage:** "Run the database in an HA pair across two zones so a zone outage only causes a failover."
**Related:** failover, redundancy, single point of failure, SLO
**Plain:** Building a system so it keeps working even when some parts fail, usually by having spare copies ready to take over automatically.
**Simple:** A plane with two engines can keep flying if one stops.

### change management (change advisory board, CAB)
**Meaning:** An IT operations process that records, assesses, approves and schedules changes to production systems to reduce the risk of outages. Formal setups use a change advisory board; modern teams automate low-risk standard changes through CI/CD.
**Usage:** "Database failovers count as normal changes, so they need a ticket and CAB approval."
**Related:** change freeze, deployment, ITIL, postmortem
**Plain:** A formal process for planning, checking and approving changes to live systems so updates do not accidentally break things.
**Simple:** Like a building that requires a permit and an inspection before anyone knocks down a wall.

### DevOps
**Meaning:** A culture and set of practices that bring software development and IT operations together, with shared ownership, automation of build, test and deployment, infrastructure as code and fast feedback from production. Goals include frequent, reliable releases.
**Usage:** "In a DevOps setup the team that writes the service also deploys and runs it."
**Related:** CI/CD, SRE, infrastructure as code, platform engineering
**Plain:** A way of working where the people who build software and the people who run it work as one team, automating releases so they are fast and safe.
**Simple:** Like chefs who cook, serve and hear diners' feedback themselves instead of passing plates to a separate team.

### DR strategies (backup and restore, pilot light, warm standby, multi-site)
**Meaning:** Disaster recovery approaches ordered by cost and recovery speed: backup and restore rebuilds from backups; pilot light keeps core data replicated with minimal servers; warm standby runs a scaled-down copy; multi-site active-active runs full capacity in several locations.
**Usage:** "A warm standby meets our 15-minute RTO; pilot light would take an hour to scale up."
**Related:** disaster recovery (DR), RTO, RPO, failover
**Plain:** Different levels of backup plans for a major outage, from cheap and slow to restore up to expensive copies that can take over almost instantly.
**Simple:** Like spare keys at home, a spare car in the garage, or a second fully-stocked house you could move into today.

### noisy neighbor
**Meaning:** A tenant or workload on shared infrastructure that uses so much CPU, disk I/O, network or cache that it degrades performance for others on the same host or cluster. Mitigations include resource limits, quotas and isolation.
**Usage:** "Latency jumped because a noisy neighbor on the same node was saturating the disk."
**Related:** multi-tenancy, resource limits, throttling, thin provisioning
**Plain:** When one user on a shared server hogs resources and makes everything slower for the others sharing it.
**Simple:** Like a flatmate running the washing machine, dishwasher and three showers, so your shower turns to a trickle.

### platform engineering (internal developer platform, IDP)
**Meaning:** The discipline of building and running an internal developer platform: self-service tools, templates and paved paths for deploying, observing and operating services, so product teams ship without each team managing infrastructure details.
**Usage:** "The platform team gives us a template that creates the repo, pipeline and dashboards in one click."
**Related:** DevOps, golden path, developer portal, infrastructure as code
**Plain:** A team that builds ready-made tools and shortcuts so other developers can launch and run their software themselves without deep server knowledge.
**Simple:** Like a shared office kitchen with tools set up, so each team can cook without building its own kitchen.

### production readiness review (PRR)
**Meaning:** A structured check before a service launches or takes significant traffic, covering monitoring, alerting, on-call, capacity, failure modes, security, backups and runbooks. It is often a prerequisite for SRE support.
**Usage:** "We can't take the launch traffic until the production readiness review signs off on alerts and runbooks."
**Related:** SRE, runbook, on-call, launch checklist
**Plain:** A checklist review before a new service goes live, making sure it can be watched, supported and recovered if something breaks.
**Simple:** Like a pre-flight checklist pilots run before take-off, even when they're sure the plane is fine.

### status page
**Meaning:** A public or internal web page that shows the current health of a service's components and publishes incident updates and scheduled maintenance. It is usually hosted separately so it stays reachable during outages.
**Usage:** "Post an investigating update on the status page before support gets flooded with tickets."
**Related:** incident, uptime, SLA, incident communication
**Plain:** A web page where a company shows whether its services are working and posts updates when something goes wrong.
**Simple:** Like the departures board at a train station that shows which trains are running and which are delayed.

### metastable failure
**Meaning:** An outage that sustains itself after its trigger is gone, typically because retries or cold caches keep the system overloaded. Waiting does not help, and load must be cut sharply before the system can recover.
**Usage:** "The bad deploy is rolled back but we're still down. It's a metastable failure, shed traffic."
**Related:** retry storm, cascading failure, load shedding, thundering herd
**Plain:** The original cause is fixed, yet the system stays stuck because the overload feeds itself.
**Simple:** A traffic jam that lasts an hour after the broken-down car has been towed.

### gray failure (grey failure)
**Meaning:** A fault in which a component is degraded but still passes its health checks, such as a slow disk or a link that drops one packet in a hundred. Because monitoring and users see different things, failover does not start.
**Usage:** "Every health check is green, but one node answers ten times slower. It's a gray failure."
**Related:** Health Check, percentile, blackbox exporter, Failover
**Plain:** Something is half broken, but the usual checks still report that all is well.
**Simple:** A colleague with a fever who answers "present" at roll call but gets nothing done.

### nines of availability (three nines, five nines)
**Meaning:** Shorthand for an uptime percentage. Three nines, 99.9 percent, allow about 8.8 hours of downtime a year, four nines about 53 minutes and five nines about 5 minutes. Every extra nine costs far more than the last, and a chain of dependencies is less available than its weakest link.
**Usage:** "You can't promise four nines on top of a provider that only promises three."
**Related:** SLO, SLA, Error Budget, high availability
**Plain:** The number of nines in the percentage says how rarely a service may be down.
**Simple:** A bus that misses one trip in a thousand versus one in a hundred thousand.

### active-passive topology
**Meaning:** A setup where one node or site serves traffic and another waits to take over. It avoids write conflicts and is simpler than active-active, but the standby costs money while idle, and an untested failover tends to fail when needed.
**Usage:** "We run active-passive, and we swap roles every quarter so we know the standby works."
**Related:** Active-Active Topology, Failover, failback, split-brain
**Plain:** One system works while a second waits, ready to step in.
**Simple:** An understudy who knows every line but sits in the dressing room.

### failback
**Meaning:** Returning operation from the standby to the original site after a failover. It is often riskier than the failover, because data written in the meantime must first be synchronised back and the pressure to act is gone.
**Usage:** "Do the failback on Tuesday morning after replication has caught up, not tonight."
**Related:** Failover, Replication, active-passive topology, Disaster Recovery Drill
**Plain:** Moving back to the main system once it has been repaired.
**Simple:** Moving home after the flood repairs, with everything you bought in the meantime.

### follow-the-sun support
**Meaning:** An on-call model in which teams in different time zones cover their own daytime and pass open incidents on. Nobody is paged at night, but it needs enough staff in each region and disciplined handovers.
**Usage:** "With people in Lisbon, Denver and Sydney we can go follow-the-sun and end night pages."
**Related:** PagerDuty / On-Call Rotation, handoff, Alert Fatigue, escalation Policy
**Plain:** Teams around the world take turns, so someone is always working during their normal day.
**Simple:** A relay race around the globe where the baton is always carried in daylight.

### SRE (Site Reliability Engineering)
**Meaning:** A discipline that runs production systems with software engineering methods: reliability targets, error budgets, automation of manual work and structured incident handling. It is also the job title for people doing this.
**Usage:** "SRE won't take over the service until it has alerts and a runbook."
**Related:** SLO, error budget, toil, on-call
**Plain:** The field, and the job, of keeping online services dependable, using programming and measurable goals.
**Simple:** Instead of mopping the same leak every night, you measure it, set a limit and fix the pipe.

### incident
**Meaning:** An unplanned interruption or degradation of a service, or an imminent threat of one, that needs a prompt coordinated response. Teams give it a severity, someone to lead it and a record, and review the bigger ones afterwards.
**Usage:** "Declare an incident, checkout has been failing for ten minutes."
**Related:** incident response, severity level, postmortem, outage (downtime)
**Plain:** Something has gone wrong with a live service and people need to act now.
**Simple:** A burst pipe at home: you stop what you're doing, limit the damage and only later ask why.

### outage (downtime)
**Meaning:** A period in which a service is unavailable or unusable for its users. Its length and scope count against availability targets and may trigger service credits. Detection time often makes up a large part of it.
**Usage:** "The outage lasted 40 minutes, and for 25 of them we didn't know."
**Related:** degraded performance (partial outage), uptime, incident, status page
**Plain:** The service is down and people can't use it.
**Simple:** A power cut: nothing works until it comes back, and every minute counts.

### degraded performance (partial outage)
**Meaning:** A state where a service still runs but is slow, fails for some users or regions, or has features missing. It is harder to detect than a full outage, and status pages report it separately.
**Usage:** "It's not down, it's degraded: uploads fail for users in one region."
**Related:** outage (downtime), graceful degradation, error rate, status page
**Plain:** The service works, but not properly or not for everyone.
**Simple:** A shop that is open but has only one checkout working and an empty bread shelf.

### uptime
**Meaning:** The share of a period in which a service was reachable and working, often written as a percentage such as 99.9, which allows about 43 minutes of downtime in 30 days. The word also means the time since a machine last booted.
**Usage:** "99.9 uptime still leaves us roughly 43 minutes of downtime a month."
**Related:** availability, SLA, outage (downtime), error budget
**Plain:** How much of the time a service was actually working.
**Simple:** A shop that promises to be open every day but was closed for one hour this month.

### SLI (Service Level Indicator)
**Meaning:** A measured value that describes how well a service serves its users, such as the share of requests that succeed or finish under a time limit. The service level objective sets the target for it.
**Usage:** "Our SLI is the share of requests answered successfully within 300 milliseconds."
**Related:** SLO, SLA, error budget, latency
**Plain:** The actual number you measure to judge whether a service is doing well.
**Simple:** For a delivery service, the share of parcels that arrived on time this week.

### on-call
**Meaning:** Being the designated person who responds to alerts and incidents during a set period, including nights and weekends. Duty rotates within a team, and needs clear escalation, runbooks and few false alarms to stay bearable.
**Usage:** "I'm on-call this week, so the laptop comes with me to dinner."
**Related:** pager (getting paged), escalation policy, on-call rotation, runbook
**Plain:** It's your turn to be reachable and fix things if something breaks, even at night.
**Simple:** Like a doctor on standby who may be called in during a quiet evening.

### pager (getting paged)
**Meaning:** The urgent notification that reaches the on-call person by app, call or text, named after old radio pagers. A page should mean that a human has to act now; less urgent problems belong in tickets.
**Usage:** "I got paged at 3 a.m. for a disk that wasn't even full."
**Related:** on-call, acknowledge (ack an alert), alert routing and grouping, escalation policy
**Plain:** A loud alert on your phone saying something is broken and you need to act.
**Simple:** A firefighter's alarm: it is meant to get you out of bed, so it shouldn't ring for burnt toast.

### on-call handover (shift handoff)
**Meaning:** The moment duty passes from one on-call person to the next, with notes on open incidents, ongoing risks, silenced alerts and planned changes. A short written summary or call stops knowledge from getting lost between shifts.
**Usage:** "In the handover notes: the backup alert is silenced until Friday, check it then."
**Related:** on-call, on-call rotation, runbook, alert silencing
**Plain:** The person finishing duty tells the next one what is still going on.
**Simple:** A night nurse tells the morning shift which patient needs watching.

### secondary on-call (backup on-call)
**Meaning:** A second person on duty who is paged if the primary doesn't acknowledge in time, or who is asked for help during a large incident. It covers dead phone batteries, deep sleep and problems too big for one person.
**Usage:** "The primary didn't ack in ten minutes, so it escalated to the secondary."
**Related:** on-call, escalation policy, acknowledge (ack an alert), pager (getting paged)
**Plain:** A backup person who is called if the first one doesn't respond or needs help.
**Simple:** The spare tire of the duty plan: rarely used, and very welcome when needed.

### on-call compensation
**Meaning:** Extra pay, time off or both for being available outside normal hours, sometimes with more for actual callouts. The rules depend on contracts and labor law, which in some places count certain standby time as working time.
**Usage:** "Ask about on-call compensation before you join the rotation."
**Related:** on-call, on-call rotation, pager (getting paged)
**Plain:** What you get for having to stay reachable in your free time.
**Simple:** A plumber who agrees to be on standby over the holidays expects to be paid for it, even if nothing leaks.

### acknowledge (ack an alert)
**Meaning:** Confirming in the alerting tool that you have seen a page and are handling it. This stops further escalation and shows others it is taken, but it doesn't resolve the alert.
**Usage:** "I acked it, I'm looking at the logs now."
**Related:** escalation policy, pager (getting paged), secondary on-call (backup on-call), alert silencing
**Plain:** Pressing "I've got this" so that nobody else gets woken up and people know someone is on it.
**Simple:** Calling out "I'll get it" when the doorbell rings, so the others stay seated.

### Opsgenie and incident.io (incident tooling)
**Meaning:** Commercial tools around incidents. Opsgenie, from Atlassian, handles on-call schedules and alert escalation, and Atlassian has announced it is being phased out in favor of its other products. incident.io covers paging and coordinating incidents, with a strong focus on chat.
**Usage:** "We have to move our schedules off Opsgenie before it's shut down."
**Related:** PagerDuty, escalation policy, war room, on-call
**Plain:** Programs that decide who gets called when something breaks and help the team organize the repair.
**Simple:** Like a dispatch desk that knows who is on duty tonight and keeps a log of what happens.

### incident response
**Meaning:** The organized handling of a service incident from detection to recovery: assess impact, assign roles, restore service, communicate and record a timeline. Restoring service comes before finding the root cause.
**Usage:** "Our incident response says roll back first and investigate later."
**Related:** incident commander, postmortem, runbook, severity level
**Plain:** The agreed steps a team follows when a live service breaks, so people don't work against each other.
**Simple:** A fire drill: everyone knows who leads, who calls and what to do first.

### detect, triage, mitigate, resolve
**Meaning:** Common phases of an incident: notice the problem, judge its impact and urgency, reduce the harm with a quick measure such as a rollback or failover, and then fix the underlying fault so it is really over.
**Usage:** "It's mitigated by the rollback, but not resolved until the bug is fixed."
**Related:** incident response, MTTR, rollback, severity level
**Plain:** First notice it, then judge how bad it is, then stop the damage, then fix it properly.
**Simple:** Water on the floor: you spot it, check how fast it spreads, close the valve, then replace the pipe.

### incident communication (stakeholder update)
**Meaning:** Regular short messages to users, support and management during an incident, stating the impact, what is being done and when the next update comes. It builds trust and stops people from interrupting responders with questions.
**Usage:** "Send a stakeholder update every 30 minutes, even if nothing has changed."
**Related:** status page, scribe and communications lead, incident commander, incident
**Plain:** Keeping affected people informed while the problem is being fixed.
**Simple:** A train announcement saying there is a delay and when you'll hear more beats silence on the platform.

### scribe and communications lead
**Meaning:** Two supporting roles in a larger incident. The scribe notes times, observations, decisions and actions; the communications lead writes updates for users and stakeholders. This leaves technical responders free to work on the fix.
**Usage:** "You're scribe, I'll take comms, and everyone else stays on the database."
**Related:** incident commander, incident communication (stakeholder update), war room, postmortem
**Plain:** One person writes down what happens and another keeps everyone informed, so the fixers aren't distracted.
**Simple:** In a meeting, one takes the minutes and one answers the phone, so the others can keep talking.

### blameless culture
**Meaning:** A way of handling mistakes that asks how systems, tools and pressures made an action seem reasonable, instead of punishing the person. People then report problems openly, so the organization learns and fixes the conditions.
**Usage:** "Nobody gets blamed for running that command; why did it run against prod without a prompt?"
**Related:** postmortem, contributing factor, near miss, fat-finger error
**Plain:** When something goes wrong, the team looks for what made the mistake possible, not for someone to punish.
**Simple:** If several people trip on the same step, you fix the step instead of scolding whoever fell last.

### contributing factor
**Meaning:** One of several conditions that together allowed an incident or made it worse, such as a missing alert, a risky default and time pressure. Reviews list them because complex failures seldom have one single root cause.
**Usage:** "The typo started it, but the missing validation was a big contributing factor."
**Related:** root cause, postmortem, blameless culture, five whys
**Plain:** One of the things that helped a problem happen.
**Simple:** A kitchen fire: the pan left on, the silent smoke alarm and the nearby towel all played a part.

### five whys
**Meaning:** A technique that asks "why?" repeatedly about a problem to move from the visible symptom to underlying causes. It is quick and useful in postmortems, but following only one chain can miss other contributing factors.
**Usage:** "We did five whys and ended up at a missing check in the deploy script."
**Related:** root cause analysis, contributing factor, postmortem, blameless culture
**Plain:** Keep asking why something happened until you get to the deeper reason.
**Simple:** The bike stopped. Why? The chain came off. Why? It was loose. Why? Nobody checked it.

### near miss
**Meaning:** An event that could have caused an incident but didn't, thanks to luck or a late catch, such as a wrong command stopped at the confirmation prompt. Reviewing it reveals weak spots cheaply, before users are affected.
**Usage:** "Write up that near miss, next time the disk really will fill up."
**Related:** postmortem, blameless culture, incident, contributing factor
**Plain:** Something almost went badly wrong. It's worth looking into even though no harm was done.
**Simple:** You stop just short of a cyclist at a blind corner, and afterwards you approach that corner differently.

### toil
**Meaning:** Manual, repetitive operations work that could be automated, brings no lasting improvement and grows with the size of the service. SRE teams measure it and limit its share so there is time for engineering.
**Usage:** "Restarting that job by hand every morning is pure toil, let's automate it."
**Related:** SRE (Site Reliability Engineering), automation, runbook, firefighting
**Plain:** Boring routine work that has to be done again and again and leaves nothing better behind.
**Simple:** Emptying a bucket under a leaking roof every hour, instead of repairing the roof.

### firefighting
**Meaning:** Slang for a work mode spent reacting to urgent problems one after another, with no time to remove their causes or plan ahead. Long periods of it wear people out and let reliability decline further.
**Usage:** "We've been firefighting all sprint, nothing on the roadmap moved."
**Related:** toil, incident response, technical debt, alert fatigue
**Plain:** Constantly dealing with emergencies instead of preventing them.
**Simple:** Running from one overflowing sink to the next without ever stopping to fix the drains.

### bus factor
**Meaning:** The number of people who would have to leave or be unavailable before a system or process could no longer be run. A bus factor of one is a risk that documentation, pairing and rotating duties reduce.
**Usage:** "Only one person can restore the cluster, so our bus factor is one."
**Related:** tribal knowledge, runbook, knowledge sharing, single point of failure
**Plain:** How many people would need to be gone before nobody knows how to keep something running.
**Simple:** If only one family member knows the recipe, one holiday without them means no cake.

### tribal knowledge
**Meaning:** Operational know-how that exists only in the heads of certain people, such as why a server needs a manual step after reboot. It is lost when they leave and unavailable when they're asleep during an outage.
**Usage:** "That restart order is tribal knowledge, put it in the runbook."
**Related:** bus factor, runbook, documentation, legacy system
**Plain:** Important knowledge that was never written down and that only some people have.
**Simple:** Everyone in the house knows you must jiggle that door handle, but the new roommate stays locked out.

### fat-finger error
**Meaning:** An outage or data loss caused by a slip such as a typo, a wrong number or a command run in the wrong terminal. Confirmation prompts, reviewed changes, restricted rights and clear environment markers limit the damage.
**Usage:** "A fat-finger error set the replica count to zero instead of ten."
**Related:** prod access (production access), blameless culture, change review, dry run
**Plain:** A mistake made by hitting the wrong key or typing the wrong thing, with real consequences.
**Simple:** Sending money with one zero too many, which a second "are you sure?" would have caught.

### prod access (production access)
**Meaning:** The permission to reach and change live systems, as opposed to test ones. It is usually restricted to few people, granted for limited times where possible, protected with strong authentication and logged, with an emergency path for incidents.
**Usage:** "Request temporary prod access, it expires after four hours."
**Related:** least privilege, break-glass account, audit log, bastion host
**Plain:** Being allowed to touch the real system that customers use, not a practice copy.
**Simple:** Only a few people have the key to the shop's real cash register, and every opening is recorded.

### correlated failure
**Meaning:** Several components failing at the same time from a shared cause, such as one power feed, a bad configuration push or disks from the same batch. It defeats redundancy that assumes failures are independent.
**Usage:** "Both load balancers got the same broken config, classic correlated failure."
**Related:** failure domain (fault domain), redundancy, single point of failure, canary release
**Plain:** Things that were supposed to back each other up break together for the same reason.
**Simple:** Two alarm clocks don't help if both are plugged into the socket that lost power.

### fault tolerance
**Meaning:** The ability of a system to keep working correctly when some components fail, usually through redundancy, replication and automatic failover. It is designed for specific faults, such as one disk or one zone, and should be tested.
**Usage:** "The cluster tolerates losing one node, not two."
**Related:** redundancy, failover, high availability, failure domain (fault domain)
**Plain:** A system carries on even though one of its parts has broken.
**Simple:** A plane with two engines can still fly and land if one stops.

### graceful degradation
**Meaning:** Designing a service so that when a dependency fails or load is too high, it drops or simplifies less important features and keeps the core working, instead of failing completely.
**Usage:** "If search is down, hide the search box and keep selling."
**Related:** load shedding, circuit breaker, feature flag, fault tolerance
**Plain:** When part of a service breaks, the rest keeps working with fewer extras.
**Simple:** When the card reader fails, the shop still sells for cash instead of closing.

### self-healing
**Meaning:** Automatic detection and correction of common failures without a person, such as restarting crashed containers, replacing unhealthy instances or rebalancing data. It handles symptoms, so repeated repairs should still be watched and investigated.
**Usage:** "Kubernetes keeps healing it, but that pod has restarted 200 times."
**Related:** liveness probe, autoscaling, reconciliation loop, fault tolerance
**Plain:** The system notices that something has failed and fixes it by itself.
**Simple:** A thermostat turns the heating back on when a room cools, but it can't close the window you left open.

### redundancy
**Meaning:** Having more components than strictly needed, such as a second power supply, server, network path or zone, so one failure doesn't stop the service. Spares only help if failover works and they don't share the same weakness.
**Usage:** "We have redundancy on paper, but both links go through the same duct."
**Related:** single point of failure, failover, N+1 redundancy, correlated failure
**Plain:** Having a spare ready, so one broken part doesn't bring everything down.
**Simple:** A second kidney: you manage with one, but you're glad to have the other.

### recovery test (restore drill)
**Meaning:** A planned exercise that actually restores data or a system from backup to prove that the copies, steps and people work, and to measure how long it takes. The result is compared with the recovery time and recovery point objectives.
**Usage:** "The restore drill took nine hours, and we promised four."
**Related:** restore (backup restore), disaster recovery plan (DR), RTO, backup verification
**Plain:** Practicing getting your data back before you really need to.
**Simple:** Trying the spare key in the lock now, not on the night you're locked out.

### business continuity plan (BCP)
**Meaning:** A plan for keeping essential business activities running during a serious disruption, covering people, premises, suppliers and manual workarounds as well as IT. Disaster recovery for systems is one part of it.
**Usage:** "The BCP says how we take orders by phone if the shop system is gone."
**Related:** disaster recovery plan (DR), business impact analysis, RTO, incident response
**Plain:** The company's plan for carrying on working when something big goes wrong, such as a fire or a long outage.
**Simple:** A school that loses heating has already agreed where classes will meet instead.

### disaster recovery plan (DR)
**Meaning:** Documented steps, roles and resources for restoring IT systems and data after a major loss, such as a destroyed site, a region failure or ransomware. It sets the restore order and targets, and needs regular testing.
**Usage:** "Our DR plan assumes the backups are in another region, check that they are."
**Related:** recovery test (restore drill), RTO, RPO, business continuity plan (BCP)
**Plain:** Written instructions for rebuilding the computer systems elsewhere after a disaster.
**Simple:** Knowing in advance how you'd rebuild after a house fire: which papers are stored where and what you replace first.

### maintenance window
**Meaning:** An agreed and announced time slot, often during low traffic, for work that is risky or interrupts service, such as patching, reboots or migrations. Alerts are often silenced for it, and a rollback decision time is set.
**Usage:** "The kernel updates go in Sunday's maintenance window, 2 to 4 a.m."
**Related:** planned downtime, change management, alert silencing, rollback
**Plain:** A time announced in advance when work is done that may interrupt the service.
**Simple:** Road repairs scheduled for the night, with signs put up a week earlier.

### planned downtime
**Meaning:** A period when a service is deliberately unavailable for necessary work, announced beforehand. Service level agreements often exclude it from availability figures if notice and limits are respected, although users still notice it.
**Usage:** "It's planned downtime, so it doesn't count against the SLA, but tell support anyway."
**Related:** maintenance window, SLA, uptime, status page
**Plain:** The service is switched off on purpose for a while, and people are told ahead of time.
**Simple:** A "closed for renovation" sign put up weeks before the shop shuts for two days.

### service credit
**Meaning:** Compensation, usually a discount on a future bill, that a provider gives when it misses the availability promised in a service level agreement. Often the customer has to claim it, and it rarely covers the business loss caused.
**Usage:** "We can claim a service credit, but it's a fraction of what the outage cost us."
**Related:** SLA, uptime, outage (downtime), error budget
**Plain:** Money off your bill when a service was down more than the company promised.
**Simple:** A voucher from the airline for a long delay doesn't give you back the meeting you missed.

### OLA (Operational Level Agreement)
**Meaning:** An internal agreement between teams about what each delivers, such as response times for database or network requests, so the organization can keep its service level agreement with customers. Its targets need to be tighter than the external promise.
**Usage:** "The SLA says four hours, so the network team's OLA is one."
**Related:** SLA, SLO, ITIL (IT service management, ITSM), escalation policy
**Plain:** A promise between departments of one company, which helps them keep the promise made to customers.
**Simple:** To deliver a pizza in 30 minutes, the kitchen promises the driver it will be baked in 15.

### ITIL (IT service management, ITSM)
**Meaning:** ITIL is a widely used framework of good practice for IT service management, the field called ITSM. It describes how to handle things such as incidents, problems, changes and service requests, and organizations adapt it instead of following every part.
**Usage:** "In ITIL terms the outage is an incident, and the recurring cause is a problem."
**Related:** problem management, change management, service desk, OLA (Operational Level Agreement)
**Plain:** A well-known collection of advice on how an IT department should organize its work and help its users.
**Simple:** A handbook of house rules: who takes requests, who approves changes and what happens when something breaks.

### problem management
**Meaning:** The practice of finding and removing the underlying causes of incidents, especially recurring ones, as opposed to restoring service quickly. It tracks problems and known errors with workarounds until a lasting fix is in place.
**Usage:** "We've restarted it five times this month, open a problem record."
**Related:** ITIL (IT service management, ITSM), root cause analysis, known error, postmortem
**Plain:** Finding out why the same trouble keeps coming back and fixing it for good.
**Simple:** A doctor who doesn't only give painkillers for repeated headaches but looks for what causes them.

### service catalog (Backstage)
**Meaning:** A central list of an organization's services with their owners, dependencies, documentation, dashboards and on-call contacts. Backstage is an open-source framework for building developer portals around such a catalog. It helps responders find the right team fast.
**Usage:** "Look up the service in Backstage, it lists who's on call for it."
**Related:** service ownership (you build it, you run it), developer portal, runbook, service tier (tier 0, critical service)
**Plain:** A directory of all the company's software services that says who is responsible for each one.
**Simple:** The board in an office lobby showing which team sits where and whom to call.

### service ownership (you build it, you run it)
**Meaning:** An arrangement where the team that develops a service also deploys, monitors and supports it in production, including on-call. Feedback from failures then reaches the people who can fix the design, usually with help from a platform team.
**Usage:** "It's your service, so the pages come to your team."
**Related:** DevOps, on-call, SRE (Site Reliability Engineering), platform engineering
**Plain:** The people who make a piece of software are also the ones who keep it running and get called when it breaks.
**Simple:** A cook who also has to eat the leftovers soon learns to plan the portions well.

### service tier (tier 0, critical service)
**Meaning:** A ranking of services by how much damage their failure causes. Tier 0 or 1 usually means the business or other systems can't work without it, which justifies stricter targets, more redundancy and on-call coverage.
**Usage:** "Login is tier 0, the internal report tool can wait until morning."
**Related:** SLO, business impact analysis, service catalog (Backstage), severity level
**Plain:** A label saying how important a system is, and so how much effort goes into keeping it up.
**Simple:** In a power cut the hospital's operating room gets the generator first, the vending machine last.

### third-party outage (upstream incident)
**Meaning:** A failure at a provider you depend on, such as a cloud region, payment processor, DNS host or identity service. You can't fix it yourself, but you can detect it, switch to fallbacks, degrade gracefully and inform users.
**Usage:** "Nothing changed on our side, it's an upstream incident at the payment provider."
**Related:** graceful degradation, circuit breaker, composite SLO (dependency availability math), status page
**Plain:** A company whose service you rely on has a problem, and it affects you too.
**Simple:** Your bakery can't bake when the town's power company has a blackout, but it can put up a sign.

### expired certificate outage
**Meaning:** A failure that starts the moment a TLS certificate passes its end date, so browsers and programs refuse the connection. It is prevented by automatic renewal plus monitoring of the expiry date on the certificate actually being served.
**Usage:** "The renewal ran, but nobody reloaded the server, so it still serves the old certificate."
**Related:** TLS certificate, ACME, certificate renewal, black-box monitoring
**Plain:** A website's digital ID card runs out, and browsers warn people away or stop connecting.
**Simple:** Your passport expired last week: you are still you, but the border won't let you through.

### it works on my machine
**Meaning:** A running joke for code that behaves on a developer's computer but fails elsewhere. The usual causes are different versions, configuration, data, permissions or operating systems, which containers and infrastructure as code help to make alike.
**Usage:** "It works on my machine, which has a config file the server never got."
**Related:** environment parity, containerization, infrastructure as code, configuration drift
**Plain:** What a developer says when a program runs fine for them but breaks for others, because the computers differ.
**Simple:** A cake that rises in your oven but not in your friend's, which runs hotter and has a different pan.

### NOC (Network Operations Center)
**Meaning:** A team, and often a room with large screens, that watches infrastructure around the clock, handles first triage, follows runbooks and escalates to specialists. Despite the name it frequently monitors servers and services as well as networks.
**Usage:** "The NOC saw the link go down and woke the network engineer."
**Related:** incident response, escalation policy, runbook, on-call
**Plain:** A control room where people watch computer systems day and night and react to problems.
**Simple:** An airport control tower for a company's machines, where someone is always watching the screens.

### vendor support ticket (sev 1 case)
**Meaning:** A case opened with a hardware, software or cloud provider to get their help. Sev 1 usually means production is down and asks for the fastest response, depending on the support plan. Good tickets include times, impact, logs and what was already tried.
**Usage:** "Open a sev 1 case now, we can keep digging while they assign someone."
**Related:** severity level, support plan, escalation policy, third-party outage (upstream incident)
**Plain:** Asking the maker of a product for help, marked as most urgent when the business has stopped.
**Simple:** Calling the elevator company's emergency line because someone is stuck, not sending a letter.

### Chaos Monkey
**Meaning:** A tool created at Netflix that randomly terminates production instances, so teams have to build services that survive losing any one of them. It became the best-known example of chaos engineering.
**Usage:** "If Chaos Monkey can't kill a node without paging us, we aren't redundant."
**Related:** chaos engineering, fault tolerance, self-healing, game day
**Plain:** A program that switches off servers at random on purpose, to check that the service survives it.
**Simple:** A surprise test where one team member suddenly stays home, to see whether the work still gets done.

### incident drill (tabletop exercise)
**Meaning:** Practice for incidents without real damage. In a tabletop exercise a team talks through an imagined scenario, saying who would do what and where the information is. It exposes gaps in runbooks, access and contacts.
**Usage:** "The tabletop showed that nobody knows where the restore keys are."
**Related:** game day, runbook, incident response, recovery test (restore drill)
**Plain:** Talking through a made-up emergency to find out whether the team is ready for a real one.
**Simple:** A family discussing what to do if the house caught fire, and finding nobody knows where the extinguisher is.

### composite SLO (dependency availability math)
**Meaning:** The availability of a chain of services that all must work is roughly the product of their availabilities, assuming independent failures. Three dependencies at 99.9 give about 99.7, so a service can't easily promise more than what it depends on.
**Usage:** "Five hard dependencies at three nines each, we can't promise three nines ourselves."
**Related:** SLO, SLA, third-party outage (upstream incident), redundancy
**Plain:** When a service needs several others to work, their small chances of failing add up, so the whole is less reliable than each part.
**Simple:** A trip with three train connections is more likely to go wrong than a single direct ride.
