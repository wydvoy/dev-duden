# Sensors and Actuators

## LiDAR and Ranging

### LiDAR
**Meaning:** Light Detection and Ranging sensor measuring distance by timing laser pulse return.
**Usage:** "The spinning LiDAR publishes 360 degree scans at 10 Hz."
**Related:** Laser Scanner, Point Cloud, Range, Time of Flight
**Plain:** A sensor that measures distance by sending out laser pulses and timing how long each one takes to bounce back.
**Simple:** A robot flashes tiny light beams around the room and times each echo to learn how far away every wall is.

### Time of Flight (ToF)
**Meaning:** Ranging principle measuring distance from light pulse travel time.
**Usage:** "Direct time of flight gives centimeter accuracy on the depth camera."
**Related:** LiDAR, Distance, Pulse, Phase Shift
**Plain:** A way to measure distance by timing how long a pulse of light takes to travel to an object and back.
**Simple:** Like shouting into a canyon and timing the echo, a sensor times a flash of light bouncing back from a wall.

### 2D LiDAR
**Meaning:** A planar laser scanner producing a 2D polar scan of range vs angle.
**Usage:** "2D LiDAR suffices for warehouse navigation on flat floors."
**Related:** LaserScan, Planar, Scan
**Plain:** A laser scanner that sweeps a single flat slice around itself, reporting the distance to things at each angle.
**Simple:** A robot vacuum spins a beam at ankle height, mapping chair legs around it but missing the tabletop above.

### 3D LiDAR
**Meaning:** A multi-beam lidar producing dense 3D point clouds over a field of view.
**Usage:** "3D LiDAR detects overhead obstacles invisible to a 2D scanner."
**Related:** Point Cloud, Multi-beam, Velodyne, Ouster
**Plain:** A sensor sends out many laser beams to measure the distance and position of objects in three dimensions. It creates a detailed map of the space around it.
**Simple:** The robot uses a spinning laser to see the whole room, like a 3D camera that spots things above and below.

### Solid-State LiDAR
**Meaning:** A lidar with no moving parts, using MEMS or optical phased arrays to steer beams.
**Usage:** "Solid-state LiDAR improves reliability by eliminating the spinning motor."
**Related:** MEMS, Flash LiDAR, No Moving Parts
**Plain:** A lidar with no moving parts. It steers its laser beams with tiny chip-based mirrors or light-steering optics instead of a spinning motor.
**Simple:** A distance sensor sweeps its light beam across the room without anything inside spinning, like a flashlight that aims itself.

### Mechanical LiDAR
**Meaning:** A lidar with rotating mirrors/motors scanning beams in patterns.
**Usage:** "Mechanical LiDAR's spinning assembly is a wear item."
**Related:** Spinning, Rotor, Wear
**Plain:** A lidar that uses motors and rotating mirrors to sweep its laser beams around in a pattern.
**Simple:** On top of a self-driving car, a little drum whirls around, sweeping a laser beam across the whole street.

### Flash LiDAR
**Meaning:** A lidar illuminating the whole scene at once and imaging return time per pixel.
**Usage:** "Flash LiDAR captures a full depth frame at camera frame rates."
**Related:** Solid-State, ToF Camera, Snapshot
**Plain:** A lidar that lights up the whole scene at once and measures, for each pixel, how long the light took to return.
**Simple:** Like a camera flash, one burst lights the room, and every dot in the picture records how far away it is.

### LiDAR Range
**Meaning:** The maximum measurable distance of a lidar.
**Usage:** "40 m LiDAR range detects the far wall of the warehouse."
**Related:** Maximum Range, Detection, Spec
**Plain:** The farthest distance a lidar can measure.
**Simple:** A robot's laser can tell how far the nearby shelves are, but the far wall is too distant to measure.

### Angular Resolution
**Meaning:** The angular spacing between adjacent lidar beams or scan lines.
**Usage:** "0.2 degree angular resolution resolves a person at 20 meters."
**Related:** Beam Spacing, Resolution, FOV
**Plain:** The angle between neighboring lidar beams or scan lines. Smaller spacing puts beams closer together, so thin or distant objects are less likely to slip between them.
**Simple:** Beams fan out like comb teeth. With wide gaps, a thin pole far away slips between two teeth unseen.

### Field of View (FOV)
**Meaning:** The angular extent a sensor perceives.
**Usage:** "360 degree FOV eliminates blind spots around the base."
**Related:** Angular Coverage, Vision Cone
**Plain:** The range of angles a sensor can perceive, describing how wide an area it sees at once.
**Simple:** One camera sees only what's in front; another sees all around the robot, so nothing can sneak up behind.

### Point Cloud
**Meaning:** An unordered set of 3D points from a depth or lidar sensor.
**Usage:** "Point cloud accumulates 130k points per revolution."
**Related:** LiDAR, Depth, XYZ
**Plain:** An unordered collection of 3D points produced by a depth sensor or lidar, each point marking a spot on a surface it detected.
**Simple:** A scan of your room becomes thousands of floating dots that together trace the shape of the sofa and walls.

### Scan Pattern
**Meaning:** The spatial arrangement of beams over a frame (spinning, rosette, Lissajous).
**Usage:** "Non-repetitive scan pattern densifies points over multiple frames."
**Related:** Livox, Rosette, Coverage
**Plain:** The arrangement of a sensor's beams across one frame, such as a spinning sweep or a looping, flower-like shape.
**Simple:** One sensor paints the room in neat circles; another traces looping petal shapes, filling different gaps each time.

### Intensity
**Meaning:** The returned optical power / reflectivity value per lidar point.
**Usage:** "Intensity distinguishes retroreflective markers from matte walls."
**Related:** Reflectivity, Return Strength, Calibration
**Plain:** For each lidar point, a value for how much light came back, which hints at how reflective that surface is.
**Simple:** A laser hits a road sign and a gray wall. The sign shines back brightly; the wall sends back a faint glow.

### Reflectivity
**Meaning:** The fraction of light reflected by a surface, measured by the lidar.
**Usage:** "Low reflectivity black plastic returns weak lidar signals."
**Related:** Intensity, Surface, Albedo
**Plain:** The share of light a surface bounces back, as measured by a lidar. Dark or dull surfaces return less light.
**Simple:** A flashlight beam hits a white fridge and a black trash bag. The fridge throws back lots of light; the bag barely any.

### Multi-Echo
**Meaning:** A lidar capability reporting multiple returns along one beam (foliage, rain, glass).
**Usage:** "Multi-echo LiDAR sees through light rain to the wall behind."
**Related:** Return, Echo, Penetration
**Plain:** A lidar ability to report several returns from one beam, for example when part of the light bounces off leaves or rain and the rest reaches something behind.
**Simple:** One light beam hits a raindrop, then the wall behind it. The sensor reports both bounces, not just the first.

### First Return
**Meaning:** The nearest echo along a beam path.
**Usage:** "Use first return to detect rain droplets and exclude them."
**Related:** Multi-Echo, Last Return, Filter
**Plain:** The nearest echo picked up along a lidar beam's path.
**Simple:** A beam passes a tree's leaves before reaching the ground. The first bounce back comes from the leaves.

### Last Return
**Meaning:** The farthest echo along a beam.
**Usage:** "Last return mode penetrates foliage to the ground surface."
**Related:** Multi-Echo, First Return
**Plain:** The farthest echo picked up along a lidar beam's path.
**Simple:** A beam slips through tree leaves and hits the ground. The final bounce back comes from the ground.

## Cameras

### Depth Camera
**Meaning:** A camera producting per-pixel distance (RGB-D) via structured light or stereo or ToF.
**Usage:** "Depth camera feeds the object detection and grasp planning."
**Related:** RGB-D, Stereo, ToF, Structured Light
**Plain:** A camera that records a distance for every pixel, using a projected pattern, two lenses side by side, or light travel time. Many also capture color.
**Simple:** A robot looks at a mug and sees not just its color but exactly how far away each part of it is.

### Stereo Camera
**Meaning:** Two cameras with baseline separation computing disparity and thus depth.
**Usage:** "Stereo depth accuracy degrades quadratically with distance."
**Related:** Disparity, Baseline, Triangulation
**Plain:** Two cameras set a fixed distance apart. Comparing how far the same point shifts between their two images lets them work out depth.
**Simple:** Hold up a finger and close each eye in turn. The finger jumps more the closer it is to your face.

