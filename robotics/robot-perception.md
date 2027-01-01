# Robot perception

How robots see and make sense of their surroundings.

### computer vision
**Meaning:** Methods that extract information from camera images so a robot can act on it, such as locating parts, reading markers, estimating motion or spotting people. On robots it must work in changing light and in time for control.
**Usage:** "We replaced the fixed jig with computer vision, so parts can arrive in any orientation."
**Related:** OpenCV, object detection, visual servoing, machine vision
**Plain:** Software that lets a robot understand pictures from its cameras.
**Simple:** A sorting arm looks at a belt, finds the green bottles and reaches for them.

### camera (robot camera)
**Meaning:** An image sensor mounted on the robot or above its workspace, used for navigation, grasping, inspection or remote viewing. Its placement, lens, shutter type and calibration decide what the software can measure.
**Usage:** "Move the robot camera off the wrist, it loses sight of the part right before grasping."
**Related:** Depth Camera, Stereo Camera, Extrinsic Calibration, Field of View (FOV)
**Plain:** The robot's eye, which takes pictures that software uses to guide its actions.
**Simple:** A reversing camera shows the driver what is behind the car, just as a robot camera shows what's ahead.

### depth (depth value)
**Meaning:** The distance from a camera to the surface seen at a pixel, usually measured along the viewing axis and not along the slanted ray. With camera intrinsics it turns a pixel into a 3D point.
**Usage:** "The depth value at the box center reads zero, which means no measurement, not zero distance."
**Related:** depth map (depth image), Depth Camera, Disparity, camera intrinsic matrix
**Plain:** How far away a particular spot in the picture is.
**Simple:** A photo shows a cup and a wall. Depth says the cup is one step away and the wall four.

### depth map (depth image)
**Meaning:** An image in which every pixel stores a distance instead of a color. Robots use it to detect obstacles and build point clouds, and must handle holes where shiny, dark or very near surfaces give no reading.
**Usage:** "Align the depth image to the color frame before you look up the mask pixels."
**Related:** depth (depth value), Point Cloud, RGB-D Camera, stereo matching
**Plain:** A picture where each dot tells how far away that part of the scene is.
**Simple:** A relief map shows height for every spot. A depth map shows distance for every spot.

### resolution (camera resolution)
**Meaning:** The number of pixels in a camera image. More pixels reveal small or distant things, but need more bandwidth and processing, which can lower frame rate and add delay, so robots often downscale.
**Usage:** "Drop the camera resolution, the detector can't keep up and stale frames are worse than coarse ones."
**Related:** Frame Rate, perception latency, Field of View (FOV), Angular Resolution
**Plain:** How much detail a camera picture has.
**Simple:** A large jigsaw of the same scene shows finer details but takes much longer to put together.

### calibration target (checkerboard)
**Meaning:** A flat board with a precisely known pattern, such as a checkerboard or marker grid, photographed from many angles so software can compute lens parameters and sensor positions.
**Usage:** "Glue the checkerboard to something flat, a warped calibration target ruins the result."
**Related:** Camera Calibration, reprojection error, Intrinsic Calibration, fiducial markers
**Plain:** A printed pattern of known size that helps the software learn how a camera distorts and measures.
**Simple:** Holding a ruler in a photo lets you work out how big everything else is.

### object detection
**Meaning:** Finding objects in camera or lidar data and reporting each one's class, position as a box and confidence. Robots use it to pick items, avoid people and choose where to go.
**Usage:** "Object detection works in the lab but misses pallets that are wrapped in black film."
**Related:** YOLO, instance segmentation, confidence score, 3D object detection (3D bounding box)
**Plain:** The robot spotting what things are in view and drawing a box around each.
**Simple:** A photo app putting squares around faces, but for boxes, chairs and people in the robot's path.

### YOLO
**Meaning:** You Only Look Once, a family of object detectors that predict all boxes and classes in one pass over the image. Its speed makes it a common choice on robots with limited onboard computers.
**Usage:** "Run the small YOLO model on the Jetson and keep the larger one for offline labeling."
**Related:** object detection, TensorRT, inference (onboard inference), confidence threshold
**Plain:** A popular, fast program that finds and names objects in camera pictures.
**Simple:** Glancing once at a table and naming everything on it, instead of inspecting one spot at a time.

### instance segmentation
**Meaning:** Labeling which pixels belong to each individual object, so two touching boxes get two separate masks. Robot picking uses the masks to isolate one item's points before choosing a grasp.
**Usage:** "Instance segmentation merges the two bags into one, so the gripper aims between them."
**Related:** semantic segmentation, object detection, bin picking, grasp pose
**Plain:** The robot outlines every single object separately, even when several of the same kind touch.
**Simple:** Coloring each apple in a pile a different color so you can tell where one ends.

