# SLAM and Localization

## Core Concepts

### SLAM
**Meaning:** Simultaneous Localization and Mapping, estimating robot pose while building a map of the environment.
**Usage:** "The SLAM algorithm builds the map while tracking the robot's pose."
**Related:** Localization, Mapping, Odometry, Pose Graph
**Plain:** A robot builds a map of an unfamiliar place while at the same time working out its own position and facing direction (pose) within that map.
**Simple:** A vacuum robot explores a new apartment, drawing the room layout while marking where it is on that drawing.

### Localization
**Meaning:** Estimating the robot's pose within a known map.
**Usage:** "Global localization finds the robot's pose from an unknown starting position."
**Related:** Mapping, SLAM, Pose Estimation, Map
**Plain:** A robot works out its position and facing direction inside a map it already has.
**Simple:** A robot holding a floor plan of a museum looks around and decides it is in the north hallway, facing the stairs.

### Mapping
**Meaning:** Building a representation of the environment from sensor data.
**Usage:** "Occupancy grid mapping marks cells as free, occupied, or unknown."
**Related:** SLAM, Occupancy Grid, Map Building
**Plain:** A robot turns its sensor readings into a stored picture of its surroundings, such as where walls and open space are.
**Simple:** A lawn robot drives around the yard and sketches where the fence, flower beds and open grass are.

### Pose Graph
**Meaning:** A graph where nodes are robot poses and edges are relative motion constraints from odometry or loop closures.
**Usage:** "Pose graph optimization distributes loop closure error across past poses."
**Related:** Graph, Optimization, Loop Closure, Constraint
**Plain:** A network where each point is a robot position at some moment and each link records how the robot moved between two of them. Links come from wheel tracking or from recognizing revisited places.
**Simple:** Dots on paper mark each stop on a walk, with arrows saying 'three steps left' between them, plus an arrow saying 'this dot equals that one'.

### Odometry
**Meaning:** Estimating pose change from proprioceptive sensors like wheel encoders or IMU integration.
**Usage:** "Wheel odometry drifts over time and needs correction from lidar scans."
**Related:** Encoder, Integration, Drift, Dead Reckoning
**Plain:** A robot estimates how much it has moved using only its own internal sensors, such as counting wheel turns or summing motion sensor readings.
**Simple:** A robot counts how many times its wheels turned and guesses it has rolled two meters forward.

### Visual Odometry
**Meaning:** Estimating camera motion by tracking features across consecutive images.
**Usage:** "Visual odometry provides pose increments but suffers scale ambiguity with monocular cameras."
**Related:** Odometry, Feature Tracking, Camera, VO
**Plain:** A camera's movement is estimated by following distinctive spots from one image to the next and seeing how they shift.
**Simple:** A phone camera walks down a hallway; door handles slide past in the video, revealing how far the phone moved.

### LiDAR Odometry
**Meaning:** Estimating motion by registering consecutive lidar point clouds.
**Usage:** "LiDAR odometry uses scan matching to estimate pose increments."
**Related:** ICP, Point Cloud, Registration, Scan Matching
**Plain:** Motion is estimated by lining up each new laser distance scan (lidar) with the previous one and measuring how far it had to shift.
**Simple:** A robot's laser scanner sees the same wall outline twice, slightly shifted; the shift tells it how far it drove.

### Wheel Odometry
**Meaning:** Estimating pose from wheel encoder rotations using differential drive kinematics.
**Usage:** "Wheel odometry degrades on slippery floors due to wheel slip."
**Related:** Encoder, Differential Drive, Odometry
**Plain:** A robot estimates its position by counting how much each wheel has turned and using the wheel layout to compute how it moved and turned.
**Simple:** The left wheel turns more than the right, so the robot concludes it curved to the right.

### Dead Reckoning
**Meaning:** Estimating pose by integrating velocity measurements without external corrections.
**Usage:** "Dead reckoning error grows unbounded without loop closures."
**Related:** Odometry, Integration, Drift
**Plain:** Position is estimated by adding up speed and direction readings over time, with no outside reference to correct it. Small errors keep piling up.
**Simple:** A sailor with no landmarks figures 'two hours east at this speed' and marks the boat's guessed spot on the chart.

## SLAM Variants

### EKF SLAM
**Meaning:** Extended Kalman Filter SLAM, maintaining a joint posterior over robot pose and landmarks.
**Usage:** "EKF SLAM struggles with large maps due to quadratic complexity."
**Related:** EKF, Filter, Landmark, FastSLAM
**Plain:** A mapping method where a robot builds a map while locating itself in it. It keeps one combined best guess, with its uncertainty, for the robot's position and every landmark, updating all together with each reading.
**Simple:** A robot keeps one notebook listing its own spot and every lamppost's spot, each with a 'how sure' note, and updates them all together.

### FastSLAM
**Meaning:** A particle filter SLAM that factorizes the posterior into trajectories and per-particle maps.
**Usage:** "FastSLAM scales better than EKF SLAM for large landmark counts."
**Related:** Particle Filter, EKF SLAM, Rao-Blackwellized
**Plain:** A SLAM method that tracks many guesses (particles) of the robot's path. Each guess keeps its own small map, which splits one big estimation problem into simpler pieces.
**Simple:** A hundred imaginary robots each guess a different route and draw their own map; guesses whose maps match the sensors survive.

### Graph SLAM
**Meaning:** SLAM formulated as nonlinear least squares over pose graphs with sparse constraints.
**Usage:** "Graph SLAM uses Gauss-Newton optimization over the pose graph."
**Related:** Pose Graph, Optimization, GTSAM, g2o
**Plain:** SLAM treated as a puzzle: robot positions are linked by motion and revisit constraints, and a solver adjusts all positions together so the constraints disagree as little as possible.
**Simple:** Pins on a corkboard joined by rubber bands; shifting the pins until the bands are least stretched gives the best path.

### ORB-SLAM
**Meaning:** A popular visual SLAM system using ORB features with keyframe-based bundle adjustment.
**Usage:** "ORB-SLAM3 supports monocular, stereo, and RGB-D cameras."
**Related:** Visual SLAM, ORB, Bundle Adjustment, Keyframe
**Plain:** A well-known visual SLAM system that tracks distinctive image points called ORB features and refines the map using selected snapshot frames (keyframes).
**Simple:** A drone camera spots corners of windows and posters, saves a few key snapshots, and builds a room map from them.

### VINS
**Meaning:** Visual-Inertial Navigation System, fusing camera and IMU for state estimation.
**Usage:** "VINS-Mono achieves metric scale through IMU accelerometer data."
**Related:** Visual-Inertial, IMU, Fusion, VIO
**Plain:** A navigation method that combines a camera with a motion sensor (IMU, which measures acceleration and turning) to estimate where a device is and how it moves.
**Simple:** A drone uses its camera to see walls and its tilt sensor to feel each turn, combining both to know where it is.

### Cartographer
**Meaning:** Google's real-time SLAM library for 2D and 3D lidar-based mapping and localization.
**Usage:** "Cartographer runs in real-time on the robot's embedded computer."
**Related:** LiDAR SLAM, Google, Real-time, 2D/3D
**Plain:** Google's real-time library that builds 2D or 3D maps from laser distance scans and tracks a robot's position in them.
**Simple:** A delivery robot rolls through an office and, using this ready-made library, draws the floor map live as it drives.

