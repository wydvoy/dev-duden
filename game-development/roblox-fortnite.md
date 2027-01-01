# Roblox and Fortnite Creation

Terms for building, scripting and monetizing games inside the Roblox and Fortnite platforms.

### RemoteEvent (Roblox remote, FireServer, FireClient)
**Meaning:** A Roblox object that sends one-way messages between a client and the server without waiting for an answer. Exploiters can fire remotes with any arguments, so the server must check every value it receives.
**Usage:** "The shop RemoteEvent trusts the price sent by the client; look the price up on the server instead."
**Related:** RemoteFunction, LocalScript, server validation, RPC
**Plain:** A way for a player's device and the game's server to send each other notes in a Roblox game. The server must not believe every note.
**Simple:** Like dropping an order slip into a kitchen hatch: the cook still checks that the dish is on the menu.

### RemoteFunction (InvokeServer, OnServerInvoke)
**Meaning:** A Roblox object for two-way calls: the caller sends a request and waits until the other side returns a value. Invoking a client from the server is risky, because a client that never answers can leave the server code waiting.
**Usage:** "Use a RemoteFunction to fetch the inventory, but never invoke the client from the server for it."
**Related:** RemoteEvent, LocalScript, RPC, server validation
**Plain:** A question sent between a player's device and the Roblox server, where the asker waits for the reply.
**Simple:** Like phoning a shop to ask whether something is in stock and staying on the line until they answer.

### LocalScript (Roblox client script)
**Meaning:** A Roblox script that runs on the player's device and handles input, camera and interface. Everything in it can be read and altered by exploiters, so rewards, damage and purchases belong in server scripts.
**Usage:** "Move the coin reward out of the LocalScript, or someone will give themselves a million coins."
**Related:** RemoteEvent, ModuleScript, client-authoritative, ServerScriptService
**Plain:** Game code that runs on each player's own device. It is good for buttons and camera, but not for deciding who gets rewards.
**Simple:** Like letting guests pour their own water but keeping the cash register behind the counter.

### ModuleScript (Roblox require)
**Meaning:** A Roblox script that returns one value, usually a table of functions or data, and is loaded with require. The result is cached per environment, so the server and each client get their own separate copy of its state.
**Usage:** "Put the weapon stats in a ModuleScript so the server and the UI read the same numbers."
**Related:** LocalScript, ReplicatedStorage, Roblox Studio
**Plain:** A shared piece of Roblox code or data that other scripts can load instead of copying it.
**Simple:** Like one recipe card in a family kitchen that every cook takes out instead of writing their own version.

### ReplicatedStorage
**Meaning:** A Roblox container whose contents are visible to both the server and every client, used for shared modules, remotes and models. Anything stored there can be copied by exploiters, so secrets stay in server-only containers.
**Usage:** "Move the anti-cheat thresholds out of ReplicatedStorage; every client can read them there."
**Related:** ServerScriptService, RemoteEvent, ModuleScript, LocalScript
**Plain:** A shared folder in a Roblox game that both the server and all players' devices can see.
**Simple:** Like the notice board in a hallway: handy for shared plans, wrong for the safe's combination.

### ServerScriptService (ServerStorage)
**Meaning:** The Roblox container for scripts that run only on the server and are never sent to clients. Its sibling ServerStorage holds server-only objects such as maps and models that are cloned into the world when needed.
**Usage:** "Round logic lives in ServerScriptService, and the maps wait in ServerStorage until we clone one."
**Related:** ReplicatedStorage, LocalScript, server validation, ModuleScript
**Plain:** The private area of a Roblox game where the server's own code sits, out of players' reach.
**Simple:** Like the staff room behind a shop, where customers never see the rota or the stock.

### Roblox data stores (DataStoreService, UpdateAsync)
**Meaning:** Roblox's cloud storage for saving data such as player progress between sessions, accessed by key from server scripts. Calls can fail or be throttled, so games retry with backoff and prefer UpdateAsync when a write depends on the current value.
**Usage:** "Wrap the data store call in pcall and retry, otherwise one failed save wipes an hour of progress."
**Related:** session locking, save systems, exponential backoff, ServerScriptService
**Plain:** The online storage where a Roblox game keeps each player's progress for next time.
**Simple:** Like a coat check: you hand your things in under your number and get the same things back tomorrow.

### session locking (save data session lock)
**Meaning:** Marking a player's saved data as owned by one game server while they play, so a second server cannot load or overwrite it at the same time. It prevents lost progress and item duplication when players hop between servers.
**Usage:** "Trading needs session locking first, or players will duplicate pets by hopping servers."
**Related:** Roblox data stores, item duplication exploit, race condition
**Plain:** A rule that only one game server may handle a player's save at a time, so copies cannot get mixed up.
**Simple:** Like a library book checked out to one reader: nobody else can scribble in it until it is returned.

### instance streaming (StreamingEnabled)
**Meaning:** A Roblox feature that sends each client only the parts of the 3D world near the player and unloads distant ones, cutting join time and memory. Client scripts must cope with objects that have not arrived yet or disappear again.
**Usage:** "With instance streaming on, that LocalScript has to use WaitForChild for the far island."
**Related:** texture streaming, open world, LocalScript, interest management
**Plain:** Roblox loads only the part of the world around you instead of everything at once. Scripts must expect that some things are not there yet.
**Simple:** Like a tablecloth being unrolled just ahead of you as you walk along a very long table.

