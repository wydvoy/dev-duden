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

### node in Godot (Node class)
**Meaning:** The basic building block in Godot and the base class of everything in the scene tree. Each node has a name, can have children and receives callbacks such as _ready and _process. Specialized nodes add visuals, physics, sound or UI.
**Usage:** "Make the health logic its own node and drop it under anything that can take damage."
**Related:** scene tree, Node2D, scene in Godot, script
**Plain:** One small part of a game in the Godot engine, such as a picture, a sound or a timer. Games are built by combining many of them.
**Simple:** A building brick with its own job that you snap onto other bricks.

### Node2D (Godot)
**Meaning:** The base node for things in a 2D world, adding position, rotation, scale, skew and draw order. Moving a Node2D moves its 2D children with it.
**Usage:** "Group the gun and muzzle under a Node2D and just rotate that to aim."
**Related:** CanvasItem, Node3D, transform, z_index
**Plain:** A Godot part that has a place on a flat screen and can be moved, turned and resized.
**Simple:** A sheet of cardboard you slide around a table; anything glued to it comes along.

### Node3D (Godot)
**Meaning:** The base node for objects in 3D space, holding position, rotation and scale relative to its parent. It was called Spatial in Godot 3.
**Usage:** "The tutorial says Spatial, that's just Node3D in Godot 4."
**Related:** Node2D, Transform3D, basis, MeshInstance3D
**Plain:** A Godot part that has a spot and a direction in a three-dimensional world.
**Simple:** A toy's stand in a room: it says where the toy sits and which way it faces.

### scene in Godot (.tscn file)
**Meaning:** A saved tree of nodes with their properties and connections, stored as a text .tscn file. A scene can be a whole level or a single bullet, and can be instanced inside other scenes as often as needed.
**Usage:** "Save the enemy as its own scene so every level uses the same one."
**Related:** node, PackedScene, instantiate, scene inheritance
**Plain:** A reusable bundle of game parts saved as one file.
**Simple:** A finished toy car that you can copy and place anywhere on the play mat.

### scene inheritance (Godot inherited scene)
**Meaning:** Creating a new scene based on an existing one, keeping its nodes while overriding properties and adding new ones. Changes to the base scene carry over unless the child overrode that value.
**Usage:** "Make the armored slime an inherited scene, only the texture and health differ."
**Related:** scene in Godot, instancing, composition, Resource
**Plain:** Making a variation of something without rebuilding it from zero.
**Simple:** A basic cake recipe, copied with one line changed to make the chocolate version.

### change_scene_to_file (Godot scene switching)
**Meaning:** A SceneTree method that removes the current scene and loads another from a file path. The swap completes a little later, not at the moment of the call, and autoload nodes survive it.
**Usage:** "Call get_tree().change_scene_to_file from the menu button, and keep the score in an autoload."
**Related:** SceneTree, autoload, change_scene_to_packed, loading screen
**Plain:** A command that switches the game from one screen or level to another.
**Simple:** Changing the slide in a projector: the old picture leaves and the new one takes its place.

### get_node and the $ shortcut (Godot NodePath)
**Meaning:** get_node fetches another node by a path relative to the current one, and $Child is shorthand for it. Moving or renaming nodes breaks hard-coded paths, so exported references or unique names are often safer.
**Usage:** "That $UI/HealthBar path broke when you renamed the parent, use a unique name instead."
**Related:** NodePath, @onready, scene unique name, get_node_or_null
**Plain:** A way for one game part to find another by following its address in the tree.
**Simple:** Directions like "upstairs, second door": they stop working if someone moves the room.

### get_tree (Godot)
**Meaning:** A Node method that returns the SceneTree managing the running game. Scripts use it to pause, change scenes, quit, reach groups or create timers, and it only works while the node is inside the tree.
**Usage:** "get_tree() returns null there because you call it before the node is added."
**Related:** SceneTree, add_child, groups, process_mode
**Plain:** A way for any part of the game to talk to the manager that runs everything.
**Simple:** Calling reception from your hotel room to ask for something that concerns the whole building.

### instantiate and add_child (Godot spawning)
**Meaning:** The usual way to spawn in Godot: call instantiate on a PackedScene to build a copy, set it up, then pass it to add_child to put it in the tree. Until added, it doesn't process or draw.
**Usage:** "Set the bullet's position after add_child if you use global_position."
**Related:** PackedScene, preload and load, queue_free, _ready
**Plain:** Making a fresh copy of something and placing it into the game.
**Simple:** Stamping a new star with a rubber stamp, then sticking it onto the page so people can see it.

### preload and load (GDScript)
**Meaning:** Two ways to get a resource. preload needs a constant path and loads when the script is parsed, so it's ready immediately. load runs when the line executes and accepts variable paths, which can cause a hitch for large files.
**Usage:** "preload the bullet scene, and load the level by name since you only know it at runtime."
**Related:** PackedScene, ResourceLoader, load_threaded_request, resource
**Plain:** One fetches a game file ahead of time, the other only at the moment it is asked for.
**Simple:** Packing your swimsuit before the trip versus buying one once you reach the beach.

### res and user paths (Godot res://, user://)
**Meaning:** Godot's two main path prefixes. res:// points to project files, which are read-only in an exported game. user:// points to a writable folder on the player's device for saves and settings.
**Usage:** "It saves fine in the editor and fails in the build because you write to res instead of user."
**Related:** FileAccess, ConfigFile, PCK file, OS.get_user_data_dir
**Plain:** One folder holds what ships with the game, the other holds what the game writes for each player.
**Simple:** A printed workbook you only read, and your own notepad where you write answers.

### project.godot (Godot project settings)
**Meaning:** The text file at a Godot project's root that marks the folder as a project and stores its name, main scene, autoloads, input actions and other settings that differ from the defaults. It is usually edited through the Project Settings window.
**Usage:** "We both added input actions and now project.godot has a merge conflict."
**Related:** ProjectSettings, autoload, input map, main scene
**Plain:** The file that holds the overall settings of a Godot game.
**Simple:** The cover sheet of a binder that says what is inside and which page to open first.

### Variant (Godot)
**Meaning:** The engine's universal value type, which can hold a number, string, vector, object reference, array and more. Untyped GDScript variables are Variants, and it is what passes between GDScript, C++ and signals.
**Usage:** "That function returns a Variant, cast it or type the variable so autocomplete works again."
**Related:** static typing, typeof, GDScript, Array
**Plain:** A container in Godot that can hold any kind of value.
**Simple:** A lunch box that may carry a sandwich today and crayons tomorrow, so you check before biting.

### Callable (Godot)
**Meaning:** A value that refers to a function, often together with the object it belongs to, so it can be stored, passed around and run later. Signal connections, tweens and deferred calls take Callables, and bind adds arguments.
**Usage:** "Connect pressed to _on_item_pressed.bind(index) and one Callable serves every button."
**Related:** signal, bind, lambda function, call_deferred
**Plain:** A saved reference to an action, which the game can carry out whenever it likes.
**Simple:** Handing a friend a note with a phone number so they can ring it later.

