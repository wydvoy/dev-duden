# Sensors and Actuators

## LiDAR and Ranging

### LiDAR
**Meaning:** Light Detection and Ranging sensor measuring distance by timing laser pulse return.
**Usage:** "The spinning LiDAR publishes 360 degree scans at 10 Hz."
**Related:** Laser Scanner, Point Cloud, Range, Time of Flight

### Time of Flight (ToF)
**Meaning:** Ranging principle measuring distance from light pulse travel time.
**Usage:** "Direct time of flight gives centimeter accuracy on the depth camera."
**Related:** LiDAR, Distance, Pulse, Phase Shift

### 2D LiDAR
**Meaning:** A planar laser scanner producing a 2D polar scan of range vs angle.
**Usage:** "2D LiDAR suffices for warehouse navigation on flat floors."
**Related:** LaserScan, Planar, Scan

### 3D LiDAR
**Meaning:** A multi-beam lidar producing dense 3D point clouds over a field of view.
**Usage:** "3D LiDAR detects overhead obstacles invisible to a 2D scanner."
**Related:** Point Cloud, Multi-beam, Velodyne, Ouster

### Solid-State LiDAR
**Meaning:** A lidar with no moving parts, using MEMS or optical phased arrays to steer beams.
**Usage:** "Solid-state LiDAR improves reliability by eliminating the spinning motor."
**Related:** MEMS, Flash LiDAR, No Moving Parts

### Mechanical LiDAR
**Meaning:** A lidar with rotating mirrors/motors scanning beams in patterns.
**Usage:** "Mechanical LiDAR's spinning assembly is a wear item."
**Related:** Spinning, Rotor, Wear

### Flash LiDAR
**Meaning:** A lidar illuminating the whole scene at once and imaging return time per pixel.
**Usage:** "Flash LiDAR captures a full depth frame at camera frame rates."
**Related:** Solid-State, ToF Camera, Snapshot

### LiDAR Range
**Meaning:** The maximum measurable distance of a lidar.
**Usage:** "40 m LiDAR range detects the far wall of the warehouse."
**Related:** Maximum Range, Detection, Spec

### Angular Resolution
**Meaning:** The angular spacing between adjacent lidar beams or scan lines.
**Usage:** "0.2 degree angular resolution resolves a person at 20 meters."
**Related:** Beam Spacing, Resolution, FOV

### Field of View (FOV)
**Meaning:** The angular extent a sensor perceives.
**Usage:** "360 degree FOV eliminates blind spots around the base."
**Related:** Angular Coverage, Vision Cone

### Point Cloud
**Meaning:** An unordered set of 3D points from a depth or lidar sensor.
**Usage:** "Point cloud accumulates 130k points per revolution."
**Related:** LiDAR, Depth, XYZ

### Scan Pattern
**Meaning:** The spatial arrangement of beams over a frame (spinning, rosette, Lissajous).
**Usage:** "Non-repetitive scan pattern densifies points over multiple frames."
**Related:** Livox, Rosette, Coverage

### Intensity
**Meaning:** The returned optical power / reflectivity value per lidar point.
**Usage:** "Intensity distinguishes retroreflective markers from matte walls."
**Related:** Reflectivity, Return Strength, Calibration

### Reflectivity
**Meaning:** The fraction of light reflected by a surface, measured by the lidar.
**Usage:** "Low reflectivity black plastic returns weak lidar signals."
**Related:** Intensity, Surface, Albedo

### Multi-Echo
**Meaning:** A lidar capability reporting multiple returns along one beam (foliage, rain, glass).
**Usage:** "Multi-echo LiDAR sees through light rain to the wall behind."
**Related:** Return, Echo, Penetration

### First Return
**Meaning:** The nearest echo along a beam path.
**Usage:** "Use first return to detect rain droplets and exclude them."
**Related:** Multi-Echo, Last Return, Filter

### Last Return
**Meaning:** The farthest echo along a beam.
**Usage:** "Last return mode penetrates foliage to the ground surface."
**Related:** Multi-Echo, First Return

## Cameras

### Depth Camera
**Meaning:** A camera producting per-pixel distance (RGB-D) via structured light or stereo or ToF.
**Usage:** "Depth camera feeds the object detection and grasp planning."
**Related:** RGB-D, Stereo, ToF, Structured Light

### Stereo Camera
**Meaning:** Two cameras with baseline separation computing disparity and thus depth.
**Usage:** "Stereo depth accuracy degrades quadratically with distance."
**Related:** Disparity, Baseline, Triangulation

