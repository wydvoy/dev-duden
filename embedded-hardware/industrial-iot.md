# Industrial & IoT

### PLC (programmable logic controller)
**Meaning:** An industrial controller executing deterministic control logic with hardened I/O and field communication interfaces. Its engineering model differs from a general-purpose embedded application board.
**Usage:** "Keep the interlock in the PLC so a gateway reboot cannot disable the local safety behavior."
**Related:** ladder logic, scan cycle, remote I/O
**Plain:** A rugged industrial computer that runs control logic in a predictable way, with tough connections for sensors and machines and built-in factory network links. It's designed and programmed differently from a typical small circuit board.
**Simple:** A sturdy box beside a conveyor belt stops the belt whenever a package jams, every single time, even in dust and heat.

### Ladder logic
**Meaning:** A graphical control language organized like relay rungs, widely used for discrete industrial logic. Readability of power flow does not remove scan-order and state hazards.
**Usage:** "The ladder rung seals itself in, so the restart condition never becomes false."
**Related:** PLC, scan cycle, function block
**Plain:** A picture-based way to program factory controllers, drawn like rows (rungs) of electrical switches feeding outputs. Easy-to-follow drawings can still hide problems caused by the order rows run in and remembered states.
**Simple:** A drawing shows: if the door switch is closed and the start button is pressed, then the motor light turns on.

### Function block
**Meaning:** A reusable industrial control element with inputs, outputs and retained behavior, such as timing or PID control. Instance state and execution order must be understood.
**Usage:** "The timer function block retains state across scans, so resetting the input alone does not restart the sequence."
**Related:** ladder logic, PLC, retained variable
**Plain:** A reusable building block for factory control, such as a timer, with inputs, outputs and its own remembered state. Each copy keeps its own memory, and the order blocks run in matters.
**Simple:** A kitchen timer keeps counting after you set it; just pressing a different button doesn't restart it.

### Scan cycle
**Meaning:** The repeated read-input, execute-logic, update-output sequence and associated communication work. Worst-case cycle duration affects control response and interlock timing.
**Usage:** "The added protocol mapping stretched the scan cycle past the motion logic's assumption."
**Related:** PLC, deterministic control, watchdog
**Plain:** A factory controller repeatedly reads all inputs, runs its logic, then updates all outputs, plus communication work. The longest one round can take limits how fast it reacts and how its safety checks are timed.
**Simple:** A guard walks the same loop: check doors, write notes, flip lights. A longer loop means noticing an open door later.

### Retentive variable
**Meaning:** Controller state preserved across restart or power transition as part of process behavior. Retaining stale state can be as dangerous as losing it.
**Usage:** "The retentive step counter resumes mid-cycle after maintenance left the actuator in a different position."
**Related:** cold restart, warm restart, PLC
**Plain:** A value a factory controller keeps through restarts or power loss as part of how the process continues. Keeping an outdated value can be as dangerous as losing it.
**Simple:** A washing machine remembers it was mid-rinse before a power cut, but someone emptied it meanwhile, so it rinses an empty drum.

### Remote I/O
**Meaning:** Distributed input/output terminals connected to a controller over a field network rather than local backplane wiring. Communication health becomes part of the I/O correctness story.
**Usage:** "The remote I/O drops offline and leaves the last outputs active until the timeout policy runs."
**Related:** fieldbus, failsafe output, PLC
**Plain:** Input and output connection boxes placed out near machines and linked to the controller over a network instead of direct wiring. Whether that network link is healthy becomes part of whether the inputs and outputs are right.
**Simple:** A garage switch controls the house lights through a long cable. Cut the cable, and the lights stay stuck as they were.

### Fieldbus
**Meaning:** An industrial network linking controllers, instruments and actuators, usually with defined timing, diagnostics and device behavior. Wiring alone does not define interoperability.
**Usage:** "The fieldbus link is up, but cyclic process data and acyclic diagnostics use different configuration paths."
**Related:** PROFIBUS, Modbus, process data
**Plain:** A factory network connecting controllers, sensors and motors, usually with set timing, health reporting and defined device behavior. Sharing the same cable doesn't mean devices understand each other.
**Simple:** Machines on a factory line share one cable and take turns reporting, like players passing a talking stick around a circle.

### Modbus
**Meaning:** A simple request/response industrial protocol exposing addressed registers and coils over serial or network transports. It supplies framing and access semantics, not automatic security or object meaning.
**Usage:** "The register map says the value is a 32-bit float spanning two Modbus registers, so byte and word order matter."
**Related:** Modbus RTU, Modbus TCP, register map
**Plain:** A simple factory communication method where one side asks and the other answers, reading or writing numbered storage spots. It defines message format and access, but adds no security and no meaning for the numbers.
**Simple:** You ask a vending machine what's in slot 12, and it answers 'three sodas' without ever checking who's asking.

### Modbus RTU
**Meaning:** Modbus over serial with binary frames, link timing and message integrity checking, often on shared multidrop wiring. Silent intervals can be part of frame delimiting.
**Usage:** "The Modbus RTU parser splits frames because the receiver timeout is shorter than the bus turnaround gap."
**Related:** RS-485, Modbus, slave address
**Plain:** Modbus sent over a serial cable (data sent one bit after another), often with many devices sharing one wire, plus error checks. Short silent gaps on the wire can mark where one message ends.
**Simple:** On a walkie-talkie channel, everyone knows a message is over when the speaker goes quiet for a moment.

### Modbus TCP
**Meaning:** Modbus carried over TCP with network transaction handling rather than serial frame timing. TCP delivery does not make the application protocol authenticated or encrypted.
**Usage:** "Modbus TCP reaches the device through the gateway, but anyone on that segment can still write coils."
**Related:** Modbus, unit identifier, TCP retransmission
**Plain:** Modbus sent over a regular computer network instead of a serial cable, using network connections rather than timing gaps to separate messages. Using the network doesn't add passwords or encryption.
**Simple:** Moving a shop's intercom onto the office network means anyone on that network can still press its buttons.

### Register map
**Meaning:** The authoritative mapping of addresses to data types, scaling, access and behavior in a device protocol. Off-by-one conventions and multi-register encoding are recurring integration faults.
**Usage:** "The client addresses register zero as documented while the server expects the protocol offset from one."
**Related:** Modbus, endianness, scaling
**Plain:** The official chart of each numbered storage spot in a device: its kind of value, how to scale it, and whether it can be written. Counting from 0 versus 1, and values spanning several spots, often cause mistakes.
**Simple:** A hotel list says the pool key is number 5. If your own list starts counting at zero, you grab the wrong key.

### Coil / discrete input / holding register
**Meaning:** Distinct Modbus-style data objects with different read/write and process semantics. Treating all values as generic registers loses access rules and meaning.
**Usage:** "Discrete inputs report field state, but writing the output requires the coil map rather than the input table."
**Related:** register map, Modbus, access rights
**Plain:** Different kinds of Modbus data: coils are on/off outputs you can set, discrete inputs are on/off readings, and holding registers are numbers you can read and write. Treating them all alike loses who can change what.
**Simple:** A car dashboard has a headlight switch you flip, a door-open light you only watch, and a radio station number you can change.

