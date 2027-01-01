# ROS and Middleware

## Core Concepts

### Node
**Meaning:** A process that performs computation, subscribes to topics, publishes messages, or provides services.
**Usage:** "The navigation node publishes odometry on the /odom topic."
**Related:** Publisher, Subscriber, Topic, Service
**Plain:** A running program in a robot system that does one job, such as reading a sensor, and exchanges data with other programs by sending messages or answering requests.
**Simple:** In a robot, one helper reads the camera, another decides where to drive, and they pass notes to each other.

### Publisher
**Meaning:** A node that sends messages to a topic, fanning out to zero or more subscribers.
**Usage:** "The laser scanner publisher sends a PointCloud2 message at 10 Hz."
**Related:** Topic, Subscriber, Message, Node
**Plain:** A program part that sends messages to a named channel. Any number of listeners, including none, can receive them.
**Simple:** A radio station broadcasts the weather; whoever tunes in hears it, and it keeps broadcasting even with no listeners.

### Subscriber
**Meaning:** A node that receives messages published to a topic and processes them.
**Usage:** "The obstacle detector subscribes to /scan and publishes collision warnings."
**Related:** Publisher, Topic, Message, Node
**Plain:** A program part that listens to a named channel and handles each message that arrives on it.
**Simple:** You follow a channel in a chat app, and every new post pops up on your phone for you to read.

### Topic
**Meaning:** A named bus over which nodes exchange messages of a single type.
**Usage:** "Tf2 transforms are broadcast on the /tf topic."
**Related:** Publisher, Subscriber, Message, QoS
**Plain:** A named channel that programs use to share messages, where every message on that channel has the same kind of content.
**Simple:** A walkie-talkie channel called Weather, where people only ever say temperature readings.

### Service
**Meaning:** A synchronous request/response mechanism between nodes, defined by a request and response message type.
**Usage:** "The move_base client calls the /move_base service with a NavigationGoal."
**Related:** Topic, Action, Request, Response
**Plain:** One program sends a request to another and waits for a single answer, with set formats for both the question and the reply.
**Simple:** You ask a librarian if a book is in, and wait at the desk until they tell you yes or no.

### Action
**Meaning:** An asynchronous goal/cancel/feedback protocol for long-running tasks, with a result at completion.
**Usage:** "The client sends a FollowPath goal and receives periodic feedback."
**Related:** Goal, Feedback, Result, Service
**Plain:** A way to hand a long job to another program without waiting. The sender gets progress updates along the way, can cancel, and gets a final result.
**Simple:** You order a pizza in an app, see updates like baking and out for delivery, and could cancel before it ships.

### Message
**Meaning:** A typed data structure exchanged over a topic, service, or action.
**Usage:** "The Odometry message contains pose, twist, and covariance fields."
**Related:** Topic, Service, Action, Header
**Plain:** A piece of data with a fixed layout of named fields, passed between programs over a channel or in a request and reply.
**Simple:** A pizza order slip always has the same boxes: size, toppings, address, filled in each time.

## Middleware and Transport

### DDS
**Meaning:** Data Distribution Service, an open publish and subscribe standard for real-time systems. ROS 2 uses it by default to deliver messages between nodes, with settings for reliability and automatic discovery.
**Usage:** "The nodes don't see each other because DDS discovery uses multicast and the Wi-Fi blocks it."
**Related:** QoS, Domain, RTPS, Discovery
**Plain:** An open standard for passing messages between programs. ROS 2 (a robot software toolkit) uses it by default.
**Simple:** Behind the scenes, a postal service moves all the letters between houses so neighbors just drop them in a box.

### QoS
**Meaning:** Quality-of-Service settings that control reliability, durability, history and resource limits for topics and services.
**Usage:** "The sensor data publisher uses BestEffort QoS to drop old frames."
**Related:** Reliability, Durability, History, Latency
**Plain:** Settings for a message channel that decide things like whether lost messages are resent, whether newcomers get old messages, and how many to keep.
**Simple:** Choosing between registered mail that must arrive and a postcard that might get lost but goes faster.

### Domain ID
**Meaning:** An integer that isolates ROS 2 graphs on the same network, preventing cross-talk.
**Usage:** "Two robots on the same bench use different domain IDs to avoid topic collisions."
**Related:** DDS, Discovery, Namespace, Graph
**Plain:** A number that separates groups of robot programs on the same network, so programs only talk to others sharing that number.
**Simple:** Two walkie-talkie groups in one park use different channel numbers so they don't hear each other.

### RTPS
**Meaning:** Real-Time Publish-Subscribe protocol, the wire protocol implementing DDS discovery and data exchange.
**Usage:** "The RTPS discovery traffic appears as multicast UDP packets on the network."
**Related:** DDS, Transport, Discovery, Multicast
**Plain:** The low-level network rules that carry out how DDS programs find each other and exchange data on the wire.
**Simple:** The exact format of envelopes and stamps the post office requires so every letter can be sorted and delivered.

### Discovery
**Meaning:** The mechanism by which ROS 2 nodes find each other on the network without a central master.
**Usage:** "Discovery failed because the subnet blocked multicast packets."
**Related:** DDS, RTPS, Domain ID, Graph
**Plain:** How ROS 2 programs find each other on a network by announcing themselves, with no central program keeping a list.
**Simple:** At a party with no host, guests walk in and call out their names so everyone learns who's there.

## Configuration and Launch

### Launch File
**Meaning:** A file that starts multiple nodes, sets parameters, and launches dependencies with one command.
**Usage:** "The launch file starts robot_state_publisher, joystick, and rviz simultaneously."
**Related:** Node, Parameter, Include, Remap
**Plain:** A file that starts many robot programs at once, sets their settings, and brings up anything they depend on, all from one command.
**Simple:** One remote button turns on the TV, sound bar and game console together, each set to the right input.

### Package
**Meaning:** A ROS file hierarchy containing nodes, launch files, config, messages, services and plugins.
**Usage:** "The nav2 package provides the navigation stack for mobile robots."
**Related:** CMake, Manifest, Dependencies, Colcon
**Plain:** A folder of related ROS files, such as programs, startup files, settings and message formats, bundled together as one unit.
**Simple:** A board game box holding the board, pieces, rule book and cards together in one place.

### Parameter
**Meaning:** A named value that configures a node's behavior at startup or runtime.
**Usage:** "I set the scan_frequency parameter to 20.0 before running the driver."
**Related:** Server, Value, Namespace, Configuration
**Plain:** A named setting that changes how a robot program behaves, set when it starts or while it runs.
**Simple:** A game's difficulty slider set to Hard before you play, changing how the enemies act.

### Namespace
**Meaning:** A hierarchical naming scope that groups related nodes and topics under a common prefix.
**Usage:** "All teleop nodes live under the /teleop namespace to avoid name collisions."
**Related:** Node, Topic, Parameter, Prefix
**Plain:** A name prefix that groups related programs and channels together, so identical names in different groups don't clash.
**Simple:** Two classrooms each have a student named Sam, called Room 4 Sam and Room 7 Sam.

### Remap
**Meaning:** A launch-file directive that redirects a node's published or subscribed name to a different topic.
**Usage:** "I remap /camera/image to /front_camera/image in the launch file."
**Related:** Launch, Topic, Node, Alias
**Plain:** A launch-file instruction that makes a program use a different channel name than it was written with, without changing the program.
**Simple:** A sticky note on a mail slot says Letters for Box A go to Box B now.

## Transforms and Time

### tf2
**Meaning:** The transform library that tracks coordinate-frame relationships over time.
**Usage:** "Before localizing, I wait for the odom to base_link transform to become available."
**Related:** Transform, Coordinate Frame, Odometry, Stamp
**Plain:** A ROS library that keeps track of how the robot's parts and reference points are positioned relative to each other, and how that changes over time.
**Simple:** A robot always knows where its arm is compared to its body, and where its body is in the room, moment by moment.

### Transform
**Meaning:** A rigid-body relationship between two coordinate frames, represented by translation and rotation.
**Usage:** "The robot_state_publisher broadcasts transforms from joint states."
**Related:** tf2, Coordinate Frame, Quaternion, Matrix
**Plain:** The position and turn that take you from one reference point's view to another's, describing how two fixed frames sit relative to each other.
**Simple:** A shelf is 2 steps forward and a quarter-turn left from the door; knowing that, you can find it from anywhere.

### Coordinate Frame
**Meaning:** A reference frame with origin and axes for expressing positions and orientations.
**Usage:** "The map frame is the fixed reference for all navigation poses."
**Related:** Transform, tf2, Base Link, Odometry
**Plain:** A reference point with its own directions (forward, left, up) used to describe where things are and which way they face.
**Simple:** Telling a friend the cup is to the left from where you're sitting, versus from where they're sitting.

### Base Link
**Meaning:** The canonical root frame of the robot, typically at the base center.
**Usage:** "All sensor frames are children of base_link in the tf tree."
**Related:** Coordinate Frame, tf2, Robot State
**Plain:** The main reference point on a robot, usually at the center of its base, that the positions of all its other parts are measured from.
**Simple:** On a toy car, everything—wheels, lights, camera—is described from the middle of its body.

### Clock
**Meaning:** A ROS topic that provides a simulated or real time source for synchronized timestamps.
**Usage:** "The /clock topic drives the simulation clock in Gazebo."
**Related:** Time, Stamp, Simulation, Synchronization
**Plain:** A ROS channel that sends out the current time, which can be real or simulated, so all programs stamp data with the same clock.
**Simple:** In a video game replay, every player's timer follows the replay's clock, even when it's paused or slowed.

### Stamp
**Meaning:** A timestamp attached to a message header indicating acquisition time.
**Usage:** "I compare the header stamp against the current clock to detect latency."
**Related:** Header, Time, Clock, Synchronization
**Plain:** A time label attached to a message's info section, saying when the data was captured.
**Simple:** A photo's date and time tag shows when it was taken, not when you looked at it.

## Recording and Visualization

