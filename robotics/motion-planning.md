# Motion Planning

## Core Concepts

### Motion Planning
**Meaning:** Finding a collision-free path from a start configuration to a goal configuration through configuration space.
**Usage:** "Motion planning finds a path for the arm from home to the grasp pose avoiding shelves."
**Related:** Path Planning, Trajectory, Configuration Space, Planner
**Plain:** Finding a way for a robot to move from a starting pose to a goal pose without hitting anything along the way.
**Simple:** A robot arm figures out how to reach a cup on a shelf without knocking the other jars.

### Path Planning
**Meaning:** Finding a geometric sequence of configurations from start to goal, ignoring timing.
**Usage:** "Path planning returns waypoints; the controller assigns timing."
**Related:** Motion Planning, Geometric Path, Waypoint
**Plain:** Finding the sequence of poses a robot should pass through from start to goal, without deciding how fast or when to reach each one.
**Simple:** You trace a route through a maze with your finger, not caring how quickly you'd walk it.

### Trajectory Planning
**Meaning:** Finding a path with time parameterization: position, velocity, and acceleration profiles over time.
**Usage:** "Trajectory planning with smooth velocity profiles prevents motor saturation."
**Related:** Time Parameterization, Velocity Profile, Trajectory
**Plain:** Finding a route and also deciding its timing: where the robot should be at each moment, how fast it moves, and how quickly it speeds up or slows down.
**Simple:** A delivery app plans your bike route and says when you'll pass each corner and how fast to ride.

### Path
**Meaning:** A geometric curve in configuration space from start to goal.
**Usage:** "The planned path has 47 waypoints smoothed by a spline."
**Related:** Trajectory, Waypoint, Geometric
**Plain:** The shape of a route from start to goal through all the robot's possible poses, with no timing attached.
**Simple:** A dotted line drawn on a treasure map from the boat to the X.

### Trajectory
**Meaning:** A path with timing: states as a function of time including velocities and accelerations.
**Usage:** "The trajectory executes at 100 Hz interpolated between waypoints."
**Related:** Path, Time Parameterization, Profile
**Plain:** A route with timing attached: where the robot is, how fast it's going and how it's speeding up at each moment.
**Simple:** A roller coaster ride: not just the track, but where the car is at every second.

### Waypoint
**Meaning:** An intermediate configuration along a planned path or trajectory.
**Usage:** "The planner emitted waypoints every 10 centimeters along the corridor."
**Related:** Path Node, Configuration, Milestone
**Plain:** An in-between pose along a planned route that the robot passes through on its way to the goal.
**Simple:** A road-trip plan says: stop at the gas station, then the diner, then home.

### Configuration
**Meaning:** A complete specification of a robot's pose: all joint angles or mobile base pose.
**Usage:** "Configuration includes x, y, theta for the mobile base plus arm joints."
**Related:** Pose, State, Joint Space, C-space
**Plain:** A complete description of a robot's pose: every joint's angle, or for a moving robot, where it is and which way it faces.
**Simple:** Write down every finger's bend in your hand, and someone could copy your exact hand shape.

### Configuration Space (C-space)
**Meaning:** The space of all possible robot configurations.
**Usage:** "Planning in configuration space accounts for the robot's full shape."
**Related:** C-space, Joint Space, Configuration
**Plain:** The collection of every possible pose a robot could take, treating each full pose as a single point. Planning a move becomes finding a line between two points.
**Simple:** Each possible arrangement of a toy robot's arms is one dot; moving it means drawing a line between dots.

### Obstacle Region
**Meaning:** The set of configurations where the robot collides with the environment.
**Usage:** "The obstacle region in C-space grows when the gripper opens."
**Related:** C-space Obstacle, Collision, Forbidden
**Plain:** All the robot poses in which the robot would touch something in its surroundings.
**Simple:** Every arm position where a toy crane would bump into the block tower is marked off-limits.

### Free Space
**Meaning:** The set of collision-free configurations.
**Usage:** "RRT explores free space by random sampling."
**Related:** C-free, Collision-free, Configuration Space
**Plain:** All the robot poses where it touches nothing, neither the surroundings nor itself.
**Simple:** In a crowded room, every spot and stance where you touch no furniture is safe to be in.

## Sampling-Based Planners

### RRT (Rapidly-exploring Random Tree)
**Meaning:** A sampling-based planner that grows a tree from the start by random sampling and steering toward samples.
**Usage:** "RRT found a path through the narrow doorway in under a second."
**Related:** PRM, Sampling-based, Tree, Random
**Plain:** RRT (Rapidly-exploring Random Tree) is a route-finder that picks random spots, then grows a branching tree from the start, adding a short step toward each spot until a branch reaches the goal.
**Simple:** Ink spreads from a dot, reaching toward random pencil marks on paper, until one tendril touches the finish.

### PRM (Probabilistic Roadmap)
**Meaning:** A planner that precomputes a roadmap graph of sampled collision-free configurations connected by local paths.
**Usage:** "PRM roadmap construction takes minutes but query is milliseconds."
**Related:** RRT, Roadmap, Graph, Sampling
**Plain:** PRM (Probabilistic Roadmap) scatters many safe robot poses ahead of time and connects nearby ones with short safe moves, building a reusable map of routes for later searches.
**Simple:** Before any trip, you pin safe resting spots in a forest and string paths between neighbors, then reuse the network.

### RRT*
**Meaning:** An optimal variant of RRT that rewires the tree to converge to the shortest path.
**Usage:** "RRT* asymptotically optimal path beats plain RRT by 20 percent length."
**Related:** RRT, Optimal, Rewiring, Asymptotic
**Plain:** An improved RRT that keeps rewiring its branches to shorter connections as it grows, so the route found gets closer to the shortest one the longer it runs.
**Simple:** A hiker keeps spotting shortcuts on the trail map and redraws the route shorter each time.

### PRM*
**Meaning:** An optimal PRM variant guaranteeing asymptotic optimality with connection radius scaling.
**Usage:** "PRM* connects neighbors within a shrinking radius to guarantee optimality."
**Related:** PRM, Optimal, Asymptotic
**Plain:** An improved roadmap planner that connects each point to neighbors within a carefully shrinking distance, so with more points its routes get ever closer to the shortest possible.
**Simple:** Adding more town stops while linking only close neighbors gradually makes the bus map's best routes shorter.

### Bidirectional RRT (RRT-Connect)
**Meaning:** RRT growing trees from both start and goal until they connect.
**Usage:** "Bidirectional search halves the time in cluttered environments."
**Related:** RRT, Bidirectional, Connect
**Plain:** A version of RRT that grows two branching trees at once, one from the start and one from the goal, and stops when they meet.
**Simple:** Two teams dig a tunnel from opposite sides of a hill until they break through to each other.

