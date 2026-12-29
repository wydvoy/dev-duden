# Unreal Engine

Everyday terms from Unreal Engine.

### UObject (Unreal object system)
**Meaning:** The base class of Unreal Engine's object system, providing reflection, serialization, garbage collection, default objects and editor integration for C++ classes declared with the engine's macros.
**Usage:** "It's a UObject, so hold it in a UPROPERTY or the garbage collector will free it."
**Related:** UPROPERTY and UFUNCTION, engine reflection system (property metadata), garbage collection (GC), Class Default Object (CDO)
**Plain:** The base type that almost everything in Unreal Engine is built on, giving objects automatic saving, memory cleanup and editor support.
**Simple:** Like a standard membership card that lets anything into the club's services.

### UPROPERTY and UFUNCTION (Unreal reflection macros)
**Meaning:** Unreal macros placed on C++ members to register them with the reflection system; specifiers control editor visibility, Blueprint access, replication, serialization and garbage collection tracking.
**Usage:** "Mark it UPROPERTY(EditAnywhere, BlueprintReadOnly) so designers can tune it but Blueprints can't change it."
**Related:** UObject (Unreal object system), engine reflection system (property metadata), replication, Blueprint
**Plain:** Labels in Unreal Engine code that let the editor, visual scripts and networking see and use a value or function.
**Simple:** Like putting a name tag on a tool so everyone in the workshop knows it exists and what it's for.

### Actor Component and Scene Component
**Meaning:** Unreal component types: an Actor Component adds reusable logic with no position, while a Scene Component has a transform and can attach to others, forming the actor's hierarchy. Primitive components add rendering and collision.
**Usage:** "Health doesn't need a transform, so make it an Actor Component, not a Scene Component."
**Related:** component, game object (GameObject, actor, node), transform hierarchy
**Plain:** In Unreal, parts you attach to game objects: some just add behaviour, others also have a position in the world.
**Simple:** Like a car: its warranty adds something but sits nowhere, while each wheel is mounted at a fixed spot.

### Character Movement Component (CMC)
**Meaning:** Unreal's movement component for characters, handling walking, falling, swimming and flying modes with networked client prediction, server correction and replay of saved moves. Custom movement abilities often extend it.
**Usage:** "Add the dash as a custom move in the CMC, otherwise it rubber-bands under lag."
**Related:** client-side prediction, server reconciliation, character controller, rubber-banding
**Plain:** The Unreal part that moves player characters, like walking and jumping, and keeps it smooth in online games.
**Simple:** Like a remote-control car that moves the instant you steer, then gets nudged back if the referee saw it somewhere else.

### GameInstance (Unreal)
**Meaning:** An Unreal object created when the game starts and kept until it closes, persisting across level loads. It holds session-wide data and hosts subsystems, unlike the GameMode or actors that are recreated per level.
**Usage:** "Keep the selected save slot in the GameInstance so it survives the level transition."
**Related:** Unreal subsystems, DontDestroyOnLoad (persistent objects across scenes), PlayerState (Unreal)
**Plain:** An Unreal object that lasts for the whole time the game is running, keeping information safe between levels.
**Simple:** Like your backpack that comes with you from classroom to classroom all day.

### gameplay tags (hierarchical tags)
**Meaning:** Unreal's hierarchical name labels, such as State.Debuff.Stunned, registered centrally and stored in tag containers on objects. Code queries them, including by parent tag, to gate abilities and logic without hard-coded flags.
**Usage:** "Block jumping when the character has any State.Debuff tag instead of checking five booleans."
**Related:** Ability System Component (ASC), Gameplay Effect (GAS), enum, flags
**Plain:** Labels in Unreal games, sorted into a family tree, that describe what's going on with a character, like 'stunned'.
**Simple:** Like hashtags on photos, where #animal includes #animal.dog and #animal.cat.

### Gameplay Effect (GAS)
**Meaning:** In Unreal's Gameplay Ability System (GAS), a data asset that changes attributes and adds or removes tags, applied instantly, for a duration or permanently, with stacking and periodic ticks. Buffs, damage and costs are typically Gameplay Effects.
**Usage:** "Make the poison a Gameplay Effect with a 1-second period instead of a timer in the character."
**Related:** Attribute Set (GAS), Ability System Component (ASC), gameplay tags, buff and debuff
**Plain:** In Unreal, a ready-made package of changes, like damage or a speed boost, that can be applied to a character.
**Simple:** Like a coupon that changes your bill: ten percent off, valid for one week.

### Event Graph (Blueprint)
**Meaning:** The main graph in an Unreal Blueprint where event nodes such as BeginPlay, Tick or input events start chains of execution nodes that drive gameplay logic.
**Usage:** "Move that logic off Tick in the Event Graph; bind it to the overlap event instead."
**Related:** blueprints / visual scripting, Construction Script (Blueprint), engine tick
**Plain:** The main canvas in Unreal's visual scripting where you connect boxes to say 'when this happens, do that'.
**Simple:** Like a flowchart that starts with 'doorbell rings' and arrows lead to 'open door'.

