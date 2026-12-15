# ROS and Middleware

## Core Concepts

### Node
**Meaning:** A process that performs computation, subscribes to topics, publishes messages, or provides services.
**Usage:** "The navigation node publishes odometry on the /odom topic."
**Related:** Publisher, Subscriber, Topic, Service

### Publisher
**Meaning:** A node that sends messages to a topic, fanning out to zero or more subscribers.
**Usage:** "The laser scanner publisher sends a PointCloud2 message at 10 Hz."
**Related:** Topic, Subscriber, Message, Node

### Subscriber
**Meaning:** A node that receives messages published to a topic and processes them.
**Usage:** "The obstacle detector subscribes to /scan and publishes collision warnings."
**Related:** Publisher, Topic, Message, Node

### Topic
**Meaning:** A named bus over which nodes exchange messages of a single type.
**Usage:** "Tf2 transforms are broadcast on the /tf topic."
**Related:** Publisher, Subscriber, Message, QoS

### Service
**Meaning:** A synchronous request/response mechanism between nodes, defined by a request and response message type.
**Usage:** "The move_base client calls the /move_base service with a NavigationGoal."
**Related:** Topic, Action, Request, Response

### Action
**Meaning:** An asynchronous goal/cancel/feedback protocol for long-running tasks, with a result at completion.
**Usage:** "The client sends a FollowPath goal and receives periodic feedback."
**Related:** Goal, Feedback, Result, Service

### Message
**Meaning:** A typed data structure exchanged over a topic, service, or action.
**Usage:** "The Odometry message contains pose, twist, and covariance fields."
**Related:** Topic, Service, Action, Header

## Middleware and Transport

### DDS
**Meaning:** Data Distribution Service, the underlying middleware protocol that ROS 2 uses for inter-process communication.
**Usage:** "The QoS reliability policy is set to Reliable for the /tf topic."
**Related:** QoS, Domain, RTPS, Discovery

### QoS
**Meaning:** Quality-of-Service settings that control reliability, durability, history and resource limits for topics and services.
**Usage:** "The sensor data publisher uses BestEffort QoS to drop old frames."
**Related:** Reliability, Durability, History, Latency

### Domain ID
**Meaning:** An integer that isolates ROS 2 graphs on the same network, preventing cross-talk.
**Usage:** "Two robots on the same bench use different domain IDs to avoid topic collisions."
**Related:** DDS, Discovery, Namespace, Graph

### RTPS
**Meaning:** Real-Time Publish-Subscribe protocol, the wire protocol implementing DDS discovery and data exchange.
**Usage:** "The RTPS discovery traffic appears as multicast UDP packets on the network."
**Related:** DDS, Transport, Discovery, Multicast

### Discovery
**Meaning:** The mechanism by which ROS 2 nodes find each other on the network without a central master.
**Usage:** "Discovery failed because the subnet blocked multicast packets."
**Related:** DDS, RTPS, Domain ID, Graph

## Configuration and Launch

### Launch File
**Meaning:** A file that starts multiple nodes, sets parameters, and launches dependencies with one command.
**Usage:** "The launch file starts robot_state_publisher, joystick, and rviz simultaneously."
**Related:** Node, Parameter, Include, Remap

### Package
**Meaning:** A ROS file hierarchy containing nodes, launch files, config, messages, services and plugins.
**Usage:** "The nav2 package provides the navigation stack for mobile robots."
**Related:** CMake, Manifest, Dependencies, Colcon

### Parameter
**Meaning:** A named value that configures a node's behavior at startup or runtime.
**Usage:** "I set the scan_frequency parameter to 20.0 before running the driver."
**Related:** Server, Value, Namespace, Configuration

### Namespace
**Meaning:** A hierarchical naming scope that groups related nodes and topics under a common prefix.
**Usage:** "All teleop nodes live under the /teleop namespace to avoid name collisions."
**Related:** Node, Topic, Parameter, Prefix

### Remap
**Meaning:** A launch-file directive that redirects a node's published or subscribed name to a different topic.
**Usage:** "I remap /camera/image to /front_camera/image in the launch file."
**Related:** Launch, Topic, Node, Alias

## Transforms and Time

