# Godot

Everyday terms from the Godot engine.

### Godot Engine (Godot)
**Meaning:** A free, open-source, MIT-licensed game engine for 2D and 3D games, organised around a tree of nodes grouped into reusable scenes, scripted mainly with GDScript or C#, and running its editor on the engine itself.
**Usage:** "We picked Godot for the 2D game because there are no royalties and the editor exports to all our target platforms."
**Related:** GDScript, SceneTree, game engine, scene (level, map)
**Plain:** A free game-making program anyone can use and change, where games are built from small building blocks arranged in a tree.
**Simple:** A free set of building bricks where any bricks you snap together can be saved as a new, reusable brick.

### GDScript
**Meaning:** Godot's built-in scripting language, with Python-like indentation syntax, optional static typing, and tight integration with the engine's nodes, signals and editor. Typed GDScript is faster and catches errors earlier.
**Usage:** "Add type hints to the GDScript so the editor catches the wrong node type before we run the scene."
**Related:** Godot Engine, signals (Godot), scripting language integration
**Plain:** The simple programming language built into the Godot game engine, designed to look like Python and to work closely with the engine's tools.
**Simple:** A kitchen's own shorthand for orders that every cook there instantly understands.

### signals (Godot signals)
**Meaning:** Godot's built-in observer mechanism: a node emits a named signal, and any connected functions are called, letting nodes react to events like a button press or a body entering an area without holding direct references.
**Usage:** "Emit a died signal from the enemy and connect it in the level, so the enemy doesn't need to know the score UI exists."
**Related:** observer pattern, event bus, Godot Engine, SceneTree
**Plain:** A way for one part of a Godot game to announce "this just happened" so other parts that care can respond, without them being tightly linked.
**Simple:** A doorbell rings and whoever is listening goes to answer; the bell doesn't need to know who's home.

### SceneTree (Godot scene tree)
**Meaning:** The running hierarchy of all active nodes in a Godot game, managed by the SceneTree object, which drives processing callbacks, input propagation, groups, pausing and switching the current scene.
**Usage:** "Call get_tree().paused = true and mark the menu nodes as always process so they keep running."
**Related:** Godot Engine, scene graph, node groups (Godot groups), PackedScene
**Plain:** The live family tree of every object in a running Godot game, which the engine walks through to update everything each frame.
**Simple:** An organisation chart where messages pass from the boss down to every team member.

### autoload (Godot singleton)
**Meaning:** A scene or script that Godot loads automatically at startup and keeps under the root, reachable by name from anywhere, used for global state, audio managers or scene switching. Overuse creates hidden coupling.
**Usage:** "Put the save manager in an autoload so it survives scene changes."
**Related:** Singleton, global state, SceneTree, Godot Engine
**Plain:** A part of a Godot game that is loaded at start and stays around the whole time, so any other part can reach it by name.
**Simple:** The front desk of a hotel: always there, whichever floor you are on.

### PackedScene (Godot scene instancing)
**Meaning:** A saved Godot scene resource that can be instantiated any number of times at runtime or nested in other scenes, serving the same role as prefabs. Instances can override properties of the original.
**Usage:** "Preload the bullet PackedScene and call instantiate() for each shot, then add it to the level."
**Related:** prefab, Godot Engine, Resource (Godot), entity spawning (spawn)
**Plain:** A saved Godot building block, like an enemy, that the game can copy as many times as it needs while running.
**Simple:** A cookie cutter you can press into the dough again and again.

### Resource (Godot Resource, .tres)
**Meaning:** A Godot data object such as a texture, material or custom data class, saved as a file (text .tres or binary .res) and shared by reference between nodes. Custom resources are a common way to store game data.
**Usage:** "Make the weapon stats a custom Resource so designers can edit them in the Inspector and reuse them."
**Related:** data-driven design, @export (Godot exported properties), Godot Engine
**Plain:** A saved bundle of data in Godot, like an item's stats or a colour setting, that many parts of the game can share.
**Simple:** A recipe card stored in a box that any cook in the kitchen can pull out and use.

