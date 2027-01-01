# Autonomy and Safety

## Autonomy Levels

### Autonomy Level
**Meaning:** A classification of how much decision-making a system performs without human input.
**Usage:** "Level 2 autonomy assists the driver but expects hands-on monitoring."
**Related:** SAE Levels, Supervised, Unsupervised, Teleoperation
**Plain:** A rating of how much deciding a system does on its own, without a person stepping in.
**Simple:** A robot vacuum that only moves when you steer it, versus one that maps and cleans the house by itself.

### SAE Levels (Driving Automation)
**Meaning:** The Society of Automotive Engineers 0-5 scale from no automation to full automation.
**Usage:** "SAE Level 3 conditional automation permits eyes-off in defined conditions."
**Related:** Autonomy Level, L0-L5, Conditional Automation
**Plain:** A six-step scale from 0 to 5 that describes how much of the driving a car does by itself, from none at all to every part of the trip.
**Simple:** Level 0: you do all the steering and braking. Level 5: you sit in the back reading while the car drives everywhere.

### Teleoperation
**Meaning:** Remote human control of a robot through a communication link.
**Usage:** "Teleoperation with 200 ms latency requires predictive displays."
**Related:** Remote Operation, Latency, Human-in-the-Loop
**Plain:** A person controls a robot from somewhere else, sending commands over a connection such as radio or the internet and usually watching through its camera.
**Simple:** From her desk, Mia moves a joystick, and a robot in a distant warehouse rolls forward while she watches its camera view.

### Supervised Autonomy
**Meaning:** The robot acts autonomously within bounds while a human monitors and can intervene.
**Usage:** "Supervised autonomy lets one operator oversee a fleet of five robotaxis."
**Related:** Oversight, Intervention, Fleet
**Plain:** A robot makes its own moves within set limits, while a person watches and can step in to take over or stop it.
**Simple:** A lawn robot mows on its own while Dad watches from the porch, ready to press stop if it heads for the flowers.

### Unsupervised Autonomy
**Meaning:** Operation without real-time human monitoring, relying on onboard safety systems.
**Usage:** "Unsupervised autonomy in the warehouse requires certified safety stops."
**Related:** Autonomous, Safety Case, Remote Monitoring
**Plain:** A robot works with no person watching it live. It depends on its own built-in safety features to stop or avoid trouble.
**Simple:** At night, a floor-cleaning robot works the empty store alone, stopping by itself when its bumper touches a shelf.

### Shared Autonomy
**Meaning:** Blending human intent with machine assistance to complete a task.
**Usage:** "Shared autonomy steers the wheelchair toward the door the user indicates."
**Related:** Assistive, Human Intent, Blending
**Plain:** A person and a machine work on a task together: the person shows what they want, and the machine helps carry it out more easily.
**Simple:** You nudge a power wheelchair toward the doorway, and it smoothly lines itself up and rolls through without bumping the frame.

### Human-in-the-Loop
**Meaning:** A system architecture where a human makes decisions within an automated process.
**Usage:** "Human-in-the-loop labeling verifies edge cases for the autonomy stack."
**Related:** Teleoperation, Supervision, Annotation
**Plain:** An automated process that pauses at certain points so a person can make a decision before the process continues.
**Simple:** A photo app sorts thousands of pictures, but asks you to confirm each blurry face before it labels it.

## Decision Making and Arbitration

### Behavior Arbitration
**Meaning:** Selecting among competing candidate behaviors/actions based on priority or utility.
**Usage:** "Behavior arbitration chooses obstacle avoidance over goal progress when too close."
**Related:** Arbiter, Priority, Subsumption, Decision
**Plain:** A robot has several possible actions wanting to happen at once and picks one, based on which matters most or scores best right now.
**Simple:** A toy robot wants to reach its ball, but a wall is close, so turning away wins for now.

### Behavior Tree
**Meaning:** A hierarchical tree of condition/action nodes controlling complex sequential logic with fallback.
**Usage:** "Behavior tree retries navigation if planning fails, then alerts operator."
**Related:** Nav2, Fallback, Sequence, Selector
**Plain:** A branching chart of checks and actions that a robot works through in order. When one step fails, it falls back to another branch.
**Simple:** A robot tries to open the door. It fails, so it tries the side door. That fails too, so it calls for help.

### Finite State Machine (FSM)
**Meaning:** A model with a finite set of discrete states and transitions on events/conditions.
**Usage:** "FSM states: Idle, Navigate, Dock, Charge, Fault."
**Related:** State Machine, Transitions, Modes
**Plain:** A model where something is always in exactly one of a fixed list of modes, and specific events or conditions move it to another mode.
**Simple:** A traffic light is green, then a timer moves it to yellow, then to red, never two colors at once.

### Subsumption Architecture
**Meaning:** Layered behaviors where higher layers subsume (override) lower ones.
**Usage:** "Subsumption lets collision avoidance override wandering behavior."
**Related:** Behavior Arbitration, Layers, Brooks
**Plain:** A robot's behaviors are stacked in layers. A higher layer can take over from the lower layers below it when it needs to.
**Simple:** A robot vacuum wanders around, but when it senses the stairs, the avoid-falling layer takes over and turns it back.

### Utility Function
**Meaning:** A scalar scoring of candidate actions to select the best under a criteria-weighted trade-off.
**Usage:** "Utility function balances speed, comfort, and risk for action selection."
**Related:** Scoring, Cost, Decision
**Plain:** A rule that gives each possible action a single score by weighing several goals against each other, so the action with the best score gets chosen.
**Simple:** A delivery robot scores two routes: the short bumpy one gets 6, the longer smooth one gets 8, so it takes the smooth one.

### Mode Switching
**Meaning:** Transitioning the system between operating modes (manual/autonomous, normal/recovery).
**Usage:** "Mode switching to manual occurs on autonomy confidence drop."
**Related:** State Machine, Transition, Fallback
**Plain:** A system changes from one way of operating to another, such as from self-driving to manual control, or from normal work to recovery after a problem.
**Simple:** A drone loses its signal, switches from following its route to returning home, and lands where it took off.

### Task Planning
**Meaning:** Decomposing a goal into a sequence of actions/ subtasks to achieve it.
**Usage:** "Task planning orders pick, transport, and place subtasks."
**Related:** TAMP, Sequencing, Symbolic
**Plain:** Breaking a goal into a list of smaller steps in the right order, so that doing them one after another reaches the goal.
**Simple:** To make tea, a kitchen robot plans: fill kettle, boil water, add tea bag, pour water, then wait.

### Motion Executive
**Meaning:** The component translating task plans into motion commands and monitoring execution.
**Usage:** "Motion executive dispatches waypoints and handles blocked-path recovery."
**Related:** Execution, Monitoring, Recovery
**Plain:** The part of a robot that turns a plan into actual movement commands, then watches the movement happen and reacts if something goes wrong.
**Simple:** The plan says go to the kitchen. The robot sends wheel commands, notices a chair blocking the hall, and steers around it.

## Safety Concepts

### Safety-Rated Stop
**Meaning:** A stop function meeting a defined safety integrity level, monitored by safety hardware/software.
**Usage:** "Safety-rated stop category 0 removes power instantly on intrusion."
**Related:** E-Stop, SIS, SIL, Category Stop
**Plain:** A stop function built and checked to meet a set safety reliability level, and watched by dedicated safety hardware or software so it keeps working when needed.
**Simple:** A worker steps into the robot's area and the arm halts, because a separate watcher circuit constantly checks the stop still works.

### Safety Integrity Level (SIL)
**Meaning:** A measure of safety function reliability (SIL 1-4) from IEC 61508.
**Usage:** "SIL 3 safety PLC gates the cell door interlock."
**Related:** PL, ISO 13849, Risk Reduction
**Plain:** A rating from 1 to 4, set by a standard called IEC 61508, for how reliable a safety function must be. Higher numbers mean stricter reliability.
**Simple:** A safety cutoff on a small fan needs only a low rating. The emergency brakes on a huge factory press need a higher one.

### Performance Level (PL)
**Meaning:** ISO 13849 categorization (a-e) of safety-related control reliability.
**Usage:** "PLd channel for the light curtain demands dual-channel architecture."
**Related:** SIL, ISO 13849, Category
**Plain:** A grade from a to e, set by the standard ISO 13849, for how reliably a machine's safety controls do their job. Grade e is the most reliable.
**Simple:** A simple door switch on a small machine might earn a low grade, while a doubled-up safety switch on a big press earns a high one.

### Safety Case
**Meaning:** A structured argument and evidence that a system is safe for its intended use.
**Usage:** "Safety case documents hazard analysis, mitigations, and residual risk."
**Related:** Assurance, Hazard, Certification
**Plain:** An organized written argument, backed by evidence like test results, showing that a system is safe enough for the job it was built for.
**Simple:** Before a robot bus carries riders, its makers hand over a binder: what could go wrong, how each risk is handled, and test proof.

### Hazard Analysis
**Meaning:** Systematic identification of hazards, hazardous events, and required risk reductions.
**Usage:** "Hazard analysis (FMEA/HAZOP) identified unexpected startup as top risk."
**Related:** FMEA, HAZOP, Risk Assessment
**Plain:** A careful, step-by-step search for everything that could cause harm, what events could lead to it, and how much each risk must be reduced.
**Simple:** Before opening a trampoline park, staff list every way someone could get hurt, like falling off the edge, and plan a fix for each.

### Risk Assessment
**Meaning:** Evaluating severity and probability of harm to determine required safety measures.
**Usage:** "Risk assessment per ISO 12100 sets the required PL for speed monitoring."
**Related:** Hazard, Severity, Probability, ISO 12100
**Plain:** Judging how badly someone could be hurt and how likely it is, then using that to decide what safety measures are needed.
**Simple:** A playground slide is tall and kids climb it daily, so the builders decide it needs side rails and soft ground.

### Safeguarding
**Meaning:** Technical measures (guards, light curtains, scanners) protecting people from hazards.
**Usage:** "Safeguarding with area scanners stops the AGV before contact."
**Related:** Guarding, Interlock, Light Curtain
**Plain:** Physical and electronic protections, like fences, light beams or sensors, that keep people away from dangerous machine parts or stop the machine in time.
**Simple:** A fence surrounds a robot arm, and a sensor at the gate stops the arm the moment someone opens it.

### Safety Scanner
**Meaning:** A safety-rated laser scanner creating protective and warning fields.
**Usage:** "Safety scanner's protective field triggers stop at 0.5 m."
**Related:** LiDAR, Protective Field, Warning Field
**Plain:** A laser sensor, built to safety standards, that watches the area around a machine. It sets a close zone that stops the machine and a wider zone that warns.
**Simple:** A person walks toward a warehouse cart: farther out it beeps a warning; one step closer, it stops completely.

### Light Curtain
**Meaning:** An optoelectronic guard emitting infrared beams detecting intrusion into a zone.
**Usage:** "Light curtain blanks during pallet passage but stops on person entry."
**Related:** Safeguarding, Intrusion Detection, Beams
**Plain:** A row of invisible light beams across an opening. When something breaks a beam, the guarded machine is told to stop.
**Simple:** A worker reaches into the machine's opening, the hand blocks the invisible beams, and the cutting blade stops right away.