### Structured Light
**Meaning:** Depth sensing projecting a known pattern and decoding deformation.
**Usage:** "Structured light fails outdoors in sunlight washing out the pattern."
**Related:** Depth, IR Pattern, Kinect
**Plain:** A depth-sensing method that projects a known pattern onto a scene and works out shape from how the pattern bends over surfaces.
**Simple:** Shine striped light on a ball. The stripes curve around it, revealing its round shape.

### Time-of-Flight Camera
**Meaning:** A camera measuring phase shift of modulated IR to compute depth per pixel.
**Usage:** "ToF camera provides depth at 30 fps but suffers multipath indoors."
**Related:** ToF, Phase, Depth
**Plain:** A camera that sends out rapidly flickering infrared (invisible) light and measures how far the returning flicker is shifted in timing, giving a distance for every pixel.
**Simple:** A camera blinks invisible light very fast and checks how late each blink comes back, building a picture of distances.

### RGB-D Camera
**Meaning:** A sensor delivering aligned color and depth images.
**Usage:** "RGB-D camera stream runs at 30 Hz over USB 3."
**Related:** Depth Camera, Color, Aligned
**Plain:** A sensor that delivers a color image and a depth image lined up together, so each pixel has both a color and a distance.
**Simple:** A photo of an apple where every dot knows both that it's red and how far away it is.

### Rolling Shutter
**Meaning:** Sequential row exposure causing geometric distortion under fast motion.
**Usage:** "Rolling shutter skews the image during fast arm swings."
**Related:** Global Shutter, Exposure, Distortion
**Plain:** A camera records its image one row at a time, top to bottom, so fast-moving objects come out bent or slanted.
**Simple:** Snap a photo of a spinning fan, and its straight blades come out looking curved and stretched.

### Global Shutter
**Meaning:** Simultaneous exposure of all pixels, distortion-free for motion.
**Usage:** "Global shutter is required for accurate visual odometry at speed."
**Related:** Rolling Shutter, Snapshot, Motion
**Plain:** A camera records every pixel at the same moment, so fast motion doesn't bend or slant the picture.
**Simple:** A photo of a speeding train shows straight, upright windows, not leaning ones.

### Frame Rate
**Meaning:** Images captured per second (fps).
**Usage:** "120 fps camera reduces motion blur on the fast conveyor."
**Related:** FPS, Temporal Resolution
**Plain:** How many images a camera captures each second.
**Simple:** One camera takes a few pictures a second of a bouncing ball; another takes many, catching every bounce smoothly.

### Exposure
**Meaning:** The integration time and gain determining image brightness.
**Usage:** "Auto exposure hunts when moving between sunlit and shaded areas."
**Related:** Shutter Speed, ISO, Gain
**Plain:** How long a camera collects light for each image, plus how much it boosts the signal. Together these set how bright the picture is.
**Simple:** In a dark room, the camera keeps its eye open longer so the photo doesn't come out black.

### Fisheye Lens
**Meaning:** An ultra-wide lens with strong equidistant projection distortions.
**Usage:** "Fisheye lens covers 180 degrees for surround awareness."
**Related:** Wide Angle, Distortion, Omnidirectional
**Plain:** An ultra-wide lens that captures a very wide view but strongly bends the image, so straight lines curve toward the edges.
**Simple:** A door peephole shows the whole hallway, but the walls bow outward like a bubble.

### Pinhole Camera Model
**Meaning:** Ideal projection model mapping 3D points through a center onto an image plane.
**Usage:** "Pinhole model is corrected by distortion coefficients for real lenses."
**Related:** Intrinsics, Projection, Distortion
**Plain:** An idealized math model of a camera: every 3D point travels in a straight line through one center point onto a flat image.
**Simple:** Light from a candle passes through a tiny hole in a box and lands upside down on the back wall.

### Lens Distortion
**Meaning:** Systematic deviation from pinhole projection, mainly radial barrel/pincushion.
**Usage:** "Undistort the image before feature detection to keep straight lines straight."
**Related:** Radial, Tangential, Calibration
**Plain:** A consistent way a real lens bends the image away from the ideal straight-line projection, mostly making straight lines bulge outward or pinch inward.
**Simple:** A photo of a doorway shows its straight sides bulging outward, as if the frame were swelling.

### Epipole
**Meaning:** The projection of one camera center into another camera's image.
**Usage:** "Epipolar lines constrain stereo correspondence search."
**Related:** Epipolar Geometry, Stereo, Fundamental Matrix
**Plain:** When two cameras view the same scene, the epipole is the spot where one camera's center appears in the other camera's image.
**Simple:** Two friends photograph a statue; in one friend's photo, you can spot exactly where the other friend's camera is.

### Disparity
**Meaning:** Pixel offset between corresponding points in left/right stereo images.
**Usage:** "Disparity inversely proportional to depth for stereo triangulation."
**Related:** Stereo, Depth, Baseline
**Plain:** How many pixels the same point shifts between the left and right images of a stereo camera pair. Closer objects shift more.
**Simple:** Close one eye, then the other. A nearby pencil jumps a lot; a faraway tree barely moves.

## Inertial Sensors

### IMU (Inertial Measurement Unit)
**Meaning:** A sensor combining accelerometer and gyroscope (and often magnetometer) measuring linear acceleration and angular rate.
**Usage:** "IMU runs at 200 Hz feeding the VIO estimator."
**Related:** Accelerometer, Gyroscope, Magnetometer, INS
**Plain:** A sensor combining an accelerometer and gyroscope, often with a compass too, that measures how quickly something speeds up in a straight line and how fast it turns.
**Simple:** Your phone knows when you tilt it, shake it or spin it, thanks to a tiny chip inside.

### Accelerometer
**Meaning:** A sensor measuring proper acceleration along axes, including gravity.
**Usage:** "Accelerometer tilt sensing gives roll/pitch when stationary."
**Related:** IMU, Gravity, Acceleration
**Plain:** A sensor measuring acceleration along each direction, including the steady pull of gravity.
**Simple:** Lay a phone flat and it feels gravity pulling down; tip it sideways, and the screen rotates.

### Gyroscope
**Meaning:** A sensor measuring angular velocity about axes.
**Usage:** "Gyroscope integration drifts without accelerometer/magnetometer correction."
**Related:** IMU, Angular Rate, Drift
**Plain:** A sensor measuring how fast something is turning around each of its axes.
**Simple:** In a racing game, you turn your phone like a steering wheel and the car turns as fast as you twist.

### Magnetometer
**Meaning:** A sensor measuring magnetic field strength/direction for absolute heading.
**Usage:** "Magnetometer yaw is corrupted near steel structures and motors."
**Related:** Compass, Heading, Earth's Field
**Plain:** A sensor measuring the strength and direction of magnetic fields, used like a compass to find which way something faces.
**Simple:** A map app's arrow points north and swings around as you turn, like a compass needle.

### INS (Inertial Navigation System)
**Meaning:** A full navigation system integrating IMU measurements to estimate pose continuously.
**Usage:** "INS bridges GPS outages in tunnels using IMU propagation."
**Related:** IMU, Navigation, Dead Reckoning
**Plain:** A complete navigation system that keeps adding up motion-sensor readings over time to continuously estimate where something is and which way it points.
**Simple:** A car enters a tunnel and loses its map signal, but keeps tracking its position by feeling every turn and speed-up.

### IMU Noise Density
**Meaning:** The white noise spectral density of an IMU axis.
**Usage:** "Low noise density IMU smooths orientation during integration."
**Related:** Allan Variance, Noise, Spec
**Plain:** A measure of how much random jitter each axis of a motion sensor adds to its readings. Lower values mean steadier readings.
**Simple:** Two phones lie still on a table. One's tilt reading barely wobbles; the other's shivers constantly.

### Allan Variance
**Meaning:** A method characterizing random walk and bias instability from IMU time series.
**Usage:** "Allan variance analysis selects the Kalman filter noise parameters."
**Related:** IMU Noise, Bias Instability, Random Walk
**Plain:** A method that analyzes a long recording of motion-sensor readings to measure different kinds of error, such as random wandering and an unsteady built-in offset.
**Simple:** Leave a motion sensor still for hours, then study how its readings wander to learn what kinds of mistakes it makes.

