# Autonomy and Safety

## Autonomy Levels

### Autonomy Level
**Meaning:** A classification of how much decision-making a system performs without human input.
**Usage:** "Level 2 autonomy assists the driver but expects hands-on monitoring."
**Related:** SAE Levels, Supervised, Unsupervised, Teleoperation

### SAE Levels (Driving Automation)
**Meaning:** The Society of Automotive Engineers 0-5 scale from no automation to full automation.
**Usage:** "SAE Level 3 conditional automation permits eyes-off in defined conditions."
**Related:** Autonomy Level, L0-L5, Conditional Automation

### Teleoperation
**Meaning:** Remote human control of a robot through a communication link.
**Usage:** "Teleoperation with 200 ms latency requires predictive displays."
**Related:** Remote Operation, Latency, Human-in-the-Loop

### Supervised Autonomy
**Meaning:** The robot acts autonomously within bounds while a human monitors and can intervene.
**Usage:** "Supervised autonomy lets one operator oversee a fleet of five robotaxis."
**Related:** Oversight, Intervention, Fleet

### Unsupervised Autonomy
**Meaning:** Operation without real-time human monitoring, relying on onboard safety systems.
**Usage:** "Unsupervised autonomy in the warehouse requires certified safety stops."
**Related:** Autonomous, Safety Case, Remote Monitoring

### Shared Autonomy
**Meaning:** Blending human intent with machine assistance to complete a task.
**Usage:** "Shared autonomy steers the wheelchair toward the door the user indicates."
**Related:** Assistive, Human Intent, Blending

### Human-in-the-Loop
**Meaning:** A system architecture where a human makes decisions within an automated process.
**Usage:** "Human-in-the-loop labeling verifies edge cases for the autonomy stack."
**Related:** Teleoperation, Supervision, Annotation

## Decision Making and Arbitration

### Behavior Arbitration
**Meaning:** Selecting among competing candidate behaviors/actions based on priority or utility.
**Usage:** "Behavior arbitration chooses obstacle avoidance over goal progress when too close."
**Related:** Arbiter, Priority, Subsumption, Decision

### Behavior Tree
**Meaning:** A hierarchical tree of condition/action nodes controlling complex sequential logic with fallback.
**Usage:** "Behavior tree retries navigation if planning fails, then alerts operator."
**Related:** Nav2, Fallback, Sequence, Selector

### Finite State Machine (FSM)
**Meaning:** A model with a finite set of discrete states and transitions on events/conditions.
**Usage:** "FSM states: Idle, Navigate, Dock, Charge, Fault."
**Related:** State Machine, Transitions, Modes

### Subsumption Architecture
**Meaning:** Layered behaviors where higher layers subsume (override) lower ones.
**Usage:** "Subsumption lets collision avoidance override wandering behavior."
**Related:** Behavior Arbitration, Layers, Brooks

### Utility Function
**Meaning:** A scalar scoring of candidate actions to select the best under a criteria-weighted trade-off.
**Usage:** "Utility function balances speed, comfort, and risk for action selection."
**Related:** Scoring, Cost, Decision

### Mode Switching
**Meaning:** Transitioning the system between operating modes (manual/autonomous, normal/recovery).
**Usage:** "Mode switching to manual occurs on autonomy confidence drop."
**Related:** State Machine, Transition, Fallback

### Task Planning
**Meaning:** Decomposing a goal into a sequence of actions/ subtasks to achieve it.
**Usage:** "Task planning orders pick, transport, and place subtasks."
**Related:** TAMP, Sequencing, Symbolic

### Motion Executive
**Meaning:** The component translating task plans into motion commands and monitoring execution.
**Usage:** "Motion executive dispatches waypoints and handles blocked-path recovery."
**Related:** Execution, Monitoring, Recovery

## Safety Concepts

### Safety-Rated Stop
**Meaning:** A stop function meeting a defined safety integrity level, monitored by safety hardware/software.
**Usage:** "Safety-rated stop category 0 removes power instantly on intrusion."
**Related:** E-Stop, SIS, SIL, Category Stop

