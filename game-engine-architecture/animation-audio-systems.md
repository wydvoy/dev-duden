# Animation and audio systems

How engines play animation and sound.

### animation system (animation runtime)
**Meaning:** The engine part that poses every animated character each frame. It advances clip times, samples and blends poses, applies adjustments such as inverse kinematics, and hands the final bone transforms to skinning.
**Usage:** "The animation system takes 4 ms with a crowd on screen, so we need to run it on worker threads."
**Related:** animation graph, pose sampling (animation sampling), skinning (linear blend skinning, vertex weights), animation state machine
**Plain:** This is the part of the game software that makes characters move. Many times a second it works out where every body part should be.
**Simple:** A puppeteer who pulls the strings into a new position for each picture, so the puppet seems to walk.

### skeletal animation (skinned animation)
**Meaning:** Animating a character by moving a hierarchy of bones and letting the mesh follow. The engine stores only bone motion in clips, so characters with the same skeleton can share them, which saves much memory compared with storing every vertex.
**Usage:** "We use skeletal animation for all humanoids so one walk cycle works for every NPC."
**Related:** bone (joint), skinning (linear blend skinning, vertex weights), animation clip (animation sequence), bind pose (T-pose, reference pose)
**Plain:** The character has an invisible skeleton inside. The animation moves the skeleton, and the visible body bends along with it.
**Simple:** A wire armature inside a clay figure: bend the wire at the elbow and the clay arm bends with it.

### bone (joint)
**Meaning:** One node in a skeleton hierarchy, stored as a position, rotation and scale relative to its parent. The engine multiplies down the chain to get each bone's world transform, and the number of bones drives animation and skinning cost.
**Usage:** "The cape has thirty extra bones, which is too many for the distant version of the character."
**Related:** skeletal hierarchy, skeletal animation (skinned animation), forward kinematics (FK), local-to-world transform
**Plain:** A bone is one movable piece of a character's inner skeleton. Moving it also moves everything attached further down.
**Simple:** When you raise your upper arm, your forearm and hand come along without you moving them separately.

### skinning (linear blend skinning, vertex weights)
**Meaning:** Deforming a mesh so it follows its skeleton. Each vertex lists the bones that influence it and a weight for each, and linear blend skinning averages the bone transforms by those weights.
**Usage:** "The shoulder collapses when the arm goes up, so the skinning weights there need another pass."
**Related:** bone (joint), bind pose (T-pose, reference pose), compute skinning (GPU skinning), morph target (blend shape)
**Plain:** Skinning decides how the surface of a character moves with the skeleton inside. Each point can follow one bone or a mix of several.
**Simple:** The sleeve fabric near your elbow follows partly your upper arm and partly your forearm, so it folds smoothly.

### compute skinning (GPU skinning)
**Meaning:** Doing the skinning math on the graphics card, often in a compute shader that writes the deformed vertices to a buffer. Shadow passes and the main view can reuse that buffer, and the CPU only uploads bone matrices.
**Usage:** "With compute skinning we deform each character once and use the result in every shadow pass."
**Related:** skinning (linear blend skinning, vertex weights), async compute, storage buffer (SSBO), crowd rendering (instanced animation)
**Plain:** The graphics chip (GPU) bends the character models instead of the main processor (CPU), because it can handle many points at once.
**Simple:** Instead of one person folding a thousand paper cranes, a thousand people each fold one at the same time.

### bind pose (T-pose, reference pose)
**Meaning:** The skeleton pose in which the mesh was attached to its bones. Skinning measures how far each bone has moved from this pose, and a wrong or mismatched bind pose stretches or twists the model.
**Usage:** "The character explodes on import because the mesh and the clip have different bind poses."
**Related:** skinning (linear blend skinning, vertex weights), bone (joint), animation retargeting
**Plain:** The neutral starting posture of a character, often standing with arms stretched out to the sides. All movement is measured from it.
**Simple:** Like a tailor's dummy standing still while the clothes are pinned on. Every later movement starts from that fitting.

