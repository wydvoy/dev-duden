# Gameplay Systems

Terms for common gameplay mechanics such as health, cooldowns, loot and progression.

### buffs and debuffs (status effects)
**Meaning:** Temporary modifiers applied to a character that change stats or behaviour, such as haste, shields, poison or slow. A buff helps, a debuff hinders; status effect systems handle duration, stacking rules, ticking and removal.
**Usage:** "Poison should refresh its duration instead of stacking, or the debuff gets out of hand."
**Related:** cooldown, damage system, stat modifier, game balance
**Plain:** Temporary boosts (buffs) or penalties (debuffs) placed on a game character, like moving faster for ten seconds or losing health each second from poison.
**Simple:** Like drinking coffee for a short burst of energy, or catching a cold that slows you down for a few days.

### cooldown (ability cooldown)
**Meaning:** The minimum time that must pass after using an ability or action before it can be used again, usually tracked as a timer per ability and shown on the UI. A core tool for pacing and balance.
**Usage:** "Bump the dash cooldown to three seconds; players are chaining it through every fight."
**Related:** buffs and debuffs, game balance, HUD, ability system
**Plain:** A waiting time after using a special move in a game before you can use it again.
**Simple:** Like a microwave that won't start again until the previous minute is over.

### damage system (damage types, resistances)
**Meaning:** The rules and code that compute and apply damage: base damage, types like physical or fire, critical hits, armour and resistances, and modifiers, ending in a change to health and events such as hit reactions or death.
**Usage:** "Route all hits through the damage system so fire resistance applies to traps as well as spells."
**Related:** health system, hitbox and hurtbox, buffs and debuffs, game balance
**Plain:** The rules a game uses to work out how much harm an attack does, taking into account things like the kind of attack and the target's armour.
**Simple:** Like a referee scoring a punch: how hard it was, where it landed, and whether the opponent was wearing pads.

### dialogue system (dialogue tree, branching dialogue)
**Meaning:** Data and runtime that drive in-game conversations: lines, speakers, player choices and conditions arranged as a tree or graph, with flags and variables that track what was said and unlock branches.
**Usage:** "Add a condition on that dialogue node so the option only appears if you've met the smuggler."
**Related:** NPC, quest system, localization, game state
**Plain:** The part of a game that runs conversations with characters, letting the player pick replies that lead the talk in different directions.
**Simple:** Like a choose-your-own-adventure book: pick an answer, then turn to the page that continues from it.

### game state (game flow, game state machine)
**Meaning:** The high-level states a game moves between, such as boot, main menu, loading, playing, paused and game over, plus the transitions between them. Usually implemented as a state machine that loads scenes and enables systems per state.
**Usage:** "Pausing should go through the game state machine so input and timers stop consistently."
**Related:** finite state machine (FSM), scene, game loop, pause menu
**Plain:** The overall situation a game is in, like at the menu, playing, paused or game over, and the rules for moving from one to another.
**Simple:** Like a TV that is either off, on standby, showing a channel or showing the settings menu.

### health system (hit points, HP)
**Meaning:** The system that tracks an entity's current and maximum hit points, applies damage and healing, and raises events for being hurt and dying. Often one of the first systems a game builds and shared by players, enemies and destructible objects.
**Usage:** "Put the health system on the barrels too so they can explode when HP hits zero."
**Related:** damage system, health bar, respawn, invincibility frames
**Plain:** The part of a game that keeps count of how much life each character has left and decides when they are knocked out.
**Simple:** Like a stack of ten coins: each hit takes some away, and when none are left you're out.

### inventory system
**Meaning:** Data structures and UI for the items a player owns: slots or grids, stacking, weight or capacity limits, equipping, and saving. It usually references item definitions shared with loot, crafting and shops.
**Usage:** "The inventory system should stack potions to 99 but keep weapons one per slot."
**Related:** loot table, item database, save system, HUD
**Plain:** The part of a game that keeps track of what items the player is carrying and lets them use, sort or equip them.
**Simple:** Like a backpack with numbered pockets, where some things stack and some take a whole pocket.

### loot table (drop table, drop rates)
**Meaning:** A data table that decides which items an enemy, chest or reward drops, using weighted random selection, rarity tiers, nested tables and guarantees such as pity timers. Lets designers tune rewards without code.
**Usage:** "Double the legendary weight in the boss loot table for the event weekend."
**Related:** inventory system, random number generator, loot box, game balance
**Plain:** A list in a game that sets which rewards can drop and how likely each one is.
**Simple:** Like a raffle drum with a hundred common tickets and two golden ones.

### ability system (gameplay ability system, skill system)
**Meaning:** A framework for defining abilities as data and code: activation rules, costs, cooldowns, targeting, effects and tags, plus prediction and replication in multiplayer games. It keeps abilities consistent and reusable across characters.
**Usage:** "Build the dash in the ability system so cost, cooldown and network prediction come for free."
**Related:** cooldown (ability cooldown), buffs and debuffs (status effects), stats and attributes
**Plain:** The part of a game that defines special moves, like spells or dashes, including what they cost, how long until reuse and what they do.
**Simple:** A recipe book where each spell lists ingredients, cooking time and what the dish does.

