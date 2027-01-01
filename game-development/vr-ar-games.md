# VR and AR games

Terms from designing and building games for virtual, augmented and mixed reality headsets.

### OpenXR
**Meaning:** The open standard from Khronos that lets one game talk to many VR and AR headsets through a single API for tracking, input and display, instead of a separate SDK for each maker.
**Usage:** "Target OpenXR and only drop to a vendor extension for hand tracking."
**Related:** WebXR, platform abstraction layer, 6DoF and 3DoF tracking, action map
**Plain:** A common language that lets one VR game work on many different headsets.
**Simple:** A universal plug that fits the sockets in every country.

### 6DoF and 3DoF tracking (degrees of freedom)
**Meaning:** How much of a headset's movement is tracked. 3DoF covers only turning the head, while 6DoF also covers moving through space, which is needed to lean, duck and walk.
**Usage:** "On a 3DoF viewer leaning does nothing, so don't build puzzles around it."
**Related:** inside-out tracking, OpenXR, pose, VR locomotion and comfort
**Plain:** Whether a headset only knows where you look, or also where you move.
**Simple:** Turning your head in a chair, compared with getting up and walking around.

### inside-out tracking
**Meaning:** Tracking a headset and its controllers with cameras on the headset itself, without base stations in the room. Controllers can be lost when they are out of the cameras' view, such as behind the back.
**Usage:** "The bow hand drops out behind the head, that's the inside-out tracking limit."
**Related:** 6DoF and 3DoF tracking, SLAM, motion controls, hand tracking
**Plain:** The headset finds its place by looking at the room with its own cameras.
**Simple:** Finding your way by looking around you, not by someone watching you from the corner.

### hand tracking (VR and AR)
**Meaning:** Detecting the player's bare hands with the headset's cameras so they can point, pinch and grab without controllers. It feels natural but gives no touch feedback and loses hidden fingers.
**Usage:** "With hand tracking there's no trigger click, so give the pinch a clear sound."
**Related:** grab interaction, inside-out tracking, haptics, gesture recognition
**Plain:** The headset sees your real hands and shows them in the game.
**Simple:** Playing with shadow puppets that can pick things up.

### passthrough (mixed reality video)
**Meaning:** Showing the real room through the headset's cameras, alone or mixed with virtual objects. Mixed reality games build on it, and it helps players see their surroundings.
**Usage:** "Fade to passthrough when the player steps out of the play area."
**Related:** mixed reality, play area boundary, plane detection and scene understanding, optical see-through
**Plain:** Seeing your real room on the headset's screens, with game objects added.
**Simple:** Looking through a window on which someone has painted a dragon.

### mixed reality (MR)
**Meaning:** Experiences in which virtual objects are placed in the real room and react to it, for example hiding behind a sofa or bouncing off the floor.
**Usage:** "The MR mode needs the scan of the room first, or the zombies walk through the couch."
**Related:** passthrough, spatial anchor, plane detection and scene understanding, occlusion
**Plain:** Games that mix real surroundings with things that aren't there.
**Simple:** A toy train that drives under your real table, although only you can see it.

### play area boundary (guardian, chaperone)
**Meaning:** The marked safe zone in a room; a grid or passthrough view appears when the player comes close to its edge, so nobody hits a wall.
**Usage:** "Keep the levers inside two by two metres or people keep hitting the boundary."
**Related:** VR locomotion and comfort, passthrough, seated mode
**Plain:** A drawn safe space that warns VR players before they bump into something.
**Simple:** The rope around a boxing ring that you feel before you fall out.

### snap turn and smooth turn
**Meaning:** Two ways of turning by stick in VR. Snap turn rotates the view in fixed steps, which most people tolerate better, while smooth turn rotates continuously. Games normally offer both.
**Usage:** "Default to snap turn at 30 degrees and put smooth turn in the comfort settings."
**Related:** VR locomotion and comfort, comfort vignette, cybersickness, accessibility options
**Plain:** Turning in small jumps or in one flowing movement. The jumps make fewer people feel sick.
**Simple:** Flipping through photos instead of filming while you spin.