### animation clip (animation sequence)
**Meaning:** A stored piece of motion, such as walking or reloading, with tracks of bone transforms over time. The engine can sample it at any moment, loop it, play it at another speed or blend it with other clips.
**Usage:** "The run clip doesn't loop cleanly, there's a visible pop at the end."
**Related:** keyframe, pose sampling (animation sampling), pose blending (animation blending, crossfade), curve compression
**Plain:** A saved movement that the game can play whenever it is needed, for example a jump or a wave.
**Simple:** A short recorded dance move that any dancer with the same body shape can perform again on request.

### keyframe
**Meaning:** A stored value of a bone or property at a particular time in a clip. The animation runtime interpolates between neighboring keyframes, and dropping keys that interpolation can rebuild is a common way to shrink clips.
**Usage:** "The importer keeps a keyframe on every tick, so strip the ones that don't change anything."
**Related:** animation clip (animation sequence), curve compression, pose sampling (animation sampling)
**Plain:** A saved snapshot of a position at one moment. The computer fills in the movement between snapshots by itself.
**Simple:** Mark where a ball is at the start and at the end of one second, and the game draws all positions in between.

### pose sampling (animation sampling)
**Meaning:** Reading a clip at the current playback time to produce a pose, meaning a transform for every bone. It usually interpolates between two stored keys and runs for every playing clip on every character, so data layout matters.
**Usage:** "Sampling is the slow part here, the tracks are scattered all over memory."
**Related:** animation clip (animation sequence), keyframe, pose blending (animation blending, crossfade), data locality
**Plain:** The game asks the saved movement where every body part is right now, at this exact moment.
**Simple:** Pausing a video at a precise second to see how the person is standing at that instant.

### pose blending (animation blending, crossfade)
**Meaning:** Combining two or more poses with weights, bone by bone, to get one result. A crossfade shifts the weight from the old clip to the new one over a short time so the character doesn't snap between moves.
**Usage:** "Add a 0.2 second crossfade from run to idle, right now the legs jump."
**Related:** blend tree (blend space), animation state machine, additive animation (animation layer), motion matching
**Plain:** The game mixes two movements so one flows into the other without a sudden jump.
**Simple:** Like a DJ fading one song out while the next fades in, but with walking and standing.

### blend tree (blend space)
**Meaning:** A structure that mixes several clips according to live parameters. A blend space places clips on axes such as speed and direction and weights the nearest ones, while a blend tree chains such mixing nodes to build the final pose.
**Usage:** "Put walk, jog and sprint in a blend space on speed and the transitions take care of themselves."
**Related:** pose blending (animation blending, crossfade), animation graph, animation state machine
**Plain:** A setup that picks and mixes movements based on numbers from the game, such as how fast the character is moving.
**Simple:** Turn the speed dial halfway between walking and running, and the character does something in between: a jog.

### additive animation (animation layer)
**Meaning:** A clip stored as the difference from a reference pose and added on top of whatever is already playing. Layers often apply it to selected bones, so breathing, recoil or leaning work over many base movements.
**Usage:** "Make the hit reaction additive so it plays on top of both running and crouching."
**Related:** pose blending (animation blending, crossfade), animation state machine, bone (joint)
**Plain:** A small extra movement placed on top of a bigger one, for example breathing while walking.
**Simple:** You can wave while you walk. The wave is added to the walk, and your legs carry on as before.

### animation state machine
**Meaning:** A graph of animation states such as idle, run and jump, each playing a clip or blend tree, with conditions and blend times on the transitions between them. Gameplay code sets parameters and the machine decides which motion plays.
**Usage:** "The character gets stuck in the fall state because no transition checks for being grounded."
**Related:** state machine (FSM, finite state machine), blend tree (blend space), pose blending (animation blending, crossfade), animation graph
**Plain:** A set of rules that says which movement a character plays now and when it may switch to another one.
**Simple:** From sitting you can stand up, and from standing you can run, but you can't run while still in the chair.

