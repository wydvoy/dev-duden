# Motion Planning

## Core Concepts

### Motion Planning
**Meaning:** Finding a collision-free path from a start configuration to a goal configuration through configuration space.
**Usage:** "Motion planning finds a path for the arm from home to the grasp pose avoiding shelves."
**Related:** Path Planning, Trajectory, Configuration Space, Planner

### Path Planning
**Meaning:** Finding a geometric sequence of configurations from start to goal, ignoring timing.
**Usage:** "Path planning returns waypoints; the controller assigns timing."
**Related:** Motion Planning, Geometric Path, Waypoint

### Trajectory Planning
**Meaning:** Finding a path with time parameterization: position, velocity, and acceleration profiles over time.
**Usage:** "Trajectory planning with smooth velocity profiles prevents motor saturation."
**Related:** Time Parameterization, Velocity Profile, Trajectory

### Path
**Meaning:** A geometric curve in configuration space from start to goal.
**Usage:** "The planned path has 47 waypoints smoothed by a spline."
**Related:** Trajectory, Waypoint, Geometric

### Trajectory
**Meaning:** A path with timing: states as a function of time including velocities and accelerations.
**Usage:** "The trajectory executes at 100 Hz interpolated between waypoints."
**Related:** Path, Time Parameterization, Profile

### Waypoint
**Meaning:** An intermediate configuration along a planned path or trajectory.
**Usage:** "The planner emitted waypoints every 10 centimeters along the corridor."
**Related:** Path Node, Configuration, Milestone

### Configuration
**Meaning:** A complete specification of a robot's pose: all joint angles or mobile base pose.
**Usage:** "Configuration includes x, y, theta for the mobile base plus arm joints."
**Related:** Pose, State, Joint Space, C-space

### Configuration Space (C-space)
**Meaning:** The space of all possible robot configurations.
**Usage:** "Planning in configuration space accounts for the robot's full shape."
**Related:** C-space, Joint Space, Configuration

### Obstacle Region
**Meaning:** The set of configurations where the robot collides with the environment.
**Usage:** "The obstacle region in C-space grows when the gripper opens."
**Related:** C-space Obstacle, Collision, Forbidden

### Free Space
**Meaning:** The set of collision-free configurations.
**Usage:** "RRT explores free space by random sampling."
**Related:** C-free, Collision-free, Configuration Space

## Sampling-Based Planners

### RRT (Rapidly-exploring Random Tree)
**Meaning:** A sampling-based planner that grows a tree from the start by random sampling and steering toward samples.
**Usage:** "RRT found a path through the narrow doorway in under a second."
**Related:** PRM, Sampling-based, Tree, Random

### PRM (Probabilistic Roadmap)
**Meaning:** A planner that precomputes a roadmap graph of sampled collision-free configurations connected by local paths.
**Usage:** "PRM roadmap construction takes minutes but query is milliseconds."
**Related:** RRT, Roadmap, Graph, Sampling

### RRT*
**Meaning:** An optimal variant of RRT that rewires the tree to converge to the shortest path.
**Usage:** "RRT* asymptotically optimal path beats plain RRT by 20 percent length."
**Related:** RRT, Optimal, Rewiring, Asymptotic

### PRM*
**Meaning:** An optimal PRM variant guaranteeing asymptotic optimality with connection radius scaling.
**Usage:** "PRM* connects neighbors within a shrinking radius to guarantee optimality."
**Related:** PRM, Optimal, Asymptotic

### Bidirectional RRT (RRT-Connect)
**Meaning:** RRT growing trees from both start and goal until they connect.
**Usage:** "Bidirectional search halves the time in cluttered environments."
**Related:** RRT, Bidirectional, Connect

### EST (Extensible Sampling Technique)
**Meaning:** A sampling planner adding extensions biased toward unexplored regions.
**Usage:** "EST explores Voronoi-biased regions similar to RRT."
**Related:** Sampling, Exploration, Voronoi

### KPIECE
**Meaning:** A kinodynamic planner exploring state space with iterative expansion and selection.
**Usage:** "KPIECE plans dynamically feasible motions for the car-like robot."
**Related:** Kinodynamic, OMPL, Exploration

### OMPL
**Meaning:** Open Motion Planning Library implementing many sampling-based planners.
**Usage:** "MoveIt uses OMPL for sampling-based arm planning."
**Related:** RRT, PRM, Library, MoveIt

