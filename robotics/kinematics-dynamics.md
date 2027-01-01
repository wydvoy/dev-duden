# Kinematics and Dynamics

## Forward Kinematics

### Forward Kinematics
**Meaning:** Computing the end-effector pose from joint positions using the kinematic chain model.
**Usage:** "Forward kinematics gives the gripper pose from the six joint angles."
**Related:** Inverse Kinematics, Joint, Pose, Chain
**Plain:** Working out where the robot's tool ends up, and which way it points, from the angle or position of every joint.
**Simple:** Knowing how bent your shoulder, elbow and wrist are, you can say where your fingertip is.

### Inverse Kinematics
**Meaning:** Computing joint angles that achieve a desired end-effector pose.
**Usage:** "Inverse kinematics may have multiple solutions; we pick the one closest to current pose."
**Related:** Forward Kinematics, Jacobian, Solution, Iteration
**Plain:** Working out what joint angles a robot needs so its tool reaches a desired position and direction.
**Simple:** To touch your nose, your brain figures out how far to bend your shoulder, elbow and wrist.

### Kinematic Chain
**Meaning:** A sequence of links connected by joints forming a serial manipulator structure.
**Usage:** "The 6-DOF arm is a single kinematic chain from base to tool."
**Related:** Link, Joint, Serial, Manipulator
**Plain:** A series of solid pieces connected one after another by joints, from a robot's base to its tool.
**Simple:** Your arm: shoulder to upper arm, elbow to forearm, wrist to hand, each piece moving the next.

### End Effector
**Meaning:** The tool or gripper at the tip of a manipulator chain.
**Usage:** "The end effector pose is controlled relative to the base frame."
**Related:** Tool, Gripper, TCP, Pose
**Plain:** The tool or gripper at the tip of a robot arm that touches and works on things.
**Simple:** The claw at the end of an arcade crane machine.

### TCP (Tool Center Point)
**Meaning:** The reference point at the tip of the end effector where work is performed.
**Usage:** "Calibrate the TCP offset so the tool point matches the physical tip."
**Related:** End Effector, Tool, Calibration, Frame
**Plain:** The exact point at the tip of a robot's tool where the work happens, used as the reference for its movements.
**Simple:** With a pen, the ballpoint tip, not the whole pen, is where the writing happens.

### Joint Space
**Meaning:** The space of all joint configurations, where each dimension is a joint angle or displacement.
**Usage:** "Path planning in joint space avoids self-collision singularities."
**Related:** Configuration Space, Joint, Cartesian Space
**Plain:** A way to describe a robot's pose as a list of every joint's angle or slide position.
**Simple:** Describing a dance pose by saying how bent each elbow and knee is.

### Cartesian Space
**Meaning:** The space of end-effector poses (position and orientation in world coordinates).
**Usage:** "Linear interpolation in Cartesian space yields a straight-line tool path."
**Related:** Task Space, Pose, Workspace, Path
**Plain:** A way to describe where the robot's tool is and which way it points, using ordinary room coordinates like left-right, forward-back and up-down.
**Simple:** Telling a robot "put the cup 30 centimeters forward and 10 up" instead of naming each joint's angle.

### Task Space
**Meaning:** The operational space defined by task variables, usually end-effector pose.
**Usage:** "Velocity control in task space maps to joint velocities via the Jacobian pseudoinverse."
**Related:** Cartesian Space, Jacobian, Operational
**Plain:** A way to describe robot motion using the values the job cares about, usually where the tool is and how it is turned.
**Simple:** For painting a wall, you only care where the brush tip goes, not how each joint bends.

## Degrees of Freedom and Mobility

### Degrees of Freedom (DOF)
**Meaning:** The number of independent motions a system can make.
**Usage:** "The arm has six degrees of freedom: three translation, three rotation."
**Related:** DOF, Joint, Mobility, Configuration
**Plain:** The number of separate ways a machine or object can move independently.
**Simple:** A drawer slides only in and out: one way. A computer mouse slides left-right and forward-back: two.

### Redundancy
**Meaning:** Having more DOFs than required for the task, allowing null-space motion.
**Usage:** "Redundancy lets the elbow move without moving the hand."
**Related:** DOF, Null Space, Jacobian, Optimization
**Plain:** When a robot has more joints than a task needs, so it can reach the same tool position in several ways.
**Simple:** Keep your hand flat on a table and you can still move your elbow around.

### Null Space
**Meaning:** The set of joint motions that produce zero end-effector motion.
**Usage:** "Use null-space motion to avoid joint limits while keeping the TCP fixed."
**Related:** Jacobian, Redundancy, Secondary Objective
**Plain:** All the joint motions that leave the robot's tool exactly where it is.
**Simple:** Holding a door handle still, you can swing your elbow up and down without your hand moving.

### Mobility
**Meaning:** The number of independent movements a mechanism allows, related to DOF.
**Usage:** "The parallel platform has six mobility DOFs like a serial arm."
**Related:** DOF, Grübler, Mechanism
**Plain:** The number of independent movements a mechanism allows, closely related to its degrees of freedom.
**Simple:** An office chair seat can spin around and move up or down: two separate movements, while its base stays put.

## Denavit-Hartenberg Parameters

### DH Parameters
**Meaning:** Standard Denavit-Hartenberg parameters (a, alpha, d, theta) describing link transforms in a kinematic chain.
**Usage:** "The DH table defines each link's geometry for forward kinematics."
**Related:** Link Transform, Joint, Kinematic Chain
**Plain:** A standard set of four numbers per link describing how each robot part is placed and turned relative to the previous one.
**Simple:** Assembly instructions saying for each piece: how long, how twisted, how far offset and how rotated from the last.

### Link
**Meaning:** A rigid body segment connecting two joints in a kinematic chain.
**Usage:** "Link two connects the shoulder joint to the elbow joint."
**Related:** Joint, Kinematic Chain, Rigid Body
**Plain:** A solid, rigid piece of a robot arm connecting one joint to the next.
**Simple:** Your forearm is the solid piece between your elbow and wrist.

### Joint Angle
**Meaning:** The displacement of a revolute or prismatic joint, measured in radians or meters.
**Usage:** "Joint angles are read from encoders and published as JointState."
**Related:** Joint, Encoder, Position, State
**Plain:** How far a joint has turned, or for a sliding joint how far it has moved.
**Simple:** How far your elbow is bent right now as you hold your phone.

### Joint Limit
**Meaning:** The minimum and maximum allowed displacement of a joint.
**Usage:** "The planner respects joint limits so the shoulder never over-rotates."
**Related:** Limit, Constraint, Range, Safety
**Plain:** The smallest and largest position a joint is allowed to reach.
**Simple:** Your knee bends backward only so far, and never bends forward at all.

### Joint Velocity
**Meaning:** The rate of change of a joint's displacement over time.
**Usage:** "Joint velocity limits protect the gearbox from overspeed."
**Related:** Joint, Velocity, Limit, Dynamics
**Plain:** How fast a joint's angle or position is changing.
**Simple:** How quickly your elbow straightens when you throw a ball.

### Joint Torque
**Meaning:** The torque applied at a joint to produce acceleration against inertia and gravity.
**Usage:** "Gravity compensation feedforward supplies joint torque to hold pose."
**Related:** Torque, Dynamics, Gravity, Control
**Plain:** The twisting force a joint applies to speed up its motion or hold it against gravity.
**Simple:** Holding a heavy bag with your arm straight out, your shoulder strains to keep it from dropping.

## Jacobians

### Jacobian
**Meaning:** A matrix mapping joint velocities to Cartesian velocities, or joint torques to Cartesian forces.
**Usage:** "The Jacobian pseudoinverse converts desired TCP velocity to joint velocities."
**Related:** Velocity, Kinematics, Pseudoinverse, Singularity
**Plain:** A table of numbers that converts joint speeds into how fast the tool moves in space, and can also relate joint twisting forces to forces at the tool.
**Simple:** A chart telling you: turn this joint a bit faster and the gripper moves this much left and up.

### Jacobian Transpose
**Meaning:** The transpose mapping Cartesian forces to joint torques.
**Usage:** "Force control uses the Jacobian transpose to map tool force to joint torques."
**Related:** Jacobian, Force, Torque, Control
**Plain:** A flipped version of the Jacobian table that converts a force wanted at the tool into the twisting forces each joint must apply.
**Simple:** To push a door with your hand, you work out how hard your shoulder and elbow must each push.

### Jacobian Pseudoinverse
**Meaning:** The generalized inverse that solves velocity kinematics for redundant or singular cases.
**Usage:** "The damped pseudoinverse avoids large joint velocities near singularities."
**Related:** Jacobian, Inverse, Damping, Solution
**Plain:** A general inverse of the Jacobian that finds joint speeds for a wanted tool motion, even when the robot has extra joints or is at an awkward pose.
**Simple:** You want your finger to move right; this picks a sensible mix of shoulder, elbow and wrist motion to do it.

### Manipulability
**Meaning:** A measure of how easily the end effector can move in different directions, derived from the Jacobian.
**Usage:** "Manipulability drops near singularities, making motion stiff in one direction."
**Related:** Jacobian, Singularity, Dexterity, Conditioning
**Plain:** A score, computed from the Jacobian, showing how easily the robot's tool can move in different directions from its current pose.
**Simple:** With your arm fully stretched out, pushing farther away is hard, but sideways is easy.

### Singularity
**Meaning:** A configuration where the Jacobian loses rank and the robot cannot move in some Cartesian directions.
**Usage:** "The wrist singularity occurs when axes two and four align."
**Related:** Jacobian, Rank, Manipulability, Degenerate
**Plain:** A pose where the robot loses the ability to move its tool in some direction, because certain joints line up.
**Simple:** Arm straight out: no matter how you bend joints, your hand can't move farther straight out.