### Safety Integrity Level (SIL)
**Meaning:** A measure of safety function reliability (SIL 1-4) from IEC 61508.
**Usage:** "SIL 3 safety PLC gates the cell door interlock."
**Related:** PL, ISO 13849, Risk Reduction

### Performance Level (PL)
**Meaning:** ISO 13849 categorization (a-e) of safety-related control reliability.
**Usage:** "PLd channel for the light curtain demands dual-channel architecture."
**Related:** SIL, ISO 13849, Category

### Safety Case
**Meaning:** A structured argument and evidence that a system is safe for its intended use.
**Usage:** "Safety case documents hazard analysis, mitigations, and residual risk."
**Related:** Assurance, Hazard, Certification

### Hazard Analysis
**Meaning:** Systematic identification of hazards, hazardous events, and required risk reductions.
**Usage:** "Hazard analysis (FMEA/HAZOP) identified unexpected startup as top risk."
**Related:** FMEA, HAZOP, Risk Assessment

### Risk Assessment
**Meaning:** Evaluating severity and probability of harm to determine required safety measures.
**Usage:** "Risk assessment per ISO 12100 sets the required PL for speed monitoring."
**Related:** Hazard, Severity, Probability, ISO 12100

### Safeguarding
**Meaning:** Technical measures (guards, light curtains, scanners) protecting people from hazards.
**Usage:** "Safeguarding with area scanners stops the AGV before contact."
**Related:** Guarding, Interlock, Light Curtain

### Safety Scanner
**Meaning:** A safety-rated laser scanner creating protective and warning fields.
**Usage:** "Safety scanner's protective field triggers stop at 0.5 m."
**Related:** LiDAR, Protective Field, Warning Field

### Light Curtain
**Meaning:** An optoelectronic guard emitting infrared beams detecting intrusion into a zone.
**Usage:** "Light curtain blanks during pallet passage but stops on person entry."
**Related:** Safeguarding, Intrusion Detection, Beams

### Interlock
**Meaning:** A device preventing operation unless guard conditions are satisfied (doors closed).
**Usage:** "Gate interlock prevents cell entry while the robot is energized."
**Related:** Guard Switch, Trapped Key, Safety

### Emergency Stop (E-Stop)
**Meaning:** A Category 0/1 stop initiated by a mushroom button cutting or braking drives. Category 0 cuts power at once; Category 1 brakes under control first and then cuts power.
**Usage:** "E-stop latching button resets only by deliberate twist-release."
**Related:** Safety-Rated Stop, Category 0, Mushroom

### Stop Category 0
**Meaning:** Immediate power removal causing uncontrolled coasting stop per IEC 60204-1.
**Usage:** "Stop category 0 is specified for the press where coasting is safe."
**Related:** Stop Category 1, Stop Category 2, Power Removal

### Stop Category 1
**Meaning:** Controlled deceleration then power removal.
**Usage:** "Stop category 1 brakes the conveyor before power removal."
**Related:** Stop Category 0, Controlled Stop

### Reduced Speed Mode
**Meaning:** Operation at limited speed (e.g., 250 mm/s) allowing human presence in the workspace.
**Usage:** "Reduced speed mode with enabling device permits manual teaching."
**Related:** Collaborative, Speed Limit, Enabling Device

### Enabling Device
**Meaning:** A hold-to-run switch (three-position) requiring continuous operator actuation for motion.
**Usage:** "Three-position enabling device stops motion on panic squeeze or release."
**Related:** Deadman Switch, Hold-to-Run, Teach Pendant

### Power and Force Limiting (PFL)
**Meaning:** Inherently limiting contact force/pressure below injury thresholds per ISO/TS 15066.
**Usage:** "PFL permits hand-guided operation without fencing for light payloads."
**Related:** Collaborative Robot, ISO 15066, Contact Force

### Speed and Separation Monitoring (SSM)
**Meaning:** Dynamically adjusting robot speed based on distance to the nearest human.
**Usage:** "SSM slows the arm as the operator approaches within 200 mm."
**Related:** Collaborative, Proximity, Dynamic Speed

## Geofencing and Operational Design Domain