### tf2
**Meaning:** The transform library that tracks coordinate-frame relationships over time.
**Usage:** "Before localizing, I wait for the odom to base_link transform to become available."
**Related:** Transform, Coordinate Frame, Odometry, Stamp

### Transform
**Meaning:** A rigid-body relationship between two coordinate frames, represented by translation and rotation.
**Usage:** "The robot_state_publisher broadcasts transforms from joint states."
**Related:** tf2, Coordinate Frame, Quaternion, Matrix

### Coordinate Frame
**Meaning:** A reference frame with origin and axes for expressing positions and orientations.
**Usage:** "The map frame is the fixed reference for all navigation poses."
**Related:** Transform, tf2, Base Link, Odometry

### Base Link
**Meaning:** The canonical root frame of the robot, typically at the base center.
**Usage:** "All sensor frames are children of base_link in the tf tree."
**Related:** Coordinate Frame, tf2, Robot State

### Odometry
**Meaning:** An estimate of pose and velocity derived from wheel encoders or visual odometry, forming the odom frame.
**Usage:** "The wheel odometry drifts over time and needs correction from lidar."
**Related:** Frame, tf2, Pose, Drift

### Clock
**Meaning:** A ROS topic that provides a simulated or real time source for synchronized timestamps.
**Usage:** "The /clock topic drives the simulation clock in Gazebo."
**Related:** Time, Stamp, Simulation, Synchronization

### Stamp
**Meaning:** A timestamp attached to a message header indicating acquisition time.
**Usage:** "I compare the header stamp against the current clock to detect latency."
**Related:** Header, Time, Clock, Synchronization

## Recording and Visualization

### rosbag
**Meaning:** A format for recording and replaying ROS message data, storing topic, timestamp and message payload.
**Usage:** "I recorded the 30-minute test drive into a rosbag for later analysis."
**Related:** Topic, Recording, Playback, Compression

### Record
**Meaning:** The act of capturing published messages into a rosbag file for offline replay.
**Usage:** "We record all sensor topics on field tests to reproduce failures."
**Related:** rosbag, Playback, Topic, Storage

### Playback
**Meaning:** Replaying recorded messages from a rosbag to simulate live sensor data.
**Usage:** "Playback the bag at 0.5x speed to debug the planner's edge case."
**Related:** rosbag, Record, Replay, Simulation

### rviz
**Meaning:** A 3D visualization tool for ROS data: displays robots, sensors, maps, and tf2 transforms.
**Usage:** "I opened rviz and set the Fixed Frame to map to see the robot's path."
**Related:** Display, LaserScan, Odometry, Map

### Gazebo
**Meaning:** A physics-based robotics simulator that publishes ROS topics from simulated sensors and actors.
**Usage:** "The Gazebo world publishes model states so the controller can read simulated joint values."
**Related:** Simulation, Physics, Plugin, Model

### Simulation
**Meaning:** A virtual environment that models robot physics and sensors for safe testing without hardware.
**Usage:** "We run the full autonomy stack in simulation before touching the real robot."
**Related:** Gazebo, Physics, Digital Twin, Model

## Node Graph and Communication

### Master
**Meaning:** The ROS 1 graph tracker that maintains the registry of nodes, topics, services and their connections.
**Usage:** "If the Master crashes, all nodes lose their registry and must restart."
**Related:** Node, Registry, ROS 1, Graph

### Graph
**Meaning:** The collective network of nodes, topics, services and actions in a running system.
**Usage:** "The rqt_graph shows the planner subscribing to /scan and publishing /cmd_vel."
**Related:** Node, Topic, Master, Discovery

### rqt_graph
**Meaning:** A GUI tool that visualizes the node-topic-service relationship graph.
**Usage:** "I opened rqt_graph to verify the camera driver is publishing to the expected topic."
**Related:** Graph, Node, Topic, Visualization

### Topic Statistics
**Meaning:** Runtime measurement of message rate, bandwidth, and latency for each topic.
**Usage:** "Topic statistics show the camera topic consuming 80 Mbps."
**Related:** Topic, Bandwidth, Rate, Latency