### Angle Random Walk
**Meaning:** Gyroscope noise causing orientation error growing with sqrt(time).
**Usage:** "Angle random walk of 0.2 deg/sqrt(hr) is a tactical-grade IMU spec."
**Related:** Gyroscope, Noise, Drift
**Plain:** Random noise in a gyroscope that makes the estimated angle drift, with the error growing with the square root of elapsed time.
**Simple:** A robot sitting perfectly still slowly believes it has turned a little, and the mistake keeps creeping larger.

### Velocity Random Walk
**Meaning:** Accelerometer noise causing velocity error growth.
**Usage:** "Velocity random walk spec drives INS drift budget during outages."
**Related:** Accelerometer, Noise, INS
**Plain:** Random noise in an accelerometer that makes the estimated speed drift further off over time.
**Simple:** A parked robot slowly believes it's creeping forward, and the made-up speed keeps growing the longer it waits.

### AHRS (Attitude and Heading Reference System)
**Meaning:** A system estimating attitude (roll/pitch/yaw) from IMU and magnetometer sensors.
**Usage:** "AHRS output feeds the flight controller's attitude loop."
**Related:** IMU, Attitude, Orientation
**Plain:** A system that estimates how something is tilted and which way it faces (roll, pitch and heading) by combining motion sensors with a magnetic compass.
**Simple:** A drone always knows if it's leaning left, dipping its nose, or facing north, so it can level itself out.

## Encoders and Position

### Encoder
**Meaning:** A sensor measuring shaft rotation/position, incremental or absolute.
**Usage:** "Encoder counts integrate to joint angle for the servo loop."
**Related:** Rotary Encoder, Quadrature, Resolution
**Plain:** A sensor that measures how far a shaft has turned or where it points. Some count steps from a starting point; others report the exact position.
**Simple:** As you turn a car radio's volume knob, the radio counts each click to know how far you've turned.

### Incremental Encoder
**Meaning:** An encoder outputting pulses per revolution, requiring index/homing for absolute reference.
**Usage:** "Incremental encoder loses position on power cycle without homing."
**Related:** Absolute Encoder, Quadrature, Index Pulse
**Plain:** An encoder that sends a pulse for each small bit of rotation. It counts movement but needs a reference point after startup to know the actual position.
**Simple:** A step counter knows you walked many steps, but not where you began. After a restart, the robot must find its starting spot again.

### Absolute Encoder
**Meaning:** An encoder reporting unique position within a revolution immediately at power-up.
**Usage:** "Absolute encoder removes homing after every power cycle."
**Related:** Incremental, Multi-turn, Position
**Plain:** An encoder that reports a unique position within each turn as soon as it powers on, so no homing (returning to a start point) is needed.
**Simple:** Like a clock hand: glance at it after a power cut and you instantly see where it points.

### Quadrature Encoder
**Meaning:** An encoder with two 90-degree-offset channels giving direction and 4x resolution.
**Usage:** "Quadrature decoding quadruples counts and detects direction."
**Related:** A/B Channels, Direction, 4x
**Plain:** A rotation sensor sends two repeating signals a quarter cycle apart. Which signal changes first shows direction. Counting every rise and fall gives four steps per cycle.
**Simple:** Turn a dial right and signal A leads B. Turn it left and B leads A. The volume control uses that order to choose direction.

### Encoder Resolution
**Meaning:** Counts per revolution (CPR) or lines per revolution determining position granularity.
**Usage:** "2048 CPR encoder gives 0.17 degree per count before gearing."
**Related:** CPR, PPR, Quantization
**Plain:** How many counts or lines an encoder reports per full turn, which sets how finely it can tell position.
**Simple:** One dial clicks a few times per turn, another hundreds of times. The second can tell tiny nudges apart.

### Resolver
**Meaning:** An electromagnetic absolute position sensor robust to harsh/vibrating environments.
**Usage:** "Resolver survives oil and vibration where optical encoders fail."
**Related:** Sin/Cos, Absolute, Harsh Environment
**Plain:** A position sensor that uses magnetic coils to report the exact angle of a shaft. It keeps working in harsh conditions with oil, dirt or heavy shaking.
**Simple:** Deep inside a muddy, shaking tractor, a sturdy sensor keeps reporting exactly where the wheel shaft points.

### Potentiometer
**Meaning:** A resistive position sensor producing voltage proportional to angle.
**Usage:** "Potentiometer feedback is simple but wears and is noisy."
**Related:** Analog, Angle, Wear
**Plain:** A position sensor whose electrical resistance changes as it turns, producing a voltage proportional to its angle.
**Simple:** Turn a dimmer knob halfway and the light glows half as bright; the knob's position sets the output.

### Hall Effect Sensor
**Meaning:** A magnetic sensor detecting passing magnets for commutation/position.
**Usage:** "Hall sensors commutate the BLDC at startup before encoder lock."
**Related:** Commutation, BLDC, Magnetic
**Plain:** A sensor that detects magnets passing by. It helps tell a motor's position so the motor knows which coils to switch on next.
**Simple:** A magnet on a bike wheel passes a small sensor on the frame each spin, and the bike computer counts it.

### Linear Encoder
**Meaning:** A scale-and-readhead sensor measuring linear displacement.
**Usage:** "Linear encoder on the Z axis closes the loop avoiding screw backlash."
**Related:** Scale, Glass, Linear Axis
**Plain:** A sensor with a marked strip and a reader that slides along it, measuring how far something moves in a straight line.
**Simple:** A reader slides along a ruler stuck to a 3D printer's rail, reporting exactly how far the print head moved.

## Force and Torque

### Force-Torque Sensor
**Meaning:** A six-axis sensor measuring forces and torques at the wrist/tool interface.
**Usage:** "Force-torque sensor enables compliant peg-in-hole insertion."
**Related:** 6-axis, Wrench, Compliance, FT Sensor
**Plain:** A sensor, usually at a robot's wrist where the tool attaches, measuring pushes and twists in every direction (six measurements in total).
**Simple:** A robot pushing a plug into a socket feels it catch on one side and gently shifts to slide it in.

### Load Cell
**Meaning:** A strain-gauge sensor measuring force along one or more axes.
**Usage:** "Load cell under the gripper weighs parts during pick verification."
**Related:** Strain Gauge, Weight, Force
**Plain:** A sensor that measures force along one or more directions using strain gauges (strips that change resistance when stretched).
**Simple:** A kitchen scale feels a bag of flour pressing down and shows its weight on the display.

### Strain Gauge
**Meaning:** A resistive element whose resistance changes with mechanical strain.
**Usage:** "Strain gauge bridge converts deformation to millivolt signals."
**Related:** Load Cell, Wheatstone Bridge, Deformation
**Plain:** A small strip whose electrical resistance changes when it is stretched or squeezed, letting a circuit measure how much something bends.
**Simple:** A thin strip glued to a ruler senses even a slight bend as you press down on the ruler's end.

### Tactile Sensor
**Meaning:** A distributed pressure sensorskin detecting contact location and force.
**Usage:** "Tactile sensor skin detects slip before the object drops."
**Related:** Skin, Pressure, Slip Detection
**Plain:** A skin-like layer of pressure sensors that detects where something touches it and how hard.
**Simple:** A robot hand holding an egg feels exactly which fingertips touch it and how hard, so it doesn't squeeze too tight.

### Torque Sensor
**Meaning:** A sensor measuring shaft torque, often via strain gauges on a torsion element.
**Usage:** "Joint torque sensor enables torque control and collision detection."
**Related:** Reaction Torque, Strain, Joint
**Plain:** A sensor measuring how hard a shaft is twisting, often using strain gauges on a part designed to flex slightly.
**Simple:** A robot arm's joint feels an unexpected twist when it bumps into a person, so it stops.

## Motors and Drives