### Condition Number
**Meaning:** The ratio of largest to smallest singular values, indicating Jacobian conditioning.
**Usage:** "A high condition number means small joint errors cause large Cartesian errors."
**Related:** Jacobian, Singularity, Conditioning
**Plain:** A ratio from the Jacobian showing how lopsided a pose is; a high value means small joint errors can cause big tool errors.
**Simple:** A slightly shaky elbow barely moves your hand when bent, but stretched almost straight, tiny shakes swing it wildly.

## Dynamics

### Dynamics
**Meaning:** The study of forces and torques causing motion, relating joint accelerations to applied torques.
**Usage:** "Inverse dynamics computes the torque needed for a desired trajectory."
**Related:** Forward Dynamics, Inverse Dynamics, Torque, Inertia
**Plain:** The study of how forces and twisting forces cause motion, linking the force on each joint to how fast it speeds up.
**Simple:** Pushing an empty cart versus a full one: the same shove gets very different speed-ups.

### Forward Dynamics
**Meaning:** Computing accelerations given applied joint torques and current state.
**Usage:** "Forward dynamics in the simulator predicts motion from motor commands."
**Related:** Dynamics, Acceleration, Torque, Simulation
**Plain:** Calculating how a robot will speed up or slow down, given the twisting force on each joint and how it is moving now.
**Simple:** In a game, you set how hard each leg kicks, and the engine shows how the character moves.

### Inverse Dynamics
**Meaning:** Computing required joint torques for a desired motion trajectory.
**Usage:** "Inverse dynamics feeds the torque controller with gravity and inertia compensation."
**Related:** Dynamics, Torque, Trajectory, Feedforward
**Plain:** Starting from a motion you want a robot arm to make, inverse dynamics works out how much twisting force each joint's motor must apply to produce exactly that motion.
**Simple:** You want the arm to lift a cup smoothly, so you calculate how hard each shoulder and elbow motor must push.

### Inertia Matrix
**Meaning:** The mass matrix M(q) relating joint accelerations to torques, varying with configuration.
**Usage:** "The inertia matrix couples joints, so accelerating one joint affects others."
**Related:** Mass Matrix, Dynamics, Coupling
**Plain:** A table of numbers linking how hard each joint pushes to how quickly the joints speed up. The numbers change as the arm changes shape, and one joint's push can affect the others.
**Simple:** Swinging your arm out straight feels heavier than swinging it folded, even though the arm weighs the same.

### Coriolis Forces
**Meaning:** Velocity-dependent forces arising from rotating frames and joint motion coupling.
**Usage:** "Coriolis terms become significant at high joint speeds."
**Related:** Dynamics, Velocity, Coupling, Centrifugal
**Plain:** Extra pushes that appear when parts of a robot spin or move at the same time. They grow with speed, so a fast-moving joint can tug sideways on the others.
**Simple:** On a spinning playground carousel, you roll a ball straight across, and it curves away from where you aimed.

### Gravity Vector
**Meaning:** The joint torques due to gravity acting on link masses.
**Usage:** "Gravity compensation holds the arm steady without feedback error."
**Related:** Dynamics, Torque, Feedforward, Compensation
**Plain:** The twisting force gravity puts on each joint because of the weight of the arm parts it holds up. Knowing it lets motors push back just enough to hold the arm still.
**Simple:** Hold a heavy book at arm's length: your shoulder works hard just to keep it from dropping.

### Friction
**Meaning:** Resistive forces opposing motion at joints, including static and viscous components.
**Usage:** "Friction compensation improves low-speed tracking accuracy."
**Related:** Dynamics, Damping, Viscous, Coulomb
**Plain:** Forces at a robot's joints that resist movement. They include a sticking force that must be overcome to start moving and a drag that grows as the joint moves faster.
**Simple:** A rusty door hinge needs a firm shove to start, then keeps resisting as you swing it.

### Viscous Friction
**Meaning:** Friction proportional to joint velocity.
**Usage:** "Viscous friction coefficient is identified from velocity response tests."
**Related:** Friction, Damping, Velocity
**Plain:** A drag at a joint that grows in step with how fast the joint moves: twice the speed means twice the drag.
**Simple:** Stirring honey slowly is easy, but stirring it fast takes much more effort.

### Coulomb Friction
**Meaning:** Constant-magnitude friction opposing motion direction, independent of speed magnitude.
**Usage:** "Coulomb friction causes stick-slip behavior at low velocities."
**Related:** Friction, Stiction, Stick-Slip
**Plain:** A resisting force of fixed size that always pushes against the direction of movement, no matter how fast the joint moves. At very low speeds it can make motion stick, then jump.
**Simple:** Sliding a heavy box across the floor takes the same steady push whether you go slowly or quickly.

## Workspace and Limits

### Workspace
**Meaning:** The set of reachable end-effector positions for a manipulator.
**Usage:** "The workspace is a spherical shell limited by link lengths."
**Related:** Reachable, Limit, Volume, Envelope
**Plain:** All the positions a robot arm's tip (end effector, the gripper or tool at the end) can reach.
**Simple:** Standing still, you sweep your hand everywhere it can touch around you; that whole bubble is your reach.

### Reachable Workspace
**Meaning:** All poses the end effector can attain given joint limits.
**Usage:** "Ensure the target is inside the reachable workspace before planning."
**Related:** Workspace, Joint Limits, Pose
**Plain:** Every position and facing direction the arm's tip can actually get to, once the limits on how far each joint can bend or turn are taken into account.
**Simple:** Your elbow can't bend backward, so some spots behind your shoulder stay out of your hand's reach.

### Dexterous Workspace
**Meaning:** The subset of workspace where the end effector can achieve any orientation.
**Usage:** "Targets in the dexterous workspace allow full orientation control."
**Related:** Workspace, Orientation, Reachable
**Plain:** The smaller part of an arm's reach where its tip can not only arrive but also point in any direction it likes.
**Simple:** Close to your chest you can turn a screwdriver any way; at full stretch you can only point it forward.

### Envelope
**Meaning:** The boundary surface limiting the reachable volume.
**Usage:** "The envelope collapses when a joint hits its limit."
**Related:** Workspace, Limit, Boundary
**Plain:** The outer boundary surface around everything a robot can reach. Anything beyond that surface is out of range.
**Simple:** Painting a line on the floor around a crane marks the farthest spots its hook can ever touch.

### Self-Collision
**Meaning:** Collision between links of the same robot.
**Usage:** "The planner checks self-collision for every configuration along the path."
**Related:** Collision, Planning, Link, Constraint
**Plain:** When one part of a robot bumps into another part of the same robot, such as its arm hitting its own body.
**Simple:** A toy robot swings its arm too far inward and whacks its own chest.

### Singularity Avoidance
**Meaning:** Techniques to keep the manipulator away from singular configurations.
**Usage:** "Null-space optimization provides singularity avoidance during Cartesian tracking."
**Related:** Singularity, Jacobian, Manipulability
**Plain:** Methods that keep a robot arm away from awkward poses (singularities, where some joint combinations lose the ability to move the tip in certain directions).
**Simple:** You keep your elbow slightly bent while reaching, because a locked-straight arm can't push farther outward.

## Transform Representations

### Transformation Matrix
**Meaning:** A 4x4 homogeneous matrix encoding rotation and translation between frames.
**Usage:** "Multiply transformation matrices along the chain to get TCP pose."
**Related:** Homogeneous, Rotation, Translation, Pose
**Plain:** A 4x4 grid of numbers that stores both a turn and a shift between two viewpoints, so a position seen from one can be converted into the other.
**Simple:** A map note says: from the front door, turn right and walk ten steps to reach the kitchen.

### Rotation Matrix
**Meaning:** A 3x3 orthonormal matrix representing orientation.
**Usage:** "Apply the rotation matrix to convert vectors between frames."
**Related:** Orientation, Transform, Orthonormal
**Plain:** A 3x3 grid of numbers that describes which way something is facing. Multiplying a direction by it turns that direction the same way.
**Simple:** To turn a drawn arrow a quarter turn, a game multiplies its direction by a fixed grid of numbers, and the arrow points the new way.

### Quaternion
**Meaning:** A four-component unit representation of 3D rotation, avoiding gimbal lock.
**Usage:** "The pose publishes orientation as a quaternion (x, y, z, w)."
**Related:** Orientation, Rotation, Euler, Gimbal Lock
**Plain:** A set of four numbers that stores any 3D rotation. Unlike three-angle descriptions, it never hits the stuck position where two rotation axes line up and one turning direction is lost.
**Simple:** A game camera spins freely in every direction without suddenly jamming when it looks straight up.

### Euler Angles
**Meaning:** Three angles (roll, pitch, yaw) representing orientation relative to fixed axes.
**Usage:** "Euler angles suffer gimbal lock at pitch of ninety degrees."
**Related:** Orientation, Roll Pitch Yaw, Gimbal Lock
**Plain:** Three angles, roll, pitch and yaw, that describe which way something faces relative to fixed axes. At certain angles two of them line up and one turning direction is lost (gimbal lock).
**Simple:** A plane's nose tips up, its wings tilt, and it turns left; three numbers record its facing.

### Roll Pitch Yaw (RPY)
**Meaning:** Intrinsic rotations about X, Y, Z axes respectively, an Euler angle convention.
**Usage:** "Roll pitch yaw are intuitive for operators but singular at vertical pitch."
**Related:** Euler Angles, Orientation, RPY
**Plain:** A way to describe facing with three turns done in order: roll around the forward axis, then pitch, then yaw, each turn applied relative to the already-turned object.
**Simple:** A drone tilts its wings, then tips its nose up, then swings left, each turn starting from its new pose.