### Geofence
**Meaning:** A virtual geographic boundary restricting autonomous operation to an allowed area.
**Usage:** "Geofence polygon keeps delivery robots off the highway."
**Related:** Virtual Boundary, ODD, Containment

### Operational Design Domain (ODD)
**Meaning:** The conditions (weather, road, speed, geography) under which automation is designed to operate.
**Usage:** "ODD excludes heavy snow, limiting winter deployment."
**Related:** Geofence, Conditions, Scope

### Minimum Risk Condition (MRC)
**Meaning:** A safe fallback state (stop, pull over) reached when the ODD is exited or a fault occurs.
**Usage:** "MRC for the shuttle is stopping in-lane with hazards flashing."
**Related:** Fallback, Safe Stop, ODD Exit

### Minimum Risk Manoeuvre (MRM)
**Meaning:** The strategy achieving MRC, e.g., controlled braking to stop.
**Usage:** "MRM brakes to a stop within the lane upon sensor failure."
**Related:** MRC, Fallback, Maneuver

### Out-of-ODD Detection
**Meaning:** Detecting exit from designed conditions and transitioning to fallback.
**Usage:** "Out-of-ODD detection hands control back 10 seconds before boundary exit."
**Related:** ODD, Boundary, Transition

### Virtual Barrier
**Meaning:** A software-defined keep-out zone treated like a physical wall by the planner.
**Usage:** "Virtual barrier around the charging dock prevents accidental entry."
**Related:** Keep-out Zone, Geofence, Planner Constraint

### Keep-out Zone
**Meaning:** A mapped region the robot must never enter (e.g., pedestrian-only).
**Usage:** "Keep-out zones polygonal exclusion is loaded into the costmap."
**Related:** Exclusion Zone, Virtual Barrier

## Verification and Testing

### Hardware-in-the-Loop (HIL)
**Meaning:** Testing real hardware (ECU, controller) against simulated physics/environment in real time.
**Usage:** "HIL rig runs the motor controller against a simulated gearbox load."
**Related:** SIL, MIL, Real-time Simulation, Test Bench

### Software-in-the-Loop (SIL)
**Meaning:** Testing software/hosted algorithms against simulated models without target hardware.
**Usage:** "SIL runs nightly regression on the full autonomy stack in the cloud."
**Related:** HIL, MIL, Simulation

### Model-in-the-Loop (MIL)
**Meaning:** Testing a model (Simulink etc.) in simulation before code generation.
**Usage:** "MIL validates the control algorithm before autocode generation."
**Related:** SIL, HIL, Model-based

### Simulation-to-Real Transfer (Sim2Real)
**Meaning:** Deploying policies/models trained in simulation onto real hardware.
**Usage:** "Sim2real gap from friction mismatch caused grasp failures on hardware."
**Related:** Domain Randomization, Reality Gap, Deployment

### Domain Randomization
**Meaning:** Training in simulation with randomized parameters to generalize to real-world variation.
**Usage:** "Domain randomization over mass and friction bridged the sim2real gap."
**Related:** Sim2Real, Robustness, Training

### Reality Gap
**Meaning:** Performance discrepancy between simulation and reality due to modeling mismatches.
**Usage:** "Reality gap from unmodeled cable forces degraded manipulation success."
**Related:** Sim2Real, Modeling Error, Transfer

### Digital Twin
**Meaning:** A virtual replica continuously synchronized with the physical system's state.
**Usage:** "Digital twin mirrors fleet battery and wear for predictive maintenance."
**Related:** Simulation, Synchronization, Twin

### Field Testing
**Meaning:** Operating the system in its real deployment environment under supervision.
**Usage:** "Field testing across 20 warehouse sites exposed lighting edge cases."
**Related:** Real-world, Deployment, Validation

### Test Scenario
**Meaning:** A defined situation (actors, conditions, pass criteria) for evaluating behavior.
**Usage:** "Test scenario 'unprotected left turn' runs 200 variations nightly."
**Related:** Scenario-based Testing, Coverage

### Shadow Mode
**Meaning:** Running autonomy passively on live data without actuating, comparing its decisions to the driver/human.
**Usage:** "Shadow mode over 10 million km predicted 47 potential disengagements."
**Related:** Offline Evaluation, Prediction, Fleet Data