### boss fight (boss battle, boss phases)
**Meaning:** A major encounter against a powerful enemy, often at the end of a level or area, typically split into phases that change attacks, arena or behaviour at health thresholds to escalate and test learned skills.
**Usage:** "Trigger phase two at half health and change the arena, so the boss fight doesn't feel like one long grind."
**Related:** telegraphing (attack tell), combat arena, state machine, health system (hit points, HP)
**Plain:** A big fight against a tough enemy, usually at the end of a level, which often changes tactics as it gets weaker.
**Simple:** A final exam with several sections that get harder as you go.

### combo system (combo chain, attack string)
**Meaning:** A system letting players chain attacks into sequences by pressing inputs within timing windows, often branching on input and rewarding longer chains. Usually built on input buffering and cancel windows in animations.
**Usage:** "Open the combo window at frame 12 of the swing so the second hit chains with buffered input."
**Related:** input buffering (action queueing), animation cancelling (cancel window), hitstop
**Plain:** A system that lets you link attacks one after another by pressing buttons at the right moments.
**Simple:** A drummer hitting the next beat in time to keep the rhythm going.

### crafting system (recipes)
**Meaning:** A system for combining gathered resources into new items according to recipes, often with stations, unlocks and quality tiers. It ties exploration and gathering to progression and drives the game economy.
**Usage:** "Store crafting recipes as data assets so designers can add items without code changes."
**Related:** inventory system, loot table, game economy, data-driven design
**Plain:** A part of the game where you combine materials you've collected into new things, like turning wood and iron into a sword.
**Simple:** Following a recipe to turn flour, eggs and sugar into a cake.

### game pause (pause menu, pausing time scale)
**Meaning:** Stopping gameplay simulation, often by setting time scale to zero or skipping update, while UI, audio fades and input for menus keep running. Online games usually cannot pause the shared simulation.
**Usage:** "The pause menu sets time scale to zero, so UI tweens must use unscaled time or they freeze too."
**Related:** delta time, game state (game flow, game state machine), input routing
**Plain:** Freezing the game action while still letting menus work, so you can stop and change settings.
**Simple:** Pausing a film so you can grab snacks, while the remote control still works.

### quest system (mission system, objectives)
**Meaning:** A system that tracks quests, their steps, objectives and completion state, reacting to game events like kills or item pickups. It often drives UI markers, rewards, dialogue and saving.
**Usage:** "The quest system listens for item pickup events and marks the objective done without the item knowing about quests."
**Related:** dialogue system, save systems, event bus, waypoint markers
**Plain:** The part of a game that keeps track of your missions, what steps you've done and what's left, and rewards you when finished.
**Simple:** A to-do list that ticks itself off as you do chores and gives you a treat at the end.

### stats and attributes system (stat modifiers)
**Meaning:** A system storing base values such as health, speed and damage and computing final values from stacked modifiers, usually applied in a defined order: flat additions, then percentage additions, then multipliers.
**Usage:** "Apply flat bonuses before percentage modifiers or the ring makes the sword ten times stronger."
**Related:** buffs and debuffs (status effects), ability system, RPG (role-playing game), damage system
**Plain:** The numbers that describe a character, like strength and speed, and the rules for how gear and effects raise or lower them.
**Simple:** A base salary plus a fixed bonus, then a percentage raise on top.

### wave spawner (enemy waves)
**Meaning:** A system that spawns enemies in groups, or waves, over time, usually escalating in count, type or difficulty, with rules for when the next wave starts. Central to tower defense, horde and survival modes.
**Usage:** "Have the wave spawner wait until 80 percent of the wave is dead before starting the next one."
**Related:** entity spawning (spawn), spawn point, difficulty curve, object pooling
**Plain:** A system that sends enemies in groups, one after another, with each group usually bigger or harder than the last.
**Simple:** Waves rolling in at the beach, each one a bit bigger as the tide rises.

### main quest and side quests (main story, side missions)
**Meaning:** The main quest is the required storyline or critical path to finish the game; side quests are optional missions that add story, rewards and world detail. Designers balance both so side content doesn't stall the main pacing.
**Usage:** "That fight is on the critical path, so the side quests can't be its only source of potions."
**Related:** quest giver and quest log, fetch quest, open world, pacing
**Plain:** The main story you must complete to finish a game, and the extra optional tasks you can do along the way.
**Simple:** Like a road trip's destination versus the scenic stops you can choose to make.

### character class (subclass, multiclass)
**Meaning:** An archetype such as warrior, mage or healer that defines a character's abilities, stats and team role. Subclasses specialise a class; multiclassing combines abilities from several.
**Usage:** "Every class needs a way to deal with flying enemies."
**Related:** skill tree, perks and talents, game balance, respec
**Plain:** A type of character you choose, like a fighter or a magic user, that decides what skills you have.
**Simple:** Like choosing whether to play goalkeeper, defender or striker on a football team.

### item rarity tiers (common to legendary)
**Meaning:** A classification of items by quality and scarcity, such as common, uncommon, rare, epic and legendary, usually colour-coded. Rarity controls drop rates and stat ranges and signals value at a glance.
**Usage:** "Legendary drops should beam orange so you spot them across the room."
**Related:** loot table, item level and gear score, loot box, gacha pity
**Plain:** Levels of how rare and good an item is, often shown with colours, from everyday to extremely rare.
**Simple:** Like trading cards where shiny ones are rarer and worth more than plain ones.

