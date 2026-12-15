# Industrial & IoT

### PLC (programmable logic controller)
**Meaning:** An industrial controller executing deterministic control logic with hardened I/O and field communication interfaces. Its engineering model differs from a general-purpose embedded application board.
**Usage:** "Keep the interlock in the PLC so a gateway reboot cannot disable the local safety behavior."
**Related:** ladder logic, scan cycle, remote I/O

### Ladder logic
**Meaning:** A graphical control language organized like relay rungs, widely used for discrete industrial logic. Readability of power flow does not remove scan-order and state hazards.
**Usage:** "The ladder rung seals itself in, so the restart condition never becomes false."
**Related:** PLC, scan cycle, function block

### Function block
**Meaning:** A reusable industrial control element with inputs, outputs and retained behavior, such as timing or PID control. Instance state and execution order must be understood.
**Usage:** "The timer function block retains state across scans, so resetting the input alone does not restart the sequence."
**Related:** ladder logic, PLC, retained variable

### Scan cycle
**Meaning:** The repeated read-input, execute-logic, update-output sequence and associated communication work. Worst-case cycle duration affects control response and interlock timing.
**Usage:** "The added protocol mapping stretched the scan cycle past the motion logic's assumption."
**Related:** PLC, deterministic control, watchdog

### Retentive variable
**Meaning:** Controller state preserved across restart or power transition as part of process behavior. Retaining stale state can be as dangerous as losing it.
**Usage:** "The retentive step counter resumes mid-cycle after maintenance left the actuator in a different position."
**Related:** cold restart, warm restart, PLC

### Remote I/O
**Meaning:** Distributed input/output terminals connected to a controller over a field network rather than local backplane wiring. Communication health becomes part of the I/O correctness story.
**Usage:** "The remote I/O drops offline and leaves the last outputs active until the timeout policy runs."
**Related:** fieldbus, failsafe output, PLC

### Fieldbus
**Meaning:** An industrial network linking controllers, instruments and actuators, usually with defined timing, diagnostics and device behavior. Wiring alone does not define interoperability.
**Usage:** "The fieldbus link is up, but cyclic process data and acyclic diagnostics use different configuration paths."
**Related:** PROFIBUS, Modbus, process data

### Modbus
**Meaning:** A simple request/response industrial protocol exposing addressed registers and coils over serial or network transports. It supplies framing and access semantics, not automatic security or object meaning.
**Usage:** "The register map says the value is a 32-bit float spanning two Modbus registers, so byte and word order matter."
**Related:** Modbus RTU, Modbus TCP, register map

### Modbus RTU
**Meaning:** Modbus over serial with binary frames, link timing and message integrity checking, often on shared multidrop wiring. Silent intervals can be part of frame delimiting.
**Usage:** "The Modbus RTU parser splits frames because the receiver timeout is shorter than the bus turnaround gap."
**Related:** RS-485, Modbus, slave address

### Modbus TCP
**Meaning:** Modbus carried over TCP with network transaction handling rather than serial frame timing. TCP delivery does not make the application protocol authenticated or encrypted.
**Usage:** "Modbus TCP reaches the device through the gateway, but anyone on that segment can still write coils."
**Related:** Modbus, unit identifier, TCP retransmission

### Register map
**Meaning:** The authoritative mapping of addresses to data types, scaling, access and behavior in a device protocol. Off-by-one conventions and multi-register encoding are recurring integration faults.
**Usage:** "The client addresses register zero as documented while the server expects the protocol offset from one."
**Related:** Modbus, endianness, scaling

### Coil / discrete input / holding register
**Meaning:** Distinct Modbus-style data objects with different read/write and process semantics. Treating all values as generic registers loses access rules and meaning.
**Usage:** "Discrete inputs report field state, but writing the output requires the coil map rather than the input table."
**Related:** register map, Modbus, access rights

### Endianness / word swap
**Meaning:** Byte and register ordering used to encode multi-byte values on industrial links. Numeric plausibility does not prove the interpretation is correct across all values.
**Usage:** "The value looks sane near zero, but a word swap becomes obvious when the upper register changes."
**Related:** register map, scaling, interoperability

### Scaling / engineering units
**Meaning:** Converting raw transmitted counts into physical values using defined scale, offset and units. Correct transport with wrong scaling is still a control hazard.
**Usage:** "The raw value is right; the dashboard multiplies it by the wrong scaling and commands the wrong setpoint."
**Related:** register map, fixed point, engineering units

### Exception response
**Meaning:** A protocol-level rejection indicating why a request was not fulfilled, distinct from timeout or transport loss. Clients must handle it explicitly.
**Usage:** "The device answers with an illegal-address exception, but the gateway reports it as a dead node."
**Related:** Modbus, timeout, diagnostics

