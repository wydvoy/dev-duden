# SRE Incidents

### SLO (Service Level Objective)
**Meaning:** A quantified goal for the level of service a system provides, expressed as a percentage over a time window (e.g. 99.9 percent of requests serve in less than 200 ms).
**Usage:** "The SLO is 99.9 percent success rate over a 30-day window; we track burn rate against the error budget."
**Related:** error budget, SLA, reliability, target

### Error Budget
**Meaning:** The remaining allowance of unreliability (100 percent minus SLO) that a team can spend on new features without violating the SLA. When exhausted, deployment freezes.
**Usage:** "We have used 80 percent of the error budget this sprint, so we pause non-essential releases."
**Related:** SLO, reliability, deployment gate, burn rate

### SLA (Service Level Agreement)
**Meaning:** A customer-facing contract that defines the expected level of service, often with penalties if missed. SLOs internally drive SLA commitments.
**Usage:** "The SLA promises 99.9 percent uptime per month; the SLO helps us stay within that commitment."
**Related:** SLO, uptime, penalty, NOC, customer

### Incident Command System (ICS)
**Meaning:** A structured role-based approach for coordinating response during a production outage. Roles include Incident Commander, Incident Manager, Communications, Scribe and Safety Officer.
**Usage:** "The incident commander opens a bridge assigns a triage lead and sets the update cadence every 15 minutes."
**Related:** severity, post-mortem, runbook, escalation

### Severity Levels (P1-P4)
**Meaning:** Categorization of incidents by impact and urgency. P1 is customer-facing outage; P2 is major degradation with workarounds; P3 is minor impact; P4 is cosmetic or docs issue.
**Usage:** "The ticket was flagged P1 because users cannot log in."
**Related:** incident, P1/P2/P3/P4, escalation, runbook

### Mitigation vs Root Cause
**Meaning:** Mitigation stops the immediate pain (workaround, rollback); root cause fixes the underlying bug so the symptom does not recur. Both are needed in a post-mortem.
**Usage:** "We applied the cache warm-up as mitigation while the index rebuild fixed the root cause."
**Related:** post-mortem, fix, workaround, recurrence

### Incident Timeline
**Meaning:** A chronological log of events during an incident, from detection to resolution, typically documented in a post-mortem.
**Usage:** "The timeline shows the alert fired at 02:14 the dashboard turned red at 02:18 and the on-call joined at 02:22."
**Related:** post-mortem, after-action review, detection, resolution

### Runbook
**Meaning:** A documented set of step-by-step procedures for handling a predictable incident. Runbooks aim to reduce response time and human error.
**Usage:** "The runbook for database failure starts with checking replica lag before escalating to the DBA."
**Related:** incident, procedure, escalation, playbook

### Post-Mortem
**Meaning:** A blameless analysis of an incident after resolution, documenting what happened, why it happened and action items to prevent recurrence.
**Usage:** "The post-mortem identified the missing health check as the root cause and added it as an action item."
**Related:** blameless, action items, root cause, lessons learned

### Burn Rate
**Meaning:** The rate at which the error budget is consumed relative to the SLO window. A burn rate above 1 means we are using the budget faster than planned.
**Usage:** "The burn rate is 2.5 we are exhausting the error budget in 10 days instead of 30."
**Related:** SLO, error budget, deployment gate, sprint

### Deployment Freeze
**Meaning:** A temporary halt on deploying new code when the error budget is nearly exhausted, to protect reliability until the budget replenishes.
**Usage:** "We triggered a deployment freeze because the burn rate crossed 1.0."
**Related:** SLO, error budget, release, reliability gate

### Chaos Experiment
**Meaning:** A controlled, planned injection of failure (e.g. latency, CPU pressure, pod death) to test system resilience.
**Usage:** "The chaos experiment added 200 ms latency to the payment service to verify the circuit breaker trips gracefully."
**Related:** game day, resilience, fault injection, resilience testing

### Game Day
**Meaning:** A scheduled, team-wide exercise that simulates real-world failure scenarios to validate incident response and system resilience.
**Usage:** "The game day covered a zone outage a database master failover and the backup restore procedure."
**Related:** chaos engineering, drill, resilience, scenario

### Disaster Recovery Drill
**Meaning:** A planned exercise that tests the organization's ability to recover services after a catastrophic event (region outage, data center loss).
**Usage:** "The quarterly DR drill forced a regional failover and verified the RPO RTO targets."
**Related:** disaster recovery DR drill RTO RPO failover

### Alert Fatigue
**Meaning:** A condition where on-call engineers receive so many alerts they begin to ignore or mute them, increasing the risk of missing critical alerts.
**Usage:** "We reduced alert fatigue by adding a 10-minute cooldown and grouping similar alerts."
**Related:** notification, PagerDuty, silencing, threshold