### Enhanced Input (Input Action, Input Mapping Context)
**Meaning:** Unreal's input system that defines Input Action assets for player intents, binds keys in layered Input Mapping Contexts with priorities, and processes values through modifiers and triggers such as hold or double tap.
**Usage:** "Push the vehicle mapping context when entering the car so the same key means accelerate."
**Related:** action mapping (intent-based input), input mapping, input remapping
**Plain:** Unreal's system for turning key presses into game actions, with different control setups that can be swapped in and out.
**Simple:** Like a TV remote whose buttons do different things depending on whether you're watching or in the menu.

### UMG (Unreal Motion Graphics)
**Meaning:** Unreal's UI framework and visual designer for building HUDs and menus from widgets, with layout, styling, animation and Blueprint or C++ logic. It is built on the lower-level Slate framework.
**Usage:** "Build the inventory screen in UMG and bind the item list in C++ for performance."
**Related:** Slate (Unreal UI framework), game UI, HUD, widget
**Plain:** Unreal's tool for designing game menus and on-screen displays by dragging pieces into place.
**Simple:** Like arranging magnets on a fridge to lay out a menu board.

### Class Default Object (CDO)
**Meaning:** Unreal's template instance of each UClass, created at startup, holding default property values that new instances copy. Code in constructors runs for the CDO too, which is why constructors must avoid gameplay logic.
**Usage:** "Don't spawn actors in the constructor; it runs for the CDO before any world exists."
**Related:** UObject (Unreal object system), prefab, constructor
**Plain:** A master copy Unreal keeps of every object type, holding its default settings for new copies to start from.
**Simple:** Like the master mould used to cast every new toy soldier.

### PlayerState (Unreal)
**Meaning:** An Unreal actor that holds per-player data, such as name, score and team, that is replicated to all clients and persists while the player's pawn dies and respawns.
**Usage:** "Keep kills in PlayerState, not the pawn, so the scoreboard survives respawns."
**Related:** actor / entity replication (property replication), GameInstance (Unreal), replication
**Plain:** An Unreal object that stores each player's public info, like name and score, so everyone in an online match can see it.
**Simple:** Like the scoreboard next to a player's name that stays even when they get knocked out and come back.

### Unreal subsystems (GameInstanceSubsystem, WorldSubsystem)
**Meaning:** Unreal classes automatically created and destroyed with a host object such as the engine, editor, game instance, world or local player. They offer singleton-like services with managed lifetime instead of hand-made managers.
**Usage:** "Make the quest manager a GameInstanceSubsystem so it exists for the whole session without a singleton."
**Related:** GameInstance (Unreal), singleton, service locator, subsystem
**Plain:** Helper objects in Unreal that the engine creates and removes automatically at the right moment.
**Simple:** Like hotel room service that's ready whenever you check in, without you hiring anyone.

### Attribute Set (GAS)
**Meaning:** In Unreal's Gameplay Ability System, a class defining an actor's numeric attributes, such as Health, Mana or Armor, each with base and current values, plus hooks to clamp or react before and after changes.
**Usage:** "Clamp Health in the Attribute Set's pre-change hook, not in every ability."
**Related:** Gameplay Effect (GAS), Ability System Component (ASC), character stats
**Plain:** In Unreal, a list of a character's numbers, like health and energy, that game rules can raise or lower.
**Simple:** Like a character sheet in a board game with boxes for health and strength.

### Ability System Component (ASC)
**Meaning:** The Unreal component at the centre of the Gameplay Ability System that owns an actor's abilities, active Gameplay Effects, attributes and gameplay tags and handles their activation, prediction and replication.
**Usage:** "Put the ASC on the PlayerState so buffs survive when the pawn respawns."
**Related:** Gameplay Effect (GAS), Attribute Set (GAS), gameplay tags, PlayerState (Unreal)
**Plain:** The Unreal part that manages a character's special moves, boosts and stats in one place.
**Simple:** Like a backpack holding all a hero's spells, potions and status badges.

### Gameplay Cue (GAS)
**Meaning:** In Unreal's Gameplay Ability System, a mechanism for cosmetic feedback such as particles, sounds and camera shakes, triggered by gameplay tags and kept separate from gameplay logic so it can run locally and be skipped on servers.
**Usage:** "Fire a Gameplay Cue for the hit spark instead of spawning the effect in the damage code."
**Related:** Gameplay Effect (GAS), gameplay tags, VFX, game feel
**Plain:** In Unreal, the visual and sound effects that play when something happens, like a flash when hit, kept separate from game rules.
**Simple:** Like fireworks set off after a goal: fun to see, but they don't change the score.

### Ability Task (GAS)
**Meaning:** An asynchronous node used inside an Unreal gameplay ability that waits for something, such as an animation montage ending, an input release or a target being selected, then resumes the ability.
**Usage:** "Use the wait-for-montage Ability Task so the cooldown starts after the swing finishes."
**Related:** Ability System Component (ASC), async/await, animation montage
**Plain:** In Unreal, a step inside a special move that waits for something to happen, like an animation ending, before continuing.
**Simple:** Like a cook waiting for the oven timer before taking out the bread.