### rosbag
**Meaning:** A format for recording and replaying ROS message data, storing topic, timestamp and message payload.
**Usage:** "I recorded the 30-minute test drive into a rosbag for later analysis."
**Related:** Topic, Recording, Playback, Compression
**Plain:** A file format for recording robot messages so they can be replayed later, saving each message with its channel and time.
**Simple:** A DVR records every channel's shows with times, so you can rewatch exactly what aired later.

### Record
**Meaning:** The act of capturing published messages into a rosbag file for offline replay.
**Usage:** "We record all sensor topics on field tests to reproduce failures."
**Related:** rosbag, Playback, Topic, Storage
**Plain:** Capturing messages sent on channels into a recording file so they can be replayed later without the robot.
**Simple:** Pressing record on a voice memo during a meeting so you can listen again tomorrow.

### Playback
**Meaning:** Replaying recorded messages from a rosbag to simulate live sensor data.
**Usage:** "Playback the bag at 0.5x speed to debug the planner's edge case."
**Related:** rosbag, Record, Replay, Simulation
**Plain:** Replaying recorded messages from a recording file so programs receive them as if a live sensor were sending them.
**Simple:** Playing a recorded soccer match so the commentators can react as if it were live.

### rviz
**Meaning:** A 3D visualization tool for ROS data: displays robots, sensors, maps, and tf2 transforms.
**Usage:** "I opened rviz and set the Fixed Frame to map to see the robot's path."
**Related:** Display, LaserScan, Odometry, Map
**Plain:** Rviz shows a 3D view of a robot and its environment using data from ROS. It helps users see robot movements, sensor data, and maps in real time.
**Simple:** You open rviz to watch a robot move around a room, seeing its path and sensors on the screen.

### Gazebo
**Meaning:** A physics-based robot simulator with simulated sensors that exchanges data with ROS through a bridge. The original version, Gazebo Classic, reached end of life in January 2025; the current Gazebo was called Ignition for a time.
**Usage:** "This package targets Gazebo Classic, so port the plugins to the new Gazebo first."
**Related:** Simulation, Physics, Plugin, ROS 2
**Plain:** A robot simulator with realistic physics and pretend sensors that work with ROS. An older and a newer version share the name.
**Simple:** A driving video game where the virtual car's speedometer feeds a real dashboard app.

### Simulation
**Meaning:** A virtual environment that models robot physics and sensors for safe testing without hardware.
**Usage:** "We run the full autonomy stack in simulation before touching the real robot."
**Related:** Gazebo, Physics, Digital Twin, Model
**Plain:** A virtual world that copies how a robot moves and senses, so you can test it safely without real hardware.
**Simple:** A flight game lets a student pilot crash a hundred times without harming a real plane.

## Node Graph and Communication

### Master
**Meaning:** The ROS 1 graph tracker that maintains the registry of nodes, topics, services and their connections.
**Usage:** "If the Master crashes, all nodes lose their registry and must restart."
**Related:** Node, Registry, ROS 1, Graph
**Plain:** In ROS 1, the central program that keeps a list of all running programs, channels and services, so they can find each other.
**Simple:** A school receptionist keeps the list of which teacher is in which room; visitors ask there first.

### Graph
**Meaning:** The collective network of nodes, topics, services and actions in a running system.
**Usage:** "The rqt_graph shows the planner subscribing to /scan and publishing /cmd_vel."
**Related:** Node, Topic, Master, Discovery
**Plain:** The whole network of running programs, channels, requests and long jobs in a robot system, and how they connect.
**Simple:** A subway map showing all the stations and which lines link them.

### rqt_graph
**Meaning:** A GUI tool that visualizes the node-topic-service relationship graph.
**Usage:** "I opened rqt_graph to verify the camera driver is publishing to the expected topic."
**Related:** Graph, Node, Topic, Visualization
**Plain:** A tool with a window that draws a picture of which programs are connected to which channels and services.
**Simple:** A family tree poster showing at a glance who is connected to whom.

### Topic Statistics
**Meaning:** Runtime measurement of message rate, bandwidth, and latency for each topic.
**Usage:** "Topic statistics show the camera topic consuming 80 Mbps."
**Related:** Topic, Bandwidth, Rate, Latency
**Plain:** Measurements taken while the system runs showing, for each channel, how often messages arrive, how much data flows, and how delayed they are.
**Simple:** A water meter on each pipe showing how much flows through and how fast.

### Throttle
**Meaning:** Limiting a publisher's rate to reduce bandwidth or CPU load.
**Usage:** "The image publisher throttles to 5 Hz to save network bandwidth."
**Related:** Publisher, Bandwidth, Rate, QoS
**Plain:** Slowing down how often a program sends messages, to save network capacity or processing power.
**Simple:** A security camera saves one photo every few seconds instead of nonstop video, so the memory card fills slower.

### Latch
**Meaning:** A publisher QoS setting that retains the last message for new subscribers joining later.
**Usage:** "The map publisher latches so late-joining planners still receive the map."
**Related:** QoS, Durability, Publisher, Topic
**Plain:** A sender setting that keeps the last message sent, so programs that start listening later still receive it right away.
**Simple:** A notice pinned on the fridge: anyone who walks in later still reads the latest message.

## Message Types

### Header
**Meaning:** Standard message fields containing sequence number, timestamp, and frame ID.
**Usage:** "All sensor messages carry a Header with the capture timestamp."
**Related:** Message, Stamp, Frame ID, Sequence
**Plain:** Standard fields at the start of a message, holding a count, a time label and the name of the reference point the data is measured from.
**Simple:** Every letter's top corner shows the date and the sender's address before the actual letter starts.

### LaserScan
**Meaning:** A message type containing 2D laser range measurements with angle increment and range limits.
**Usage:** "The LaserScan message arrives at 10 Hz from the lidar driver."
**Related:** Sensor, Range, Angle, Message
**Plain:** A message type holding one sweep of distance readings from a flat laser scanner, with the angle between readings and the shortest and longest distances it can measure.
**Simple:** A lighthouse beam sweeps around, noting how far each rock is at each angle.

### PointCloud2
**Meaning:** A message type for organized or unorganized 3D point clouds from depth sensors or lidar.
**Usage:** "The PointCloud2 includes xyz, rgb, and intensity fields."
**Related:** Message, LiDAR, Depth, Sensor
**Plain:** A message type holding a collection of 3D points measured by depth cameras or laser scanners, either arranged in a grid or just a list.
**Simple:** A swarm of tiny glowing dots in the air outlining the shape of a chair.

### Odometry Message
**Meaning:** A message containing pose, twist, and covariance of a frame relative to its parent.
**Usage:** "The wheel odometry publishes pose with growing covariance over time."
**Related:** Pose, Twist, Covariance, tf2
**Plain:** A message describing where something is and which way it faces, how fast it moves and turns, and how unsure those numbers are, relative to a parent reference point.
**Simple:** A car's dashboard says how far you've driven and how fast you're going, with growing doubt the longer you drive.

### JointState
**Meaning:** A message containing positions, velocities, and efforts for all joints in a robot.
**Usage:** "robot_state_publisher subscribes to JointState to compute forward kinematics."
**Related:** Joint, Kinematics, tf2, Robot State
**Plain:** A message listing every joint of a robot with how far it's turned, how fast it's moving and how hard it's pushing.
**Simple:** A puppet report: left elbow bent halfway, moving slowly; right wrist straight, holding still.

### Twist
**Meaning:** A message representing linear and angular velocity in 3D.
**Usage:** "The controller subscribes to cmd_vel Twist messages to drive the wheels."
**Related:** Velocity, Motion, Command, Control
**Plain:** A message giving how fast something should move in a straight line and how fast it should spin, in three dimensions.
**Simple:** A remote-control car told: go forward at walking speed while turning gently left.

### PoseStamped
**Meaning:** A message containing a pose with a header (timestamp and frame ID).
**Usage:** "The planner publishes the goal as a PoseStamped in the map frame."
**Related:** Pose, Header, Frame, Goal
**Plain:** A message holding a position and facing direction, plus a time label and the name of the reference point it's measured from.
**Simple:** A sticky note: at noon, stand by the front door, facing the street.

### OccupancyGrid
**Meaning:** A 2D grid of cells each storing occupancy probability, used for navigation maps.
**Usage:** "The OccupancyGrid map marks walls as occupied cells."
**Related:** Map, Grid, Probability, Navigation
**Plain:** A message holding a flat map split into squares, each saying how likely it is to be blocked, used for robot navigation.
**Simple:** Graph paper of your house where walls are shaded black, open floor is white, and unexplored spots are gray.

### Image
**Meaning:** A raw image message containing pixel data, encoding, step, and dimensions.
**Usage:** "The camera publishes Image messages on /camera/image_raw."
**Related:** Camera, Sensor, Pixel, Encoding
**Plain:** A message holding a raw camera picture: the pixel data, how the colors are stored, the size of each row, and the width and height.
**Simple:** A camera sends each snapshot as a grid of colored dots, labeled with its width and height.

## ROS 2 Specific

### ROS 2
**Meaning:** The second generation of the Robot Operating System, with no central master, configurable delivery quality, security features and support for real-time work. It communicates over DDS by default and can use other middleware such as Zenoh.
**Usage:** "We migrated the fleet from ROS 1 Noetic to ROS 2 Humble."
**Related:** ROS 1, DDS, Node, QoS
**Plain:** The second version of the Robot Operating System, a toolkit for robot software. Its programs find each other without a central server and can use different messaging systems.
**Simple:** A robot company upgrades all its robots' shared software to a newer version that talks more reliably and safely.

### Component
**Meaning:** A node packaged as a shared library that can be loaded into a single process for zero-copy communication.
**Usage:** "The camera and detector run as components in one container."
**Related:** Node, Process, Composition, Zero-copy
**Plain:** A robot program packaged so it can be loaded alongside others inside one running program, letting them share data directly without copying.
**Simple:** Two roommates share one fridge instead of mailing food to each other's houses.

### Lifecycle Node
**Meaning:** A managed node with explicit states: unconfigured, inactive, active, finalized, error.
**Usage:** "The lifecycle manager transitions the driver to active after calibration."
**Related:** Component, State, Management, Configuration
**Plain:** A robot program with clear stages, such as unconfigured, inactive, active, finished and error, that a manager moves it through in order.
**Simple:** A washing machine goes from off, to loaded, to running, to done, and shows an error light if something fails.

