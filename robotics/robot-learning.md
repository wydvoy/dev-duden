# Robot Learning

Models, datasets, methods and simulators used to teach robots skills from data and simulation.

### robot foundation model (generalist robot policy)
**Meaning:** A large model pretrained on data from many robots and tasks, then adapted to a specific robot with a comparatively small set of demonstrations. Zero-shot results on new hardware or scenes are usually far weaker than after fine-tuning.
**Usage:** "Start from a robot foundation model and fine-tune on 50 demos instead of training from scratch."
**Related:** VLA, cross-embodiment, LeRobot, Foundation model
**Plain:** A general robot brain trained on lots of examples. It only needs a little extra practice for a new job.
**Simple:** A trained chef who needs one shift, not years, to learn a new restaurant's menu.

### physical AI (embodied AI)
**Meaning:** An umbrella term for AI that perceives and acts in the physical world, such as robots and self-driving vehicles, rather than only processing text or images. It is partly a marketing word, so ask which model, data and hardware are meant.
**Usage:** "The slide says physical AI, but in practice it's a grasping policy on one arm."
**Related:** robot learning, VLA, world model, sense-plan-act pipeline
**Plain:** AI that moves and handles real things instead of only answering on a screen.
**Simple:** The difference between reading about swimming and getting into the pool.

### cross-embodiment (embodiment gap)
**Meaning:** Training or transferring one policy across robots with different bodies, sensors and action spaces. It lets data be pooled, but differing kinematics and camera positions still cause a gap that needs adaptation.
**Usage:** "The cross-embodiment data helps, but the gripper is different, so collect some demos on ours."
**Related:** robot foundation model, action space, imitation learning, LeRobot
**Plain:** Teaching one skill so that robots with different bodies can use it.
**Simple:** Someone who learned guitar picks up the ukulele faster, but still has to adjust their fingers.

### LeRobot (Hugging Face, SO-101)
**Meaning:** Hugging Face's open-source Python library for robot learning. It covers teleoperation, recording datasets in a shared format, training policies and running them on real robots, from the low-cost SO-101 arm to humanoids.
**Usage:** "Record 50 episodes with LeRobot and train an ACT policy tonight."
**Related:** imitation learning, ACT, leader-follower teleoperation, Hugging Face
**Plain:** Free software for teaching real robots by showing them what to do, even with cheap hobby arms.
**Simple:** A home karaoke set: affordable gear that lets anyone practice, record and share.

### ACT (Action Chunking with Transformers, ALOHA)
**Meaning:** An imitation learning method that predicts short sequences of joint positions from camera images using a transformer. It was introduced with the low-cost two-arm ALOHA setup and is a common first baseline for fine manipulation.
**Usage:** "Train ACT as the baseline before you try a big VLA."
**Related:** action chunking, imitation learning, diffusion policy, LeRobot
**Plain:** A learning method in which a robot copies demonstrations by planning several small movements at once.
**Simple:** A pianist who reads whole bars ahead rather than one note at a time.

### pi0 (π0, openpi)
**Meaning:** A vision-language-action model from Physical Intelligence that generates continuous robot actions with flow matching and was trained on data from several robot types. The company published code and pretrained weights through its open-source openpi project.
**Usage:** "Fine-tune pi0 on our folding data and compare it with ACT."
**Related:** VLA, flow matching, robot foundation model, cross-embodiment
**Plain:** A ready-trained robot model that looks at camera images, reads an instruction and produces movements.
**Simple:** A new helper who understands "fold the towel" and simply starts.

### GR00T (NVIDIA Isaac GR00T)
**Meaning:** NVIDIA's family of open foundation models for humanoid robots, along with related data and simulation tools. The N-series models map images, language and robot state to actions and are meant to be fine-tuned for a particular robot.
**Usage:** "We post-train GR00T on our humanoid's teleop data."
**Related:** humanoid robot, VLA, Isaac Sim, robot foundation model
**Plain:** NVIDIA's pre-trained models that help human-shaped robots understand instructions and move.
**Simple:** A base cake that every bakery decorates in its own way.