### Interlock
**Meaning:** A device preventing operation unless guard conditions are satisfied (doors closed).
**Usage:** "Gate interlock prevents cell entry while the robot is energized."
**Related:** Guard Switch, Trapped Key, Safety
**Plain:** A device that lets a machine run only while safety conditions are met, such as its guard door being closed.
**Simple:** A microwave will not start while the door is open, and opening it mid-cooking stops it at once.

### Emergency Stop (E-Stop)
**Meaning:** A Category 0/1 stop initiated by a mushroom button cutting or braking drives. Category 0 cuts power at once; Category 1 brakes under control first and then cuts power.
**Usage:** "E-stop latching button resets only by deliberate twist-release."
**Related:** Safety-Rated Stop, Category 0, Mushroom
**Plain:** A big mushroom-shaped button that stops a machine fast. One type cuts power at once; the other brakes the machine in a controlled way first, then cuts power.
**Simple:** Someone slaps the big red button on a treadmill, and the belt halts and stays stopped until the button is twisted back out.

### Stop Category 0
**Meaning:** Immediate power removal causing uncontrolled coasting stop per IEC 60204-1.
**Usage:** "Stop category 0 is specified for the press where coasting is safe."
**Related:** Stop Category 1, Stop Category 2, Power Removal
**Plain:** A stop where a machine's power is cut immediately, so its moving parts simply coast or spin down to a halt with nothing slowing them on purpose.
**Simple:** You pull a blender's plug mid-blend, and the blade keeps spinning a moment before it slows to a stop on its own.

### Stop Category 1
**Meaning:** Controlled deceleration then power removal.
**Usage:** "Stop category 1 brakes the conveyor before power removal."
**Related:** Stop Category 0, Controlled Stop
**Plain:** A stop where the machine first slows down in a controlled way, and only after it has stopped is the power cut.
**Simple:** A bus driver brakes gently to a full stop, and only then turns off the engine.

### Reduced Speed Mode
**Meaning:** Operation at limited speed (e.g., 250 mm/s) allowing human presence in the workspace.
**Usage:** "Reduced speed mode with enabling device permits manual teaching."
**Related:** Collaborative, Speed Limit, Enabling Device
**Plain:** A setting where a robot moves only up to a low speed limit, so a person can safely be in its work area.
**Simple:** A worker walks up to teach a robot arm, and the arm switches to slow, gentle motions while she stands beside it.

### Enabling Device
**Meaning:** A hold-to-run switch (three-position) requiring continuous operator actuation for motion.
**Usage:** "Three-position enabling device stops motion on panic squeeze or release."
**Related:** Deadman Switch, Hold-to-Run, Teach Pendant
**Plain:** A hand switch that must be held in its middle position for the robot to move. Letting go or squeezing too hard stops it.
**Simple:** Holding the grip halfway, Sam jogs the robot arm. He startles and squeezes tight, and the arm freezes instantly.

### Power and Force Limiting (PFL)
**Meaning:** Inherently limiting contact force/pressure below injury thresholds per ISO/TS 15066.
**Usage:** "PFL permits hand-guided operation without fencing for light payloads."
**Related:** Collaborative Robot, ISO 15066, Contact Force
**Plain:** Building a robot so that if it bumps into a person, the push and pressure it can apply stay below levels known to cause injury.
**Simple:** A helper robot arm bumps Jo's elbow while passing her a part, and she barely feels a gentle nudge before it stops.

### Speed and Separation Monitoring (SSM)
**Meaning:** Dynamically adjusting robot speed based on distance to the nearest human.
**Usage:** "SSM slows the arm as the operator approaches within 200 mm."
**Related:** Collaborative, Proximity, Dynamic Speed
**Plain:** A robot keeps checking how far away the nearest person is and changes its speed to match, slowing as they get closer.
**Simple:** As Leo walks toward the robot arm, it moves slower and slower, then pauses when he's right beside it.

## Geofencing and Operational Design Domain

### Geofence
**Meaning:** A virtual geographic boundary restricting autonomous operation to an allowed area.
**Usage:** "Geofence polygon keeps delivery robots off the highway."
**Related:** Virtual Boundary, ODD, Containment
**Plain:** An invisible boundary drawn on a map that a self-driving machine is only allowed to work inside.
**Simple:** A rental scooter slows and stops when its rider tries to leave the park, because the park edge is its invisible border.

### Operational Design Domain (ODD)
**Meaning:** The conditions (weather, road, speed, geography) under which automation is designed to operate.
**Usage:** "ODD excludes heavy snow, limiting winter deployment."
**Related:** Geofence, Conditions, Scope
**Plain:** The set of conditions, like weather, road type, speed and location, that a self-driving system was built to handle. Outside these, it isn't meant to work.
**Simple:** A robot taxi drives you around sunny downtown, but it won't take rides on snowy mountain roads it wasn't built for.

### Minimum Risk Condition (MRC)
**Meaning:** A safe fallback state (stop, pull over) reached when the ODD is exited or a fault occurs.
**Usage:** "MRC for the shuttle is stopping in-lane with hazards flashing."
**Related:** Fallback, Safe Stop, ODD Exit
**Plain:** A safe resting state, such as stopped or pulled over, that a self-driving system moves to when a fault happens or conditions go beyond what it was built for.
**Simple:** A self-driving shuttle's camera fails, so it ends up parked at the roadside with its hazard lights blinking.

### Minimum Risk Manoeuvre (MRM)
**Meaning:** The strategy achieving MRC, e.g., controlled braking to stop.
**Usage:** "MRM brakes to a stop within the lane upon sensor failure."
**Related:** MRC, Fallback, Maneuver
**Plain:** The actions a self-driving system takes to reach its safe resting state, such as braking smoothly to a stop, after a fault or when it leaves its designed conditions.
**Simple:** A robot car's sensor breaks, so it signals, eases to the shoulder, and brakes gently until it stops.

### Out-of-ODD Detection
**Meaning:** Detecting exit from designed conditions and transitioning to fallback.
**Usage:** "Out-of-ODD detection hands control back 10 seconds before boundary exit."
**Related:** ODD, Boundary, Transition
**Plain:** A self-driving system noticing that conditions have moved outside what it was built to handle, then switching to a backup plan such as handing back control.
**Simple:** Heavy fog rolls in, the self-driving car notices, chimes, and asks the driver to take the wheel.

### Virtual Barrier
**Meaning:** A software-defined keep-out zone treated like a physical wall by the planner.
**Usage:** "Virtual barrier around the charging dock prevents accidental entry."
**Related:** Keep-out Zone, Geofence, Planner Constraint
**Plain:** A no-go area drawn in software that a robot's route planner treats exactly like a real wall, even though nothing is physically there.
**Simple:** You draw a line on the app across the kitchen doorway, and the robot vacuum turns back there as if a wall stood in the way.

### Keep-out Zone
**Meaning:** A mapped region the robot must never enter (e.g., pedestrian-only).
**Usage:** "Keep-out zones polygonal exclusion is loaded into the costmap."
**Related:** Exclusion Zone, Virtual Barrier
**Plain:** An area marked on a robot's map that it must never enter, such as a space reserved for people walking.
**Simple:** A delivery robot rolls along the sidewalk but never crosses into the playground marked off on its map.

## Verification and Testing

### Hardware-in-the-Loop (HIL)
**Meaning:** Testing real hardware (ECU, controller) against simulated physics/environment in real time.
**Usage:** "HIL rig runs the motor controller against a simulated gearbox load."
**Related:** SIL, MIL, Real-time Simulation, Test Bench
**Plain:** Testing a real piece of hardware, such as a controller board, by connecting it to a computer that pretends to be the rest of the machine and its world, live.
**Simple:** A real car brain sits on a desk, wired to a computer that pretends to be a whole car driving up a hill.

### Software-in-the-Loop (SIL)
**Meaning:** Testing software/hosted algorithms against simulated models without target hardware.
**Usage:** "SIL runs nightly regression on the full autonomy stack in the cloud."
**Related:** HIL, MIL, Simulation
**Plain:** Testing a program by running it against a computer simulation of the machine and its surroundings, without needing the real hardware.
**Simple:** A robot's driving program steers a cartoon robot through a pretend city on a laptop, long before any real robot exists.

### Model-in-the-Loop (MIL)
**Meaning:** Testing a model (Simulink etc.) in simulation before code generation.
**Usage:** "MIL validates the control algorithm before autocode generation."
**Related:** SIL, HIL, Model-based
**Plain:** Testing a machine's design, written as a math model, in a computer simulation before it is turned into the actual code that will run on a device.
**Simple:** Before writing any real code, engineers run a car's cruise-control design on a computer and watch it keep a pretend car at steady speed.

### Simulation-to-Real Transfer (Sim2Real)
**Meaning:** Deploying policies/models trained in simulation onto real hardware.
**Usage:** "Sim2real gap from friction mismatch caused grasp failures on hardware."
**Related:** Domain Randomization, Reality Gap, Deployment
**Plain:** Taking a robot's learned behavior that was trained in a computer simulation and using it on a real physical robot.
**Simple:** A robot hand learns to grab cups in a video-game world, then the same skill is loaded into a real robot hand.

### Domain Randomization
**Meaning:** Training in simulation with randomized parameters to generalize to real-world variation.
**Usage:** "Domain randomization over mass and friction bridged the sim2real gap."
**Related:** Sim2Real, Robustness, Training
**Plain:** Training a robot in simulation while randomly changing things like weight, friction or lighting, so what it learns still works amid real-world variety.
**Simple:** A virtual robot practices picking up boxes that are sometimes heavy, sometimes slippery, sometimes dim, so real boxes don't surprise it.

### Reality Gap
**Meaning:** Performance discrepancy between simulation and reality due to modeling mismatches.
**Usage:** "Reality gap from unmodeled cable forces degraded manipulation success."
**Related:** Sim2Real, Modeling Error, Transfer
**Plain:** The difference between how well something works in a computer simulation and how well it works in real life, caused by the simulation not matching reality exactly.
**Simple:** A robot stacks blocks perfectly in a video game, but real blocks are slightly slippery, and its tower keeps toppling.

### Digital Twin
**Meaning:** A virtual replica continuously synchronized with the physical system's state.
**Usage:** "Digital twin mirrors fleet battery and wear for predictive maintenance."
**Related:** Simulation, Synchronization, Twin
**Plain:** A virtual copy of a real machine or system that keeps updating to match the real one's current condition.
**Simple:** A screen shows a cartoon of each delivery robot, and when a real one's battery drops, its cartoon's battery drops too.

### Field Testing
**Meaning:** Operating the system in its real deployment environment under supervision.
**Usage:** "Field testing across 20 warehouse sites exposed lighting edge cases."
**Related:** Real-world, Deployment, Validation
**Plain:** Running a system in the real place it will be used, with people watching closely, to see how it behaves there.
**Simple:** Before launch, a team follows their new robot around a real grocery store, watching how it handles shoppers and spills.

### Test Scenario
**Meaning:** A defined situation (actors, conditions, pass criteria) for evaluating behavior.
**Usage:** "Test scenario 'unprotected left turn' runs 200 variations nightly."
**Related:** Scenario-based Testing, Coverage
**Plain:** A described situation for testing, listing who or what is involved, the conditions, and what counts as passing.
**Simple:** Test: a ball rolls into the street on a rainy day. Pass if the robot car stops before reaching it.