### LOAM
**Meaning:** Lidar Odometry and Mapping, pioneering real-time lidar SLAM with edge and planar features.
**Usage:** "LOAM separates odometry and mapping threads for real-time performance."
**Related:** LiDAR, Odometry, Feature Extraction
**Plain:** An early real-time laser SLAM method. It picks out sharp edges and flat surfaces from laser scans to estimate motion and build a map.
**Simple:** A robot's laser picks out building corners and flat walls, and uses just those to track movement and sketch the street.

### LiDAR SLAM
**Meaning:** SLAM using lidar sensors for mapping and localization, often with point cloud registration.
**Usage:** "LiDAR SLAM builds accurate 3D maps for warehouse navigation."
**Related:** LiDAR, Point Cloud, ICP, Cartographer
**Plain:** SLAM that uses laser distance sensors (lidar) to build the map and locate the robot, often by lining up successive point scans.
**Simple:** A warehouse robot sweeps a laser around, building a 3D outline of shelves while tracking where it is among them.

### Visual SLAM
**Meaning:** SLAM using camera images to estimate pose and build maps from visual features.
**Usage:** "Visual SLAM tracks sparse features to estimate camera trajectory."
**Related:** Camera, Feature, ORB-SLAM, VIO
**Plain:** SLAM that uses camera images: the robot picks out distinctive visual spots to build a map and work out its position.
**Simple:** A headset camera notices posters and table corners, builds a room map from them, and knows where you're standing.

### Visual-Inertial Odometry (VIO)
**Meaning:** Odometry fusing visual features with IMU measurements for robust pose estimation.
**Usage:** "VIO maintains tracking through brief visual occlusions using IMU propagation."
**Related:** Visual Odometry, IMU, Fusion, Kalman Filter
**Plain:** Motion is estimated by combining what a camera sees with readings from a motion sensor (IMU) that measures acceleration and turning. Each covers moments when the other is unreliable.
**Simple:** Someone briefly covers a drone's camera, but its motion sensor keeps tracking the turns until the view returns.

## Loop Closure and Correction

### Loop Closure
**Meaning:** Detecting when a robot revisits a previously visited place and correcting accumulated drift.
**Usage:** "Loop closure corrects the map distortion accumulated during exploration."
**Related:** Place Recognition, Drift Correction, Pose Graph
**Plain:** A robot recognizes that it has returned to a place it visited before, then uses that match to correct the error built up along the way.
**Simple:** A robot circles a block and sees the same red door again; it snaps its slightly off map back together.

### Place Recognition
**Meaning:** Recognizing previously visited locations from sensor signatures.
**Usage:** "Place recognition uses bag-of-words visual features to detect loop closures."
**Related:** Loop Closure, Feature, Descriptor
**Plain:** A robot recognizes a location it has seen before by comparing current sensor readings with stored ones.
**Simple:** A robot sees the same blue sofa and striped rug it saw earlier and realizes it's back in the living room.

### Drift
**Meaning:** Gradual accumulation of pose estimation error over time, especially in odometry.
**Usage:** "Odometry drift causes the map to warp and loop closures to fail."
**Related:** Odometry, Error Accumulation, Correction
**Plain:** Small errors in estimating position add up over time, so the estimate slowly wanders away from the truth, especially when relying only on motion tracking.
**Simple:** A robot thinks it drove a perfect square, but each corner was slightly off, so it ends up a meter from where it started.

### Bundle Adjustment
**Meaning:** Joint optimization of camera poses and 3D landmark positions to minimize reprojection error.
**Usage:** "Bundle adjustment refines the map and trajectory after feature tracking."
**Related:** Optimization, Visual SLAM, Reprojection Error
**Plain:** Camera positions and 3D point locations are adjusted together so that the points, projected back into each photo, land as close as possible to where they were actually seen.
**Simple:** Photos of a statue from many angles; software nudges both camera spots and statue points until every photo lines up best.

### Feature
**Meaning:** A distinctive point or region in sensor data used for tracking and matching.
**Usage:** "ORB features are binary descriptors robust to rotation and scale."
**Related:** Descriptor, Keypoint, Matching, ORB
**Plain:** A distinctive spot or area in sensor data, such as a sharp corner in an image, that is easy to find again and match across readings.
**Simple:** A robot's camera keeps locking onto the corner of a picture frame because it's easy to spot in every photo.

### Landmark
**Meaning:** A distinctive environmental feature with estimated position in the map.
**Usage:** "EKF SLAM maintains landmark positions in the state vector."
**Related:** Feature, Map, State Estimation
**Plain:** A recognizable object or spot in the surroundings whose position the robot estimates and stores in its map.
**Simple:** A robot notes the red fire hydrant on its map and uses it later to check where it is.

### Keyframe
**Meaning:** A selected reference frame stored for map building and loop closure detection.
**Usage:** "Only keyframes with sufficient parallax are added to the local bundle adjustment."
**Related:** Visual SLAM, Bundle Adjustment, Map
**Plain:** A chosen camera frame that is saved as a reference for building the map and spotting revisited places. Most other frames are not kept.
**Simple:** A drone films a hallway but saves only one snapshot every few steps, using those to draw the map.

### Covariance
**Meaning:** A measure of uncertainty in pose or landmark estimates.
**Usage:** "The pose covariance grows as odometry drifts without corrections."
**Related:** Uncertainty, Kalman Filter, Estimation
**Plain:** A measure of how uncertain an estimate of position or landmark location is, including how errors in different directions relate to each other.
**Simple:** A map shows the robot's spot as a fuzzy oval; the longer it goes without checking landmarks, the bigger the oval grows.

## Sensor Fusion

### Sensor Fusion
**Meaning:** Combining data from multiple sensors to produce a more accurate state estimate than any single sensor.
**Usage:** "Sensor fusion combines wheel odometry, IMU, and lidar for robust localization."
**Related:** Kalman Filter, EKF, UKF, Estimation
**Plain:** Readings from several sensors are combined to give an estimate that is more accurate than any one sensor alone.
**Simple:** A robot blends wheel counts, a tilt sensor and a laser scanner, so a slipping wheel doesn't fool it.

### Extended Kalman Filter (EKF)
**Meaning:** A nonlinear filter that linearizes motion and measurement models around the current estimate.
**Usage:** "The EKF fuses IMU and GPS measurements for pose estimation."
**Related:** Kalman Filter, UKF, Nonlinear, Fusion
**Plain:** A method for estimating a changing state from noisy readings when the motion or measurements follow curved, nonlinear rules. It approximates those rules as straight lines around the current best guess.
**Simple:** A drone guesses its spot, then a fuzzy GPS reading arrives; it nudges the guess, treating its curved flight path as briefly straight.

### Unscented Kalman Filter (UKF)
**Meaning:** A filter that propagates sigma points through the nonlinear model to avoid linearization.
**Usage:** "UKF handles strong nonlinearities better than EKF for orientation estimation."
**Related:** EKF, Sigma Points, Nonlinear, Filter
**Plain:** An estimation method for nonlinear systems that pushes a small set of carefully chosen sample points through the real model, instead of approximating the model with straight lines.
**Simple:** Instead of guessing where one thrown ball lands, you toss five test balls around your guess and watch where they all land.

