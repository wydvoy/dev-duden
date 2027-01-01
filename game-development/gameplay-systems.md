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

### progression system (player progression)
**Meaning:** The rules for how a player gains power, options and content over the course of a game, such as levels, unlocks, gear and new areas. Its pacing decides whether players keep feeling they are getting somewhere.
**Usage:** "Progression stalls around hour five, nothing new unlocks for three missions."
**Related:** experience points, unlock, difficulty curve, reward loop
**Plain:** The way a game slowly gives you more abilities and new things to do as you play.
**Simple:** Learning to swim with badges: first the shallow pool, then the deep end, then the diving board.

### mission (level objective)
**Meaning:** A defined task the player takes on, with a starting point, one or more goals, conditions for success and failure, and often a reward. Designers use missions to structure a level or campaign and to teach or test particular skills.
**Usage:** "The escort mission needs a checkpoint halfway, testers keep replaying the first ten minutes."
**Related:** quest, objective (win condition, goal), campaign, checkpoint
**Plain:** A job the game gives you, such as rescuing someone or reaching a place.
**Simple:** A scout task card: find the hidden flag before dark and bring it back to camp.

### objective (win condition, goal)
**Meaning:** What the player has to achieve to succeed in a level, match or whole game, such as holding a point or collecting every relic. Designers state it clearly on screen because unclear goals read as a broken game.
**Usage:** "Half the testers never noticed the objective changed after the gate opened."
**Related:** fail state (lose condition), mission, quest marker, game loop
**Plain:** The thing you must do to win.
**Simple:** In tag, the goal is to not be caught before the time runs out.

### fail state (lose condition)
**Meaning:** The conditions under which the player loses an attempt, such as running out of health, missing a deadline or being spotted. It sets the stakes, and what happens afterward decides how harsh the game feels.
**Usage:** "Getting seen shouldn't be an instant fail state, let players run and hide."
**Related:** objective (win condition, goal), death penalty, checkpoint, game over
**Plain:** The rule that says when you have lost.
**Simple:** In a balancing game, the fail state is the tower falling over.

### score screen (results screen)
**Meaning:** The screen after a level or match that sums up performance, such as time, points, rank and rewards earned. It gives feedback on how to do better and is a natural point to continue, replay or quit.
**Usage:** "Put the retry button on the score screen, nobody wants to go through the menu for another run."
**Related:** high score, leaderboard, rank grade, rewards
**Plain:** The summary shown when a round ends, telling you how well you did.
**Simple:** The report card you get after a bowling game, listing pins, strikes and who won.

### game rules (rule set)
**Meaning:** The limits and consequences that define what players may do and what follows from it, enforced by the code in a video game. Modes often swap rule sets while reusing the same characters and maps.
**Usage:** "The ranked rule set disables items, keep those flags in data and not scattered through the code."
**Related:** game mode, mechanics, game design, balancing
**Plain:** The dos and don'ts of a game and what happens when you act.
**Simple:** The same ball and pitch give a different game once you say whether hands are allowed.

### autosave
**Meaning:** The game saving progress on its own at safe moments, such as after a fight or on entering an area. It must avoid states the player can't recover from, and usually shows an icon so the game isn't closed mid-write.
**Usage:** "The autosave fired while the player was falling off the bridge, now that save loops forever."
**Related:** checkpoint, save slot, save corruption, manual save (save anywhere)
**Plain:** The game remembers your progress by itself, so you don't have to press save.
**Simple:** A fitness watch that records your run without you writing anything down.

### save slot
**Meaning:** One of several separate places where a game stores a playthrough's data, each usually labeled with time played, location or a thumbnail. Slots let several people share a device or let one player keep different choices.
**Usage:** "Give every save slot its own folder so deleting one can't touch the others."
**Related:** save file, autosave, manual save (save anywhere), cloud save
**Plain:** A numbered place for one saved game, so different runs don't overwrite each other.
**Simple:** Separate bookmarks in one shared book, one for each reader.

### manual save (save anywhere)
**Meaning:** A save the player triggers, possibly at any moment. Saving anywhere respects players' time but lets them undo every risk, so some games restrict it to certain spots to keep tension.
**Usage:** "With manual saving anywhere, people just reload until the pickpocket attempt works."
**Related:** autosave, save scumming, checkpoint, save point
**Plain:** You decide when the game remembers where you are.
**Simple:** Taking a photo of a puzzle half done, so you can rebuild it from there if the next attempt goes wrong.

### achievement design (good and bad achievements)
**Meaning:** Choosing the optional goals that award a badge or trophy. Good ones point players to interesting ways of playing or mark real milestones, while bad ones demand tedious grinding, are easy to miss forever or reward disrupting other players.
**Usage:** "Drop the kill-ten-thousand achievement and add one for finishing the level unseen."
**Related:** trophy, completionist, missable content, intrinsic motivation
**Plain:** Deciding which extra challenges a game rewards with medals, and making sure they are fun to chase.
**Simple:** A hiking badge for reaching a hidden waterfall beats one for walking around the parking lot a thousand times.

### in-game clock (game time vs real time)
**Meaning:** The world's own measure of time, which usually runs much faster than the player's and drives day and night, shop hours and schedules. Designers choose the ratio and what pauses it, such as menus or conversations.
**Usage:** "One real second is one in-game minute, and the clock stops while dialogue is open."
**Related:** day-night cycle, time scale, NPC schedule, delta time
**Plain:** Time inside the game passes at its own speed, so a whole day may take only some minutes.
**Simple:** A film that shows a week of someone's life in two hours.

### farming mechanic (planting and harvesting)
**Meaning:** A gameplay system where players prepare soil, plant, water and later harvest crops for food, money or ingredients. Growth is tied to the in-game clock, which gives players a reason to plan and return.
**Usage:** "Crops shouldn't die if you miss one day of watering, it makes exploring feel like a punishment."
**Related:** in-game clock, resource gathering, economy balance, cooking system
**Plain:** Growing plants in a game and collecting them once they are ripe.
**Simple:** Sow carrot seeds today, water them, and a few game days later pull up carrots to sell.