### OPC-UA (Open Platform Communications Unified Architecture)
**Meaning:** An industrial interoperability framework with an information model, typed data, services, sessions and security, not just a tag-transport protocol. Namespace and modeling decisions affect integration.
**Usage:** "The tags are reachable through OPC-UA, but their node semantics and units are not modeled consistently."
**Related:** address space, namespace, subscription

### Address space / node ID
**Meaning:** OPC-UA's modeled inventory of objects and the identifiers clients use to find and interpret them. Stable identifiers matter independently of display names.
**Usage:** "The display path stayed the same while the node ID changed, breaking every stored subscription."
**Related:** OPC-UA, namespace, information model

### Namespace
**Meaning:** A scoping mechanism preventing identifiers from different information models or vendors from being confused. Indices can be less stable than the underlying URI-based meaning.
**Usage:** "The client stored namespace indices that changed after another model was added to the server."
**Related:** node ID, information model, OPC-UA

### Subscription / monitored item
**Meaning:** Server-side mechanisms reporting changes or sampled values to clients without constant naive polling. Sampling, queueing and publishing intervals are separate tuning choices.
**Usage:** "The monitored item samples faster than the subscription publishes, so intermediate transitions are queued or lost."
**Related:** OPC-UA, deadband, sampling interval

### Deadband
**Meaning:** A change threshold filtering reported process values so insignificant variation does not create traffic or events. It can hide real small trends if set carelessly.
**Usage:** "The absolute deadband filters out the very drift condition the historian was meant to reveal."
**Related:** subscription, sampling, telemetry

### SCADA (supervisory control and data acquisition)
**Meaning:** Supervisory systems acquiring process data, presenting status and issuing control across distributed industrial assets. It is not simply a dashboard over sensors.
**Usage:** "The SCADA screen is stale while the PLC is healthy, so investigate the acquisition path before the process."
**Related:** HMI, historian, supervisory control

### HMI (human-machine interface)
**Meaning:** The operator-facing presentation and control interface for machinery or processes. Display state may be delayed, cached or disconnected from actual controller state.
**Usage:** "The HMI shows the old mode because its cached tag stopped updating, not because the PLC changed logic."
**Related:** SCADA, alarm, tag

### Historian
**Meaning:** Time-series collection optimized for operational process history, compression and retrieval. It preserves operating evidence beyond live screens and short device logs.
**Usage:** "Use the historian to compare the scan-time trend before and after the firmware rollout."
**Related:** SCADA, telemetry, data quality

### Alarm / event / alert
**Meaning:** Process conditions and occurrences represented with acknowledgement, state and timing semantics rather than mere text messages. Alarm floods can conceal the initiating condition.
**Usage:** "The first alarm identifies the power dip; the hundreds after it are downstream communication events."
**Related:** alarm flood, acknowledgement, SCADA

### Alarm flood
**Meaning:** A burst of secondary alarms that obscures root-cause visibility and overloads operators or pipelines. Suppression and correlation need deliberate design.
**Usage:** "One failed gateway created an alarm flood from every downstream tag at once."
**Related:** alarm, root cause, storm suppression

### Interlock
**Meaning:** A condition-based prevention of unsafe or invalid action, ideally independent of a single software display or gateway. Bypassing it must be controlled and visible.
**Usage:** "The cloud command should not override the local interlock that prevents motion with the guard open."
**Related:** failsafe, safety PLC, permissive

### Permissive
**Meaning:** A condition that must be satisfied before an operation may start or continue, distinct from the initiating command itself. It is part of the control contract.
**Usage:** "The start command is valid, but the pressure permissive is still false."
**Related:** interlock, state machine, PLC

### Safety PLC
**Meaning:** A controller and engineering environment designed for specified safety functions and integrity requirements, not merely a standard PLC labeled critical. Its communications and diagnostics follow that lifecycle.
**Usage:** "Move the emergency-stop chain into the safety PLC instead of relying on an ordinary telemetry task."
**Related:** interlock, SIL, fail-safe

### SIL (safety integrity level)
**Meaning:** A classification of required risk-reduction performance for safety functions, tied to systematic and random failure controls. It is not a generic firmware quality score.
**Usage:** "The communication gateway may assist diagnostics, but the SIL-rated function cannot depend on it alone."
**Related:** safety PLC, proof test, fail-safe

### ICS/OT (industrial control/operational technology)
**Meaning:** Systems operating physical processes, where availability, determinism, safety and maintenance windows shape security and update practice. Office IT assumptions often do not transfer directly.
**Usage:** "The OT rollout waits for a maintenance window because an unplanned reboot can stop the line."
**Related:** SCADA, PLC, segmentation