### Kalman Filter
**Meaning:** An optimal linear estimator that recursively predicts and updates state from noisy measurements. It is optimal only for linear systems with Gaussian noise.
**Usage:** "The Kalman filter smooths encoder noise to produce clean velocity estimates."
**Related:** EKF, UKF, State Estimation, Prediction
**Plain:** A method that repeatedly predicts a state, then corrects it with each new noisy measurement. It gives the best possible estimate only when the system is linear and the noise follows a bell curve.
**Simple:** A speedometer needle jitters; the filter guesses the next speed, checks the reading, and settles on a smooth value in between.

### Prediction Step
**Meaning:** In Kalman filtering, propagating the state estimate forward using the motion model.
**Usage:** "The prediction step integrates IMU data to forecast the next pose."
**Related:** Kalman Filter, Motion Model, Update
**Plain:** In a Kalman filter, the current estimate is moved forward in time using a model of how the system moves, before any new measurement arrives.
**Simple:** A robot rolling forward guesses, 'one second from now I'll be half a meter ahead,' before checking its sensors.

### Update Step
**Meaning:** In Kalman filtering, correcting the prediction using a new sensor measurement.
**Usage:** "The update step incorporates the GPS fix to correct drift."
**Related:** Kalman Filter, Measurement, Correction
**Plain:** In a Kalman filter, the predicted estimate is corrected using a new sensor measurement, weighing how much to trust each.
**Simple:** The robot guessed it was by the door; a new GPS reading says slightly left, so it shifts its guess partway.

### Complementary Filter
**Meaning:** A simple fusion of low-pass and high-pass filtered signals, common for orientation.
**Usage:** "The complementary filter blends gyroscope integration with accelerometer tilt."
**Related:** IMU, Orientation, Filter, Fusion
**Plain:** A simple way to combine two signals: one is trusted for fast changes and the other for slow, steady trends. It is often used to estimate tilt.
**Simple:** A phone blends its quick spin sensor for sudden turns with its gravity sensor for which way is down, keeping the screen steady.

### Particle Filter
**Meaning:** A Monte Carlo filter representing the posterior with a set of weighted samples (particles).
**Usage:** "The particle filter maintains multiple pose hypotheses during global localization."
**Related:** Monte Carlo, FastSLAM, Localization, Sampling
**Plain:** An estimation method that represents possible states with many weighted guesses (particles). Guesses that match measurements gain weight, and poor ones are dropped and replaced.
**Simple:** A hundred dots scattered on a mall map each guess where you are; dots that match what you see survive and multiply.

## Point Cloud Registration

### ICP (Iterative Closest Point)
**Meaning:** An algorithm aligning two point clouds by iteratively finding nearest neighbors and optimizing transform.
**Usage:** "ICP aligns consecutive lidar scans to estimate odometry increments."
**Related:** Registration, Point Cloud, Alignment, NDT
**Plain:** An algorithm that lines up two sets of 3D points by repeatedly pairing each point with its nearest neighbor and then shifting and rotating one set to reduce the gaps.
**Simple:** Two tracings of the same chair are slid and turned repeatedly, matching nearest dots, until they sit right on top of each other.

### NDT (Normal Distributions Transform)
**Meaning:** A registration method modeling point clouds as probability distributions for robust alignment.
**Usage:** "NDT registration is more robust to outliers than ICP for lidar scans."
**Related:** ICP, Registration, Probabilistic, Point Cloud
**Plain:** A way to align point scans by turning one scan into small blobs of likely point positions, then moving the other scan to fit those blobs best. Stray points matter less.
**Simple:** A room's laser scan becomes soft cloud patches; a new scan is slid around until its dots sit in the thickest parts.

### Point Cloud Registration
**Meaning:** Finding the rigid transform aligning two point clouds of the same scene.
**Usage:** "Point cloud registration stitches submaps into a global map."
**Related:** ICP, NDT, Alignment, Transform
**Plain:** Finding the single shift and rotation that lines up two 3D point scans of the same scene, without bending either one.
**Simple:** Two laser scans of a kitchen, taken from different spots, are turned and slid until the fridge outlines overlap.

### Scan Matching
**Meaning:** Aligning sensor scans to estimate relative pose between them.
**Usage:** "2D scan matching corrects odometry drift in corridor environments."
**Related:** ICP, Registration, LiDAR, Alignment
**Plain:** Two sensor scans are lined up to find how far and in which direction the sensor moved between them.
**Simple:** A robot compares two laser outlines of a hallway and sees the second one shifted back, meaning it moved forward.

### Point-to-Point ICP
**Meaning:** ICP variant minimizing Euclidean distance between corresponding points.
**Usage:** "Point-to-point ICP converges quickly but sensitive to initial misalignment."
**Related:** ICP, Distance, Correspondence
**Plain:** A version of ICP that lines up two point sets by shrinking the straight-line distance between each pair of matched points.
**Simple:** Dots from two scans of a box are paired up, and one scan is nudged until each pair sits as close as possible.

### Point-to-Plane ICP
**Meaning:** ICP variant minimizing distance along surface normals for better convergence.
**Usage:** "Point-to-plane ICP handles planar environments like warehouses well."
**Related:** ICP, Normal, Plane, Convergence
**Plain:** A version of ICP that measures the gap from each point to the matching surface, along the direction the surface faces, instead of to a single point. This often lines things up faster.
**Simple:** A scanned dot near a wall only needs to touch the wall's surface, not one exact dot on it, so floors and walls snap together.

### Correspondence
**Meaning:** Pairing of points between two point clouds that represent the same physical point.
**Usage:** "Wrong correspondences in ICP cause divergence during alignment."
**Related:** ICP, Matching, Nearest Neighbor
**Plain:** A pairing between a point in one scan and a point in another scan that both represent the same real spot.
**Simple:** The tip of a lamp shows up in two laser scans; linking those two dots as 'the same tip' is one pairing.

### Submap
**Meaning:** A local map built from a window of scans, later stitched into the global map.
**Usage:** "Cartographer builds submaps from 20 scans then optimizes their poses."
**Related:** Cartographer, Map, Stitching, Pose Graph
**Plain:** A small local map built from a short run of recent scans. Later, many submaps are joined together into the full map.
**Simple:** A robot maps one room at a time as small sketches, then tapes all the room sketches into one building map.

## Mapping Representations

### Occupancy Grid
**Meaning:** A grid where each cell stores the probability of being occupied by an obstacle.
**Usage:** "The occupancy grid is built by raycasting lidar beams."
**Related:** Grid Map, Probability, Navigation, Costmap
**Plain:** A map split into squares, where each square stores how likely it is to contain an obstacle.
**Simple:** A floor plan is drawn on graph paper; each square is shaded darker the more likely a wall or chair fills it.

### OctoMap
**Meaning:** A probabilistic 3D occupancy mapping using octrees for efficient storage.
**Usage:** "OctoMap compresses the 3D voxel grid while preserving occupancy probabilities."
**Related:** Octree, Voxel, 3D Mapping, Occupancy
**Plain:** A 3D map that stores how likely each region of space is to be occupied. It uses a tree that splits space into eighths, so large empty or full areas take little storage.
**Simple:** A drone's 3D map stores an empty sky as one big block but splits the area around a tree into many tiny cubes.