### animation event (anim notify)
**Meaning:** A marker placed at a time in a clip that calls game code or starts an effect when playback passes it. It keeps footsteps, weapon hits and particles in step with the motion, but can be skipped or weakened by blending.
**Usage:** "Put an anim notify where the foot touches the ground and play the step sound from there."
**Related:** animation clip (animation sequence), audio event (sound event), event (game event), particle system (VFX system)
**Plain:** A tag inside a movement that says to do something at exactly this moment, such as play a sound.
**Simple:** A note in a play script that says a door slams on this line, so sound and acting happen together.

### root motion
**Meaning:** Using the movement of the skeleton's root bone in a clip to move the character in the world. The engine extracts that change each frame and feeds it to collision and physics, which avoids sliding feet but gives gameplay code less direct control.
**Usage:** "The dodge roll uses root motion, so the distance is whatever the animator made it."
**Related:** animation clip (animation sequence), foot IK (foot placement), simulation and presentation separation (sim-view split)
**Plain:** The recorded movement itself carries the character forward, instead of the program pushing the character and playing steps on top.
**Simple:** On a real walk, your steps are what move you. You aren't rolling on a cart while your legs swing.

### inverse kinematics (IK)
**Meaning:** Computing bone rotations backward from a goal, so the end of a chain such as a hand or foot reaches a target point. Engines run it after clip sampling to fit movements to the world, for example gripping a ledge.
**Usage:** "Use IK so the left hand stays on the rifle no matter which weapon model is equipped."
**Related:** forward kinematics (FK), foot IK (foot placement), bone (joint), animation system (animation runtime)
**Plain:** You say where the hand should end up, and the game works out how the shoulder and elbow must bend to get it there.
**Simple:** Reaching for a cup, you think about the cup, not about angles. Your arm sorts out the elbow by itself.

### forward kinematics (FK)
**Meaning:** Computing where each bone ends up by applying local rotations from the root down the chain. It is the normal step that turns a sampled pose into model or world transforms, and it is cheap and predictable compared with solving for a target.
**Usage:** "After blending in local space we run FK once to get the model-space matrices."
**Related:** inverse kinematics (IK), bone (joint), transform propagation, pose sampling (animation sampling)
**Plain:** Knowing how much every joint is bent, the game calculates where the hand or foot ends up.
**Simple:** Turn your shoulder, then your elbow, then your wrist, and see where your fingertip lands.

### motion matching
**Meaning:** An animation technique that searches a large database of captured motion for the frame that best fits the current pose and the intended path, then blends to it. It replaces many hand-built transitions but costs memory and search time.
**Usage:** "With motion matching we dropped half the transition graph, but the database needs far more mocap."
**Related:** animation state machine, pose blending (animation blending, crossfade), animation clip (animation sequence)
**Plain:** The game keeps lots of recorded movement and keeps picking the piece that best continues what the character is doing and wants to do.
**Simple:** Like a dancer who knows thousands of steps and picks whichever fits both the current stance and where they want to go.

### animation retargeting
**Meaning:** Transferring motion made for one skeleton onto another with different proportions or bone names. The engine maps matching bones and corrects lengths and reference poses, so one library of clips serves many characters.
**Usage:** "Retarget the human walk to the dwarf, then fix the hands that now clip into the hips."
**Related:** bind pose (T-pose, reference pose), skeletal animation (skinned animation), inverse kinematics (IK)
**Plain:** Reusing one character's movements on a different body, for example a tall one and a short one.
**Simple:** A child copying an adult's dance: same steps and gestures, adjusted to shorter arms and legs.

### animation LOD (update rate optimization)
**Meaning:** Spending less animation work on characters that are small or off screen by updating them less often, interpolating between updates, skipping minor bones or turning off extra solvers. LOD means level of detail.
**Usage:** "Turn on update rate optimization so distant villagers only animate every fourth frame."
**Related:** LOD component, update frequency scaling (tick interval), crowd rendering (instanced animation)
**Plain:** Far-away characters are animated more roughly because you can't see the difference, which saves computing time.
**Simple:** A painter draws faces in detail up front and only dots for people at the back of the crowd.

