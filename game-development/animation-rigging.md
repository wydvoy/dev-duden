### skeletal animation (skeleton)
**Meaning:** A hierarchy of bones (joints) that deform a mesh; each vertex is weighted to one or more bones for skinning.
**Usage:** "The skeleton has 42 bones; the exporter generates the bind pose inverse for the GPU skinning shader."
**Related:** skinning, vertex weights, bind pose, hierarchy

### blend tree
**Meaning:** A state machine that blends multiple animation clips based on parameters (speed, direction, weight) for smooth transitions.
**Usage:** "The blend tree interpolates between run, walk, and idle based on the character's movement speed."
**Related:** animation states, parameter mapping, cross-fade, state machine

### IK/FK (Inverse/Forward Kinematics)
**Meaning:** FK chains bones from root to tip; IK solves for joint angles given an end-effector target position.
**Usage:** "FK for the upper body during aiming; IK for the feet when walking on uneven terrain."
**Related:** joint chains, end-effector, solver, rotation limits

### root motion
**Meaning:** Animation data that contains the root bone's position/rotation per frame; used to move the character controller without manual integration.
**Usage:** "Root motion from the run cycle drives the character; the animator approved the speed scaling."
**Related:** animation delta, position integration, frame-to-frame, locomotion

### retargeting
**Meaning:** Mapping animation from a source skeleton to a target skeleton with different bone structure or count.
**Usage:** "Retargeting the hero animation to the goblin skeleton; we adjust the bone hierarchy manually."
**Related:** skeleton mapping, bone chain, source/target, DrivenKey

### motion matching
**Meaning:** A runtime technique that selects the most visually similar animation clip from a database based on the desired movement direction and speed.
**Usage:** "Motion matching selects the best snippet from the database; the character responds instantly to player input."
**Related:** animation database, direction query, snippet selection, blending

### animation notifiers
**Meaning:** Events embedded in an animation clip (notifies) that trigger gameplay logic at specific frames (e.g., foot contact, spell cast).
**Usage:** "The foot notifier at 12 frames triggers the footstep audio; the designer tuned the timing."
**Related:** timeline events, frame events, gameplay trigger, animation curve

### additive animation
**Meaning:** An animation that is added on top of the base pose (such as a weapon reload or aiming offset) without replacing the entire animation.
**Usage:** "Additive reload animation is layered over the idle pose; the weapon animates independently."
**Related:** layering, pose offset, weapon animation, overlay

### skinning limits
**Meaning:** The maximum number of bone influences per vertex; typically 4 bones per vertex for GPU skinning performance.
**Usage:** "We cap skinning at 4 bones per vertex; additional bones are averaged for visual quality."
**Related:** bone matrix palette, GPU skinning, CPU skinning, four-bone limit

### driven key
**Meaning:** A animation system where one attribute drives another (e.g., rotating a joint controls a facial expression).
**Usage:** "Driven key makes the character's eye look toward the target; the animator sets the driver and driven attributes."
**Related:** attribute mapping, expression blend, facial rig, control curve

### control rig
**Meaning:** A rigging system that provides artists intuitive control over complex character movements without needing to manipulate individual bones.
**Usage:** "The control rig lets the animator pose the character's face using high-level controls; the underlying bone chain updates automatically."
**Related:** high-level controls, bone chain, automated rigging, artist workflow

### geometry cache
**Meaning:** Pre-computed deformation data (often used for fluid or cloth simulation) that can be cached and playback at runtime without real-time computation.
**Usage:** "Geometry cache replays the pre-simulated water splash; no cloth solver needed at runtime."
**Related:** fluid simulation, pre-computed data, playback, runtime performance

### vertex paint
**Meaning:** Painting vertex colors or weights directly on the mesh; often used for custom shader effects or vertex painting-based blending.
**Usage:** "Vertex paint drives the blend between two materials on the character's chest; the artist paints the transition area."
**Related:** vertex colors, weight painting, shader blending, material mix

---
### two-bone IK solver
**Meaning:** An analytic inverse-kinematics solution for a two-joint chain (upper and lower arm or leg) reaching a target position.
**Usage:** "Two-bone IK plants the foot on the stair; the pole vector keeps the knee forward."
**Related:** pole vector, FABRIK, CCD IK, IK/FK

### pole vector
**Meaning:** A control defining which direction a joint (elbow, knee) bends within the IK chain.
**Usage:** "The knee flips backward without a pole vector locked ahead of the character."
**Related:** two-bone IK, joint limits, IK chain direction

