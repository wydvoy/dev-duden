# Robotics basics

Basic words of robotics.

### robots
**Meaning:** Machines that sense their surroundings, decide what to do under software control and move to do physical work. Arms, mobile platforms, drones and legged machines all count, whether they run on their own or with a person steering.
**Usage:** "The robots handle the heavy lifting, and our code decides who goes where."
**Related:** robotics, actuator, sensor (robot sensor), autonomy
**Plain:** Robots are machines that can notice things, make choices and move on their own or with some help from people.
**Simple:** An automatic door that sees you and opens is a tiny step toward one; a robot does the same with far more senses and moves.

### robotics
**Meaning:** The field of designing, building and programming robots. It combines mechanics, electronics, control theory and software, and much of the work is making these parts behave well together in a world that never matches the model exactly.
**Usage:** "In robotics the code can be right and the robot still misses, because a wheel is slightly loose."
**Related:** robots, mechatronics, control theory, kinematics
**Plain:** Robotics is everything involved in making machines that move and act by themselves: the body, the electric parts and the programs.
**Simple:** Like building an animal from parts, where you need bones, muscles, senses and a brain, and they all have to work together.

### sensor (robot sensor)
**Meaning:** A device that turns something physical, such as light, distance, rotation or force, into data the robot's software can use. Some measure the robot itself and others the world around it, and every reading carries noise and delay.
**Usage:** "Check the raw sensor values first, the planner can't do better than what it's told."
**Related:** encoder, lidar, inertial measurement unit (IMU), sensor fusion
**Plain:** A sensor is one of the robot's senses. It measures something, like how far away a wall is, and reports it as numbers.
**Simple:** The parking beeper in a car: it measures the distance behind you and tells you when you get close.

### actuator
**Meaning:** Any part that turns energy into robot motion or force, such as an electric motor with gearbox, a servo, a pneumatic cylinder or a hydraulic piston. Its strength, speed and precision limit what the whole robot can do.
**Usage:** "The knee actuator overheats when the robot stands bent for too long."
**Related:** servo motor, gearbox, torque, end effector
**Plain:** An actuator is a robot's muscle. It is whatever actually makes a part move, usually a motor.
**Simple:** The small motor that raises and lowers a car window: press the button and electricity becomes movement.

### controller (robot controller)
**Meaning:** The computer or software loop that compares what the robot should do with what it is doing and sends motor commands to close the gap. On industrial arms the word also means the cabinet that runs the programs and drives the motors.
**Usage:** "The controller oscillates at high speed, lower the gain a bit."
**Related:** PID controller, control loop, feedback, setpoint
**Plain:** The controller is the part that tells the motors what to do so the robot reaches its goal, checking and correcting all the time.
**Simple:** Cruise control in a car: it watches the speed and presses the gas a little more or less to hold it.

### joint (robot joint)
**Meaning:** A movable connection between two rigid links of a robot. Most joints either rotate (revolute) or slide (prismatic), and each has position, speed and force limits that motion planning must respect.
**Usage:** "Joint four is close to its limit, so the planner flips the wrist to reach that pose."
**Related:** link, degrees of freedom (DOF), encoder, joint limit
**Plain:** A joint is a place where a robot can bend, turn or slide, much like your elbow.
**Simple:** A door hinge is a joint with one movement: the door swings, but only so far before the stop.

### torque
**Meaning:** The turning force around an axis that a motor or joint produces, measured in newton meters. It must be enough to hold and accelerate the arm plus payload, and measured or estimated torque also reveals collisions and contact.
**Usage:** "With the arm stretched out, the shoulder needs far more torque than this motor can give."
**Related:** gear ratio, payload, joint torque sensing, force
**Plain:** Torque is how hard a motor can twist. The more weight and the farther out it sits, the more twist is needed.
**Simple:** Holding a full bag close to your body is easy. Holding it at arm's length strains your shoulder much more.

### force
**Meaning:** A push or pull that the robot applies to something or feels from it, measured in newtons. Robots that polish, insert parts or work near people control or limit force as well as position.
**Usage:** "Cap the force at the gripper, or it will crush the thin cups."
**Related:** torque, force control, force-torque sensor, compliance
**Plain:** Force is how hard the robot pushes or pulls. Good robots know when to be gentle.
**Simple:** You press hard to scrub a pan but lightly to wipe a screen. A robot needs to be told the difference.

### velocity
**Meaning:** How fast something moves and in which direction, whether one joint, the tool tip or the whole robot. Mobile robots are often commanded with a forward speed and a turning speed, and controllers cap both for safety.
**Usage:** "The odometry says zero velocity but the wheels are clearly turning, check the encoder."
**Related:** acceleration, cmd_vel, odometry, trajectory
**Plain:** Velocity is speed plus direction: how quickly the robot is going and which way.
**Simple:** Saying a car drives fast is speed. Saying it drives fast toward the north is velocity.

### acceleration
**Meaning:** How quickly a robot's velocity changes. Planners and controllers limit it so motors are not overloaded, wheels do not slip, carried objects do not slide off and a tall robot does not tip over.
**Usage:** "Lower the acceleration limit, the boxes slide every time the robot sets off."
**Related:** velocity, jerk, trajectory, velocity smoother
**Plain:** Acceleration is how fast the robot speeds up or slows down. Doing it too suddenly can make things slip or fall.
**Simple:** Stamp on the brakes and your shopping flies off the seat. Brake gently and it stays put.

### jerk
**Meaning:** The rate at which acceleration changes. High jerk shows up as sudden jolts that excite vibration, wear gears and disturb carried items, so smooth trajectory generators limit it along with velocity and acceleration.
**Usage:** "The arm rings after every move, switch to a jerk-limited trajectory."
**Related:** acceleration, trajectory, motion profile, velocity
**Plain:** Jerk is how abruptly the speeding up or slowing down begins. Less jerk means smoother movement.
**Simple:** A good driver eases onto the brake and eases off again, so your coffee doesn't splash.