### comfort vignette (tunnelling)
**Meaning:** Darkening or narrowing the edge of the view during artificial movement in VR, because motion in the corner of the eye causes the most sickness.
**Usage:** "Fade the comfort vignette in with speed, a constant one is annoying."
**Related:** cybersickness, snap turn and smooth turn, VR locomotion and comfort, field of view
**Plain:** Making the edges of the picture dark while you move in VR, so you don't feel ill.
**Simple:** Looking at the horizon through a tube on a rocking boat.

### cybersickness (VR motion sickness)
**Meaning:** Nausea and dizziness caused when the eyes see movement that the inner ear doesn't feel, made worse by low frame rate, delay and forced camera motion.
**Usage:** "Never take the camera away from the head, that's instant cybersickness."
**Related:** motion-to-photon latency, comfort vignette, frame pacing, VR locomotion and comfort
**Plain:** Feeling sick in VR because your eyes say "moving" and your body says "standing still".
**Simple:** Reading a book in the back of a car on a winding road.

### motion-to-photon latency
**Meaning:** The time between a head movement and the matching change of picture on the display. VR aims for about 20 milliseconds or less, helped by prediction and late reprojection.
**Usage:** "The world swims because motion-to-photon latency doubled when we added a frame of buffering."
**Related:** input-to-photon latency, reprojection for VR, frame pacing, cybersickness
**Plain:** How long the picture takes to follow when you turn your head.
**Simple:** A mirror that answers a moment too late feels wrong straight away.

### interpupillary distance (IPD)
**Meaning:** The distance between a person's eyes, which the lenses and the two rendered views must match. A wrong value blurs the picture, strains the eyes and makes the world look the wrong size.
**Usage:** "Read the IPD from the runtime, never hard-code 64 millimetres."
**Related:** stereo rendering, world scale (VR), lens distortion, vergence-accommodation conflict
**Plain:** How far apart your eyes are, so the headset can show each one the right picture.
**Simple:** Binoculars that you pull apart until both circles become one.

### vergence-accommodation conflict
**Meaning:** The mismatch in headsets where the eyes turn towards a virtual object at one distance but must focus on a screen at another. It causes strain, especially with objects held close to the face.
**Usage:** "Keep the menu at about two metres, reading at thirty centimetres hurts."
**Related:** interpupillary distance, stereo rendering, spatial UI, cybersickness
**Plain:** Your eyes point at something near but must focus on something further away, which is tiring.
**Simple:** Trying to read a sign through someone else's glasses.

### world scale (VR)
**Meaning:** How large the virtual world feels compared with the player's own body. Objects need true sizes, and scaling the player up or down makes the world look like a toy or a giant's house.
**Usage:** "The cups feel huge; the model is right, but the world scale is at 1.3."
**Related:** real-world scale, interpupillary distance, presence (VR), scale reference
**Plain:** Whether things in VR feel the right size next to your own hands.
**Simple:** Visiting your old primary school and finding the chairs tiny.

### presence (VR)
**Meaning:** The feeling of really being in a virtual place. It comes from low delay, correct scale, convincing sound and a world that reacts, and small faults break it at once.
**Usage:** "The moment her hand went through the table, presence was gone."
**Related:** immersion, world scale (VR), haptics, spatialization
**Plain:** The feeling that you are really there and not just looking at a screen.
**Simple:** Ducking under a virtual beam although you know it isn't there.

### grab interaction (VR interactables)
**Meaning:** The system for picking up, holding, throwing and passing objects in VR, including grab points, hand poses and velocity on release. Throwing usually averages the last few frames to feel fair.
**Usage:** "Average the last five frames of hand velocity, or every throw lands at your feet."
**Related:** hand tracking, ray interactor, physics hands, motion controls
**Plain:** The rules for taking hold of things in VR and letting go of them.
**Simple:** Catching a mug by its handle, not by its bottom.