### Axis-Angle
**Meaning:** A rotation represented by a unit axis vector and angle of rotation about it.
**Usage:** "Convert axis-angle to quaternion for interpolation in SLERP."
**Related:** Rotation, Quaternion, SLERP
**Plain:** A rotation described by one line to spin around and how far to spin around it.
**Simple:** Push a pencil through an orange and twist it a quarter turn; the pencil is the line, the quarter is the amount.

### SLERP
**Meaning:** Spherical linear interpolation between orientations along the shortest arc.
**Usage:** "SLERP interpolates orientations smoothly without gimbal lock."
**Related:** Interpolation, Quaternion, Rotation, Path
**Plain:** A way to blend smoothly between two facing directions by turning along the shortest arc, at an even rate.
**Simple:** A game camera swings from looking at a door to looking at a window in one smooth, steady turn.

### Homogeneous Coordinates
**Meaning:** Extended coordinates using a fourth component to represent translations in matrix form.
**Usage:** "Homogeneous coordinates unify rotation and translation into one matrix."
**Related:** Transformation Matrix, 4x4, Affine
**Plain:** Positions written with one extra fourth number, so that a shift and a turn can both be done in a single grid-of-numbers multiplication.
**Simple:** A game stores each point with one hidden extra number, so a single calculation can both spin a sprite and slide it across the screen.

## Discrete Concepts

### Serial Manipulator
**Meaning:** A chain of links in series from base to end effector.
**Usage:** "A serial 6-DOF arm uses DH parameters for kinematics."
**Related:** Parallel Manipulator, Chain, Link
**Plain:** A robot arm made of parts linked one after another in a single chain, from the base to the tool at the end.
**Simple:** A desk lamp with shoulder, elbow and wrist hinges, each part hanging from the one before.

### Parallel Manipulator
**Meaning:** A mechanism with multiple kinematic chains connecting base to end effector.
**Usage:** "The parallel platform offers high stiffness but limited workspace."
**Related:** Serial Manipulator, Stewart Platform, Closed Loop
**Plain:** A robot where several separate chains of links all connect the base to the same tool platform, sharing the work of holding and moving it.
**Simple:** Three people each hold a rope tied to one tray and move it together by pulling their ropes.

### Stewart Platform
**Meaning:** A parallel manipulator with six prismatic actuators connecting base and platform.
**Usage:** "The Stewart platform simulates aircraft motion with six DOFs."
**Related:** Parallel Manipulator, 6-DOF, Actuator
**Plain:** A parallel robot where six legs that stretch and shrink in length connect a base to a moving platform, letting the platform tilt and shift in every direction.
**Simple:** A flight-simulator seat rides on six stretchy legs that lengthen and shorten to tip and sway the rider.

### SCARA
**Meaning:** Selective Compliance Assembly Robot Arm, a 4-DOF arm with vertical prismatic axis.
**Usage:** "The SCARA robot excels at fast pick-and-place in planar motion."
**Related:** Manipulator, DOF, Assembly, Cartesian
**Plain:** SCARA (Selective Compliance Assembly Robot Arm) is a four-joint arm that swings sideways in a flat plane and has one joint that slides straight up and down.
**Simple:** A robot swings its arm across a table like a door, then drops straight down to pick up a chip.

### Cartesian Robot
**Meaning:** A robot with prismatic joints along orthogonal axes (gantry style).
**Usage:** "The Cartesian robot moves the tool on linear rails in X, Y, Z."
**Related:** Gantry, Prismatic, Linear, Workspace
**Plain:** A robot whose joints slide in straight lines along three directions at right angles to each other, like a frame of rails holding the tool.
**Simple:** A claw machine slides its claw left-right, forward-back, then straight down to grab a toy.

### Differential Drive Kinematics
**Meaning:** Kinematic equations mapping wheel speeds to robot linear and angular velocity.
**Usage:** "Differential drive kinematics integrate wheel encoder counts to odometry."
**Related:** Mobile Robot, Wheel, Nonholonomic, Odometry
**Plain:** Equations that turn the speeds of a robot's left and right wheels into how fast it moves forward and how fast it turns.
**Simple:** A vacuum robot spins its left wheel faster than its right, so it curves gently to the right.

### Ackermann Steering
**Meaning:** Car-like steering with angled front wheels for turning without slip.
**Usage:** "Bicycle model approximates Ackermann steering for path tracking."
**Related:** Bicycle Model, Mobile Robot, Steering
**Plain:** Car-style steering where the front wheels tilt at slightly different angles so each follows its own curve and neither skids while turning.
**Simple:** In a turn, a car's inner front wheel angles more sharply than the outer one, so both roll without scraping.

### Holonomic Drive
**Meaning:** A drive allowing motion in any direction independent of orientation (e.g., mecanum wheels).
**Usage:** "Holonomic drive decouples translation from heading."
**Related:** Mecanum, Omnidirectional, Nonholonomic
**Plain:** A drive system that can move a robot in any direction, including sideways, without first turning to face that way. Special wheels like mecanum wheels make this possible.
**Simple:** A shopping-cart robot slides straight sideways into a parking spot while still facing forward.

### Nonholonomic Constraint
**Meaning:** A motion constraint that cannot be integrated into a configuration constraint (e.g., rolling without slipping).
**Usage:** "The unicycle nonholonomic constraint prevents sideways wheel slip."
**Related:** Unicycle, Differential Drive, Constraint
**Plain:** A rule limiting which directions a robot can move at each instant, without limiting where it can eventually end up. A rolling wheel, for example, cannot slide sideways.
**Simple:** A car can't slide sideways into a parking space, but it still gets there by driving forward and back.

### Unicycle Model
**Meaning:** A simplified kinematic model of a differential-drive robot with forward and angular velocity.
**Usage:** "The unicycle model assumes no lateral slip for odometry integration."
**Related:** Differential Drive, Kinematic Model, Pose
**Plain:** A simplified description of a two-wheeled robot using only two numbers: how fast it drives forward and how fast it turns.
**Simple:** A toy robot gets just two commands, go this fast and turn this fast, and nothing else.

## Calibration and Identification

### Kinematic Calibration
**Meaning:** Estimating DH or geometric parameters from measured end-effector poses.
**Usage:** "Kinematic calibration reduces absolute positioning error from millimeters to tenths."
**Related:** Calibration, DH Parameters, Identification
**Plain:** Measuring where a robot's tool really ends up, then adjusting the robot's stored link lengths and angles so its own position estimates match reality.
**Simple:** A robot taps a ruler mark, misses slightly, and corrects its stored arm length until taps land exactly.

### Dynamic Identification
**Meaning:** Estimating inertial parameters (mass, inertia) from motion and torque data.
**Usage:** "Dynamic identification provides the mass matrix for the controller."
**Related:** Inertia, Mass, Identification, Torque
**Plain:** Working out a robot's masses and how its weight is spread out by recording how it moves and how hard its motors push.
**Simple:** You push a mystery box and watch how fast it speeds up to guess how heavy it is.

### Base Frame
**Meaning:** The fixed world frame attached to the robot base.
**Usage:** "All poses are expressed in the base frame for manipulation."
**Related:** Coordinate Frame, World, Reference
**Plain:** The fixed set of directions and starting point attached to the robot's base. Other positions are measured from it.
**Simple:** Every spot on a chessboard is named from the same corner, no matter where the pieces move.

### Tool Frame
**Meaning:** A frame attached to the end effector, often at the TCP.
**Usage:** "The tool frame offset defines where the gripper fingers grasp."
**Related:** TCP, End Effector, Frame
**Plain:** A set of directions and starting point attached to the robot's tool, often at its working tip, so positions can be described from the tool's point of view.
**Simple:** A flashlight's beam is described as straight ahead from its bulb, wherever your hand points it.

### Zero Position
**Meaning:** The reference configuration where all joint values are zero.
**Usage:** "Homing moves each joint to its zero position to establish encoder counts."
**Related:** Home, Reference, Encoder, Calibration
**Plain:** The reference pose of a robot where every joint's reading is zero. Other joint positions are counted from it.
**Simple:** A combination lock's dial is set to zero before you start turning to the numbers.

### Homing
**Meaning:** Moving joints to reference switches or index marks to establish absolute position.
**Usage:** "Homing sequence runs at startup to zero all axes."
**Related:** Zero Position, Encoder, Reference
**Plain:** At startup, a robot moves each joint until it touches a switch or mark at a known spot, so it learns exactly where each joint is.
**Simple:** A 3D printer slides its nozzle to the corner until it clicks a switch, then knows its exact position.

## Advanced Kinematics

### Closed-Loop Kinematics
**Meaning:** Kinematic equations for mechanisms with loops, requiring constraint solving.
**Usage:** "Closed-loop kinematics for the five-bar linkage solve via algebraic equations."
**Related:** Parallel, Loop, Constraint, Solution
**Plain:** Equations for machines whose links form a closed loop, where the parts must stay connected, so the positions have to be solved together rather than one by one.
**Simple:** Bending a bike chain loop: moving one link forces every other link to shift so the loop stays closed.

### Velocity Kinematics
**Meaning:** The relationship between joint velocities and Cartesian velocities via the Jacobian.
**Usage:** "Velocity kinematics converts joint speed commands to TCP speed."
**Related:** Jacobian, Velocity, Differential
**Plain:** The link between how fast each joint turns and how fast, and in which direction, the arm's tip moves through space.
**Simple:** Turning your shoulder faster makes your hand sweep through the air faster.

### Acceleration Kinematics
**Meaning:** The relationship between joint accelerations and Cartesian accelerations including Jacobian derivative terms.
**Usage:** "Acceleration kinematics account for centripetal terms in trajectory tracking."
**Related:** Jacobian, Acceleration, Dynamics
**Plain:** The link between how quickly each joint speeds up and how the arm's tip speeds up in space, including extra effects caused by the arm changing shape while moving.
**Simple:** As a spinning arm stretches out, its hand speeds up even though the shoulder keeps turning at the same rate.