### Roblox passes and developer products (game pass, dev product)
**Meaning:** The two basic ways to sell things in a Roblox experience: a pass is bought once per account for a lasting perk, while a developer product can be bought repeatedly, such as coins. Product purchases must be granted reliably in the ProcessReceipt callback.
**Usage:** "Double XP forever is a pass; a bag of 500 coins is a developer product."
**Related:** Robux, in-app purchase, consumable, entitlement
**Plain:** One kind of purchase is bought once and lasts, the other can be bought again and again. Both are paid with Roblox's own currency.
**Simple:** A pass is a museum membership; a developer product is a coffee from the museum cafe.

### Robux (DevEx, Developer Exchange)
**Meaning:** The virtual currency of Roblox, bought with real money and spent on passes, products and avatar items. Eligible creators can convert earned Robux to real money through the Developer Exchange programme.
**Usage:** "The pass earns decent Robux, but work out the DevEx payout before you hire an artist."
**Related:** Roblox passes and developer products, soft currency / hard currency, microtransaction, UGC
**Plain:** Roblox's in-game money. Players buy it with real money, and qualifying creators can turn what they earn back into real money.
**Simple:** Like fairground tokens that stall owners can cash in at the office at the end of the day.

### CFrame (coordinate frame)
**Meaning:** The Roblox data type that stores a position and a rotation together. Multiplying two CFrames applies one relative to the other, which is how offsets, cameras and attached parts are placed.
**Usage:** "Multiply the character's CFrame by an offset so the pet always floats behind the left shoulder."
**Related:** transform, quaternion, basis vectors, local-to-world transform
**Plain:** A single value in Roblox that says both where something is and which way it is facing.
**Simple:** Like telling a friend where to stand and which wall to look at in one instruction.

### Rojo (Roblox file sync)
**Meaning:** A community tool that syncs a project of ordinary files on disk into Roblox Studio. It lets teams use an external code editor, Git, package managers and linters for Roblox development.
**Usage:** "We moved to Rojo so scripts get reviewed in Git instead of living only inside the place file."
**Related:** Roblox Studio, ModuleScript, version control, linter
**Plain:** A tool that connects normal files on your computer to Roblox's editor, so code can be tracked and reviewed.
**Simple:** Like a live link between your notebook and the classroom board: write in one and it shows up on the other.

### obby (obstacle course)
**Meaning:** A Roblox genre of obstacle courses in which players jump across platforms from checkpoint to checkpoint, with falls and hazards sending them back. It is a common first project because it needs only simple parts and scripts.
**Usage:** "Start with an obby: ten stages, checkpoints and kill bricks teach you most of Studio."
**Related:** platformer, checkpoint, kill volume, Roblox Studio
**Plain:** A Roblox game where you jump through an obstacle course, stage by stage, and fall back to the last checkpoint.
**Simple:** Like the floor-is-lava game across the sofa and chairs, with a flag marking how far you got.

### Creative device (Fortnite device, UEFN device)
**Meaning:** A ready-made gameplay object placed in a Fortnite island, such as a spawner, timer, trigger or score manager. Devices are configured with options and connected through events, and can be controlled from Verse code.
**Usage:** "Wire the trigger device to the barrier first; we only need Verse once the rounds get complicated."
**Related:** UEFN, Verse, trigger volume, visual scripting
**Plain:** A building block with ready-made game behaviour that you place in a Fortnite map and set up without much code.
**Simple:** Like plugging a motion sensor into a lamp: each box does one job, and you just connect them.

### Verse Scene Graph (UEFN entities and components)
**Meaning:** A UEFN system that builds an island from entities with components, organised in a hierarchy and scripted in Verse, with reusable prefabs. It gives creators finer control than placing ready-made devices.
**Usage:** "Build the door as a Scene Graph prefab with a Verse component, then drop forty copies in the level."
**Related:** Verse, UEFN, entity-component-system, prefab
**Plain:** A way to assemble Fortnite map objects from small reusable parts that code can control directly.
**Simple:** Like toy bricks that you click together yourself, instead of buying the finished toy car.

### Fortnite engagement payout (creator payout)
**Meaning:** Money Epic pays to eligible Fortnite island creators from a pool, shared out by measures such as active playtime, players returning on later days and new players brought in. It rewards lasting engagement rather than a single sale.
**Usage:** "The engagement payout dropped with retention, so fix the second session before buying ads."
**Related:** UEFN, retention metrics, in-island transactions, live ops
**Plain:** Payment to people who build Fortnite maps, based on how much players use them.
**Simple:** Like buskers sharing a festival's pot, with more going to those whose crowd stays and comes back.

### in-island transactions (Fortnite in-island purchases)
**Meaning:** A UEFN feature that lets eligible developers sell durable or consumable items inside their own Fortnite islands for V-Bucks through a Verse-based API. Epic's rules limit what may be sold, for example no outfits or emotes.
**Usage:** "Sell the extra plot as a durable item through in-island transactions, not as a cosmetic."
**Related:** Fortnite engagement payout, microtransaction, entitlement, UEFN
**Plain:** A way for makers of Fortnite maps to sell items that work inside their own map.
**Simple:** Like a food stall inside a theme park: it is your stall, but the park sets the rules for the menu.

### Luau language (Roblox scripting)
**Meaning:** The scripting language of Roblox, derived from Lua 5.1, with optional type annotations, gradual type checking, compound assignment and a faster virtual machine. Scripts written in it run on the server or on each player's client, depending on script type and location.
**Usage:** "Add strict mode to that module, Luau will catch the nil before we even hit play."
**Related:** Lua, ModuleScript, LocalScript, type checking
**Plain:** Luau is the programming language you use to make things happen in Roblox games.
**Simple:** It's how you write the rule "when someone steps on this button, open the door".