### @export (Godot exported properties)
**Meaning:** A GDScript annotation that exposes a script variable in the Godot Inspector so it can be edited per instance and saved with the scene, with variants for ranges, enums, files and node references.
**Usage:** "Mark move speed with @export_range(0, 20) so designers can tune it per enemy in the Inspector."
**Related:** GDScript, Resource (Godot), data-driven design
**Plain:** A label in Godot code that makes a setting show up in the editor's side panel, so it can be adjusted without touching code.
**Simple:** Putting a knob on the outside of a radio so anyone can change the volume without opening it.

### _process and _physics_process (Godot callbacks)
**Meaning:** Godot's per-node callbacks: _process runs every rendered frame with a variable delta, while _physics_process runs at a fixed rate in sync with the physics engine and is where movement and collision code belongs.
**Usage:** "Move the CharacterBody in _physics_process, not _process, or it jitters at high frame rates."
**Related:** Update, FixedUpdate and LateUpdate (per-frame callbacks), fixed timestep, delta time
**Plain:** Two functions Godot calls repeatedly: one every time the screen redraws, and one at a steady fixed pace used for movement and physics.
**Simple:** A painter who touches up the picture whenever possible, and a metronome that ticks at exactly the same pace.

### GDExtension
**Meaning:** Godot's API for adding native code, usually C++ through godot-cpp, or other languages via bindings, as shared libraries loaded without recompiling the engine. Used for performance-critical code and third-party integrations.
**Usage:** "Port the pathfinding to a GDExtension in C++; the GDScript version is too slow for 500 units."
**Related:** Godot Engine, FFI (foreign function interface), plugin, shared library
**Plain:** A way to add fast, compiled code written in other programming languages to a Godot game, without rebuilding the engine itself.
**Simple:** Plugging a turbocharger into a car without having to rebuild the whole engine.

### node groups (Godot groups)
**Meaning:** Named tags that nodes can join in Godot, used to find, count or call a method on every member at once through the SceneTree, such as all enemies or everything that should be saved.
**Usage:** "Put every saveable node in the persist group and loop over it when writing the save file."
**Related:** SceneTree, tags, Godot Engine
**Plain:** Labels you can stick on objects in a Godot game so you can find or command all objects with that label at once.
**Simple:** A teacher calling "everyone wearing a red badge, line up" instead of naming each child.

### CharacterBody2D and CharacterBody3D (Godot)
**Meaning:** Godot's physics nodes for characters moved by code. Your script sets the velocity and calls move_and_slide, which handles sliding along walls, slopes and floor detection, and other bodies don't push it unless you program that.
**Usage:** "Use a CharacterBody3D for the player; a RigidBody3D will fight you on every slope."
**Related:** move_and_slide, RigidBody2D and RigidBody3D, character controller, is_on_floor
**Plain:** The Godot part you use for a player or enemy whose movement you control completely in code.
**Simple:** A puppet that goes exactly where your hand moves it, but still can't pass through walls.

### move_and_slide (Godot)
**Meaning:** The Godot method that moves a CharacterBody by its velocity, slides it along whatever it hits and updates floor, wall and ceiling checks. It already accounts for the physics time step, so velocity must not be multiplied by delta before the call.
**Usage:** "You multiplied velocity by delta before move_and_slide, that's why the player crawls."
**Related:** CharacterBody2D and CharacterBody3D, collide and slide, delta time, _process and _physics_process
**Plain:** A Godot command that moves a character and makes it slide along walls instead of getting stuck.
**Simple:** A shopping trolley that glides along the shelf when you bump it at an angle.

### RigidBody2D and RigidBody3D (Godot)
**Meaning:** Godot nodes simulated fully by the physics engine, with mass, gravity and forces. Setting their position every frame breaks the simulation, so they are moved with forces, impulses or inside _integrate_forces.
**Usage:** "Apply an impulse to the crate, don't write to its position."
**Related:** rigid body, CharacterBody2D and CharacterBody3D, impulse, sleep threshold
**Plain:** A Godot object that falls, rolls and bounces by itself like a real thing.
**Simple:** A ball you can kick, but not steer once it has left your foot.

### Area2D and Area3D (Godot)
**Meaning:** Godot nodes that detect bodies and other areas entering or leaving without blocking them, used for pickups, damage zones and triggers. They can also change gravity or damping inside their shape.
**Usage:** "Make the coin an Area2D and connect body_entered."
**Related:** trigger volume, signals, collision layer / mask, hitbox and hurtbox
**Plain:** An invisible zone in Godot that notices when something enters or leaves it.
**Simple:** The sensor on a shop door that knows when someone walks through.