### Screw Theory
**Meaning:** A mathematical framework using screws to model motion and forces.
**Usage:** "Screw theory unifies rotation and translation for spatial kinematics."
**Related:** Plücker, Jacobian, Spatial
**Plain:** A mathematical approach that describes any movement or push as a turn around a line combined with a slide along that same line, like a screw.
**Simple:** Twisting a bottle cap turns it and moves it up at the same time, along one line.

### Product of Exponentials
**Meaning:** A kinematics formulation using exponentials of joint screws to compose transforms.
**Usage:** "Product of Exponentials computes forward kinematics without DH frames."
**Related:** Exponential, Screw, Transform, Formulation
**Plain:** A way to work out where a robot arm's tip ends up by combining each joint's screw-like turn-and-slide motion, one after another, from base to tip.
**Simple:** You apply a shoulder twist, then an elbow twist, then a wrist twist, and your hand lands exactly where expected.

### center of mass (CoM)
**Meaning:** The mass-weighted average position of all parts of a body or robot, where gravity effectively acts. Keeping its projection within the support area is the core of static balance for legged and mobile robots.
**Usage:** "With the payload extended, the center of mass leaves the support polygon and the robot tips."
**Related:** zero moment point (ZMP), support polygon, inertia, balance control
**Plain:** The balance point of an object or robot, where its weight is effectively centered.
**Simple:** The spot where a ruler balances on your finger.

### drone (UAV, multirotor, quadcopter)
**Meaning:** An unmanned aerial vehicle; in robotics usually a multirotor such as a quadcopter, which controls attitude and thrust by varying individual rotor speeds through a flight controller fusing IMU, GNSS and other sensors.
**Usage:** "The drone holds position fine indoors until the optical flow sensor loses texture."
**Related:** flight controller, IMU, GNSS / GPS, ESC (Electronic Speed Controller)
**Plain:** A flying robot with no pilot on board, often with four propellers, that is steered remotely or flies itself.
**Simple:** A small four-propeller camera drone hovering steadily over a park to film a picnic.

### mobile robot (AMR, AGV)
**Meaning:** A robot that moves through its environment on wheels, tracks or legs. AGVs (automated guided vehicles) follow fixed paths like lines or markers, while AMRs (autonomous mobile robots) localize and plan their own routes around obstacles.
**Usage:** "We replaced the AGVs with AMRs so we can change the warehouse layout without new floor tape."
**Related:** Nav2, SLAM, differential drive, localization
**Plain:** A robot that drives itself around a place. Some follow fixed tracks on the floor; others find their own way around obstacles.
**Simple:** A warehouse cart that follows painted lines, versus a robot vacuum that maps your room and steers around chairs.

### pose (6-DoF pose, position and orientation)
**Meaning:** The combined position and orientation of a rigid body or coordinate frame relative to a reference frame; in 3D it has six degrees of freedom, usually stored as a translation plus a quaternion or rotation matrix.
**Usage:** "The gripper pose is in the camera frame; transform it to the base frame before planning."
**Related:** Coordinate Frame, quaternion, PoseStamped, transform
**Plain:** Where something is and which way it is facing, both together.
**Simple:** Saying "the cup is on the table edge, handle pointing left" instead of just "on the table".

### revolute joint / prismatic joint
**Meaning:** The two basic one-degree-of-freedom robot joints: a revolute joint rotates about an axis, measured as an angle, and a prismatic joint slides along an axis, measured as a distance. Chains of them form most manipulators.
**Usage:** "It's a SCARA, so three revolute joints and one prismatic joint for the vertical axis."
**Related:** Joint Space, Serial Manipulator, degrees of freedom, URDF
**Plain:** The two simple ways a robot's joints move: turning like a hinge, or sliding in and out in a straight line.
**Simple:** A door hinge is revolute; a desk drawer sliding out is prismatic.

### robot arm (robotic manipulator, industrial robot)
**Meaning:** A programmable mechanical arm made of links connected by joints, ending in an end effector such as a gripper or tool. Industrial arms typically have six axes and perform welding, assembly, packing and material handling.
**Usage:** "The six-axis robot arm handles palletizing; the cell just feeds it boxes."
**Related:** Serial Manipulator, End Effector, inverse kinematics, gripper
**Plain:** A machine shaped like an arm with motorized joints that picks up, moves or works on things, often in factories.
**Simple:** The big orange arm welding car doors on an assembly line, over and over, in the same exact spot.

### Euler-Lagrange equations (Lagrangian dynamics)
**Meaning:** A method for deriving a robot's equations of motion from its kinetic and potential energy, via the Lagrangian L = T - V. It yields the standard manipulator form with inertia matrix, Coriolis terms and gravity vector.
**Usage:** "Derive the Euler-Lagrange equations for the two-link arm before you write the simulator."
**Related:** Dynamics, Inertia Matrix, Coriolis Forces, Recursive Newton-Euler algorithm
**Plain:** A recipe for working out how a robot will move by looking at its energy of motion and energy from height, instead of adding up every force.
**Simple:** Like predicting a swing's motion from how its energy trades between height and speed, without tracking every push.

### gait (locomotion gait)
**Meaning:** The repeating pattern and timing in which a legged robot lifts and places its feet, such as walk, trot, pace or gallop. The gait sets which legs are in contact at each phase and strongly affects speed, stability and energy use.
**Usage:** "Switch the quadruped from a walk to a trot gait above half a meter per second."
**Related:** legged robot, zero moment point (ZMP), center of mass (CoM), humanoid robot
**Plain:** The rhythm in which a walking robot moves its legs, like walking, trotting or running.
**Simple:** A horse walks, trots and gallops with different leg rhythms; robot dogs switch rhythms the same way.

### humanoid robot
**Meaning:** A robot with a roughly human body layout, typically a torso, two arms, two legs and a head, designed to work in spaces and with tools built for people. It is a floating-base, highly redundant system that needs balance and whole-body control.
**Usage:** "The humanoid robot can use the same stairs and door handles as the warehouse staff."
**Related:** legged robot, whole-body control, floating base, Degrees of Freedom (DOF)
**Plain:** A robot shaped like a person, with arms, legs and a head, so it can move around and use things made for humans.
**Simple:** A robot that climbs the same stairs and opens the same doors you do, instead of needing ramps and special handles.

### legged robot (quadruped, biped)
**Meaning:** A mobile robot that moves by stepping on legs rather than rolling, such as four-legged quadrupeds or two-legged bipeds. Legs handle stairs and rough terrain but require balance control, contact planning and gait generation.
**Usage:** "On rubble a legged robot beats a wheeled base, but the controller is much harder."
**Related:** gait, humanoid robot, mobile robot, zero moment point (ZMP)
**Plain:** A robot that walks on legs, like a robot dog or a two-legged walker, instead of driving on wheels.
**Simple:** A robot dog can climb a rocky hiking path where a wheeled cart would get stuck.

### mecanum wheel (omni wheel)
**Meaning:** A wheel with angled free-spinning rollers around its rim, letting a robot base drive sideways and diagonally as well as forward. Omni wheels use perpendicular rollers. Both enable holonomic motion by mixing individual wheel speeds.
**Usage:** "Mecanum wheels let the cart slide sideways into the docking station without turning."
**Related:** Holonomic Drive, Differential Drive Kinematics, mobile robot, skid steering
**Plain:** Special wheels with small rollers around the edge that let a robot move sideways or diagonally without turning first.
**Simple:** Like an office chair that can slide in any direction, but driven by motors.

### repeatability vs accuracy (robot)
**Meaning:** Repeatability is how closely a robot returns to the same taught pose over many tries; accuracy is how closely it reaches a commanded pose computed from its model. Industrial arms usually have far better repeatability than absolute accuracy, which calibration improves.
**Usage:** "Repeatability is 20 microns, but accuracy is a millimeter, so teach the points instead of computing them."
**Related:** Kinematic Calibration, TCP (Tool Center Point), robot arm, precision vs accuracy
**Plain:** Repeatability means a robot goes back to the exact same spot every time. Accuracy means it lands where you told it to on a map.
**Simple:** A dart player hitting the same wrong spot every time is repeatable but not accurate.

### SE(3) and SO(3) (Lie groups for rigid motion)
**Meaning:** SO(3) is the group of 3D rotations and SE(3) the group of rigid transforms combining rotation and translation. Treating them as Lie groups, with exp/log maps to their tangent spaces, gives correct interpolation, differentiation and optimization of poses.
**Usage:** "Do the pose update on SE(3) with the exponential map instead of adding to Euler angles."
**Related:** Rotation Matrix, Transformation Matrix, Quaternion, Product of Exponentials
**Plain:** Mathematical sets that describe every possible way to turn an object, or to turn and move it, with rules for combining and smoothly changing them.
**Simple:** Like a rulebook for spinning and sliding a box around a room that never lets it stretch or squash.

### wrench (force-torque vector)
**Meaning:** A six-dimensional vector combining a force and a torque acting on a rigid body, expressed in a given frame. Wrenches are measured by force-torque sensors and map to joint torques through the Jacobian transpose.
**Usage:** "Transform the measured wrench into the tool frame before checking the insertion force."
**Related:** Force-Torque Sensor, Jacobian Transpose, Screw Theory, force control
**Plain:** The total push and twist acting on an object, bundled together into one measurement.
**Simple:** When you open a jar, your hand both presses on the lid and twists it; a wrench captures both.