### morph target (blend shape)
**Meaning:** A stored copy of a mesh's vertex positions, usually as offsets from the base, that the engine blends in by a weight. It gives shapes bones do poorly, such as smiles and frowns, at the price of memory per target.
**Usage:** "The face has fifty blend shapes, so compress the deltas or memory blows up."
**Related:** skinning (linear blend skinning, vertex weights), facial animation system (lip sync), pose blending (animation blending, crossfade)
**Plain:** A saved alternative shape of a model, such as a smiling face. The game can slide smoothly between the normal shape and this one.
**Simple:** A slider in a character creator that gradually widens the nose is moving between two saved shapes.

### vertex animation texture (VAT)
**Meaning:** Motion baked in advance into a texture, with each texel holding a vertex position or offset for one frame. A vertex shader reads it, so crowds, flags or breaking walls animate on the GPU without skeletons or CPU work.
**Usage:** "Bake the collapsing bridge into a VAT instead of simulating hundreds of rigid bodies at run time."
**Related:** crowd rendering (instanced animation), GPU instancing, morph target (blend shape)
**Plain:** A movement is calculated beforehand and stored inside an image file. The graphics chip reads it back to move the model very cheaply.
**Simple:** Like a player piano roll: the performance is already punched in, and the machine just plays it back.

### procedural animation
**Meaning:** Motion that code computes while the game runs, from rules, springs, physics or targets, instead of playing an authored clip. It adapts to any terrain or situation and is often layered over clips.
**Usage:** "The spider's legs are fully procedural, they pick new footholds from raycasts."
**Related:** inverse kinematics (IK), additive animation (animation layer), tween (tweening)
**Plain:** The program invents the movement on the spot using rules, instead of replaying a recording made earlier.
**Simple:** A ponytail that swings because the game calculates it from how the head moves, not because someone drew each swing.

### tween (tweening)
**Meaning:** A short code-driven animation that moves a value such as position, color or volume from start to end over a set time, usually with an easing curve. A tween manager updates all active ones each frame and drops finished ones.
**Usage:** "Just tween the menu panel in over 0.3 seconds, no need for a clip."
**Related:** keyframe, procedural animation, timer manager (timers and delayed calls), delta time (deltaTime, dt)
**Plain:** You give a start, an end and a duration, and the game fills in the smooth change between them. The word comes from "in between".
**Simple:** A dimmer that raises the light gradually over three seconds instead of flicking it on.

### audio mixer (audio bus, submix)
**Meaning:** The engine's signal routing for sound. Playing voices feed into buses or submixes such as music, effects and speech, each with its own volume and effects, which combine into the master output sent to the device.
**Usage:** "Route footsteps to the SFX bus so the player's volume slider affects them."
**Related:** DSP effect (digital signal processing, reverb, filter), voice (audio voice, channel), audio ducking (sidechain), audio engine (audio subsystem)
**Plain:** The part of the game that combines all sounds into what you hear, with separate volume controls for groups such as music and voices.
**Simple:** A sound desk at a concert: drums, guitars and singers each have a slider, and everything ends up in the same speakers.

### audio buffer underrun (audio crackle, dropout)
**Meaning:** The audio device needs the next block of samples but the engine hasn't delivered it in time, causing a click, crackle or gap. Typical causes are a blocked or overloaded audio thread and buffers that are too small.
**Usage:** "We get underruns during level loads because the audio thread waits on the file lock."
**Related:** audio callback (real-time audio callback), audio buffer size (audio latency), thread priority
**Plain:** The sound hardware ran out of sound to play because the game was too slow to supply more, so you hear a crackle or a gap.
**Simple:** A conveyor belt feeding a packer: if the next box arrives late, there's a visible gap in the line.

### audio buffer size (audio latency)
**Meaning:** The number of samples the engine mixes per block before handing it to the device. A small buffer makes sounds react sooner but leaves less time to mix, while a large one is safer against dropouts but adds delay.
**Usage:** "Raise the buffer to 1024 samples on weak devices, 256 crackles there."
**Related:** audio buffer underrun (audio crackle, dropout), audio callback (real-time audio callback), input latency (input lag)
**Plain:** How much sound the game prepares in advance. Less means a quicker reaction, more means fewer crackles.
**Simple:** A waiter bringing one glass at a time serves you sooner but may fall behind. A full tray takes longer to arrive.