### Endianness / word swap
**Meaning:** Byte and register ordering used to encode multi-byte values on industrial links. Numeric plausibility does not prove the interpretation is correct across all values.
**Usage:** "The value looks sane near zero, but a word swap becomes obvious when the upper register changes."
**Related:** register map, scaling, interoperability
**Plain:** The order in which the pieces of a multi-part number are sent. Getting the order wrong can still produce believable numbers sometimes, so a sensible-looking value doesn't prove it was read correctly.
**Simple:** Someone writes the date 03/04. You read March fourth, they meant April third, and both look perfectly normal.

### Scaling / engineering units
**Meaning:** Converting raw transmitted counts into physical values using defined scale, offset and units. Correct transport with wrong scaling is still a control hazard.
**Usage:** "The raw value is right; the dashboard multiplies it by the wrong scaling and commands the wrong setpoint."
**Related:** register map, fixed point, engineering units
**Plain:** Turning raw numbers sent by a device into real measurements, like degrees or liters, using a set multiplier, offset and unit. Data delivered perfectly but scaled wrong can still make machines act dangerously.
**Simple:** A recipe says 2, meaning cups, but you read tablespoons. The number arrived fine, yet the cake fails.

### Exception response
**Meaning:** A protocol-level rejection indicating why a request was not fulfilled, distinct from timeout or transport loss. Clients must handle it explicitly.
**Usage:** "The device answers with an illegal-address exception, but the gateway reports it as a dead node."
**Related:** Modbus, timeout, diagnostics
**Plain:** A reply from a device saying it refused a request and why, which is different from getting no reply at all. Software asking the device must handle this reply on purpose.
**Simple:** You order pizza and hear 'we're out of that topping,' which is very different from nobody picking up the phone.

### OPC-UA (Open Platform Communications Unified Architecture)
**Meaning:** An industrial interoperability framework with an information model, typed data, services, sessions and security, not just a tag-transport protocol. Namespace and modeling decisions affect integration.
**Usage:** "The tags are reachable through OPC-UA, but their node semantics and units are not modeled consistently."
**Related:** address space, namespace, subscription
**Plain:** A framework for factory machines to share data, including typed values, a model of what each value means, services, sessions and security, not just a way to move named values. How data is modeled affects connecting systems.
**Simple:** A shared factory catalog lists every machine, what each reading means, its units and who may see it, not just raw numbers.

### Address space / node ID
**Meaning:** OPC-UA's modeled inventory of objects and the identifiers clients use to find and interpret them. Stable identifiers matter independently of display names.
**Usage:** "The display path stayed the same while the node ID changed, breaking every stored subscription."
**Related:** OPC-UA, namespace, information model
**Plain:** In OPC-UA, the organized catalog of everything a server offers, plus the identifiers clients use to find each item. Clients rely on those identifiers staying the same, whatever an item's displayed name is.
**Simple:** You rename a friend in your contacts but keep their number, and calls still connect. If their number changes, your calls fail.

### Namespace
**Meaning:** A scoping mechanism preventing identifiers from different information models or vendors from being confused. Indices can be less stable than the underlying URI-based meaning.
**Usage:** "The client stored namespace indices that changed after another model was added to the server."
**Related:** node ID, information model, OPC-UA
**Plain:** A way of grouping names so identical names from different vendors or models don't get mixed up. The short index numbers for groups can change, while the full group name keeps the real meaning.
**Simple:** Two schools each have a student named Sam. Saying 'Sam from Oak School' keeps them apart, even if school list numbers change.

### Subscription / monitored item
**Meaning:** Server-side mechanisms reporting changes or sampled values to clients without constant naive polling. Sampling, queueing and publishing intervals are separate tuning choices.
**Usage:** "The monitored item samples faster than the subscription publishes, so intermediate transitions are queued or lost."
**Related:** OPC-UA, deadband, sampling interval
**Plain:** A server watches chosen values and sends clients updates when they change, so clients don't keep asking. How often it checks, how many changes it holds and how often it sends are separate settings.
**Simple:** A weather app checks the temperature every minute but only messages you every ten minutes, so some changes in between get skipped.

### Deadband
**Meaning:** A change threshold filtering reported process values so insignificant variation does not create traffic or events. It can hide real small trends if set carelessly.
**Usage:** "The absolute deadband filters out the very drift condition the historian was meant to reveal."
**Related:** subscription, sampling, telemetry
**Plain:** A threshold that ignores small changes in a measured value, so only meaningful changes get reported. Set carelessly, it can hide slow, small changes that actually matter.
**Simple:** A scale only updates when your weight changes by a whole kilogram, so you never notice gaining a little each week.

### SCADA (supervisory control and data acquisition)
**Meaning:** Supervisory systems acquiring process data, presenting status and issuing control across distributed industrial assets. It is not simply a dashboard over sensors.
**Usage:** "The SCADA screen is stale while the PLC is healthy, so investigate the acquisition path before the process."
**Related:** HMI, historian, supervisory control
**Plain:** Supervisory software that collects data from spread-out industrial equipment, shows its status and sends control commands. It does more than display sensor readings.
**Simple:** A control room watches pumps across a whole city, sees which are running, and can switch one off from the screen.

### HMI (human-machine interface)
**Meaning:** The operator-facing presentation and control interface for machinery or processes. Display state may be delayed, cached or disconnected from actual controller state.
**Usage:** "The HMI shows the old mode because its cached tag stopped updating, not because the PLC changed logic."
**Related:** SCADA, alarm, tag
**Plain:** The screen and controls operators use to watch and run a machine or process. What it shows can be delayed, outdated or cut off from what the controller is actually doing.
**Simple:** A coffee machine's screen still says 'brewing' because it froze, though the cup finished minutes ago.

### Historian
**Meaning:** Time-series collection optimized for operational process history, compression and retrieval. It preserves operating evidence beyond live screens and short device logs.
**Usage:** "Use the historian to compare the scan-time trend before and after the firmware rollout."
**Related:** SCADA, telemetry, data quality
**Plain:** A storage system that records factory measurements over time, compressed to save space and easy to look up later. It keeps a long record beyond what live screens and short device logs show.
**Simple:** A fitness app keeps a year of your daily steps, so you can compare this month with last summer.

### Alarm / event / alert
**Meaning:** Process conditions and occurrences represented with acknowledgement, state and timing semantics rather than mere text messages. Alarm floods can conceal the initiating condition.
**Usage:** "The first alarm identifies the power dip; the hundreds after it are downstream communication events."
**Related:** alarm flood, acknowledgement, SCADA
**Plain:** Process conditions and happenings tracked with states, timing and whether someone acknowledged them, not just as text messages. When many alarms pour in, the first cause can get buried.
**Simple:** A car's warning light stays lit until you acknowledge it. If ten lights flash at once, finding the first problem gets hard.