### position
**Meaning:** Where a joint, tool or robot currently is, given as a joint angle or distance, or as coordinates in a named frame. A position without its frame and unit is ambiguous and a common source of errors.
**Usage:** "Is that position in the base frame or the map frame?"
**Related:** pose, orientation, coordinate frame, encoder
**Plain:** Position says where something is, measured from an agreed starting point.
**Simple:** Saying the cup is two steps left only helps if we both know from where you start counting.

### orientation
**Meaning:** Which way a robot, tool or object is turned in space, independent of where it is. Software stores it as roll, pitch and yaw angles, a rotation matrix or a quaternion, and position plus orientation makes a pose.
**Usage:** "The gripper arrives at the right spot with the wrong orientation, so the fingers hit the box."
**Related:** quaternion, roll pitch yaw, pose, heading (yaw angle)
**Plain:** Orientation is which way something is facing or tilted.
**Simple:** A mug can stay in the same spot on the table while you turn its handle left, right or upside down.

### heading (yaw angle)
**Meaning:** The direction a mobile robot or drone faces on the ground plane, given as an angle from a reference such as the map's x-axis or north. Small heading errors grow into large position errors over long distances.
**Usage:** "The heading drifts a few degrees every lap, so the robot slowly veers into the wall."
**Related:** orientation, odometry, magnetometer, gyroscope
**Plain:** Heading is the way the robot is pointing, like a needle on a compass.
**Simple:** Start walking just slightly off course and after a long way you end up far from your target.

### motion
**Meaning:** The robot's movement over time, either planned as a path with timing or measured from its sensors. Planning motion means finding a way to the goal that avoids collisions and stays within joint, speed and force limits.
**Usage:** "The planned motion looks fine in simulation, but the real elbow clips the shelf."
**Related:** motion planning, trajectory, kinematics, odometry
**Plain:** Motion is how the robot moves from one place or pose to another, and when.
**Simple:** Moving a sofa through a doorway: you work out the turns first so nothing bumps on the way.

### kinematics
**Meaning:** The geometry of robot motion: how joint angles or wheel speeds relate to the position and speed of the tool or body, without considering the forces and masses that cause it.
**Usage:** "Update the kinematics in the model, the new wrist is a few centimeters longer."
**Related:** forward kinematics, inverse kinematics, dynamics, degrees of freedom (DOF)
**Plain:** Kinematics is working out where the parts end up when the joints or wheels move, without asking how much effort it takes.
**Simple:** If you know how far your shoulder and elbow are bent, you can work out where your hand is.

### reach (robot reach)
**Meaning:** The maximum distance from the base of a robot arm at which it can work, which sets the outer edge of its workspace. Near full stretch the arm has fewer usable orientations and often less payload.
**Usage:** "The far bin is just outside reach, move the arm closer or mount it on a rail."
**Related:** workspace, payload, singularity, link
**Plain:** Reach is how far the robot arm can stretch to do something.
**Simple:** You can grab a glass at the edge of your desk, but not one across the room without getting up.

### footprint (robot footprint)
**Meaning:** The outline a mobile robot covers on the floor, including anything sticking out or carried. Navigation software uses it to decide which gaps the robot fits through and how close it may come to obstacles.
**Usage:** "The footprint doesn't include the trailer, that's why it clips doorframes."
**Related:** costmap, inflation layer, obstacle avoidance, chassis (robot base)
**Plain:** The footprint is the shape and size of the robot seen from above, so it knows whether it fits somewhere.
**Simple:** Before pushing a wide cart through a door, you check the width of the cart, not just your own.

### state (robot state)
**Meaning:** The set of values that describe the robot right now, such as joint positions and speeds, pose, battery level and current mode. Much of it cannot be measured directly and is estimated from sensor data.
**Usage:** "The controller is acting on an old state, check that joint states are still arriving."
**Related:** state estimation, odometry, mode (operating mode), feedback
**Plain:** The robot's state is a snapshot of how it is doing at this moment: where it is, how it moves and what it is up to.
**Simple:** A car dashboard shows speed, fuel and gear. Together they tell you the car's current condition.

### mode (operating mode)
**Meaning:** A setting, such as manual, automatic or test, that changes what a robot is allowed to do and who commands it. Manual or teach modes on industrial robots restrict speed and require the operator to hold an enabling device.
**Usage:** "The arm ignores the program because it's still in manual mode."
**Related:** teleoperation, teach pendant, emergency stop (E-stop), state (robot state)
**Plain:** The mode decides how the robot behaves right now, for example whether a person steers it or it works by itself.
**Simple:** A washing machine on a delicate setting spins gently. Change the setting and the same machine behaves differently.

### command (robot command)
**Meaning:** An instruction sent to a robot or one of its parts, such as a target speed, joint position or gripper action. Motion commands are often expected to repeat steadily, and the robot stops if they cease.
**Usage:** "Log every command we send, so we can see whether the jump came from us or the motor driver."
**Related:** setpoint, cmd_vel, timeout (command timeout), feedback
**Plain:** A command is an order to the robot, like drive forward at walking speed or close the gripper.
**Simple:** Like calling directions to someone backing up a truck: keep calling, and if you go quiet they stop.

### feedback
**Meaning:** Measurements of what the robot actually did, returned to the controller so it can correct the next command. Without feedback a controller is open loop and cannot notice slip, load changes or disturbances.
**Usage:** "The motor runs away because the encoder feedback has the wrong sign."
**Related:** closed-loop control, encoder, setpoint, PID controller
**Plain:** Feedback is the robot checking what really happened and fixing its next move to match.
**Simple:** Pouring a drink, you watch the level rise and slow down near the top.

### autonomy
**Meaning:** The degree to which a robot perceives, decides and acts without a person steering it. It ranges from assisted teleoperation to completing whole missions and handling surprises, and it usually holds only within a defined environment.
**Usage:** "Autonomy works in the marked aisles, outside them an operator has to take over."
**Related:** teleoperation, behavior tree, operational design domain, intervention
**Plain:** Autonomy means how much the robot can do by itself before it needs a human.
**Simple:** A child first crosses the street holding a hand, later alone on quiet streets, and much later anywhere.

