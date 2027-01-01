# Game programming

Code concepts used in every kind of game.

### game loop (main loop)
**Meaning:** The cycle that keeps a game running: read input, update the game state and draw a frame, over and over until exit. Engines run it for you and call your code at fixed points within it.
**Usage:** "Don't wait in a while loop for the key press, you'll block the game loop and freeze everything."
**Related:** delta time (dt, frame time step), update order (execution order), callback (engine callback)
**Plain:** The repeating cycle in which a game checks what you did, works out what happens and shows it, many times a second.
**Simple:** A flip book: each page is drawn a little differently from the last, and flipping fast makes it move.

### delta time (dt, frame time step)
**Meaning:** The time elapsed since the previous frame. Multiplying speeds and timers by it makes movement depend on seconds rather than on how many frames were drawn. Values that are already per-frame, such as mouse movement, shouldn't be scaled again.
**Usage:** "Multiply the speed by delta, or players on a fast monitor run twice as fast."
**Related:** frame-rate independence (FPS-independent movement), game loop (main loop), variable timestep
**Plain:** How long the last picture took, so things move the same distance per second on any computer.
**Simple:** A walker who takes fewer but longer steps still covers the same ground in a minute.

### accumulator (timestep accumulator)
**Meaning:** A variable that collects elapsed frame time and is spent in fixed-size physics steps: while it holds at least one step, simulate and subtract. The leftover carries to the next frame and can be used to interpolate rendering.
**Usage:** "Add the frame time to the accumulator, then step physics until less than one tick remains."
**Related:** delta time (dt, frame time step), spiral of death (timestep spiral), variable timestep
**Plain:** A store of unused time that decides how many equal physics updates to run now.
**Simple:** Coins going into a jar: every time there is enough for a bus ticket you take one ride, and the change stays.

### spiral of death (timestep spiral)
**Meaning:** A failure where simulating a fixed step takes longer than the time it represents. Each frame then owes more steps than the last and the game grinds to a halt. Capping steps per frame prevents it, at the cost of slowing game time.
**Usage:** "Cap it at five physics steps per frame, or one hitch sends us into a spiral of death."
**Related:** accumulator (timestep accumulator), delta time (dt, frame time step), frame budget
**Plain:** The game falls behind, tries to catch up by doing extra work, and falls even further behind.
**Simple:** Someone washing dishes gets more dirty plates per minute than they can clean, so the pile only grows.

### variable timestep
**Meaning:** Updating the simulation with whatever duration the last frame took. It is simple and smooth for visuals, but physics results change with frame rate, long hitches can push objects through walls and replays won't match.
**Usage:** "The jump height changes at 30 FPS because physics runs on a variable timestep."
**Related:** delta time (dt, frame time step), accumulator (timestep accumulator), frame-rate independence (FPS-independent movement)
**Plain:** Each update covers a different slice of time, depending on how fast the computer is at that moment.
**Simple:** Measuring a walk with steps of random length: sometimes one giant step carries you right over a puddle or a fence.

### frame-rate independence (FPS-independent movement)
**Meaning:** Making the game behave the same whether it renders 30 or 240 frames per second, by scaling with delta time, running physics in fixed steps and using frame-rate-aware smoothing. FPS means frames per second.
**Usage:** "Test with the frame cap at 30 and at 144, the dash distance should match."
**Related:** delta time (dt, frame time step), accumulator (timestep accumulator), frame-rate-independent smoothing (exponential decay smoothing, damped lerp)
**Plain:** A game runs at the same speed on a slow computer and a fast one.
**Simple:** A song lasts three minutes whether the music player's screen refreshes often or rarely.

### observer pattern (publish-subscribe in games)
**Meaning:** Objects announce that something happened and interested listeners react, without the sender knowing who they are. A health component can emit a change and the UI, audio and achievements respond. Listeners must unsubscribe when destroyed.
**Usage:** "Don't make the player update the HUD directly, fire a health changed event and let the HUD listen."
**Related:** event (gameplay event), event bus (signal bus, global events), callback (engine callback)
**Plain:** One part of the game says "this happened" and any other part that cares can respond.
**Simple:** A school bell rings without knowing who hears it, and each class does its own thing in response.

### singleton (game manager singleton)
**Meaning:** A class with one instance reachable from anywhere, often used for audio, saving or game state. It is convenient, but creates hidden dependencies, order-of-startup problems and trouble in tests or scene reloads.
**Usage:** "Everything talks to GameManager, that singleton is doing way too much."
**Related:** service locator (game services registry), dependency injection in games (DI), event bus (signal bus, global events)
**Plain:** One central object that the whole game can reach. It is handy but easy to overload.
**Simple:** One drawer everyone in the house uses for everything: easy to find at first, then a tangle.

### event bus (signal bus, global events)
**Meaning:** A shared hub where systems publish and subscribe to named events, so senders and receivers never reference each other. It keeps systems decoupled, but overuse makes it hard to see who reacts to what and in which order.
**Usage:** "Emit enemy_died on the bus, the quest system and the score can both pick it up."
**Related:** observer pattern (publish-subscribe in games), event (gameplay event), singleton (game manager singleton)
**Plain:** A central notice point where parts of the game post news and others listen for the news they care about.
**Simple:** A bulletin board in a hallway: people pin notes there without knowing who will read them.

### command pattern (input command objects)
**Meaning:** Turning an action into an object with its data, which can be queued, logged, undone or sent over the network. Input maps to commands, so the same unit code serves players, AI and replays.
**Usage:** "Make each move a command object and undo in the puzzle comes almost for free."
**Related:** input buffering (action queueing), strategy pattern in games (swappable behavior), object serialization (saving object data)
**Plain:** Writing each action down as a small note that can be carried out, saved or reversed.
**Simple:** Waiters writing orders on slips: slips can be lined up, canceled or checked later.

### factory pattern (spawn factory)
**Meaning:** Code whose job is creating objects from a type or ID, handling setup, data lookup and pooling in one place. Callers ask for "goblin" without knowing which scene, prefab or class that means.
**Usage:** "Spawn through the factory so every enemy gets its stats and health bar the same way."
**Related:** object instance (instance), object pooling, dependency injection in games (DI)
**Plain:** One place in the code that builds new enemies or items when asked.
**Simple:** At a sandwich counter you say the name on the menu, and the person behind it knows what goes in.

### service locator (game services registry)
**Meaning:** A registry that code asks for a service, such as audio or saving, by type or name. It allows swapping implementations, for example a silent audio service in tests, but still hides which systems a class needs.
**Usage:** "Register a fake save service in the locator and the tests won't touch the disk."
**Related:** singleton (game manager singleton), dependency injection in games (DI), interface in game code (IDamageable, interactable interface)
**Plain:** A lookup desk where parts of the game ask for the tool they need.
**Simple:** A hotel front desk: ask for a taxi and they provide one, and you don't care which company.