### audio source and listener (emitter)
**Meaning:** The two ends of positional sound in a scene. A source or emitter is a point or area that plays audio, and the listener, usually tied to the camera or player, is where it is heard from. Their relative position sets volume and direction.
**Usage:** "Sounds pan the wrong way because the listener is on the player model, not the camera."
**Related:** spatial audio (3D audio, HRTF), distance attenuation (rolloff curve), audio occlusion (sound obstruction)
**Plain:** One object in the game makes the sound, and another marks where your ears are. The game compares the two to decide how it sounds.
**Simple:** A radio on the left side of a room and you in the middle: turn around and it now plays on your right.

### voice (audio voice, channel)
**Meaning:** One instance of a sound being played and mixed, with its own position, volume, pitch and playback cursor. Each voice costs decoding and mixing time, so engines cap how many can be audible at once.
**Usage:** "That minigun is eating every voice we have, limit it to four instances."
**Related:** voice virtualization (voice stealing, virtual voices), audio mixer (audio bus, submix), audio source and listener (emitter)
**Plain:** One sound that is playing right now. Ten footsteps at once are ten voices, and the game can only handle a limited number.
**Simple:** A choir has a fixed number of singers. Each one can sing only one line at a time.

### voice virtualization (voice stealing, virtual voices)
**Meaning:** Handling more sounds than the mixing limit allows. Low-priority or inaudible sounds become virtual, so their playback position is tracked without mixing and they can return later. Voice stealing instead stops one sound to free its slot.
**Usage:** "The ambience never came back after the fight, it was stolen when it should have gone virtual."
**Related:** voice (audio voice, channel), distance attenuation (rolloff curve), audio middleware (Wwise, FMOD)
**Plain:** When too many sounds play at once, the game stops actually producing the unimportant ones but may remember where they were.
**Simple:** At a loud party you stop following a far conversation, then pick it up mid-sentence when things quiet down.

### spatial audio (3D audio, HRTF)
**Meaning:** Processing sound so it seems to come from a particular place around the player. The engine pans across speakers, or for headphones filters with a head-related transfer function (HRTF) that imitates how head and ears change sound by direction.
**Usage:** "With HRTF on you can tell the enemy is above you, not just to the left."
**Related:** audio source and listener (emitter), distance attenuation (rolloff curve), DSP effect (digital signal processing, reverb, filter)
**Plain:** Sound that seems to come from a certain direction, even through headphones. HRTF is a filter that mimics how your ears hear direction.
**Simple:** With your eyes closed you can still point at a ringing phone. The game recreates the clues your ears use.

### distance attenuation (rolloff curve)
**Meaning:** The rule that lowers a sound's volume as the listener moves away from the source. Designers set minimum and maximum distances and a curve between them, and the engine can also skip sounds beyond the maximum.
**Usage:** "The campfire is audible across the whole map, fix its rolloff curve."
**Related:** audio source and listener (emitter), voice virtualization (voice stealing, virtual voices), audio occlusion (sound obstruction)
**Plain:** The farther you are from something in the game, the quieter it sounds. A curve sets how quickly it fades.
**Simple:** A street musician is loud when you stand next to them and faint once you reach the corner.

### audio occlusion (sound obstruction)
**Meaning:** Muffling or quieting a sound when geometry lies between source and listener. Engines commonly cast rays or use room and portal data, then apply a low-pass filter and volume cut, spreading the checks over frames to save time.
**Usage:** "Occlusion flickers at doorframes, so smooth the value instead of switching on a single raycast."
**Related:** spatial audio (3D audio, HRTF), DSP effect (digital signal processing, reverb, filter), distance attenuation (rolloff curve)
**Plain:** A sound behind a wall is made duller and quieter, as it would be in real life. The game checks whether something is in the way.
**Simple:** Music from the neighbors sounds dull through the wall and clear when both doors are open.