### Motor Driver
**Meaning:** Power electronics driving motor currents from low-voltage logic commands.
**Usage:** "Motor driver PWM at 20 kHz is above audible range."
**Related:** H-bridge, MOSFET, PWM, Amplifier
**Plain:** Power electronics that take weak control signals from a computer chip and turn them into the strong currents a motor needs.
**Simple:** A tiny controller board says "go faster," and the driver pumps in enough power to spin the robot's wheels.

### Servo Motor
**Meaning:** A motor with integrated position feedback and controller for precise positioning.
**Usage:** "Servo motor holds position against gravity using closed-loop PID."
**Related:** Feedback, Encoder, Precision
**Plain:** A motor with a built-in position sensor and controller, so it can move to an exact position and hold it there.
**Simple:** A robot arm's elbow moves to a chosen angle and stays put, even while lifting a heavy cup.

### BLDC Motor
**Meaning:** Brushless DC motor using electronic commutation via permanent magnets and stator coils.
**Usage:** "BLDC drone motors spin to 30,000 RPM on 4S packs."
**Related:** Brushless, Commutation, PMSM, ESC
**Plain:** A motor without brushes. Electronics switch current through fixed coils in turn to pull its permanent magnets around, instead of using rubbing contacts.
**Simple:** A drone's propeller motors spin smoothly while tiny electronics flip which coils pull, with no parts rubbing inside.

### ESC (Electronic Speed Controller)
**Meaning:** A driver commutating and controlling BLDC speed/throttle, typically sensorless or sensored.
**Usage:** "ESC telemetry reports RPM, voltage, and temperature back to the FC."
**Related:** BLDC, Throttle, Telemetry
**Plain:** A controller that sets a brushless motor's speed by switching its coils on in the right order, with or without position sensors.
**Simple:** Push a drone's throttle stick up and a small board makes each propeller motor spin faster.

### Stepper Motor
**Meaning:** A motor advancing in discrete steps per pulse without feedback.
**Usage:** "Open-loop stepper stalls silently if torque demand exceeds pull-out."
**Related:** Step/Direction, Micrpstepping, Open Loop
**Plain:** A motor that moves one fixed step for each pulse it receives, without checking whether it actually moved.
**Simple:** A 3D printer's motor clicks forward one notch per signal; if something jams it, the printer never notices.

### DC Brushed Motor
**Meaning:** A commutator motor with brushes contacting the rotor, simple and cheap.
**Usage:** "Brushed motor wear limits lifetime in continuous-duty joints."
**Related:** Commutator, Brushes, Wear
**Plain:** A simple, cheap motor where brushes rub against a spinning part to keep switching the current's direction.
**Simple:** A toy car's motor spins when you add a battery; inside, small brushes rub as it turns.

### PMSM (Permanent Magnet Synchronous Motor)
**Meaning:** A motor with permanent-magnet rotor synchronized to stator field rotation.
**Usage:** "PMSM torque density suits robot joints with harmonic drives."
**Related:** BLDC, Synchronous, Torque Density
**Plain:** A motor whose spinning part holds permanent magnets that turn in step with a rotating magnetic field made by the fixed coils around it.
**Simple:** Magnets in the center follow a ring of coils switching on one after another, like a dancer keeping pace with a spinning spotlight.

### Servo Drive
**Meaning:** A drive implementing position/velocity/torque servo loops for industrial motors.
**Usage:** "Servo drive configured over EtherCAT at 1 kHz cycle time."
**Related:** Servo, EtherCAT, Cascade
**Plain:** A drive unit for industrial motors that runs the feedback loops controlling position, speed and twisting force.
**Simple:** A factory robot's control box keeps checking each motor and nudging it until the arm sits exactly where it was told.

### Harmonic Drive
**Meaning:** A strain-wave gearing producing high reduction (50-160:1) in a compact hollow package.
**Usage:** "Harmonic drive's zero backlash is ideal but backdrives poorly."
**Related:** Strain Wave, Reduction, Backlash, Flexspline
**Plain:** A compact gear set with a flexing ring that greatly slows the output while multiplying its force, usually with a hollow center.
**Simple:** A motor spins fast, but a bendy gear ring inside lets the robot's elbow turn slowly and powerfully.

### Planetary Gearbox
**Meaning:** A coaxial epicyclic gearbox with sun, planets, and ring gear.
**Usage:** "Planetary gearbox at the knee handles shock loads better than harmonic."
**Related:** Reduction, Epicyclic, Coaxial
**Plain:** A gearbox where small gears circle a central gear inside an outer ring gear, with input and output on the same line.
**Simple:** The middle gear turns, small gears roll around it like moons inside a hoop, and the output turns slower but stronger.

### Backlash
**Meaning:** Free play between meshing gear teeth causing lost motion on direction reversal.
**Usage:** "Backlash of 2 arc-minutes limits bidirectional repeatability."
**Related:** Play, Hysteresis, Repeatability
**Plain:** A bit of free play between gear teeth, so when motion reverses, the output doesn't move until the gap closes.
**Simple:** Turn a bike pedal backward and it swings loosely for a moment before the chain catches.

### Gear Ratio
**Meaning:** The ratio of input to output revolutions/speeds.
**Usage:** "100:1 gear ratio trades speed for 100x torque multiplication."
**Related:** Reduction, Torque, Speed
**Plain:** The number of turns of the input compared to turns of the output. Slowing the output this way also increases its turning force.
**Simple:** In a bike's low gear, you pedal many times for each wheel turn, which makes climbing hills easier.

### Torque Constant (Kt)
**Meaning:** Motor torque per ampere of current.
**Usage:** "Kt of 0.05 Nm/A predicts stall torque from current limit."
**Related:** Back-EMF, Ke, Motor Constant
**Plain:** How much turning force a motor produces for each unit of electric current fed into it.
**Simple:** Send twice as much electricity through a motor, and it twists twice as hard against your hand.

### Back-EMF Constant (Ke)
**Meaning:** Voltage generated per unit motor speed.
**Usage:** "Ke sets the maximum no-load speed at bus voltage."
**Related:** kt, Voltage, Speed Limit
**Plain:** How much voltage a motor generates for each unit of speed. A spinning motor partly acts like a generator, pushing back against its power supply.
**Simple:** Spin a toy motor by hand and it lights a small bulb; spin it faster and the bulb glows brighter.

### Encoder Feedback
**Meaning:** Position/speed signals closing the servo loop.
**Usage:** "Encoder feedback bandwidth limits achievable servo stiffness."
**Related:** Closed Loop, Commutation, Resolution
**Plain:** Position and speed readings from an encoder, sent back to the controller so it can correct the motor's motion.
**Simple:** A robot arm keeps checking its joint readings and corrects course until it reaches the exact spot.

### Current Loop
**Meaning:** The innermost fast loop regulating motor phase current (torque).
**Usage:** "Current loop at 10 kHz on FOC gives smooth torque."
**Related:** FOC, Torque Control, Inner Loop
**Plain:** The innermost, fastest control loop in a motor controller. It keeps the current through the motor's coils on target, which sets its twisting force.
**Simple:** Faster than you can blink, a motor's controller checks the electricity flowing in and trims it so the push stays steady.

### FOC (Field-Oriented Control)
**Meaning:** Vector control transforming phase currents to d/q axes for independent flux/torque control.
**Usage:** "FOC sensorless startup relies on back-EMF observers."
**Related:** Vector Control, Clarke/Park Transform, BLDC
**Plain:** A motor control method that mathematically splits motor current into two parts, one setting magnetic strength and one setting twisting force, so each is controlled separately.
**Simple:** Like separate steering and gas pedals, the motor's push and its magnet strength get adjusted independently, giving smooth turning.

### PWM (Pulse Width Modulation)
**Meaning:** Duty-cycle modulation of switch voltage to control average voltage/current.
**Usage:** "16 kHz PWM keeps switching inaudible and ripple low."
**Related:** Duty Cycle, Switching, Driver
**Plain:** Switching power fully on and off very quickly and changing the share of time it stays on, which controls the average voltage or current.
**Simple:** Flick a light on and off super fast, keeping it on half the time, and the bulb looks half as bright.

### H-Bridge
**Meaning:** Four switches steering current bidirectionally through a motor winding.
**Usage:** "H-bridge shoot-through protection inserts mandatory dead time."
**Related:** MOSFET, Driver, Bidirectional
**Plain:** Four switches arranged so current can flow through a motor in either direction, letting it spin forward or backward.
**Simple:** Close two switches and the toy car drives forward; close the other two and it drives backward.

