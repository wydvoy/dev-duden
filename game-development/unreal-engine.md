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

### Unreal Engine (UE5)
**Meaning:** Epic Games' engine, programmed with C++ and the Blueprint visual system, known for high-end rendering such as Nanite geometry and Lumen lighting. It is used for games, film and visualization, with source code available.
**Usage:** "We're prototyping in Unreal with Blueprints, then moving the hot parts to C++."
**Related:** Blueprint class, Nanite, Lumen, Unity Editor
**Plain:** It is a large toolkit for making 3D games, famous for very realistic graphics.
**Simple:** A film studio with sets, lights and cameras ready to use, so you focus on telling your story.

### Blueprint class (Unreal)
**Meaning:** An asset defining a new object type visually, based on a parent class such as Actor or Character, with components, variables and event graphs. You place or spawn instances of it in levels.
**Usage:** "Make a Blueprint class for the door and reuse it in every room."
**Related:** Actor, Blueprint variable, component, inheritance
**Plain:** It is a recipe for a game object, built by connecting boxes instead of writing code.
**Simple:** A cookie cutter you design once makes as many cookies of that shape as you like.

### Details panel (Unreal)
**Meaning:** The editor panel that shows properties of the selected actor, component or asset, such as transform, mesh, materials and exposed variables. Edits on a placed instance override the class defaults for that object only.
**Usage:** "Change the light color in the Details panel, not in the Blueprint, just for this one lamp."
**Related:** Content Browser, Blueprint variable, Actor, Viewport navigation
**Plain:** It is the panel where you see and change the settings of whatever you clicked.
**Simple:** Clicking a picture in an album opens a card with its date, size and caption that you can edit.

### Content Browser (Unreal)
**Meaning:** The editor view of all assets in an Unreal project, such as meshes, materials and Blueprints, where you import, search, rename and organize them. Move assets there, not in the file system, so references stay valid.
**Usage:** "Move the textures in the Content Browser and fix up redirectors afterwards."
**Related:** asset, redirector, Content Drawer and Outliner, Reference Viewer
**Plain:** It is the file cabinet of the project, showing every piece you can put into the game.
**Simple:** A pantry with labeled shelves lets you find ingredients, and moving them properly keeps recipes pointing to the right spot.

### Content Drawer and Outliner (Unreal editor panels)
**Meaning:** The Content Drawer is a pop-up version of the Content Browser that slides in on demand, and the Outliner lists every actor in the current level, with folders, search and visibility toggles.
**Usage:** "Find the stray light in the Outliner and open the Content Drawer to drag in a replacement."
**Related:** Content Browser, Actor, level, Details panel
**Plain:** One drawer gives quick access to your files, and one list shows everything placed in the level.
**Simple:** A drawer under your desk holds supplies, and a seating chart lists who sits where in the room.

### Viewport navigation (Unreal editor camera)
**Meaning:** Moving the editor camera in the level viewport: hold the right mouse button and use WASD to fly, press F to focus on the selection, and use snapping settings for exact placement.
**Usage:** "Select the chest and press F, you're flying around way off from it."
**Related:** Details panel, Outliner, snapping, gizmo
**Plain:** It is how you look around and move through the game world while building it.
**Simple:** Flying a small drone through a model house lets you inspect each room and zoom to anything.

### Event Tick (Unreal Tick)
**Meaning:** The event that runs every frame on an actor or component. It is convenient but costly across many Blueprints, so disable it when unused, lower its interval or switch to events and timers.
**Usage:** "Half the frame time goes into Tick, turn it off and use a timer."
**Related:** Set Timer by Event, delta seconds, Blueprint class, performance
**Plain:** It is code that runs again for every picture the game draws, which adds up quickly.
**Simple:** Checking your mailbox every second is wasteful. Waiting for the doorbell is smarter.

### Set Timer by Event (Unreal FTimerManager)
**Meaning:** A Blueprint node that calls an event after a delay, once or looping, backed by the timer manager in C++. Keep the returned handle to clear or pause it, and use it instead of polling in Tick.
**Usage:** "Clear the damage timer handle when the player leaves the fire."
**Related:** Event Tick, delegate, Timeline node, delay node
**Plain:** It sets an alarm that runs an action later, or again and again, without checking every frame.
**Simple:** You set a kitchen timer and walk away instead of staring at the clock.

### Timeline node (Unreal Blueprint)
**Meaning:** A Blueprint node that plays curves over time and outputs values each update, with play, reverse and finished pins. It suits doors, fades and moving platforms, and lives inside the Blueprint's event graph.
**Usage:** "Drive the door rotation with a Timeline so it can reverse halfway."
**Related:** curve asset, interpolation, Event Tick, Set Timer by Event
**Plain:** It changes a value smoothly over a few seconds, like opening a door gradually.
**Simple:** Turning a dimmer slowly from dark to bright along a plan drawn on a chart.

### Branch and Sequence nodes (Unreal Blueprint)
**Meaning:** Flow control nodes. Branch sends execution down True or False depending on a condition, and Sequence runs several outputs in order, one after another, which keeps graphs readable.
**Usage:** "Add a Branch for is alive, then a Sequence for sound, effect and score."
**Related:** execution pin and data pin, boolean, Blueprint class, flow control
**Plain:** One box chooses between two paths, the other does several things in a set order.
**Simple:** At a fork you turn left if it rains and right if not, then follow your to-do list item by item.

### execution pin and data pin (Unreal Blueprint)
**Meaning:** Blueprint node connectors. White execution pins and wires set the order in which nodes run, while colored data pins pass values such as numbers, vectors or object references, with color showing the type.
**Usage:** "The value is right but the node never runs, the white execution wire isn't connected."
**Related:** Blueprint class, pure function, data type, event graph
**Plain:** One kind of wire says what happens next, the other carries the information.
**Simple:** A relay baton tells runners when to start, while the note inside tells them what to do.

### pure function (Unreal Blueprint)
**Meaning:** A Blueprint node without execution pins that computes outputs when a connected node asks for them. It is evaluated again for each node that uses it, so expensive or random ones can repeat work or give different results.
**Usage:** "That pure random node feeds two prints and gives two different numbers, cache it in a variable."
**Related:** execution pin and data pin, Blueprint variable, function, side effect
**Plain:** It is a calculation box that has no step order of its own and runs whenever something needs its answer.
**Simple:** Asking a friend to roll a die each time you look gives a new number each time.

### Blueprint variable (instance editable, expose on spawn)
**Meaning:** A named value stored on a Blueprint. Instance Editable lets each placed object have its own value in the Details panel, and Expose on Spawn adds it as an input on the spawn node.
**Usage:** "Mark damage as Expose on Spawn so the gun can set it when firing."
**Related:** Blueprint class, SpawnActor, Details panel, EditAnywhere and BlueprintReadWrite
**Plain:** It is a stored setting of a game object, which can differ from one copy to the next or be chosen at creation.
**Simple:** Each mug from one design can have its own name printed, chosen when you order it.

### Blueprint comment and reroute node (Unreal)
**Meaning:** Organizing tools for graphs: comment boxes group and label nodes, and reroute nodes bend wires to avoid crossings. They have no effect on behavior.
**Usage:** "Wrap the combat nodes in a comment box before review, the graph is spaghetti."
**Related:** event graph, Blueprint class, collapsed graph, code review
**Plain:** These help keep a visual script tidy and readable, like labels and neat cables.
**Simple:** Labeled boxes and cable clips make the wires behind a desk easy to follow.