### semantic segmentation
**Meaning:** Assigning a class to every pixel, such as floor, wall, grass or person, without separating individual objects. Mobile robots use it to decide which surfaces are drivable and which areas to avoid.
**Usage:** "Semantic segmentation marks the wet lawn as grass, so the planner keeps to the path."
**Related:** instance segmentation, free space detection (drivable area), traversability, semantic mapping
**Plain:** The robot colors every part of a picture by what kind of thing it is.
**Simple:** A coloring book where all sky is blue and all road gray, no matter how many pieces there are.

### open-vocabulary detection
**Meaning:** Detecting objects named by free text at run time, without training a class for each. Robots use it to follow requests like finding a red toolbox, though precision is often lower than with a detector trained on those items.
**Usage:** "Open-vocabulary detection found the stapler from the prompt, but it also grabbed a hole punch."
**Related:** object detection, VLA (vision-language-action model), foundation model for vision (SAM, DINO)
**Plain:** You describe what to look for in your own words and the robot tries to find it.
**Simple:** Asking a helper for "the blue mug with a chipped handle", even though nobody showed them that mug before.

### foundation model for vision (SAM, DINO)
**Meaning:** A large pretrained vision model reused for many robot tasks with little or no extra training. SAM segments objects from prompts such as points or boxes, and DINO provides general image features for matching and recognition.
**Usage:** "Feed the detector box into SAM to get a clean mask, no custom training needed."
**Related:** instance segmentation, open-vocabulary detection, robot foundation model, template matching
**Plain:** A big, broadly trained image program that a robot can use for new jobs right away.
**Simple:** Someone who has seen countless objects can trace the outline of a gadget they can't even name.

### free space detection (drivable area)
**Meaning:** Identifying the region around a robot or vehicle that is clear and suitable to move into, from camera, lidar or depth data. It catches unknown obstacles that an object detector has no class for.
**Usage:** "Free space detection treats the reflection on the wet floor as a hole."
**Related:** semantic segmentation, obstacle detection, costmap, ground segmentation
**Plain:** Working out which ground in front of the robot is open to drive on.
**Simple:** Crossing a messy room, you look for bare floor to step on more than naming each thing lying around.

### obstacle detection
**Meaning:** Finding anything in or near the robot's path that it must not hit, from lidar, depth, sonar or camera data, whether or not it can be named. Results go into the costmap or trigger slowing and stopping.
**Usage:** "Obstacle detection misses the table top, the 2D lidar only sees the legs."
**Related:** dynamic obstacle, negative obstacle (cliff detection), costmap, Safety Scanner
**Plain:** The robot noticing things that are in its way.
**Simple:** A parking sensor beeps at a post without caring that it is a post.

### dynamic obstacle
**Meaning:** Something that moves, such as a person, forklift or pet. The robot must estimate its velocity and predict where it will be, and clear its old position from the map, or it will plan around ghosts.
**Usage:** "Each dynamic obstacle leaves a trail in the costmap, check the clearing settings."
**Related:** obstacle detection, trajectory prediction, Velocity Obstacle, object tracking
**Plain:** A moving thing the robot has to watch and plan around.
**Simple:** A parked bike you just walk around. A rolling one you have to judge where it's heading.

### negative obstacle (cliff detection)
**Meaning:** A hazard below floor level, such as stairs, a loading dock edge or a hole. Forward-looking 2D lidar cannot see it, so robots use downward distance sensors or depth cameras to notice missing ground.
**Usage:** "Test cliff detection at the dock edge with the black floor, dark surfaces can read as drops."
**Related:** obstacle detection, infrared proximity sensor, elevation map, keepout map filter
**Plain:** Spotting places where the floor drops away, so the robot doesn't fall.
**Simple:** A robot vacuum peeks under its front edge and backs away from the top of the stairs.

### pedestrian detection (person detection)
**Meaning:** Finding people in camera, lidar or thermal data so a robot or car can slow, stop or give room. It must cope with partial views, unusual poses and darkness, and ordinary detectors are not safety-rated protection.
**Usage:** "Person detection loses people who crouch behind carts, don't rely on it for the safety stop."
**Related:** human pose estimation (skeleton tracking), false negative (missed detection), Safety Scanner, social navigation
**Plain:** The robot or car recognizing that a human is nearby.
**Simple:** A driver notices feet under a parked van and expects someone to step out.