### dependency injection in games (DI)
**Meaning:** Handing an object the things it needs through parameters, setup methods or editor-assigned references, instead of letting it find them itself. It makes requirements visible and testing easier. Assigning references in an editor inspector is a simple form.
**Usage:** "Pass the inventory into the shop UI on setup instead of searching the scene for it."
**Related:** service locator (game services registry), singleton (game manager singleton), component (object component)
**Plain:** Giving a part of the game what it needs, rather than having it go looking.
**Simple:** Handing a painter the brush and paint, instead of letting them search your whole garage.

### flyweight pattern (shared instance data)
**Meaning:** Storing data that is identical across many objects, such as mesh, textures and base stats, once and referencing it, while each instance keeps only what differs, such as position and current health.
**Usage:** "Move the orc's base stats into a shared asset, five hundred copies don't each need them."
**Related:** object instance (instance), instancing, ScriptableObject
**Plain:** Many look-alike things share one description and only remember their own differences.
**Simple:** A choir reads from one big song sheet on the wall, and each singer only remembers their own place to stand.

### strategy pattern in games (swappable behavior)
**Meaning:** Putting alternative behaviors, such as movement or targeting styles, behind a common interface so an object can be given one and switch at runtime. It replaces long if chains and deep subclass trees.
**Usage:** "Give the turret a targeting strategy: nearest, weakest or first, and the player picks."
**Related:** interface in game code (IDamageable, interactable interface), component (object component), command pattern (input command objects)
**Plain:** The same character can be handed a different way of doing something without being rebuilt.
**Simple:** A drill with swappable bits: same tool, different job depending on what you click in.

### update order (execution order)
**Meaning:** The sequence in which scripts and systems run within a frame. If the camera updates before the character moves, it lags a frame and may jitter. Engines offer phases or priorities to control it.
**Usage:** "Move the camera follow to the late update, it's running before the player."
**Related:** game loop (main loop), callback (engine callback), dirty flag
**Plain:** Which part of the game takes its turn first in each moment. The wrong order causes odd glitches.
**Simple:** Taking a group photo before the last person has sat down.

### dirty flag
**Meaning:** A boolean marking that some derived data is out of date, so it is recalculated only when next needed instead of every change or frame. Bugs appear when a change forgets to set the flag.
**Usage:** "Set the dirty flag when items move and rebuild the inventory UI once at the end of the frame."
**Related:** update order (execution order), caching, observer pattern (publish-subscribe in games)
**Plain:** A little marker saying "this has changed, work it out again when you need it".
**Simple:** A used mug goes in the sink, which marks it as dirty. You only wash it when you next want a drink.

### timer (gameplay timer, countdown)
**Meaning:** A value that counts up or down in game time to trigger cooldowns, spawns or delays. It should respect pause and time scale, and handle leftover time when repeating so intervals don't drift.
**Usage:** "The cooldown keeps ticking in the pause menu, use game time, not the system clock."
**Related:** delta time (dt, frame time step), coroutine (game coroutine), time scale (slow motion, bullet time, time dilation)
**Plain:** A countdown inside the game that makes something happen after a set time.
**Simple:** A kitchen egg timer you stop whenever you step away from the stove.

### pooling reset bug (stale pooled object)
**Meaning:** A bug where a recycled object keeps state from its last use, such as low health, old velocity, a running coroutine or event subscriptions. The fix is a reset step on reuse or release that restores everything.
**Usage:** "New enemies spawn already dead, we never reset health when they leave the pool."
**Related:** object pooling, object instance (instance), event (gameplay event)
**Plain:** A reused object that still remembers things from its previous life.
**Simple:** A rental car where the last driver's seat position and radio station are still set.

### event (gameplay event)
**Meaning:** A notification that something happened in the game, such as a hit landed or a coin collected, usually carrying details like who and how much. Systems react to it without the source calling each of them.
**Usage:** "Fire an event on pickup, then sound, UI and quests hook in without touching the coin."
**Related:** observer pattern (publish-subscribe in games), event bus (signal bus, global events), callback (engine callback)
**Plain:** A message inside the game saying that something just happened.
**Simple:** A doorbell ring: it announces a visitor, and each person at home decides whether to act.

### callback (engine callback)
**Meaning:** A function you write that the engine calls at a certain moment, such as on start, each frame or when two bodies collide. Its name and signature must match what the engine expects, or it is silently never called in some engines.
**Usage:** "Your collision callback never fires because the method name is misspelled."
**Related:** game loop (main loop), update order (execution order), event (gameplay event)
**Plain:** A piece of your code that the game's engine runs for you when the right moment arrives.
**Simple:** Leaving your number with a shop so they call you when your order arrives.

### coroutine (game coroutine)
**Meaning:** A function that can pause and resume later, spreading work or a sequence over many frames, such as fading out then loading. It normally runs on the main thread, so it doesn't make heavy code faster.
**Usage:** "Use a coroutine to flash the sprite three times with a short wait in between."
**Related:** timer (gameplay timer, countdown), multithreading (multi-threading, running code on several threads), game loop (main loop)
**Plain:** A set of steps that can wait in the middle and carry on later while the game keeps running.
**Simple:** Doing laundry: you start the machine, do other things, and come back for the next step.

### vector (Vector2, Vector3)
**Meaning:** A small group of numbers, two for 2D and three for 3D, used in engines for positions, directions, velocities and scale. Built-in operations add, scale, normalize and measure them.
**Usage:** "Store velocity as a Vector3 and add gravity to its y every physics step."
**Related:** vector addition and subtraction, vector length (magnitude), unit vector (normalized vector, direction vector)
**Plain:** A bundle of two or three numbers that says where something is or which way and how fast it goes.
**Simple:** "Two blocks east, five blocks north" is a pair of numbers that gets you to a place.

### component (object component)
**Meaning:** A reusable piece of data or behavior attached to a game object, such as health, collision or movement. Objects are assembled from components, which avoids large class hierarchies and lets designers mix them in the editor.
**Usage:** "Just drop the health component on the crate and it becomes breakable."
**Related:** entity (game entity, entity ID), inheritance in game code (enemy base class), entity component system (ECS)
**Plain:** A building block you add to something in a game to give it a particular ability.
**Simple:** Clipping a light, a bell and a basket onto a plain bike, each adding one thing.