### Structured Light
**Meaning:** Depth sensing projecting a known pattern and decoding deformation.
**Usage:** "Structured light fails outdoors in sunlight washing out the pattern."
**Related:** Depth, IR Pattern, Kinect

### Time-of-Flight Camera
**Meaning:** A camera measuring phase shift of modulated IR to compute depth per pixel.
**Usage:** "ToF camera provides depth at 30 fps but suffers multipath indoors."
**Related:** ToF, Phase, Depth

### RGB-D Camera
**Meaning:** A sensor delivering aligned color and depth images.
**Usage:** "RGB-D camera stream runs at 30 Hz over USB 3."
**Related:** Depth Camera, Color, Aligned

### Rolling Shutter
**Meaning:** Sequential row exposure causing geometric distortion under fast motion.
**Usage:** "Rolling shutter skews the image during fast arm swings."
**Related:** Global Shutter, Exposure, Distortion

### Global Shutter
**Meaning:** Simultaneous exposure of all pixels, distortion-free for motion.
**Usage:** "Global shutter is required for accurate visual odometry at speed."
**Related:** Rolling Shutter, Snapshot, Motion

### Frame Rate
**Meaning:** Images captured per second (fps).
**Usage:** "120 fps camera reduces motion blur on the fast conveyor."
**Related:** FPS, Temporal Resolution

### Exposure
**Meaning:** The integration time and gain determining image brightness.
**Usage:** "Auto exposure hunts when moving between sunlit and shaded areas."
**Related:** Shutter Speed, ISO, Gain

### Fisheye Lens
**Meaning:** An ultra-wide lens with strong equidistant projection distortions.
**Usage:** "Fisheye lens covers 180 degrees for surround awareness."
**Related:** Wide Angle, Distortion, Omnidirectional

### Pinhole Camera Model
**Meaning:** Ideal projection model mapping 3D points through a center onto an image plane.
**Usage:** "Pinhole model is corrected by distortion coefficients for real lenses."
**Related:** Intrinsics, Projection, Distortion

### Lens Distortion
**Meaning:** Systematic deviation from pinhole projection, mainly radial barrel/pincushion.
**Usage:** "Undistort the image before feature detection to keep straight lines straight."
**Related:** Radial, Tangential, Calibration

### Epipole
**Meaning:** The projection of one camera center into another camera's image.
**Usage:** "Epipolar lines constrain stereo correspondence search."
**Related:** Epipolar Geometry, Stereo, Fundamental Matrix

### Disparity
**Meaning:** Pixel offset between corresponding points in left/right stereo images.
**Usage:** "Disparity inversely proportional to depth for stereo triangulation."
**Related:** Stereo, Depth, Baseline

## Inertial Sensors

### IMU (Inertial Measurement Unit)
**Meaning:** A sensor combining accelerometer and gyroscope (and often magnetometer) measuring linear acceleration and angular rate.
**Usage:** "IMU runs at 200 Hz feeding the VIO estimator."
**Related:** Accelerometer, Gyroscope, Magnetometer, INS

### Accelerometer
**Meaning:** A sensor measuring proper acceleration along axes, including gravity.
**Usage:** "Accelerometer tilt sensing gives roll/pitch when stationary."
**Related:** IMU, Gravity, Acceleration

### Gyroscope
**Meaning:** A sensor measuring angular velocity about axes.
**Usage:** "Gyroscope integration drifts without accelerometer/magnetometer correction."
**Related:** IMU, Angular Rate, Drift

### Magnetometer
**Meaning:** A sensor measuring magnetic field strength/direction for absolute heading.
**Usage:** "Magnetometer yaw is corrupted near steel structures and motors."
**Related:** Compass, Heading, Earth's Field

### INS (Inertial Navigation System)
**Meaning:** A full navigation system integrating IMU measurements to estimate pose continuously.
**Usage:** "INS bridges GPS outages in tunnels using IMU propagation."
**Related:** IMU, Navigation, Dead Reckoning

### IMU Bias
**Meaning:** Systematic measurement offset in accelerometer/gyroscope.
**Usage:** "Online bias estimation prevents exponential attitude drift."
**Related:** Calibration, Drift, Offset

### IMU Noise Density
**Meaning:** The white noise spectral density of an IMU axis.
**Usage:** "Low noise density IMU smooths orientation during integration."
**Related:** Allan Variance, Noise, Spec

### Allan Variance
**Meaning:** A method characterizing random walk and bias instability from IMU time series.
**Usage:** "Allan variance analysis selects the Kalman filter noise parameters."
**Related:** IMU Noise, Bias Instability, Random Walk