### EST (Extensible Sampling Technique)
**Meaning:** A sampling planner adding extensions biased toward unexplored regions.
**Usage:** "EST explores Voronoi-biased regions similar to RRT."
**Related:** Sampling, Exploration, Voronoi
**Plain:** A random-sampling route-finder that grows its search by adding new steps mostly into areas it hasn't explored much yet.
**Simple:** A puppy exploring a house keeps running toward the rooms it has sniffed the least.

### KPIECE
**Meaning:** A kinodynamic planner exploring state space with iterative expansion and selection.
**Usage:** "KPIECE plans dynamically feasible motions for the car-like robot."
**Related:** Kinodynamic, OMPL, Exploration
**Plain:** KPIECE is a route-finder that grows routes the robot can physically follow given its speed and steering limits, repeatedly choosing which explored area to expand next.
**Simple:** Planning a go-kart route, you only add turns the kart can actually make at its current speed.

### OMPL
**Meaning:** Open Motion Planning Library implementing many sampling-based planners.
**Usage:** "MoveIt uses OMPL for sampling-based arm planning."
**Related:** RRT, PRM, Library, MoveIt
**Plain:** OMPL (Open Motion Planning Library) is a free software collection containing many route-finding methods that work by trying random robot poses.
**Simple:** A toolbox of route-finding recipes a robot programmer picks from instead of writing their own.

### Sampling
**Meaning:** Randomly generating configurations to explore configuration space.
**Usage:** "Uniform sampling wastes effort in narrow passages; bridge sampling helps."
**Related:** Random, Configuration, Uniform
**Plain:** Generating random robot poses to explore the space of all possible poses and find which ones are safe.
**Simple:** Throwing darts at a map to test random spots and see which ones are on dry land.

### Roadmap
**Meaning:** A graph of sampled configurations and connecting edges used for queries.
**Usage:** "Build the roadmap offline once, then query many start-goal pairs."
**Related:** PRM, Graph, Precomputed
**Plain:** A network of sampled safe robot poses joined by safe connecting moves, kept so many different start-to-goal trips can be looked up later.
**Simple:** A subway map, drawn once, answers how to get between any two stations.

### Nearest Neighbor
**Meaning:** Finding the closest sampled configuration to a query point, critical for RRT/PRM performance.
**Usage:** "Nearest neighbor search dominates RRT runtime in high dimensions."
**Related:** KD-tree, Distance, Query
**Plain:** Finding the already-sampled pose closest to a given point. Route-finders do this constantly, so doing it fast matters a lot for their overall speed.
**Simple:** Dropping a pin on a map, the app instantly shows which coffee shop is closest.

## Optimization-Based Planning

### Trajectory Optimization
**Meaning:** Formulating path finding as minimizing a cost (length, smoothness, energy) subject to constraints.
**Usage:** "Trajectory optimization smooths the RRT path while respecting velocity limits."
**Related:** Optimization, CHOMP, TrajOpt, Smoothing
**Plain:** Treating route-finding as a search for the route with the lowest cost, such as shortest, smoothest or least energy, while still obeying rules like avoiding obstacles.
**Simple:** You reshape a wobbly hiking route into one that's shorter and gentler but still avoids the cliff.

### CHOMP
**Meaning:** Covariant Hamiltonian Optimization for Motion Planning, gradient-based trajectory optimization with obstacle costs.
**Usage:** "CHOMP deforms the initial RRT path into a smooth collision-free trajectory."
**Related:** Trajectory Optimization, Gradient, Smooth
**Plain:** CHOMP is a method that starts with a rough route and repeatedly nudges it, step by step, toward a smoother shape that also moves away from obstacles.
**Simple:** Smoothing a crumpled string lying on a table, tugging it bit by bit away from the coffee cups.

### TrajOpt
**Meaning:** An optimization-based planner using sequential convex optimization with collision constraints.
**Usage:** "TrajOpt finds dynamically feasible trajectories with torque limits."
**Related:** Trajectory Optimization, Convex, Sequential
**Plain:** TrajOpt is a planner that improves a route by solving a series of simpler, easier-to-solve problems one after another, each including the rule that the robot must not hit anything.
**Simple:** You fix a messy drawing by redrawing small simple pieces repeatedly, never letting lines cross the border.

### Minimum Snap
**Meaning:** A polynomial trajectory minimizing the integral of squared snap (fourth derivative), giving smooth motion.
**Usage:** "Minimum snap trajectories suit quadrotor flight for smooth thrust."
**Related:** Polynomial, Smoothness, Quadrotor, Jerk
**Plain:** A smooth route chosen so that the rate at which the motion's jerkiness changes stays as small as possible overall, giving very smooth motion.
**Simple:** A drone glides through hoops in long graceful curves, never twitching as it changes direction.

### Minimum Jerk
**Meaning:** A trajectory minimizing squared jerk (third derivative), modeling natural human motion.
**Usage:** "Minimum jerk profile yields bell-shaped velocity for point-to-point moves."
**Related:** Jerk, Smooth, Polynomial, Profile
**Plain:** A route chosen so that sudden changes in how quickly the robot speeds up or slows down are as small as possible, resembling how people naturally move.
**Simple:** Reaching for a cup, your hand starts gently, speeds up mid-way, then eases in to stop.

### Spline
**Meaning:** A piecewise polynomial curve smoothly interpolating waypoints.
**Usage:** "Cubic splines through waypoints give continuous velocity and acceleration."
**Related:** Interpolation, Polynomial, Smooth, B-spline
**Plain:** A curve built from several short smooth pieces joined together so the whole thing passes smoothly through a set of chosen points.
**Simple:** Bending a thin strip of wood around pegs on a board makes one smooth curve through them all.

### B-spline
**Meaning:** A spline basis allowing local control of curve shape via control points.
**Usage:** "B-spline control points are optimized directly for collision avoidance."
**Related:** Spline, Control Point, Optimization
**Plain:** A kind of smooth curve shaped by a row of guide points, where moving one guide point only changes the nearby part of the curve.
**Simple:** Dragging one handle in a drawing app bends only the nearby stretch of the line; the rest stays put.

### Bezier Curve
**Meaning:** A parametric curve defined by control points, de Casteljau evaluated.
**Usage:** "Bezier curve segments join with tangent continuity for smooth paths."
**Related:** Spline, Control Point, Parametric
**Plain:** A smooth curve whose shape is set by a few guide points. The curve starts and ends at the outer points, and the middle points pull it toward them.
**Simple:** In a drawing app, you drag a handle and the line between two dots bends toward it.