### object instance (instance)
**Meaning:** One concrete copy created from a template such as a class, prefab or scene. Each has its own position and state, while edits to the template can carry over to instances unless a value was overridden.
**Usage:** "You changed this instance in the level, not the prefab, so the other chests didn't update."
**Related:** flyweight pattern (shared instance data), factory pattern (spawn factory), prefab
**Plain:** One actual thing made from a blueprint, like one particular goblin out of many.
**Simple:** One cookie cutter, many cookies: you can ice one without changing the others.

### entity (game entity, entity ID)
**Meaning:** Any distinct thing in the game world, such as a player, bullet or door. In entity component systems it is only an identifier that components are linked to, and saves and network messages refer to it by ID.
**Usage:** "Send the entity ID in the packet, not the object reference."
**Related:** component (object component), entity component system (ECS), object instance (instance)
**Plain:** Any single thing that exists in a game, often tracked by a number.
**Simple:** A coat check ticket: the number itself is nothing, but everything stored under it belongs to one guest.

### inheritance in game code (enemy base class)
**Meaning:** Child classes such as FlyingEnemy reusing and changing the code of a base Enemy class. It works for shallow families, but mixed abilities lead to duplicated code or bloated parents, where components fit better.
**Usage:** "Don't add a third layer of enemy subclasses, make flying a component."
**Related:** component (object component), strategy pattern in games (swappable behavior), interface in game code (IDamageable, interactable interface)
**Plain:** One kind of thing in the code is built on top of a more general one and gets its abilities.
**Simple:** A basic soup recipe that tomato and pumpkin soup both start from, changing only a few steps.

### interface in game code (IDamageable, interactable interface)
**Meaning:** A contract listing methods a class promises to provide, such as taking damage. A bullet can call it on anything that implements it, whether enemy, crate or window, without knowing the concrete type.
**Usage:** "Check for IDamageable on the hit object instead of testing for every enemy type."
**Related:** component (object component), inheritance in game code (enemy base class), strategy pattern in games (swappable behavior)
**Plain:** A promise that something can do a certain thing, so other code can ask it without caring what it is.
**Simple:** Any wall socket accepts the plug, whatever room or building it's in.

### enum (enumeration, state enum)
**Meaning:** A type with a fixed list of named values, such as Idle, Chasing and Dead, used for states and categories instead of loose numbers or strings. Saved enum numbers can shift meaning if values are reordered.
**Usage:** "Give the states explicit numbers, inserting one in the middle of the enum broke old saves."
**Related:** state machine, bitmask (bit flags, flag enum), deserialization (loading saved data)
**Plain:** A fixed set of named choices, so the code can't invent an option that doesn't exist.
**Simple:** A traffic light can be red, yellow or green, and nothing else.

### bitmask (bit flags, flag enum)
**Meaning:** Several yes or no values packed into one integer, one per bit, tested and combined with bitwise operators. Engines use them for collision layers, and games for status effects or unlocked abilities.
**Usage:** "The raycast mask excludes the player layer, that's why it passes straight through."
**Related:** enum (enumeration, state enum), collision layers, raycast
**Plain:** One number that works like a row of on and off switches.
**Simple:** A panel of light switches, where you can note the whole pattern of on and off as one code.

### object serialization (saving object data)
**Meaning:** Converting an object's state into a format that can be stored or sent, such as the inventory and quest flags. Save only the data needed, use stable IDs instead of live references and record a format version.
**Usage:** "Serialize item IDs and counts, not the whole item objects."
**Related:** deserialization (loading saved data), JSON save file, binary save format
**Plain:** Writing down what is in the game right now so it can be stored and brought back.
**Simple:** Noting where each piece stood before putting the board game away, so you can set it up again.

### deserialization (loading saved data)
**Meaning:** Rebuilding game state from stored data. Loaders must validate input, give defaults for missing fields, migrate older versions and avoid formats that can create arbitrary objects from an untrusted file.
**Usage:** "Old saves have no stamina field, default it to full when loading."
**Related:** object serialization (saving object data), save compatibility testing, JSON save file
**Plain:** Reading a saved file and turning it back into the game you left, even if the file is older.
**Simple:** Rebuilding a model from your notes, and using a sensible choice where an old note leaves something out.

### JSON save file
**Meaning:** A save stored as readable JSON text, easy to debug and extend. It lacks native types for things like vectors, may lose precision on very large integers in some libraries and can be edited by players.
**Usage:** "Keep saves as JSON during development so we can open them and see what's broken."
**Related:** object serialization (saving object data), binary save format, save compatibility testing
**Plain:** A save kept as text that people can open and read. JSON is a common way of writing data as names and values.
**Simple:** A handwritten inventory list: anyone can check it, and anyone with a pen can change it.

### binary save format
**Meaning:** A save stored as compact bytes in a defined layout. It is smaller and faster to parse than text, but needs tools to inspect and careful versioning. It slows casual editing without making tampering impossible.
**Usage:** "The world save is huge as text, switch to a binary format with a version header."
**Related:** JSON save file, object serialization (saving object data), deserialization (loading saved data)
**Plain:** A save written in the computer's own compact form, which people can't easily read.
**Simple:** A vacuum-packed bag: it takes less room, but you can't see what's inside without opening it properly.

### CSV import for game data (item table import)
**Meaning:** Reading balance tables exported from a spreadsheet as comma-separated text and turning each row into game data such as items, enemies or waves. It lets designers tune numbers without touching code, as long as column names and types are checked on import.
**Usage:** "The sword damage is off because the CSV import reads the price column into damage."
**Related:** data-driven design, spreadsheet balancing, data table, serialization
**Plain:** Designers keep game numbers in a spreadsheet and the game reads them from a simple text file. CSV stands for comma-separated values.
**Simple:** A price list for a shop: change the number in the list, and the till charges the new price without anyone rebuilding the till.

### random seed (RNG seed)
**Meaning:** The starting value of a random number generator, which makes it produce the same sequence every time it is used in the same way. Games use it for shareable procedural levels, daily challenges, replays and reproducing bugs.
**Usage:** "Send me the seed from that broken dungeon and I'll load the exact same layout."
**Related:** procedural generation, random number generator, determinism, replay system
**Plain:** A seed is a starting number for the game's dice. The same number gives the same rolls, so the same world appears again.
**Simple:** Two friends type the same code into a level generator and both get a cave with the chest in the same corner.

### RNG stream separation (separate random streams)
**Meaning:** Giving level generation, loot, AI and visual effects their own random number generators, so extra draws in one system don't shift the results of another. RNG means random number generator.
**Usage:** "Adding more spark particles changed the loot drops, so we need a separate stream for effects."
**Related:** random seed, determinism, procedural generation, replay system
**Plain:** Each part of the game gets its own dice. Rolling for sparks then no longer changes what is inside a chest.
**Simple:** Two card games on one table each use their own deck, so drawing an extra card in one never changes the other.