### Voxel Grid
**Meaning:** A 3D grid of volumetric pixels (voxels) representing space occupancy.
**Usage:** "The voxel grid resolution trades accuracy against memory and compute."
**Related:** OctoMap, 3D, Grid, Resolution
**Plain:** Space divided into a 3D grid of small cubes (voxels, like 3D pixels), each marking whether that bit of space is filled.
**Simple:** A room built from tiny building blocks, where each block is either solid furniture or empty air.

### Point Cloud Map
**Meaning:** A map represented as a collection of 3D points from lidar or depth sensors.
**Usage:** "The point cloud map is stored as a PCD file for offline planning."
**Related:** Point Cloud, LiDAR, 3D Map
**Plain:** A map made of many 3D points collected by laser or depth sensors, each point marking a spot on a surface.
**Simple:** A park becomes millions of tiny dots in the air, tracing benches, trees and paths.

### Feature Map
**Meaning:** A map storing sparse landmarks or features rather than dense geometry.
**Usage:** "The feature map uses visual landmarks for localization without dense reconstruction."
**Related:** Landmark, Sparse, Visual SLAM
**Plain:** A map that stores only a sparse set of distinctive landmarks or features, rather than the full shape of everything.
**Simple:** A robot's map lists just a few things, like the clock, a lamp and a doorway, rather than every wall.

### Topological Map
**Meaning:** A graph map representing connectivity between places rather than metric geometry.
**Usage:** "The topological map encodes room connectivity for high-level planning."
**Related:** Graph, Connectivity, Place, Navigation
**Plain:** A map shown as places connected by links, recording which places lead to which, rather than exact distances and shapes.
**Simple:** A subway diagram: stations as dots and lines showing which connect, without true distances.

### Costmap
**Meaning:** A grid where each cell stores traversal cost, used for path planning.
**Usage:** "The costmap inflates obstacles to keep the robot at a safe distance."
**Related:** Occupancy Grid, Planning, Inflation
**Plain:** A grid map where each square holds how costly or risky it is for a robot to cross, which a path planner uses to choose a route.
**Simple:** A robot's floor grid marks squares near furniture as 'expensive,' so its route stays clear of the table legs.

## Localization Modes

### Global Localization
**Meaning:** Determining pose from an unknown starting position without prior.
**Usage:** "Global localization with particle filter converges after sufficient motion."
**Related:** Kidnapped Robot, Particle Filter, AMCL
**Plain:** A robot works out its position in a map when it has no idea where it started.
**Simple:** A robot is switched on somewhere in a mall with no clue where; it looks around and works out it's near the food court.

### Kidnapped Robot Problem
**Meaning:** Localizing after being moved to an unknown pose without notification.
**Usage:** "The kidnapped robot problem requires global search over the pose space."
**Related:** Global Localization, Particle Filter, Recovery
**Plain:** A robot is picked up and placed somewhere else without being told, and must realize its old position is wrong and find its new one.
**Simple:** Someone carries a vacuum robot to another room; it must notice the room looks wrong and figure out where it is now.

### AMCL
**Meaning:** Adaptive Monte Carlo Localization, a particle filter localizer in ROS navigation.
**Usage:** "AMCL subscribes to the map and scan to estimate pose."
**Related:** Particle Filter, Localization, Navigation
**Plain:** Adaptive Monte Carlo Localization: a ready-made localizer in the ROS robot software that uses a particle filter and adjusts how many guesses it keeps as needed.
**Simple:** A robot starts with many dots guessing its spot on the map, and drops to just a few once it's sure.

### Monte Carlo Localization (MCL)
**Meaning:** Localization using a particle filter to represent pose belief.
**Usage:** "MCL maintains thousands of particles and resamples based on scan likelihood."
**Related:** Particle Filter, AMCL, Bayes Filter
**Plain:** A robot finds its position in a map using a particle filter: many guesses of its pose are scored against sensor readings and the best are kept.
**Simple:** Hundreds of imaginary robots spread across a map; only those seeing what the real robot sees stay, gathering at its true spot.

### Relative Localization
**Meaning:** Estimating pose relative to a reference pose or odometry frame.
**Usage:** "Relative localization tracks displacement from the start pose."
**Related:** Odometry, Pose, Relative
**Plain:** A robot's position is estimated relative to some reference, such as its starting point, rather than within a fixed map.
**Simple:** A robot knows it's three meters forward and one to the left of where it started, but not where that is in the house.

### Absolute Localization
**Meaning:** Estimating pose in a global reference frame (map frame).
**Usage:** "Absolute localization provides pose in the map frame for navigation."
**Related:** Map Frame, GPS, Global
**Plain:** A robot's position is estimated within one fixed, shared map frame, so it can be compared with the map's places.
**Simple:** A robot reports, 'I'm in the kitchen, beside the fridge,' using coordinates from the house map.

### Scan-to-Map Matching
**Meaning:** Aligning current sensor scan against the prior map for localization.
**Usage:** "Scan-to-map matching with NDT corrects pose drift to sub-decimeter accuracy."
**Related:** NDT, ICP, Localization, Map
**Plain:** The robot's current sensor scan is lined up against a map built earlier, to work out where the robot is in that map.
**Simple:** A robot's fresh laser outline of shelves is slid over the stored warehouse map until they match, revealing its aisle.

## Calibration and Frames

### Extrinsic Calibration
**Meaning:** Determining the transform between two sensors (e.g., camera to lidar).
**Usage:** "Extrinsic calibration aligns lidar points with camera pixels."
**Related:** Calibration, Transform, Sensor, tf2
**Plain:** Finding the exact relative position and angle between two sensors, such as a camera and a laser scanner, so their readings can be lined up.
**Simple:** A robot measures how its camera sits relative to its laser, so laser dots land exactly on the right pixels.

### Intrinsic Calibration
**Meaning:** Determining internal sensor parameters like camera focal length and distortion.
**Usage:** "Intrinsic calibration undistorts the camera image before feature extraction."
**Related:** Camera Calibration, Lens Distortion, Parameters
**Plain:** Finding a sensor's internal settings, such as how strongly a camera's lens magnifies (focal length) and how it warps the image.
**Simple:** A wide-angle camera bends straight door frames into curves; once its lens warping is measured, the picture can be straightened.

### Camera Calibration
**Meaning:** Estimating camera intrinsics and distortion coefficients from calibration patterns.
**Usage:** "Checkerboard camera calibration yields focal length and distortion model."
**Related:** Intrinsic, Extrinsic, Checkerboard
**Plain:** A camera's internal settings and lens distortion are estimated by photographing a known pattern, such as a checkerboard, from several angles.
**Simple:** You hold a checkerboard in front of a webcam at different tilts so software learns how its lens bends the picture.