### Explorer window (Roblox Studio)
**Meaning:** The Studio panel that shows every object in the place as a tree of parents and children, including services, models and scripts. Developers use it to select, move, rename and organize objects, and where something sits often decides how it behaves.
**Usage:** "The script doesn't run because in the Explorer it's sitting in ReplicatedStorage."
**Related:** Properties window (Roblox Studio), Workspace, parent-child hierarchy, Roblox Studio
**Plain:** It's a list of everything your game contains, arranged like folders inside folders.
**Simple:** Like the file list on a computer: open "House" and inside you find "Door" and "Window".

### Properties window (Roblox Studio)
**Meaning:** The Studio panel listing the values of the selected object, such as position, size, color, transparency or anchoring. Changes made while editing are saved with the place, and scripts can read and change many of the same properties at runtime.
**Usage:** "Check the Properties window, that wall has CanCollide switched off."
**Related:** Explorer window (Roblox Studio), attribute, Anchored property, Roblox Studio
**Plain:** Here you see and change the settings of whatever you clicked on.
**Simple:** Like the settings card of a lamp: brightness, color, on or off.

### Workspace (Roblox)
**Meaning:** The service that holds the 3D world of a Roblox place: parts, models, terrain and characters placed in it are rendered and simulated. Objects kept elsewhere, such as in ReplicatedStorage, don't appear until something moves or copies them in.
**Usage:** "Clone the coin from ReplicatedStorage and parent it to Workspace, or nobody will see it."
**Related:** ReplicatedStorage, ServerStorage, Part, Explorer window (Roblox Studio)
**Plain:** The Workspace is the actual game world. Whatever you put in it exists there and can be seen.
**Simple:** A theater stage: props backstage exist, but the audience only sees what's carried on.

### Part (Roblox BasePart)
**Meaning:** The basic physical building block in Roblox, such as a block, sphere or wedge, with size, position, material and collision. BasePart is the shared class behind parts, MeshParts and others, so scripts check for it to handle any solid object.
**Usage:** "Use IsA BasePart in the loop so it picks up the meshes too."
**Related:** MeshPart, Anchored property, Model, CFrame
**Plain:** A Part is a single brick or shape that you build your world from.
**Simple:** Like a toy building brick: stretch it, color it, stack it, and let it fall if nothing holds it.

### MeshPart (Roblox)
**Meaning:** A physical part whose shape comes from an imported 3D mesh, with optional textures and selectable collision fidelity that trades accuracy for performance. It's how detailed models from tools such as Blender appear in a Roblox game.
**Usage:** "Set the MeshPart's collision fidelity to Box, players don't need to collide with every leaf."
**Related:** Part (Roblox BasePart), collision mesh, triangle count, SurfaceAppearance
**Plain:** It's a part with a custom shape that was made in a 3D modeling program.
**Simple:** Instead of building a chair from bricks, you bring in one finished chair sculpted elsewhere.

### Union and negate (Roblox solid modeling)
**Meaning:** Solid modeling tools in Studio: a union merges several parts into one shape, and a negated part, once unioned with others, cuts its volume out of them. The results can have complex collision and more triangles than expected.
**Usage:** "Negate a cylinder and union it with the wall to make the round window."
**Related:** MeshPart, constructive solid geometry, collision fidelity, Part
**Plain:** You can glue shapes into one, or use one shape like a cookie cutter to punch a hole in another.
**Simple:** Press a cup into rolled dough and lift out a circle: the cup was the negated shape.

### Anchored property (Roblox)
**Meaning:** A true or false setting on a part. An anchored part is not moved by gravity or collisions, though scripts can still set its position. Unanchored parts are simulated by physics and fall unless joined to something anchored.
**Usage:** "The whole bridge collapses on play, someone forgot to tick Anchored."
**Related:** WeldConstraint, physics simulation, Part (Roblox BasePart), SetNetworkOwner
**Plain:** Anchored means the object stays exactly where you put it and can't be knocked over.
**Simple:** A statue bolted to the floor, next to a vase that will topple if you bump it.

### CanCollide and CanTouch (Roblox)
**Meaning:** Two part properties. CanCollide decides whether other parts physically bump into it or pass through. CanTouch decides whether it can trigger Touched events. An invisible trigger zone usually has CanCollide off and CanTouch on.
**Usage:** "Turn CanCollide off on the checkpoint pad and keep CanTouch on, so players run right through it."
**Related:** Touched event, collision group, CanQuery, Anchored property
**Plain:** One switch makes an object solid. The other lets it notice when something touches it.
**Simple:** A light beam in a shop doorway: you walk straight through, and it still rings the bell.

### WeldConstraint (Roblox)
**Meaning:** A constraint that holds two parts in their current relative position and rotation, so physics treats them as one rigid assembly. You set Part0 and Part1. If one part of the assembly is anchored, the whole assembly stays put.
**Usage:** "Weld the sword blade to the handle and unanchor both, or only the handle follows the hand."
**Related:** Motor6D, assembly, Anchored property, constraint
**Plain:** It glues two objects together so they move as one piece.
**Simple:** Taping a flag to a stick: wave the stick and the flag comes along.