### Middleware
**Meaning:** The communication layer (e.g., Fast DDS, Cyclone DDS) abstracting transport for ROS 2.
**Usage:** "Cyclone DDS is configured as the middleware for low-latency operation."
**Related:** DDS, Transport, ROS 2, RMW
**Plain:** The communication layer underneath ROS 2, such as a DDS product, that handles how messages are actually carried so programs don't have to.
**Simple:** A delivery company moves your packages; you just write the address and drop them off.

### RMW
**Meaning:** ROS Middleware Interface, the abstraction layer between ROS 2 client library and DDS implementation.
**Usage:** "The rmw_fastrtps_cpp implementation provides the DDS binding."
**Related:** Middleware, DDS, Implementation, Interface
**Plain:** The ROS Middleware Interface, a layer that lets ROS 2 programs work with different DDS products without changing the program code.
**Simple:** A universal travel adapter lets one phone charger plug into many countries' wall sockets.

### Executor
**Meaning:** The event loop that dispatches callbacks for subscriptions, services, actions and timers.
**Usage:** "The SingleThreadedExecutor processes callbacks sequentially in the main thread."
**Related:** Callback, Thread, Node, Scheduling
**Plain:** The loop that waits for events, like new messages, requests or timers going off, and runs the matching piece of code for each.
**Simple:** A restaurant host calls out each ready order number and the right waiter picks it up.

### Callback Group
**Meaning:** A grouping of callbacks that controls whether they can run concurrently or sequentially.
**Usage:** "The perception callbacks are in a MutuallyExclusive callback group."
**Related:** Executor, Callback, Concurrency, Thread
**Plain:** A grouping of a program's event handlers that decides whether they may run at the same time or must take turns.
**Simple:** Kitchen rule: the two cooks sharing one stove take turns, while the salad maker works anytime.

### ROS Domain ID
**Meaning:** See Domain ID.
**Usage:** "Set ROS_DOMAIN_ID=42 to isolate this robot from others on the network."
**Related:** Domain ID, DDS, Network
**Plain:** Another name for Domain ID: a number that separates groups of ROS 2 programs on the same network so they don't talk to each other.
**Simple:** Two robot teams in one lab set different channel numbers on their walkie-talkies so they never mix up messages.

## Build and Package Management

### colcon
**Meaning:** The ROS 2 build tool that builds packages in parallel and respects dependencies.
**Usage:** "colcon build --symlink-install speeds up development iterations."
**Related:** Package, Build, CMake, Dependencies
**Plain:** The ROS 2 build tool, which builds many packages at the same time while making sure each is built after the ones it depends on.
**Simple:** A kitchen crew cooks several dishes at once but always makes the sauce before the pasta that needs it.

### CMake
**Meaning:** The build system configuration language used by ROS packages to declare targets and dependencies.
**Usage:** "The CMakeLists.txt defines the executable and links against rclcpp."
**Related:** Build, Package, Dependencies, Configure
**Plain:** A build tool whose settings files tell how to compile a project, listing what to build and what other code it needs.
**Simple:** A recipe card lists what dish to make and which ingredients to buy first.

### Manifest
**Meaning:** The package.xml file declaring name, version, dependencies, and export information.
**Usage:** "package.xml lists rclcpp and sensor_msgs as dependencies."
**Related:** Package, Dependencies, Version, Export
**Plain:** The package.xml file of a ROS package, stating its name, version, what other packages it needs, and what it offers to others.
**Simple:** A product label listing the name, model number, required batteries and what it works with.

### ament
**Meaning:** The ROS 2 build system macros and conventions layered on CMake.
**Usage:** "ament_cmake provides the find_package macros for ROS 2 packages."
**Related:** CMake, Build, Macros, Conventions
**Plain:** The ROS 2 set of build helpers and conventions built on top of CMake, making ROS packages build in a standard way.
**Simple:** A recipe book adds standard shortcuts to basic cooking steps, so every dish in it is made the same way.

### Extension
**Meaning:** A plugin loaded at runtime via pluginlib, extending a generic interface.
**Usage:** "The navigation server loads the Nav2 controller plugin by name."
**Related:** Plugin, pluginlib, Interface, Runtime
**Plain:** A plugin loaded while the program runs, by name, that fills in a general slot the program offers.
**Simple:** A drill accepts any bit you snap in, swapping a screwdriver bit for a sanding pad.

## Distributions

### ROS 1
**Meaning:** The first generation of ROS, using a central master for discovery.
**Usage:** "Legacy hardware still runs ROS 1 Noetic until drivers are ported."
**Related:** Master, ROS 2, Distribution
**Plain:** The first generation of the Robot Operating System, which relied on one central program to help other programs find each other.
**Simple:** An older office where every phone call goes through one switchboard operator first.

### Noetic
**Meaning:** The last ROS 1 distribution, released in 2020. Its support ended in May 2025, so ROS 1 no longer gets official updates.
**Usage:** "The warehouse fleet still runs Noetic, so plan the move to ROS 2 before the next audit."
**Related:** ROS 1, Distribution, ROS 2, end of life
**Plain:** The final version of ROS 1, released in 2020. It has not received updates since May 2025.
**Simple:** The last model of a phone line before the company switched to an all-new design.

### Humble
**Meaning:** A long-term support ROS 2 distribution released in 2022.
**Usage:** "Production robots are pinned to Humble LTS."
**Related:** ROS 2, Distribution, Iron, Rolling
**Plain:** A ROS 2 version released in 2022 that receives long-term support, meaning fixes keep coming for several years.
**Simple:** A phone model the maker promises to keep updating for years, so businesses keep buying it.

### Iron
**Meaning:** The ROS 2 distribution released in May 2023, a regular release with short support that ended in late 2024. The neighboring long-term releases are Humble and Jazzy.
**Usage:** "The robot still runs Iron, which no longer gets fixes, so move it to Jazzy."
**Related:** ROS 2, Distribution, Humble, Jazzy
**Plain:** A ROS 2 version from 2023 that was only supported for about a year and a half.
**Simple:** A phone model that got updates for a short time, while the ones before and after it are supported for years.

### Jazzy
**Meaning:** A ROS 2 long-term support distribution released in 2024.
**Usage:** "Jazzy is the target LTS for the 2025 platform refresh."
**Related:** ROS 2, Distribution, Iron, Rolling
**Plain:** A ROS 2 version released in 2024 that receives long-term support, meaning fixes keep coming for several years.
**Simple:** A new phone model released this year with a promise of updates for years to come.

### Rolling
**Meaning:** The continuously updated development distribution of ROS 2 between LTS releases.
**Usage:** "CI tests against Rolling to catch regressions early."
**Related:** ROS 2, Distribution, LTS, Testing
**Plain:** The ROS 2 version that is updated continuously with the newest changes, between the stable long-term releases.
**Simple:** A game's test server that gets every new change first, before players get the stable update.

## Tools and Debugging

### ros2 topic list
**Meaning:** A command-line tool listing all active topics and their message types.
**Usage:** "ros2 topic list shows /scan is missing, so the driver failed to start."
**Related:** Topic, CLI, Debugging, Discovery
**Plain:** A ROS 2 command that lists every active message channel and the kind of message each one carries.
**Simple:** Opening a TV guide to see every channel currently airing and what kind of show is on each.

### ros2 node list
**Meaning:** A command-line tool listing all running nodes.
**Usage:** "ros2 node list confirms the camera node is alive."
**Related:** Node, CLI, Debugging, Graph
**Plain:** A ROS 2 command that lists every robot program currently running.
**Simple:** Checking a team roster to see who's on the field right now.

### ros2 bag
**Meaning:** A command-line tool for recording, playing, and inspecting rosbag2 files.
**Usage:** "ros2 bag record -a captures all topics for a field test."
**Related:** rosbag, Record, Playback, CLI
**Plain:** A ROS 2 command for recording message traffic into files, playing those files back, and looking inside them.
**Simple:** A camcorder that can record a game, replay it, and show how long the tape is.

### ros2 doctor
**Meaning:** A command-line tool that checks the system for ROS 2 installation and configuration issues.
**Usage:** "ros2 doctor reported a missing Fast DDS configuration file."
**Related:** CLI, Diagnostics, Configuration, Health
**Plain:** A ROS 2 command that checks your setup for installation or configuration problems and reports what it finds.
**Simple:** A car's warning lights check itself when you start it and flag a low tire.

### rqt
**Meaning:** A Qt-based GUI plugin framework for ROS tools like plot, graph, and image view.
**Usage:** "I use rqt_plot to graph the angular velocity over time."
**Related:** GUI, Visualization, Plugin, Tools
**Plain:** A tool with windows built from plugins for viewing ROS data, such as live charts, connection maps and camera pictures.
**Simple:** A dashboard where you add widgets: one shows a speed chart, one a map, one a camera feed.

### launch_testing
**Meaning:** A framework for integration-testing launch files and node interactions.
**Usage:** "launch_testing verifies the navigation stack starts and publishes odometry."
**Related:** Testing, Launch, Integration, CI
**Plain:** A testing tool that starts a group of robot programs together and checks they start correctly and work with each other.
**Simple:** Before a concert, the crew turns everything on together and checks the lights, mic and speakers all work in sync.

## Security and Real-Time

### SROS2
**Meaning:** Secure ROS 2, adding DDS-Security authentication and encryption.
**Usage:** "SROS2 enforces certificate-based authentication between nodes."
**Related:** Security, DDS, Authentication, Encryption
**Plain:** Secure ROS 2, which adds DDS's security features so robot programs must prove who they are and their messages are scrambled against eavesdroppers.
**Simple:** Only club members with a valid ID card get through the door, and they speak in a code outsiders can't follow.

### DDS Security
**Meaning:** Extensions to DDS providing authentication, access control, and cryptographic protection.
**Usage:** "DDS Security plugin rejects nodes without a valid certificate."
**Related:** SROS2, Authentication, Encryption, Certificates
**Plain:** Add-ons to DDS that check who each program is, control what each may do, and protect messages with encryption (scrambling only allowed readers can undo).
**Simple:** A building where badges are checked at the door, each badge opens only certain rooms, and notes are sealed in locked envelopes.

