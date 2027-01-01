### skeletal animation (skeleton)
**Meaning:** A hierarchy of bones (joints) that deform a mesh; each vertex is weighted to one or more bones for skinning.
**Usage:** "The skeleton has 42 bones; the exporter generates the bind pose inverse for the GPU skinning shader."
**Related:** skinning, vertex weights, bind pose, hierarchy
**Plain:** A chain of linked bones inside a 3D character that bends its surface. Each point on the surface is tied to one or more bones and follows them.
**Simple:** Bend a game character's arm bone, and the sleeve and skin around the elbow bend with it.

### blend tree
**Meaning:** A state machine that blends multiple animation clips based on parameters (speed, direction, weight) for smooth transitions.
**Usage:** "The blend tree interpolates between run, walk, and idle based on the character's movement speed."
**Related:** animation states, parameter mapping, cross-fade, state machine
**Plain:** A setup that mixes several animations by values like speed or direction, so a character changes smoothly between them.
**Simple:** A game character speeds up and its walk gradually turns into a jog, then a run, with no sudden jump.

### IK/FK (Inverse/Forward Kinematics)
**Meaning:** FK chains bones from root to tip; IK solves for joint angles given an end-effector target position.
**Usage:** "FK for the upper body during aiming; IK for the feet when walking on uneven terrain."
**Related:** joint chains, end-effector, solver, rotation limits
**Plain:** Two ways to pose a limb. Forward means turning each bone from the body outward; inverse means giving the hand or foot a target and working out how each part bends.
**Simple:** Drag a puppet's hand to a cup, and the elbow and shoulder bend by themselves to reach it.

### root motion
**Meaning:** Animation data that contains the root bone's position/rotation per frame; used to move the character controller without manual integration.
**Usage:** "Root motion from the run cycle drives the character; the animator approved the speed scaling."
**Related:** animation delta, position integration, frame-to-frame, locomotion
**Plain:** Animation data that records how the character's main body point moves and turns each frame. The game uses it to move the character, instead of moving it separately in code.
**Simple:** A knight's dodge-roll animation carries the knight two steps sideways, and the game moves the character exactly that far.

### retargeting
**Meaning:** Mapping animation from a source skeleton to a target skeleton with different bone structure or count.
**Usage:** "Retargeting the hero animation to the goblin skeleton; we adjust the bone hierarchy manually."
**Related:** skeleton mapping, bone chain, source/target, DrivenKey
**Plain:** Copying animation from one character's skeleton onto another skeleton with a different set or number of bones.
**Simple:** A dance made for a tall hero is reused on a short goblin, and the goblin does the same dance.

### motion matching
**Meaning:** A runtime technique that selects the most visually similar animation clip from a database based on the desired movement direction and speed.
**Usage:** "Motion matching selects the best snippet from the database; the character responds instantly to player input."
**Related:** animation database, direction query, snippet selection, blending
**Plain:** While the game runs, it searches a big library of animation clips and picks the one that best fits the direction and speed the character needs.
**Simple:** You flick the stick left; the game finds the clip of a sharp left turn and plays it right away.

### animation notifiers
**Meaning:** Events embedded in an animation clip (notifies) that trigger gameplay logic at specific frames (e.g., foot contact, spell cast).
**Usage:** "The foot notifier at 12 frames triggers the footstep audio; the designer tuned the timing."
**Related:** timeline events, frame events, gameplay trigger, animation curve
**Plain:** Markers placed at certain frames of an animation that fire game events at those moments, like a footstep or a spell going off.
**Simple:** Each time a character's foot touches the ground in the walk animation, a footstep sound plays right then.

### additive animation
**Meaning:** An animation that is added on top of the base pose (such as a weapon reload or aiming offset) without replacing the entire animation.
**Usage:** "Additive reload animation is layered over the idle pose; the weapon animates independently."
**Related:** layering, pose offset, weapon animation, overlay
**Plain:** An animation layered on top of the main pose, such as reloading or aiming, that adds its movement without replacing the whole animation.
**Simple:** A game character keeps walking while its arms do a reload on top, so legs and hands move together.

### skinning limits
**Meaning:** The maximum number of bone influences per vertex; typically 4 bones per vertex for GPU skinning performance.
**Usage:** "We cap skinning at 4 bones per vertex; additional bones are averaged for visual quality."
**Related:** bone matrix palette, GPU skinning, CPU skinning, four-bone limit
**Plain:** The maximum number of bones that can pull on one point of a 3D character's surface, commonly four, to keep drawing fast.
**Simple:** Four bones in the shoulder each tug a little on one spot of skin; a fifth bone nearby is not allowed to pull it.

### driven key
**Meaning:** A animation system where one attribute drives another (e.g., rotating a joint controls a facial expression).
**Usage:** "Driven key makes the character's eye look toward the target; the animator sets the driver and driven attributes."
**Related:** attribute mapping, expression blend, facial rig, control curve
**Plain:** A setup where one value controls another, such as turning a joint automatically changing a facial expression.
**Simple:** Twist a dial on a puppet's chin, and its eyebrows rise in surprise at the same time.

### control rig
**Meaning:** A rigging system that provides artists intuitive control over complex character movements without needing to manipulate individual bones.
**Usage:** "The control rig lets the animator pose the character's face using high-level controls; the underlying bone chain updates automatically."
**Related:** high-level controls, bone chain, automated rigging, artist workflow
**Plain:** A set of easy handles that lets artists pose a complex character without moving each bone one by one.
**Simple:** An artist drags one 'smile' slider and the puppet's cheeks, lips and eyes all shift together.

### geometry cache
**Meaning:** Pre-computed deformation data (often used for fluid or cloth simulation) that can be cached and playback at runtime without real-time computation.
**Usage:** "Geometry cache replays the pre-simulated water splash; no cloth solver needed at runtime."
**Related:** fluid simulation, pre-computed data, playback, runtime performance
**Plain:** Shape changes worked out in advance, often for water or cloth, and saved so the game can play them back without calculating them live.
**Simple:** A splash of water in a cutscene is played back like a saved video instead of being worked out live.

### vertex paint
**Meaning:** Painting vertex colors or weights directly on the mesh; often used for custom shader effects or vertex painting-based blending.
**Usage:** "Vertex paint drives the blend between two materials on the character's chest; the artist paints the transition area."
**Related:** vertex colors, weight painting, shader blending, material mix
**Plain:** Painting colors or values directly onto the points of a 3D model, often to control special surface effects or how two materials blend.
**Simple:** An artist brushes moss onto the bottom of a stone statue, and the stone fades into green there.

---
### two-bone IK solver
**Meaning:** An analytic inverse-kinematics solution for a two-joint chain (upper and lower arm or leg) reaching a target position.
**Usage:** "Two-bone IK plants the foot on the stair; the pole vector keeps the knee forward."
**Related:** pole vector, FABRIK, CCD IK, IK/FK
**Plain:** A direct calculation for a chain of two parts, like upper and lower leg, that works out how they bend so the end reaches a target.
**Simple:** A game character's foot lands exactly on a stair step, with the knee bending just right to reach it.

### pole vector
**Meaning:** A control defining which direction a joint (elbow, knee) bends within the IK chain.
**Usage:** "The knee flips backward without a pole vector locked ahead of the character."
**Related:** two-bone IK, joint limits, IK chain direction
**Plain:** A control that sets which way a joint like an elbow or knee points when it bends.
**Simple:** A game character's knees bend backward like a bird's until the control is set to point them forward; then they bend normally.

### FABRIK IK
**Meaning:** A fast iterative IK solver (forward and backward reaching) that fits a bone chain to a target without rotation math per joint.
**Usage:** "FABRIK drives the tail chain; it's cheap and never fully straightens."
**Related:** CCD IK, two-bone IK, iterative IK, chain solving
**Plain:** A fast method that repeatedly pulls a chain of bones toward a target and back to its base until the chain reaches the target.
**Simple:** A dragon's tail curls toward a treasure chest, wiggling into place link by link like a pulled chain.

### cyclic coordinate descent (CCD IK)
**Meaning:** An iterative IK method rotating each joint from end effector toward target, one joint at a time until convergence.
**Usage:** "CCD IK converges fine for the neck look-at, but use two-bone for legs."
**Related:** FABRIK, two-bone IK, look-at constraint, solver iterations
**Plain:** A step-by-step method that rotates each joint, one at a time from the tip back, to point toward a target, repeating until close enough.
**Simple:** A game robot arm points at a light: the hand turns, then the wrist, then the elbow, until it lines up.

### joint limits and twist limits
**Meaning:** Per-joint rotation ranges preventing impossible poses, including twist range that stops limbs winding like a towel.
**Usage:** "Twist limits on the forearm stopped the skin corkscrewing on the punch."
**Related:** pole vector, skeleton constraints, IK solver
**Plain:** Limits on how far each joint can turn, including how far it can twist, so a character can't strike impossible poses or twist like a wrung towel.
**Simple:** A game boxer throws a punch, and the forearm stops twisting at a natural point instead of corkscrewing.

### squash and stretch
**Meaning:** Exaggerating volume change during motion (squash on impact, stretch through a leap) while roughly preserving volume.
**Usage:** "Squash and stretch on the landing sells the weight; rigid motion reads like a robot."
**Related:** anticipation, follow-through, volume preservation, cartoon motion
**Plain:** An animation style that squishes things on impact and stretches them while moving fast, while keeping their overall size about the same.
**Simple:** A bouncing ball flattens like a pancake as it hits the floor, then stretches tall as it springs up.

### anticipation, overshoot, follow-through
**Meaning:** Animation principles: preparing before an action, moving past the target, and letting secondary parts settle after.
**Usage:** "Add anticipation before the jump and overshoot on landing; follow-through carries the tail."
**Related:** squash and stretch, easing curves, secondary motion
**Plain:** Animation principles: a small move to get ready before an action, going a bit past the end point, and loose parts settling after.
**Simple:** A cartoon cat crouches before jumping, lands a little too far, and its tail keeps swinging after it stops.