### Shadow Mode
**Meaning:** Running autonomy passively on live data without actuating, comparing its decisions to the driver/human.
**Usage:** "Shadow mode over 10 million km predicted 47 potential disengagements."
**Related:** Offline Evaluation, Prediction, Fleet Data
**Plain:** A self-driving system runs quietly on live data without controlling anything, and its choices are compared with what the human driver actually did.
**Simple:** While Ana drives, the car's hidden autopilot silently notes, 'I would have braked here,' and compares that with what she did.

### Disengagement
**Meaning:** Human takeover (or system abort) ending autonomous operation, often logged as a safety metric.
**Usage:** "Disengagement rate fell to 1 per 10,000 miles after planner tuning."
**Related:** Takeover, Intervention, Metric
**Plain:** When a person takes over from a self-driving system, or the system shuts itself off, ending self-driving mode. These events are often counted to track safety.
**Simple:** The robot car hesitates at a construction zone, so the safety driver grabs the wheel, and the trip log notes one takeover.

### Closed Course Testing
**Meaning:** Testing on a controlled proving ground/track replicating operational scenarios safely.
**Usage:** "Closed course testing validates emergency maneuvers before public roads."
**Related:** Proving Ground, Controlled, Tracks
**Plain:** Testing on a private track or proving ground set up to copy real-world situations, so tests can happen without public danger.
**Simple:** On a fenced test track, a robot car swerves around a cardboard kid that pops out, with no real people anywhere near.

### Regression Testing
**Meaning:** Re-running test suites after changes to ensure no previously passing behavior broke.
**Usage:** "Regression testing on 5,000 scenarios gates every software release."
**Related:** CI/CD, Test Suite, Release Gate
**Plain:** After any change, the existing tests are all run again to make sure nothing that used to work has stopped working.
**Simple:** After fixing the robot's turning, the team reruns every old test and finds it now bumps doors it used to avoid.

## Failsafe and Redundancy

### Failsafe
**Meaning:** Design ensuring failures lead to a safe state (e.g., brakes engage on power loss).
**Usage:** "Fail-safe brakes spring-engage on power or signal loss."
**Related:** Fail-operational, Safe State, Redundancy
**Plain:** Designing a machine so that when something breaks, it ends up in a safe condition rather than a dangerous one, such as brakes clamping on when power is lost.
**Simple:** The power cuts out in a building, and the elevator's spring brakes snap on, holding the car still between floors.

### Fail-Operational
**Meaning:** Continued (degraded) operation after a single fault, via redundancy.
**Usage:** "Fail-operational steering uses dual motors and power feeds for ASIL D."
**Related:** Failsafe, Redundancy, Degraded Mode
**Plain:** A system keeps working, maybe with less ability, after one part fails, because a backup part takes over.
**Simple:** One of a drone's two batteries dies mid-flight, and it keeps flying on the other one, just a bit slower.

### Redundancy
**Meaning:** Duplicate components/paths so a single fault does not cause loss of function/safety.
**Usage:** "Redundancy in power supplies keeps the controller alive through a battery fault."
**Related:** Dual Channel, Voting, Fault Tolerance
**Plain:** Having extra copies of parts or paths so that if one fails, the job still gets done and safety is kept.
**Simple:** A robot has two batteries. One dies, and the robot keeps running on the second without even pausing.

### Voting (2oo3)
**Meaning:** Triple modular redundancy selecting the majority value among three channels.
**Usage:** "2oo3 voting on IMUs rejects a single faulty gyro drift."
**Related:** TMR, Majority, Fault Tolerance
**Plain:** Three copies of a part each give an answer, and the system uses whichever answer at least two of them agree on, ignoring the odd one out.
**Simple:** Three thermometers read 20, 20 and 45 degrees. The robot trusts 20, because two agree, and ignores the broken one.

### Degraded Mode
**Meaning:** Reduced-capability operation following a fault while maintaining safety.
**Usage:** "Degraded mode limits speed to 5 km/h on single-lidar operation."
**Related:** Fallback, Limp Home, Reduced Capability
**Plain:** After a fault, a system keeps running with reduced abilities, such as a lower speed, while still staying safe.
**Simple:** One of a robot's eyes breaks, so it creeps along slowly using the other, instead of stopping completely.

### Watchdog
**Meaning:** A timer monitoring software liveness, resetting or forcing safe state on timeout.
**Usage:** "Hardware watchdog forces brake engagement if the planner stalls."
**Related:** Heartbeat, Liveness, Timeout
**Plain:** A timer that a program must keep resetting to show it is still running. If the timer runs out, the system restarts or switches to a safe condition.
**Simple:** A robot's brain usually taps a timer every moment. It freezes, the timer runs out, and the wheels' brakes clamp on.

### Heartbeat Monitor
**Meaning:** Periodic liveness signal whose absence triggers a fault response.
**Usage:** "Heartbeat monitor detects a crashed perception node within 100 ms."
**Related:** Watchdog, Liveness, Health Monitoring
**Plain:** A part of a system sends a regular 'I'm alive' signal. If the signal stops arriving, something treats that as a failure and responds.
**Simple:** A camera unit pings 'still here' again and again. The pings stop, and the robot instantly marks the camera as broken.

### Health Monitoring
**Meaning:** Continuous checking of subsystem status to detect faults and trigger mitigation.
**Usage:** "Health monitoring flags overheating drives before thermal shutdown."
**Related:** Diagnostics, Fault Detection, PHM
**Plain:** Constantly checking how each part of a system is doing, to spot problems early and set off a response before they cause harm.
**Simple:** The robot's dashboard sees a wheel motor getting hotter and hotter, and warns the crew before it overheats.

### Built-In Self-Test (BIST)
**Meaning:** Automated internal tests run at startup/periodically verifying hardware integrity.
**Usage:** "BIST at boot verifies IMU, encoder, and memory before motion allowed."
**Related:** POST, Diagnostics, Startup Test
**Plain:** Automatic checks a device runs on its own parts, at startup or from time to time, to confirm its hardware still works properly.
**Simple:** Each morning, a robot wiggles its wheels, checks its sensors and memory, and only starts moving once everything passes.

### Power-On Self-Test (POST)
**Meaning:** Tests executed at power-up ensuring hardware is functional before operation.
**Usage:** "POST failure blocks autonomy engagement."
**Related:** BIST, Startup, Pre-operation Check
**Plain:** Checks a device runs right when it is switched on, making sure its hardware works before it starts its normal job.
**Simple:** You switch on a computer, it beeps once after checking its memory and keyboard, then starts up.

## Human Factors and Collaboration

### Collaborative Robot (Cobot)
**Meaning:** A robot designed for direct human collaboration without traditional guarding under ISO 10218/TS 15066.
**Usage:** "Cobot arm assists assembly with force-limited joints."
**Related:** PFL, SSM, Hand-guided
**Plain:** A robot built to work right next to people without the usual safety fences, designed to meet the standards for working safely alongside humans.
**Simple:** A small robot arm on the workbench holds a part steady while Kim screws it together beside it.

### Hand Guiding
**Meaning:** Physically leading the robot by hand to teach poses/trajectories.
**Usage:** "Hand guiding records the weld path by demonstration."
**Related:** Kinesthetic Teaching, Demonstration, Lead-through
**Plain:** A person physically grabs the robot and moves it by hand to show it the positions or paths it should remember.
**Simple:** Raj grabs a robot arm's handle and drags it along a seam, and the arm remembers that exact path.

### Lead-Through Programming
**Meaning:** Teaching by physically moving the robot through desired motions.
**Usage:** "Lead-through programming is intuitive for spray painting paths."
**Related:** Hand Guiding, Teach Pendant, Demonstration Learning
**Plain:** Programming a robot by physically moving it through the motions you want, so it records and can repeat them.
**Simple:** A painter slowly sweeps the robot's spray nozzle across a car door once, and the robot repeats that motion on every door.

### Teach Pendant
**Meaning:** A handheld operator device for jogging, programming, and monitoring a robot.
**Usage:** "Teach pendant enabling switch must be held during manual jogging."
**Related:** Operator Panel, Jog, Programming
**Plain:** A handheld control unit that a worker uses to move a robot step by step, program it and check what it is doing.
**Simple:** Holding a tablet-like controller, Ellie taps arrows to nudge the robot arm left, then saves that spot.

### Operator Training
**Meaning:** Structured instruction ensuring safe and competent robot operation.
**Usage:** "Operator training certifies staff before unsupervised cell access."
**Related:** Competency, Certification, Procedure
**Plain:** Organized lessons that teach people to run a robot safely and skillfully.
**Simple:** Before using the factory robot alone, new workers practice with an instructor, learning the stop button and safe zones.

### Situational Awareness
**Meaning:** The operator/system understanding of current environment state and risks.
**Usage:** "Situational awareness display highlights blind spots and sensor health."
**Related:** Perception, HMI, Monitoring
**Plain:** Understanding what is happening around you right now, including the risks, whether that understanding belongs to a person or a machine.
**Simple:** A forklift driver notices people walking behind the shelf and a slippery spot ahead, and slows down.

### Remote Operator Station
**Meaning:** A console providing teleoperation/video/telemetry for supervising autonomous systems.
**Usage:** "Remote operator station oversees the delivery fleet across three cities."
**Related:** Teleoperation, Fleet Management, Supervision
**Plain:** A control desk where a person can drive robots remotely, watch their video and see their status readings, to supervise robots that mostly run themselves.
**Simple:** At a desk full of screens, one worker watches camera feeds from a dozen delivery robots and helps one that's stuck.

### Human-Machine Interface (HMI)
**Meaning:** The interface through which humans monitor and interact with the system.
**Usage:** "HMI touchscreen shows map, battery, and fault banners."
**Related:** UI, Dashboard, Operator
**Plain:** The screens, buttons and displays that people use to watch a machine and tell it what to do.
**Simple:** A robot's touchscreen shows its map and battery level, and you tap 'go home' to send it to charge.

## Standards and Compliance

### ISO 10218
**Meaning:** The international safety standard for industrial robots, with part 1 for the robot and part 2 for applications and cells. The 2025 edition added more explicit safety functions and took in the rules for collaborative use from ISO/TS 15066.
**Usage:** "Check the cell against ISO 10218-2 from 2025, the old edition said less about collaborative use."
**Related:** Industrial Robot Safety, ANSI/RIA
**Plain:** The international safety standard for industrial robots and the work areas built around them.
**Simple:** Before a factory switches on a new robot arm, inspectors check its fences and stop buttons against one official robot safety rulebook.

### ISO/TS 15066
**Meaning:** A 2016 technical specification for collaborative robots, best known for its force and pressure limits per body region. Its content has been taken into the 2025 edition of ISO 10218.
**Usage:** "ISO/TS 15066 table sets quasi-static contact force limits per body region."
**Related:** Cobot, PFL, Biomechanical Limits
**Plain:** A technical rulebook on how robots and people can safely work together, including how hard a robot may press on different body parts. Its rules are now part of the main robot safety standard.
**Simple:** A rulebook says a helper robot may push gently on a hand but much more softly on a face, so it is set accordingly.

### ISO 12100
**Meaning:** General safety of machinery standard defining risk assessment and reduction process.
**Usage:** "ISO 12100 risk assessment precedes detailed robot-specific standards."
**Related:** Risk Assessment, Machinery Safety
**Plain:** A general safety standard for all kinds of machines. It lays out the process for judging risks and then reducing them.
**Simple:** Before building any new machine, from a mixer to a robot, the makers follow one rulebook: find dangers, rate them, reduce them.