## Collision Checking

### Collision Checking
**Meaning:** Testing whether a configuration or motion segment intersects obstacles or self-collides.
**Usage:** "Collision checking consumes 80 percent of planner time."
**Related:** Collision Detection, Geometry, Obstacle
**Plain:** Testing whether a robot pose, or a move between two poses, would make the robot hit an obstacle or itself.
**Simple:** Before moving a couch, you check whether it would scrape the doorframe at any point.

### Collision Detection
**Meaning:** Determining if two geometric bodies intersect.
**Usage:** "Collision detection uses oriented bounding boxes for broad phase culling."
**Related:** Collision Checking, Intersection, Bounding Volume
**Plain:** Working out whether two shapes overlap or touch each other.
**Simple:** In a game, the program notices the moment your car's outline overlaps a wall.

### Continuous Collision Detection
**Meaning:** Checking collisions along the swept volume between discrete configurations.
**Usage:** "Continuous collision detection prevents tunneling through thin walls."
**Related:** Swept Volume, Tunneling, Discrete
**Plain:** Checking for collisions along the whole space a moving object sweeps through between two snapshots, not just at the snapshots themselves.
**Simple:** A fast game bullet would skip past a thin wall between frames, so the game checks the gap too.

### Bounding Volume Hierarchy (BVH)
**Meaning:** A tree of bounding volumes accelerating collision queries.
**Usage:** "BVH broad-phase rejects 99 percent of pairs before narrow-phase tests."
**Related:** Broad Phase, AABB, Spatial Partition
**Plain:** A tree of simple boxes nested inside larger boxes around an object's parts. Checks start with the big boxes, so most pairs that clearly don't touch are skipped quickly.
**Simple:** Checking whether two houses touch, you compare their outer walls first before looking at any rooms.

### Signed Distance Field (SDF)
**Meaning:** A field giving signed distance to the nearest obstacle surface at each point in space.
**Usage:** "SDF gradient guides CHOMP optimization away from obstacles."
**Related:** Distance Field, Gradient, Obstacle, Cost
**Plain:** A map that stores, for every point in space, the distance to the nearest obstacle surface, marked positive outside obstacles and negative inside them.
**Simple:** A pool map shows every spot's distance from the edge: positive on the deck, negative underwater.

### Distance Field
**Meaning:** A scalar field of distances to obstacles used for planning costs.
**Usage:** "Distance field lookup gives clearance cost for a configuration."
**Related:** SDF, Costmap, Clearance
**Plain:** A map that stores, for every point, how far it is from the nearest obstacle, so a planner can prefer routes that keep plenty of room.
**Simple:** A heat map of a room shows bright colors near furniture and dark colors in open floor.

### Swept Volume
**Meaning:** The volume traversed by a body moving along a path segment.
**Usage:** "Swept volume check ensures the arm's elbow does not clip the shelf edge."
**Related:** Continuous Collision, Path Segment
**Plain:** The whole region of space a moving object passes through as it travels along a stretch of its route.
**Simple:** Swinging a door open, the curved patch of floor it brushes across is its swept area.

### Environment Collision
**Meaning:** Collision between robot and world obstacles.
**Usage:** "Environment collision uses the occupancy map as the obstacle model."
**Related:** Obstacle Map, Collision Checking
**Plain:** A robot bumping into something in the world around it, such as a wall, shelf or person, rather than into its own parts.
**Simple:** A robot vacuum rolls into the leg of the kitchen table.

## Time Parameterization

### Time Parameterization
**Meaning:** Assigning timing (velocity, acceleration profiles) to a geometric path.
**Usage:** "Time parameterization retimes the path to respect actuator limits without changing geometry."
**Related:** Trajectory, Velocity Limit, Profile
**Plain:** Taking a route that has only a shape and deciding the timing: how fast the robot moves along each part and how quickly it speeds up or slows down.
**Simple:** Given a hiking trail drawn on a map, you decide where to walk briskly and where to slow down.

### Retiming
**Meaning:** Recomputing timing along a fixed path to satisfy limits or optimize time.
**Usage:** "Retiming slows the path near corners to meet centripetal acceleration limits."
**Related:** Time Parameterization, Path, Limits
**Plain:** Recalculating the speeds along a route whose shape stays the same, either to obey limits or to finish faster.
**Simple:** A driver keeps the same route but slows for sharp bends and speeds up on straight stretches.

### Velocity Profile
**Meaning:** Velocity as a function of time (or path parameter) along a trajectory.
**Usage:** "Trapezoidal velocity profile gives constant accel, cruise, decel phases."
**Related:** Trapezoidal, Acceleration, Trajectory
**Plain:** A description of how fast a robot moves at each moment, or at each point, along its route.
**Simple:** A treadmill program: slow walk, then jog, then sprint, then slow walk again.

### Trapezoidal Profile
**Meaning:** A motion profile with trapezoidal velocity: accelerate, cruise at max velocity, decelerate.
**Usage:** "Trapezoidal profile is simple but jerk is discontinuous at transitions."
**Related:** Velocity Profile, S-curve, Jerk
**Plain:** A speed plan with three phases: speed up steadily, cruise at top speed, then slow down steadily. Drawn as a graph, the speed forms a trapezoid shape.
**Simple:** An elevator speeds up, rides at steady speed between floors, then slows down to stop.

### S-curve Profile
**Meaning:** A jerk-limited profile with smooth acceleration transitions (seven segments).
**Usage:** "S-curve profile limits jerk for passenger comfort and mechanical wear."
**Related:** Jerk-limited, Trapezoidal, Smooth
**Plain:** A speed plan where speeding up and slowing down also begin and end gently, avoiding sudden lurches. It uses seven phases instead of the trapezoid plan's three.
**Simple:** A smooth train eases into braking gradually, so standing passengers never stumble.

### Jerk Limit
**Meaning:** A bound on rate of change of acceleration to ensure smoothness.
**Usage:** "Jerk limit of 50 m/s³ keeps the payload stable during moves."
**Related:** Jerk, Smoothness, Limit
**Plain:** A cap on how quickly a robot's speeding up or slowing down can change, keeping its motion smooth.
**Simple:** A waiter carrying soup never jolts from walking to rushing, so nothing sloshes over the rim.

### Time-Optimal Path Parameterization (TOPP)
**Meaning:** Computing the fastest timing along a path subject to velocity/acceleration/torque limits.
**Usage:** "TOPP-RA retimes paths in milliseconds with constraint propagation."
**Related:** Time Parameterization, Optimal, Limits
**Plain:** Finding the fastest possible timing along a route with a fixed shape, while staying within limits on speed, speeding up and motor force.
**Simple:** A racing driver takes a set track and finds the fastest speed for each corner without skidding off.