### Sampling
**Meaning:** Randomly generating configurations to explore configuration space.
**Usage:** "Uniform sampling wastes effort in narrow passages; bridge sampling helps."
**Related:** Random, Configuration, Uniform

### Roadmap
**Meaning:** A graph of sampled configurations and connecting edges used for queries.
**Usage:** "Build the roadmap offline once, then query many start-goal pairs."
**Related:** PRM, Graph, Precomputed

### Nearest Neighbor
**Meaning:** Finding the closest sampled configuration to a query point, critical for RRT/PRM performance.
**Usage:** "Nearest neighbor search dominates RRT runtime in high dimensions."
**Related:** KD-tree, Distance, Query

## Optimization-Based Planning

### Trajectory Optimization
**Meaning:** Formulating path finding as minimizing a cost (length, smoothness, energy) subject to constraints.
**Usage:** "Trajectory optimization smooths the RRT path while respecting velocity limits."
**Related:** Optimization, CHOMP, TrajOpt, Smoothing

### CHOMP
**Meaning:** Covariant Hamiltonian Optimization for Motion Planning, gradient-based trajectory optimization with obstacle costs.
**Usage:** "CHOMP deforms the initial RRT path into a smooth collision-free trajectory."
**Related:** Trajectory Optimization, Gradient, Smooth

### TrajOpt
**Meaning:** An optimization-based planner using sequential convex optimization with collision constraints.
**Usage:** "TrajOpt finds dynamically feasible trajectories with torque limits."
**Related:** Trajectory Optimization, Convex, Sequential

### Minimum Snap
**Meaning:** A polynomial trajectory minimizing the integral of squared snap (fourth derivative), giving smooth motion.
**Usage:** "Minimum snap trajectories suit quadrotor flight for smooth thrust."
**Related:** Polynomial, Smoothness, Quadrotor, Jerk

### Minimum Jerk
**Meaning:** A trajectory minimizing squared jerk (third derivative), modeling natural human motion.
**Usage:** "Minimum jerk profile yields bell-shaped velocity for point-to-point moves."
**Related:** Jerk, Smooth, Polynomial, Profile

### Spline
**Meaning:** A piecewise polynomial curve smoothly interpolating waypoints.
**Usage:** "Cubic splines through waypoints give continuous velocity and acceleration."
**Related:** Interpolation, Polynomial, Smooth, B-spline

### B-spline
**Meaning:** A spline basis allowing local control of curve shape via control points.
**Usage:** "B-spline control points are optimized directly for collision avoidance."
**Related:** Spline, Control Point, Optimization

### Bezier Curve
**Meaning:** A parametric curve defined by control points, de Casteljau evaluated.
**Usage:** "Bezier curve segments join with tangent continuity for smooth paths."
**Related:** Spline, Control Point, Parametric

## Collision Checking

### Collision Checking
**Meaning:** Testing whether a configuration or motion segment intersects obstacles or self-collides.
**Usage:** "Collision checking consumes 80 percent of planner time."
**Related:** Collision Detection, Geometry, Obstacle

### Collision Detection
**Meaning:** Determining if two geometric bodies intersect.
**Usage:** "Collision detection uses oriented bounding boxes for broad phase culling."
**Related:** Collision Checking, Intersection, Bounding Volume

### Continuous Collision Detection
**Meaning:** Checking collisions along the swept volume between discrete configurations.
**Usage:** "Continuous collision detection prevents tunneling through thin walls."
**Related:** Swept Volume, Tunneling, Discrete

### Bounding Volume Hierarchy (BVH)
**Meaning:** A tree of bounding volumes accelerating collision queries.
**Usage:** "BVH broad-phase rejects 99 percent of pairs before narrow-phase tests."
**Related:** Broad Phase, AABB, Spatial Partition

### Signed Distance Field (SDF)
**Meaning:** A field giving signed distance to the nearest obstacle surface at each point in space.
**Usage:** "SDF gradient guides CHOMP optimization away from obstacles."
**Related:** Distance Field, Gradient, Obstacle, Cost

### Distance Field
**Meaning:** A scalar field of distances to obstacles used for planning costs.
**Usage:** "Distance field lookup gives clearance cost for a configuration."
**Related:** SDF, Costmap, Clearance

### Swept Volume
**Meaning:** The volume traversed by a body moving along a path segment.
**Usage:** "Swept volume check ensures the arm's elbow does not clip the shelf edge."
**Related:** Continuous Collision, Path Segment