### IEC 61508
**Meaning:** The functional safety umbrella standard defining SIL levels for E/E/PE systems.
**Usage:** "IEC 61508 SIL 2 lifecycle applies to the safety controller."
**Related:** SIL, Functional Safety
**Plain:** The broad international standard for safety features built from electronics and software. It defines the safety ratings called SIL 1 to 4.
**Simple:** A team building a safety controller follows one master rulebook that says how carefully each step must be checked.

### ISO 26262
**Meaning:** The automotive functional safety standard for road vehicle E/E systems (ASIL A-D).
**Usage:** "Steering-by-wire ASIL D requires redundant architecture and FMEDA."
**Related:** ASIL, Automotive Safety, Functional Safety
**Plain:** The car industry's safety standard for the electronic systems in road vehicles. It sorts safety goals into levels A to D, called ASIL.
**Simple:** Engineers designing a car's electronic brakes follow a car-specific rulebook that tells them how strict their checking must be.

### ASIL (Automotive Safety Integrity Level)
**Meaning:** Automotive risk classification A-D determining rigor of safety lifecycle activities.
**Usage:** "ASIL D for braking demands the highest verification coverage."
**Related:** ISO 26262, SIL, Hazard Classification
**Plain:** A car-industry risk grade from A to D. The higher the grade, the more careful the design, checking and testing must be.
**Simple:** A car's radio volume gets a low grade or none. Its brakes get the top grade and need far more testing.

### UL 4600
**Meaning:** Standard for safety of autonomous products emphasizing claims-based assurance.
**Usage:** "UL 4600 safety case structures autonomy evidence for certification."
**Related:** Autonomous Product Safety, Safety Case
**Plain:** A safety standard for self-driving and other autonomous products. It focuses on making clear safety claims and backing each one with evidence.
**Simple:** A robot-car company writes, 'Our car stops for walkers,' then attaches test results proving it, as the rulebook requires.

### Machinery Directive
**Meaning:** The EU directive 2006/42/EC on the safety of machinery and its CE marking. Regulation (EU) 2023/1230 replaces it from 20 January 2027 and adds rules on software, cybersecurity and self-changing behavior.
**Usage:** "Machines we place on the market after 20 January 2027 fall under the new regulation, not the Machinery Directive."
**Related:** CE Marking, EU Regulation, Compliance
**Plain:** The European Union law on machine safety and the CE mark. A new regulation replaces it in January 2027.
**Simple:** Before selling a packing robot in Europe, a company must show it meets the region's machine safety rules.

### CE Marking
**Meaning:** Declaration that a product meets EU health, safety, and environmental requirements.
**Usage:** "CE marking enables free movement of the robot within the EEA."
**Related:** EU, Conformity, Technical File
**Plain:** A mark on a product declaring that it meets the European Union's health, safety and environmental requirements.
**Simple:** You flip over a phone charger and see a small 'CE' printed on it, showing it meets Europe's safety rules.

## Operational Safety

### Safe State
**Meaning:** The system's lowest-risk condition (stopped, brakes engaged, power removed).
**Usage:** "Fault transitions the vehicle to safe state within the lane."
**Related:** Failsafe, MRC, Stop
**Plain:** The least risky condition a system can be in, such as stopped, with brakes on and power cut.
**Simple:** When anything goes wrong, a robot arm freezes in place, locks its brakes, and turns its motors off.

### Safe Torque Off (STO)
**Meaning:** A drive safety function preventing torque generation (IEC 61800-5-2).
**Usage:** "STO input opens gate switches removing motor torque."
**Related:** Drive Safety, Power Removal, IEC 61800
**Plain:** A safety feature in a motor's drive that stops the motor from producing any turning force, so it cannot push or spin anything.
**Simple:** A guard door opens, and the robot's motors instantly lose all their pushing power, though the arm isn't braked.

### Safe Stop 1 (SS1)
**Meaning:** Monitored deceleration followed by STO.
**Usage:** "SS1 ramps the axis down under monitoring before STO."
**Related:** STO, Controlled Stop
**Plain:** The machine slows down while safety parts watch the slowdown, then the motors' turning force is cut off completely.
**Simple:** A conveyor belt slows to a stop under watch, and once still, its motor's power to turn is switched off.

### Safely Limited Speed (SLS)
**Meaning:** A safety function monitoring speed does not exceed a configured limit.
**Usage:** "SLS limits teach-mode speed to 250 mm/s with dual encoders."
**Related:** Reduced Speed, Monitoring, Safety Function
**Plain:** A safety feature that keeps checking a machine's speed and makes sure it never goes faster than a set limit.
**Simple:** While a worker is nearby, the robot arm is held to a slow crawl, and a safety checker stops it if it speeds up.

### Safely Limited Position (SLP)
**Meaning:** A safety function restricting axis/arm position envelope.
**Usage:** "SLP virtual fencing keeps the elbow out of the operator zone."
**Related:** Position Monitoring, Envelope, Virtual Wall
**Plain:** A safety feature that keeps a robot arm or axis within a set space, stopping it from moving beyond those limits.
**Simple:** A robot arm is told it may never swing past the yellow line, so it stops before reaching the worker's side.

### Category 2 Stop
**Meaning:** Controlled stop with power maintained available for immediate restart (IEC 60204-1).
**Usage:** "Category 2 stop holds position under servo brakes energized."
**Related:** Stop Category 0/1, Power Maintained
**Plain:** A stop where the machine slows down under control and comes to rest, but keeps its power on so it can start again right away.
**Simple:** A paused robot arm holds perfectly still mid-air with motors still powered, ready to continue the instant you press go.

### Restart Interlock
**Meaning:** Preventing automatic restart after stop/fault; requiring deliberate reset action.
**Usage:** "Restart interlock requires button press after guard closure."
**Related:** Manual Reset, Anti-restart, Interlock
**Plain:** After a machine stops, it won't start up again by itself. A person must deliberately reset it, for example by pressing a button.
**Simple:** You close the safety gate, but the robot stays still until you walk to the panel and press the green reset button.

### Muting
**Meaning:** Temporary automatic suspension of a safeguarding device during normal material passage.
**Usage:** "Muting sensors let pallets pass the light curtain without stopping."
**Related:** Blanking, Light Curtain, Material Flow
**Plain:** A safety sensor is briefly and automatically switched off while normal material passes through, so the machine doesn't stop for it.
**Simple:** A box on a conveyor passes through the light beams without stopping the line, but a hand reaching in stops it.

### Blanking
**Meaning:** Suppressing a defined portion of a safety scanner/curtain field.
**Usage:** "Blanking ignores the robot's own mast in the scanner field."
**Related:** Muting, Field Suppression
**Plain:** Telling a safety scanner or light curtain to ignore one set part of the area it watches.
**Simple:** A light beam guard ignores the spot where a fixed metal bar always sits, but still stops for anything else.

### Trapped Key Interlock
**Meaning:** Mechanical key-transfer system ensuring sequential safe access (power key trapped until safe).
**Usage:** "Trapped key releases the gate key only after drives reach zero speed."
**Related:** Interlock, Key Transfer, Mechanical Safety
**Plain:** A system of physical keys that must be passed from lock to lock in order, so a key to a danger area is freed only once things are safe.
**Simple:** The gate key stays locked in the control box until the machine is switched off and stops spinning; then it releases.

## Risk and Reliability

### Mean Time Between Failures (MTBF)
**Meaning:** Expected operating time between failures, a reliability metric.
**Usage:** "MTBF of 50,000 hours for the drive electronics."
**Related:** Reliability, MTTF, Failure Rate
**Plain:** The average time a device runs between one failure and the next, used to describe how reliable it is.
**Simple:** One brand of robot wheel runs a long stretch of daily driving before breaking; another brand breaks after a much shorter stretch.

### Mean Time To Repair (MTTR)
**Meaning:** Average time to restore a failed system to operational condition.
**Usage:** "MTTR target of 30 minutes via modular line-replaceable units."
**Related:** Maintainability, Repair, Availability
**Plain:** The average time it takes to fix something that broke and get it working again.
**Simple:** A robot's wheel breaks, the crew swaps in a spare, and the robot rolls back to work. The average swap time is the number.

### Availability
**Meaning:** Probability the system is operational when needed (MTBF/(MTBF+MTTR)).
**Usage:** "Fleet availability of 99.5 percent meets the service contract."
**Related:** MTBF, MTTR, Uptime
**Plain:** The chance that a system is working when you need it, based on how long it runs between failures and how long repairs take.
**Simple:** A ride is rarely broken and gets fixed fast, so nearly every time you visit the park, it's running.

### Failure Rate (λ)
**Meaning:** Failures per unit time for a component population.
**Usage:** "Failure rate of 10 FIT for the motor driver."
**Related:** FIT, MTBF, Reliability
**Plain:** How often parts of a certain kind fail over time, counted across a whole group of those parts.
**Simple:** Out of a big box of identical motors, a few stop working every year, and that steady count is tracked.

### FIT (Failures in Time)
**Meaning:** Failures per billion device-hours, a component reliability unit.
**Usage:** "100 FIT translates to roughly 1 failure per 1.14 million hours per unit."
**Related:** Failure Rate, Reliability Data
**Plain:** A unit for how often parts fail: the number of failures expected per billion hours of running, counted across a group of parts.
**Simple:** Run a thousand identical chips for a long time, count the breakdowns, and scale that count to every billion hours of running.

### FMEDA
**Meaning:** Failure Modes, Effects and Diagnostics Analysis quantifying failure rates and diagnostic coverage.
**Usage:** "FMEDA proves the ASIL D diagnostic coverage above 99 percent."
**Related:** FMEA, Diagnostics, Safe Failure Fraction
**Plain:** FMEDA checks how likely a robot is to fail and how well it can detect those failures. It uses numbers to show the robot's reliability and safety.
**Simple:** A robot arm moves parts. If a sensor breaks, FMEDA finds out how often that happens and if the robot notices.

### FMEA (Failure Mode and Effects Analysis)
**Meaning:** Systematic analysis of failure modes, effects, and mitigations.
**Usage:** "FMEA rated undetected encoder slip as highest RPN."
**Related:** FMEDA, Hazard Analysis, Risk Priority
**Plain:** A step-by-step review of every way each part might fail, what would happen if it did, and how to prevent or handle it.
**Simple:** A team lists each bike part: 'Chain snaps, rider falls, add a chain check,' then rates each problem.

### Diagnostic Coverage
**Meaning:** The fraction of dangerous failures detected by diagnostics.
**Usage:** "Diagnostic coverage of 90 percent is required for SIL 2 hardware."
**Related:** FMEDA, Detection, Safety
**Plain:** The share of dangerous failures that a system's built-in self-checks can catch.
**Simple:** Out of ten ways a robot's brake could secretly fail, its self-checks notice nine, so one could slip by unnoticed.

### Safe Failure Fraction (SFF)
**Meaning:** Proportion of safe plus detected dangerous failures in a safety subsystem.
**Usage:** "SFF above 90 percent supports Type B SIL 2 with HFT 0."
**Related:** SIL, FMEDA, Hardware Fault Tolerance
**Plain:** The share of failures in a safety part that are either harmless or dangerous but caught by its checks.
**Simple:** Most ways a gate sensor can break either leave it stuck safely closed or set off an alarm, so few failures go unnoticed.