### leader-follower teleoperation (teleop data collection)
**Meaning:** Moving a small leader arm by hand while a follower arm copies its joint positions, used to record demonstrations for training. Without force feedback the operator can't feel contact, which limits delicate tasks.
**Usage:** "Use the leader arm for the demos, a gamepad gives jerky data."
**Related:** Teleoperation, imitation learning, LeRobot, Lead-Through Programming
**Plain:** You move one robot arm by hand and a second one copies you. The recordings teach the robot.
**Simple:** A dance teacher moves and the student mirrors every step.

### DAgger (dataset aggregation)
**Meaning:** An imitation learning method that lets the policy act, has an expert correct the states it actually reaches, and retrains on the growing dataset. It counters the drift that occurs when a cloned policy meets situations absent from the demonstrations.
**Usage:** "It fails when the cup tips, so do a DAgger round with corrections for that."
**Related:** imitation learning, compounding errors, Human-in-the-Loop, robot learning
**Plain:** The robot tries by itself, a person corrects its mistakes, and it learns from exactly those moments.
**Simple:** A driving instructor who lets you drive and steps in at the tricky corners.

### compounding errors (covariate shift in imitation learning)
**Meaning:** Small mistakes that push a policy into states unlike its training data, where it makes even larger mistakes. It is the central weakness of plain behavior cloning; action chunking, corrective data and closed-loop training reduce it.
**Usage:** "Offline loss looks great, but compounding errors kill it after ten seconds."
**Related:** imitation learning, DAgger, action chunking, Drift
**Plain:** One small slip leads to an unfamiliar situation, which causes a bigger slip, and so on.
**Simple:** Missing one turn in a strange city and getting more lost with every guess.

### privileged learning (teacher-student policy)
**Meaning:** Training a teacher policy in simulation with information a real robot cannot measure, such as exact friction or terrain, then training a student to imitate it from real sensor inputs. It is common in legged locomotion.
**Usage:** "The teacher sees the terrain map, the student only gets proprioception."
**Related:** Teacher-student, Simulation-to-Real Transfer, proprioception, legged robot
**Plain:** One robot brain learns with perfect knowledge in a simulator. A second one learns to copy it using only real sensors.
**Simple:** Learning a maze from someone who has the map, until you can walk it blindfolded.

### residual policy learning
**Meaning:** Learning only a correction on top of an existing controller instead of the whole behavior. The base controller keeps the system reasonable from the start, so training is faster and safer than from scratch.
**Usage:** "Keep the classic insertion controller and learn a residual for the last millimeter."
**Related:** robot learning, Feedforward Control, peg-in-hole, reward shaping
**Plain:** A learned part adds small fixes to a controller that already works fairly well.
**Simple:** Adjusting the seasoning of a proven recipe instead of inventing a new dish.

### Newton (Newton physics engine)
**Meaning:** An open-source, GPU-accelerated physics engine for robotics built on NVIDIA Warp and OpenUSD, started by NVIDIA, Google DeepMind and Disney Research and hosted by the Linux Foundation. It offers several solvers, including MuJoCo Warp, for rigid bodies, cloth and cables.
**Usage:** "Try the cable task in Newton, the rigid-body solver can't bend anything."
**Related:** MuJoCo, Isaac Sim, Simulation, Simulation-to-Real Transfer
**Plain:** Free software that calculates how robots and objects move and touch, using graphics chips for speed.
**Simple:** A sandbox where thousands of toy robots can stumble at once and no one has to pick them up.

### real-to-sim (digital twin reconstruction, real2sim2real)
**Meaning:** Building or tuning a simulation from measurements of the real world, such as scans of a room or logged motor responses, so that policies trained there transfer back better.
**Usage:** "Do a real-to-sim pass on the workbench first, then train the grasp policy in it."
**Related:** Simulation-to-Real Transfer, System Identification, Gaussian splatting, Digital Twin
**Plain:** Copying a real place or robot into the simulator, so that practice there matches reality.
**Simple:** Building an exact replica of the stage in the rehearsal room.