### Alarm flood
**Meaning:** A burst of secondary alarms that obscures root-cause visibility and overloads operators or pipelines. Suppression and correlation need deliberate design.
**Usage:** "One failed gateway created an alarm flood from every downstream tag at once."
**Related:** alarm, root cause, storm suppression
**Plain:** A burst of follow-on alarms, all set off by one problem, that buries the original cause and overwhelms operators or systems. Hiding or grouping related alarms has to be designed on purpose.
**Simple:** The power blinks and every device in the house beeps at once, so you can't tell what started it.

### Interlock
**Meaning:** A condition-based prevention of unsafe or invalid action, ideally independent of a single software display or gateway. Bypassing it must be controlled and visible.
**Usage:** "The cloud command should not override the local interlock that prevents motion with the guard open."
**Related:** failsafe, safety PLC, permissive
**Plain:** A condition that blocks an unsafe or invalid action, ideally working on its own regardless of any one screen or network box. Switching it off must be controlled and clearly visible.
**Simple:** A microwave won't start while its door is open, no matter which button you press.

### Permissive
**Meaning:** A condition that must be satisfied before an operation may start or continue, distinct from the initiating command itself. It is part of the control contract.
**Usage:** "The start command is valid, but the pressure permissive is still false."
**Related:** interlock, state machine, PLC
**Plain:** A condition that must be true before an operation may start or keep going, separate from the command that starts it. It's part of the agreed rules for controlling the machine.
**Simple:** You press the start button, but the car won't start until your foot is on the brake.

### Safety PLC
**Meaning:** A controller and engineering environment designed for specified safety functions and integrity requirements, not merely a standard PLC labeled critical. Its communications and diagnostics follow that lifecycle.
**Usage:** "Move the emergency-stop chain into the safety PLC instead of relying on an ordinary telemetry task."
**Related:** interlock, SIL, fail-safe
**Plain:** A controller and its programming tools built for specific safety jobs that must meet set reliability requirements, not just a normal controller labeled critical. Its communication and self-checks follow that safety process.
**Simple:** An elevator's emergency brake runs on its own certified box, separate from the box that plays music and shows floors.

### SIL (safety integrity level)
**Meaning:** A classification of required risk-reduction performance for safety functions, tied to systematic and random failure controls. It is not a generic firmware quality score.
**Usage:** "The communication gateway may assist diagnostics, but the SIL-rated function cannot depend on it alone."
**Related:** safety PLC, proof test, fail-safe
**Plain:** A rating of how much a safety function must reduce risk, tied to controls against both design mistakes and random hardware failures. It's not a general quality score for software.
**Simple:** A fire sprinkler is rated for how reliably it must spray in a fire, while the lobby TV gets no such rating.

### ICS/OT (industrial control/operational technology)
**Meaning:** Systems operating physical processes, where availability, determinism, safety and maintenance windows shape security and update practice. Office IT assumptions often do not transfer directly.
**Usage:** "The OT rollout waits for a maintenance window because an unplanned reboot can stop the line."
**Related:** SCADA, PLC, segmentation
**Plain:** Computer systems that run physical processes, like factories or power plants. Staying up, acting predictably, safety and scheduled maintenance times shape how they're secured and updated, so office computer habits often don't fit.
**Simple:** A bakery's oven controller waits for Sunday closing to update, because restarting mid-batch would ruin the bread.

### Purdue model / network segmentation
**Meaning:** Layered separation of enterprise, supervisory and control zones with controlled crossings, used to reduce exposure and contain failures. A flat network with passwords is not equivalent segmentation.
**Usage:** "Put the update relay at the zone boundary instead of letting every PLC reach the internet directly."
**Related:** OT, DMZ, gateway
**Plain:** Splitting a network into layered zones, such as office, supervision and machine control, with controlled crossing points between them to limit exposure and contain failures. One flat network with passwords isn't the same.
**Simple:** A hospital lets visitors into the lobby, staff into wards, and only surgeons into the operating room, with each door checked.

### Gateway / protocol translator
**Meaning:** An edge component connecting different protocols, models or networks while mapping identity, timing and failure semantics. Transparent forwarding and semantic translation are not the same.
**Usage:** "The gateway translates Modbus values to telemetry but drops the exception that explains bad quality."
**Related:** edge gateway, data quality, protocol mapping
**Plain:** A device at the edge that connects different networks or communication methods, translating meaning, timing and failures between them. Simply passing messages along is not the same as translating what they mean.
**Simple:** An interpreter passes on a waiter's 'sorry, that dish is sold out' to a tourist, not just the menu prices.

### Edge device / edge gateway
**Meaning:** Compute near equipment performing local acquisition, buffering, control or protocol adaptation under intermittent upstream connectivity. It must have an autonomous failure policy.
**Usage:** "The edge gateway keeps local control running and spools telemetry until the uplink recovers."
**Related:** store and forward, gateway, fleet
**Plain:** A computer placed near equipment that collects data, stores it temporarily, controls things or translates between communication methods, even when the internet link drops. It must have its own plan for being cut off.
**Simple:** A barn computer keeps the fans running and saves temperature readings while the internet is down, then sends them later.

### Digital twin / device shadow
**Meaning:** A representation of desired and reported device state used to reason about or synchronize physical assets. It can diverge from reality, especially across offline intervals.
**Usage:** "The device shadow says the valve closed, but reported state is too old to prove the actuator moved."
**Related:** desired/reported state, telemetry, freshness
**Plain:** A digital copy of a device's wanted and reported state, used to understand or keep in step with a physical machine. It can drift from reality, especially while the device is offline.
**Simple:** A smart-home app shows the garage door closed, but the door lost connection an hour ago, so nobody knows for sure.

### Desired vs reported state
**Meaning:** Desired state expresses intent; reported state is evidence from the device about its actual applied condition. Treating desired as achieved hides communication and execution failures.
**Usage:** "Keep the desired interval separate from the reported interval so configuration failures remain visible."
**Related:** device shadow, acknowledgement, eventual consistency
**Plain:** Desired state is what you asked a device to do; reported state is what the device says it actually did. Treating the request as done hides failed messages and failed actions.
**Simple:** You ask the thermostat for 21 degrees. The app shows both your request and the setting the thermostat says it really has.

### Device twin versioning
**Meaning:** Ordering and conflict metadata for representation updates so stale writers cannot silently overwrite newer intent or reports. Version checks need transport and persistence discipline.
**Usage:** "The reconnecting device applies an old desired-state version after the operator already changed it."
**Related:** device shadow, anti-replay, state synchronization
**Plain:** Version numbers attached to each update of a device's digital copy, so an outdated sender can't quietly overwrite newer instructions or reports. The checks only work if messages and storage handle versions carefully.
**Simple:** Two people edit a shared note. The edit based on an older copy gets rejected instead of erasing the newer one.

### Telemetry
**Meaning:** Operational measurements and events emitted for observation, distinct from commands and configuration state. Volume, timeliness and quality flags determine usefulness.
**Usage:** "The telemetry contains the last known value but lacks the quality flag that says the sensor is offline."
**Related:** data quality, historian, device shadow
**Plain:** Measurements and events a device sends out for others to watch, separate from commands and settings. Its usefulness depends on amount, timeliness and markers saying whether values can be trusted.
**Simple:** A car sends its speed and fuel level to the owner's phone every few minutes, just for watching, not controlling.