### Self-Collision
**Meaning:** Collision between parts of the same robot.
**Usage:** "Self-collision check disables adjacent link pairs that legitimately touch."
**Related:** Collision, Link, Constraint

### Environment Collision
**Meaning:** Collision between robot and world obstacles.
**Usage:** "Environment collision uses the occupancy map as the obstacle model."
**Related:** Obstacle Map, Collision Checking

## Time Parameterization

### Time Parameterization
**Meaning:** Assigning timing (velocity, acceleration profiles) to a geometric path.
**Usage:** "Time parameterization retimes the path to respect actuator limits without changing geometry."
**Related:** Trajectory, Velocity Limit, Profile

### Retiming
**Meaning:** Recomputing timing along a fixed path to satisfy limits or optimize time.
**Usage:** "Retiming slows the path near corners to meet centripetal acceleration limits."
**Related:** Time Parameterization, Path, Limits

### Velocity Profile
**Meaning:** Velocity as a function of time (or path parameter) along a trajectory.
**Usage:** "Trapezoidal velocity profile gives constant accel, cruise, decel phases."
**Related:** Trapezoidal, Acceleration, Trajectory

### Trapezoidal Profile
**Meaning:** A motion profile with trapezoidal velocity: accelerate, cruise at max velocity, decelerate.
**Usage:** "Trapezoidal profile is simple but jerk is discontinuous at transitions."
**Related:** Velocity Profile, S-curve, Jerk

### S-curve Profile
**Meaning:** A jerk-limited profile with smooth acceleration transitions (seven segments).
**Usage:** "S-curve profile limits jerk for passenger comfort and mechanical wear."
**Related:** Jerk-limited, Trapezoidal, Smooth

### Jerk Limit
**Meaning:** A bound on rate of change of acceleration to ensure smoothness.
**Usage:** "Jerk limit of 50 m/s³ keeps the payload stable during moves."
**Related:** Jerk, Smoothness, Limit

### Time-Optimal Path Parameterization (TOPP)
**Meaning:** Computing the fastest timing along a path subject to velocity/acceleration/torque limits.
**Usage:** "TOPP-RA retimes paths in milliseconds with constraint propagation."
**Related:** Time Parameterization, Optimal, Limits

### Bang-Bang Control
**Meaning:** Time-optimal control switching between extremes (max accel/decel) with no cruise.
**Usage:** "Bang-bang profile is time-optimal for double-integrator point-to-point moves."
**Related:** Time-optimal, Switching, Profile

## Search on Grids

### A* Search
**Meaning:** A* is a best-first graph search using heuristic estimate to goal, optimal on grids with admissible heuristics.
**Usage:** "A* plans the shortest grid path from dock to shelf."
**Related:** Dijkstra, Heuristic, Grid, Search

### Dijkstra's Algorithm
**Meaning:** Graph search guaranteeing shortest path by expanding lowest cost-first without heuristic.
**Usage:** "Dijkstra explores uniformly regardless of goal direction."
**Related:** A*, Shortest Path, Graph

### D* Lite
**Meaning:** Anytime incremental search replanning efficiently after map changes.
**Usage:** "D* Lite repairs the path when a new obstacle appears."
**Related:** Replanning, Incremental, Dynamic

### Hybrid A*
**Meaning:** A* in continuous state space using motion primitives respecting vehicle kinematics.
**Usage:** "Hybrid A* plans feasible car-like paths with steering smoothness."
**Related:** A*, Motion Primitive, Nonholonomic, Vehicle

### Lattice Planner
**Meaning:** Planning over a lattice of motion primitives guaranteeing kinematic feasibility.
**Usage:** "State lattice planner respects minimum turning radius for the AGV."
**Related:** Motion Primitive, Hybrid A*, Feasibility

### Grid Search
**Meaning:** Planning on a discretized grid graph of cells.
**Usage:** "Grid search resolution trades optimality against compute."
**Related:** A*, Occupancy Grid, Discretization

### Heuristic
**Meaning:** An admissible estimate of cost-to-go guiding search toward the goal.
**Usage:** "Euclidean distance is an admissible heuristic for grid A*."
**Related:** A*, Admissible, Estimate