### Throttle
**Meaning:** Limiting a publisher's rate to reduce bandwidth or CPU load.
**Usage:** "The image publisher throttles to 5 Hz to save network bandwidth."
**Related:** Publisher, Bandwidth, Rate, QoS

### Latch
**Meaning:** A publisher QoS setting that retains the last message for new subscribers joining later.
**Usage:** "The map publisher latches so late-joining planners still receive the map."
**Related:** QoS, Durability, Publisher, Topic

## Message Types

### Header
**Meaning:** Standard message fields containing sequence number, timestamp, and frame ID.
**Usage:** "All sensor messages carry a Header with the capture timestamp."
**Related:** Message, Stamp, Frame ID, Sequence

### LaserScan
**Meaning:** A message type containing 2D laser range measurements with angle increment and range limits.
**Usage:** "The LaserScan message arrives at 10 Hz from the lidar driver."
**Related:** Sensor, Range, Angle, Message

### PointCloud2
**Meaning:** A message type for organized or unorganized 3D point clouds from depth sensors or lidar.
**Usage:** "The PointCloud2 includes xyz, rgb, and intensity fields."
**Related:** Message, LiDAR, Depth, Sensor

### Odometry Message
**Meaning:** A message containing pose, twist, and covariance of a frame relative to its parent.
**Usage:** "The wheel odometry publishes pose with growing covariance over time."
**Related:** Pose, Twist, Covariance, tf2

### JointState
**Meaning:** A message containing positions, velocities, and efforts for all joints in a robot.
**Usage:** "robot_state_publisher subscribes to JointState to compute forward kinematics."
**Related:** Joint, Kinematics, tf2, Robot State

### Twist
**Meaning:** A message representing linear and angular velocity in 3D.
**Usage:** "The controller subscribes to cmd_vel Twist messages to drive the wheels."
**Related:** Velocity, Motion, Command, Control

### PoseStamped
**Meaning:** A message containing a pose with a header (timestamp and frame ID).
**Usage:** "The planner publishes the goal as a PoseStamped in the map frame."
**Related:** Pose, Header, Frame, Goal

### OccupancyGrid
**Meaning:** A 2D grid of cells each storing occupancy probability, used for navigation maps.
**Usage:** "The OccupancyGrid map marks walls as occupied cells."
**Related:** Map, Grid, Probability, Navigation

### Image
**Meaning:** A raw image message containing pixel data, encoding, step, and dimensions.
**Usage:** "The camera publishes Image messages on /camera/image_raw."
**Related:** Camera, Sensor, Pixel, Encoding

## ROS 2 Specific

### ROS 2
**Meaning:** The second generation of the Robot Operating System, built on DDS with real-time and security features.
**Usage:** "We migrated the fleet from ROS 1 Noetic to ROS 2 Humble."
**Related:** ROS 1, DDS, Node, QoS

### Component
**Meaning:** A node packaged as a shared library that can be loaded into a single process for zero-copy communication.
**Usage:** "The camera and detector run as components in one container."
**Related:** Node, Process, Composition, Zero-copy

### Lifecycle Node
**Meaning:** A managed node with explicit states: unconfigured, inactive, active, finalized, error.
**Usage:** "The lifecycle manager transitions the driver to active after calibration."
**Related:** Component, State, Management, Configuration

### Middleware
**Meaning:** The communication layer (e.g., Fast DDS, Cyclone DDS) abstracting transport for ROS 2.
**Usage:** "Cyclone DDS is configured as the middleware for low-latency operation."
**Related:** DDS, Transport, ROS 2, RMW

### RMW
**Meaning:** ROS Middleware Interface, the abstraction layer between ROS 2 client library and DDS implementation.
**Usage:** "The rmw_fastrtps_cpp implementation provides the DDS binding."
**Related:** Middleware, DDS, Implementation, Interface

### Executor
**Meaning:** The event loop that dispatches callbacks for subscriptions, services, actions and timers.
**Usage:** "The SingleThreadedExecutor processes callbacks sequentially in the main thread."
**Related:** Callback, Thread, Node, Scheduling

### Callback Group
**Meaning:** A grouping of callbacks that controls whether they can run concurrently or sequentially.
**Usage:** "The perception callbacks are in a MutuallyExclusive callback group."
**Related:** Executor, Callback, Concurrency, Thread