### fishing minigame
**Meaning:** A small side game for catching fish, usually built on waiting for a bite, reacting in time and managing line tension. Which fish appear often depends on place, bait, weather or time of day.
**Usage:** "The fishing minigame needs an easier assist option, some players can't hold the tension bar."
**Related:** minigame, quick time event, drop table, collection log
**Plain:** A short game inside the game where you try to catch fish.
**Simple:** Wait for the bobber to dip, press at the right moment, then ease off before the line snaps.

### cooking system
**Meaning:** A gameplay system where players combine ingredients into meals that restore health or grant temporary bonuses. Designers decide whether recipes are learned, discovered by experiment or both.
**Usage:** "If every dish just heals, nobody experiments, give the cooking system some stat buffs."
**Related:** crafting, buff, recipe discovery, consumable
**Plain:** Making food in a game from things you collected, to get stronger or healthier.
**Simple:** Toss a fish and a hot pepper in the pot and your hero can handle the cold for a while.

### tool tiers (wood, stone, iron)
**Meaning:** A ladder of tool quality in which each step works faster or lasts longer and can harvest materials the previous one can't. Tiers gate content and give a clear next goal.
**Usage:** "Copper ore needs the stone pickaxe, that's the gate into the second tier."
**Related:** resource gathering, progression system, crafting, gating
**Plain:** Better tools let you collect harder materials, which you need for even better tools.
**Simple:** A plastic spade handles sand, but for packed clay you need a steel one.

### tech progression (research unlocks)
**Meaning:** A system where players spend time or resources on research to open new buildings, units or recipes, often arranged as a tree with prerequisites. It forces choices about what to get first.
**Usage:** "Rushing the airship research skips half the tech progression, make it require the steel node."
**Related:** tech tree, progression system, unlock, build order
**Plain:** You invest in discoveries that unlock new things to build or use.
**Simple:** You can't research the bicycle before your village has discovered the wheel.

### loot chest (treasure chest)
**Meaning:** A container in the world that gives items when opened, used to reward exploration and mark that a side path was worth taking. Contents may be fixed by the designer or rolled from a drop table.
**Usage:** "Put a loot chest at the end of that dead end, otherwise exploring it feels pointless."
**Related:** drop table, mimic, loot, exploration reward
**Plain:** A box in the game with a reward inside.
**Simple:** The prize at the end of a scavenger hunt that makes the detour worth it.

### mimic
**Meaning:** An enemy disguised as a treasure chest or other harmless object that attacks when the player touches it. It punishes carelessness, and a fair one gives a subtle clue that attentive players can spot.
**Usage:** "The mimic should breathe very slightly, so players who watch can catch it."
**Related:** loot chest (treasure chest), ambush, telegraphing, enemy design
**Plain:** A monster pretending to be a box of treasure.
**Simple:** You reach for the lid and the lid has teeth.

### key item (quest item)
**Meaning:** An item required for story or level progress, such as a key or a letter. Games usually block selling, dropping or consuming it so the player can't make the game impossible to finish.
**Usage:** "Flag the amulet as a key item, a tester sold it and softlocked the main quest."
**Related:** inventory, softlock, quest, gating
**Plain:** A special object you need to move on, which the game won't let you throw away.
**Simple:** Your ticket for the next train: you hold on to it until the gate has scanned it.

### consumable (potion, one-use item)
**Meaning:** An item that is used up when activated, such as a potion, grenade or scroll. Consumables give a temporary edge and act as a money sink because players must restock them.
**Usage:** "Let players bind a consumable to a shortcut, opening the inventory mid-fight is clumsy."
**Related:** inventory, buff, stack size (stackable items), item hoarding
**Plain:** Something in a game that you can use only once, and then it is gone.
**Simple:** A match: strike it for light, and you have one fewer in the box.

### item hoarding (too good to use)
**Meaning:** The habit of saving rare consumables for a harder moment that never feels hard enough, so they go unused. Designers counter it with refilling flasks, carry limits, plentiful supply or items that expire.
**Usage:** "Everyone finishes with forty elixirs, that's hoarding, make them refill at rest points."
**Related:** consumable, loss aversion, inventory limit, refillable flask
**Plain:** Players keep their best items "for later" and then never use them.
**Simple:** Saving the fancy candle for a special evening until years have gone by unlit.

### equipment slot restriction (class-locked gear)
**Meaning:** A rule limiting which characters or classes can wear an item or which slot it fits. It keeps roles distinct and builds meaningful, at the cost of drops that are useless to the player who gets them.
**Usage:** "Plate armor is class-locked, so stop dropping it for solo mage runs."
**Related:** character class, equipment slot, smart loot, build
**Plain:** Only certain characters may use certain gear.
**Simple:** The goalkeeper may wear the big gloves, while the striker has no use for them.

### item identification (unidentified items)
**Meaning:** A mechanic where found gear keeps its properties hidden until the player identifies it with a scroll, a skill, a vendor or by trying it. It adds suspense and risk, for instance from cursed items.
**Usage:** "Identifying thirty rings one by one is a chore, add identify all at the vendor."
**Related:** affix, cursed item, loot, inventory management
**Plain:** You find an object but don't know what it does until you have had it checked.
**Simple:** A wrapped present: it could be great or useless, and you only learn by opening it.

### enchanting (weapon upgrade, reforging)
**Meaning:** Improving or changing an item's properties in exchange for currency or materials, by adding a bonus, raising its level or rerolling stats. It lets players keep a favorite item relevant and removes resources from the economy.
**Usage:** "Reforging costs should scale with item level, or early gold makes it trivial."
**Related:** currency sink, affix, upgrade failure (enhancement risk), crafting
**Plain:** Paying to make your gear stronger or give it a new effect.
**Simple:** Taking your old knife to be sharpened and fitted with a better handle, not buying a new one.