### Hardware Fault Tolerance (HFT)
**Meaning:** Number of faults a subsystem tolerates while retaining its safety function.
**Usage:** "HFT 1 via dual-channel architecture tolerates one fault."
**Related:** Redundancy, SIL, Channels
**Plain:** The number of faults a safety part can have while still doing its safety job.
**Simple:** A robot has two stop switches wired side by side. One breaks, and the other still stops the robot.

### imitation learning (learning from demonstration, behavior cloning)
**Meaning:** Training a robot policy from expert demonstrations instead of a hand-written reward; behavior cloning is the simplest form, using supervised learning on state-action pairs. It suffers from compounding errors when the robot drifts off the demonstrated states.
**Usage:** "We collected a hundred teleop demos and trained a behavior cloning policy for the pick task."
**Related:** reinforcement learning, policy, teleoperation, distribution shift
**Plain:** Teaching a robot a skill by showing it examples of a person doing the task, which it then learns to copy.
**Simple:** Like learning to fold shirts by watching someone fold a hundred of them and copying their moves.

### perception stack (robot perception)
**Meaning:** The set of software modules that turn raw sensor data from cameras, LiDAR, radar and IMUs into a usable model of the world, such as detected objects, segmentation, tracks and occupancy maps, for planning and control.
**Usage:** "The planner is fine; the perception stack is dropping pedestrians at the edge of the LiDAR range."
**Related:** sensor fusion, object detection, SLAM, LiDAR
**Plain:** The part of a robot's software that makes sense of what its cameras and sensors pick up, turning it into objects and obstacles.
**Simple:** Like your eyes and brain turning light into "there's a chair two steps ahead".

### cycle time (robot cycle time)
**Meaning:** The time a robot or cell takes to complete one full repetition of its task, such as pick, place and return. It sets throughput and is a primary target when tuning motions, speeds and path blending.
**Usage:** "We shaved 0.4 seconds off cycle time by blending the approach move into the place."
**Related:** throughput, takt time, robot cell (workcell), trajectory planning
**Plain:** How long a robot takes to do its job once, start to finish, before beginning again. Shorter times mean more items per hour.
**Simple:** Like timing how long a barista takes to make one coffee and be ready for the next.

### multi-robot coordination (robot fleet management)
**Meaning:** Coordinating many robots that share a workspace by allocating tasks, planning paths that avoid conflicts and deadlocks, and managing traffic at intersections and chargers, usually through a central fleet manager or decentralised negotiation.
**Usage:** "The fleet manager reserves the aisle so two AMRs never meet head-on."
**Related:** Multi-Agent Path Finding (MAPF), task allocation, mobile robot (AMR, AGV), deadlock
**Plain:** Organising a group of robots so they share out jobs and move around each other without collisions or getting stuck.
**Simple:** Like air traffic control assigning runways and routes so planes never block each other.

### sense-plan-act pipeline (perception-planning-control, autonomy stack)
**Meaning:** The classic layered architecture of an autonomous robot: perception turns sensor data into a world model, planning decides the path or actions, and control turns that plan into actuator commands, repeated in a loop.
**Usage:** "The jitter starts in perception, not control; the whole autonomy stack is just amplifying a bad pose."
**Related:** perception stack (robot perception), motion planning, controller, localization
**Plain:** The basic loop a self-driving robot follows: notice what is around it, decide what to do, then move its motors to do it, over and over.
**Simple:** Like crossing a road: look both ways, decide when to go, then walk.

### robot cell (workcell)
**Meaning:** A defined, usually fenced or sensor-guarded area containing one or more industrial robots with their tooling, fixtures and safety devices, laid out to perform a specific production task.
**Usage:** "The light curtain on the cell door stops the robot the moment someone steps in."
**Related:** cycle time (robot cycle time), safety-rated monitored stop, light curtain, end effector
**Plain:** A walled-off work area where an industrial robot and its tools do one job, with guards to keep people safe.
**Simple:** Like a kitchen station with its own counter, tools and a gate so no one wanders in while knives are moving.

### robot learning
**Meaning:** The field of training robot behaviour from data rather than hand-coding it, using reinforcement learning in simulation or the real world, imitation of demonstrations, and large pretrained models, often with sim-to-real transfer.
**Usage:** "We switched the grasping from hand-tuned heuristics to robot learning with a few thousand sim episodes."
**Related:** Reinforcement learning (RL), imitation learning (learning from demonstration, behavior cloning), sim-to-real transfer, policy (reinforcement learning policy)
**Plain:** Teaching robots skills by letting them learn from practice or from watching examples, instead of programming every move by hand.
**Simple:** Like a child learning to ride a bike by trying and wobbling, not by reading a manual.

### trajectory prediction (motion forecasting)
**Meaning:** Predicting the likely future paths of other agents, such as vehicles, cyclists and pedestrians, over the next few seconds, often as several possible futures with probabilities, so the planner can avoid conflicts.
**Usage:** "Trajectory prediction gave the cyclist a 30 percent chance of turning left, so the planner keeps a wider gap."
**Related:** perception stack (robot perception), motion planning, multi-modal prediction, autonomous vehicle
**Plain:** Guessing where nearby people and vehicles will move in the next few seconds, so a self-driving machine can plan around them.
**Simple:** Like a goalkeeper reading a striker's run to guess where the ball will go.

### VLA (vision-language-action model)
**Meaning:** A foundation model that takes camera images and a natural-language instruction and directly outputs robot actions, typically built by extending a pretrained vision-language model with an action decoder or action tokens.
**Usage:** "The VLA generalises to 'put the red cup in the sink' even though we never trained on that cup."
**Related:** Foundation model, vision-language model (VLM), diffusion policy, action chunking
**Plain:** A large AI model that looks through a robot's camera, reads a spoken or written instruction, and decides the robot's movements directly.
**Simple:** Like telling a helper "pass me the blue mug" and they spot it and hand it over.

### action chunking
**Meaning:** A robot policy technique that predicts a short sequence of future actions at once rather than one action per step, then executes or blends the chunk, which reduces compounding errors and produces smoother motion.
**Usage:** "With action chunking of 50 steps the arm stopped jittering between camera frames."
**Related:** imitation learning (learning from demonstration, behavior cloning), diffusion policy, VLA (vision-language-action model), policy (reinforcement learning policy)
**Plain:** Letting a robot plan its next several moves together instead of deciding each tiny move separately, which makes motion smoother.
**Simple:** Like a pianist reading a whole phrase ahead rather than one note at a time.

### Autoware / Apollo (open-source autonomous driving stacks)
**Meaning:** Full open-source software stacks for self-driving vehicles covering localization, perception, prediction, planning and control. Autoware is built on ROS 2; Apollo is a separate platform with its own middleware.
**Usage:** "We prototyped on Autoware so we got localization and planning nodes out of the box."
**Related:** sense-plan-act pipeline (perception-planning-control, autonomy stack), ROS 2, autonomous vehicle, localization
**Plain:** Free, ready-made software packages containing all the main parts a self-driving car needs, from seeing the road to steering.
**Simple:** Like a complete starter kit for a model car that already includes the motor, wheels and remote.

### diffusion policy
**Meaning:** A robot control policy that generates action sequences with a denoising diffusion model conditioned on observations, which handles multi-modal demonstrations well and is commonly trained by imitation learning.
**Usage:** "The diffusion policy learned both ways around the obstacle instead of averaging them into a crash."
**Related:** Diffusion model, imitation learning (learning from demonstration, behavior cloning), action chunking, policy (reinforcement learning policy)
**Plain:** A way of controlling a robot that starts from random movements and gradually refines them into a sensible plan, learned from example demonstrations.
**Simple:** Like a sketch that starts as scribbles and is refined, stroke by stroke, into a clear drawing.

### autonomous docking (auto-docking, charging dock)
**Meaning:** A mobile robot behaviour that navigates back to a charging station and aligns precisely with its contacts or connector, often using fiducial markers, infrared beacons or lidar features for the final approach.
**Usage:** "Auto-docking misses by a few centimetres, so we added an AprilTag on the dock for the last metre."
**Related:** mobile robot (AMR, AGV), fiducial marker, localization, navigation stack
**Plain:** A robot driving itself back to its charger and lining up exactly with the charging plugs, without human help.
**Simple:** Like a robot vacuum heading home to its base when the battery runs low.

### reward shaping
**Meaning:** Adding extra reward terms to a reinforcement learning problem, such as progress toward a goal, to give the agent denser feedback and speed up learning. Poorly designed shaping can change the optimal behaviour or invite reward hacking.
**Usage:** "Sparse success reward wasn't learning, so we shaped it with distance-to-object, carefully."
**Related:** reward function (reward), Reinforcement learning (RL), Reward hacking, potential-based shaping
**Plain:** Giving a learning program small bonuses for steps in the right direction, not just for the final goal, so it learns faster.
**Simple:** Like saying "warmer, warmer" in a hide-and-seek game instead of only cheering at the end.

### swarm robotics
**Meaning:** An approach where many simple robots coordinate using local sensing and simple rules, without a central controller, so useful group behaviour such as flocking, coverage or construction emerges and survives individual robot failures.
**Usage:** "There's no leader drone; the swarm keeps spacing using only neighbour distances."
**Related:** multi-robot coordination (robot fleet management), emergent behavior, decentralized control, flocking
**Plain:** Using lots of simple robots that each follow a few basic rules, so together they achieve a bigger task without a leader.
**Simple:** Like ants building a nest: no ant has the plan, but the group still builds it.

### world model
**Meaning:** A learned model that predicts how an environment will change in response to actions, letting an agent plan or train by imagining outcomes instead of trying everything in the real world.
**Usage:** "We train the policy inside the world model and only fine-tune on the real robot."
**Related:** model-based reinforcement learning, Reinforcement learning (RL), robot learning, simulation
**Plain:** An AI's internal guess of how the world works, which lets it picture what would happen before it actually acts.
**Simple:** Like imagining how a glass would fall before you nudge it off the table.

### robot safety
**Meaning:** Everything done so that a robot does not hurt people or damage things, from the design of the arm and the layout of the cell to sensors, stop functions and work rules. The whole application is assessed, including the tool and the workpiece, not just the robot.
**Usage:** "The arm is rated as collaborative, but robot safety still fails with that sharp cutter on the end."
**Related:** risk reduction, hazard, safety function, Collaborative Robot (Cobot)
**Plain:** Making sure a moving machine can't injure the people around it. It covers the machine itself, its surroundings and how people are told to work with it.
**Simple:** A gentle dog holding a sharp stick can still hurt someone. You have to judge what the robot carries, too.

### functional safety
**Meaning:** The part of robot safety that depends on sensors, logic and actuators reacting correctly, such as stopping the arm when a door opens. Standards rate how reliable each such function must be and require that its own faults are handled safely.
**Usage:** "A plain software check won't do for the door stop, functional safety needs a rated path down to the motors."
**Related:** safety function, Performance Level (PL), Safety Integrity Level (SIL), safety PLC
**Plain:** Safety that only works if electronics and software do their job at the right moment. It also has to stay safe when one of those parts breaks.
**Simple:** An elevator door that reopens when someone is in the way protects you only if its sensor and controller actually work.

### hazard
**Meaning:** Anything about a robot or its task that could cause harm, such as a crushing movement, a sharp tool, a falling part, hot surfaces or stored energy. A hazard exists even before anyone is near it. Risk describes how likely and how bad the harm would be.
**Usage:** "List the gripper dropping a part as a hazard, even if the robot itself never touches anyone."
**Related:** Hazard Analysis, Risk Assessment, risk reduction, pinch point (crush hazard)
**Plain:** A hazard is something that could hurt a person. Finding all of them is the first job before deciding how to protect people.
**Simple:** A wet floor is a hazard while the room is still empty. The risk depends on who walks through and how fast.