## Actuator Classes

### Electric Actuator
**Meaning:** An actuator converting electrical energy to motion via motor and transmission.
**Usage:** "Electric actuators dominate precision manipulation robots."
**Related:** Motor, Servo, Linear Actuator
**Plain:** A device that turns electrical energy into motion using a motor plus parts that pass the motion on, like gears or belts.
**Simple:** A garage door opener plugs into the wall, and its motor and chain lift the heavy door.

### Hydraulic Actuator
**Meaning:** An actuator using pressurized fluid for high force density.
**Usage:** "Hydraulic cylinder lifts the excavator arm with tons of force."
**Related:** Cylinder, Pressure, Force Density
**Plain:** A device that creates motion using pressurized liquid, giving a lot of force for its size.
**Simple:** An excavator's arm lifts a huge rock as oil is pushed into a metal tube, shoving a rod out.

### Pneumatic Actuator
**Meaning:** An actuator using compressed air for fast, compliant motion.
**Usage:** "Pneumatic gripper squeezes with inherent compliance on fragile fruit."
**Related:** Air Cylinder, Compliant, Gripper
**Plain:** A device that creates motion using compressed air. It moves quickly and has a natural give, because air squishes.
**Simple:** A robot gripper fills with air and closes around a peach, cushioning it gently instead of crushing it.

### Linear Actuator
**Meaning:** An actuator producing straight-line motion (lead screw, belt, direct drive).
**Usage:** "Linear actuator extends the landing strut 200 mm."
**Related:** Lead Screw, Stroke, Thrust
**Plain:** A device that produces straight-line motion, for example with a turning screw, a belt or a motor pushing the load directly.
**Simple:** Press a button and a standing desk's legs slide smoothly upward.

### Rotary Actuator
**Meaning:** An actuator producing shaft rotation.
**Usage:** "Rotary actuator turns the turret azimuth."
**Related:** Motor, Shaft, Torque
**Plain:** A device that produces turning motion of a shaft.
**Simple:** A security camera on the ceiling slowly swivels left and right to watch the whole room.

### Series Elastic Actuator (SEA)
**Meaning:** An actuator with a compliant spring between gearbox and load for force sensing/control.
**Usage:** "SEA measures torque from spring deflection for safe human interaction."
**Related:** Compliance, Torque Sensing, Deflection
**Plain:** An actuator with a spring placed between its gearbox and the load. Measuring how much the spring bends reveals the force, which helps control it.
**Simple:** A robot arm has a spring in its joint; when someone bumps it, the spring gives and shows how hard the bump was.

### Variable Stiffness Actuator (VSA)
**Meaning:** An actuator whose stiffness can be adjusted, e.g., antagonistic springs.
**Usage:** "VSA mimics muscle co-contraction stiffness modulation."
**Related:** Stiffness, Antagonistic, SEA
**Plain:** An actuator whose stiffness can be adjusted, for example with two springs pulling against each other.
**Simple:** Like tensing or relaxing your arm, a robot joint can turn stiff for precise work or loose for gentle bumps.

### Artificial Muscle
**Meaning:** Pneumatic/electroactive actuators mimicking biological muscle contraction.
**Usage:** "Pneumatic artificial muscle contracts 25 percent like real muscle."
**Related:** McKibben, Pneumatic, Compliance
**Plain:** Actuators driven by air or electricity that shorten and pull, imitating how biological muscles contract.
**Simple:** A woven tube fills with air, puffs out and shortens, pulling a robot finger closed like a real muscle.

### Tendon Drive
**Meaning:** Cable transmission routing motor torque through joints via tendons/pulleys.
**Usage:** "Tendon drive keeps forearm motors remote, hand light."
**Related:** Cable, Pulley, Remote Actuation
**Plain:** A transmission that routes a motor's force through joints using cables and pulleys, like tendons in a hand.
**Simple:** Motors in a robot's forearm pull strings running to the fingers, just like tendons curl your own fingers.

### Direct Drive
**Meaning:** Actuation without gear reduction, motor coupled directly to load.
**Usage:** "Direct drive torque motor eliminates backlash entirely."
**Related:** Gearless, Torque Motor, Rim Drive
**Plain:** Driving a load with the motor attached straight to it, with no gears in between to slow it down.
**Simple:** A record player's platter sits right on its motor, so the motor's turning is exactly the platter's turning.

## Connectivity and Interfaces

### CAN Bus
**Meaning:** Controller Area Network serial bus for robust distributed control.
**Usage:** "CAN bus at 1 Mbps carries joint commands with arbitration."
**Related:** CANopen, Fieldbus, Distributed
**Plain:** A shared communication line that lets many controllers in a machine exchange messages reliably. When two talk at once, the more important message goes first.
**Simple:** In a car, the brakes, engine and dashboard all chat on one shared wire, and the most urgent one speaks first.

### EtherCAT
**Meaning:** Ethernet-based fieldbus with distributed clocks for sub-microsecond synchronized motion control.
**Usage:** "EtherCAT syncs all 12 axes within 1 microsecond jitter."
**Related:** Real-time, Fieldbus, Distributed Clocks
**Plain:** A network for factory machines built on Ethernet (wired network cables). Devices share closely synchronized clocks, so many motors can move in precise coordination.
**Simple:** Every joint of a robot arm moves on the exact same tick, like dancers following one drumbeat.

### RS-485
**Meaning:** A differential serial standard for multi-drop industrial communication.
**Usage:** "RS-485 daisy-chains 16 servo drives on one twisted pair."
**Related:** Modbus, Differential, Multi-drop
**Plain:** A wired communication standard that sends signals as the difference between two wires, letting many devices share one line in industrial settings.
**Simple:** Several factory machines hang off one long twisted cable, each listening for messages addressed to it.

### I2C
**Meaning:** Inter-Integrated Circuit two-wire serial bus for short-range chip communication.
**Usage:** "I2C IMU shares the bus with barometer and magnetometer."
**Related:** SPI, Serial, Short Range
**Plain:** A simple two-wire connection that lets chips near each other, like those on the same board, talk over short distances.
**Simple:** A tiny motion chip and a pressure chip share the same two wires to report to one small controller board.

### SPI
**Meaning:** Serial Peripheral Interface four-wire synchronous bus, faster than I2C.
**Usage:** "SPI encoder reads at 10 MHz enable 4 kHz commutation."
**Related:** I2C, Synchronous, Fast Serial
**Plain:** A four-wire connection where chips exchange data in step with a shared clock signal. It is faster than I2C (a simpler two-wire chip connection).
**Simple:** Two chips talk over four wires, one ticking like a metronome so each piece of data arrives on the beat.

### UART
**Meaning:** Universal Asynchronous Receiver-Transmitter serial protocol.
**Usage:** "UART telemetry streams motor diagnostics at 921600 baud."
**Related:** Serial, RS-232, Asynchronous
**Plain:** Two devices exchange data one bit at a time over a simple wire link (serial). There is no shared timing wire, so both sides must agree on the speed beforehand.
**Simple:** A robot's motor board sends status letters one by one down a wire to a laptop, both counting at the same agreed pace.

## Power

### Bus Voltage
**Meaning:** The main DC supply voltage to motor drives.
**Usage:** "48 V bus gives headroom above back-EMF at top speed."
**Related:** Supply, Voltage Rail
**Plain:** The main direct-current power level fed to all the motor drivers in a machine. Every motor draws its power from this one shared supply line.
**Simple:** One big battery feeds every wheel motor on a toy rover through the same main power line.

### Current Limit
**Meaning:** Maximum phase/battery current enforced to protect motor and driver.
**Usage:** "Current limit of 15 A caps acceleration torque."
**Related:** Protection, Saturation, Torque
**Plain:** A set ceiling on how much electrical current the motor or battery may draw. The driver holds current below it to protect the motor and electronics from damage.
**Simple:** A rover tries to climb a steep ramp, but its controller caps the power flow, so the motor pushes gently instead of overheating.