### Construction Script (Blueprint)
**Meaning:** A Blueprint graph that runs whenever an actor is placed, moved or edited in the editor, and when spawned, used for procedural setup such as generating fences or adjusting meshes from properties.
**Usage:** "The fence Blueprint builds its posts in the Construction Script, so designers just drag the length."
**Related:** Event Graph (Blueprint), procedural generation, blueprints / visual scripting
**Plain:** A piece of Unreal visual script that builds or adjusts an object right in the editor whenever a designer changes it.
**Simple:** Like a garden fence that adds posts by itself as you stretch it longer.

### Level Blueprint
**Meaning:** A Blueprint belonging to a single Unreal level, used for one-off scripted events tied to that map, such as opening a gate when a trigger fires. Reusable logic belongs in actor Blueprints instead.
**Usage:** "The cutscene trigger is fine in the Level Blueprint, but move the door logic into the door actor."
**Related:** Event Graph (Blueprint), blueprints / visual scripting, trigger volume
**Plain:** A visual script attached to one game level for events that only happen in that place.
**Simple:** Like a stage note written for one specific theatre, not the whole touring show.

### Blueprint Interface
**Meaning:** An Unreal asset declaring function signatures that any Blueprint or C++ class can implement, so callers can send messages without casting to a concrete type.
**Usage:** "Give doors, chests and levers an Interact Blueprint Interface so the player doesn't cast to each."
**Related:** interface, polymorphism, blueprints / visual scripting
**Plain:** An agreed list of actions in Unreal that different objects can each respond to in their own way.
**Simple:** Like any shop accepting the same card payment, whatever it sells.

### Blueprint Function Library
**Meaning:** An Unreal class holding static utility functions, written in Blueprint or C++, that every Blueprint can call without an object instance, such as math helpers or save-game shortcuts.
**Usage:** "Put the damage-falloff formula in a Blueprint Function Library so every weapon uses the same one."
**Related:** blueprints / visual scripting, static method, helper function
**Plain:** A shared toolbox of ready-made actions in Unreal that any visual script can use.
**Simple:** Like a kitchen drawer of common utensils that every cook can grab from.

### Data Asset (Primary Data Asset)
**Meaning:** An Unreal asset class holding designer-editable data, such as item or ability definitions. Primary Data Assets have IDs the Asset Manager uses for discovery and asynchronous loading.
**Usage:** "Define each weapon as a Primary Data Asset so the Asset Manager can load them on demand."
**Related:** ScriptableObject, asset manager, data-driven design
**Plain:** An Unreal file that holds settings and data, like a weapon's stats, that designers can edit.
**Simple:** Like an index card for each item in a shop, listing its price and size.

### Slate (Unreal UI framework)
**Meaning:** Unreal's low-level C++ UI framework, with a declarative syntax, that the Unreal Editor and UMG are built on. Engineers use it for editor tools and performance-critical custom widgets.
**Usage:** "UMG can't do this layout, so write a custom Slate widget and wrap it for UMG."
**Related:** UMG (Unreal Motion Graphics), declarative UI, widget
**Plain:** The basic code toolkit Unreal uses to draw its menus and buttons, including the editor itself.
**Simple:** Like the bricks and mortar under a house's painted walls.

### Unreal Automation Tool (UAT, BuildCookRun)
**Meaning:** The command-line automation program shipped with Unreal Engine that runs scripted build tasks; its BuildCookRun command compiles, cooks, stages, packages and optionally deploys a project in one call, which makes it the backbone of CI builds.
**Usage:** "The nightly job calls UAT BuildCookRun with -pak and -archive, so check the log for the cook step first."
**Related:** asset cook (cooking), build pipeline, continuous integration, packaging
**Plain:** A tool that runs the whole process of turning an Unreal Engine game project into a finished, playable build, step by step, without anyone clicking buttons.
**Simple:** Like a bakery machine that mixes, bakes, slices and bags the bread with one press of a button.

### UnrealGameSync (UGS)
**Meaning:** A desktop tool for Unreal Engine teams on Perforce that syncs the workspace to a chosen changelist, shows which changes have passed CI, and can fetch prebuilt editor binaries so artists and designers skip compiling code.
**Usage:** "Sync to the last green changelist in UGS; the head revision breaks the editor build."
**Related:** version control, continuous integration, Perforce, build health
**Plain:** A team tool that lets everyone download a known-good version of the shared game project, and see which recent changes have been tested and work.
**Simple:** Like picking yesterday's checked recipe card instead of the one someone is still scribbling on.

### Mass Entity (Unreal Mass, MassAI)
**Meaning:** Unreal Engine's data-oriented entity framework, an ECS-style system that stores entities as fragments in archetype chunks and processes them in batches; MassAI adds crowd and traffic behaviour, letting thousands of lightweight agents run where full actors would be too costly.
**Usage:** "The pedestrians are Mass entities; only the ones near the player get upgraded to full actors."
**Related:** ECS (entity-component-system), crowd simulation, data-oriented design, LOD
**Plain:** A system in Unreal Engine for running huge numbers of simple game characters, like city crowds, by handling them in big efficient batches instead of one by one.
**Simple:** Like a stadium usher waving whole rows of people to their seats instead of walking each fan over one at a time.