### Data quality / stale data
**Meaning:** Metadata conveying whether a value is valid, substituted, old or otherwise trustworthy, rather than relying on numeric plausibility. Last-known values can look healthy indefinitely.
**Usage:** "Mark the sample bad quality at timeout instead of repeating the last valid reading forever."
**Related:** telemetry, timeout, heartbeat
**Plain:** Extra information saying whether a value is valid, substituted, old or otherwise trustworthy, instead of trusting a number because it looks normal. A last-known value can look fine forever.
**Simple:** A weather app shows 20 degrees all day, but the sensor broke this morning, so the number is just stuck.

### Heartbeat / keepalive
**Meaning:** Periodic liveness evidence used to detect failed peers or sessions, separate from proof that application data is fresh and correct. A process can heartbeat while control is stuck.
**Usage:** "The heartbeat is alive because the comms task runs, but the acquisition task stopped minutes ago."
**Related:** watchdog, timeout, health check
**Plain:** Regular 'I'm alive' signals used to notice when another device or connection has failed. They don't prove the actual data is fresh or correct; a program can keep signaling while its real work is stuck.
**Simple:** A night guard waves at the camera every hour but stopped actually checking the doors hours ago.

### Command acknowledgement
**Meaning:** Explicit evidence that a command was received, accepted, applied or completed according to defined semantics. Transport delivery alone is not execution acknowledgement.
**Usage:** "The broker accepted the command, but the device never acknowledged applying it to the actuator."
**Related:** desired state, idempotency, timeout
**Plain:** Clear proof that a command was received, accepted, carried out or finished, by agreed meanings. A message being delivered doesn't mean the device actually acted on it.
**Simple:** The waiter took your order, but you only know dinner is coming when the kitchen confirms they're cooking it.

### Idempotent command
**Meaning:** An operation whose repeated application has the intended same effect, essential when retries follow uncertain completion. Not every physical action is naturally idempotent.
**Usage:** "Retrying the dispense command twice gives two cycles unless the request carries an idempotency key."
**Related:** at-least-once delivery, acknowledgement, deduplication
**Plain:** An operation that has the same intended effect whether it runs once or several times. This matters when retrying after not knowing whether the first try worked; many physical actions aren't naturally like this.
**Simple:** Pressing 'lights off' twice leaves the lights off. Pressing 'give one candy' twice gives two candies.

### QoS / delivery semantics
**Meaning:** Transport guarantees shaping duplicates, loss and retries, often described as at-most-once, at-least-once or effectively-once at a layer. End-to-end control semantics still need application design.
**Usage:** "At-least-once delivery explains the duplicate update command, so the bootloader path must be idempotent."
**Related:** idempotent command, MQTT, acknowledgement
**Plain:** Promises about how messages are delivered: at most once (may be lost), at least once (may repeat), or exactly once in effect. The control logic still needs its own plan for repeats and losses.
**Simple:** A courier promises your letter arrives at least once, so sometimes two copies land in your mailbox.

### MQTT (message queuing telemetry transport)
**Meaning:** A publish/subscribe messaging protocol commonly used for device telemetry and commands, typically through a broker. Topic access and retained or queued state are part of system behavior.
**Usage:** "The command topic is retained, so a reconnecting device executes an obsolete request."
**Related:** retained message, QoS, pub/sub
**Plain:** A messaging method where devices send messages to named topics through a central server (broker), and anyone subscribed to a topic receives them. Who may use topics and which messages the server keeps both affect behavior.
**Simple:** Devices post to a shared noticeboard under labels like 'kitchen temperature,' and anyone following that label sees each new post.

### Retained message / last will
**Meaning:** Broker behaviors that preserve a latest topic value or publish liveness loss on disconnect, which can leave stale intent or false presence if misunderstood. Neither proves present actuator state.
**Usage:** "Clear the retained command after acknowledgment and treat the last will as connectivity evidence only."
**Related:** MQTT, heartbeat, desired state
**Plain:** Two server features: keeping a topic's latest message for newcomers, and announcing a device's disconnection on its behalf. Misunderstood, they leave outdated commands or false online status; neither proves a machine's actual current state.
**Simple:** A noticeboard still shows last week's 'open the gate' note, so a newcomer reads it and opens the gate again.

### Device provisioning
**Meaning:** Establishing identity, credentials, configuration and ownership so a device can join service securely and be managed. Connectivity setup alone is incomplete provisioning.
**Usage:** "Provisioning fails because the device has network access but no unique identity accepted by the enrollment service."
**Related:** zero-touch provisioning, identity, bootstrap
**Plain:** Giving a device its identity, credentials, settings and owner so it can securely join a service and be managed. Just connecting it to a network is not enough.
**Simple:** A new employee gets a badge, a desk and a manager, not just a ticket into the building.

### Zero-touch provisioning (ZTP)
**Meaning:** Automated enrollment from manufacturing or first-boot evidence without manual per-unit configuration. Trust in the bootstrap path replaces, rather than removes, operator checks.
**Usage:** "Zero-touch provisioning claims the device to the wrong tenant if the manufacturing record is ambiguous."
**Related:** device provisioning, claim, bootstrap identity
**Plain:** Devices enroll themselves automatically using records from the factory or their first startup, without manual setup for each one. Trust moves to that automatic path rather than disappearing, so its records must be right.
**Simple:** A new work phone joins your company account just by turning on, because the store already registered it to your company.

### Device identity / birth certificate
**Meaning:** The stable authenticated basis for recognizing a unit, often anchored in protected credentials established before field use. A configurable display name is not an identity root.
**Usage:** "The hostname changed after reset, but the birth certificate still proves it is the same provisioned device."
**Related:** secure provisioning, device certificate, attestation
**Plain:** A lasting, checkable way to recognize one specific unit, often based on protected secrets set up before it ships. A name you can change in settings isn't a real identity.
**Simple:** You rename your bike 'Speedy', but its engraved serial number still proves it's the same bike.

### Device attestation
**Meaning:** Presenting verifiable evidence of device identity and often software or configuration state for an external appraisal decision. It is more than sending self-declared version strings.
**Usage:** "Attestation fails because the reported measurements match no approved release, though the device still connects."
**Related:** attestation key, measured boot, verifier
**Plain:** A device presents checkable proof of who it is, and often what software or settings it runs, so an outside service can judge it. This is more than a device simply claiming a version.
**Simple:** A traveler shows a passport the border officer can verify, not just a handwritten note saying where they're from.

### Fleet management
**Meaning:** Operating device populations through inventory, grouping, configuration, deployment, monitoring and retirement controls. A successful one-unit update is not yet a fleet-safe process.
**Usage:** "Fleet management blocks the campaign when the canary group's reset rate rises."
**Related:** rollout, cohort, inventory
**Plain:** Running large groups of devices by tracking, grouping, setting up, updating, monitoring and retiring them. Updating one device successfully doesn't make the process safe for the whole group.
**Simple:** A delivery company tracks every van, sends some for repairs, schedules oil changes and retires the oldest ones.