### CollisionShape2D and CollisionShape3D (Godot)
**Meaning:** The child node that gives a Godot physics body or area its actual shape. A body without one never collides, and scaling the node instead of editing the shape resource causes unreliable collisions.
**Usage:** "The yellow warning means the body has no CollisionShape, so nothing can hit it."
**Related:** collider, Area2D and Area3D, CharacterBody2D and CharacterBody3D, primitive colliders
**Plain:** The invisible outline that tells Godot where an object is solid.
**Simple:** The chalk line around a statue showing where you can't walk.

### TileMapLayer (Godot)
**Meaning:** The Godot node that draws and collides one layer of tiles from a TileSet. It replaced the older TileMap node in version 4.3, so ground, walls and decoration are now separate nodes.
**Usage:** "TileMap is deprecated, convert it so every layer becomes its own TileMapLayer."
**Related:** TileSet (Godot), tilemap, terrain sets, autotiling
**Plain:** A Godot part that paints one sheet of a level out of small square pictures.
**Simple:** One transparent sheet with drawn tiles; stack several to get the full picture.

### TileSet (Godot)
**Meaning:** The Godot resource that defines the tiles a TileMapLayer can use, including their source images, collision shapes, navigation, terrain rules and custom data per tile.
**Usage:** "Add a custom data layer called damage to the TileSet and read it when the player steps on lava."
**Related:** TileMapLayer, tilemap, terrain sets, Resource
**Plain:** The box of tiles a level is built from, with notes about what each tile does.
**Simple:** A set of floor tiles where each has a label such as "slippery" or "hot".

### terrain sets (Godot autotiling)
**Meaning:** Rules in a Godot TileSet that say which tile edges and corners belong to which terrain, so painting grass or walls picks the correct border tiles automatically.
**Usage:** "Set up the terrain peering bits once and the cave walls choose their own corners."
**Related:** autotiling, TileSet (Godot), TileMapLayer, wave function collapse
**Plain:** Rules that let Godot choose the right edge and corner tiles while you paint a level.
**Simple:** Jigsaw pieces that turn themselves until they fit their neighbours.

### AnimationPlayer (Godot)
**Meaning:** A Godot node that plays keyframed animations on almost any property in the scene, and can also call methods and play sound at exact times. It is used for doors, menus and cutscenes as much as for characters.
**Usage:** "Key the hitbox's disabled property in the AnimationPlayer so it's only live during the swing."
**Related:** AnimationTree (Godot), keyframe animation, animation notifiers, Tween
**Plain:** A Godot part that changes anything over time following a recorded plan.
**Simple:** A music box that opens doors and rings bells as its drum turns.

### AnimationTree (Godot)
**Meaning:** A Godot node that blends the animations of an AnimationPlayer using state machines and blend spaces, controlled by parameters set from code.
**Usage:** "Drive the blend space with the velocity and let the AnimationTree handle walk to run."
**Related:** AnimationPlayer, blend tree, animation state graph, 1D and 2D blend spaces
**Plain:** The part of Godot that mixes a character's movements smoothly, such as walking into running.
**Simple:** A gearbox moving smoothly from first to second gear.

### Tween (Godot create_tween)
**Meaning:** A lightweight Godot object made in code that animates properties from their current value to a target, with chained or parallel steps and easing. Old tweens on the same property should be killed before a new one starts.
**Usage:** "Kill the old tween before starting the new one, two of them are fighting over scale."
**Related:** tweening, easing functions, AnimationPlayer, juice
**Plain:** A quick way in Godot to slide a value smoothly from now to a goal.
**Simple:** Turning a dimmer switch slowly instead of flicking the light on.

### Control nodes and containers (Godot UI)
**Meaning:** Godot's user interface nodes. Control nodes are placed by anchors and offsets, while container nodes arrange their children automatically, so a child's position can't be set by hand inside one.
**Usage:** "The button snaps back because it's in a VBoxContainer; use size flags or a margin instead."
**Related:** UI scaling and resolution independence, Theme, CanvasLayer, UMG
**Plain:** The building blocks for menus and buttons in Godot. Some of them line up everything inside them by themselves.
**Simple:** A cutlery tray that puts every spoon in its place.