### power-up (temporary boost)
**Meaning:** A collectable that grants a temporary or permanent advantage, such as invincibility, extra speed, more damage or a new ability, often on a timer. A staple of arcade, platformer and kart games.
**Usage:** "Show the power-up timer on screen so players know when invincibility ends."
**Related:** pickup, buffs and debuffs, cooldown, game feel
**Plain:** An item in a game that makes your character stronger or faster for a while once you grab it.
**Simple:** Like eating spinach and suddenly having huge muscles in a cartoon.

### fast travel
**Meaning:** A feature that instantly moves the player between discovered locations, usually through a map, waypoints or stations, cutting repeated traversal in large worlds. Its placement and limits shape exploration and pacing.
**Usage:** "Unlock fast travel at the gates only, so players still see the countryside once."
**Related:** open world, waypoint marker, mounts and vehicles, level streaming
**Plain:** A shortcut that lets players jump straight to a place they've already visited instead of walking there.
**Simple:** Like taking a teleporting taxi to anywhere you've been before.

### meta-progression (persistent unlocks)
**Meaning:** Progress kept across separate runs or matches, such as unlocked characters, upgrades or currencies, especially in roguelites where each run otherwise resets. It rewards failed runs and gives a long-term goal.
**Usage:** "Meta-progression should add options, not raw stats, or skilled players lose the challenge."
**Related:** roguelike and roguelite (permadeath), unlockables, prestige, experience and leveling
**Plain:** Rewards you keep even after losing a run and starting over, so every attempt still moves you forward.
**Simple:** Like losing a board game but keeping a new card you earned for next time.

### shuffle bag (random bag, bag randomizer)
**Meaning:** A randomizer that places all outcomes into a bag and draws without replacement until it empties, then refills. It guarantees every outcome appears within a cycle, avoiding long streaks and droughts that pure random produces.
**Usage:** "Use a shuffle bag for the pieces so players never wait twenty drops for a long bar."
**Related:** pseudo-random number generator (PRNG), loot table, gacha pity, game balance
**Plain:** A way of picking random results that makes sure each result comes up once before any repeats.
**Simple:** Like drawing names from a hat without putting them back until everyone's been picked.

### fetch quest
**Meaning:** A quest asking the player to go somewhere, get one or more items and bring them back. Cheap to build and easy to understand, but often criticised as filler when overused.
**Usage:** "Three fetch quests in a row is too much; give the second one a combat twist."
**Related:** main quest and side quests, quest giver and quest log, escort mission, collectible
**Plain:** A task where a game character asks you to collect something and bring it back to them.
**Simple:** Like being sent to the shop to buy bread for a neighbour.

### escort mission
**Meaning:** A mission where the player must protect an AI-controlled character or vehicle as it moves through danger. Success depends on companion AI, pacing and pathing, and poorly tuned versions are notoriously frustrating.
**Usage:** "Make the escort match the player's walking speed or the mission feels awful."
**Related:** companion, NPC, AI navigation, fetch quest
**Plain:** A mission where you have to keep a computer-controlled character safe while it travels somewhere.
**Simple:** Like walking a small child to school through a busy market.

### quest giver and quest log (journal)
**Meaning:** A quest giver is an NPC or object that offers quests, often marked with an icon. The quest log or journal is the UI that lists accepted quests, objectives, rewards and story notes, and lets players choose which to track.
**Usage:** "The quest log should keep completed entries so players can reread the story."
**Related:** NPC, quest tracker, main quest and side quests, dialogue system
**Plain:** A character who hands out tasks, and the in-game notebook listing all the tasks you've accepted.
**Simple:** Like a boss assigning jobs and the to-do list where you write them down.

### companion (follower, party member)
**Meaning:** An AI-controlled ally who travels and fights with the player, with its own pathfinding, combat logic, dialogue and sometimes relationship system. Good companions help without stealing kills, blocking doors or dying constantly.
**Usage:** "The companion keeps body-blocking the doorway; give it a yield behaviour."
**Related:** NPC, escort mission, AI navigation, behaviour tree
**Plain:** A computer-controlled friend who goes along with you in a game and helps you.
**Simple:** Like a loyal dog that follows you on a hike and barks at danger.

### perks and talents (passive upgrades)
**Meaning:** Passive upgrades the player picks during progression, such as more reload speed or a chance to heal on kill. They let players shape a build and are often chosen from a talent tree or a random selection.
**Usage:** "That perk stacks with the talent; cap the bonus or it breaks the build."
**Related:** skill tree, character class, buffs and debuffs, loadout
**Plain:** Permanent bonuses you choose as you progress, each making your character a bit better in a specific way.
**Simple:** Like choosing extras on a new car, such as heated seats or a bigger fuel tank.

### respec (stat reset, skill reset)
**Meaning:** Resetting spent skill, talent or attribute points so a character can be rebuilt differently, usually for a cost or via a special item. It lets players fix mistakes and try new builds.
**Usage:** "Make the first respec free; new players pick bad talents."
**Related:** skill tree, perks and talents, character class, experience and leveling
**Plain:** Taking back all the upgrade points you've spent on your character so you can choose them again.
**Simple:** Like being allowed to rearrange all the furniture in a flat you've already decorated.