### Blueprint structure and enumeration (Unreal)
**Meaning:** User-defined asset types. A structure bundles related variables, such as an item's name, icon and damage, and an enumeration lists named options, such as weapon types. Changing them after use can break references.
**Usage:** "Put the item fields in a structure and the rarity in an enumeration."
**Related:** data table, Blueprint variable, USTRUCT and UENUM, switch node
**Plain:** One groups several facts into one package, the other is a fixed list of choices.
**Simple:** A contact card bundles name and number, and a drink menu offers only small, medium or large.

### Blueprint debugging (Unreal watch values)
**Meaning:** Finding faults in Blueprint graphs with breakpoints, step controls, watched pin values and wire animation during Play In Editor. Choose the right object instance in the debug filter, or you inspect the wrong one.
**Usage:** "Set a breakpoint on the damage node and watch the health value for the boss instance."
**Related:** breakpoint, Accessed None, execution pin and data pin, Output Log
**Plain:** You pause the visual script while it runs and peek at the values to see where it goes wrong.
**Simple:** Pausing a board game to check each player's counters before the next move.

### Accessed None (Unreal Blueprint error)
**Meaning:** A runtime error logged when a node uses an object reference that is empty. The log names the node and Blueprint. Check why the reference wasn't set or guard it with Is Valid.
**Usage:** "Accessed None trying to read the weapon, it's fired before the inventory assigns it."
**Related:** Is Valid node, null reference, Blueprint debugging, Cast function
**Plain:** The script tried to use an object that isn't there.
**Simple:** Reaching for a cup that was never put on the table grabs only air.

### Is Valid node (Unreal)
**Meaning:** A node that checks a reference is set and the object isn't pending destruction before you use it. Blueprint also offers a version with Is Valid and Is Not Valid execution pins.
**Usage:** "Put an Is Valid check before reading the target, it may have died."
**Related:** Accessed None, Unreal garbage collection, object reference, DestroyActor and Life Span
**Plain:** It asks whether an object still exists before doing anything with it.
**Simple:** Before sitting down you check the chair is still there.

### Blueprint nativization and C++ split (moving Blueprint to C++)
**Meaning:** Moving slow or complex Blueprint logic into C++ while keeping tuning in Blueprint child classes. Older Unreal 4 versions could convert Blueprints automatically with nativization, which Unreal 5 removed, so the move is now done by hand.
**Usage:** "Profile first, then move only the damage math to C++ and keep the effects in Blueprint."
**Related:** BlueprintImplementableEvent and BlueprintNativeEvent, UCLASS, profiling, Event Tick
**Plain:** You rewrite the heavy parts in a faster programming language and leave the easy-to-adjust parts visual.
**Simple:** You replace a slow hand-cranked part of a machine with a motor but keep the dials you like to turn.

### BlueprintImplementableEvent and BlueprintNativeEvent (Unreal)
**Meaning:** UFUNCTION specifiers for C++ functions that Blueprints can override. An implementable event has no C++ body, while a native event has a default in a function ending in _Implementation.
**Usage:** "Make OnDamaged a BlueprintNativeEvent so C++ has a default and designers can override it."
**Related:** GENERATED_BODY and UCLASS, Blueprint class, UFUNCTION, polymorphism
**Plain:** Programmers create a slot that designers fill in later, sometimes with a default behavior already included.
**Simple:** A form has a blank line to fill in, or a line with a suggested answer you may change.

### EditAnywhere and BlueprintReadWrite (Unreal property specifiers)
**Meaning:** UPROPERTY specifiers controlling access to a C++ property. EditAnywhere allows editing on class defaults and placed instances, and BlueprintReadWrite lets Blueprint graphs read and change it. Related variants restrict either one.
**Usage:** "Use EditDefaultsOnly and BlueprintReadOnly for max health, instances shouldn't change it."
**Related:** UPROPERTY, Details panel, Blueprint variable, GENERATED_BODY and UCLASS
**Plain:** These tags decide who can see and change a value: designers in the editor, scripts or neither.
**Simple:** A thermostat can be adjustable by everyone, by staff only, or visible behind glass.

### GENERATED_BODY and UCLASS (Unreal macros)
**Meaning:** Macros that let Unreal's header tool generate the code linking C++ types to the engine: UCLASS marks the class for reflection, and GENERATED_BODY inserts the generated members inside it. The generated header include must come last.
**Usage:** "The compile fails because the generated header isn't the last include."
**Related:** Unreal Header Tool, reflection, UPROPERTY, USTRUCT and UENUM
**Plain:** These short lines tell Unreal about your code so the editor and visual scripts can work with it.
**Simple:** A name tag on a new employee lets the office system recognize them and give them access.

### USTRUCT and UENUM (Unreal)
**Meaning:** Macros that expose C++ structs and enums to Unreal's reflection system, so they can be UPROPERTY values, appear in the editor and, with BlueprintType, be used in Blueprints. Struct members need UPROPERTY to be seen and tracked.
**Usage:** "Add BlueprintType to the USTRUCT so designers can use it in the data table."
**Related:** GENERATED_BODY and UCLASS, data table, Blueprint structure and enumeration, reflection
**Plain:** They tell the engine about your own data bundles and choice lists so designers can use them too.
**Simple:** Registering a new shape at a toolshop means the machines can now cut it.

### CreateDefaultSubobject (Unreal)
**Meaning:** A function used in a C++ constructor to create components or subobjects that belong to every instance of a class. Names must be unique, and it can't be used to create objects during gameplay.
**Usage:** "Create the mesh component with CreateDefaultSubobject and set it as the root."
**Related:** constructor, NewObject, component, constructor crash
**Plain:** It builds the built-in parts of an object when the class is set up.
**Simple:** A factory fits every chair with its four legs during assembly, not after it reaches your home.

### SpawnActor (Unreal Spawn Actor from Class)
**Meaning:** The call that creates an actor in the running world at a given transform, from a class. Collision handling settings decide what happens if the spot is blocked, and deferred spawning lets you set values before BeginPlay.
**Usage:** "The enemy spawn returns nothing because it collides, set the handling override to adjust."
**Related:** TSubclassOf, DestroyActor and Life Span, object pooling, Blueprint variable
**Plain:** It creates a new thing, like an enemy or a bullet, while the game is playing.
**Simple:** A vending machine drops a fresh bottle into the tray when you press the button.

### Get Actor of Class (Unreal Get All Actors of Class)
**Meaning:** Nodes and functions that search the world for actors of a class, returning the first one or all of them. They iterate many objects, so cache the result or register actors instead of calling them every frame.
**Usage:** "Call Get All Actors of Class once in BeginPlay, not on Tick."
**Related:** Event Tick, Actor, subsystem, object reference
**Plain:** It goes looking for certain objects in the level. Doing it constantly wastes time.
**Simple:** Counting every car in a parking lot once is fine, but recounting each second is silly.

### TSubclassOf (Unreal class reference)
**Meaning:** A C++ template that holds a class rather than an object, limited to a base class and its subclasses. Designers pick which Blueprint to spawn in the Details panel while the code stays type-safe.
**Usage:** "Make the projectile a TSubclassOf so the designer can swap it for a rocket."
**Related:** SpawnActor, UClass, Blueprint class, soft class reference
**Plain:** It stores which kind of thing to make, not a particular thing.
**Simple:** A coffee machine slot holds the choice of latte or espresso, and it brews a new cup when asked.