### lambda function (GDScript func)
**Meaning:** A function without a separate declaration, written inline with func and stored or passed as a Callable. It is handy for short signal handlers and for sort_custom, filter or map. Local variables it captures are copied when it is created.
**Usage:** "A one-line lambda on the timeout signal is enough, no need for a whole method."
**Related:** Callable, connect, closure, sort_custom
**Plain:** A tiny, nameless piece of code written right where it is needed.
**Simple:** Scribbling "turn off the oven" on your hand instead of writing it in the recipe book.

### connect and emit (Godot signal methods)
**Meaning:** In Godot, connect attaches a Callable to a signal, and emit fires the signal, calling every connected function with the given arguments. Connections can also be made in the editor, and connecting the same function twice raises an error by default.
**Usage:** "You emit died but nothing happens, check that anyone actually connected to it."
**Related:** signal, Callable, custom signal, disconnect
**Plain:** One step signs up to be told about an event, and the other announces that the event happened.
**Simple:** You give a shop your number, and they text everyone on the list when the bread is ready.

### custom signal (Godot)
**Meaning:** A signal you declare in your own script with the signal keyword, optionally with named and typed parameters. It lets a node announce game events, such as health changing, without knowing who reacts.
**Usage:** "Add a custom signal health_changed and let the HUD listen instead of polling the player."
**Related:** signal, connect and emit, observer pattern, event bus
**Plain:** An announcement you invent yourself, which other parts of the game can listen for.
**Simple:** Agreeing that three whistles means "snack time", so whoever cares comes running.

### signal up, call down (Godot rule of thumb)
**Meaning:** A guideline for Godot scene design: parents call methods on their children directly, while children emit signals to report upward. This keeps child scenes reusable because they don't depend on what contains them.
**Usage:** "Don't call get_parent from the hitbox, signal up, call down."
**Related:** custom signal, composition, decoupling, get_node
**Plain:** The bigger part gives orders to its smaller parts, and the smaller parts only report back.
**Simple:** A coach tells a player what to do; the player raises a hand without needing to know who is coaching.

### typed array and dictionary (GDScript)
**Meaning:** Collections declared with allowed element types, such as Array[int] or Dictionary[String, int]. Putting in a wrong type raises an error, and the editor can autocomplete and check code that reads from them.
**Usage:** "Make it Array[Enemy] so a stray pickup in the list fails right where it's added."
**Related:** static typing, Variant, Array, PackedArray
**Plain:** A list or lookup table that only accepts one kind of thing.
**Simple:** An egg box takes eggs; try to put in a shoe and it is obviously wrong.

### match statement (GDScript)
**Meaning:** GDScript's branching by value or pattern, similar to switch in other languages. It supports several values per branch, arrays, dictionaries, variable binding and an underscore catch-all, and it does not fall through to the next branch.
**Usage:** "Replace that chain of elifs on the state enum with a match."
**Related:** if statement, enum, state machine, pattern matching
**Plain:** A neat way to say what to do for each possible value of something.
**Simple:** A coin sorter: each coin drops into the one slot that fits it, and odd buttons go in a tray.

### setter and getter (GDScript set, get)
**Meaning:** Code attached to a variable with set and get blocks that runs whenever it is written or read. Typical uses are clamping health, emitting a signal on change or computing a value on demand.
**Usage:** "Put the clamp in the setter so nobody can push health past the maximum."
**Related:** property, custom signal, clamp, @export
**Plain:** Extra instructions that run automatically when a value is changed or looked at.
**Simple:** A piggy bank that jingles and counts itself every time a coin goes in.

### GDScript annotation (@icon, @export_group)
**Meaning:** A word starting with @ that gives the script or the following declaration extra behavior, such as @export, @onready, @tool or @icon. Annotations like @export_group only organize how properties appear in the Inspector.
**Usage:** "Group the movement values with @export_group, the Inspector is a wall of fields."
**Related:** @export, @onready, @tool script, class_name
**Plain:** A small label in the code that tells the engine to treat something in a special way.
**Simple:** Sticky tabs on a form saying "fill in here" or "belongs to section two".

### @abstract (GDScript abstract class)
**Meaning:** An annotation marking a class or method as incomplete on purpose. An abstract class can't be instantiated directly, and subclasses must implement its abstract methods unless they are abstract too.
**Usage:** "Mark BaseWeapon @abstract so nobody places a weapon that can't fire."
**Related:** inheritance, class_name, extends, virtual method
**Plain:** A blueprint that is only meant to be filled in by more specific versions.
**Simple:** A form headed "pet" with a blank for the sound it makes; only dog or cat can complete it.

### _draw and queue_redraw (Godot custom drawing)
**Meaning:** A CanvasItem draws its own shapes, lines and text inside the _draw callback. The result is cached, so when the data changes you call queue_redraw to make the engine run _draw again.
**Usage:** "The radius circle doesn't update because you never call queue_redraw."
**Related:** CanvasItem, draw_line, draw_circle, Line2D
**Plain:** Your code paints its own pictures, and asks for a repaint when something has changed.
**Simple:** A whiteboard sketch stays as it is until you wipe it and draw it again.

### _notification (Godot)
**Meaning:** A callback that receives engine messages as numeric constants, such as pause, unpause, a window close request or the object about to be deleted. Override it for events that have no dedicated virtual method.
**Usage:** "Catch NOTIFICATION_WM_CLOSE_REQUEST in _notification and save before quitting."
**Related:** _ready, node lifecycle, NOTIFICATION_PREDELETE, virtual method
**Plain:** A mailbox where the engine drops messages to a game object about things that are happening.
**Simple:** A school loudspeaker: every class hears the codes and reacts to the ones that matter to it.

### Input.get_vector (Godot movement input)
**Meaning:** A method that reads four input actions, left, right, up and down, and returns one Vector2 with length at most 1. It applies a circular deadzone and keeps diagonal movement from being faster.
**Usage:** "Use Input.get_vector and delete those four if statements."
**Related:** input map, deadzone, Vector2, move_and_slide
**Plain:** It turns the arrow keys or a thumbstick into one direction the character should go.
**Simple:** Four people tug a ring, and you only care which way it ends up moving.

### is_action_just_pressed (Godot)
**Meaning:** An Input method that returns true only during the frame in which an action went down, unlike is_action_pressed, which stays true while held. It suits jumping or shooting once per press.
**Usage:** "You jump every frame while holding space, use is_action_just_pressed."
**Related:** is_action_pressed, is_action_just_released, input map, input buffering
**Plain:** It notices the moment a button is first pushed, not the whole time it is held.
**Simple:** A doorbell that rings once per press even if your finger stays on it.

### is_on_floor (Godot)
**Meaning:** A CharacterBody method that reports whether the body was touching ground during its last move_and_slide call. It is commonly used to allow jumping or to apply gravity only in the air.
**Usage:** "is_on_floor is always false because you check it before the first move_and_slide."
**Related:** move_and_slide, CharacterBody2D, coyote time, up_direction
**Plain:** A yes or no answer to "are my feet on the ground?"
**Simple:** Before jumping, you check that you are standing on something and not already in mid-air.

### move_and_collide (Godot)
**Meaning:** A physics body method that moves by a given motion vector and stops at the first collision, returning a KinematicCollision object or null. Unlike move_and_slide it doesn't slide, so you decide whether to bounce, stop or slide.
**Usage:** "For the ricocheting bullet use move_and_collide and bounce the velocity off the normal."
**Related:** move_and_slide, KinematicCollision2D, collision normal, CharacterBody2D
**Plain:** It moves something until it hits an obstacle and then tells you about the hit.
**Simple:** A rolling marble that halts at the first wall and asks you what to do next.