### null reference error (null reference exception, nil access)
**Meaning:** An error raised when a script uses a variable that holds no object, such as a player reference never assigned in the editor or an enemy that was not found. Depending on the engine it logs an error, stops the script or crashes the game.
**Usage:** "The health bar throws a null reference because nobody dragged the player into the inspector field."
**Related:** destroyed object reference, initialization order bug, debugger, call stack
**Plain:** The code tries to use something that isn't there. The game then reports an error or stops working.
**Simple:** Trying to pour from a jug you thought was on the table, but the spot is empty.

### destroyed object reference (dangling reference, previously freed object)
**Meaning:** A stored link to a game object that has since been destroyed, such as a homing missile still aiming at a dead enemy. Code must check that the target still exists before using it, or clear the reference when the object dies.
**Usage:** "The turret crashes on a previously freed enemy, check that the target is still valid first."
**Related:** null reference error, object pooling, event subscription leak, object lifetime
**Plain:** The game remembers something that has already been removed. Using that memory causes an error.
**Simple:** Calling a friend's old phone number after the line was canceled. You still have the number, but nobody is there.

### index out of range (array index error)
**Meaning:** An error from asking a list for a position it doesn't have, such as inventory slot 20 in a 20-slot bag numbered 0 to 19. In games it often appears after items are removed or when a wave counter passes the last wave.
**Usage:** "Finishing the final wave throws index out of range, we never stop the counter."
**Related:** off-by-one error, GML array, assertion, call stack
**Plain:** The code asks for an entry in a list that doesn't exist, like the eleventh item in a list of ten.
**Simple:** A backpack has five pockets and the instructions say to open pocket number six.

### infinite loop freeze (engine hang)
**Meaning:** A loop whose exit condition never becomes true, so the main thread never finishes the frame and the game or even the whole editor stops responding. It often happens when a random placement loop keeps searching for a free spot that doesn't exist.
**Usage:** "The editor hung again, the spawn loop never finds an empty tile when the room is full."
**Related:** main thread, breakpoint, debugger, blocking call
**Plain:** The code keeps repeating the same steps and never gets to the end. The screen freezes because the game can't move on.
**Simple:** Searching for an empty chair in a full room and refusing to stop until you find one.

### stack overflow (endless recursion)
**Meaning:** A crash caused by functions calling each other without end until the memory for pending calls runs out. In game scripts it often comes from two objects triggering each other, such as damage reflection bouncing back and forth, or a setter that assigns itself.
**Usage:** "Two enemies with thorns armor reflect damage forever and we get a stack overflow."
**Related:** call stack, recursion, infinite loop freeze, property setter
**Plain:** One step in the code keeps starting itself again before finishing. The list of unfinished steps grows until the game crashes.
**Simple:** Two mirrors facing each other, except that every reflection takes up some room until there is none left.

### off-by-one error
**Meaning:** A mistake where a loop, grid or count is wrong by exactly one, such as skipping the last column of a tile map or giving the level-up one kill too early. It often comes from mixing up "less than" and "less than or equal" or counting from zero.
**Usage:** "The right edge of the map has no collision, looks like an off-by-one in the tile loop."
**Related:** index out of range, tile map, unit testing game logic, grid coordinates
**Plain:** The code counts one too many or one too few. One tile, item or step goes missing or appears extra.
**Simple:** A fence of ten sections needs eleven posts. Order ten and one end falls over.

### integer division bug (int vs float)
**Meaning:** A bug where dividing two whole numbers throws away the fraction, so 50 / 100 gives 0 instead of 0.5. In games it leaves health bars empty or drop chances at zero until one value is converted to a decimal number.
**Usage:** "The health bar jumps from full to empty, we're dividing two ints."
**Related:** floating point number, type conversion, health bar, unit testing game logic
**Plain:** When the computer divides whole numbers, it may drop everything after the decimal point. Half then turns into nothing.
**Simple:** Sharing one pizza between two people, but only whole pizzas count, so each person gets zero.

### magic number
**Meaning:** A bare value in game code, such as 9.5 for jump force or 3 for the damage multiplier, with nothing saying what it means or why. Naming it as a constant or an editable setting makes tuning safer and faster.
**Usage:** "What is this 0.35 in the dash code? Give that magic number a name."
**Related:** hardcoded value, constant, exposed variable, refactoring game code
**Plain:** A magic number is a value written into the code without any label. Nobody knows what it controls until something changes.
**Simple:** A sticky note on the oven that only says "7". Seven minutes, seven degrees or shelf seven?

### hardcoded value (hardcoding)
**Meaning:** A number, name or file path written directly into game code, where designers can't change it without a programmer. Moving it to an inspector field or data file lets the team tune weapons, levels and text without editing scripts.
**Usage:** "The boss health is hardcoded, expose it so design can tweak it."
**Related:** magic number, data-driven design, exposed variable, configuration file
**Plain:** A setting is fixed inside the program itself. Changing it means a programmer has to edit the code.
**Simple:** A radio glued to one station. To hear another one, somebody has to open the case.

### spaghetti code (tangled game code)
**Meaning:** Game code where player, UI, enemies and audio reach directly into each other, so changing one feature breaks unrelated ones. It usually grows from quick prototype shortcuts that were never cleaned up.
**Usage:** "Fixing the pause menu broke footsteps, this spaghetti code has to be untangled."
**Related:** refactoring game code, god object, decoupling, event system
**Plain:** The parts of the program are so tangled that touching one pulls on all the others.
**Simple:** A drawer full of knotted charging cables. Pull one out and three others come with it.

### god object (giant player script)
**Meaning:** One class or script that takes on too many jobs, typically a player script handling movement, combat, inventory, UI and saving. It becomes hard to change, causes merge conflicts and can't be reused for other characters.
**Usage:** "The player script is a god object with everything in it, let's split combat into its own component."
**Related:** spaghetti code, component, single responsibility, refactoring game code
**Plain:** A single piece of the program does almost everything. Every change means digging through it.
**Simple:** One employee who sells tickets, cooks, cleans and does the accounts. When they're sick, everything stops.

### refactoring game code
**Meaning:** Restructuring scripts so they are easier to read and extend while the game plays exactly as before. In engines, renaming scripts or variables needs care because scenes and prefabs may lose the values saved under the old names.
**Usage:** "Play the level before and after the refactor, the jump must feel identical."
**Related:** spaghetti code, god object, unit testing game logic, technical debt
**Plain:** Refactoring is tidying up the code without changing what the player experiences.
**Simple:** Reorganizing your kitchen cupboards. Dinner tastes the same, but you find the pans much faster.