### easing curves (bezier tangents)
**Meaning:** Curve shapes between keys (ease in, out, inout) controlling acceleration over an animation segment.
**Usage:** "Ease-out on the recoil snappy; ease-in feels like the gun is dragging."
**Related:** keyframe tangents, interpolation, anticipation, motion feel
**Plain:** Curve shapes between two key moments of an animation that control how movement speeds up and slows down, such as starting slow or ending slow.
**Simple:** A door in a game starts swinging slowly, speeds up, then slows gently before it closes.

### tangent types (auto / clamped / broken keys)
**Meaning:** Keyframe tangent modes: auto smooths, clamped prevents overshoot, broken lets the two sides of a key differ for sharp hits.
**Usage:** "Broken tangents on the impact frame; auto tangents rounded the hit away."
**Related:** easing curves, graph editor, keyframes, overshoot
**Plain:** Settings for how motion curves around each key moment: auto smooths it, clamped stops it going past the key's value, and broken lets the before and after sides differ for sharp hits.
**Simple:** A sword swing slows into the hit and bounces off sharply, instead of the impact being rounded into a soft wobble.

### 1D and 2D blend spaces
**Meaning:** Animation graphs blending clips by parameters: one axis for speed, two axes for speed plus direction.
**Usage:** "2D blend space for strafing; 1D made diagonal runs look wrong."
**Related:** locomotion parameters, blend tree, motion matching
**Plain:** Setups that mix animations by input values: one input like speed in the simple version, or two inputs like speed and direction in the fuller version.
**Simple:** Push a game stick diagonally and the character runs at an angle, a mix of its forward run and sideways run.

### blend-space parameters (speed / direction)
**Meaning:** The input values driving locomotion blending, usually velocity magnitude and heading relative to the character.
**Usage:** "Feed the blend space actual velocity, not input axes; slopes expose the difference."
**Related:** blend spaces, stride scaling, locomotion graph
**Plain:** The values that decide how walking and running animations get mixed, usually how fast the character moves and which way it's heading compared to where it faces.
**Simple:** A character walking uphill slows down, and its legs switch to a slower stride to match the real pace.

### stride scaling and foot sliding
**Meaning:** Scaling animation stride to match ground speed so feet do not slide relative to the floor during locomotion.
**Usage:** "Foot sliding on the sprint; scale stride to velocity or retarget a faster cycle."
**Related:** foot planting, root motion, locomotion, stride length
**Plain:** Stretching or shrinking the length of each step so it matches how fast the character really moves, so feet don't slide along the floor.
**Simple:** A game character sprints, but its legs move like it's jogging, so its feet look like they're skating on ice.

### foot planting / foot locking (IK foot placement)
**Meaning:** Locking a foot to its planted world position during a step using IK, so the foot stays fixed as the body moves over it.
**Usage:** "Foot locking on the ladder climb sells the grip; without it feet skate through rungs."
**Related:** foot IK, two-bone IK, ground alignment, procedural placement
**Plain:** Keeping a foot pinned to its spot on the ground during a step while the body moves over it, by bending the leg to fit.
**Simple:** A game character climbs a ladder, and each boot stays firmly on its rung while the body pulls upward.

### in-place animation
**Meaning:** A locomotion clip with no forward translation, where game code moves the character and the clip only cycles the legs.
**Usage:** "In-place run cycles animate fine at any speed; root motion fights the navmesh."
**Related:** root motion, stride scaling, locomotion, nav sync
**Plain:** A walking or running animation that doesn't move forward on its own; the game moves the character, and the animation only swings the legs.
**Simple:** Like a person on a treadmill: legs keep running in place, while the game slides the whole character forward.

### root motion extraction
**Meaning:** Extracting translation and rotation curves from a clip so gameplay movement follows the animation's root track.
**Usage:** "Root motion extraction on the dash; the curve defines the lunge distance."
**Related:** root motion, in-place animation, motion warping, animation curves
**Plain:** Pulling out the forward movement and turning recorded in an animation clip, so the character's actual movement in the game follows that recording.
**Simple:** A knight's lunge animation travels three steps forward, and the game moves the knight exactly those three steps.

### turn-in-place animation
**Meaning:** A dedicated clip rotating the character on the spot to face a new heading without locomotion.
**Usage:** "Turn-in-place for the guard's head sweep; blending from idle reads better."
**Related:** locomotion graph, blend spaces, heading, yaw
**Plain:** A special animation that turns a character on the spot to face a new direction, without walking.
**Simple:** A guard standing still shuffles its feet and pivots to look behind it, without stepping forward.

### procedural walk cycle
**Meaning:** A gait generated at runtime from parameters (step length, cadence, hip sway) instead of played from captured clips.
**Usage:** "Procedural walk for the quadrupeds; we never mocap'd a hundred creature gaits."
**Related:** foot IK, stride scaling, spine bend, procedural animation
**Plain:** A walk that the game builds while running from settings like step length, step speed and hip sway, instead of playing a recorded clip.
**Simple:** A game spider's eight legs step over rocks by themselves, each step worked out live, with no recorded walk.

### foot placement (procedural ground adaptation)
**Meaning:** Raycasting from feet to ground and adjusting leg IK and pelvis height so characters conform to uneven terrain.
**Usage:** "Foot placement raycasts each step; slopes finally stop floating one boot in air."
**Related:** foot IK, ground snap, pelvis height, terrain conforming
**Plain:** Checking the ground under each foot and adjusting the legs and hip height so a character stands naturally on uneven ground.
**Simple:** A game hiker stands on a slope with one foot higher than the other, both firmly on the ground, not floating.

### pelvis height adjustment
**Meaning:** Raising or lowering the pelvis so legs reach the ground on slopes and stairs while keeping the upper body stable.
**Usage:** "Pelvis height follows the lower foot on stairs; fixed height sinks the upper leg."
**Related:** foot placement, spine bend, ground alignment
**Plain:** Moving a character's hips up or down so both legs can reach the ground on slopes and stairs, while the upper body stays steady.
**Simple:** On stairs, a game character's hips drop a little so the lower foot still touches its step.

### dynamic spring bone (spring jiggle bone)
**Meaning:** A simulated secondary bone driven by spring physics, used for hair, tassels, tails, and jiggle accents.
**Usage:** "Spring bones on the ponytail overshoot on the land; tune damping per bone length."
**Related:** verlet simulation, secondary motion, hair bones, physics bones
**Plain:** An extra bone that moves on its own like a spring, bouncing and swinging after the character moves, used for hair, tassels and tails.
**Simple:** A game hero lands from a jump, and her ponytail keeps bouncing and swaying for a moment.

---
### verlet simulation for hair and cloth bones
**Meaning:** Integrating points with distance constraints to simulate hair, capes, and cloth on bones without a full physics solver.
**Usage:** "Verlet sticks for the cape slipped through the shoulders; add collision spheres on the torso."
**Related:** spring bones, secondary motion, cloth simulation, distance constraints
**Plain:** Moving a set of points step by step while keeping fixed distances between them, to fake hair, capes and cloth on bones without a full physics engine.
**Simple:** A game hero runs, and their cape flutters behind like a string of beads held together, swinging as they turn.

### animation compression (keyframe quantization)
**Meaning:** Reducing animation storage by quantizing curves and dropping redundant keys, trading a little fidelity for memory and streaming cost.
**Usage:** "Quantization to 16-bit curves halved the anim memory; fingers still tracked fine."
**Related:** keyframe reduction, animation streaming, curve compression, memory budget
**Plain:** Shrinking stored animation data by rounding values to fewer levels and removing keys that add nothing, giving up a little accuracy to save memory and loading time.
**Simple:** A dance animation file gets much smaller, and the moves still look the same to anyone watching.

### animation LOD and pose culling
**Meaning:** Reducing update rate or fidelity of distant characters' poses, or skipping off-screen pose evaluation entirely.
**Usage:** "Animation LOD at 30 m updates poses every third tick; the crowd still reads fine."
**Related:** pose culling, distance update rate, skinning cost, off-screen culling
**Plain:** Updating faraway characters' poses less often or in less detail, or skipping characters off screen altogether.
**Simple:** A stadium crowd far from you moves a bit choppier, but up close the players move smoothly.

### animation streaming (async animation loading)
**Meaning:** Loading animation clips asynchronously as characters enter relevance, avoiding hitches when assets pop in.
**Usage:** "Animation streaming stalls on the boss intro; preload the montage set at level load."
**Related:** async loading, pose streaming, memory budget, asset loading
**Plain:** Loading animation clips in the background just before characters need them, so the game doesn't stutter when they appear.
**Simple:** As you walk toward the boss room, its moves load quietly, so the fight starts without a freeze.

### animation state graph (locomotion state machine)
**Meaning:** A state chart of poses and transitions (idle, walk, jump, land) governing which clip plays and when blends happen.
**Usage:** "The state graph loops walk-to-idle wrong; add a decel blend exit condition."
**Related:** blend spaces, locomotion, transition rules, montage
**Plain:** A chart of a character's animation modes, like idle, walk, jump and land, and the rules for when it switches and blends between them.
**Simple:** A game character goes from standing to walking to jumping to landing, each change following the arrows on a chart.

### animation warping (stride and attitude warping)
**Meaning:** Adjusting playback speed and root orientation at runtime so feet land and bodies align with targets without re-authoring clips.
**Usage:** "Stride warping stretches the step to the marker; attitude warping rotates the lean into the turn."
**Related:** motion warping, stride scaling, foot placement, root motion
**Plain:** Changing an animation's speed and the body's facing while the game runs, so feet land on spots and the body lines up with targets, without making new animations.
**Simple:** A game character's step stretches a bit to land exactly on a stepping stone, and the body leans into the turn.

