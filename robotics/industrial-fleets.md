# Industrial Robots, Automation Cells and Fleets

Robot programming, typical factory and warehouse tasks, and the software that coordinates fleets of mobile robots.

### robot programming language (KRL, RAPID, KAREL)
**Meaning:** The vendor-specific language of an industrial robot controller, such as KRL for KUKA, RAPID for ABB, TP and KAREL for FANUC or URScript for Universal Robots. Programs do not carry over between brands without translation.
**Usage:** "That cell runs RAPID, so the KUKA program has to be rewritten."
**Related:** robot arm, Teach Pendant, offline programming, robot cell
**Plain:** Each big robot maker has its own programming language. A program for one brand does not run on another.
**Simple:** A knitting pattern in Norwegian: the stitches exist everywhere, but you must translate it first.

### offline programming (OLP, robot simulation software)
**Meaning:** Creating and testing robot programs in a 3D model of the cell instead of on the running robot. Production continues meanwhile, but small differences between model and reality usually need a touch-up on site.
**Usage:** "Do the weld paths with offline programming, we only get the line for one shift."
**Related:** robot programming language, Kinematic Calibration, Digital Twin, Teach Pendant
**Plain:** Preparing the robot's movements on a computer, so the real robot can keep working.
**Simple:** Planning a road trip on the map at home instead of at every crossing.

### PTP and linear motion (MoveJ, MoveL)
**Meaning:** The two basic industrial robot moves. Point-to-point moves every joint along its fastest route, so the tool travels in a curve; linear motion keeps the tool on a straight line but can fail near singularities.
**Usage:** "Use MoveL for the last ten centimeters, MoveJ swings the gripper into the fixture."
**Related:** Joint Space, Cartesian Space, Singularity, blend radius
**Plain:** A robot can move the quickest way, in a curve, or exactly along a straight line.
**Simple:** Swinging your arm to grab a glass versus drawing a line along a ruler.

### blend radius (zone, fly-by point)
**Meaning:** A setting that lets a robot round off a waypoint and start the next move before fully reaching it. It avoids stops and shortens cycle time, but the tool no longer passes exactly through the point.
**Usage:** "Set a 20 mm blend radius on the via points and we save a second per cycle."
**Related:** PTP and linear motion, Waypoint, cycle time, Path Smoothing
**Plain:** The robot cuts the corner slightly instead of stopping at each point. That is faster and smoother.
**Simple:** A cyclist sweeping through a bend instead of stopping and turning on the spot.

### payload rating (robot payload, payload identification)
**Meaning:** The maximum mass a robot can carry at the wrist, including the gripper, usually tied to a limit for how far the load's center may stick out. A wrong payload setting causes poor motion or false collision stops.
**Usage:** "The gripper alone weighs 3 kilos, so a 5-kilo payload rating isn't enough."
**Related:** center of mass, end-of-arm tooling, robot arm, Inverse Dynamics
**Plain:** How much weight a robot arm can carry. The gripper counts too.
**Simple:** A luggage limit that includes the weight of the empty suitcase.

### palletizing (depalletizing)
**Meaning:** Stacking boxes or bags on a pallet in a stable pattern, or taking them off again. Uniform goods are a standard robot task; mixed-size pallets need vision and pattern planning.
**Usage:** "Palletizing is the easy win, same box all day and heavy work for people."
**Related:** Pick-and-Place, bin picking, robot cell, payload rating
**Plain:** A robot stacks boxes neatly on a wooden platform for shipping, or unloads them.
**Simple:** Playing Tetris with real boxes, eight hours a day.

### machine tending (CNC loading)
**Meaning:** Using a robot to load raw parts into a machine, start it and remove finished parts. The robot itself is simple; reliable door, clamping and fault signals between the two machines take most of the effort.
**Usage:** "Machine tending lets the mill run through the night without an operator."
**Related:** robot cell, Interlock, cycle time, tool changer
**Plain:** A robot feeds a machine with parts and takes out the finished ones.
**Simple:** A baker sliding trays into the oven and pulling out the finished rolls all night.

### conveyor tracking (line tracking)
**Meaning:** Synchronizing a robot with a moving conveyor so it can pick or process parts without stopping the belt. An encoder measures belt travel, and a camera or light barrier tells where each part is.
**Usage:** "Conveyor tracking drifts because the belt slips on the encoder wheel."
**Related:** Pick-and-Place, Encoder, Coordinate Frame, hardware-triggered camera
**Plain:** The robot moves along with the belt, so it can grab things while they keep moving.
**Simple:** Taking your suitcase off the airport carousel while walking beside it.

### tool changer (automatic tool changer, quick changer)
**Meaning:** A coupling at the robot's wrist that lets it drop one tool and pick up another by itself, including air and electrical connections. It adds weight and height, which reduce usable payload and require a new tool frame per tool.
**Usage:** "With a tool changer the same arm can grip, screw and then sand."
**Related:** end-of-arm tooling, payload rating, TCP, gripper
**Plain:** A connector that lets a robot swap its hand by itself, for example a gripper for a screwdriver.
**Simple:** An electric toothbrush whose heads click on and off.

### VDA 5050
**Meaning:** A standard interface, initiated by the German automotive and logistics industry, between driverless transport vehicles and a central control system. It exchanges orders and status as JSON over MQTT, so vehicles from different makers can share one fleet manager.
**Usage:** "Ask the vendor for VDA 5050 support, we don't want a second fleet manager."
**Related:** mobile robot, multi-robot coordination, MQTT, Open-RMF
**Plain:** A common language that lets transport robots from different makers obey the same control center.
**Simple:** Air traffic control: any airline's pilot understands the same instructions.

### Open-RMF (Robotics Middleware Framework)
**Meaning:** An open-source framework built on ROS 2 that coordinates robot fleets from several vendors and connects them with doors, elevators and building systems. It negotiates shared space so fleets do not block one another.
**Usage:** "Open-RMF holds the cleaning robot until the delivery fleet has left the corridor."
**Related:** multi-robot coordination, VDA 5050, ROS 2, MAPF
**Plain:** Free software that makes different robots in one building share corridors, doors and elevators.
**Simple:** A caretaker who hands out the elevator key so the movers and the cleaners don't collide.