### Stall Torque
**Meaning:** Torque at zero speed under maximum voltage/current.
**Usage:** "Stall torque spec predicts lifting capacity at standstill."
**Related:** Torque, Maximum, Zero Speed
**Plain:** The twisting force a motor makes when held still so it cannot turn, while given its maximum voltage or current.
**Simple:** You grab a spinning toy car wheel until it stops; the push you feel against your fingers is the stall force.

### No-Load Speed
**Meaning:** Maximum motor speed with no load at rated voltage.
**Usage:** "No-load speed of 6000 RPM at 24 V before gearing."
**Related:** Back-EMF, Maximum Speed
**Plain:** The fastest a motor can spin at its rated voltage when nothing is attached to slow it down.
**Simple:** A fan motor with its blades removed whirs at full speed because nothing resists it.

### Efficiency
**Meaning:** Ratio of mechanical output power to electrical input power.
**Usage:** "Motor efficiency peaks at 85 percent near rated torque."
**Related:** Power, Losses, Copper/Iron
**Plain:** How much of the electrical power going into a motor comes out as useful motion, measured as output power divided by input power. The rest is lost, mostly as heat.
**Simple:** Two drills use the same battery charge, but one turns more of it into spinning and stays cooler.

### Thermal Limit
**Meaning:** Temperature constraint derating allowable continuous torque/current.
**Usage:** "Thermal model derates torque after sustained climbing."
**Related:** Overheat, Derating, I²t
**Plain:** A temperature ceiling for a motor or driver. As it gets hot, the allowed steady current and twisting force are lowered to avoid damage.
**Simple:** A robot climbs hills for a long time; its motors warm up, so it slows down to let them cool.

### GNSS / GPS (Global Navigation Satellite System)
**Meaning:** Satellite-based positioning: GNSS is the umbrella for constellations such as GPS, Galileo, GLONASS and BeiDou. Receivers give meter-level outdoor positions, improved to centimeters with RTK corrections, and are often fused with IMU data.
**Usage:** "GNSS drops out under the trees, so the EKF leans on wheel odometry and the IMU."
**Related:** RTK, INS (Inertial Navigation System), sensor fusion, localization
**Plain:** Using signals from satellites to find where you are on Earth. GPS is the best-known system; GNSS covers all of them.
**Simple:** The blue dot on your phone's map, placed using signals from satellites overhead.

### gripper (parallel-jaw gripper, vacuum gripper)
**Meaning:** An end effector that grasps objects, such as a parallel-jaw gripper with two moving fingers, a vacuum or suction gripper, or soft and multi-fingered hands. The choice depends on object shape, surface and weight.
**Usage:** "Boxes are fine with the vacuum gripper; the bags need the parallel-jaw one."
**Related:** End Effector, robot arm, grasp planning, force control
**Plain:** The robot's hand: the part on the end of an arm that picks things up, by pinching or by suction.
**Simple:** A claw machine's claw pinches a toy; a suction cup lifts a sheet of glass.

### OpenCV (Open Source Computer Vision Library)
**Meaning:** An open-source computer vision library in C++ with Python bindings, providing image processing, camera calibration, feature detection, stereo, tracking and DNN inference. A standard building block in robot perception.
**Usage:** "Calibrate the camera with OpenCV's checkerboard routine before trusting the depth."
**Related:** camera calibration, perception stack, feature detection, image processing
**Plain:** A free collection of ready-made tools for programs that need to work with images and video, like finding edges or faces.
**Simple:** Like a well-stocked photo lab that any program can use to crop, sharpen and spot things in pictures.

### camera intrinsic matrix (K matrix)
**Meaning:** The 3x3 matrix holding a camera's focal lengths in pixels, principal point and skew, mapping points in camera coordinates to pixel coordinates. Combined with extrinsic rotation and translation it forms the 3x4 projection matrix P = K[R|t].
**Usage:** "Use the K matrix from calibration to back-project depth pixels into 3D points."
**Related:** Pinhole Camera Model, Intrinsic Calibration, Extrinsic Calibration, Perspective-n-Point (PnP)
**Plain:** A small table of numbers describing a camera's lens and sensor, used to work out where a 3D point will appear in the picture.
**Simple:** Like knowing a projector's zoom and centering, so you can predict exactly where a slide will land on the wall.

### ground segmentation (ground plane removal)
**Meaning:** Separating ground points from obstacle points in a LiDAR or depth point cloud, often by plane fitting with RANSAC or by slope-based grid methods, so obstacle detection and mapping ignore the road or floor.
**Usage:** "Ground segmentation fails on the ramp, so the costmap marks the slope as an obstacle."
**Related:** Point Cloud, RANSAC, LiDAR, elevation map
**Plain:** Separating out the floor or road in a 3D scan so the robot only pays attention to real obstacles.
**Simple:** Like ignoring the tabletop in a photo so you can count the cups sitting on it.

### infrared proximity sensor (IR sensor)
**Meaning:** A low-cost sensor that emits infrared light and measures its reflection to detect nearby objects or estimate short distances, often by triangulation. It is sensitive to surface color and sunlight.
**Usage:** "The IR proximity sensors stop the vacuum at the stairs, but black carpet fools them."
**Related:** ultrasonic sensor, Time of Flight (ToF), bumper, mobile robot
**Plain:** A cheap sensor that sends out invisible light and watches for it to bounce back, to tell if something is close.
**Simple:** Like the sensor on a hand dryer or automatic tap that notices your hand underneath.

### Point Cloud Library (PCL)
**Meaning:** An open-source C++ library for 2D and 3D point cloud processing, providing filtering, downsampling, normal estimation, segmentation, feature extraction, registration such as ICP, and surface reconstruction.
**Usage:** "Downsample with PCL's voxel grid filter before running ICP."
**Related:** Point Cloud, ICP (Iterative Closest Point), Voxel Grid, OpenCV
**Plain:** A free software toolkit for working with 3D scans made of millions of points: cleaning them, aligning them and finding shapes.
**Simple:** Like a photo editor, but for 3D dot clouds instead of flat pictures.

### radar (mmWave radar)
**Meaning:** A sensor that emits radio waves and measures reflections to get range, angle and radial velocity through the Doppler effect. Automotive and robot radars use millimeter-wave bands and keep working in rain, fog, dust and darkness.
**Usage:** "Radar gives us velocity directly and still works in fog when the LiDAR goes blind."
**Related:** LiDAR, Sensor Fusion, bird's-eye view (BEV), Field of View (FOV)
**Plain:** A sensor that sends out radio waves and listens for echoes to find objects and how fast they move, even in bad weather.
**Simple:** Like the police speed gun pointed at passing cars, which works even in the dark.

### RTK GNSS (real-time kinematic positioning)
**Meaning:** A satellite positioning technique that uses carrier-phase measurements plus correction data from a nearby base station or network to reach centimeter-level accuracy in real time, instead of the meter-level accuracy of standalone GNSS.
**Usage:** "The mower needs RTK; plain GPS wanders a meter and it cuts the flower bed."
**Related:** GNSS / GPS, Sensor Fusion, Localization, INS (Inertial Navigation System)
**Plain:** An upgraded satellite positioning method that uses correction signals from a nearby fixed station to pin down location to within a couple of centimeters.
**Simple:** Normal phone GPS knows which house you're at; RTK knows which floor tile you're on.

### ultrasonic sensor (sonar)
**Meaning:** A sensor that sends an ultrasonic pulse and times its echo to measure distance to nearby objects. It is cheap and sees glass, but has a wide beam, low resolution and suffers from soft or angled surfaces.
**Usage:** "Add ultrasonic sensors at the front; the LiDAR misses the glass doors."
**Related:** infrared proximity sensor, Time of Flight (ToF), LiDAR, underwater robot
**Plain:** A sensor that sends out a high-pitched sound you can't hear and times the echo to measure how far away something is.
**Simple:** Like a bat finding walls in the dark, or a car's parking sensor beeping faster as you near the wall.

### 6D object pose estimation
**Meaning:** Estimating an object's 3D position and 3D orientation relative to a camera or robot from images, depth or point clouds, using model matching or learned networks, so a robot can grasp or place it.
**Usage:** "6D pose estimation is off by ten degrees on the symmetric parts, so the grasp misses."
**Related:** pose, bin picking, Perspective-n-Point (PnP), grasp pose
**Plain:** Working out exactly where an object is and which way it's turned, from a camera image or 3D scan.
**Simple:** Like glancing at a mug on a table and knowing where it is and which way its handle points.

