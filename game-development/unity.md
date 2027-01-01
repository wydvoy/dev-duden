# Unity

Everyday terms from the Unity engine.

### MonoBehaviour
**Meaning:** The Unity base class for C# scripts that attach as components to GameObjects. It provides lifecycle callbacks such as Awake, Start and Update and access to the GameObject, transform and coroutines.
**Usage:** "Don't put pure data logic in a MonoBehaviour; a plain C# class is easier to unit test."
**Related:** MonoBehaviour lifecycle, game object (GameObject, actor, node), ScriptableObject, GetComponent
**Plain:** The basic building block for scripts in the Unity game engine: a piece of code you attach to an object to give it behaviour.
**Simple:** Like a clip-on accessory that makes a toy car light up or make noise.

### ScriptableObject
**Meaning:** A Unity class for data containers saved as project assets rather than living in a scene. Many objects can reference one instance to share config, item definitions or settings without duplication.
**Usage:** "Store weapon stats in a ScriptableObject so designers can tune them without touching the prefab."
**Related:** MonoBehaviour, data-driven design, prefab, Data Asset (Primary Data Asset)
**Plain:** A Unity file that stores shared settings or data, like an item's stats, that many game objects can read.
**Simple:** Like a recipe card in a binder that every cook in the kitchen uses.

### Addressables (Addressable Asset System)
**Meaning:** A Unity system that loads assets by an address or label asynchronously instead of direct references, handling asset bundles, dependencies, reference counting and remote content delivery.
**Usage:** "Move the level art to Addressables so we can download it after install and unload it between scenes."
**Related:** asset bundle, Resources folder (Resources.Load), streaming, asset manager
**Plain:** A Unity tool for loading game files by name when needed, even downloading them later, instead of packing everything in up front.
**Simple:** Like ordering library books by catalogue number when you need them, instead of keeping every book at home.

### prefab variant (nested prefabs, prefab overrides)
**Meaning:** Unity prefab features: a variant inherits from a base prefab and stores only differences; nested prefabs contain other prefabs; overrides are per-instance changes that can be applied back or reverted. Changes to the base propagate.
**Usage:** "Make the fire goblin a prefab variant of the goblin so health changes apply to both."
**Related:** prefab, inheritance, game object (GameObject, actor, node)
**Plain:** A Unity way to make a copy of a ready-made game object that keeps updates from the original but changes a few details.
**Simple:** Like a red version of a T-shirt design: change the main design and the red one updates too.

### MonoBehaviour lifecycle (Awake, Start, OnEnable, OnDestroy)
**Meaning:** The order in which Unity calls script callbacks: Awake when created, OnEnable when activated, Start before the first frame update, then Update loops, and OnDisable and OnDestroy on teardown. Wrong assumptions here cause initialization bugs.
**Usage:** "Grab references in Awake and talk to other objects in Start, so everything exists by then."
**Related:** MonoBehaviour, script execution order (Unity), engine events (lifecycle events), game loop
**Plain:** The fixed order in which Unity runs a script's setup, update and cleanup steps.
**Simple:** Like a theatre night: arrive, warm up, perform every scene, then take a bow and leave.

### SerializeField (serialized fields)
**Meaning:** A Unity attribute that makes a private field saved with the scene or prefab and editable in the Inspector, keeping encapsulation while giving designers access. Public fields are serialized by default.
**Usage:** "Make it a private SerializeField instead of public so other scripts can't change it."
**Related:** serializable, Inspector, encapsulation, custom inspector (CustomEditor)
**Plain:** A Unity label for a script setting that lets designers change it in the editor while other code still can't touch it.
**Simple:** Like a thermostat dial in a locked box that only the building manager can turn.

### Unity coroutine (StartCoroutine, yield return)
**Meaning:** Unity's iterator-based way to spread work across frames: a method returning IEnumerator yields to pause, for example for a number of seconds or until the next frame, and resumes on the main thread. It is not multithreading.
**Usage:** "Use a coroutine to fade the screen over two seconds instead of a timer in Update."
**Related:** coroutine, MonoBehaviour, game loop, async/await
**Plain:** A Unity way to make a task pause and continue later, like waiting a few seconds, without freezing the game.
**Simple:** Like reading a chapter of a book each evening, bookmarking where you stopped.

### UnityEvent (Inspector-wired events)
**Meaning:** A serializable Unity event type whose listeners can be assigned in the Inspector by dragging objects and choosing methods, letting designers connect behaviour without code. It is slower and less traceable than C# events.
**Usage:** "Expose OnDoorOpened as a UnityEvent so designers can hook up sounds and lights themselves."
**Related:** event-driven architecture, observer pattern, Inspector, MonoBehaviour
**Plain:** A Unity feature that lets designers connect 'when this happens, do that' in the editor, without writing code.
**Simple:** Like wiring a doorbell button to a chime by plugging cables into a panel.

### GetComponent (component lookup)
**Meaning:** A Unity method that returns another component of a given type on the same GameObject, or null. Calling it every frame is wasteful, so references are usually cached in Awake or assigned in the Inspector.
**Usage:** "Cache the Rigidbody in Awake; calling GetComponent in Update is showing up in the profiler."
**Related:** MonoBehaviour, component, caching, game object (GameObject, actor, node)
**Plain:** A Unity command for a script to find another part attached to the same game object.
**Simple:** Like reaching into your own backpack for the water bottle, better done once than every minute.

### DontDestroyOnLoad (persistent objects across scenes)
**Meaning:** A Unity call that moves a GameObject into a special scene so it survives when new scenes load, commonly used for managers, audio or save systems. Careless use creates duplicate managers when the original scene reloads.
**Usage:** "Every time we return to the menu we get another audio manager; guard the DontDestroyOnLoad singleton."
**Related:** singleton, scene management, GameInstance (Unreal)
**Plain:** A Unity command that keeps an object around when the game switches to a new level.
**Simple:** Like a tour guide who stays with the group as you move from one museum room to the next.

### assembly definition (asmdef)
**Meaning:** A Unity asset that groups scripts in a folder into a separate compiled assembly with explicit references. It cuts recompile times, since only changed assemblies rebuild, and enforces dependency boundaries.
**Usage:** "Put the UI code in its own asmdef so changing a menu script doesn't recompile the whole project."
**Related:** assembly, incremental build, module boundary, compile time
**Plain:** A Unity file that splits a game's code into separate packages, so changing one part only rebuilds that part.
**Simple:** Like a book split into separate volumes: fix a typo in one and only that volume is reprinted.

### custom inspector (CustomEditor)
**Meaning:** A Unity editor script that replaces the default Inspector UI for a component or asset with custom controls, validation, buttons or previews, used to build designer-friendly tools.
**Usage:** "Add a custom inspector with a 'Generate Waypoints' button so designers stop placing them by hand."
**Related:** PropertyDrawer, EditorWindow, Inspector, tooling
**Plain:** A custom-built settings panel in the Unity editor that makes a component easier to edit.
**Simple:** Like replacing a page of confusing switches with a simple control panel made for the job.

### DOTS (Data-Oriented Technology Stack)
**Meaning:** Unity's data-oriented stack combining the Entities package (ECS), the C# Job System and the Burst compiler. It stores data in cache-friendly chunks and processes it in parallel to simulate very large numbers of objects.
**Usage:** "We moved the crowd simulation to DOTS and went from 2,000 to 50,000 agents."
**Related:** ECS (entity-component-system), Burst compiler, C# Job System, data-oriented design
**Plain:** A set of Unity tools for making games run much faster by organising data neatly and using all processor cores.
**Simple:** Like sorting a warehouse so similar items sit together and many workers pack them at once.

### Burst compiler
**Meaning:** A Unity compiler that translates a high-performance subset of C#, mainly jobs, into optimized native code via LLVM, using SIMD instructions. It avoids managed objects and garbage collection to achieve near hand-tuned C++ speed.
**Usage:** "Mark the job with BurstCompile; the pathfinding loop dropped from 4 ms to 0.3 ms."
**Related:** DOTS (Data-Oriented Technology Stack), C# Job System, SIMD, LLVM
**Plain:** A Unity tool that converts certain game code into very fast machine instructions.
**Simple:** Like translating a recipe into shorthand a professional chef can follow at top speed.

### C# Job System (IJob, NativeArray)
**Meaning:** Unity's API for multithreaded work using small job structs scheduled onto worker threads, with unmanaged native containers like NativeArray. A safety system detects race conditions and dependencies in the editor.
**Usage:** "Schedule the raycasts as a job over a NativeArray and complete it before LateUpdate."
**Related:** job system / worker pool (task parallelism), Burst compiler, DOTS (Data-Oriented Technology Stack), race condition
**Plain:** A Unity system that splits game work into small tasks so several processor cores can do them at the same time, safely.
**Simple:** Like a kitchen where the head chef hands out chopping jobs so many cooks work in parallel.

### Unity Profiler
**Meaning:** Unity's built-in profiling tool that records CPU timing, GPU, rendering, memory, physics, audio and garbage-collection allocations per frame, in the editor or on a connected device build.
**Usage:** "Profile on the phone, not the editor; the Unity Profiler shows 3 ms of GC spikes from string concatenation."
**Related:** profiler, Frame Debugger (Unity), garbage collection (GC), frame budget
**Plain:** A built-in Unity tool that shows what is slowing a game down, frame by frame.
**Simple:** Like a fitness tracker showing exactly which part of your run made you slow down.

### script execution order (Unity)
**Meaning:** A Unity project setting that forces specific scripts' Awake, Update and other callbacks to run before or after others, since the default order between scripts is undefined.
**Usage:** "The input reader must run first; add it to script execution order instead of relying on luck."
**Related:** MonoBehaviour lifecycle, race condition, dependency order
**Plain:** A Unity setting that decides which scripts run first when the order matters.
**Simple:** Like deciding that the alarm clock rings before the coffee machine starts.

### domain reload (Enter Play Mode options)
**Meaning:** Unity's reset of the C# scripting state, discarding and reloading assemblies and static fields, when scripts change or Play mode starts. Disabling it in Enter Play Mode options makes iteration much faster but requires resetting static state manually.
**Usage:** "With domain reload off, entering Play mode takes a second, but reset that static score counter yourself."
**Related:** assembly definition (asmdef), hot reload, static state
**Plain:** Unity clearing and reloading all game code before you test it. Turning it off makes testing start faster but needs extra care.
**Simple:** Like wiping a whiteboard clean before every meeting, versus leaving notes up to save time.

### PropertyDrawer (custom field drawer)
**Meaning:** A Unity editor class that customizes how one field type or attribute is drawn in the Inspector wherever it appears, such as a range slider or a dropdown, without writing a full custom inspector.
**Usage:** "Write a PropertyDrawer for the LocalizedString type so every script shows the key picker."
**Related:** custom inspector (CustomEditor), EditorWindow, SerializeField (serialized fields)
**Plain:** A Unity editor add-on that changes how one kind of setting looks and is edited everywhere it appears.
**Simple:** Like replacing every 'type the colour' box with a colour picker.

### EditorWindow (custom Unity tool window)
**Meaning:** The Unity base class for building dockable custom windows inside the Unity Editor, used for team tools such as level validators, batch importers or dialogue editors.
**Usage:** "Build an EditorWindow that lists every scene with missing references so QA can fix them."
**Related:** custom inspector (CustomEditor), PropertyDrawer, tooling
**Plain:** A custom panel a team adds to the Unity editor to give themselves their own tools.
**Simple:** Like adding a custom shelf to your workbench for the tools you use most.

### Unity Package Manager (UPM)
**Meaning:** Unity's system for installing, versioning and removing engine features and libraries as packages, from Unity's registry, scoped registries, Git URLs or local folders, recorded in the project manifest.
**Usage:** "Pin the input system package version in UPM so everyone builds with the same one."
**Related:** package manager, dependency, semantic versioning, lockfile
**Plain:** The Unity tool for adding, updating and removing extra features and code libraries in a project.
**Simple:** Like an app store inside the editor, listing which version of each add-on you have.

