# Kinematics and Dynamics

## Forward Kinematics

### Forward Kinematics
**Meaning:** Computing the end-effector pose from joint positions using the kinematic chain model.
**Usage:** "Forward kinematics gives the gripper pose from the six joint angles."
**Related:** Inverse Kinematics, Joint, Pose, Chain

### Inverse Kinematics
**Meaning:** Computing joint angles that achieve a desired end-effector pose.
**Usage:** "Inverse kinematics may have multiple solutions; we pick the one closest to current pose."
**Related:** Forward Kinematics, Jacobian, Solution, Iteration

### Kinematic Chain
**Meaning:** A sequence of links connected by joints forming a serial manipulator structure.
**Usage:** "The 6-DOF arm is a single kinematic chain from base to tool."
**Related:** Link, Joint, Serial, Manipulator

### End Effector
**Meaning:** The tool or gripper at the tip of a manipulator chain.
**Usage:** "The end effector pose is controlled relative to the base frame."
**Related:** Tool, Gripper, TCP, Pose

### TCP (Tool Center Point)
**Meaning:** The reference point at the tip of the end effector where work is performed.
**Usage:** "Calibrate the TCP offset so the tool point matches the physical tip."
**Related:** End Effector, Tool, Calibration, Frame

### Joint Space
**Meaning:** The space of all joint configurations, where each dimension is a joint angle or displacement.
**Usage:** "Path planning in joint space avoids self-collision singularities."
**Related:** Configuration Space, Joint, Cartesian Space

### Cartesian Space
**Meaning:** The space of end-effector poses (position and orientation in world coordinates).
**Usage:** "Linear interpolation in Cartesian space yields a straight-line tool path."
**Related:** Task Space, Pose, Workspace, Path

### Task Space
**Meaning:** The operational space defined by task variables, usually end-effector pose.
**Usage:** "Velocity control in task space maps to joint velocities via the Jacobian pseudoinverse."
**Related:** Cartesian Space, Jacobian, Operational

## Degrees of Freedom and Mobility

### Degrees of Freedom (DOF)
**Meaning:** The number of independent motions a system can make.
**Usage:** "The arm has six degrees of freedom: three translation, three rotation."
**Related:** DOF, Joint, Mobility, Configuration

### Redundancy
**Meaning:** Having more DOFs than required for the task, allowing null-space motion.
**Usage:** "Redundancy lets the elbow move without moving the hand."
**Related:** DOF, Null Space, Jacobian, Optimization

### Null Space
**Meaning:** The set of joint motions that produce zero end-effector motion.
**Usage:** "Use null-space motion to avoid joint limits while keeping the TCP fixed."
**Related:** Jacobian, Redundancy, Secondary Objective

### Mobility
**Meaning:** The number of independent movements a mechanism allows, related to DOF.
**Usage:** "The parallel platform has six mobility DOFs like a serial arm."
**Related:** DOF, Grübler, Mechanism

## Denavit-Hartenberg Parameters

### DH Parameters
**Meaning:** Standard Denavit-Hartenberg parameters (a, alpha, d, theta) describing link transforms in a kinematic chain.
**Usage:** "The DH table defines each link's geometry for forward kinematics."
**Related:** Link Transform, Joint, Kinematic Chain

### Link
**Meaning:** A rigid body segment connecting two joints in a kinematic chain.
**Usage:** "Link two connects the shoulder joint to the elbow joint."
**Related:** Joint, Kinematic Chain, Rigid Body

### Joint Angle
**Meaning:** The displacement of a revolute or prismatic joint, measured in radians or meters.
**Usage:** "Joint angles are read from encoders and published as JointState."
**Related:** Joint, Encoder, Position, State

### Joint Limit
**Meaning:** The minimum and maximum allowed displacement of a joint.
**Usage:** "The planner respects joint limits so the shoulder never over-rotates."
**Related:** Limit, Constraint, Range, Safety

### Joint Velocity
**Meaning:** The rate of change of a joint's displacement over time.
**Usage:** "Joint velocity limits protect the gearbox from overspeed."
**Related:** Joint, Velocity, Limit, Dynamics