### Purdue model / network segmentation
**Meaning:** Layered separation of enterprise, supervisory and control zones with controlled crossings, used to reduce exposure and contain failures. A flat network with passwords is not equivalent segmentation.
**Usage:** "Put the update relay at the zone boundary instead of letting every PLC reach the internet directly."
**Related:** OT, DMZ, gateway

### Gateway / protocol translator
**Meaning:** An edge component connecting different protocols, models or networks while mapping identity, timing and failure semantics. Transparent forwarding and semantic translation are not the same.
**Usage:** "The gateway translates Modbus values to telemetry but drops the exception that explains bad quality."
**Related:** edge gateway, data quality, protocol mapping

### Edge device / edge gateway
**Meaning:** Compute near equipment performing local acquisition, buffering, control or protocol adaptation under intermittent upstream connectivity. It must have an autonomous failure policy.
**Usage:** "The edge gateway keeps local control running and spools telemetry until the uplink recovers."
**Related:** store and forward, gateway, fleet

### Digital twin / device shadow
**Meaning:** A representation of desired and reported device state used to reason about or synchronize physical assets. It can diverge from reality, especially across offline intervals.
**Usage:** "The device shadow says the valve closed, but reported state is too old to prove the actuator moved."
**Related:** desired/reported state, telemetry, freshness

### Desired vs reported state
**Meaning:** Desired state expresses intent; reported state is evidence from the device about its actual applied condition. Treating desired as achieved hides communication and execution failures.
**Usage:** "Keep the desired interval separate from the reported interval so configuration failures remain visible."
**Related:** device shadow, acknowledgement, eventual consistency

### Device twin versioning
**Meaning:** Ordering and conflict metadata for representation updates so stale writers cannot silently overwrite newer intent or reports. Version checks need transport and persistence discipline.
**Usage:** "The reconnecting device applies an old desired-state version after the operator already changed it."
**Related:** device shadow, anti-replay, state synchronization

### Telemetry
**Meaning:** Operational measurements and events emitted for observation, distinct from commands and configuration state. Volume, timeliness and quality flags determine usefulness.
**Usage:** "The telemetry contains the last known value but lacks the quality flag that says the sensor is offline."
**Related:** data quality, historian, device shadow

### Data quality / stale data
**Meaning:** Metadata conveying whether a value is valid, substituted, old or otherwise trustworthy, rather than relying on numeric plausibility. Last-known values can look healthy indefinitely.
**Usage:** "Mark the sample bad quality at timeout instead of repeating the last valid reading forever."
**Related:** telemetry, timeout, heartbeat

### Heartbeat / keepalive
**Meaning:** Periodic liveness evidence used to detect failed peers or sessions, separate from proof that application data is fresh and correct. A process can heartbeat while control is stuck.
**Usage:** "The heartbeat is alive because the comms task runs, but the acquisition task stopped minutes ago."
**Related:** watchdog, timeout, health check

### Command acknowledgement
**Meaning:** Explicit evidence that a command was received, accepted, applied or completed according to defined semantics. Transport delivery alone is not execution acknowledgement.
**Usage:** "The broker accepted the command, but the device never acknowledged applying it to the actuator."
**Related:** desired state, idempotency, timeout

### Idempotent command
**Meaning:** An operation whose repeated application has the intended same effect, essential when retries follow uncertain completion. Not every physical action is naturally idempotent.
**Usage:** "Retrying the dispense command twice gives two cycles unless the request carries an idempotency key."
**Related:** at-least-once delivery, acknowledgement, deduplication

### QoS / delivery semantics
**Meaning:** Transport guarantees shaping duplicates, loss and retries, often described as at-most-once, at-least-once or effectively-once at a layer. End-to-end control semantics still need application design.
**Usage:** "At-least-once delivery explains the duplicate update command, so the bootloader path must be idempotent."
**Related:** idempotent command, MQTT, acknowledgement

### MQTT (message queuing telemetry transport)
**Meaning:** A publish/subscribe messaging protocol commonly used for device telemetry and commands, typically through a broker. Topic access and retained or queued state are part of system behavior.
**Usage:** "The command topic is retained, so a reconnecting device executes an obsolete request."
**Related:** retained message, QoS, pub/sub

### Retained message / last will
**Meaning:** Broker behaviors that preserve a latest topic value or publish liveness loss on disconnect, which can leave stale intent or false presence if misunderstood. Neither proves present actuator state.
**Usage:** "Clear the retained command after acknowledgment and treat the last will as connectivity evidence only."
**Related:** MQTT, heartbeat, desired state