### Bang-Bang Control
**Meaning:** Time-optimal control switching between extremes (max accel/decel) with no cruise.
**Usage:** "Bang-bang profile is time-optimal for double-integrator point-to-point moves."
**Related:** Time-optimal, Switching, Profile
**Plain:** A fastest-possible control approach that switches between full push in one direction and full push in the other, with no steady cruising phase in between.
**Simple:** A toy car floors the gas halfway across the table, then slams the brakes to stop at the edge.

## Search on Grids

### A* Search
**Meaning:** A* is a best-first graph search using heuristic estimate to goal, optimal on grids with admissible heuristics.
**Usage:** "A* plans the shortest grid path from dock to shelf."
**Related:** Dijkstra, Heuristic, Grid, Search
**Plain:** A* searches a map of connected places by always trying the spot that looks best, adding distance so far to a guess of what remains. If the guess never overshoots, it finds the shortest route.
**Simple:** A game character heads toward the treasure, trying the most promising corridors first, and still finds the shortest way.

### Dijkstra's Algorithm
**Meaning:** Graph search guaranteeing shortest path by expanding lowest cost-first without heuristic.
**Usage:** "Dijkstra explores uniformly regardless of goal direction."
**Related:** A*, Shortest Path, Graph
**Plain:** A route search that always explores the closest unexplored spot first, without guessing where the goal is. It is guaranteed to find the shortest route.
**Simple:** Water poured on a floor spreads out evenly in all directions until it reaches the drain.

### D* Lite
**Meaning:** Anytime incremental search replanning efficiently after map changes.
**Usage:** "D* Lite repairs the path when a new obstacle appears."
**Related:** Replanning, Incremental, Dynamic
**Plain:** D* Lite is a route search that, when the map changes, repairs only the affected parts of its existing route instead of starting over.
**Simple:** A navigation app hears about a road closure and quickly reroutes just around it.

### Hybrid A*
**Meaning:** A* in continuous state space using motion primitives respecting vehicle kinematics.
**Usage:** "Hybrid A* plans feasible car-like paths with steering smoothness."
**Related:** A*, Motion Primitive, Nonholonomic, Vehicle
**Plain:** A version of A* that moves in smooth steps a vehicle can actually make, like short curves, rather than jumping between squares on a grid.
**Simple:** A parking car plans with gentle forward and backward curves, never a sharp sideways step it couldn't drive.

### Lattice Planner
**Meaning:** Planning over a lattice of motion primitives guaranteeing kinematic feasibility.
**Usage:** "State lattice planner respects minimum turning radius for the AGV."
**Related:** Motion Primitive, Hybrid A*, Feasibility
**Plain:** A planner that builds routes only from a fixed set of ready-made moves the robot is known to be able to perform, so every route it finds is drivable.
**Simple:** Building a toy train track from only straight and curved pieces, so the train can always follow it.

### Grid Search
**Meaning:** Planning on a discretized grid graph of cells.
**Usage:** "Grid search resolution trades optimality against compute."
**Related:** A*, Occupancy Grid, Discretization
**Plain:** Planning a route by dividing the space into equal cells and searching through neighboring cells from start to goal.
**Simple:** A board-game piece hops from square to square across a checkerboard to reach the far corner.

### Heuristic
**Meaning:** An admissible estimate of cost-to-go guiding search toward the goal.
**Usage:** "Euclidean distance is an admissible heuristic for grid A*."
**Related:** A*, Admissible, Estimate
**Plain:** A quick estimate of how much remains to reach the goal, used to point a search in the right direction. An admissible one never overestimates the true remaining cost.
**Simple:** Guessing a walk home by straight-line distance, which can never be longer than the real walk.

### Theta*
**Meaning:** Any-angle pathfinding smoothing grid paths with line-of-sight shortcuts.
**Usage:** "Theta* removes staircase artifacts from 8-connected A* paths."
**Related:** Any-angle, Line-of-sight, Smoothing
**Plain:** A grid route search that takes straight shortcuts at any angle whenever there's a clear line of sight, instead of only stepping between neighboring squares.
**Simple:** Rather than zigzagging square by square across a parking lot, you walk diagonally straight to your car.

## Obstacle Avoidance and Local Planning

### Obstacle Avoidance
**Meaning:** Modifying motion to steer clear of obstacles detected nearby.
**Usage:** "Obstacle avoidance layer slows the robot near pedestrians."
**Related:** Local Planner, Reactive, Safety
**Plain:** Changing a robot's movement on the fly to steer around obstacles it senses nearby.
**Simple:** A delivery robot on a sidewalk sees a dog ahead and swerves around it.

### Local Planner
**Meaning:** A short-horizon planner reacting to nearby obstacles and sensor updates.
**Usage:** "The local planner runs at 20 Hz replanning from current pose."
**Related:** Global Planner, Reactive, Horizon
**Plain:** A planner that looks only a short distance ahead and keeps updating as new sensor readings arrive, reacting to obstacles close to the robot.
**Simple:** Walking in a crowd, you keep adjusting your next few steps as people move around you.

### Global Planner
**Meaning:** A long-horizon planner computing the full route from start to goal on the map.
**Usage:** "Global planner computes the warehouse route; local planner follows it."
**Related:** Local Planner, Route, Map
**Plain:** A planner that works out the whole route from start to goal using the full map, before the robot starts moving.
**Simple:** Before leaving, you plan the whole drive across town on a map app.

### Dynamic Window Approach (DWA)
**Meaning:** A local planner sampling feasible velocity commands scored by heading, clearance, and velocity.
**Usage:** "DWA samples velocities within acceleration limits and scores collision risk."
**Related:** Local Planner, Velocity Sampling, Scoring
**Plain:** A short-range planner that tries many speed and turning combinations the robot can reach soon, scores each by direction to goal, distance from obstacles and speed, then picks the best.
**Simple:** A robot vacuum imagines several next moves, sees one heading into a chair leg, and picks a clear one.

### Velocity Obstacle
**Meaning:** The set of velocities causing collision with a moving obstacle assuming constant velocity.
**Usage:** "Reciprocal velocity obstacles handle mutual avoidance between robots."
**Related:** VO, RVO, Dynamic Obstacle, Avoidance
**Plain:** The set of speeds and directions that would cause a robot to hit a moving obstacle, assuming the obstacle keeps going at its current speed.
**Simple:** Crossing a hallway, you avoid walking at the pace that would put you right where a skateboarder arrives.