### Theta*
**Meaning:** Any-angle pathfinding smoothing grid paths with line-of-sight shortcuts.
**Usage:** "Theta* removes staircase artifacts from 8-connected A* paths."
**Related:** Any-angle, Line-of-sight, Smoothing

## Obstacle Avoidance and Local Planning

### Obstacle Avoidance
**Meaning:** Modifying motion to steer clear of obstacles detected nearby.
**Usage:** "Obstacle avoidance layer slows the robot near pedestrians."
**Related:** Local Planner, Reactive, Safety

### Local Planner
**Meaning:** A short-horizon planner reacting to nearby obstacles and sensor updates.
**Usage:** "The local planner runs at 20 Hz replanning from current pose."
**Related:** Global Planner, Reactive, Horizon

### Global Planner
**Meaning:** A long-horizon planner computing the full route from start to goal on the map.
**Usage:** "Global planner computes the warehouse route; local planner follows it."
**Related:** Local Planner, Route, Map

### Dynamic Window Approach (DWA)
**Meaning:** A local planner sampling feasible velocity commands scored by heading, clearance, and velocity.
**Usage:** "DWA samples velocities within acceleration limits and scores collision risk."
**Related:** Local Planner, Velocity Sampling, Scoring

### Velocity Obstacle
**Meaning:** The set of velocities causing collision with a moving obstacle assuming constant velocity.
**Usage:** "Reciprocal velocity obstacles handle mutual avoidance between robots."
**Related:** VO, RVO, Dynamic Obstacle, Avoidance

### Reciprocal Velocity Obstacle (RVO)
**Meaning:** A cooperative variant assuming other agents reciprocally avoid.
**Usage:** "RVO prevents oscillation in crowd navigation."
**Related:** Velocity Obstacle, Multi-agent, Cooperative

### Potential Field
**Meaning:** An attractive force to goal plus repulsive forces from obstacles guiding motion.
**Usage:** "Potential field gets stuck in local minima behind U-shaped obstacles."
**Related:** Attractive, Repulsive, Local Minimum, Reactive

### Bug Algorithm
**Meaning:** A simple wall-following reactive navigation algorithm requiring only contact/range sensing.
**Usage:** "Bug2 follows the obstacle boundary until the start-goal line is reached."
**Related:** Reactive, Wall Following, Simple

### VFH (Vector Field Histogram)
**Meaning:** A reactive method binning obstacle directions into a histogram and steering through valleys.
**Usage:** "VFH+ accounts for robot radius and sensor noise in the histogram."
**Related:** Reactive, Histogram, Steering

## Kinodynamic Planning

### Kinodynamic Planning
**Meaning:** Planning considering both kinematics and dynamics (velocity, acceleration limits, inertia).
**Usage:** "Kinodynamic planning is required for the quadrotor under thrust limits."
**Related:** Dynamics, State Space, Velocity

### Motion Primitive
**Meaning:** A short feasible motion segment (with dynamics)connecting states in a lattice/graph search.
**Usage:** "Motion primitives for the car respect steering rate limits."
**Related:** Lattice, Hybrid A*, Feasible Segment

### State Lattice
**Meaning:** A graph of states connected by motion primitives for kinodynamic search.
**Usage:** "State lattice search guarantees dynamically feasible paths."
**Related:** Motion Primitive, Graph, Kinodynamic

### Forward Integration
**Meaning:** Simulating dynamics forward from a state under a control input.
**Usage:** "RRT expansion uses forward integration of the vehicle model."
**Related:** Simulation, Dynamics, Propagation

### Control Sampling
**Meaning:** Sampling control inputs (accelerations, steering) rather than configurations.
**Usage:** "Kinodynamic RRT samples random controls and integrates forward."
**Related:** Kinodynamic, Random Control, Integration

## Optimization and Smoothing

### Path Smoothing
**Meaning:** Shortcutting and spline-fitting a jagged sampled path into a smooth feasible one.
**Usage:** "Path smoothing with shortcutting shortens the RRT path."
**Related:** Shortcut, Spline, Post-processing

### Shortcutting
**Meaning:** Attempting to skip intermediate waypoints with direct collision-free connections.
**Usage:** "Random shortcutting prunes half the waypoints from PRM paths."
**Related:** Path Smoothing, Pruning, Optimization

### Elastic Band
**Meaning:** A deformable-band method smoothing paths while repelled by obstacles (predecessor of CHOMP).
**Usage:** "Elastic bands shrink and relax against obstacles like a rubber band."
**Related:** Deformable, Smoothing, Repulsion