### velocity property (Godot CharacterBody)
**Meaning:** The built-in movement vector of a CharacterBody node, in units per second, that move_and_slide reads and then adjusts after collisions. Because move_and_slide already accounts for frame time, you don't multiply velocity by delta.
**Usage:** "Multiply gravity by delta when adding to velocity, but not velocity itself."
**Related:** move_and_slide, CharacterBody2D, delta, gravity
**Plain:** A value saying how fast and in which direction a character is moving.
**Simple:** A skateboard's speed and heading, which change when you push or bump into a curb.

### StaticBody2D and StaticBody3D (Godot)
**Meaning:** Physics bodies that aren't moved by forces or collisions, used for walls, floors and other fixed geometry. Other bodies collide with them, and a constant velocity can be set to make conveyor belts.
**Usage:** "The floor is just a sprite, add a StaticBody2D with a shape or you'll fall through."
**Related:** CollisionShape2D, RigidBody2D, AnimatableBody2D, collision layer
**Plain:** Solid things in the game that stay put, such as ground and walls.
**Simple:** A garden wall: balls bounce off it, and it doesn't budge.

### AnimatableBody2D and AnimatableBody3D (Godot)
**Meaning:** Bodies that physics forces can't push but that you move by code or animation. Their movement is taken into account for the bodies they touch, so they suit moving platforms, crushers and doors.
**Usage:** "Make the lift an AnimatableBody2D, on a plain StaticBody2D the player doesn't ride along properly."
**Related:** StaticBody2D, AnimationPlayer, move_and_slide, moving platform
**Plain:** A solid object that moves on a set course and carries or shoves whatever is in the way.
**Simple:** An escalator step: it moves as planned and takes you with it.

### CollisionPolygon2D (Godot)
**Meaning:** A node that defines a 2D collision area by drawing polygon points in the editor. It fits irregular outlines better than simple shapes, and concave polygons are broken into convex parts or treated as outlines.
**Usage:** "Trace the slope with a CollisionPolygon2D, stacking rectangles catches the player's feet."
**Related:** CollisionShape2D, StaticBody2D, Area2D, Polygon2D
**Plain:** A hand-drawn outline that says which part of an object is solid.
**Simple:** Running a pencil around your hand to mark exactly where it is.

### set_deferred (Godot)
**Meaning:** An Object method that assigns a property later, during idle time, instead of immediately. It is the usual fix for changing collision state, such as disabling a shape, from inside a physics callback.
**Usage:** "Don't set disabled directly in body_entered, use set_deferred."
**Related:** call_deferred, body_entered, CollisionShape2D, queue_free
**Plain:** It asks the engine to make a change a moment later, when it is safe.
**Simple:** Waiting until the merry-go-round stops before moving one of the horses.

### Sprite2D (Godot)
**Meaning:** A node that displays a single 2D texture. It can also show one cell of a sprite sheet through frame counts or a region, which an AnimationPlayer can step through.
**Usage:** "Drop the texture on a Sprite2D and set hframes to 8 for the walk sheet."
**Related:** Texture2D, AnimatedSprite2D, sprite sheet, Node2D
**Plain:** The Godot part that puts one picture on the screen.
**Simple:** A sticker placed on the scene that you can move and turn.

### AnimatedSprite2D (Godot SpriteFrames)
**Meaning:** A node that plays frame-by-frame animations stored in a SpriteFrames resource, where each named animation has its own frames and speed. Code calls play with a name to switch between them.
**Usage:** "Calling play every frame is fine, but restarting with stop first freezes it on frame zero."
**Related:** SpriteFrames, Sprite2D, AnimationPlayer, sprite sheet
**Plain:** A picture that moves by flipping through a series of drawings.
**Simple:** A flip book with separate sections for walking, jumping and waving.

### Sprite3D and AnimatedSprite3D (Godot)
**Meaning:** Nodes that draw a flat 2D image, still or animated, inside a 3D world. With billboard mode they turn to face the camera, as used for retro-style characters, foliage or floating icons.
**Usage:** "Turn on billboard for the Sprite3D or the enemy vanishes when you walk around it."
**Related:** billboard, Sprite2D, MeshInstance3D, SpriteFrames
**Plain:** Flat pictures standing inside a three-dimensional world.
**Simple:** A cardboard cutout on a stage that swivels to keep facing the audience.

### MeshInstance3D (Godot)
**Meaning:** A node that places a Mesh resource in the 3D world and draws it with its materials. The mesh can be a primitive such as a box or an imported model, and many instances can share it. It has no collision by itself.
**Usage:** "The crate is only a MeshInstance3D, give it a body and shape so you can't walk through it."
**Related:** Mesh, material, CollisionShape3D, MultiMeshInstance3D
**Plain:** The Godot part that shows a 3D object.
**Simple:** A statue on display: you can see it, but it needs extra setup before you can bump into it.

### Camera3D (Godot)
**Meaning:** The node that sets the viewpoint for a 3D viewport, with perspective or orthogonal projection, field of view and near and far limits. Only one camera per viewport is current at a time.
**Usage:** "Black screen in 3D usually means there's no current Camera3D in the scene."
**Related:** field of view, SpringArm3D, viewport, frustum
**Plain:** The game's eye: what it looks at is what the player sees.
**Simple:** A film camera on set, where moving it changes what ends up on screen.

### SpringArm3D (Godot)
**Meaning:** A node that casts along its length and pulls its children, usually a camera, closer when something is in the way. It is the standard way to stop a third-person camera from going through walls.
**Usage:** "Exclude the player's body from the SpringArm3D, or the camera zooms into their back."
**Related:** Camera3D, third-person camera, collision mask, raycast
**Plain:** A stretchy holder that keeps the camera from ending up inside a wall.
**Simple:** A selfie stick that shortens when you step into a narrow hallway.

### RemoteTransform2D and RemoteTransform3D (Godot)
**Meaning:** Nodes that copy their own position, rotation or scale to another node elsewhere in the tree. A common use is letting the player drive a camera that isn't its child, so the camera survives when the player is freed.
**Usage:** "Use a RemoteTransform2D for the camera, then death doesn't delete your view."
**Related:** Camera2D, Node2D, transform, remote_path
**Plain:** A part that makes another object follow it without being attached.
**Simple:** A remote-control pen: where your hand moves, a second pen across the room draws.

### Marker2D and Marker3D (Godot)
**Meaning:** Nodes that only mark a position and direction, shown as a cross in the editor and invisible in the game. They are used for muzzle points, spawn spots and places to attach items.
**Usage:** "Spawn the bullet at the Marker2D's global position, not at the player's center."
**Related:** Node2D, Node3D, spawn point, global_position
**Plain:** An invisible pin that notes an exact spot for the game to use.
**Simple:** Chalk crosses on a stage floor showing actors where to stand.

### Timer node (Godot)
**Meaning:** A node that counts down its wait time and then emits timeout, either once or repeatedly. It can be paused, stopped and restarted, and follows the tree's pause settings, which suits cooldowns and spawners.
**Usage:** "Put a Timer on the spawner with one shot off and spawn on timeout."
**Related:** create_timer, timeout, cooldown, process_mode
**Plain:** A built-in stopwatch that tells the game when time is up.
**Simple:** An egg timer that rings, and can be set to start over after each ring.