### Reciprocal Velocity Obstacle (RVO)
**Meaning:** A cooperative variant assuming other agents reciprocally avoid.
**Usage:** "RVO prevents oscillation in crowd navigation."
**Related:** Velocity Obstacle, Multi-agent, Cooperative
**Plain:** A robot steering through a crowd assumes the others will also move aside, so it only takes half of each dodge. This shared effort stops robots from swerving back and forth.
**Simple:** Two people meet in a hallway. Each steps a little to their own right, trusting the other to do the same, and they pass smoothly.

### Potential Field
**Meaning:** An attractive force to goal plus repulsive forces from obstacles guiding motion.
**Usage:** "Potential field gets stuck in local minima behind U-shaped obstacles."
**Related:** Attractive, Repulsive, Local Minimum, Reactive
**Plain:** A robot is pulled toward its goal and pushed away from nearby obstacles, and it moves in the direction these pulls and pushes add up to. It can get stuck where they cancel out.
**Simple:** A marble rolls downhill toward a cup, but bumps near rocks nudge it away. Behind a curved wall, it settles and stops.

### Bug Algorithm
**Meaning:** A simple wall-following reactive navigation algorithm requiring only contact/range sensing.
**Usage:** "Bug2 follows the obstacle boundary until the start-goal line is reached."
**Related:** Reactive, Wall Following, Simple
**Plain:** A simple way to steer: a robot heads straight for its goal, and when it touches or senses an obstacle, it follows the obstacle's edge until it can head for the goal again.
**Simple:** An ant walks toward sugar, hits a book, walks along the book's edge, then marches straight to the sugar again.

### VFH (Vector Field Histogram)
**Meaning:** A reactive method binning obstacle directions into a histogram and steering through valleys.
**Usage:** "VFH+ accounts for robot radius and sensor noise in the histogram."
**Related:** Reactive, Histogram, Steering
**Plain:** A robot sorts the directions around it by how crowded with obstacles each one is, like a bar chart, then steers toward an open gap with few obstacles.
**Simple:** In a busy room, you glance around, notice which direction has the fewest people, and walk that way.

## Kinodynamic Planning

### Kinodynamic Planning
**Meaning:** Planning considering both kinematics and dynamics (velocity, acceleration limits, inertia).
**Usage:** "Kinodynamic planning is required for the quadrotor under thrust limits."
**Related:** Dynamics, State Space, Velocity
**Plain:** Planning a path that respects not only where a robot can go but also how fast it can speed up, slow down or turn, given its weight and momentum.
**Simple:** A loaded shopping cart can't stop instantly, so you start turning before the aisle end instead of at the last second.

### Motion Primitive
**Meaning:** A short feasible motion segment (with dynamics)connecting states in a lattice/graph search.
**Usage:** "Motion primitives for the car respect steering rate limits."
**Related:** Lattice, Hybrid A*, Feasible Segment
**Plain:** A short, ready-made move a robot can really perform, like a gentle left curve. A planner chains these pieces together to build a full route.
**Simple:** A toy car's track comes in pieces: straight, slight left, slight right. You snap pieces together to reach the finish.

### State Lattice
**Meaning:** A graph of states connected by motion primitives for kinodynamic search.
**Usage:** "State lattice search guarantees dynamically feasible paths."
**Related:** Motion Primitive, Graph, Kinodynamic
**Plain:** A map of possible robot positions and headings, linked only by moves the robot can really make. Searching it finds routes the robot can actually drive.
**Simple:** A board game where pieces may only move by certain allowed jumps, so any route you find is one a piece can really travel.

### Forward Integration
**Meaning:** Simulating dynamics forward from a state under a control input.
**Usage:** "RRT expansion uses forward integration of the vehicle model."
**Related:** Simulation, Dynamics, Propagation
**Plain:** Starting from a robot's current position and speed, a planner predicts step by step where a chosen control, like a steering angle, will take it next.
**Simple:** You hold a kite steady in a known breeze and picture where it will drift over the next few moments.

### Control Sampling
**Meaning:** Sampling control inputs (accelerations, steering) rather than configurations.
**Usage:** "Kinodynamic RRT samples random controls and integrates forward."
**Related:** Kinodynamic, Random Control, Integration
**Plain:** Instead of picking random spots for a robot to reach, a planner tries random actions, such as steering or speeding up, and sees where each leads.
**Simple:** Instead of choosing where to go, you spin a bike's handlebars randomly, pedal a bit, and see where you end up.

## Optimization and Smoothing

### Path Smoothing
**Meaning:** Shortcutting and spline-fitting a jagged sampled path into a smooth feasible one.
**Usage:** "Path smoothing with shortcutting shortens the RRT path."
**Related:** Shortcut, Spline, Post-processing
**Plain:** A planner turns a zigzag route into a smoother one by skipping needless turns and fitting gentle curves, while still avoiding obstacles and staying drivable.
**Simple:** A scribbled zigzag path on a map gets redrawn as one smooth curve that still misses every tree.

### Shortcutting
**Meaning:** Attempting to skip intermediate waypoints with direct collision-free connections.
**Usage:** "Random shortcutting prunes half the waypoints from PRM paths."
**Related:** Path Smoothing, Pruning, Optimization
**Plain:** A planner tries to skip points along a route by connecting two farther points directly, keeping the shortcut only if nothing is in the way.
**Simple:** Walking a winding park path, you cut straight across the grass wherever no bench or bush blocks you.

### Elastic Band
**Meaning:** A deformable-band method smoothing paths while repelled by obstacles (predecessor of CHOMP).
**Usage:** "Elastic bands shrink and relax against obstacles like a rubber band."
**Related:** Deformable, Smoothing, Repulsion
**Plain:** A route is treated like a stretchy rubber band: it pulls itself tight and smooth while obstacles push it away, so it bends around them.
**Simple:** A rubber band stretched between two pegs gets pushed by a pencil and curves around it, staying snug.

### Cost Function
**Meaning:** The objective optimized by a planner: path length, smoothness, clearance, energy.
**Usage:** "Cost function weights length against obstacle proximity and smoothness."
**Related:** Optimization, Objective, Trade-off
**Plain:** A score a planner tries to make as low as possible, adding up things like route length, bumpiness, energy used, and how close it gets to obstacles.
**Simple:** A delivery app scores each route by distance and traffic, then picks the one with the lowest score.

### Constraint
**Meaning:** A hard requirement (collision-free, joint limits) a valid path must satisfy.
**Usage:** "Velocity and torque limits are constraints in trajectory optimization."
**Related:** Feasibility, Limit, Hard Constraint
**Plain:** A must-follow rule a path has to obey to count as valid, such as never hitting anything or never bending a joint past its limit.
**Simple:** Your robot vacuum may take any route, but it must never fall down the stairs.