### Theme (Godot UI theme)
**Meaning:** A Godot resource that holds the fonts, colours, icons and style boxes for all control types, so the whole interface can be restyled in one place.
**Usage:** "Set the font in the project theme, not on forty separate labels."
**Related:** Control nodes and containers, StyleBox, Resource, UI consistency
**Plain:** One file that decides how every button and label in the game looks.
**Simple:** A school uniform: change the rule once and everyone's clothes change.

### CanvasLayer (Godot)
**Meaning:** A Godot node that draws its children on a separate 2D layer with its own transform, so the HUD stays fixed while the camera moves.
**Usage:** "The health bar scrolls away because it isn't in a CanvasLayer."
**Related:** HUD, Control nodes and containers, sorting layers and order in layer, Camera2D
**Plain:** A separate sheet in front of the game picture for things that must stay still on the screen.
**Simple:** A sticker on the window: the view moves past, but the sticker stays.

### Camera2D (Godot)
**Meaning:** Godot's 2D camera node, with built-in limits, zoom, smoothing and drag margins. Smoothed movement with pixel art needs care, because fractional positions cause shimmering.
**Usage:** "Set the Camera2D limits to the room size so we never see outside the map."
**Related:** camera bounds, camera dead zone, camera damping, pixel-perfect rendering
**Plain:** The part of Godot that decides which area of a flat game world is on screen.
**Simple:** A picture frame you slide over a big map.

### @onready (Godot)
**Meaning:** A GDScript annotation that delays a variable's assignment until the node and its children have entered the scene tree, so child nodes can be fetched safely.
**Usage:** "Make it @onready var sprite = $Sprite2D, the child doesn't exist yet at construction."
**Related:** _ready (Godot), GDScript, NodePath, null reference
**Plain:** A note telling Godot to fill in a value only once all the parts are in place.
**Simple:** Waiting until everyone is seated before handing out the menus.

### _ready and _enter_tree (Godot node lifecycle)
**Meaning:** Callbacks run when a Godot node joins the scene tree. _enter_tree runs from parent to child, while _ready runs after all children are ready and normally only once.
**Usage:** "Connect to the child's signals in _ready, by then the whole branch exists."
**Related:** @onready, SceneTree, _process and _physics_process, MonoBehaviour lifecycle
**Plain:** Moments when Godot tells an object "you are now in the game" and "everything inside you is ready".
**Simple:** A stage manager calling "actors on stage", then "all set, begin".

### InputMap and input actions (Godot)
**Meaning:** Godot's list of named actions such as jump, each linked to keys, buttons or sticks, so code asks about the action rather than the device. Actions can be changed at runtime for remapping.
**Usage:** "Check is_action_just_pressed('jump') instead of the space key, then the pad works for free."
**Related:** input remapping / accessibility, Enhanced Input, cross-platform input, _unhandled_input
**Plain:** A list that joins names like "jump" to the keys and buttons that trigger them.
**Simple:** A light switch labelled "kitchen": you don't care which wire is behind it.

### _unhandled_input (Godot)
**Meaning:** The Godot callback that receives input events only when no interface element or earlier handler has used them. Putting gameplay input there stops clicks on menus from also firing the weapon.
**Usage:** "Move the shooting into _unhandled_input so clicking the inventory doesn't fire."
**Related:** input routing, InputMap and input actions, Control nodes and containers, event propagation
**Plain:** The place where game controls listen after the menus have taken what they need.
**Simple:** Leftovers reach the dog only after everyone at the table has eaten.

### @tool scripts (Godot)
**Meaning:** GDScript marked to run inside the Godot editor as well as in the game, used for live previews and custom helpers. Errors or deletes in such a script affect the open scene, so checks for Engine.is_editor_hint are common.
**Usage:** "Make the spline fence a @tool script so designers see the posts while dragging."
**Related:** EditorPlugin (Godot), Construction Script, custom inspector, GDScript
**Plain:** Scripts that already work while you are building the level, not only when you play.
**Simple:** A toy train that runs while you are still laying the track.

### EditorPlugin (Godot)
**Meaning:** The Godot class for extending the editor itself with docks, custom node types, gizmos and import steps, packaged in the project's addons folder.
**Usage:** "Wrap the level validator in an EditorPlugin dock so nobody has to run it by hand."
**Related:** @tool scripts, editor plugins, GDExtension, Unreal Editor Utility Widget
**Plain:** A way to add your own panels and buttons to the Godot editor.
**Simple:** Fitting an extra shelf inside your own toolbox.