### Gameplay Debugger (Unreal)
**Meaning:** An in-game Unreal Engine overlay, toggled during play, that shows live debug data for a selected actor, such as AI behaviour tree state, perception, navmesh paths and EQS results, drawn in the world and on screen.
**Usage:** "Open the Gameplay Debugger on that guard; the behavior tree category shows it's stuck in the search branch."
**Related:** debug visualizers (debug draw), behavior tree (BT), perception, Visual Logger
**Plain:** A see-through panel you switch on while playing that shows what a chosen game character is thinking and planning, right on top of the game.
**Simple:** Like a referee's earpiece that lets you hear what each player is planning during the match.

### Visual Logger (Unreal, VisLog)
**Meaning:** An Unreal Engine tool that records time-stamped logs, shapes and values per actor during play, then lets you scrub the recording on a timeline and see what each AI or gameplay object did and why at any frame.
**Usage:** "Grab a Visual Logger recording of the flank bug so we can scrub back to when the path failed."
**Related:** Gameplay Debugger, debug visualizers (debug draw), logging, replay
**Plain:** A recorder that saves what game characters did, and why, moment by moment, so developers can rewind and inspect a bug after it happened.
**Simple:** Like a dashcam for every character in the game that you can rewind to the exact second things went wrong.

### stat commands (stat unit, stat fps)
**Meaning:** Unreal Engine console commands that overlay live performance counters during play; stat fps shows frame rate, stat unit splits frame time into game thread, draw (render) thread and GPU time, and groups like stat gpu or stat memory drill into specific costs.
**Usage:** "Run stat unit first; if GPU is the highest number, the CPU changes won't help."
**Related:** frame timing budget, CPU-bound vs GPU-bound, profiler, console variables
**Plain:** Typed commands that show live speed numbers on screen while the game runs, telling developers how fast it is and which part is slowing it down.
**Simple:** Like a car's dashboard showing speed, engine heat and fuel so you know which part is struggling.

### commandlet (Unreal)
**Meaning:** A headless Unreal Engine program mode, launched from the command line with -run=Name, that loads the engine without a game window to do batch work such as cooking, resaving packages, fixing redirectors or validating assets.
**Usage:** "Write a commandlet to resave every map with the new material; don't do it by hand in the editor."
**Related:** batch cooking (command-line cook), asset validation, Unreal Automation Tool (UAT, BuildCookRun), editor scripting
**Plain:** A way to run Unreal Engine with no window, just to do a big automatic job on game files, like checking or updating thousands of them.
**Simple:** Like running a dishwasher overnight with no one watching, instead of washing every plate by hand.

### Actor (Unreal)
**Meaning:** The base class for anything that can be placed or spawned in an Unreal level. It holds components, can receive ticks and can be replicated over the network, but its position comes from its root component.
**Usage:** "Make the turret an Actor with a mesh and an audio component, no need for a Pawn unless someone controls it."
**Related:** Pawn and Character, Actor Component and Scene Component, game object, spawning
**Plain:** Any thing you can put into an Unreal world, such as a lamp, a door or a car.
**Simple:** Any piece you can place on the board in a board game.

### Pawn and Character (Unreal)
**Meaning:** A Pawn is an Unreal actor that a player or AI controller can possess. A Character is a Pawn with a capsule, skeletal mesh and walking movement already included.
**Usage:** "The drone should be a plain Pawn; Character drags in a capsule and walking code we don't need."
**Related:** possession, PlayerController (Unreal), Character Movement Component, AIController (Unreal)
**Plain:** A Pawn is anything that a player or the computer can steer. A Character is one that already knows how to walk.
**Simple:** A remote-controlled toy, compared with one that comes with legs and batteries.

### GameMode and GameState (Unreal)
**Meaning:** GameMode holds a match's rules and exists only on the server. GameState holds what all players need to know, such as score and time, and is replicated to everyone.
**Usage:** "Don't read GameMode on the client, it's null there; put the score in GameState."
**Related:** gameplay framework, PlayerState, replication, authoritative server
**Plain:** One part knows the rules and stays with the server. The other shows every player the current score.
**Simple:** The referee's rule book, and the scoreboard that everybody can see.

### PlayerController (Unreal)
**Meaning:** The Unreal actor representing a human player's will. It receives input, owns the camera and HUD and possesses a Pawn, and it survives when that Pawn dies. Each client only has its own copy.
**Usage:** "Put the respawn button logic in the PlayerController, the Pawn is already gone by then."
**Related:** possession, Pawn and Character, Enhanced Input, PlayerState
**Plain:** The part of an Unreal game that stands for the player, whichever body they are steering.
**Simple:** The person holding the controller, not the toy car.