### upgrade failure (enhancement risk)
**Meaning:** A chance that an item upgrade fails, wasting materials, lowering the item's level or destroying it. It slows progression and creates tension, but players often resent it, especially when protection items are sold for money.
**Usage:** "Losing the sword on a failed upgrade caused most of last week's support tickets."
**Related:** enchanting, random number generator, pity system, monetization
**Plain:** Trying to improve an item can go wrong and cost you something.
**Simple:** Adding one more floor to a card tower: it may get taller or come down.

### stack size (stackable items)
**Meaning:** The maximum number of identical items that fit in one inventory slot. It controls how much players can carry and how often they must stop to sort or sell.
**Usage:** "Raise the arrow stack size to 99, the quiver fills half the bag right now."
**Related:** inventory, inventory limit, consumable, encumbrance
**Plain:** How many of the same thing can be piled into one space in your bag.
**Simple:** An egg carton holds six eggs; the seventh needs a second carton.

### character sheet (stat screen)
**Meaning:** The screen summarizing a character's attributes, derived values, equipment and active bonuses. Players use it to compare gear and plan builds, so it should show where each number comes from.
**Usage:** "The character sheet still shows base damage, it ignores the ring bonus."
**Related:** attributes, primary and derived stats, build, tooltip
**Plain:** A page listing how strong, fast and healthy your character is.
**Simple:** The back of a sports trading card with all of a player's numbers.

### primary and derived stats
**Meaning:** Primary stats are base attributes such as strength or vitality that players raise directly. Derived stats, such as maximum health or damage, are calculated from them plus gear and buffs, and should be recomputed instead of stored and edited.
**Usage:** "Recalculate derived stats when gear changes, adding and subtracting bonuses drifts over time."
**Related:** attributes, character sheet, stat modifier, damage formula
**Plain:** A few basic qualities of a character are used to work out all the other numbers.
**Simple:** Your height and stride are the basics; how fast you cross the field follows from them.

### stat points (attribute allocation)
**Meaning:** Points, usually granted on level up, that the player spends to raise attributes. They give control over a character's direction, and many games allow a reset so early mistakes aren't permanent.
**Usage:** "Give players a free respec, they spend stat points before they know what luck does."
**Related:** level up, respec, attributes, build
**Plain:** Points you hand out to make your character better at the things you choose.
**Simple:** Ten coins to split between jars labeled strength, speed and health.

### skill points
**Meaning:** Points earned through levels or achievements and spent to unlock or improve abilities, often in a skill tree. Because they are limited, each choice shapes the build.
**Usage:** "You get one skill point per level, so the capstone is reachable around level twenty."
**Related:** skill tree, level up, respec, ability kit
**Plain:** Points you trade for new moves or stronger ones.
**Simple:** Stamps on a loyalty card that you swap for the reward you want most.

### skill check (ability check)
**Meaning:** A test of whether a character succeeds at an action, comparing a stat or skill, often plus a random roll, against a difficulty number. Games use it for persuading, sneaking, lockpicking and more.
**Usage:** "Failing the speech skill check should open a different path, not just end the conversation."
**Related:** dice roll mechanic (d20, 2d6), difficulty class, attributes, saving throw
**Plain:** The game checks whether your character is good enough, sometimes with some luck, to do something.
**Simple:** To jump the stream you need a high enough number: your leg strength plus a die roll.

### dice roll mechanic (d20, 2d6)
**Meaning:** Using random numbers modeled on dice to decide success, damage or events. d20 means one twenty-sided die with equal odds per face, while 2d6 adds two six-sided dice, so middle totals come up far more often.
**Usage:** "Switch from d20 to 2d6 if you want outcomes to feel less swingy."
**Related:** random number generator, probability distribution, skill check, critical hit
**Plain:** The game rolls imaginary dice to decide what happens.
**Simple:** With two dice a total of seven shows up often, while two or twelve is rare.

### saving throw
**Meaning:** A roll a character makes to resist or reduce a harmful effect such as poison, a spell or a trap, usually based on a relevant stat. It gives the target a say when someone else acts on them.
**Usage:** "The fireball does half damage on a successful saving throw."
**Related:** skill check, status effect, damage resistance, dice roll mechanic
**Plain:** A last chance to dodge or soften something bad, decided by a dice roll.
**Simple:** A ball flies at you and you get one quick try to duck.

### percent chance to hit (hit chance, accuracy)
**Meaning:** The calculated probability that an attack lands, built from the attacker's accuracy, the target's evasion, range, cover and other modifiers. Players judge fairness by this number, so what is shown should match what is rolled.
**Usage:** "Clamp hit chance between 5 and 95 so nothing is ever completely certain."
**Related:** evasion (dodge chance), random number generator, tooltip math, critical hit
**Plain:** How likely your attack is to actually strike the target.
**Simple:** Throwing paper into a bin: close up you usually score, across the room you mostly miss.

### evasion (dodge chance)
**Meaning:** A stat giving a chance that an incoming attack misses completely and does no damage. It is spikier than armor, which reduces every hit, so designers often cap it to stop characters becoming untouchable.
**Usage:** "Stacking evasion to ninety percent breaks the boss, put a cap on it."
**Related:** percent chance to hit, armor, damage mitigation, stat cap
**Plain:** The chance that an attack misses you entirely.
**Simple:** A nimble child in dodgeball: sometimes the ball just flies past.

### tooltip math (displayed vs real odds)
**Meaning:** The way numbers shown to players, such as damage or success chance, relate to what the code really calculates. Rounding, hidden modifiers or deliberately adjusted odds can make them differ, and players who test it lose trust.
**Usage:** "The tooltip says 25 percent but the code multiplies after armor, fix the tooltip math."
**Related:** percent chance to hit, damage formula, rounding, pseudo-random distribution
**Plain:** Whether the numbers the game shows you match the numbers it actually uses.
**Simple:** A sign says half price, so the cash register had better charge exactly half.