### equipment and gear (gear slots)
**Meaning:** Items a character wears or wields, such as weapons, armor and accessories, placed in body slots like head, chest and hands. Each piece changes stats or abilities, and slot rules prevent stacking duplicates.
**Usage:** "Rings get two gear slots, amulets just one."
**Related:** inventory system, item level and gear score, item rarity tiers, loadout
**Plain:** The weapons, armor and accessories a character puts on, each in its own place on the body, to get stronger.
**Simple:** Like a knight choosing a helmet, armour and sword, each worn in its own spot.

### item level and gear score (iLvl)
**Meaning:** Item level is a number summarising an item's power; gear score combines equipped item levels into one figure, often an average. Games use them to gate content, scale rewards and support matchmaking or group finding.
**Usage:** "The raid needs an average item level of 460 to queue."
**Related:** equipment and gear, item rarity tiers, matchmaking, experience and leveling
**Plain:** A single number that shows how powerful an item, or a character's whole outfit, is.
**Simple:** Like a car's horsepower number that sums up how strong the engine is.

### weapon durability (item durability)
**Meaning:** A system where weapons, armor or tools lose condition with use and eventually break or weaken unless repaired. It creates resource pressure and encourages swapping gear, but can frustrate if too harsh.
**Usage:** "Durability loss on blocks is too punishing; halve it."
**Related:** equipment and gear, survival meters, vendors and shops, crafting
**Plain:** Items in a game wear out the more you use them, and break unless you repair them.
**Simple:** Like a pencil that gets shorter each time you sharpen it until it's gone.

### encumbrance (carry weight)
**Meaning:** A rule limiting how much a character can carry, usually by total item weight. Exceeding it slows movement, blocks sprinting or stops the player entirely, forcing choices about what to keep.
**Usage:** "Over the carry weight limit you can walk, but fast travel is disabled."
**Related:** inventory system, grid inventory, survival meters, equipment and gear
**Plain:** A limit on how much your character can carry; carry too much and they slow down or can't move.
**Simple:** Like a backpack so full of books that you can barely walk.

### survival meters (hunger, thirst, temperature)
**Meaning:** Needs that drain over time in survival games, such as hunger, thirst, warmth, sleep or sanity. Letting them run low brings penalties or damage, driving gathering, crafting and shelter-seeking.
**Usage:** "Thirst drains too fast in the desert; players spend the whole biome drinking."
**Related:** crafting, base building, encumbrance, buffs and debuffs
**Plain:** Bars on the screen that slowly empty, showing a character's hunger, thirst or warmth, which you must keep up.
**Simple:** Like remembering to feed a pet and give it water every day.

### vendors and shops (merchant NPC)
**Meaning:** NPCs or interfaces that buy and sell items for in-game currency, sometimes with stock limits, restocks, reputation discounts and buyback. They act as gold sinks and control item availability in the economy.
**Usage:** "Vendors buy at 25 percent of value, or players farm gold by selling loot."
**Related:** NPC, in-game economy, item rarity tiers, currency sink
**Plain:** Shopkeepers in a game where you trade game money for items, or sell what you've found.
**Simple:** Like a market stall where you can buy supplies or sell things you no longer need.

### mounts and vehicles
**Meaning:** Rideable creatures or drivable machines that let players move faster or reach new terrain. They need their own controls, cameras, physics, animation and spawn or summon rules.
**Usage:** "Summoning the mount indoors should fail with a message, not spawn it in a wall."
**Related:** fast travel, vehicle physics, traversal mechanics, open world
**Plain:** Animals you ride or vehicles you drive in a game to get around faster.
**Simple:** Like borrowing a bicycle to cross town instead of walking.

### traversal mechanics (climbing, mantling, wall running, grappling)
**Meaning:** Movement abilities that let characters cross the world beyond walking and jumping: climbing surfaces, mantling over ledges, wall running, swinging and grappling. They rely on ledge detection, animation alignment and level design built around them.
**Usage:** "The mantle check misses ledges under 50 cm; lower the trace height."
**Related:** character controller, root motion, mounts and vehicles, level design
**Plain:** Special ways a character can move around, like climbing walls, pulling up onto ledges or swinging on ropes.
**Simple:** Like a parkour runner vaulting fences and climbing walls across a city.

### base building (housing)
**Meaning:** Systems that let players construct and customise structures such as bases, homes or settlements from pieces placed in the world, with snapping, structural rules, storage and often defence against raids.
**Usage:** "Base building pieces snap to a 2-metre grid so walls line up."
**Related:** crafting, survival meters, world state persistence, user-generated content (UGC)
**Plain:** Building and decorating your own home or camp in a game using pieces you collect.
**Simple:** Like building with LEGO bricks, but inside the game world.

### turn order and initiative
**Meaning:** The rules deciding which unit acts next in turn-based combat. Initiative, often from a speed stat plus randomness, sets the order; systems may show an upcoming-turn timeline and let effects delay or hasten turns.
**Usage:** "Show the turn order bar so players can plan around the boss acting next."
**Related:** action points, grid and hex movement, turn-based strategy, game balance
**Plain:** The order in which characters take their turns in a turn-based game, often based on how quick they are.
**Simple:** Like the order of players around a board game table, but faster players go first.