### Silencing
**Meaning:** Temporarily suppressing alerts during known maintenance or non-critical periods, without stopping the monitoring.
**Usage:** "We silenced the node-pressure alerts during the cluster upgrade to avoid noise."
**Related:** Alertmanager, notification, maintenance, suppression

### escalation Policy
**Meaning:** A defined chain of contacts who are notified as an incident escalates through severity levels. Often includes escalation timeouts and on-call rotations.
**Usage:** "The escalation policy pages the SRE lead after 10 minutes if the P1 is not resolved."
**Related:** severity, P1/P2/P3, on-call, timeout

### War Room (Incident Bridge)
**Meaning:** A dedicated communication channel (Slack, bridge, etc.) where the incident team coordinates in real time during a P1 or P2.
**Usage:** "The war room is open; the IC is running the stand-up every 10 minutes."
**Related:** incident command, communication, P1, bridge

### RCA (Root Cause Analysis)
**Meaning:** The analytical process of determining the fundamental reason an incident occurred, often documented in a post-mortem.
**Usage:** "The RCA concluded that the router misconfiguration caused the cascade."
**Related:** post-mortem, root cause, findings, action items

### Action Item
**Meaning:** A concrete task assigned from a post-mortem to prevent recurrence of the same incident. Action items should be specific measurable and time-bound.
**Usage:** "Add a health check for the upstream service as an action item in the post-mortem."
**Related:** post-mortem, RCA, preventive, ticket

### Recovery Time Objective (RTO)
**Meaning:** The maximum acceptable time to restore services after a failure. An RTO of 2 hours means the system must be back online within 120 minutes.
**Usage:** "The RTO is 1 hour so the DR runbook must restore from backup in under 60 minutes."
**Related:** RPO downtime service level disaster recovery

### Recovery Point Objective (RPO)
**Meaning:** The maximum acceptable amount of data loss measured in time. An RPO of 1 hour means we can lose at most 1 hour of data.
**Usage:** "The RPO is 15 minutes so we replicate the database every quarter hour."
**Related:** RTO data loss backup frequency tolerance

### Single Point of Failure (SPOF)
**Meaning:** A component whose failure would cause the entire system to go down. SRE work often focuses on eliminating SPOFs.
**Usage:** "The single database master is a SPOF; we are adding a replica with automated failover."
**Related:** reliability architecture redundancy high availability

### Failover
**Meaning:** The automatic or manual switch to a standby component (secondary database standby host) when the primary fails.
**Usage:** "The database failover completed in 90 seconds meeting the RTO."
**Related:** standby SPOF RTO DR drill

### Active-Active Topology
**Meaning:** A deployment pattern where multiple instances serve traffic simultaneously and can take over if one fails. No active-passive switchover needed.
**Usage:** "We run the API in an active-active topology across two regions so a region outage does not interrupt service."
**Related:** redundancy region multi-region traffic manager

### Blast Radius
**Meaning:** The scope of impact when a component fails. Smaller blast radius is a design goal in resilient systems.
**Usage:** "The blast radius is limited to one AZ because the state is replicated across zones."
**Related:** AZ region SPOF resilience design

### Incident Metrics (MTTR MTBF MTTA)
**Meaning:** Mean Time to Respond (MTTR Mean Time to Acknowledge Mean Time to Recovery) and Mean Time Between Failures (MTBF) are common reliability metrics.
**Usage:** "Our MTTR for P1 incidents is under 30 minutes our MTBF is 45 days."
**Related:** reliability metrics incident management measurement

### Ticket Triage
**Meaning:** The process of reviewing an incoming incident ticket assigning severity and routing it to the right team or individual.
**Usage:** "The SRE on-call triaged the ticket within 5 minutes and assigned it to the database team."
**Related:** incident severity routing on-call

### Runbook Automation
**Meaning:** Automating the steps in a runbook so that routine incidents can be resolved without manual intervention.
**Usage:** "We automated the runbook step that drains the node before termination so the operator just confirms."
**Related:** automation CI/CD runbook incident response

### PagerDuty / On-Call Rotation
**Meaning:** A rotation schedule and alerting platform that ensures someone is always responsible for responding to incidents.
**Usage:** "The PagerDuty escalation chain pages the SRE lead then the platform team after 15 minutes."
**Related:** severity escalation on-call rotation

### Incident Command (IC)
**Meaning:** The single person responsible for overall management of the incident response. The IC does not necessarily solve the technical problem but ensures the process runs smoothly.
**Usage:** "The IC keeps the update cadence and protects the team from outside interference."
**Related:** severity incident command war room

### Post-Incident Review (PIR)
**Meaning:** A structured review after the incident is fully resolved focusing on process improvements rather than technical root cause alone.
**Usage:** "The PIR identified that the on-call rotation needed more overlap for better handoff."
**Related:** post-mortem process improvement handoff
