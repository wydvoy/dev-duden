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