### Cohort / canary deployment
**Meaning:** Selecting a bounded representative group for staged exposure before broad rollout, with explicit health gates. Random distribution alone may miss hardware or regional variants.
**Usage:** "The canary cohort omitted the legacy power board, so the fleet rollout reached an untested configuration."
**Related:** staged rollout, fleet management, health gate
**Plain:** Giving an update first to a small, representative group of devices, with clear health checks before everyone else gets it. Picking devices at random may miss certain hardware or regions.
**Simple:** A school tries a new lunch menu on one class with kids from every grade before serving it to everyone.

### Staged rollout / campaign
**Meaning:** A controlled update plan with targeting, pacing, verification, pause and abort behavior across device populations. It needs policy beyond uploading one artifact.
**Usage:** "Pause the campaign automatically when post-update heartbeat loss exceeds the rollout threshold."
**Related:** canary deployment, OTA, health gate
**Plain:** A planned update across many devices with chosen targets, pacing, checks, and the ability to pause or stop. It needs rules beyond uploading a single update file.
**Simple:** A city swaps streetlight bulbs one neighborhood a week, pausing if the new bulbs start failing.

### Inventory / asset identity
**Meaning:** The managed record of devices, variants, ownership and lifecycle state used to target and interpret operations. Duplicate or mutable identities make fleet actions unsafe.
**Usage:** "A replacement board reuses the old asset identity, so inventory attributes no longer match the hardware."
**Related:** fleet management, device identity, commissioning
**Plain:** The managed record of each device, its model variant, owner and life stage, used to target and understand actions. Duplicate or changeable identities make group actions on devices unsafe.
**Simple:** A library gives each book copy its own number. When two copies share a number, returns get recorded against the wrong book.

### Commissioning / decommissioning
**Meaning:** Controlled entry into and removal from operational service, including credentials, ownership, configuration and access cleanup. Factory reset alone does not prove decommissioning.
**Usage:** "Decommissioning revokes the device identity so the removed unit cannot rejoin with stale credentials."
**Related:** provisioning, key revocation, lifecycle
**Plain:** Bringing a device into service and later removing it properly, including setting up or cleaning up credentials, ownership, settings and access. A factory reset alone doesn't prove it's been removed.
**Simple:** When an employee leaves, their badge is cancelled, not just their desk cleared, so they can't walk back in.

### Bootstrap / claim / ownership transfer
**Meaning:** Initial trust establishment followed by assignment to the intended managing organization or account, with protection against interception during the transition. Possession of network access is not proof of ownership.
**Usage:** "The claim window stays open after installation, letting a later device attempt bind to the wrong owner."
**Related:** zero-touch provisioning, identity, onboarding
**Plain:** First setting up trust in a new device, then assigning it to the right owner or organization, while protecting that handoff from being intercepted. Having network access doesn't prove someone owns the device.
**Simple:** A new smart lock lets its buyer register once, then refuses new owners, so a passerby can't claim it.

### Configuration drift
**Meaning:** Divergence between intended managed configuration and actual device state caused by local edits, partial updates or stale control records. Reported compliance needs evidence.
**Usage:** "The campaign succeeded, but configuration drift remains because two offline units never acknowledged the change."
**Related:** desired state, fleet management, reconciliation
**Plain:** A device's actual settings drift away from the intended settings because of local edits, partial updates or outdated records. Claims that devices match need proof.
**Simple:** Everyone got the memo to change the clocks, but two offices never confirmed, and their clocks still show the old time.

### Store-and-forward spool
**Meaning:** Durable local buffering of records during outages for ordered later delivery with retention and duplicate policy. Unlimited buffering is impossible on finite embedded storage.
**Usage:** "The spool fills during the outage and silently drops the oldest fault evidence unless its policy is explicit."
**Related:** edge gateway, telemetry, backpressure
**Plain:** Data that cannot be sent during a connection outage is saved on the device itself, then delivered in order once the link returns. Storage is limited, so rules decide how long records stay and how duplicates are handled.
**Simple:** A mailbox keeps letters while the post office is closed. When it fills up, someone must decide which old letters get thrown away.

### Backpressure
**Meaning:** Propagating capacity limits upstream so producers slow, block or drop by policy instead of failing unpredictably. Connectivity recovery can otherwise trigger a destructive burst.
**Usage:** "When the fleet reconnects, apply backpressure before every spool floods the broker at once."
**Related:** store and forward, queue, rate limiting
**Plain:** When a later step cannot keep up, it signals earlier steps to slow down, wait, or drop data by a set rule. This avoids sudden crashes, such as when many devices reconnect at once.
**Simple:** A café cashier tells the line to wait while the kitchen catches up, instead of taking orders the cooks can never finish.

### Device health / health gate
**Meaning:** Explicit evidence-based criteria for judging fleet or rollout safety, using behavior after an action rather than download success alone. Weak gates turn failures into broad incidents.
**Usage:** "The health gate requires stable heartbeat and application self-test, not just a signed image report."
**Related:** staged rollout, rollback, heartbeat
**Plain:** Clear, evidence-based checks that decide whether devices are working well after an action like an update. They look at how devices actually behave afterward, not only whether a download finished.
**Simple:** After a phone update, you check that calls and apps still work, not just that the download bar reached the end.

### 4-20 mA current loop (current loop signal)
**Meaning:** An analog industrial standard that sends a sensor value as a current between 4 and 20 mA. Current is unaffected by cable resistance over long distances, and a reading near 0 mA reveals a broken wire.
**Usage:** "It reads 0 mA, not 4, so the cable is broken and the tank isn't empty."
**Related:** PLC, Scaling / engineering units, current sensing, Remote I/O
**Plain:** Factory sensors send their value as a small current. If nothing at all arrives, the cable is broken.
**Simple:** A night watchman who radios "all quiet" every hour, so silence itself is an alarm.

### PROFINET / EtherNet/IP
**Meaning:** Two widespread industrial Ethernet protocols that connect PLCs with drives, robots and remote I/O. PROFINET is closely tied to the Siemens world and EtherNet/IP to Rockwell; the IP in the latter stands for Industrial Protocol.
**Usage:** "The robot has an EtherNet/IP option, but our PLC wants PROFINET, so we need a gateway."
**Related:** Fieldbus, PLC, EtherCAT, Gateway / protocol translator
**Plain:** Two rival ways for factory machines to talk over network cables. Devices need the same one, or a translator.
**Simple:** Two countries with the same roads but different traffic rules.

### IO-Link
**Meaning:** A standardized point-to-point link between a sensor or actuator and an IO-Link master, over ordinary unshielded cable. Besides the measured value it carries settings and diagnostics, so a replaced sensor can be configured automatically.
**Usage:** "With IO-Link the new sensor gets its settings from the master, just swap it."
**Related:** Remote I/O, Fieldbus, PLC, Device health / health gate
**Plain:** A smart connection for factory sensors. It also carries settings and health information, not only the reading.
**Simple:** A new phone that restores all your settings from the backup by itself.