### AIController (Unreal)
**Meaning:** The controller class that steers a Pawn by AI instead of a player, running behavior trees or state trees, perception and path following.
**Usage:** "The enemy stands still because nothing spawned its AIController; set Auto Possess AI to placed or spawned."
**Related:** behavior tree, StateTree, Pawn and Character, perception
**Plain:** The computer-run "player" that steers an enemy in Unreal.
**Simple:** A driver sitting in the car, but the driver is a robot.

### Mover (Unreal Mover plugin)
**Meaning:** Unreal's modular movement system, intended to succeed the Character Movement Component. Movement is split into swappable modes and layered moves with built-in rollback networking, and works for actors that aren't capsule-shaped characters. Epic still marks it experimental.
**Usage:** "Prototype the wall-running in Mover, but ship on CMC until it leaves experimental."
**Related:** Character Movement Component, client prediction, rollback netcode, movement mode
**Plain:** Unreal's new way of moving characters, built from parts you can swap. It is still being tested.
**Simple:** Modular shoes: change the sole for running, skating or climbing.

### movement mode (walking, falling, swimming, flying)
**Meaning:** A named state of a movement system with its own rules for speed, gravity and collision, such as walking, falling, swimming or flying. Exactly one is active at a time, and transitions decide when it changes.
**Usage:** "Add a gliding movement mode instead of hacking gravity inside falling."
**Related:** Character Movement Component, Mover, finite state machine (FSM), character controller
**Plain:** The current way in which a character moves, with its own rules.
**Simple:** Switching between walking, swimming and cycling: same person, different rules.

### Unreal Sequencer (Level Sequence)
**Meaning:** Unreal's timeline editor for cutscenes and animation, with tracks for cameras, actors, effects and sound. The result is stored as a Level Sequence asset that can be triggered in game.
**Usage:** "Bind the player's own character in Sequencer, or the cutscene shows the default armour."
**Related:** cinematic sequencer, Unity Timeline, cine camera, Movie Render Queue
**Plain:** Unreal's film-editing tool for making scenes inside the game.
**Simple:** A puppet theatre where every string pull is written on a time line.

### Live Coding (Unreal)
**Meaning:** Unreal's feature for compiling C++ changes and patching them into the running editor. It handles function bodies well, but changes to headers, constructors or class layout still need a restart.
**Usage:** "You added a UPROPERTY, so close the editor and rebuild; Live Coding will corrupt the Blueprint."
**Related:** hot reload, UPROPERTY and UFUNCTION, UnrealBuildTool and UnrealHeaderTool, iteration time
**Plain:** Changing the game's code while Unreal stays open.
**Simple:** Changing a tyre while the car is still rolling: fine for small jobs only.

### Unreal Insights
**Meaning:** Unreal's profiling tool that records traces of CPU, GPU, memory, loading and networking events and shows them on a timeline, during play or afterwards.
**Usage:** "Record a trace on the console and look at the spike in Insights, stat unit only says it's the game thread."
**Related:** profiler capture, stat commands, Tracy, frame time
**Plain:** A tool that records everything an Unreal game does, moment by moment, to find what slows it down.
**Simple:** A flight recorder that you play back after a bumpy landing.

### UnrealBuildTool and UnrealHeaderTool (UBT, UHT)
**Meaning:** The programs that build Unreal C++ projects. UBT reads the Build.cs and Target.cs files to compile modules, and UHT scans headers for reflection macros and generates the extra code.
**Usage:** "Unresolved external usually means the module is missing in Build.cs, so UBT never linked it."
**Related:** UPROPERTY and UFUNCTION, reflection code generation, engine build tool, build configurations
**Plain:** Unreal's own helpers that turn C++ code into a working game.
**Simple:** A foreman who reads the plans, calls the right workers and fills in the forms.

### Build.cs module file (Unreal module dependencies)
**Meaning:** The C# file describing an Unreal module and the other modules it depends on. Forgetting a module here gives link errors although the include compiles.
**Usage:** "Add EnhancedInput to the Build.cs dependencies and regenerate the project files."
**Related:** UnrealBuildTool and UnrealHeaderTool, module, linker error, monolithic vs modular builds
**Plain:** A list that says which other parts of Unreal a piece of code needs.
**Simple:** The ingredients list: leave out the eggs and the cake fails at the end.

### TObjectPtr and TWeakObjectPtr (Unreal object pointers)
**Meaning:** Unreal's pointer types for engine objects. TObjectPtr in a UPROPERTY keeps an object alive for the garbage collector, while TWeakObjectPtr only observes it and becomes null after destruction.
**Usage:** "Hold the target as a TWeakObjectPtr so a dead enemy just turns into null."
**Related:** engine object garbage collection, UPROPERTY and UFUNCTION, dangling pointer, soft object reference
**Plain:** Two ways of remembering an object: one keeps it alive and one only watches it.
**Simple:** Holding a balloon's string, compared with just looking at the balloon.