### Resources folder (Resources.Load)
**Meaning:** A legacy Unity mechanism that loads assets by path at runtime from folders named Resources. It is discouraged because everything in them ships in the build and loads an index at startup, hurting memory and startup time.
**Usage:** "Stop putting audio in the Resources folder; migrate it to Addressables."
**Related:** Addressables (Addressable Asset System), asset bundle, build size
**Plain:** An old Unity way of loading game files by name that bundles everything in that folder into the game, even unused files.
**Simple:** Like packing your whole wardrobe for a weekend trip just in case.

### managed code stripping (link.xml)
**Meaning:** A Unity build step that removes unused managed code to shrink builds, especially with IL2CPP. Code used only via reflection can be stripped wrongly, so it is preserved with link.xml or Preserve attributes.
**Usage:** "The JSON deserializer crashes on device because stripping removed the constructor; add it to link.xml."
**Related:** IL2CPP, dead code elimination, reflection, build size
**Plain:** A Unity build step that cuts out unused code to make the game smaller, sometimes removing code that is actually needed.
**Simple:** Like clearing out a garage and accidentally throwing away the spare key.

### Frame Debugger (Unity)
**Meaning:** A Unity tool that pauses on a frame and steps through each draw call and render event, showing the shader, render target and state used, to find why something renders wrong or why batching breaks.
**Usage:** "The Frame Debugger shows the UI breaking batching on every icon because of different materials."
**Related:** draw call, batching, Unity Profiler, render pass
**Plain:** A Unity tool that replays how one picture on screen was drawn, step by step.
**Simple:** Like a slow-motion replay showing each brush stroke of a painting.

### Unity Test Framework (Edit Mode and Play Mode tests)
**Meaning:** Unity's NUnit-based testing framework: Edit Mode tests run editor and pure logic code quickly, while Play Mode tests run inside the game loop, with coroutines, to test gameplay and runtime behaviour.
**Usage:** "Add a Play Mode test that spawns the player and checks the door opens after the key pickup."
**Related:** unit test, integration test, test runner, continuous integration (CI)
**Plain:** Unity's built-in way to write automatic checks that make sure game code and gameplay still work.
**Simple:** Like a robot that plays through the first level after every change to check nothing broke.

### Unity Version Control (formerly Plastic SCM)
**Meaning:** A version control system offered by Unity, formerly Plastic SCM, supporting both centralized and distributed workflows, file locking and large binary assets, with a simplified client for artists.
**Usage:** "Artists lock the character files in Unity Version Control so two people don't edit the same model."
**Related:** version control, file locking, version control branch strategy for assets, Git LFS
**Plain:** A system for saving and sharing every version of a game project's files, built to handle big art files.
**Simple:** Like a shared library where you check out a book so nobody else scribbles in it at the same time.

### Unity Input System (Input Actions asset)
**Meaning:** Unity's newer input package, where named actions are bound to devices in an asset and read by events or polling. It supports rebinding, several local players and control schemes, and replaces the old Input class.
**Usage:** "Move off Input.GetKey to an Input Actions asset, then rebinding is a UI job and not a rewrite."
**Related:** input remapping / accessibility, Enhanced Input, input modifiers and triggers, PlayerInput component
**Plain:** Unity's modern way of linking keys and buttons to actions such as "jump".
**Simple:** Labelling a doorbell "front door" instead of remembering which wire it uses.

### PlayerInput component (Unity)
**Meaning:** A component that connects an Input Actions asset to a player object and sends its events to scripts. Together with PlayerInputManager it pairs devices with players for local co-op.
**Usage:** "Let PlayerInputManager spawn a player when a second pad presses start."
**Related:** Unity Input System, local player controller assignment, split-screen, UnityEvent
**Plain:** A Unity part that passes one player's button presses to that player's character.
**Simple:** A translator assigned to each guest at a table.

### CharacterController component (Unity)
**Meaning:** Unity's built-in capsule mover for characters without rigidbody physics. Its Move method handles collisions, slopes and steps, but gravity and pushing objects must be written yourself.
**Usage:** "The CharacterController doesn't apply gravity, add it to the velocity before you call Move."
**Related:** character controller, slope limit, step offset, Rigidbody component
**Plain:** A Unity part that moves a character without letting it pass through walls. Falling is up to you.
**Simple:** A toy car you push by hand: it stops at walls, but only drops if you lower it.

### Rigidbody component (Unity)
**Meaning:** The component that puts a GameObject under Unity's physics. It should be moved with forces, velocity or MovePosition in FixedUpdate, because writing the transform directly skips collision handling.
**Usage:** "It tunnels through the wall since you set transform.position on a Rigidbody."
**Related:** rigid body, FixedUpdate, rigidbody constraints, ForceMode
**Plain:** A Unity part that makes an object fall, move and bump like a real thing.
**Simple:** Putting a real marble on the table instead of a drawing of one.

### ForceMode (Unity)
**Meaning:** The option on Unity's AddForce that says how a force is applied: gradually or as an instant impulse, and with or without regard to mass.
**Usage:** "Use ForceMode.Impulse for the jump, plain Force is meant for thrust every step."
**Related:** Rigidbody component, impulse, mass space / inverse mass, acceleration curve
**Plain:** A choice between a steady push and a sudden kick, for heavy and light things.
**Simple:** Leaning on a car to move it, or hitting a ball with a bat.

### OnCollisionEnter and OnTriggerEnter (Unity collision messages)
**Meaning:** Unity callbacks for solid contacts and for trigger overlaps. They are only sent if at least one of the objects has a Rigidbody (or a CharacterController for triggers) and the layers may interact.
**Usage:** "OnTriggerEnter never fires because neither object has a Rigidbody."
**Related:** trigger volume, collision callback, Rigidbody component, collision layer / mask
**Plain:** Messages Unity sends when two objects bump into each other or one enters a zone.
**Simple:** A bell rings when the door is hit, and another when someone steps on the mat.

### Instantiate and Destroy (Unity)
**Meaning:** The Unity calls that create a copy of a prefab at runtime and remove an object at the end of the frame. Doing this constantly for bullets or effects causes garbage collection hitches.
**Usage:** "Don't Instantiate two hundred bullets a second, pool them."
**Related:** object pooling, prefab, deferred destruction, allocation churn / GC pressure
**Plain:** Unity's commands for making a new object while the game runs, and for removing one.
**Simple:** A cookie cutter that makes a new cookie, and a bin for the old ones.

### Awaitable (Unity async and await)
**Meaning:** Unity's own awaitable type for async methods, able to wait for frames, seconds or background threads without the garbage of ordinary tasks. Each instance is pooled and may only be awaited once.
**Usage:** "Replace the coroutine with an async Awaitable so we can use try and catch."
**Related:** Unity coroutine, UniTask, async and await, cancellation token
**Plain:** A modern way in Unity to write "wait a moment, then continue" inside normal code.
**Simple:** A kitchen timer that lets you cook something else in the meantime.

### UniTask
**Meaning:** A popular open-source library that gives Unity allocation-free async and await, tied to Unity's update loop, with cancellation and helpers for waiting on conditions.
**Usage:** "Pass the object's destroy token into the UniTask or it keeps running after the scene unloads."
**Related:** Awaitable, Unity coroutine, zero-allocation frame, cancellation token
**Plain:** An add-on for Unity that lets code wait for things without creating waste that slows down the game.
**Simple:** Reusing the same cup all day instead of throwing one away after every sip.

### DOTween (tweening library for Unity)
**Meaning:** A widely used Unity library for animating values such as position, scale and colour from code, with easing, sequences and loops. Tweens on destroyed objects cause errors unless they are killed or linked.
**Usage:** "Link the DOTween sequence to the GameObject so it dies with it."
**Related:** tweening, easing functions, Tween, juice
**Plain:** A Unity add-on that smoothly moves, fades or grows things with one line of code.
**Simple:** Telling a lift "third floor, gently" and not steering it yourself.

### Unity Shader Graph
**Meaning:** Unity's node-based shader editor for its scriptable pipelines, where effects are built by connecting nodes instead of writing HLSL. Custom Function nodes allow handwritten code to be mixed in.
**Usage:** "Build the dissolve in Shader Graph so the artists can change the edge colour themselves."
**Related:** material graph, URP, HLSL, ShaderLab
**Plain:** A Unity tool for making surface effects by joining boxes with lines instead of writing code.
**Simple:** Plugging guitar pedals together until the sound is right.

### VFX Graph (Unity Visual Effect Graph)
**Meaning:** Unity's node-based system for particles simulated on the GPU, able to handle millions of them. It needs compute shader support, so weaker phones usually keep the older Particle System.
**Usage:** "Use the VFX Graph for the sandstorm and Shuriken for the small mobile sparks."
**Related:** GPU particles, Shuriken, Niagara, compute shader
**Plain:** A Unity tool for huge effects such as storms and swarms, calculated by the graphics card.
**Simple:** A fireworks show run by a computer, not by one person with matches.

### UI Toolkit (Unity UXML and USS)
**Meaning:** Unity's web-inspired interface system, with layouts in UXML, styles in USS and a retained element tree. It is used for editor tools and increasingly for in-game UI.
**Usage:** "Write the new inspector in UI Toolkit, but the HUD stays in uGUI for now."
**Related:** uGUI, retained mode UI, custom inspector, UMG
**Plain:** Unity's newer way of making menus, which works a lot like building a web page.
**Simple:** Writing a shopping list in one file and choosing its colours in another.

### uGUI (Unity UI, Canvas system)
**Meaning:** Unity's GameObject-based interface system built from a Canvas, RectTransforms and components such as Image and Button. Changing one element makes its whole canvas rebuild, so moving and static parts are separated.
**Usage:** "Split the uGUI canvas, the timer is rebuilding the entire HUD every frame."
**Related:** UI Toolkit, canvas scaler, TextMeshPro, HUD
**Plain:** Unity's classic way of building menus and on-screen displays from objects on a canvas.
**Simple:** A felt board: move one piece and the whole board has to be photographed again.

### canvas scaler (Unity reference resolution)
**Meaning:** The uGUI component that scales interface elements to the screen, usually relative to a reference resolution with a setting for matching width or height.
**Usage:** "Set the canvas scaler to scale with screen size, the buttons are tiny on 4K."
**Related:** uGUI, UI scaling and resolution independence, safe area, anchors
**Plain:** A Unity setting that makes menus the right size on every screen.
**Simple:** A poster printed bigger for a bigger wall.

### TextMeshPro (TMP, signed distance field text)
**Meaning:** Unity's text renderer based on signed distance field fonts, which keeps text sharp at any size and supports outlines and rich text. Characters must exist in the font's atlas or a fallback font.
**Usage:** "The Turkish letters show squares because the TextMeshPro atlas doesn't include them."
**Related:** signed distance fields in shaders, font support and glyph coverage, uGUI, localization
**Plain:** Unity's tool for sharp text at any size.
**Simple:** A stencil that can be blown up without the edges becoming blurry.

### Unity Timeline
**Meaning:** Unity's track-based editor for sequencing animation, cameras, sound and events in cutscenes, played through a Playable Director component.
**Usage:** "Trigger the door through a signal on the Timeline, not with a hard-coded delay."
**Related:** cinematic sequencer, Cinemachine, cutscene, Unreal Sequencer
**Plain:** A Unity tool for planning a scene on a time bar, like editing a film.
**Simple:** A conductor's score showing when each instrument starts.

### ProBuilder
**Meaning:** A Unity package for building and editing simple meshes inside the editor, used for blockouts, quick props and collision shapes.
**Usage:** "Block the level out in ProBuilder and swap in the art kit once it's fun."
**Related:** blockout, CSG, modular kit, Modeling Mode (Unreal)
**Plain:** A tool for making simple rooms and shapes right inside Unity.
**Simple:** Drawing a room on squared paper before building it.

### NavMeshAgent (Unity)
**Meaning:** The Unity component that finds a path on a baked NavMesh and moves its object along it, with speed, turning and simple avoidance settings. Moving the same object with physics or root motion makes the two fight.
**Usage:** "Turn off updatePosition on the NavMeshAgent if root motion drives the character."
**Related:** navmesh, pathfinding, crowd avoidance, NavigationAgent and NavigationRegion
**Plain:** A Unity part that walks a character to a place and finds the way round obstacles.
**Simple:** Telling a taxi driver the address and leaving the route to them.