### traffic sign and light recognition
**Meaning:** Detecting road signs and traffic lights in camera images, reading their meaning and deciding which lane each applies to, often helped by a high-definition map of where they should be.
**Usage:** "Traffic light recognition picked the turn arrow for the straight lane."
**Related:** HD map, object detection, behavior planner, lane detection
**Plain:** A self-driving car reading signs and signals the way a driver would.
**Simple:** At a big junction you must spot which of several lights is meant for your lane.

### object tracking
**Meaning:** Following one chosen object from frame to frame, predicting where it will be and matching new measurements to it. This yields its speed and bridges brief gaps in detection. Multi-object tracking extends this to everything in view and keeps the identities apart.
**Usage:** "With object tracking the arm follows the part even when the detector skips a frame."
**Related:** multi-object tracking, track ID, Kalman Filter, optical flow
**Plain:** The robot keeping its eye on one thing as it moves.
**Simple:** Following one bird across the sky, even when it passes behind a tree for a moment.

### track ID
**Meaning:** A number assigned to a tracked object so later detections can be recognized as the same one. An ID switch, when two objects trade or get new numbers, corrupts speed estimates and counts.
**Usage:** "The track ID changes every time the forklift passes behind the pillar."
**Related:** object tracking, data association, occlusion, multi-object tracking
**Plain:** A label number that stays with each moving thing the robot follows.
**Simple:** Runners wear bib numbers so you know who is who at every checkpoint.

### camera-lidar fusion
**Meaning:** Combining camera appearance with lidar distance by projecting one into the other using calibrated mounting positions and aligned timestamps. Detections gain accurate 3D position, and errors in calibration or timing shift labels onto the wrong points.
**Usage:** "Camera-lidar fusion puts the pedestrian label on the wall behind, the extrinsics are off."
**Related:** Sensor Fusion, Extrinsic Calibration, Time Synchronization, early vs late fusion
**Plain:** Using a camera to see what something is and a laser scanner to know how far it is.
**Simple:** One friend with sharp eyes names the object, another with a tape measure says how far.

### early vs late fusion
**Meaning:** Early fusion combines raw data or features from several sensors before deciding, letting a model use weak clues jointly. Late fusion merges each sensor's finished detections, which is simpler to debug and survives one sensor failing more gracefully.
**Usage:** "Early vs late fusion: we stay late so the radar still works when the camera is blinded."
**Related:** camera-lidar fusion, Sensor Fusion, bird's-eye view, Redundancy
**Plain:** Either mix all sensor information first and then judge, or judge each separately and compare the answers.
**Simple:** Detectives can pool all clues on one table, or each form a theory and then vote.

### 3D object detection (3D bounding box)
**Meaning:** Estimating each object's class, position, size and heading in space, shown as an oriented box. It works on lidar, camera or fused data and is the usual input to tracking and prediction in driving.
**Usage:** "The 3D bounding box heading flips on parked cars, so the predictor thinks they'll reverse."
**Related:** object detection, 6D object pose estimation, bird's-eye view, object tracking
**Plain:** Finding where objects are in real space, how big they are and which way they face.
**Simple:** Packing a moving van in your head: each item is a box with a size, a spot and a direction.

### occupancy network (occupancy prediction)
**Meaning:** A neural network that predicts for each cell of 3D space around a vehicle or robot whether it is filled, often from cameras. It represents odd-shaped obstacles that box detectors have no class for.
**Usage:** "The occupancy network catches the overhanging crane arm that no detector class covers."
**Related:** Voxel Grid, free space detection (drivable area), bird's-eye view, OctoMap
**Plain:** A trained program that guesses which bits of space around the robot have something in them.
**Simple:** Filling an imagined grid of small cubes around you: solid or empty, whatever the thing is.

### point cloud segmentation
**Meaning:** Dividing the 3D points from lidar or depth cameras into meaningful groups, such as ground, walls and separate objects, by geometry or a learned model.
**Usage:** "Point cloud segmentation lumps the curb in with the ground, so tune the height threshold."
**Related:** ground segmentation, clustering (Euclidean clustering), plane segmentation, Point Cloud Library
**Plain:** Sorting a cloud of measured dots into which belong to the floor and which to things.
**Simple:** Sorting a box of mixed building bricks into piles that belong together.

### clustering (Euclidean clustering)
**Meaning:** Grouping 3D points that lie within a set distance of each other into one object candidate, usually after removing the ground. Too large a distance merges neighbors, too small splits one object apart.
**Usage:** "Euclidean clustering splits the far car into three pieces, scale the tolerance with range."
**Related:** point cloud segmentation, ground segmentation, object tracking, Point Cloud Library
**Plain:** Putting dots that are close together into the same group, so each group stands for one thing.
**Simple:** From a plane at night, lights huddled together look like one village.