### action points (AP)
**Meaning:** A per-turn budget that units spend on moving, attacking, reloading or using abilities, each with a cost. Unspent points may carry over or power reactions, making each turn a resource puzzle.
**Usage:** "Reloading costs two action points, so you can't move and reload in the same turn."
**Related:** turn order and initiative, overwatch, grid and hex movement, game balance
**Plain:** A set number of points each turn that you spend on actions, like moving or attacking.
**Simple:** Like a daily spending allowance: the more you spend on one thing, the less is left for others.

### grid and hex movement (tactical grid)
**Meaning:** Movement on a board split into square or hexagonal cells, used in tactics and strategy games. Squares are simple but have uneven diagonal distances; hexes give six equal neighbours and more even ranges.
**Usage:** "Switch to hexes; diagonals on the square grid make archers too strong."
**Related:** action points, A* pathfinding, turn order and initiative, tile map
**Plain:** Moving pieces around a game map made of squares or six-sided tiles, one space at a time.
**Simple:** Like moving pieces on a chessboard, or on a board made of honeycomb shapes.

### deck, hand and draw (card game mechanics)
**Meaning:** Core card game structures: the deck is a shuffled collection of cards, players draw cards into a hand with a size limit, play them for effects, and send them to a discard pile, which may be reshuffled.
**Usage:** "Raise the hand size to six; players keep discarding combos at end of turn."
**Related:** deckbuilder, mulligan, drafting, shuffle bag
**Plain:** The basic rules of card games: a pile of shuffled cards, cards you pick up into your hand, and cards you throw away.
**Simple:** Like playing rummy: draw from the pile, hold your cards, and discard one each turn.

### drafting (card draft, hero draft, pick and ban)
**Meaning:** Taking turns picking from a shared pool of cards, characters or items, so each choice removes options for others. Competitive games often add a ban phase first to remove options entirely.
**Usage:** "Ban phase comes before the hero draft so teams can't first-pick the broken support."
**Related:** deck, hand and draw, ranked mode, game balance
**Plain:** Players take turns choosing from the same set of cards or characters, so once one is taken nobody else can have it.
**Simple:** Like team captains in a school playground picking players one at a time.

### score and high score (score multiplier)
**Meaning:** A score is a running points total rewarding player actions; a high score records the best result. Multipliers increase points for combos or risky play, encouraging mastery and replay.
**Usage:** "Reset the score multiplier when the player takes damage, not on every miss."
**Related:** leaderboards, combo system, lives and continues, arcade game
**Plain:** Points you collect while playing, the record for the most points ever, and bonuses that multiply points for skilful play.
**Simple:** Like a pinball machine showing your points and the best score of the day.

### lives and continues (game over)
**Meaning:** Lives are a limited number of retries; losing all of them ends the game. Continues let players resume after losing all lives, sometimes for a cost. Game over is the end state that returns to a menu or checkpoint.
**Usage:** "Give three lives per level but no continues on hard mode."
**Related:** checkpoint, respawn, score and high score, ironman mode
**Plain:** The number of chances you have before the game ends, and the option to keep going after using them all.
**Simple:** Like having three tries at a fairground game, then paying again to play more.

### New Game Plus (NG+)
**Meaning:** A mode unlocked after finishing a game that restarts the story while keeping some progress, such as levels, gear or abilities, usually with tougher enemies and new rewards. It encourages replays.
**Usage:** "NG+ keeps your weapons but resets quest items so the story still works."
**Related:** meta-progression, unlockables, difficulty curve, prestige
**Plain:** After finishing a game, you can start again from the beginning but keep some of your gear and skills, facing harder enemies.
**Simple:** Like rereading a mystery novel already knowing some secrets, but with new puzzles added.

### prestige (prestige reset, rebirth)
**Meaning:** A system where players voluntarily reset their level or progress in exchange for a permanent bonus, badge or currency. Common in shooters' ranks and incremental games, it extends long-term progression.
**Usage:** "Prestige gives a 10 percent income boost, so resetting is worth it after the first hour."
**Related:** meta-progression, experience and leveling, New Game Plus (NG+), idle game
**Plain:** Starting your progress over by choice to earn a permanent reward or badge.
**Simple:** Like a black-belt student choosing to restart at white belt, keeping a badge of honour on their uniform.

### unlockables
**Meaning:** Content earned through play rather than available from the start, such as characters, levels, costumes, modes or cheats. Unlock conditions give players goals and add replay value.
**Usage:** "Tie the retro costume unlockable to beating the game on hard."
**Related:** meta-progression, achievements, New Game Plus (NG+), cosmetics
**Plain:** Extra things in a game, like new characters or outfits, that you earn by playing.
**Simple:** Like collecting stamps on a loyalty card to earn a free coffee.

### quicksave and quickload
**Meaning:** Saving and loading the game instantly with a single key, into a dedicated slot, without opening a menu. It enables trial and error but requires fast serialization and must be blocked during unsafe moments like cutscenes.
**Usage:** "Block quicksave while falling or you get saves that always end in death."
**Related:** save systems, checkpoint, autosave requirements, ironman mode
**Plain:** Saving your progress with one button press, and jumping back to that point with another.
**Simple:** Like putting a bookmark in a page so you can flip straight back if a chapter goes wrong.