### Animation Rigging package (Unity)
**Meaning:** A Unity package that adds procedural constraints on top of animation, such as aiming, two-bone IK and look-at, with weights that can be blended at runtime.
**Usage:** "Use an aim constraint from Animation Rigging so the head follows the target."
**Related:** IK/FK, control rig, aim / look-at constraint, Humanoid rig and Avatar
**Plain:** A Unity add-on that adjusts a character's arms or head while an animation plays.
**Simple:** Holding a dancer's hand towards the door while they keep dancing.

### renderer feature (URP ScriptableRendererFeature)
**Meaning:** A plug-in for Unity's URP that inserts extra rendering passes, such as outlines, blurs or custom shadows, without changing the pipeline itself.
**Usage:** "Add the outline as a renderer feature after opaques, not as a second camera."
**Related:** URP, render pass, Unity Render Graph, post-processing
**Plain:** An extra drawing step you can add to Unity's normal way of making the picture.
**Simple:** Adding one more stamp to a card between the printing and the envelope.

### Unity Render Graph (URP render graph)
**Meaning:** The system through which Unity's modern pipelines declare each pass and the textures it reads and writes, so the engine can merge passes, skip unused ones and manage memory. Older custom passes must be rewritten for it.
**Usage:** "The old blit pass no longer runs in Unity 6, port it to the Render Graph API."
**Related:** frame graph, renderer feature, resource aliasing, URP
**Plain:** A plan listing every drawing step and what it needs, so Unity can do them in the cheapest way.
**Simple:** A chef who reads all the orders first and then uses one pan for three dishes.

### sprite atlas (Unity Sprite Atlas)
**Meaning:** A Unity asset that packs many sprites into shared textures at build time, so they can be drawn together in fewer draw calls. Grouping sprites that appear together avoids loading unused ones.
**Usage:** "Put the inventory icons in one sprite atlas, they're forty separate draw calls now."
**Related:** texture atlas, draw call batching, sprite, memory budget
**Plain:** Many small pictures packed onto one big sheet so that the game draws them faster.
**Simple:** One tray with all the drinks instead of a trip for each glass.

### .meta files (Unity asset GUIDs)
**Meaning:** Small files Unity creates beside every asset, holding its unique ID and import settings. If they are missing from version control or the file is moved outside the editor, references break.
**Usage:** "All the sprites are pink on my machine, somebody forgot to commit the .meta files."
**Related:** GUID, version control, missing reference and null reference, asset import
**Plain:** Little companion files that let Unity remember which asset is which.
**Simple:** Name tags on school coats: lose them and nobody knows whose is whose.

### AssetPostprocessor (Unity import hook)
**Meaning:** A Unity editor class whose callbacks run when assets are imported, used to enforce settings such as texture size, compression or model scale automatically.
**Usage:** "Let an AssetPostprocessor set all UI textures to no mipmaps, nobody does it by hand."
**Related:** asset hooks, asset pipeline, asset validation, .meta files
**Plain:** A script that adjusts new files automatically when they are added to Unity.
**Simple:** A cloakroom attendant who hangs up every coat in the same way.

### missing reference and null reference (Unity NullReferenceException)
**Meaning:** The most common Unity runtime error: code uses an object that was never assigned, or one already destroyed. Unity treats a destroyed object as equal to null, although the C# reference still exists.
**Usage:** "It's a NullReferenceException on line 12; the spawner field is empty in the Inspector."
**Related:** SerializeField, GetComponent, .meta files, null safety
**Plain:** The game tried to use something that isn't there.
**Simple:** Calling a phone number that was never given to anyone.

### PlayerPrefs (Unity simple key-value storage)
**Meaning:** Unity's simple store for small settings such as volume. It is plain and easy for players to edit, so it isn't suitable for save games, currency or anything secret.
**Usage:** "Volume in PlayerPrefs is fine, the player's gold is not."
**Related:** save systems, save tampering, settings menu, serialization
**Plain:** A small notebook where a Unity game keeps simple settings between plays.
**Simple:** A sticky note on the fridge: handy, but anyone can change it.

### Unity batch mode (-batchmode -executeMethod)
**Meaning:** Starting the Unity editor from the command line without its interface to run a static method, tests or builds. It is the base of CI builds, and the log file must be checked because no error window appears.
**Usage:** "Run Unity in batch mode with executeMethod BuildScript.Android and fail on a non-zero exit code."
**Related:** headless build, command-line build tooling, build farm / CI for games, Unity Test Framework
**Plain:** Using Unity without its window, so that a computer can build the game by itself.
**Simple:** Setting the bread machine before bed and finding a loaf in the morning.

### scripting define symbols (Unity)
**Meaning:** Names set per platform or build profile that switch code on or off at compile time through preprocessor checks, often for demo versions, stores or debug tools.
**Usage:** "Wrap the cheat menu in a DEV_TOOLS define so it can't ship."
**Related:** conditional compilation, build configurations, assembly definition, build profiles
**Plain:** Switches that decide which parts of the code are included in a build.
**Simple:** Two menus from one kitchen: the children's version simply leaves out the wine list.

### build profiles (Unity 6)
**Meaning:** Unity 6 assets that store the target platform, scenes, defines and overrides for a build, so demo, release and test versions of one platform can exist side by side.
**Usage:** "Make a separate build profile for the demo with only the first two scenes."
**Related:** scripting define symbols, build configurations, build variants, Unity batch mode
**Plain:** Saved sets of choices for making different versions of the same game.
**Simple:** Saved coffee machine buttons: one for espresso, one for a large latte.

### CoreCLR in Unity (.NET modernisation)
**Meaning:** Unity's move from its Mono runtime to Microsoft's CoreCLR, bringing newer C# and .NET features, a modern garbage collector and quicker code reloads. Unity 6.7 includes an experimental CoreCLR scripting back end for desktop builds.
**Usage:** "Get rid of static state now, it makes the CoreCLR move much easier later."
**Related:** managed code stripping, IL2CPP, domain reload, garbage collection
**Plain:** Unity is replacing the old engine that runs its scripts with a newer, faster one.
**Simple:** Putting a new motor in a car while keeping the same seats and steering wheel.

### Unity Memory Profiler
**Meaning:** A Unity package that takes snapshots of a running game's memory and compares them, showing which textures, meshes and managed objects are held and by what.
**Usage:** "Compare a Memory Profiler snapshot before and after the level; the old boss textures are still loaded."
**Related:** heap snapshots, Unity Profiler, memory leak, memory budget
**Plain:** A tool that shows what is filling up a Unity game's memory.
**Simple:** Emptying a full suitcase onto the bed to see what makes it so heavy.

### Unity Entities (ECS package)
**Meaning:** Unity's entity-component-system package within DOTS, which stores plain data in chunks and processes it in systems. Scenes are authored with GameObjects and baked into entities.
**Usage:** "Only the 20,000 zombies need Entities, leave the menus and the player as GameObjects."
**Related:** DOTS, ECS baking, archetype, Burst compiler
**Plain:** A Unity way of storing huge numbers of simple objects so that they can be updated very quickly.
**Simple:** A spreadsheet with ten thousand rows instead of ten thousand separate notebooks.

### Unity Netcode (Netcode for Entities)
**Meaning:** Unity's server-authoritative multiplayer package with client prediction, interpolation and lag compensation, made for fast competitive games. It was called Netcode for Entities until Unity 6.7.
**Usage:** "For a shooter with prediction take Unity Netcode, for casual co-op Netcode for GameObjects is simpler."
**Related:** Netcode for GameObjects, client prediction, ghost (networked entity), Unity Entities
**Plain:** Unity's tool for fast online games, where a server decides what is true and players still feel no delay.
**Simple:** A referee with the final word, while the players keep running without waiting for each whistle.

### Unity Sentis (Inference Engine)
**Meaning:** Unity's runtime for running trained neural networks inside a game on the player's device, loading models in ONNX format. It followed the older Barracuda package and was called Inference Engine for a few versions.
**Usage:** "Run the handwriting model locally in Sentis so spells work offline."
**Related:** ONNX, reinforcement learning agents in games, on-device inference, neural rendering
**Plain:** A Unity tool that runs small AI models inside the game itself.
**Simple:** A pocket translator that works on a mountain with no signal.

### Odin Inspector
**Meaning:** A paid Unity extension that adds attributes for richer inspectors, such as buttons, tables and validation, and can serialise types Unity doesn't handle, without writing custom editor code.
**Usage:** "Slap an Odin Button attribute on it so design can spawn the wave from the Inspector."
**Related:** custom inspector, PropertyDrawer, SerializeField, editor extensibility
**Plain:** An add-on that makes Unity's settings panels clearer and more useful.
**Simple:** Label printer for a messy drawer: same contents, far easier to use.

### RequireComponent (Unity attribute)
**Meaning:** A C# attribute that makes Unity add the listed components automatically when the script is attached, and stops them from being removed.
**Usage:** "Put RequireComponent for the Rigidbody on it, then nobody can forget."
**Related:** GetComponent, MonoBehaviour, SerializeField, component-based design
**Plain:** A note on a Unity script saying which other parts it can't work without.
**Simple:** A toy box that says "batteries included" because they come along automatically.

### OnValidate (Unity editor callback)
**Meaning:** A MonoBehaviour and ScriptableObject method the editor calls when a value changes in the Inspector or a script loads, used to clamp or check settings. It runs in the editor only.
**Usage:** "Clamp the spawn rate in OnValidate so no one can type a negative number."
**Related:** MonoBehaviour lifecycle, custom inspector, asset validation, ScriptableObject
**Plain:** A check that Unity runs whenever you change a setting in the editor.
**Simple:** A form that corrects the date as soon as you type it wrongly.

### OnDrawGizmos (Unity scene debug drawing)
**Meaning:** A Unity method for drawing lines, spheres and icons in the scene view, so ranges, paths and spawn points are visible while editing.
**Usage:** "Draw the aggro radius in OnDrawGizmosSelected, designers are guessing right now."
**Related:** debug visualizers, gizmo, aggro radius, custom inspector
**Plain:** Helper drawings that only the developers see, such as a circle showing how far an enemy can look.
**Simple:** Pencil lines on a wall before painting.

### Unity 6 (6000 version numbering)
**Meaning:** The Unity generation that dropped year-based names such as 2022.3. Its releases carry numbers like 6000.3, which appear in project files and package requirements.
**Usage:** "The project file says 6000.3, so that's Unity 6.3, install exactly that one."
**Related:** long-term support release, Built-in Render Pipeline, GPU Resident Drawer, CoreCLR in Unity
**Plain:** The current family of Unity versions, with a new way of counting them.
**Simple:** A phone maker switching from years to simple numbers for its models.

### Unity Editor (Unity Hub)
**Meaning:** The Unity Editor is the application where you build scenes, assets and settings and test the game. Unity Hub is the companion launcher that installs editor versions and platform modules and opens projects with the right version.
**Usage:** "Install that editor version through Unity Hub and add the Android module while you're at it."
**Related:** Unity Version and LTS, Play Mode, Project window, build support module
**Plain:** The editor is the workshop where a Unity game is made. The Hub is the front desk that installs it and lists your projects.
**Simple:** A game console's home screen lists your games and starts the right one. The Hub does that for projects and editor versions.

### prefab unpack and apply overrides (Unity)
**Meaning:** A placed prefab instance can differ from its source. Applying overrides writes those changes back to the prefab asset so other instances get them, while unpacking breaks the link and turns the instance into ordinary GameObjects.
**Usage:** "Apply the override to the prefab, don't unpack it, or the other doors won't get the fix."
**Related:** prefab, prefab variant, nested prefab, Inspector window
**Plain:** A prefab is a reusable template for game objects. You can save your changes back into the template or cut one copy loose from it.
**Simple:** You can update the master recipe card with your tweak, or rewrite your own copy that no longer follows the master.

### Inspector window (Unity)
**Meaning:** The Unity panel that shows the selected object's components or asset settings and lets you edit their values. Public and serialized script fields appear there, so designers can tune numbers and assign references without touching code.
**Usage:** "Drag the audio clip into the slot in the Inspector, it's empty right now."
**Related:** component, SerializeField, Hierarchy window, prefab
**Plain:** It is the side panel that lists the settings of whatever you clicked, so you can change them by typing or dragging.
**Simple:** Click a lamp in the room and a card pops up with its color and brightness, ready to adjust.