### IP rating (ingress protection code)
**Meaning:** A two-digit code from IEC 60529 for how well an enclosure keeps out solids and water: IP67 means dust-tight and safe for temporary immersion. The digits are tests, not a ranking, so IP67 does not automatically cover water jets.
**Usage:** "It gets hosed down daily, so ask for IP69, not just IP67."
**Related:** conformal coating, Accelerated life test, Edge device / edge gateway
**Plain:** A code that tells you how well a device is protected against dust and water.
**Simple:** A watch label telling you whether it survives rain or a swim.

### industrial automation
**Meaning:** Running machines and processes with sensors, controllers, drives and software instead of manual operation. The electronics must tolerate noise, heat and long service lives, and safety functions are designed separately with their own rules.
**Usage:** "In industrial automation they'd rather use a proven PLC for fifteen years than the newest board."
**Related:** PLC tag (variable, data block), Industry 4.0 (IIoT), safety relay, digital and analog I/O module
**Plain:** Factories and plants where equipment is controlled automatically by electronics.
**Simple:** A bottling line fills, caps and labels by itself, while sensors check that each bottle is where it should be.

### Industry 4.0 (IIoT)
**Meaning:** The connection of factory machines to networks and software so their data can be used for monitoring, planning and maintenance. IIoT, the industrial Internet of Things, refers to the connected devices and gateways that make this possible.
**Usage:** "For the Industry 4.0 project we only need a gateway that reads the old PLC and publishes over MQTT."
**Related:** OEE (overall equipment effectiveness), predictive maintenance (condition monitoring), Sparkplug B, MES (manufacturing execution system)
**Plain:** Machines in a factory report what they are doing over a network, so people can make better decisions.
**Simple:** Instead of walking past every machine with a clipboard, the manager sees on one screen which has stopped and why.

### Siemens S7 (TIA Portal)
**Meaning:** A widely used family of programmable logic controllers from Siemens, such as the S7-1200 and S7-1500. TIA Portal is the engineering software used to configure the hardware, program it and design operator screens.
**Usage:** "Open the project in TIA Portal and go online with the S7-1500 to see why the step is stuck."
**Related:** PLC tag (variable, data block), IEC 61131-3, PROFIBUS, PROFINET
**Plain:** A popular line of rugged control computers for factory machines, together with the program used to set them up.
**Simple:** A game console and its development kit, except the "game" decides when a conveyor starts and a valve opens.

### Allen-Bradley (Studio 5000, Rockwell)
**Meaning:** The controller brand of Rockwell Automation, very common in North American plants, with families such as ControlLogix and CompactLogix. They are programmed in Studio 5000 and typically communicate over EtherNet/IP.
**Usage:** "This line runs on a CompactLogix, so you need a Studio 5000 license to change it."
**Related:** Siemens S7 (TIA Portal), IEC 61131-3, PLC tag (variable, data block), EtherNet/IP
**Plain:** A well-known make of factory control computers, especially in the United States and Canada.
**Simple:** Like a dominant car make in one country: local mechanics know it well and stock its parts.

### CODESYS
**Meaning:** A vendor-independent development system for programming controllers in the IEC 61131-3 languages. Many manufacturers build their PLCs and programming tools on it, and a runtime can also turn a Linux board into a soft PLC.
**Usage:** "The drive maker's tool is rebranded CODESYS, so our libraries mostly carry over."
**Related:** IEC 61131-3, structured text (ST language), TwinCAT (Beckhoff)
**Plain:** One programming environment that works for control computers from many different makers.
**Simple:** One text editor for many kinds of documents: learn it once and you can work on machines from several brands.

### TwinCAT (Beckhoff)
**Meaning:** Beckhoff's control software that turns an industrial PC into a real-time PLC and motion controller. Projects are edited in a Visual Studio based environment, and EtherCAT is its usual connection to field devices.
**Usage:** "TwinCAT lost real-time on that laptop, reserve a CPU core for it."
**Related:** EtherCAT, CODESYS, servo drive, IEC 61131-3
**Plain:** Software that lets a sturdy PC act as the controller of a machine, with precise timing.
**Simple:** An ordinary computer promoted to conductor: it must give the beat to every motor exactly on time.

### IEC 61131-3
**Meaning:** The international standard defining programming languages for industrial controllers, including ladder diagram, function block diagram, structured text and sequential function chart. Vendors follow it to different degrees, so code is not automatically portable.
**Usage:** "It's all IEC 61131-3, but you still can't just paste the project into another vendor's tool."
**Related:** ladder logic, structured text (ST language), sequential function chart (SFC, GRAFCET), CODESYS
**Plain:** An agreed rulebook for the ways factory controllers can be programmed.
**Simple:** Road signs look similar across countries, so a driver copes abroad, though small local differences remain.

### structured text (ST language)
**Meaning:** A text-based controller language from IEC 61131-3 with Pascal-like syntax, including if, case and loops. It suits calculations, data handling and complex logic that would be hard to read as ladder diagrams.
**Usage:** "Write the scaling and averaging in structured text and call it from the ladder."
**Related:** IEC 61131-3, ladder logic, sequential function chart (SFC, GRAFCET)
**Plain:** A way of programming factory controllers by writing lines of code rather than drawing diagrams.
**Simple:** Written directions instead of a drawn map: better when there are many conditions and sums to explain.

### sequential function chart (SFC, GRAFCET)
**Meaning:** A graphical language that describes a machine sequence as steps linked by transitions. Each step runs actions, and the next step starts when its transition condition is true. It is standardized in IEC 61131-3 and closely related to GRAFCET.
**Usage:** "The chart is stuck before step 4, the clamp-closed sensor never comes on."
**Related:** IEC 61131-3, limit switch, finite state machine table (state transition table)
**Plain:** A flow drawing of a machine's job: do this, wait until that has happened, then do the next thing.
**Simple:** A washing program: fill until full, wash until the time is up, drain until empty, then spin.

### PLC tag (variable, data block)
**Meaning:** A named value inside a programmable logic controller, such as an input, a motor command or a temperature. Siemens projects group related data in data blocks, and screens and external systems read and write tags by name or address.
**Usage:** "Add the tag to the data block and expose it to the HMI."
**Related:** Siemens S7 (TIA Portal), HMI, Ignition (Inductive Automation)
**Plain:** A labeled slot in the machine's controller that holds one piece of information. PLC means programmable logic controller.
**Simple:** Labeled jars on a shelf: "tank level" holds a number, "pump on" holds yes or no.

### digital and analog I/O module
**Meaning:** A card or block that connects field wiring to a controller. Digital modules handle on or off signals such as switches and relays, while analog modules measure or output continuous signals, commonly 0 to 10 V or 4 to 20 mA.
**Usage:** "The pressure transmitter gives 4 to 20 mA, so it goes on the analog input card."
**Related:** 24 V logic (industrial signal level), NPN and PNP sensor (sinking, sourcing), ADC
**Plain:** The connection board where sensors and switches plug into the control computer. I/O means input and output.
**Simple:** A light switch is digital, just on or off. A dimmer knob is analog, with every level in between.