### debug log (Debug.Log, print debugging)
**Meaning:** Printing values and messages to the console while the game runs to see what the code is doing, for example each state change of an enemy. Logging every frame floods the output and can slow the game down.
**Usage:** "Add a log in the damage function so we can see whether it's called twice."
**Related:** console, breakpoint, debugger, debug drawing
**Plain:** The programmer makes the game write notes about what is happening, to find out where things go wrong.
**Simple:** A hiker drops a note at each fork, so you can later read which way they went.

### breakpoint (script breakpoint)
**Meaning:** A marker on a line of game code that pauses the game when execution reaches it, so you can inspect health, positions and other values at that moment. A conditional breakpoint stops only when a rule is true, such as for one particular enemy.
**Usage:** "Set a breakpoint in TakeDamage with a condition for the boss, and we'll see who's hitting it."
**Related:** debugger, call stack, debug log, conditional breakpoint
**Plain:** A breakpoint is a stop sign in the code. The game freezes there so you can look at what's going on.
**Simple:** Pausing a sports replay at the exact moment of the foul to see where everyone stood.

### debugger (script debugger)
**Meaning:** A tool built into the engine or code editor that pauses running game scripts, steps through them line by line and shows variable values. It is usually attached to the editor or to a development build on the target device.
**Usage:** "Attach the debugger to the editor and step through the inventory code."
**Related:** breakpoint, call stack, debug log, development build
**Plain:** A debugger lets a programmer run the game in slow motion, one instruction at a time, and look inside.
**Simple:** Like watching a magic trick frame by frame until you see where the coin went.

### call stack (stack trace)
**Meaning:** The list of function calls that led to the current line, shown with error messages and in the debugger. It tells you, for example, that a missing-object error in the UI was triggered by an enemy's death event.
**Usage:** "Paste the whole stack trace from the crash, the top line alone doesn't say who called it."
**Related:** debugger, breakpoint, console, crash report
**Plain:** A trail showing which part of the code asked which other part to run, right up to the error.
**Simple:** Tracing a rumor backwards: who told you, who told them, until you reach the person who started it.

### console (output log window)
**Meaning:** The editor window where a game engine lists errors, warnings and printed messages while you work and play. Double-clicking an entry usually jumps to the line of script that produced it.
**Usage:** "Check the console, the spawner has been printing warnings since we loaded the level."
**Related:** debug log, warning vs error, call stack, developer console
**Plain:** The console is a message window in the game editor that reports what went right or wrong.
**Simple:** The warning lights and messages on a car dashboard, but for the game you're building.

### warning vs error (compiler messages)
**Meaning:** An error means the code can't compile or an operation failed, so the game may not run until it's fixed. A warning points at something suspicious, such as an unused variable or a deprecated call, that still builds but may cause trouble later.
**Usage:** "We have 200 warnings, so nobody noticed the one about the missing save path."
**Related:** console, deprecated API, compiler, build
**Plain:** An error stops the show. A warning says the show can go on, but something looks odd.
**Simple:** A flat tire stops the trip. A low fuel light lets you drive on, for now.

### debug drawing (debug lines, debug rays)
**Meaning:** Drawing temporary lines, spheres and boxes in the game world to show invisible logic such as raycasts, AI sight cones, paths and hit areas. It is visible to developers and normally turned off or removed in release builds.
**Usage:** "Draw the ground check ray, I bet it starts below the floor."
**Related:** raycast, gizmo, hitbox, debug log
**Plain:** The game sketches its hidden measurements on screen so developers can see what it is "looking at".
**Simple:** Chalk lines on a pitch show where the boundaries are, which you otherwise could only guess.

### console command (developer console, cvar)
**Meaning:** A typed command in an in-game developer console that spawns items, skips levels or changes settings while the game runs. A cvar, or console variable, is a named setting read and changed this way, and cheats are often locked in release versions.
**Usage:** "Use the god mode command so you can test the boss without dying."
**Related:** cheat code, debug drawing, development build, configuration file
**Plain:** A hidden text box where developers type orders to the game, such as giving themselves more money.
**Simple:** A stage manager's headset: one spoken order changes the lights while the play keeps running.

### unit testing game logic
**Meaning:** Writing small automatic tests for rules that don't need graphics, such as damage formulas, inventory stacking, level-up costs and save loading. Keeping this logic apart from engine objects makes it far easier to test.
**Usage:** "There's a test for stacking potions now, so we'll know if the inventory breaks again."
**Related:** assertion, refactoring game code, automated playtest, continuous integration
**Plain:** Tiny programs check that the game's rules still give the right answers, without anyone having to play.
**Simple:** A test feeds 100 damage into a hero with 30 armor and checks that the health drops by the expected amount.

### C# in games (C Sharp scripting)
**Meaning:** A typed, garbage-collected language used for gameplay scripts in Unity, Godot's .NET version and MonoGame. It is quicker to work in than C++, but memory allocated every frame can trigger collection stutters.
**Usage:** "Gameplay is all C#, only the audio plugin is native code."
**Related:** garbage collector, C++ in games, scripting language, .NET
**Plain:** C# (say "C sharp") is a popular programming language for telling a game what to do.
**Simple:** In a Unity game, a short C# script can say that pressing the space bar makes the character jump.

### C++ in games
**Meaning:** A compiled language with direct control over memory and performance, used in Unreal Engine, most in-house engines and console games. Gameplay is often split between C++ for core systems and a scripting layer for fast iteration.
**Usage:** "Write the projectile system in C++ and let designers set the values in Blueprint."
**Related:** C# in games, Blueprint, memory management, compile time
**Plain:** C++ is a very fast programming language that gives programmers fine control, at the price of being harder to learn.
**Simple:** A manual racing gearbox: it gets the most out of the engine, but a wrong shift can wreck it.

### JavaScript and TypeScript for games
**Meaning:** The languages of browser games, used with libraries such as Phaser, PixiJS and Three.js and by engines such as Cocos Creator. TypeScript adds type checking, which catches many mistakes before the game runs.
**Usage:** "We prototype in JavaScript and switch to TypeScript once the entity code grows."
**Related:** HTML5 canvas, WebGL, Phaser, web export
**Plain:** These are the languages that make games run inside a web page. TypeScript is JavaScript with extra safety checks.
**Simple:** A puzzle game you open from a link and play straight away, with nothing to install, is usually written this way.

### Rust in game development
**Meaning:** A compiled language without a garbage collector whose ownership rules prevent many memory and threading bugs. Games use it with engines such as Bevy and Fyrox and for tools, though its ecosystem is younger than that of C++ or C#.
**Usage:** "The asset packer is written in Rust, the game itself is still C#."
**Related:** Bevy, Fyrox, thread safety, C++ in games
**Plain:** Rust is a fast programming language that refuses to build code with certain kinds of dangerous mistakes.
**Simple:** A workshop saw with a guard that won't start until it's in place. Slower to set up, fewer injuries.