### Feasibility
**Meaning:** Whether a path/trajectory satisfies all constraints.
**Usage:** "Feasibility check precedes execution; infeasible plans are discarded."
**Related:** Constraint, Collision-free, Valid
**Plain:** Whether a planned path or movement obeys every required rule, such as avoiding collisions and staying within speed limits. Plans that break a rule are thrown out.
**Simple:** A moving truck route is checked: every bridge is tall enough. One bridge is too low, so that route is dropped.

### Completeness
**Meaning:** A planner is complete if it finds a path whenever one exists.
**Usage:** "Grid A* is complete on the discretized graph."
**Related:** Resolution-complete, Probabilistic Completeness
**Plain:** A planner is complete if it always finds a path whenever one exists, and correctly reports failure when none does.
**Simple:** A maze solver that checks every corridor will always find the exit if there is one.

### Probabilistic Completeness
**Meaning:** Sampling planners find a solution with probability approaching one as samples increase.
**Usage:** "RRT is probabilistically complete but not deterministic complete."
**Related:** Completeness, Sampling, Probability
**Plain:** A planner that tries random positions gets ever more likely to find a path, if one exists, the more positions it tries. The chance of success approaches certainty but is never guaranteed in a fixed time.
**Simple:** Throwing darts blindly at a board, the more darts you throw, the more surely one hits the tiny bullseye.

### Optimality
**Meaning:** Whether a planner returns the best (shortest/fastest) feasible solution.
**Usage:** "RRT* is asymptotically optimal; plain RRT is not."
**Related:** Optimal, Asymptotic, Cost
**Plain:** Whether a planner returns the best possible valid solution, such as the shortest or fastest path, rather than just any path that works.
**Simple:** Two map apps: one shows any route home that works, the other always shows the quickest. Only the second has this quality.

### Asymptotic Optimality
**Meaning:** Solution cost converges to optimal as computation/samples increase indefinitely.
**Usage:** "PRM* achieves asymptotic optimality with proper connection radius."
**Related:** Optimality, PRM*, RRT*
**Plain:** A planner's answer keeps getting closer to the best possible one as it gets more time or tries, reaching the best only in the limit of endless effort.
**Simple:** You keep rearranging a puzzle route; each extra minute shortens it a bit, edging toward the perfect route.

## Manipulation Planning

### Grasp Planning
**Meaning:** Selecting a grasp pose and gripper approach for stable object grasping.
**Usage:** "Grasp planning samples antipodal grasps and checks force closure."
**Related:** Grasp, Pose, Force Closure, Pick
**Plain:** Choosing where and how a robot gripper should hold an object, and from which direction to reach in, so the object stays steady once picked up.
**Simple:** Before grabbing a mug, you decide to grip the handle from the side rather than the slippery rim.

### Pick-and-Place
**Meaning:** The task of picking an object and placing it at a target pose.
**Usage:** "Pick-and-place pipeline: perceive, plan grasp, approach, close, retreat, place."
**Related:** Manipulation, Grasp, Place Pose
**Plain:** The task of a robot picking up an object and putting it down in a chosen spot and position.
**Simple:** A claw machine grabs a plush toy and drops it neatly into the prize chute.

### Approach Path
**Meaning:** The pre-grasp and retreat motion aligned with grasp approach direction.
**Usage:** "Approach path moves 10 cm back along approach axis before grasp."
**Related:** Grasp, Pre-grasp, Retreat
**Plain:** The short, careful motion a robot hand makes straight toward an object just before grabbing it, and straight back after, lined up with the grip direction.
**Simple:** Your hand slides straight in to grab a book from a tight shelf, then pulls straight back out.

### Transit Path
**Meaning:** Free-space motion between approach/retreat poses.
**Usage:** "Transit path uses RRT in joint space avoiding shelf collisions."
**Related:** Transfer, Free Motion, Approach
**Plain:** The open-space movement a robot arm makes between positions, after backing away from one object and before carefully approaching the next.
**Simple:** After lifting a cup from the sink, your arm swings across the kitchen to the cupboard before slowing to set it down.

### Manipulation Planning Domain
**Meaning:** Planning combining motion with grasp choices and object interactions.
**Usage:** "Task and motion planning selects grasps enabling feasible transit paths."
**Related:** TAMP, Grasp, Task Planning
**Plain:** Planning a robot's movements together with choices about how to grip objects and how they'll interact, since the grip chosen affects which motions are possible.
**Simple:** Moving a sofa, you pick which end to lift based on whether you can then turn it through the doorway.

### Task and Motion Planning (TAMP)
**Meaning:** Joint reasoning over symbolic tasks (pick, place) and geometric motions.
**Usage:** "TAMP chooses which mug to grasp based on reachability of subsequent motions."
**Related:** Task Planning, Motion Planning, Symbols
**Plain:** Planning both the steps of a task, like pick up and put down, and the actual movements, at the same time, so each step chosen can really be carried out.
**Simple:** Tidying a desk, you pick up the front mug first because the back one can't be reached yet.

## Multi-Robot Planning

### Multi-Agent Path Finding (MAPF)
**Meaning:** Planning collision-free paths for multiple agents simultaneously.
**Usage:** "MAPF prioritizes low-priority robots waiting at intersections."
**Related:** Multi-robot, Conflict, Prioritized
**Plain:** Planning routes for many robots at once so none of them bump into each other while each reaches its own goal.
**Simple:** A warehouse of robot carts each gets a route so no two ever try to enter the same aisle spot together.

### Prioritized Planning
**Meaning:** Planning agents sequentially in priority order, treating earlier paths as moving obstacles.
**Usage:** "Prioritized planning is fast but order-dependent and incomplete."
**Related:** MAPF, Sequential, Priority
**Plain:** Robots get routes one at a time in order of importance. Each later robot plans around earlier robots' routes as moving obstacles.
**Simple:** At a buffet, the first person picks a path; the next plans around them; the third plans around both.

### Decoupled Planning
**Meaning:** Planning each robot independently then resolving conflicts reactively.
**Usage:** "Decoupled planning scales but may deadlock at narrow doors."
**Related:** MAPF, Independent, Conflict Resolution
**Plain:** Each robot plans its own route alone, and any clashes between robots are sorted out on the fly as they happen.
**Simple:** Shoppers each plan their own way through a store, then sidestep each other when carts meet in an aisle.