### soft object reference (Unreal TSoftObjectPtr)
**Meaning:** A reference that stores an asset's path without loading it, so the asset is brought in only on request. Hard references load together with their owner and can pull half the game into memory.
**Usage:** "The main menu loads every boss; change those fields to soft references and async load them."
**Related:** hard and soft asset references, asynchronous loading, Asset Manager, memory budget
**Plain:** A note saying where something is kept, instead of carrying the thing itself.
**Simple:** Writing down a book's shelf number instead of taking the whole library home.

### FName, FString and FText (Unreal strings)
**Meaning:** Unreal's three text types. FName is a fast, case-insensitive identifier, FString is for editing text, and FText is for anything shown to players because it supports localisation.
**Usage:** "The button label has to be FText or the translators will never see it."
**Related:** string interning, localization pipeline, gameplay tags, TArray and TMap
**Plain:** Three kinds of text in Unreal: for names, for working with, and for showing to players.
**Simple:** A bar code, a notepad and a printed sign: all are writing, each has its own job.

### TArray and TMap (Unreal containers)
**Meaning:** Unreal's own dynamic array and hash map. They work with reflection, replication and garbage collection, which the standard C++ containers don't.
**Usage:** "Use a TArray marked UPROPERTY; in a std::vector the garbage collector can't see the pointers."
**Related:** dynamic array, hash map, UPROPERTY and UFUNCTION, engine object garbage collection
**Plain:** Unreal's versions of a list and of a lookup table.
**Simple:** A numbered queue, and a phone book.

### BeginPlay and EndPlay (Unreal actor lifecycle)
**Meaning:** Events that fire when an Unreal actor starts and stops taking part in the game. Setup that needs the world or other actors belongs in BeginPlay, not in the constructor, which also runs in the editor.
**Usage:** "GetWorld is null in the constructor, move the lookup to BeginPlay."
**Related:** MonoBehaviour lifecycle, Construction Script, Class Default Object, engine tick
**Plain:** The moments when an object in Unreal starts playing and stops playing.
**Simple:** Clocking in and clocking out at work.

### event dispatcher (Blueprint delegate)
**Meaning:** A Blueprint event that other Blueprints can bind to and that its owner calls without knowing the listeners. It keeps actors loosely coupled, much like signals in Godot.
**Usage:** "Give the boss an OnDied event dispatcher and let the door bind to it."
**Related:** delegates, signals, Blueprint Interface, observer pattern
**Plain:** A way for one Blueprint to announce that something happened to anyone who wants to know.
**Simple:** Ringing a dinner bell: whoever is hungry comes.

### Blueprint casting (Cast To node)
**Meaning:** Checking that an object is a certain class and then using that class's features. A cast also creates a hard reference, so the target class and all its assets load with the Blueprint.
**Usage:** "The HUD casts to the boss Blueprint, which is why the menu takes 600 MB."
**Related:** soft object reference, Blueprint Interface, type conversion, blueprints / visual scripting
**Plain:** Asking "are you really this kind of thing?" before using its special features.
**Simple:** Checking someone's licence before handing them the lorry keys.

### Blueprint macros and functions (macro library)
**Meaning:** Two ways to reuse Blueprint nodes. Functions have their own scope and can be overridden and called from elsewhere, while macros are copied in place and may contain delays and several execution outputs.
**Usage:** "You can't put a Delay in a function, make it a macro or an event."
**Related:** Blueprint Function Library, Event Graph, function, macro
**Plain:** Two ways of packing up Blueprint steps to use them again.
**Simple:** A phone call to a helper, compared with a photocopied set of steps.

### Data Table (Unreal)
**Meaning:** An Unreal asset with rows of one struct type, imported from CSV or JSON, used for items, enemies and tuning values. Row changes don't need code.
**Usage:** "Export the weapon sheet as CSV and reimport the Data Table after each balance pass."
**Related:** data-driven design, balance spreadsheet, Data Asset, ScriptableObject
**Plain:** A table inside Unreal where each row describes one thing, like a weapon and its damage.
**Simple:** A restaurant menu kept as a list: change a price without rebuilding the kitchen.

### Asset Manager (Unreal primary assets)
**Meaning:** The Unreal system that finds, loads and groups primary assets, decides what goes into which packaged chunk and lets games load content by ID and bundle.
**Usage:** "Register the skins as primary assets so the Asset Manager can load just the shop icons."
**Related:** Data Asset, soft object reference, chunking, Addressables
**Plain:** The part of Unreal that keeps track of big content pieces and loads them when needed.
**Simple:** A warehouse clerk who fetches exactly the box you ask for.

### Derived Data Cache (DDC, Unreal)
**Meaning:** A cache of data the Unreal editor calculates from source assets, such as compiled shaders and compressed textures. Sharing it over a network or the cloud saves a team from repeating the work.
**Usage:** "First launch compiled 12,000 shaders because the shared DDC wasn't reachable."
**Related:** derived data, shader compilation stall / PSO cache, incremental cooking, build caching
**Plain:** A store of finished work, so Unreal doesn't have to calculate the same thing twice.
**Simple:** Freezing cooked meals so nobody has to start from raw vegetables each day.

