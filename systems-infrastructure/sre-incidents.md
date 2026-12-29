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