### articulated body algorithm (ABA)
**Meaning:** Featherstone's recursive algorithm for forward dynamics of a kinematic tree, computing joint accelerations from torques in O(n) time for n joints, without forming and inverting the full inertia matrix. It is used in fast physics simulators.
**Usage:** "The simulator uses ABA, so forward dynamics stays linear in the number of joints."
**Related:** Forward Dynamics, Recursive Newton-Euler algorithm, Inertia Matrix, Drake
**Plain:** A fast step-by-step method for working out how a robot's joints will speed up when its motors push, efficient even for robots with many joints.
**Simple:** Like passing a message link by link down a chain, then back again, instead of solving one giant puzzle.

### damped least squares (Levenberg-Marquardt IK)
**Meaning:** An inverse kinematics update that solves for joint changes using a damped pseudoinverse of the Jacobian, adding a small damping term so the solution stays bounded near singularities at the cost of slight tracking error.
**Usage:** "Use damped least squares so the arm doesn't whip around when it passes near the wrist singularity."
**Related:** Jacobian Pseudoinverse, Singularity, Inverse Kinematics, nonlinear least squares
**Plain:** A way of computing joint movements toward a target that gently limits wild motions when the arm is in an awkward, nearly stuck position.
**Simple:** Like easing off the steering wheel on ice: you accept being slightly off course rather than spinning out.

### Drake
**Meaning:** An open-source C++ and Python toolbox for model-based design of robots, combining multibody dynamics simulation, systems modeling, and optimization tools for trajectory optimization, planning and control.
**Usage:** "We prototype the trajectory optimization in Drake, then port the controller to the robot."
**Related:** Trajectory Optimization, Simulation, Forward Dynamics, MuJoCo
**Plain:** A free software toolkit for modeling, simulating and planning robot motion using physics and math optimization.
**Simple:** A virtual workshop where you can test how a robot arm will move and fine-tune its plan before building anything.

### exoskeleton (wearable robot)
**Meaning:** A wearable robotic device fitted around a person's limbs or torso that adds or assists joint torque, used for rehabilitation, mobility assistance or reducing strain in lifting work. It must closely follow the wearer's intent and stay safe in physical contact.
**Usage:** "The exoskeleton reads hip angle and assists only during the push-off phase of the step."
**Related:** Series Elastic Actuator (SEA), impedance control, Human-in-the-Loop, gait
**Plain:** A robotic frame worn on the body that adds strength or helps someone move, for example after an injury or during heavy lifting.
**Simple:** Like a motorized knee brace that helps you stand up from a chair.

### floating base
**Meaning:** A robot base that is not bolted to the world, such as a legged robot, drone or space robot. Its pose adds six unactuated degrees of freedom that can only be controlled indirectly through contact forces or thrust.
**Usage:** "Model it as a floating base; the torso pose is part of the state, not a fixed frame."
**Related:** Degrees of Freedom (DOF), whole-body control, legged robot, Base Frame
**Plain:** A robot whose body isn't fixed to the ground, so it has to keep itself balanced or in place using its legs or propellers.
**Simple:** A factory arm is bolted to the floor; a walking robot is not, so it can fall over.

### force closure (form closure)
**Meaning:** Grasp conditions describing whether a grasp can resist any external wrench. Form closure achieves this purely by contact geometry; force closure relies on friction at the contacts and suitable finger forces.
**Usage:** "Two fingertip contacts give force closure only if the line between them lies inside both friction cones."
**Related:** grasp pose, wrench (force-torque vector), Grasp Planning, Friction
**Plain:** Ways of checking whether a robot hand holds an object firmly enough that no push or twist can knock it loose.
**Simple:** Pinching a card between two fingers relies on squeeze and friction; a marble cupped inside two closed hands is trapped by shape alone.

### inverse kinematics solver (IKFast, TRAC-IK)
**Meaning:** A software implementation that computes joint angles for a desired end-effector pose, either analytically with closed-form equations, as generated by IKFast, or numerically through iterative Jacobian or optimization methods such as TRAC-IK or KDL.
**Usage:** "Swap the KDL plugin for TRAC-IK; it fails far less often near joint limits."
**Related:** Inverse Kinematics, damped least squares, MoveIt, Joint Limit
**Plain:** A piece of software that answers: how should each joint of the arm bend so the hand ends up exactly here?
**Simple:** Like working out how to bend your shoulder, elbow and wrist to touch your nose with your fingertip.

### Recursive Newton-Euler algorithm (RNEA)
**Meaning:** An O(n) algorithm for inverse dynamics that computes joint torques for given positions, velocities and accelerations by propagating velocities and accelerations outward along the chain and forces and torques back inward.
**Usage:** "Call RNEA each control cycle to get the feedforward torques for the planned trajectory."
**Related:** Inverse Dynamics, articulated body algorithm (ABA), Euler-Lagrange equations, Joint Torque
**Plain:** A fast method for working out how much each motor must push to make the robot move a certain way.
**Simple:** Like checking a human chain passing a heavy box: work out each person's motion first, then how hard each must hold.

### skid steering (tracked robot)
**Meaning:** Steering a wheeled or tracked vehicle by driving the left and right sides at different speeds, so the vehicle turns by skidding its wheels or tracks sideways. It is simple and robust but makes odometry less reliable.
**Usage:** "Skid steering ruins wheel odometry on turns, so lean on the IMU for heading."
**Related:** Differential Drive Kinematics, Wheel Odometry, mecanum wheel, mobile robot
**Plain:** Turning a vehicle by running the wheels or tracks on one side faster than the other, so it scrapes around rather than steering.
**Simple:** Like a tank or a bulldozer turning on the spot by spinning its tracks in opposite directions.

### underwater robot (AUV, ROV)
**Meaning:** A robot operating underwater, either an autonomous underwater vehicle (AUV) running a preplanned mission without a tether, or a remotely operated vehicle (ROV) driven by an operator through a cable. GNSS and radio don't work underwater, so they rely on acoustics, sonar and inertial navigation.
**Usage:** "The AUV surfaces every hour to get a GNSS fix and correct its inertial drift."
**Related:** ultrasonic sensor, INS (Inertial Navigation System), Dead Reckoning, Teleoperation
**Plain:** A robot that works underwater, either driving itself or steered by a person through a cable from a ship.
**Simple:** Like a robotic submarine inspecting a ship's hull or a pipeline on the seabed.

### delta robot
**Meaning:** A parallel robot with a fixed overhead base and three light arms joined to one small platform. The motors stay on the base, so it is extremely fast for picking light items, but its workspace and payload are small.
**Usage:** "For 120 picks a minute of chocolates, take a delta robot."
**Related:** Parallel Manipulator, SCARA, Pick-and-Place, conveyor tracking
**Plain:** A spider-like robot hanging from above that picks up light things very quickly.
**Simple:** A hovering bird pecking grains off a moving belt.

### gantry robot (gantry system)
**Meaning:** A Cartesian robot whose axes run on an overhead frame, spanning a large work area. It carries heavy loads and is simple to compute, but takes up a lot of space; many 3D printers and CNC routers use the same layout.
**Usage:** "The parts are three meters long, so a gantry fits better than an arm."
**Related:** Cartesian Robot, Linear Actuator, Workspace, ball screw
**Plain:** A robot that moves along rails on a frame above the work area.
**Simple:** A claw machine at the fair, only much bigger and far more reliable.

### spherical wrist
**Meaning:** Three wrist joints whose axes meet in one point. This separates positioning from orienting the tool and gives a closed-form inverse kinematics solution; it also creates the well-known wrist singularity when two axes line up.
**Usage:** "With a spherical wrist we can solve the IK analytically and skip the numerical solver."
**Related:** Inverse Kinematics, Singularity, Euler Angles, robot arm
**Plain:** A robot wrist whose three turning axes cross at one point, which makes the math much easier.
**Simple:** Your own wrist: you can turn a key without moving your elbow away.

### swerve drive (steerable wheel modules)
**Meaning:** A drive base whose wheels are each driven and steered separately, so it can move in any direction while rotating. It grips better than mecanum wheels but needs more motors and careful coordination of the wheel angles.
**Usage:** "With swerve drive the robot strafes to the shelf without turning first."
**Related:** mecanum wheel, Holonomic Drive, Differential Drive Kinematics, Wheel Odometry
**Plain:** Each wheel can turn and drive by itself, so the robot can go in any direction.
**Simple:** An office chair with motors that slides sideways while spinning.

### linear inverted pendulum model (LIPM, capture point)
**Meaning:** A simplified walking model that treats a robot as a point mass at constant height on a massless leg. It makes balance planning fast, and yields the capture point: the spot where the robot must step to come to a stop.
**Usage:** "After the shove, step to the capture point or it falls."
**Related:** inverted pendulum, zero moment point, center of mass, footstep planning
**Plain:** A simple model of walking that shows where a robot must step to avoid falling over.
**Simple:** Being pushed on a bus and knowing at once where to put your foot.

### motor mixing (control allocation)
**Meaning:** Converting the wanted thrust and turning moments of a drone into a command for each motor according to the frame layout. When a motor saturates, the mixer must decide what to give up, usually yaw first.
**Usage:** "It flips on takeoff because motor mixing still assumes the X layout."
**Related:** drone, flight controller, attitude control, Actuator Saturation
**Plain:** Working out how fast each propeller must spin so the drone tilts, turns or climbs as wanted.
**Simple:** Rowers told individually how hard to pull so the boat turns.

### rigid body
**Meaning:** An idealized object whose points keep fixed distances from each other, used to model robot links and objects. Its state is a pose and a velocity, and its mass properties determine how forces move it. Real flexing is ignored or modeled separately.
**Usage:** "We treat each link as a rigid body, which is why the sim doesn't show that sag."
**Related:** Link, pose (6-DoF pose, position and orientation), flexible joint, moment of inertia
**Plain:** Something that is assumed never to bend or squash, which makes its motion much easier to calculate.
**Simple:** A brick you throw turns and flies, but every corner stays the same distance from the others.