### autonomous vehicle (self-driving car)
**Meaning:** A road vehicle that senses its surroundings, locates itself, predicts others and controls steering, throttle and brakes. Driving automation is graded from driver assistance up to no human driver needed, often only in certain areas and conditions.
**Usage:** "The autonomous vehicle stack runs perception, prediction and planning as separate modules."
**Related:** sensor fusion, operational design domain, disengagement, HD map
**Plain:** A car that can drive itself by watching the road with cameras and other sensors. Many can only do it in some places.
**Simple:** A taxi driver who knows one city well and drives alone there, but is not allowed to go beyond it.

### service robot
**Meaning:** A robot that does useful tasks for people or organizations outside factory production, such as cleaning floors, delivering meals or guiding visitors. It has to cope with changing rooms and untrained bystanders.
**Usage:** "A service robot in a hospital has to wait politely for beds to pass."
**Related:** delivery robot, social robot, industrial robot, human-robot interaction
**Plain:** A service robot helps people with everyday jobs, like cleaning or bringing things, instead of building products in a factory.
**Simple:** A robot that carries plates in a restaurant, steering around chairs and guests.

### industrial automation
**Meaning:** Using robots, sensors and control systems to run factory processes with little manual work. Robot cells, conveyors and machines are coordinated, usually by programmable controllers, with attention to cycle time, uptime and safety.
**Usage:** "In industrial automation, an unplanned stop costs more than a slightly slower cycle."
**Related:** PLC (programmable logic controller), robot cell, cycle time, mechatronics
**Plain:** Machines and robots do the repeating work in a factory, and computers keep them in step.
**Simple:** A car wash runs on its own: sensors see the car, and brushes and dryers start in the right order.

### mechatronics
**Meaning:** Engineering that designs mechanical parts, electronics and control software together as one system. In robot work it means choosing motors, gears, sensors and code with each other's limits in mind.
**Usage:** "It's a mechatronics problem: the code is fine, but the gear backlash makes it hunt."
**Related:** robotics, embedded software, actuator, control theory
**Plain:** Mechatronics mixes machine building, electric circuits and programming into one job.
**Simple:** A camera's autofocus needs a lens that slides, a tiny motor and software that decides when it's sharp.

### chassis (robot base)
**Meaning:** The main frame of a robot that carries wheels or tracks, motors, battery and electronics. Its stiffness, size and weight distribution affect stability, sensor mounting and how accurately the robot drives.
**Usage:** "The chassis flexes on bumps and the lidar tilts with it."
**Related:** footprint (robot footprint), differential drive (two-wheel drive), payload interface, mobile robot
**Plain:** The chassis is the robot's body frame that everything else is bolted to.
**Simple:** Like the frame of a bicycle: wheels, seat and basket all hang on it.

### differential drive (two-wheel drive)
**Meaning:** A drive layout with two independently powered wheels on a common axis, usually plus a passive caster. Equal speeds drive straight, unequal speeds turn, and opposite speeds spin on the spot. It cannot move sideways.
**Usage:** "It's differential drive, so to get sideways into the dock it has to turn, move and turn back."
**Related:** wheel odometry, caster wheel, holonomic drive, diff_drive_controller
**Plain:** The robot steers by turning its left and right wheels at different speeds, with no steering wheel at all.
**Simple:** Like a wheelchair: push one wheel more than the other and you turn.

### maker robot (hobby robot)
**Meaning:** A self-built robot made from affordable controller boards, small motors and servos, and printed or cut parts. It is used to learn and experiment, where cheap sensors and loose mechanics teach the limits of theory quickly.
**Usage:** "My hobby robot drifts left because the two cheap motors aren't equally fast."
**Related:** Arduino, single-board computer (Raspberry Pi), servo motor, line follower (line-following robot)
**Plain:** A maker robot is a homemade robot that someone builds for fun or to learn.
**Simple:** Like building a soapbox car: simple parts, lots of tinkering, and you learn how it really works.

### line follower (line-following robot)
**Meaning:** A small beginner robot that drives along a dark line on a light floor, or the reverse. Reflectance sensors under its front report where the line is, and the controller speeds one wheel up to steer back.
**Usage:** "The line follower wobbles on curves, add some derivative term."
**Related:** line sensor (reflectance sensor), PID controller, differential drive (two-wheel drive), feedback
**Plain:** A little robot that follows a line drawn on the floor by looking at the ground under it.
**Simple:** Like walking in fog while watching the painted edge of the road and stepping back whenever you stray.

### robot vacuum
**Meaning:** A home robot that cleans floors on its own and returns to a dock to charge. It is a familiar example of robotics ideas: obstacle and drop sensing, mapping, localization and planning paths that cover a whole area.
**Usage:** "Think of the robot vacuum: it needs coverage planning, not just the shortest path."
**Related:** coverage path planning, SLAM, cliff sensor, auto-docking
**Plain:** A small round cleaner that drives around your home by itself and goes back to charge.
**Simple:** Like mowing a lawn in neat stripes so no patch is missed, going around the trees.

### robot competition (FIRST, RoboCup)
**Meaning:** Contests where teams build and program robots for set tasks under shared rules. FIRST runs school-age programs with new game challenges, and RoboCup covers robot soccer plus rescue and home tasks, driving research and teaching.
**Usage:** "I learned more about flaky wiring at a robot competition than in any course."
**Related:** maker robot (hobby robot), autonomy, teleoperation
**Plain:** Events where teams bring robots they built and see which one does the task best.
**Simple:** Like a cooking contest: everyone gets the same rules and challenge, and the results are judged on the day.

### warehouse robot
**Meaning:** A mobile robot that moves shelves, totes or pallets in a warehouse, often many at once under a fleet manager that assigns jobs, routes and charging. Reliability and traffic flow matter more than top speed.
**Usage:** "One warehouse robot stopped in a narrow aisle and now five others are queued behind it."
**Related:** autonomous mobile robot (AMR), fleet management, automated guided vehicle (AGV), deadlock (robot deadlock)
**Plain:** A robot that carries goods around a storage hall so people don't have to walk as far.
**Simple:** Instead of a clerk walking to the shelf, the shelf comes rolling to the clerk.