### Python in game pipelines
**Meaning:** Using Python to automate work around the game, such as Blender add-ons, batch renaming and exporting assets, checking texture sizes and scripting editor tasks. It rarely runs the game itself in large commercial engines.
**Usage:** "A Python script exports all the props and fixes their names in one go."
**Related:** asset pipeline, editor scripting, Blender, batch processing
**Plain:** Python is an easy programming language that studios use to do boring, repetitive art and file chores automatically.
**Simple:** Renaming 500 image files by hand takes all afternoon. A small script does it while you get coffee.

### Haxe (HaxeFlixel, Heaps)
**Meaning:** A programming language whose compiler turns one codebase into several targets such as JavaScript, C++ or the HashLink virtual machine. Game developers use it with the HaxeFlixel framework for 2D games and the Heaps engine.
**Usage:** "We wrote the platformer in HaxeFlixel and built it for web and desktop."
**Related:** cross-platform development, game framework, HashLink, web export
**Plain:** Haxe lets you write a game once and translate it for browsers, computers and other devices.
**Simple:** One recipe written so it can be printed in several languages, with each cook getting their own version.

### SDL (Simple DirectMedia Layer)
**Meaning:** A free C library that gives games a window, keyboard and controller input, audio and a way to draw on many platforms. It is a common base for custom engines and small games written without a full engine.
**Usage:** "We use SDL for input and windowing and do the rendering ourselves."
**Related:** game framework, custom engine, OpenGL, input handling
**Plain:** SDL is a ready-made toolbox for the basics: opening the game window, reading controls and playing sound.
**Simple:** Buying the car chassis, wheels and steering ready-made, then building your own body on top.

### immediate mode vs retained mode UI
**Meaning:** In immediate mode, code describes every button again each frame and nothing persists in the toolkit. In retained mode, widgets are objects that stay in a tree until changed. Games often use immediate mode for debug tools and retained mode for player menus.
**Usage:** "Use immediate mode for the cheat panel, but build the real inventory as retained widgets."
**Related:** immediate mode GUI, game UI, widget tree, debug menu
**Plain:** One way redraws the interface from instructions every moment. The other builds the buttons once and keeps them.
**Simple:** A whiteboard you redraw constantly, compared with a pinboard where cards stay up until you move them.

### garbage collector (GC in games)
**Meaning:** The part of a language runtime that frees memory the game no longer uses, as in C# or JavaScript. A collection can take long enough to cause a visible hitch, so developers avoid creating many temporary objects every frame.
**Usage:** "That stutter every few seconds is the GC, we build new strings in Update."
**Related:** object pooling, memory allocation, frame hitch, profiler
**Plain:** An automatic cleaner that clears away unused data. If there is a lot of rubbish, the game may pause briefly.
**Simple:** A waiter who clears tables only now and then, and blocks the aisle for a moment when the pile is big.

### memory leak (unreleased assets, leaked listeners)
**Meaning:** Memory that keeps growing because the game never releases things it no longer needs, such as textures from old levels or listeners that keep dead objects alive. Long sessions then slow down or crash, especially on phones and consoles.
**Usage:** "Memory climbs with every level restart, something is keeping the old scene alive."
**Related:** garbage collector, event subscription leak, profiler, asset unloading
**Plain:** The game keeps holding on to things it's done with, so it slowly fills up the device's memory.
**Simple:** Borrowing a new book every day and never returning one. Eventually there's no room left on the shelves.

### reference type vs value type (class vs struct)
**Meaning:** Assigning a reference type, such as a C# class, makes two variables point to the same object. Assigning a value type, such as a struct like Vector3 in Unity, makes a copy. Mixing them up changes every enemy's stats or none at all.
**Usage:** "Changing the copy of the position does nothing, Vector3 is a value type."
**Related:** struct in game code, shallow copy vs deep copy, shared data, object instance
**Plain:** Sometimes a variable holds its own copy of something, and sometimes it only points to a shared original.
**Simple:** A photocopy of a map can be scribbled on safely. A shared online map changes for everyone who has the link.

### shallow copy vs deep copy (duplicating data)
**Meaning:** A shallow copy duplicates the outer object but keeps sharing nested lists and objects, while a deep copy duplicates those too. In games, a shallow-copied weapon may upgrade every weapon made from the same template.
**Usage:** "Deep copy the item before adding enchantments, or all the swords get them."
**Related:** reference type vs value type, prefab, data template, serialization
**Plain:** One kind of copy still shares some of its insides with the original. The other copies everything.
**Simple:** Copying a folder of shortcuts still opens the same files. Copying the files themselves gives you separate ones to edit.

### struct in game code (plain data struct)
**Meaning:** A small bundle of related values, such as damage amount, type, source and knockback, passed around as one item. In C# and C++ it can be stored compactly, which helps when thousands are processed each frame.
**Usage:** "Put the hit info in a struct instead of passing six parameters."
**Related:** reference type vs value type, data-oriented design, class, NativeArray
**Plain:** A struct is a small form with a few fields that belong together, handed from one part of the game to another.
**Simple:** A delivery slip listing who, what and how much, passed along as one piece of paper.

### dictionary lookup (hash map in games)
**Meaning:** Finding something directly by a key, such as an item by its ID or a world chunk by its grid coordinates, without searching the whole list. The structure is called a dictionary, map or hash map depending on the language.
**Usage:** "Store loaded chunks in a dictionary keyed by coordinates, so we stop looping through all of them."
**Related:** hash table, spatial hash, chunk, item database
**Plain:** The game keeps things with labels, so it can jump straight to the one it wants.
**Simple:** A coat check: hand over ticket 42 and you get your coat, without anyone flipping through every rack.

### 2D array for grids (grid array)
**Meaning:** Storing a board or tile map by row and column, either as a two-dimensional array or as one flat list where the index is y times width plus x. Code must check the edges before reading neighboring cells.
**Usage:** "We keep the map in a flat array, index is y times width plus x."
**Related:** tile map, index out of range, flood fill, grid coordinates
**Plain:** The game stores a grid, like a chessboard, as a table of numbered cells.
**Simple:** Cinema seats: row 3, seat 5 points to exactly one chair.

### ring buffer (circular buffer)
**Meaning:** A fixed-size list where writing past the end wraps around and overwrites the oldest entry. Games use it for recent input, rewind mechanics, replay clips, position history for netcode and weapon trails.
**Usage:** "Keep the last five seconds of positions in a ring buffer for the rewind ability."
**Related:** input buffering, replay system, rewind mechanic, queue
**Plain:** A memory with a fixed number of slots. When it's full, the newest entry replaces the oldest one.
**Simple:** A dashcam that only keeps the last few minutes and records over what came before.