### audio streaming (streamed sound)
**Meaning:** Reading and decoding a long audio file in small chunks during playback instead of loading it whole. It saves memory for music and dialogue, but needs steady disk reads and adds a small start delay unless the beginning is preloaded.
**Usage:** "Set the music to streaming and keep short effects fully in memory."
**Related:** async IO (background loading), audio compression formats, ring buffer (circular buffer memory), preloading (asset warmup)
**Plain:** The game loads a long song bit by bit while playing it, so the whole file never has to sit in memory.
**Simple:** Watering a garden from a hose as the water flows, instead of first filling a huge tank.

### audio middleware (Wwise, FMOD)
**Meaning:** A third-party sound engine, such as Wwise or FMOD, integrated into the game engine, with its own authoring tool. Sound designers build events, mixes and rules there, and game code triggers them and sends parameters.
**Usage:** "The designer changed the footstep mix in the middleware tool and we didn't have to touch code."
**Related:** audio event (sound event), middleware, audio engine (audio subsystem), adaptive music (interactive music)
**Plain:** A ready-made sound system that game makers plug into their game, with its own program where sound designers set up how things sound.
**Simple:** Like hiring a specialist sound company for a show: the director gives cues, and the company handles the equipment.

### audio event (sound event)
**Meaning:** A named request, such as "play explosion", that game code posts to the audio system. The event's data decides which files, variations, volume and effects are used, so sound designers can change behavior without changing code.
**Usage:** "Don't play the wav file directly, post the event so we get random variations."
**Related:** audio middleware (Wwise, FMOD), event (game event), animation event (anim notify), voice (audio voice, channel)
**Plain:** The game just says what happened, for example a door closing, and the sound system chooses what you actually hear.
**Simple:** You press the doorbell without choosing the tune. The bell itself decides what to play.

### DSP effect (digital signal processing, reverb, filter)
**Meaning:** A processing step that changes audio samples in the mixer, such as reverb for a room's echo, a low-pass filter for muffling or a compressor for loudness. It runs on the audio thread within a fixed time budget.
**Usage:** "Put the reverb on a shared send, one instance per voice is way too expensive."
**Related:** audio mixer (audio bus, submix), audio occlusion (sound obstruction), audio callback (real-time audio callback)
**Plain:** An effect that changes how a sound comes out, such as adding echo or making it sound underwater. DSP means digital signal processing.
**Simple:** The same clap sounds sharp outdoors and ringing in a tiled bathroom. Reverb recreates the bathroom.

### audio ducking (sidechain)
**Meaning:** Automatically lowering one bus while another is active, for example music while a character speaks. A sidechain compressor or a mix rule watches the trigger signal and restores the level afterward with set attack and release times.
**Usage:** "Duck the music by a few decibels when dialogue plays so the lines stay readable."
**Related:** audio mixer (audio bus, submix), DSP effect (digital signal processing, reverb, filter), adaptive music (interactive music)
**Plain:** The game turns the music down by itself while someone talks, then turns it back up.
**Simple:** A friend lowers the car radio when you start telling a story and raises it when you finish.

### adaptive music (interactive music)
**Meaning:** Music that changes with game state. The audio system layers or switches tracks and segments based on events and parameters such as danger level, usually at beat or bar boundaries so the change sounds musical.
**Usage:** "Bring in the drum layer when combat starts, quantized to the next bar."
**Related:** audio middleware (Wwise, FMOD), audio event (sound event), audio streaming (streamed sound)
**Plain:** The soundtrack reacts to what you do, getting tense in a fight and calm when it is over.
**Simple:** A pianist accompanying a silent film speeds up when the chase begins.

### miniaudio (audio library)
**Meaning:** A single-file C library for audio playback and capture across desktop and mobile platforms. Small and custom engines use it for device output, decoding and basic mixing when they don't want a larger audio middleware.
**Usage:** "For our little engine we just dropped in miniaudio and had sound the same afternoon."
**Related:** audio middleware (Wwise, FMOD), audio callback (real-time audio callback), audio engine (audio subsystem)
**Plain:** A small free building block of code that lets a program play and record sound on many kinds of devices.
**Simple:** A pocket-sized speaker kit you can add to a homemade project instead of installing a whole studio.