### translation (linear offset)
**Meaning:** Moving a point or frame along a direction without changing its orientation, written as a three-component vector. A pose between two robot frames consists of a translation and a rotation, and the order in which they apply matters.
**Usage:** "The camera mount is rotated correctly, but the translation is off by the bracket thickness."
**Related:** rotation, Transformation Matrix, Cartesian Space
**Plain:** Sliding something from one place to another without turning it.
**Simple:** Pushing a book straight across the table while its cover keeps facing the same way.

### rotation
**Meaning:** A change of orientation about an axis, stored for robot poses as a rotation matrix, quaternion or Euler angles. Rotations in three dimensions do not commute, so applying them in a different order gives a different result.
**Usage:** "Check whether that rotation is applied before or after the offset."
**Related:** Rotation Matrix, Quaternion, Euler Angles, Axis-Angle
**Plain:** Turning something so it faces another way.
**Simple:** Tip a die forward then turn it right, or turn it right then tip it: a different face ends up on top.

### gimbal lock
**Meaning:** A loss of one rotational degree of freedom in an Euler angle description or a three-axis gimbal when two axes line up. On robots and drones it makes angle readings jump near straight up or down, so quaternions are used internally.
**Usage:** "The roll goes wild at 90 degrees pitch, classic gimbal lock from using Euler angles in the filter."
**Related:** Euler Angles, Quaternion, Singularity, gimbal (camera gimbal)
**Plain:** At certain orientations, two of the three turning directions become the same, and the math gets confused.
**Simple:** Standing at the North Pole, every direction you face is south, so compass headings stop being useful.

### right-hand rule
**Meaning:** The convention for right-handed coordinate frames and rotation direction: with the right thumb along x and index finger along y, the middle finger gives z. Pointing the thumb along an axis, curled fingers show positive rotation.
**Usage:** "Use the right-hand rule, positive yaw on our robot is a left turn."
**Related:** coordinate convention (ENU, NED), Base Frame, rotation
**Plain:** A trick with your right hand to remember which way the axes point and which turning direction counts as positive.
**Simple:** Give a thumbs-up with your right hand: your fingers curl the way a positive turn goes around the thumb.

### coordinate convention (ENU, NED)
**Meaning:** The agreed directions of the axes. ENU points x east, y north and z up, common in ground robotics and ROS. NED points x north, y east and z down, common in aviation and autopilots. Mixing them flips signs and swaps axes.
**Usage:** "The drone climbs when told to descend, someone forgot the ENU to NED conversion."
**Related:** world frame, REP 105 frames (map, odom, base_link), MAVLink, right-hand rule
**Plain:** The rule for which way x, y and z point. Two systems using different rules misread each other's numbers.
**Simple:** One friend counts floors from the ground as zero, another as one. Agree first, or you meet on different floors.

### world frame
**Meaning:** A fixed coordinate frame of the environment or cell against which robots, objects and goals are expressed. It does not move with the robot. Mobile systems often call it the map frame.
**Usage:** "Store the station position in the world frame, not relative to wherever the robot happened to stand."
**Related:** body frame, Base Frame, Coordinate Frame, Localization
**Plain:** A fixed starting point and set of directions used to describe where everything is.
**Simple:** A town map has its own corner and north arrow that stay put no matter where you walk.

### body frame
**Meaning:** A coordinate frame rigidly attached to the robot, typically at its center or base, that moves and turns with it. Sensor mounts and velocity commands are usually expressed in it. In ROS it is commonly x forward, y left, z up.
**Usage:** "Velocity commands are in the body frame, so positive x is always straight ahead for the robot."
**Related:** world frame, Base Link, tf2, Odometry
**Plain:** Directions as the robot itself sees them: its own forward, left and up.
**Simple:** Your left hand stays on your left whichever way you turn, even though the room's walls do not move.

### camera optical frame
**Meaning:** The coordinate frame used for image geometry, placed at the camera's optical center with z pointing forward into the scene, x to the right and y down. It differs from the robot body convention, so a fixed rotation links the two.
**Usage:** "The detections appear on the ceiling because we published them in the link frame instead of the camera optical frame."
**Related:** Pinhole Camera Model, body frame, Extrinsic Calibration, tf2
**Plain:** The camera's own way of naming directions: forward is depth, sideways is across the picture and down is down the picture.
**Simple:** On a printed page you measure rightward and downward from the start, not upward as on a graph.

### frame transformation chain
**Meaning:** Composing transforms link by link to express something from one frame in another, such as base to flange to camera to detected object. Each is multiplied in the correct order, and an error anywhere in the chain shifts the final result.
**Usage:** "The grasp misses by a centimeter, check every step in the frame transformation chain."
**Related:** TF Tree, Transformation Matrix, Forward Kinematics, Hand-Eye Calibration
**Plain:** Working out where something is by adding up the relative positions step by step.
**Simple:** The key is in the box, on the shelf, in the room, in the house: follow each step to find it.

### angular velocity
**Meaning:** The rate and axis of rotation of a body or joint, given as a vector in radians per second. Gyroscopes measure it in the body frame, and velocity commands to mobile robots use it to set turning speed.
**Usage:** "The angular velocity command is in radians per second, not degrees, which explains the spinning."
**Related:** Gyroscope, Twist, Velocity Kinematics, body frame
**Plain:** How fast something is turning and around which line.
**Simple:** A spinning figure skater turns around an upright line, faster when the arms are pulled in.

### twist vs wrench
**Meaning:** Two six-component quantities used together. A twist combines linear and angular velocity and describes motion. A wrench combines force and torque and describes loading. Their dot product gives power, and the Jacobian relates both to joint space.
**Usage:** "Mind the twist vs wrench mix-up: the controller outputs a velocity, but the sensor reports forces."
**Related:** wrench (force-torque vector), Twist, Jacobian, Screw Theory
**Plain:** A twist says how something is moving and turning. A wrench says how hard it is being pushed and twisted.
**Simple:** Opening a jar: how fast the lid turns is one thing, how hard you have to grip and wrench it is another.

### degrees of freedom vs actuated joints
**Meaning:** Degrees of freedom count the independent ways a system can move, while actuated joints count the ones driven by motors. A legged robot's floating base adds six unactuated freedoms, and coupled fingers may have more joints than motors.
**Usage:** "In the degrees of freedom vs actuated joints table, the hand has eleven joints but only six motors."
**Related:** Degrees of Freedom (DOF), underactuated robot, floating base, joint coupling (mimic joint)
**Plain:** The number of ways something can move is not always the number of motors it has.
**Simple:** A pull toy's wheels, neck and tail can all move, although you only pull one string.

### underactuated robot
**Meaning:** A robot with fewer independent actuators than degrees of freedom, so it cannot produce every acceleration directly. Legged robots in flight, quadrotors and pendulum systems control the missing directions indirectly through coupling and timing.
**Usage:** "A quadrotor is underactuated, to move sideways it has to tilt first."
**Related:** overactuated robot, Nonholonomic Constraint, inverted pendulum (cart-pole, self-balancing robot), floating base
**Plain:** A robot with fewer motors than ways of moving, so some movements happen only indirectly.
**Simple:** On a swing you have no motor at the top, yet you get higher by shifting your legs at the right time.

### overactuated robot
**Meaning:** A robot with more actuators than needed for its controlled degrees of freedom, so many actuator combinations produce the same motion. The extra freedom is used to share load, respect limits or survive a failed actuator.
**Usage:** "The underwater vehicle is overactuated, so one dead thruster just gets redistributed."
**Related:** underactuated robot, motor mixing (control allocation), Redundancy, Null Space
**Plain:** A robot with spare motors, which gives it several ways to do the same movement.
**Simple:** Four people can carry a table that two could manage, and they can share the weight as they like.

### six-axis robot (articulated arm)
**Meaning:** The common industrial arm with six rotating joints in series: three mainly place the wrist and three orient the tool. That is the minimum needed to reach a general position and orientation within its workspace.
**Usage:** "You need a six-axis robot here, a SCARA can't tilt the part into the fixture."
**Related:** spherical wrist, SCARA, seven-axis robot (redundant arm), robot arm (robotic manipulator, industrial robot)
**Plain:** A jointed robot arm with six turning points, enough to put a tool almost anywhere nearby at any angle.
**Simple:** Your arm bends and twists at shoulder, elbow and wrist so you can hold a cup at any tilt.

### seven-axis robot (redundant arm)
**Meaning:** An arm with one joint more than needed for a tool pose, so it can hold the tool still while moving the elbow. That helps avoid obstacles, singularities and joint limits, at the cost of harder inverse kinematics.
**Usage:** "The seven-axis robot can swing its elbow around the post and keep the welding angle."
**Related:** Null Space, Redundancy, elbow up and elbow down (arm configuration), six-axis robot (articulated arm)
**Plain:** A robot arm with an extra joint, which lets it reach the same spot in many different ways.
**Simple:** Rest your hand flat on a table and raise or lower your elbow. The hand stays put.

### elbow up and elbow down (arm configuration)
**Meaning:** Two different joint solutions that put the tool at the same pose, with the elbow above or below the line from shoulder to wrist. Shoulder and wrist offer similar choices, and switching mid-task can sweep the arm through obstacles.
**Usage:** "The planner picked elbow down and the forearm would hit the table, force elbow up."
**Related:** Inverse Kinematics, Configuration Space (C-space), wrist flip, analytic IK (closed-form IK)
**Plain:** The arm can often reach the same point with its elbow bent one way or the other.
**Simple:** Touch your nose with your elbow held low, then held high. The fingertip ends in the same place.

