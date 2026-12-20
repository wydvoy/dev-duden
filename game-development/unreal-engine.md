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