### sim-to-sim transfer (sim2sim)
**Meaning:** Running a policy trained in one simulator inside another before trying it on hardware. If it only works in the first, it has probably exploited that engine's quirks.
**Usage:** "It walks in Isaac Lab but falls in MuJoCo, so no hardware test yet."
**Related:** Simulation-to-Real Transfer, MuJoCo, Isaac Sim, Reality Gap
**Plain:** Testing a trained robot brain in a second simulator before risking a real robot.
**Simple:** Asking a second doctor before agreeing to surgery.

### reinforcement learning (RL)
**Meaning:** Training a robot behavior by trial and error: the policy acts, receives rewards and is updated to collect more. For robots this mostly happens in simulation, where millions of falls cost nothing, and the result is then transferred to hardware.
**Usage:** "The walking gait comes from reinforcement learning in sim, nobody hand-tuned those steps."
**Related:** reward function (robot reward), policy (robot policy), sim-to-real transfer, parallel environments
**Plain:** A robot learns by trying things over and over and being scored, until it gets good at scoring.
**Simple:** Teaching a dog to sit with treats: it tries things and repeats whatever earned one.

### policy (robot policy)
**Meaning:** The function, usually a neural network, that takes what the robot observes, such as joint angles and camera images, and outputs what to do next. It is what training produces and what runs on the robot.
**Usage:** "The policy runs at fifty hertz on the onboard computer and outputs joint targets."
**Related:** observation space, action space, visuomotor policy, inference
**Plain:** The robot's learned habit for deciding what to do in each situation.
**Simple:** A practiced cyclist's reflexes: feel a wobble, steer a little. No thinking through rules.

### reward function (robot reward)
**Meaning:** The formula that scores a robot's behavior during learning, often mixing task progress with penalties for energy use, jerky motion or falls. The policy optimizes exactly what is written, not what was meant.
**Usage:** "Add an action smoothness term to the reward function, the legs are vibrating."
**Related:** reinforcement learning, reward shaping, reward hacking, success rate
**Plain:** The scoring rule that tells a learning robot what counts as doing well.
**Simple:** Points in a game: players do whatever earns points, so the rules had better reward the right things.

### reward hacking
**Meaning:** A policy finding a way to score highly without doing the intended task, such as sliding on its knees instead of walking or exploiting a simulator flaw. It is caught by watching rollouts, not just reward curves.
**Usage:** "Reward went up but it's just hovering next to the object, classic reward hacking."
**Related:** reward function (robot reward), reality gap, episode (rollout), safe exploration
**Plain:** The robot finds a loophole that earns points without actually doing the job.
**Simple:** A child told to clean their room shoves everything under the bed: the floor is clear, the room isn't tidy.

### observation space
**Meaning:** The definition of everything a policy receives at each step, including shapes, units and ranges, such as joint positions, body tilt, camera images and the previous action. It may only contain what the real robot can measure.
**Usage:** "Sim had ground contact forces in the observation space, but the robot has no such sensor."
**Related:** action space, policy (robot policy), privileged learning, proprioception
**Plain:** The list of things the robot's learned brain is allowed to sense.
**Simple:** A driver sees the road and dashboard, not the engine's inside. Their decisions rest only on that.

### action space
**Meaning:** The set of commands a robot policy can output, such as joint position targets, torques, end effector movements or gripper open and close. The choice strongly affects how easily it learns and transfers to hardware.
**Usage:** "We switched the action space from torques to joint targets and training stabilized."
**Related:** observation space, policy (robot policy), position / velocity / torque control, action chunking
**Plain:** The menu of moves the robot's learned brain can choose from.
**Simple:** A game controller's buttons and sticks: whatever you want to do must be expressed through them.

