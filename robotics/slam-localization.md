# SLAM and Localization

## Core Concepts

### SLAM
**Meaning:** Simultaneous Localization and Mapping, estimating robot pose while building a map of the environment.
**Usage:** "The SLAM algorithm builds the map while tracking the robot's pose."
**Related:** Localization, Mapping, Odometry, Pose Graph

### Localization
**Meaning:** Estimating the robot's pose within a known map.
**Usage:** "Global localization finds the robot's pose from an unknown starting position."
**Related:** Mapping, SLAM, Pose Estimation, Map

### Mapping
**Meaning:** Building a representation of the environment from sensor data.
**Usage:** "Occupancy grid mapping marks cells as free, occupied, or unknown."
**Related:** SLAM, Occupancy Grid, Map Building

### Pose Graph
**Meaning:** A graph where nodes are robot poses and edges are relative motion constraints from odometry or loop closures.
**Usage:** "Pose graph optimization distributes loop closure error across past poses."
**Related:** Graph, Optimization, Loop Closure, Constraint

### Odometry
**Meaning:** Estimating pose change from proprioceptive sensors like wheel encoders or IMU integration.
**Usage:** "Wheel odometry drifts over time and needs correction from lidar scans."
**Related:** Encoder, Integration, Drift, Dead Reckoning

### Visual Odometry
**Meaning:** Estimating camera motion by tracking features across consecutive images.
**Usage:** "Visual odometry provides pose increments but suffers scale ambiguity with monocular cameras."
**Related:** Odometry, Feature Tracking, Camera, VO

### LiDAR Odometry
**Meaning:** Estimating motion by registering consecutive lidar point clouds.
**Usage:** "LiDAR odometry uses scan matching to estimate pose increments."
**Related:** ICP, Point Cloud, Registration, Scan Matching

### Wheel Odometry
**Meaning:** Estimating pose from wheel encoder rotations using differential drive kinematics.
**Usage:** "Wheel odometry degrades on slippery floors due to wheel slip."
**Related:** Encoder, Differential Drive, Odometry

### Dead Reckoning
**Meaning:** Estimating pose by integrating velocity measurements without external corrections.
**Usage:** "Dead reckoning error grows unbounded without loop closures."
**Related:** Odometry, Integration, Drift

## SLAM Variants

### EKF SLAM
**Meaning:** Extended Kalman Filter SLAM, maintaining a joint posterior over robot pose and landmarks.
**Usage:** "EKF SLAM struggles with large maps due to quadratic complexity."
**Related:** EKF, Filter, Landmark, FastSLAM

### FastSLAM
**Meaning:** A particle filter SLAM that factorizes the posterior into trajectories and per-particle maps.
**Usage:** "FastSLAM scales better than EKF SLAM for large landmark counts."
**Related:** Particle Filter, EKF SLAM, Rao-Blackwellized

### Graph SLAM
**Meaning:** SLAM formulated as nonlinear least squares over pose graphs with sparse constraints.
**Usage:** "Graph SLAM uses Gauss-Newton optimization over the pose graph."
**Related:** Pose Graph, Optimization, GTSAM, g2o

### ORB-SLAM
**Meaning:** A popular visual SLAM system using ORB features with keyframe-based bundle adjustment.
**Usage:** "ORB-SLAM3 supports monocular, stereo, and RGB-D cameras."
**Related:** Visual SLAM, ORB, Bundle Adjustment, Keyframe

### VINS
**Meaning:** Visual-Inertial Navigation System, fusing camera and IMU for state estimation.
**Usage:** "VINS-Mono achieves metric scale through IMU accelerometer data."
**Related:** Visual-Inertial, IMU, Fusion, VIO

### Cartographer
**Meaning:** Google's real-time SLAM library for 2D and 3D lidar-based mapping and localization.
**Usage:** "Cartographer runs in real-time on the robot's embedded computer."
**Related:** LiDAR SLAM, Google, Real-time, 2D/3D