### One File Per Actor (OFPA, Unreal)
**Meaning:** An Unreal option that saves each placed actor in its own file instead of inside the level, so several people can edit one map without locking it. The file names are hashes, so changelists need the editor to read them.
**Usage:** "With One File Per Actor I can move trees while you light the same map."
**Related:** world partition, exclusive checkout, version control branch strategy for assets, data layers
**Plain:** Every object in a level gets its own file, so many people can work on the level at once.
**Simple:** Everyone writes on their own sticky note instead of queuing for one sheet of paper.

### Iris (Unreal replication system)
**Meaning:** Unreal's newer replication system, built to reduce server CPU cost with many players and objects by keeping network state separate from gameplay objects and filtering and prioritising it efficiently.
**Usage:** "We're at 100 players and replication eats the server, so profile it again with Iris on."
**Related:** replication, replication graph / dormancy, interest management, NetUpdateFrequency and relevancy
**Plain:** Unreal's newer way of telling every player what changed, made for big matches.
**Simple:** A mail centre with sorting machines in place of one postman with a bag.

### NetUpdateFrequency and relevancy (Unreal actor network settings)
**Meaning:** Unreal settings that decide how often an actor may send updates and which clients need it at all, by distance or ownership. Lowering them for unimportant actors saves bandwidth and server time.
**Usage:** "Pickups don't need a hundred updates a second, drop the NetUpdateFrequency to one."
**Related:** interest management, bandwidth budget, replication, Iris
**Plain:** Settings for how often an object's news is sent out, and to whom.
**Simple:** Daily news for close friends, a yearly card for distant cousins.

### MegaLights (Unreal)
**Meaning:** An Unreal lighting path that samples many shadow-casting lights stochastically at a roughly fixed cost and denoises the result, so scenes can use far more dynamic area lights. It became production-ready in version 5.8.
**Usage:** "The neon street has 300 shadowed lights and only works because of MegaLights."
**Related:** Lumen, virtual shadow maps, ReSTIR, denoising
**Plain:** An Unreal feature that allows hundreds of lights with real shadows at once.
**Simple:** Tasting a few spoonfuls to judge the whole soup, however many ingredients it has.

### Nanite Foliage (Unreal)
**Meaning:** Extensions to Nanite for dense vegetation, which build trees from repeated instanced parts and turn distant detail into voxels, so forests keep their volume without handmade LODs.
**Usage:** "Try the pines as Nanite Foliage before we spend a week on impostors."
**Related:** Nanite, impostor sprites, HLOD, wind animation
**Plain:** A way for Unreal to show huge forests in full detail without slowing down.
**Simple:** From far away a tree is a green blob, and up close you see each leaf.

### Unreal Mesh Terrain
**Meaning:** An experimental Unreal 5.8 terrain system based on 3D meshes instead of a heightmap, which makes overhangs, tunnels and floating islands possible.
**Usage:** "Landscape can't do the cave mouth, so test Mesh Terrain on that one valley."
**Related:** heightmap terrain, voxel terrain, terrain sculpting, Nanite
**Plain:** A new kind of ground in Unreal that can have caves and overhangs.
**Simple:** Shaping clay instead of draping a cloth over bumps.

### Modeling Mode (Unreal)
**Meaning:** Unreal's in-editor mesh tools for creating, cutting, sculpting, simplifying and unwrapping models without leaving the engine.
**Usage:** "Fix the hole in Modeling Mode, it's not worth a round trip to Blender."
**Related:** ProBuilder, blockout, Geometry Script (Unreal), DCC tool
**Plain:** Tools for making and fixing 3D shapes inside Unreal.
**Simple:** A sewing kit in your bag for small repairs, so you don't have to visit the tailor.

### Geometry Script (Unreal)
**Meaning:** A library of Blueprint and Python functions for creating and editing meshes, in editor tools or at runtime, such as booleans, extrusions and simplification.
**Usage:** "Write a Geometry Script tool that cuts doorways into the wall pieces."
**Related:** procedural modeling, Modeling Mode, boolean modeling, Unreal PCG framework
**Plain:** Commands that let Unreal scripts build and change 3D shapes.
**Simple:** A machine that cuts out the windows itself when you type in the size.

### Geometry Collection and Chaos fracture (Unreal destruction)
**Meaning:** The Unreal asset made by fracturing meshes into a hierarchy of pieces that the Chaos physics system breaks apart when enough strain is applied.
**Usage:** "Raise the damage threshold on the Geometry Collection, the wall collapses when you walk past."
**Related:** fracture, destruction, Chaos physics, debris
**Plain:** An object in Unreal prepared in advance to break into pieces.
**Simple:** A chocolate bar with lines where it will snap.

### Physics Asset (Unreal, PhAT)
**Meaning:** The set of simplified bodies and joints attached to a skeletal mesh, used for ragdolls, hit detection and cloth collision. Badly sized bodies cause jitter and missed shots.
**Usage:** "Headshots miss because the Physics Asset has no body on the head."
**Related:** ragdoll, hitbox and hurtbox, skeletal mesh vs static mesh, joint limits and twist limits
**Plain:** A simple hidden body made of capsules inside a character, used for falling and being hit.
**Simple:** A crash test dummy hidden inside the costume.