### create_timer (Godot SceneTreeTimer)
**Meaning:** A SceneTree method that creates a temporary timer object, typically awaited with await get_tree().create_timer(1.0).timeout. It needs no node and frees itself, but by default keeps running while the tree is paused.
**Usage:** "Just await create_timer for the half second before the respawn."
**Related:** Timer node, await, SceneTree, timeout
**Plain:** A quick one-time pause in the code without setting up anything extra.
**Simple:** Counting to three before opening your eyes, then forgetting about the count.

### Path2D and PathFollow2D (Godot)
**Meaning:** Path2D holds a curve drawn in the editor, and a PathFollow2D child moves along it when its progress value changes. Anything parented under the follower travels the route, such as patrols, saws or tower defense enemies.
**Usage:** "Increase progress on the PathFollow2D by speed times delta and the creep walks the lane."
**Related:** Curve2D, patrol route, progress_ratio, Path3D
**Plain:** You draw a track, and something rides along it.
**Simple:** A toy train that can only go where the rails are laid.

### Line2D (Godot)
**Meaning:** A node that draws a thick line through a list of points, with width curves, gradients, textures and rounded joints. It is used for trails, lasers, ropes and aim previews.
**Usage:** "Add the sword tip to the Line2D every frame and trim old points for a trail."
**Related:** Polygon2D, _draw, trail effect, Curve
**Plain:** It draws a visible line from point to point on the screen.
**Simple:** Connecting the dots with a marker whose tip can get thinner along the way.

### Polygon2D (Godot)
**Meaning:** A node that fills a 2D shape defined by its vertices with a color or texture. It can be deformed by a 2D skeleton and is handy for terrain fills and simple art, without adding collision.
**Usage:** "The Polygon2D is only the look, copy the points into a CollisionPolygon2D."
**Related:** CollisionPolygon2D, Line2D, Skeleton2D, UV mapping
**Plain:** A colored shape made by joining corner points.
**Simple:** Cutting a shape from colored paper by snipping from corner to corner.

### Parallax2D (Godot)
**Meaning:** A node that scrolls its children at a different rate than the camera and can repeat them endlessly. Layering several with different scroll scales gives a 2D background a sense of depth.
**Usage:** "Set the mountains' scroll scale lower than the trees so they drift slower."
**Related:** parallax scrolling, Camera2D, ParallaxBackground, CanvasLayer
**Plain:** It makes far background pictures move more slowly than near ones, so the scene looks deep.
**Simple:** From a car window the hills crawl by while the fence posts whip past.

### CanvasItem (Godot)
**Meaning:** The base class of everything drawn on Godot's 2D canvas, including Node2D and Control. It provides visibility, modulate color, draw order, materials and the custom drawing methods.
**Usage:** "modulate is on CanvasItem, so the fade works on the label and the sprite alike."
**Related:** Node2D, Control, modulate, _draw and queue_redraw
**Plain:** The common foundation of all flat things you can see, from characters to menus.
**Simple:** "Vehicle" covers both bikes and trucks; this covers both sprites and buttons.

### CanvasModulate (Godot)
**Meaning:** A node that multiplies the colors of its whole canvas layer by one color. It is typically used to darken a 2D scene for night or caves, with 2D lights brightening parts of it.
**Usage:** "Tween the CanvasModulate toward dark blue for sunset; the HUD stays bright on its own layer."
**Related:** PointLight2D, CanvasLayer, modulate, day-night cycle
**Plain:** A color filter over the entire flat scene.
**Simple:** Putting on tinted ski goggles, so the whole world takes on one shade.

### PointLight2D and LightOccluder2D (Godot 2D lights)
**Meaning:** PointLight2D is a 2D lamp whose shape comes from a texture, and LightOccluder2D defines polygons that block light. With shadows enabled on the light, occluders cast 2D shadows.
**Usage:** "No shadows show up because shadows are still disabled on the PointLight2D."
**Related:** CanvasModulate, DirectionalLight2D, normal map, OccluderPolygon2D
**Plain:** Lamps for a flat game world, and shapes that stop their light to make shadows.
**Simple:** A desk lamp and a cardboard cutout: the cutout leaves a dark shape on the table behind it.

### GPUParticles2D and GPUParticles3D (Godot)
**Meaning:** Particle emitter nodes that simulate on the graphics card, configured through a process material. They handle large numbers of particles cheaply. The 3D node needs a mesh to draw, while the 2D node shows tiny squares until you give it a texture.
**Usage:** "Set the explosion GPUParticles2D to one shot and restart it on impact."
**Related:** ParticleProcessMaterial, CPUParticles2D, particle system, overdraw
**Plain:** Effects such as smoke or sparks made from many tiny pieces, calculated by the graphics chip.
**Simple:** A fountain throwing thousands of drops while someone else handles all the counting.

### CPUParticles2D and CPUParticles3D (Godot)
**Meaning:** Particle emitter nodes that simulate on the processor with properties set directly on the node. They support fewer features and scale worse than GPU particles, but work where GPU particle support is weak.
**Usage:** "On that old phone convert it to CPUParticles2D, the editor has a menu option for it."
**Related:** GPUParticles2D, particle system, draw call, compatibility renderer
**Plain:** The same kind of effects, worked out by the computer's main chip instead of the graphics chip.
**Simple:** Tossing confetti by hand: fine for a few handfuls, tiring for a whole truckload.

### ParticleProcessMaterial (Godot)
**Meaning:** The material that tells GPU particles how to behave: emission shape, direction, spread, velocity, gravity, scale and color over lifetime. Curves and gradients change values as each particle ages.
**Usage:** "Add a color ramp in the ParticleProcessMaterial so the sparks fade out."
**Related:** GPUParticles2D, Curve, Gradient, particle shader
**Plain:** The settings sheet that says how each speck in an effect flies and fades.
**Simple:** Instructions for bubbles: start small, float up, wobble, then vanish.

### ShaderMaterial (Godot)
**Meaning:** A material that runs a shader you write in Godot's shading language or build with the visual shader editor. Its uniforms appear as properties that code can change with set_shader_parameter.
**Usage:** "Every enemy flashes at once because they share one ShaderMaterial, make it local to scene."
**Related:** shader uniform, StandardMaterial3D, visual shader, fragment shader
**Plain:** A surface look defined by your own small graphics program.
**Simple:** Mixing your own paint recipe instead of buying a ready-made tin.

### StandardMaterial3D (Godot ORMMaterial3D)
**Meaning:** Godot's built-in physically based 3D material with settings for albedo color, roughness, metallic, normal maps, emission and transparency. ORMMaterial3D is the variant that reads occlusion, roughness and metallic from one packed texture.
**Usage:** "Start with StandardMaterial3D and only write a shader when it can't do the effect."
**Related:** PBR, ShaderMaterial, albedo, normal map
**Plain:** A ready-made way to say how a 3D surface looks, such as shiny metal or rough wood.
**Simple:** A paint catalog with sliders for color, gloss and glow.

