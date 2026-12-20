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