### ROS Domain ID
**Meaning:** See Domain ID.
**Usage:** "Set ROS_DOMAIN_ID=42 to isolate this robot from others on the network."
**Related:** Domain ID, DDS, Network

## Build and Package Management

### colcon
**Meaning:** The ROS 2 build tool that builds packages in parallel and respects dependencies.
**Usage:** "colcon build --symlink-install speeds up development iterations."
**Related:** Package, Build, CMake, Dependencies

### CMake
**Meaning:** The build system configuration language used by ROS packages to declare targets and dependencies.
**Usage:** "The CMakeLists.txt defines the executable and links against rclcpp."
**Related:** Build, Package, Dependencies, Configure

### Manifest
**Meaning:** The package.xml file declaring name, version, dependencies, and export information.
**Usage:** "package.xml lists rclcpp and sensor_msgs as dependencies."
**Related:** Package, Dependencies, Version, Export

### ament
**Meaning:** The ROS 2 build system macros and conventions layered on CMake.
**Usage:** "ament_cmake provides the find_package macros for ROS 2 packages."
**Related:** CMake, Build, Macros, Conventions

### Extension
**Meaning:** A plugin loaded at runtime via pluginlib, extending a generic interface.
**Usage:** "The navigation server loads the Nav2 controller plugin by name."
**Related:** Plugin, pluginlib, Interface, Runtime

## Distributions

### ROS 1
**Meaning:** The first generation of ROS, using a central master for discovery.
**Usage:** "Legacy hardware still runs ROS 1 Noetic until drivers are ported."
**Related:** Master, ROS 2, Distribution

### Noetic
**Meaning:** The last ROS 1 distribution, released in 2020.
**Usage:** "The warehouse fleet still runs on Noetic for hardware compatibility."
**Related:** ROS 1, Distribution, LTS

### Humble
**Meaning:** A long-term support ROS 2 distribution released in 2022.
**Usage:** "Production robots are pinned to Humble LTS."
**Related:** ROS 2, Distribution, Iron, Rolling

### Iron
**Meaning:** A ROS 2 long-term support distribution released in 2023.
**Usage:** "We deploy Iron for new customers needing longer support."
**Related:** ROS 2, Distribution, Humble, Jazzy

### Jazzy
**Meaning:** A ROS 2 long-term support distribution released in 2024.
**Usage:** "Jazzy is the target LTS for the 2025 platform refresh."
**Related:** ROS 2, Distribution, Iron, Rolling

### Rolling
**Meaning:** The continuously updated development distribution of ROS 2 between LTS releases.
**Usage:** "CI tests against Rolling to catch regressions early."
**Related:** ROS 2, Distribution, LTS, Testing

## Tools and Debugging

### ros2 topic list
**Meaning:** A command-line tool listing all active topics and their message types.
**Usage:** "ros2 topic list shows /scan is missing, so the driver failed to start."
**Related:** Topic, CLI, Debugging, Discovery

### ros2 node list
**Meaning:** A command-line tool listing all running nodes.
**Usage:** "ros2 node list confirms the camera node is alive."
**Related:** Node, CLI, Debugging, Graph

### ros2 bag
**Meaning:** A command-line tool for recording, playing, and inspecting rosbag2 files.
**Usage:** "ros2 bag record -a captures all topics for a field test."
**Related:** rosbag, Record, Playback, CLI

### ros2 doctor
**Meaning:** A command-line tool that checks the system for ROS 2 installation and configuration issues.
**Usage:** "ros2 doctor reported a missing Fast DDS configuration file."
**Related:** CLI, Diagnostics, Configuration, Health

### rqt
**Meaning:** A Qt-based GUI plugin framework for ROS tools like plot, graph, and image view.
**Usage:** "I use rqt_plot to graph the angular velocity over time."
**Related:** GUI, Visualization, Plugin, Tools

### launch_testing
**Meaning:** A framework for integration-testing launch files and node interactions.
**Usage:** "launch_testing verifies the navigation stack starts and publishes odometry."
**Related:** Testing, Launch, Integration, CI