### Hand-Eye Calibration
**Meaning:** Determining transform between robot end-effector and camera using motion pairs.
**Usage:** "Hand-eye calibration solves for the camera pose relative to the gripper."
**Related:** Extrinsic, AX=XB, Robot, Camera
**Plain:** Finding the exact position of a camera relative to a robot arm's gripper (or vice versa) by moving the arm and comparing pairs of motions.
**Simple:** A robot arm moves its gripper several ways while its camera watches a pattern, working out where the camera sits on the arm.

### IMU Bias
**Meaning:** Systematic offset in accelerometer and gyroscope measurements.
**Usage:** "IMU bias estimation prevents orientation drift during integration."
**Related:** IMU, Bias, Calibration, Drift
**Plain:** A steady, built-in error in a motion sensor's acceleration and turning readings, so it reports a small amount even when nothing is happening.
**Simple:** A phone lying flat on a table reports it's slowly turning, so a compass arrow on screen creeps around.

### Time Synchronization
**Meaning:** Aligning timestamps from multiple sensors to a common clock.
**Usage:** "Poor time synchronization between camera and lidar corrupts fusion."
**Related:** Timestamp, Clock, Sync, Latency
**Plain:** Timestamps from several sensors are lined up to one shared clock, so readings taken at the same moment can be matched.
**Simple:** A camera and laser on a car must agree on time, or a passing cyclist appears in different places in each.

### RANSAC (random sample consensus)
**Meaning:** A robust model-fitting algorithm that repeatedly fits a model to random minimal subsets of data, counts inliers that agree within a threshold, and keeps the best model. It tolerates large fractions of outliers.
**Usage:** "Fit the floor plane with RANSAC so the boxes in the point cloud don't skew it."
**Related:** outlier rejection, point cloud, feature matching, least squares
**Plain:** A method for finding the pattern that best fits most data points while ignoring the wild ones that don't belong.
**Simple:** Guessing a road's line from random pairs of streetlights and keeping the guess most lights agree with, ignoring a few misplaced ones.

### data association (Hungarian algorithm)
**Meaning:** Deciding which measurement corresponds to which tracked object or map landmark. It is often posed as an assignment problem solved optimally by the Hungarian algorithm, with gating to reject unlikely pairs.
**Usage:** "Bad data association merged two pedestrians into one track."
**Related:** multi-object tracking, Correspondence, Landmark, SLAM front end
**Plain:** Working out which new sensor reading belongs to which object the robot is already tracking.
**Simple:** Like matching each person walking into the room to their name tag on the guest list.

### elevation map (2.5D height map)
**Meaning:** A grid map storing terrain height, and often uncertainty, per cell, built from depth or LiDAR data. Traversability analysis derives slope, roughness and step height from it to decide where a legged or wheeled robot can go.
**Usage:** "The elevation map marks the curb as a step the quadruped can climb."
**Related:** Occupancy Grid, Costmap, legged robot, ground segmentation
**Plain:** A map that records how high the ground is at each spot, so the robot can judge where it can safely walk or drive.
**Simple:** Like a hiking map with height lines that shows which slopes are too steep to climb.

### factor graph (GTSAM)
**Meaning:** A bipartite graph of variables, such as poses and landmarks, and factors, such as measurement and motion constraints, whose joint optimization gives the state estimate. It is the standard formulation for SLAM back ends, implemented in libraries like GTSAM.
**Usage:** "Add the GNSS readings as unary factors in the factor graph."
**Related:** Pose Graph, nonlinear least squares, Graph SLAM, IMU preintegration
**Plain:** A way of writing down everything the robot measured as connections between unknowns, then solving for the most consistent answer.
**Simple:** Like a puzzle where each clue links a few pieces, and you arrange all the pieces so every clue fits best.

### feature detector and descriptor (ORB, SIFT)
**Meaning:** A detector finds distinctive image keypoints such as corners or blobs; a descriptor encodes each keypoint's local appearance as a vector so it can be matched across images. SIFT is a scale-invariant classic; ORB is a fast binary alternative used in real-time SLAM.
**Usage:** "Switch from SIFT to ORB descriptors; we need matching at 30 frames per second."
**Related:** Feature, ORB-SLAM, Visual Odometry, RANSAC
**Plain:** Methods that find distinctive spots in a picture and describe them in a way that lets the same spots be recognized in another picture.
**Simple:** Like noticing a lamppost and a red door in two holiday photos and realizing they show the same street.

### fiducial markers (AprilTag, ArUco)
**Meaning:** Printed square markers with known binary patterns and IDs that cameras can detect robustly and use to compute the marker's full 6D pose. They are used for calibration, docking and ground-truth localization.
**Usage:** "Stick an AprilTag on the dock so the robot can line up within a centimeter."
**Related:** Perspective-n-Point (PnP), Camera Calibration, Hand-Eye Calibration, Landmark
**Plain:** Printed black-and-white squares, like simple QR codes, that a camera can spot and use to tell exactly where it is relative to them.
**Simple:** Like a sticker on a charging station that tells the robot exactly where to park.

### SLAM front end and back end
**Meaning:** The two halves of a SLAM system: the front end turns raw sensor data into constraints through feature extraction, tracking, data association and loop detection, and the back end optimizes the pose graph or factor graph from those constraints.
**Usage:** "The back end is fine; the drift comes from bad matches in the front end."
**Related:** SLAM, factor graph, Loop Closure, data association
**Plain:** A mapping system's two parts: one reads the sensors and spots matches, the other does the math to make the whole map consistent.
**Simple:** Like a detective team: one collects clues on the street, the other assembles them into one consistent story.

### absolute trajectory error and relative pose error (ATE, RPE)
**Meaning:** Standard metrics for evaluating odometry and SLAM against a ground truth trajectory: ATE measures global consistency after aligning the trajectories, while RPE measures local drift over fixed distances or time intervals.
**Usage:** "ATE looks fine after loop closure, but RPE shows the odometry drifts 2 percent."
**Related:** Drift, Odometry, SLAM, Loop Closure
**Plain:** Scores that compare a robot's estimated path to its true path: one checks overall accuracy, the other checks small errors that build up.
**Simple:** Like grading a hiker's GPS trace by checking both the whole route and each short stretch of it.

### HD map (high-definition map)
**Meaning:** A centimeter-accurate map for automated driving containing lane geometry, road markings, signs, traffic lights and semantic rules, used for localization, prediction and planning beyond what onboard sensors can see.
**Usage:** "The HD map knows the right lane ends in 200 meters before any camera can see it."
**Related:** lane detection, Localization, semantic mapping, Operational Design Domain (ODD)
**Plain:** A super-detailed road map for self-driving cars, showing every lane, line and sign to within a few centimeters.
**Simple:** Like a normal road map zoomed in so far it shows each painted arrow on the street.

### homography (planar homography)
**Meaning:** A 3x3 projective transformation mapping points between two images of the same plane, or between two views from a purely rotating camera. It is estimated from four or more point matches, often with RANSAC.
**Usage:** "Compute the homography from the floor tiles to get a top-down view of the workspace."
**Related:** RANSAC, epipolar geometry, camera intrinsic matrix, bird's-eye view (BEV)
**Plain:** A mathematical way to warp one picture of a flat surface so it matches another picture of that same surface taken from a different angle.
**Simple:** Like straightening a tilted photo of a poster so it looks as if taken head-on.