### wrist flip
**Meaning:** A sudden large rotation of the wrist joints, usually near a wrist singularity where two wrist axes line up, so that a tiny tool motion needs a large joint change. It can tangle cables and stall the path.
**Usage:** "There's a wrist flip halfway along the seam, rotate the torch a few degrees to stay away from it."
**Related:** Singularity, spherical wrist, joint wrap-around, singularity error on the pendant
**Plain:** The end of the arm suddenly spins around even though the tool barely moves.
**Simple:** Tracing a line overhead, there comes a point where you must quickly swivel your whole hand to continue.

### analytic IK (closed-form IK)
**Meaning:** Inverse kinematics solved with explicit formulas that return joint angles directly, including all the alternative solutions. It is fast and predictable but exists only for suitable geometries, such as many six-axis arms with a spherical wrist.
**Usage:** "Use the analytic IK for this arm, it gives all eight solutions in microseconds."
**Related:** numerical IK, inverse kinematics solver (IKFast, TRAC-IK), spherical wrist, Inverse Kinematics
**Plain:** IK means inverse kinematics: finding the joint angles for a wanted tool position. This version computes them straight from a formula.
**Simple:** For a rectangle of known area and width, one division gives the height. No trial and error needed.

### numerical IK
**Meaning:** Inverse kinematics solved by starting from a guess and repeatedly adjusting joint angles, usually with the Jacobian, until the tool is close enough. It works for almost any geometry but can fail, stall near singularities or return different solutions from different starts.
**Usage:** "Seed the numerical IK with the current joint angles so it doesn't jump to another configuration."
**Related:** analytic IK (closed-form IK), Jacobian Pseudoinverse, damped least squares (Levenberg-Marquardt IK), Joint Limit
**Plain:** Finding the joint angles by trying, checking how far off the tool is and correcting, over and over.
**Simple:** Tuning a guitar string by ear: pluck, turn the peg a little, pluck again until it matches.

### joint wrap-around
**Meaning:** The jump in an angle value from plus 180 to minus 180 degrees, or between 0 and 360, although the joint barely moved. Unhandled, it makes errors huge and sends a joint the long way round.
**Usage:** "The steering module spins a full turn at the boundary, handle the wrap-around in the error calculation."
**Related:** Joint Angle, Error Signal, swerve drive (steerable wheel modules), Joint Limit
**Plain:** The angle counter jumps from one end of its range to the other, which can fool the software.
**Simple:** A clock goes from 12:59 to 1:00. Only a minute passed, although the hour number dropped from 12 to 1.

### joint coupling (mimic joint)
**Meaning:** A joint whose position is fixed by another through gears, linkages or tendons, such as the two fingers of a parallel gripper. In URDF a mimic tag gives it a multiplier and offset relative to the driving joint.
**Usage:** "The right finger doesn't move in rviz, add the mimic joint tag."
**Related:** URDF (Unified Robot Description Format), linkage (four-bar linkage), degrees of freedom vs actuated joints, Tendon Drive
**Plain:** Two joints tied together so that when one moves, the other moves with it.
**Simple:** The two blades of scissors open together. You cannot move one handle's angle without changing the gap.

### rigid body dynamics library (Pinocchio, KDL)
**Meaning:** Software that loads a robot model and efficiently computes kinematics, Jacobians and, in many cases, inverse and forward dynamics for use inside controllers and planners. Pinocchio and KDL are open-source examples.
**Usage:** "Let the rigid body dynamics library compute the gravity torques from the URDF."
**Related:** Recursive Newton-Euler algorithm (RNEA), articulated body algorithm (ABA), URDF (Unified Robot Description Format), Inverse Dynamics
**Plain:** A ready-made code package that does the math of how a jointed robot moves and what forces that takes.
**Simple:** A calculator for robot motion: describe the arm once, then ask it questions many times a second.

### moment of inertia
**Meaning:** A body's resistance to changes in rotation about an axis, larger when mass sits farther from that axis. For robot joints it changes with arm pose and payload, affecting the torque needed and the controller tuning.
**Usage:** "Stretched out, the shoulder's moment of inertia is several times higher, so the same gains feel sluggish."
**Related:** Inertia Matrix, inertia ratio (load-to-motor inertia), center of mass (CoM), Joint Torque
**Plain:** How hard it is to start or stop something spinning, which depends on how far its weight is from the center of the turn.
**Simple:** A long pole with weights at the ends is much harder to twirl than the same weights held at the middle.

### centrifugal force
**Meaning:** In a rotating joint frame, the apparent outward force on the links and payload that grows with the square of rotation speed. Dynamics models include it together with Coriolis terms, and it matters for fast arm motion and how firmly a gripper must hold.
**Usage:** "At that swing speed the centrifugal force pulls the part out of the vacuum cup."
**Related:** Coriolis Forces, Inverse Dynamics, payload rating (robot payload, payload identification), angular velocity
**Plain:** The effect that seems to fling things outward when they swing around quickly.
**Simple:** Swing a bucket on a rope faster and you must hold on much harder.

### contact dynamics
**Meaning:** The modeling of forces that arise when a robot touches the ground or objects, including impact, friction and non-penetration. It is hard to simulate because forces change abruptly, and simulator settings strongly affect whether learned behavior transfers to hardware.
**Usage:** "The policy exploits soft contacts in the sim, tune the contact dynamics before training more."
**Related:** friction cone, ground reaction force, Reality Gap, peg-in-hole (contact-rich manipulation)
**Plain:** The physics of touching: bumping, pressing, sliding and gripping.
**Simple:** A ball on a floor can bounce, roll or skid depending on the surface, and each needs different math.

### friction cone
**Meaning:** The set of contact force directions a surface can support without slipping, a cone around the surface normal that widens as the friction coefficient rises. Grasp planners and legged controllers keep their forces inside it.
**Usage:** "The foot force is outside the friction cone on ice, lean less and take shorter steps."
**Related:** Coulomb Friction, force closure (form closure), slip, ground reaction force
**Plain:** The range of angles at which you can push on a surface before your foot or finger starts sliding.
**Simple:** A ladder leaning steeply stays put. Lay it out too flat and its feet slide away.

### slip
**Meaning:** Relative motion where a wheel, foot or gripper should hold still against a surface, happening when tangential force exceeds friction. It corrupts wheel odometry and can make a legged robot fall or a grasp drop.
**Usage:** "Position drifted a meter on the wet floor, that's wheel slip the odometry never saw."
**Related:** friction cone, Wheel Odometry, Tactile Sensor, Drift
**Plain:** Something slides when it was supposed to grip, so the robot moves differently than it thinks.
**Simple:** On an icy sidewalk your legs make walking motions but you barely move forward.

### ground reaction force
**Meaning:** The force the ground applies back to a robot's feet or wheels, equal and opposite to what the robot pushes with. Legged controllers plan these forces to support the body and accelerate it, and measure them with foot or joint sensors.
**Usage:** "The controller asks for more ground reaction force on the rear legs before the jump."
**Related:** center of pressure (CoP), friction cone, contact dynamics, Force-Torque Sensor
**Plain:** The push the floor gives back when you press on it. It is what holds a robot up and lets it move.
**Simple:** Push off a pool wall with your feet and the wall sends you gliding away.

### support polygon
**Meaning:** The area on the ground enclosed by a robot's contact points, the convex hull of its feet or wheels. A standing robot stays upright without moving if its center of mass projects inside it, on flat ground.
**Usage:** "Lifting the front leg shrinks the support polygon to a triangle, shift the body back first."
**Related:** center of mass (CoM), static vs dynamic stability, zero moment point (ZMP), stance and swing phase
**Plain:** The patch of floor outlined by the robot's feet. Its weight needs to stay above that patch.
**Simple:** Standing with feet apart you are steady. Lean your body past your toes and you have to take a step.

### stance and swing phase
**Meaning:** The two parts of a leg's walking cycle. In stance the foot is on the ground carrying load and pushing the body, and in swing it travels through the air to the next foothold. A gait defines their timing across legs.
**Usage:** "The knee hits the step during swing phase, raise the foot clearance."
**Related:** gait (locomotion gait), footstep planning, ground reaction force
**Plain:** Each leg alternates between standing on the ground and moving forward through the air.
**Simple:** Climbing a ladder, one hand grips and holds your weight while the other reaches for the next rung.

### center of pressure (CoP)
**Meaning:** The single point on the sole or ground where the combined contact pressure can be considered to act. It always lies within the contact area, and its closeness to the edge shows how near a foot is to tipping.
**Usage:** "The center of pressure is riding the toe edge, the robot is about to pitch forward."
**Related:** zero moment point (ZMP), support polygon, ground reaction force, Load Cell
**Plain:** The spot under the foot where the weight effectively presses down.
**Simple:** Rock from heels to toes while standing and you feel where your weight presses move along your soles.

### static vs dynamic stability
**Meaning:** A statically stable robot stays upright even if frozen at any moment, because its center of mass stays over the support polygon. A dynamically stable one stays up only through continued motion or control, which allows faster, more agile movement.
**Usage:** "The static vs dynamic stability trade-off decides this: the crawl gait is safe, the trot is faster."
**Related:** support polygon, balance control, gait (locomotion gait), legged robot (quadruped, biped)
**Plain:** Some robots can freeze mid-step and stay standing. Others stay up only while they keep moving.
**Simple:** A parked tricycle stands by itself, while a bicycle needs to keep rolling or a foot on the ground.

### stiffness (structural stiffness)
**Meaning:** How strongly a robot's links, joints and mounting resist being bent or twisted by forces. A stiffer structure deflects less and vibrates at higher frequencies, which improves accuracy and allows higher control gains, usually at the cost of weight.
**Usage:** "Milling with this arm chatters, it just doesn't have the stiffness of a machine tool."
**Related:** deflection, resonance, flexible joint, repeatability vs accuracy (robot)
**Plain:** How little the robot gives way when something pushes on it.
**Simple:** A steel ruler and a plastic one stick out from a table. Hang a weight on each and see which sags more.