### pinch point (crush hazard)
**Meaning:** A place where moving robot parts close a gap against each other or against a fixed object, so a hand or body can be squeezed. Typical spots are elbow joints, grippers and the space between the arm and a table or wall.
**Usage:** "There's a pinch point between the forearm and the fixture, move the fixture or block the access."
**Related:** hazard, transient vs quasi-static contact, safety fence (robot cage)
**Plain:** A spot where something moving can trap your fingers or body. It is dangerous because you have nowhere to pull away to.
**Simple:** The hinge side of a closing door: harmless while open, painful if your fingers are in the gap when it shuts.

### risk reduction
**Meaning:** Lowering the risk of a robot application in a fixed order of priority: first remove the danger by design, then add guards and safety functions, and only then rely on warnings, training and instructions. The remaining risk is assessed again after each change.
**Usage:** "A warning sticker isn't enough risk reduction here, round off the edges and cap the speed first."
**Related:** Risk Assessment, Safeguarding, ISO 12100, hazard
**Plain:** Making a dangerous situation safer, best fixes first. Removing the danger beats fencing it off, and fencing it off beats putting up a sign.
**Simple:** For a sharp table corner, rounding it off is best, a foam cover is second, and a note saying watch out comes last.

### safety function
**Meaning:** One defined protective reaction of a machine: a specific trigger leads to a specific safe result, such as opening the gate stops the robot. Each function has its own required reliability level and is tested on its own.
**Usage:** "We have five safety functions in this cell, and the validation report needs a test for each one."
**Related:** functional safety, safety PLC, Performance Level (PL), Safe State
**Plain:** A promise that when a certain thing happens, the machine reacts in a certain safe way. Each such promise is written down and checked.
**Simple:** A microwave switches off when you open its door. That one trigger and reaction pair is a safety function.

### safety PLC
**Meaning:** A programmable controller certified for safety signals, which in a robot cell collects emergency stops, gate switches and scanners and decides when the robot must stop or slow down. It runs redundant processing with self-checks and keeps its safety program separate from ordinary logic.
**Usage:** "The scanner zones go into the safety PLC, the normal PLC only gets a status bit for the display."
**Related:** safety relay, safety function, dual-channel circuit, Safe Torque Off (STO)
**Plain:** A PLC (programmable logic controller) is a small industrial computer. The safety version is built to react correctly even if part of it fails.
**Simple:** A referee who only watches for fouls, separate from the coach who runs the play, and who may stop the game at any moment.

### safety relay
**Meaning:** A small certified device that watches one or a few safety inputs, such as an emergency stop button, and switches off power or enable signals to the robot when they trip. It detects wiring faults and welded contacts and refuses to reset if it finds one.
**Usage:** "For a single gate and one E-stop a safety relay is plenty, no need for a safety PLC."
**Related:** safety PLC, dual-channel circuit, reset button (manual reset), Emergency Stop (E-Stop)
**Plain:** A simple box whose only job is to cut power when a safety button or switch is triggered. It also notices if its own wiring is broken.
**Simple:** Like the residual current switch in a fuse box: it does one job, and when something is wrong it just cuts the power.

### dual-channel circuit
**Meaning:** A safety wiring scheme where a button or switch reports over two independent paths that are continuously compared. If only one path changes or the two disagree for too long, the controller treats it as a fault and stays stopped.
**Usage:** "One E-stop contact is stuck, the dual-channel circuit flagged a discrepancy and won't let us reset."
**Related:** safety relay, safety PLC, Redundancy, Diagnostic Coverage
**Plain:** The same safety signal is sent over two separate wires. If the two don't agree, the machine knows something is broken and does not run.
**Simple:** Two people each count the cash in a register. If their numbers differ, nothing gets signed off until someone finds out why.

### protective stop
**Meaning:** A stop triggered by a safeguard, such as a light curtain, scanner, gate or force limit, rather than by a person hitting the emergency button. Once the cause is gone, the robot can resume after a reset or, where the risk assessment allows it, automatically.
**Usage:** "The arm went into protective stop because someone walked through the scanner field."
**Related:** Emergency Stop (E-Stop), reset button (manual reset), Safety-Rated Stop, Safeguarding
**Plain:** The robot stops by itself because a safety sensor noticed something. It can carry on once the area is clear again.
**Simple:** A garage door that halts when something blocks its beam, then moves again after the obstacle is gone and you press the button.

### reset button (manual reset)
**Meaning:** A deliberate control that a person presses to confirm the danger area is clear after a safety stop. Resetting only permits a restart and must not start motion by itself. It is placed outside the cell with a view of the protected area.
**Usage:** "Don't mount the reset button inside the fence, someone could reset while still standing by the robot."
**Related:** Restart Interlock, protective stop, safety gate (guard door)
**Plain:** A button that tells the machine a person has checked and it is allowed to start again. Pressing it does not make anything move yet.
**Simple:** After closing a washing machine door you still have to press start. Closing the door alone does not set the drum spinning.

### hold-to-run control
**Meaning:** A control that allows robot movement only while a person keeps actively pressing it, and stops the motion as soon as it is released. An enabling device only permits motion, while this control also commands it. It is used for jogging, setup and testing, where someone watches the machine closely.
**Usage:** "In setup mode the axis is hold-to-run, so let go of the key and it stops."
**Related:** Enabling Device, jogging (jog mode), manual mode T1 and T2, Teach Pendant
**Plain:** The machine moves only as long as you hold the button. If you let go for any reason, even by accident, it stops.
**Simple:** A handheld power drill spins while your finger squeezes the trigger and stops when you drop it.

### safety gate (guard door)
**Meaning:** A door in the fence around a robot cell, fitted with a monitored switch or interlock so that opening it stops the dangerous motion. Where the robot needs time to stop, the door can stay locked until it is at rest.
**Usage:** "Request entry at the panel first, the safety gate unlocks once the robot has stopped."
**Related:** Interlock, safety fence (robot cage), Trapped Key Interlock, reset button (manual reset)
**Plain:** The entrance to a robot's fenced area. Opening it makes the robot stop, so nobody walks in on a moving arm.
**Simple:** A front-loading dryer stops tumbling when you open it. The guard door does the same for a whole robot area.

### safety fence (robot cage)
**Meaning:** A physical barrier around an industrial robot that keeps people out of reach of fast motion and stops thrown parts. Its height and distance from the danger zone are chosen so nobody can reach over, under or through it.
**Usage:** "At that speed and payload the arm stays inside a safety fence, collaborative mode isn't an option."
**Related:** safety gate (guard door), Safeguarding, Light Curtain, Collaborative Robot (Cobot)
**Plain:** A fence that separates people from a fast or heavy robot. As long as you are outside, the robot cannot hit you.
**Simple:** The netting around a hammer throw circle lets people watch while keeping the swinging weight away from them.

### safety mat (pressure mat)
**Meaning:** A floor mat with built-in switching elements that reports when someone is standing on it, used to stop or slow a robot while a person is in a defined spot. It must cover every way of approaching the danger at a sufficient distance.
**Usage:** "The operator can't reach the table without stepping on the safety mat, so the positioner won't turn."
**Related:** Safety Scanner, Light Curtain, Safeguarding, protective stop
**Plain:** A mat on the floor that notices your weight. While you stand on it, the machine behind it knows not to move.
**Simple:** Like the mat in front of an old automatic shop door, but here stepping on it makes the machine stop instead of open.

### warning field and protective field
**Meaning:** The two kinds of zones configured on a safety laser scanner. An object in the outer warning field makes the robot slow down or signal, while an object in the inner protective field triggers a safe stop. Zone sizes can switch with speed or direction.
**Usage:** "The AMR creeps when someone is in the warning field and stops dead when they enter the protective field."
**Related:** Safety Scanner, stopping distance (braking distance), Speed and Separation Monitoring (SSM), protective stop
**Plain:** An invisible outer ring where the robot gets careful and an inner ring where it stops. Both are watched by a laser sensor.
**Simple:** When someone approaches your desk you look up and pause typing. If they lean right over your cup, you freeze.

### collision detection on cobots (contact detection)
**Meaning:** A collaborative arm noticing unexpected contact, usually from joint torque sensors or motor current that differ from what its dynamic model predicts, and then stopping or backing off. It reacts after touching, so speed, payload and shape must already keep the impact tolerable.
**Usage:** "The collision detection trips during fast moves because the payload mass is entered wrong."
**Related:** Power and Force Limiting (PFL), Torque Sensor, transient vs quasi-static contact, payload rating (robot payload, payload identification)
**Plain:** The robot arm feels that it has bumped into something it did not expect and stops. It does not see the obstacle beforehand.
**Simple:** Walking in the dark with your hand out, you stop as soon as your fingers meet a wall that you did not know was there.

### transient vs quasi-static contact
**Meaning:** Two kinds of human-robot contact. Transient contact is a brief bump where the body part can move away. Quasi-static contact clamps the person between the robot and something solid, so the force lasts. Collaborative guidance allows lower limits for clamping than for bumps.
**Usage:** "Above the table this is quasi-static contact, so the speed limit for a free-space bump doesn't apply."
**Related:** ISO/TS 15066, Power and Force Limiting (PFL), pinch point (crush hazard), collision detection on cobots (contact detection)
**Plain:** A quick knock you can bounce away from is less dangerous than being pressed against a table or wall with no way out.
**Simple:** A swinging door bumping your shoulder is one thing. The same door pinning your hand against the frame is much worse.

### stopping distance (braking distance)
**Meaning:** How far a robot or one of its axes still travels between the stop signal and standstill, including reaction time and braking. It grows with speed, payload and arm extension, and decides how far away safety sensors and fences must be.
**Usage:** "With the new gripper the stopping distance went up, so the light curtain has to move further out."
**Related:** Speed and Separation Monitoring (SSM), warning field and protective field, Stop Category 1
**Plain:** A robot can't stop instantly. This is how much further it moves after being told to stop.
**Simple:** A cyclist who squeezes the brakes still rolls a few meters, and rolls further when riding fast with a heavy load.

### lockout/tagout (LOTO)
**Meaning:** A maintenance procedure in which every energy source of a robot cell, such as electricity, compressed air and hydraulics, is switched off, physically locked and labeled by the person working on it. Stored energy is released and the absence of power is checked before work starts.
**Usage:** "Lockout/tagout before you reach into the gripper, there's still air pressure in that line."
**Related:** Safe State, holding brake (fail-safe motor brake), Trapped Key Interlock
**Plain:** Before repairing a machine, you switch it off and put your own padlock on the switch, so nobody can turn it back on while you work.
**Simple:** Taking the ignition key with you while you work under a car means nobody can start it with you underneath.

### manual mode T1 and T2
**Meaning:** The teaching and test modes of an industrial robot, operated with the pendant and its enabling switch held. T1 caps the speed at a low safe value for programming close up. T2 runs the program at full speed for verification and is used only under stricter conditions.
**Usage:** "Step through the path in T1 first, we only switch to T2 once everyone is clear."
**Related:** Teach Pendant, Enabling Device, automatic mode, Reduced Speed Mode
**Plain:** Two settings for testing a robot by hand: a slow one for working near it and a full-speed one for checking the real motion.
**Simple:** A new driving route is first walked through slowly in a parking lot, then driven at normal speed once it is clear nobody is in the way.