### ray interactor (laser pointer selection)
**Meaning:** Pointing a beam from the hand or controller to choose distant objects and menu buttons in VR, usually with smoothing and a visible hit point.
**Usage:** "Smooth the ray interactor a bit, my hand shakes and I keep missing the slider."
**Related:** grab interaction, spatial UI, raycasting, gaze selection
**Plain:** Choosing something far away in VR with a pointing beam.
**Simple:** Using a laser pointer to show which slide you mean.

### gaze selection (look and dwell, look and pinch)
**Meaning:** Choosing objects by looking at them, confirmed by waiting a moment or by a gesture such as a pinch. Targets must be large and give visible feedback, as eyes jump around.
**Usage:** "Make the buttons bigger, gaze selection isn't as precise as a mouse."
**Related:** eye-tracking / gaze integration, ray interactor, hand tracking, foveated rendering
**Plain:** Picking something by looking at it.
**Simple:** A waiter who notices you looking at the cake and brings it when you nod.

### spatial UI (3D interface in VR)
**Meaning:** Interface placed in the virtual space, on walls, objects or the player's wrist, instead of being stuck to the view. Text fixed to the head is uncomfortable and hard to read.
**Usage:** "Put the ammo count on the gun, a head-locked HUD makes people cross-eyed."
**Related:** diegetic interface, screen-space vs world-space UI, vergence-accommodation conflict, ray interactor
**Plain:** Menus and information that hang in the world around you.
**Simple:** A watch on your wrist instead of numbers glued to your glasses.

### spatial anchor
**Meaning:** A saved point in the real world that the headset or phone keeps recognising, so virtual objects stay where they were placed, even in later sessions or for several people.
**Usage:** "Save a spatial anchor for the board, or it drifts through the room after ten minutes."
**Related:** mixed reality, plane detection and scene understanding, SLAM, passthrough
**Plain:** A remembered spot in the real room where a virtual object stays put.
**Simple:** A nail in the wall: the picture hangs in the same place tomorrow.

### plane detection and scene understanding (AR)
**Meaning:** Finding floors, walls, tables and other surfaces from camera and depth data, so AR objects can stand on, collide with or hide behind real things.
**Usage:** "Wait for plane detection to find the floor before you show the place button."
**Related:** spatial anchor, ARCore, ARKit and RealityKit, mixed reality
**Plain:** The phone or headset works out where the floor and tables are.
**Simple:** Feeling for the table edge in the dark before putting down a glass.

### ARCore (Google AR SDK)
**Meaning:** Google's software kit for augmented reality on Android, giving motion tracking, surface detection, light estimation and location-based anchors. Only certified devices support it.
**Usage:** "Check that ARCore is available and installed before you show the AR button."
**Related:** ARKit and RealityKit, plane detection and scene understanding, spatial anchor, AR Foundation
**Plain:** Google's tool for making AR apps on Android phones.
**Simple:** Glasses for an app that let it see your room.

### AR Foundation (Unity)
**Meaning:** Unity's package that gives one common API over ARKit, ARCore and headset platforms, so most AR code is written once.
**Usage:** "AR Foundation covers planes and images, for face tracking check what each platform supports."
**Related:** ARCore, ARKit and RealityKit, OpenXR, platform abstraction layer
**Plain:** A Unity tool for making one AR app that runs on both iPhone and Android.
**Simple:** One remote control for two different televisions.

### VR frame budget (72, 90 or 120 Hz)
**Meaning:** The fixed time available per frame in a headset, about 11 milliseconds at 90 Hz, for two eye views at high resolution. Missing it is felt as judder or sickness, so VR games cut effects earlier than flat games.
**Usage:** "At 90 Hz we have eleven milliseconds for both eyes, the volumetric fog has to go."
**Related:** frame budget, foveated rendering, stereo rendering, reprojection for VR
**Plain:** How little time a VR game has to draw each picture without making the player sick.
**Simple:** A juggler with two balls more and less time for each throw.