### hint_range and source_color (Godot shader uniform hints)
**Meaning:** Annotations after a uniform in a Godot shader. hint_range limits a number and shows a slider in the Inspector, while source_color marks a color or texture as color data so it gets a color picker and correct color space conversion.
**Usage:** "The tint looks washed out, add source_color to that uniform."
**Related:** ShaderMaterial, shader uniform, sRGB, Inspector
**Plain:** Small notes that tell the editor how to offer a setting and how to treat its value.
**Simple:** A label on a knob saying "volume, zero to ten".

### next pass material (Godot)
**Meaning:** A material property that renders the same mesh again with another material after the first. It is used for outlines, rim effects and overlays, at the cost of drawing the object twice.
**Usage:** "The outline is a next pass that culls front faces and pushes vertices out."
**Related:** ShaderMaterial, outline shader, draw call, render priority
**Plain:** A second coat drawn on top of an object's first look.
**Simple:** Tracing a colored border around a picture after it has been painted.

### DirectionalLight3D, OmniLight3D and SpotLight3D (Godot)
**Meaning:** The three 3D light nodes. DirectionalLight3D shines in parallel rays from one direction like the sun, OmniLight3D radiates in all directions from a point, and SpotLight3D lights a cone.
**Usage:** "Keep shadows on the one DirectionalLight3D and turn them off on most of the small OmniLights."
**Related:** shadow mapping, global illumination, WorldEnvironment, light baking
**Plain:** A sun, a bare bulb and a flashlight for a 3D game world.
**Simple:** Daylight covers everything equally, a hanging bulb glows all around, a flashlight points one way.

### ReflectionProbe (Godot)
**Meaning:** A node that captures the surroundings within a box and uses the result for reflections on objects inside it. It updates once or continuously, and is cheaper and more stable than screen-based reflections for off-screen detail.
**Usage:** "The metal floor reflects the sky indoors, add a ReflectionProbe to the hallway."
**Related:** screen space reflections, environment map, global illumination, roughness
**Plain:** It takes a snapshot of a room so shiny things in it can mirror their surroundings.
**Simple:** Photographing a room in every direction and wrapping the photos onto a shiny ball.

### FogVolume (Godot)
**Meaning:** A node that adds or removes volumetric fog inside a shape such as a box or ellipsoid, optionally driven by a fog shader. It only has an effect when volumetric fog is enabled in the environment.
**Usage:** "Put a FogVolume in the swamp and nothing shows? Enable volumetric fog in the WorldEnvironment."
**Related:** volumetric fog, WorldEnvironment, fog shader, atmosphere
**Plain:** A patch of mist placed in one particular spot of a 3D world.
**Simple:** Steam hanging only in the bathroom while the rest of the house stays clear.

### Decal node (Godot)
**Meaning:** A node that projects textures onto whatever 3D surfaces fall inside its box, without changing their meshes. It is used for bullet holes, blood, paint and fake blob shadows.
**Usage:** "Spawn a Decal at the hit point and remove the oldest once there are fifty."
**Related:** projective texturing, MeshInstance3D, object pooling, albedo
**Plain:** A picture stuck onto surfaces in the game, such as a scorch mark on a wall.
**Simple:** A slide projector casting a stain onto whatever furniture is in its beam.

### OccluderInstance3D (Godot occlusion culling)
**Meaning:** A node holding simplified occluder shapes that the engine uses to skip drawing objects hidden behind them. Occlusion culling must be enabled in the project settings, and it pays off mostly in indoor or dense scenes.
**Usage:** "Bake the OccluderInstance3D after moving walls, or the old shapes still hide things."
**Related:** occlusion culling, frustum culling, draw call, LOD
**Plain:** It tells the game which big things block the view, so it doesn't waste effort drawing what you can't see.
**Simple:** No need to set the table in the room behind a closed door if no guest will look.

### VisibleOnScreenNotifier2D (Godot VisibleOnScreenNotifier3D)
**Meaning:** A node with a rectangle or box that emits screen_entered and screen_exited as it comes into or leaves view. It is used to free bullets that fly off screen or to pause distant enemies.
**Usage:** "Connect screen_exited to queue_free so stray bullets don't pile up."
**Related:** queue_free, signal, VisibleOnScreenEnabler2D, culling
**Plain:** A small sensor that reports when something appears on screen or goes out of sight.
**Simple:** A shop door chime that sounds when someone steps into or out of view of the counter.

### visibility range (Godot manual HLOD)
**Meaning:** Properties on 3D geometry nodes that set the distances between which they are drawn, with optional fading. Using them to swap many detailed objects for one simple stand-in far away builds a hand-made hierarchical level of detail.
**Usage:** "Beyond 200 meters the visibility range swaps the village for a single low-poly mesh."
**Related:** level of detail, occlusion culling, impostor, draw call
**Plain:** You decide how far away an object shows up or disappears, to save work.
**Simple:** From a far hill you draw a forest as one green patch, and only up close as separate trees.

### Skeleton3D (Godot)
**Meaning:** A node that holds the bone hierarchy and poses of a 3D character. Skinned meshes follow its bones, animations drive them, and code can read or override individual bone poses.
**Usage:** "Find the head bone index on the Skeleton3D before you try to turn it."
**Related:** rigging, skinning, BoneAttachment3D, AnimationPlayer
**Plain:** The invisible bones inside a 3D character that make its body bend when it moves.
**Simple:** The wire frame inside a puppet: bend the wire and the cloth follows.

### BoneAttachment3D (Godot)
**Meaning:** A node that follows a chosen bone of a Skeleton3D, so its children move with that body part. It is the usual way to put a weapon in a hand or a hat on a head.
**Usage:** "Parent the sword under a BoneAttachment3D set to the right hand bone."
**Related:** Skeleton3D, socket, rigging, equipment system
**Plain:** It glues an object to one body part of a character so it moves along.
**Simple:** A wristwatch goes wherever your wrist goes.

### SkeletonModifier3D (Godot)
**Meaning:** The base class for nodes that adjust a Skeleton3D's bones after animation has been applied. Built-in and custom modifiers handle things such as look-at and inverse kinematics.
**Usage:** "Write a SkeletonModifier3D for the head tracking so it runs after the walk animation."
**Related:** Skeleton3D, inverse kinematics, procedural animation, AnimationTree
**Plain:** A final touch-up that changes a character's pose after the recorded movement, such as turning its head.
**Simple:** A dancer follows the routine but still turns to look at a friend in the audience.

### AnimationLibrary (Godot)
**Meaning:** A resource that stores a named set of animations. An AnimationPlayer or AnimationMixer can load several libraries, so characters with matching node or bone names can share the same moves.
**Usage:** "Save walk and idle in one AnimationLibrary and all humanoids can use it."
**Related:** AnimationPlayer, AnimationTree, retargeting, Resource
**Plain:** A saved collection of movements that several characters can reuse.
**Simple:** A songbook shared by a whole choir instead of each singer writing their own.

### AnimationNodeStateMachine (Godot travel)
**Meaning:** A node graph inside an AnimationTree where each state is an animation or blend and transitions link them. Code gets its playback object and calls travel, which follows the shortest path of transitions to the target state, or jumps straight there if none exists.
**Usage:** "travel snaps straight to attack with no blend because there's no transition path from jump in the AnimationNodeStateMachine."
**Related:** AnimationTree, state machine, blend tree, AnimationPlayer
**Plain:** A map of a character's movements showing which one may lead to which.
**Simple:** A subway map: to get from sitting to running you pass through standing.