### Motor6D (Roblox character joint)
**Meaning:** A joint connecting two parts with offsets that can be animated, used between the limbs and torso of character rigs. Animations drive it to swing arms and legs, which a fixed weld would not allow.
**Usage:** "Connect the gun with a Motor6D so the reload animation can move it."
**Related:** rig, WeldConstraint, Animator, R6 and R15
**Plain:** It's a movable joint, like a shoulder or knee, that animations can turn.
**Simple:** The pins in a paper puppet that let the arm swing while staying attached.

### Attachment (Roblox)
**Meaning:** An object parented to a part that marks a position and orientation relative to it. Constraints, beams, trails and particle emitters use attachments as anchor points, and they move with the part.
**Usage:** "Put two attachments on the blade tip and base and hang the Trail between them."
**Related:** constraint, Beam, ParticleEmitter, CFrame
**Plain:** It's a marked spot on an object where other things, such as ropes or sparks, can be fixed.
**Simple:** The hook on a wall that says exactly where the picture hangs.

### Model and PrimaryPart (Roblox)
**Meaning:** A Model groups parts and other objects into one unit, such as a car or a tree. Its optional PrimaryPart is the reference part that defines the model's pivot when set, so the group can be positioned consistently.
**Usage:** "Set the chassis as PrimaryPart, then the car rotates around its middle."
**Related:** PivotTo, Part (Roblox BasePart), Explorer window (Roblox Studio), HumanoidRootPart
**Plain:** A model is a bundle of pieces treated as one thing, with one main piece that marks where it is.
**Simple:** A food tray with plate, cup and fork: carry the tray and everything goes with it.

### PivotTo (Roblox)
**Meaning:** A method that moves a model or part so that its pivot lands at a given CFrame (position plus rotation), carrying all contained parts along in their relative places. It's used for teleporting, spawning and placing things.
**Usage:** "Use PivotTo to move the whole character, setting just one leg's position pulls it apart."
**Related:** CFrame, Model and PrimaryPart, spawn point, TeleportService
**Plain:** It's a command that picks up a whole object and sets it down at a new spot, turned the way you want.
**Simple:** Moving a chess piece: you lift the whole piece, not its head first and base later.

### Humanoid (Roblox)
**Meaning:** An object inside a character model that gives it health, walking, jumping and behavior states. Scripts change values such as WalkSpeed or call MoveTo for NPCs, and listen for events like Died.
**Usage:** "Lower the Humanoid's WalkSpeed while the player carries the crate."
**Related:** HumanoidRootPart, CharacterAdded, Animator, R6 and R15
**Plain:** It's the piece that turns a bunch of body parts into a character that can walk, jump and get hurt.
**Simple:** A shop mannequin is just parts. Add this and it can stroll around and have a health bar.

### HumanoidRootPart (Roblox)
**Meaning:** The invisible main part of a Humanoid character, usually the model's PrimaryPart, to which the rest of the body is jointed. Scripts use its position for distance checks and move characters by moving it.
**Usage:** "Measure the distance from the HumanoidRootPart, the hands swing around too much."
**Related:** Humanoid, Model and PrimaryPart, PivotTo, magnitude
**Plain:** It's a hidden block in the middle of a character that stands for where the character is.
**Simple:** The handle in the middle of a puppet: move it and the whole puppet goes along.

### R6 and R15 (Roblox rig types)
**Meaning:** The two standard avatar skeletons in Roblox. R6 has six body parts and a stiff, classic look, while R15 has fifteen and bends at more joints. Animations and scripts made for one often don't work on the other.
**Usage:** "The emote looks broken because it was made for R6 and the game forces R15."
**Related:** rig, Motor6D, Animator, Humanoid
**Plain:** These are two kinds of character bodies: a simple one with six pieces and a bendier one with fifteen.
**Simple:** A wooden toy figure with straight arms next to a doll with elbows and knees.

### WaitForChild (Roblox)
**Meaning:** A method that pauses a script until a named child object exists, with an optional timeout. Client scripts need it because objects may not have arrived from the server yet when the script starts.
**Usage:** "Use WaitForChild on the remote, on slow phones it isn't there in the first moment."
**Related:** FindFirstChild, replication, LocalScript, GetService
**Plain:** It tells the script to wait patiently until something has loaded before using it.
**Simple:** You don't start setting the table until the plates have actually been delivered.

### FindFirstChild (Roblox)
**Meaning:** A method that looks for a child by name right now and returns it, or nil if there is none, without waiting or raising an error. Scripts use it to check whether optional objects exist, such as a Humanoid in whatever touched a part.
**Usage:** "Do a FindFirstChild for the Humanoid first, the ball touches the floor too."
**Related:** WaitForChild, nil, FindFirstAncestor, Touched event
**Plain:** The script checks whether something is there. If not, it gets "nothing" back and can carry on.
**Simple:** Peeking into the fridge for milk: either you take it, or you notice it's missing and do something else.

### Instance.new (Roblox)
**Meaning:** The function that creates a new object of a given class, such as a Part, Folder or RemoteEvent, from code. The object only appears in the game once it's parented, and it's usually best to set its properties first.
**Usage:** "Create the part with Instance.new, set size and color, then parent it last."
**Related:** Clone, Workspace, parent-child hierarchy, Debris service
**Plain:** It makes a brand new object while the game is running.
**Simple:** Baking a fresh cookie from a named cutter, then choosing which plate to put it on.