### FABRIK IK
**Meaning:** A fast iterative IK solver (forward and backward reaching) that fits a bone chain to a target without rotation math per joint.
**Usage:** "FABRIK drives the tail chain; it's cheap and never fully straightens."
**Related:** CCD IK, two-bone IK, iterative IK, chain solving

### cyclic coordinate descent (CCD IK)
**Meaning:** An iterative IK method rotating each joint from end effector toward target, one joint at a time until convergence.
**Usage:** "CCD IK converges fine for the neck look-at, but use two-bone for legs."
**Related:** FABRIK, two-bone IK, look-at constraint, solver iterations

### joint limits and twist limits
**Meaning:** Per-joint rotation ranges preventing impossible poses, including twist range that stops limbs winding like a towel.
**Usage:** "Twist limits on the forearm stopped the skin corkscrewing on the punch."
**Related:** pole vector, skeleton constraints, IK solver

### squash and stretch
**Meaning:** Exaggerating volume change during motion (squash on impact, stretch through a leap) while roughly preserving volume.
**Usage:** "Squash and stretch on the landing sells the weight; rigid motion reads like a robot."
**Related:** anticipation, follow-through, volume preservation, cartoon motion

### anticipation, overshoot, follow-through
**Meaning:** Animation principles: preparing before an action, moving past the target, and letting secondary parts settle after.
**Usage:** "Add anticipation before the jump and overshoot on landing; follow-through carries the tail."
**Related:** squash and stretch, easing curves, secondary motion

### easing curves (bezier tangents)
**Meaning:** Curve shapes between keys (ease in, out, inout) controlling acceleration over an animation segment.
**Usage:** "Ease-out on the recoil snappy; ease-in feels like the gun is dragging."
**Related:** keyframe tangents, interpolation, anticipation, motion feel

### tangent types (auto / clamped / broken keys)
**Meaning:** Keyframe tangent modes: auto smooths, clamped prevents overshoot, broken lets the two sides of a key differ for sharp hits.
**Usage:** "Broken tangents on the impact frame; auto tangents rounded the hit away."
**Related:** easing curves, graph editor, keyframes, overshoot

### 1D and 2D blend spaces
**Meaning:** Animation graphs blending clips by parameters: one axis for speed, two axes for speed plus direction.
**Usage:** "2D blend space for strafing; 1D made diagonal runs look wrong."
**Related:** locomotion parameters, blend tree, motion matching

### blend-space parameters (speed / direction)
**Meaning:** The input values driving locomotion blending, usually velocity magnitude and heading relative to the character.
**Usage:** "Feed the blend space actual velocity, not input axes; slopes expose the difference."
**Related:** blend spaces, stride scaling, locomotion graph

### stride scaling and foot sliding
**Meaning:** Scaling animation stride to match ground speed so feet do not slide relative to the floor during locomotion.
**Usage:** "Foot sliding on the sprint; scale stride to velocity or retarget a faster cycle."
**Related:** foot planting, root motion, locomotion, stride length

### foot planting / foot locking (IK foot placement)
**Meaning:** Locking a foot to its planted world position during a step using IK, so the foot stays fixed as the body moves over it.
**Usage:** "Foot locking on the ladder climb sells the grip; without it feet skate through rungs."
**Related:** foot IK, two-bone IK, ground alignment, procedural placement

### in-place animation
**Meaning:** A locomotion clip with no forward translation, where game code moves the character and the clip only cycles the legs.
**Usage:** "In-place run cycles animate fine at any speed; root motion fights the navmesh."
**Related:** root motion, stride scaling, locomotion, nav sync

### root motion extraction
**Meaning:** Extracting translation and rotation curves from a clip so gameplay movement follows the animation's root track.
**Usage:** "Root motion extraction on the dash; the curve defines the lunge distance."
**Related:** root motion, in-place animation, motion warping, animation curves

### turn-in-place animation
**Meaning:** A dedicated clip rotating the character on the spot to face a new heading without locomotion.
**Usage:** "Turn-in-place for the guard's head sweep; blending from idle reads better."
**Related:** locomotion graph, blend spaces, heading, yaw

### procedural walk cycle
**Meaning:** A gait generated at runtime from parameters (step length, cadence, hip sway) instead of played from captured clips.
**Usage:** "Procedural walk for the quadrupeds; we never mocap'd a hundred creature gaits."
**Related:** foot IK, stride scaling, spine bend, procedural animation

### foot placement (procedural ground adaptation)
**Meaning:** Raycasting from feet to ground and adjusting leg IK and pelvis height so characters conform to uneven terrain.
**Usage:** "Foot placement raycasts each step; slopes finally stop floating one boot in air."
**Related:** foot IK, ground snap, pelvis height, terrain conforming