### motion warping (target-aligned animation)
**Meaning:** Warping root motion at runtime so a character's animation trajectory passes through a gameplay target, such as a strike or vault.
**Usage:** "Motion warping snaps the lunge onto the enemy; the raw clip undershot by half a meter."
**Related:** animation warping, root motion extraction, trajectory alignment
**Plain:** Bending a character's recorded movement path while the game runs so it ends exactly at a target, such as an enemy to strike or a wall to vault.
**Simple:** A knight's sword lunge would stop short, but the game stretches it so the blade reaches the enemy.

### footstep event timing (animation notifies on footfalls)
**Meaning:** Animation notifications fired at contact frames so audio, VFX, and gameplay trigger exactly when feet land.
**Usage:** "Footstep notifies were two frames late after retargeting; nudge the notify offsets."
**Related:** animation notifiers, audio triggers, contact frames, retargeting
**Plain:** Markers on the frames where feet touch the ground, so sounds, effects and game events happen exactly when each foot lands.
**Simple:** Every time a game character's boot hits the mud, a squelch sounds and mud splashes at that exact moment.

### retargeting ground offset
**Meaning:** Correcting height differences between source skeleton and target rig so retargeted feet still meet the floor.
**Usage:** "Retargeted clip floats 8 cm; apply the ground offset from pelvis height difference."
**Related:** retargeting, T-pose/A-pose, foot planting, root scale
**Plain:** Fixing the height difference between the original skeleton and the new one, so copied animations still put the feet on the floor.
**Simple:** A dance copied from a tall hero to a short goblin makes it float; the fix lowers it to the floor.

### T-pose vs A-pose (reference pose for retargeting)
**Meaning:** The standardized rest poses (arms straight out vs angled down) that rigs share so clips retarget cleanly between characters.
**Usage:** "The source is an A-pose and the target expects T-pose; shoulders exploded on retarget."
**Related:** retargeting, bind pose, skeleton mapping, shoulder chain
**Plain:** Standard resting poses shared by character skeletons, arms straight out or angled down, so animations copy cleanly between characters.
**Simple:** Two dolls must start with arms out the same way, or copied waves make one doll's shoulders twist oddly.

### mirror animation (left-right mirroring)
**Meaning:** Flipping a clip horizontally to reuse a right-side action on the left, with attention to handed props and asymmetry.
**Usage:** "Mirror the reload for the left-handed variant; the magazine well flips correctly."
**Related:** retargeting, symmetry, handedness, clip reuse
**Plain:** Flipping an animation left to right so a right-side action can be reused on the left, taking care with items held in one hand.
**Simple:** A right-handed sword swing is flipped, and now a left-handed hero swings the same way on the other side.

### facial rig with blendshapes (FACS-based face)
**Meaning:** A face rig built from blendshapes approximating Facial Action Coding System units, posed by sliders or curves.
**Usage:** "FACS blendshapes drive the brow raise; the lip shapes stack on top per phoneme."
**Related:** corrective blendshapes, lip sync, visemes, facial animation
**Plain:** A face setup built from preset face shapes based on the Facial Action Coding System (a standard list of face muscle movements), posed with sliders or curves.
**Simple:** A game artist moves one slider to raise a character's eyebrows and another to curl up the lips in a smile.

### corrective blendshapes (pose-dependent fix-ups)
**Meaning:** Extra shapes triggered by joint poses to fix skinning collapses at elbows, shoulders, and knees.
**Usage:** "Corrective shape on the elbow fixes the pinch when the arm fully bends."
**Related:** facial blendshapes, skinning weights, pole vector, joint deformation
**Plain:** Extra shapes that switch on when a joint bends a certain way, to fix spots where the skin caves in, like elbows, shoulders and knees.
**Simple:** A game character's arm fully bends and the elbow would pinch flat, but a fix shape puffs it back out.

### lip sync (phoneme to viseme)
**Meaning:** Matching mouth shapes (visemes) to spoken phonemes, authored or generated from dialogue audio.
**Usage:** "Lip sync is off by a syllable in the close-up; shift the viseme track earlier."
**Related:** visemes, facial rig, dialogue audio, blendshapes
**Plain:** Matching mouth shapes to the sounds in spoken lines, either made by hand or generated from the dialogue audio.
**Simple:** A game character says 'moon', and its lips press together for the 'm', then round out for the 'oo'.

### eye blink and gaze control
**Meaning:** Procedural eye behavior: scheduled blinks, saccades, and look-at targets layered on the face rig.
**Usage:** "Random blink timing plus gaze at the speaker stopped the stare-into-void look."
**Related:** look-at constraint, facial rig, idle behaviors, saccade
**Plain:** Automatic eye behavior added to a face: blinking on a schedule, small quick eye jumps, and looking at chosen targets.
**Simple:** A shopkeeper in a game blinks now and then and turns its eyes to whoever is talking, instead of staring blankly.

### animation cleanup (penetration and foot-skate fixes)
**Meaning:** Post-capture fixes removing foot sliding, interpenetration, and ground penetration from motion data.
**Usage:** "Cleanup pass removed the knee-through-floor frames; raw capture was unusable unedited."
**Related:** foot sliding, retargeting, contact constraints, mocap cleanup
**Plain:** Fixes made after recording motion: removing sliding feet, body parts passing through each other, and limbs sinking into the ground.
**Simple:** Recorded footage shows an actor's knee sinking through the floor; the fix lifts it so it rests on the ground.

### dope sheet and graph editor workflow
**Meaning:** Timeline (dope sheet) and curve (graph editor) views for adjusting timing, tangents, and values of keyframes.
**Usage:** "The graph editor shows the overshoot; break those tangents before export."
**Related:** easing curves, tangent types, keyframe editing, curve review
**Plain:** Two views for editing animation: a timeline for when key moments happen, and a curve view for how values change between them.
**Simple:** An animator slides a jump's key moments later on a timeline, then reshapes a curve so the landing slows down.

### onion skinning (animation review overlay)
**Meaning:** Showing ghosted previous and next poses overlaid on the current frame to judge spacing and arcs.
**Usage:** "Onion skinning exposed the rubber-hose arm; spacing collapses between frames two and three."
**Related:** pose review, spacing, arcs, animation principles
**Plain:** An animation tool shows faint see-through copies of the poses just before and after the current frame, so the animator can judge how far things move between frames and whether the motion follows a smooth curve.
**Simple:** Like tracing paper: you see the last drawing's faded arm and the next one's, and notice the arm jumps too far in one step.

### control bones vs deform bones
**Meaning:** The rig split between control bones manipulated by animators (with IK and constraints) and deform bones that actually skin the mesh.
**Usage:** "Animators touch control bones only; deform bones stay locked under the skin weights."
**Related:** IK bones, skeleton hierarchy, bone naming, bind pose
**Plain:** A character's skeleton is split in two: control bones that animators grab and pose, and deform bones that actually bend the 3D surface. Control bones drive the deform bones, which animators never touch directly.
**Simple:** A puppeteer moves only the wooden handles above; the strings move the puppet's hidden joints, and nobody reaches inside.

### IK/FK switching (snap and blend)
**Meaning:** Switching a limb between IK and FK control, with snap or blend poses so the handoff does not pop.
**Usage:** "IK/FK switch pops the elbow; add a snap pose matched to the current FK angles."
**Related:** two-bone IK, pole vector, FK chain, control rig
**Plain:** A limb can be posed by moving its end and letting the joints follow (IK), or by turning each joint in turn (FK). Switching uses matched poses or a gradual blend so the limb doesn't jump.
**Simple:** You stop pulling a doll's hand and start bending its elbow yourself; the arm stays exactly where it was, with no sudden jerk.

### bind pose integrity (setup pose)
**Meaning:** The zero/rest pose stored with the skeleton that skinning math depends on; edits here break every weight downstream.
**Usage:** "Someone moved the bind pose; every skin weight in the asset is now wrong."
**Related:** T-pose/A-pose, skeleton, skinning weights, rig export
**Plain:** The bind pose is the resting pose saved with a skeleton when its surface was attached. All the math linking bones to the surface relies on it, so changing it later breaks how every part bends.
**Simple:** A tailor fits a suit while you stand still. Change how you stood that day, and every seam now pulls in the wrong place.

### aim / look-at constraint
**Meaning:** A constraint rotating a bone or chain to point at a target, used for heads, turrets, and carried objects.
**Usage:** "Look-at constraint aims the head; clamp the yaw so necks don't do the full exorcist."
**Related:** CCD IK, two-bone IK, copy transform constraint, gaze
**Plain:** A rule that keeps turning a bone, or a chain of bones, so it points at a chosen target. It is used for heads following something, turrets tracking, or held objects facing a spot.
**Simple:** A sunflower's head turns to follow the sun across the sky all day, without anyone pushing it.

### copy transform / parent constraint
**Meaning:** Constraints making one bone follow another's transform partially or fully, with offsets to preserve initial alignment.
**Usage:** "Parent constraint attaches the weapon to the hand bone; offset keeps the grip aligned."
**Related:** aim constraint, attachment socket, weapon mount, offset pose
**Plain:** A rule that makes one bone follow another bone's position, turning or size, fully or partly. An offset keeps the gap they started with, so the follower stays lined up instead of snapping onto the leader.
**Simple:** A sword stays in a knight's hand wherever the hand goes, still held at the same angle it was first gripped.