### barometer (barometric altimeter)
**Meaning:** A pressure sensor that estimates altitude from atmospheric pressure, used in drones and flight controllers for height hold. It drifts with weather and is disturbed by propeller airflow, so it is fused with other sensors.
**Usage:** "Cover the barometer with foam; prop wash makes the altitude hold bounce."
**Related:** flight controller, Sensor Fusion, IMU (Inertial Measurement Unit), drone
**Plain:** A sensor that measures air pressure to estimate how high a drone is flying.
**Simple:** Like your ears popping in a lift: air pressure changes as you go up, and the sensor measures it.

### battery management system (BMS, state of charge)
**Meaning:** Electronics and software that monitor and protect a battery pack, tracking cell voltages, current and temperature, balancing cells and estimating state of charge (SoC) and health, so a robot can plan when to return to charge.
**Usage:** "The BMS reports 15 percent state of charge, so the scheduler sends the robot to the dock."
**Related:** Health Monitoring, Failsafe, mobile robot, Thermal Limit
**Plain:** The part of a robot that watches over its battery, keeping it safe and estimating how much charge is left.
**Simple:** Like a phone's battery percentage plus the circuit that stops it overheating or draining too far.

### bird's-eye view (BEV)
**Meaning:** A top-down 2D representation of the area around a vehicle or robot, into which camera, LiDAR and radar features are projected, making fusion, detection and planning easier in a single common frame.
**Usage:** "The BEV network lifts all six camera views into one grid around the car."
**Related:** Sensor Fusion, Occupancy Grid, Costmap, radar
**Plain:** A view of the surroundings drawn as if seen from directly above, combining all the robot's sensors into one map.
**Simple:** Like a parking camera showing your car from above, with everything around it on one screen.

### bumper sensor (contact sensor)
**Meaning:** A switch or pressure strip that triggers when the robot physically touches something, used as a last-resort collision detector that stops or reverses motion.
**Usage:** "If the bumper sensor trips, cut motor power and back off ten centimeters."
**Related:** infrared proximity sensor, Emergency Stop (E-Stop), Safety-Rated Stop, mobile robot
**Plain:** A touch sensor on the edge of a robot that tells it when it has bumped into something.
**Simple:** Like a robot vacuum gently hitting a chair leg, then turning away.

### end-of-arm tooling (EOAT, end effector tool)
**Meaning:** The tools mounted on a robot arm's flange to do the actual work, such as grippers, vacuum cups, welding torches, screwdrivers or sensors, often swapped automatically with tool changers.
**Usage:** "Design the EOAT so one vacuum cup handles both box sizes."
**Related:** End Effector, gripper, TCP (Tool Center Point), Tool Frame
**Plain:** Whatever tool is attached to the end of a robot arm, like a grabber, suction cup or welding torch.
**Simple:** Like swapping heads on a power drill: same drill, different bit for each job.

### event camera (dynamic vision sensor, DVS)
**Meaning:** A vision sensor whose pixels independently and asynchronously report brightness changes as timestamped events instead of full frames, giving microsecond latency, very high dynamic range and no motion blur.
**Usage:** "The event camera tracks the spinning rotor without blur, where the normal camera smears."
**Related:** Global Shutter, Frame Rate, Visual Odometry, Rolling Shutter
**Plain:** A special camera that only reports pixels that change, rather than full pictures, so it reacts almost instantly to motion.
**Simple:** Like a guard who only shouts when something moves, instead of describing the whole room every second.

### gimbal (camera gimbal)
**Meaning:** A motorized mount that rotates a camera or sensor around one to three axes, using an IMU and control loop to cancel vehicle motion and keep the view steady or pointed at a target.
**Usage:** "The three-axis gimbal keeps the inspection camera level while the drone banks."
**Related:** drone, IMU (Inertial Measurement Unit), gimbal lock, flight controller
**Plain:** A motorized holder that keeps a camera steady and pointed in one direction even when whatever carries it shakes or tilts.
**Simple:** Like a chicken's head staying perfectly still while its body is moved around.

### lane detection
**Meaning:** Detecting lane markings and lane boundaries from camera images, using classic edge and curve fitting or neural networks, to support lane keeping and localization in driving systems.
**Usage:** "Lane detection loses the line in snow, so we fall back on the HD map."
**Related:** HD map, OpenCV, bird's-eye view (BEV), Localization
**Plain:** Software that finds the painted lines on a road in a camera image so a car knows where its lane is.
**Simple:** Like a driver watching the painted lines to stay centered in their lane.

### soft robotics
**Meaning:** The design of robots from compliant, deformable materials such as silicone or fabric, often driven by air pressure, cables or smart materials. They adapt to object shapes and are safer around people but are harder to model and control.
**Usage:** "The soft robotics gripper picks tomatoes without bruising them."
**Related:** Pneumatic Actuator, gripper, Artificial Muscle, Variable Stiffness Actuator (VSA)
**Plain:** Building robots out of bendy, squishy materials instead of rigid metal, so they can handle delicate things and work safely around people.
**Simple:** Like a robot hand made of balloons that gently wraps around a ripe peach.

### stereo rectification
**Meaning:** Warping a pair of stereo images with their calibration so corresponding epipolar lines become horizontal and aligned row by row, which reduces stereo matching to a one-dimensional search along each row to compute disparity.
**Usage:** "Rectify the stereo pair first, otherwise block matching searches the wrong rows."
**Related:** Stereo Camera, Disparity, epipolar geometry, Camera Calibration
**Plain:** Adjusting the two images from a pair of cameras so that matching points line up on the same row, making depth easier to compute.
**Simple:** Like straightening two photos of the same scene so the horizons line up before comparing them.

### thermal camera (infrared thermography)
**Meaning:** A camera that images long-wave infrared radiation to show surface temperatures, working in darkness and smoke. Robots use it for inspection, search and rescue and detecting people or overheating equipment.
**Usage:** "The inspection robot's thermal camera flags the transformer running 20 degrees hot."
**Related:** infrared proximity sensor, Sensor Fusion, Camera Calibration, Field of View (FOV)
**Plain:** A camera that sees heat instead of light, showing which things are warm or cold, even in the dark.
**Simple:** Like the colorful heat pictures that show a person glowing orange against a cold blue wall.

### quasi-direct drive (QDD, proprioceptive actuator)
**Meaning:** A strong, flat motor with a low gear ratio, typically around 6:1 to 10:1. It stays easy to back-drive and lets joint torque be estimated from current, which suits legged robots; precision and holding torque are lower than with high-ratio gears.
**Usage:** "The leg uses quasi-direct drive so it can take the landing impact."
**Related:** backdrivability, Direct Drive, legged robot, Torque Constant
**Plain:** A robot joint with a strong motor and very little gearing. It gives way when pushed, so it copes well with bumps.
**Simple:** Landing with loose knees instead of locked legs.

### cycloidal drive (cycloidal gearbox, RV reducer)
**Meaning:** A compact gearbox in which an eccentric disc rolls inside a ring of pins, giving high reduction, low backlash and strong shock resistance. The larger joints of industrial robots often use it, in a two-stage form called RV reducer.
**Usage:** "The base joint takes the shocks, so use a cycloidal drive there and strain-wave gears in the wrist."
**Related:** Harmonic Drive, Planetary Gearbox, Backlash, Gear Ratio
**Plain:** A strong, compact gearbox with a wobbling disc inside. It copes well with hard knocks.
**Simple:** A coin rolling around inside a cup and turning only a little with each lap.

### backdrivability
**Meaning:** How easily a joint can be moved from its output side, by pushing the arm. Low gearing and low friction improve it; it helps with safe contact and hand guiding, but the joint may drop when power fails unless a brake holds it.
**Usage:** "The arm isn't backdrivable, so hand guiding needs the torque sensors."
**Related:** quasi-direct drive, Hand Guiding, holding brake, Series Elastic Actuator
**Plain:** How easily you can push a robot's joint by hand and have the motor turn along.
**Simple:** A bicycle wheel spins at a touch, while a screw won't turn however hard you push it.