### Disengagement
**Meaning:** Human takeover (or system abort) ending autonomous operation, often logged as a safety metric.
**Usage:** "Disengagement rate fell to 1 per 10,000 miles after planner tuning."
**Related:** Takeover, Intervention, Metric

### Closed Course Testing
**Meaning:** Testing on a controlled proving ground/track replicating operational scenarios safely.
**Usage:** "Closed course testing validates emergency maneuvers before public roads."
**Related:** Proving Ground, Controlled, Tracks

### Regression Testing
**Meaning:** Re-running test suites after changes to ensure no previously passing behavior broke.
**Usage:** "Regression testing on 5,000 scenarios gates every software release."
**Related:** CI/CD, Test Suite, Release Gate

## Failsafe and Redundancy

### Failsafe
**Meaning:** Design ensuring failures lead to a safe state (e.g., brakes engage on power loss).
**Usage:** "Fail-safe brakes spring-engage on power or signal loss."
**Related:** Fail-operational, Safe State, Redundancy

### Fail-Operational
**Meaning:** Continued (degraded) operation after a single fault, via redundancy.
**Usage:** "Fail-operational steering uses dual motors and power feeds for ASIL D."
**Related:** Failsafe, Redundancy, Degraded Mode

### Redundancy
**Meaning:** Duplicate components/paths so a single fault does not cause loss of function/safety.
**Usage:** "Redundancy in power supplies keeps the controller alive through a battery fault."
**Related:** Dual Channel, Voting, Fault Tolerance

### Voting (2oo3)
**Meaning:** Triple modular redundancy selecting the majority value among three channels.
**Usage:** "2oo3 voting on IMUs rejects a single faulty gyro drift."
**Related:** TMR, Majority, Fault Tolerance

### Degraded Mode
**Meaning:** Reduced-capability operation following a fault while maintaining safety.
**Usage:** "Degraded mode limits speed to 5 km/h on single-lidar operation."
**Related:** Fallback, Limp Home, Reduced Capability

### Watchdog
**Meaning:** A timer monitoring software liveness, resetting or forcing safe state on timeout.
**Usage:** "Hardware watchdog forces brake engagement if the planner stalls."
**Related:** Heartbeat, Liveness, Timeout

### Heartbeat Monitor
**Meaning:** Periodic liveness signal whose absence triggers a fault response.
**Usage:** "Heartbeat monitor detects a crashed perception node within 100 ms."
**Related:** Watchdog, Liveness, Health Monitoring

### Health Monitoring
**Meaning:** Continuous checking of subsystem status to detect faults and trigger mitigation.
**Usage:** "Health monitoring flags overheating drives before thermal shutdown."
**Related:** Diagnostics, Fault Detection, PHM

### Built-In Self-Test (BIST)
**Meaning:** Automated internal tests run at startup/periodically verifying hardware integrity.
**Usage:** "BIST at boot verifies IMU, encoder, and memory before motion allowed."
**Related:** POST, Diagnostics, Startup Test

### Power-On Self-Test (POST)
**Meaning:** Tests executed at power-up ensuring hardware is functional before operation.
**Usage:** "POST failure blocks autonomy engagement."
**Related:** BIST, Startup, Pre-operation Check

## Human Factors and Collaboration

### Collaborative Robot (Cobot)
**Meaning:** A robot designed for direct human collaboration without traditional guarding under ISO 10218/TS 15066.
**Usage:** "Cobot arm assists assembly with force-limited joints."
**Related:** PFL, SSM, Hand-guided

### Hand Guiding
**Meaning:** Physically leading the robot by hand to teach poses/trajectories.
**Usage:** "Hand guiding records the weld path by demonstration."
**Related:** Kinesthetic Teaching, Demonstration, Lead-through

### Lead-Through Programming
**Meaning:** Teaching by physically moving the robot through desired motions.
**Usage:** "Lead-through programming is intuitive for spray painting paths."
**Related:** Hand Guiding, Teach Pendant, Demonstration Learning