### surgical robot
**Meaning:** A system of robotic arms a surgeon controls from a console, filtering hand tremor and scaling movements down to small precise motions of instruments. The surgeon decides every action; low latency, redundancy and certification are central.
**Usage:** "On a surgical robot, any lag between the console and the instrument is unacceptable."
**Related:** teleoperation, motion scaling, haptic feedback, functional safety
**Plain:** A machine with fine arms that a doctor steers during an operation. It does not operate on its own.
**Simple:** Like drawing with a tool that turns your large hand movements into tiny, steady pen strokes.

### delivery robot
**Meaning:** A small wheeled robot that carries parcels, food or supplies along sidewalks or indoor corridors. It must handle curbs, crossings, doors, elevators and people, often with a remote operator ready to help.
**Usage:** "The delivery robot is stuck at the elevator again, nobody wired up the call button."
**Related:** service robot, last-mile delivery, geofencing, teleoperation
**Plain:** A little cart that drives by itself to bring things to people.
**Simple:** Like a courier with a locked box on wheels that only opens for the right person.

### agricultural robot (agribot)
**Meaning:** A robot for farm work such as weeding, harvesting, spraying single plants or monitoring crops. Outdoor light, mud, uneven ground and delicate, irregular produce make perception and handling hard.
**Usage:** "The agribot finds the ripe berries fine until the sun gets low."
**Related:** RTK GNSS, computer vision, precision agriculture, end effector
**Plain:** A robot that helps on the farm, for example by pulling weeds or picking fruit.
**Simple:** Like a gardener walking each row, pulling only the weeds and leaving the vegetables.

### inspection robot
**Meaning:** A robot sent to examine pipes, tanks, industrial plants or power lines, carrying cameras and other sensors into places that are dangerous or hard to reach. What it brings back is data tied to a location.
**Usage:** "The inspection robot tags every thermal image with its position so we can find that valve again."
**Related:** legged robot, thermal camera, teleoperation, localization
**Plain:** A robot that goes to check machines or structures where it is unsafe or awkward for people to go.
**Simple:** Like a doctor's tiny camera that looks inside the body, only this one crawls through a pipe.

### social robot
**Meaning:** A robot designed mainly to interact with people through speech, gaze, gestures or expressions, for example in education, care or reception. Timing and predictable behavior matter because people quickly read intentions into it.
**Usage:** "The social robot should turn its head to the speaker before it answers."
**Related:** human-robot interaction, speech interface (voice control), service robot
**Plain:** A robot made to talk with and keep company with people rather than to lift or build things.
**Simple:** Like a puppet that looks at you when you speak, which makes it feel like it is listening.

### telepresence robot
**Meaning:** A mobile robot with a screen, camera, microphone and speaker that a remote person drives to attend a place from afar. It depends on a good network link and usually adds obstacle avoidance so the driver is less likely to bump into things.
**Usage:** "The telepresence robot lost Wi-Fi in the hallway and just stopped there."
**Related:** teleoperation, video latency, mobile robot, shared autonomy
**Plain:** A screen on wheels that lets you visit somewhere far away and move around while you talk.
**Simple:** A video call where you can also walk into the next room yourself.

### space robot (rover)
**Meaning:** A robot built for orbit or other worlds, such as a planetary rover or a station arm. Radio delay can rule out direct steering, so it needs local autonomy, and it must survive radiation and extreme temperatures with no repairs.
**Usage:** "The rover gets a plan from Earth and avoids rocks on its own along the way."
**Related:** autonomy, teleoperation, visual odometry, sensor redundancy
**Plain:** A robot working in space or on another planet, where signals from Earth can take a long time to arrive.
**Simple:** Like sending a traveler a letter with directions: they must handle surprises on the way themselves.

### modular robot
**Meaning:** A robot built from standard units, each often with its own motor, sensors and processor, that can be connected in different shapes for different tasks. A few systems can rearrange themselves.
**Usage:** "With a modular robot we swap in a longer segment instead of designing a new arm."
**Related:** reconfigurable robot, actuator, CAN bus, degrees of freedom (DOF)
**Plain:** A robot made of building blocks that you can put together in different ways.
**Simple:** Like toy building bricks with motors inside: the same pieces become a crawler today and an arm tomorrow.

### continuum robot (snake-like arm)
**Meaning:** An arm that bends smoothly along its length instead of at distinct joints, often pulled by tendons or pushed by air pressure. It can wind through narrow spaces, but its shape is harder to model and sense.
**Usage:** "A continuum arm gets around the corner, but we can't trust the tip position without a camera."
**Related:** soft robotics, tendon-driven actuator, inverse kinematics, visual servoing
**Plain:** A bendy robot arm that curves like a snake or an elephant's trunk.
**Simple:** A trunk can curl around a branch from any side, while your arm only bends at the elbow and wrist.

### microcontroller (robot MCU)
**Meaning:** A small chip with processor, memory and input/output that runs a robot's time-critical tasks, such as motor control loops, encoder counting and sensor reading. It usually talks to a more powerful main computer.
**Usage:** "Keep the motor loop on the microcontroller and send only speed targets from Linux."
**Related:** firmware, onboard computer (companion computer), pulse width modulation (PWM), hard vs soft real-time
**Plain:** A tiny computer on one chip that handles the fast, simple jobs close to the motors and sensors. MCU stands for microcontroller unit.
**Simple:** Like your reflexes: your hand pulls back from a hot pan before your thinking brain has caught up.

### single-board computer (Raspberry Pi)
**Meaning:** A complete small computer on one circuit board, usually running Linux, used as a robot's main brain for vision, navigation and networking. Precise motor timing is typically left to a separate microcontroller.
**Usage:** "The Pi runs the ROS nodes and talks to the motor board over USB."
**Related:** microcontroller (robot MCU), Jetson (NVIDIA Jetson), ROS, cross-compilation
**Plain:** A small, cheap computer the size of a card that can ride on a robot and run its programs.
**Simple:** Like putting a small laptop without screen or keyboard inside the robot.

### Arduino
**Meaning:** An open board and programming platform often used in beginner robots to read sensors and drive motors and servos. A sketch has a setup part and a loop that repeats. Motors need a separate driver, not a pin.
**Usage:** "The Arduino reads the distance sensor and stops the wheels when something is close."
**Related:** microcontroller (robot MCU), motor driver, pulse width modulation (PWM), maker robot (hobby robot)
**Plain:** A friendly little circuit board that beginners program to make things sense and move.
**Simple:** Like a starter kit switchboard: plug in a sensor and a motor, then write the rule that links them.