### voxel downsampling (voxel filter)
**Meaning:** Dividing space into small cubes and replacing all points in each with one representative, often their centroid. It cuts computation and evens out density, at the cost of fine detail.
**Usage:** "Apply a voxel filter at five centimeters before ICP or it never runs in real time."
**Related:** Voxel Grid, outlier removal (statistical filter), ICP, Point Cloud
**Plain:** Thinning out a dense cloud of measured points to make it quicker to process.
**Simple:** Replacing a crowd in each floor tile with a single marker still shows where people are.

### outlier removal (statistical filter)
**Meaning:** Deleting stray points from a point cloud, for example those whose average distance to neighbors is unusually large. It reduces phantom obstacles from noise or dust but can also erase thin real objects.
**Usage:** "The statistical filter removes the speckle, but it ate the chain across the aisle too."
**Related:** voxel downsampling (voxel filter), passthrough filter (crop box), Point Cloud Library, RANSAC
**Plain:** Throwing away lonely measurements that are probably mistakes.
**Simple:** Ignoring one thermometer reading of 60 degrees among many that say 20.

### passthrough filter (crop box)
**Meaning:** Keeping only the points inside chosen limits, such as a height range or a box over the table, and discarding the rest. It is cheap and also removes the robot's own body or distant clutter.
**Usage:** "Add a crop box around the bin so the detector stops finding parts on the floor."
**Related:** voxel downsampling (voxel filter), plane segmentation (tabletop segmentation), Point Cloud
**Plain:** Looking only at measurements from the area you care about.
**Simple:** Cropping a photo to just the desk before searching it for your keys.

### surface normal
**Meaning:** The direction pointing straight out of a surface at a point, estimated from neighboring 3D points. Robots use it to aim suction cups and fingers, and to align point clouds.
**Usage:** "Approach along the surface normal, or the cup lands tilted and leaks."
**Related:** antipodal grasp, suction grasp, Point-to-Plane ICP, plane segmentation
**Plain:** An arrow sticking straight out from a surface, showing which way it faces.
**Simple:** Hold a pencil at a right angle to the cover of a tilted book: it points the way the cover faces.

### plane segmentation (tabletop segmentation)
**Meaning:** Finding the dominant flat surface in a point cloud, often with RANSAC, and removing it so the objects resting on it separate into their own clusters.
**Usage:** "Tabletop segmentation swallows flat items like cards, lower the plane distance threshold."
**Related:** RANSAC, clustering (Euclidean clustering), surface normal, grasping
**Plain:** The robot finds the table top and ignores it, so the things on it stand out.
**Simple:** Pull away the tablecloth in your mind and only the cups and plates remain.

### mesh reconstruction
**Meaning:** Building a connected triangle surface from depth scans or images of a scene or object, for collision checking, simulation or inspection. Gaps appear wherever the sensor never saw.
**Usage:** "Mesh reconstruction left the back of the part open, scan it from another side."
**Related:** TSDF / ESDF, Point Cloud, collision geometry, real-to-sim
**Plain:** Turning many measurements of an object into a solid-looking 3D shape.
**Simple:** Stretching a net over scattered tent poles to get the shape of the whole tent.

### NeRF and Gaussian splatting
**Meaning:** Two ways to learn a 3D scene from photos: a neural radiance field stores it in a network, Gaussian splatting as many soft colored blobs that render quickly. Robotics uses them for mapping and photorealistic simulation.
**Usage:** "We captured the warehouse with Gaussian splatting and render synthetic camera views from it."
**Related:** real-to-sim, mesh reconstruction, Visual SLAM, domain randomization
**Plain:** Methods that turn ordinary photos of a place into a 3D scene you can view from new angles.
**Simple:** From snapshots of a room taken all around, the computer can show you a view nobody photographed.

### template matching
**Meaning:** Locating a known part by sliding a reference image or shape over the camera image and scoring the similarity. It is fast and needs no training, but struggles with changes in scale, rotation or lighting unless handled explicitly.
**Usage:** "Template matching is enough for the washer, it always lies flat under the same light."
**Related:** machine vision, feature detector and descriptor, 2D vision guidance, OpenCV
**Plain:** Searching a picture for something that looks like an example you already have.
**Simple:** Holding a puzzle piece over the box picture until you find where it fits.