### ironman mode (hardcore mode)
**Meaning:** A challenge mode with a single save slot that overwrites automatically, so mistakes can't be undone by reloading; hardcore variants add permadeath, deleting or locking the character on death.
**Usage:** "In ironman mode we save on every turn end, so alt-F4 doesn't undo a bad move."
**Related:** roguelike and roguelite (permadeath), quicksave and quickload, save systems, difficulty curve
**Plain:** A tough way to play where you can't reload an earlier save, so every mistake sticks.
**Simple:** Like writing in pen instead of pencil: you can't erase anything.

### ranked mode (ladder, placement matches)
**Meaning:** A competitive mode where match results raise or lower a visible rank, tier or rating. New players play placement matches to set an initial rank, and seasons periodically reset or soften ranks.
**Usage:** "After the season reset, everyone plays five placement matches before getting a rank."
**Related:** skill-based matchmaking (SBMM), leaderboards, season / act, leaver penalty
**Plain:** A competitive mode where winning moves you up a ranking and losing moves you down.
**Simple:** Like a chess club ladder where beating someone higher lets you climb past them.

### spectator mode (observer mode)
**Meaning:** A mode that lets non-playing users watch a live match, with free or player-locked cameras, overlays and often a delay to prevent cheating. Used for esports broadcasts, eliminated players and friends.
**Usage:** "Add a two-minute delay to spectator mode in ranked so it can't be used for ghosting."
**Related:** spectating replication, replay system, kill feed, esports
**Plain:** A way to watch other people play a live match without taking part.
**Simple:** Like sitting in the stands watching a football match.

### emotes
**Meaning:** Animations, gestures, sounds or icons players trigger to express themselves, such as waving, dancing or taunting. Often sold or earned as cosmetics and used through a radial menu or chat command.
**Usage:** "Cancel emotes when the player moves so they can't be used to dodge hitboxes."
**Related:** cosmetics, radial menu, social features, animation state graph
**Plain:** Short animations or gestures your character can perform, like waving or dancing, to show feelings to other players.
**Simple:** Like sending a waving-hand emoji in a group chat.

### guilds and clans (player guilds)
**Meaning:** Persistent player organisations with a name, roster, ranks and permissions, often with shared chat, storage, events and progression. They drive social retention in MMOs and competitive games.
**Usage:** "Guild bank withdrawals need officer rank and a daily limit."
**Related:** party, social features, leaderboards, retention
**Plain:** Long-lasting groups of players who join together under one name to play and chat.
**Simple:** Like a sports club with members, captains and a shared clubhouse.

### interaction system (interactables, use prompt)
**Meaning:** A framework that detects usable objects near or in front of the player, chooses the best target, shows a prompt such as Press E to open, and runs that object's action. Usually built on overlaps or traces plus an interactable interface.
**Usage:** "Make the chest implement the interactable interface instead of special-casing it in the player."
**Related:** contextual prompt, raycasting, trigger volume, pickup
**Plain:** The part of a game that notices when you're near something usable, shows a button hint, and makes it work when pressed.
**Simple:** Like a shop door that lights up 'push' when you walk up to it.

### pickup (item pickup, collectible)
**Meaning:** A world object the player collects by touching or interacting with it, such as ammo, health, coins or keys. It usually uses a trigger volume, applies its effect or adds to inventory, plays feedback and despawns or respawns.
**Usage:** "The coin pickup needs a bigger trigger; players are clipping past it at full speed."
**Related:** power-up, trigger volume, inventory system, despawn
**Plain:** An item lying in the game world that you collect by walking over it or pressing a button.
**Simple:** Like picking up coins you spot on the pavement.

### world state persistence (persistent world changes)
**Meaning:** Saving changes the player made to the world, such as opened doors, looted chests, defeated enemies and moved objects, so they stay that way after reloading or returning to an area. Usually stored as deltas keyed by stable object IDs.
**Usage:** "World state persistence stores only diffs against the level, not every object."
**Related:** save systems, persistent object IDs, level streaming, despawn
**Plain:** The game remembers what you changed in its world, like doors you opened or chests you emptied, even after you leave.
**Simple:** Like coming home and finding the dishes exactly where you left them.

### ammo economy (ammo scarcity)
**Meaning:** The design of how much ammunition players find, carry and spend, used as a lever to shape tension, encourage weapon variety or melee, and pace combat. Tuned through drop rates, capacity and costs.
**Usage:** "Tighten the ammo economy in act two so the horror feels real."
**Related:** loot table, pickup, game balance, dynamic difficulty adjustment (DDA)
**Plain:** Deciding how many bullets players can find and carry, so they must think about when to use them.
**Simple:** Like a camping trip with only a few matches: you use each one carefully.

### overwatch (reaction fire)
**Meaning:** A turn-based tactics mechanic where a unit ends its turn ready to shoot automatically at the first enemy that moves within its line of sight during the opponent's turn, usually at reduced accuracy.
**Usage:** "Overwatch should trigger on enemies leaving cover, not just entering view."
**Related:** action points, turn order and initiative, line of sight, grid and hex movement
**Plain:** A way for a character to wait on guard and shoot automatically when an enemy moves into view.
**Simple:** Like a goalkeeper standing ready to jump the moment the ball comes.