### class_name and static typing (GDScript)
**Meaning:** Declaring a global type name for a script and adding types to variables and functions. The editor then checks usage and completes code, and typed operations run faster.
**Usage:** "Give it class_name Enemy and type the array, then the editor catches the typo."
**Related:** GDScript, static typing, Resource, type hints
**Plain:** Giving a script a name and stating what kind of value each thing holds, so mistakes are caught earlier.
**Simple:** Labelled jars: nobody puts salt into the one marked sugar.

### await (GDScript coroutine)
**Meaning:** A GDScript keyword that pauses a function until a signal fires or another coroutine finishes, while the game carries on. The node may have been freed by the time it resumes.
**Usage:** "Await the animation_finished signal, then queue_free the enemy."
**Related:** signals, coroutine, Unity coroutine, queue_free
**Plain:** A way to make one piece of code wait for something while the rest of the game keeps running.
**Simple:** Putting bread in the toaster and reading until it pops up.

### queue_free (Godot deferred deletion)
**Meaning:** Marking a Godot node for deletion at the end of the current frame, which is safer than freeing it at once while signals or physics callbacks may still use it.
**Usage:** "Call queue_free, not free, inside the collision callback."
**Related:** deferred destruction, call_deferred (Godot), memory leak, object pooling
**Plain:** Asking Godot to remove an object once the current frame is over, not in the middle of it.
**Simple:** Clearing a plate after the guest has finished chewing.

### call_deferred (Godot)
**Meaning:** Delaying a method call or property change until the engine is idle at the end of the frame. It is needed when changing physics shapes or the scene tree during a callback.
**Usage:** "Disable the shape with set_deferred, the engine is still flushing physics queries."
**Related:** queue_free, deferred commands, _process and _physics_process, thread safety
**Plain:** Telling Godot to do something a moment later, when it is safe.
**Simple:** Waiting for the bus to stop before you stand up.

### unique node names (Godot scene unique nodes)
**Meaning:** Marking a node as unique in its scene so scripts can fetch it with a percent sign, without a full path. References then survive moving the node to another parent.
**Usage:** "Use %HealthBar instead of the long path, the UI layout changes every week."
**Related:** NodePath, @onready, @export, scene graph
**Plain:** Giving an object a special name so scripts can find it wherever it has been moved.
**Simple:** Calling "Anna!" across the office instead of knowing which desk Anna uses.

### SubViewport (Godot)
**Meaning:** A Godot node that renders its own scene to a texture, used for minimaps, 3D items in menus, portals and low-resolution pixel rendering.
**Usage:** "Render the character preview in a SubViewport and show the texture in the inventory."
**Related:** render texture, split-screen, minimap, stretch mode (Godot)
**Plain:** A small separate screen inside the game that shows another view.
**Simple:** A security monitor in the corner showing a different room.

### stretch mode and aspect (Godot display scaling)
**Meaning:** Project settings that decide how a Godot game adapts to window sizes, either by scaling 2D elements at full resolution or by rendering at a base resolution and enlarging it, and how extra width or height is handled.
**Usage:** "Use viewport stretch with integer scaling for the pixel art, canvas_items for everything else."
**Related:** pixel-perfect rendering, UI scaling and resolution independence, integer scaling, letterboxing
**Plain:** Settings that decide how the game picture grows to fit different screens.
**Simple:** Choosing between enlarging a photo and showing more of the scene around it.

### NavigationAgent and NavigationRegion (Godot)
**Meaning:** Godot's pathfinding nodes. A region holds the baked navigation mesh, and an agent asks for the next point on its path and can avoid other agents, while your script still does the moving.
**Usage:** "The agent only tells you the next position, you still have to set the velocity."
**Related:** navmesh, path following, crowd avoidance, NavMeshAgent (Unity)
**Plain:** Godot's helpers that find a way around obstacles for characters.
**Simple:** A satnav gives directions, but you still have to drive.

### MultiMeshInstance3D (Godot)
**Meaning:** A Godot node that draws many copies of one mesh in a single draw call, each with its own transform, for grass, trees or debris. All the copies are culled together, so large fields are split into chunks.
**Usage:** "Split the grass MultiMesh into chunks or the whole meadow draws even when it's behind you."
**Related:** GPU instancing, InstancedMesh, culling, draw call
**Plain:** A way for Godot to draw thousands of the same thing cheaply.
**Simple:** Wallpaper: one flower printed again and again.