### DestroyActor and Life Span (Unreal)
**Meaning:** Destroy removes an actor from the world, and the life span setting destroys it automatically after a number of seconds. References to destroyed actors must be checked, since memory is reclaimed later by garbage collection.
**Usage:** "Give the bullet a life span of three seconds so misses don't pile up."
**Related:** SpawnActor, Is Valid node, Unreal garbage collection, object pooling
**Plain:** It deletes things from the game, either right away or after a set time.
**Simple:** A self-cleaning table clears a used plate after a few minutes, or at once if you ask.

### Attach Actor to Component (Unreal sockets)
**Meaning:** Attaching one actor to another's component, often a named socket on a skeletal mesh such as a hand bone. The attachment rules decide whether position, rotation and scale snap or keep their current values.
**Usage:** "Attach the sword to the hand_r socket with snap to target rules."
**Related:** socket, skeletal mesh, transform hierarchy, SpawnActor
**Plain:** It glues one object to a spot on another so it moves along with it.
**Simple:** A clip holds a pen to your shirt pocket, so it goes wherever you go.

### Unreal garbage collection (UPROPERTY references)
**Meaning:** The system that frees UObjects no longer reachable through tracked references. A raw pointer without UPROPERTY doesn't count, so the object may be destroyed and the pointer left dangling, which can crash later.
**Usage:** "Add UPROPERTY to that member, the component gets collected and the pointer dangles."
**Related:** TObjectPtr, AddToRoot, Is Valid node, dangling pointer
**Plain:** The engine cleans up objects nobody points to. If it doesn't know you are using one, it throws it away anyway.
**Simple:** Cleaners remove unlabeled boxes. Without your name tag, your box goes too.

### AddToRoot (Unreal)
**Meaning:** A call that puts a UObject into the root set so garbage collection never destroys it. You must call RemoveFromRoot when done, otherwise it leaks. A UPROPERTY reference from a living object is usually the better way.
**Usage:** "AddToRoot in the editor tool is fine for the session, just don't forget RemoveFromRoot."
**Related:** Unreal garbage collection, UPROPERTY, UObject, memory leak
**Plain:** It pins an object in memory so the automatic cleanup leaves it alone, until you unpin it.
**Simple:** A do not discard sticker keeps an item from the weekly clean-out until you peel it off.

### TSharedPtr and TUniquePtr (Unreal smart pointers)
**Meaning:** Smart pointers for plain C++ objects, not UObjects. TSharedPtr counts owners and frees the object with the last one, and TUniquePtr has exactly one owner. UObjects rely on garbage collection instead.
**Usage:** "Don't wrap a UObject in TSharedPtr, use UPROPERTY."
**Related:** reference counting, Unreal garbage collection, TWeakPtr, ownership
**Plain:** These pointers clean up memory automatically, based on how many parts still need the object.
**Simple:** The last person to leave the meeting room turns off the light.

### delegates in Unreal C++ (dynamic multicast delegate)
**Meaning:** Type-safe callbacks that objects can bind to and fire. A dynamic multicast delegate, declared with a macro and marked BlueprintAssignable, allows many listeners, including Blueprint events, but is slower than native delegates.
**Usage:** "Broadcast OnHealthChanged and let the HUD bind to it instead of polling."
**Related:** event dispatcher, observer pattern, UPROPERTY, BlueprintImplementableEvent and BlueprintNativeEvent
**Plain:** They let one part of the game announce something happened, and any interested part reacts.
**Simple:** A school bell rings once, and every class that listens knows it is break time.

### Cast function (Unreal C++ Cast)
**Meaning:** A checked conversion between Unreal object types that returns the object as the requested class, or null if it isn't one. It depends on Unreal's reflection, and many casts to heavy Blueprints create hard references.
**Usage:** "Cast the overlapping actor to the player character and skip if it's null."
**Related:** Blueprint hard reference chain, interface, inheritance, Is Valid node
**Plain:** It asks whether a general object is really a specific kind, and gives it back only if so.
**Simple:** At a door you check whether the visitor is a delivery driver before handing them the package.

### Blueprint hard reference chain (Unreal Size Map, Reference Viewer)
**Meaning:** When one asset directly references another, both load together, and casting to a Blueprint can pull in a long chain of meshes, textures and sounds. Size Map and Reference Viewer reveal it, and soft references or interfaces break it.
**Usage:** "One cast to the boss pulls in 800 megabytes, check the Size Map."
**Related:** soft reference, Cast function, asset loading, memory budget
**Plain:** Loading one item can drag in many others it mentions, filling memory without you noticing.
**Simple:** Pulling one magnet from a drawer brings a whole string of paper clips with it.

### constructor crash (Unreal CDO pitfalls)
**Meaning:** Code in an Unreal C++ constructor also runs for the class default object at editor startup, when no world or game exists. Using gameplay objects there can crash the editor, so move such logic to BeginPlay.
**Usage:** "Editor crashes on startup because the constructor calls GetWorld, move it to BeginPlay."
**Related:** class default object, CreateDefaultSubobject, BeginPlay, null pointer
**Plain:** Setup code runs before the game exists, so asking for game things at that point can crash the program.
**Simple:** You can't ask the guests for drink orders while the restaurant is still only a blueprint.

### Intermediate and Saved folders (Unreal)
**Meaning:** Generated folders in an Unreal project: Intermediate holds build and project files, Saved holds logs, autosaves, config and crash data. Deleting Intermediate is safe after closing the editor. Saved can hold local settings and autosaves worth checking first.
**Usage:** "Delete Intermediate and Binaries and regenerate project files, the build is stale."
**Related:** .gitignore, Derived Data Cache, project files, version control
**Plain:** These folders are made automatically while working. Most of it can be rebuilt, but glance at saves and logs first.
**Simple:** Scrap paper in the workshop bin can go, but check for notes you still need before emptying it.

### unresolved external symbol (Unreal linker error)
**Meaning:** A linker error meaning code refers to something that has no compiled definition. In Unreal it often comes from a module missing in the Build.cs dependencies, a missing export macro or a function declared but never written.
**Usage:** "Unresolved external on the widget class, add UMG to the Build.cs dependencies."
**Related:** linker, Build.cs, module, compile error
**Plain:** The program mentions something the build can't find when putting the pieces together.
**Simple:** A recipe lists a sauce that isn't in the pantry, and no page explains how to make it.

### Unreal DefaultEngine.ini (config files)
**Meaning:** A text file in the project's Config folder holding engine settings such as rendering, maps and collision. The editor writes project settings into these ini files, which belong in version control, and platform files can override them.
**Usage:** "Two people changed DefaultEngine.ini, merge it by hand and check the collision channels."
**Related:** project settings, DefaultGame.ini, version control, console variables
**Plain:** It is a plain text list of the project's settings that the engine reads at startup.
**Simple:** A house rules sheet on the fridge that everyone follows, and one person can add a note for their room.

### Unreal console variables (r., t.MaxFPS)
**Meaning:** Named settings changed in the console while the game runs, such as r. variables for rendering or t.MaxFPS to cap frame rate. They help testing and can be set in config files for release.
**Usage:** "Type t.MaxFPS 30 to reproduce the bug at low frame rate."
**Related:** console command, DefaultEngine.ini, scalability settings, ProfileGPU
**Plain:** These are switches you type while the game runs to change how it behaves, for testing.
**Simple:** A hidden service menu on a TV lets a technician tweak the picture without reinstalling anything.