### Angle Random Walk
**Meaning:** Gyroscope noise causing orientation error growing with sqrt(time).
**Usage:** "Angle random walk of 0.2 deg/sqrt(hr) is a tactical-grade IMU spec."
**Related:** Gyroscope, Noise, Drift

### Velocity Random Walk
**Meaning:** Accelerometer noise causing velocity error growth.
**Usage:** "Velocity random walk spec drives INS drift budget during outages."
**Related:** Accelerometer, Noise, INS

### AHRS (Attitude and Heading Reference System)
**Meaning:** A system estimating attitude (roll/pitch/yaw) from IMU and magnetometer sensors.
**Usage:** "AHRS output feeds the flight controller's attitude loop."
**Related:** IMU, Attitude, Orientation

## Encoders and Position

### Encoder
**Meaning:** A sensor measuring shaft rotation/position, incremental or absolute.
**Usage:** "Encoder counts integrate to joint angle for the servo loop."
**Related:** Rotary Encoder, Quadrature, Resolution

### Incremental Encoder
**Meaning:** An encoder outputting pulses per revolution, requiring index/homing for absolute reference.
**Usage:** "Incremental encoder loses position on power cycle without homing."
**Related:** Absolute Encoder, Quadrature, Index Pulse

### Absolute Encoder
**Meaning:** An encoder reporting unique position within a revolution immediately at power-up.
**Usage:** "Absolute encoder removes homing after every power cycle."
**Related:** Incremental, Multi-turn, Position

### Quadrature Encoder
**Meaning:** An encoder with two 90-degree-offset channels giving direction and 4x resolution.
**Usage:** "Quadrature decoding quadruples counts and detects direction."
**Related:** A/B Channels, Direction, 4x

### Encoder Resolution
**Meaning:** Counts per revolution (CPR) or lines per revolution determining position granularity.
**Usage:** "2048 CPR encoder gives 0.17 degree per count before gearing."
**Related:** CPR, PPR, Quantization

### Resolver
**Meaning:** An electromagnetic absolute position sensor robust to harsh/vibrating environments.
**Usage:** "Resolver survives oil and vibration where optical encoders fail."
**Related:** Sin/Cos, Absolute, Harsh Environment

### Potentiometer
**Meaning:** A resistive position sensor producing voltage proportional to angle.
**Usage:** "Potentiometer feedback is simple but wears and is noisy."
**Related:** Analog, Angle, Wear

### Hall Effect Sensor
**Meaning:** A magnetic sensor detecting passing magnets for commutation/position.
**Usage:** "Hall sensors commutate the BLDC at startup before encoder lock."
**Related:** Commutation, BLDC, Magnetic

### Linear Encoder
**Meaning:** A scale-and-readhead sensor measuring linear displacement.
**Usage:** "Linear encoder on the Z axis closes the loop avoiding screw backlash."
**Related:** Scale, Glass, Linear Axis

## Force and Torque

### Force-Torque Sensor
**Meaning:** A six-axis sensor measuring forces and torques at the wrist/tool interface.
**Usage:** "Force-torque sensor enables compliant peg-in-hole insertion."
**Related:** 6-axis, Wrench, Compliance, FT Sensor

### Load Cell
**Meaning:** A strain-gauge sensor measuring force along one or more axes.
**Usage:** "Load cell under the gripper weighs parts during pick verification."
**Related:** Strain Gauge, Weight, Force

### Strain Gauge
**Meaning:** A resistive element whose resistance changes with mechanical strain.
**Usage:** "Strain gauge bridge converts deformation to millivolt signals."
**Related:** Load Cell, Wheatstone Bridge, Deformation

### Tactile Sensor
**Meaning:** A distributed pressure sensorskin detecting contact location and force.
**Usage:** "Tactile sensor skin detects slip before the object drops."
**Related:** Skin, Pressure, Slip Detection

### Torque Sensor
**Meaning:** A sensor measuring shaft torque, often via strain gauges on a torsion element.
**Usage:** "Joint torque sensor enables torque control and collision detection."
**Related:** Reaction Torque, Strain, Joint

## Motors and Drives

### Motor Driver
**Meaning:** Power electronics driving motor currents from low-voltage logic commands.
**Usage:** "Motor driver PWM at 20 kHz is above audible range."
**Related:** H-bridge, MOSFET, PWM, Amplifier

### Servo Motor
**Meaning:** A motor with integrated position feedback and controller for precise positioning.
**Usage:** "Servo motor holds position against gravity using closed-loop PID."
**Related:** Feedback, Encoder, Precision