### automatic mode
**Meaning:** The normal production mode in which the robot runs its program on its own, without anyone holding an enabling switch. It is only permitted when all guards and safety functions are active, for example with the gate closed and reset.
**Usage:** "The robot won't start in automatic mode while the gate circuit is still open."
**Related:** manual mode T1 and T2, safety gate (guard door), robot program
**Plain:** The robot works by itself at production speed. Before it may do that, all protective equipment has to be in place.
**Simple:** A dishwasher runs its whole cycle unattended, but only after you close the door and press start.

### ISO 13849
**Meaning:** An international standard for the safety-related parts of machine control systems. It rates each safety function with a Performance Level from a to e, based on circuit architecture, component reliability, diagnostics and protection against common failures.
**Usage:** "The risk assessment asks for PL d, so check the gate circuit against ISO 13849."
**Related:** Performance Level (PL), safety function, IEC 62061, Diagnostic Coverage
**Plain:** A rulebook for building the parts of a machine's control that keep people safe, including a scale for how dependable each one must be.
**Simple:** Climbing gear is rated for how much it must withstand. Here the rating says how dependable a stop circuit must be.

### ISO 13482
**Meaning:** A safety standard for robots that work near or in contact with people outside industrial production, at home or in commercial use. It began with personal care robots, such as mobile servants, wearable assistance robots and person carriers, and its revision widens the scope to service robots in general. Industrial and medical robots are covered by other standards.
**Usage:** "Our walking-assist exoskeleton falls under ISO 13482, not the industrial robot standard."
**Related:** ISO 10218, exoskeleton (wearable robot), Risk Assessment
**Plain:** An international rulebook for keeping robots safe when they help ordinary people, for example by carrying them or supporting their movements.
**Simple:** Toys and factory tools have different safety rules. A robot that helps someone walk needs its own set too.

### ISO 3691-4
**Meaning:** A safety standard for driverless industrial trucks and their systems, which includes AGVs and many warehouse AMRs. It covers person detection, braking, operating modes and how the operating zones on the site must be prepared and marked.
**Usage:** "For ISO 3691-4 we have to assess and mark that narrow aisle before the truck may run there."
**Related:** mobile robot (AMR, AGV), Safety Scanner, warning field and protective field
**Plain:** An international rulebook for self-driving transport vehicles in factories and warehouses, so they don't run into people.
**Simple:** Like traffic rules plus road markings, written for vehicles without drivers that share a warehouse with workers on foot.

### IEC 62061
**Meaning:** A machinery standard for safety-related control systems that states the required reliability as a Safety Integrity Level. It is an alternative route to ISO 13849 for designing and verifying functions such as safe stops on robot cells.
**Usage:** "The supplier certified the drive to IEC 62061, so we get a SIL value instead of a Performance Level."
**Related:** Safety Integrity Level (SIL), ISO 13849, IEC 61508, safety function
**Plain:** A rulebook for the electronic safety controls of machines. It grades how trustworthy each safety reaction needs to be.
**Simple:** Two school systems grade the same work, one with letters and one with numbers. This standard is the one using numbered levels.

### SOTIF (ISO 21448)
**Meaning:** Safety of the intended functionality: preventing danger when nothing is broken but the system is still not good enough, such as a camera failing to recognize a pedestrian in glare. The standard is written for road vehicles, and robotics teams borrow its thinking.
**Usage:** "No component failed, the detector just missed the white trailer, so that's a SOTIF case."
**Related:** ISO 26262, Operational Design Domain (ODD), scenario library, UL 4600
**Plain:** Sometimes every part works as designed and the machine still makes a dangerous mistake. This is about finding and reducing those cases.
**Simple:** A perfectly healthy person can still misjudge a distance in thick fog. Nothing is broken, but the ability isn't enough for the situation.

### ANSI/RIA R15.06
**Meaning:** The American national safety standard for industrial robots and robot systems, based on ISO 10218. It covers both the robot and its integration into a cell. Newer editions are published under A3, the automation association that RIA merged into.
**Usage:** "The US customer wants the cell validated against R15.06 before acceptance."
**Related:** ISO 10218, Risk Assessment, Safeguarding
**Plain:** The United States rulebook for making factory robots safe. ANSI is the national standards institute and RIA was a robot industry association.
**Simple:** Like a country's own edition of international building rules, used when you install the robot there.

### EU Machinery Regulation
**Meaning:** The European Union law that replaces the Machinery Directive and sets safety requirements for machines, including robots, sold or put into service in the EU. It explicitly addresses safety software, self-evolving behavior, cybersecurity and autonomous mobile machinery.
**Usage:** "Check the EU Machinery Regulation before shipping, our learned safety module may need a third-party assessment."
**Related:** Machinery Directive, CE Marking, cybersecurity for robots, Risk Assessment
**Plain:** The EU law that says what a machine must fulfill to be sold safely in Europe. It also covers software that affects safety.
**Simple:** Like a roadworthiness requirement for machines: without meeting it, you may not put your robot into use in the EU.

### single point of failure
**Meaning:** One component whose failure alone disables the robot or removes its protection, such as the only lidar, one power connector or the single computer running the controller. Designers find these and add a backup or a safe reaction.
**Usage:** "That one USB hub is a single point of failure, lose it and both cameras are gone."
**Related:** Redundancy, Fail-Operational, Failsafe, fault tree analysis (FTA)
**Plain:** A part with no backup. If it breaks, the whole robot stops working or loses an important protection.
**Simple:** A drone with four rotors and one battery cable: if that cable comes loose, every motor stops at once.

### fault detection and isolation (FDI)
**Meaning:** Noticing that something in the robot is behaving wrongly and working out which part causes it, typically by comparing sensor readings with each other or with a model's prediction. The result decides whether to continue, switch to a backup or stop.
**Usage:** "FDI points at the left wheel encoder, its speed disagrees with both the IMU and the motor current."
**Related:** Health Monitoring, plausibility check, Redundancy, fault-tolerant control
**Plain:** The robot notices that something is off and figures out which part is to blame.
**Simple:** Your bathroom scale, your belt and your doctor's scale disagree. Since two match, you suspect the third is the faulty one.

### fault tree analysis (FTA)
**Meaning:** A top-down analysis that starts from one unwanted event, such as the arm moving while someone is inside, and breaks it into combinations of causes with AND and OR gates. It shows which single faults or combinations can produce the event.
**Usage:** "The fault tree analysis shows one relay fault is enough to lose the stop, we need a second channel."
**Related:** FMEA (Failure Mode and Effects Analysis), single point of failure, Hazard Analysis, HAZOP
**Plain:** You write down the bad outcome at the top, then keep asking what could cause it, until you reach the basic faults.
**Simple:** A lamp stays dark: either no power OR a dead bulb. No power could mean a blown fuse OR a pulled plug.

### HAZOP
**Meaning:** Hazard and operability study: a structured team review that walks through each step or signal of a system and applies guide words such as none, more, less, late or reverse to find dangerous deviations. In robotics it is applied to motions, tasks and interfaces.
**Usage:** "In the HAZOP someone asked what happens if the gripper-open signal arrives late."
**Related:** Hazard Analysis, FMEA (Failure Mode and Effects Analysis), fault tree analysis (FTA), Safety Case
**Plain:** A meeting where a team goes through a machine step by step and asks what could go wrong in each way.
**Simple:** Planning a party, you ask for every item: what if there is too little, too much, or it arrives too late?

### plausibility check
**Meaning:** A test that rejects sensor values or estimates that cannot be true for this robot, such as a position jumping several meters in one cycle or two encoders disagreeing. Rejected data is ignored or triggers a safe reaction.
**Usage:** "Add a plausibility check on the GPS fix, the robot can't have teleported across the field."
**Related:** fault detection and isolation (FDI), Sensor Fusion, Health Monitoring
**Plain:** Before trusting a measurement, the robot asks whether it makes sense. Impossible values are thrown out.
**Simple:** If a thermometer says your living room is 300 degrees while you sit there comfortably, you don't believe it.

### remote takeover (teleassistance)
**Meaning:** A remote person helping a robot that is stuck or unsure, either by answering a question, approving a plan, drawing a path or driving it directly for a short time. The robot must stay safe while waiting and if the connection drops.
**Usage:** "The delivery robot asked for teleassistance at a blocked crosswalk and an operator drew it a way around."
**Related:** Teleoperation, Remote Operator Station, Supervised Autonomy, loss of link (lost-link behavior)
**Plain:** When a robot does not know what to do, a person somewhere else steps in to guide it, then lets it carry on.
**Simple:** A new courier phones the office at a confusing address, gets directions and continues the round alone.

### takeover request
**Meaning:** A signal from an automated driving system asking the human driver to resume control because the system is reaching its limits or has a fault. The driver needs time to regain awareness, and the system needs a fallback if nobody responds.
**Usage:** "The takeover request fired before the construction zone, but the driver took too long to react."
**Related:** SAE Levels (Driving Automation), Minimum Risk Manoeuvre (MRM), Disengagement, Situational Awareness
**Plain:** The car warns the person in the driver's seat that it needs them to drive again.
**Simple:** A friend holding your ladder says they have to let go soon, so grab the railing now.

### supervisor node (safety supervisor)
**Meaning:** A separate software process that watches the robot's state and commands and can slow, block or replace them when limits are broken or a component stops responding. It is kept simple so it can be tested thoroughly, and it does not replace certified safety hardware.
**Usage:** "The supervisor node zeroes the velocity command if the localization heartbeat goes quiet."
**Related:** Heartbeat Monitor, Watchdog, control barrier function (CBF), Failsafe
**Plain:** A small watchdog program that keeps an eye on the rest of the robot's software and overrules it when something looks dangerous.
**Simple:** A driving instructor with a second brake pedal: the student drives, but the instructor can stop the car.

### intervention
**Meaning:** Any moment a person has to correct or stop an autonomous robot, such as pushing it free, restarting a task or taking the controls. Teams count and label interventions to measure progress and to collect training data from the failures.
**Usage:** "We're down to one intervention every two hours, mostly the gripper snagging on the bin edge."
**Related:** Disengagement, Supervised Autonomy, DAgger (dataset aggregation), incident report (near miss)
**Plain:** A time when a human had to step in because the robot could not manage on its own.
**Simple:** A parent steadying a child's bike. The fewer times they must grab the saddle, the better the child rides.

### kill switch (RC kill)
**Meaning:** A control that cuts motor power or disables actuators immediately, often a switch on a radio transmitter for drones and test robots. It works independently of the autonomy software. On a flying vehicle it causes a fall, so it is the last resort.
**Usage:** "Keep your thumb on the RC kill switch during the first outdoor flight."
**Related:** Emergency Stop (E-Stop), arming (motor arming), Failsafe Mode, return to home (RTH)
**Plain:** A switch that makes a robot go powerless right away, used when it behaves wildly.
**Simple:** Pulling the plug on a runaway fan. It stops no matter what the fan thinks it should be doing.