### Anim Notify and Notify State (Unreal)
**Meaning:** Markers on an Unreal animation that fire at one moment or over a range, for footsteps, effects or opening a weapon's damage window.
**Usage:** "Open the hit window with a Notify State so it follows the swing even at half speed."
**Related:** animation notifiers, footstep event timing, animation montage, melee hit detection
**Plain:** Marks on an animation that make something else happen at the right moment.
**Simple:** Notes in the margin of a play: "door slams here".

### Chooser Table (Unreal)
**Meaning:** An Unreal asset that selects an animation or other asset from rows of conditions, replacing long chains of branches in animation logic.
**Usage:** "Put the landing variations in a Chooser Table keyed by speed and height."
**Related:** motion matching, animation state graph, data-driven design, Animation Blueprint
**Plain:** A table that picks the right animation by checking a few conditions.
**Simple:** A shoe shop chart: size and width give you the right box.

### Lyra (Unreal sample game)
**Meaning:** Epic's sample shooter project that shows recommended patterns for modular gameplay, abilities, input and UI. It is a learning source and a possible starting point, though heavy for small games.
**Usage:** "See how Lyra grants abilities through equipment before inventing our own version."
**Related:** Game Feature plugins (Unreal), ability system, Enhanced Input, Common UI
**Plain:** A complete example game from the makers of Unreal, to learn from.
**Simple:** A show home that you walk through before building your own house.

### Game Feature plugins (Unreal)
**Meaning:** Unreal plugins that can be switched on and off at runtime and that inject components, abilities and content into the game, so modes or events stay separate from the core.
**Usage:** "Ship the winter event as a Game Feature plugin so removing it is one toggle."
**Related:** plugin architecture, Lyra, live event / limited-time mode, DLC
**Plain:** Pieces of a game that can be plugged in or taken out without changing the rest.
**Simple:** A Christmas market built on the town square and gone again in January.

### Common UI (Unreal plugin)
**Meaning:** An Unreal plugin that adds input-aware menu layers, activatable widgets and automatic button icons on top of UMG, solving controller focus across platforms.
**Usage:** "Use Common UI's activatable widgets so Back always closes the top screen."
**Related:** UMG, controller navigation, input glyphs, input routing
**Plain:** An Unreal add-on that makes menus work properly with controllers and keyboards.
**Simple:** A stack of papers where "back" always takes away the top sheet.

### UE_LOG and log categories (Unreal logging)
**Meaning:** Unreal's macro for writing messages to the log, with a category and a verbosity level that can be filtered. Print String shows on screen, but only the log stays.
**Usage:** "Give the inventory its own log category, I can't find our lines in this flood."
**Related:** logging sinks, log level, Visual Logger, assertion
**Plain:** Unreal's way of writing down what the game is doing.
**Simple:** A ship's log, with separate books for weather, crew and engine.

### check, ensure and verify (Unreal assertions)
**Meaning:** Unreal's assertion macros. check stops the program on failure, ensure reports once with a call stack and continues, and verify still runs its expression when checks are compiled out.
**Usage:** "Use ensure here, a missing icon isn't worth crashing the whole session."
**Related:** debug checks and asserts, crash reporting, build configurations, assertion
**Plain:** Tests in the code that shout when something impossible has happened.
**Simple:** A smoke alarm that rings, compared with a sprinkler that shuts down the kitchen.

### Unreal project files (.uproject, .uasset, .umap)
**Meaning:** The files that make up an Unreal project: a text .uproject with engine version and plugins, and binary .uasset and .umap files for content and levels. Binary files can't be merged, so teams lock them.
**Usage:** "Two people saved the same .umap, one of you has to redo the work."
**Related:** exclusive checkout, One File Per Actor, .meta files, Git LFS
**Plain:** The files that an Unreal game project is made of. Most can't be edited by two people at once.
**Simple:** A painted canvas: two painters' versions can't simply be glued together.

### Pixel Streaming (Unreal)
**Meaning:** Running an Unreal application on a server and sending its picture to a browser over WebRTC while input travels back. Every viewer needs GPU time on the server, so cost grows with the audience.
**Usage:** "Use Pixel Streaming for the client demo, but don't plan a public web game on it."
**Related:** cloud gaming, WebRTC, dedicated server, input-to-photon latency
**Plain:** The game runs on a strong computer far away, and you only see its video in your browser.
**Simple:** Steering a crane by watching a live camera.

### Epic Horde (Unreal build automation)
**Meaning:** Epic's build automation and remote execution platform for Unreal teams, which runs builds and tests on agents and shares compile work between machines.
**Usage:** "Move the nightly cook to Horde, the old build PC takes nine hours."
**Related:** build farm / CI for games, distributed compilation, UnrealGameSync, BuildGraph
**Plain:** A system that spreads the heavy work of building an Unreal game over many computers.
**Simple:** Many hands peeling potatoes instead of one cook.