### physics hands (VR hand presence)
**Meaning:** Virtual hands moved by physics towards the real hand position, so they stop at walls and feel weight instead of passing through everything. The gap to the real hand must be handled when it grows too large.
**Usage:** "Physics hands make the sledgehammer feel heavy, but add a snap-back when they get stuck."
**Related:** grab interaction, rigid body, presence (VR), PD controller
**Plain:** Game hands that can't pass through solid things, even if your real hands do.
**Simple:** Wearing thick gloves tied to your hands with rubber bands.

### virtual reality (VR)
**Meaning:** In games, play through a headset that shows a separate view to each eye and tracks head and hand movement, so the player looks and reaches around inside the world. It demands high, steady frame rates and comfort-minded design.
**Usage:** "That camera tilt is fine on a monitor but will make people sick in VR."
**Related:** head-mounted display, augmented reality, motion sickness, 6DoF
**Plain:** You wear a headset and feel like you are inside the game, looking around by turning your head.
**Simple:** Stepping into a diorama instead of looking at it through a window.

### augmented reality (AR)
**Meaning:** Games that draw virtual objects over a live view of the real world, on a phone screen or through a headset or glasses. The device tracks its position and detects surfaces so objects appear to stay in place.
**Usage:** "The creature has to sit on the table, so wait for plane detection before spawning it."
**Related:** plane detection, passthrough, virtual reality, anchor
**Plain:** The game adds pretend things to what the camera sees of your real surroundings.
**Simple:** A toy dinosaur that seems to stand on your actual kitchen table when you look through your phone.

### VR headset (HMD)
**Meaning:** The head-mounted display a VR game runs on or connects to, with screens and lenses for each eye and sensors that track head movement. Models differ in resolution, refresh rate, field of view and whether they need a PC or console.
**Usage:** "Test on the lowest headset we support, its refresh rate sets our frame budget."
**Related:** virtual reality, field of view, refresh rate, inside-out tracking
**Plain:** The device you strap on your head to see a virtual world. HMD stands for head-mounted display.
**Simple:** Diving goggles with a tiny screen for each eye that follow where you look.

### Meta Quest (standalone headset)
**Meaning:** Meta's line of all-in-one headsets that run games on a built-in mobile processor without a PC. Developers work within mobile limits on draw calls, fill rate and heat, and ship through Meta's store.
**Usage:** "It runs fine on PC, but on Quest we need baked lighting and far fewer draw calls."
**Related:** standalone headset, draw calls, foveated rendering, thermal throttling
**Plain:** A VR headset that works on its own, like a phone on your face, so games must be lightweight.
**Simple:** A packed lunch instead of a full kitchen: everything travels with you, but space is limited.

### SteamVR (OpenVR)
**Meaning:** Valve's runtime and tools for playing VR on a PC with many different headsets, integrated with Steam. OpenVR is its older programming interface, and new games usually target the OpenXR standard, which SteamVR supports.
**Usage:** "Set SteamVR as the active OpenXR runtime before you test."
**Related:** OpenXR, PC VR, Steam, play area
**Plain:** The software on a PC that connects VR headsets to games from the Steam store.
**Simple:** A universal travel adapter that lets different headsets plug into the same games.

### PlayStation VR2 (PSVR2)
**Meaning:** Sony's wired headset for PlayStation 5, with eye tracking, headset haptics and controllers with adaptive triggers. A separate adapter allows use with SteamVR on PC, but eye tracking, headset haptics and adaptive triggers do not work there.
**Usage:** "On PSVR2 we use eye tracking for foveated rendering and rumble the headset on explosions."
**Related:** eye tracking, foveated rendering, adaptive triggers, VR headset
**Plain:** The VR headset made for the PlayStation 5 console, which can also be used with a computer through an adapter.
**Simple:** A theater seat that shakes with the action, while the stage crew lights most sharply the spot you are looking at.

### Apple Vision Pro games (visionOS)
**Meaning:** Games for Apple's headset, running in floating windows, 3D volumes or fully immersive spaces. The main input is looking at something and pinching, with hand tracking. Gamepads and some tracked motion controllers are supported too, but players may not own them.
**Usage:** "Our aiming relies on a trigger, so for Vision Pro we need a look-and-pinch version."
**Related:** visionOS, hand tracking, eye tracking, passthrough
**Plain:** Games for Apple's headset that you can often play using just your eyes and fingers.
**Simple:** Pointing with your gaze and clicking by tapping your thumb and finger together.