### pelvis height adjustment
**Meaning:** Raising or lowering the pelvis so legs reach the ground on slopes and stairs while keeping the upper body stable.
**Usage:** "Pelvis height follows the lower foot on stairs; fixed height sinks the upper leg."
**Related:** foot placement, spine bend, ground alignment

### dynamic spring bone (spring jiggle bone)
**Meaning:** A simulated secondary bone driven by spring physics, used for hair, tassels, tails, and jiggle accents.
**Usage:** "Spring bones on the ponytail overshoot on the land; tune damping per bone length."
**Related:** verlet simulation, secondary motion, hair bones, physics bones

---
### verlet simulation for hair and cloth bones
**Meaning:** Integrating points with distance constraints to simulate hair, capes, and cloth on bones without a full physics solver.
**Usage:** "Verlet sticks for the cape slipped through the shoulders; add collision spheres on the torso."
**Related:** spring bones, secondary motion, cloth simulation, distance constraints

### animation compression (keyframe quantization)
**Meaning:** Reducing animation storage by quantizing curves and dropping redundant keys, trading a little fidelity for memory and streaming cost.
**Usage:** "Quantization to 16-bit curves halved the anim memory; fingers still tracked fine."
**Related:** keyframe reduction, animation streaming, curve compression, memory budget

### animation LOD and pose culling
**Meaning:** Reducing update rate or fidelity of distant characters' poses, or skipping off-screen pose evaluation entirely.
**Usage:** "Animation LOD at 30 m updates poses every third tick; the crowd still reads fine."
**Related:** pose culling, distance update rate, skinning cost, off-screen culling

### animation streaming (async animation loading)
**Meaning:** Loading animation clips asynchronously as characters enter relevance, avoiding hitches when assets pop in.
**Usage:** "Animation streaming stalls on the boss intro; preload the montage set at level load."
**Related:** async loading, pose streaming, memory budget, asset loading

### animation state graph (locomotion state machine)
**Meaning:** A state chart of poses and transitions (idle, walk, jump, land) governing which clip plays and when blends happen.
**Usage:** "The state graph loops walk-to-idle wrong; add a decel blend exit condition."
**Related:** blend spaces, locomotion, transition rules, montage

### animation warping (stride and attitude warping)
**Meaning:** Adjusting playback speed and root orientation at runtime so feet land and bodies align with targets without re-authoring clips.
**Usage:** "Stride warping stretches the step to the marker; attitude warping rotates the lean into the turn."
**Related:** motion warping, stride scaling, foot placement, root motion

### motion warping (target-aligned animation)
**Meaning:** Warping root motion at runtime so a character's animation trajectory passes through a gameplay target, such as a strike or vault.
**Usage:** "Motion warping snaps the lunge onto the enemy; the raw clip undershot by half a meter."
**Related:** animation warping, root motion extraction, trajectory alignment

### footstep event timing (animation notifies on footfalls)
**Meaning:** Animation notifications fired at contact frames so audio, VFX, and gameplay trigger exactly when feet land.
**Usage:** "Footstep notifies were two frames late after retargeting; nudge the notify offsets."
**Related:** animation notifiers, audio triggers, contact frames, retargeting

### retargeting ground offset
**Meaning:** Correcting height differences between source skeleton and target rig so retargeted feet still meet the floor.
**Usage:** "Retargeted clip floats 8 cm; apply the ground offset from pelvis height difference."
**Related:** retargeting, T-pose/A-pose, foot planting, root scale

### T-pose vs A-pose (reference pose for retargeting)
**Meaning:** The standardized rest poses (arms straight out vs angled down) that rigs share so clips retarget cleanly between characters.
**Usage:** "The source is an A-pose and the target expects T-pose; shoulders exploded on retarget."
**Related:** retargeting, bind pose, skeleton mapping, shoulder chain

### mirror animation (left-right mirroring)
**Meaning:** Flipping a clip horizontally to reuse a right-side action on the left, with attention to handed props and asymmetry.
**Usage:** "Mirror the reload for the left-handed variant; the magazine well flips correctly."
**Related:** retargeting, symmetry, handedness, clip reuse

### facial rig with blendshapes (FACS-based face)
**Meaning:** A face rig built from blendshapes approximating Facial Action Coding System units, posed by sliders or curves.
**Usage:** "FACS blendshapes drive the brow raise; the lip shapes stack on top per phoneme."
**Related:** corrective blendshapes, lip sync, visemes, facial animation

### corrective blendshapes (pose-dependent fix-ups)
**Meaning:** Extra shapes triggered by joint poses to fix skinning collapses at elbows, shoulders, and knees.
**Usage:** "Corrective shape on the elbow fixes the pinch when the arm fully bends."
**Related:** facial blendshapes, skinning weights, pole vector, joint deformation