### random encounter
**Meaning:** A battle or event that starts by chance while the player travels, usually without the enemy being visible beforehand. It supplies experience and danger, but frequent ones interrupt exploration.
**Usage:** "Add a few safe steps after each random encounter, two fights in a row feels broken."
**Related:** visible encounters (overworld enemies), encounter rate, turn-based combat, grinding
**Plain:** A fight that suddenly begins while you are walking around.
**Simple:** Walking through tall grass and never knowing which step will startle something.

### visible encounters (overworld enemies)
**Meaning:** Enemies shown moving on the map before combat, so the player can avoid them, approach for an advantage or pick a fight. Touching or attacking one starts the battle.
**Usage:** "With visible encounters, hitting an enemy from behind should give the party first turn."
**Related:** random encounter, aggro, overworld, enemy respawn
**Plain:** You can see the monsters walking around and choose whether to go near them.
**Simple:** Spotting a grumpy goose on the path early enough to walk around it.

### turn-based combat
**Meaning:** Fighting where sides or characters act one after another and the game waits for each decision. It rewards planning over reflexes, with turn order, action points and resource use as the main levers.
**Usage:** "Show the turn order bar, players of turn-based combat want to plan two moves ahead."
**Related:** initiative, action points, active time battle (ATB), tactics game
**Plain:** Fights where everyone takes turns, so you have time to think.
**Simple:** A board game battle: your move, then mine, with no rush in between.

### active time battle (ATB)
**Meaning:** A combat system where each character's gauge fills in real time, faster for quicker characters, and they act when it is full. It mixes menu choices with time pressure, often with a wait option that pauses during menus.
**Usage:** "Speed feeds the ATB gauge, so the thief gets three turns while the knight gets two."
**Related:** turn-based combat, initiative, speed stat, real-time with pause (RTwP)
**Plain:** Each fighter has a bar that fills up, and gets to act when theirs is full, while others keep filling.
**Simple:** Several kettles heating at different rates; you pour from whichever boils first.

### real-time with pause (RTwP)
**Meaning:** Combat that runs continuously but can be paused at any time to give orders to characters, which execute when play resumes. Games often offer auto-pause on events such as a wounded ally.
**Usage:** "In RTwP you need auto-pause when a spell finishes, or casters just stand around."
**Related:** turn-based combat, party management, auto-pause, command queue
**Plain:** The fight plays out live, but you can freeze it whenever you want to give instructions.
**Simple:** Pausing a video of a match, telling each player what to do, then pressing play.

### party management (party composition)
**Meaning:** Choosing which characters travel and fight together and equipping and developing them. A good mix covers roles such as damage, defense and healing, and the limited party size makes the choice matter.
**Usage:** "Benched characters should still get experience, or party composition never changes."
**Related:** character class, party formation, synergy, inventory
**Plain:** Picking your team and giving each member the right gear.
**Simple:** Packing a band for a gig: you need a drummer and a singer, not four guitarists.

### party formation (front row, back row)
**Meaning:** Where party members stand in combat, which affects who gets attacked, how much damage is dealt or taken and which attacks can reach. Sturdy fighters usually protect fragile casters and archers from behind a front row.
**Usage:** "Move the healer to the back row, melee enemies can't reach them there."
**Related:** party management, tank, aggro, positioning
**Plain:** Arranging who stands in front and who stays behind.
**Simple:** In a snowball fight the big kids stand in front and the small ones pass ammunition from behind.

### death penalty
**Meaning:** What a player loses on dying, such as time, money, items, experience or the whole run. Harsher penalties raise tension but also make players cautious and less willing to experiment.
**Usage:** "The death penalty plus a long run back is why nobody tries the optional boss."
**Related:** checkpoint, permadeath, corpse run, fail state (lose condition)
**Plain:** The price you pay when your character dies.
**Simple:** In a board game, being sent back several squares, or all the way to start.

### respawn timer
**Meaning:** The waiting time before a dead player, enemy or item returns. In team games a longer timer makes a death cost more and opens a window for the other side, so it often grows as a match goes on.
**Usage:** "Respawn timers are so long late game that one fight decides everything."
**Related:** spawning, death penalty, spawn point, spawn protection
**Plain:** The countdown before something that was defeated comes back.
**Simple:** A penalty bench: you sit out for a while, then rejoin the match.

### checkpoint placement
**Meaning:** Deciding where progress is recorded in a level, and therefore how much a failure makes the player repeat. Good spots sit right before hard sections and after long cutscenes, never in a position that leads straight to death.
**Usage:** "Move the checkpoint past the elevator ride, nobody wants to sit through it again."
**Related:** checkpoint, death penalty, autosave, level design
**Plain:** Choosing the points where you restart after failing.
**Simple:** On a long climb, fixing the safety rope just below the tricky ledge, not at the bottom.

### escape sequence
**Meaning:** A scripted or timed section where the player must flee a collapsing place, a pursuer or a rising hazard. It changes the pace and tests movement skills, so unclear routes and instant deaths are especially frustrating.
**Usage:** "Add lights along the route in the escape sequence, people run into dead ends and restart."
**Related:** time limit (countdown timer), set piece, checkpoint, chase camera
**Plain:** A part of a game where you have to run for your life.
**Simple:** The tunnel is flooding behind you, and you sprint and jump for the exit.

### time limit (countdown timer)
**Meaning:** A deadline after which a task, level or match ends or fails. It adds pressure and prevents endless caution, though it can clash with exploration, so many games make it generous or optional.
**Usage:** "Pause the countdown timer while the tutorial text is on screen."
**Related:** time attack, escape sequence, fail state, overtime
**Plain:** You only have so much time to finish.
**Simple:** Building a sandcastle before the tide reaches it.