## Security and Real-Time

### SROS2
**Meaning:** Secure ROS 2, adding DDS-Security authentication and encryption.
**Usage:** "SROS2 enforces certificate-based authentication between nodes."
**Related:** Security, DDS, Authentication, Encryption

### DDS Security
**Meaning:** Extensions to DDS providing authentication, access control, and cryptographic protection.
**Usage:** "DDS Security plugin rejects nodes without a valid certificate."
**Related:** SROS2, Authentication, Encryption, Certificates

### Real-Time
**Meaning:** Execution with bounded latency guarantees, critical for control loops.
**Usage:** "The motor controller runs at 1 kHz real-time to meet stability requirements."
**Related:** Latency, Determinism, Control, Scheduling

### Latency
**Meaning:** The delay between message publication and subscriber processing.
**Usage:** "End-to-end latency from camera to planner is 45 milliseconds."
**Related:** Timing, QoS, Performance, Delay

### Shared Memory
**Meaning:** A transport mechanism where publisher and subscriber share memory regions for zero-copy delivery.
**Usage:** "Shared memory transport drops camera latency from 20 ms to 2 ms."
**Related:** Transport, Zero-copy, Performance, DDS

## Advanced Concepts

### Pluginlib
**Meaning:** A library for loading plugin classes at runtime by name from a plugin description file.
**Usage:** "pluginlib loads the BT Navigator plugin based on the XML configuration."
**Related:** Plugin, Extension, Runtime, Factory

### Behavior Tree
**Meaning:** A hierarchical decision structure used in Nav2 for task sequencing and recovery.
**Usage:** "The behavior tree retries path planning if the first attempt fails."
**Related:** Nav2, Planning, Recovery, Task

### Nav2
**Meaning:** Navigation2, the ROS 2 navigation stack providing path planning, control, and recovery behaviors.
**Usage:** "Nav2's DWB controller generates velocity commands from the costmap."
**Related:** Navigation, Planning, Control, ROS 2

### Costmap
**Meaning:** A grid-based representation of obstacle costs used for path planning and avoidance.
**Usage:** "The costmap inflates obstacles so the planner keeps a safety margin."
**Related:** OccupancyGrid, Planning, Obstacle, Inflation

### Inflation Layer
**Meaning:** A costmap layer that expands obstacle costs outward by a configurable radius.
**Usage:** "The inflation layer sets lethal cost near walls and fading cost beyond."
**Related:** Costmap, Obstacle, Safety, Margin

### Static Layer
**Meaning:** A costmap layer that loads a static occupancy grid map.
**Usage:** "The static layer provides the base map from the SLAM output."
**Related:** Costmap, Map, OccupancyGrid, Layer

### Obstacle Layer
**Meaning:** A costmap layer that marks obstacles from live sensor data.
**Usage:** "The obstacle layer subscribes to /scan and updates dynamic obstacles."
**Related:** Costmap, Sensor, LaserScan, Dynamic

### Voxel Layer
**Meaning:** A costmap layer storing a 3D voxel grid for tall obstacles like shelves.
**Usage:** "The voxel layer prevents the robot from driving under low shelves."
**Related:** Costmap, Voxel, 3D, Obstacle

### Recovery Behavior
**Meaning:** Actions a robot takes when navigation fails, like clearing costmaps or rotating in place.
**Usage:** "The recovery behavior spins the robot to re-scan after a planner failure."
**Related:** Nav2, Costmap, Failure, Behavior Tree

### TF Tree
**Meaning:** The tree structure of coordinate frames connected by transforms.
**Usage:** "The tf tree shows map -> odom -> base_link -> laser."
**Related:** tf2, Coordinate Frame, Transform, Hierarchy

### Frame ID
**Meaning:** The string identifier of a coordinate frame associated with a message.
**Usage:** "Every sensor message carries a frame_id matching its tf2 frame."
**Related:** Header, Coordinate Frame, tf2, Message

### Sequence Number
**Meaning:** A monotonically increasing integer in the message header for ordering and loss detection.
**Usage:** "The sequence number jumps from 1024 to 1027, indicating dropped frames."
**Related:** Header, Message, Ordering, Loss