### deflection
**Meaning:** The small bending of links, gears, bearings or the mounting under gravity, payload or process forces. Joint encoders often cannot see it, so the tool sits slightly off from where the controller believes it is.
**Usage:** "At full reach with the heavy gripper we measure two millimeters of deflection at the tip."
**Related:** stiffness (structural stiffness), Kinematic Calibration, gravity compensation, flexible joint
**Plain:** The slight sag or give of a robot arm under load.
**Simple:** A fishing rod dips when a fish pulls, even though your hand has not moved at all.

### flexible joint
**Meaning:** A joint model or design in which the motor and the link are connected through elasticity, as in harmonic drives, belts or deliberate springs. The two sides can be at slightly different angles, which causes vibration unless the controller accounts for it.
**Usage:** "Model it as a flexible joint, the link keeps wobbling after the motor has stopped."
**Related:** Series Elastic Actuator (SEA), Harmonic Drive, resonance, deflection
**Plain:** A joint with some springiness between the motor and the part it moves.
**Simple:** Pull a wagon with a rubber cord and it lags, catches up and bounces instead of following exactly.

### wheelbase and track width
**Meaning:** Wheelbase is the distance between front and rear axles, track width the distance between left and right wheels. They enter steering and odometry calculations and affect turning radius and tipping resistance.
**Usage:** "Rotation in odometry is off by a few percent, measure the wheelbase and track width again."
**Related:** Ackermann Steering, Differential Drive Kinematics, turning radius, Wheel Odometry
**Plain:** How far apart the wheels are, front to back and side to side.
**Simple:** A long wagon takes wider corners than a short one, and a wide one is harder to tip over.

### turning radius
**Meaning:** The radius of the tightest circle a vehicle can drive, set for car-like robots by wheelbase and maximum steering angle. Planners must respect it, while differential and omnidirectional robots can turn on the spot.
**Usage:** "The global path has a sharp corner below our turning radius, use a car-like planner."
**Related:** Reeds-Shepp and Dubins curves, Nonholonomic Constraint, Hybrid A*, wheelbase and track width
**Plain:** The smallest circle a vehicle can make when steering as far as possible.
**Simple:** A long bus needs a big curve to turn around, while a person can just spin on the spot.

### bicycle model
**Meaning:** A simplified kinematic or dynamic model of a four-wheeled vehicle that merges the two front wheels into one and the two rear wheels into one. It is widely used for path tracking and prediction at moderate speeds.
**Usage:** "The MPC uses a bicycle model, which is fine until the tires start to slide."
**Related:** Ackermann Steering, Stanley controller, pure pursuit, slip
**Plain:** A car pictured as a two-wheeler to make the steering math simpler.
**Simple:** For working out where a car will go, one front and one rear wheel tell most of the story.

### instantaneous center of rotation (ICR)
**Meaning:** The point about which a vehicle moving in a plane is turning at a given instant, where the lines along all wheel axles should meet to roll without slipping. For straight motion it lies infinitely far away.
**Usage:** "The swerve modules fight each other unless all wheel axes pass through the same ICR."
**Related:** swerve drive (steerable wheel modules), Ackermann Steering, skid steering (tracked robot), turning radius
**Plain:** The spot the vehicle is circling around at this exact moment.
**Simple:** Opening a door, every part of it moves in circles around the hinge line.

### wheel radius calibration
**Meaning:** Determining the effective rolling radius of each wheel, which differs from the nominal size through load, tire pressure and wear, by driving a measured distance and correcting the odometry factor. Unequal radii make the robot's estimate curve.
**Usage:** "After the new tires we redid wheel radius calibration, distances were 3 percent short."
**Related:** Wheel Odometry, Kinematic Calibration, Dead Reckoning, wheelbase and track width
**Plain:** Measuring how big the wheels really are while rolling, so the robot counts distance correctly.
**Simple:** Counting your steps to measure a room works only if you know how long your steps really are.

### rocker-bogie suspension
**Meaning:** A passive six-wheel linkage, known from planetary rovers, that uses pivoting arms without springs to keep all wheels on uneven ground and share the load. It lets a slow vehicle climb obstacles larger than a wheel.
**Usage:** "With rocker-bogie suspension the rover crawls over that rock with all six wheels still touching."
**Related:** mobile robot (AMR, AGV), linkage (four-bar linkage), skid steering (tracked robot)
**Plain:** A clever arrangement of hinged arms that lets a six-wheeled robot climb over bumps while staying steady.
**Simple:** Walking with bent knees over rocks, each leg adjusts its height so your body stays fairly level.

### hexapod (six-legged robot)
**Meaning:** A walking robot with six legs that can keep at least three feet down while moving, for instance in a tripod gait, which gives static stability on rough ground. The many joints add weight and power use. In motion platforms, hexapod can also mean a Stewart platform.
**Usage:** "The hexapod can lose a leg and still walk with a slower gait."
**Related:** legged robot (quadruped, biped), gait (locomotion gait), static vs dynamic stability, Stewart Platform
**Plain:** An insect-like robot with six legs that stays steady because some feet are always firmly on the ground.
**Simple:** A stool with three legs stands firmly, and six legs let it move one set while the other holds.

### wheeled-legged robot
**Meaning:** A robot with wheels at the ends of jointed legs, rolling efficiently on flat ground and stepping or lifting over stairs and obstacles. It needs controllers that coordinate driving, balance and leg motion together.
**Usage:** "The wheeled-legged robot rolls down the corridor and only steps when it reaches the stairs."
**Related:** legged robot (quadruped, biped), balance control, whole-body control (operational space control), mobile robot (AMR, AGV)
**Plain:** A robot that has both legs and wheels, so it can roll fast or step over things.
**Simple:** A person on roller skates glides on smooth paths and lifts a foot to get over a curb.

### linkage (four-bar linkage)
**Meaning:** Rigid bars connected by joints that turn one motion into another, used in grippers, legs and parallel arms. A four-bar linkage has four links and four pivots, and driving one bar determines how all the others move.
**Usage:** "A four-bar linkage keeps the gripper jaws parallel with just one motor."
**Related:** Closed-Loop Kinematics, Gruebler's formula (Kutzbach criterion), Parallel Manipulator, joint coupling (mimic joint)
**Plain:** A set of connected rods that passes movement from one place to another in a fixed pattern.
**Simple:** A folding umbrella: push one sliding part and the rods open the whole canopy.

### Gruebler's formula (Kutzbach criterion)
**Meaning:** A formula that estimates a mechanism's degrees of freedom from the number of links, the number of joints and the freedom each joint allows. Special geometries, such as parallel axes, can make the real mobility differ from the count.
**Usage:** "Gruebler's formula says zero mobility, but the parallel links still move, so it's overconstrained."
**Related:** Mobility, Degrees of Freedom (DOF), linkage (four-bar linkage), Parallel Manipulator
**Plain:** A counting rule that tells how many independent ways a machine made of parts and joints can move.
**Simple:** Every loose piece could move freely, and each hinge takes some of that freedom away. Count what is left.

### motion capture (mocap)
**Meaning:** A system of external cameras that tracks markers or features to measure position and orientation, used in labs as ground truth, for drone flight tests and to record human motions that robots learn to imitate.
**Usage:** "Fly it under mocap first, then we can tell how bad the onboard estimate really is."
**Related:** pose (6-DoF pose, position and orientation), absolute trajectory error and relative pose error (ATE, RPE), Extrinsic Calibration
**Plain:** Cameras around a room follow small markers to record exactly where something is and how it moves.
**Simple:** Several friends watch a ball from different corners and together pin down exactly where it is.

### joint limit avoidance
**Meaning:** Keeping joints away from their end stops while doing a task, often by using redundant freedom in the null space or adding a cost that grows near the limits. Reaching a limit mid-path can force a stop or a reconfiguration.
**Usage:** "Add joint limit avoidance as a secondary task, the elbow drifts into its stop during long sweeps."
**Related:** Joint Limit, Null Space, seven-axis robot (redundant arm), soft limits
**Plain:** Arranging the arm so its joints don't get bent to their very end while working.
**Simple:** While painting a wall you shift your feet so your arm never has to stretch to its limit.

### flange (tool flange)
**Meaning:** The standardized mounting plate at the end of a robot arm's last axis, where grippers, sensors and tools are bolted on. Forward kinematics usually ends at it, and the tool frame is defined relative to it.
**Usage:** "Put the force sensor between the flange and the gripper."
**Related:** end-of-arm tooling (EOAT, end effector tool), TCP (Tool Center Point), tool changer (automatic tool changer, quick changer), End Effector
**Plain:** The flat plate at the tip of a robot arm where you attach its hand or tool.
**Simple:** The mount on a camera tripod head: any camera with the matching plate screws onto it.

### user frame (work object)
**Meaning:** A coordinate frame defined on a table, fixture or pallet, relative to which robot points are programmed. If the equipment moves, redefining the frame shifts all its points together. Vendors use names such as user frame, base or work object.
**Usage:** "Reteach the three points of the user frame and the whole pallet pattern follows."
**Related:** world frame, fixture (jig), touch-up (point teaching), robot program
**Plain:** A starting point and directions attached to the workbench, so positions are measured from the bench instead of the robot.
**Simple:** Directions given from your front door still work after the map is redrawn, as long as you find the door.

### load diagram
**Meaning:** A manufacturer's chart showing the payload a robot may carry depending on how far the load's center of gravity sits from the flange. A part well within the rated mass can still exceed wrist limits if it hangs far out.
**Usage:** "The part is light enough, but the load diagram says no at that offset."
**Related:** payload rating (robot payload, payload identification), center of mass (CoM), moment of inertia, flange (tool flange)
**Plain:** A chart that shows how much weight the arm can handle at different distances from its wrist.
**Simple:** You can hold a full pan near its body easily, but not at the end of a long broomstick.