### BLDC Motor
**Meaning:** Brushless DC motor using electronic commutation via permanent magnets and stator coils.
**Usage:** "BLDC drone motors spin to 30,000 RPM on 4S packs."
**Related:** Brushless, Commutation, PMSM, ESC

### ESC (Electronic Speed Controller)
**Meaning:** A driver commutating and controlling BLDC speed/throttle, typically sensorless or sensored.
**Usage:** "ESC telemetry reports RPM, voltage, and temperature back to the FC."
**Related:** BLDC, Throttle, Telemetry

### Stepper Motor
**Meaning:** A motor advancing in discrete steps per pulse without feedback.
**Usage:** "Open-loop stepper stalls silently if torque demand exceeds pull-out."
**Related:** Step/Direction, Micrpstepping, Open Loop

### DC Brushed Motor
**Meaning:** A commutator motor with brushes contacting the rotor, simple and cheap.
**Usage:** "Brushed motor wear limits lifetime in continuous-duty joints."
**Related:** Commutator, Brushes, Wear

### PMSM (Permanent Magnet Synchronous Motor)
**Meaning:** A motor with permanent-magnet rotor synchronized to stator field rotation.
**Usage:** "PMSM torque density suits robot joints with harmonic drives."
**Related:** BLDC, Synchronous, Torque Density

### Servo Drive
**Meaning:** A drive implementing position/velocity/torque servo loops for industrial motors.
**Usage:** "Servo drive configured over EtherCAT at 1 kHz cycle time."
**Related:** Servo, EtherCAT, Cascade

### Harmonic Drive
**Meaning:** A strain-wave gearing producing high reduction (50-160:1) in a compact hollow package.
**Usage:** "Harmonic drive's zero backlash is ideal but backdrives poorly."
**Related:** Strain Wave, Reduction, Backlash, Flexspline

### Planetary Gearbox
**Meaning:** A coaxial epicyclic gearbox with sun, planets, and ring gear.
**Usage:** "Planetary gearbox at the knee handles shock loads better than harmonic."
**Related:** Reduction, Epicyclic, Coaxial

### Backlash
**Meaning:** Free play between meshing gear teeth causing lost motion on direction reversal.
**Usage:** "Backlash of 2 arc-minutes limits bidirectional repeatability."
**Related:** Play, Hysteresis, Repeatability

### Gear Ratio
**Meaning:** The ratio of input to output revolutions/speeds.
**Usage:** "100:1 gear ratio trades speed for 100x torque multiplication."
**Related:** Reduction, Torque, Speed

### Torque Constant (Kt)
**Meaning:** Motor torque per ampere of current.
**Usage:** "Kt of 0.05 Nm/A predicts stall torque from current limit."
**Related:** Back-EMF, Ke, Motor Constant

### Back-EMF Constant (Ke)
**Meaning:** Voltage generated per unit motor speed.
**Usage:** "Ke sets the maximum no-load speed at bus voltage."
**Related:** kt, Voltage, Speed Limit

### Encoder Feedback
**Meaning:** Position/speed signals closing the servo loop.
**Usage:** "Encoder feedback bandwidth limits achievable servo stiffness."
**Related:** Closed Loop, Commutation, Resolution

### Current Loop
**Meaning:** The innermost fast loop regulating motor phase current (torque).
**Usage:** "Current loop at 10 kHz on FOC gives smooth torque."
**Related:** FOC, Torque Control, Inner Loop

### FOC (Field-Oriented Control)
**Meaning:** Vector control transforming phase currents to d/q axes for independent flux/torque control.
**Usage:** "FOC sensorless startup relies on back-EMF observers."
**Related:** Vector Control, Clarke/Park Transform, BLDC

### PWM (Pulse Width Modulation)
**Meaning:** Duty-cycle modulation of switch voltage to control average voltage/current.
**Usage:** "16 kHz PWM keeps switching inaudible and ripple low."
**Related:** Duty Cycle, Switching, Driver

### H-Bridge
**Meaning:** Four switches steering current bidirectionally through a motor winding.
**Usage:** "H-bridge shoot-through protection inserts mandatory dead time."
**Related:** MOSFET, Driver, Bidirectional

## Actuator Classes

### Electric Actuator
**Meaning:** An actuator converting electrical energy to motion via motor and transmission.
**Usage:** "Electric actuators dominate precision manipulation robots."
**Related:** Motor, Servo, Linear Actuator

### Hydraulic Actuator
**Meaning:** An actuator using pressurized fluid for high force density.
**Usage:** "Hydraulic cylinder lifts the excavator arm with tons of force."
**Related:** Cylinder, Pressure, Force Density

