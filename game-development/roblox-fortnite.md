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