### Device provisioning
**Meaning:** Establishing identity, credentials, configuration and ownership so a device can join service securely and be managed. Connectivity setup alone is incomplete provisioning.
**Usage:** "Provisioning fails because the device has network access but no unique identity accepted by the enrollment service."
**Related:** zero-touch provisioning, identity, bootstrap

### Zero-touch provisioning (ZTP)
**Meaning:** Automated enrollment from manufacturing or first-boot evidence without manual per-unit configuration. Trust in the bootstrap path replaces, rather than removes, operator checks.
**Usage:** "Zero-touch provisioning claims the device to the wrong tenant if the manufacturing record is ambiguous."
**Related:** device provisioning, claim, bootstrap identity

### Device identity / birth certificate
**Meaning:** The stable authenticated basis for recognizing a unit, often anchored in protected credentials established before field use. A configurable display name is not an identity root.
**Usage:** "The hostname changed after reset, but the birth certificate still proves it is the same provisioned device."
**Related:** secure provisioning, device certificate, attestation

### Device attestation
**Meaning:** Presenting verifiable evidence of device identity and often software or configuration state for an external appraisal decision. It is more than sending self-declared version strings.
**Usage:** "Attestation fails because the reported measurements match no approved release, though the device still connects."
**Related:** attestation key, measured boot, verifier

### Fleet management
**Meaning:** Operating device populations through inventory, grouping, configuration, deployment, monitoring and retirement controls. A successful one-unit update is not yet a fleet-safe process.
**Usage:** "Fleet management blocks the campaign when the canary group's reset rate rises."
**Related:** rollout, cohort, inventory

### Cohort / canary deployment
**Meaning:** Selecting a bounded representative group for staged exposure before broad rollout, with explicit health gates. Random distribution alone may miss hardware or regional variants.
**Usage:** "The canary cohort omitted the legacy power board, so the fleet rollout reached an untested configuration."
**Related:** staged rollout, fleet management, health gate

### Staged rollout / campaign
**Meaning:** A controlled update plan with targeting, pacing, verification, pause and abort behavior across device populations. It needs policy beyond uploading one artifact.
**Usage:** "Pause the campaign automatically when post-update heartbeat loss exceeds the rollout threshold."
**Related:** canary deployment, OTA, health gate

### Inventory / asset identity
**Meaning:** The managed record of devices, variants, ownership and lifecycle state used to target and interpret operations. Duplicate or mutable identities make fleet actions unsafe.
**Usage:** "A replacement board reuses the old asset identity, so inventory attributes no longer match the hardware."
**Related:** fleet management, device identity, commissioning

### Commissioning / decommissioning
**Meaning:** Controlled entry into and removal from operational service, including credentials, ownership, configuration and access cleanup. Factory reset alone does not prove decommissioning.
**Usage:** "Decommissioning revokes the device identity so the removed unit cannot rejoin with stale credentials."
**Related:** provisioning, key revocation, lifecycle

### Bootstrap / claim / ownership transfer
**Meaning:** Initial trust establishment followed by assignment to the intended managing organization or account, with protection against interception during the transition. Possession of network access is not proof of ownership.
**Usage:** "The claim window stays open after installation, letting a later device attempt bind to the wrong owner."
**Related:** zero-touch provisioning, identity, onboarding

### Configuration drift
**Meaning:** Divergence between intended managed configuration and actual device state caused by local edits, partial updates or stale control records. Reported compliance needs evidence.
**Usage:** "The campaign succeeded, but configuration drift remains because two offline units never acknowledged the change."
**Related:** desired state, fleet management, reconciliation

### Store-and-forward spool
**Meaning:** Durable local buffering of records during outages for ordered later delivery with retention and duplicate policy. Unlimited buffering is impossible on finite embedded storage.
**Usage:** "The spool fills during the outage and silently drops the oldest fault evidence unless its policy is explicit."
**Related:** edge gateway, telemetry, backpressure

### Backpressure
**Meaning:** Propagating capacity limits upstream so producers slow, block or drop by policy instead of failing unpredictably. Connectivity recovery can otherwise trigger a destructive burst.
**Usage:** "When the fleet reconnects, apply backpressure before every spool floods the broker at once."
**Related:** store and forward, queue, rate limiting

### Device health / health gate
**Meaning:** Explicit evidence-based criteria for judging fleet or rollout safety, using behavior after an action rather than download success alone. Weak gates turn failures into broad incidents.
**Usage:** "The health gate requires stable heartbeat and application self-test, not just a signed image report."
**Related:** staged rollout, rollback, heartbeat