### Jetson (NVIDIA Jetson)
**Meaning:** A family of compact NVIDIA computers with built-in GPU, used to run camera processing and neural networks on board robots. Carrier board, power budget, cooling and the matching software release all need planning.
**Usage:** "On the Jetson the detector keeps up with the camera only after we convert it to TensorRT."
**Related:** inference, single-board computer (Raspberry Pi), TensorRT, onboard computer (companion computer)
**Plain:** A small, powerful computer that helps a robot understand what its cameras see, without sending pictures elsewhere. GPU means graphics processor.
**Simple:** Like giving the robot its own photo expert who rides along instead of mailing every picture away.

### onboard computer (companion computer)
**Meaning:** The main computer riding on the robot that runs perception, planning and communication, beside a low-level controller or flight controller that handles stabilization and motors. The two exchange data over a serial, CAN or network link.
**Usage:** "If the companion computer crashes, the flight controller still holds the drone steady."
**Related:** flight controller, microcontroller (robot MCU), offboard computing, MAVLink
**Plain:** The robot's thinking computer, which travels with it and gives orders to the part that keeps it moving safely.
**Simple:** Like a rider and a horse: the rider picks the way, the horse keeps its own balance.

### offboard computing
**Meaning:** Running heavy robot software, such as mapping or large models, on a computer that is not on the robot and exchanging data over the network. It saves weight and power but adds delay and fails when the link drops.
**Usage:** "We do mapping offboard, but obstacle stopping stays on the robot."
**Related:** onboard computer (companion computer), latency budget, edge computing, telemetry
**Plain:** The hard thinking happens on a separate computer nearby, which talks to the robot wirelessly.
**Simple:** Like phoning a friend for directions: handy, until the call drops.

### edge computing
**Meaning:** In robotics, processing sensor data on the robot or on a server at the same site instead of in a distant cloud, so reactions stay fast, raw video stays local and work continues without internet.
**Usage:** "Obstacle detection runs at the edge, only summaries go to the cloud."
**Related:** onboard computer (companion computer), offboard computing, latency budget, inference
**Plain:** The robot works things out close to where it is, not on a faraway computer on the internet.
**Simple:** A goalkeeper decides where to dive on the spot; there's no time to ring the coach.

### firmware
**Meaning:** The low-level program stored on a robot's motor drivers, sensor boards and controllers. It runs the fastest loops, enforces current and temperature limits and speaks the bus protocol to the main computer.
**Usage:** "One wheel behaves differently because that motor driver has older firmware."
**Related:** microcontroller (robot MCU), motor driver, over-the-air update (OTA), bring-up
**Plain:** The built-in program inside each small electronic part of the robot that makes that part work.
**Simple:** Each instrument player in a band has practiced their own part; the conductor only tells them when and how fast.

### embedded software
**Meaning:** Code that runs close to robot hardware on controllers with limited memory, power and processing time. It reads sensors and drives outputs on a strict schedule, and must reach a safe state when something fails.
**Usage:** "In embedded software we can't just allocate memory inside the control interrupt."
**Related:** firmware, microcontroller (robot MCU), real-time operating system (RTOS), watchdog timer
**Plain:** Programs hidden inside a machine that control its parts directly and must run on time with very little room.
**Simple:** Like cooking on a camping stove: little space, limited fuel, and the food still has to be ready on time.

### PLC (programmable logic controller)
**Meaning:** A rugged industrial computer that reads inputs and sets outputs in a repeating cycle. In robot cells it coordinates robots, conveyors, clamps and sensors, while certified safety PLCs handle stops and guarding.
**Usage:** "The robot waits for the PLC to say the part is clamped before it starts welding."
**Related:** ladder logic, robot cell, handshake signals, functional safety
**Plain:** A tough factory computer that makes all the machines in a line work in the right order.
**Simple:** Like a stage manager who gives each performer the cue only when the one before is done.

### thread (control thread)
**Meaning:** A separate path of execution inside a robot program, used to keep the time-critical control loop apart from slow work such as logging or image processing. The control thread is often given real-time priority.
**Usage:** "Don't write to disk from the control thread, it makes the arm stutter."
**Related:** multithreading (multi-threaded robot software), control loop, mutex, jitter
**Plain:** A thread is one line of work inside a program. Robots often give steering its own, so nothing else delays it.
**Simple:** A lifeguard only watches the water. Someone else sells tickets, so a long queue never distracts the lifeguard.

### multithreading (multi-threaded robot software)
**Meaning:** Running sensing, planning and control side by side on separate threads of a robot program, so a slow camera callback or path search does not delay motor commands. Shared data such as the latest pose needs protection.
**Usage:** "We made the node multithreaded so a stop command is handled while the map is processing."
**Related:** thread (control thread), single-threaded vs multi-threaded executor, race condition, mutex
**Plain:** Multithreading lets the robot's program work on several jobs at once, so thinking about a route doesn't stop it from watching out.
**Simple:** You keep an eye on the road while your passenger reads the map. The car doesn't drive blind while someone searches.

### process (robot process)
**Meaning:** A separately running program with its own memory, such as one containing a single ROS node or a group of them. Splitting a robot into processes keeps one crash from taking everything down, at the cost of passing data between them.
**Usage:** "The camera driver crashed, but it's its own process, so navigation kept running."
**Related:** node, component, thread (control thread), intra-process communication (zero-copy messages)
**Plain:** One running program on the robot. Several of them work together and send each other information.
**Simple:** Separate shops on one street: if the bakery closes for a day, the pharmacy still opens.

### event loop (spin)
**Meaning:** The loop in a robot program that waits for messages, timers and service requests and runs the matching function. In ROS this is called spinning, and a callback that blocks holds up the ones waiting behind it.
**Usage:** "You never call spin, so your subscriber callback never runs."
**Related:** callback, single-threaded vs multi-threaded executor, timer, queue (message queue)
**Plain:** The program keeps waiting for something to happen, like a new sensor reading, and reacts to each one.
**Simple:** A receptionist at a quiet desk who waits for the phone or the doorbell and handles whichever comes.