### Android XR
**Meaning:** Google's Android-based platform for headsets and glasses. VR and AR games can reach it through standards such as OpenXR and engines like Unity, and input may come from hands, eyes, voice or controllers depending on the device.
**Usage:** "Keep the input layer on OpenXR so the Android XR port isn't a rewrite."
**Related:** OpenXR, Android, hand tracking, passthrough
**Plain:** Google's operating system for devices you wear on your head. XR is a shared word for virtual and augmented reality.
**Simple:** What Android is to phones, carried over to headsets and smart glasses.

### XR Interaction Toolkit (Unity)
**Meaning:** A Unity package with ready-made components for VR and AR interaction: interactors such as hands or rays, interactables such as grabbable objects, locomotion like teleporting, and support for pressing UI.
**Usage:** "Add an XR Grab Interactable to the mug and it can be picked up."
**Related:** XR Origin, OpenXR, teleport arc, grab point
**Plain:** A box of prebuilt parts in Unity for picking things up, moving around and pressing buttons in VR.
**Simple:** Furniture fittings sold ready-made: screw on a handle instead of carving one.

### XR Origin (XR Rig)
**Meaning:** The object representing the player's tracked play space in the scene, containing the camera that follows the headset and the objects that follow controllers or hands. To move the player, you move the origin, not the camera.
**Usage:** "Teleport the XR Origin, tracking will overwrite any position you set on the camera."
**Related:** XR Interaction Toolkit, tracking space, head tracking, floor level
**Plain:** The anchor in the game that stands for your real room, with your head and hands placed inside it.
**Simple:** A stage on wheels: the actor moves around on it, and you roll the whole stage to travel.

### Meta XR SDK (Meta Interaction SDK)
**Meaning:** Meta's development packages for Quest, mainly for Unity and Unreal, covering platform features such as hand tracking, passthrough and spatial anchors. The Interaction SDK adds ready-made grabbing, poking and gestures.
**Usage:** "Use the Interaction SDK for hand grabs instead of writing pinch detection ourselves."
**Related:** Meta Quest, hand tracking, passthrough, XR Interaction Toolkit
**Plain:** A toolkit from Meta that lets developers use the special abilities of its headsets. SDK means software development kit.
**Simple:** The parts catalog that comes with a particular machine, made to fit its extra features.

### VR controller input (trigger, grip, thumbstick)
**Meaning:** The data a game reads from tracked hand controllers: position and rotation, analog trigger and grip values, thumbstick direction, buttons and sometimes touch sensing. Games typically map grip to holding and trigger to using.
**Usage:** "Bind grab to grip, not trigger, or you'll drop the gun every time you stop firing."
**Related:** motion controllers, input action, haptics, dead zone
**Plain:** The buttons, sticks and movements of the two handheld controllers that the game listens to.
**Simple:** One finger pulls to use a tool while the rest of the hand squeezes to keep holding it.

### teleport arc (VR teleport pointer)
**Meaning:** A VR movement aid where the player points a curved line at the floor, sees a marker at the landing spot and releases to jump there. It avoids continuous visual motion and so is comfortable for most players.
**Usage:** "Turn the arc red when the target is on a slope or inside furniture."
**Related:** smooth locomotion, snap turning, motion sickness, navigation mesh
**Plain:** You aim at a place, let go, and you are suddenly there, without the feeling of walking.
**Simple:** Tossing a pebble to mark a spot and instantly standing where it landed.

### smooth locomotion (stick movement in VR)
**Meaning:** Moving through a VR world continuously with a thumbstick, like in a flat shooter. It feels immersive but can cause motion sickness, so games offer options such as vignetting, snap turning, speed settings and teleporting instead.
**Usage:** "Offer both teleport and smooth locomotion, and let players change it mid-game."
**Related:** teleport arc, comfort vignette, snap turning, motion sickness
**Plain:** You glide around with a little stick while your real body stays still, which makes some people queasy.
**Simple:** Reading in a moving car: your eyes and your inner ear disagree about whether you are moving.