### Conflict-Based Search (CBS)
**Meaning:** An optimal MAPF solver branching on pairwise conflicts in a constraint tree.
**Usage:** "CBS guarantees optimal sum-of-costs in warehouse MAPF benchmarks."
**Related:** MAPF, Optimal, Constraint Tree
**Plain:** A method for planning many robots' routes that finds the best overall answer. When two robots' routes clash, it tries each way of forbidding one of them that spot and time.
**Simple:** Two kids want the same swing at once. Try letting one go first, then the other, and keep whichever plan works best overall.

### Formation Control Planning
**Meaning:** Planning paths maintaining a relative geometric formation between robots.
**Usage:** "Formation planning keeps drones in a V pattern during transit."
**Related:** Formation, Multi-robot, Relative Pose
**Plain:** Planning routes for a group of robots so they keep a fixed shape relative to each other, such as a line or V, while moving.
**Simple:** Ducklings follow their mother in a neat line across a pond, the line keeping its shape as she turns.

### MoveIt (MoveIt 2)
**Meaning:** An open-source manipulation framework for ROS that provides motion planning, inverse kinematics, collision checking and trajectory execution for robot arms, using planners such as OMPL and integrating with ros2_control.
**Usage:** "Load the arm's URDF and SRDF into MoveIt and plan a collision-free path to the bin."
**Related:** ROS 2, motion planning, inverse kinematics, URDF
**Plain:** A free software toolkit that works out how a robot arm should move to reach something without bumping into things.
**Simple:** Like a sat-nav for a robot arm: give it a destination and it plans a safe route.

### robot navigation (navigation stack)
**Meaning:** The capability of moving a mobile robot from its current pose to a goal safely, combining localization, mapping, global path planning, local obstacle avoidance and recovery behaviors, as packaged by stacks such as Nav2.
**Usage:** "Navigation keeps failing in the doorway; the local planner's footprint is too wide."
**Related:** Nav2, SLAM, localization, path planning
**Plain:** Getting a moving robot from where it is to where it should go without hitting anything, figuring out its position and route along the way.
**Simple:** Like walking to a friend's house: know where you are, pick a route, and step around puddles.

### collision geometry (robot collision model)
**Meaning:** Simplified shapes attached to robot links and objects for collision checking, such as primitives, low-poly meshes or convex hulls from convex decomposition, kept separate from detailed visual meshes because checks must run thousands of times per plan.
**Usage:** "Use capsules for the arm's collision geometry; the CAD mesh makes planning ten times slower."
**Related:** Collision Checking, convex decomposition, URDF, Bounding Volume Hierarchy (BVH)
**Plain:** Simple stand-in shapes, like boxes and tubes, that a robot uses to check whether it would bump into something, because exact shapes are too slow to check.
**Simple:** Planning furniture moves with cardboard boxes of the right size instead of the real sofa.

### coverage path planning
**Meaning:** Planning a path that passes a robot's tool or sensor over every point of an area while avoiding obstacles, often by decomposing the area into cells swept in back-and-forth patterns. It is used for cleaning, mowing, painting and inspection.
**Usage:** "Coverage path planning splits the room into cells and runs a boustrophedon sweep in each one."
**Related:** Path Planning, Occupancy Grid, Costmap, frontier exploration
**Plain:** Planning a route that makes a robot pass over every part of an area, like a lawn or a floor, without missing spots.
**Simple:** Like mowing a lawn in neat back-and-forth stripes so no patch of grass gets skipped.

### frontier exploration
**Meaning:** An exploration strategy where a robot repeatedly drives to frontiers, the boundaries between mapped free space and unknown space in its occupancy map, until no reachable frontiers remain and the area is fully mapped.
**Usage:** "Frontier exploration finished the floor plan in twenty minutes without anyone driving the robot."
**Related:** Occupancy Grid, SLAM, coverage path planning, navigation goal
**Plain:** The robot builds a map by repeatedly heading to the edge between places it has already seen and places it hasn't.
**Simple:** Exploring a dark house by always walking toward the nearest doorway you haven't looked through yet.

### navigation goal (goal pose)
**Meaning:** The target position and orientation sent to a mobile robot's navigation stack, typically a stamped pose in the map frame. The planner computes a path to it and the controller drives the robot there.
**Usage:** "Send the navigation goal in the map frame, not odom, or the robot drives to the wrong spot."
**Related:** robot navigation, PoseStamped, Global Planner, Nav2
**Plain:** The spot and facing direction you tell a robot to drive to.
**Simple:** Like dropping a pin in a map app and also saying which way you want to be facing when you arrive.

### grasp pose (grasp quality)
**Meaning:** The position and orientation of a gripper relative to an object at which it closes to pick the object up, plus a quality score estimating how robust that grasp is to disturbances, slip or pose errors. Planners rank candidate grasps by this score.
**Usage:** "The network outputs a hundred grasp poses; we take the highest-quality one that is reachable."
**Related:** Grasp Planning, force closure, gripper, Pick-and-Place
**Plain:** Where and at what angle a robot's hand should grab an object, plus a score for how secure that grip will be.
**Simple:** Picking up a mug by the handle is a good grasp; pinching the rim is a risky one.

### pure pursuit
**Meaning:** A geometric path-tracking controller that steers a vehicle along the circular arc toward a lookahead point a fixed distance ahead on the path. Larger lookahead gives smoother but less precise tracking.
**Usage:** "Increase the pure pursuit lookahead; at this speed the robot weaves around the path."
**Related:** trajectory tracking control, Stanley controller, Ackermann Steering, Local Planner
**Plain:** A simple way to follow a route: keep steering toward a point a little way ahead on the path.
**Simple:** Like riding a bike by looking at a spot a few meters ahead on the road and steering toward it.

### bin picking
**Meaning:** An industrial task in which a robot picks parts that lie randomly piled in a bin, using 3D vision to find parts and their poses, then planning collision-free grasps around the bin walls and neighboring parts.
**Usage:** "Bin picking fails when parts are shiny, so we added a structured-light camera."
**Related:** 6D object pose estimation, grasp pose, Pick-and-Place, Structured Light
**Plain:** A robot grabbing jumbled-up parts one by one out of a box, using a camera to see where each part lies.
**Simple:** Like reaching into a messy bucket of toy blocks and pulling out one specific block at a time.

### dexterous manipulation (in-hand manipulation)
**Meaning:** Manipulation that uses multi-fingered hands or finger gaiting to reposition and reorient an object within the grasp, rather than only pick and place. It involves many contacts, slip and rolling, and is a frontier for learned control.
**Usage:** "Dexterous manipulation lets the hand rotate the screwdriver into position without setting it down."
**Related:** gripper, Tactile Sensor, imitation learning, force closure
**Plain:** A robot hand moving an object around with its fingers, like turning or repositioning it, rather than simply grabbing and dropping it.
**Simple:** Like rolling a pen between your fingers to get it into writing position without putting it down.