### call method track (Godot animation track)
**Meaning:** An animation track with keys that call a method on a target node, with arguments, at exact times. It syncs gameplay to visuals, such as enabling a hitbox or playing a footstep.
**Usage:** "Use a call method track to turn the hitbox on when the sword is actually swinging."
**Related:** AnimationPlayer, animation event, keyframe, hitbox
**Plain:** Marks on an animation's timeline that tell the game to do something at that moment.
**Simple:** A note in sheet music that says "clap here".

### RESET animation (Godot)
**Meaning:** A special animation named RESET that holds the default values of animated properties in a single frame. The editor can apply it when saving a scene, and blending uses it as the starting pose.
**Usage:** "The sprite stays red after the hit animation, add the modulate key to RESET."
**Related:** AnimationPlayer, AnimationTree, keyframe, default pose
**Plain:** A record of how things look at rest, so the game has something to go back to.
**Simple:** A photo of a tidy desk that shows where everything belongs.

### Label and RichTextLabel (Godot BBCode)
**Meaning:** Label shows plain text, while RichTextLabel can mix colors, fonts, images, links and effects using BBCode tags once BBCode is enabled. Use Label for simple values and RichTextLabel for dialogue or formatted logs.
**Usage:** "The tags show up as text, turn on BBCode on the RichTextLabel."
**Related:** BBCode, Control, theme, typewriter effect
**Plain:** One Godot part writes ordinary text, the other writes text with colors and styles.
**Simple:** A pencil note versus a poster made with markers and stickers.

### Button (Godot pressed signal)
**Meaning:** A Control node for a clickable UI button with text or an icon. Its pressed signal fires when activated by mouse, touch, keyboard or gamepad focus, and scripts connect to it to run the action.
**Usage:** "Connect the Button's pressed signal and call grab_focus on the first one for controller players."
**Related:** signal, Control, focus, TextureButton
**Plain:** A clickable box in a menu that tells the game when someone chooses it.
**Simple:** An elevator button: press it and a message goes off to do something.

### TextureRect and NinePatchRect (Godot)
**Meaning:** TextureRect shows an image in a UI layout with options for stretching and keeping proportions. NinePatchRect splits an image into nine parts so corners stay unstretched while edges and center scale, ideal for panels.
**Usage:** "Use a NinePatchRect for the dialogue box, the TextureRect smears the rounded corners."
**Related:** Control, nine-slice scaling, StyleBox, Sprite2D
**Plain:** One shows a picture in a menu, the other stretches a frame to any size without squashing its corners.
**Simple:** A picture frame that grows longer on the sides while the fancy corner pieces stay the same.

### anchors and offsets (Godot layout presets)
**Meaning:** Anchors tie a Control's edges to relative positions in its parent, from 0 to 1, and offsets add pixel distances from them. Layout presets set common combinations, such as full rect or bottom right.
**Usage:** "The ammo counter drifts off on wide screens, anchor it bottom right."
**Related:** Control, container, responsive UI, viewport
**Plain:** They keep menu items stuck to the right corner or edge when the screen size changes.
**Simple:** Pinning a note a thumb's width from the corner of a board, however big the board is.

### MarginContainer and VBoxContainer (Godot HBoxContainer)
**Meaning:** Containers position their child Controls automatically. MarginContainer adds padding around them, VBoxContainer stacks them vertically and HBoxContainer places them side by side, overriding manual positions.
**Usage:** "Stop dragging the menu buttons around, put them in a VBoxContainer."
**Related:** size flags, Control, GridContainer, theme override
**Plain:** Holders that arrange menu items neatly for you, with space around them.
**Simple:** A shoe rack lines shoes up in rows, so you never place each one by eye.

### size flags (Godot expand and fill)
**Meaning:** Properties that tell a parent container how a Control wants to be sized. Fill stretches it across its assigned area, expand asks for a share of leftover space, and stretch ratio weighs that share.
**Usage:** "Set expand on the spacer and the quit button slides to the bottom."
**Related:** MarginContainer and VBoxContainer, Control, minimum size, layout
**Plain:** Settings that decide which menu item gets the spare room.
**Simple:** Friends on a bench: one sits upright, another is happy to spread into any free space.

### mouse filter (Godot stop, pass, ignore)
**Meaning:** A Control property that decides how mouse input is handled. Stop takes the event and blocks it, pass takes it but lets it travel on to parents, and ignore makes the node invisible to the mouse.
**Usage:** "A fullscreen ColorRect is eating the clicks, set its mouse filter to ignore."
**Related:** Control, _gui_input, input propagation, Button
**Plain:** It decides whether a menu item catches your clicks or lets them through.
**Simple:** A window pane stops a thrown ball; an open window lets it fly on to whatever is behind.

### StyleBox (Godot)
**Meaning:** A resource that describes how a UI box is drawn: background, border, corner rounding and content margins. Themes assign StyleBoxes to states such as normal, hover and pressed.
**Usage:** "Duplicate the StyleBox before editing it, otherwise every button turns red."
**Related:** theme, StyleBoxFlat, StyleBoxTexture, Control
**Plain:** The design recipe for the backgrounds and edges of menu boxes and buttons.
**Simple:** Choosing the cardboard, border color and corner shape for a set of name tags.

### AudioStreamPlayer (Godot AudioStreamPlayer2D, AudioStreamPlayer3D)
**Meaning:** Nodes that play an audio stream. The plain version plays without position, suited to music and UI, while the 2D and 3D versions change volume and panning based on where they are relative to the listener.
**Usage:** "The footsteps are the same volume everywhere because you used the non-positional AudioStreamPlayer."
**Related:** audio bus, AudioListener3D, spatial audio, AudioStream
**Plain:** The Godot parts that play sounds, either the same everywhere or louder when you are close.
**Simple:** A radio in your headphones sounds constant; a ticking clock gets louder as you walk toward it.

### FileAccess (Godot)
**Meaning:** The class for opening, reading and writing files, typically under user:// for saves. FileAccess.open returns null on failure, and it offers methods for text, bytes and Variants, plus encrypted and compressed modes.
**Usage:** "Check that FileAccess.open didn't return null before you read the save."
**Related:** res and user paths, ConfigFile, JSON, DirAccess
**Plain:** The tool a Godot game uses to write things to a file and read them back.
**Simple:** Opening a notebook, writing your progress in it and closing it again.

### ConfigFile (Godot)
**Meaning:** A helper class for reading and writing INI-style files with sections and keys that can hold Godot values. It is a good fit for settings such as volume and key bindings.
**Usage:** "Load the ConfigFile at startup and pass a default to get_value for missing keys."
**Related:** FileAccess, res and user paths, ProjectSettings, ResourceSaver
**Plain:** A simple way to keep a game's options in a small file with headings.
**Simple:** A form with sections like "sound" and "controls", each with filled-in blanks.

### ResourceSaver (Godot)
**Meaning:** A singleton that writes Resource objects to disk as .tres text or .res binary files, to be read back with ResourceLoader. Loading an untrusted resource file can run embedded scripts, so be careful with shared saves.
**Usage:** "ResourceSaver is fine for editor tools, but don't load resource saves downloaded from strangers."
**Related:** Resource, ResourceLoader, FileAccess, serialization
**Plain:** It stores a bundle of game data as a file that can be loaded again later.
**Simple:** Saving a filled-in character card into a folder so you can pull it out next week.