### ProfileGPU (Unreal GPU Visualizer)
**Meaning:** A console command that captures one frame and shows how long each rendering pass takes on the GPU, in a hierarchy. Older versions open the GPU Visualizer window, newer ones print the result to the log. Use it to find whether shadows, lighting, translucency or post effects are the cost.
**Usage:** "ProfileGPU shows shadow depths eating most of the frame, lower the cascade distance."
**Related:** GPU profiler, Unreal Insights, frame time, stat unit
**Plain:** It measures where the graphics card spends its time for one picture.
**Simple:** A stopwatch on each station of an assembly line shows which one is the bottleneck.

### View modes (Unreal Lit, Unlit, Wireframe, Shader Complexity)
**Meaning:** Viewport settings that show the scene differently for diagnosis: Lit is the normal look, Unlit removes lighting, Wireframe shows triangle edges and Shader Complexity colors expensive pixels from green to red and beyond.
**Usage:** "Switch to Shader Complexity, that smoke is glowing red from overdraw."
**Related:** overdraw, wireframe, lighting, ProfileGPU
**Plain:** They let you look at the level with different goggles to spot problems.
**Simple:** A doctor uses a normal look, an X-ray and a heat camera to learn different things about the same body.

### Collision presets (Unreal object and trace channels)
**Meaning:** Named settings on a component that say which object type it is and whether it blocks, overlaps or ignores each channel. Object channels classify bodies and trace channels serve queries, and projects can add custom ones.
**Usage:** "Set the pickup to OverlapAllDynamic so players walk through it."
**Related:** collision channel, Line Trace By Channel, overlap event, physics
**Plain:** They are ready-made rules for what bumps into what and what passes through.
**Simple:** A club's list says which guests may enter, who gets waved through and who is ignored.

### Line Trace By Channel (Unreal)
**Meaning:** A raycast from a start to an end point that reports the first blocking hit on a chosen trace channel, with location, normal and hit actor. Variants return all hits or sweep shapes, and debug drawing shows the ray.
**Usage:** "Line trace from the camera on the visibility channel and draw it for debugging."
**Related:** raycast, Collision presets, hit result, sweep
**Plain:** It draws an invisible line between two points and reports the first solid thing it touches.
**Simple:** A stretched string between two posts snags on the first thing in its way.

### Sphere Trace (Unreal shape trace)
**Meaning:** An Unreal query that sweeps a sphere from a start point to an end point and reports what it touches. Because it has thickness, it catches targets that a thin line trace would narrowly miss, which makes it common for melee swings and picking up objects.
**Usage:** "Swap the line trace for a sphere trace, players keep missing the pickup by a few pixels."
**Related:** line trace, collision channel, hit result, multi trace
**Plain:** The game pushes an invisible ball along a path and checks what it bumps into. It is more forgiving than checking along a thin line.
**Simple:** Finding a light switch in the dark with your whole palm instead of one fingertip.

### On Component Begin Overlap (Unreal)
**Meaning:** An Unreal event that fires when another object starts overlapping a particular component, such as a trigger box. Both sides need Generate Overlap Events turned on and collision settings that allow overlapping. It is typically used for pickups, doors and damage zones.
**Usage:** "The door's Begin Overlap never fires because the trigger has Generate Overlap Events switched off."
**Related:** On Component End Overlap, collision preset, trigger volume, On Component Hit
**Plain:** The game gets a signal the moment something enters an invisible area, and can then react, for example by opening a door.
**Simple:** A shop door chime rings when a customer steps through the doorway. Nothing stops them, the shop just notices.

### On Component Hit (Unreal Simulation Generates Hit Events)
**Meaning:** An Unreal event that fires when a component collides with something solid that blocks it. It delivers the impact point, surface normal and impulse. Physics-simulated bodies need Simulation Generates Hit Events enabled to report their collisions.
**Usage:** "Tick Simulation Generates Hit Events on the crate, otherwise it lands silently."
**Related:** On Component Begin Overlap, hit result, collision response, Physical Material
**Plain:** The game is told when two solid things bump into each other, including where and how hard, so it can play a sound or break something.
**Simple:** A knock on a wall that you can hear, as opposed to walking through an open curtain.

### Capsule Component (Unreal Character)
**Meaning:** The upright pill-shaped collision body that is the root of an Unreal Character. Movement, walls, stairs and floor checks all use this capsule, while the visible skeletal mesh is attached inside it and only follows along.
**Usage:** "The mesh clips through the doorframe because it sticks out past the capsule."
**Related:** Character Movement Component, Skeletal Mesh, collision preset, crouching
**Plain:** The character's real body for bumping into things is a simple invisible pill shape around the model.
**Simple:** A person inside an inflatable bumper ball: the ball hits the walls, not their elbows.

### Use Controller Rotation Yaw (Unreal Orient Rotation to Movement)
**Meaning:** Two Unreal settings that decide where a character faces. Use Controller Rotation Yaw turns it with the player's aim, as shooters want. Orient Rotation to Movement, on the movement component, turns it toward where it is running, as many third-person adventures want.
**Usage:** "Your hero moonwalks because Use Controller Rotation Yaw is still on while you expect them to face the running direction."
**Related:** control rotation, Character Movement Component, strafing, third-person camera
**Plain:** These switches decide whether the character looks where the camera looks or where their feet are taking them.
**Simple:** A security guard walking sideways while watching you, versus a jogger who always faces the way they run.

### Add Movement Input (Unreal)
**Meaning:** An Unreal call that tells a pawn which world direction to move and how strongly, usually every frame while a key or stick is held. A movement component then applies speed, acceleration and collision. A plain pawn without one ignores the input.
**Usage:** "Feed the stick's X and Y into Add Movement Input using the camera's forward and right vectors."
**Related:** Enhanced Input, Character Movement Component, control rotation, pawn
**Plain:** It is the game saying "try to walk this way". Another part of the character works out how the walking actually happens.
**Simple:** Pressing the gas pedal only says you want to go. The engine and the road decide how fast you get there.

### Launch Character (Unreal)
**Meaning:** An Unreal function that gives a Character a sudden velocity, used for jump pads, knockback and dashes. Options choose whether the new value replaces or adds to the existing horizontal and vertical speed, and the character usually goes into the falling state.
**Usage:** "The jump pad just calls Launch Character with Z override so every bounce reaches the same height."
**Related:** Character Movement Component, knockback, jump pad, root motion
**Plain:** It flings a character in a chosen direction, for example upward from a trampoline or backward from a blast.
**Simple:** A spring in a toy launcher: one push and the figure flies, then gravity takes over.

### Projectile Movement Component (Unreal)
**Meaning:** An Unreal component that moves an actor such as a bullet, rocket or grenade from its starting velocity. It handles gravity, bouncing and optional homing, so no custom movement code is needed.
**Usage:** "Give the grenade a Projectile Movement Component and tick Should Bounce."
**Related:** projectile, hitscan, homing missile, On Component Hit
**Plain:** A ready-made part that you attach to a thrown or fired object so it flies, falls and bounces by itself.
**Simple:** Like clipping a motor onto a toy rocket: you set how fast and how heavy, and it handles the flight.