### LOAM
**Meaning:** Lidar Odometry and Mapping, pioneering real-time lidar SLAM with edge and planar features.
**Usage:** "LOAM separates odometry and mapping threads for real-time performance."
**Related:** LiDAR, Odometry, Feature Extraction

### LiDAR SLAM
**Meaning:** SLAM using lidar sensors for mapping and localization, often with point cloud registration.
**Usage:** "LiDAR SLAM builds accurate 3D maps for warehouse navigation."
**Related:** LiDAR, Point Cloud, ICP, Cartographer

### Visual SLAM
**Meaning:** SLAM using camera images to estimate pose and build maps from visual features.
**Usage:** "Visual SLAM tracks sparse features to estimate camera trajectory."
**Related:** Camera, Feature, ORB-SLAM, VIO

### Visual-Inertial Odometry (VIO)
**Meaning:** Odometry fusing visual features with IMU measurements for robust pose estimation.
**Usage:** "VIO maintains tracking through brief visual occlusions using IMU propagation."
**Related:** Visual Odometry, IMU, Fusion, Kalman Filter

## Loop Closure and Correction

### Loop Closure
**Meaning:** Detecting when a robot revisits a previously visited place and correcting accumulated drift.
**Usage:** "Loop closure corrects the map distortion accumulated during exploration."
**Related:** Place Recognition, Drift Correction, Pose Graph

### Place Recognition
**Meaning:** Recognizing previously visited locations from sensor signatures.
**Usage:** "Place recognition uses bag-of-words visual features to detect loop closures."
**Related:** Loop Closure, Feature, Descriptor

### Drift
**Meaning:** Gradual accumulation of pose estimation error over time, especially in odometry.
**Usage:** "Odometry drift causes the map to warp and loop closures to fail."
**Related:** Odometry, Error Accumulation, Correction

### Bundle Adjustment
**Meaning:** Joint optimization of camera poses and 3D landmark positions to minimize reprojection error.
**Usage:** "Bundle adjustment refines the map and trajectory after feature tracking."
**Related:** Optimization, Visual SLAM, Reprojection Error

### Feature
**Meaning:** A distinctive point or region in sensor data used for tracking and matching.
**Usage:** "ORB features are binary descriptors robust to rotation and scale."
**Related:** Descriptor, Keypoint, Matching, ORB

### Landmark
**Meaning:** A distinctive environmental feature with estimated position in the map.
**Usage:** "EKF SLAM maintains landmark positions in the state vector."
**Related:** Feature, Map, State Estimation

### Keyframe
**Meaning:** A selected reference frame stored for map building and loop closure detection.
**Usage:** "Only keyframes with sufficient parallax are added to the local bundle adjustment."
**Related:** Visual SLAM, Bundle Adjustment, Map

### Covariance
**Meaning:** A measure of uncertainty in pose or landmark estimates.
**Usage:** "The pose covariance grows as odometry drifts without corrections."
**Related:** Uncertainty, Kalman Filter, Estimation

## Sensor Fusion

### Sensor Fusion
**Meaning:** Combining data from multiple sensors to produce a more accurate state estimate than any single sensor.
**Usage:** "Sensor fusion combines wheel odometry, IMU, and lidar for robust localization."
**Related:** Kalman Filter, EKF, UKF, Estimation

### Extended Kalman Filter (EKF)
**Meaning:** A nonlinear filter that linearizes motion and measurement models around the current estimate.
**Usage:** "The EKF fuses IMU and GPS measurements for pose estimation."
**Related:** Kalman Filter, UKF, Nonlinear, Fusion

### Unscented Kalman Filter (UKF)
**Meaning:** A filter that propagates sigma points through the nonlinear model to avoid linearization.
**Usage:** "UKF handles strong nonlinearities better than EKF for orientation estimation."
**Related:** EKF, Sigma Points, Nonlinear, Filter

### Kalman Filter
**Meaning:** An optimal linear estimator that recursively predicts and updates state from noisy measurements.
**Usage:** "The Kalman filter smooths encoder noise to produce clean velocity estimates."
**Related:** EKF, UKF, State Estimation, Prediction