### Real-Time
**Meaning:** Execution with bounded latency guarantees, critical for control loops.
**Usage:** "The motor controller runs at 1 kHz real-time to meet stability requirements."
**Related:** Latency, Determinism, Control, Scheduling
**Plain:** Real-time work is guaranteed to finish within a fixed time limit on every cycle. Control loops (repeated check-and-correct steps) rely on this to keep machines steady.
**Simple:** A balancing robot checks its tilt and adjusts its wheels on schedule every single time, never running late, so it stays upright.

### Latency
**Meaning:** The delay between message publication and subscriber processing.
**Usage:** "End-to-end latency from camera to planner is 45 milliseconds."
**Related:** Timing, QoS, Performance, Delay
**Plain:** Latency is the delay between one part of a program sending a message and another part actually handling it.
**Simple:** A camera spots a ball, but the robot's brain reacts a moment later. That gap is the wait.

### Shared Memory
**Meaning:** A transport mechanism where publisher and subscriber share memory regions for zero-copy delivery.
**Usage:** "Shared memory transport drops camera latency from 20 ms to 2 ms."
**Related:** Transport, Zero-copy, Performance, DDS
**Plain:** The sender and receiver of messages use the same area of memory, so data is handed over without being copied.
**Simple:** Instead of photocopying a notebook for a friend, you both read the same notebook lying on the table.

## Advanced Concepts

### Pluginlib
**Meaning:** A library for loading plugin classes at runtime by name from a plugin description file.
**Usage:** "pluginlib loads the BT Navigator plugin based on the XML configuration."
**Related:** Plugin, Extension, Runtime, Factory
**Plain:** Pluginlib is a library that loads add-on pieces of code while a program is running, picking each one by name from a description file.
**Simple:** A game reads a list saying "use the fast map tool," then loads that add-on by its name without being rebuilt.

### Nav2
**Meaning:** Navigation2, the ROS 2 navigation stack providing path planning, control, and recovery behaviors.
**Usage:** "Nav2's DWB controller generates velocity commands from the costmap."
**Related:** Navigation, Planning, Control, ROS 2
**Plain:** Nav2 is the navigation toolkit for ROS 2 (a popular robot software framework). It plans paths, steers the robot along them and tries recovery moves when it gets stuck.
**Simple:** A vacuum robot plans a route to the kitchen, follows it, and backs up and turns when it bumps into a chair.

### Inflation Layer
**Meaning:** A costmap layer that expands obstacle costs outward by a configurable radius.
**Usage:** "The inflation layer sets lethal cost near walls and fading cost beyond."
**Related:** Costmap, Obstacle, Safety, Margin
**Plain:** In a cost map (a grid scoring how risky each spot is to drive through), this layer spreads each obstacle's cost outward by a set distance.
**Simple:** On a floor map, each wall gets a shaded border around it, so the robot keeps its distance instead of scraping past.

### Static Layer
**Meaning:** A costmap layer that loads a static occupancy grid map.
**Usage:** "The static layer provides the base map from the SLAM output."
**Related:** Costmap, Map, OccupancyGrid, Layer
**Plain:** A layer of the cost map that loads a fixed, saved map showing which spots are blocked and which are free.
**Simple:** The robot starts with a saved floor plan of the house showing walls and doorways that never move.

### Obstacle Layer
**Meaning:** A costmap layer that marks obstacles from live sensor data.
**Usage:** "The obstacle layer subscribes to /scan and updates dynamic obstacles."
**Related:** Costmap, Sensor, LaserScan, Dynamic
**Plain:** A layer of the cost map that marks obstacles using live sensor readings, so new objects appear as the robot detects them.
**Simple:** Someone drops a backpack in the hallway. As soon as the robot sees it, its map shows a blocked spot there.

### Voxel Layer
**Meaning:** A costmap layer storing a 3D voxel grid for tall obstacles like shelves.
**Usage:** "The voxel layer prevents the robot from driving under low shelves."
**Related:** Costmap, Voxel, 3D, Obstacle
**Plain:** A cost map layer that keeps a 3D grid of small cubes, so it can track tall or raised obstacles like shelves, not only things on the floor.
**Simple:** A robot notices a tabletop at head height and avoids driving under it, even though the floor beneath looks clear.

### Recovery Behavior
**Meaning:** Actions a robot takes when navigation fails, like clearing costmaps or rotating in place.
**Usage:** "The recovery behavior spins the robot to re-scan after a planner failure."
**Related:** Nav2, Costmap, Failure, Behavior Tree
**Plain:** Actions a robot takes when navigation fails, such as clearing its obstacle maps or spinning in place to look around again.
**Simple:** A delivery robot gets stuck facing a corner, so it turns slowly in a circle to look around and find a new way.

### TF Tree
**Meaning:** The tree structure of coordinate frames connected by transforms.
**Usage:** "The tf tree shows map -> odom -> base_link -> laser."
**Related:** tf2, Coordinate Frame, Transform, Hierarchy
**Plain:** A tree linking a robot's coordinate frames (reference points like the map, the body or a sensor), each connected to its parent by a known shift and rotation.
**Simple:** A camera sits on an arm, the arm on a body, the body in a room; each knows where it sits on the one before.

### Frame ID
**Meaning:** The string identifier of a coordinate frame associated with a message.
**Usage:** "Every sensor message carries a frame_id matching its tf2 frame."
**Related:** Header, Coordinate Frame, tf2, Message
**Plain:** A text name attached to a message saying which coordinate frame (reference point) its positions are measured from.
**Simple:** A note says "the cup is one step ahead" and is labeled "from the camera's view," so everyone knows which way ahead is.

### Sequence Number
**Meaning:** A counter that rises with every message, used to detect lost or reordered ones. ROS 1 had it as the seq field of the standard header; ROS 2 removed that field, so messages that need a counter must define their own.
**Usage:** "Add our own sequence number to the message, the ROS 2 header doesn't have one."
**Related:** Header, Message, Ordering, Loss
**Plain:** A counter that goes up with every message, so the receiver notices missing or swapped ones. ROS 2 no longer adds it automatically.
**Simple:** Pages arrive numbered 4, 5, 8. You instantly know pages 6 and 7 got lost.

### Robot Operating System (ROS)
**Meaning:** An open-source robotics middleware and tool ecosystem, not an operating system, providing publish-subscribe messaging between nodes, standard message types, build tools, visualization and many drivers and algorithms. ROS 2 is the current generation.
**Usage:** "Wrap the driver as a ROS node so the rest of the stack can subscribe to its topic."
**Related:** ROS 2, ROS 1, node, topic
**Plain:** A free set of software tools that lets the different parts of a robot's programs talk to each other and share common building blocks.
**Simple:** Like a shared group chat where a robot's camera, wheels and planner each post and read messages.

### ros2_control (ROS 2 control framework)
**Meaning:** The ROS 2 framework that connects controllers to robot hardware through hardware interfaces exposing command and state interfaces. A controller manager loads, switches and runs controllers in a real-time loop.
**Usage:** "Write a ros2_control hardware interface for the new motor drivers and the existing controllers just work."
**Related:** ROS 2, JointState, position / velocity / torque control, MoveIt
**Plain:** A software layer that links a robot's control programs to its actual motors and sensors in a standard way.
**Simple:** Like a universal adapter between any game and any controller, so you don't rewire for each pair.

### URDF (Unified Robot Description Format)
**Meaning:** An XML format describing a robot's links, joints, joint limits, inertial properties and visual and collision meshes. ROS tools use it for kinematics, visualization and simulation, often generated with xacro macros.
**Usage:** "The arm drifts in sim because the URDF has the wrong inertia on link three."
**Related:** ROS 2, revolute joint / prismatic joint, MoveIt, Coordinate Frame
**Plain:** A text file that describes a robot's body: its parts, how they connect and move, and what they look like.
**Simple:** Like an assembly manual listing every part of a toy robot and how each piece joins the next.

### ROS interface definition (.msg, .srv, .action files)
**Meaning:** Text files that define ROS data types: .msg for topic messages, .srv for request-response services, and .action for goal, result and feedback actions. Build tools generate language bindings for C++ and Python from them.
**Usage:** "Add the new field to the .msg file and rebuild so both nodes get the updated type."
**Related:** Message, Service, Action, Robot Operating System (ROS)
**Plain:** Small files that describe the exact shape of the data robot programs send to each other, so all parts agree on the format.
**Simple:** Like a printed order form everyone uses, so the kitchen always knows where to find the table number.

### REP 105 frames (map, odom, base_link)
**Meaning:** The ROS convention for mobile robot coordinate frames: map is a fixed world frame that may jump on relocalization, odom is a smooth but drifting frame from odometry, and base_link is attached to the robot body, chained map to odom to base_link.
**Usage:** "Localization should publish map to odom, not map to base_link, per REP 105."
**Related:** Coordinate Frame, TF Tree, Odometry, Base Link
**Plain:** Standard names for the three reference points a mobile robot uses: the world map, where it thinks it has traveled, and its own body.
**Simple:** Like knowing your street address, your step count since leaving home, and where your own feet are.

### MAVLink
**Meaning:** A lightweight binary messaging protocol for communication between drones, flight controllers, companion computers and ground control stations, carrying telemetry, commands and mission data over serial links, radio or UDP.
**Usage:** "The companion computer sends position setpoints to PX4 over MAVLink."
**Related:** flight controller, drone, UART, Telemetry
**Plain:** A compact language drones and their ground stations use to swap status updates and commands over a radio or cable.
**Simple:** Like a short code language between a pilot and air traffic control: brief messages, both sides know the meaning.

### MuJoCo (MJCF)
**Meaning:** MuJoCo, short for Multi-Joint dynamics with Contact, is an open-source physics engine for fast, accurate simulation of articulated bodies with contact, widely used in robot learning. MJCF is its XML model format describing bodies, joints, actuators and sensors.
**Usage:** "Train the policy in MuJoCo, then check the MJCF masses match the real robot."
**Related:** Simulation, Simulation-to-Real Transfer (Sim2Real), Drake, URDF
**Plain:** A free physics simulator popular for training robot behavior with machine learning, plus the file format that describes the simulated robots.
**Simple:** A virtual playground where a robot can practice walking millions of times without breaking anything.