### Hierarchy window (Unity)
**Meaning:** The list of all GameObjects in the open scenes, shown as a tree of parents and children. You use it to select, rename, group and reparent objects, and children move, rotate and scale along with their parent.
**Usage:** "Put all the spawn points under one empty object so the Hierarchy stays readable."
**Related:** GameObject, Scene view and Game view, parent-child relationship, Inspector window
**Plain:** It is a table of contents for the level, listing every object and which ones belong to others.
**Simple:** Folders inside folders on a computer work the same way: move the outer one and everything inside comes along.

### Project window (Unity Assets folder)
**Meaning:** The view of the files in your Unity project, mainly the Assets folder with scripts, models, textures, scenes and prefabs. Move or rename files here rather than in the file explorer, so their .meta files and references stay intact.
**Usage:** "Don't move textures in Explorer, do it in the Project window or the references break."
**Related:** meta file, asset, AssetDatabase, Library folder
**Plain:** It shows all the ingredients of your game, such as pictures, sounds and code files, in one place.
**Simple:** A labeled toolbox keeps every part. Moving parts with the proper tray keeps their labels attached to them.

### Scene view and Game view (Unity)
**Meaning:** The Scene view is the editing space where you fly around and place objects with gizmos. The Game view shows the picture from the game's cameras, as players will see it, including screen size and UI checks.
**Usage:** "It looks fine in the Scene view, but in the Game view the camera clips through the wall."
**Related:** Play Mode, Gizmos and Handles, Camera.main, aspect ratio
**Plain:** One window is where you build the world, the other is what the player will actually see.
**Simple:** A film crew walks freely around the set, while the screen only shows what the camera points at.

### Play Mode (Unity)
**Meaning:** Running the game inside the Unity Editor with the Play button. Most changes to scene objects made while playing are discarded when you stop, while edits to assets such as ScriptableObjects and materials are usually kept.
**Usage:** "Copy the component values before leaving Play Mode, or your tuning is gone."
**Related:** Scene view and Game view, ScriptableObject, Enter Play Mode Settings, Inspector window
**Plain:** It lets you try the game right in the editing program. Many changes made while testing vanish when you stop.
**Simple:** A rehearsal lets actors move furniture around, and afterward the stage crew puts the set back as it was.

### Console window (Unity)
**Meaning:** The Unity window that lists logs, warnings and errors from scripts and the editor. Double-clicking an entry or its stack trace opens the code line, and compile errors shown here block entering Play Mode.
**Usage:** "Clear the Console, press play and send me the first red error."
**Related:** Debug.Log, stack trace, compile error, development build
**Plain:** It is the message board where the game reports what went wrong and where in the code it happened.
**Simple:** A car dashboard lights up warnings and tells you which part to check.

### Time.deltaTime (Unity Time.fixedDeltaTime)
**Meaning:** Time.deltaTime is the seconds since the last frame, used to make movement independent of frame rate. Time.fixedDeltaTime is the fixed interval between physics steps. Inside FixedUpdate, deltaTime returns the fixed value.
**Usage:** "Multiply the speed by Time.deltaTime, otherwise the player is twice as fast on a 120 hertz screen."
**Related:** delta time, Update, FixedUpdate, Time.unscaledDeltaTime
**Plain:** The game measures how long the last picture took and moves things by that much, so they go equally fast on every computer.
**Simple:** A walker covers the same distance per hour whether they take many short steps or fewer long ones.

### Time.unscaledDeltaTime (Unity unscaled time)
**Meaning:** The frame time that ignores Time.timeScale. Pause menus, UI animations and timers that must keep running while the game is paused or in slow motion use it instead of Time.deltaTime, and there are matching unscaled time values and waits.
**Usage:** "The pause menu animation freezes because it uses deltaTime, switch to unscaledDeltaTime."
**Related:** Time.deltaTime, time scale, pause menu, WaitForSeconds
**Plain:** It is a clock that keeps ticking normally even when the game world is paused or slowed down.
**Simple:** When you pause a movie, the clock on your wall keeps going.

### Transform.position vs localPosition (Unity)
**Meaning:** position is an object's location in world space, while localPosition is measured relative to its parent and matches the values shown in the Inspector for child objects. Mixing them up makes objects jump to odd places.
**Usage:** "Set localPosition to zero so the sword sits exactly in the hand, not at the world origin."
**Related:** Transform component, parent-child relationship, world space, local space
**Plain:** One says where something is in the whole world, the other where it is compared with the object it is attached to.
**Simple:** Your seat number inside a train stays the same while the train's place on the map keeps changing.

### Transform.Translate and Transform.Rotate (Unity)
**Meaning:** Methods that move or turn an object by an amount, in its own local axes by default or in world space if you ask. They change the Transform directly and don't check collisions, so physics objects should be moved through their Rigidbody.
**Usage:** "Don't use Translate for the crate, it teleports through walls. Move the Rigidbody instead."
**Related:** Transform component, Rigidbody, Time.deltaTime, local space
**Plain:** These simple commands shift or spin an object a bit. They don't notice whether something is in the way.
**Simple:** Picking up a toy figure and setting it a step further ignores any wall drawn on the board.

### SetActive (Unity)
**Meaning:** The method that switches a GameObject on or off along with its children. Inactive objects don't render, run Update or take part in physics, and their coroutines stop. OnEnable and OnDisable fire as the state changes.
**Usage:** "Call SetActive false on the enemy and put it back in the pool instead of destroying it."
**Related:** GameObject, OnEnable, object pooling, StopCoroutine
**Plain:** It is an on and off switch for an object. Switched off, it disappears and does nothing until switched on again.
**Simple:** Turning off a fan leaves it in the room, ready to be switched on again.

### FindObjectOfType and FindFirstObjectByType (Unity)
**Meaning:** Calls that search the loaded scenes for a component of a given type. They are slow and hide dependencies, so avoid them every frame. Newer Unity versions deprecate both in favor of FindAnyObjectByType, which skips the ordering work.
**Usage:** "Don't call FindObjectOfType in Update, cache the reference once in Awake or assign it in the Inspector."
**Related:** GetComponent, SerializeField, singleton, TryGetComponent
**Plain:** These commands look through every object to find one of a certain kind. It is handy, but searching again and again wastes time.
**Simple:** Walking through every room to find your keys each time is slow. Hang them on a hook and you know where they are.

### CompareTag (Unity)
**Meaning:** A method that checks whether a GameObject has a given tag. It avoids the temporary string that reading the tag property creates, which saves garbage collection work, and it logs an error if the tag doesn't exist.
**Usage:** "Use CompareTag for Player in the trigger, comparing the tag string allocates every hit."
**Related:** tag, trigger, GC Alloc, LayerMask
**Plain:** It asks an object whether it carries a certain label, without creating extra waste in memory.
**Simple:** A glance at a luggage label answers yes or no, without writing the label down on a new slip first.

### TryGetComponent (Unity)
**Meaning:** A method that looks for a component and returns true or false, with the result in an out parameter. It reads clearly in collision code and avoids the allocation GetComponent can cause in the editor when the component is missing.
**Usage:** "Use TryGetComponent for Damageable and skip the hit if it returns false."
**Related:** component, GetComponent, Unity object null check, interface
**Plain:** It asks an object whether it has a certain ability, and hands it over only if it does.
**Simple:** You knock and ask if anyone here is a doctor. You get a yes with the person, or just a no.

### SendMessage (Unity)
**Meaning:** An old way to call a method by its name string on every script of a GameObject. It is slow and fails easily on typos, since the compiler can't check it. Direct references, interfaces or events are the usual replacements.
**Usage:** "Replace that SendMessage with an interface call, renaming the method silently broke it."
**Related:** interface, UnityEvent, TryGetComponent, event
**Plain:** It shouts an instruction by name at an object and hopes something there answers. A spelling mistake is easy to miss.
**Simple:** Calling a name across a crowded room works only if you pronounce it exactly right and someone by that name is there.

### Invoke and InvokeRepeating (Unity)
**Meaning:** MonoBehaviour methods that call another method after a delay, once or at a steady interval, by name. They follow scaled time and are stopped with CancelInvoke. Coroutines or timers are often preferred for being type-safe and able to pass parameters.
**Usage:** "InvokeRepeating keeps spawning after the boss dies, call CancelInvoke when it's defeated."
**Related:** WaitForSeconds, coroutine, StopCoroutine, Time.deltaTime
**Plain:** These set an alarm that runs a piece of code later, or again and again at regular times.
**Simple:** A kitchen timer can ring once in ten minutes, or a sprinkler can switch on every hour until you turn it off.

### WaitForSeconds (Unity yield instruction)
**Meaning:** An object you yield return inside a coroutine to pause it for a number of seconds of scaled game time, without blocking the game. It resumes on a following frame, and WaitForSecondsRealtime ignores the time scale.
**Usage:** "Yield return new WaitForSeconds two before respawning the enemy."
**Related:** coroutine, Time.unscaledDeltaTime, Invoke, StopCoroutine
**Plain:** It tells one task to take a nap for a few seconds while the rest of the game keeps running.
**Simple:** You put the tea to steep and do the dishes, then come back when the timer is up.

### WaitForEndOfFrame (Unity WaitForFixedUpdate)
**Meaning:** Yield instructions that resume a coroutine at a set point. WaitForEndOfFrame continues after cameras and UI have rendered, handy for screen captures, while WaitForFixedUpdate continues after the next physics step.
**Usage:** "Yield WaitForEndOfFrame before grabbing the screenshot, or the UI isn't drawn yet."
**Related:** coroutine, FixedUpdate, WaitForSeconds, screen capture
**Plain:** These make a task wait for the right moment, such as when the picture is finished or when physics has just moved things.
**Simple:** A photographer waits until everyone is in place before pressing the button.

### StopCoroutine (Unity StopAllCoroutines)
**Meaning:** Methods that end running coroutines on a script. StopCoroutine needs the same Coroutine handle, IEnumerator or name used to start it, and StopAllCoroutines ends all on that script. Deactivating the GameObject also stops them.
**Usage:** "Store the handle from StartCoroutine so you can StopCoroutine the old fade before starting a new one."
**Related:** coroutine, WaitForSeconds, SetActive, Invoke
**Plain:** It cancels a task that was running over time, so it doesn't keep going after you no longer want it.
**Simple:** Switching off the oven timer stops the countdown, but only if you press the button of the right timer.

### SceneManager (Unity LoadScene)
**Meaning:** The Unity class that loads, unloads and switches scenes by name or build index. A normal load replaces the current scene, additive loading keeps both, and the async version allows a loading screen without freezing the game.
**Usage:** "Load the next level with LoadSceneAsync and keep the loading screen scene additive."
**Related:** scene, additive scene loading, loading screen, DontDestroyOnLoad
**Plain:** It is the control that moves the player from one level or menu to another.
**Simple:** A theater crew swaps one stage set for the next, or adds a balcony while the old set stays.

### Input.GetAxis (Unity legacy Input Manager)
**Meaning:** A call in Unity's old input system that returns a value from -1 to 1 for a named axis such as Horizontal, mapped to keys or sticks in project settings. Keyboard values are smoothed, and GetAxisRaw skips the smoothing.
**Usage:** "The character slides after releasing the key because GetAxis smooths it, use GetAxisRaw."
**Related:** Input System, Input.GetKeyDown, dead zone, input action
**Plain:** It asks how far the player is pushing left or right, whether they use keys or a stick.
**Simple:** A steering wheel reports how far you turned it, from full left through straight to full right.

### Input.GetKeyDown (Unity)
**Meaning:** A call from Unity's legacy Input Manager that is true only during the frame a key goes down. Read it in Update, because FixedUpdate can miss the press or see it twice. The newer Input System uses actions instead.
**Usage:** "The jump sometimes doesn't register because GetKeyDown sits in FixedUpdate, read it in Update."
**Related:** Input.GetAxis, Input System, Update, input buffering
**Plain:** It notices the exact moment a key is pressed, not the whole time it is held.
**Simple:** A doorbell rings once when pushed, no matter how long your finger stays on it.