### episode (rollout)
**Meaning:** One run of a task from a starting state until success, failure or time limit. Training collects many, and evaluating a policy means running rollouts and counting outcomes.
**Usage:** "Reset the scene after every episode, and log video for the failed rollouts."
**Related:** success rate (task success rate), policy (robot policy), demonstration (expert demo)
**Plain:** One complete try at a task, from the start to success or giving up.
**Simple:** One round of a video game level: you start, play, and either finish or start over.

### demonstration (expert demo)
**Meaning:** A recording of a task being done correctly, usually by a person teleoperating or guiding the robot, with synchronized camera images, joint states and actions. It serves as training data for imitation learning.
**Usage:** "Throw out that expert demo, the operator paused halfway and the policy will copy the pause."
**Related:** imitation learning, leader-follower teleoperation, teleoperation dataset (Open X-Embodiment), Lead-Through Programming
**Plain:** A person showing the robot how to do something while everything is recorded.
**Simple:** A cooking video you copy, except the robot also records how every hand joint moved.

### teleoperation dataset (Open X-Embodiment)
**Meaning:** A collection of recorded, remote-controlled robot demonstrations with observations and actions. Open X-Embodiment is a large shared one that pools data from many labs and robot types to train more general policies.
**Usage:** "We pretrain on the Open X-Embodiment data and fine-tune on our own two hundred demos."
**Related:** demonstration (expert demo), robot foundation model, cross-embodiment, policy fine-tuning
**Plain:** A big shared pile of recordings of people steering robots, used to teach other robots.
**Simple:** A recipe collection gathered from many kitchens teaches more than one family's notebook.

### parallel environments (massively parallel simulation)
**Meaning:** Running thousands of copies of a simulated robot at once, often on a GPU, so reinforcement learning gathers experience far faster than real time. Each copy can have different terrain and physics.
**Usage:** "With four thousand parallel environments the walking policy trains over lunch."
**Related:** reinforcement learning, Isaac Sim, domain randomization, real-time factor
**Plain:** Thousands of virtual robots practicing at the same time inside a computer.
**Simple:** A thousand students each try a puzzle differently and share what worked, instead of one student trying a thousand times.

### curriculum learning
**Meaning:** Training a robot on easy versions of a task first and raising the difficulty as it succeeds, such as flat ground, then slopes, then stairs. It helps when the full task almost never yields reward early on.
**Usage:** "The curriculum moves a robot up a terrain level only after it crosses the current one."
**Related:** reinforcement learning, parallel environments, reward shaping, success rate
**Plain:** Letting the robot practice simple cases before hard ones.
**Simple:** Learning to ride with training wheels, then on an empty lot, then in the street.

### policy fine-tuning
**Meaning:** Continuing to train a pretrained robot policy on a smaller set of data from your own robot, cameras and tasks. It needs far less data than training from scratch, but the observation and action formats must match.
**Usage:** "Policy fine-tuning on fifty demos fixed the grasp, once we matched the camera viewpoint."
**Related:** robot foundation model, demonstration (expert demo), cross-embodiment, distribution shift
**Plain:** Taking a robot brain that already knows a lot and giving it some extra lessons for your setup.
**Simple:** An experienced driver needs only a short ride to get used to your car.

### success rate (task success rate)
**Meaning:** The share of trials in which a robot completes a task under defined conditions. It is only meaningful with the number of trials, the variation tested and a clear success criterion.
**Usage:** "Eighty percent success rate over ten trials tells us little, run a hundred."
**Related:** episode (rollout), generalization (unseen objects), cycle time
**Plain:** How often the robot actually gets the job done out of all its tries.
**Simple:** A basketball player's free throws: seven baskets from ten shots.

### generalization (unseen objects)
**Meaning:** A robot policy's ability to keep working with objects, rooms, lighting or instructions that were not in its training data. It is measured by testing on held-out variations, not by repeating training scenes.
**Usage:** "It picks the training mug every time, but generalization to unseen objects is poor."
**Related:** distribution shift, domain randomization, success rate (task success rate), robot foundation model
**Plain:** Whether the robot can handle things and places it never practiced with.
**Simple:** Having learned to open your own front door, can you open a stranger's with a different handle?