### background subtraction
**Meaning:** Comparing each new image with a model of the empty scene to mark pixels that changed. It works well with a fixed camera and steady lighting, such as checking whether a part arrived in a cell.
**Usage:** "Background subtraction fires every time the sun hits the fixture."
**Related:** machine vision, lighting conditions, obstacle detection, optical flow
**Plain:** Spotting what is new by comparing with a picture of how things look when nothing is there.
**Simple:** You notice a parcel on your doorstep because you know what the empty step looks like.

### optical flow
**Meaning:** The apparent motion of image points between consecutive frames. Robots use it to estimate their own movement, for instance a drone holding position over the ground, and to spot moving objects.
**Usage:** "Optical flow drifts over the plain white floor, there's nothing to track."
**Related:** Visual Odometry, object tracking, Feature, motion blur
**Plain:** Watching how things shift in the picture to work out what is moving and how.
**Simple:** From a train window, nearby poles rush past while far hills barely move.

### monocular depth estimation
**Meaning:** Predicting distance for each pixel from a single camera image with a trained network. It needs no extra hardware, but absolute scale can be wrong, so robots check it against other measurements before relying on it.
**Usage:** "Monocular depth estimation gets the ordering right but says the wall is a meter closer than it is."
**Related:** depth map (depth image), stereo matching, Depth Camera, distribution shift
**Plain:** Guessing how far away things are from just one ordinary picture.
**Simple:** With one eye closed you still judge distance from how big familiar things look, but you can be fooled.

### stereo matching
**Meaning:** Finding for each point in one camera image the corresponding point in a second, offset camera. The shift between them, called disparity, gives depth. Plain or repetitive surfaces are hard to match.
**Usage:** "Stereo matching fails on the blank wall, project a pattern to give it texture."
**Related:** Disparity, Stereo Camera, stereo rectification, baseline (stereo baseline)
**Plain:** Comparing two camera views of the same scene to work out distances.
**Simple:** Hold up a finger and blink each eye in turn: the nearer it is, the more it jumps.

### baseline (stereo baseline)
**Meaning:** The distance between the two cameras of a stereo pair. A wider one gives better depth accuracy far away but a larger blind zone up close and harder matching.
**Usage:** "For bin picking the stereo baseline is too wide, nothing closer than half a meter gets depth."
**Related:** Stereo Camera, Disparity, stereo matching, Extrinsic Calibration
**Plain:** How far apart the robot's two camera eyes are.
**Simple:** Surveyors judge a distant mountain better from two points far apart than from two steps apart.

### reprojection error
**Meaning:** The pixel distance between where a feature was observed and where the estimated camera model and 3D positions say it should appear. It is minimized in calibration and mapping, and a low value alone does not prove accuracy.
**Usage:** "Reprojection error is under half a pixel, but all the calibration images were taken head-on."
**Related:** Camera Calibration, Bundle Adjustment, calibration target (checkerboard), Perspective-n-Point (PnP)
**Plain:** A score for how far the computer's prediction of a point in the picture is from where it really shows up.
**Simple:** Marking where you think a dart will land, then measuring the gap to where it did.

### undistortion (image rectification)
**Meaning:** Correcting the bending that a lens adds to images, using calibrated distortion coefficients, so straight edges look straight and pixel positions can be used for measurement.
**Usage:** "Run undistortion before computing the part position, the error grows toward the corners."
**Related:** Lens Distortion, Intrinsic Calibration, stereo rectification, Fisheye Lens
**Plain:** Straightening a camera picture that the lens has warped.
**Simple:** A peephole makes a hallway look curved. This step bends it back to straight.

### motion blur
**Meaning:** Smearing when the camera or scene moves during exposure. It hurts feature tracking, marker reading and detection on moving robots, and is reduced with shorter exposures and more light.
**Usage:** "Markers vanish while turning, that's motion blur, cap the exposure time."
**Related:** Exposure, Global Shutter, lighting conditions, ring light (machine vision lighting)
**Plain:** Pictures getting smeared because something moved while the camera was taking them.
**Simple:** A snapshot of a running dog in a dim room comes out as a streak.

### lighting conditions
**Meaning:** The brightness, direction and color of light a robot's cameras work in. Shadows, glare, backlight and darkness can break detection that worked in testing, so robots need controlled light or training data covering the variation.
**Usage:** "Test under the night shift lighting conditions, the afternoon sun is gone by then."
**Related:** ring light (machine vision lighting), camera exposure lock, Thermal Camera, domain randomization
**Plain:** How the light falls on the scene, which changes what the robot can see.
**Simple:** A face lit from behind by a bright window is hard to recognize.