### Camera.main (Unity MainCamera tag)
**Meaning:** A shortcut that returns the enabled camera tagged MainCamera. If no camera has the tag, it returns null and causes errors. Unity now caches the lookup, but storing the reference in code that uses it often is still tidy.
**Usage:** "Camera.main is null in the new scene, someone forgot to tag the camera MainCamera."
**Related:** tag, ScreenPointToRay, Cinemachine, Unity object null check
**Plain:** It is a quick way to ask for the camera the player is looking through. It only works if that camera is labeled correctly.
**Simple:** Asking for the manager works when someone wears the manager badge. With no badge, nobody answers.

### ScreenPointToRay (Unity mouse picking)
**Meaning:** A Camera method that turns a screen position, such as the mouse cursor, into a ray into the 3D world. Passing that ray to a raycast finds which object or ground point the player clicked.
**Usage:** "Use ScreenPointToRay on the camera and raycast against the ground layer to get the move target."
**Related:** Physics.Raycast, Camera.main, LayerMask, unit selection
**Plain:** It draws an invisible line from your eye through the spot you clicked to see what it hits.
**Simple:** Pointing a laser pointer through a window, the dot lands on the first thing behind your aim.

### Physics.Raycast (Unity)
**Meaning:** Unity's function that casts a ray from a point in a direction and reports whether it hit a collider, optionally returning the hit point, normal and object. Layer masks and a maximum distance limit what it checks.
**Usage:** "Pass a max distance and a layer mask to the Physics.Raycast, right now it hits the player itself."
**Related:** raycast, collider, LayerMask, RaycastHit
**Plain:** It checks what lies along an invisible straight line, for things like shooting, sight or ground detection.
**Simple:** Poking a long stick ahead in the dark tells you what you touch first and how far away it is.

### LayerMask (Unity)
**Meaning:** A set of Unity layers stored as bits in one integer, used to tell raycasts, overlap checks and cameras which layers to include. Exposing a LayerMask field lets you pick layers in the Inspector instead of writing bit math.
**Usage:** "Add a ground LayerMask field so the raycast ignores triggers and enemies."
**Related:** layer, Physics.Raycast, culling mask, bit mask
**Plain:** It is a checklist of object groups that a search or a camera should pay attention to.
**Simple:** A filter on an online shop shows only the categories you ticked.

### Physics2D (Unity Rigidbody2D, Collider2D)
**Meaning:** Unity's 2D physics system, separate from the 3D one, with its own Rigidbody2D, Collider2D components, settings and queries. 2D and 3D physics objects don't collide with each other, and callbacks have 2D names such as OnCollisionEnter2D.
**Usage:** "The trigger never fires because one object has a BoxCollider instead of a BoxCollider2D."
**Related:** Rigidbody2D, collider, OnTriggerEnter2D, BoxCollider
**Plain:** It is a physics engine for flat games. It lives in its own world and ignores the 3D one.
**Simple:** A chess set and a marble run are on the same table but don't play by each other's rules.

### BoxCollider and CapsuleCollider (Unity)
**Meaning:** Simple primitive collider components for 3D. A box suits crates and walls, and a capsule, a cylinder with rounded ends, suits characters because it slides over small bumps. Primitives are much cheaper than mesh colliders.
**Usage:** "Give the enemies a CapsuleCollider, the box catches on every stair edge."
**Related:** collider, MeshCollider, Rigidbody, sphere collider
**Plain:** These are invisible simple shapes that tell the game where an object is solid.
**Simple:** It is like putting a person in a padded tube: rough in shape, but easy to check for bumping.

### MeshCollider convex option (Unity)
**Meaning:** A setting that replaces a mesh collider's exact surface with its convex hull, which has a low polygon limit. Non-kinematic Rigidbodies need convex mesh colliders, but holes and hollows get filled, so complex moving shapes often use several primitives.
**Usage:** "Convex filled in the cup, so the ball sits on top instead of inside."
**Related:** convex hull, MeshCollider, Rigidbody, compound collider
**Plain:** Moving objects need a simplified collision shape without dents. Dents and holes get filled in.
**Simple:** Wrapping a chair tightly in stretched film covers the gaps between its legs.

### Is Kinematic (Unity Rigidbody setting)
**Meaning:** A Rigidbody option that makes a body ignore forces and gravity and move only by script or animation. It still pushes dynamic bodies, so it suits moving platforms and doors. Use MovePosition for smooth physics interaction.
**Usage:** "Make the elevator a kinematic Rigidbody and move it with MovePosition in FixedUpdate."
**Related:** Rigidbody, MovePosition, collider, moving platform
**Plain:** The object goes exactly where the code tells it. Bumps and gravity don't move it, but it can still push others.
**Simple:** An escalator carries you along, and you standing on it doesn't change where it goes.

### collision detection mode (Unity Continuous, Discrete)
**Meaning:** A Rigidbody setting for how collisions are checked. Discrete only tests positions at each physics step, so fast objects can tunnel through thin walls. The continuous modes sweep the path between steps at extra CPU cost.
**Usage:** "Set the bullet's collision detection to Continuous Dynamic, it keeps going through the fence."
**Related:** tunneling, FixedUpdate, Rigidbody, Physics.Raycast
**Plain:** It decides how carefully the game checks for bumps. Careful checking stops very fast things from passing through walls.
**Simple:** A camera taking one photo per second can miss a ball crossing a thin net. Filming continuously catches it.

### Mesh Filter and Mesh Renderer (Unity)
**Meaning:** Two components that together show a static 3D model: the Mesh Filter holds the mesh data, and the Mesh Renderer draws it with materials, shadows and lighting settings. Deforming characters use a SkinnedMeshRenderer instead.
**Usage:** "The object has a Mesh Filter but no Mesh Renderer, that's why you can't see it."
**Related:** mesh, material, SkinnedMeshRenderer, draw call
**Plain:** One part holds the 3D shape and the other paints it on screen. You need both to see it.
**Simple:** A cake mold gives the shape and the icing makes it visible and colorful.

### SkinnedMeshRenderer (Unity)
**Meaning:** The component that draws a mesh deformed by bones or blend shapes, used for characters and creatures. Skinning costs CPU or GPU time, and its bounds decide culling, so wrong bounds can make a character vanish at screen edges.
**Usage:** "The arm disappears near the edge of the screen, check the SkinnedMeshRenderer bounds."
**Related:** skinning, rig, blend shape, Animator component
**Plain:** It draws a model that can bend, like a person or animal, by following its internal skeleton.
**Simple:** A hand puppet's cloth stretches and folds as the fingers inside it move.

### SpriteRenderer (Unity)
**Meaning:** The component that draws a 2D sprite in the scene, with settings for color, flipping, material and sorting layer and order. Sorting settings, not only depth position, decide which sprite appears in front.
**Usage:** "Put the player's SpriteRenderer on a higher order in layer than the ground."
**Related:** sprite, sorting layer, sprite atlas, Sprite Editor
**Plain:** It puts a flat picture into the game world and controls which pictures overlap which.
**Simple:** Stickers placed on a page cover each other in the order you arrange them.

### Material.SetFloat and sharedMaterial (Unity)
**Meaning:** SetFloat changes a shader property from code. Doing it through renderer.material first creates a private copy for that renderer, while sharedMaterial edits the asset used by everyone, and in the editor those edits stay after Play Mode.
**Usage:** "Use renderer.material for the flash, sharedMaterial would light up every goblin."
**Related:** material instance leak, ShaderMaterial parameter, MaterialPropertyBlock, Play Mode
**Plain:** These change how a surface looks from code, either for one object or for all that share the same settings.
**Simple:** Repainting the shared office template changes every copy printed from it, while scribbling on your printout changes only yours.

### material instance leak (Unity renderer.material)
**Meaning:** Reading renderer.material clones the material for that renderer the first time. These clones aren't freed automatically, so spawning many objects piles up memory and can break batching. Destroy the clones, share materials or use property blocks.
**Usage:** "Memory climbs with every enemy spawn, it's a material instance leak from renderer.material."
**Related:** Material.SetFloat and sharedMaterial, MaterialPropertyBlock, memory leak, batching
**Plain:** One innocent line of code makes a new copy of a look, and the copies stay around unless removed.
**Simple:** Taking a fresh photocopy every time you glance at a form soon covers your desk in paper.

### pink material (Unity magenta shader error)
**Meaning:** A bright magenta surface means Unity can't use the material's shader, because it is missing, failed to compile or doesn't support the current render pipeline. Upgrading the materials or picking a pipeline-compatible shader usually fixes it.
**Usage:** "The store asset is all pink after switching to URP, run the material converter."
**Related:** shader compile error, URP, render pipeline, shader
**Plain:** Hot pink is the engine's way of saying it doesn't know how to draw this surface.
**Simple:** A missing photo in an album leaves a brightly colored card saying something belongs here.

### Tilemap component (Unity Tile Palette)
**Meaning:** A Unity component that stores tiles on a grid and renders them, edited by painting with the Tile Palette window. Rule tiles, separate layers and a Tilemap Collider make it a fast way to build 2D levels.
**Usage:** "Paint the walls on their own Tilemap so the collider only covers those."
**Related:** tile, sprite atlas, Tilemap Collider 2D, level design
**Plain:** You build a flat level by painting small squares onto a grid, like a mosaic.
**Simple:** Laying floor tiles from a box, you click each one into a slot and soon have a whole room.

### Sprite Editor (Unity slicing)
**Meaning:** A Unity window for cutting a sprite sheet into separate sprites, by grid or automatically, and for setting each sprite's pivot and borders. It applies when the texture's Sprite Mode is Multiple.
**Usage:** "Slice the sheet by cell size in the Sprite Editor and set the pivot to bottom center."
**Related:** sprite sheet, pivot, nine-slice, SpriteRenderer
**Plain:** It lets you cut one big picture full of small drawings into individual pieces.
**Simple:** You cut a sheet of stickers along the lines so each one can be used alone.

### Pixels Per Unit (Unity PPU)
**Meaning:** A sprite import setting for how many texture pixels equal one world unit. Keeping one value across all art keeps sizes and pixel density consistent, and it affects physics scale and camera setup.
**Usage:** "This tileset imported at 100 PPU while the rest is 16, so it looks tiny."
**Related:** sprite, Pixel Perfect Camera, texel density, Tilemap component
**Plain:** It sets how many dots of a picture fill one step of distance in the game world.
**Simple:** On a map, a scale like one centimeter per kilometer tells you how big everything appears.

### Pixel Perfect Camera (Unity)
**Meaning:** A Unity component that renders 2D art at a chosen reference resolution and scales it by whole steps, which keeps pixels even and reduces shimmering or jitter when things move.
**Usage:** "Add the Pixel Perfect Camera so the character stops wobbling while scrolling."
**Related:** Pixels Per Unit, pixel art, sprite, orthographic camera
**Plain:** It makes sure each dot of pixel art is drawn evenly and doesn't flicker as the screen moves.
**Simple:** Enlarging a cross-stitch pattern by exact doubles keeps every square the same size.

### Animator component (Unity)
**Meaning:** The component that plays and blends animation states on a GameObject using an Animator Controller and an Avatar. Code drives it through parameters, and it can apply root motion and run in different update modes.
**Usage:** "The Animator component has no controller assigned, so the character just stands in the T-pose."
**Related:** Animator Controller, animation clip, SetTrigger and SetBool, root motion
**Plain:** It is the part of a character that decides which movement to play, such as idle, walk or jump.
**Simple:** A music box with several tunes switches from one to the next when you turn a knob.

### SetTrigger and SetBool (Unity animator parameters)
**Meaning:** Animator methods that set parameters which state transitions check. A bool stays until changed and suits ongoing states, while a trigger is consumed by a transition and suits one-off actions. An unused trigger stays set and may fire late.
**Usage:** "Reset the attack trigger when the character gets stunned, or it swings afterwards."
**Related:** Animator component, state machine, StringToHash, transition
**Plain:** These are messages from code to the animation system, saying what the character is doing so it can play the right movement.
**Simple:** A light switch stays on until flipped back, while a doorbell press is one ding that gets used up.