### HTTPRequest (Godot)
**Meaning:** A node that sends HTTP and HTTPS requests in the background and emits request_completed with the result, status code, headers and body. One node handles one request at a time.
**Usage:** "The second leaderboard call fails because the HTTPRequest is still busy."
**Related:** REST API, HTTPClient, JSON, leaderboard
**Plain:** It lets the game ask a website or online service for information and get the answer later.
**Simple:** Sending a courier with a question and carrying on until they return with the reply.

### AStarGrid2D (Godot A* helper)
**Meaning:** A class for A* pathfinding on a rectangular grid. You set the region and cell size, call update, mark solid cells and then ask for a path between two cell coordinates.
**Usage:** "Call update on the AStarGrid2D before marking walls, or the changes are lost."
**Related:** A* algorithm, NavigationAgent2D, TileMapLayer, heuristic
**Plain:** A ready-made route finder for games laid out in squares.
**Simple:** Finding the shortest way across a checkerboard while some squares are blocked by blocks.

### MeshDataTool and SurfaceTool (Godot ArrayMesh)
**Meaning:** Helpers for making meshes in code. SurfaceTool builds a mesh vertex by vertex and can generate normals, MeshDataTool edits an existing ArrayMesh through its vertices, edges and faces, and ArrayMesh holds the resulting surfaces.
**Usage:** "Generate the terrain chunk with SurfaceTool and call generate_normals before committing."
**Related:** ArrayMesh, procedural mesh, vertex, normals
**Plain:** Tools for creating or reshaping 3D objects with code instead of a modeling program.
**Simple:** Building a paper model corner by corner, or pinching the corners of one you already have.

### PhysicsServer and RenderingServer (Godot servers)
**Meaning:** The low-level APIs that nodes are built on, such as PhysicsServer2D, PhysicsServer3D and RenderingServer. Working with them directly through resource IDs skips node overhead for thousands of objects, but you manage and free everything yourself.
**Usage:** "The bullet hell drops frames with nodes, draw the bullets through the RenderingServer."
**Related:** RID, MultiMesh, object pooling, scene tree
**Plain:** A more direct line to the engine's drawing and physics machinery, faster but with more work for you.
**Simple:** Driving with a manual gearbox: more control, and everything you forget is on you.

### PhysicsDirectSpaceState3D (Godot intersect_ray)
**Meaning:** An object giving direct queries into the 3D physics world from code. intersect_ray takes a ray query and returns a dictionary with the hit position, normal and collider, or an empty one. Call it from _physics_process.
**Usage:** "For the hitscan gun just call intersect_ray on the direct space state and exclude the shooter."
**Related:** RayCast3D, collision mask, hitscan, PhysicsRayQueryParameters3D
**Plain:** A way to ask "what is in a straight line from here to there?" and get an answer right away.
**Simple:** Shining a laser pointer and noting the first thing the red dot lands on.

### StringName (Godot)
**Meaning:** A string type where identical texts share one stored instance, so comparing them is very fast. Godot uses it for action, signal, node and animation names, and GDScript writes literals as &"name".
**Usage:** "Store the action as a StringName constant since you compare it every frame."
**Related:** String, NodePath, input map, Variant
**Plain:** A special kind of text made for names that the game compares all the time.
**Simple:** Cloakroom tickets: matching two numbers is quicker than describing each coat.

### get_children and owner (Godot tree relations)
**Meaning:** get_children returns a node's direct children as an array, and owner points to the node, usually the scene root, that a node is saved with. Nodes added from code have no owner unless you set one.
**Usage:** "Your tool script adds nodes but they vanish on save, set their owner."
**Related:** add_child, scene tree, find_child, @tool script
**Plain:** One lists the parts directly under something, the other says which saved bundle a part belongs to.
**Simple:** A family: who your children are, and whose household you are registered in.

### reparent (Godot)
**Meaning:** A Node method that moves a node from its current parent to another. By default it keeps the global transform, so the object stays where it was on screen, as when a character picks up an item.
**Usage:** "When the player grabs the torch, reparent it to the hand marker."
**Related:** add_child, remove_child, global_transform, Marker3D
**Plain:** It hands an object over from one holder to another without it jumping around.
**Simple:** Passing a balloon from one hand to the other while it stays in the same spot.

### set_meta and has_method (Godot duck typing)
**Meaning:** set_meta attaches extra named data to any Object, and has_method checks whether it offers a given function. Together they let code act on whatever can do the job, such as taking damage, without requiring a shared base class.
**Usage:** "If body.has_method take_damage, call it, crates and enemies both qualify."
**Related:** duck typing, groups, class_name, get_meta
**Plain:** The game can tag things with notes and ask whether they know how to do something.
**Simple:** You don't ask for a job title, only "can you whistle?", and let anyone who can do it.

### Godot .NET (Godot C# support)
**Meaning:** The Godot editor build that supports C# scripting alongside GDScript. It needs the .NET SDK installed, and some export platforms and features differ from the standard build.
**Usage:** "C# scripts won't attach because you opened the project in the standard editor, not Godot .NET."
**Related:** GDScript, C#, .NET SDK, GDExtension
**Plain:** A version of the Godot engine that lets you write game code in the C# programming language.
**Simple:** The same workshop with a second set of tools for people trained on them.

### Engine.time_scale (Godot)
**Meaning:** A global multiplier on how fast game time passes, affecting delta values, physics and most timers. Setting it below 1 gives slow motion, and input and real-time clocks aren't slowed.
**Usage:** "Drop Engine.time_scale to 0.2 for the finishing blow, then tween it back."
**Related:** delta, slow motion, hit stop, SceneTree pause
**Plain:** A single dial that makes the whole game run in slow motion or fast forward.
**Simple:** The playback speed setting on a video.

### editable children (Godot)
**Meaning:** An editor option on an instanced scene that exposes its inner nodes so you can override their properties in that one place. Heavy use makes scenes fragile, so exported properties are often cleaner.
**Usage:** "Enable editable children to resize just this door's collision shape."
**Related:** instancing, scene inheritance, @export, make local
**Plain:** It lets you open up one copy of a ready-made bundle and adjust the parts inside.
**Simple:** Opening the lid of one music box to change its tune, leaving the others alone.

### Inspector (Godot editor panel)
**Meaning:** The Godot editor dock that shows and edits the properties of the selected node or resource, including exported script variables. Changed values can be reverted to their defaults with the reset arrow.
**Usage:** "The speed in the Inspector overrides the default in your script."
**Related:** @export, Scene dock, Resource, node
**Plain:** A side panel listing all the settings of whatever you have clicked on.
**Simple:** Tapping a lamp in a room planner and seeing its color and brightness listed.

### AssetLib (Godot Asset Library)
**Meaning:** The tab in the Godot editor for browsing and installing community add-ons, tools, templates and demos. Check the license and supported engine version before adding something to a project.
**Usage:** "There's a state machine plugin on the AssetLib, but check it supports your version."
**Related:** addon, plugin, GDExtension, open source license
**Plain:** A built-in catalog of extras that other people have made for the engine.
**Simple:** A swap shelf where neighbors leave useful gadgets, each with its own conditions.