### Prediction Step
**Meaning:** In Kalman filtering, propagating the state estimate forward using the motion model.
**Usage:** "The prediction step integrates IMU data to forecast the next pose."
**Related:** Kalman Filter, Motion Model, Update

### Update Step
**Meaning:** In Kalman filtering, correcting the prediction using a new sensor measurement.
**Usage:** "The update step incorporates the GPS fix to correct drift."
**Related:** Kalman Filter, Measurement, Correction

### State Estimation
**Meaning:** Estimating the internal state (pose, velocity, biases) from sensor measurements.
**Usage:** "State estimation runs at 100 Hz fusing IMU and wheel encoders."
**Related:** Kalman Filter, Fusion, Pose, Velocity

### Complementary Filter
**Meaning:** A simple fusion of low-pass and high-pass filtered signals, common for orientation.
**Usage:** "The complementary filter blends gyroscope integration with accelerometer tilt."
**Related:** IMU, Orientation, Filter, Fusion

### Particle Filter
**Meaning:** A Monte Carlo filter representing the posterior with a set of weighted samples (particles).
**Usage:** "The particle filter maintains multiple pose hypotheses during global localization."
**Related:** Monte Carlo, FastSLAM, Localization, Sampling

## Point Cloud Registration

### ICP (Iterative Closest Point)
**Meaning:** An algorithm aligning two point clouds by iteratively finding nearest neighbors and optimizing transform.
**Usage:** "ICP aligns consecutive lidar scans to estimate odometry increments."
**Related:** Registration, Point Cloud, Alignment, NDT

### NDT (Normal Distributions Transform)
**Meaning:** A registration method modeling point clouds as probability distributions for robust alignment.
**Usage:** "NDT registration is more robust to outliers than ICP for lidar scans."
**Related:** ICP, Registration, Probabilistic, Point Cloud

### Point Cloud Registration
**Meaning:** Finding the rigid transform aligning two point clouds of the same scene.
**Usage:** "Point cloud registration stitches submaps into a global map."
**Related:** ICP, NDT, Alignment, Transform

### Scan Matching
**Meaning:** Aligning sensor scans to estimate relative pose between them.
**Usage:** "2D scan matching corrects odometry drift in corridor environments."
**Related:** ICP, Registration, LiDAR, Alignment

### Point-to-Point ICP
**Meaning:** ICP variant minimizing Euclidean distance between corresponding points.
**Usage:** "Point-to-point ICP converges quickly but sensitive to initial misalignment."
**Related:** ICP, Distance, Correspondence

### Point-to-Plane ICP
**Meaning:** ICP variant minimizing distance along surface normals for better convergence.
**Usage:** "Point-to-plane ICP handles planar environments like warehouses well."
**Related:** ICP, Normal, Plane, Convergence

### Correspondence
**Meaning:** Pairing of points between two point clouds that represent the same physical point.
**Usage:** "Wrong correspondences in ICP cause divergence during alignment."
**Related:** ICP, Matching, Nearest Neighbor

### Submap
**Meaning:** A local map built from a window of scans, later stitched into the global map.
**Usage:** "Cartographer builds submaps from 20 scans then optimizes their poses."
**Related:** Cartographer, Map, Stitching, Pose Graph

## Mapping Representations

### Occupancy Grid
**Meaning:** A grid where each cell stores the probability of being occupied by an obstacle.
**Usage:** "The occupancy grid is built by raycasting lidar beams."
**Related:** Grid Map, Probability, Navigation, Costmap

### OctoMap
**Meaning:** A probabilistic 3D occupancy mapping using octrees for efficient storage.
**Usage:** "OctoMap compresses the 3D voxel grid while preserving occupancy probabilities."
**Related:** Octree, Voxel, 3D Mapping, Occupancy

### Voxel Grid
**Meaning:** A 3D grid of volumetric pixels (voxels) representing space occupancy.
**Usage:** "The voxel grid resolution trades accuracy against memory and compute."
**Related:** OctoMap, 3D, Grid, Resolution