### real-time Linux (PREEMPT_RT)
**Meaning:** Linux built with PREEMPT_RT, real-time preemption support now merged into the mainline kernel, which makes most of the kernel preemptible and uses threaded interrupts so high-priority tasks get bounded latency, as needed by robot control loops.
**Usage:** "Run the 1 kHz control loop on a PREEMPT_RT kernel with SCHED_FIFO priority."
**Related:** Real-Time, Preemption, Latency, ros2_control
**Plain:** A version of the Linux operating system tuned so urgent tasks always run on time, which robot motor control needs.
**Simple:** Like a kitchen where the order for a waiting customer always jumps the queue, never delayed by prep work.

### robot_state_publisher (joint_state_publisher)
**Meaning:** ROS nodes that turn a robot's URDF and its current joint angles into the TF tree. joint_state_publisher provides joint states, often from a GUI or default values, and robot_state_publisher computes and broadcasts each link's transform.
**Usage:** "The arm shows up broken in rviz because robot_state_publisher isn't getting joint states."
**Related:** URDF, tf2, JointState, TF Tree
**Plain:** Standard robot programs that take the robot's description and its current joint angles and work out where every part of its body is.
**Simple:** Like reading a puppet's string positions to work out exactly where each limb is right now.

### ros2 run and ros2 launch
**Meaning:** ROS 2 command-line tools: ros2 run starts a single executable from a package, while ros2 launch runs a launch file that starts and configures many nodes together, with parameters, remappings and namespaces.
**Usage:** "Use ros2 run while debugging the node, then add it to the launch file for the full system."
**Related:** Launch File, Node, Package, Parameter
**Plain:** Commands that start robot programs: one starts a single program, the other starts a whole set of them together with their settings.
**Simple:** Like turning on one appliance by hand versus flipping a switch that powers the whole kitchen.

### tf2 transform listener and broadcaster
**Meaning:** The tf2 APIs for coordinate transforms: a broadcaster publishes how one frame relates to another over time, and a listener buffers those messages so code can look up the transform between any two frames at a given timestamp.
**Usage:** "The lookup throws an extrapolation error because the listener hasn't buffered that timestamp yet."
**Related:** tf2, TF Tree, Coordinate Frame, Transform
**Plain:** Tools that let robot programs announce where things are relative to each other, and ask how to convert positions between viewpoints.
**Simple:** Like a shared notice board where each part says where it is, and anyone can work out distances between them.

### Xacro (XML macros)
**Meaning:** An XML macro language used in ROS to generate URDF files, adding properties, math expressions, includes and parameterized macros so repeated links and joints are written once and reused.
**Usage:** "Make the finger a Xacro macro and instantiate it three times instead of copying the URDF."
**Related:** URDF, Robot Operating System (ROS), Launch File, robot_state_publisher
**Plain:** A shorthand for writing robot description files, letting you define a part once and reuse it, instead of repeating long text.
**Simple:** Like a cookie cutter: design the shape once and stamp out as many identical cookies as needed.

### Isaac Sim (Isaac Lab)
**Meaning:** NVIDIA's GPU-accelerated robotics simulation platform built on Omniverse, offering physically based rendering, sensor simulation and ROS integration. Isaac Lab is its framework for large-scale parallel robot learning, such as reinforcement learning with thousands of simulated environments.
**Usage:** "We train the locomotion policy in Isaac Lab with four thousand robots in parallel."
**Related:** Simulation, Simulation-to-Real Transfer (Sim2Real), Domain Randomization, MuJoCo
**Plain:** A realistic robot simulator that runs on graphics cards, letting thousands of virtual robots practice at once.
**Simple:** Like a giant video game world where thousands of practice robots learn to walk overnight.

### map server (map_server, map saver)
**Meaning:** The ROS node that loads a saved occupancy grid map from an image and YAML file and publishes it on the map topic for localization and planning, paired with a map saver that writes the current SLAM map to disk.
**Usage:** "Save the map after the SLAM run, then load it with map_server for localization."
**Related:** Occupancy Grid, Nav2, AMCL, SLAM
**Plain:** The robot program that loads a saved floor map from a file and shares it with the rest of the robot's software.
**Simple:** Like pulling out a printed floor plan so everyone in the building can use the same map.

### micro-ROS
**Meaning:** A ROS 2 implementation for microcontrollers that runs on a real-time OS and talks to the main ROS 2 system through an agent over serial, UDP or similar links, using a lightweight DDS-XRCE middleware.
**Usage:** "The motor board runs micro-ROS, so its encoder ticks show up as a normal ROS 2 topic."
**Related:** ROS 2, DDS, Real-Time, UART
**Plain:** A slimmed-down version of the robot software framework that runs on tiny chips, so small boards can join the robot's network.
**Simple:** Like giving a pocket radio to a small helper so they can join the main team's conversation.

### robot simulators (PyBullet, Webots, CoppeliaSim)
**Meaning:** Widely used general-purpose robot simulators besides Gazebo: PyBullet offers Python bindings to the Bullet physics engine for learning research, Webots is an open-source desktop simulator, and CoppeliaSim provides a scriptable scene-based simulator for education and prototyping.
**Usage:** "PyBullet is enough for a quick RL test; switch to a full simulator for sensor realism."
**Related:** Gazebo, MuJoCo, Isaac Sim, Simulation
**Plain:** Popular programs for testing robots in a virtual world on a computer before using real hardware.
**Simple:** Like a flight simulator for robots: crash as often as you like, no repair bill.

### ROS bridge (rosbridge, ros1_bridge)
**Meaning:** Tools that connect ROS to other systems: rosbridge exposes topics and services as JSON over WebSocket for web and non-ROS clients, while ros1_bridge relays messages between ROS 1 and ROS 2 nodes during migration.
**Usage:** "The dashboard subscribes to the battery topic through rosbridge over WebSocket."
**Related:** ROS 2, ROS 1, WebSocket, Topic
**Plain:** Connectors that let robot software talk to web pages, other apps, or the older version of the robot framework.
**Simple:** Like an interpreter standing between two people who speak different languages.

### SDFormat (Simulation Description Format)
**Meaning:** An XML format for describing robots and entire simulated worlds, including models, links, joints, sensors, lights and physics settings, used by Gazebo. Unlike URDF it supports closed kinematic loops and multiple models.
**Usage:** "URDF can't describe the warehouse, so the world file is SDFormat."
**Related:** Gazebo, URDF, Simulation, MuJoCo
**Plain:** A file format that describes robots and their whole surroundings for a simulator, including lights, objects and physics settings.
**Simple:** Like a stage script listing every actor, prop and light for a play, not just the lead.

### Zenoh (rmw_zenoh)
**Meaning:** An open-source pub/sub, query and storage protocol designed for low overhead across constrained networks. rmw_zenoh is a ROS 2 middleware layer that uses Zenoh instead of DDS, typically with a router for discovery.
**Usage:** "Over the flaky Wi-Fi, switching to rmw_zenoh stopped the discovery storms."
**Related:** RMW, DDS, Discovery, Middleware
**Plain:** A lightweight communication system that robot programs can use instead of the default one, especially over slow or unreliable networks.
**Simple:** Like switching from shouting across a room to passing notes through one reliable messenger.

### rclcpp / rclpy (ROS client libraries)
**Meaning:** The C++ and Python libraries used to write ROS 2 nodes. Both sit on the shared C library rcl, so concepts match; rclcpp suits high-rate or low-latency work, while rclpy is quicker to write.
**Usage:** "Prototype it in rclpy, then move the point cloud node to rclcpp."
**Related:** ROS 2, Node, Executor, RMW
**Plain:** The toolkits for writing robot programs in ROS 2, one for C++ and one for Python.
**Simple:** The same board game with instructions in two languages.

### ROS 2 workspace (source install/setup.bash, overlay)
**Meaning:** A folder with a src directory whose packages are built together with colcon. Sourcing its setup file adds them to the current shell as an overlay on top of the installed ROS 2; a forgotten source step is the classic "package not found" cause.
**Usage:** "Package not found? You didn't source the workspace in this terminal."
**Related:** colcon, Package, ament, rosdep
**Plain:** The project folder for your robot programs. Each new terminal must be told where to find it.
**Simple:** Signing in at the library desk before you can borrow anything, every time you come in.

### rosdep
**Meaning:** A command-line tool that installs the system dependencies listed in the package.xml files of a workspace. It maps generic keys to the right package names for each operating system.
**Usage:** "Run rosdep install over src first, the build is just missing a system library."
**Related:** Manifest, colcon, ROS 2 workspace, Package
**Plain:** A tool that reads what a robot project needs and installs it for you.
**Simple:** Handing your shopping list to someone who knows every store's name for each item.

### ROS 2 distribution (Kilted, Lyrical)
**Meaning:** A named, versioned set of ROS 2 packages tied to particular operating system versions. Even-year releases such as Humble, Jazzy and Lyrical Luth (2026) are long-term support; odd-year ones such as Kilted Kaiju (2025) get much shorter support.
**Usage:** "Go straight to Lyrical, Kilted has been out of support since the end of November."
**Related:** Humble, Jazzy, Rolling, ROS 2
**Plain:** A yearly bundle of robot software that is known to work together. Some editions are supported for much longer.
**Simple:** Train timetables: pick the edition valid for years, not the one that expires at Christmas.

### Fast DDS / Cyclone DDS
**Meaning:** Two open-source DDS implementations commonly used beneath ROS 2, selected with the RMW_IMPLEMENTATION variable. They differ in tuning and discovery behavior, and mixing them in one system can cause hard-to-explain communication gaps.
**Usage:** "Set both machines to Cyclone DDS before you debug anything else."
**Related:** DDS, RMW, Discovery, Zenoh
**Plain:** Two different engines that deliver messages between robot programs. All parts should use the same one.
**Simple:** Two parcel services: both deliver, but tracking gets messy if half goes with each.