### Child Actor Component (Unreal)
**Meaning:** An Unreal component that spawns and owns another actor as part of a parent actor. It is handy for a weapon rack or turret, but it is known for awkward behavior with editing, saving properties and networking, so many teams spawn and attach actors themselves.
**Usage:** "The turret values keep resetting inside the Child Actor Component, let's spawn it on Begin Play instead."
**Related:** actor, attachment, Blueprint, Spawn Actor
**Plain:** It puts one game object inside another. It is convenient, but it sometimes forgets settings or behaves oddly.
**Simple:** A drawer built into a desk: handy until you want to change or take out just the drawer.

### Possess and Unpossess (Unreal)
**Meaning:** Possess connects a player or AI controller to a pawn so it can drive it, and Unpossess releases it. Switching from walking to driving a car is usually done by possessing the vehicle pawn and later possessing the character again.
**Usage:** "On exit, place the character beside the door and possess it again."
**Related:** Player Controller, AI Controller, pawn, Game Mode
**Plain:** The player's controls are moved from one body to another, for example from the hero into a car.
**Simple:** One driver getting out of a car and onto a bike: same person in charge, different thing being steered.

### Save Game object (Unreal USaveGame)
**Meaning:** A class in Unreal that you subclass to hold the data worth keeping, such as inventory and progress. The object is written to a named slot and loaded back later. Only the values you copy into it are stored, not the running world.
**Usage:** "Add the quest flags to the SaveGame class and write the slot asynchronously after each checkpoint."
**Related:** save slot, serialization, autosave, Game Instance
**Plain:** A form where the game writes down what it must remember, then files it on the disk until next time.
**Simple:** Notes you take before pausing a board game so you can set it up the same way tomorrow.

### Level streaming volumes (Unreal sublevels)
**Meaning:** Invisible boxes in Unreal that load or hide a sublevel depending on where the player's view is. They split a large map into parts that come into memory only when needed. World Partition has taken over this job in many newer open-world projects.
**Usage:** "The cave sublevel pops in late, make its streaming volume bigger."
**Related:** level streaming, World Partition, persistent level, loading screen
**Plain:** The game only loads the parts of the world near you, and marked zones tell it when to fetch the next part.
**Simple:** Motion sensor lights in a long hallway that switch on just before you reach the next stretch.

### Open Level (Unreal level travel)
**Meaning:** An Unreal call that leaves the current map and loads another one. Actors in the old world are destroyed, so anything that must survive, such as score or inventory, has to live in the Game Instance or a save file. In multiplayer it disconnects you from the server session.
**Usage:** "The ammo resets after Open Level because it only lived on the character."
**Related:** Game Instance, seamless travel, loading screen, level streaming
**Plain:** The game closes the current area and opens a new one. Things that aren't packed away first are forgotten.
**Simple:** Moving out of a hotel room: whatever you didn't put in your suitcase stays behind.

### seamless travel (Unreal)
**Meaning:** Unreal's way for a multiplayer server to change maps without disconnecting the players. Everyone passes through a small transition map while the next one loads in the background, and selected actors and player data can be carried over.
**Usage:** "Enable seamless travel in the Game Mode so the lobby doesn't kick everyone between matches."
**Related:** Open Level, transition map, Game Mode, Player State
**Plain:** The group moves to the next stage of an online game together, without anyone having to reconnect.
**Simple:** Changing carriages on a moving train instead of getting off and buying a new ticket.

### Landscape (Unreal)
**Meaning:** Unreal's terrain system for large outdoor ground. A heightmap defines hills and valleys, sculpting tools reshape it, material layers paint the surface, and it is split into components with level of detail for performance.
**Usage:** "Import the heightmap as a Landscape and then hand-sculpt the riverbed."
**Related:** heightmap, Foliage Mode, landscape layers, World Partition
**Plain:** It is the tool for making the ground of a large game world: you raise mountains, dig valleys and paint the surface.
**Simple:** Shaping a sandbox with your hands and then sprinkling grass and gravel on top.

### Foliage Mode (Unreal)
**Meaning:** An Unreal editor mode for painting many copies of meshes, such as trees, grass and rocks, onto surfaces with a brush. Density, random scale and alignment are set per type, and the copies are drawn as instances to save performance.
**Usage:** "Paint the pines in Foliage Mode and raise the cull distance for the big ones."
**Related:** Landscape, instanced static mesh, cull distance, procedural content generation
**Plain:** A brush that stamps trees and plants into the world, so nobody has to place thousands of them one by one.
**Simple:** Using a spray can of forest: sweep over a hill and dozens of slightly different trees appear.

### Unreal Water plugin
**Meaning:** An Unreal plugin that creates rivers, lakes and oceans by drawing splines. It shapes the Landscape around the water, renders waves and provides buoyancy for floating objects. Check its support on your target platforms before building a game around it.
**Usage:** "Draw the river with the Water plugin and let it carve the banks into the landscape."
**Related:** spline, Landscape, buoyancy, water shader
**Plain:** An add-on where you draw a line or outline and get a river or lake with moving water.
**Simple:** Tracing a stream on a map with a pencil and having the valley and water appear along the line.

### Sky Atmosphere (Unreal)
**Meaning:** An Unreal component that calculates the sky from how light scatters in air. As the sun light rotates, sky color, sunsets and distant haze update on their own, and the settings can describe a thin or alien atmosphere.
**Usage:** "Just rotate the directional light, Sky Atmosphere will give you the orange horizon."
**Related:** Directional Light, Sky Light, volumetric clouds, exponential height fog
**Plain:** The sky is computed instead of being a painted picture, so it turns red in the evening by itself.
**Simple:** A glass of slightly milky water that changes color as you move a flashlight around it.

### Sky Light real time capture (Unreal)
**Meaning:** A Sky Light option that keeps recapturing the sky, atmosphere and clouds while the game runs, so the soft ambient light and reflections match the current time of day. The work is spread over frames to limit its cost.
**Usage:** "Shadows stay bright blue at night, turn on real time capture on the Sky Light."
**Related:** Sky Light, Sky Atmosphere, day and night cycle, reflection capture
**Plain:** The glow coming from the sky updates as the day goes on, so evening scenes aren't still lit like noon.
**Simple:** Re-checking the window throughout the day to decide how bright the room should be, instead of relying on a morning photo.

### Material Editor (Unreal)
**Meaning:** Unreal's node-based editor where artists build surface looks by connecting textures, values and math into inputs such as base color, roughness and emissive. The graph is turned into shader code automatically.
**Usage:** "Open it in the Material Editor and multiply the emissive by a scalar parameter."
**Related:** Material Instance, shader, PBR, texture sample
**Plain:** A visual workshop for deciding how something looks, such as shiny metal or rough wood, by wiring boxes together.
**Simple:** A soundboard for surfaces: plug sources together and turn the values until it looks right.

### Material Instance (Unreal)
**Meaning:** A variation of an Unreal material that changes only its exposed parameters, such as color or texture. It usually reuses the parent's compiled shaders, so making one is quick, and many objects can look different from one master material.
**Usage:** "Don't duplicate the material, make an instance and swap the albedo texture."
**Related:** master material, material parameter, Dynamic Material Instance, static switch parameter
**Plain:** A copy of a look where you only change a few settings, such as making the same plastic red or blue.
**Simple:** One T-shirt pattern sewn in several colors: you don't redesign the shirt each time.