### particle system (VFX system)
**Meaning:** The engine part that spawns, simulates and draws large numbers of short-lived elements for smoke, sparks, rain or magic. Designers define emitters and their rules, and the engine manages pooling, sorting, culling and budgets.
**Usage:** "The explosion looks great but its particle system spawns thousands of overlapping sprites."
**Related:** GPU particles, object pooling (entity reuse), transparency sorting, Niagara (Unreal VFX)
**Plain:** The tool that creates effects such as fire or snow out of many tiny pieces. VFX means visual effects.
**Simple:** A confetti cannon: each scrap flies on its own, and together they make one big burst.

### GPU particles
**Meaning:** Particles whose spawning and movement are computed on the graphics card, usually with compute shaders and indirect drawing. This allows far higher counts than CPU simulation, but reading results back into game logic is slow or delayed.
**Usage:** "Use GPU particles for the rain, but keep the sparks that trigger sounds on the CPU."
**Related:** particle system (VFX system), async compute, GPU-driven rendering (GPU culling, indirect draw)
**Plain:** The graphics chip (GPU) moves the tiny effect pieces itself, so the game can show huge numbers of them.
**Simple:** A stadium wave needs no one directing each fan. Everyone follows the same rule at once.

### Niagara (Unreal VFX)
**Meaning:** Unreal Engine's visual effects system, where emitters are built from stacks of modules that can be extended with node graphs. Emitters can simulate on the CPU or GPU and take data from gameplay.
**Usage:** "Expose the beam's end point as a Niagara parameter so Blueprint can set it."
**Related:** particle system (VFX system), GPU particles, node graph editor (graph editor)
**Plain:** The tool inside the Unreal game engine for making effects like smoke, sparks and magic.
**Simple:** Like building a recipe from cards: one says where sparks appear, one how they fall, one when they fade.

### pathfinding system (navigation system)
**Meaning:** The engine part that answers how a character gets from one point to another. It keeps navigation data, runs searches such as A* within a time budget, often asynchronously, and supplies paths that movement code follows.
**Usage:** "Queue the path requests, a hundred units asking on the same frame causes a hitch."
**Related:** navigation mesh (navmesh), navmesh baking (navmesh generation, Recast), AI perception system (sight and hearing queries)
**Plain:** The part of a game that finds a route for computer-controlled characters so they walk around walls instead of into them.
**Simple:** A phone map that plans your way around buildings and closed roads before you start walking.

### navigation mesh (navmesh)
**Meaning:** A simplified set of connected polygons marking where agents of a given size can walk. Pathfinding searches this graph instead of the detailed level geometry, which is much faster.
**Usage:** "The guard won't go up the stairs because the navmesh has a gap at the top step."
**Related:** pathfinding system (navigation system), navmesh baking (navmesh generation, Recast), physics cooking (collision baking)
**Plain:** An invisible map laid over the floor that tells characters which areas they can walk on.
**Simple:** Painted walking zones on a factory floor: stay inside them and you won't run into machines.

### navmesh baking (navmesh generation, Recast)
**Meaning:** Building the navigation mesh from level geometry using agent size, step height and maximum slope. It can run in the editor or rebuild changed tiles during play, and Recast is a widely used open-source library for it.
**Usage:** "Rebake the navmesh after moving that wall or the AI will still treat it as open."
**Related:** navigation mesh (navmesh), pathfinding system (navigation system), asset cook (cooking)
**Plain:** The game analyzes a level to work out in advance where characters are able to walk.
**Simple:** Surveying a new park and marking which parts a wheelchair can cross before anyone visits.

### behavior tree runtime
**Meaning:** The engine code that executes behavior trees for AI characters, ticking nodes from the root, tracking running tasks and reacting to aborts. Tree data is often shared between agents while each keeps its own execution state.
**Usage:** "Lower the tick frequency in the behavior tree runtime for enemies that are far away."
**Related:** blackboard (shared data board), hierarchical state machine (HSM), AI perception system (sight and hearing queries)
**Plain:** The part of the game that runs the decision charts computer characters use to choose what to do next.
**Simple:** A checklist read from the top: enemy visible? Attack. Otherwise, heard a noise? Go look. Otherwise patrol.