### full-body IK (FBIK)
**Meaning:** An IK solver that adjusts the whole skeleton together, spine, hips and limbs, to reach several targets at once while keeping balance and natural posture.
**Usage:** "With full-body IK the character leans into the reach instead of stretching one arm out of its socket."
**Related:** IK/FK, two-bone IK solver, FABRIK IK, foot placement
**Plain:** A solver that moves the whole skeleton together, spine, hips, arms and legs, to reach several target spots at once while keeping the body balanced and the pose natural.
**Simple:** Reaching for a high shelf, the character rises on tiptoe and leans, instead of one arm stretching like rubber.

### pose blending (animation blending, crossfade)
**Meaning:** Mixing two or more animation poses by weight, per bone, to transition between clips or combine them, such as walk to run or idle to aim.
**Usage:** "The blend from run to stop is 0.1 s, which is why the feet slide; give it 0.25 and sync the foot phase."
**Related:** blend tree, 1D and 2D blend spaces, additive animation
**Plain:** Two or more animation poses are mixed by weight, bone by bone, to move smoothly from one clip to another or combine them, like walking into running or standing still while aiming.
**Simple:** A character slows from running to walking, the stride shrinking gradually instead of snapping straight into a walk.

### blend shapes (morph targets, shape keys)
**Meaning:** Stored vertex offsets for a whole mesh that can be mixed in by weight, used for facial expressions, corrective shapes and other deformation bones cannot do well.
**Usage:** "Each face has 52 blend shapes; keep them under budget on mobile or move the cheeks to bones."
**Related:** facial rig with blendshapes, corrective blendshapes, lip sync
**Plain:** Saved versions of a whole 3D surface with its points moved, which can be mixed in by amount. They handle facial expressions and fine fixes that bones struggle to shape well.
**Simple:** A face has a saved smile and a saved frown; dial the smile halfway and the character grins slightly.

### secondary motion (overlapping action)
**Meaning:** Movement that follows the main action with a delay, such as hair, cloth, ears or a backpack swinging after the body stops, which makes motion feel physical.
**Usage:** "Add secondary motion to the ponytail; the landing feels stiff because nothing keeps moving."
**Related:** dynamic spring bone, follow-through, cloth / soft body
**Plain:** Movement that trails behind the main action with a delay, like hair, cloth, ears or a backpack still swinging after the body stops. This follow-through makes motion feel physical.
**Simple:** A runner stops suddenly; the ponytail keeps swinging forward, then settles.

### animation clip (animation sequence)
**Meaning:** A single named piece of animation data, such as walk, jump or reload, storing keyframed curves for bones or properties over time. Clips are played, looped, blended and layered by the animation system and can carry events.
**Usage:** "Add a footstep event to the run animation clip at each heel contact."
**Related:** keyframe animation, blend tree, animation layers and avatar masks, root motion
**Plain:** One saved piece of movement for a character, like a walk or a jump, that the game can play when needed.
**Simple:** Like a single short dance routine on a tape that can be played, looped or mixed with another.

### animation layers and avatar masks (upper-body blending)
**Meaning:** Animation layers stack animations on top of each other, and a mask limits a layer to certain bones, for example playing a reload on the upper body while the legs keep running. Layers blend by weight, either overriding or additively.
**Usage:** "Put aiming on an upper-body layer with an avatar mask so strafing keeps the leg animation."
**Related:** pose blending (animation blending, crossfade), animation clip, additive animation, blend tree
**Plain:** A way to play different movements on different parts of a character's body at once, like waving the arms while the legs keep walking.
**Simple:** Like patting your head while your legs keep walking: two actions, each controlling different body parts.

### gimbal lock
**Meaning:** The loss of one rotational degree of freedom when Euler-angle rotations align two axes, so changing either produces the same motion and interpolation behaves badly. Quaternions avoid it, which is why many engines store and blend rotations as quaternions.
**Usage:** "The camera flips at straight up because of gimbal lock; interpolate with quaternions, not Euler angles."
**Related:** quaternion, Euler angles, transform, slerp
**Plain:** A problem with describing rotations as three separate turns: in certain positions two of the turns line up and you lose one direction of movement.
**Simple:** Like a camera tripod tilted straight up, where turning left and rolling sideways suddenly do the same thing.

### keyframe animation (keyframing)
**Meaning:** Animating by setting values, such as positions, rotations or colours, at specific times (keyframes) and letting software interpolate between them using curves. The basis of most hand-authored animation.
**Usage:** "Keyframe the door at frame 0 and 30, then ease out the curve so it slows as it opens."
**Related:** animation clip, easing curves (bezier tangents), linear interpolation, tweening
**Plain:** Making something move by setting where it should be at a few key moments and letting the computer fill in the movement between them.
**Simple:** Like drawing a ball at the start and end of a throw and having a flipbook fill in every page between.

### rigging (character rig)
**Meaning:** Building the skeleton of bones and joints inside a 3D model, binding the mesh to it and adding controls, constraints and IK so animators can pose the character easily. Happens between modelling and animation.
**Usage:** "The rig needs a foot roll control and IK on the legs before animation starts."
**Related:** skin weights, skinning / vertex skinning, control bones vs deform bones, IK/FK switching (snap and blend)
**Plain:** Giving a 3D character a hidden skeleton and handy controls so animators can move it like a puppet.
**Simple:** Like putting a wire frame and strings inside a puppet so it can be posed.

### skin weights (weight painting, vertex weights)
**Meaning:** Per-vertex values saying how strongly each bone influences that vertex during skinning, normally summing to one and limited to a few bones per vertex. Weight painting tunes them so joints bend smoothly.
**Usage:** "The shoulder collapses when the arm lifts; repaint the skin weights between clavicle and upper arm."
**Related:** rigging, skinning / vertex skinning, skinning limits, corrective blendshapes
**Plain:** Settings that decide how much each bone in a character's skeleton pulls on each point of its skin, so it bends smoothly.
**Simple:** Like how bending your elbow stretches nearby skin a lot and skin on your shoulder only a little.

### 12 principles of animation
**Meaning:** A set of guidelines from classic hand-drawn animation, including squash and stretch, anticipation, staging, timing, arcs, follow-through, slow in and slow out, secondary action, exaggeration and appeal, still used to judge and teach game animation.
**Usage:** "Run it against the 12 principles: the jump has no anticipation and the landing has no follow-through."
**Related:** squash and stretch, timing and spacing (animation), arcs (animation principle), secondary motion (overlapping action)
**Plain:** Twelve classic rules animators use to make moving characters feel alive and believable, such as stretching on a fast jump or moving in curves.
**Simple:** Like the basic rules of cooking, such as season, taste and rest the meat, that make any dish better.

### walk cycle and run cycle (locomotion cycle)
**Meaning:** A looping animation of one full stride, two steps, that returns to its starting pose so it can repeat seamlessly; its speed must match how fast the character actually moves to avoid foot sliding.
**Usage:** "The new run cycle covers 3.2 meters per loop, so set the blend space speed to match or the feet slide."
**Related:** stride scaling and foot sliding, in-place animation, 1D and 2D blend spaces, root motion
**Plain:** A short animation of a character taking two steps that plays over and over without a visible jump, so it looks like continuous walking or running.
**Simple:** Like a flip book of two steps that you can flip through endlessly and the person seems to keep walking.

### motion capture (mocap)
**Meaning:** Recording real performers' movement with optical markers, inertial suits or markerless video, then solving it onto a digital skeleton to produce animation data; widely used for realistic game locomotion, combat and cutscenes.
**Usage:** "We'll mocap the melee set next week; book a stunt performer for the falls."
**Related:** performance capture (body, face and voice), mocap cleanup and solving, retargeting, skeletal animation (skeleton)
**Plain:** Recording how a real person moves, using special suits or cameras, and turning it into movement for a game character.
**Simple:** Like tracing a dancer's moves with dots on their joints, then making a cartoon follow the same dots.

### bone (skeleton joint)
**Meaning:** A single transform in a character's skeleton hierarchy, with a position, rotation and scale relative to its parent; animation moves bones, and skin weights let each bone pull nearby mesh vertices with it.
**Usage:** "Add a bone for the holster so the pistol attaches there instead of to the pelvis."
**Related:** skeletal animation (skeleton), skin weights (weight painting, vertex weights), rigging (character rig), control bones vs deform bones
**Plain:** One of the invisible pieces inside a 3D character's body that animators move; the character's surface bends along with it.
**Simple:** Like the stick inside a hand puppet's arm: move the stick and the fabric arm follows.

### animation montage (one-shot layered animation)
**Meaning:** In Unreal Engine, an asset that plays one or more animation clips on demand from code, split into named sections and slots, often on just the upper body; used for attacks, reloads and interactions on top of the locomotion state machine.
**Usage:** "Play the reload as a montage in the upper-body slot so the legs keep running."
**Related:** animation clip (animation sequence), animation layers and avatar masks (upper-body blending), animation notifiers, animation state graph (locomotion state machine)
**Plain:** A one-off animation, like swinging a sword, that the game plays on top of normal movement when needed, often just for the arms and upper body.
**Simple:** Like waving while you keep walking: your legs carry on and only your arm does something new.

### hit reaction (flinch, stagger)
**Meaning:** The animation, often combined with physics, that plays when a character is struck, ranging from a small additive flinch that keeps control to a full stagger that interrupts actions; it is key to combat readability and feel.
**Usage:** "Light hits should be additive flinches; only the heavy attack should play the full stagger and cancel the enemy's swing."
**Related:** additive animation, physical animation (powered ragdoll), hitstop (hit pause), game feel
**Plain:** The way a game character jerks or stumbles when hit, showing clearly that the attack landed.
**Simple:** Like a boxer's head snapping back after a punch, so everyone watching can tell it connected.