### ring light (machine vision lighting)
**Meaning:** A circle of LEDs around the lens that lights a part evenly from the camera's direction, giving repeatable images for inspection and measurement. Shiny parts may instead need diffuse, angled or back lighting.
**Usage:** "The ring light reflects straight off the metal lid, try low-angle lighting."
**Related:** machine vision, visual inspection (defect detection), lighting conditions, Exposure
**Plain:** A round lamp around the camera so every photo is lit the same way.
**Simple:** A dentist's headlamp always lights the spot the dentist is looking at, from nearly the same direction.

### machine vision
**Meaning:** Industrial camera systems with matched lenses and lighting that check, measure, read codes and locate parts for automation. They rely on controlled conditions to deliver repeatable pass or fail results at production speed.
**Usage:** "The machine vision station rejects the part and tells the robot which bin."
**Related:** visual inspection (defect detection), 2D vision guidance, ring light (machine vision lighting), robot cell
**Plain:** Cameras in factories that check products and tell machines where things are.
**Simple:** A checkout scanner reads the code in an instant, every time, because the item is held close under good light.

### visual inspection (defect detection)
**Meaning:** Using cameras, often moved by a robot to several views, to find scratches, missing parts or bad welds. Rules or trained models judge the images, and the accept threshold balances escaped defects against good parts rejected.
**Usage:** "Defect detection flags fingerprints as scratches, collect more examples of both."
**Related:** machine vision, confidence threshold, false positive (phantom obstacle), ring light (machine vision lighting)
**Plain:** A camera checks each product for faults, like a tireless quality inspector.
**Simple:** Turning a new mug in your hands to look for cracks before buying it.

### 2D vision guidance
**Meaning:** A camera finds a part's position and rotation in a flat plane and passes the offset to the robot, which corrects its pick. It needs camera-to-robot calibration and parts at a known height.
**Usage:** "2D vision guidance is fine on the conveyor, but stacked parts break the height assumption."
**Related:** Hand-Eye Calibration, template matching, machine vision, conveyor tracking
**Plain:** A camera looks down and tells the robot arm where a flat object lies and how it is turned.
**Simple:** Telling someone at a table "the card is a bit left and rotated", assuming it lies flat.

### transparent object problem
**Meaning:** Depth sensors often fail on glass, clear plastic and mirrors because light passes through or reflects away, leaving holes or wrong distances. Remedies include tactile checks, extra viewpoints or learned depth completion.
**Usage:** "We hit the transparent object problem: the depth image shows the table right through the beaker."
**Related:** depth map (depth image), LiDAR, suction grasp, monocular depth estimation
**Plain:** Robots have trouble seeing glass and shiny things, which can seem to be missing or in the wrong place.
**Simple:** People walk into very clean glass doors for the same basic reason: there is little to see.

### occlusion
**Meaning:** Part or all of a target being hidden by another object, the robot's own arm or itself. It causes missed detections and lost tracks, and is handled with other viewpoints or by remembering the last state.
**Usage:** "The gripper causes occlusion in the last ten centimeters, so freeze the pose estimate before that."
**Related:** object tracking, camera (robot camera), 6D object pose estimation, Field of View (FOV)
**Plain:** Something is in the way, so the robot can't see what it is looking for.
**Simple:** Your own hand covers the keyhole just as the key gets close.

### confidence score
**Meaning:** A number a model attaches to each detection expressing how strongly it supports it, often from 0 to 1. It is useful for filtering and ranking, but is not necessarily a true probability of being right.
**Usage:** "It grabbed the shadow with a confidence score of 0.9, so don't trust that number blindly."
**Related:** confidence threshold, object detection, false positive (phantom obstacle), YOLO
**Plain:** How sure the program says it is about what it found.
**Simple:** A friend says "I'm pretty sure that's Sam over there". Sometimes they're sure and still wrong.

### confidence threshold
**Meaning:** The minimum score a detection needs to be acted on. Raising it cuts false alarms but misses more real objects, so the value depends on which mistake is more costly for the task.
**Usage:** "Lower the confidence threshold for people, missing one is worse than an extra stop."
**Related:** confidence score, false positive (phantom obstacle), false negative (missed detection), object detection
**Plain:** The line that decides how sure the robot must be before it reacts.
**Simple:** A smoke alarm set very sensitive goes off from toast, set too dull it misses a real fire.

