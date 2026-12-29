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