### smear frames (animation smears)
**Meaning:** Deliberately distorted in-between frames or meshes that stretch, multiply or blur a fast-moving body part across its path, borrowed from 2D animation to convey speed when a motion happens in too few frames to read.
**Usage:** "The sword swing is only three frames, so add a smear mesh on the middle one or it just pops."
**Related:** squash and stretch, 12 principles of animation, motion blur, keyframe animation (keyframing)
**Plain:** Single stretched or blurred drawings slipped into very fast animations, so the eye can follow the motion instead of seeing a jump.
**Simple:** Like a cartoon cat's paw drawn as a long streak for one frame when it swipes very fast.

### timing and spacing (animation)
**Meaning:** Timing is how many frames an action takes; spacing is how far the pose moves between frames. Together they decide speed, weight and easing, so the same poses can feel heavy or light.
**Usage:** "The poses are fine, it's the spacing: bunch the keys up at the top of the jump so it hangs."
**Related:** 12 principles of animation, easing curves (bezier tangents), keyframe animation (keyframing), anticipation
**Plain:** Timing is how long a movement lasts; spacing is how far things move from one moment to the next. Together they make motion feel heavy, light, fast or slow.
**Simple:** Like a bouncing ball that zips past the ground and slows near the top of each bounce, which makes it feel real.

### blocking pass and spline pass (animation workflow)
**Meaning:** Stages of keyframe animation: blocking sets key poses with stepped, non-interpolated keys to lock timing and storytelling; the spline pass switches to curve interpolation and refines in-betweens, arcs and easing.
**Usage:** "Show me the blocking before you spline it; the timing of the vault is what we need to approve."
**Related:** keyframe animation (keyframing), tangent types (auto / clamped / broken keys), dope sheet and graph editor workflow, timing and spacing (animation)
**Plain:** Two steps animators use: first set the main poses to check timing, then smooth the movement between them.
**Simple:** Like sketching a drawing's main shapes in pencil first, then going over it with clean, smooth lines.

### idle animation (idle breaks, fidgets)
**Meaning:** The looping animation a character plays when standing still, often with occasional variations such as looking around, shifting weight or stretching, which keep the character from looking frozen.
**Usage:** "Add two idle breaks so the hero doesn't stand like a statue while players read the menu."
**Related:** animation state graph (locomotion state machine), secondary motion (overlapping action), animation clip (animation sequence), walk cycle and run cycle (locomotion cycle)
**Plain:** The small movements a game character makes while standing still, like breathing or glancing around, so it looks alive.
**Simple:** Like someone waiting for a bus who shifts their weight, checks their watch and looks down the road.

### locomotion starts, stops and pivots (transition animations)
**Meaning:** Short animations that bridge movement states, accelerating from idle, braking to a stop and planting to change direction, so locomotion shows weight and momentum instead of snapping between loops.
**Usage:** "Without stop animations the character halts instantly; add a two-foot stop and a run pivot."
**Related:** distance matching, animation state graph (locomotion state machine), turn-in-place animation, motion matching
**Plain:** Extra animations for when a character starts moving, stops or turns sharply, so it looks like it has real weight instead of snapping in place.
**Simple:** Like a runner leaning forward to start, skidding a little to stop and planting a foot to turn.

### 8-way directional locomotion (strafe blend)
**Meaning:** A locomotion setup with separate walk or run clips for eight directions, forward, back, sideways and diagonals, blended by movement angle so a character can face one way while moving another, as in shooters.
**Usage:** "The backwards-left strafe pops because there's no clip for it; we need the full 8-way set."
**Related:** 1D and 2D blend spaces, aim offset (aim pose blending), orientation warping, blend-space parameters (speed / direction)
**Plain:** Animations for moving in eight directions, including sideways and diagonally, that blend together so a character can walk one way while facing another.
**Simple:** Like a soccer goalkeeper shuffling sideways and backwards while always facing the ball.

### aim offset (aim pose blending)
**Meaning:** An additive blend space of aiming poses, typically up, down, left and right, driven by the aim yaw and pitch, layered over locomotion so the upper body points the weapon where the player looks.
**Usage:** "The aim offset only goes to 60 degrees pitch; shooting straight up bends the spine backwards."
**Related:** additive animation, 1D and 2D blend spaces, aim / look-at constraint, 8-way directional locomotion (strafe blend)
**Plain:** A set of poses for pointing up, down, left and right that blend together, so a character's arms and chest follow where the player aims.
**Simple:** Like a garden hose you point anywhere while your legs keep walking along the path.

### transition conditions and exit time (animation state machine)
**Meaning:** The rules that move an animation state machine from one state to another: conditions test parameters such as speed or grounded, and exit time makes a transition wait until the current clip reaches a set point.
**Usage:** "The attack can't be cancelled because the transition has exit time on; turn it off and use the combo window condition."
**Related:** animation state graph (locomotion state machine), pose blending (animation blending, crossfade), Finite State Machine (FSM), animation notifiers
**Plain:** The rules that decide when a character switches from one animation to another, like 'when speed goes up, start running', or 'only after the punch finishes'.
**Simple:** Like a dance rule: change partners only when the music hits the chorus.

### mocap cleanup and solving
**Meaning:** Solving converts raw motion-capture data, marker positions or sensor readings, into joint rotations on a skeleton; cleanup then fixes gaps, marker swaps, jitter, foot sliding and contact errors before the data is game-ready.
**Usage:** "The raw takes are in, but solving and cleanup will take a week before any of it hits the engine."
**Related:** motion capture (mocap), animation cleanup (penetration and foot-skate fixes), retargeting, skeletal animation (skeleton)
**Plain:** Turning the raw data from recorded actors into clean character movement, then fixing glitches like shaky hands or sliding feet.
**Simple:** Like transcribing a noisy interview recording, then fixing the mistakes and filling in the bits that dropped out.

### performance capture (body, face and voice)
**Meaning:** Recording an actor's body motion, facial performance and voice at the same time, usually with a head-mounted camera and mocap suit, so a character's acting stays in sync; standard for story-driven cutscenes.
**Usage:** "The finale is a performance capture shoot, so the voice actors have to be on the stage, not in the booth."
**Related:** motion capture (mocap), facial capture (head-mounted cameras, ARKit blendshapes), cutscene (cinematic, in-engine cinematic), lip sync (phoneme to viseme)
**Plain:** Recording an actor's movement, facial expressions and voice all at once, so a game character's acting matches perfectly.
**Simple:** Like filming a stage play with sensors on the actors, so a cartoon character can copy every gesture, look and line.

### facial capture (head-mounted cameras, ARKit blendshapes)
**Meaning:** Recording an actor's facial expressions, from head-mounted cameras, phone depth cameras or video, and converting them into blendshape weights or rig controls; ARKit's 52 standard blendshapes are a common lightweight target.
**Usage:** "For the indie pipeline we capture faces on a phone and map the 52 ARKit blendshapes to our rig."
**Related:** facial rig with blendshapes (FACS-based face), performance capture (body, face and voice), blend shapes (morph targets, shape keys), lip sync (phoneme to viseme)
**Plain:** Filming a person's face and turning their expressions into movement for a 3D character's face.
**Simple:** Like a puppet that smiles, frowns and raises its eyebrows exactly when you do in front of the camera.

### twist bones (roll bones)
**Meaning:** Extra bones placed along a limb, such as the forearm or upper arm, that take a fraction of the end joint's twist, spreading rotation along the mesh so it doesn't collapse when the wrist or shoulder rotates.
**Usage:** "The forearm pinches when the wrist turns; add two twist bones to spread the roll."
**Related:** candy-wrapper effect, helper bones and corrective joints, skin weights (weight painting, vertex weights), linear blend skinning vs dual quaternion skinning
**Plain:** Extra hidden bones in a character's arm or leg that share out the twisting motion, so the skin doesn't pinch when a hand rotates.
**Simple:** Like twisting a long sock from both ends and the middle, rather than all at the ankle where it would bunch up.

### auto-rigging (Mixamo, Rigify, AccuRig)
**Meaning:** Tools that generate a skeleton, skin weights and sometimes controls for a character automatically or from a few placed markers, giving a usable rig in minutes; good for prototypes and standard humanoids, less so for unusual anatomy.
**Usage:** "Auto-rig the placeholder in Mixamo for the prototype; the real character gets a hand-built rig."
**Related:** rigging (character rig), skin weights (weight painting, vertex weights), skeletal animation (skeleton), retargeting
**Plain:** Tools that automatically add a moveable skeleton to a 3D character, so it can be animated without hours of manual setup.
**Simple:** Like a kit that slips a jointed wire frame into any doll, so you can bend and pose it right away.

### cloth painting (character cloth weights)
**Meaning:** Painting per-vertex values on a character's clothing mesh, such as maximum distance from the skinned position or stiffness, to control which parts follow the skeleton and which parts simulate freely; skirts, capes and coats rely on it.
**Usage:** "Paint the cape's top row to zero max distance so it stays pinned to the shoulders."
**Related:** cloth / soft body, skin weights (weight painting, vertex weights), secondary motion (overlapping action), physics asset
**Plain:** Marking which parts of a character's clothes stay stuck to the body and which can swing freely when the game simulates the cloth.
**Simple:** Like sewing a cape firmly at the collar while letting the bottom flap in the wind.

### Spine (2D skeletal animation tool)
**Meaning:** A commercial 2D animation tool that rigs flat image parts to bones, meshes and constraints and exports compact animation data played by runtimes for many engines; widely used for mobile and 2D game characters.
**Usage:** "Export the hero from Spine as JSON with the atlas; the Unity runtime picks it up directly."
**Related:** skeletal animation (skeleton), sprite (2D sprite, sprite renderer), Live2D (2D deformation animation), skin weights (weight painting, vertex weights)
**Plain:** A program for animating 2D game characters by attaching cut-out picture pieces to a moveable skeleton, instead of drawing every frame.
**Simple:** Like a paper puppet with pinned joints that you can pose and move, rather than redrawing the puppet for each pose.