### GetService (Roblox services)
**Meaning:** The method on the game object that returns a built-in service, such as Players, TweenService or DataStoreService. Using it is safer than naming the object directly, since it works even if the service was renamed or not yet created.
**Usage:** "Put all the GetService calls at the top of the script."
**Related:** Players service, RunService, TweenService, DataStoreService
**Plain:** Roblox offers ready-made helpers for jobs like saving data, and this is how a script asks for one.
**Simple:** Calling the front desk and asking for housekeeping, instead of wandering the halls to find them.

### Players service (Roblox PlayerAdded)
**Meaning:** The service that tracks everyone in the current server. Its PlayerAdded and PlayerRemoving events are where games load and save data and set up each person. Code should also handle players who joined before the event was connected.
**Usage:** "Loop over GetPlayers after connecting PlayerAdded, in Studio you sometimes join before the script runs."
**Related:** CharacterAdded, leaderstats, DataStore, GetService
**Plain:** It's the guest list of a game server, and it tells your code when someone arrives or leaves.
**Simple:** A receptionist who hands out a locker to each arriving guest and collects it when they leave.

### CharacterAdded (Roblox)
**Meaning:** An event on a Player that fires when their character model is created, both on first spawn and after every respawn. Setup that applies to the body, such as speed or accessories, has to happen here each time.
**Usage:** "The speed boost vanishes after dying because you only set it once, hook CharacterAdded."
**Related:** Players service, Humanoid, respawn, WaitForChild
**Plain:** It's a signal that a player's body has just appeared in the world, which happens again after each death.
**Simple:** Each time a new game piece is put on the board, you give it its hat again.

### Touched event (Roblox)
**Meaning:** An event that fires when another part comes into physical contact with a part. It can fire many times in a moment and misses some cases, so scripts check what touched them, use a cooldown, or query overlapping parts instead.
**Usage:** "One step on the lava fired Touched a dozen times, add a debounce."
**Related:** debounce, CanCollide and CanTouch, spatial query, FindFirstChild
**Plain:** The game tells your script that something has bumped into an object.
**Simple:** A doorbell that rings for every finger on it, so you decide to answer only once.

### debounce (Roblox cooldown flag)
**Meaning:** A variable or table that records that an action is already running or happened recently, so the code ignores repeats until a delay has passed. It's common with Touched events and buttons, often tracked per player. The server must enforce cooldowns that matter.
**Usage:** "Key the debounce by player, or one person on the pad blocks everyone else."
**Related:** Touched event, task library, cooldown, RemoteEvent
**Plain:** It's a "wait a moment" rule that stops one action from happening over and over at once.
**Simple:** A lift button that ignores your tenth press because it already heard the first.

### leaderstats (Roblox leaderboard values)
**Meaning:** A folder named exactly leaderstats inside a Player. Value objects in it, such as an IntValue for coins, show up automatically in the in-game player list. They are for display and live state, so keeping them between sessions needs separate data saving.
**Usage:** "Create the leaderstats folder on the server in PlayerAdded, then the coins show next to every name."
**Related:** Players service, IntValue, DataStoreService, leaderboard
**Plain:** Put a player's score in this specially named folder and Roblox shows it in the list of players.
**Simple:** A scoreboard that reads whatever cards you slip into the slot with the right label.

### RunService (Roblox Heartbeat, RenderStepped)
**Meaning:** The service with per-frame events. Heartbeat fires after physics each frame, while RenderStepped runs on the client before a frame is drawn and suits camera updates. Handlers receive the elapsed time, and heavy work there lowers frame rate.
**Usage:** "Multiply by delta time in the Heartbeat loop or the platform speeds up on fast machines."
**Related:** delta time, game loop, task library, MicroProfiler
**Plain:** It lets your code do a small step every single frame, for things that must move smoothly.
**Simple:** A drummer's steady beat: on every hit you move the platform a tiny bit further.

### TweenService (Roblox)
**Meaning:** The service that smoothly changes properties such as position, size, color or transparency from current values to targets over a set time with an easing style. A tween played on the server replicates in steps, so visual ones are often run on clients.
**Usage:** "Use TweenService to slide the door up over one second with a soft stop."
**Related:** tweening, easing function, GetService, CFrame
**Plain:** It animates a change gradually instead of jumping straight to the result.
**Simple:** A dimmer that fades the light up slowly rather than a switch that snaps it on.

### UserInputService (Roblox)
**Meaning:** A client-side service that reports keyboard, mouse, touch and gamepad input through events such as InputBegan. Its gameProcessed flag says that Roblox or the interface already used the input, for example while typing in chat.
**Usage:** "Return early if gameProcessed is true, or typing in chat makes you dash."
**Related:** ContextActionService, LocalScript, input mapping, ProximityPrompt
**Plain:** It tells your code which key, button or screen tap the player just used.
**Simple:** A listener at the keyboard who says "they pressed space" and also "but they were only writing a message".

### ContextActionService (Roblox)
**Meaning:** A service that binds a named action to one or more inputs while it applies, such as holding a certain tool, and unbinds it afterwards. It can also create an on-screen button for touch devices.
**Usage:** "Bind the reload action when the gun is equipped, mobile players get the button for free."
**Related:** UserInputService, Tool (Roblox Backpack), input mapping, touch controls
**Plain:** You connect a move like "reload" to keys and phone buttons, only for as long as it makes sense.
**Simple:** A car's wiper lever does its job in the driving seat, and nothing when you're not in the car.