### callback
**Meaning:** A function the robot framework calls when something arrives or comes due, such as a sensor message, a timer tick or a service request. Callbacks should finish quickly and hand long work elsewhere.
**Usage:** "Your lidar callback takes longer than the scan period, so messages pile up."
**Related:** event loop (spin), timer, reentrant callback group, queue (message queue)
**Plain:** A piece of code you set up in advance that runs by itself when new information shows up.
**Simple:** A doorbell routine: whenever it rings, you get up and open the door.

### timer
**Meaning:** A trigger that fires at a fixed period to run code, such as a control step or publishing a status message. Timers on a general operating system can fire late, so control code should measure the actual time step.
**Usage:** "Publish the odometry from a timer instead of sleeping inside a loop."
**Related:** callback, control loop, publish rate (topic frequency), jitter
**Plain:** A timer tells the program to do something again and again at regular moments.
**Simple:** A kitchen timer that rings every few minutes to remind you to stir the soup.

### queue (message queue)
**Meaning:** Messages waiting for a slow receiver to process them. In robotics a long queue is harmful because the robot then acts on old data, so sensor streams often keep only the newest few and drop the rest.
**Usage:** "Set the queue to one, we only care about the latest camera frame."
**Related:** history depth (queue depth), stale data (old message), callback, backpressure
**Plain:** A waiting line of messages. If it gets long, the robot ends up reacting to things that happened a while ago.
**Simple:** Reading yesterday's weather reports one by one won't tell you whether to take an umbrella now.

### buffer (ring buffer)
**Meaning:** A memory area that holds recent sensor samples, often in a ring that overwrites the oldest entry. It lets software look up the value at a certain time, align different sensors or smooth noisy readings.
**Usage:** "Keep the last second of IMU samples in a ring buffer so we can match them to each lidar scan."
**Related:** timestamp, moving average, sensor fusion, TF buffer
**Plain:** A short memory of recent readings. When it is full, the newest one replaces the oldest.
**Simple:** A notepad with ten lines: after the tenth, you start over at the top and write across the oldest.

### cache
**Meaning:** Stored copies of things a robot would otherwise recompute or reload, such as recent coordinate transforms, map tiles or precomputed distance grids. A cache must be updated when the world or the robot's model changes.
**Usage:** "The planner still avoids the old shelf because the cached costmap was never cleared."
**Related:** buffer (ring buffer), costmap, transform tree, stale data (old message)
**Plain:** Keeping a result handy so the robot doesn't have to work it out again.
**Simple:** You remember the way to the bakery instead of checking the map every morning, until the bakery moves.

### latency budget
**Meaning:** The longest acceptable delay from a sensor measuring something to the robot moving in response, split across capture, transfer, processing, planning and actuation. Faster robots need tighter budgets to stop in time.
**Usage:** "Detection eats most of the latency budget, there's nothing left for planning."
**Related:** end-to-end latency, deadline (real-time deadline), jitter, stopping distance
**Plain:** The time a robot is allowed to take between noticing something and reacting, shared out among all the steps.
**Simple:** A relay race with a target time: if one runner is slow, the others can't make it up.

### jitter
**Meaning:** Variation in the timing of a control loop or message stream, so steps that should be evenly spaced arrive early or late. In robots it causes rough motion, noisy speed estimates and sometimes instability.
**Usage:** "The average loop rate looks fine, but the jitter spikes whenever logging kicks in."
**Related:** control loop, real-time kernel, deadline (real-time deadline), determinism
**Plain:** Jitter means the robot's heartbeat is uneven, which can make its movements shaky.
**Simple:** Clapping along to a drummer who keeps speeding up and slowing down is hard to do smoothly.

### deadline (real-time deadline)
**Meaning:** The latest moment by which a control step or reaction must be finished, often the start of the next cycle. A real-time system is judged on meeting it every time, not on being fast on average.
**Usage:** "The loop missed its deadline twice because the path search ran in the same thread."
**Related:** hard vs soft real-time, latency budget, watchdog timer, jitter
**Plain:** The time by which the robot must have done a step. Finishing later counts as a problem even if the answer is right.
**Simple:** A train leaves on time. Arriving at the platform a minute later means you missed it.

### hard vs soft real-time
**Meaning:** In hard real-time a missed deadline counts as a system failure, as in motor current control or a safety stop. In soft real-time it only lowers quality, such as a map updating late.
**Usage:** "The balance loop is hard real-time, the dashboard is soft."
**Related:** deadline (real-time deadline), real-time operating system (RTOS), determinism, jitter
**Plain:** Some jobs must never be late. Others can be a bit late and nothing bad happens.
**Simple:** An airbag that opens late is useless. A weather app that refreshes late is just annoying.

### determinism
**Meaning:** The property that the same inputs lead to the same results and predictable timing on every run. Threads, network delivery order and random sampling break it in robot software, which makes failures hard to replay.
**Usage:** "Replaying the bag gives a different path each time, so we lose determinism somewhere."
**Related:** deadline (real-time deadline), jitter, random seed, rosbag
**Plain:** The robot behaves the same way every time it gets the same situation.
**Simple:** A music box plays the same tune at the same speed every time you wind it.

### throughput (robot throughput)
**Meaning:** How much work a robot gets done per unit of time, such as picks per hour or parts per shift, including pauses, retries and interventions. It can also mean how many messages or scans software processes per second.
**Usage:** "Moving the arm faster barely helps throughput, most of the time goes into waiting for the camera."
**Related:** cycle time, uptime (robot uptime), bottleneck, latency budget
**Plain:** Throughput is how many jobs the robot finishes in a given time.
**Simple:** A supermarket cashier's score is customers served per hour, not how fast their hands move.

### race condition
**Meaning:** A bug where the outcome depends on the order in which sensor, planning and control code happen to touch shared data, such as one thread reading a pose while another half updates it. It appears only now and then on a robot.
**Usage:** "The arm sometimes jumps to zero, looks like a race condition on the target position."
**Related:** mutex, multithreading (multi-threaded robot software), reentrant callback group, thread safety
**Plain:** Two parts of the robot's program use the same information at the same moment and one gets a half-changed value.
**Simple:** Reading a scoreboard while someone is swapping the digits, you might see a score that never existed.