### uncanny valley
**Meaning:** The dip in viewer comfort when a character looks almost but not quite human; small flaws in realistic faces, eyes or motion feel eerie, so teams either push fidelity very high or choose stylisation.
**Usage:** "The NPC faces are in the uncanny valley; the dead eyes are worse than the stylised ones we had."
**Related:** facial rig with blendshapes (FACS-based face), eye blink and gaze control, performance capture (body, face and voice), stylized art
**Plain:** The creepy feeling people get when a digital character looks nearly, but not quite, like a real human.
**Simple:** Like a wax museum figure that looks real at a glance, but gets unsettling the longer you stare.

### arcs (animation principle)
**Meaning:** The animation principle that most natural movement follows curved paths rather than straight lines; animators track arcs of hands, heads and props, and broken arcs read as mechanical or jittery.
**Usage:** "Track the fist in the graph editor; the arc kinks halfway through the punch."
**Related:** 12 principles of animation, timing and spacing (animation), dope sheet and graph editor workflow, easing curves (bezier tangents)
**Plain:** The rule that living things usually move along smooth curves, not straight lines, so animation looks natural.
**Simple:** Like a hand swinging while walking: it traces a smooth curve, not a straight back-and-forth line.

### pose-to-pose vs straight-ahead animation
**Meaning:** Two keyframing approaches: pose-to-pose plans key poses first and fills in between, giving control over timing; straight-ahead animates frame after frame from start to end, giving spontaneity for fire, hair or chaotic motion.
**Usage:** "Do the attack pose-to-pose so we can tune the timing, but animate the hair straight-ahead."
**Related:** keyframe animation (keyframing), blocking pass and spline pass (animation workflow), 12 principles of animation, timing and spacing (animation)
**Plain:** Two ways to animate: plan the main positions first and fill the gaps, or draw each moment in order from start to finish.
**Simple:** Like planning a road trip by key stops first, or just driving and deciding each turn as you go.

### distance matching
**Meaning:** A technique that drives start, stop and pivot animations by the remaining or travelled distance instead of time, picking the animation frame whose stored distance matches the character's real movement so feet plant exactly where it stops.
**Usage:** "With distance matching the stop animation lands exactly on the target, no more sliding at variable speeds."
**Related:** locomotion starts, stops and pivots (transition animations), stride scaling and foot sliding, motion warping (target-aligned animation), orientation warping
**Plain:** A trick that plays a character's stopping or starting animation based on how far it is from where it will stop, so its feet land in the right place.
**Simple:** Like timing your last few steps to stop exactly at a crosswalk line, however fast you were walking.

### orientation warping
**Meaning:** A procedural adjustment that rotates the lower body and counter-rotates the spine so a forward locomotion clip matches the character's actual movement direction, reducing the number of directional clips needed and preventing foot sliding.
**Usage:** "Orientation warping covers the diagonals, so we only need forward, back and side clips."
**Related:** 8-way directional locomotion (strafe blend), animation warping (stride and attitude warping), distance matching, foot planting / foot locking (IK foot placement)
**Plain:** Twisting a character's hips and legs on the fly toward where it is really moving, so one running animation works for many directions.
**Simple:** Like turning your legs to walk diagonally while keeping your chest facing the shop window.

### inertialization (inertial blending)
**Meaning:** An animation transition method that switches to the new pose immediately and then decays the leftover offset from the old pose using its velocity, instead of evaluating both animations during a crossfade; it looks smoother and costs less.
**Usage:** "Use inertialization on the hit reaction blend; the crossfade evaluates two poses and still looks floaty."
**Related:** pose blending (animation blending, crossfade), motion matching, animation state graph (locomotion state machine), animation update cost (pose evaluation budget)
**Plain:** A way to switch between animations smoothly by jumping to the new one straight away and gently fading out the old movement's leftover momentum.
**Simple:** Like a dancer changing steps without stopping, letting the old motion fade naturally into the new one.

### sync groups and sync markers (animation synchronization)
**Meaning:** Ways to keep blended animations in step: a sync group makes clips follow one leader's normalised time, and sync markers such as left-foot-down and right-foot-down align clips of different lengths by matching events.
**Usage:** "Add foot sync markers to the walk and jog so the blend doesn't cross the legs."
**Related:** 1D and 2D blend spaces, pose blending (animation blending, crossfade), footstep event timing (animation notifies on footfalls), walk cycle and run cycle (locomotion cycle)
**Plain:** Ways to keep two blending animations in step, like making sure the left foot lands at the same moment in both a walk and a jog.
**Simple:** Like two drummers following the same beat so their rhythms line up when they play together.

### helper bones and corrective joints
**Meaning:** Extra non-animated bones driven by rules or expressions from main joints, for example to bulge a bicep or keep volume at the elbow and shoulder, improving deformation where plain skinning fails.
**Usage:** "Add a helper bone at the knee driven by the bend angle; the joint collapses when he crouches."
**Related:** twist bones (roll bones), corrective blendshapes (pose-dependent fix-ups), driven key, control bones vs deform bones
**Plain:** Extra hidden bones that move automatically to keep a character's elbows, knees and shoulders looking natural when they bend.
**Simple:** Like padding inside a mascot costume that keeps the elbows round instead of flattening when the arm bends.

### linear blend skinning vs dual quaternion skinning (LBS vs DQS)
**Meaning:** Two vertex skinning methods: linear blend skinning averages bone matrices, which is fast but loses volume at twisted or sharply bent joints; dual quaternion skinning blends rotations properly and keeps volume, at a small extra cost and with some bulging.
**Usage:** "Switch the shoulder region to dual quaternion skinning; LBS turns the twist into a candy wrapper."
**Related:** skinning / vertex skinning, candy-wrapper effect, twist bones (roll bones), skin weights (weight painting, vertex weights)
**Plain:** Two ways of making a 3D character's skin follow its bones: one is simpler and faster but can pinch at twisting joints, the other keeps shapes fuller.
**Simple:** Like two ways of folding a garden hose: one kinks it flat, the other keeps it round at the bend.

### candy-wrapper effect
**Meaning:** A skinning artefact where a joint, typically the wrist or forearm, collapses to a thin pinched neck when twisted, because linear blend skinning averages rotations; fixed with twist bones, correctives or dual quaternion skinning.
**Usage:** "Rotating the wrist 180 degrees gives a candy-wrapper effect; add twist bones to the forearm."
**Related:** linear blend skinning vs dual quaternion skinning (LBS vs DQS), twist bones (roll bones), helper bones and corrective joints, skin weights (weight painting, vertex weights)
**Plain:** A visual glitch where a 3D character's arm or wrist twists and pinches thin in the middle, like the ends of a sweet wrapper.
**Simple:** Like twisting the ends of a toffee wrapper until the middle becomes a skinny neck.

### space switching (dynamic parenting)
**Meaning:** A rig feature that lets an animator change what a control follows, such as world, hips, chest or a held prop, during a shot while keeping its position, so a hand can stay on a weapon or a foot stay planted.
**Usage:** "Switch the left hand IK to rifle space during the reload so it stays on the magazine."
**Related:** rigging (character rig), copy transform / parent constraint, IK/FK switching (snap and blend), control rig
**Plain:** A rig option that lets an animator change what a character's hand or foot is attached to, like switching from the body to an object it holds.
**Simple:** Like holding a railing while walking, then letting go and holding your bag instead without your hand jumping.

### stretchy IK and ribbon spine
**Meaning:** Rig features for stylised motion: stretchy IK lets a limb lengthen past its rest length to reach its goal instead of locking straight, and a ribbon spine drives joints from a flexible surface so torsos and limbs bend in smooth curves.
**Usage:** "Turn on stretchy IK for the cartoon arms, and use a ribbon spine so the torso can bend like rubber."
**Related:** IK/FK (Inverse/Forward Kinematics), squash and stretch, rigging (character rig), control rig
**Plain:** Rig tricks that let a cartoon character's arms stretch longer when reaching, and its body bend in smooth bendy curves.
**Simple:** Like a rubber-hose cartoon arm that stretches to grab a cup across the table.

### ML deformer (machine-learned deformation)
**Meaning:** A trained neural network that predicts high-quality mesh deformation, such as muscle, flesh or cloth-like folds, from a character's pose, approximating an expensive offline simulation at real-time cost; Unreal ships one as the ML Deformer framework.
**Usage:** "Train the ML deformer on the muscle sim so the arms bulge at runtime without simulating flesh."
**Related:** corrective blendshapes (pose-dependent fix-ups), skinning / vertex skinning, neural network, cloth / soft body
**Plain:** A small AI model that has learned how a character's muscles and skin bulge in each pose, and quickly recreates that while the game runs.
**Simple:** Like an artist who has sketched an arm thousands of times and can instantly draw how it bulges in any position.

### pose asset and pose library
**Meaning:** Stored collections of named poses, such as hand shapes, facial expressions or key body poses, that animators apply or blend by weight; a pose asset is the engine runtime version used for facial animation and corrective poses.
**Usage:** "Drive the hand grips from the pose asset instead of keying every finger."
**Related:** blend shapes (morph targets, shape keys), facial rig with blendshapes (FACS-based face), additive animation, keyframe animation (keyframing)
**Plain:** A saved set of ready-made poses, like a fist or a smile, that animators can quickly apply or mix instead of posing everything by hand.
**Simple:** Like a drawer of rubber stamps with different faces you can stamp onto any page.

### crowd animation (vertex animation textures, animation instancing)
**Meaning:** Techniques for animating hundreds or thousands of characters cheaply, such as baking animation into vertex animation textures, sharing poses across instances, GPU instancing and animation LOD, instead of evaluating a full skeleton per character.
**Usage:** "The stadium crowd uses vertex animation textures, so 10,000 fans are one instanced draw call."
**Related:** GPU instancing (instanced rendering), animation LOD and pose culling, impostor sprites (billboard impostors), Mass Entity (Unreal Mass, MassAI)
**Plain:** Cheap ways to animate huge crowds in a game, such as sharing the same few movements among many characters, so it doesn't slow the game down.
**Simple:** Like a stadium wave where every fan does the same simple move, rather than each one dancing differently.