### nonlinear least squares (Ceres, g2o)
**Meaning:** Optimization that minimizes a sum of squared residuals that depend nonlinearly on the parameters, solved iteratively with Gauss-Newton or Levenberg-Marquardt. It powers bundle adjustment and SLAM back ends; Ceres Solver and g2o are common libraries.
**Usage:** "Write the reprojection error as a Ceres cost function and let the solver handle the Jacobians."
**Related:** Bundle Adjustment, factor graph, least-squares problem, Pose Graph
**Plain:** A step-by-step method for tuning many unknown values until a model fits the measured data as closely as possible.
**Simple:** Like adjusting tent ropes one by one until the whole tent stands as evenly as possible.

### multi-object tracking (MOT)
**Meaning:** Following many objects over time by associating each frame's detections with existing tracks, predicting motion with filters such as Kalman filters, and creating or deleting tracks, while keeping each object's identity stable.
**Usage:** "Multi-object tracking keeps each pedestrian's ID through short occlusions."
**Related:** data association, Kalman Filter, 6D object pose estimation, Sensor Fusion
**Plain:** Keeping track of many moving things at once, like people or cars, and knowing which is which from moment to moment.
**Simple:** Like a referee following every player on the field and never mixing up their numbers.

### Perspective-n-Point (PnP)
**Meaning:** Estimating a calibrated camera's 6D pose from n known 3D points and their 2D projections in an image. Solvers such as EPnP are typically wrapped in RANSAC to reject outliers.
**Usage:** "Run PnP with RANSAC on the matched map points to relocalize the camera."
**Related:** camera intrinsic matrix, fiducial markers, RANSAC, relocalization
**Plain:** Working out where a camera is and which way it points, from a few points in the picture whose real 3D positions are known.
**Simple:** Like knowing where you're standing in a city because you can see three landmarks you know.

### relocalization
**Meaning:** Recovering a robot's or camera's pose against an existing map after tracking is lost or at startup, usually through place recognition followed by geometric verification such as PnP or scan matching.
**Usage:** "After the robot is picked up, relocalization finds it again within two seconds."
**Related:** Kidnapped Robot Problem, Place Recognition, Global Localization, Perspective-n-Point (PnP)
**Plain:** When a robot loses track of where it is, it looks around, recognizes the place from its map and works out its position again.
**Simple:** Like waking up in a familiar room and instantly knowing where you are from the furniture.

### epipolar geometry (essential and fundamental matrix)
**Meaning:** The geometric relationship between two views of the same scene: a point in one image must lie on a corresponding epipolar line in the other. The essential matrix encodes it for calibrated cameras, the fundamental matrix for uncalibrated ones.
**Usage:** "Estimate the essential matrix with RANSAC, then decompose it to get the relative pose."
**Related:** Epipole, stereo rectification, homography, Visual Odometry
**Plain:** The geometry linking two photos of the same scene, which narrows where a point in one photo can appear in the other.
**Simple:** Like knowing that something seen by your left eye must appear somewhere along one line for your right eye.

### inverse sensor model (log-odds occupancy update)
**Meaning:** A model that gives the probability each map cell is occupied given a sensor reading, such as cells along a range beam being free and the endpoint occupied. Occupancy grids accumulate these updates as log-odds, turning Bayesian updates into additions.
**Usage:** "Lower the free-space log-odds so one noisy scan doesn't erase the chair."
**Related:** Occupancy Grid, OctoMap, LiDAR, Mapping
**Plain:** A rule for turning each distance reading into a guess about which map squares are empty and which are blocked, built up over many readings.
**Simple:** Like feeling your way through a dark room: each touch makes you more sure which spots are clear and which are walls.

### multi-session SLAM (map merging)
**Meaning:** Combining maps built in separate runs or by multiple robots into one consistent map, by finding overlaps through place recognition and aligning the maps' frames, so later sessions can extend or reuse earlier ones.
**Usage:** "Map merging joined the morning and evening runs once they recognized the same loading bay."
**Related:** SLAM, Place Recognition, Loop Closure, Submap
**Plain:** Joining maps made at different times or by different robots into one big shared map.
**Simple:** Like taping together hand-drawn maps from several friends who each explored part of the same park.

### sliding window estimator (marginalization)
**Meaning:** A state estimator that optimizes only the most recent states, such as the last few keyframes, and marginalizes older states into a prior that summarizes their information, keeping computation bounded for real-time visual-inertial odometry.
**Usage:** "The VIO keeps a sliding window of ten keyframes and marginalizes the oldest one."
**Related:** Visual-Inertial Odometry (VIO), Keyframe, factor graph, IMU preintegration
**Plain:** An estimation method that only works on the latest stretch of data and squeezes older data into a short summary, so it stays fast.
**Simple:** Like remembering today's details but keeping only a one-line summary of last week.

### IMU preintegration
**Meaning:** Combining the many IMU readings between two keyframes into a single relative motion constraint that can be re-linearized cheaply when bias estimates change, making IMU data efficient to use in optimization-based visual-inertial odometry.
**Usage:** "With IMU preintegration we add one factor per keyframe instead of hundreds of raw readings."
**Related:** IMU (Inertial Measurement Unit), Visual-Inertial Odometry (VIO), factor graph, IMU Bias
**Plain:** Bundling hundreds of quick motion-sensor readings between two snapshots into one summary of how the robot moved.
**Simple:** Like summarizing a day of step counts as one total distance, instead of listing every single step.

### semantic mapping
**Meaning:** Building maps that attach object or class labels, such as door, chair or road, to geometry, using object detection or segmentation, so robots can reason about and navigate to things by meaning.
**Usage:** "Semantic mapping lets us send the robot to the nearest charging station instead of to coordinates."
**Related:** Mapping, Occupancy Grid, HD map, Landmark
**Plain:** A map that labels what things are, like doors, chairs or shelves, not just where there are obstacles.
**Simple:** Like a floor plan that says kitchen and sofa, not just walls and lines.

### TSDF / ESDF (truncated signed distance field, Euclidean signed distance field)
**Meaning:** Voxel maps storing, per cell, the signed distance to the nearest surface. A TSDF keeps distances only in a narrow band around surfaces and fuses depth scans for 3D reconstruction; an ESDF stores full Euclidean distances, giving planners fast clearance and gradient lookups.
**Usage:** "Fuse the depth frames into a TSDF for the mesh, then build an ESDF so the planner can query clearance."
**Related:** Signed Distance Field (SDF), Voxel Grid, Occupancy Grid, marching cubes (isosurface extraction)
**Plain:** A 3D map split into small cubes, where each cube remembers how far it is from the nearest wall or object, and on which side.
**Simple:** Like a room where every floor tile has a sticker saying how many steps away the nearest wall is.

### teach and repeat (visual teach and repeat)
**Meaning:** A navigation method in which a robot is driven along a route once and then follows it by itself by comparing current sensor data with the recording. No globally accurate map is needed, but it stays on taught routes.
**Usage:** "The farm robot only runs the same rows, teach and repeat is plenty."
**Related:** Localization, Place Recognition, Teleoperation, autonomous docking
**Plain:** You show the robot a route once, and afterwards it drives it alone.
**Simple:** Walking a child to school once, and the next day they lead the way.