### WorldEnvironment (Godot)
**Meaning:** The Godot node that sets the scene's sky, ambient light, fog, tone mapping, glow and other full-screen effects. Only one environment is active at a time.
**Usage:** "The scene looks flat because there's no WorldEnvironment, add a sky and filmic tone mapping."
**Related:** post process volume, tonemapping, sky dome, SDFGI
**Plain:** The Godot part that sets the sky, fog and overall mood of a scene.
**Simple:** The weather and lighting controls for a whole theatre stage.

### VoxelGI and LightmapGI (Godot)
**Meaning:** Two ways to get bounced light in Godot. VoxelGI gives semi-real-time light for small to medium areas, while LightmapGI bakes high-quality light for static scenes that also runs on weak hardware.
**Usage:** "Bake LightmapGI for the mobile build and keep SDFGI for desktop."
**Related:** SDFGI, baked lighting / lightmaps, global illumination, light probes
**Plain:** Two Godot tools for light that bounces off walls: one adapts while you play, the other is calculated beforehand.
**Simple:** A live singer compared with a perfect recording.

### CSG nodes (Godot)
**Meaning:** Godot nodes that add, subtract and intersect simple solids directly in the editor, meant for prototyping levels. They cost CPU time when changed, so they are replaced or baked to meshes later.
**Usage:** "Block out the arena in CSG nodes, then convert to a mesh once it plays well."
**Related:** CSG, blockout, GridMap (Godot), boolean modeling
**Plain:** Simple Godot blocks you can join or cut out of each other to test a level quickly.
**Simple:** Building a room from cardboard boxes before ordering the bricks.

### GridMap (Godot)
**Meaning:** A Godot node that places 3D tiles from a MeshLibrary on a grid, like a tilemap in three dimensions, with collision and navigation included.
**Usage:** "Build the dungeon with a GridMap and export the tiles as a MeshLibrary."
**Related:** TileMapLayer, modular kit, CSG nodes (Godot), level design
**Plain:** A tool for building 3D levels out of blocks that snap to a grid.
**Simple:** Building with toy bricks on a studded base plate.

### MultiplayerSpawner and MultiplayerSynchronizer (Godot)
**Meaning:** Godot's high-level multiplayer nodes. The spawner recreates nodes on all peers when the authority adds them, and the synchronizer copies chosen properties between peers.
**Usage:** "Add position to the synchronizer's list, but let the server own health."
**Related:** replication, @rpc, network ownership, authoritative server
**Plain:** Godot parts that make objects appear on every player's screen and keep their values equal.
**Simple:** A teacher's drawing that shows up on every pupil's tablet as it's drawn.

### @rpc (Godot remote calls)
**Meaning:** A GDScript annotation that lets a function be called on other peers, with options for who may call it, whether it also runs locally and whether delivery is reliable.
**Usage:** "Mark take_damage as authority only, otherwise any client can kill anyone through the @rpc."
**Related:** RPC, reliable vs unreliable channels, MultiplayerSpawner and MultiplayerSynchronizer, server validation
**Plain:** A mark that lets one player's game run a function on another player's game.
**Simple:** Pressing the intercom so the bell rings in someone else's flat.

### MultiplayerPeer (Godot ENet, WebSocket, WebRTC)
**Meaning:** The Godot transport object behind high-level multiplayer. ENet is the usual UDP choice, browser games need WebSocket or WebRTC, and store platforms offer peers through add-ons.
**Usage:** "ENet doesn't exist in the web export, swap the MultiplayerPeer for WebSocket."
**Related:** reliable UDP libraries, @rpc, listen server, WebRTC
**Plain:** The part of Godot that carries messages between players' computers.
**Simple:** Choosing between post, courier and phone: the message is the same.

### export templates (Godot)
**Meaning:** Prebuilt Godot binaries for each platform that the editor combines with your project to make a finished game. They must match the editor version exactly.
**Usage:** "The CI export fails because the templates are 4.6 and the editor is 4.7."
**Related:** build configurations, headless Godot, cooking, platform SDK
**Plain:** Ready-made shells for each system into which Godot places your game.
**Simple:** Empty gift boxes for each size, waiting for the present.

