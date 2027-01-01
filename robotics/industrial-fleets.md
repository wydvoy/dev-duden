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

### guided path (magnetic tape guidance)
**Meaning:** A fixed route marked in the floor with magnetic tape, painted lines or embedded wire that a simple transport vehicle follows with a sensor. It is cheap and predictable, but changing routes means changing the floor, and obstacles make it wait.
**Usage:** "The magnetic tape got torn by a forklift, so the cart stopped at that corner."
**Related:** mobile robot (AMR, AGV), path following, VDA 5050
**Plain:** The vehicle follows a line laid on or under the floor to get from one station to the next.
**Simple:** A toy train goes only where the track goes. To visit a new room, you have to lay more track.

### goods-to-person
**Meaning:** A warehouse approach where robots or automated storage bring shelves or totes to a worker at a fixed station, instead of the worker walking to the goods. It cuts walking time and lets storage be packed more densely.
**Usage:** "In the goods-to-person area the robot brings the rack, and a light shows which bin to pick."
**Related:** pick rate (picks per hour), mobile robot (AMR, AGV), warehouse management system (WMS)
**Plain:** The shelves come to the worker, so nobody has to walk around searching for items.
**Simple:** A sushi conveyor belt brings the dishes past your seat instead of making you go to the kitchen.

### warehouse management system (WMS)
**Meaning:** The business software that tracks stock locations and orders and creates the picking, moving and replenishment jobs. Robot fleets receive these transport orders from it, usually through an interface, and report back when goods have moved.
**Usage:** "The WMS created the move order twice, so two robots showed up for one pallet."
**Related:** VDA 5050, manufacturing execution system (MES), goods-to-person
**Plain:** A program that knows what is stored where and decides what needs to be fetched or put away.
**Simple:** A coat check's numbered tickets: it knows which hook holds your jacket and who has to fetch it.

### manufacturing execution system (MES)
**Meaning:** Factory software that manages production orders on the shop floor, tells cells which variant to build and records quantities, timing and quality results. A robot cell usually talks to it through the cell's PLC or a gateway.
**Usage:** "The MES sends the part type, and the PLC selects the matching robot program."
**Related:** robot cell (workcell), warehouse management system (WMS), overall equipment effectiveness (OEE)
**Plain:** Software that tells the factory's machines what to make next and keeps a record of what was made.
**Simple:** The order screen in a busy bakery: which cake comes next, how many, and which have been finished.

### takt time
**Meaning:** The available production time divided by customer demand, giving how often a finished part must leave the line. A robot station's cycle time, including gripping and waiting, has to stay below it.
**Usage:** "Takt time is 45 seconds and our cell needs 48, we have to overlap the gripper change."
**Related:** cycle time (robot cycle time), overall equipment effectiveness (OEE), robot cell (workcell)
**Plain:** The pace the factory must keep to deliver as many items as customers want. Takt is a German word for beat.
**Simple:** If 60 guests arrive in an hour, one plate has to leave the serving counter every minute.

### overall equipment effectiveness (OEE)
**Meaning:** A production measure that multiplies availability, performance and quality to show how much of the planned time yielded good parts at full speed. For robot cells it reveals losses from faults, short stops, slow running and scrap.
**Usage:** "The OEE dropped this week, mostly short stops from the gripper losing vacuum."
**Related:** takt time, cycle time (robot cycle time), Availability, manufacturing execution system (MES)
**Plain:** A score showing how much a machine actually achieves compared with running perfectly the whole planned time.
**Simple:** A study hour with interruptions, slow reading and mistakes to redo leaves much less than an hour of useful work.

### robot welding (arc welding, spot welding)
**Meaning:** Joining metal with a robot-held tool: arc welding melts the seam with a torch while following a path, and spot welding clamps sheets between electrodes and passes a high current at single points. Part fit-up and seam tracking strongly affect quality.
**Usage:** "The seam is off by two millimeters, turn on seam tracking or fix the clamping."
**Related:** fixture (jig), TCP (Tool Center Point), offline programming (OLP, robot simulation software), robot cell (workcell)
**Plain:** A robot arm fuses metal parts together, either along a line or at separate dots.
**Simple:** Like running a glue gun along a joint or using a stapler at set points, but with heat strong enough to melt steel.

### painting robot
**Meaning:** An arm, often built with a hollow wrist for hoses and rated for explosive atmospheres, that sprays coatings in a booth. Steady speed, distance and overlap give an even layer and use less paint.
**Usage:** "The painting robot leaves a thick edge at the turnaround, trigger the gun off earlier."
**Related:** Velocity Profile, offline programming (OLP, robot simulation software), Lead-Through Programming
**Plain:** A robot that spray-paints products such as car bodies, moving the same way every time.
**Simple:** Spraying a fence, you keep the can at one distance and move evenly, or you get drips and thin patches.

### dispensing (gluing)
**Meaning:** A robot laying a controlled bead of adhesive, sealant or other fluid along a path. The flow must follow the tool speed, so the bead stays even at corners and starts, and nozzle distance is held constant.
**Usage:** "The bead bulges in the corners, link the pump rate to the TCP speed."
**Related:** TCP (Tool Center Point), blend radius (zone, fly-by point), velocity feedforward
**Plain:** The robot squeezes out a neat line of glue or sealant exactly where it belongs.
**Simple:** Icing a cake: if your hand slows down but you keep squeezing, a blob forms.

### deburring and polishing
**Meaning:** Finishing operations where a robot removes sharp edges left by machining or casting, or smooths surfaces with spinning tools or belts. Holding a steady contact force matters more than exact position, because parts vary and tools wear.
**Usage:** "Use force control for the polishing pass, the castings differ by half a millimeter."
**Related:** force control (hybrid force/position control), compliant control (compliance control), Force-Torque Sensor
**Plain:** The robot cleans off rough edges and makes surfaces smooth and shiny.
**Simple:** Sanding a table, you press evenly and follow the shape instead of forcing the block along a fixed line.