### Live2D (2D deformation animation)
**Meaning:** A tool and runtime that animates a single layered 2D illustration by deforming its parts with meshes and parameters, giving drawn characters head turns, breathing and expressions; common in visual novels, gacha games and virtual streaming avatars.
**Usage:** "The portrait is rigged in Live2D, so she blinks and turns her head without new drawings."
**Related:** Spine (2D skeletal animation tool), blend shapes (morph targets, shape keys), sprite (2D sprite, sprite renderer), facial rig with blendshapes (FACS-based face)
**Plain:** A tool that brings a flat drawing to life by gently bending and moving its layers, so a character can blink, breathe and tilt their head.
**Simple:** Like a paper portrait cut into layers that you nudge and bend so the character seems to look around.

### wrinkle maps
**Meaning:** Normal maps blended in by facial or body pose, such as frowning, raised brows or bent elbows, to show creases that appear only in that pose; weights usually come from blendshape or joint values, and masks limit them to regions.
**Usage:** "Drive the forehead wrinkle map from the brow-raise blendshape so the lines only appear when he's surprised."
**Related:** normal map, facial rig with blendshapes (FACS-based face), corrective blendshapes (pose-dependent fix-ups), blend shapes (morph targets, shape keys)
**Plain:** Extra surface detail that adds creases to a character's skin only when they make certain expressions, like frowning.
**Simple:** Like forehead lines that appear when you raise your eyebrows and vanish when you relax.

### IK retargeter (animation retargeting rig)
**Meaning:** An engine tool, such as Unreal's IK Retargeter, that transfers animation between skeletons with different proportions or bone names by mapping bone chains and using IK goals, so hands and feet still reach the right places.
**Usage:** "Run the mocap through the IK Retargeter; copying rotations alone puts the short character's hands through the table."
**Related:** retargeting, T-pose vs A-pose (reference pose for retargeting), IK/FK (Inverse/Forward Kinematics), retargeting ground offset
**Plain:** A tool that copies animations from one character to another with a different body shape, so a short character's hands still land in the right spot.
**Simple:** Like tailoring one dance routine for a taller partner so their hands still meet in the same place.

### line of action
**Meaning:** An imaginary curve running through a pose from head to foot that gives it direction and energy. Strong poses follow one clear curve, and reversing it between key poses makes movement feel powerful.
**Usage:** "His punch looks stiff because the line of action is straight; bend him back like a bow first."
**Related:** pose-to-pose vs straight-ahead animation, arcs, silhouette readability, anticipation
**Plain:** One sweeping line through a body that makes a pose look lively.
**Simple:** Draw a letter C, then hang a stick figure on it: it already looks as if it's throwing something.

### contact, down, passing and up poses (walk cycle keys)
**Meaning:** The four key poses of each step: heel contact, lowest point as weight lands, one leg passing the other, and highest point. Setting these before adding in-betweens gives a walk weight and rhythm.
**Usage:** "The walk floats because the down pose isn't lower than the contact."
**Related:** walk cycle and run cycle, blocking pass and spline pass, timing and spacing, foot planting
**Plain:** The four main moments of a step that animators draw first.
**Simple:** Pause a video of someone walking four times per step, and you've got the whole recipe.

### moving hold
**Meaning:** A pose that is held but keeps drifting slightly, with breath, small settling or a slow push further into the pose. A completely frozen 3D character looks dead at once, while drawn animation tolerates still frames better.
**Usage:** "Don't freeze him for twelve frames; give it a moving hold with a bit of settle."
**Related:** idle animation, timing and spacing, additive animation, 12 principles of animation
**Plain:** Holding a pose while still moving a tiny bit, so the character doesn't look frozen.
**Simple:** Like a street performer playing a statue: look closely and the chest still rises.

### bone influences per vertex (max skin influences)
**Meaning:** The number of bones allowed to move one vertex, commonly four in real-time work, with eight available for faces or detailed cloth. Extra influences are dropped or cost more, and the remaining weights must add up to one.
**Usage:** "The export cut it to four influences and now the shoulder dents; clean the weights by hand."
**Related:** skin weights, skinning / vertex skinning, linear blend skinning vs dual quaternion skinning, facial rig with blendshapes
**Plain:** How many digital bones may pull on one point of a character's skin.
**Simple:** Like a tent canvas point tied to four ropes: a fifth rope hardly helps and still has to be carried.

### root bone (skeleton root)
**Meaning:** The top bone of a skeleton, usually on the ground between the feet, from which all others descend. Root motion is read from it, so it must be separate from the hips and keep clean orientation and scale.
**Usage:** "The character slides because the motion is on the pelvis, not on the root bone."
**Related:** root motion, bone, retargeting, skeletal animation
**Plain:** The main bone of a digital skeleton that carries the whole character.
**Simple:** Like the base of a chess piece: move the base and everything on top comes along.

### weapon hand IK (left-hand IK, off-hand IK)
**Meaning:** Using inverse kinematics to keep the support hand on a weapon's grip whatever its size, with a target point on each weapon. It avoids separate animations for every gun but must fade out during reloads.
**Usage:** "Fade the left-hand IK during the reload, or the hand stays glued to the barrel."
**Related:** two-bone IK solver, socket, animation montage, aim offset
**Plain:** The game moves a character's second hand so that it always grips the weapon correctly.
**Simple:** Like a parent's hand that keeps finding the bike saddle whatever size the bike is.

### first-person arms (FP arms, viewmodel animation)
**Meaning:** Separate arm and weapon models animated for the first-person camera, often drawn with their own field of view. They can be exaggerated because only the player sees them, while others see the full third-person body.
**Usage:** "The reload looks great in the first-person arms, but the third-person body doesn't reload at all."
**Related:** first-person camera, camera stacking, weapon sway and bob, animation montage
**Plain:** The hands and weapon you see at the bottom of the screen, made only for your own view.
**Simple:** Like a puppet theatre where only the hands are finished, because the audience never sees the rest.

### game animation (animation in games)
**Meaning:** Making characters, objects and interfaces change over time during play. Unlike film animation it must respond to input and blend between clips at any moment, so responsiveness often matters as much as smoothness.
**Usage:** "The attack looks nice but takes too long to start, game animation has to feel snappy."
**Related:** animation clip, animation blending, keyframe
**Plain:** Everything that makes things in a game move, from a walking hero to a swinging door.
**Simple:** A puppeteer who must react the instant someone in the audience calls out, not follow a fixed script.

### animation curve
**Meaning:** A graph of one value over time, such as a bone's rotation or a light's brightness, defined by keys and the tangents between them. Its shape controls easing, and engines can also read curves to drive gameplay or effects.
**Usage:** "Flatten the tangent at the end of the curve so the door doesn't stop dead."
**Related:** keyframe, easing, interpolation
**Plain:** A line on a chart showing how something changes from moment to moment, which decides how the movement feels.
**Simple:** A chart of a car's speed on a short trip: gently rising, steady, then easing down to a stop.

### T-posing bug (character stuck in T-pose)
**Meaning:** A character shown in its bind pose, arms straight out, because no animation is reaching the skeleton. Typical causes are a missing or failed clip, wrong skeleton or bone names, a broken animation controller or an asset still loading.
**Usage:** "The guard is T-posing in the build, the clip isn't assigned on that variant."
**Related:** bind pose, retargeting, animation state machine
**Plain:** The character stands stiffly with arms spread because the game has no movement to play on it.
**Simple:** A string puppet nobody is holding properly: it just sits in the shape it was built in.

### looping animation (seamless loop)
**Meaning:** A clip made to repeat indefinitely, such as a walk or idle, where the end flows into the start in both pose and speed. The duplicated end frame is usually left out of playback to avoid a brief hold.
**Usage:** "Match the tangents on the first and last key, not just the pose."
**Related:** loop pop, idle animation, walk cycle
**Plain:** A movement that can play again and again without you noticing where it starts over.
**Simple:** A merry-go-round horse goes round and round with no visible first or last moment.

### loop pop (animation hitch at loop point)
**Meaning:** A visible snap or stutter each time a clip restarts, caused by the last pose or its speed not matching the first, a duplicated end frame, drifting root motion or compression errors.
**Usage:** "There's a pop in the run cycle, the left foot jumps on the wrap."
**Related:** looping animation, animation curve, root motion
**Plain:** A little jerk you see every time a repeating movement begins again.
**Simple:** A scratched record that hiccups at the same spot on every turn.

### frame rate of animation (24, 30, 60 fps clips)
**Meaning:** The number of frames per second a clip was authored or sampled at. Engines interpolate between keys, so a 30 fps clip plays correctly on a 144 Hz screen, but fast motion may need denser keys.
**Usage:** "Export the combat clips at 60, the sword arc gets cut short at 30."
**Related:** keyframe, interpolation, frame rate
**Plain:** How finely a movement was recorded, in pictures per second. The game fills in the gaps when the screen is faster.
**Simple:** A connect-the-dots drawing: more dots capture a tight curve better, while a straight part needs only a few.

### animation on twos (stepped animation)
**Meaning:** Holding each pose for two frames of a 24 fps timeline, giving about 12 poses per second. In 3D games it mimics hand-drawn or stop-motion styles by using stepped interpolation or updating the pose at a lower rate.
**Usage:** "Animate the character on twos but keep the camera and movement smooth."
**Related:** stepped interpolation, keyframe, stop motion
**Plain:** Each drawing stays on screen a bit longer, which gives a snappy cartoon feel.
**Simple:** A flip book where every picture is printed twice in a row, so the motion looks crisp and a little choppy.