### holding brake (fail-safe motor brake)
**Meaning:** A brake, usually spring-applied and electrically released, that holds a joint in place when power is off. It is meant for holding, not for stopping a moving axis again and again, which wears it out.
**Usage:** "The vertical axis sinks at power-off, so the holding brake is worn."
**Related:** Safe Torque Off, backdrivability, Servo Motor, Gravity Vector
**Plain:** A brake that closes by itself when the power goes, so the arm doesn't fall.
**Simple:** A truck's parking brake that clamps shut when the air pressure is lost.

### commutation (trapezoidal, sinusoidal)
**Meaning:** Switching current between motor windings so the magnetic field keeps pulling the rotor. Brushed motors do it mechanically; brushless ones need electronics and rotor position, in simple six-step form or smooth sinusoidal control.
**Usage:** "The motor buzzes but doesn't turn, the commutation offset is wrong."
**Related:** BLDC Motor, FOC, Hall Effect Sensor, DC Brushed Motor
**Plain:** Turning the right coils of a motor on at the right moment so that it keeps spinning.
**Simple:** Pushing a merry-go-round: you must shove at the right moment, every time.

### cogging torque
**Meaning:** A jerky torque in permanent magnet motors caused by magnets being attracted to the iron teeth, even with no current. It disturbs slow, precise motion; skewed or slotless designs and software compensation reduce it.
**Usage:** "You can feel the cogging torque if you turn the shaft by hand."
**Related:** PMSM, BLDC Motor, FOC, Direct Drive
**Plain:** Tiny magnetic bumps you feel when turning a motor slowly by hand.
**Simple:** The clicks you feel when turning the dial of an old radio.

### microstepping
**Meaning:** Driving a stepper motor with graded coil currents so it stops between its full steps. Motion becomes smoother and quieter, but the torque per microstep is small, so real accuracy does not improve by the same factor.
**Usage:** "Use 16x microstepping for less noise, not for sixteen times the accuracy."
**Related:** Stepper Motor, Motor Driver, Torque Limit, missed steps
**Plain:** Moving a step-by-step motor in much smaller steps, so it runs more smoothly and quietly.
**Simple:** A light dimmer instead of a plain on and off switch.

### missed steps (step loss, StallGuard)
**Meaning:** Steps a stepper motor was told to take but did not, because the load or acceleration was too high. Without an encoder the controller does not notice and every later position is off; some drivers can detect a stall from the motor current.
**Usage:** "The print shifted halfway, the Y axis lost steps."
**Related:** Stepper Motor, microstepping, Homing, Open Loop
**Plain:** The motor was told to move but couldn't. The machine now believes it is somewhere it isn't.
**Simple:** Counting stairs in the dark and missing one: from then on, your number is wrong.

### regenerative braking (brake resistor, brake chopper)
**Meaning:** Turning motion back into electricity when a motor slows down. The energy must go into the battery or a brake resistor, otherwise the bus voltage climbs until the drive shuts down with an overvoltage fault.
**Usage:** "It trips on hard stops, the supply can't absorb the regenerative braking."
**Related:** Bus Voltage, Servo Drive, H-Bridge, battery management system
**Plain:** A braking motor acts as a generator. The electricity it makes has to go somewhere.
**Simple:** A bike dynamo: it lights the lamp and makes you slower at the same time.

### KV rating (motor velocity constant)
**Meaning:** The no-load speed of a brushless motor per volt, in rpm per volt. A low KV motor turns slower but gives more torque per amp, which suits big propellers; it has nothing to do with kilovolts.
**Usage:** "For ten-inch props take around 900 KV, that 2300 KV motor will burn."
**Related:** Torque Constant, BLDC Motor, No-Load Speed, drone
**Plain:** A number telling how fast a motor spins for each volt it gets.
**Simple:** A small whisk whirls fast through cream, a big dough hook turns slowly but with force.

### ball screw and lead screw
**Meaning:** Two ways to turn rotation into straight motion. A lead screw slides on its thread, is cheap and often holds its position by itself; a ball screw rolls on balls, is efficient and precise, but can be driven backwards by the load.
**Usage:** "With a ball screw on the Z axis you need a brake, a lead screw would hold."
**Related:** Linear Actuator, Backlash, backdrivability, holding brake
**Plain:** A turning threaded rod pushes a part along a straight line. The version with small balls runs more easily.
**Simple:** A glue stick: twist the bottom and the stick moves up.

### slip ring
**Meaning:** A rotating electrical contact that passes power and signals between a fixed and an endlessly turning part, as in spinning lidars. The sliding contacts wear and can add noise, so some designs use wireless links instead.
**Usage:** "The data drops once per turn, the slip ring is worn."
**Related:** Mechanical LiDAR, Rotary Actuator, Encoder, gimbal
**Plain:** A connection that lets electricity through while one side keeps spinning, without twisting the cable.
**Simple:** The swivel on a dog leash that stops it from tangling.

### hobby servo (RC servo, servo pulse)
**Meaning:** A small motor with gears, position feedback and control electronics in one case. A repeating pulse of about 1 to 2 ms sets the angle, usually within roughly 180 degrees; continuous rotation versions treat it as speed instead.
**Usage:** "Power the servos separately, they reset the Arduino when they all move at once."
**Related:** Servo Motor, PWM, Arduino, smart servo
**Plain:** A small motor you can tell which angle to turn to. Model planes and beginner robots use it.
**Simple:** A clock hand you can order to point at three.

### smart servo (Dynamixel, bus servo)
**Meaning:** A servo with its own controller and a daisy-chained serial bus, reporting position, speed, load and temperature. Many research arms use them; each unit needs a unique ID before they are chained together.
**Usage:** "Two servos still have ID 1, set them one at a time before you chain them."
**Related:** hobby servo, RS-485, Daisy chain, LeRobot
**Plain:** A motor that not only obeys but also reports its position, effort and temperature.
**Simple:** A colleague who does the task and also tells you how it went.

### proprioception (proprioceptive vs exteroceptive sensing)
**Meaning:** Sensing the robot's own state, such as joint angles, torques and body motion, as opposed to exteroceptive sensors like cameras and lidar that observe the surroundings. Some robots walk stably on proprioception alone.
**Usage:** "In tall grass the cameras are useless, so it walks on proprioception."
**Related:** IMU, Encoder, Force-Torque Sensor, privileged learning
**Plain:** The robot's sense of its own body: where its joints are and how hard they push.
**Simple:** Touching your nose with your eyes closed.

### hardware-triggered camera (trigger sync, strobe)
**Meaning:** A camera whose exposure starts on an electrical signal instead of a software command. Several cameras, lights or an IMU can then capture the same instant, which software timestamps alone cannot guarantee.
**Usage:** "Switch to hardware triggering, the stereo pair is 12 milliseconds apart."
**Related:** Time Synchronization, Global Shutter, stereo rectification, conveyor tracking
**Plain:** A signal wire tells the camera exactly when to take the picture, so all cameras shoot together.
**Simple:** A starting pistol: every runner reacts to the same bang.

### lidar deskewing (motion distortion correction)
**Meaning:** Correcting a lidar scan for the robot's own movement while the scan was being taken. Each point is shifted using IMU or odometry data; without it walls bend and scan matching gets worse at speed.
**Usage:** "The walls look curved in fast turns because deskewing is off."
**Related:** Point Cloud, LiDAR Odometry, IMU, Scan Matching
**Plain:** A scan takes a moment, and the robot moves meanwhile. This step straightens the distorted result.
**Simple:** Straightening a panorama photo that got wavy because your hand moved.

### counts per revolution (CPR, PPR, encoder ticks)
**Meaning:** How many counts an encoder gives per shaft turn. Datasheets mix PPR, pulses on one channel, with CPR, which often counts all four edges, so a confusion makes odometry wrong by a factor of four.
**Usage:** "It drives four times too far, you used PPR where the code expects CPR."
**Related:** Encoder Resolution, Quadrature Encoder, Wheel Odometry, Gear Ratio
**Plain:** How many ticks a sensor gives for one full turn. Mixing up two ways of counting gives wrong distances.
**Simple:** Counting a dozen eggs as twelve boxes: the number is right, the unit isn't.