### QoS mismatch (incompatible QoS, best effort vs reliable)
**Meaning:** A state where a ROS 2 publisher and subscriber find each other but exchange no data because their quality settings conflict, such as a best-effort publisher with a reliable subscriber. Checking the topic with verbose output shows both profiles.
**Usage:** "The lidar publishes best effort and you subscribe reliable, that's a QoS mismatch."
**Related:** QoS, Publisher, Subscriber, Topic
**Plain:** Sender and receiver are connected but demand different delivery rules, so nothing arrives.
**Simple:** You wait at home for a signed delivery, while the sender only ships plain postcards.

### message_filters (time synchronizer)
**Meaning:** A ROS library that groups messages from several topics by timestamp and passes them to one callback, for example matching camera and depth images. The approximate policy tolerates small offsets; it stays silent if stamps never line up.
**Usage:** "The callback never fires because the two cameras' stamps are half a second apart."
**Related:** Stamp, Time Synchronization, Sensor Fusion, Subscriber
**Plain:** A helper that collects data from several sensors and hands over only what was recorded at the same moment.
**Simple:** Pairing socks after the wash: only matching ones go into the drawer together.

### simulation time (use_sim_time, /clock)
**Meaning:** A ROS mode in which nodes take the time from the /clock topic, fed by a simulator or bag playback, instead of the system clock. If one node misses the setting, transforms seem to lie far in the past or future.
**Usage:** "The tf errors come from one node that doesn't have use_sim_time set."
**Related:** Clock, rosbag, tf2, real-time factor
**Plain:** Robot programs follow the simulator's clock instead of the real one. All of them must agree.
**Simple:** A film set where every clock shows 8 pm, although it is noon outside.

### real-time factor (RTF)
**Meaning:** The ratio of simulated time to real time. At 1.0 the simulator keeps pace with reality, below that it runs slower; learning setups aim far above it, while tests with real hardware in the loop need a steady 1.0.
**Usage:** "The real-time factor drops to 0.4 with four cameras, turn off the shadows."
**Related:** simulation time, Gazebo, Isaac Sim, Hardware-in-the-Loop
**Plain:** It tells whether a simulator runs slower or faster than real life.
**Simple:** Watching a video at half speed or at double speed.

### MCAP
**Meaning:** An open container file format for timestamped, multi-channel log data that can hold ROS and other message types along with their schemas. It is the default rosbag2 storage format since ROS 2 Iron and is made for fast seeking and recovery.
**Usage:** "Send me the MCAP and I'll scrub to the moment it stopped."
**Related:** rosbag, ros2 bag, Foxglove, Message
**Plain:** A file type for robot recordings. It stores all sensor data together with the time it was recorded.
**Simple:** A flight recorder that keeps every instrument on the same timeline.

### Foxglove
**Meaning:** A platform and app for viewing robot data, live or from recordings, in panels for 3D scenes, images, plots and logs. It reads MCAP and ROS bags and connects to running robots, also from machines without ROS installed.
**Usage:** "Open the bag in Foxglove and put the velocity plot next to the camera."
**Related:** rviz, MCAP, rqt, ROS bridge
**Plain:** A program that shows what a robot saw and did, with images, maps and graphs side by side.
**Simple:** A sports broadcast control room with every camera and statistic on the wall.

### Isaac ROS
**Meaning:** NVIDIA's collection of ROS 2 packages with GPU-accelerated perception and mapping, such as visual SLAM, tag detection and depth processing, aimed at Jetson and NVIDIA GPUs. It is separate from the simulator Isaac Sim.
**Usage:** "Swap the AprilTag node for the Isaac ROS one, the CPU is maxed out."
**Related:** Jetson, Isaac Sim, Visual SLAM, ROS 2
**Plain:** Ready-made robot building blocks from NVIDIA that run much faster on its graphics chips.
**Simple:** Swapping the hand whisk for an electric mixer while keeping the recipe.

### joint_trajectory_controller (JTC)
**Meaning:** The standard ros2_control controller that follows a time-stamped series of joint positions, velocities or accelerations and interpolates between them. MoveIt normally sends its planned arm motions to it as an action.
**Usage:** "MoveIt plans fine but nothing moves, check that the joint_trajectory_controller is active."
**Related:** ros2_control, MoveIt, Trajectory, Action
**Plain:** The program part that makes a robot arm follow a planned movement on time.
**Simple:** A conductor who keeps every musician on the right note at the right beat.

### hardware interface (ros2_control hardware component)
**Meaning:** The plugin in ros2_control that reads states from and writes commands to the actual motors and sensors. Swapping in a mock or simulated version lets the same controllers run without the robot.
**Usage:** "Write a hardware interface for the CAN drives and the controllers stay the same."
**Related:** ros2_control, Pluginlib, CAN Bus, URDF
**Plain:** The translator between general robot software and one particular set of motors.
**Simple:** A game controller driver: the game stays the same, whichever gamepad you plug in.

### SRDF (Semantic Robot Description Format)
**Meaning:** An XML file that complements a URDF with planning information for MoveIt: joint groups, end effectors, named poses and link pairs that need no collision check. The setup assistant generates it.
**Usage:** "Add a named home pose to the SRDF so we can call it from code."
**Related:** URDF, MoveIt, Self-Collision, allowed collision matrix
**Plain:** Extra notes about a robot for the movement planner, such as which joints make up the arm.
**Simple:** A body chart where someone has circled "arm" and "hand" and noted "elbow may touch the side".

### teleop_twist_keyboard / twist_mux
**Meaning:** Two small ROS tools for driving mobile robots. The first turns key presses into velocity commands; twist_mux chooses between several command sources by priority, so a joystick can override navigation.
**Usage:** "Give the joystick a higher priority in twist_mux so you can always take over."
**Related:** Twist, Teleoperation, Nav2, Mode Switching
**Plain:** One tool steers a robot with the keyboard. The other decides whose command counts when several arrive.
**Simple:** A driving school car: whoever has the instructor's pedals wins.

### BehaviorTree.CPP (Groot)
**Meaning:** A widely used C++ library that runs robot behavior trees described in XML, with Groot as its graphical editor and monitor. Nav2 uses it for its navigation logic, so behavior can be changed without recompiling.
**Usage:** "Open the tree in Groot, the recovery branch never gets ticked."
**Related:** Behavior Tree, Nav2, Finite State Machine, Recovery Behavior
**Plain:** A toolkit for describing a robot's decisions as a tree diagram that can be edited easily.
**Simple:** A choose-your-own-adventure book you can rearrange without rewriting every page.

### SLAM Toolbox (slam_toolbox)
**Meaning:** A ROS 2 package for 2D lidar SLAM, commonly used with Nav2. It can build maps live, save and continue them later, and localize in an existing map using a pose graph.
**Usage:** "Drive one loop with slam_toolbox, save the map, then hand it to Nav2."
**Related:** SLAM, Nav2, Pose Graph, map server
**Plain:** Software that lets a robot draw a floor plan while driving around, and keep improving it later.
**Simple:** Sketching a map of a new building as you walk it, then correcting it on the second round.

### robot_localization (EKF node)
**Meaning:** A ROS package that fuses odometry, IMU, GPS and other pose sources with an extended or unscented Kalman filter. It publishes the odom or map transform; wrong covariances or two nodes publishing the same transform are the usual trouble.
**Usage:** "Turn off the drive controller's tf, robot_localization already publishes odom."
**Related:** Extended Kalman Filter, Sensor Fusion, REP 105 frames, Odometry
**Plain:** A ready-made tool that combines several sensors into one best guess of where the robot is.
**Simple:** Asking three friends for the time and trusting the one with the better watch a bit more.

### cv_bridge / image_transport
**Meaning:** Two ROS packages for camera data: cv_bridge converts between ROS image messages and OpenCV images, and image_transport sends images raw or compressed. A wrong encoding such as RGB instead of BGR shows up as swapped colors.
**Usage:** "Faces look blue because cv_bridge delivers BGR and you display it as RGB."
**Related:** OpenCV, Image, Topic, Frame Rate
**Plain:** Two helpers that carry camera pictures between robot programs and turn them into a usable form.
**Simple:** A photo lab that prints your negatives, but only if you name the right film type.

### TurtleBot
**Meaning:** A series of affordable mobile robots designed as the reference platform for learning ROS. Many navigation and SLAM tutorials assume one, and simulated versions make it possible to follow along without hardware.
**Usage:** "Do the Nav2 tutorial on a simulated TurtleBot before touching our robot."
**Related:** Nav2, Differential Drive Kinematics, Gazebo, SLAM
**Plain:** A small wheeled robot that many people use to learn robot programming.
**Simple:** The recorder in music class: simple, affordable, and every lesson book is written for it.

### custom message (custom interface)
**Meaning:** A message, service or action definition you write for your own project when no standard type fits, kept in .msg, .srv or .action files. The package must generate code from it before nodes can use it.
**Usage:** "Put the custom messages in their own interfaces package so every node can depend on it."
**Related:** message, colcon, package, ros2 interface show
**Plain:** Designing your own form for robot messages when none of the ready-made ones holds what you need.
**Simple:** The standard order slip has no box for allergies, so the café prints its own version.

### publish rate (topic frequency)
**Meaning:** How often messages are sent on a topic, in hertz. It should suit the consumer: too slow and control acts on old data, too fast and processor and network are wasted.
**Usage:** "The camera publish rate dropped by half once we recorded to disk."
**Related:** ros2 topic hz, sampling frequency (sensor rate), timer, history depth (queue depth)
**Plain:** How many times per second a piece of information is sent around inside the robot.
**Simple:** A friend who texts their location every minute versus once an hour: one is far easier to meet.

### topic vs service vs action
**Meaning:** The three ways ROS nodes communicate. A topic is a continuous stream to any number of subscribers, a service is a short request with one reply, and an action is a long task with progress updates and cancellation.
**Usage:** "Driving to the dock takes a while, so make it an action, not a service."
**Related:** topic, service, action, service client
**Plain:** Three styles of messaging: a constant broadcast, a quick question with an answer, and a long job that reports progress.
**Simple:** A radio station, a question at an information desk, and ordering furniture with delivery updates you can still cancel.