### stack and queue in games (pushdown states, event queue)
**Meaning:** A stack returns the newest item first, which suits pause menus or temporary character states laid over each other. A queue returns the oldest first, which suits event messages, build orders and spawn lists.
**Usage:** "Push the stunned state on the stack and pop back to whatever the enemy was doing."
**Related:** state machine, menu stack, event queue, ring buffer
**Plain:** A stack hands back the last thing you put in. A queue serves whoever arrived first.
**Simple:** A pile of plates is a stack, since you take the top one. A line at a ticket booth is a queue.

### spatial hash (spatial hashing)
**Meaning:** Sorting objects into grid cells keyed by their position, so a query only checks objects in nearby cells instead of every object. It works well for many similarly sized things, such as bullets, units or particles in a large world.
**Usage:** "With 2,000 enemies we need a spatial hash, checking every pair is killing the frame."
**Related:** quadtree, broad phase, collision detection, dictionary lookup
**Plain:** The world is divided into squares, and the game only compares things that are in neighboring squares.
**Simple:** To find someone to chat with, you look around your own table and the ones next to it, not the whole festival.

### quadtree (2D spatial partitioning)
**Meaning:** A tree that splits a 2D area into four squares, and splits crowded squares again, so the game can quickly find objects near a point. It suits unevenly spread objects in top-down or side-view worlds.
**Usage:** "The quadtree only subdivides where units cluster, so empty desert costs almost nothing."
**Related:** octree, spatial hash, broad phase, k-d tree
**Plain:** The map is cut into four pieces, and busy pieces are cut again, so searching only covers the relevant corner.
**Simple:** A treasure map folded into quarters: pick the right quarter, then the right quarter of that, until you're there.

### octree (3D spatial partitioning)
**Meaning:** The 3D version of a quadtree, splitting a volume into eight boxes and subdividing only where there is content. Games use it for visibility culling, collision queries and storing voxel worlds.
**Usage:** "An octree lets us skip whole blocks of empty sky when searching for targets."
**Related:** quadtree, frustum culling, voxel, bounding volume hierarchy
**Plain:** A 3D space is cut into eight boxes, and full boxes are cut again, to find things fast.
**Simple:** Searching a warehouse by section, then shelf unit, then box, and never opening the empty sections.

### k-d tree (nearest neighbor search)
**Meaning:** A tree that repeatedly splits points along one axis at a time, allowing fast searches for the closest enemy, cover spot or resource. It is cheap to query but usually rebuilt when many points move.
**Usage:** "Put the cover points in a k-d tree, they never move and every soldier asks for the nearest one."
**Related:** quadtree, octree, spatial hash, line of sight
**Plain:** A way of sorting places so the game can find the closest one without measuring the distance to all of them.
**Simple:** Looking for the nearest café, you first rule out everything across the river, then everything north of the station.

### flood fill (bucket fill algorithm)
**Meaning:** Starting at one tile and spreading to all connected tiles that match a rule. Games use it to find enclosed rooms, clear empty areas in mine-sweeping puzzles, match same-colored blocks and detect unreachable parts of a generated map.
**Usage:** "Run a flood fill from the start and reject any map where the exit isn't reached."
**Related:** breadth-first search, 2D array for grids, procedural generation, pathfinding
**Plain:** The game spreads from one square to its neighbors, and on from there, until it hits walls.
**Simple:** Spilled water runs across a floor and fills every spot it can reach, but not behind a closed door.

### Bresenham line algorithm (grid line)
**Meaning:** A method using only whole-number arithmetic to list the grid cells that approximate a straight line between two points. Tile games use it for line of sight, ranged attacks and drawing walls, though it can slip diagonally past corners.
**Usage:** "Trace a Bresenham line from the archer to the goblin and stop at the first wall tile."
**Related:** line of sight, raycast, tile map, fog of war
**Plain:** A recipe for working out which squares a straight line passes through on a grid.
**Simple:** Drawing a slanted line on squared paper by coloring in whole squares that best follow it.

### event subscription leak (unsubscribe, forgotten listener)
**Meaning:** A bug where an object subscribes to an event and never unsubscribes, so the event keeps calling it after it is destroyed and may keep it in memory. Symptoms include errors after reloading a level or actions running twice.
**Usage:** "Score goes up double after a restart, the old HUD never unsubscribed."
**Related:** event system, memory leak, destroyed object reference, observer pattern
**Plain:** Something signed up for notifications and never signed off, so messages keep going to it after it's gone.
**Simple:** You move house but never cancel the newspaper, and copies keep piling up at the old door.

### initialization order bug (Awake vs Start timing)
**Meaning:** A bug where one script uses another before it has finished setting itself up. In Unity, Awake runs before Start, but the order between different objects' Awake calls isn't guaranteed unless configured.
**Usage:** "The UI reads health before the player sets it, move that read into Start."
**Related:** null reference error, bootstrap scene, lazy initialization, script execution order
**Plain:** Two parts of the game start up in the wrong order, and one asks for something the other hasn't prepared yet.
**Simple:** Trying to pour coffee before the machine has finished brewing.

### lazy initialization (on first use)
**Meaning:** Creating or loading something only when it is first needed, such as building an effect pool the first time a spell is cast. It shortens startup but can cause a hitch during play if the work is heavy.
**Usage:** "Don't lazy load the explosion, the first grenade freezes the game for a moment."
**Related:** preloading, object pooling, frame hitch, bootstrap scene
**Plain:** The game waits to prepare something until someone actually asks for it.
**Simple:** Inflating the spare bed only when a guest arrives: nothing wasted, but the guest waits while you pump.

### bootstrap scene (init scene, persistent managers)
**Meaning:** A small first scene that creates long-lived systems such as audio, saving and input, then loads the main menu. Those objects persist across scene changes, so every level can rely on them.
**Usage:** "Pressing play inside level three breaks, because the bootstrap scene never ran."
**Related:** scene management, singleton, initialization order bug, autoload
**Plain:** A short setup step at launch that gets the game's helpers ready before anything else happens.
**Simple:** A shop's opening routine: lights, till and music go on before the first customer is let in.

### scene management (scene loading, scene switching)
**Meaning:** Controlling from code which levels and menus are loaded, unloaded or layered on top of each other, and what data survives the switch. Large scenes are loaded in the background behind a loading screen.
**Usage:** "Load the shop as an additive scene so the level underneath stays as it was."
**Related:** loading screen, additive loading, bootstrap scene, background loading
**Plain:** The game decides which screen or level is active and swaps between them as you play.
**Simple:** Stagehands change the set between acts, while some props, like your inventory, stay with the actors.