### 24 V logic (industrial signal level)
**Meaning:** The common 24 V DC signaling used by industrial sensors and controller inputs and outputs. The higher voltage tolerates noise and long cables better than 3.3 V logic, and microcontrollers need protection or isolation circuits to connect to it.
**Usage:** "Don't wire that sensor straight to the ESP32, it's 24 V, use an optocoupler."
**Related:** optocoupler, level shifter, digital and analog I/O module
**Plain:** Factory equipment usually signals "on" with 24 volts, far more than small hobby chips can stand.
**Simple:** A shout carries across a noisy workshop better than a whisper, but you wouldn't shout directly into someone's ear.

### NPN and PNP sensor (sinking, sourcing)
**Meaning:** Two output types of three-wire industrial sensors. A PNP sensor sources current, switching the signal to positive supply when active, and an NPN sensor sinks it, switching to ground. The controller input must be wired to match.
**Usage:** "The input LED never lights because you fitted an NPN sensor on a PNP card."
**Related:** proximity sensor (inductive sensor), 24 V logic (industrial signal level), digital and analog I/O module
**Plain:** Two kinds of sensor that report "detected" in opposite electrical ways, so they are not simply interchangeable.
**Simple:** One doorbell button connects the plus side, the other the minus side. Wire for the wrong one and nothing rings.

### proximity sensor (inductive sensor)
**Meaning:** A sensor that detects an object nearby without touching it. An inductive sensor creates an alternating magnetic field and reacts when metal disturbs it, while capacitive or optical types can also detect nonmetals.
**Usage:** "The inductive sensor counts the gear teeth, no contact and nothing to wear out."
**Related:** limit switch, NPN and PNP sensor (sinking, sourcing), light curtain
**Plain:** A sensor that notices when something comes close, without being touched.
**Simple:** An automatic tap that runs when your hands come near works on the same no-touch idea, though it uses a different sensing trick.

### limit switch
**Meaning:** A mechanical switch operated by a moving part to mark an end position or presence, such as the top of a lift or the home point of an axis. Safety-related ones are wired normally closed so a broken wire is noticed.
**Usage:** "The axis drives into the frame because the limit switch bracket is bent."
**Related:** proximity sensor (inductive sensor), debounce, emergency stop (E-stop)
**Plain:** A small switch that a machine part bumps into when it has gone as far as it should.
**Simple:** The button in a fridge door frame that the door presses to switch off the light.

### emergency stop (E-stop)
**Meaning:** A manually operated red mushroom button, usually on a yellow background, that brings a machine to a safe state. It acts through safety-rated wiring and devices rather than ordinary software, and releasing it must not restart the machine by itself.
**Usage:** "Resetting the E-stop only allows a start, someone still has to press the start button."
**Related:** safety relay, light curtain, contactor, ISO 13849 (performance level)
**Plain:** The big red button you hit when something is going wrong, to stop dangerous movement.
**Simple:** The red stop button beside an escalator: one slap halts it, and it stays still until someone deliberately starts it again.

### safety relay
**Meaning:** A device that monitors safety inputs such as emergency stops and guard switches and disconnects power or enable signals when they trip. Its redundant, self-monitored design detects faults like a welded contact or shorted wire and blocks restarting.
**Usage:** "The safety relay won't reset, one of the two contactors is probably welded."
**Related:** emergency stop (E-stop), contactor, light curtain, IEC 61508
**Plain:** A special switch box that cuts power when something unsafe happens and checks itself for faults.
**Simple:** Two guards who must both agree it is safe, and who also notice if one of them has fallen asleep.

### light curtain
**Meaning:** A safety device made of a row of infrared beams between a transmitter and a receiver. If a hand or body breaks a beam, it switches its safety outputs off to stop the dangerous motion, and it must be mounted far enough from the hazard.
**Usage:** "Move the light curtain farther out, the press takes too long to stop."
**Related:** safety relay, emergency stop (E-stop), ISO 13849 (performance level)
**Plain:** An invisible fence of light in front of a machine. Reach through it and the machine stops.
**Simple:** An elevator door that reopens when your arm crosses its beam, applied to a dangerous press.

### variable frequency drive (VFD)
**Meaning:** A power converter that controls the speed of an AC motor by changing the frequency and voltage it supplies. It gives soft starts and saves energy on pumps and fans, and its fast switching can cause electrical noise.
**Usage:** "Since we installed the VFD the sensor readings jump, check the cable shielding."
**Related:** contactor, PWM, servo drive, EMC Directive (emissions and immunity)
**Plain:** A box that lets you choose how fast an electric motor spins instead of only switching it on and off.
**Simple:** A gas pedal for a fan motor: press lightly for a breeze, fully for a storm.

### servo drive
**Meaning:** An electronic unit that controls a servo motor's current, speed and position in closed loops using encoder feedback. It follows commands from a motion controller with high precision, as in packaging machines and machine tools.
**Usage:** "The servo drive trips on following error when we raise the acceleration."
**Related:** encoder, variable frequency drive (VFD), EtherCAT, PID controller
**Plain:** The electronics that make a special motor move exactly to the position and at the speed you ask for.
**Simple:** A driver who keeps checking the speedometer and road markings and corrects constantly to stay exactly on the line.

### contactor
**Meaning:** A heavy-duty electrically operated switch for motors, heaters and other large loads. A small control signal energizes its coil, which closes the power contacts, and an auxiliary contact can report its state back.
**Usage:** "The PLC output drives the contactor coil, never the motor current itself."
**Related:** relay, safety relay, variable frequency drive (VFD), DIN rail (control cabinet)
**Plain:** A big switch that a small signal can turn on, used to power heavy equipment.
**Simple:** A finger taps a button, and a strong arm inside pulls the large lever nobody wants to pull by hand.

### DIN rail (control cabinet)
**Meaning:** A standardized metal mounting rail, most often 35 mm wide, used inside control cabinets. Breakers, power supplies, terminals and controllers clip onto it, so they can be arranged and replaced without drilling each one.
**Usage:** "Order the DIN rail version of the gateway, the cabinet has no room for a loose box."
**Related:** contactor, PLC tag (variable, data block), terminal block
**Plain:** A metal strip in an electrical cabinet that parts snap onto in a neat row.
**Simple:** A curtain rail for electronics: each piece hooks on, slides into place and comes off again.

### PROFIBUS
**Meaning:** An older fieldbus for factory automation, usually running over RS-485 wiring, where a master such as a PLC cyclically exchanges data with devices. Many plants still use it, while new installations often choose PROFINET.
**Usage:** "One station drops off the PROFIBUS now and then, check the terminating resistor."
**Related:** PROFINET, RS-485, Siemens S7 (TIA Portal), termination resistor
**Plain:** A long-established type of cable network that lets a factory controller talk to its sensors and motors.
**Simple:** One teacher calls on pupils along a single shared line, each answering only when their name comes up.