### mulligan
**Meaning:** In card games, the option to return an unwanted opening hand, or some of its cards, and draw again, often with a penalty such as fewer cards. It reduces games lost to bad luck at the start.
**Usage:** "Let players mulligan any number of cards once, without shrinking the hand."
**Related:** deck, hand and draw, shuffle bag, drafting
**Plain:** In card games, swapping a bad starting hand for new cards before the game begins.
**Simple:** Like being allowed one redo when you're dealt terrible cards.

### daily challenge (daily run)
**Meaning:** A challenge that changes every day using a fixed seed for everyone, so all players face the same layout or rules, often with one attempt and a shared leaderboard. Drives daily return and fair comparison.
**Usage:** "Seed the daily challenge from the UTC date so every region gets the same run."
**Related:** procedural generation, leaderboards, roguelike and roguelite (permadeath), retention
**Plain:** A new puzzle or level each day that every player gets the same, with scores compared on a board.
**Simple:** Like a newspaper's daily crossword that everyone solves on the same day.

### leaver penalty (abandon penalty)
**Meaning:** Penalties applied to players who quit or disconnect from multiplayer matches early, such as rank loss, matchmaking bans or low-priority queues, often escalating with repeat offences and with leniency for rare disconnects.
**Usage:** "Leaver penalty should escalate: warning, then ten minutes, then a day."
**Related:** ranked mode, matchmaking, reconnect, player behaviour
**Plain:** A punishment for players who leave an online match before it ends, letting their team down.
**Simple:** Like a sports league fining a player who walks off the pitch mid-game.

### despawn (despawn distance, cleanup)
**Meaning:** Removing an entity from the game world, often when it is far from players, off screen, dead or expired, to free memory and processing. Rules must avoid removing items players care about or popping enemies out in view.
**Usage:** "Despawn dropped loot after five minutes unless a player is within 30 metres."
**Related:** entity spawning, object pooling, pickup, world state persistence
**Plain:** Removing things from the game world, such as far-away enemies or dropped items, so the game runs smoothly.
**Simple:** Like a cleaner tidying away toys left in empty rooms.

### persistent object IDs (save GUIDs)
**Meaning:** Stable unique identifiers assigned to placed objects in levels so save data can refer to them after reloads, streaming and patches. Unlike runtime pointers or array indices, they stay the same across sessions.
**Usage:** "Patches shuffled the spawn order; use persistent object IDs instead of indices in the save."
**Related:** GUID (globally unique identifier), world state persistence, save systems, level streaming
**Plain:** A permanent name tag for each object in a game level, so saved games can still find it later.
**Simple:** Like house numbers that stay the same even after new houses are built on the street.

### save editing (save tampering)
**Meaning:** Players modifying save files to change money, items or progress. Single-player games may tolerate it; online or competitive ones counter it with checksums, signing, encryption or server-side validation.
**Usage:** "Save editing is fine offline, but the leaderboard reads from the server, not the save."
**Related:** save systems, cheating / anti-cheat, checksum, server authority
**Plain:** Players changing the game's saved files to give themselves extra money or items.
**Simple:** Like changing the number in your own bank passbook with a pen.

### item affixes (prefixes and suffixes, item rolls)
**Meaning:** Randomly generated modifiers added to an item, such as bonus fire damage or life on hit, traditionally shown as prefixes and suffixes in its name. Each affix has a weight and a value range, which makes otherwise equal items different.
**Usage:** "Move speed can't roll on gloves; check the affix pool for that slot."
**Related:** loot table, item rarity tiers, weighted random selection, reroll
**Plain:** Random bonuses on found equipment, so two swords of the same kind are rarely identical.
**Simple:** Like ice cream with surprise toppings: the same scoop, but yours has nuts and mine has sprinkles.

### item sockets and gems (socketing)
**Meaning:** Slots in equipment into which players insert gems or runes for chosen bonuses. Socketing lets found gear be customised and gives a use for extra drops, with removal rules acting as a currency sink.
**Usage:** "If gems can be removed for free, sockets stop being a decision."
**Related:** equipment and gear, item affixes, character build, virtual currency sinks and faucets
**Plain:** Holes in weapons or armour where players place special stones to add powers.
**Simple:** Like a charm bracelet: the band stays the same, and you decide which charms hang on it.

### set bonus (item set, armor set)
**Meaning:** An extra effect gained by wearing several items from the same named set, often growing with each piece. It gives players a clear goal, but strong sets can crowd out every other build.
**Usage:** "The four-piece set bonus is so strong that nobody looks at other gloves any more."
**Related:** equipment and gear, character build, dominant strategy, synergy
**Plain:** An extra reward for wearing matching pieces of equipment together.
**Simple:** Like a loyalty stamp card: the single coffees are nice, but the full card gets you the free one.

### transmog (transmogrification, glamour, vanity slot)
**Meaning:** A feature that lets an item take on the look of another while keeping its own stats. Players stop choosing between looking good and being strong, and appearance collecting becomes a goal of its own.
**Usage:** "Ship transmog with the raid, or everyone will run around in clown colours for the best stats."
**Related:** cosmetics, equipment and gear, collection design, character creator
**Plain:** A way to make your strongest gear look like any other outfit you own.
**Simple:** Like wearing a warm ugly coat that looks to everyone else like your favourite jacket.