### seated and standing mode (height calibration)
**Meaning:** Settings that let a VR game work whether the player sits or stands and whatever their height. Calibration offsets the view and reachable objects, so a seated player can still see over counters and reach the floor.
**Usage:** "Seated players can't reach the top shelf, add a height reset in the pause menu."
**Related:** XR Origin, recentering, accessibility, play area
**Plain:** The game adjusts so it works from a chair or on your feet, whether you are tall or short.
**Simple:** Raising a car seat and moving the mirrors to fit whoever is driving.

### VR body and arm IK (VR avatar)
**Meaning:** Estimating a full body from the few tracked points, usually head and two hands, with inverse kinematics. Elbows, shoulders and legs are guesses, so many games show only hands, or a partial body, to avoid poses that look wrong.
**Usage:** "The elbows bend backwards when you reach behind you, clamp the IK or hide the arms."
**Related:** inverse kinematics, full-body tracking, avatar, hand presence
**Plain:** The game sees only your head and hands and has to guess what the rest of you is doing.
**Simple:** Seeing only someone's hat and gloves over a wall and guessing how they are standing.

### two-handed grab (two-hand weapon)
**Meaning:** Holding one virtual object with both controllers, where the main hand sets the position and the other steers the direction. It is used for rifles and bows, often with smoothing or snapping so hands that drift don't jitter the aim.
**Usage:** "Aim the rifle along the line between both hands, but keep roll from the grip hand."
**Related:** grab point, VR controller input, recoil, virtual stock
**Plain:** Using two hands on one item in VR, so long things like a bow feel steady and aimable.
**Simple:** Aiming a broom handle: one hand holds the end, the other guides where it points.

### VR climbing (hand-over-hand climbing)
**Meaning:** Movement where gripping a surface anchors the hand, and pulling it moves the player's body the opposite way. Releasing all grips lets gravity apply, or launches the player with the current momentum in some games.
**Usage:** "While a hand is gripping, move the rig by the inverse of that hand's motion."
**Related:** XR Origin, grab point, momentum, comfort settings
**Plain:** You grab a ledge in the game and pull with your real arm to haul yourself up.
**Simple:** Pulling yourself along a pool edge: your hand stays put and your body moves.

### VR throwing (release velocity)
**Meaning:** Giving a released object a speed and spin computed from the hand's recent motion. Using several frames, including the wrist rotation and the object's offset from the controller, plus mild assistance, makes throws match what players intended.
**Usage:** "Average the last few frames for release velocity, a single frame makes throws random."
**Related:** physics impulse, angular velocity, aim assist, VR controller input
**Plain:** When you let go of something in VR, the game works out how fast and which way it should fly from how your hand moved.
**Simple:** A coach watching your whole swing to judge a throw, not just a photo of the final instant.

### hands passing through walls (no physical resistance)
**Meaning:** A VR design problem: real hands move freely while virtual ones meet solid objects. Common answers are physics hands that stop at the surface and lag behind, fading or disabling held items inside walls, and haptic buzzes.
**Usage:** "Players poke guns through the door and shoot, block firing when the muzzle is inside geometry."
**Related:** physics hands, haptics, collision detection, hand presence
**Plain:** Nothing in your living room stops your arm when the game has a wall there, so the game must handle it.
**Simple:** A mime leaning on an invisible wall: only their own restraint keeps the hand from going through.

### VR holster and inventory (belt slots)
**Meaning:** Storing items at places on the virtual body, such as hips, chest or over the shoulder, that players reach for instead of opening a menu. Slots must be generous, follow body direction sensibly and adapt to height and seated play.
**Usage:** "The hip holsters swing around when you look down, base them on body yaw, not the head."
**Related:** diegetic UI, seated and standing mode, hand presence, grab point
**Plain:** You keep your things on your character's belt or back and reach for them like real objects.
**Simple:** A carpenter's tool belt: each tool has a spot your hand finds without looking.