### ProximityPrompt (Roblox)
**Meaning:** A built-in object that shows an interaction hint when a player is near and in range, such as "press E to open", with optional hold duration. It works with keyboard, gamepad and touch, and its Triggered event tells the server which player used it.
**Usage:** "Add a ProximityPrompt to the chest with a one second hold."
**Related:** ClickDetector, RemoteEvent, UserInputService, interaction system
**Plain:** It's a ready-made pop-up that appears when you walk up to something you can use.
**Simple:** A sign lighting up "push to open" only when you're standing at the door.

### ClickDetector (Roblox)
**Meaning:** An object placed in a part or model that lets players click or tap it from within a maximum distance, and fires events such as MouseClick with the player as argument. It suits buttons and levers in the world.
**Usage:** "Drop a ClickDetector in the lever and check the player's distance again on the server."
**Related:** ProximityPrompt, MouseClick event, Part (Roblox BasePart), exploiter
**Plain:** Add this to an object and players can click on it to make something happen.
**Simple:** Turning a plain painted button on a wall into one that really works.

### CollectionService (Roblox tags)
**Meaning:** A service for adding tags to objects and finding all objects with a tag, including ones added later through signals. One script can then handle every lava brick or door, instead of copying a script into each.
**Usage:** "Tag all the spikes as Hazard and let one server script handle them."
**Related:** attribute, GetService, component pattern, Maid and Janitor
**Plain:** You stick labels on objects and then control everything with the same label at once.
**Simple:** Put a red sticker on each plant that needs water, then just follow the stickers.

### PathfindingService (Roblox)
**Meaning:** A service that computes a walking route between two points around obstacles and returns waypoints, some of which require a jump. Scripts move the NPC along them and compute again when the path gets blocked.
**Usage:** "The zombie walks into the wall, use PathfindingService instead of MoveTo straight at the player."
**Related:** pathfinding, navmesh, waypoint, Humanoid
**Plain:** It works out how a computer-controlled character can get somewhere without walking into things.
**Simple:** Like a map app giving turn-by-turn directions around a closed road.

### MarketplaceService (Roblox ProcessReceipt)
**Meaning:** The service that prompts and checks purchases. For developer products, a server callback grants the item and confirms only once it is safely given, because unconfirmed receipts are delivered again. ProcessReceipt is the older callback, BindReceiptHandler the newer one.
**Usage:** "Save the purchase ID before returning PurchaseGranted, or a crash can lose or double the coins."
**Related:** developer product, game pass, DataStoreService, idempotency
**Plain:** It handles buying things with Robux, Roblox's virtual money, and makes sure buyers get what they paid for.
**Simple:** A shop keeps the order slip on the counter until the parcel has really been handed over.

### TeleportService (Roblox)
**Meaning:** The service that sends players from one server to another, in the same place or a different one within an experience, for lobbies and matches. Teleports can fail, so games handle errors and retry.
**Usage:** "Reserve a server and teleport the whole party there with TeleportAsync."
**Related:** Roblox place and experience, reserved server, matchmaking, MessagingService
**Plain:** It moves players from one part of a game, such as the lobby, into another, such as a match.
**Simple:** A shuttle bus from the waiting area to the playing field, which now and then needs a second try.

### MessagingService and MemoryStoreService (Roblox)
**Meaning:** Two services for communication across servers. MessagingService publishes short messages to subscribers on other servers, without guaranteed delivery. MemoryStoreService holds fast, temporary shared data such as queues and sorted maps that expire.
**Usage:** "Put waiting players in a MemoryStore queue and announce new matches through MessagingService."
**Related:** DataStoreService, TeleportService, publish-subscribe, matchmaking
**Plain:** They let different copies of your game running at the same time talk to each other and share short-lived notes.
**Simple:** One is a radio call between shops, the other a shared whiteboard that gets wiped after a while.

### StarterGui and PlayerGui (Roblox)
**Meaning:** StarterGui is the container where UI is designed. When a player joins or their character spawns, its contents are copied into that player's PlayerGui, which is what they actually see. Scripts must change the copy.
**Usage:** "You're editing the label in StarterGui, change the one in PlayerGui instead."
**Related:** ScreenGui, LocalScript, CharacterAdded, ResetOnSpawn
**Plain:** One folder holds the master design of the menus, and each player gets their own copy.
**Simple:** Writing on the original form doesn't change the photocopy already in someone's hand.

### ScreenGui, SurfaceGui and BillboardGui (Roblox)
**Meaning:** Three containers for interface elements. A ScreenGui draws flat on the player's screen, a SurfaceGui sits on the face of a part like a poster, and a BillboardGui floats at a 3D position and always faces the camera.
**Usage:** "Names above heads go in a BillboardGui, the shop menu in a ScreenGui."
**Related:** StarterGui and PlayerGui, UDim2, HUD, diegetic UI
**Plain:** They decide where text and buttons appear: on your screen, on a wall, or hovering over something.
**Simple:** A sticker on your glasses, a poster on a wall, and a balloon tag that always turns toward you.

### UDim2 (Roblox scale and offset)
**Meaning:** The value type for UI position and size. Each axis has a Scale, a fraction of the parent's size, plus an Offset in pixels. Using mostly scale lets interfaces adapt to phones and large screens.
**Usage:** "Use UDim2 with scale for the panel, the pixel offsets push it off screen on phones."
**Related:** ScreenGui, UIAspectRatioConstraint, anchor point, UI scaling
**Plain:** You can say "half the width of the box" and "minus ten dots" in the same measurement.
**Simple:** "Hang the picture in the middle of the wall, then two fingers to the left."