### lip sync (phoneme to viseme)
**Meaning:** Matching mouth shapes (visemes) to spoken phonemes, authored or generated from dialogue audio.
**Usage:** "Lip sync is off by a syllable in the close-up; shift the viseme track earlier."
**Related:** visemes, facial rig, dialogue audio, blendshapes

### eye blink and gaze control
**Meaning:** Procedural eye behavior: scheduled blinks, saccades, and look-at targets layered on the face rig.
**Usage:** "Random blink timing plus gaze at the speaker stopped the stare-into-void look."
**Related:** look-at constraint, facial rig, idle behaviors, saccade

### animation cleanup (penetration and foot-skate fixes)
**Meaning:** Post-capture fixes removing foot sliding, interpenetration, and ground penetration from motion data.
**Usage:** "Cleanup pass removed the knee-through-floor frames; raw capture was unusable unedited."
**Related:** foot sliding, retargeting, contact constraints, mocap cleanup

### dope sheet and graph editor workflow
**Meaning:** Timeline (dope sheet) and curve (graph editor) views for adjusting timing, tangents, and values of keyframes.
**Usage:** "The graph editor shows the overshoot; break those tangents before export."
**Related:** easing curves, tangent types, keyframe editing, curve review

### onion skinning (animation review overlay)
**Meaning:** Showing ghosted previous and next poses overlaid on the current frame to judge spacing and arcs.
**Usage:** "Onion skinning exposed the rubber-hose arm; spacing collapses between frames two and three."
**Related:** pose review, spacing, arcs, animation principles

### control bones vs deform bones
**Meaning:** The rig split between control bones manipulated by animators (with IK and constraints) and deform bones that actually skin the mesh.
**Usage:** "Animators touch control bones only; deform bones stay locked under the skin weights."
**Related:** IK bones, skeleton hierarchy, bone naming, bind pose

### IK/FK switching (snap and blend)
**Meaning:** Switching a limb between IK and FK control, with snap or blend poses so the handoff does not pop.
**Usage:** "IK/FK switch pops the elbow; add a snap pose matched to the current FK angles."
**Related:** two-bone IK, pole vector, FK chain, control rig

### bind pose integrity (setup pose)
**Meaning:** The zero/rest pose stored with the skeleton that skinning math depends on; edits here break every weight downstream.
**Usage:** "Someone moved the bind pose; every skin weight in the asset is now wrong."
**Related:** T-pose/A-pose, skeleton, skinning weights, rig export

### aim / look-at constraint
**Meaning:** A constraint rotating a bone or chain to point at a target, used for heads, turrets, and carried objects.
**Usage:** "Look-at constraint aims the head; clamp the yaw so necks don't do the full exorcist."
**Related:** CCD IK, two-bone IK, copy transform constraint, gaze

### copy transform / parent constraint
**Meaning:** Constraints making one bone follow another's transform partially or fully, with offsets to preserve initial alignment.
**Usage:** "Parent constraint attaches the weapon to the hand bone; offset keeps the grip aligned."
**Related:** aim constraint, attachment socket, weapon mount, offset pose

### full-body IK (FBIK)
**Meaning:** An IK solver that adjusts the whole skeleton together, spine, hips and limbs, to reach several targets at once while keeping balance and natural posture.
**Usage:** "With full-body IK the character leans into the reach instead of stretching one arm out of its socket."
**Related:** IK/FK, two-bone IK solver, FABRIK IK, foot placement

### pose blending (animation blending, crossfade)
**Meaning:** Mixing two or more animation poses by weight, per bone, to transition between clips or combine them, such as walk to run or idle to aim.
**Usage:** "The blend from run to stop is 0.1 s, which is why the feet slide; give it 0.25 and sync the foot phase."
**Related:** blend tree, 1D and 2D blend spaces, additive animation

### blend shapes (morph targets, shape keys)
**Meaning:** Stored vertex offsets for a whole mesh that can be mixed in by weight, used for facial expressions, corrective shapes and other deformation bones cannot do well.
**Usage:** "Each face has 52 blend shapes; keep them under budget on mobile or move the cheeks to bones."
**Related:** facial rig with blendshapes, corrective blendshapes, lip sync

### secondary motion (overlapping action)
**Meaning:** Movement that follows the main action with a delay, such as hair, cloth, ears or a backpack swinging after the body stops, which makes motion feel physical.
**Usage:** "Add secondary motion to the ponytail; the landing feels stiff because nothing keeps moving."
**Related:** dynamic spring bone, follow-through, cloth / soft body