### Point Cloud Map
**Meaning:** A map represented as a collection of 3D points from lidar or depth sensors.
**Usage:** "The point cloud map is stored as a PCD file for offline planning."
**Related:** Point Cloud, LiDAR, 3D Map

### Feature Map
**Meaning:** A map storing sparse landmarks or features rather than dense geometry.
**Usage:** "The feature map uses visual landmarks for localization without dense reconstruction."
**Related:** Landmark, Sparse, Visual SLAM

### Topological Map
**Meaning:** A graph map representing connectivity between places rather than metric geometry.
**Usage:** "The topological map encodes room connectivity for high-level planning."
**Related:** Graph, Connectivity, Place, Navigation

### Costmap
**Meaning:** A grid where each cell stores traversal cost, used for path planning.
**Usage:** "The costmap inflates obstacles to keep the robot at a safe distance."
**Related:** Occupancy Grid, Planning, Inflation

## Localization Modes

### Global Localization
**Meaning:** Determining pose from an unknown starting position without prior.
**Usage:** "Global localization with particle filter converges after sufficient motion."
**Related:** Kidnapped Robot, Particle Filter, AMCL

### Kidnapped Robot Problem
**Meaning:** Localizing after being moved to an unknown pose without notification.
**Usage:** "The kidnapped robot problem requires global search over the pose space."
**Related:** Global Localization, Particle Filter, Recovery

### AMCL
**Meaning:** Adaptive Monte Carlo Localization, a particle filter localizer in ROS navigation.
**Usage:** "AMCL subscribes to the map and scan to estimate pose."
**Related:** Particle Filter, Localization, Navigation

### Monte Carlo Localization (MCL)
**Meaning:** Localization using a particle filter to represent pose belief.
**Usage:** "MCL maintains thousands of particles and resamples based on scan likelihood."
**Related:** Particle Filter, AMCL, Bayes Filter

### Relative Localization
**Meaning:** Estimating pose relative to a reference pose or odometry frame.
**Usage:** "Relative localization tracks displacement from the start pose."
**Related:** Odometry, Pose, Relative

### Absolute Localization
**Meaning:** Estimating pose in a global reference frame (map frame).
**Usage:** "Absolute localization provides pose in the map frame for navigation."
**Related:** Map Frame, GPS, Global

### Scan-to-Map Matching
**Meaning:** Aligning current sensor scan against the prior map for localization.
**Usage:** "Scan-to-map matching with NDT corrects pose drift to sub-decimeter accuracy."
**Related:** NDT, ICP, Localization, Map

## Calibration and Frames

### Extrinsic Calibration
**Meaning:** Determining the transform between two sensors (e.g., camera to lidar).
**Usage:** "Extrinsic calibration aligns lidar points with camera pixels."
**Related:** Calibration, Transform, Sensor, tf2

### Intrinsic Calibration
**Meaning:** Determining internal sensor parameters like camera focal length and distortion.
**Usage:** "Intrinsic calibration undistorts the camera image before feature extraction."
**Related:** Camera Calibration, Lens Distortion, Parameters

### Camera Calibration
**Meaning:** Estimating camera intrinsics and distortion coefficients from calibration patterns.
**Usage:** "Checkerboard camera calibration yields focal length and distortion model."
**Related:** Intrinsic, Extrinsic, Checkerboard

### Hand-Eye Calibration
**Meaning:** Determining transform between robot end-effector and camera using motion pairs.
**Usage:** "Hand-eye calibration solves for the camera pose relative to the gripper."
**Related:** Extrinsic, AX=XB, Robot, Camera

### IMU Bias
**Meaning:** Systematic offset in accelerometer and gyroscope measurements.
**Usage:** "IMU bias estimation prevents orientation drift during integration."
**Related:** IMU, Bias, Calibration, Drift

### Time Synchronization
**Meaning:** Aligning timestamps from multiple sensors to a common clock.
**Usage:** "Poor time synchronization between camera and lidar corrupts fusion."
**Related:** Timestamp, Clock, Sync, Latency