### Joint Torque
**Meaning:** The torque applied at a joint to produce acceleration against inertia and gravity.
**Usage:** "Gravity compensation feedforward supplies joint torque to hold pose."
**Related:** Torque, Dynamics, Gravity, Control

## Jacobians

### Jacobian
**Meaning:** A matrix mapping joint velocities to Cartesian velocities, or joint torques to Cartesian forces.
**Usage:** "The Jacobian pseudoinverse converts desired TCP velocity to joint velocities."
**Related:** Velocity, Kinematics, Pseudoinverse, Singularity

### Jacobian Transpose
**Meaning:** The transpose mapping Cartesian forces to joint torques.
**Usage:** "Force control uses the Jacobian transpose to map tool force to joint torques."
**Related:** Jacobian, Force, Torque, Control

### Jacobian Pseudoinverse
**Meaning:** The generalized inverse that solves velocity kinematics for redundant or singular cases.
**Usage:** "The damped pseudoinverse avoids large joint velocities near singularities."
**Related:** Jacobian, Inverse, Damping, Solution

### Manipulability
**Meaning:** A measure of how easily the end effector can move in different directions, derived from the Jacobian.
**Usage:** "Manipulability drops near singularities, making motion stiff in one direction."
**Related:** Jacobian, Singularity, Dexterity, Conditioning

### Singularity
**Meaning:** A configuration where the Jacobian loses rank and the robot cannot move in some Cartesian directions.
**Usage:** "The wrist singularity occurs when axes two and four align."
**Related:** Jacobian, Rank, Manipulability, Degenerate

### Condition Number
**Meaning:** The ratio of largest to smallest singular values, indicating Jacobian conditioning.
**Usage:** "A high condition number means small joint errors cause large Cartesian errors."
**Related:** Jacobian, Singularity, Conditioning

## Dynamics

### Dynamics
**Meaning:** The study of forces and torques causing motion, relating joint accelerations to applied torques.
**Usage:** "Inverse dynamics computes the torque needed for a desired trajectory."
**Related:** Forward Dynamics, Inverse Dynamics, Torque, Inertia

### Forward Dynamics
**Meaning:** Computing accelerations given applied joint torques and current state.
**Usage:** "Forward dynamics in the simulator predicts motion from motor commands."
**Related:** Dynamics, Acceleration, Torque, Simulation

### Inverse Dynamics
**Meaning:** Computing required joint torques for a desired motion trajectory.
**Usage:** "Inverse dynamics feeds the torque controller with gravity and inertia compensation."
**Related:** Dynamics, Torque, Trajectory, Feedforward

### Inertia Matrix
**Meaning:** The mass matrix M(q) relating joint accelerations to torques, varying with configuration.
**Usage:** "The inertia matrix couples joints, so accelerating one joint affects others."
**Related:** Mass Matrix, Dynamics, Coupling

### Coriolis Forces
**Meaning:** Velocity-dependent forces arising from rotating frames and joint motion coupling.
**Usage:** "Coriolis terms become significant at high joint speeds."
**Related:** Dynamics, Velocity, Coupling, Centrifugal

### Gravity Vector
**Meaning:** The joint torques due to gravity acting on link masses.
**Usage:** "Gravity compensation holds the arm steady without feedback error."
**Related:** Dynamics, Torque, Feedforward, Compensation

### Friction
**Meaning:** Resistive forces opposing motion at joints, including static and viscous components.
**Usage:** "Friction compensation improves low-speed tracking accuracy."
**Related:** Dynamics, Damping, Viscous, Coulomb

### Viscous Friction
**Meaning:** Friction proportional to joint velocity.
**Usage:** "Viscous friction coefficient is identified from velocity response tests."
**Related:** Friction, Damping, Velocity

### Coulomb Friction
**Meaning:** Constant-magnitude friction opposing motion direction, independent of speed magnitude.
**Usage:** "Coulomb friction causes stick-slip behavior at low velocities."
**Related:** Friction, Stiction, Stick-Slip

## Workspace and Limits

### Workspace
**Meaning:** The set of reachable end-effector positions for a manipulator.
**Usage:** "The workspace is a spherical shell limited by link lengths."
**Related:** Reachable, Limit, Volume, Envelope