### model predictive path integral (MPPI)
**Meaning:** A sampling-based model predictive control method that simulates many randomly perturbed control sequences, weights them by cost, and averages them into the next control. It handles nonlinear dynamics and non-smooth costs and runs well on GPUs.
**Usage:** "The MPPI controller samples two thousand rollouts per cycle on the GPU."
**Related:** Model Predictive Control (MPC), Local Planner, Cost Function, Nav2
**Plain:** A controller that tries out thousands of possible short-term moves in simulation, then blends the best ones into its next action.
**Simple:** Like imagining many ways to cross a crowded room, then heading the way most good options point.

### peg-in-hole (contact-rich manipulation)
**Meaning:** A classic assembly benchmark where a robot inserts a peg into a tight-fitting hole. Because clearances are smaller than positioning error, it requires compliance, force feedback or search strategies rather than pure position control.
**Usage:** "Peg-in-hole only works with impedance control; with stiff position control it jams every time."
**Related:** impedance control, force control, Force-Torque Sensor, Pick-and-Place
**Plain:** A test task where a robot pushes a rod into a snug hole, which needs feeling and gentle adjustment, not just precise movement.
**Simple:** Like plugging a cable into the back of a TV you can't see, wiggling until it slides in.

### planning scene
**Meaning:** The world model a motion planner checks against: the robot's current state, attached objects, and collision geometry of known obstacles and sensed environment. In MoveIt it is maintained by a planning scene monitor and updated from sensors.
**Usage:** "Add the table to the planning scene, or MoveIt will happily plan straight through it."
**Related:** MoveIt, collision geometry, Collision Checking, OctoMap
**Plain:** The robot's internal picture of itself and the objects around it, used to plan moves that won't hit anything.
**Simple:** Like a floor plan with all the furniture drawn on it, which you check before moving a heavy box.

### Stanley controller
**Meaning:** A path-tracking control law for car-like vehicles that steers from the heading error plus a cross-track error term at the front axle whose effect shrinks as speed rises. It was developed for Stanford's 2005 DARPA Grand Challenge winner, Stanley.
**Usage:** "Stanley tracks tighter than pure pursuit on the parking lot test, but oscillates at low speed."
**Related:** pure pursuit, Ackermann Steering, trajectory tracking control, Local Planner
**Plain:** A steering rule for self-driving cars that corrects both for pointing the wrong way and for drifting sideways off the path.
**Simple:** Like a driver who straightens the car and also steers back toward the lane center when drifting.

### multi-robot task allocation (MRTA)
**Meaning:** Deciding which robot in a fleet performs which task, and often in what order, to optimize objectives such as completion time or travel distance. Methods range from auctions and assignment algorithms to optimization solvers.
**Usage:** "The task allocation auction gives each pick order to the nearest idle robot."
**Related:** Multi-Agent Path Finding (MAPF), data association (Hungarian algorithm), mobile robot, Task Planning
**Plain:** Deciding which robot in a team does which job so the work gets done quickly and fairly.
**Simple:** Like a dispatcher sending the nearest free taxi to each new passenger.

### timed elastic band (TEB)
**Meaning:** A local planner that represents the robot's path as a sequence of poses with time intervals and optimizes it for time, smoothness, obstacle clearance and kinematic limits, which suits car-like robots that must maneuver.
**Usage:** "Use the TEB planner for the Ackermann robot; DWA can't plan the three-point turns."
**Related:** Elastic Band, Local Planner, Dynamic Window Approach (DWA), Trajectory Optimization
**Plain:** A planning method that treats the route like a stretchy rubber band with timing, pulling it tight and pushing it away from obstacles.
**Simple:** Like a rubber band stretched between two pins that bends smoothly around obstacles in the way.

### visibility graph
**Meaning:** A graph whose nodes are a start, a goal and polygon obstacle vertices, with edges between every pair that can see each other without crossing an obstacle. Searching it yields the shortest path in 2D, which hugs obstacle corners.
**Usage:** "The visibility graph gives the shortest route, but it scrapes every corner, so inflate the obstacles first."
**Related:** Roadmap, A* Search, Voronoi roadmap, Path Planning
**Plain:** A map of straight-line connections between obstacle corners that can see each other, used to find the shortest route.
**Simple:** Like stretching a string tight from start to goal around tables in a room; it touches only the corners.

### Voronoi roadmap (generalized Voronoi diagram)
**Meaning:** A roadmap built from the points equidistant from the two nearest obstacles, giving paths that maximize clearance. Robots follow it when staying far from obstacles matters more than path length.
**Usage:** "Plan on the Voronoi roadmap in narrow corridors so the robot keeps to the middle."
**Related:** visibility graph, Roadmap, Path Planning, Signed Distance Field (SDF)
**Plain:** A network of paths that run as far as possible from all obstacles, so the robot stays safely in the middle.
**Simple:** Like walking down the exact middle of a hallway to stay clear of both walls.

### allowed collision matrix (ACM)
**Meaning:** A table that says which pairs of robot links or objects the planner may ignore in collision checks, such as neighboring links or a gripper touching the object it holds. An overly generous one hides real crashes.
**Usage:** "Allow gripper and cup in the collision matrix, or the grasp always counts as a crash."
**Related:** Collision Checking, planning scene, SRDF, Self-Collision
**Plain:** A list of things that may touch, so the planner doesn't report them as crashes.
**Simple:** A referee who knows that teammates may hug but opponents may not shove.

### MoveIt Servo (realtime arm servoing)
**Meaning:** A MoveIt component that turns a stream of velocity or pose commands into smooth joint motion in real time, with checks for collisions and singularities. It is used for joystick control and visual servoing instead of full planning.
**Usage:** "For the joystick use MoveIt Servo, planning every nudge is far too slow."
**Related:** MoveIt, visual servoing, Teleoperation, Singularity
**Plain:** It lets a robot arm follow live commands smoothly instead of planning a complete route first.
**Simple:** Steering a remote-control car directly instead of programming a route.

### footstep planning
**Meaning:** Choosing where and when a legged robot places its feet, given terrain, reach and balance. The body motion is then planned around these contacts, or both are optimized together.
**Usage:** "Footstep planning avoids the cable, the body controller does the rest."
**Related:** legged robot, gait, zero moment point, elevation map
**Plain:** Working out where a walking robot should put its feet so it doesn't trip or fall.
**Simple:** Picking your stones before crossing a stream.