### false positive (phantom obstacle)
**Meaning:** The robot detecting something that isn't there, from sensor noise, reflections, dust or a model error. A phantom obstacle causes needless braking, detours or a robot that refuses to move.
**Usage:** "The robot stops in the empty corridor, sunlight on the floor creates a false positive."
**Related:** false negative (missed detection), outlier removal (statistical filter), confidence threshold, costmap
**Plain:** The robot thinks something is there when nothing is.
**Simple:** You flinch at a shadow that looks like a step.

### false negative (missed detection)
**Meaning:** A real object that perception fails to report, such as a dark obstacle, a person in an unusual pose or a glass wall. It can lead straight to collision, so safety relies on independent rated protection.
**Usage:** "One missed detection of a child-sized object is a release blocker, even with high average accuracy."
**Related:** false positive (phantom obstacle), confidence threshold, Redundancy, Safety Scanner
**Plain:** Something really is there, but the robot doesn't notice it.
**Simple:** Backing out of a driveway without seeing the low post behind you.

### perception latency
**Meaning:** The delay from capturing sensor data until the result reaches planning or control, including exposure, transfer and processing. A moving robot acts on the past, so data is timestamped and motion is compensated.
**Usage:** "Perception latency is 200 milliseconds, at our speed the obstacle is much closer than reported."
**Related:** Latency, Stamp, resolution (camera resolution), inference (onboard inference)
**Plain:** How old the information is by the time the robot can use it.
**Simple:** A video call with lag: you answer what the other person said a moment ago.

### inference (onboard inference)
**Meaning:** Running a trained network on the robot's own computer to get outputs from live sensor data. It avoids network delay and outages, but compute, power and heat limit model size and rate.
**Usage:** "Onboard inference must stay under the camera period or frames pile up."
**Related:** TensorRT, model quantization, perception latency, power budget
**Plain:** The robot using an already trained program by itself, without asking a distant server.
**Simple:** Doing sums in your head instead of phoning someone for each answer.

### TensorRT
**Meaning:** NVIDIA's library that optimizes a trained network for its GPUs by fusing operations and using lower precision. Robots with Jetson computers use it to run perception models faster.
**Usage:** "Export to ONNX, build a TensorRT engine on the Jetson itself and compare accuracy."
**Related:** inference (onboard inference), model quantization, Isaac ROS, YOLO
**Plain:** A tool from a graphics chip maker that makes trained programs run quicker on its chips.
**Simple:** Rewriting a recipe to fit your particular oven so dinner is ready sooner.

### model quantization
**Meaning:** Storing and computing a network's numbers in smaller formats, such as 16-bit or 8-bit, to run faster and use less memory on robot hardware. Accuracy can drop and should be rechecked on real scenes.
**Usage:** "After int8 model quantization the detector is twice as fast but misses small screws."
**Related:** TensorRT, inference (onboard inference), Quantization, perception latency
**Plain:** Using rounder numbers inside a trained program so it runs faster on a small computer.
**Simple:** Saying "about three meters" instead of "3.0417 meters" is quicker and usually good enough.

### frame drop
**Meaning:** Camera or lidar messages that are lost or skipped because processing, bandwidth or queues can't keep up. The robot then works with gaps, which can break tracking and odometry.
**Usage:** "We see frame drops once both cameras share one USB controller."
**Related:** Frame Rate, QoS mismatch, perception latency, image_transport
**Plain:** Some pictures from the camera never get processed, so the robot misses moments.
**Simple:** A choppy video call where parts of a sentence just vanish.

### camera exposure lock
**Meaning:** Fixing exposure, and often gain and white balance, instead of letting the camera adjust automatically, so images stay consistent for matching, thresholds or learned policies. It only suits reasonably stable lighting.
**Usage:** "Set a camera exposure lock before recording demos, auto mode changes colors between episodes."
**Related:** Exposure, lighting conditions, motion blur, machine vision
**Plain:** Telling the camera to keep its brightness settings the same instead of changing them on its own.
**Simple:** Turning off your phone camera's auto adjustment so a series of photos all look alike.

### traversability (terrain classification)
**Meaning:** An estimate of whether and how safely a robot can move over each patch of ground, based on slope, steps, roughness and surface type. It depends on the robot: stairs that stop a wheeled base may suit a legged one.
**Usage:** "The traversability map marks gravel as costly, not forbidden."
**Related:** off-road navigation, elevation map, costmap, semantic segmentation
**Plain:** Judging which ground the robot can safely drive or walk across.
**Simple:** A stroller handles pavement, struggles on sand and can't do stairs. A child on foot can.