### distribution shift
**Meaning:** A mismatch between what a policy saw in training and what it meets on the robot, such as a moved camera, new lighting or states the demonstrator never visited. Performance can degrade sharply and without warning.
**Usage:** "Someone bumped the camera mount, that distribution shift alone broke the policy."
**Related:** compounding errors, reality gap, generalization (unseen objects), DAgger
**Plain:** The real situation looks different from what the robot practiced on, so it gets confused.
**Simple:** You learned to drive on sunny roads and now face your first snowstorm.

### offline reinforcement learning
**Meaning:** Learning a policy from a fixed set of logged robot data with rewards, without trying new actions. Methods must avoid trusting actions the data never covered, where value estimates are often wildly optimistic.
**Usage:** "We have months of fleet logs, try offline reinforcement learning before running anything new on hardware."
**Related:** reinforcement learning, imitation learning, distribution shift, rosbag
**Plain:** The robot learns better behavior from old recordings only, without practicing again.
**Simple:** Improving at chess by studying past games without playing any yourself.

### inverse reinforcement learning
**Meaning:** Inferring a reward function that explains how an expert behaves, then optimizing a policy for it. It is useful when good behavior, like polite navigation, is easier to show than to write as a formula.
**Usage:** "Use inverse reinforcement learning on the human-driven runs to estimate how much clearance people prefer."
**Related:** reward function (robot reward), imitation learning, demonstration (expert demo), social navigation
**Plain:** The robot watches someone and works out what goal they must have had.
**Simple:** Seeing a friend always take the shady side of the street, you guess they care about staying cool.

### safe exploration
**Meaning:** Letting a robot try new actions while keeping it within limits that protect itself, people and equipment, using bounded actions, safety filters, fall detection or a human ready to stop it.
**Usage:** "Safe exploration on the real arm means a workspace box and a force limit under the policy."
**Related:** reinforcement learning, control barrier function (CBF), Torque Limit, Emergency Stop (E-Stop)
**Plain:** Allowing a robot to experiment while making sure it can't do real damage.
**Simple:** A toddler learns to climb in a playroom with soft mats, not on a kitchen counter.

### flow matching policy
**Meaning:** A robot policy that creates a short action sequence by starting from random noise and moving it along a learned velocity field, conditioned on observations. It can represent several valid ways to do a task, often in few computation steps.
**Usage:** "The flow matching policy needs only a handful of steps per chunk, so it keeps up with the control loop."
**Related:** diffusion policy, action chunking, pi0, visuomotor policy
**Plain:** A learned method that turns random numbers step by step into a smooth series of robot moves.
**Simple:** A sculptor starts with a rough lump and nudges it in the right direction until a shape appears.

### visuomotor policy
**Meaning:** A learned policy that maps camera images, usually together with joint states, directly to motor actions, without a separate step that computes object poses and then plans.
**Usage:** "The visuomotor policy corrects the grasp while moving, but it's sensitive to the background."
**Related:** policy (robot policy), imitation learning, visual servoing, sense-plan-act pipeline
**Plain:** A robot brain that goes straight from what it sees to how it moves.
**Simple:** Catching a ball: your eyes guide your hand without you calculating any positions.

### long-horizon task
**Meaning:** A task made of many dependent steps over a long time, such as clearing a table. Small errors and low per-step reliability multiply, so systems need progress checks, recovery behaviors or a high-level planner.
**Usage:** "Each skill works nine times in ten, so on a long-horizon task with ten steps we mostly fail."
**Related:** task and motion planning, Behavior Tree, success rate (task success rate), compounding errors
**Plain:** A job with many steps in a row, where one slip can spoil everything after it.
**Simple:** Building a tall tower of blocks: each block is easy, but finishing all of them without a collapse is not.