### camera must not be moved (forced camera movement in VR)
**Meaning:** The VR comfort rule that the view should follow the player's real head. Camera shake, forced turns, head bob or cutscene panning make the eyes disagree with the inner ear and can cause sickness, so games use fades, sound or haptics instead.
**Usage:** "No camera shake on the explosion in VR, use controller rumble and a flash."
**Related:** motion sickness, camera shake, fade to black, comfort settings
**Plain:** The game shouldn't swing your view around on its own, because that can make you feel ill.
**Simple:** Someone else grabbing your head and turning it: unpleasant, even if they show you something nice.

### VR text and UI distance
**Meaning:** Placing VR interfaces as objects at a comfortable distance, often around one to two meters, with large high-contrast text. Panels very close strain the eyes, tiny text is unreadable at headset resolution, and screen-fixed HUDs feel stuck to the face.
**Usage:** "Push the menu farther out and scale it up, people are going cross-eyed reading it."
**Related:** diegetic UI, world space UI, field of view, vergence
**Plain:** Menus in VR need to float at a comfortable distance with big, clear letters.
**Simple:** A road sign is large and set back so you can read it at ease. A note stuck to your nose is not.

### AR image tracking (marker tracking)
**Meaning:** Recognizing a known picture, such as a card or poster, through the camera and reporting its position and orientation, so virtual content can be placed on it. Detailed, high-contrast images without repetition track best.
**Usage:** "The card has too much blank space to track reliably, ask for a busier illustration."
**Related:** augmented reality, plane detection, anchor, ARCore
**Plain:** The camera spots a particular picture and makes a virtual object appear on top of it.
**Simple:** A trading card that sprouts a little monster when your phone looks at it.

### AR light estimation
**Meaning:** Guessing the real environment's brightness, color and sometimes light direction from the camera image, then lighting virtual objects to match. Without it they tend to look pasted on, especially in dim or warmly lit rooms.
**Usage:** "The robot glows like it's noon in a dark room, hook up light estimation."
**Related:** augmented reality, environment probe, ambient light, shadow catcher
**Plain:** The game checks how the room is lit so pretend objects don't look out of place.
**Simple:** Painting a cut-out figure in warm tones before putting it in a candlelit scene.

### Quest Link and Air Link (PC VR streaming)
**Meaning:** Meta features that let a Quest act as a PC VR headset, over a cable with Link or over Wi-Fi with Air Link. Developers use them to try builds from the editor without installing on the device, though performance differs from standalone.
**Usage:** "Iterate over Link, but profile the real build on the headset before signing off."
**Related:** Meta Quest, PC VR, build and deploy, latency
**Plain:** The headset borrows the computer's power, through a cable or wirelessly, and just shows the picture.
**Simple:** Using a TV as the screen for your computer: the work happens elsewhere.

### XR simulator (device simulator)
**Meaning:** A tool that imitates headset and controller tracking on a development machine using mouse and keyboard. It speeds up testing of logic and interactions, but can't show comfort, scale or true device performance.
**Usage:** "Check the button logic in the simulator, then put the headset on for feel."
**Related:** XR Interaction Toolkit, play mode, XR Origin, on-device testing
**Plain:** A pretend headset on your computer screen, so you can try VR things without wearing one.
**Simple:** A flight game on a desk to learn the switches before sitting in a real cockpit.

### flat-to-VR conversion (VR port, UEVR)
**Meaning:** Adapting a game made for a screen to a headset, officially or by community mods and injector tools such as UEVR for Unreal titles. Stereo rendering is only the start: camera, controls, UI, comfort and performance all need rework.
**Usage:** "The injector gets stereo working, but cutscenes that grab the camera still need fixing."
**Related:** stereo rendering, mod, porting, comfort settings
**Plain:** Turning an ordinary screen game into one you can play inside a headset.
**Simple:** Turning a stage play into theater in the round: every angle and cue has to be rethought.