### Dynamic Material Instance (Unreal MID)
**Meaning:** A material instance created while the game runs, so code or Blueprints can change its parameters live. It is used for damage flashes, dissolves, health glows and player colors, and each object that needs its own value gets its own instance.
**Usage:** "Create the MID once on Begin Play and just set the hit flash value on damage."
**Related:** Material Instance, scalar parameter, Timeline, hit flash
**Plain:** A surface look the game can change on the fly, for example making an enemy flash white when hit.
**Simple:** A lamp with a dimmer you can turn during the show, unlike a poster that is already printed.

### static switch parameter (Unreal)
**Meaning:** A material option that turns a branch of the graph on or off at compile time. The unused branch costs nothing at runtime, but each combination in use creates another shader variant, which adds compile time and memory. It can't be changed during play.
**Usage:** "Five static switches means a pile of permutations, do we need all of them?"
**Related:** shader permutation, Material Instance, Material Editor, compile time
**Plain:** A checkbox that builds a different version of a surface look in advance. It can't be flipped while playing.
**Simple:** Ordering a car with or without a sunroof: decided at the factory, not while driving.

### Compiling Shaders (Unreal waiting message)
**Meaning:** The message shown while Unreal turns materials into programs for the graphics card. A new project, engine upgrade or changed base material can queue thousands of shaders, which keeps the CPU busy and leaves some surfaces as placeholders until done.
**Usage:** "Give it a while, it's compiling shaders after the engine update."
**Related:** shader compilation, Derived Data Cache, shader permutation, WorldGridMaterial
**Plain:** The editor is preparing the instructions your graphics card needs to draw each surface. It is slow the first time and faster afterwards.
**Simple:** Cooking a week of meals on Sunday: a long wait once, then everything is quick to serve.

### WorldGridMaterial (Unreal missing material)
**Meaning:** Unreal's default grey checkered material. It appears when a mesh has no material assigned, the assigned one can't be loaded, or it fails to compile for the current use. Seeing it in a build usually points to a missing asset or a usage flag.
**Usage:** "The rocks are WorldGridMaterial in the packaged build, check the log for the failed material."
**Related:** default material, missing reference, material usage flags, Compiling Shaders
**Plain:** The grey checker pattern is the game's stand-in when it can't show the real surface.
**Simple:** A "photo not available" picture on a shop page: something belongs there but didn't arrive.

### Texture Group and LOD Bias (Unreal texture settings)
**Meaning:** Per-texture settings that control memory use. The texture group assigns a category, such as world or UI, with shared limits that can differ per platform. LOD Bias drops the highest resolution levels of a single texture.
**Usage:** "That crate doesn't need full resolution, set LOD Bias to 1 and check its texture group."
**Related:** mipmaps, texture streaming, device profile, texture compression
**Plain:** These settings decide how large and detailed each picture in the game may be, so memory isn't wasted on small things.
**Simple:** Printing passport photos small and posters big, according to a rule for each kind.

### texture streaming pool over budget (Unreal warning)
**Meaning:** An on-screen warning that the textures wanted for the current view need more memory than the streaming pool allows, so some appear blurry. Fixes include smaller textures, compression and sensible mip settings, or a larger pool if the hardware has room.
**Usage:** "Texture streaming pool over budget again, someone imported huge textures for the pebbles."
**Related:** texture streaming, mipmaps, Texture Group and LOD Bias, VRAM
**Plain:** The game has set aside a limited amount of memory for pictures, and the scene is asking for more than that.
**Simple:** A bookshelf that is full: either get thinner books or a bigger shelf.

### Lumen software vs hardware ray tracing (Unreal)
**Meaning:** The two ways Unreal's Lumen traces rays for lighting and reflections. Software tracing works against simplified distance field versions of the scene and runs on more hardware. Hardware tracing uses the GPU's ray tracing units against triangles, giving more accuracy at a usually higher cost.
**Usage:** "Use hardware ray tracing for sharp mirrors on high-end, software for everyone else."
**Related:** Lumen, mesh distance field, ray tracing, global illumination
**Plain:** One method estimates light using a rough model of the world. The other uses special graphics card hardware for a closer, costlier result.
**Simple:** Judging a shadow from a clay mock-up of a room versus measuring the real furniture.

### Nanite limitations (Unreal Nanite fallback mesh)
**Meaning:** Nanite renders very detailed geometry, but not every material type, deformation or platform is supported, for example translucent materials. Unreal also keeps a simpler fallback mesh, used where Nanite can't render and for things such as complex collision.
**Usage:** "The collision feels off because it uses the Nanite fallback mesh, lower its error setting."
**Related:** Nanite, level of detail, complex collision, overdraw
**Plain:** The automatic detail system has cases it can't handle, so a lower-detail copy of the model is kept for those.
**Simple:** A lift that can't take oversized furniture: the building still has stairs for that.

### Skeletal Mesh asset and Skeleton (Unreal)
**Meaning:** In Unreal, the Skeletal Mesh is the visible model bound to bones, while the Skeleton asset records the bone hierarchy. Meshes that share a Skeleton can reuse the same animations, and differing ones need retargeting.
**Usage:** "Import the new armor onto the existing Skeleton so it can play all our animations."
**Related:** IK Retargeter, Animation Blueprint, skinning, Mannequin
**Plain:** One file is the character's body and another is the list of bones inside. Characters with matching bones can share movements.
**Simple:** Different puppet costumes on the same wire frame all dance the same way.

### Anim Montage slots (Unreal)
**Meaning:** Named entry points in an Animation Blueprint where montages are played over the normal animation. With a slot plus a per-bone blend, a character can swing a sword with the upper body while the legs keep running.
**Usage:** "The reload freezes the legs, play the montage in an upper body slot."
**Related:** Animation Montage, Layered blend per bone, Animation Blueprint, root motion
**Plain:** They are labeled openings where a special move, like an attack, is dropped on top of walking or running.
**Simple:** Waving while you walk: your arm follows one instruction and your legs carry on with another.

### Linked Anim Layers (Unreal)
**Meaning:** An Unreal feature where an Animation Blueprint defines named layers whose content is supplied by other Animation Blueprints, swappable at runtime. A character can load a rifle or sword set when equipping, without one huge graph holding every weapon.
**Usage:** "Each weapon ships its own linked layer, the base AnimBP never changes."
**Related:** Animation Blueprint, Animation Layer Interface, animation state graph, weapon switching
**Plain:** The character keeps one basic movement setup and plugs in a different module for each kind of weapon.
**Simple:** A power drill with swappable heads: the motor stays, the working end changes.

### Mannequin (Unreal Manny and Quinn)
**Meaning:** Unreal's stock humanoid character and skeleton, shipped with templates. The UE5 versions are called Manny and Quinn. Developers use them for prototypes and as a common source skeleton when retargeting animations to their own characters.
**Usage:** "Block out the combat on Manny and swap in the real hero mesh later."
**Related:** Skeletal Mesh asset and Skeleton, IK Retargeter, Unreal templates, placeholder art
**Plain:** A ready-made stand-in figure you can move around before your own characters exist.
**Simple:** The crash test dummy of game making: plain looking, but great for trying out movement.

### Niagara system and emitter (Unreal Niagara modules)
**Meaning:** In Niagara, an emitter produces one kind of particle, and a system combines emitters into a whole effect. Each emitter is a stack of modules for spawning, initializing, updating and rendering, run from top to bottom.
**Usage:** "The explosion system has separate emitters for sparks, smoke and the flash."
**Related:** Niagara, particle, emission rate, Niagara Fluids
**Plain:** An effect is a bundle of small generators, each making one ingredient such as sparks or smoke.
**Simple:** A fireworks show: each launcher fires one kind of rocket, and together they make the display.