### StarterPlayerScripts and StarterCharacterScripts (Roblox)
**Meaning:** Folders under StarterPlayer for client code. Scripts in StarterPlayerScripts are copied once when the player joins and stay through respawns, while those in StarterCharacterScripts go into each new character and start over.
**Usage:** "The camera script belongs in StarterPlayerScripts, it shouldn't restart on every death."
**Related:** LocalScript, CharacterAdded, StarterGui and PlayerGui, respawn
**Plain:** One folder is for code that stays with the player, the other for code tied to the current body.
**Simple:** Your wallet stays with you all day. The paint on your work shirt goes when you change shirts.

### Tool (Roblox Backpack)
**Meaning:** An object a player can keep in their Backpack, equip and use, such as a sword or flashlight, usually with a part named Handle held in the hand. Events like Equipped and Activated drive its behavior.
**Usage:** "Connect Activated on the Tool and let the server check the cooldown before dealing damage."
**Related:** ContextActionService, Humanoid, inventory, RemoteEvent
**Plain:** It's an item a character can carry, take out and use.
**Simple:** A torch in your backpack does nothing until you take it in your hand and click.

### Animator and AnimationTrack (Roblox)
**Meaning:** The Animator, found in a Humanoid or AnimationController, loads an Animation and returns an AnimationTrack. The track is played, stopped, faded and given a priority that decides which animation wins on the same joints.
**Usage:** "The attack doesn't show because the walk track has a higher priority."
**Related:** Humanoid, Motor6D, animation priority, R6 and R15
**Plain:** One object plays movements on a character, and each movement it loads can be started and stopped.
**Simple:** A music player and its songs: you load a song, press play, fade it out.

### task library (Roblox task.wait, task.spawn)
**Meaning:** Built-in scheduling functions: task.wait pauses the current thread, task.spawn starts a function at once, task.defer runs it slightly later, and task.delay after a time. It replaces the older global wait, spawn and delay.
**Usage:** "Wrap the loop in task.spawn so the rest of the script keeps going."
**Related:** coroutine, RunService, Parallel Luau, debounce
**Plain:** These commands let a script wait, or start several jobs that take turns without blocking each other.
**Simple:** Setting an egg timer and getting on with other chores until it rings.

### pcall (Roblox protected call)
**Meaning:** A function that runs another function and catches any error, returning success or failure plus the result or message. Roblox code uses it around calls that can fail for outside reasons, such as data store requests, often with retries.
**Usage:** "Never call SetAsync without a pcall, one outage and the whole save script dies."
**Related:** error handling, DataStoreService, task library, retry
**Plain:** It lets the script try something risky and carry on even if it goes wrong.
**Simple:** Trying a door handle gently: if it's locked you note that and try later, without falling over.

### Parallel Luau (Roblox Actors)
**Meaning:** A way to run parts of Roblox scripts on several CPU cores. Scripts are placed under Actor objects, switch with task.desynchronize for parallel work and task.synchronize back before changing most objects. It pays off for many independent calculations.
**Usage:** "Split the terrain generation over a few Actors with Parallel Luau."
**Related:** multithreading, Actor, task library, race condition
**Plain:** Normally scripts take turns. This lets some of them really work at the same time.
**Simple:** Several people each counting their own box of coins, then meeting to write the totals down one by one.

### Maid and Janitor (Roblox cleanup pattern)
**Meaning:** Community helper objects that collect event connections, instances and functions and clean them all up with one call, for example when a character dies or a menu closes. This prevents leaks and handlers that keep firing.
**Usage:** "Give every connection to the Janitor and call cleanup when the round ends."
**Related:** memory leak, RBXScriptConnection, Destroy, CharacterAdded
**Plain:** It keeps a list of everything temporary you set up and tidies it all away at once.
**Simple:** A party host who writes down every borrowed chair, so all of them go back the next morning.

### Knit (Roblox framework)
**Meaning:** A community-made framework that organizes a Roblox game into services on the server and controllers on the client, with its own wrapper for communication between them. Its author has archived it and it no longer gets updates, so it mostly matters for existing projects.
**Usage:** "This project uses Knit, so the shop logic lives in a service and the client calls it from a controller."
**Related:** ModuleScript, RemoteEvent, RemoteFunction, service pattern
**Plain:** It's a ready-made structure that gives a game's code clear places to live.
**Simple:** Labeled drawers for a workshop: server tools here, player-side tools there, and one hatch between them.

### Wally (Roblox package manager)
**Meaning:** A package manager for Roblox projects. Dependencies are listed in a wally.toml file and installed into project folders, usually synced into Studio with a tool such as Rojo, so versions are recorded with the code.
**Usage:** "Add the library to wally.toml and run wally install instead of copying the module by hand."
**Related:** Rojo, ModuleScript, package manager, semantic versioning
**Plain:** It fetches the ready-made code your project needs and keeps a note of which versions.
**Simple:** A shopping list that someone else fills for you, with the exact brand and size every time.

### ProfileStore (Roblox ProfileService)
**Meaning:** A community library for saving player data on top of Roblox data stores, the successor to ProfileService by the same author. It locks a player's profile to one server at a time and autosaves, which helps prevent lost or duplicated items.
**Usage:** "Switch saving to ProfileStore so two servers can't write the same inventory."
**Related:** DataStoreService, session locking, item duplication, Players service
**Plain:** It's free, ready-made code that saves players' progress more safely.
**Simple:** A library card marked "in use", so the same record can't be edited at two desks at once.