### navigation map (robot map)
**Meaning:** A stored representation of the surroundings that a robot uses to localize and plan, such as an occupancy grid, point cloud or graph of places, often with added keep-out zones and named destinations.
**Usage:** "The navigation map still shows the old wall, remap that section."
**Related:** occupancy grid, costmap, SLAM, topological map
**Plain:** The robot's own stored drawing of a place, showing where it can and cannot go.
**Simple:** Like a floor plan on which you mark walls, no-entry rooms and where the kitchen is.

### map resolution
**Meaning:** The size of one grid cell in the real world, usually in meters per cell. Finer cells show narrow gaps and details better but cost more memory and planning time.
**Usage:** "At that map resolution the chair legs disappear."
**Related:** occupancy grid, navigation map (robot map), costmap, map saving (pgm and yaml)
**Plain:** How big each little square of the robot's map is in real life. Smaller squares mean more detail.
**Simple:** A picture made of tiny tiles shows a face; made of large tiles it shows only blobs.

### map saving (pgm and yaml)
**Meaning:** Storing a finished 2D grid map as an image file, often PGM, plus a YAML file giving resolution, origin and thresholds for occupied and free cells. In ROS 2, Nav2's map_saver tool writes both.
**Usage:** "Save the map before you stop SLAM, or the whole drive is gone."
**Related:** occupancy grid, map resolution, mapping run, navigation map (robot map)
**Plain:** Writing the map to a picture file and a small note describing its scale, so the robot can use it again.
**Simple:** Keeping a sketch of your garden together with a note saying how long each square is.

### initial pose (2D Pose Estimate)
**Meaning:** A rough starting position and heading given to localization so it can lock onto the map, often clicked in RViz with the 2D Pose Estimate tool. A badly wrong one can leave the robot mislocalized.
**Usage:** "Set the initial pose in RViz, the scan doesn't line up with the walls yet."
**Related:** AMCL, localization, RViz, localization lost (lost robot)
**Plain:** Telling the robot roughly where it is standing and which way it faces when it starts.
**Simple:** Before using a paper map you point and say: we are about here, facing the church.

### localization lost (lost robot)
**Meaning:** The state where the robot's estimated position no longer matches reality, after being moved by hand, slipping, or entering a changed or featureless area. It should notice this, stop and relocalize or ask for help.
**Usage:** "Someone carried the robot to another aisle and now localization is lost."
**Related:** kidnapped robot problem, relocalization, particle filter, initial pose (2D Pose Estimate)
**Plain:** The robot is wrong about where it is, so its route no longer makes sense.
**Simple:** You nod off on the bus and wake up unsure which stop you're at.

### feature matching
**Meaning:** Pairing keypoints from different images or scans that show the same physical spot, by comparing their descriptors. The matches are used to estimate camera motion or relocalize, after wrong pairs are filtered out.
**Usage:** "Feature matching pairs the wrong windows because the facade repeats."
**Related:** keypoint, descriptor, outlier rejection, RANSAC
**Plain:** Finding the same details in two pictures, to work out how the camera moved between them.
**Simple:** Spotting the same chimney in two holiday photos taken from different places.

### outlier rejection
**Meaning:** Detecting and discarding measurements or matches that cannot fit with the rest, so a few bad values do not distort the estimate. Common tools are RANSAC, gating on the expected error and robust cost functions.
**Usage:** "Add outlier rejection, one bad GPS jump throws the whole filter off."
**Related:** RANSAC, innovation (residual), feature matching, robust loss function
**Plain:** Throwing out readings that are clearly wrong before they mislead the robot.
**Simple:** If nine friends say the party is Saturday and one says a date in another year, you ignore that one.

### motion model
**Meaning:** A mathematical prediction of how the robot's pose changes from commands or odometry, including how uncertain that change is. Filters use it to predict where the robot is before checking sensor measurements.
**Usage:** "The motion model assumes no sideways movement, which is wrong for our omni base."
**Related:** sensor model (measurement model), odometry, Bayes filter, particle filter
**Plain:** A rule for guessing where the robot should be now, given how it was told to move.
**Simple:** Walking ten steps forward in the dark, you guess you are about ten steps ahead, not exactly.

### Gaussian noise (normal distribution)
**Meaning:** Random error following a bell-shaped distribution, described by a mean and a spread. Kalman filters assume it for motion and sensor noise, and large one-sided errors that break the assumption need separate handling.
**Usage:** "The range errors aren't Gaussian noise near glass, so the filter gets overconfident."
**Related:** covariance matrix, Kalman filter, sensor model (measurement model), outlier rejection
**Plain:** Small random errors, where being slightly off is common and being far off is rare.
**Simple:** Throwing darts at the center: most land close, a few stray farther out, evenly around.

### uncertainty (pose uncertainty)
**Meaning:** How unsure the robot is about its position and heading, usually expressed as a covariance matrix or a cloud of particles. It grows while driving on odometry alone and shrinks with informative measurements.
**Usage:** "Slow down when pose uncertainty grows, don't squeeze through the door blind."
**Related:** covariance matrix, particle filter, Kalman gain, localization
**Plain:** The robot keeps track of how much it might be wrong about where it is.
**Simple:** On a weather-beaten trail you say you're somewhere around here and draw a circle, not a dot.

### innovation (residual)
**Meaning:** The difference between what a sensor actually measured and what the filter predicted it would measure. It drives the state correction, and unusually large values point to bad data or a wrong model.
**Usage:** "Plot the innovation, if it stays on one side you have an unmodeled bias."
**Related:** Kalman gain, Kalman filter, outlier rejection, sensor model (measurement model)
**Plain:** The surprise: how far the new reading is from what the robot expected.
**Simple:** You expect the last step of the stairs, and your foot meets the floor earlier. That gap is the surprise.

### Kalman gain
**Meaning:** The weight a Kalman filter gives a new measurement compared with its own prediction. It is computed from their uncertainties: a precise sensor or an unsure prediction gives a high gain, a noisy sensor a low one.
**Usage:** "The Kalman gain is near zero, so the filter basically ignores GPS."
**Related:** Kalman filter, innovation (residual), covariance matrix, sensor fusion
**Plain:** A number saying how much the robot should believe a new reading over what it already thought.
**Simple:** You trust a clear road sign more than your memory, but a faded, unreadable one hardly at all.

### Bayes filter
**Meaning:** The general recursive method of keeping a probability over the robot's state: predict using a motion model, then correct using a sensor measurement. Kalman and particle filters are practical forms of it.
**Usage:** "It's all a Bayes filter underneath, only the way we store the belief differs."
**Related:** Kalman filter, particle filter, motion model, sensor model (measurement model)
**Plain:** Make a guess about where you are, look around, then adjust the guess, over and over.
**Simple:** Searching for your keys, you start with likely spots and change your odds after checking each one.

### error-state Kalman filter (ESKF)
**Meaning:** A Kalman filter that propagates a full nominal state, usually from IMU readings, and estimates only the small error around it, which is then folded back in. Small errors are nearly linear and easier to handle, including rotations.
**Usage:** "We use an error-state filter so the quaternion update stays well behaved."
**Related:** extended Kalman filter (EKF), quaternion, inertial measurement unit (IMU), sensor fusion
**Plain:** Instead of re-estimating everything, the filter keeps a running answer and estimates only how wrong it is.
**Simple:** You keep your planned budget and track only the small differences from it, then adjust the plan.