### AI perception system (sight and hearing queries)
**Meaning:** A central service that works out what each AI character can notice, using distance and view-cone tests, line-of-sight raycasts and sound events. It spreads these queries over frames to stay within budget and reports results to decision logic.
**Usage:** "Guards react half a second late because perception only checks a few of them per frame."
**Related:** behavior tree runtime, blackboard (shared data board), spatial hashing, event (game event)
**Plain:** The part of the game that decides whether computer characters can see or hear you.
**Simple:** A guard notices you only if you're in front of them with no wall between, or if you knock something over.

### cutscene system (sequencer, timeline)
**Meaning:** The engine tool and runtime that play scripted scenes on a timeline with tracks for cameras, character animation, audio and events. It takes control of objects for the duration and must restore gameplay state afterward, also when skipped.
**Usage:** "Skipping the cutscene leaves the door closed because the event on the timeline never fires."
**Related:** virtual camera system (camera blending), animation event (anim notify), audio event (sound event)
**Plain:** The part of the game that plays movie-like scenes, with camera moves, acting and sound timed together.
**Simple:** A stage manager's cue sheet: lights at second two, actor enters at five, music at eight.

### virtual camera system (camera blending)
**Meaning:** A setup where many lightweight virtual cameras only describe a view, with a target, framing rules and a priority, and render nothing themselves. The one real camera takes over the settings of the highest-priority active one and blends when that changes, as in Unity's Cinemachine.
**Usage:** "Give the aim camera a higher priority and let the system blend to it."
**Related:** camera system (camera manager), cutscene system (sequencer, timeline), pose blending (animation blending, crossfade)
**Plain:** Several imaginary cameras are set up for different situations, and the game glides smoothly from one view to another.
**Simple:** One photographer and several marked spots on the floor, each with a note on where to aim. They walk to whichever spot matters most now.

### audio callback (real-time audio callback)
**Meaning:** The function the audio system calls on a high-priority thread to fill the next block of samples. It must finish within a strict deadline, so it avoids locks, memory allocation and file access and gets its commands through lock-free queues.
**Usage:** "Never log from the audio callback, one slow write and you hear it."
**Related:** audio buffer underrun (audio crackle, dropout), SPSC and MPMC queue (single-producer single-consumer queue, multi-producer multi-consumer queue), priority inversion
**Plain:** A piece of the program that the sound system asks again and again for the next bit of sound. It must answer on time, every time.
**Simple:** A drummer who has to hit the next beat on time and can't stop in the middle to look for sticks.

### foot IK (foot placement)
**Meaning:** A pass after animation sampling that adjusts legs and hips so feet rest on the actual ground. The engine traces down under each foot, then uses inverse kinematics to match height and slope.
**Usage:** "Without foot IK one boot floats above the stairs and the other sinks into them."
**Related:** inverse kinematics (IK), root motion, procedural animation
**Plain:** The game bends a character's legs so the feet touch stairs and slopes properly instead of floating or sinking.
**Simple:** On a hillside you bend one knee more than the other so both shoes stay on the ground.

### facial animation system (lip sync)
**Meaning:** The engine features that drive a character's face through bones, morph targets or both. Lip sync maps speech audio or authored curves to mouth shapes in time with the line, often with separate layers for emotion and eye movement.
**Usage:** "The localized lines are longer, so lip sync has to be generated per language."
**Related:** morph target (blend shape), additive animation (animation layer), localization system (string tables)
**Plain:** The part of the game that moves faces and makes lips match the words being spoken.
**Simple:** A ventriloquist opens the puppet's mouth wide for "ah" and closes it for "m".

### crowd rendering (instanced animation)
**Meaning:** Drawing hundreds or thousands of animated characters cheaply by sharing meshes and animation data, drawing with instancing and baking or reusing poses. Distant members get simpler models and fewer updates.
**Usage:** "For the stadium, switch to instanced animation, individual skeletal meshes are far too slow."
**Related:** GPU instancing, vertex animation texture (VAT), animation LOD (update rate optimization), compute skinning (GPU skinning)
**Plain:** Tricks for showing a huge number of moving people at once without slowing the game down.
**Simple:** A rubber stamp printing the same figure many times, with each copy placed and posed a little differently.