### Niagara Fluids (Unreal)
**Meaning:** An Unreal plugin that simulates gas and liquid inside Niagara, producing smoke, fire and splashes that react to the scene in real time. It is costly, so many games use it for hero moments or bake the result into textures.
**Usage:** "Simulate the torch with Niagara Fluids once and bake it to a flipbook."
**Related:** Niagara, fluid simulation, flipbook, volumetric rendering
**Plain:** An add-on that calculates how smoke and water actually flow instead of playing a fixed animation.
**Simple:** Stirring cream into coffee: every swirl is worked out as it happens, not drawn beforehand.

### Physical Material (Unreal)
**Meaning:** An Unreal asset describing how a surface behaves physically, with friction, restitution and density, plus a surface type. Game code reads the surface type from a hit to choose footstep sounds, bullet holes and impact effects.
**Usage:** "The metal floor plays dirt footsteps, its Physical Material has no surface type set."
**Related:** surface type, hit result, friction, footstep system
**Plain:** A label that tells the game what something is made of, so ice is slippery and wood sounds like wood.
**Simple:** Tapping a table and a pillow: the sound and feel tell you what each is made of.

### Chaos Cloth (Unreal)
**Meaning:** Unreal's cloth simulation for capes, skirts and loose clothing. Parts of a character's mesh are marked and painted with how far they may move, and they then swing and collide with the body using simplified shapes.
**Usage:** "The cape cuts through the legs, add collision capsules to the cloth setup."
**Related:** Chaos physics, physics asset, Skeletal Mesh, wind
**Plain:** It makes clothing flap and fold as a character moves, instead of staying stiff.
**Simple:** A flag that is nailed along one edge and free to flutter everywhere else.

### Chaos Vehicles (Unreal)
**Meaning:** Unreal's plugin for wheeled vehicles on the Chaos physics engine. It models wheels, suspension, engine torque, gears and steering, and needs a rigged vehicle mesh and tuning to feel arcade-like or realistic.
**Usage:** "The buggy flips on every turn, lower the center of mass in Chaos Vehicles."
**Related:** Chaos physics, suspension, torque curve, center of mass
**Plain:** A ready-made set of parts for building drivable cars, with wheels, springs and an engine.
**Simple:** A model car kit: the axles and springs are supplied, and you adjust how it drives.

### Widget Blueprint (Unreal)
**Meaning:** The Unreal asset for building a screen or UI element with UMG. A designer view arranges buttons, text and images, and a graph view holds the logic. One widget can be nested inside others and reused.
**Usage:** "Make the health bar its own Widget Blueprint so the HUD and party frames can share it."
**Related:** UMG, HUD, Create Widget and Add to Viewport, anchors
**Plain:** A file where you design a menu or on-screen display by dragging pieces into place and saying what they do.
**Simple:** Laying out a poster with movable cutouts, then deciding what happens when someone presses one.

### widget binding cost (Unreal property binding)
**Meaning:** The performance price of binding a UMG property, such as a text or progress bar, to a function. The function is evaluated every frame even when nothing changed, so many bindings add up. Updating widgets only when a value changes is cheaper.
**Usage:** "Replace that health binding with an event dispatcher, it runs every frame for no reason."
**Related:** Widget Blueprint, event dispatcher, tick, Unreal Insights
**Plain:** Some menu elements keep asking "has it changed?" many times a second, which wastes effort.
**Simple:** Checking the mailbox every few seconds instead of waiting for the doorbell.

### Widget Component (Unreal)
**Meaning:** A component that places a UMG widget on an actor in the game world, drawn either as a surface in 3D space or flat on the screen at that position. It is used for name tags, enemy health bars and in-world control panels.
**Usage:** "Put the health bar on a Widget Component in screen space so it always faces the player."
**Related:** Widget Blueprint, billboard, Widget Interaction Component, diegetic UI
**Plain:** It sticks a piece of menu or a label onto something in the game world, such as a name above a head.
**Simple:** A price tag tied to an item in a shop, moving wherever the item goes.

### Create Widget and Add to Viewport (Unreal)
**Meaning:** The two usual steps to show UI in Unreal: Create Widget builds an instance of a Widget Blueprint, and Add to Viewport puts it on screen. Keep the reference so you can remove it later instead of creating duplicates.
**Usage:** "Every press of Escape adds another pause menu, check whether the widget already exists before creating it."
**Related:** Widget Blueprint, Player Controller, input mode, HUD
**Plain:** First the game makes the menu, then it hangs it on the screen. Without the second step you see nothing.
**Simple:** Printing a sign and then actually taping it to the window.

### Editor Utility Widget (Unreal)
**Meaning:** A widget that runs inside the Unreal editor as a custom tool window. Built with UMG and Blueprints, it automates chores such as batch renaming assets or placing props, and is not part of the shipped game.
**Usage:** "I made an Editor Utility Widget with one button that fixes the naming of selected textures."
**Related:** Widget Blueprint, Unreal Python scripting, editor tools, Blueprint
**Plain:** Your own small control panel inside the game-making program that saves repetitive clicking.
**Simple:** Building a custom jig in a workshop so the same cut takes one motion.

### Unreal Python scripting
**Meaning:** Using Python inside the Unreal editor, through a plugin, to automate content work such as importing files, renaming assets, setting properties and generating reports. It is an editor tool and does not run gameplay in packaged games.
**Usage:** "A short Python script can set compression on all those normal maps."
**Related:** Editor Utility Widget, commandlet, asset pipeline, batch processing
**Plain:** Small programs written in the Python language that do boring editing jobs for you.
**Simple:** A label maker that marks hundreds of boxes from a list while you do something else.

### Packaging (Unreal Package Project)
**Meaning:** Producing a standalone Unreal game for a target platform. The process compiles code, cooks content into platform formats, collects it into archives and writes a runnable build, in a configuration such as Development or Shipping.
**Usage:** "It works in the editor, but package it before you call it done."
**Related:** cooking, Cook failed, Shipping build, pak files
**Plain:** Turning your project into a finished game that runs on its own, without the editing program.
**Simple:** Boxing up a homemade board game so a friend can play it without your workbench.

### Cook failed (Unreal cook errors)
**Meaning:** A packaging stop while Unreal converts assets for a platform. Typical causes are broken references, Blueprints that don't compile, corrupted assets or editor-only things used in game code. The first real error in the log usually matters more than the final summary.
**Usage:** "Cook failed, scroll up in the log to the first Error line."
**Related:** cooking, Packaging, missing reference, Fix Up Redirectors
**Plain:** The step that prepares the game's content hit something broken and gave up.
**Simple:** A printer jamming halfway through a booklet: find the page that caught, not just the warning light.

### pak files (Unreal pak, IoStore)
**Meaning:** Archive containers holding a packaged Unreal game's cooked content. With IoStore enabled, most assets go into .ucas and .utoc files alongside the .pak files, which improves loading. Splitting content into chunks supports patches and downloadable add-ons.
**Usage:** "Put the winter event in its own chunk so the patch only ships a new pak."
**Related:** cooking, chunking, patching, downloadable content
**Plain:** The game's pictures, sounds and levels are bundled into a few large files instead of thousands of small ones.
**Simple:** Moving house with a few labeled crates instead of carrying every object separately.