### human pose estimation (skeleton tracking)
**Meaning:** Estimating the positions of body joints, such as shoulders, elbows and hands, from camera or depth data. Robots use it for handovers, gestures and anticipating movement, not as a certified safety function on its own.
**Usage:** "Skeleton tracking tells us where the worker's hand is, so the arm offers the tool there."
**Related:** pedestrian detection (person detection), gesture recognition, human-robot handover, Speed and Separation Monitoring (SSM)
**Plain:** The robot working out how a person's body is posed and where their arms and hands are.
**Simple:** Drawing a stick figure over someone in a photo, with dots at each joint.

### gesture recognition
**Meaning:** Identifying hand or body signals from camera, depth or wearable sensors and mapping them to robot commands. Gestures must be distinct from everyday movement, and stopping should not depend on them alone.
**Usage:** "Gesture recognition starts the follow mode when someone raises a flat hand."
**Related:** human pose estimation (skeleton tracking), Human-Machine Interface (HMI), Emergency Stop (E-Stop)
**Plain:** The robot understanding hand signs as instructions.
**Simple:** A crane operator follows a worker's hand signals when shouting would not carry.

### speech interface (voice control)
**Meaning:** A way to give a robot orders by talking to it. Software turns the audio into text, works out the intent and maps it to an allowed action, usually asking for confirmation before anything risky. Motor noise, distance and several people talking make this harder on robots than on phones.
**Usage:** "The voice control hears commands fine in the lab, but not while the drive motors are running."
**Related:** microphone array, wake word, intent recognition, human-robot interaction
**Plain:** You speak to the robot and it does what you asked. It first has to turn your words into text and then figure out what you meant.
**Simple:** Like telling a waiter your order: they have to hear you over the noise, understand it and repeat it back before the kitchen starts.

### auto-labeling
**Meaning:** Letting software create training labels for data recorded by robots or vehicles, for example with a large offline model that can look both forward and backward in time. People then check samples and fix uncertain cases instead of drawing every box by hand.
**Usage:** "Auto-labeling marked the whole week of drives, so the annotators only review the low-confidence frames."
**Related:** annotation, ground truth, active learning, data engine
**Plain:** A computer writes the answers onto recorded pictures and scans, such as where each person is. Humans only check and correct them.
**Simple:** A teacher lets a strong student mark the homework first, then rechecks only the answers the student was unsure about.

### dataset (robot dataset)
**Meaning:** A collection of recorded sensor data from robot runs, such as images, lidar scans, joint positions and the commands sent, usually with timestamps and labels. It is used to train perception or control models and to test software again on the same situations.
**Usage:** "We added the night runs to the dataset, otherwise the detector only ever sees the warehouse in daylight."
**Related:** rosbag, ground truth, annotation, auto-labeling
**Plain:** A dataset is a big saved pile of what robots saw and did. Engineers use it to teach the robot and to check that it still works.
**Simple:** Like a driving school's collection of dashcam videos, used both to teach new drivers and to quiz them.

### KITTI and nuScenes
**Meaning:** Two public driving datasets recorded from cars with cameras, lidar and other sensors, with labeled objects. Researchers use their fixed test tasks and scores to compare detection, tracking and localization methods. KITTI is the older one; nuScenes adds radar and a full view around the car.
**Usage:** "The detector scores well on nuScenes, but our forklift sees nothing like city traffic."
**Related:** dataset (robot dataset), benchmark, ground truth, 3D object detection
**Plain:** These are free collections of recorded car drives that researchers use to measure whose software recognizes the road best.
**Simple:** Like a standard exam that every school takes, so their results can be compared fairly.

### long tail (edge cases)
**Meaning:** The huge number of rare situations, such as a person in a costume or a mattress on the road, that each happen seldom but together happen often enough to matter. Perception often fails on them because training data holds few or no examples.
**Usage:** "Normal pallets work fine, it's the long tail of torn wrap and odd loads that stops the robot."
**Related:** edge case, out-of-distribution detection, dataset (robot dataset), disengagement
**Plain:** Strange things that rarely happen, but there are so many different ones that a robot keeps running into something new.
**Simple:** A shop clerk knows the usual questions by heart, yet every week a customer asks something nobody has asked before.

### active perception
**Meaning:** Perception in which the robot chooses its own movements to get better information, such as tilting the camera, stepping sideways around an obstruction or moving closer before deciding what an object is.
**Usage:** "Add an active perception step so the arm takes a second view when the grasp confidence is low."
**Related:** next-best-view planning, occlusion, visual servoing, sensor fusion
**Plain:** Instead of guessing from one look, the robot moves to get a better view first.
**Simple:** You can't read a label on a jar, so you turn the jar around. The robot does the same.
