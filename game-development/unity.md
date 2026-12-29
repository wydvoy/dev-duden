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