### return to home (RTH)
**Meaning:** A drone function that flies the aircraft back to a recorded home point and usually lands, started by the pilot or automatically on low battery or lost radio link. The return altitude must clear obstacles, and it depends on a good position fix.
**Usage:** "Raise the RTH altitude before flying here, the default is below the treetops."
**Related:** loss of link (lost-link behavior), Failsafe Mode, GNSS / GPS (Global Navigation Satellite System), Geofence
**Plain:** A button or automatic reaction that makes the drone come back to where it started.
**Simple:** A child told that if they lose sight of their parents, they walk back to the meeting spot agreed at the start.

### loss of link (lost-link behavior)
**Meaning:** The planned reaction of a remotely supervised robot when communication with the operator drops, such as holding position, returning home, landing or stopping. It is triggered by a timeout on expected messages and must be chosen for the place of operation.
**Usage:** "Test loss of link on the ground: switch off the transmitter and check the rover stops."
**Related:** Heartbeat Monitor, return to home (RTH), Minimum Risk Condition (MRC), Failsafe
**Plain:** What the robot does when it can no longer hear from the person in charge. This is decided in advance.
**Simple:** Hikers agree that if their phones lose signal, everyone waits at the last hut instead of wandering on.

### beyond visual line of sight (BVLOS)
**Meaning:** Flying a drone farther than the pilot can see it with their own eyes, relying on telemetry, cameras and automation. It generally needs special approval from aviation authorities and a way to handle other air traffic and lost communication.
**Usage:** "The pipeline inspection is BVLOS, so we need the approval and a detect and avoid concept."
**Related:** detect and avoid, loss of link (lost-link behavior), Geofence
**Plain:** Flying a drone that is too far away to see. You only know where it is and what it does from the data it sends back.
**Simple:** Guiding a friend through a city by phone and map, without being able to see them.

### detect and avoid
**Meaning:** The ability of a drone to sense other aircraft and obstacles, judge whether they are a threat and change course in time. It takes over the see-and-avoid duty of a human pilot, using cameras, radar, transponder receivers or ground sensors.
**Usage:** "Our detect and avoid picks up the transponder of the rescue helicopter and descends."
**Related:** beyond visual line of sight (BVLOS), radar (mmWave radar), Obstacle Avoidance, Velocity Obstacle
**Plain:** The drone notices other flying things and gets out of their way by itself.
**Simple:** A pedestrian spots an approaching cyclist, guesses where they are heading and steps aside in time.

### cybersecurity for robots
**Meaning:** Protecting a robot and its network against unauthorized access and manipulation, which here can cause physical harm, not only data loss. Typical measures are authenticated and encrypted communication, separated networks, signed updates and disabled default logins. Unexpected commands and logins are monitored.
**Usage:** "Anyone on this Wi-Fi can publish velocity commands, we need cybersecurity for the robots before the demo."
**Related:** SROS2, DDS Security, EU Machinery Regulation, Remote Operator Station
**Plain:** Keeping strangers from taking control of a robot or spying through it. A hijacked robot can move and hurt someone.
**Simple:** You lock your car so no one can drive it away. A connected robot needs locks on every way of giving it orders.

### human-robot interaction (HRI)
**Meaning:** The field that studies and designs how people and robots communicate and share space, covering controls, speech, gestures, lights, sounds, motion that signals intent and how much people trust the robot. Designs are usually tested with real users.
**Usage:** "HRI testing showed people step in front of the robot because nothing signals it is about to move."
**Related:** Human-Machine Interface (HMI), human-robot collaboration (HRC), Situational Awareness, Shared Autonomy
**Plain:** How people and robots understand each other, for example how a robot shows where it is going next.
**Simple:** A car's turn signal tells others what is coming. A delivery robot needs a way to do the same.

### human-robot collaboration (HRC)
**Meaning:** A person and a robot working on the same task in a shared space without a separating fence, such as the robot holding a part while the worker fastens it. It needs safety methods like force limiting or separation monitoring chosen for that application.
**Usage:** "This is a good HRC station: the arm does the heavy lift and the worker handles the cable."
**Related:** Collaborative Robot (Cobot), Power and Force Limiting (PFL), Hand Guiding, human-robot interaction (HRI)
**Plain:** A human and a robot doing a job together side by side, each doing the part they are good at.
**Simple:** Two people hanging a shelf: one holds it level while the other drives the screws.

### incident report (near miss)
**Meaning:** A written record of an event where a robot caused harm or nearly did, such as stopping just short of a person. It notes what happened, the conditions and the logged data, so the cause is fixed and the scenario is tested again.
**Usage:** "File an incident report for that near miss and save the bag file before it gets overwritten."
**Related:** intervention, rosbag, scenario library, Safety Case
**Plain:** A note about something that went wrong or almost did, written so it does not happen again.
**Simple:** A car brakes just in time at a blind corner. Writing it down leads to a mirror being put up before someone is hit.

### scenario library
**Meaning:** An organized collection of driving or operating situations, such as a child stepping out between parked cars, each with parameters and pass criteria. New software is run against it in simulation or on a track, and field problems are added to it.
**Usage:** "Turn yesterday's cut-in into a case for the scenario library so it runs on every release."
**Related:** Test Scenario, Regression Testing, Software-in-the-Loop (SIL), Operational Design Domain (ODD)
**Plain:** A stored set of tricky situations that every new version of the robot has to handle correctly before it is used.
**Simple:** A driving school's list of exercises: hill start, sudden braking, tight parking. Each learner is checked against all of them.

### end-to-end driving
**Meaning:** A driving approach where one learned model maps sensor input to a trajectory or to steering and pedal commands, instead of separate hand-built modules for perception, prediction and planning. It learns from large amounts of driving data and is harder to inspect and verify.
**Usage:** "The end-to-end driving model handles roundabouts well, but we can't tell why it hesitated there."
**Related:** sense-plan-act pipeline (perception-planning-control, autonomy stack), imitation learning (learning from demonstration, behavior cloning), VLA (vision-language-action model)
**Plain:** A single trained system looks through the car's sensors and decides how to drive, with no separate hand-written steps in between.
**Simple:** A skilled cyclist steers without consciously naming every object, then struggles to explain exactly why they swerved.

### mission planner
**Meaning:** The top layer of robot autonomy that turns a large job, such as inspecting a site, into an ordered list of goals and tasks and adjusts it when something fails or the battery runs low. In drone work it also names ground station software for laying out flights.
**Usage:** "The mission planner skipped the blocked room and queued it again after charging."
**Related:** Task Planning, Behavior Tree, Global Planner, flight controller (autopilot, PX4, ArduPilot)
**Plain:** The part that decides what the robot should do in which order. Other parts work out how to move.
**Simple:** Your list for a day of errands: bank, then shop, then pharmacy, reshuffled when the bank is closed.

### skill (robot skill)
**Meaning:** A reusable, named ability of a robot, such as pick, open door or dock, with inputs, success checks and failure handling. It may be scripted or learned, and a task planner combines skills into longer jobs.
**Usage:** "Wrap the door opening as a skill with a handle pose as input, then the planner can call it."
**Related:** skill library, precondition (action precondition), Motion Primitive, Task Planning
**Plain:** One thing the robot knows how to do, packaged so it can be used again in different jobs.
**Simple:** Once you can tie a bow, you use it for shoes, gift ribbons and aprons without learning it again.

### skill library
**Meaning:** The set of tested skills a robot has available, each described with its parameters and conditions so that a developer or planner can select and chain them. Adding a skill widens what the system can do without rewriting existing tasks.
**Usage:** "Don't hardcode the drawer motion, check whether the skill library already has a pull skill."
**Related:** skill (robot skill), LLM task planner, Behavior Tree, Motion Primitive
**Plain:** A collection of things the robot already knows how to do, ready to be combined.
**Simple:** A box of building bricks with known shapes. You make new models by putting the same pieces together differently.

### behavior tree tick
**Meaning:** One evaluation pass through a behavior tree, starting at the root and visiting nodes according to their rules, with each returning success, failure or running. Ticking at a steady rate lets the robot react quickly to changed conditions.
**Usage:** "Don't block inside a node, it stalls the behavior tree tick and the battery check never runs."
**Related:** Behavior Tree, sequence node, fallback node (selector), BehaviorTree.CPP (Groot)
**Plain:** A regular check-in where the robot walks through its decision chart and works out what to do right now.
**Simple:** A babysitter looking in every few minutes: is the child safe, fed, asleep? Each visit ends in an answer.

### fallback node (selector)
**Meaning:** A behavior tree node that tries its children in order until one succeeds or is still running. It returns failure only when all of them fail, which makes it the usual place for recovery options.
**Usage:** "Put the replan and back-up actions under a fallback node after the normal path follower."
**Related:** sequence node, Behavior Tree, Recovery Behavior, behavior tree tick
**Plain:** A list of options tried one after another until one works.
**Simple:** To get into your house you try your key, then the spare under the pot, then you call a locksmith.

### sequence node
**Meaning:** A behavior tree node that runs its children in order and moves on only when the previous one succeeds. It fails as soon as any child fails, and reports running while a child is still working.
**Usage:** "The sequence node is drive to table, detect cup, grasp, and it aborts if detection fails."
**Related:** fallback node (selector), Behavior Tree, precondition (action precondition)
**Plain:** Steps that must happen in order. If one step fails, the rest are not attempted.
**Simple:** Making tea: boil water, add the bag, wait. With no water there is no point carrying on.

### blackboard
**Meaning:** A shared key-value store in a behavior tree or decision system where nodes write and read data such as the goal pose or detected object. It passes information between steps without wiring the nodes directly to each other.
**Usage:** "The detector node writes the cup pose to the blackboard and the grasp node reads it from there."
**Related:** Behavior Tree, BehaviorTree.CPP (Groot), Finite State Machine (FSM)
**Plain:** A common notice board where parts of the robot's decision logic leave information for each other.
**Simple:** A note on the fridge saying the parcel is in the garage lets whoever comes next act on it.

### precondition (action precondition)
**Meaning:** A condition that must be true before a robot starts an action or skill, such as the gripper being empty before a pick. Planners use preconditions to order steps, and executors check them again at run time.
**Usage:** "The place skill fails because its precondition, object in gripper, is not actually true."
**Related:** skill (robot skill), Task Planning, Task and Motion Planning (TAMP), sequence node
**Plain:** Something that has to be the case before the robot is allowed to do a step.
**Simple:** You can't pour from a bottle until the cap is off.

### LLM task planner
**Meaning:** A large language model that turns a spoken or written request into a sequence of robot skills or a behavior tree. Its output can name impossible or unsafe steps, so it is checked against available skills, preconditions and safety limits before execution.
**Usage:** "The LLM task planner asked for a fold skill we don't have, so validate every step against the library."
**Related:** skill library, Task Planning, precondition (action precondition), VLA (vision-language-action model)
**Plain:** An LLM (large language model) is an AI that works with text. Here it turns a request like tidy the table into steps the robot can do.
**Simple:** A helper who reads your request and writes the to-do list. You still check that every item can really be done.

### decentralized control (distributed coordination)
**Meaning:** Several robots each deciding for themselves from local sensing and messages with neighbors, instead of following one central controller. It tolerates the loss of single robots and scales well, but makes global behavior harder to predict and optimize.
**Usage:** "We use decentralized control for the drone swarm, so losing the ground link doesn't freeze them."
**Related:** swarm robotics, multi-robot coordination (robot fleet management), multi-robot task allocation (MRTA)
**Plain:** No single boss tells the robots what to do. Each one decides based on what it sees and hears nearby.
**Simple:** People on a crowded sidewalk avoid each other without anyone directing traffic.