### screwdriving robot
**Meaning:** A robot or station that feeds, places and tightens screws, checking torque and rotation angle to confirm each joint is correct. Missing, crossed or stripped screws show up as abnormal torque curves and are flagged for rework.
**Usage:** "The screwdriving robot rejected the board because torque rose too early, probably a crossed thread."
**Related:** Torque Sensor, part feeder (vibratory bowl, flex feeder), fixture (jig), Torque Limit
**Plain:** A machine that puts in screws and checks that each one is tightened properly.
**Simple:** You feel it when a screw goes in crooked and gets stiff too soon. The robot measures that feeling.

### pick rate (picks per hour)
**Meaning:** The number of items a robot or worker picks and places successfully in an hour. It depends on motion time, camera and planning time and grasp success, so a fast arm with many failed picks still has a low rate.
**Usage:** "We're at 600 picks per hour, but retries on the shiny bags eat a tenth of it."
**Related:** cycle time (robot cycle time), bin picking, grasp pose (grasp quality), goods-to-person
**Plain:** How many items get picked up and put where they belong in an hour.
**Simple:** Picking apples: quick hands help little if you keep dropping them and must reach again.

### fixture (jig)
**Meaning:** A holder that locates and clamps a workpiece in the same position every time, so a robot with taught points can work on it. Poor or worn fixtures show up as process errors that look like robot inaccuracy. Strictly, a jig also guides the tool.
**Usage:** "The robot is repeatable, the part is just moving around in the fixture."
**Related:** user frame (work object), repeatability vs accuracy (robot), robot cell (workcell), touch-up (point teaching)
**Plain:** A custom holder that keeps a part exactly in place while the machine works on it.
**Simple:** A cookie cutter frame on a tray means each cookie lands in the same spot for decorating.

### part feeder (vibratory bowl, flex feeder)
**Meaning:** A device that presents loose parts to a robot. A vibratory bowl shakes them along a track into one orientation, while a flex feeder scatters them on a vibrating surface where a camera finds the ones ready to pick.
**Usage:** "With a flex feeder we switch screw types in software instead of machining a new bowl."
**Related:** bin picking, machine tending (CNC loading), 6D object pose estimation, screwdriving robot
**Plain:** A machine that spreads out or lines up small parts so the robot can grab them one by one.
**Simple:** Shaking a tray of puzzle pieces until they lie flat makes it easy to pick the right one.

### touch-up (point teaching)
**Meaning:** Adjusting already programmed positions on the real robot, for instance after moving a fixture or changing a tool: the operator jogs to the correct spot and overwrites the stored point. Moving the whole work frame is often better than editing many points.
**Usage:** "Only two points needed touch-up after the gripper swap, the rest were fine."
**Related:** jogging (jog mode), Teach Pendant, user frame (work object), offline programming (OLP, robot simulation software)
**Plain:** Fixing saved robot positions by moving it to the right place and saving again.
**Simple:** After rearranging your room, you update the few marks on the floor showing where the chairs go.

### robot program
**Meaning:** The stored instructions a robot controller executes: motions to taught or calculated points, waits, logic and input/output commands to grippers, conveyors and other devices. It is written on the pendant, offline or in a vendor language.
**Usage:** "The robot program waits for the part-present signal before it moves to the pick point."
**Related:** robot programming language (KRL, RAPID, KAREL), Teach Pendant, PTP and linear motion (MoveJ, MoveL), offline programming (OLP, robot simulation software)
**Plain:** The list of steps the robot follows: where to move, when to wait and when to open or close its gripper.
**Simple:** A dance routine written down: step here, pause for the music, turn, then clap.

### singularity error on the pendant
**Meaning:** A controller message that a commanded motion, typically a straight-line move, reaches a pose where joint speeds would become extreme, so the robot stops or refuses it. Common fixes are a joint move, a changed tool angle or moving the workpiece.
**Usage:** "We got a singularity error on the pendant halfway through the linear move, tilt the torch ten degrees."
**Related:** Singularity, Singularity Avoidance, wrist flip, PTP and linear motion (MoveJ, MoveL)
**Plain:** The handheld controller reports that the arm is in an awkward pose where it cannot keep moving smoothly in a straight line.
**Simple:** With your arm fully straight, you cannot keep moving your hand further along the line. Something has to bend differently.

### return on investment (robot ROI)
**Meaning:** The comparison of what a robot cell costs, including gripper, integration, safety, programming and maintenance, with what it saves or earns. Projects often state it as the payback time until the investment has been recovered.
**Usage:** "The robot ROI looks fine on two shifts but falls apart if we only run one."
**Related:** cycle time (robot cycle time), overall equipment effectiveness (OEE), robot cell (workcell)
**Plain:** ROI means return on investment: how long it takes until the robot has paid for itself.
**Simple:** A water filter that costs more than one bottle pays off only after it has replaced many bottles.

### battery swapping and opportunity charging
**Meaning:** Two ways to keep mobile robots working long hours. Swapping replaces an empty battery with a full one in moments, while opportunity charging tops up during short idle times at chargers placed where robots wait. Fleet software schedules either.
**Usage:** "We skip swapping, opportunity charging at the drop-off stations keeps them above 40 percent."
**Related:** autonomous docking (auto-docking, charging dock), battery management system (BMS, state of charge), multi-robot coordination (robot fleet management)
**Plain:** Either the robot gets a fresh battery, or it charges a little whenever it has a free moment.
**Simple:** You can carry a spare phone battery, or plug in for ten minutes every time you sit down.