### salvage and dismantle (scrapping items)
**Meaning:** Breaking unwanted items down into crafting materials or currency. It clears inventories and gives bad drops a small value, and works as an item sink that keeps an economy from flooding.
**Usage:** "Give players a salvage-all button for common items; nobody enjoys forty clicks."
**Related:** crafting system, virtual currency sinks and faucets, inventory UX, loot table
**Plain:** Taking apart things you don't need to get useful parts back.
**Simple:** Like pulling the buttons and zips off an old coat before you throw the cloth away.

### soulbound items (bind on pickup, bind on equip)
**Meaning:** Items locked to one character or account, either when picked up or when first equipped, so they cannot be traded. Binding protects progression and the economy from resale, at the cost of less player trading.
**Usage:** "Make the raid drops bind on pickup, or the best sword is on the auction house by noon."
**Related:** auction house, gold farming and RMT, entitlement, equipment and gear
**Plain:** Items that belong to you for good and cannot be sold or given to another player.
**Simple:** Like a train ticket with your name printed on it: useful to you, worthless to anyone else.

### personal loot (instanced loot, need or greed)
**Meaning:** A rule by which each player in a group gets their own drops that others cannot see or take, unlike shared loot that must be divided by rolls or a leader. It avoids arguments but removes the shared decision.
**Usage:** "Use personal loot in public groups, so strangers don't fight over one helmet."
**Related:** loot table, raid, instanced content, co-op
**Plain:** Everyone in the group gets their own reward instead of sharing a single pile.
**Simple:** Like party bags at a birthday: every child gets one, so nobody grabs from the same bowl.

### player trading (trade window)
**Meaning:** Direct exchange of items or currency between players, usually confirmed by both sides in a secure window. It builds a social economy but invites scams, duplication exploits and real-money sales, so logs and atomic transfers are needed.
**Usage:** "Reset both confirmations whenever an offer changes, or scammers will swap the item at the last second."
**Related:** auction house, item duplication exploit, soulbound items, transaction
**Plain:** Swapping items with another player, with both sides agreeing before anything changes hands.
**Simple:** Like two kids swapping stickers who both let go at exactly the same moment.

### item stash (shared storage, player bank)
**Meaning:** Storage outside the character's carried inventory, often shared between all characters on an account. Its size shapes how much players hoard, and extra tabs are a common item for sale.
**Usage:** "Let crafting pull straight from the stash so people stop shuttling ore back and forth."
**Related:** inventory system, encumbrance, inventory UX, loot table
**Plain:** A safe chest where players keep items they don't want to carry around.
**Simple:** Like the garage at home: the car boot is for today, the garage is for maybe one day.

### corpse run (body recovery, death drop)
**Meaning:** A death penalty in which currency, experience or gear stays where the character died and must be fetched, often with permanent loss on a second death. It adds tension and makes players return to the spot that beat them.
**Usage:** "The corpse run is fine, but never drop the body behind a one-way door."
**Related:** soulslike, respawn, checkpoint, loss aversion
**Plain:** After dying you must go back to where it happened to collect what you lost.
**Simple:** Like dropping your wallet in a haunted house and having to go back in to get it.

### offline progress (idle earnings, AFK gains)
**Meaning:** Rewards calculated for the time a player was away, usually from the last saved timestamp and capped at a number of hours. It drives returning visits, and server time is needed because device clocks can be changed.
**Usage:** "Cap offline progress at eight hours and use server time, or people will just move the clock forward."
**Related:** idle game, appointment mechanics, retention metrics, server clock
**Plain:** The game keeps earning for you while it is closed and pays out when you come back.
**Simple:** Like a vegetable patch that keeps growing while you're on holiday, up to the size of the bed.

### auto-battle (auto-play)
**Meaning:** A mode in which the game fights or plays by itself using the player's team and settings. It turns play into preparation and collection, common in mobile RPGs, but also shows when the manual fights lack interesting choices.
**Usage:** "If everyone leaves auto-battle on, the problem is the combat, not the button."
**Related:** auto battler, energy system, meaningful choice, grinding
**Plain:** The computer plays the fights for you while you only prepare the team.
**Simple:** Like a washing machine: you load it and choose the programme, and then you go and do something else.

### relationship system (affinity, friendship meter, romance)
**Meaning:** A system that tracks how characters feel about the player through gifts, dialogue choices and shared quests, and unlocks scenes, bonuses or romance at set levels. Hidden or unclear thresholds make it feel like guesswork.
**Usage:** "Gifts raise affinity too fast; the wedding is possible in the first spring."
**Related:** companion, reputation system, cozy game, dialogue system
**Plain:** A hidden or visible score of how much a game character likes you, which unlocks new scenes.
**Simple:** Like a neighbour who starts with a nod, then a chat, and one day hands you a spare key.

### time loop (loop-based game)
**Meaning:** A structure in which the world resets after a fixed time or on death while the player keeps knowledge, and sometimes a few tools. Progress lies in understanding the schedule, so information replaces levels as the reward.
**Usage:** "In our time loop only knowledge carries over, so every clue must be worth a full lap."
**Related:** roguelike and roguelite, NPC schedules, metroidvania, narrative design
**Plain:** A game in which the same stretch of time repeats and you use what you learned to do better.
**Simple:** Like replaying the same school day until you know exactly when the pop quiz comes.