### string comparison for tags (typo-prone IDs)
**Meaning:** Identifying objects by comparing text such as "Enemy", where a single typo or rename silently breaks the check without a compile error. Constants, enums, layers or components are safer alternatives.
**Usage:** "The pickup ignores the player because someone wrote Playr, use a constant for that tag."
**Related:** magic number, enum, collision layer, component
**Plain:** The game recognizes things by a written name, so one spelling mistake makes it fail without saying why.
**Simple:** A guest list checked letter by letter: "Jon" is turned away because the list says "John".

### editor-only code (compiled out of builds)
**Meaning:** Code meant only for the engine editor, such as custom inspectors and level tools, that must be excluded from the shipped game. In Unity this uses Editor folders or UNITY_EDITOR blocks, otherwise the player build can fail.
**Usage:** "The build broke because a gameplay script imports an editor namespace."
**Related:** editor scripting, runtime vs editor time, conditional compilation, build
**Plain:** Some code only helps developers while they make the game and is left out of the version players get.
**Simple:** Scaffolding is needed while a house goes up and is taken away before anyone moves in.

### runtime vs editor time (play mode vs edit mode)
**Meaning:** Editor time is when you arrange scenes and assets, and runtime is when the game's code is actually running. In Unity, most changes made to scene objects during play mode are lost when you stop.
**Usage:** "I tuned the jump in play mode and lost all the values when I pressed stop."
**Related:** editor-only code, hot reload, inspector, development build
**Plain:** There is the time you build the game and the time it is being played, and they follow different rules.
**Simple:** Moving pieces while setting up a board is permanent. Moves during a practice round get reset afterwards.

### engine version upgrade (project migration)
**Meaning:** Moving a game project to a newer engine version and fixing what breaks, such as removed functions, changed physics or rendering and outdated plugins. Teams commit or back up first and often stay on one version near release.
**Usage:** "Don't upgrade the engine two weeks before launch, try it on a branch afterwards."
**Related:** deprecated API, plugin, version control, regression testing
**Plain:** Updating the software used to build the game, then repairing whatever stopped working because of it.
**Simple:** Moving to a new flat: most furniture fits, but some curtains and one cupboard need adjusting.

### deprecated API (obsolete function)
**Meaning:** An engine function or class that still works but is marked for removal, usually with a named replacement. Old tutorials often use such calls, which produces warnings now and broken builds after a later upgrade.
**Usage:** "That tutorial uses a deprecated call, switch to the new one before we upgrade."
**Related:** engine version upgrade, warning vs error, changelog, documentation
**Plain:** An old way of doing something that is on its way out. It works today but may disappear.
**Simple:** A ticket machine with a sign saying it will be removed next year. Use the new one while both are there.

### plugin (engine extension)
**Meaning:** A package that adds features to a game engine, such as dialogue tools, terrain editing or a store connection. Each one must match the engine version and target platforms, and an abandoned plugin can block an upgrade.
**Usage:** "The save plugin has no console support, check that before we build on it."
**Related:** asset store, native plugin, engine version upgrade, software license
**Plain:** An add-on that gives the game-making software an extra ability, so you don't have to build it yourself.
**Simple:** A roof rack for a car: handy, but it has to fit your model and may not fit the next one.

### native plugin (platform plugin, DLL)
**Meaning:** A compiled library, such as a DLL on Windows, that engine scripts call to reach platform features or fast native code. It must be built for every target platform and processor, and a fault in it can crash the whole game.
**Usage:** "The vibration works on Android but not iOS, we only have the native plugin for one of them."
**Related:** plugin, C++ in games, software development kit, cross-platform development
**Plain:** A piece of ready-built machine code that lets the game use special abilities of a particular device. DLL means dynamic-link library.
**Simple:** A travel plug adapter: you need the right one for each country, or nothing powers up.

### project structure (folder organization)
**Meaning:** The way scripts, art, audio and scenes are arranged in a game project, commonly grouped by type or by feature. Moving files should happen inside the engine editor so references between assets don't break.
**Usage:** "Group it by feature, so everything about the boss lives in one folder."
**Related:** naming convention, asset pipeline, version control, prefab
**Plain:** The folder layout of a game project, so everyone knows where things belong.
**Simple:** A toolbox with labeled drawers. Nobody spends ten minutes hunting for the one screwdriver.

### naming convention (asset prefixes)
**Meaning:** A team rule for naming files and objects, such as T_ for textures, SM_ for static meshes and BP_ for Blueprints in Unreal projects. It makes assets searchable and lets scripts check imports automatically.
**Usage:** "Rename it to T_Rock_Normal, otherwise nobody will find it."
**Related:** project structure, asset pipeline, static mesh, coding style
**Plain:** Everyone names files the same way, so the name alone says what kind of thing it is.
**Simple:** Labeling jars "spice", "flour" or "sugar" first, so similar things line up together on the shelf.

### merge conflict in scenes (scene file conflict)
**Meaning:** What happens when two people change the same scene or prefab file and version control can't combine the edits safely. Teams avoid it by splitting levels into smaller scenes and prefabs, locking files or using the engine's merge tools.
**Usage:** "We both edited the town scene, one of us has to redo the work by hand."
**Related:** Git in game projects, file locking, prefab, version control
**Plain:** Two people changed the same level at once, and the computer can't tell how to combine their work.
**Simple:** Two people repaint the same wall, one blue and one green. Someone has to decide what stays.

### Git in game projects (version control for games)
**Meaning:** Using Git to keep the history of code, scenes and assets and to share work in a team. Game projects ignore generated folders and usually add Git LFS (Large File Storage) for big binary files such as textures and audio.
**Usage:** "Set up Git LFS before you commit the audio, or the repository will balloon."
**Related:** gitignore for game engines, Git LFS, merge conflict in scenes, branch
**Plain:** Git records every change to a project, so a team can work together and go back when something breaks.
**Simple:** Save slots for your whole game project: if a change ruins the level, load an earlier one.

### gitignore for game engines (Library, .godot, Intermediate)
**Meaning:** A .gitignore file listing generated folders that shouldn't be committed, such as Library in Unity, .godot in Godot 4 and Intermediate, Saved and DerivedDataCache in Unreal. The engine rebuilds them from the source files.
**Usage:** "Why is the repo several gigabytes? Someone committed the Library folder."
**Related:** Git in game projects, build artifact, asset import, Git LFS
**Plain:** A list telling the history tool which folders to skip because the computer can recreate them.
**Simple:** When moving house you pack the ingredients and recipes, not yesterday's dirty dishes.