### physics puzzle
**Meaning:** A puzzle solved by using simulated weight, balance, momentum or movable objects. It allows inventive solutions, but the simulation can also jitter or let players skip the intended idea, so designers constrain it.
**Usage:** "Reset the crates if one falls off the map, or the physics puzzle can't be finished."
**Related:** physics engine, rigid body, emergent gameplay, softlock
**Plain:** A riddle you solve by pushing, stacking or swinging things that behave roughly like real ones.
**Simple:** A seesaw is too high to reach, so you drop a heavy barrel on the other end.

### pressure plate
**Meaning:** A floor switch that activates while a character or object with enough weight rests on it, opening doors or firing traps. Puzzles often require leaving a box or a companion on it.
**Usage:** "Count the bodies on the pressure plate, otherwise the door closes when just one of two leaves."
**Related:** trigger volume, switch and door (lever puzzle), trap, physics puzzle
**Plain:** A button in the floor that works when something heavy stands on it.
**Simple:** The mat in front of an automatic door that opens it as long as someone stands there.

### switch and door (lever puzzle)
**Meaning:** A basic puzzle and level design pattern where a trigger in one place opens something elsewhere. It guides players through a space, and clear feedback should show what the switch changed.
**Usage:** "Pan the camera to the door when the lever is pulled, people don't know what happened."
**Related:** pressure plate, gating, backtracking, level design
**Plain:** Pull a lever here and a way opens over there.
**Simple:** A light switch by the stairs that turns on the lamp upstairs.

### lockpicking (hacking minigame)
**Meaning:** A short skill or logic game that stands for opening a lock or breaking into a fictional computer. Character skills or tools often make it easier, and failure may break a pick or raise an alarm.
**Usage:** "Let high skill auto-solve easy locks, the lockpicking minigame gets old after the tenth chest."
**Related:** minigame, skill check (ability check), stealth, loot chest
**Plain:** A small puzzle you play to open something that is locked in the game.
**Simple:** Turn a dial until it feels right, and the imaginary lock clicks open.

### pickpocketing (theft system)
**Meaning:** A mechanic for taking items from characters or shops without permission, with a chance of being noticed based on skill, facing and witnesses. Stolen goods may be flagged so they can only be sold to certain buyers.
**Usage:** "Guards react to pickpocketing even when nobody has line of sight, check the witness logic."
**Related:** stealth, crime and wanted level (bounty system), line of sight, reputation
**Plain:** Secretly taking things from game characters, at the risk of getting caught.
**Simple:** Like taking a cookie from the jar: easy when backs are turned, trouble when someone looks.

### crime and wanted level (bounty system)
**Meaning:** A system that tracks the player's illegal acts and answers with fines, arrest, pursuit or bounty hunters, usually stronger the worse the record. Players need a way to lower it, such as hiding, paying or serving time.
**Usage:** "The wanted level rises if you bump a guard, that's far too sensitive."
**Related:** reputation, witness system, faction system, pickpocketing (theft system)
**Plain:** Break the rules of the game world and the police or hunters come after you.
**Simple:** One stone through a window brings one guard; a whole spree brings the entire watch.

### disguise system
**Meaning:** A stealth mechanic where wearing certain clothes lets the player pass into restricted areas. Characters who know better, suspicious behavior or close inspection can still blow the cover.
**Usage:** "Only officers should see through the disguise, otherwise why steal the uniform at all."
**Related:** stealth, suspicion meter, restricted area, social stealth
**Plain:** Dress like someone who belongs there and most characters leave you alone.
**Simple:** Put on a delivery jacket and walk past the front desk while nobody asks questions.

### noise meter (sound detection gameplay)
**Meaning:** Gameplay where actions produce sound that enemies can hear, often shown as a gauge. Running, shooting or certain floors are louder, so players trade speed for safety.
**Usage:** "Glass should spike the noise meter much more than carpet."
**Related:** stealth, AI perception, alert state, light and shadow stealth
**Plain:** The louder you are, the more likely the enemies come looking.
**Simple:** Sneaking past a sleeping dog: tiptoe on the rug and avoid the creaky board.

### light and shadow stealth
**Meaning:** A stealth design where how lit the player is decides how easily enemies see them. Players stay in dark spots or put out lamps, and an indicator usually shows current visibility.
**Usage:** "The visibility gem says hidden, but the guard sees me, the light and shadow checks don't match the render."
**Related:** stealth, line of sight, visibility indicator, noise meter
**Plain:** Hiding in the dark keeps enemies from spotting you.
**Simple:** In a night game of hide and seek, you stay away from the porch lamp.

### possession mechanic (controlling enemies)
**Meaning:** An ability that moves control from the player's character into another creature or object, using its body and powers for a while. It turns enemies into tools for combat and puzzles.
**Usage:** "When possession ends, make sure the enemy AI takes over again instead of standing frozen."
**Related:** character switching (tag system), shapeshifting (transformation), ability kit, player controller
**Plain:** You take over another character's body and play as it.
**Simple:** Hop into the guard, walk through the locked gate he is allowed to use, then hop out.

### shapeshifting (transformation)
**Meaning:** A mechanic where the character changes form, gaining a different moveset, size or stats and giving up others. In code it swaps animations, collision shapes and abilities, which can trap a larger form inside tight spaces.
**Usage:** "Block shapeshifting into the bear when there isn't room for its collision shape."
**Related:** moveset, ability kit, collision shape, possession mechanic
**Plain:** Your character turns into something else with different powers.
**Simple:** Become a mouse to slip through a crack, then a horse to cross the plain.

### character switching (tag system)
**Meaning:** Swapping which of several characters the player controls during play, instantly or with an entry animation. Each brings its own health and abilities, and games often limit switching with a cooldown.
**Usage:** "Keep cooldowns running on benched characters, or the tag system gets abused."
**Related:** party management, ability kit, combo, cooldown
**Plain:** Changing which character you are playing in the middle of the action.
**Simple:** A relay race where the fresh runner takes over when you tap hands.