### EtherCAT
**Meaning:** An Ethernet-based industrial network for fast, precisely synchronized control. A frame passes through the devices one after another, and each reads and inserts its data on the fly, which gives very short cycle times for motion.
**Usage:** "All eight axes are on EtherCAT with distributed clocks, so they move in step."
**Related:** TwinCAT (Beckhoff), servo drive, time-sensitive networking (TSN), PROFINET
**Plain:** A very quick network that keeps many motors in a machine moving together.
**Simple:** A train that never stops: at each station, mail is dropped off and picked up while it rolls through.

### BACnet (building automation)
**Meaning:** A standard protocol for building automation, connecting controllers for heating, ventilation, air conditioning, lighting and alarms. Devices expose data as objects with properties, and it runs over IP or serial wiring.
**Usage:** "The building management system reads the room temperatures as BACnet analog input objects."
**Related:** KNX, DALI, Modbus
**Plain:** A common language that lets the heating, air and lighting equipment in a large building share information.
**Simple:** Devices from different makers each post their readings in the same agreed format, so one control room can read them all.

### KNX
**Meaning:** A standard for home and building control in which sensors and actuators communicate directly over a bus without a central controller. It is mostly wired with a twisted pair, also has radio and IP variants and is configured with the ETS software.
**Usage:** "The wall switch and the blind motor are linked by a group address in KNX."
**Related:** BACnet (building automation), DALI, group address
**Plain:** A system in which light switches, blinds and heating in a building send messages to each other over their own cable.
**Simple:** A switch announces "living room down", and every blind that cares about the living room moves, with no boss in between.

### DALI
**Meaning:** Digital Addressable Lighting Interface, a two-wire bus for controlling and monitoring lamps and their drivers. Devices can be addressed individually or in groups, dimmed, assigned to scenes and asked to report faults.
**Usage:** "Put the corridor lamps in DALI group 2 and dim them at night."
**Related:** KNX, BACnet (building automation), PWM
**Plain:** A way to control each light in a building individually over a pair of wires, including how bright it is.
**Simple:** Instead of one switch for a whole row of lamps, each lamp has its own name and answers when called.

### HART protocol (Highway Addressable Remote Transducer)
**Meaning:** A protocol that superimposes a small digital frequency-shift signal on a 4 to 20 mA current loop. The analog current still carries the main measurement while HART adds configuration, diagnostics and extra values over the same two wires.
**Usage:** "Connect the HART communicator and change the transmitter's range without touching the wiring."
**Related:** current loop, Modbus, digital and analog I/O module
**Plain:** A trick that lets an older sensor wire carry extra digital information on top of its normal measurement signal.
**Simple:** A friend waves to show the water level while softly humming extra details that only a trained ear picks up.

### Sparkplug B
**Meaning:** An open specification from the Eclipse Foundation that sets a topic structure, binary payload format and online or offline signaling for industrial data over MQTT. Plain MQTT leaves those choices to each project.
**Usage:** "With Sparkplug B the SCADA system discovers new tags from the birth message."
**Related:** MQTT topic (publish and subscribe), MQTT broker (Mosquitto), Industry 4.0 (IIoT), Ignition (Inductive Automation)
**Plain:** An agreement on how factory devices should label and pack their messages, so different systems understand each other.
**Simple:** Everyone could send parcels any way they like, but a standard label with sender, contents and "I'm open" saves much sorting.

### Ignition (Inductive Automation)
**Meaning:** A server-based industrial software platform from Inductive Automation for building operator screens, SCADA, data logging and connections to controllers and databases. Screens can be opened by many clients, including web browsers.
**Usage:** "Build the line overview in Ignition and log the tags to the SQL database."
**Related:** SCADA, HMI, PLC tag (variable, data block), MES (manufacturing execution system)
**Plain:** Software for making the control screens of a factory and saving the data behind them.
**Simple:** A dashboard builder for a whole plant: drag on a tank, link it to its sensor and watch it fill on screen.

### MES (manufacturing execution system)
**Meaning:** Software between business planning and machine control that manages production on the shop floor: orders, work steps, material, quality records and traceability. It collects data from machines and operators and reports results upward.
**Usage:** "The MES won't release the next unit until the test station uploads a pass."
**Related:** OEE (overall equipment effectiveness), Industry 4.0 (IIoT), SCADA, ERP
**Plain:** The system that keeps track of what is being made in a factory right now, by whom and with what.
**Simple:** Like a parcel tracker for products on the line: you can see where each one is and which steps it has passed.

### OEE (overall equipment effectiveness)
**Meaning:** A production measure calculated by multiplying availability, performance and quality. It shows how much of the planned time produced good parts at the ideal speed, and the three factors point to where losses occur.
**Usage:** "OEE is low mostly because of availability, the feeder keeps jamming."
**Related:** MES (manufacturing execution system), predictive maintenance (condition monitoring), downtime
**Plain:** One score for how well a machine is used: was it running, was it fast enough and were the products good.
**Simple:** A bakery oven idle half the morning, baking slowly and burning some loaves, scores poorly on all three counts.

### predictive maintenance (condition monitoring)
**Meaning:** Using measurements such as vibration, temperature or motor current to detect developing wear and plan repair before a machine fails. Condition monitoring supplies the data, and rules or models estimate when action is needed.
**Usage:** "The vibration sensor shows the bearing getting worse, swap it at the weekend stop."
**Related:** OEE (overall equipment effectiveness), sensor drift, edge AI (on-device inference)
**Plain:** Watching a machine for early warning signs, so it gets fixed before it breaks down.
**Simple:** You hear a new grinding noise from your bike and change the chain before it snaps halfway to work.

### IEC 62443
**Meaning:** A series of standards for the cybersecurity of industrial automation and control systems. It covers requirements for plant operators, integrators and product makers, groups assets into zones and conduits and defines security levels.
**Usage:** "The customer requires IEC 62443, so we need a secure update process and documented zones."
**Related:** zones and conduits, attack surface of a device, ETSI EN 303 645
**Plain:** A set of security rules for the computers and networks that run factories and plants.
**Simple:** A building split into locked areas with guarded doors between them, so a break-in at reception doesn't reach the control room.

### time-sensitive networking (TSN)
**Meaning:** A set of IEEE 802.1 additions to standard Ethernet that synchronize clocks and reserve or schedule transmission so critical traffic arrives within bounded time, even while ordinary data shares the network.
**Usage:** "With TSN we could run motion control and camera traffic over the same switches."
**Related:** EtherCAT, PROFINET, determinism (predictable timing)
**Plain:** Extra rules for normal network cables so that urgent messages always get through on time.
**Simple:** A bus lane with timed green lights: buses keep their schedule although the rest of the street is full.

### smart meter (pulse counter, S0 output)
**Meaning:** A meter that records electricity, gas or water use and can report it electronically. Many simpler meters offer an S0 pulse output, where each pulse stands for a fixed amount, and a microcontroller counts the pulses.
**Usage:** "This meter gives 1000 pulses per kWh on S0, count them in an interrupt."
**Related:** external interrupt (EXTI, attachInterrupt), optocoupler, debounce
**Plain:** A utility meter that can tell other devices how much has been used, sometimes by sending a short blip for each small amount.
**Simple:** Dropping a marble in a jar for every cup of water used, then counting marbles to know the total.