### Teach Pendant
**Meaning:** A handheld operator device for jogging, programming, and monitoring a robot.
**Usage:** "Teach pendant enabling switch must be held during manual jogging."
**Related:** Operator Panel, Jog, Programming

### Operator Training
**Meaning:** Structured instruction ensuring safe and competent robot operation.
**Usage:** "Operator training certifies staff before unsupervised cell access."
**Related:** Competency, Certification, Procedure

### Situational Awareness
**Meaning:** The operator/system understanding of current environment state and risks.
**Usage:** "Situational awareness display highlights blind spots and sensor health."
**Related:** Perception, HMI, Monitoring

### Remote Operator Station
**Meaning:** A console providing teleoperation/video/telemetry for supervising autonomous systems.
**Usage:** "Remote operator station oversees the delivery fleet across three cities."
**Related:** Teleoperation, Fleet Management, Supervision

### Human-Machine Interface (HMI)
**Meaning:** The interface through which humans monitor and interact with the system.
**Usage:** "HMI touchscreen shows map, battery, and fault banners."
**Related:** UI, Dashboard, Operator

## Standards and Compliance

### ISO 10218
**Meaning:** The international safety standard for industrial robots and robot cells.
**Usage:** "ISO 10218-2 governs robot cell integration and safeguarding."
**Related:** Industrial Robot Safety, ANSI/RIA

### ISO/TS 15066
**Meaning:** Technical specification detailing collaborative operation requirements and biomechanical limits.
**Usage:** "ISO/TS 15066 table sets quasi-static contact force limits per body region."
**Related:** Cobot, PFL, Biomechanical Limits

### ISO 12100
**Meaning:** General safety of machinery standard defining risk assessment and reduction process.
**Usage:** "ISO 12100 risk assessment precedes detailed robot-specific standards."
**Related:** Risk Assessment, Machinery Safety

### IEC 61508
**Meaning:** The functional safety umbrella standard defining SIL levels for E/E/PE systems.
**Usage:** "IEC 61508 SIL 2 lifecycle applies to the safety controller."
**Related:** SIL, Functional Safety

### ISO 26262
**Meaning:** The automotive functional safety standard for road vehicle E/E systems (ASIL A-D).
**Usage:** "Steering-by-wire ASIL D requires redundant architecture and FMEDA."
**Related:** ASIL, Automotive Safety, Functional Safety

### ASIL (Automotive Safety Integrity Level)
**Meaning:** Automotive risk classification A-D determining rigor of safety lifecycle activities.
**Usage:** "ASIL D for braking demands the highest verification coverage."
**Related:** ISO 26262, SIL, Hazard Classification

### UL 4600
**Meaning:** Standard for safety of autonomous products emphasizing claims-based assurance.
**Usage:** "UL 4600 safety case structures autonomy evidence for certification."
**Related:** Autonomous Product Safety, Safety Case

### Machinery Directive
**Meaning:** EU legislation (2006/42/EC, new regulation 2023/1230) governing machinery safety and CE marking.
**Usage:** "Machinery Directive essential requirements drive the technical file."
**Related:** CE Marking, EU Regulation, Compliance

### CE Marking
**Meaning:** Declaration that a product meets EU health, safety, and environmental requirements.
**Usage:** "CE marking enables free movement of the robot within the EEA."
**Related:** EU, Conformity, Technical File

## Operational Safety

### Safe State
**Meaning:** The system's lowest-risk condition (stopped, brakes engaged, power removed).
**Usage:** "Fault transitions the vehicle to safe state within the lane."
**Related:** Failsafe, MRC, Stop

### Safe Torque Off (STO)
**Meaning:** A drive safety function preventing torque generation (IEC 61800-5-2).
**Usage:** "STO input opens gate switches removing motor torque."
**Related:** Drive Safety, Power Removal, IEC 61800

### Safe Stop 1 (SS1)
**Meaning:** Monitored deceleration followed by STO.
**Usage:** "SS1 ramps the axis down under monitoring before STO."
**Related:** STO, Controlled Stop