### bone hierarchy (parent and child bones)
**Meaning:** The tree structure of a skeleton, in which each bone's transform is relative to its parent. Rotating a shoulder carries the arm, hand and fingers along, and one root bone sits at the top.
**Usage:** "The sword bone is parented to the spine instead of the hand, fix the hierarchy."
**Related:** skeleton, root bone, forward kinematics
**Plain:** Bones in a 3D character are linked like a family tree, so moving one also moves everything attached below it.
**Simple:** Swing your upper arm and your forearm, hand and fingers all go with it.

### bone naming convention (left and right suffixes)
**Meaning:** Consistent names for bones, including side markers such as .L and .R or _l and _r. Tools use them to mirror poses and weights and to match skeletons when retargeting, and renaming later breaks existing animations.
**Usage:** "Mirroring does nothing because half the bones say Left and half say .R."
**Related:** weight mirroring, retargeting, bone hierarchy
**Plain:** Agreed labels for a character's bones, so the software knows which is the left hand and which is the right.
**Simple:** Marking a pair of skates L and R, so you and the shop never mix them up.

### socket (attachment point)
**Meaning:** A named transform on a skeleton or mesh, such as on the right hand or back, where weapons, hats or effects are attached. It moves with its bone, and its offset can be adjusted without changing the skeleton.
**Usage:** "Add a holster socket on the hip and swap the pistol over when it's put away."
**Related:** bone hierarchy, skeleton, attachment
**Plain:** A marked spot on a character where items can be stuck on, so they move along with the body.
**Simple:** A tool belt loop: hang the hammer there and it goes wherever you walk.

### humanoid vs generic rig
**Meaning:** A humanoid rig maps a skeleton onto a standard human bone layout, so clips can be shared across different characters. A generic rig plays animation on the skeleton as it is, suited to creatures and machines, with less automatic reuse.
**Usage:** "Import the spider as generic, humanoid only works for two arms and two legs."
**Related:** retargeting, avatar mapping, skeleton
**Plain:** Human-shaped characters can borrow each other's movements. Unusual creatures need their own.
**Simple:** Shirts in standard sizes fit many people, but an octopus needs one made just for it.

### animation speed matching (playback rate)
**Meaning:** Scaling a locomotion clip's playback rate to the character's actual movement speed so the feet don't slide. It works within a modest range, and beyond that you blend to a different gait or adjust stride.
**Usage:** "Set the play rate to current speed divided by the speed the walk was authored at."
**Related:** foot sliding, blend tree, root motion
**Plain:** The walking movement is sped up or slowed down so the steps fit how fast the character travels.
**Simple:** Pedaling a bike: the faster you roll, the faster your legs go round.

### quadruped animation (four-legged gait)
**Meaning:** Animating four-legged creatures, whose gaits such as walk, trot, canter and gallop differ in footfall order and timing. Rigs need a flexible spine, and blending between gaits and fitting feet to slopes is harder than for two legs.
**Usage:** "That horse is trotting with a walk's footfalls, check the leg timing."
**Related:** gait, inverse kinematics, blend tree
**Plain:** Making animals with four legs move convincingly. The order in which the feet land changes with speed.
**Simple:** A dog strolls one paw at a time, then trots with diagonal paws landing together.

### wing and tail animation
**Meaning:** Motion for creature appendages, done with keyframes for deliberate actions such as wingbeats and with chain or spring simulation for trailing follow-through. Overlapping delay from base to tip makes it look organic.
**Usage:** "Keyframe the flap, then let the tail run on spring bones."
**Related:** follow-through, spring bones, procedural animation
**Plain:** Making wings flap and tails swing so the tips lag a little behind, which looks natural.
**Simple:** Flick a ribbon: your hand moves first and the far end catches up afterwards.

### spider legs (procedural leg stepping)
**Meaning:** Moving a multi-legged creature by code: each foot stays planted until the body leaves it too far behind, then steps to a new ground point, found by raycasts. Inverse kinematics bends the legs, and neighboring legs take turns.
**Usage:** "Don't let adjacent legs step together or the spider looks like it's hopping."
**Related:** inverse kinematics, raycast, procedural animation
**Plain:** Instead of a recorded walk, the game works out where each leg should step as the creature moves over the ground.
**Simple:** Climbing over rocks, you leave a foot where it is until you've moved too far, then find it a new hold.

### ragdoll blend (get-up animation)
**Meaning:** The transition from a physics-driven fallen body back to animation. The game aligns the root with the ragdoll, picks a front or back get-up clip and blends from the captured pose so the character doesn't snap.
**Usage:** "He teleports when he stands up, move the root to the pelvis before the ragdoll blend."
**Related:** ragdoll, animation blending, root bone
**Plain:** After a character flops to the ground, the game smoothly hands control back so it can stand up naturally.
**Simple:** After a tumble you first notice whether you're on your back or front, then get up the matching way.

### property animation (animating lights, doors, UI)
**Meaning:** Changing any exposed value over time with keyframes or tweens, such as a door's rotation, a light's intensity or a button's scale, without a skeleton. Engines can also trigger events at set points.
**Usage:** "No need for a rig, just keyframe the lamp's intensity and color."
**Related:** tweening, animation curve, animation event
**Plain:** Making any setting change smoothly, so lamps can flicker and menus can slide in.
**Simple:** A dimmer switch turned slowly: nothing has joints, yet the room visibly changes over time.

### mechanical rig (pistons, gears)
**Meaning:** A rig for machines, where rigid parts follow bones or constraints without soft deformation. Aim constraints keep piston halves pointing at each other and drivers tie gear rotations together by ratio.
**Usage:** "Constrain both piston halves to aim at each other and they'll slide on their own."
**Related:** constraint, driver, rigid skinning
**Plain:** Setting up a machine's parts so that moving one makes the others move correctly, without anything bending like rubber.
**Simple:** On a bicycle, turning the pedals turns the chain and the wheel, each part stiff but linked.

### GPU skinning
**Meaning:** Calculating the bone-weighted vertex positions of a character on the graphics processor instead of the CPU. The engine sends bone matrices, and a shader or compute pass deforms the mesh, which helps with many animated characters.
**Usage:** "Turn on GPU skinning, the CPU is drowning with this crowd on screen."
**Related:** skinning, skin weights, compute shader
**Plain:** The graphics chip, not the main processor, does the work of bending a character's body as its bones move.
**Simple:** A choreographer calls out a few moves and a large troupe carries them out all at once.

### skinning artifacts (collapsing elbow, spikes)
**Meaning:** Deformation faults in a skinned mesh, such as joints losing volume, twisted wrists pinching or stray vertices stretching out. They come from poor weights, missing helper or twist bones, thin edge loops or limits of linear blend skinning.
**Usage:** "The elbow collapses past ninety degrees, add a loop and fix the weights."
**Related:** weight painting, linear blend skinning, twist bone
**Plain:** Parts of a character crumple or stick out oddly when it bends, because the surface follows the bones badly.
**Simple:** A badly sewn sleeve bunches up and pulls when you bend your arm.

### mesh explodes after import (broken skin weights)
**Meaning:** A skinned model whose vertices fly out into long spikes once animated, usually from mismatched bone order or skeleton, bad bind pose, unapplied scale, unweighted vertices or an export that dropped bone influences.
**Usage:** "It looks fine in bind pose and explodes on frame one, the skeleton doesn't match the skin."
**Related:** bind pose, skin weights, scale mismatch on import
**Plain:** After bringing a character into the game, its surface shoots off in all directions as soon as it moves.
**Simple:** A tent with its ropes tied to the wrong pegs turns into a wild tangle once you pull it up.

### reference footage (animation reference)
**Meaning:** Video of real movement, filmed by the animator or gathered, that is studied for timing, weight and posture. Animators usually exaggerate and shorten it for games instead of copying it frame for frame.
**Usage:** "Film yourself doing the jump before you key it, you'll see the arm swing you missed."
**Related:** rotoscoping, keyframe, anticipation
**Plain:** Watching video of real motion to get an animation right.
**Simple:** Checking a photo of a horse before drawing one, so the knees bend the right way.

### animation retarget mismatch (broken shoulders, floating hands)
**Meaning:** Errors when a clip made for one body is applied to another with different proportions, rest pose or bone mapping: twisted shoulders, hands missing a weapon or feet sliding. Fixes include matching retarget poses, correcting the mapping and adding IK.
**Usage:** "The shoulders shrug up on the dwarf, our retarget pose is an A-pose and the source is a T-pose."
**Related:** retargeting, inverse kinematics, humanoid vs generic rig
**Plain:** Movement borrowed from one character looks wrong on another with a different build.
**Simple:** A tall person's way of reaching a shelf leaves a short person grabbing at air.

### Rive and Lottie (vector animation files)
**Meaning:** Two ways to ship lightweight vector animation in interfaces. Lottie is a JSON-based format commonly exported from motion design tools. Rive has its own editor and runtime format with state machines for interactive animation.
**Usage:** "Use Rive for the button that reacts to hover and press, Lottie is enough for the loading spinner."
**Related:** vector graphics, animation state machine, UI animation
**Plain:** File types for smooth animated graphics made from shapes, so they stay sharp at any size and take little space.
**Simple:** Instructions for drawing a dancing star, replayed at any size, instead of a video of one.

### DragonBones
**Meaning:** A free 2D skeletal animation tool with runtimes for several engines, where flat character parts are attached to bones and animated. It is an older project, so check that a maintained runtime exists for your engine.
**Usage:** "The old mobile title's characters are DragonBones files, we need a runtime or a re-export."
**Related:** skeletal animation, sprite animation, Spine
**Plain:** A program for animating flat drawings by giving them a skeleton.
**Simple:** A paper puppet with pins at the joints, posed on a computer.