### asymmetrical abilities (unique hero kits)
**Meaning:** A design where characters or sides play with clearly different tools instead of sharing one set. It creates variety and team synergy but makes balancing much harder, since strengths can't be compared directly.
**Usage:** "With asymmetrical kits you can't balance by numbers alone, watch the matchup win rates."
**Related:** asymmetric multiplayer, ability kit, game balance, counterpick
**Plain:** Each character can do things the others can't.
**Simple:** In a soccer team the goalkeeper may use their hands and the others may not.

### ability kit (character kit)
**Meaning:** The complete set of abilities, passive traits and basic attacks belonging to one character. Designers build a kit around a role and fantasy so the parts combine and have clear weaknesses.
**Usage:** "Her kit has three escapes and no real downside, that's the balance problem."
**Related:** hero, passive ability, synergy, cooldown
**Plain:** Everything one character is able to do.
**Simple:** A toolbox: this hero carries a hook and a shield, another carries a ladder and a net.

### ability slots (equipped skills)
**Meaning:** A limited number of places for active abilities that can be used in play. Because players own more abilities than slots, they must choose a loadout, which also keeps controls manageable on a gamepad.
**Usage:** "Four ability slots is enough, the pad has no room for a fifth."
**Related:** loadout, skill tree, radial menu, build
**Plain:** You can only bring a few of your skills along at once.
**Simple:** A backpack with four pockets and ten gadgets at home.

### charges (ability charges)
**Meaning:** A system where an ability stores several uses that can be spent back to back and then refill one at a time. It allows bursts of activity while still limiting use over the long run.
**Usage:** "Give the dash two charges so players can save one for dodging."
**Related:** cooldown, ability kit, stamina, ammunition
**Plain:** A skill you can use a few times in a row before you have to wait for it to fill up again.
**Simple:** Two squirts in a water pistol, and each one slowly refills after you fire.

### cooldown reduction (ability haste)
**Meaning:** A stat that shortens the wait between ability uses. Stacking percentage reductions gets stronger with each point, so many games cap it or use a haste formula with diminishing reduction in seconds.
**Usage:** "Cap cooldown reduction, or this build keeps the shield up forever."
**Related:** cooldown, diminishing returns, stat cap, charges
**Plain:** A bonus that lets your special moves be ready again sooner.
**Simple:** A faster oven means your next tray of cookies is done sooner.

### resource regeneration (regen)
**Meaning:** Health, mana, stamina or energy refilling over time, sometimes only outside combat or after a pause. Its rate sets how often players can act and whether they need potions or rest points.
**Usage:** "Delay stamina regen for a second after a dodge, or rolling has no cost."
**Related:** mana, stamina, regenerating health, cooldown
**Plain:** Your energy or health slowly fills back up on its own.
**Simple:** After running you stand still and your breath comes back.

### regenerating health
**Meaning:** A health design where damage heals automatically once the player avoids harm for a while. Each encounter starts fresh, which is easy to balance but removes long-term tension and encourages hiding behind cover.
**Usage:** "With regenerating health, the level can't wear players down, so single fights must be dangerous."
**Related:** health pack, cover system, resource regeneration, damage feedback
**Plain:** If you stay out of danger for a moment, your health comes back by itself.
**Simple:** Step behind a wall, wait a few seconds, and the red edges on the screen fade away.

### health pack (medkit, healing item)
**Meaning:** A pickup that restores some health, applied on contact or carried for later use. Where designers place health packs controls pacing, since supplies often signal that a hard fight is near.
**Usage:** "Put two health packs before the arena, testers arrive with almost nothing."
**Related:** pickup, regenerating health, consumable, resource management
**Plain:** An item that heals your character.
**Simple:** A first aid box on the wall that you grab when you are hurt.

### maximum health upgrade (heart container)
**Meaning:** A collectible or reward that permanently raises how much health the player can have. It is a common prize for bosses and hidden areas, making exploration pay off in survivability.
**Usage:** "Hide a maximum health upgrade behind the waterfall so the detour feels worth it."
**Related:** progression system, collectible, health bar, exploration reward
**Plain:** An item that makes your health bar longer for good.
**Simple:** Getting a bigger water bottle: you can now carry more for every trip.

### oxygen meter (air supply)
**Meaning:** A gauge showing how long the player can survive underwater, in space or in poisonous air. It drains while exposed and refills at air sources, turning exploration into a timed risk.
**Usage:** "Give a warning sound when the oxygen meter hits a quarter, people drown without noticing."
**Related:** time limit, resource management, HUD, status effect
**Plain:** A bar that shows how much breath you have left.
**Simple:** Diving to the bottom of a pool and knowing you must head up before your air runs out.

### fuel system
**Meaning:** A mechanic where vehicles, tools or light sources use up a limited supply that must be refilled. It limits range and forces route planning, but can feel like a chore if refueling is frequent.
**Usage:** "Fuel burns so fast that the fuel system is just a trip back to the pump."
**Related:** resource management, vehicle handling, consumable, survival game
**Plain:** Your car or lamp runs out unless you keep topping it up.
**Simple:** A camping lantern: long walks are only possible if you packed spare oil.

### sanity meter
**Meaning:** A stat, common in horror games, representing the character's mental state, which drops in the dark or near terrible things. Low sanity can distort the screen, add false sounds or change how the game behaves.
**Usage:** "When the sanity meter is low, spawn footsteps behind the player with nothing there."
**Related:** survival horror, status effect, audio cues, resource management
**Plain:** A gauge of how shaken your character is, which can make you see and hear things.
**Simple:** After too long in a dark cellar, every coat on a hook starts to look like a person.

### vehicle handling (drivable vehicles)
**Meaning:** How a drivable vehicle responds to the player: how it steers, accelerates, brakes, grips and recovers from a crash. Designers tune values such as tire grip, weight and turning speed, and most games favor fun over realistic physics.
**Usage:** "The truck turns like a go-kart, give it less grip and more weight."
**Related:** physics engine, wheel collider, chase camera, input context
**Plain:** How a car, boat or other vehicle feels to drive in a game.
**Simple:** A shopping cart and a go-kart both roll, but they turn and stop very differently.