### StringToHash (Unity animator hash)
**Meaning:** A call that turns an animator parameter or state name into an integer ID. Passing the ID to SetBool, Play and similar calls skips repeated string processing, and caching it in a static field avoids typos scattered through code.
**Usage:** "Cache Animator.StringToHash for Speed once and use the int in Update."
**Related:** SetTrigger and SetBool, Animator component, hashing, caching
**Plain:** It swaps a word for a number that the computer can compare faster.
**Simple:** A coat check gives you a numbered ticket, which is quicker to look up than describing your coat each time.

### Animation window (Unity)
**Meaning:** The Unity editor window for creating and editing animation clips by keyframing properties on an object and its children, such as position, color or component values, on a timeline with curves.
**Usage:** "Open the Animation window and keyframe the door rotation from closed to open."
**Related:** keyframe, animation clip, animation event, Timeline
**Plain:** You set how an object looks at certain moments, and Unity fills in the movement in between.
**Simple:** A flipbook artist draws the key poses, and the pages in between complete the motion.

### animation event (Unity)
**Meaning:** A marker on a Unity animation clip that calls a method on the object's scripts at that moment, such as for footstep sounds or attack hit frames. Renaming the method breaks it, and events can be missed when a transition cuts the clip short.
**Usage:** "Add an animation event on the frame where the foot lands and play the step sound."
**Related:** animation clip, Animator component, footstep audio, hitbox
**Plain:** It is a flag placed in an animation that says do something right now, like play a sound.
**Simple:** A music score marks the exact beat where the cymbal player must strike.

### Animator Override Controller (Unity)
**Meaning:** An asset that reuses an existing Animator Controller's states and transitions but swaps the animation clips. It lets several characters or weapons share one state machine while looking different, without copying the graph.
**Usage:** "Make an Override Controller for the axe, only the attack clips change."
**Related:** Animator component, Animator Controller, animation clip, retargeting
**Plain:** It uses the same movement rules but plays a different set of animations.
**Simple:** The same dance routine is performed by two groups in different costumes and styles.

### StateMachineBehaviour (Unity)
**Meaning:** A script you attach to a state or sub-state machine in an Animator Controller. It gets callbacks such as OnStateEnter, OnStateUpdate and OnStateExit, useful for resetting triggers or toggling hitboxes with the animation.
**Usage:** "A StateMachineBehaviour turns off the sword hitbox when the attack state exits."
**Related:** Animator component, state machine, animation event, SetTrigger and SetBool
**Plain:** It is code that runs when a character's animation starts, continues or ends a certain action.
**Simple:** A note on a door reads lights on when you enter the room and off when you leave.

### OnAnimatorMove and OnAnimatorIK (Unity)
**Meaning:** MonoBehaviour callbacks for the Animator. OnAnimatorMove lets a script take over applying root motion, and OnAnimatorIK is where inverse kinematics targets for hands, feet or gaze are set, when the layer has IK Pass enabled.
**Usage:** "Feet aren't snapping to stairs because IK Pass is off, so OnAnimatorIK never runs."
**Related:** root motion, inverse kinematics, Animator component, foot placement
**Plain:** These let code step in and adjust how an animated character moves or places its hands and feet.
**Simple:** A choreographer nudges a dancer's hand onto the handrail while the rest of the routine plays.

### Event System (Unity UI EventSystem)
**Meaning:** The Unity object that routes pointer, keyboard and gamepad input to UI elements and tracks which one is selected. Without an EventSystem in the scene, buttons don't respond, and it needs an input module matching the input system used.
**Usage:** "Buttons are dead in this scene because there's no EventSystem."
**Related:** Canvas, RectTransform, UI navigation, raycast target
**Plain:** It is the traffic officer that passes your clicks and button presses to the right menu item.
**Simple:** A receptionist takes each visitor to the person they came to see.

### RectTransform (Unity UI)
**Meaning:** The Transform used by Unity UI elements, defined by anchors, a pivot, a size and an offset relative to its parent rectangle. Layout behaves differently depending on whether anchors are a single point or stretched.
**Usage:** "Set the RectTransform anchors to the bottom right so the ammo counter stays there on wide screens."
**Related:** anchor presets, Canvas, Layout Group, pivot
**Plain:** It describes where a menu piece sits and how big it is inside its parent box.
**Simple:** A picture frame pinned to a corner of a wall stays in that corner when the wall gets wider.

### anchor presets (Unity UI anchors)
**Meaning:** Quick settings in the RectTransform inspector that anchor an element to a corner, edge or center, or stretch it across its parent. Anchors decide how UI moves and resizes on different screen shapes.
**Usage:** "Use the stretch preset on the background and the top left one on the health bar."
**Related:** RectTransform, Canvas Scaler, safe area, aspect ratio
**Plain:** Anchors pin parts of the screen layout to edges so they stay put on phones and wide monitors alike.
**Simple:** A sticky note placed in a corner stays in the corner on a small or a big whiteboard.

### Layout Group (Unity horizontal, vertical, grid)
**Meaning:** Components that arrange child UI elements in a row, column or grid, handling spacing and padding. They recalculate when content changes, and nesting many of them with size fitters can cost performance.
**Usage:** "Put a Vertical Layout Group on the inventory list so new items stack automatically."
**Related:** RectTransform, Content Size Fitter, ScrollRect, canvas rebuild
**Plain:** They line up menu pieces neatly for you, without placing each one by hand.
**Simple:** Books on a shelf slide together and line up when you add or remove one.

### Canvas Group (Unity)
**Meaning:** A component that controls a UI element and all its children together: overall transparency, whether they can be clicked and whether they block raycasts. It is handy for fading menus and disabling whole panels.
**Usage:** "Fade the Canvas Group alpha and turn off blocksRaycasts while the panel is hidden."
**Related:** Canvas, Event System, raycast target, tween
**Plain:** It is one master control for a whole group of menu items, such as fading them all out at once.
**Simple:** One dimmer switch lowers all the lamps in a room together.

### ScrollRect (Unity Scroll View)
**Meaning:** The component behind Unity's Scroll View that lets a large content area move inside a smaller masked viewport. Every child still exists, so very long lists get slow unless items are recycled.
**Usage:** "With two thousand entries the Scroll View crawls, only create the visible rows and reuse them."
**Related:** Layout Group, object pooling, mask, canvas rebuild
**Plain:** It is a window you can scroll through when a list is too long to fit on screen.
**Simple:** Looking at a long scroll of paper through a picture frame, you only see part of it while you move it.

### canvas rebuild (Unity UI batching cost)
**Meaning:** The work Unity does when any element on a canvas changes: it regenerates the canvas mesh and batches. A single animated timer on a busy canvas can cause costly updates every frame, so split static and dynamic UI.
**Usage:** "Move the timer to its own canvas, its updates force a rebuild of the whole HUD."
**Related:** Canvas, batching, draw call, HUD
**Plain:** Changing one small thing in the menu can make the game redo a whole screen layer's drawing work.
**Simple:** If one word on a printed poster changes, you print the whole poster again. Use a small separate sticker for the changing part.

### AudioSource and AudioClip (Unity)
**Meaning:** An AudioClip is the sound asset, and an AudioSource is the component that plays it with volume, pitch, looping and 3D distance settings. PlayOneShot lets one source overlap short effects.
**Usage:** "Play the gunshot with PlayOneShot so rapid shots don't cut each other off."
**Related:** Audio Mixer, audio listener, spatial audio, sound effect
**Plain:** One is the recorded sound, the other is the speaker in the game world that plays it.
**Simple:** A song file is like a record, and the record player is the thing that actually makes it heard.

### Audio Mixer (Unity)
**Meaning:** A Unity asset with groups such as music, effects and voice that audio sources route into. Each group has volume and effects, and snapshots blend settings, for example to muffle sound while paused or underwater.
**Usage:** "Expose the music group volume on the Audio Mixer and hook it to the settings slider."
**Related:** AudioSource and AudioClip, ducking, audio snapshot, reverb
**Plain:** It is a control desk for game sound, letting you turn music, effects and voices up or down separately.
**Simple:** A band's sound engineer has separate sliders for the drums, the guitar and the singer.

### JsonUtility (Unity JSON)
**Meaning:** Unity's built-in class that converts objects to JSON and back using Unity's serializer. It is fast but limited: no dictionaries and no top-level arrays, so people wrap lists in a class or use a fuller JSON library.
**Usage:** "JsonUtility skips the dictionary, convert it to a list of pairs before saving."
**Related:** serialization, persistentDataPath, save system, ISerializationCallbackReceiver
**Plain:** JSON is a plain text format for data. This tool turns game data into that text and reads it back.
**Simple:** Writing your game progress on a form with labeled boxes lets you fill the same boxes back in later.

### persistentDataPath (Unity)
**Meaning:** A Unity property giving a writable folder meant for data that should survive app updates, such as saves and settings. The exact location differs per platform, so build paths from it instead of hardcoding.
**Usage:** "Write the save file under Application.persistentDataPath, the install folder is read-only on phones."
**Related:** save system, StreamingAssets, JsonUtility, PlayerPrefs
**Plain:** It is the safe drawer on each device where the game may keep its save files.
**Simple:** Every hotel room has a safe in a different spot, but asking for the room safe always gets you there.

### StreamingAssets (Unity)
**Meaning:** A special Assets folder whose files are copied into the build unchanged, reachable through Application.streamingAssetsPath. On Android and Web builds the files can't be read with normal file calls, so use UnityWebRequest.
**Usage:** "The config loads fine in the editor but not on Android because StreamingAssets needs UnityWebRequest there."
**Related:** persistentDataPath, Resources folder, Addressables, UnityWebRequest
**Plain:** It is a folder for files the game should ship exactly as they are, such as videos or settings files.
**Simple:** You pack a letter into a parcel unopened, and it arrives just as you wrote it.

### AssetDatabase (Unity editor API)
**Meaning:** The editor-only Unity API for finding, loading, creating, moving and refreshing assets from scripts. It doesn't exist in player builds, so code using it belongs in an Editor folder or behind editor checks.
**Usage:** "The build fails because AssetDatabase is referenced in runtime code."
**Related:** Project window, MenuItem attribute, editor script, meta file
**Plain:** It lets tools built inside the editor work with your project's files. The finished game can't use it.
**Simple:** A librarian's catalog tool helps organize books in the library, but readers don't take it home.

### EditorPrefs (Unity)
**Meaning:** A Unity editor API that saves small settings such as tool options or last used folders on the developer's machine. They aren't shared through version control, and player builds can't use them.
**Usage:** "Store the tool's last export folder in EditorPrefs, not in the project."
**Related:** PlayerPrefs, ScriptableObject, editor script, version control
**Plain:** It remembers your personal choices for editor tools on your own computer.
**Simple:** Your own chair height setting stays at your desk and doesn't follow your coworkers to theirs.

### MenuItem attribute (Unity)
**Meaning:** An attribute on a static editor method that adds a command to Unity's menus, optionally with a keyboard shortcut and a check for when it is enabled. Teams use it to run project tools quickly.
**Usage:** "Add a MenuItem under Tools that rebuilds all the level data."
**Related:** editor script, AssetDatabase, CreateAssetMenu, custom editor window
**Plain:** It adds your own button to the editor's top menu that runs your code when clicked.
**Simple:** You add a shortcut button on a coffee machine for your usual drink.

### CreateAssetMenu (Unity attribute)
**Meaning:** An attribute on a ScriptableObject class that adds an entry to the Create menu, so designers can make new data assets from it without writing code.
**Usage:** "Add CreateAssetMenu to the item data class so design can make new weapons themselves."
**Related:** ScriptableObject, MenuItem attribute, data-driven design, Project window
**Plain:** It gives the menu a new option to create a blank data card of your own type.
**Simple:** Adding a new blank form to the office printer menu lets anyone print one and fill it in.

### ExecuteAlways (Unity ExecuteInEditMode)
**Meaning:** Attributes that make a MonoBehaviour's callbacks run in the editor outside Play Mode. ExecuteAlways also handles prefab editing and is preferred over ExecuteInEditMode. Check Application.isPlaying so editor runs don't change saved data by accident.
**Usage:** "Put ExecuteAlways on the rope script so you see it curve while placing it."
**Related:** Play Mode, MonoBehaviour, editor script, OnValidate
**Plain:** It lets a piece of game code work while you are still building the level, not only when playing.
**Simple:** A doorbell you can test while the house is still under construction.