### import dock (Godot import settings, .import files)
**Meaning:** The editor panel that controls how a source asset such as a texture, model or sound is converted for the game. Settings are saved in a .import file beside it, which belongs in version control.
**Usage:** "Pixel art looks blurry: check the texture filter, and the import dock for compression artifacts."
**Related:** texture compression, mipmaps, Inspector, version control
**Plain:** Where you say how a picture or sound file should be prepared before the game uses it.
**Simple:** Telling a print shop what paper and size to use for each photo you hand in.

### PCK file (Godot resource pack)
**Meaning:** Godot's package format for a game's exported scenes, scripts and assets. It ships next to the executable or embedded in it, and extra packs can be loaded at runtime for patches, DLC or mods.
**Usage:** "The exe says it couldn't load project data because the PCK file isn't next to it."
**Related:** export preset, res and user paths, load_resource_pack, DLC
**Plain:** One big file holding the game's contents.
**Simple:** A suitcase with everything packed for the trip; the traveler is useless without it.

### ProjectSettings and feature tags (Godot override)
**Meaning:** Project settings can have variants tied to feature tags such as mobile, web or a custom export tag, which override the base value when that tag is present. Code checks tags with OS.has_feature.
**Usage:** "Add a mobile override for shadow size instead of hardcoding it in a script."
**Related:** export preset, project.godot, OS.has_feature, platform detection
**Plain:** The same game can use different settings depending on what device it is built for.
**Simple:** One outfit plan with a note saying "if it rains, boots instead of sandals".

### threads in web export (Godot thread support)
**Meaning:** A web export option that lets the game use threads. Browsers only allow the needed shared memory when the page is cross-origin isolated, so the server must send the COOP and COEP headers.
**Usage:** "The web build shows an error about cross-origin isolation, either add the headers or export without threads."
**Related:** multithreading, SharedArrayBuffer, cross-origin isolation, WebAssembly
**Plain:** For a browser game to do several things at once, the website hosting it needs special security settings.
**Simple:** A shared workshop room that the building only unlocks once certain safety rules are posted.

### Nonexistent function in base Nil (Godot error)
**Meaning:** A runtime error meaning a method was called on null. Typical causes are a wrong node path, an @onready variable used before the node is ready or a reference that was never assigned.
**Usage:** "Nonexistent function in base Nil on line 12, your $AnimationPlayer path is wrong."
**Related:** null reference, @onready, get_node, is_instance_valid
**Plain:** The code tried to tell something to act, but there was nothing there.
**Simple:** Asking an empty chair to pass the salt.

### Parent node is busy setting up children (Godot error)
**Meaning:** An error raised when add_child targets a node that is still adding its own children, often from _ready. The usual fix is to defer the call, for example with add_child.call_deferred.
**Usage:** "You add the HUD to root inside _ready, so the parent node is busy setting up children, defer it."
**Related:** call_deferred, add_child, _ready, node lifecycle
**Plain:** You tried to attach something new while the game was still putting that branch together, so it must wait a moment.
**Simple:** Don't hand a waiter an extra plate mid-pour; wait until the glass is full.

### cyclic reference (Godot circular dependency)
**Meaning:** Scripts or scenes that depend on each other, such as two scenes preloading one another, which can make one fail to load or appear corrupt. Loading later with load, or storing a path, breaks the cycle.
**Usage:** "Level one preloads level two and back again, that cyclic reference broke the door scene."
**Related:** preload and load, change_scene_to_file, PackedScene, decoupling
**Plain:** Two files each need the other one first, so neither can get started properly.
**Simple:** Two people at a door, each insisting the other goes first.

### Godot 3 to 4 migration (project converter)
**Meaning:** Upgrading an old project to Godot 4, where many nodes and functions were renamed and some systems changed. The built-in converter handles many renames, but physics, shaders, tilemaps and coroutines often need manual fixes.
**Usage:** "Back up before running the project converter, then hunt down every yield and replace it with await."
**Related:** Node3D, await, CharacterBody2D, version control
**Plain:** Moving an older game to the newer engine, which needs some rewriting.
**Simple:** Moving house: the boxes arrive, but some furniture needs refitting in the new rooms.

### StateMachine with nodes (Godot state pattern)
**Meaning:** A pattern where each state, such as idle, run or attack, is a child node with its own script, and a parent state machine forwards updates to the active one. It keeps character scripts small.
**Usage:** "The player script is 600 lines of ifs, split it into state nodes."
**Related:** state machine, composition, _physics_process, AnimationNodeStateMachine
**Plain:** Each thing a character can be doing gets its own part with its own rules, and only one is in charge at a time.
**Simple:** A shift roster: whoever is on duty handles what happens and hands over when their turn ends.

### composition with child nodes (Godot component nodes)
**Meaning:** Building behavior by adding small reusable child nodes, such as health, hitbox or interaction components, to any scene that needs them, instead of deep script inheritance.
**Usage:** "Drop the health component on the barrel and it can take damage like any enemy."
**Related:** composition over inheritance, custom signal, Area2D, scene in Godot
**Plain:** You give things abilities by snapping on ready-made parts.
**Simple:** Clipping a bell onto a bike, a scooter or a sled: each one can now ring.

### Dialogic (Godot dialogue plugin)
**Meaning:** A Godot add-on for building conversations, with editors for characters and timelines of text, choices and events. Game code starts a timeline and reacts to the signals it sends.
**Usage:** "Writers can edit the Dialogic timelines without touching any scripts."
**Related:** dialogue tree, visual novel, localization, addon
**Plain:** An add-on for making characters talk and letting players pick answers.
**Simple:** A puppet show script that lists who speaks, what they say and where the audience chooses.

### Phantom Camera (Godot add-on)
**Meaning:** A Godot add-on that controls the engine's cameras through virtual camera nodes with priorities, following, smooth blending and limits. The highest priority one takes over.
**Usage:** "Raise the boss room Phantom Camera priority on enter and it blends over by itself."
**Related:** Camera2D, Camera3D, camera follow, camera blending
**Plain:** An add-on that makes the game's view follow and switch smoothly, like a film crew.
**Simple:** A TV director with several camera angles, cutting to whichever matters most right now.

### LimboAI (Godot behavior trees)
**Meaning:** A Godot add-on providing behavior trees and hierarchical state machines, with a visual editor, a blackboard for shared data and debugging tools for enemy and NPC logic.
**Usage:** "The guard logic outgrew our match statement, try a behavior tree in LimboAI."
**Related:** behavior tree, state machine, blackboard, game AI
**Plain:** An add-on for planning how computer-controlled characters decide what to do.
**Simple:** A flowchart of "see the player? chase. Lost them? search. Otherwise patrol."

### Terrain3D (Godot terrain plugin)
**Meaning:** A Godot add-on for large 3D terrain that you sculpt and texture in the editor, with level of detail so distant ground is drawn more coarsely.
**Usage:** "Sculpt the valley in Terrain3D instead of importing one giant mesh."
**Related:** heightmap, level of detail, terrain texturing, GDExtension
**Plain:** An add-on for shaping big landscapes with hills and valleys.
**Simple:** A giant sandbox where you push up mountains and paint grass and rock on them.