### Safely Limited Speed (SLS)
**Meaning:** A safety function monitoring speed does not exceed a configured limit.
**Usage:** "SLS limits teach-mode speed to 250 mm/s with dual encoders."
**Related:** Reduced Speed, Monitoring, Safety Function

### Safely Limited Position (SLP)
**Meaning:** A safety function restricting axis/arm position envelope.
**Usage:** "SLP virtual fencing keeps the elbow out of the operator zone."
**Related:** Position Monitoring, Envelope, Virtual Wall

### Category 2 Stop
**Meaning:** Controlled stop with power maintained available for immediate restart (IEC 60204-1).
**Usage:** "Category 2 stop holds position under servo brakes energized."
**Related:** Stop Category 0/1, Power Maintained

### Restart Interlock
**Meaning:** Preventing automatic restart after stop/fault; requiring deliberate reset action.
**Usage:** "Restart interlock requires button press after guard closure."
**Related:** Manual Reset, Anti-restart, Interlock

### Muting
**Meaning:** Temporary automatic suspension of a safeguarding device during normal material passage.
**Usage:** "Muting sensors let pallets pass the light curtain without stopping."
**Related:** Blanking, Light Curtain, Material Flow

### Blanking
**Meaning:** Suppressing a defined portion of a safety scanner/curtain field.
**Usage:** "Blanking ignores the robot's own mast in the scanner field."
**Related:** Muting, Field Suppression

### Trapped Key Interlock
**Meaning:** Mechanical key-transfer system ensuring sequential safe access (power key trapped until safe).
**Usage:** "Trapped key releases the gate key only after drives reach zero speed."
**Related:** Interlock, Key Transfer, Mechanical Safety

## Risk and Reliability

### Mean Time Between Failures (MTBF)
**Meaning:** Expected operating time between failures, a reliability metric.
**Usage:** "MTBF of 50,000 hours for the drive electronics."
**Related:** Reliability, MTTF, Failure Rate

### Mean Time To Repair (MTTR)
**Meaning:** Average time to restore a failed system to operational condition.
**Usage:** "MTTR target of 30 minutes via modular line-replaceable units."
**Related:** Maintainability, Repair, Availability

### Availability
**Meaning:** Probability the system is operational when needed (MTBF/(MTBF+MTTR)).
**Usage:** "Fleet availability of 99.5 percent meets the service contract."
**Related:** MTBF, MTTR, Uptime

### Failure Rate (λ)
**Meaning:** Failures per unit time for a component population.
**Usage:** "Failure rate of 10 FIT for the motor driver."
**Related:** FIT, MTBF, Reliability

### FIT (Failures in Time)
**Meaning:** Failures per billion device-hours, a component reliability unit.
**Usage:** "100 FIT translates to roughly 1 failure per 1.14 million hours per unit."
**Related:** Failure Rate, Reliability Data

### FMEDA
**Meaning:** Failure Modes, Effects and Diagnostics Analysis quantifying failure rates and diagnostic coverage.
**Usage:** "FMEDA proves the ASIL D diagnostic coverage above 99 percent."
**Related:** FMEA, Diagnostics, Safe Failure Fraction

### FMEA (Failure Mode and Effects Analysis)
**Meaning:** Systematic analysis of failure modes, effects, and mitigations.
**Usage:** "FMEA rated undetected encoder slip as highest RPN."
**Related:** FMEDA, Hazard Analysis, Risk Priority

### Diagnostic Coverage
**Meaning:** The fraction of dangerous failures detected by diagnostics.
**Usage:** "Diagnostic coverage of 90 percent is required for SIL 2 hardware."
**Related:** FMEDA, Detection, Safety

### Safe Failure Fraction (SFF)
**Meaning:** Proportion of safe plus detected dangerous failures in a safety subsystem.
**Usage:** "SFF above 90 percent supports Type B SIL 2 with HFT 0."
**Related:** SIL, FMEDA, Hardware Fault Tolerance

### Hardware Fault Tolerance (HFT)
**Meaning:** Number of faults a subsystem tolerates while retaining its safety function.
**Usage:** "HFT 1 via dual-channel architecture tolerates one fault."
**Related:** Redundancy, SIL, Channels
