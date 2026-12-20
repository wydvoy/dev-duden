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