### Cost Function
**Meaning:** The objective optimized by a planner: path length, smoothness, clearance, energy.
**Usage:** "Cost function weights length against obstacle proximity and smoothness."
**Related:** Optimization, Objective, Trade-off

### Constraint
**Meaning:** A hard requirement (collision-free, joint limits) a valid path must satisfy.
**Usage:** "Velocity and torque limits are constraints in trajectory optimization."
**Related:** Feasibility, Limit, Hard Constraint

### Feasibility
**Meaning:** Whether a path/trajectory satisfies all constraints.
**Usage:** "Feasibility check precedes execution; infeasible plans are discarded."
**Related:** Constraint, Collision-free, Valid

### Completeness
**Meaning:** A planner is complete if it finds a path whenever one exists.
**Usage:** "Grid A* is complete on the discretized graph."
**Related:** Resolution-complete, Probabilistic Completeness

### Probabilistic Completeness
**Meaning:** Sampling planners find a solution with probability approaching one as samples increase.
**Usage:** "RRT is probabilistically complete but not deterministic complete."
**Related:** Completeness, Sampling, Probability

### Optimality
**Meaning:** Whether a planner returns the best (shortest/fastest) feasible solution.
**Usage:** "RRT* is asymptotically optimal; plain RRT is not."
**Related:** Optimal, Asymptotic, Cost

### Asymptotic Optimality
**Meaning:** Solution cost converges to optimal as computation/samples increase indefinitely.
**Usage:** "PRM* achieves asymptotic optimality with proper connection radius."
**Related:** Optimality, PRM*, RRT*

## Manipulation Planning

### Grasp Planning
**Meaning:** Selecting a grasp pose and gripper approach for stable object grasping.
**Usage:** "Grasp planning samples antipodal grasps and checks force closure."
**Related:** Grasp, Pose, Force Closure, Pick

### Pick-and-Place
**Meaning:** The task of picking an object and placing it at a target pose.
**Usage:** "Pick-and-place pipeline: perceive, plan grasp, approach, close, retreat, place."
**Related:** Manipulation, Grasp, Place Pose

### Approach Path
**Meaning:** The pre-grasp and retreat motion aligned with grasp approach direction.
**Usage:** "Approach path moves 10 cm back along approach axis before grasp."
**Related:** Grasp, Pre-grasp, Retreat

### Transit Path
**Meaning:** Free-space motion between approach/retreat poses.
**Usage:** "Transit path uses RRT in joint space avoiding shelf collisions."
**Related:** Transfer, Free Motion, Approach

### Manipulation Planning Domain
**Meaning:** Planning combining motion with grasp choices and object interactions.
**Usage:** "Task and motion planning selects grasps enabling feasible transit paths."
**Related:** TAMP, Grasp, Task Planning

### Task and Motion Planning (TAMP)
**Meaning:** Joint reasoning over symbolic tasks (pick, place) and geometric motions.
**Usage:** "TAMP chooses which mug to grasp based on reachability of subsequent motions."
**Related:** Task Planning, Motion Planning, Symbols

## Multi-Robot Planning

### Multi-Agent Path Finding (MAPF)
**Meaning:** Planning collision-free paths for multiple agents simultaneously.
**Usage:** "MAPF prioritizes low-priority robots waiting at intersections."
**Related:** Multi-robot, Conflict, Prioritized

### Prioritized Planning
**Meaning:** Planning agents sequentially in priority order, treating earlier paths as moving obstacles.
**Usage:** "Prioritized planning is fast but order-dependent and incomplete."
**Related:** MAPF, Sequential, Priority

### Decoupled Planning
**Meaning:** Planning each robot independently then resolving conflicts reactively.
**Usage:** "Decoupled planning scales but may deadlock at narrow doors."
**Related:** MAPF, Independent, Conflict Resolution

### Conflict-Based Search (CBS)
**Meaning:** An optimal MAPF solver branching on pairwise conflicts in a constraint tree.
**Usage:** "CBS guarantees optimal sum-of-costs in warehouse MAPF benchmarks."
**Related:** MAPF, Optimal, Constraint Tree

### Formation Control Planning
**Meaning:** Planning paths maintaining a relative geometric formation between robots.
**Usage:** "Formation planning keeps drones in a V pattern during transit."
**Related:** Formation, Multi-robot, Relative Pose