### Roblox exploiter (script executor)
**Meaning:** A player who uses unauthorized software to run their own code on their client, where they can change local objects and send any remote request. Games defend by validating everything on the server and never trusting values sent by clients.
**Usage:** "An exploiter is firing the sell remote with huge amounts, check the inventory on the server."
**Related:** RemoteEvent, server validation, FilteringEnabled, anti-cheat
**Plain:** It's a cheater who tampers with the game on their own device, so the server has to double-check what it's told.
**Simple:** A customer can scribble any price on their own note, which is why the till looks up the real one.

### FilteringEnabled (Roblox client-server boundary)
**Meaning:** The Roblox rule that most changes made by a client stay on that client and don't replicate to the server or others. It's now always on. To change shared state, a client sends a remote request that the server checks.
**Usage:** "The door only opens for you because you opened it in a LocalScript, that's FilteringEnabled at work."
**Related:** replication, RemoteEvent, server authority, LocalScript
**Plain:** What you change on your own device stays there. Only the server's changes count for everyone.
**Simple:** Drawing on your own copy of a map doesn't put lines on anyone else's.

### SetNetworkOwner (Roblox physics ownership)
**Meaning:** A server method that chooses whether a particular player's client or the server simulates the physics of an unanchored assembly. Client ownership feels responsive for vehicles, but that client can then move it arbitrarily. The newer server authority mode can keep such objects on the server and predict them locally.
**Usage:** "Give the driver network ownership of the car and the steering stops feeling delayed."
**Related:** network ownership, Anchored property, replication, Roblox exploiter
**Plain:** It decides whose computer works out how a loose object moves.
**Simple:** Handing one child the remote-control car: it reacts instantly for them, and everyone else trusts what they do.

### Toolbox and free models (Roblox backdoor scripts)
**Meaning:** The Toolbox offers community assets to insert into a game. Some free models hide scripts that give outsiders control or add unwanted content. Check every included script, be suspicious of obscured code and loading outside modules, and prefer trusted creators.
**Usage:** "That free tree came with a hidden script, delete it and search the place for others."
**Related:** backdoor, ModuleScript, require, code review
**Plain:** Free ready-made objects are handy, but some carry hidden code that can take over your game.
**Simple:** A free second-hand teddy bear is lovely, but check the stuffing before putting it in the crib.

### Roblox place and experience (universe)
**Meaning:** A place is one Roblox world file, such as a lobby or a level. An experience, also called a universe in the APIs, is the published game that groups a start place and any others, which share data stores and products.
**Usage:** "The arena is a second place in the same experience, so it can read the same saves."
**Related:** TeleportService, DataStoreService, place ID, Roblox Studio
**Plain:** An experience is the whole game. Places are its separate maps.
**Simple:** A theme park is the experience, and each themed area with its own gate is a place.

### private server (Roblox VIP server)
**Meaning:** A separate server of an experience that one player owns and controls access to, formerly called a VIP server. The game's creator decides whether to offer it, free or for a monthly Robux fee. Scripts can detect it and should consider rules such as economy farming.
**Usage:** "Disable ranked rewards in private servers, or friends will farm each other."
**Related:** reserved server, game pass, TeleportService, matchmaking
**Plain:** It's your own copy of the game where only people you invite can join.
**Simple:** Renting the whole bowling lane for your friends instead of sharing with strangers.

### Roblox UGC items (avatar marketplace)
**Meaning:** UGC means user-generated content: accessories, clothing, bodies and similar avatar items that creators upload and sell in the Roblox marketplace, earning a share in Robux. Uploads must meet technical specifications and moderation rules.
**Usage:** "The hat failed UGC validation, it's over the triangle limit."
**Related:** MeshPart, Robux, Developer Exchange, moderation
**Plain:** These are hats, outfits and other looks made by players that others can buy for their characters.
**Simple:** A market stall where hobby tailors sell costumes for everyone's dolls.

### MicroProfiler (Roblox)
**Meaning:** Roblox's built-in performance tool that draws a timeline of each frame across threads, showing how long scripts, physics and rendering take. Developers can label their own code sections to find the cause of spikes, also on live servers and devices.
**Usage:** "Open the MicroProfiler and pause on a spike, I bet it's the loop over every part."
**Related:** profiler, frame time, RunService, Parallel Luau
**Plain:** It shows where the game spends its time in each moment, so you can find what causes stutter.
**Simple:** A stopwatch on every worker, showing who made the whole line wait.

### Verse device (UEFN creative_device)
**Meaning:** A class written in Verse that derives from creative_device and is placed in a UEFN level like other devices. Its OnBegin method starts when the game does, and editable fields connect it to buttons, spawners and other devices.
**Usage:** "Expose the button as an editable field on the Verse device and assign it in the level."
**Related:** Verse, UEFN, device, OnBegin
**Plain:** It's your own custom gadget for a Fortnite map, whose behavior you write in code.
**Simple:** Building your own switchbox and wiring the doors and lamps of a room into it.

### island in UEFN (Fortnite island)
**Meaning:** A playable map or game made with Fortnite Creative or Unreal Editor for Fortnite (UEFN). Creators publish it for review under Epic's rules, and players reach it through discovery or its island code.
**Usage:** "Push a private version of the island and test the round timer with a full lobby."
**Related:** UEFN, Verse, island code, Fortnite Creative
**Plain:** An island is your own game inside Fortnite that other people can visit and play.
**Simple:** A stall at a huge fair: you build what happens inside, and visitors find it by its number or the signs.