### pet system (animal companions)
**Meaning:** A feature where animals follow the player, help in combat or gathering, or ask to be fed and cared for. Companion pathfinding matters, because a pet that gets stuck or blocks doors quickly annoys.
**Usage:** "Teleport the pet to the player if it falls too far behind."
**Related:** companion AI, taming, pathfinding, breeding system
**Plain:** An animal friend in the game that tags along and sometimes helps.
**Simple:** A dog that trots beside you, barks at trouble and digs up the odd coin.

### breeding system (genetics)
**Meaning:** A mechanic where two creatures or plants produce offspring that inherit traits by rules of chance. Players plan pairings to get rare combinations, so the inheritance rules form a deep optimization game.
**Usage:** "Show which traits are recessive, or the breeding system is pure guesswork."
**Related:** taming, random number generator, collection log, inheritance rules
**Plain:** Pairing up creatures to get babies that mix their parents' qualities.
**Simple:** A spotted rabbit and a fluffy rabbit might give you a spotted fluffy one, if luck agrees.

### taming (capturing creatures)
**Meaning:** Turning a wild creature into an ally by feeding it, weakening it, using a capture item or winning its trust. The difficulty and odds of taming make rare creatures feel earned.
**Usage:** "Taming shouldn't fail silently, show why the animal ran off."
**Related:** pet system, breeding system, capture chance, mount
**Plain:** Winning over a wild animal so it joins you.
**Simple:** Holding out berries to a shy fox, day after day, until it follows you home.

### settlement building (village management)
**Meaning:** Gameplay where the player grows a base or village by placing buildings, gathering supplies and assigning inhabitants to tasks. Needs such as food, housing and defense create a loop of expanding and fixing shortages.
**Usage:** "Settlers idle because the settlement building UI never says the sawmill has no worker."
**Related:** job system for NPCs, resource gathering, base building, city builder
**Plain:** Building up a little town and keeping its people supplied.
**Simple:** Start with one hut; soon you need a well, a farm and someone to run each.

### decoration system (interior design)
**Meaning:** A mode for placing furniture and ornaments freely to shape a personal space, sometimes with score bonuses. It needs comfortable placement tools such as snapping, rotating and undo.
**Usage:** "Let furniture snap to a half grid, the decoration system feels too stiff."
**Related:** housing, placement mode, cosmetics, grid snapping
**Plain:** Arranging furniture and ornaments to make your game home look how you like.
**Simple:** Playing with a dollhouse: move the sofa, hang a picture, try the rug the other way.

### blueprint unlock (crafting recipe discovery)
**Meaning:** Learning how to make an item before it can be crafted, by finding a plan, experimenting or reaching a milestone. It turns recipes into rewards and keeps the crafting menu from overwhelming new players.
**Usage:** "The blueprint unlock for the raft should drop before the first river, not after."
**Related:** crafting, tech progression, exploration reward, recipe book
**Plain:** You first have to find the instructions, then you can build the thing.
**Simple:** You can't bake grandma's cake until you find the card with the recipe.

### job system for NPCs (worker assignment)
**Meaning:** A gameplay system where the player or the game gives characters roles such as farmer or miner, which produce resources over time. Skills and travel distance often affect output. It differs from an engine's job system for CPU threads.
**Usage:** "Workers walk across the map to eat, so the job system looks broken even though assignment works."
**Related:** settlement building, NPC schedule, AI task queue, production chain
**Plain:** Handing out tasks to game characters so they work for your town.
**Simple:** A class with chore duties: one waters plants, one wipes the board, and both get done.

### faction system
**Meaning:** A system that divides the game world into groups with their own goals, territory, allies and enemies, including how they treat each other when the player isn't involved. Helping one may anger another, which opens or closes quests, prices and territory.
**Usage:** "Killing a bandit raises standing with the traders, make the faction system show that."
**Related:** reputation, karma-based consequences, alignment, dialogue tree
**Plain:** Teams of characters that like or dislike you depending on what you do.
**Simple:** Two rival clubs at school: wear one's badge and the other stops saving you a seat.

### karma-based consequences (reactive world)
**Meaning:** A design where the game records earlier choices and changes dialogue, prices, allies or endings later. Delayed effects make choices feel meaningful, provided players can connect them to what they did.
**Usage:** "The innkeeper refusing you needs a line saying why, or the reactive world just looks random."
**Related:** branching narrative, reputation, faction system, moral choice
**Plain:** The world remembers what you did and treats you accordingly.
**Simple:** Help a lost child early on, and later their parent lets you cross the bridge for free.

### procedural quests (radiant quests)
**Meaning:** Tasks assembled at runtime from templates with randomly chosen givers, targets and places. They supply endless activity cheaply, but repeat quickly if the templates are few.
**Usage:** "The procedural quest sent me to clear the same cave three times in a row, exclude recent locations."
**Related:** procedural generation, quest, bounty board, quest template
**Plain:** Missions the game makes up on the spot by mixing and matching pieces.
**Simple:** A fill-in-the-blanks note: "Bring (thing) from (place) to (person)."

### bounty board (job board, contracts)
**Meaning:** A place in the game where players choose from a list of short missions with stated targets and rewards. It gives a steady, optional source of money and goals.
**Usage:** "Refresh the bounty board at dawn and gray out contracts above the player's rank."
**Related:** side quest, procedural quests, reward, reputation
**Plain:** A notice board where you pick a small job for a prize.
**Simple:** Cards pinned on a wall: "Lost goat, ten coins." Take one and go.