### Reachable Workspace
**Meaning:** All poses the end effector can attain given joint limits.
**Usage:** "Ensure the target is inside the reachable workspace before planning."
**Related:** Workspace, Joint Limits, Pose

### Dexterous Workspace
**Meaning:** The subset of workspace where the end effector can achieve any orientation.
**Usage:** "Targets in the dexterous workspace allow full orientation control."
**Related:** Workspace, Orientation, Reachable

### Envelope
**Meaning:** The boundary surface limiting the reachable volume.
**Usage:** "The envelope collapses when a joint hits its limit."
**Related:** Workspace, Limit, Boundary

### Self-Collision
**Meaning:** Collision between links of the same robot.
**Usage:** "The planner checks self-collision for every configuration along the path."
**Related:** Collision, Planning, Link, Constraint

### Singularity Avoidance
**Meaning:** Techniques to keep the manipulator away from singular configurations.
**Usage:** "Null-space optimization provides singularity avoidance during Cartesian tracking."
**Related:** Singularity, Jacobian, Manipulability

## Transform Representations

### Transformation Matrix
**Meaning:** A 4x4 homogeneous matrix encoding rotation and translation between frames.
**Usage:** "Multiply transformation matrices along the chain to get TCP pose."
**Related:** Homogeneous, Rotation, Translation, Pose

### Rotation Matrix
**Meaning:** A 3x3 orthonormal matrix representing orientation.
**Usage:** "Apply the rotation matrix to convert vectors between frames."
**Related:** Orientation, Transform, Orthonormal

### Quaternion
**Meaning:** A four-component unit representation of 3D rotation, avoiding gimbal lock.
**Usage:** "The pose publishes orientation as a quaternion (x, y, z, w)."
**Related:** Orientation, Rotation, Euler, Gimbal Lock

### Euler Angles
**Meaning:** Three angles (roll, pitch, yaw) representing orientation relative to fixed axes.
**Usage:** "Euler angles suffer gimbal lock at pitch of ninety degrees."
**Related:** Orientation, Roll Pitch Yaw, Gimbal Lock

### Roll Pitch Yaw (RPY)
**Meaning:** Intrinsic rotations about X, Y, Z axes respectively, an Euler angle convention.
**Usage:** "Roll pitch yaw are intuitive for operators but singular at vertical pitch."
**Related:** Euler Angles, Orientation, RPY

### Axis-Angle
**Meaning:** A rotation represented by a unit axis vector and angle of rotation about it.
**Usage:** "Convert axis-angle to quaternion for interpolation in SLERP."
**Related:** Rotation, Quaternion, SLERP

### SLERP
**Meaning:** Spherical linear interpolation between orientations along the shortest arc.
**Usage:** "SLERP interpolates orientations smoothly without gimbal lock."
**Related:** Interpolation, Quaternion, Rotation, Path

### Homogeneous Coordinates
**Meaning:** Extended coordinates using a fourth component to represent translations in matrix form.
**Usage:** "Homogeneous coordinates unify rotation and translation into one matrix."
**Related:** Transformation Matrix, 4x4, Affine

## Discrete Concepts

### Serial Manipulator
**Meaning:** A chain of links in series from base to end effector.
**Usage:** "A serial 6-DOF arm uses DH parameters for kinematics."
**Related:** Parallel Manipulator, Chain, Link

### Parallel Manipulator
**Meaning:** A mechanism with multiple kinematic chains connecting base to end effector.
**Usage:** "The parallel platform offers high stiffness but limited workspace."
**Related:** Serial Manipulator, Stewart Platform, Closed Loop

### Stewart Platform
**Meaning:** A parallel manipulator with six prismatic actuators connecting base and platform.
**Usage:** "The Stewart platform simulates aircraft motion with six DOFs."
**Related:** Parallel Manipulator, 6-DOF, Actuator

### SCARA
**Meaning:** Selective Compliance Assembly Robot Arm, a 4-DOF arm with vertical prismatic axis.
**Usage:** "The SCARA robot excels at fast pick-and-place in planar motion."
**Related:** Manipulator, DOF, Assembly, Cartesian