### service client
**Meaning:** The part of a ROS node that calls a service offered by another node. It should wait until the service is available and call asynchronously, because blocking inside a callback can deadlock the node.
**Usage:** "Make the service client wait for the server before the first call."
**Related:** service, callback, deadlock (robot deadlock), ros2 service call
**Plain:** The part of a program that asks another part to do something and expects an answer.
**Simple:** A customer ringing a help line: first check someone picks up, then ask the question.

### stale data (old message)
**Meaning:** Sensor readings, transforms or commands that are too old to describe the present, caused by delays, dropped links, long queues or a stopped node. Robot code checks timestamps and rejects data beyond an age limit.
**Usage:** "Check the stamp, that obstacle is from stale data two seconds old."
**Related:** timestamp, timeout (command timeout), latency budget, queue (message queue)
**Plain:** Old information that no longer matches what is happening, which can make a robot act wrongly.
**Simple:** Crossing a road based on what you saw a while ago is risky; cars have moved since.

### TF extrapolation error (extrapolation into the future)
**Meaning:** A failure of a ROS transform lookup when the requested time lies outside the stored history, often slightly newer than the latest transform. Typical causes are unsynchronized clocks, delayed publishers or mixing simulated and real time.
**Usage:** "We get extrapolation into the future because the robot and laptop clocks differ."
**Related:** transform tree, timestamp, use_sim_time, clock synchronization
**Plain:** The program asks where something was at a moment it has no record of yet, so it gives up. TF is short for transform.
**Simple:** Asking for tomorrow's newspaper: it doesn't exist yet, even if tomorrow is very close.

### static transform (static_transform_publisher)
**Meaning:** A fixed relationship between two coordinate frames, such as where a lidar is bolted relative to the robot base. ROS publishes it once on a static topic, for example with the static_transform_publisher tool from tf2_ros.
**Usage:** "Add a static transform from base_link to the laser frame, or the scan has nowhere to go."
**Related:** transform tree, URDF, base_link, sensor mount (sensor placement)
**Plain:** A note telling the robot exactly where a part sits on its body, which never changes.
**Simple:** Your nose is always the same distance below your eyes, so you only need to say it once.

### tf2_echo and view_frames
**Meaning:** Two ROS 2 debugging tools. tf2_echo prints the transform between two named frames as it updates, and view_frames listens for a short while and saves a diagram of the whole frame tree.
**Usage:** "Run view_frames, I bet the camera frame isn't connected to the tree."
**Related:** transform tree, static transform (static_transform_publisher), RViz
**Plain:** One tool shows where one part of the robot is compared to another, the other draws a family tree of all the parts' positions.
**Simple:** One is asking how far the kitchen is from the front door, the other is drawing the floor plan.

### ros2 topic echo
**Meaning:** A ROS 2 command that subscribes to a topic and prints each message in the terminal, used to check whether data arrives and whether the values make sense.
**Usage:** "Do a ros2 topic echo on the scan and see if the ranges are all infinity."
**Related:** ros2 topic hz, topic, ros2 interface show, RViz
**Plain:** A command that lets you listen in on the messages flowing through the robot and read them on screen.
**Simple:** Like tuning a radio to one channel to hear exactly what is being said.

### ros2 topic hz
**Meaning:** A ROS 2 command that measures how often messages arrive on a topic and reports the average rate and timing spread. The result reflects what this listener receives, which network or load can lower.
**Usage:** "ros2 topic hz says the camera delivers only half the rate we configured."
**Related:** publish rate (topic frequency), ros2 topic echo, jitter, Quality of Service (QoS)
**Plain:** A command that counts how many messages per second show up. Hz, or hertz, means times per second.
**Simple:** Like standing at a bus stop with a watch to see how often the bus really comes.

### ros2 param
**Meaning:** The ROS 2 command group for a running node's settings: list them, read one with get, change one with set, or dump them to a file. A change takes effect only if the node handles it.
**Usage:** "Use ros2 param set to raise the max speed while we test, then save it to the YAML."
**Related:** parameter file (params.yaml), dynamic parameters (parameter callback), node
**Plain:** A command for looking at and changing the knobs of a running robot program.
**Simple:** Like opening a settings menu while the game is still running.

### ros2 pkg create
**Meaning:** A ROS 2 command that generates the skeleton of a new package with its manifest and build files, for either a CMake or a Python build type, optionally with dependencies and a sample node.
**Usage:** "Start with ros2 pkg create so the package.xml and setup files are already in place."
**Related:** package, colcon, workspace, package.xml
**Plain:** A command that sets up the empty folders and files for a new piece of robot software.
**Simple:** Like getting a new binder with the dividers and table of contents already inside.

### ros2 service call
**Meaning:** A ROS 2 command that sends a request to a service by hand, given the service name, type and values in YAML form, and prints the response. It is useful for testing a server without writing a client.
**Usage:** "Reset the odometry with a ros2 service call before the next run."
**Related:** service, service client, ros2 interface show
**Plain:** A command that lets you ask a robot program to do something yourself, and see its answer.
**Simple:** Like pressing the test button on a smoke alarm to see that it responds.

### ros2 interface show
**Meaning:** A ROS 2 command that prints the fields of a message, service or action definition, so you know what to fill in or read. Separator lines divide the request, response, goal, result and feedback parts.
**Usage:** "Check ros2 interface show for that type before you guess the field names."
**Related:** message, custom message (custom interface), ros2 topic echo
**Plain:** A command that shows the blank form behind a robot message: which boxes it has and what goes in each.
**Simple:** Reading the empty order form before filling it out.

### package not found (ros2 package not found)
**Meaning:** A common ROS 2 error meaning the current shell cannot locate the package. Typical causes are a workspace that was not built or not sourced, a failed build or a misspelled name.
**Usage:** "Package not found? Source install/setup.bash in that new terminal."
**Related:** colcon, workspace, ros2 pkg create, environment variables
**Plain:** The system says it can't find your piece of software, often because this window hasn't been told where to look.
**Simple:** The courier has the parcel's name but not the new address list, so to them the house doesn't exist.

### parameter file (params.yaml)
**Meaning:** A YAML file that holds node settings such as frame names, limits and rates, loaded at launch. In ROS 2 it is organized by node name, each with a ros__parameters key, so a wrong name means values are ignored.
**Usage:** "Put the speed limits in params.yaml instead of hard-coding them."
**Related:** ros2 param, launch file, YAML, dynamic parameters (parameter callback)
**Plain:** A text file with the robot's settings, so you can change behavior without rewriting the program.
**Simple:** A coffee machine's saved profile: strength and cup size written down once and loaded every morning.

### dynamic parameters (parameter callback)
**Meaning:** Settings a ROS node can accept while running. A registered callback checks each requested change, can reject invalid values and applies the new one, which allows tuning gains or limits without restarting.
**Usage:** "Add a parameter callback so we can tune the gain live."
**Related:** ros2 param, parameter file (params.yaml), callback, PID tuning
**Plain:** Settings you can change while the robot program keeps running, and the program notices right away.
**Simple:** Turning the shower tap while the water runs, instead of shutting off the house to change the temperature.

### launch arguments
**Meaning:** Named values passed to a ROS launch file, such as use_sim_time or a map path, that change which nodes start or how they are configured. Each is declared with an optional default and given as name:=value.
**Usage:** "Pass use_sim_time:=true as a launch argument when you run it against Gazebo."
**Related:** launch file, parameter file (params.yaml), use_sim_time, namespace
**Plain:** Choices you give when starting the robot software, like which map to use.
**Simple:** Telling the taxi driver the destination as you get in: same car, different trip.

### intra-process communication (zero-copy messages)
**Meaning:** Passing ROS messages between nodes in the same process through shared memory pointers instead of serializing and sending them. When enabled and ownership is handed over, large images or point clouds need not be copied.
**Usage:** "Enable intra-process comms and publish a unique_ptr, otherwise it still copies the image."
**Related:** component, serialization (CDR), point cloud, process (robot process)
**Plain:** Parts of the program in the same space hand over the data itself rather than making and sending a copy.
**Simple:** Handing someone the photo album across the table instead of photocopying every page for them.

### serialization (CDR)
**Meaning:** Turning a ROS message into a sequence of bytes for sending or recording, and back again. ROS 2 middleware typically uses CDR (Common Data Representation); for large sensor data this costs processor time.
**Usage:** "Half the CPU goes into serialization of point clouds nobody subscribes to remotely."
**Related:** DDS, intra-process communication (zero-copy messages), rosbag, message
**Plain:** Packing information into a flat row of numbers so it can travel, then unpacking it at the other end.
**Simple:** Taking a bookshelf apart into a flat box for shipping, with a set order so it can be rebuilt.

### single-threaded vs multi-threaded executor
**Meaning:** The executor decides how a ROS 2 node's callbacks run. A single-threaded one runs them one at a time, which is simple. A multi-threaded one can run them in parallel, if their callback groups allow it.
**Usage:** "Switching to a multi-threaded executor did nothing, both callbacks are still in the default group."
**Related:** reentrant callback group, callback, event loop (spin), race condition
**Plain:** One worker handles incoming tasks in turn, or several share them. Several are faster but must not trip over each other.
**Simple:** A shop with one till serves a single line. Opening more tills helps only if customers may use them.

### reentrant callback group
**Meaning:** A ROS 2 callback group whose callbacks may run at the same time, including several runs of the same one, given a multi-threaded executor. The default mutually exclusive group runs only one at a time.
**Usage:** "Put the service client in a reentrant group so the response can be handled while we wait."
**Related:** single-threaded vs multi-threaded executor, callback, mutex, deadlock (robot deadlock)
**Plain:** A setting that lets the program's reactions overlap instead of waiting for each other. Shared data then needs protection.
**Simple:** A self-service counter where many people serve themselves at once, even the same dish.

### node name collision
**Meaning:** Two running ROS nodes with the same name in the same namespace. ROS 2 allows both to start, but parameters, logs and introspection become ambiguous, so one may seem to ignore your settings.
**Usage:** "You launched the driver twice, that node name collision explains the weird parameters."
**Related:** node, namespace, launch file, ros2 param
**Plain:** Two programs answer to the same name, so you can't be sure which one you are talking to.
**Simple:** Two classmates called Sam: the teacher says Sam, and either one might answer.