### tutorial pop-up
**Meaning:** A message box or overlay that explains a control or rule at the moment it becomes relevant. Too many, or ones that block play, get dismissed unread, so games keep them short and let players look them up again.
**Usage:** "The tutorial pop-up shows keyboard keys while I'm holding a controller."
**Related:** onboarding, input prompts, contextual hint, HUD
**Plain:** A small window that tells you how to do something.
**Simple:** A sticker on a new blender saying which button does what.

### cheat code
**Meaning:** A secret input or command that unlocks advantages or extras, such as invincibility or level select. Many began as developer testing shortcuts, and games often disable achievements while they're active.
**Usage:** "Strip the debug cheat code from release builds or at least block it online."
**Related:** debug menu, Konami code, easter egg, developer console
**Plain:** A hidden password that gives you special powers in a game.
**Simple:** A secret knock that makes the clubhouse door open to the snack cupboard.

### secret level (bonus stage)
**Meaning:** A hidden or optional level reached by finding a concealed exit or meeting a condition, often with harder challenges, odd themes or special rewards. It gives skilled and curious players something extra.
**Usage:** "The secret level exit is too hidden, not one tester found it."
**Related:** easter egg, collectible, unlock, level design
**Plain:** An extra area you only reach if you discover the way in.
**Simple:** A hidden room behind a bookcase in a house you thought you knew.

### gallery and bestiary (enemy compendium)
**Meaning:** In-game menus that collect discovered enemies, characters and artwork, often with lore and weaknesses. Entries unlock by encountering or defeating things, which rewards thorough play and serves as a reference.
**Usage:** "Unlock the weakness in the bestiary only after the player has hit it at least once."
**Related:** collectible, museum collection, codex, lore
**Plain:** An album in the game of the creatures and pictures you have found.
**Simple:** A bird spotter's notebook that gains a page every time you see a new one.

### museum collection (collection log)
**Meaning:** A display or checklist that fills as players find or donate items, creatures or artifacts. It gives long-term goals beyond combat, and hints about missing pieces keep completion realistic.
**Usage:** "The collection log should say which season a missing fish appears in."
**Related:** completionist, collectible, fishing minigame, gallery and bestiary
**Plain:** A shelf or list that shows what you have collected and what is still missing.
**Simple:** A sticker album with empty frames that make you want to find the rest.

### dynamic events (public events, world events)
**Meaning:** Events that start on their own or on a timer in an open or online world, which nearby players can join without forming a group. Difficulty and rewards often scale with the number of participants.
**Usage:** "Dynamic events don't scale down, so a lone player can't finish the caravan defense."
**Related:** world boss, open world, scaling, live service
**Plain:** Something happens out in the world and anyone nearby can pitch in.
**Simple:** A barn catches fire in the village and everyone passing grabs a bucket.

### world boss
**Meaning:** A very strong enemy in a shared open world that many players fight at once, usually on a schedule or spawn timer. Health and attacks are tuned for crowds, and rewards are typically handed to each participant.
**Usage:** "Fifty players on one world boss tank the server tick rate, cull the damage numbers."
**Related:** raid, dynamic events, loot table, massively multiplayer
**Plain:** A giant monster that lots of players team up to defeat.
**Simple:** Like the whole neighborhood pushing one stuck bus.

### loot rolls (need, greed, pass)
**Meaning:** A way to share group drops where each member chooses need, greed or pass. The game rolls random numbers, and need choices beat greed, so gear goes first to those who can use it.
**Usage:** "Lock the need button for classes that can't equip the item."
**Related:** loot distribution, random number generator, personal loot, party
**Plain:** When a prize drops, the team draws lots, and those who really need it go first.
**Simple:** One pair of skates found: those with the right shoe size draw straws before anyone else.

### crafting quality (critical craft)
**Meaning:** A system where crafted items come out at different quality levels based on skill, materials, tools or luck. A rare critical result with better stats gives repeat crafting a reason.
**Usage:** "Crafting quality should depend mostly on ingredients, pure luck makes people reload."
**Related:** crafting, rarity tier, critical hit, random number generator
**Plain:** The same recipe can turn out ordinary or excellent.
**Simple:** Most pancakes are fine, but now and then one comes out perfectly golden.

### minimap reveal (map unlocking, towers)
**Meaning:** Hiding the map until the player explores or activates certain points, such as towers, which uncover an area and its markers. It rewards curiosity, though repeating the same tower task can feel like a checklist.
**Usage:** "Don't dump fifty icons when a tower unlocks the map, show just the major ones."
**Related:** fog of war, minimap, open world, waypoint
**Plain:** The map starts blank and fills in as you visit places.
**Simple:** Climbing a hill in a new town and suddenly seeing where the streets go.

### user-generated content (UGC)
**Meaning:** Maps, skins, modes and items made by players, often with editors the game provides and shared through an in-game browser. It extends a game's life but requires moderation, validation and rules on ownership.
**Usage:** "Validate UGC maps on the server, someone uploaded one that crashes every client."
**Related:** level editor, modding, content moderation, workshop
**Plain:** Things players create themselves and share with other players.
**Simple:** A building block set where your friends can try the castle you designed.

### idle timeout (inactivity kick)
**Meaning:** A rule that removes, pauses or flags a player who gives no input for a set time. Multiplayer games use it to free slots and stop absent players from farming rewards, usually with a warning first.
**Usage:** "The idle timeout kicks people who are just watching the cutscene, count that as active."
**Related:** AFK, matchmaking, server slot, reconnect
**Plain:** If you walk away from the game for too long, it removes you or pauses.
**Simple:** A motion sensor light that switches off when nobody has moved for a while.

### game design
**Meaning:** The work of deciding a game's rules, goals, challenges, controls and feedback so that playing it is enjoyable. Designers write ideas down, prototype them and adjust them based on how real players behave.
**Usage:** "This isn't a code bug, it's a game design question: should dying really cost all your coins?"
**Related:** game mechanics, prototyping, playtesting, level design
**Plain:** Planning what players do in a game and why it is fun.
**Simple:** Inventing a playground game: what counts as a point, who goes first and what happens if you're tagged.