### Cartesian Robot
**Meaning:** A robot with prismatic joints along orthogonal axes (gantry style).
**Usage:** "The Cartesian robot moves the tool on linear rails in X, Y, Z."
**Related:** Gantry, Prismatic, Linear, Workspace

### Differential Drive Kinematics
**Meaning:** Kinematic equations mapping wheel speeds to robot linear and angular velocity.
**Usage:** "Differential drive kinematics integrate wheel encoder counts to odometry."
**Related:** Mobile Robot, Wheel, Nonholonomic, Odometry

### Ackermann Steering
**Meaning:** Car-like steering with angled front wheels for turning without slip.
**Usage:** "Bicycle model approximates Ackermann steering for path tracking."
**Related:** Bicycle Model, Mobile Robot, Steering

### Holonomic Drive
**Meaning:** A drive allowing motion in any direction independent of orientation (e.g., mecanum wheels).
**Usage:** "Holonomic drive decouples translation from heading."
**Related:** Mecanum, Omnidirectional, Nonholonomic

### Nonholonomic Constraint
**Meaning:** A motion constraint that cannot be integrated into a configuration constraint (e.g., rolling without slipping).
**Usage:** "The unicycle nonholonomic constraint prevents sideways wheel slip."
**Related:** Unicycle, Differential Drive, Constraint

### Unicycle Model
**Meaning:** A simplified kinematic model of a differential-drive robot with forward and angular velocity.
**Usage:** "The unicycle model assumes no lateral slip for odometry integration."
**Related:** Differential Drive, Kinematic Model, Pose

## Calibration and Identification

### Kinematic Calibration
**Meaning:** Estimating DH or geometric parameters from measured end-effector poses.
**Usage:** "Kinematic calibration reduces absolute positioning error from millimeters to tenths."
**Related:** Calibration, DH Parameters, Identification

### Dynamic Identification
**Meaning:** Estimating inertial parameters (mass, inertia) from motion and torque data.
**Usage:** "Dynamic identification provides the mass matrix for the controller."
**Related:** Inertia, Mass, Identification, Torque

### Base Frame
**Meaning:** The fixed world frame attached to the robot base.
**Usage:** "All poses are expressed in the base frame for manipulation."
**Related:** Coordinate Frame, World, Reference

### Tool Frame
**Meaning:** A frame attached to the end effector, often at the TCP.
**Usage:** "The tool frame offset defines where the gripper fingers grasp."
**Related:** TCP, End Effector, Frame

### Zero Position
**Meaning:** The reference configuration where all joint values are zero.
**Usage:** "Homing moves each joint to its zero position to establish encoder counts."
**Related:** Home, Reference, Encoder, Calibration

### Homing
**Meaning:** Moving joints to reference switches or index marks to establish absolute position.
**Usage:** "Homing sequence runs at startup to zero all axes."
**Related:** Zero Position, Encoder, Reference

## Advanced Kinematics

### Closed-Loop Kinematics
**Meaning:** Kinematic equations for mechanisms with loops, requiring constraint solving.
**Usage:** "Closed-loop kinematics for the five-bar linkage solve via algebraic equations."
**Related:** Parallel, Loop, Constraint, Solution

### Velocity Kinematics
**Meaning:** The relationship between joint velocities and Cartesian velocities via the Jacobian.
**Usage:** "Velocity kinematics converts joint speed commands to TCP speed."
**Related:** Jacobian, Velocity, Differential

### Acceleration Kinematics
**Meaning:** The relationship between joint accelerations and Cartesian accelerations including Jacobian derivative terms.
**Usage:** "Acceleration kinematics account for centripetal terms in trajectory tracking."
**Related:** Jacobian, Acceleration, Dynamics

### Screw Theory
**Meaning:** A mathematical framework using screws to model motion and forces.
**Usage:** "Screw theory unifies rotation and translation for spatial kinematics."
**Related:** Plücker, Jacobian, Spatial

### Product of Exponentials
**Meaning:** A kinematics formulation using exponentials of joint screws to compose transforms.
**Usage:** "Product of Exponentials computes forward kinematics without DH frames."
**Related:** Exponential, Screw, Transform, Formulation