### headless Godot (--headless)
**Meaning:** Running Godot with no window, graphics or sound output, for dedicated servers, automated tests, imports and command-line exports.
**Usage:** "Run godot --headless --export-release in the pipeline and upload the folder."
**Related:** headless build, export templates, dedicated server, GUT (Godot Unit Test)
**Plain:** Running Godot without a window so that servers or scripts can use it.
**Simple:** A bakery with no shop front: it bakes all night, but nobody walks in.

### GUT (Godot Unit Test)
**Meaning:** A popular community add-on for writing automated tests in GDScript, with asserts, doubles and signal checks, runnable in the editor or from the command line.
**Usage:** "Add a GUT test for the damage formula before you refactor it."
**Related:** unit test, headless Godot, automated gameplay testing, Unity Test Framework
**Plain:** An add-on that checks automatically whether your Godot code still does what it should.
**Simple:** A smoke alarm test button you press after every change to the wiring.

### process mode (Godot pausing)
**Meaning:** A Godot node setting that decides whether it keeps running while the scene tree is paused, such as always, pausable or only when paused.
**Usage:** "Set the pause menu's process mode to When Paused or you can't click resume."
**Related:** game pause, SceneTree, time scale, _process and _physics_process
**Plain:** A setting that says whether something keeps working when the game is paused.
**Simple:** Emergency lights that stay on when the building's power is off.

### remote scene tree (Godot live inspection)
**Meaning:** A Godot editor view of the running game's real node tree, where values can be inspected and changed during play. Changes there aren't saved to the project.
**Usage:** "Look in the remote tree, there are forty bullets that were never freed."
**Related:** scene outliner, debugger, SceneTree, play in editor
**Plain:** A window that shows what is really inside your game while it is running.
**Simple:** Looking through a glass wall into a working machine.

### Path3D and PathFollow3D (Godot curves)
**Meaning:** Godot nodes for a curve in space and a follower that moves along it by distance or ratio, used for patrols, rails, cameras and spawn lines. 2D versions exist too.
**Usage:** "Put the platform on a PathFollow3D and tween its progress."
**Related:** rail camera, spline tools, Tween, path following
**Plain:** A drawn line in Godot and an object that travels along it.
**Simple:** A tram following its track.

### RayCast3D and ShapeCast3D (Godot)
**Meaning:** Godot nodes that check every physics frame what a line or moving shape hits, for ground checks, aiming and interaction. One-off queries in code use the physics space directly.
**Usage:** "Use a ShapeCast for the ground check, the thin ray slips between the planks."
**Related:** raycasting, overlap query, ground check, collision layer / mask
**Plain:** A Godot feeler that reports what it touches in one direction.
**Simple:** A blind person's cane tapping ahead.

### RefCounted and Object memory (Godot)
**Meaning:** Most Godot data objects are reference counted and freed automatically, but nodes are not and must be freed by the tree or by hand. Two RefCounted objects that point at each other are never freed.
**Usage:** "The orphan node count keeps rising, we remove children but never free them."
**Related:** queue_free, reference counting, memory leak, Resource
**Plain:** Some Godot objects clean themselves up when unused. Others stay until you remove them.
**Simple:** Library books that return themselves, next to borrowed chairs you must carry back.

### shared Resource pitfall (Godot local to scene)
**Meaning:** Godot loads a resource once and shares it between all users, so changing one enemy's material or stats changes every enemy's. The fix is to duplicate it or mark it local to scene.
**Usage:** "They all flash white when one is hit, duplicate the material per enemy."
**Related:** Resource, flyweight pattern, MaterialPropertyBlock, shallow copy
**Plain:** Several objects may use the same data, so changing it for one changes it for all.
**Simple:** Housemates sharing one shopping list: one person crosses off milk and nobody buys it.

### Y-sort (Godot y_sort_enabled)
**Meaning:** Drawing 2D objects in order of their vertical position, so those lower on the screen cover those above. The sort uses each node's origin, so sprites need their origin at the feet.
**Usage:** "The player walks in front of the tree trunk, move both origins to the feet and enable Y-sort."
**Related:** sorting layers and order in layer, side-scroller and top-down view, isometric projection, pivot point
**Plain:** Drawing things further down the screen on top, so they look closer.
**Simple:** A class photo where the front row covers the legs of the row behind.