### transient local (durability QoS)
**Meaning:** A ROS 2 durability setting where the publisher keeps its latest messages and delivers them to subscribers that join later. Both publisher and subscriber must be set to it for that to work. It suits rarely sent data such as maps. QoS means Quality of Service.
**Usage:** "RViz shows no map until you set the subscription to transient local."
**Related:** Quality of Service (QoS), history depth (queue depth), map server, static transform (static_transform_publisher)
**Plain:** The sender keeps the last message, so anyone who shows up late still gets it.
**Simple:** A notice pinned to the board: people arriving after it was announced can still read it.

### history depth (queue depth)
**Meaning:** The Quality of Service setting for how many recent messages ROS 2 keeps when using keep-last history. If the reader falls behind, the oldest are discarded. Small depths favor fresh data, larger ones absorb bursts.
**Usage:** "A depth of one for the camera, but keep more for commands we must not lose."
**Related:** Quality of Service (QoS), queue (message queue), stale data (old message), transient local (durability QoS)
**Plain:** How many unread messages are held before the oldest get thrown away.
**Simple:** A tray that holds five letters: when a sixth arrives, the oldest one is binned.

### multicast discovery problem
**Meaning:** ROS 2 nodes on different machines failing to find each other because the network, often Wi-Fi or a VPN, drops or limits the multicast traffic that DDS uses for discovery by default.
**Usage:** "Ping works but no topics show up, smells like a multicast discovery problem."
**Related:** DDS, discovery server (Fast DDS discovery server), ROS_DOMAIN_ID, firewall
**Plain:** The robot and the laptop are on the same network but never hear each other's hello.
**Simple:** Someone shouts names in a hall with thick curtains. People can still phone each other, but nobody hears the shout.

### discovery server (Fast DDS discovery server)
**Meaning:** A Fast DDS option where nodes register with a known server to learn about each other, instead of announcing themselves by multicast. It helps on networks that block multicast and cuts discovery traffic.
**Usage:** "Point both machines at the discovery server and the topics appear."
**Related:** multicast discovery problem, DDS, environment variables, node
**Plain:** A meeting point where robot programs sign in to find one another.
**Simple:** Instead of calling out across a crowd, everyone checks the guest list at the front desk.

### cmd_vel
**Meaning:** The conventional ROS topic name for velocity commands to a mobile base, carrying linear and angular speed as a Twist or TwistStamped message. Teleoperation and navigation publish to it, and the base controller listens.
**Usage:** "Echo cmd_vel to see whether navigation is even asking the robot to move."
**Related:** message, diff_drive_controller, velocity smoother, teleoperation
**Plain:** The channel where the robot is told how fast to drive and turn. The name is short for command velocity.
**Simple:** Like the gas pedal and steering wheel combined into one stream of instructions.

### NavSatFix
**Meaning:** The standard ROS message, sensor_msgs/msg/NavSatFix, for a satellite position: latitude, longitude, altitude, fix status and covariance describing how uncertain the position is.
**Usage:** "Check the NavSatFix status and covariance before feeding it into the filter."
**Related:** GNSS, message, covariance matrix, RTK fix vs float
**Plain:** A standard message saying where on Earth the robot is according to satellites, and how sure it is.
**Simple:** Like a friend texting their map pin together with how wide the blue circle around it is.

### DiagnosticArray (diagnostic_updater)
**Meaning:** The standard ROS message holding a list of device status entries, each with a level, name, message and key-value details. The diagnostic_updater library helps nodes publish it regularly on the diagnostics topic.
**Usage:** "Use diagnostic_updater so the motor driver reports temperature in a DiagnosticArray."
**Related:** diagnostics, message, fault handling, telemetry
**Plain:** A common report format where each part of the robot says whether it is fine, worried or broken.
**Simple:** A school report card with one line per subject, each with a grade and a remark.

### controller manager (controller_manager)
**Meaning:** The ros2_control component that loads, configures, activates and switches controllers and connects them to hardware interfaces in one update loop. It prevents two controllers from claiming the same command interface.
**Usage:** "The controller manager won't activate it because another controller already owns those joints."
**Related:** ros2_control, hardware interface, diff_drive_controller, joint trajectory controller
**Plain:** The part that decides which control program is currently in charge of the robot's motors.
**Simple:** Like a driving instructor who makes sure only one person holds the wheel at a time.

### diff_drive_controller
**Meaning:** A ros2_control controller for differential-drive robots that turns velocity commands into left and right wheel speeds and computes odometry from wheel feedback. It needs correct wheel radius and separation.
**Usage:** "The robot overshoots turns, check wheel_separation in the diff_drive_controller config."
**Related:** differential drive (two-wheel drive), cmd_vel, wheel odometry, controller manager (controller_manager)
**Plain:** A ready-made program that turns drive and turn orders into speeds for two wheels and tracks how far the robot has gone.
**Simple:** You say go left gently, and it works out that the right wheel should spin a bit faster.

### visual and collision mesh (URDF meshes)
**Meaning:** A URDF link can carry two shapes: a detailed visual mesh for display and a simpler collision geometry for planning and physics. Simple shapes make collision checks faster and simulation more stable.
**Usage:** "Don't reuse the CAD export as collision mesh, the planner crawls."
**Related:** URDF, collision checking, Gazebo, link
**Plain:** The robot model has a pretty outfit for looking at and a rough outline for working out bumps.
**Simple:** A statue is packed in a plain box: the box is what matters for whether it fits through the door.

### Gazebo plugin (simulated sensor plugin)
**Meaning:** A software module loaded into the Gazebo simulator to add behavior, such as producing camera or lidar data or driving wheels. A bridge or ROS-aware plugin then makes the data available to ROS nodes.
**Usage:** "The model spawns but publishes no scan, the sensor plugin isn't loaded."
**Related:** Gazebo, world file, physics engine, sim-to-real gap
**Plain:** An add-on that gives the virtual robot working senses or motors inside the simulator.
**Simple:** Like snapping a battery pack and a lamp onto a toy model so it actually does something.

### world file
**Meaning:** A file that describes a simulation scene in Gazebo: ground, walls, objects, lights and physics settings, usually in SDF format. Robots can be included in it or spawned into the running world.
**Usage:** "Add the shelves to the world file so the lidar has something to see."
**Related:** SDF, Gazebo plugin (simulated sensor plugin), physics engine, simulation
**Plain:** The description of the pretend room or landscape in which the virtual robot moves.
**Simple:** Like the stage set for a play: floor, furniture and lighting are placed before the actor walks on.

### ROS in Docker
**Meaning:** Running ROS inside containers so every machine uses the same distribution and dependencies. Device access, graphical tools and network settings for discovery need explicit configuration, and real-time behavior still depends on the host.
**Usage:** "With ROS in Docker, use host networking or the nodes won't see the robot."
**Related:** Docker image, ROS distribution, multicast discovery problem, deployment (robot deployment)
**Plain:** Packing the robot software with everything it needs into a sealed box that runs the same on any computer.
**Simple:** A lunchbox with food and cutlery inside: wherever you open it, you have what you need.

### nav2_bringup
**Meaning:** The Nav2 package with launch files, example parameters and configurations that start the whole navigation stack, including map handling, localization, planner, controller and behavior tree. Teams usually copy and adapt its parameter file.
**Usage:** "Start from nav2_bringup and change the footprint and frame names for our robot."
**Related:** Nav2, launch file, parameter file (params.yaml), bt_navigator
**Plain:** A starter bundle that switches on all the pieces a robot needs to find its way.
**Simple:** One master switch that turns on the lights, heating and music in the right order.

### controller server (Nav2 controller)
**Meaning:** The Nav2 server that follows a given path by repeatedly computing velocity commands from the robot's pose and the local costmap, using a plugin algorithm such as DWB or MPPI.
**Usage:** "The global path is fine, but the controller server oscillates in the doorway."
**Related:** planner server (Nav2 planner), local costmap, cmd_vel, bt_navigator
**Plain:** The part that actually steers the robot along its route and swerves around things nearby.
**Simple:** The driver, who follows the route on the map but turns the wheel to avoid a parked bike.

### planner server (Nav2 planner)
**Meaning:** The Nav2 server that computes a path from the robot to the goal over the global costmap, using a plugin such as NavFn or Smac. It outputs a route, not motor commands.
**Usage:** "The planner server finds no path because inflation closes off the aisle."
**Related:** controller server (Nav2 controller), global costmap, A* search, bt_navigator
**Plain:** The part that works out which way to go across the whole map before the robot sets off.
**Simple:** Like drawing the route on a city map before you get on your bike.

### bt_navigator
**Meaning:** The Nav2 node that receives navigation goals and runs a behavior tree coordinating path planning, path following and recovery actions such as clearing costmaps or backing up.
**Usage:** "Edit the bt_navigator tree so it waits before it tries spinning."
**Related:** behavior tree, planner server (Nav2 planner), controller server (Nav2 controller), recovery behavior
**Plain:** The coordinator that decides the next step on a trip, including what to try when the robot gets stuck.
**Simple:** A tour guide who sends someone to find the way, leads the group and has a plan if a street is closed.

### velocity smoother
**Meaning:** A node, such as the one in Nav2, that takes velocity commands and limits how quickly speed and turning rate may change before they reach the base, reducing jolts, wheel slip and tipping.
**Usage:** "Add the velocity smoother, the robot lurches every time the controller changes its mind."
**Related:** acceleration, cmd_vel, jerk, controller server (Nav2 controller)
**Plain:** A filter that turns sudden speed orders into gentle ones before the motors get them.
**Simple:** Like a dimmer that raises the light gradually instead of snapping it on.

### PlotJuggler
**Meaning:** A desktop tool for plotting time series from recorded logs and live robot data, including ROS topics. Engineers drag signals onto plots to compare commands with feedback and spot delays, noise or oscillation.
**Usage:** "Overlay target and measured speed in PlotJuggler and you'll see the lag."
**Related:** rosbag, PID tuning, telemetry, RViz
**Plain:** A program that draws graphs of the robot's numbers over time so you can see what went wrong.
**Simple:** Like a heart monitor trace: problems that are hidden in a list of numbers jump out as a shape.