### deadlock (robot deadlock)
**Meaning:** A standstill where parties wait on each other forever: two robots meeting in a narrow aisle, each waiting for the other to yield, or a callback that blocks while waiting for a response only its own thread could process.
**Usage:** "The node hangs because we call a service synchronously inside a callback, classic deadlock."
**Related:** traffic management, reentrant callback group, mutex, timeout (command timeout)
**Plain:** Two sides each wait for the other to act first, so nothing ever happens.
**Simple:** Two very polite people at a narrow door, each insisting the other go first.

### timeout (command timeout)
**Meaning:** A safety rule that stops or holds the robot when commands or sensor data have not arrived within a set time, so a crashed program or lost link does not leave motors running on the last value.
**Usage:** "If the command timeout is missing, the robot keeps driving after the joystick disconnects."
**Related:** watchdog timer, heartbeat, deadman switch, cmd_vel
**Plain:** If the robot stops hearing instructions for a short while, it stops moving to be safe.
**Simple:** A train driver's safety handle: let go, and the train brakes by itself.

### state machine vs behavior tree
**Meaning:** Two ways to organize robot decisions. A state machine has named states with explicit transitions, clear for fixed sequences. A behavior tree is a hierarchy of conditions and actions checked repeatedly, easier to extend and reuse.
**Usage:** "The state machine has too many transitions now, let's move the recovery logic to a behavior tree."
**Related:** finite state machine, behavior tree, recovery behavior, task planning
**Plain:** Two methods for telling a robot what to do next. One jumps between set situations, the other walks through a checklist of priorities.
**Simple:** A traffic light steps between fixed colors. A morning checklist asks in order: awake, dressed, fed, ready to leave.

### session (operation session)
**Meaning:** One continuous run of a robot from start-up to shutdown, with its logs, recordings, software version and configuration kept together. Naming data by session makes a problem traceable later.
**Usage:** "Which session was that crash in? Pull its bag and the parameter dump."
**Related:** rosbag, logging (robot logs), telemetry, incident review
**Plain:** A session is one stretch of the robot working, from switching on to switching off, saved as one record.
**Simple:** Like one flight in a pilot's logbook, with date, plane and notes.

### build (robot software build)
**Meaning:** Compiling and assembling robot packages into programs for a target computer, including message definitions and dependencies. In ROS 2 workspaces this is usually done with colcon, and the result must be sourced before use.
**Usage:** "The build passes on my laptop but fails on the robot's ARM board."
**Related:** colcon, workspace, cross-compilation, deployment (robot deployment)
**Plain:** Turning the written code into programs the robot's computer can actually run.
**Simple:** Like assembling flat-pack furniture from parts and instructions before you can sit on it.

### cross-compilation
**Meaning:** Building software on one kind of computer for a different kind, typically compiling ARM programs for a robot on an x86 desktop. It is faster than building on the robot but needs matching libraries for the target.
**Usage:** "Cross-compilation cuts the build from an hour on the robot to a few minutes on the workstation."
**Related:** toolchain, build (robot software build), sysroot, single-board computer (Raspberry Pi)
**Plain:** Preparing a program on a big computer so it will run on the robot's different, smaller one.
**Simple:** Writing a recipe in your friend's language at your own desk, so they can cook it at theirs.

### deployment (robot deployment)
**Meaning:** Putting tested software or whole robots into real use at a site: installing, configuring, mapping, integrating with other systems and training staff. Real floors, lighting and network often expose problems the lab never showed.
**Usage:** "The deployment slipped a week because the site's Wi-Fi drops in the loading bay."
**Related:** commissioning, over-the-air update (OTA), pilot project (proof of concept), robot integrator (system integrator)
**Plain:** Getting the robot or its new software out of the workshop and doing real work.
**Simple:** Like moving into a new home: the furniture fit on paper, then you meet the narrow staircase.

### over-the-air update (OTA)
**Meaning:** Updating robot software or firmware remotely over the network. Good update systems check signatures, install only when the robot is idle and safe, and fall back to the previous version if the new one fails to start.
**Usage:** "Roll the OTA update to two robots first and keep rollback ready."
**Related:** rollback, fleet management, firmware, staged rollout
**Plain:** The robot gets new software through the network, without anyone plugging in a cable.
**Simple:** Like your phone updating overnight, and going back to the old version if something breaks.

### calibration
**Meaning:** Measuring and correcting the differences between what the software assumes and the real hardware, such as camera lens parameters, sensor mounting angles, joint zero positions or wheel diameter.
**Usage:** "After the bump the camera points slightly off, redo the extrinsic calibration."
**Related:** camera calibration, extrinsic parameters, homing, hand-eye calibration
**Plain:** Teaching the robot the exact truth about its own body and sensors, so its measurements are right.
**Simple:** Setting a bathroom scale to zero before you step on it.

### commissioning
**Meaning:** The structured process of bringing a newly installed robot or cell to accepted working order on site: checking wiring and safety functions, calibrating, teaching positions, testing cycles and documenting the results.
**Usage:** "Commissioning can't be signed off until the light curtain test passes."
**Related:** bring-up, deployment (robot deployment), acceptance test, risk assessment
**Plain:** Setting up a new robot where it will work and proving that it does its job safely.
**Simple:** Like a final home inspection: every switch and tap is tried before you get the keys.

### bring-up
**Meaning:** The first power-on of a new robot or board and the careful, step-by-step testing that follows: power rails, communication, sensors, then motors at low limits. In ROS, bringup also names the launch package that starts the system.
**Usage:** "During bring-up, keep the wheels off the ground until we know the motor directions."
**Related:** commissioning, firmware, debugging (robot debugging), launch file
**Plain:** Switching a new robot on for the first time and checking one part after another before letting it loose.
**Simple:** Tuning a new guitar string by string before you try a song.