### Unreal crash report (UE crash reporter, callstack)
**Meaning:** The window and files Unreal produces after a crash, with an error message, a callstack, logs and a memory dump. With matching debug symbols, the callstack shows which functions were running, which points to the faulty code or system.
**Usage:** "Send me the crash folder from Saved, the callstack ends in our inventory code."
**Related:** callstack, debug symbols, minidump, access violation
**Plain:** When the game crashes, it writes down what it was doing at that moment so someone can find the cause.
**Simple:** The flight recorder of a plane: read afterwards to see the last things that happened.

### D3D device lost (Unreal GPU crash)
**Meaning:** A crash where the graphics device stops responding or is reset by the system. Causes include very long GPU work, driver bugs, unstable overclocks, running out of video memory or a faulty shader. GPU crash debugging tools and updated drivers help narrow it down.
**Usage:** "Device lost only on the boss fight, probably one of those heavy effects timing out."
**Related:** GPU hang, TDR, graphics driver, Unreal crash report
**Plain:** The graphics card stopped answering, so the game had to close.
**Simple:** A phone call that goes dead mid-sentence: the other side may be overloaded or the line faulty.

### Fix Up Redirectors (Unreal)
**Meaning:** A Content Browser cleanup for redirectors, the small placeholder files left when an asset is moved or renamed. It updates referencing assets to the new path and deletes placeholders that are no longer needed, preventing stale and confusing references.
**Usage:** "Fix up redirectors on the folder before you commit that reorganization."
**Related:** asset reference, redirector, source control, Migrate tool
**Plain:** After you move files around, forwarding notes are left behind. This updates everyone to the new address and removes the notes.
**Simple:** After moving, telling all your contacts the new address so mail forwarding can end.

### Migrate tool (Unreal)
**Meaning:** The Asset Actions command that copies selected assets and everything they depend on into another project's Content folder, keeping references intact. Check the dependency list first, since one asset can pull in far more than expected.
**Usage:** "Migrate the door Blueprint, don't drag the files over in Explorer."
**Related:** asset dependency, Reference Viewer, Content Browser, Fix Up Redirectors
**Plain:** A safe way to carry game files to another project together with everything they need to work.
**Simple:** Lending a lamp along with its bulb, plug adapter and shade, so it works at the other house.

### Unreal templates (First Person, Third Person template)
**Meaning:** Starter projects offered when creating a new Unreal project, with a playable character, camera, input and a test level already set up. They are useful for learning and prototyping, and most games replace large parts later.
**Usage:** "Start from the Third Person template and get the grappling hook working first."
**Related:** Mannequin, prototype, Enhanced Input, Game Mode
**Plain:** Ready-made starting points where you can already walk around, so you don't begin with an empty screen.
**Simple:** A cake mix: the base is done and you add your own filling.

### Unreal plugins (.uplugin files)
**Meaning:** Self-contained packages of code, content or both that add features to Unreal and can be enabled per project. The .uplugin file describes the name, modules and supported settings. Code plugins must be built for the engine version used.
**Usage:** "Move the dialogue system into a plugin so the next game can reuse it."
**Related:** module, Fab, engine version, source build of Unreal
**Plain:** Add-ons that give the engine or your game extra abilities and can be switched on or off.
**Simple:** An attachment for a kitchen mixer: clip it on when you need pasta, leave it off otherwise.

### source build of Unreal (Setup.bat, GenerateProjectFiles)
**Meaning:** Compiling the Unreal engine yourself from its source code instead of installing a prebuilt version. On Windows you run Setup.bat, then GenerateProjectFiles, then build. It allows engine changes and dedicated server targets, at the cost of disk space and long compiles.
**Usage:** "We need a source build, the dedicated server target won't compile with the launcher version."
**Related:** launcher build, dedicated server, compile time, Rider and Visual Studio for Unreal
**Plain:** Building the game-making program from its raw code, so you are able to change how it works inside.
**Simple:** Assembling a bike from parts: slower than buying one, but you can swap anything.

### Rider and Visual Studio for Unreal (Unreal IDE setup)
**Meaning:** The two code editors commonly used for Unreal C++, mostly on Windows. They build the project, attach a debugger and navigate engine code. Setup means installing the C++ workload or toolchain that your engine version expects.
**Usage:** "Set the configuration to Development Editor in your IDE before hitting build."
**Related:** IDE, debugger, Live Coding, Unreal Build Tool
**Plain:** The programs developers write and fix game code in. They need the right extra parts installed to work with Unreal.
**Simple:** A workbench with the right tools laid out: the project fits on either, once it is set up.

### World Partition minimap and HLOD build (Unreal builder commandlets)
**Meaning:** Offline jobs that process a large World Partition map without working in the open editor. Builder commandlets can generate the minimap image and the HLOD stand-ins for distant areas, often on a build machine overnight.
**Usage:** "Distant hills are missing, the nightly HLOD build hasn't run since we changed that region."
**Related:** World Partition, HLOD, commandlet, build farm
**Plain:** Automatic jobs that prepare the overview map and the simplified faraway scenery of a huge world.
**Simple:** Drawing the tourist map and painting the backdrop overnight so they are ready when visitors arrive.

### Gauntlet (Unreal test automation)
**Meaning:** An Unreal framework that launches packaged builds or the editor, runs test scenarios across clients and servers, watches for crashes and timeouts and collects the results. It is driven by the automation tool, often from continuous integration.
**Usage:** "Gauntlet boots a server and four clients and fails the run if any of them crashes."
**Related:** Unreal Automation Spec, continuous integration, smoke test, build verification
**Plain:** A system that starts the game by itself, puts it through checks and reports what broke.
**Simple:** A robot inspector that switches on every machine in the morning and notes which ones stop.

### Unreal Automation Spec (automation tests)
**Meaning:** A style of writing Unreal automation tests in C++ using Describe and It blocks, with setup and cleanup steps around them. The tests run from the editor or command line and check that game code behaves as stated.
**Usage:** "Add a spec that it refuses to equip an item when the inventory is empty."
**Related:** unit testing, Gauntlet, functional testing, regression test
**Plain:** Written checks in the form "this thing should do that", which the computer runs to catch mistakes.
**Simple:** A checklist before a trip: tickets present, passport valid, stove off, each one answered yes or no.

### Zen Server (Unreal Zen storage)
**Meaning:** A storage service that Unreal uses to hold derived data and cooked output. It runs locally or shared on a network, so data built once can be reused and transferred incrementally instead of being written as many loose files.
**Usage:** "Point the team at the shared Zen server so not everyone rebuilds the same data."
**Related:** Derived Data Cache, cooking, build farm, incremental build
**Plain:** A storehouse for prepared game content, so the slow preparation isn't repeated over and over.
**Simple:** A shared freezer of ready-made sauce: one person cooks it and everyone takes what they need.

### Unreal replays (Replay System, DemoNetDriver)
**Meaning:** Unreal's recording of a session as the replicated network data, played back by reconstructing the world instead of storing video. Viewers can move the camera freely. Things that aren't replicated are missing, and recordings may break after game updates.
**Usage:** "The muzzle flash is missing in the replay because it was only spawned locally."
**Related:** replication, DemoNetDriver, kill cam, spectator mode
**Plain:** The game saves what happened, not a video of it, and can act it out again from any angle.
**Simple:** Recording the moves of a chess match so you can replay it and view the board from either side.