### Gizmos and Handles (Unity)
**Meaning:** Two Unity drawing classes for the Scene view. Gizmos only show simple shapes, drawn from a script on the object. Handles are used in editor code and can be interactive, such as arrows, discs or points you drag to change a value.
**Usage:** "Draw the aggro radius with a gizmo and add a handle so it can be dragged."
**Related:** Scene view and Game view, custom editor, debug drawing, OnValidate
**Plain:** These are helper lines and grab points only the developer sees, to show and adjust invisible things.
**Simple:** Chalk marks on a stage only show a position. A rope with a grip lets the crew pull the curtain to where they want it. The audience sees neither.

### SerializedObject and SerializedProperty (Unity)
**Meaning:** The editor classes for reading and changing serialized fields of objects in custom inspectors. Changes made through them get undo support, mark the asset dirty and show prefab overrides, unlike writing fields directly.
**Usage:** "Use SerializedProperty in the custom inspector so undo works."
**Related:** custom editor, Inspector window, serialization, prefab unpack and apply overrides
**Plain:** They are the proper way for editor tools to change data, so mistakes can be undone.
**Simple:** Editing a document with tracked changes lets you step back, while scribbling over the paper doesn't.

### SerializeReference (Unity)
**Meaning:** A Unity attribute that stores a field by reference instead of copying its value, which allows interfaces, subclasses and shared objects to be saved. Renaming classes can lose data unless you mark the old name.
**Usage:** "Use SerializeReference for the ability list so each entry can be a different subclass."
**Related:** SerializeField, serialization, polymorphism, ScriptableObject
**Plain:** It lets one saved list hold different kinds of things and remember which kind each one is.
**Simple:** A toolbox slot labeled tool can hold a hammer or a saw, and remembers which one you put in.

### ISerializationCallbackReceiver (Unity)
**Meaning:** A Unity interface with OnBeforeSerialize and OnAfterDeserialize methods, used to convert data Unity can't save, such as dictionaries, into lists and back. The callbacks can run off the main thread and often in the editor.
**Usage:** "Implement ISerializationCallbackReceiver to store the dictionary as two lists."
**Related:** serialization, JsonUtility, SerializeReference, dictionary
**Plain:** It lets your code repack data just before saving and unpack it right after loading.
**Simple:** You fold a tent flat before storing it and set it up again when you take it out.

### HideInInspector and Range (Unity field attributes)
**Meaning:** Attributes that change how fields show in the Inspector. HideInInspector hides a field while still serializing it, and Range turns a number into a slider with limits. The limits only apply to editing there, not to code.
**Usage:** "Add a Range from zero to one on the volume field so nobody types 50."
**Related:** SerializeField, Inspector window, Header attribute, OnValidate
**Plain:** These small tags tidy the settings panel by hiding things or turning numbers into sliders.
**Simple:** A stove knob only turns between its marks, but a recipe could still ask for something outside them.

### IL2CPP (Unity scripting backend)
**Meaning:** Unity's ahead-of-time backend that converts compiled C# into C++ and then native code. It is required on iOS and some other platforms, usually runs faster than Mono, builds slower and may strip unused code accidentally.
**Usage:** "It works in the editor but crashes in the IL2CPP build, check code stripping and reflection."
**Related:** Mono backend, code stripping, AOT compilation, player settings
**Plain:** It translates your code into the device's own language before the game ships. Building takes longer but the game usually runs faster.
**Simple:** Translating a whole book ahead of time is slower to prepare, but readers don't wait for an interpreter.

### Mono backend (Unity)
**Meaning:** Unity's scripting backend that runs C# with just-in-time compilation, used by the editor and some player builds. Builds are quicker than with IL2CPP and easier to iterate on, but performance and platform support are more limited.
**Usage:** "Use Mono for the desktop test builds, IL2CPP takes twice as long."
**Related:** IL2CPP, just-in-time compilation, player settings, development build
**Plain:** It translates code while the game runs, which makes creating test versions quicker.
**Simple:** An interpreter translating sentence by sentence starts right away, though it is slower than a ready-made translation.

### player settings (Unity)
**Meaning:** The Unity project settings for the built application: company and product name, icons, version, package identifier, orientation, scripting backend, API level and other platform options.
**Usage:** "Bump the version number in Player Settings before uploading the build to the store."
**Related:** build profile, IL2CPP, development build, app icon
**Plain:** It is the ID card of your game: name, icon, version and how it behaves on each device.
**Simple:** Before a book is printed, someone sets the title, cover and edition number.

### development build (Unity autoconnect profiler)
**Meaning:** A Unity build option that enables profiling, script debugging and full logs on the target device. Autoconnect Profiler links it to the editor at start. It runs slower than release builds, so don't ship it or judge performance only from it.
**Usage:** "Make a development build with autoconnect profiler and record the stutter on the phone."
**Related:** Profiler, release build, player settings, Profile Analyzer
**Plain:** It is a test version of the game with diagnostic tools switched on.
**Simple:** A car fitted with test sensors shows what happens on the road, though it isn't the car you sell.

### Unity Web build (Unity WebGL export)
**Meaning:** Building a Unity game to run in a browser, using WebAssembly and WebGL or WebGPU. Threading support, file access and networking are restricted by the browser, so keep download size small and test memory use early.
**Usage:** "The web build can't open raw sockets, use WebSockets for multiplayer."
**Related:** WebAssembly, WebGL, StreamingAssets, build size
**Plain:** It turns a Unity game into something you can play on a web page without installing it.
**Simple:** A board game made into a pocket travel version: same game, but less room and fewer extras.

### Enter Play Mode Settings static reset (RuntimeInitializeOnLoadMethod)
**Meaning:** With domain reload disabled for faster Play Mode entry, static fields and event subscriptions keep their values between runs. A method marked RuntimeInitializeOnLoadMethod with SubsystemRegistration can reset them at each start.
**Usage:** "The score carries over to the next play session, reset the static field on load."
**Related:** domain reload, Play Mode, static variable, event subscription
**Plain:** Some shortcuts for faster testing leave old values lying around, so you clear them at the start.
**Simple:** A scoreboard that isn't wiped between games starts the next match with yesterday's points.

### Library folder (Unity import cache)
**Meaning:** A generated folder holding Unity's imported asset data, caches and compiled results. Deleting it forces a full reimport, a common fix for odd editor errors, and it should never be committed to version control.
**Usage:** "Close Unity, delete the Library folder and let it reimport, the shader errors might be stale."
**Related:** .gitignore, asset import, meta file, Project window
**Plain:** It is Unity's scratch space, built from your files. It can be thrown away and built again.
**Simple:** You can throw out a cooked meal and make it again, as long as you still have the ingredients and the recipe. It just takes time.

### Scene not in Build Settings (Unity error)
**Meaning:** A load fails because the scene isn't in the build's scene list, even if it opens fine in the editor. Add it to the list in Build Profiles or Build Settings, or load it through Addressables.
**Usage:** "LoadScene fails in the build, the new level was never added to the scene list."
**Related:** SceneManager, build profile, Addressables, scene
**Plain:** The game can only load levels that were packed into it. A forgotten one can't be found.
**Simple:** A concert can't play a song that was left off the setlist and never rehearsed.

### Can't add script (Unity class name mismatch)
**Meaning:** Unity refuses to attach a script when the project has compile errors, the class doesn't derive from MonoBehaviour or no matching class is found in the file. Older versions require the file and class names to match, and newer ones still need it when a file holds several classes.
**Usage:** "You renamed the file but not the class, that's why Unity can't add the script."
**Related:** MonoBehaviour, compile error, Console window, component
**Plain:** The engine won't attach code to an object if the code is broken or it can't tell which part of the file to use.
**Simple:** A parcel whose label names nobody in the building goes back, even if the contents are fine.

### Unity object null check (fake null)
**Meaning:** Unity overloads equality so a destroyed object compares equal to null while its C# wrapper still exists. Operators such as ?. and ?? skip that check, so use explicit comparisons with Unity objects.
**Usage:** "Don't use the question mark dot on the destroyed enemy, fake null slips through and throws."
**Related:** Destroy, MonoBehaviour, null reference exception, TryGetComponent
**Plain:** A deleted object pretends to be empty when asked the usual way, but some shortcuts see through the pretense and cause errors.
**Simple:** A closed shop still has its sign up. Reading the sign isn't the same as checking if anyone is inside.

### GC Alloc (Unity profiler column)
**Meaning:** The Profiler column showing how many bytes of managed memory code allocated during a frame. Steady allocations fill the managed heap and trigger garbage collection that causes hitches, so hot loops aim for zero.
**Usage:** "That LINQ query shows up in GC Alloc every frame, rewrite it as a plain loop."
**Related:** garbage collection, object pooling, Profiler, memory allocation
**Plain:** It counts how much temporary memory your code creates, which later has to be cleaned up.
**Simple:** Each paper cup you use adds to the pile, and someday everyone stops to take out the trash.

### Profile Analyzer (Unity)
**Meaning:** A Unity package that summarizes many frames of profiler data and compares two captures side by side, showing median and worst times per marker. It helps confirm whether a change really made things faster.
**Usage:** "Capture before and after, then compare them in Profile Analyzer."
**Related:** Profiler, ProfilerMarker, frame time, benchmark
**Plain:** It adds up many measurements so you can see if your fix actually helped.
**Simple:** Instead of timing one lap, you time a hundred and compare the usual result before and after new shoes.

### ProfilerMarker (Unity)
**Meaning:** A Unity struct that names a section of your own code so it shows up as its own entry in the Profiler. It has little overhead and works in development builds, including inside jobs.
**Usage:** "Wrap the pathfinding in a ProfilerMarker so we can see what it costs."
**Related:** Profiler, Profile Analyzer, development build, job system
**Plain:** It is a label you put on part of your code so the speed report lists it separately.
**Simple:** Putting a stopwatch around one step of a recipe shows how long that step takes.

### ObjectPool class (Unity ObjectPool)
**Meaning:** Unity's generic pool in UnityEngine.Pool. You give it callbacks for creating, getting, releasing and destroying items, then reuse them instead of instantiating and destroying. Releasing an item twice is a common bug.
**Usage:** "Use ObjectPool for the bullets and reset velocity in the on get callback."
**Related:** object pooling, Instantiate, garbage collection, GC Alloc
**Plain:** It keeps used items in a box to hand out again rather than making new ones each time.
**Simple:** A bowling alley hands out the same shoes again after cleaning them instead of buying new pairs.

### Graphics.DrawMeshInstanced (Unity RenderMeshInstanced)
**Meaning:** Calls that draw many copies of one mesh from code without GameObjects, using instancing. RenderMeshInstanced is the newer form. The shader must support instancing, and culling and positions are your job.
**Usage:** "Ten thousand rocks as GameObjects is too much, draw them with RenderMeshInstanced."
**Related:** GPU instancing, draw call, ComputeBuffer, ECS
**Plain:** It tells the graphics card to stamp the same shape many times at once instead of handling each as a separate object.
**Simple:** One rubber stamp used a hundred times is faster than drawing a hundred separate stars.

### ComputeBuffer and GraphicsBuffer (Unity)
**Meaning:** Unity classes for blocks of GPU memory that compute shaders and shaders read or write, such as particle data or instance positions. GraphicsBuffer is the more general type. Release them yourself, or memory leaks.
**Usage:** "Release the ComputeBuffer in OnDisable, the console warns about a leak."
**Related:** compute shader, ComputeShader.Dispatch, structured buffer, memory leak
**Plain:** It is a shared shelf of data in the graphics card's memory that you fill and later clean up.
**Simple:** You rent a storage unit, put boxes in, and have to return the key when done.

### ComputeShader.Dispatch (Unity)
**Meaning:** The call that runs a compute shader kernel with a given number of thread groups in X, Y and Z. Total threads equal groups times the numthreads size in the shader, so round groups up to cover all elements.
**Usage:** "With numthreads 64, add 63 to the count, then divide by 64 to get the groups."
**Related:** compute shader, ComputeBuffer and GraphicsBuffer, thread group, AsyncGPUReadback
**Plain:** It tells the graphics card to start a calculation job, split into many small teams of workers.
**Simple:** To move 130 chairs with teams of 64, you call three teams, and the last one has little to do.