### Pneumatic Actuator
**Meaning:** An actuator using compressed air for fast, compliant motion.
**Usage:** "Pneumatic gripper squeezes with inherent compliance on fragile fruit."
**Related:** Air Cylinder, Compliant, Gripper

### Linear Actuator
**Meaning:** An actuator producing straight-line motion (lead screw, belt, direct drive).
**Usage:** "Linear actuator extends the landing strut 200 mm."
**Related:** Lead Screw, Stroke, Thrust

### Rotary Actuator
**Meaning:** An actuator producing shaft rotation.
**Usage:** "Rotary actuator turns the turret azimuth."
**Related:** Motor, Shaft, Torque

### Series Elastic Actuator (SEA)
**Meaning:** An actuator with a compliant spring between gearbox and load for force sensing/control.
**Usage:** "SEA measures torque from spring deflection for safe human interaction."
**Related:** Compliance, Torque Sensing, Deflection

### Variable Stiffness Actuator (VSA)
**Meaning:** An actuator whose stiffness can be adjusted, e.g., antagonistic springs.
**Usage:** "VSA mimics muscle co-contraction stiffness modulation."
**Related:** Stiffness, Antagonistic, SEA

### Artificial Muscle
**Meaning:** Pneumatic/electroactive actuators mimicking biological muscle contraction.
**Usage:** "Pneumatic artificial muscle contracts 25 percent like real muscle."
**Related:** McKibben, Pneumatic, Compliance

### Tendon Drive
**Meaning:** Cable transmission routing motor torque through joints via tendons/pulleys.
**Usage:** "Tendon drive keeps forearm motors remote, hand light."
**Related:** Cable, Pulley, Remote Actuation

### Direct Drive
**Meaning:** Actuation without gear reduction, motor coupled directly to load.
**Usage:** "Direct drive torque motor eliminates backlash entirely."
**Related:** Gearless, Torque Motor, Rim Drive

## Connectivity and Interfaces

### CAN Bus
**Meaning:** Controller Area Network serial bus for robust distributed control.
**Usage:** "CAN bus at 1 Mbps carries joint commands with arbitration."
**Related:** CANopen, Fieldbus, Distributed

### EtherCAT
**Meaning:** Ethernet-based fieldbus with distributed clocks for sub-microsecond synchronized motion control.
**Usage:** "EtherCAT syncs all 12 axes within 1 microsecond jitter."
**Related:** Real-time, Fieldbus, Distributed Clocks

### RS-485
**Meaning:** A differential serial standard for multi-drop industrial communication.
**Usage:** "RS-485 daisy-chains 16 servo drives on one twisted pair."
**Related:** Modbus, Differential, Multi-drop

### I2C
**Meaning:** Inter-Integrated Circuit two-wire serial bus for short-range chip communication.
**Usage:** "I2C IMU shares the bus with barometer and magnetometer."
**Related:** SPI, Serial, Short Range

### SPI
**Meaning:** Serial Peripheral Interface four-wire synchronous bus, faster than I2C.
**Usage:** "SPI encoder reads at 10 MHz enable 4 kHz commutation."
**Related:** I2C, Synchronous, Fast Serial

### UART
**Meaning:** Universal Asynchronous Receiver-Transmitter serial protocol.
**Usage:** "UART telemetry streams motor diagnostics at 921600 baud."
**Related:** Serial, RS-232, Asynchronous

## Power

### Bus Voltage
**Meaning:** The main DC supply voltage to motor drives.
**Usage:** "48 V bus gives headroom above back-EMF at top speed."
**Related:** Supply, Voltage Rail

### Current Limit
**Meaning:** Maximum phase/battery current enforced to protect motor and driver.
**Usage:** "Current limit of 15 A caps acceleration torque."
**Related:** Protection, Saturation, Torque

### Stall Torque
**Meaning:** Torque at zero speed under maximum voltage/current.
**Usage:** "Stall torque spec predicts lifting capacity at standstill."
**Related:** Torque, Maximum, Zero Speed

### No-Load Speed
**Meaning:** Maximum motor speed with no load at rated voltage.
**Usage:** "No-load speed of 6000 RPM at 24 V before gearing."
**Related:** Back-EMF, Maximum Speed

### Efficiency
**Meaning:** Ratio of mechanical output power to electrical input power.
**Usage:** "Motor efficiency peaks at 85 percent near rated torque."
**Related:** Power, Losses, Copper/Iron

### Thermal Limit
**Meaning:** Temperature constraint derating allowable continuous torque/current.
**Usage:** "Thermal model derates torque after sustained climbing."
**Related:** Overheat, Derating, I²t