### particle depletion (resampling)
**Meaning:** In a particle filter, repeated resampling can copy a few likely guesses and lose all others, so the filter cannot recover if those are wrong. Resampling only when needed and injecting random particles help.
**Usage:** "Particle depletion killed every guess in the right aisle before the robot saw anything unique."
**Related:** particle filter, AMCL, localization lost (lost robot), perceptual aliasing
**Plain:** The robot drops too many of its possible guesses and becomes sure of one that may be wrong.
**Simple:** A class that only copies the most popular answer soon has nobody left suggesting the right one.

### wheel slip error
**Meaning:** Odometry error that arises when wheels turn without moving the robot as expected, on wet, dusty or uneven floors or during hard starts and turns. Encoders cannot see it, so other sensors must correct it.
**Usage:** "The map smears at the loading dock from wheel slip on the wet floor."
**Related:** wheel odometry, sensor fusion, inertial measurement unit (IMU), acceleration
**Plain:** The wheels spin or slide, so the robot believes it traveled a different distance than it really did.
**Simple:** On ice your legs make walking movements while you stay almost in place.

### degenerate environment (long corridor problem)
**Meaning:** Surroundings with too little geometric variation to fix every direction of motion, such as a long smooth corridor, tunnel or open field. Scan matching then slides along the unconstrained axis without noticing.
**Usage:** "In the tunnel the lidar can't tell how far we've gone, it's a degenerate environment."
**Related:** scan matching, sensor fusion, wheel odometry, perceptual aliasing
**Plain:** A place so plain and uniform that the sensors can't tell how far the robot has moved along it.
**Simple:** In an endless hallway with bare walls, every step looks just like the one before.

### perceptual aliasing
**Meaning:** Different places producing nearly the same sensor data, such as identical aisles or office floors. It can fool localization and create false loop closures that badly distort a map.
**Usage:** "Perceptual aliasing made SLAM glue two aisles into one."
**Related:** loop closure, place recognition, outlier rejection, fiducial marker
**Plain:** Two places look alike to the robot, so it mistakes one for the other.
**Simple:** In a hotel where every floor looks the same, you try your key on the wrong door.

### bag of words (DBoW)
**Meaning:** A method that describes an image by which visual words, clusters of local feature descriptors, it contains. SLAM systems use libraries such as DBoW2 to find similar earlier images quickly as loop closure candidates.
**Usage:** "The bag of words proposes candidates, geometry checks decide whether the loop is real."
**Related:** loop closure, place recognition, keypoint, feature matching
**Plain:** A quick way to find a picture the robot has seen before, by counting which typical details appear in it.
**Simple:** You recognize a recipe by its ingredient list before reading any of the steps.

### scale ambiguity
**Meaning:** A single moving camera can recover the shape of a scene and its own path only up to an unknown scale factor. Stereo, depth, IMU data or an object of known size supply real distances.
**Usage:** "Monocular SLAM gives us the shape, but scale ambiguity means the meters are made up."
**Related:** monocular camera, stereo camera, visual-inertial odometry, visual odometry
**Plain:** With one camera the robot can't tell whether it sees a small thing nearby or a big thing far away.
**Simple:** In a photo, a toy car close to the lens can look the same size as a real one down the street.

### mapping run
**Meaning:** A dedicated drive, often by teleoperation, during which the robot records data to build a new map. Covering all areas slowly and returning to known spots lets loop closure correct accumulated error.
**Usage:** "Do the mapping run at night, when no forklifts are moving around."
**Related:** SLAM, loop closure, navigation map (robot map), map saving (pgm and yaml)
**Plain:** A first tour of a place so the robot can draw its map before working there.
**Simple:** Walking through a new school to learn where every room is before the first class.

### lifelong mapping
**Meaning:** Keeping a map up to date over months of operation as furniture, stock and walls change, by adding new observations and forgetting outdated ones without corrupting the stable structure.
**Usage:** "The warehouse changes daily, so a one-off map won't do, we need lifelong mapping."
**Related:** SLAM, dynamic objects in SLAM, pose graph, navigation map (robot map)
**Plain:** The robot keeps correcting its map as the place changes instead of trusting the first version forever.
**Simple:** Updating your mental picture of your town whenever a shop closes or a new one opens.

### dynamic objects in SLAM
**Meaning:** People, vehicles and other moving things that break the assumption of a static world. They can corrupt motion estimates and leave ghost obstacles in maps, so SLAM detects and excludes them.
**Usage:** "Filter out dynamic objects, or the map keeps a smear where people walked."
**Related:** SLAM, outlier rejection, semantic segmentation, lifelong mapping
**Plain:** Moving things can confuse a robot that is drawing a map, because it expects the world to hold still.
**Simple:** Drawing a street, you leave out the passing bus; it won't be there tomorrow.

### RTAB-Map
**Meaning:** Real-Time Appearance-Based Mapping, an open-source SLAM library with ROS support that works with depth, stereo and lidar sensors. It uses visual loop closure detection and memory management to handle large areas.
**Usage:** "RTAB-Map with the depth camera gives us a 3D map and a 2D grid for navigation."
**Related:** SLAM, loop closure, RGB-D camera, occupancy grid
**Plain:** A free software package that lets a robot build a map and recognize places it has already visited.
**Simple:** Like an explorer who sketches the rooms and says: I've seen this painting before, so I'm back here.

### FAST-LIO (lidar-inertial odometry)
**Meaning:** An open-source lidar-inertial odometry method that fuses lidar points with IMU data in an iterated Kalman filter, built to run efficiently on board. It estimates motion and builds a local point map.
**Usage:** "FAST-LIO keeps up on the drone even during quick turns."
**Related:** lidar-inertial odometry, inertial measurement unit (IMU), point cloud, error-state Kalman filter (ESKF)
**Plain:** A fast program that tracks how a robot moves by combining its laser scanner with its motion sensor.
**Simple:** You feel yourself turn and also see the walls shift, and together you know where you went.

### KISS-ICP
**Meaning:** An open-source lidar odometry method that shows a simple point-to-point ICP pipeline, with a motion guess and adaptive thresholds, works well on many platforms with little tuning. It is odometry, without loop closure.
**Usage:** "Try KISS-ICP as a baseline before we tune anything fancier."
**Related:** iterative closest point (ICP), lidar odometry, scan matching, point cloud
**Plain:** A deliberately simple tool that works out a robot's movement by lining up one laser scan with the previous ones. ICP means iterative closest point.
**Simple:** Sliding one tracing over another until the lines match shows how far you shifted.

### ground truth trajectory
**Meaning:** A trusted record of where the robot actually was over time, from motion capture, surveying instruments or high-grade satellite positioning, against which an estimated path is compared.
**Usage:** "Without a ground truth trajectory we only know the map looks nice, not that it's right."
**Related:** absolute trajectory error (ATE), motion capture, ground truth, SLAM
**Plain:** The true path the robot took, measured by a much better method, used to check the robot's own estimate.
**Simple:** A referee's video replay that shows where the runner really went, next to where the runner thinks they did.