### AsyncGPUReadback (Unity)
**Meaning:** A Unity API that copies data from GPU memory back to the CPU without stalling the frame. The result arrives a few frames later through a callback, so code must handle the delay.
**Usage:** "Replace the GetData call with AsyncGPUReadback, it's causing a hitch."
**Related:** ComputeShader.Dispatch, frame latency, ComputeBuffer, pipeline stall
**Plain:** It fetches results from the graphics card without making the game wait for them.
**Simple:** You order food and get a buzzer, then sit down and collect it when it buzzes.

### Volume component (Unity post-processing Volume)
**Meaning:** The component in URP and HDRP that applies a profile of settings such as bloom, color grading or fog, either globally or inside a collider area. Priority and blend distance decide how overlapping volumes mix.
**Usage:** "Add a local Volume in the cave with darker exposure and blend it in at the entrance."
**Related:** post-processing, URP, bloom, Universal Renderer asset
**Plain:** It sets the mood of an area, such as glow or color tint, that fades in when the camera enters.
**Simple:** Walking into a candle-lit room changes how everything looks, and the change fades in at the door.

### URP Asset and Universal Renderer
**Meaning:** Two linked but separate settings assets of the Universal Render Pipeline. The URP Asset holds quality options such as shadows, anti-aliasing and render scale, and it points to one or more Universal Renderer assets, which set the rendering path and renderer features.
**Usage:** "The mobile quality level points to a different URP Asset, that's why shadows vanish on phones."
**Related:** URP, renderer feature, quality settings, render pipeline
**Plain:** These are settings files that decide how good the graphics look and how much work they take.
**Simple:** One card lists the photo quality settings, another says which extra filters to apply.

### Light Probe Group (Unity)
**Meaning:** A component that places points where baked indirect light is sampled. Moving objects blend between nearby probes so they match the baked environment. Place probes where lighting changes, such as doorways and shadow edges.
**Usage:** "The character stays bright in the dark hallway, add probes there to the Light Probe Group."
**Related:** light probe, lightmapping, global illumination, reflection probe
**Plain:** It scatters sensors in the level that remember how light looks, so moving characters blend in.
**Simple:** Thermometers around a house tell you how warm it is at any spot between them.

### LOD Group (Unity)
**Meaning:** A component listing meshes of decreasing detail and the screen size at which Unity switches to each, up to culling the object completely. Crossfading reduces visible popping.
**Usage:** "Set up the LOD Group so the barrel is culled at tiny screen sizes."
**Related:** level of detail, popping, occlusion culling, mesh simplification
**Plain:** It swaps in a simpler model when an object is far away and appears small.
**Simple:** A friend waving far off is just a shape, and you only see their freckles up close.

### Occlusion Culling window (Unity baked occlusion)
**Meaning:** The window where you bake data about which static objects hide others, so the camera skips drawing hidden ones. It helps indoor and dense scenes, costs memory and needs rebaking after geometry changes.
**Usage:** "Rebake occlusion after moving the walls, objects are popping out of view."
**Related:** occlusion culling, frustum culling, static object, draw call
**Plain:** The editor works out in advance what walls hide, so the game doesn't waste time drawing it.
**Simple:** You don't paint the back of the furniture that no visitor can see.

### Terrain component (Unity Terrain)
**Meaning:** Unity's built-in system for large landscapes, based on a heightmap with brushes to sculpt, paint texture layers and place trees and grass. It splits into patches with its own level of detail.
**Usage:** "Paint the path with a second terrain layer instead of adding meshes."
**Related:** heightmap, terrain layer, foliage, LOD Group
**Plain:** It is a tool for making the ground of a world, with hills, textures and plants.
**Simple:** Shaping a sandbox with your hands and then sticking in little trees.

### NavMesh Surface (Unity AI Navigation)
**Meaning:** A component from Unity's AI Navigation package that bakes a navigation mesh from scene geometry for a given agent type, and can rebuild at runtime for changing levels. NavMesh Agents then path across it.
**Usage:** "The guards walk into the new wall, rebake the NavMesh Surface."
**Related:** navigation mesh, NavMesh Agent, pathfinding, NavMesh obstacle
**Plain:** It marks where characters can walk, so computer-controlled ones can find their way.
**Simple:** Painting a footpath on the floor shows a robot where it may go and where the walls are.

### Splines package (Unity)
**Meaning:** A Unity package for editing smooth curves in the Scene view, with APIs to sample position and direction along them. It is used for roads, fences, camera paths and moving objects along routes.
**Usage:** "Draw the track with a spline and scatter the fence posts along it."
**Related:** spline, Bezier curve, Cinemachine, procedural mesh
**Plain:** You draw a bendy line, and things can be built or moved along it.
**Simple:** A toy train follows its track, turning smoothly through every bend.

### Unity Localization package
**Meaning:** Unity's official package for translating games: string tables, asset tables for images and audio, locale selection, plural handling through smart strings and import or export for translators.
**Usage:** "Put the menu text into a string table with the Localization package instead of hardcoding it."
**Related:** localization, string table, Addressables, locale
**Plain:** It helps show the game's words, pictures and sounds in the player's language.
**Simple:** A museum audio guide keeps the same tour but plays the recording in the language you chose.

### Entity baking (Unity SubScene)
**Meaning:** The conversion of GameObjects in a SubScene into entity data at edit time, done by Baker classes you write or that come with packages. The baked result loads fast and runs in the ECS world instead of as GameObjects.
**Usage:** "The component is missing at runtime, you forgot to write a Baker for it in the SubScene."
**Related:** ECS, ISystem and IComponentData, archetype chunk, SubScene
**Plain:** It turns the objects you design into a compact data form that the game can handle in huge numbers.
**Simple:** A handwritten recipe full of notes is turned into a short numbered card. The busy kitchen uses only the card, because it is quicker to read.

### ISystem and IComponentData (Unity Entities)
**Meaning:** The core types of Unity's ECS. IComponentData structs hold data on entities, and ISystem structs run the logic over matching entities, usually compatible with the Burst compiler. SystemBase is the managed alternative.
**Usage:** "Make Velocity an IComponentData and move entities in an ISystem."
**Related:** ECS, EntityQuery, Burst compiler, job system
**Plain:** One kind of piece stores facts about things, the other acts on all of them. Keeping them apart helps run very many at once.
**Simple:** A list holds each runner's speed, and one coach walks down the list and moves every runner.

### Entity Command Buffer (Unity ECB)
**Meaning:** A record of structural changes, such as creating, destroying or adding components to entities, that are played back later on the main thread. It avoids forcing running jobs to finish in the middle of a frame.
**Usage:** "Don't destroy entities inside the job, record it into an Entity Command Buffer."
**Related:** ECS, job system, sync point, archetype chunk
**Plain:** Instead of changing the crowd while counting it, you write down the changes and apply them afterwards.
**Simple:** A teacher notes who is leaving during roll call and updates the class list when it's done.

### EntityQuery (Unity Entities)
**Meaning:** A description of which entities a system wants, by components they have, lack or can read or write. Unity matches it against archetypes, so iteration touches only the relevant memory.
**Usage:** "The system runs on nothing because the query asks for a tag no entity has."
**Related:** ISystem and IComponentData, archetype chunk, ECS, SystemAPI
**Plain:** It is a search request: give me everything that has these traits and doesn't have those.
**Simple:** A librarian pulls every book that is a mystery and not checked out.

### archetype chunk (Unity ECS memory)
**Meaning:** A 16 KB block of memory storing entities that share exactly the same set of components, with each component type packed in its own array. Adding or removing a component moves the entity to another chunk.
**Usage:** "Toggling that tag every frame moves entities between chunks, use an enableable component."
**Related:** ECS, data-oriented design, cache locality, Entity Command Buffer
**Plain:** Entities with the same parts are stored together in small packed boxes, so the computer can read them quickly.
**Simple:** A drawer holds only socks of one kind, so grabbing a handful takes no sorting.

### Unity Cloud Build (Unity Build Automation)
**Meaning:** Unity's hosted service that pulls a project from version control and builds it on remote machines for chosen platforms. It was renamed to Unity Build Automation.
**Usage:** "Let Build Automation make the iOS build overnight so nobody ties up their Mac."
**Related:** continuous integration, version control, build profile, IL2CPP
**Plain:** Computers in the cloud turn your project into a playable file for you, without using your own machine.
**Simple:** You send your photos to a print shop instead of running your own printer all night.

### Cinemachine impulse (Unity camera shake)
**Meaning:** Cinemachine's signal system for camera shake: a source emits an impulse with a shape and strength from a point, and cameras with an impulse listener react, weaker the farther away they are.
**Usage:** "Fire an impulse from the explosion instead of shaking the camera transform by hand."
**Related:** Cinemachine, screen shake, camera, juice
**Plain:** An event such as an explosion sends a shake that nearby cameras feel.
**Simple:** A heavy door slamming rattles the pictures near it more than those at the far end of the hall.

### Post Processing Stack v2 (Unity legacy package)
**Meaning:** The older Unity post-processing package used with the Built-in Render Pipeline, with post-process volumes and profiles. URP and HDRP have their own built-in effects, so projects moving to them need to set effects up again.
**Usage:** "Bloom vanished after switching to URP, the Stack v2 doesn't work there."
**Related:** post-processing, Built-in Render Pipeline, Volume component, URP
**Plain:** It is the older add-on for screen effects such as glow, used by Unity's original graphics setup.
**Simple:** A filter lens made for an old camera doesn't fit the new one, so you need the new camera's filters.

### Zenject and VContainer (Unity DI frameworks)
**Meaning:** Third-party libraries that provide dependency injection in Unity: classes declare what they need and a container creates and connects them. They improve testability but add setup and indirection.
**Usage:** "Register the save service in the VContainer lifetime scope instead of using a singleton."
**Related:** dependency injection, singleton, service locator, unit test
**Plain:** These tools hand each part of the program what it needs, so parts don't have to find each other themselves.
**Simple:** A stage manager hands every actor their props, so nobody hunts for them.

### R3 and UniRx (Unity reactive extensions)
**Meaning:** Libraries that treat events and value changes as streams you can filter, combine and subscribe to. R3 is the newer successor to UniRx. Subscriptions should be tied to an object's lifetime to avoid leaks.
**Usage:** "Bind the health bar to an R3 reactive property and dispose the subscription with the object."
**Related:** reactive programming, event, observer pattern, memory leak
**Plain:** These tools let the game react whenever a value changes, instead of checking it over and over.
**Simple:** A phone alert tells you when your parcel moves, so you don't keep refreshing the page.

### NaughtyAttributes (Unity)
**Meaning:** A free, open source Unity extension with attributes that improve the Inspector, such as buttons for methods, conditionally shown fields and dropdowns, without writing custom editors.
**Usage:** "Add a button with NaughtyAttributes to regenerate the dungeon from the Inspector."
**Related:** Inspector window, custom editor, HideInInspector and Range, editor script
**Plain:** It adds handy extras to the settings panel, such as a button, with just a short tag in code.
**Simple:** Stick-on labels and clips upgrade a plain binder without building a new one.

### Unity Asset Store package import (.unitypackage)
**Meaning:** Bringing bought or free assets into a project. Store assets are downloaded through the Package Manager, and a .unitypackage file imports files with their folder structure. Review the contents first, since packages can overwrite files.
**Usage:** "Commit before you import that package, it might overwrite our project settings."
**Related:** Package Manager, meta file, version control, asset
**Plain:** It is unpacking a bundle of ready-made content into your game.
**Simple:** Adding a furniture kit to a room: check the boxes first so nothing replaces what you already have.

### Unity Version and LTS (Unity long-term support)
**Meaning:** The editor version a project uses, and the long-term support releases that receive fixes for an extended period without big new changes. Teams usually keep everyone on the same version and upgrade deliberately.
**Usage:** "Stay on the LTS version until the release ships, upgrade afterwards."
**Related:** Unity Editor, version control, upgrade, ProjectVersion.txt
**Plain:** LTS means a stable edition of the engine that keeps getting repairs for a long time.
**Simple:** You pick the reliable car model with years of service over the newest experimental one.