### telemetry
**Meaning:** Live data a robot sends while running, such as battery level, motor temperatures, position, errors and mode, so people and monitoring tools can watch health and spot trouble. Only a selection is sent when bandwidth is limited.
**Usage:** "Telemetry shows the left motor running hot for an hour before it failed."
**Related:** logging (robot logs), diagnostics, fleet management, ground control station
**Plain:** The robot reports how it is doing while it works, like sending its health readings home.
**Simple:** A fitness watch that sends your heart rate to your coach while you run.

### logging (robot logs)
**Meaning:** Recording events, warnings and values with timestamps while the robot runs, so its behavior can be explained afterwards. Text logs tell what the software decided, and recorded sensor data shows what it saw.
**Usage:** "Log the reason every time the safety stop triggers, not just that it did."
**Related:** rosbag, telemetry, timestamp, diagnostics
**Plain:** The robot keeps a diary of what happened and when, so people can find out later why it did something.
**Simple:** A ship's log: when something goes wrong, you read back what happened hour by hour.

### debugging (robot debugging)
**Meaning:** Finding why a robot misbehaves, which may lie in code, configuration, wiring, power, timing or mechanics. Engineers narrow it down by replaying recordings, visualizing sensor data and testing one subsystem at a time.
**Usage:** "Two days of debugging and it was a loose encoder cable."
**Related:** rosbag, RViz, bring-up, diagnostics
**Plain:** Hunting down why a robot does the wrong thing. The cause might be the program, but also a cable or a screw.
**Simple:** A lamp stays dark: you check the bulb, the plug, the switch and the fuse, one by one.

### diagnostics
**Meaning:** Status reports from sensors, motor drivers, computers and software that say whether each is healthy, degraded or failed, with supporting values. Operators and recovery logic use them to decide whether the robot may continue.
**Usage:** "Diagnostics flagged the lidar as stale, so the robot refused to drive."
**Related:** DiagnosticArray (diagnostic_updater), telemetry, fault handling, watchdog timer
**Plain:** The robot checks its own parts and says which ones are fine and which need attention.
**Simple:** The warning lights on a car dashboard that tell you which system has a problem.

### physics engine
**Meaning:** The part of a robot simulator that computes gravity, collisions, friction, contact forces and joint motion at each time step. Its approximations, especially of contact and friction, explain much of the gap to real hardware.
**Usage:** "The gripper drops the cube only in sim, try another physics engine or smaller time steps."
**Related:** simulation, sim-to-real gap, Gazebo, MuJoCo
**Plain:** Software that works out how things fall, bump and slide, so robots can be tried out in a virtual world.
**Simple:** Like a very strict referee of a pretend world who decides what bounces, what slides and what tips over.

### payload interface
**Meaning:** The mount, power supply and data connection a robot offers for adding equipment such as cameras, grippers or containers. It defines allowed weight, voltage, current and communication so add-ons fit without modifying the robot.
**Usage:** "The payload interface gives us power and Ethernet, so the new sensor just bolts on."
**Related:** payload, tool flange, end effector, chassis (robot base)
**Plain:** A standard spot on the robot where you can attach extra gear and plug it in.
**Simple:** Like a bike rack with a power socket: fit a basket or a lamp without drilling the frame.

### duty cycle (robot duty cycle)
**Meaning:** The share of time a robot or actuator is working compared with resting or charging. Motors and batteries are rated for certain loads, and running heavier or longer than that leads to overheating and wear.
**Usage:** "Holding that pose at full duty cycle will cook the servo."
**Related:** continuous torque, thermal limit, uptime (robot uptime), auto-docking
**Plain:** How much of the time a robot is busy and how much it gets to pause.
**Simple:** You can sprint for a short while, but to run all day you need breaks.

### uptime (robot uptime)
**Meaning:** The share of planned operating time in which a robot is actually able to work. Faults, waiting for help, software restarts and unplanned charging all reduce it, so it is a key figure for customers.
**Usage:** "Uptime dropped because robots keep getting stuck at the same doorway."
**Related:** mean time between interventions (MTBI), throughput (robot throughput), availability, maintenance
**Plain:** How much of the time the robot is ready and working when it is supposed to be.
**Simple:** A shop that should open all week but closes whenever the lock jams has poor uptime.

### mean time between interventions (MTBI)
**Meaning:** The average time a robot runs before a person has to step in, by remote control or on site. Some teams count distance instead. It measures practical autonomy and should state what counts as an intervention.
**Usage:** "MTBI went from two hours to a full shift after we fixed docking."
**Related:** autonomy, uptime (robot uptime), disengagement, mean time between failures (MTBF)
**Plain:** How long the robot usually manages alone before someone has to help it.
**Simple:** How often a new employee needs to ask the boss for help: less often means more independent.

### pilot project (proof of concept)
**Meaning:** A small, time-limited trial of robots at a real site before buying more. It should have agreed success measures such as throughput, interventions and safety, and show what integration a full rollout needs.
**Usage:** "The pilot runs two robots in one aisle, and we only scale if the uptime target holds."
**Related:** deployment (robot deployment), mean time between interventions (MTBI), robot integrator (system integrator), return on investment
**Plain:** A small test run to see whether the robot really helps before spending money on many.
**Simple:** Cooking a new dish for your family before serving it at a big party.

### robot integrator (system integrator)
**Meaning:** A company that turns robots and parts from various makers into a complete working system for a customer, including cell design, grippers, programming, safety assessment, installation and support.
**Usage:** "We buy the arm from the maker, but the integrator builds the cell around it."
**Related:** robot cell, commissioning, end effector, risk assessment
**Plain:** A firm that takes the robot and everything around it and makes it work for your particular job.
**Simple:** Like a kitchen fitter: the oven and sink come from elsewhere, the fitter makes them into a working kitchen.

### robotics as a service (RaaS)
**Meaning:** A business model where customers pay a recurring or per-use fee for robots, software, maintenance and support instead of buying the hardware. The provider keeps responsibility for keeping the fleet running.
**Usage:** "With RaaS the customer pays per month and we swap broken units ourselves."
**Related:** fleet management, uptime (robot uptime), over-the-air update (OTA), total cost of ownership
**Plain:** Renting robots along with help and repairs, rather than owning them.
**Simple:** Like leasing an office copier: a monthly fee, and someone comes when it jams.
