# Game Genres

Terms for common game genres and the conventions behind them.

### FPS and TPS (first-person shooter, third-person shooter)
**Meaning:** Shooter genres defined by camera perspective: an FPS shows the world through the character's eyes, a TPS places the camera behind and over the character's shoulder. The choice shapes aiming, cover, animation and level design.
**Usage:** "It's a TPS, so the cover system and over-the-shoulder aiming matter more than viewmodel animations."
**Related:** first-person camera, third-person camera, hitscan, crosshair
**Plain:** Two kinds of shooting games: in a first-person shooter you see through the character's eyes, and in a third-person shooter you see the character from behind.
**Simple:** First-person is like filming with a camera strapped to your head; third-person is like a friend filming over your shoulder.

### roguelike and roguelite (permadeath)
**Meaning:** Genres built on runs through procedurally generated content with permanent death: a roguelike resets everything when you die, while a roguelite keeps some persistent progression such as unlocks between runs.
**Usage:** "It's a roguelite: you lose your build on death but keep the currency for permanent upgrades."
**Related:** procedural generation, permadeath, meta loop, run-based game
**Plain:** Games where each attempt has a freshly shuffled world and dying sends you back to the start. Roguelites let you keep some rewards between attempts.
**Simple:** Like a board game with a randomly dealt map each time, where losing means setting up again from scratch.

### RPG (role-playing game)
**Meaning:** A genre centred on a character or party that grows through stats, levels, equipment and abilities, usually with story choices and quests. Subgenres include action RPG, JRPG, CRPG and MMORPG.
**Usage:** "The combat is action-based, but the stats and loot make it an RPG."
**Related:** experience and leveling, skill tree, inventory system, quest system
**Plain:** RPG (role-playing game) is a kind of game where you guide a character on an adventure and they grow stronger and gain new skills over time.
**Simple:** Like playing the hero in a fantasy novel, where your choices change the story and your character trains up.

### battle royale (BR)
**Meaning:** A multiplayer genre where many players or squads start in a large map, gather equipment and fight until one remains, while a shrinking safe zone forces them together and limits match length.
**Usage:** "With 100 players in a battle royale, the zone timer decides when the late game actually starts."
**Related:** FPS and TPS, matchmaking, loot table, game genres
**Plain:** An online game where lots of players are dropped onto a big map and fight until only one person or team is left, as the playable area keeps shrinking.
**Simple:** Musical chairs with a hundred people, where the room gets smaller each round.

### metroidvania
**Meaning:** A genre built on one large interconnected map where new movement or combat abilities unlock previously blocked paths, encouraging exploration and backtracking. The name blends two classic series that defined it.
**Usage:** "It's a metroidvania, so the double jump has to open at least three earlier rooms."
**Related:** backtracking, ability gating, platformer, level design
**Plain:** A type of game with one big connected world where you find new powers, like a higher jump, that let you reach places you couldn't before.
**Simple:** A house where finding the attic key means rushing back to open the door you passed earlier.

### MMO (massively multiplayer online game, MMORPG)
**Meaning:** An online game where thousands of players share one persistent world at the same time, run on servers that keep the world going when players log off. MMORPGs are the role-playing variety.
**Usage:** "MMO servers split the world into shards and zones so one city doesn't melt a single machine."
**Related:** RPG (role-playing game), server authority, sharding, interest management
**Plain:** MMO means massively multiplayer online: a game world that thousands of people play in together at once, and that keeps existing when you log off.
**Simple:** A huge online theme park where thousands of visitors wander at once and the rides keep running overnight.

### MOBA (multiplayer online battle arena)
**Meaning:** A team strategy genre, typically five versus five, where each player controls one hero with unique abilities, pushing lanes of computer-controlled minions toward the enemy base to destroy its structures.
**Usage:** "In a MOBA every hero ability is a balance risk, so we ship patches every two weeks."
**Related:** lanes (map lanes), ability system, cooldown, game genres
**Plain:** MOBA means multiplayer online battle arena: two teams, each player controlling one hero with special powers, fight to destroy the other team's base.
**Simple:** Two teams playing capture the flag, where each player has one special skill like super speed or healing.

### platformer (platform game)
**Meaning:** A genre centred on moving a character through levels by running and jumping between platforms and over hazards, where precise jump control and game feel are the core of the design.
**Usage:** "For a platformer, coyote time and jump buffering matter more than any graphics feature."
**Related:** coyote time, variable jump height, character metrics, metroidvania
**Plain:** A game where you mainly run and jump between ledges and avoid obstacles to get through each level.
**Simple:** Hopping across stepping stones in a river without falling in.

### RTS and 4X (real-time strategy, explore expand exploit exterminate)
**Meaning:** Strategy genres: RTS games have players gather resources, build bases and command armies in real time; 4X games, usually turn-based, focus on exploring, expanding, exploiting resources and exterminating rivals across a long campaign.
**Usage:** "RTS pathfinding has to move 200 units at once, while the 4X needs AI that plans over hundreds of turns."
**Related:** turn-based vs real-time, fog of war, pathfinding, flow field
**Plain:** Two kinds of strategy game. In one you build a base and command armies live; in the other you slowly grow an empire, often taking turns.
**Simple:** Running a live football match from the sidelines versus planning a whole league season week by week.

### turn-based vs real-time (game time model)
**Meaning:** Whether play advances in discrete turns where each side acts in order, or continuously with everyone acting at once. Hybrids include active time battles and pausable real-time.
**Usage:** "Making it turn-based removes reaction time and makes the netcode far simpler."
**Related:** RTS and 4X, game loop, game state (game flow, game state machine)
**Plain:** Whether a game waits for each player to take a turn, like chess, or keeps running all the time while everyone acts at once.
**Simple:** Chess, where you wait your move, versus table tennis, where the ball never waits.

### hyper-casual game
**Meaning:** A mobile genre of very simple, instantly understandable games built around one mechanic, playable in seconds without tutorials, and usually monetised through ads rather than purchases.
**Usage:** "Hyper-casual lives or dies on cost per install, so test ten prototypes and keep the one with the best day-one retention."
**Related:** ad monetization, retention, prototype, game genres
**Plain:** Very simple phone games you understand in seconds, usually with one action like tapping, and paid for by showing adverts.
**Simple:** A tap-to-stack-blocks game you play while waiting for the bus.

### idle game (incremental game, clicker)
**Meaning:** A genre where resources accumulate automatically, even while the game is closed, and players spend them on upgrades that multiply production, producing exponentially growing numbers. Optional resets, called prestige, trade progress for permanent multipliers.
**Usage:** "Our idle game needs big-number formatting, because gold passes 10 to the 300 by week two."
**Related:** progression system, game economy, offline progress
**Plain:** A game that mostly plays itself: you collect money or points that keep growing even when you're away, and spend them on upgrades that make them grow faster.
**Simple:** A savings account with compound interest, except you also buy upgrades that speed up the interest.

### soulslike
**Meaning:** An action RPG subgenre with demanding, pattern-based combat, stamina management, sparse checkpoints, and dropping carried currency on death, which is lost for good unless recovered. Named after an influential series that popularised it.
**Usage:** "In a soulslike the bonfire placement is the difficulty setting, so test every run back to the boss."
**Related:** boss fight, telegraphing (attack tell), invincibility frames, shortcuts
**Plain:** A style of hard action game where enemies punish mistakes, you learn their attack patterns, and dying sends you back to a rest point.
**Simple:** Learning a tricky dance by stumbling, restarting, and slowly memorising every step.

### PvP, PvE and PvPvE (player versus player, player versus environment)
**Meaning:** Labels for who players fight: PvP pits players against each other, PvE against computer-controlled enemies, and PvPvE mixes both in one space, a structure central to extraction shooters and some MMOs.
**Usage:** "The raid is pure PvE, but the dark zone around it is PvPvE."
**Related:** multiplayer, extraction shooter, matchmaking (online matchmaking), co-op (couch co-op, online co-op)
**Plain:** Short names for game types: fighting other people, fighting the computer, or both at the same time.
**Simple:** Like chess against a friend, a puzzle book against the setter, or a quiz where rival teams also face hard questions.

### co-op (couch co-op, online co-op)
**Meaning:** Cooperative multiplayer where players work together toward shared goals, either locally on one screen or split screen (couch co-op) or over a network, with design work on scaling difficulty, revives and drop-in play.
**Usage:** "Enemy health scales with party size in co-op, and anyone can drop in mid-mission."
**Related:** split screen, PvE (player versus environment), drop-in drop-out, horde mode (survival mode, wave mode)
**Plain:** Games where friends play on the same team, either sitting on the same sofa or online from their own homes.
**Simple:** Like building a jigsaw puzzle together instead of racing each other to finish one.

### asymmetric gameplay (asymmetric multiplayer)
**Meaning:** Multiplayer design where players or teams have different abilities, goals, information or even rules, such as one powerful hunter against several survivors, balanced so each side has a fair chance despite the differences.
**Usage:** "It's asymmetric, so we balance by win rate per side, not by matching stats."
**Related:** game balance, social deduction game, PvP (player versus player), hero shooter
**Plain:** Games where the sides are not equal in kind: one player might be a monster while others are humans trying to escape.
**Simple:** Like cat and mouse: very different strengths and goals, but either one can win.

### multiplayer game modes (deathmatch, team deathmatch, domination, king of the hill)
**Meaning:** Standard competitive rule sets: deathmatch and team deathmatch score kills, domination awards points for holding several capture zones, and king of the hill for controlling a single moving or fixed zone.
**Usage:** "Ship team deathmatch and domination first, they use the same maps with different spawn rules."
**Related:** capture the flag mode (CTF game mode), spawn points, matchmaking (online matchmaking), map design
**Plain:** The common rule sets for online matches, like scoring by defeating opponents or by holding areas of the map.
**Simple:** Like playground games with the same field but different rules: tag, keep-away or hold the hill.

### horde mode (survival mode, wave mode)
**Meaning:** A cooperative mode where players defend against escalating waves of enemies, with each wave stronger or larger and short breaks to repair, rebuild or buy upgrades, until the team is wiped or the final wave falls.
**Usage:** "Wave 10 spawns the first heavies, so give players a longer shop break before it."
**Related:** co-op (couch co-op, online co-op), wave spawner, tower defense, difficulty curve
**Plain:** A game mode where a team must survive more and more enemies arriving in rounds, each round harder than the last.
**Simple:** Like holding a sandcastle against the tide, with each wave a bit bigger than the one before.

### shrinking zone (storm, circle, safe zone)
**Meaning:** The battle royale mechanic where the playable area contracts in timed phases toward a random point, damaging players outside it, which forces encounters, pacing the match and keeping it to a fixed length.
**Usage:** "The first circle closes too slowly; matches stall for two minutes before anyone fights."
**Related:** battle royale, match pacing, map design, extraction shooter
**Plain:** In last-player-standing games, a safe area that keeps getting smaller and hurts anyone outside it, pushing players together.
**Simple:** Like musical chairs where the room itself shrinks, so everyone ends up crowded in the middle.

### raid (raid boss, raid encounter)
**Meaning:** A high-difficulty endgame encounter for a large coordinated group, typically 8 to 40 players in MMOs or six in looter shooters, built around bosses with mechanics that require roles, communication and repeated attempts.
**Usage:** "The second raid boss wipes the group unless someone carries the orb to the far plate."
**Related:** endgame (endgame content), MMO (massively multiplayer online game), instanced content (instanced dungeon, instance), looter shooter
**Plain:** A very hard fight in online games that needs a big group of players working closely together to defeat a powerful enemy.
**Simple:** Like a team escape room where everyone has a role and one mistake means starting over.

### endgame (endgame content)
**Meaning:** Content and systems designed for players who have finished the main progression, such as raids, high-level dungeons, ranked modes and gear grinds, which keeps long-term players engaged in live-service and RPG titles.
**Usage:** "Players hit level cap in thirty hours and then the endgame is just one dungeon, that's our churn."
**Related:** raid (raid boss, raid encounter), retention, live service, power curve
**Plain:** Things to do in a game after you've finished the main story and reached the top level, meant to keep players coming back.
**Simple:** Like the advanced classes at a gym for people who've already finished the beginner programme.

### instanced content (instanced dungeon, instance)
**Meaning:** Areas, usually dungeons or raids, where the server creates a private copy for each group so they play without interference from others, unlike the shared open world; lockouts often limit how often rewards can be earned.
**Usage:** "Make the boss room instanced, open-world tagging fights are ruining the encounter."
**Related:** raid (raid boss, raid encounter), MMO (massively multiplayer online game), sharding, level instance (packed level)
**Plain:** Parts of an online game where each group of players gets its own private copy of the place, so strangers can't interfere.
**Simple:** Like each family getting their own private room at an escape-room venue instead of sharing one with strangers.

### survival game (crafting survival)
**Meaning:** A genre where players gather resources, craft tools, build shelter and manage needs such as hunger, thirst and temperature to stay alive in a hostile, often open world, frequently with multiplayer servers and base building.
**Usage:** "In our survival loop, food pressure pushes players out of the base every twenty minutes."
**Related:** crafting system, base building, open world (open-world design), survival horror
**Plain:** Games where you collect materials, build tools and shelter, and keep your character fed and safe in a dangerous world.
**Simple:** Like being dropped on a deserted island and working out how to eat, build and stay warm.

### survival horror
**Meaning:** A horror genre that creates fear through vulnerability: scarce ammunition and healing, limited saves, strong enemies, careful inventory management and level design that encourages avoidance or tense resource decisions rather than easy combat.
**Usage:** "It's survival horror, so cut the ammo drops by half; players should want to run."
**Related:** resource scarcity, inventory management, survival game (crafting survival), tension and release
**Plain:** Scary games where you are weak and short of supplies, so you must decide carefully whether to fight, hide or run.
**Simple:** Like walking through a haunted house with a flashlight whose batteries are nearly dead.

### action RPG (ARPG)
**Meaning:** A role-playing game with real-time combat instead of turn-based battles; the term often specifically means isometric loot-driven games where players kill many enemies, collect randomized gear and refine character builds.
**Usage:** "It's an ARPG, so the fun is the build: most hours are spent tweaking skills and gear affixes."
**Related:** RPG (role-playing game), loot table (drop table, drop rates), looter shooter, character build
**Plain:** Role-playing games where you fight in real time instead of taking turns, often focused on collecting better and better equipment.
**Simple:** Like a treasure hunt where you fight your way through rooms and swap in better gear as you find it.

### JRPG and CRPG (Japanese RPG, computer RPG)
**Meaning:** Two role-playing traditions: JRPGs, rooted in Japanese console games, usually feature a fixed party, linear story and menu-based battles, while CRPGs, rooted in Western PC adaptations of tabletop RPGs, emphasize character creation, dialogue choices and tactical systems.
**Usage:** "It plays like a CRPG: rolls, skill checks and dialogue trees, but with JRPG-style party banter."
**Related:** RPG (role-playing game), turn-based combat, tactics RPG (SRPG, turn-based tactics), dialogue system
**Plain:** Two styles of role-playing game: one from Japan with set characters and story, one from Western computer games with more personal choices.
**Simple:** Like reading a novel with set heroes, versus creating your own character in a choose-your-path adventure.

### immersive sim (immersive simulation)
**Meaning:** A genre built on interlocking simulated systems, such as physics, stealth, AI and environmental interactions, that lets players solve problems in many self-chosen ways rather than following one designed solution.
**Usage:** "Real immersive sim test: can you skip the locked door by stacking crates and climbing in the vent?"
**Related:** systemic design, emergent gameplay, stealth game, level design
**Plain:** Games where the world follows consistent rules, so you can solve each problem your own way, like sneaking, fighting or finding a clever shortcut.
**Simple:** Like a locked room where you can pick the lock, climb out the window or talk the guard into opening it.

### fighting game (versus fighter)
**Meaning:** A competitive genre of usually one-on-one combat in which players use precise inputs, combos and frame-level timing to outplay each other, with netcode, frame data and balance under constant scrutiny from a tournament scene.
**Usage:** "Fighting-game players will notice one frame of input lag, so the rollback netcode has to be tight."
**Related:** frame data (startup, active, recovery frames), rollback netcode, combo system, hitbox and hurtbox
**Plain:** Games where two players control fighters in a duel, using quick button combinations and precise timing to win.
**Simple:** Like a sports match of reflexes and reading your opponent, similar to fencing.

### beat 'em up and hack and slash (brawler, character action)
**Meaning:** Melee-focused action genres where players fight many enemies: beat 'em ups are traditionally side-scrolling brawlers, while hack-and-slash or character action games stress stylish weapon combos, juggles and combat ranking.
**Usage:** "It's a character action game, so the combo system and style ranking carry the whole thing."
**Related:** combo system, hitstop (hit pause, hit lag), knockback, animation cancelling (cancel window)
**Plain:** Action games where you fight crowds of enemies up close, chaining punches or sword swings into flashy combinations.
**Simple:** Like a kung-fu movie where the hero takes on a whole room of attackers, one move flowing into the next.

### shoot 'em up (shmup, bullet hell)
**Meaning:** A scrolling shooter genre where the player's ship or character fires at waves of enemies while dodging their shots; bullet hell, or danmaku, is a subgenre filling the screen with intricate bullet patterns around a tiny hitbox.
**Usage:** "In the bullet hell levels the player's hitbox is a few pixels, so the dense patterns stay dodgeable."
**Related:** hitbox and hurtbox, scrolling, twin-stick shooter, pattern design
**Plain:** Games where you pilot a ship and shoot waves of enemies while dodging their shots. Some fill the whole screen with bullets.
**Simple:** Like dodging a storm of hailstones while throwing snowballs back.

### racing game (kart racer, sim racing)
**Meaning:** Vehicle-racing genres ranging from arcade and kart racers with drifting, boosts and items, to sim racing that models tire physics, setups and real tracks with high fidelity for wheel-and-pedal play.
**Usage:** "Kart racers need the rubber-band AI; sim racers would riot if we used it."
**Related:** vehicle physics, rubber banding (dynamic difficulty adjustment), tire model, force feedback
**Plain:** Games about racing vehicles, from playful cartoon go-kart races to very realistic driving that copies how real cars behave.
**Simple:** Like the difference between bumper cars at a fair and a real racing-driver training simulator.

### puzzle game (match-3)
**Meaning:** A genre built around solving logic, spatial or pattern problems; match-3 is the mobile staple where players swap tiles to line up three or more of the same kind, triggering cascades and special pieces.
**Usage:** "Level 40 of the match-3 needs more boosters; the board seed makes it nearly unwinnable."
**Related:** casual games, level design, free-to-play (F2P), procedural generation
**Plain:** Games where the fun is solving problems with your head, such as lining up three matching gems to clear them.
**Simple:** Like a tidy-up game where lining up three of the same sweet makes them disappear.

### tower defense (TD)
**Meaning:** A strategy genre where players place and upgrade defensive towers along or around enemy paths to stop waves of attackers from reaching a goal, balancing resources, tower types and path layout.
**Usage:** "Let players block paths with towers; open maps make tower defense more about mazing."
**Related:** horde mode (survival mode, wave mode), real-time strategy (RTS), pathfinding, wave spawner
**Plain:** A strategy game where you build defenses along a road to stop waves of enemies from reaching your base.
**Simple:** Like placing sprinklers along a garden path to keep a stream of ants from reaching the picnic.

### city builder and colony sim
**Meaning:** Management genres about building and running settlements: city builders focus on zoning, infrastructure, services and economy, while colony sims simulate individual colonists with needs, moods and jobs, producing emergent stories.
**Usage:** "In the colony sim, every pawn has a mood bar, which is where our emergent drama comes from."
**Related:** management sim (tycoon), simulation, emergent gameplay, needs-based AI (utility AI)
**Plain:** Games where you plan and grow a town, or look after a small group of settlers and their daily needs and dramas.
**Simple:** Like being the mayor of a model town, or the caretaker of a busy little ant farm.

### auto battler (auto chess)
**Meaning:** A strategy genre where players draft, combine and position units between rounds, and the fights play out automatically, so skill lies in economy, team synergy and placement rather than real-time control.
**Usage:** "Auto battler rounds are thirty seconds; the real decisions happen in the shop phase."
**Related:** deckbuilder (roguelike deckbuilder), synergy, drafting, PvP (player versus player)
**Plain:** Strategy games where you pick and arrange your team before each round, then watch the battle happen without controlling it.
**Simple:** Like picking and arranging a sports team before the match, then watching from the stands.

### deckbuilder (roguelike deckbuilder)
**Meaning:** A genre where constructing a deck during play is the core loop: players start with weak cards and add, upgrade or remove cards between fights, often in randomized runs with permadeath.
**Usage:** "Card removal is the strongest reward in our deckbuilder; thin decks are getting too consistent."
**Related:** roguelike and roguelite (permadeath), collectible card game (CCG, TCG), run-based game, synergy
**Plain:** Games where you start with a few weak cards and build a stronger deck as you play through one adventure.
**Simple:** Like starting a cooking contest with basic ingredients and adding better ones after each round.

### collectible card game (CCG, TCG)
**Meaning:** Card games where players collect cards, from physical boosters or digital packs and crafting, and build constructed decks from their collection to play against others; TCG, trading card game, is the common name for physical versions.
**Usage:** "The new set warps the meta; every constructed deck is running the same two legendaries."
**Related:** deckbuilder (roguelike deckbuilder), loot box, meta (metagame), free-to-play (F2P)
**Plain:** Card games where players collect many different cards, then pick their favourites to build a deck and play against others.
**Simple:** Like collecting football stickers, then using your best ones to form a team for a match.

### hero shooter
**Meaning:** A team-based shooter where players choose from a roster of distinct characters, each with unique weapons, abilities and ultimates, so team composition, counters and role balance matter as much as aim.
**Usage:** "Every new hero in the shooter needs a counter, or the meta locks around them."
**Related:** FPS and TPS (first-person shooter, third-person shooter), team composition, MOBA (multiplayer online battle arena), game balance
**Plain:** Team shooting games where each player picks a character with special powers, so teamwork and the mix of characters matter.
**Simple:** Like a superhero team where everyone has a different power and they must combine them to win.

### looter shooter
**Meaning:** A shooter combined with RPG progression where enemies drop randomized weapons and gear with rarity tiers and stat rolls, so the long-term loop is hunting better loot and refining builds, often in co-op.
**Usage:** "Our looter shooter's legendary drop rate is too high; nobody feels excited by an orange anymore."
**Related:** loot table (drop table, drop rates), action RPG (ARPG), endgame (endgame content), co-op (couch co-op, online co-op)
**Plain:** Shooting games where defeated enemies drop random weapons and gear, and you keep playing to find better ones.
**Simple:** Like a lucky-dip prize machine where every win might give a slightly better toy.

### extraction shooter
**Meaning:** A shooter where players enter a dangerous map with gear they risk losing, gather loot while facing AI enemies and other players, and must reach an extraction point to keep it, making every raid a risk-versus-reward decision.
**Usage:** "In an extraction shooter, losing your kit is the tension; insurance can't make it painless."
**Related:** PvPvE (player versus player versus environment), looter shooter, risk and reward, permadeath
**Plain:** Shooting games where you go into a dangerous area to grab valuable items, but only keep them if you escape alive.
**Simple:** Like sneaking into a dragon's cave for gold: you only keep what you carry out the door.

### rhythm game
**Meaning:** A genre where players perform inputs in time with music, usually following charted notes on a highway or screen, scored on timing accuracy, which demands careful audio latency calibration and frame-accurate input handling.
**Usage:** "Add an audio offset calibration screen, Bluetooth headphones put the hits 150 milliseconds late."
**Related:** audio latency, input latency, beat mapping, music game
**Plain:** Games where you press buttons or move in time with the beat of a song, and score points for how accurate your timing is.
**Simple:** Like clapping along to a song and getting a gold star for every clap right on the beat.

### visual novel (dating sim)
**Meaning:** A narrative genre told mainly through text, character portraits and backgrounds, with branching choices that lead to different routes and endings; dating sims are a subgenre centered on relationships, often tracked with affection values.
**Usage:** "The visual novel has four routes, so every choice flag needs a test save."
**Related:** branching narrative, dialogue system, interactive fiction (text adventure), flags and variables
**Plain:** Story games that are mostly reading text with pictures of the characters, where your choices change how the story ends.
**Simple:** Like a picture storybook where you pick what the character says and the ending changes.

### point-and-click adventure
**Meaning:** An adventure genre where players click on the scene to move, examine, talk and use inventory items, progressing by solving puzzles that often combine objects and exploring dialogue trees.
**Usage:** "Add a hotspot highlight key, players are pixel-hunting for the rope in the point-and-click scene."
**Related:** inventory system, dialogue system, puzzle design, hotspot
**Plain:** Story games where you click around a scene to look at things, talk to people and use found objects to solve puzzles.
**Simple:** Like a detective solving a case by picking up clues and trying them on locked doors.

### cozy game (life sim, farming sim)
**Meaning:** A loosely defined category of relaxed, low-pressure games about everyday life, farming, decorating, crafting or friendships, favoring gentle loops, soft visuals and no failure states over challenge and combat.
**Usage:** "It's a cozy game: no fail states, and crops never die if you skip a day."
**Related:** core loop, sandbox game and creative mode, management sim (tycoon), player motivation
**Plain:** Calm, friendly games about things like farming, decorating or making friends, with no pressure and nothing scary.
**Simple:** Like tending a window-box garden: small daily tasks that feel calming rather than hard.

### endless runner (infinite runner)
**Meaning:** A genre, popular on mobile, where the character runs forward automatically through procedurally assembled obstacles, and the player only jumps, slides or changes lanes, aiming for a high score as the speed increases.
**Usage:** "Spawn the obstacle chunks from a weighted pool so the endless runner never repeats the same pattern."
**Related:** procedural generation, difficulty curve, hyper-casual games, high score
**Plain:** Phone games where your character keeps running on their own, and you just tap or swipe to dodge obstacles for as long as possible.
**Simple:** Like running on a treadmill that throws hurdles at you faster and faster until you trip.

### side-scroller and top-down view (2D perspectives)
**Meaning:** Two common camera layouts for 2D games: a side-scroller views the world from the side with gravity pulling down, as in platformers, while a top-down game views it from above, as in many action and twin-stick games.
**Usage:** "Top-down means no gravity on the character controller, so the slope code can go."
**Related:** platformer, 2D camera, twin-stick shooter, isometric view
**Plain:** Two ways to view a 2D game: from the side, so characters walk left and right and jump, or from above, like looking at a map.
**Simple:** Like watching ants through the side of a glass ant farm, or looking down on them from above.

### tactics RPG (SRPG, turn-based tactics)
**Meaning:** A genre combining turn-based combat on a grid with role-playing progression: players move individual units across a map, using terrain, positioning, classes and hit chances, and units level up between battles.
**Usage:** "In the tactics RPG, high ground gives plus twenty percent hit chance, so maps need varied elevation."
**Related:** turn-based combat, grid-based movement, JRPG and CRPG (Japanese RPG, computer RPG), permadeath
**Plain:** Strategy games where you move a squad of characters around a grid one turn at a time, and your characters grow stronger over the story.
**Simple:** Like chess where every piece has a name, gains new skills, and can be lost for good.

### survivors-like (bullet heaven, horde survivor)
**Meaning:** A genre named after Vampire Survivors where the character attacks automatically while the player only moves through ever-denser enemy hordes, picking level-up upgrades that combine into powerful builds over a timed run.
**Usage:** "In a survivors-like, the screen full of enemies is the reward; the build is what makes it fun."
**Related:** roguelike and roguelite (permadeath), horde mode (survival mode, wave mode), synergy, shoot 'em up (shmup, bullet hell)
**Plain:** Games where your character fights on their own and you just steer them through huge crowds of enemies, picking power-ups as you go.
**Simple:** Like walking through a crowd with a growing umbrella of fireworks that clears the way for you.

### VR locomotion and comfort (room-scale, teleport locomotion)
**Meaning:** Design conventions for virtual reality: room-scale play uses the player's real movement, while artificial locomotion such as teleporting, smooth movement and snap turning is tuned with comfort options to reduce motion sickness.
**Usage:** "Default to teleport and snap turning; smooth locomotion is opt-in for players with VR legs."
**Related:** virtual reality (VR), motion sickness, frame rate, hand tracking
**Plain:** How players move around in virtual reality games, either by really walking around their room or by jumping between spots, designed so they don't feel sick.
**Simple:** Like choosing between walking across a room or stepping onto a magic carpet that instantly takes you there.

### sandbox game and creative mode
**Meaning:** Sandbox games give players open-ended tools and systems with few imposed goals, and a creative mode removes limits such as resource costs, damage or enemies so players can build and experiment freely.
**Usage:** "Creative mode skips crafting costs, so builders use it to plan before rebuilding in survival."
**Related:** emergent gameplay, user-generated content (UGC), survival game (crafting survival), level editor
**Plain:** Games or game modes where you set your own goals and build freely, sometimes with unlimited materials and no danger.
**Simple:** Like being handed a bucket of building bricks with no instructions and no limit on pieces.

### capture the flag mode (CTF game mode)
**Meaning:** A multiplayer mode where teams try to take the enemy's flag from its base and bring it back to their own while protecting their flag, mixing attack, defense and escort roles; distinct from security CTF contests.
**Usage:** "In capture the flag mode, the carrier can't use the jetpack, or flag runs end in seconds."
**Related:** multiplayer game modes (deathmatch, team deathmatch, domination, king of the hill), map design, spawn points, team composition
**Plain:** A team game mode where each side tries to steal the other team's flag and bring it home, while guarding their own.
**Simple:** Like the playground game: sneak into the other half of the field, grab their flag and run back.

### sports game
**Meaning:** A genre simulating real or fictional sports, from licensed annual simulations with real teams and players to arcade-style versions, often including career, club management and online card-collecting team modes.
**Usage:** "Each yearly sports game needs updated rosters and ratings before the season starts."
**Related:** simulation, live service, licensing, management sim (tycoon)
**Plain:** Games that copy real sports like football or basketball, letting you play matches or run a team.
**Simple:** Like playing a full football match on your sofa, with the real teams and stadiums.

### management sim (tycoon)
**Meaning:** A simulation genre where players run a business, organization or facility, such as a theme park, hospital or company, balancing money, staff, customers and expansion through menus, charts and indirect control.
**Usage:** "Tycoon players love graphs; give them a profit breakdown per ride."
**Related:** city builder and colony sim, simulation, economy design, data-driven design (table / asset-driven tuning)
**Plain:** Games where you run a business or place, like a theme park or hospital, and make decisions to keep it busy and profitable.
**Simple:** Like running a lemonade stand, deciding prices, staff and where to set up to earn the most.

### grand strategy
**Meaning:** A strategy genre where players control an entire nation or empire across decades or centuries, managing diplomacy, economy, warfare and internal politics on a large map, usually in pausable real time.
**Usage:** "Grand strategy players will pause every few seconds, so the UI must work while the clock is stopped."
**Related:** 4X (explore, expand, exploit, exterminate), real-time strategy (RTS), simulation, emergent gameplay
**Plain:** Strategy games where you lead a whole country over many years, handling wars, trade and politics on a world map.
**Simple:** Like playing a board game of world history where you are the ruler of one kingdom.

### walking simulator (narrative exploration game)
**Meaning:** A narrative genre focused on exploring an environment and uncovering a story through objects, notes, voice-over and atmosphere, with little or no combat, puzzles or failure; the name began as a dismissive label but is now used neutrally.
**Usage:** "It's a walking sim, so pacing comes from where we place the audio logs, not from enemies."
**Related:** environmental storytelling, interactive fiction (text adventure), level design, cozy game (life sim, farming sim)
**Plain:** Story games where you mostly walk around and look at things to piece together what happened, without fighting or losing.
**Simple:** Like wandering through an empty house and working out the family's story from letters and photos.

### tactical shooter
**Meaning:** A slower, lethal shooter where a few hits kill, players usually have one life per round, and success depends on teamwork, information, positioning and utility rather than fast reflexes alone.
**Usage:** "In a tactical shooter, footstep audio is gameplay; you hear the push before you see it."
**Related:** FPS and TPS (first-person shooter, third-person shooter), round-based game, hero shooter, team composition
**Plain:** Careful shooting games where you die quickly, so teams must plan, communicate and move cautiously rather than rush.
**Simple:** Like a game of hide-and-seek where one tag means you're out until the next round.

### arena shooter
**Meaning:** A fast-paced shooter genre with high movement speed, techniques such as strafe and rocket jumping, maps built around controlling weapon, armor and health pickups, and everyone starting equal without loadouts.
**Usage:** "It's an arena shooter, so map control means timing the mega health every thirty seconds."
**Related:** FPS and TPS (first-person shooter, third-person shooter), multiplayer game modes (deathmatch, team deathmatch, domination, king of the hill), movement tech, item timing
**Plain:** Very fast shooting games on small maps, where everyone starts equal and grabs weapons and health lying around the arena.
**Simple:** Like a fast game of dodgeball where the balls are scattered and you race to pick them up.

### interactive fiction (text adventure, IF)
**Meaning:** A narrative game form presented mostly in text, where players type commands to a parser or choose links or options to explore, solve puzzles and steer the story; built with tools such as Inform, Twine or ink.
**Usage:** "Prototype the branching in Twine as interactive fiction before building the 3D scenes."
**Related:** branching narrative, visual novel (dating sim), parser, dialogue system
**Plain:** Games told in written text, where you type what to do or pick choices to explore and change the story.
**Simple:** Like a choose-your-own-adventure book that replies when you write what you want to do.

### party game
**Meaning:** A multiplayer genre for groups playing together, usually locally, built from short, easy-to-learn minigames or rounds with simple controls and luck elements so mixed skill levels can compete and have fun.
**Usage:** "Party game rule: every minigame must be learnable in ten seconds without a tutorial."
**Related:** co-op (couch co-op, online co-op), minigame, local multiplayer, rubber banding (dynamic difficulty adjustment)
**Plain:** Games for groups of friends or family to play together in the same room, with quick and simple mini-challenges.
**Simple:** Like a box of quick games pulled out at a birthday party, easy enough for grandma and the kids.

### flight simulator (flight sim)
**Meaning:** A simulation genre that models aircraft flight with realistic aerodynamics, instruments, systems and procedures, often with real-world scenery, weather and air traffic, used for both entertainment and pilot training.
**Usage:** "Flight sim players fly the real checklist, so the fuel pump switch has to actually do something."
**Related:** simulation, physics simulation, procedural terrain, peripheral support
**Plain:** Programs that let you fly a plane realistically on a computer, with real controls, weather and scenery.
**Simple:** Like a pilot training cockpit you can sit in at home.

### twin-stick shooter
**Meaning:** A shooter played with two analog sticks, one moving the character and the other aiming and firing independently in any direction, typically from a top-down view against swarms of enemies.
**Usage:** "Twin-stick aim needs a separate dead zone, otherwise players fire in random directions when resting the thumb."
**Related:** shoot 'em up (shmup, bullet hell), input dead zone (stick dead zone), side-scroller and top-down view (2D perspectives), aim assist (reticle friction, aim magnetism)
**Plain:** Shooting games where one thumb stick moves your character and the other points where you shoot, usually seen from above.
**Simple:** Like walking one way while pointing a water hose another way, all at the same time.

### dungeon crawler
**Meaning:** A genre about exploring dungeon-like levels, fighting monsters, avoiding traps and collecting loot, ranging from first-person grid-based crawlers to roguelikes and action RPGs.
**Usage:** "It's a classic grid dungeon crawler: four-way movement, party in a block, map you draw yourself."
**Related:** roguelike and roguelite (permadeath), action RPG (ARPG), procedural generation, loot table (drop table, drop rates)
**Plain:** Games where you explore underground mazes room by room, fighting monsters and gathering treasure.
**Simple:** Like exploring a dark cave with a torch, finding treasure chests and avoiding bats.

### social deduction game
**Meaning:** A multiplayer genre where some players secretly hold hidden roles, such as impostors or traitors, and the rest must find them through discussion, observation and voting, so communication and deception are the core mechanics.
**Usage:** "Social deduction needs a meeting phase; without discussion, the impostor just hunts."
**Related:** asymmetric gameplay (asymmetric multiplayer), hidden information, party game, voice chat
**Plain:** Group games where a few players are secretly traitors, and everyone else must talk it out and vote to find them.
**Simple:** Like a dinner-party murder mystery where one guest is secretly the culprit.

### stealth game
**Meaning:** A genre in which avoiding detection matters more than winning fights, built on patrol routes, light, noise, hiding places and tense escapes. Clear enemy senses and fair feedback are essential, or getting caught feels random.
**Usage:** "It's a stealth game, so show the guard's vision cone before the first mission punishes anyone."
**Related:** stealth system, vision cone, alert level escalation, immersive sim
**Plain:** A type of game in which you sneak past enemies instead of fighting them head on.
**Simple:** Like creeping to the fridge at night without waking anyone or stepping on the creaky floorboard.

### creature collector (monster taming, monster collector)
**Meaning:** A genre in which players catch, train and combine creatures, usually for team battles. Depth comes from creature types, evolution, breeding and the pull of completing the collection.
**Usage:** "A creature collector needs at least a hundred creatures, so plan the art budget first."
**Related:** collection design, RPG, elemental damage and weaknesses, summons
**Plain:** A type of game about finding creatures, collecting them and training them to compete.
**Simple:** Like trading cards that grow, learn tricks and come along on your walk.

### Sokoban (box-pushing puzzle)
**Meaning:** A grid puzzle style in which the player pushes boxes onto target spots and cannot pull them, so careless moves can make a level unsolvable. It gave its name to a whole family of block-pushing puzzles.
**Usage:** "It's a Sokoban at heart, so add unlimited undo before you design more levels."
**Related:** puzzle game, softlock and hardlock, grid and hex movement, environmental puzzle
**Plain:** A puzzle where you push boxes into the right places, but can never pull them back.
**Simple:** Like moving a fridge down a narrow hallway: push it into the corner and it stays there.

### falling block puzzle (tile-matching stacker)
**Meaning:** A puzzle genre in which pieces drop from the top and must be arranged to clear lines or groups before the stack reaches the ceiling. Rising speed turns simple placement into pressure.
**Usage:** "For the falling block puzzle, use a seven-piece shuffle bag so nobody waits forever for the long bar."
**Related:** puzzle game, shuffle bag, arcade game, difficulty curve
**Plain:** A puzzle in which shapes keep falling and you fit them together before the screen fills up.
**Simple:** Like loading a dishwasher while someone keeps handing you plates faster and faster.

### hidden object game (HOG)
**Meaning:** A casual genre in which players find listed items in crowded, detailed scenes, often linked by a mystery story and light puzzles. Hint timers and penalties for random clicking shape the difficulty.
**Usage:** "The hidden object scenes are too dark on phones; raise the contrast around the key items."
**Related:** puzzle game, point-and-click adventure, hint system, visual noise
**Plain:** A game in which you search a busy picture for a list of things.
**Simple:** Like hunting for your keys in the messiest drawer of the house, but on purpose.

### god game
**Meaning:** A strategy genre in which the player shapes a world or guides a population from above with great powers, but usually controls people only indirectly. Much of the fun comes from watching how the inhabitants react.
**Usage:** "In a god game you don't order villagers around; you flood the valley and see what they do."
**Related:** city builder and colony sim, emergence, simulation, RTS and 4X
**Plain:** A game in which you play an all-powerful being who shapes a world and influences its people.
**Simple:** Like looking after an ant farm: you change the sand and the food, and the ants decide the rest.

### arcade game (arcade-style)
**Meaning:** A game built for short, immediately understandable sessions with simple controls, rising difficulty and scores, as on coin-operated machines. Arcade-style also describes handling that favours fun over realism, for example in racing.
**Usage:** "Keep it arcade: one button, instant restart and a high score on the first screen."
**Related:** score and high score, lives and continues, racing game, attract mode
**Plain:** A quick, simple game in the style of the old coin machines: easy to start, hard to master.
**Simple:** Like a carnival ring toss: you get it in seconds and want one more try right away.

### boomer shooter (retro FPS)
**Meaning:** A modern first-person shooter in the style of 1990s classics, with very fast movement, mazelike levels, secrets, large arsenals and crowds of enemies, and usually no reloading or regenerating health.
**Usage:** "It's a boomer shooter, so drop the sprint button and make the default speed ridiculous."
**Related:** FPS and TPS, arena shooter, PS1-style rendering, bunny hopping and strafe jumping
**Plain:** A new shooting game made to feel like those of the 1990s: fast, loud and full of secrets.
**Simple:** Like a new band that plays old-school rock on purpose, with the amps turned all the way up.

### rail shooter (on-rails shooter, light gun game)
**Meaning:** A shooter in which movement follows a fixed path and the player mainly aims and fires. Because the camera is scripted, designers control every encounter exactly; the format suits light gun machines and VR.
**Usage:** "Make the mine cart level a rail shooter so the team can script every ambush."
**Related:** rail camera, set piece, VR locomotion and comfort, arcade game
**Plain:** A shooting game that moves you along a set route while you only do the aiming.
**Simple:** Like a ghost train where you sit in the car and squirt water at the skeletons.

### real-time tactics (RTT)
**Meaning:** A strategy genre about commanding a limited set of units in real-time battles, without the base building and resource gathering of real-time strategy. Positioning, unit abilities and avoiding losses matter most.
**Usage:** "No bases, twelve soldiers, every loss permanent: that's real-time tactics, not an RTS."
**Related:** RTS and 4X, tactics RPG, formation movement, stealth game
**Plain:** A game about leading a small force in live battles, without building towns or armies first.
**Simple:** Like coaching a football team during the match, with no transfers and no stadium to run.

### programming game (automation puzzle game)
**Meaning:** A genre in which players solve tasks by writing code or building logical machines, then watch the solution run. Results are often compared by speed, size or cost, so an ugly working solution invites another attempt.
**Usage:** "Show a histogram of cycle counts after each level; that's what keeps people in a programming game."
**Related:** automation and production chains, puzzle game, visual scripting, sandbox design
**Plain:** A game in which you win by giving a machine the right instructions.
**Simple:** Like writing directions for a robot to make a sandwich and laughing when it butters the plate.

### educational game (serious game, edutainment)
**Meaning:** A game whose main goal is teaching or training rather than pure entertainment; serious game is the wider term, including medical, safety and military training. It works best when the learning is part of the mechanics, not a quiz between levels.
**Usage:** "In a good educational game the maths is the weapon, not the toll gate before the fun."
**Related:** teach by doing, core loop, simulation
**Plain:** A game made to teach or train something. The best ones hide the learning inside the play.
**Simple:** Like learning fractions by sharing a pizza instead of filling in a worksheet.

### vehicular combat (car combat)
**Meaning:** A genre in which vehicles fight each other with mounted weapons, ramming and pickups in arenas or on tracks. It has to balance driving feel against the need to aim while moving at speed.
**Usage:** "In vehicular combat, auto-aim sideways a little, because nobody can steer and aim perfectly."
**Related:** vehicle physics, racing game, aim assist, combat arena
**Plain:** A game in which cars or other vehicles battle each other with weapons.
**Simple:** Like bumper cars in which somebody bolted a paintball gun onto the bonnet.

### precision platformer
**Meaning:** A platformer built around exact jumps, short deadly rooms and instant retries, so failure costs seconds. It lives on tight controls, consistent rules and generous hidden help such as coyote time.
**Usage:** "For a precision platformer the restart has to be instant; two seconds of black screen kills it."
**Related:** platformer, coyote time, wall jump and wall slide, checkpoint
**Plain:** A jumping game with very hard, very short challenges that you retry again and again.
**Simple:** Like threading a needle fifty times, with a fresh thread already in your hand after every miss.

### masocore and kaizo (rage game)
**Meaning:** Styles of extremely hard games that deliberately trick or punish players, with hidden traps and near-impossible jumps, usually with fast retries. Kaizo comes from brutally modified platformer levels made by fans.
**Usage:** "One invisible block is a joke, ten are kaizo; know which audience you're building for."
**Related:** precision platformer, ROM hack, difficulty curve, rage quit
**Plain:** Games that are unfair on purpose, made for players who enjoy extreme challenges and nasty surprises.
**Simple:** Like a chair that a friend pulls away each time you sit, until spotting the trick becomes the game.

### open-world survival craft (OWSC)
**Meaning:** A market label for games that combine an open world, survival needs, gathering, crafting and base building, often in co-op. The mix sells well but demands a lot of content, server work and long-term balancing.
**Usage:** "Every publisher wants an open-world survival craft right now, but our team is six people."
**Related:** survival game, base building, crafting system, open world
**Plain:** A type of game in which you explore a big world, gather materials, build a home and stay alive, often with friends.
**Simple:** Like camping with no shop nearby: first a fire, then a hut, and a year later a castle.

### friendslop (chaotic co-op game)
**Meaning:** A half-joking player label for cheap, simple co-op games whose appeal is the funny chaos of playing with friends, often with proximity voice chat. Polish matters less than moments people want to clip and share.
**Usage:** "It's friendslop in the best sense: four players, one heavy sofa, proximity chat."
**Related:** co-op, proximity voice chat, party game, emergent narrative
**Plain:** A joking name for cheap, silly games that are fun mainly because you play them with friends.
**Simple:** Like a wobbly pedal boat: a poor vehicle, but hilarious with four friends on board.

### minigame (mini-game)
**Meaning:** A small self-contained game inside a larger one, such as lockpicking, fishing or card playing, with its own rules and controls. It varies the pace, but becomes a chore if it is forced too often.
**Usage:** "Let players skip the lockpicking minigame once their skill is high enough."
**Related:** pacing, quick time event, core loop, party game
**Plain:** A little game inside a bigger game, such as fishing or picking a lock.
**Simple:** Like the crossword in a newspaper: a small break that isn't why you bought the paper.

### action-adventure game
**Meaning:** A broad genre that mixes real-time action with exploration, puzzles and a story, where the player gains items or abilities that open new areas. The balance varies widely, which makes the label useful on a store page but vague as a design guide.
**Usage:** "Calling it action-adventure says little, the pitch needs to show how much is combat and how much is puzzles."
**Related:** action RPG (ARPG), metroidvania, immersive sim (immersive simulation)
**Plain:** A game where you explore a world, fight enemies and solve puzzles while following a story.
**Simple:** Like a treasure hunt film that you steer yourself: some chasing, some fighting, some working out how to open the door.

### casual game
**Meaning:** A game that is quick to learn, forgiving and playable in short breaks, aimed at a wide audience including people who don't see themselves as gamers. It asks for clear onboarding, simple controls and little punishment for stopping at any moment.
**Usage:** "It's a casual game, so if the tutorial needs more than two screens of text we've failed."
**Related:** hyper-casual game, hybrid-casual game, puzzle game (match-3)
**Plain:** An easy, relaxed game you can pick up for a few minutes without learning much.
**Simple:** A quick card game at the kitchen table that anyone can join after one round of watching.

### hybrid-casual game
**Meaning:** A mobile design that keeps the instantly understandable core of a hyper-casual game but adds longer progression, such as upgrades and collections, and earns from both ads and in-app purchases. The aim is to keep players for much longer.
**Usage:** "Our runner prototype has great installs but no retention, let's push it hybrid-casual with a base to upgrade."
**Related:** hyper-casual game, casual game, monetization
**Plain:** A very simple phone game with more to work toward, paid for by both ads and optional purchases.
**Simple:** A lemonade stand that starts with one jug, then lets you buy a bigger table and new flavors to keep it interesting.

### core and mid-core games
**Meaning:** Audience labels for games that ask more of players than casual ones. Core games expect long sessions, skill and deep systems, while mid-core games keep much of that depth but fit shorter sessions and gentler learning, especially on mobile.
**Usage:** "We're aiming mid-core: real team building, but a match has to finish in five minutes."
**Related:** casual game, target audience, player motivation
**Plain:** Core games are for people who play seriously and often. Mid-core games sit between those and simple pick-up games.
**Simple:** A weekly sports club with matches is core, a lunch break pickup game with real rules is closer to mid-core.

### mobile game
**Meaning:** A game made for phones and tablets, designed around touch input, short interruptible sessions, a wide range of hardware, limited battery and app store distribution. It must survive calls and app switching and stay readable on a small screen.
**Usage:** "It's a mobile game, so autosave after every move because people close it without warning."
**Related:** hyper-casual game, casual game, monetization
**Plain:** A game you play on your phone or tablet, usually by tapping and swiping, often for a few minutes at a time.
**Simple:** A pocket travel chess set: made to be small, quick to set down and easy to pick up again.

### single-player game
**Meaning:** A game played by one person, with opponents and companions controlled by the computer. It can pause, save freely and script its pacing tightly, and it doesn't need matchmaking or a living player base to stay playable.
**Usage:** "Since it's single-player only, we can pause during menus and skip all the netcode."
**Related:** co-op (couch co-op, online co-op), AI navigation, PvP, PvE and PvPvE (player versus player, player versus environment)
**Plain:** A game you play on your own, without other people.
**Simple:** Solitaire with cards: nobody else has to show up, and you can leave it and come back whenever you like.

### MUD (multi-user dungeon)
**Meaning:** A text-based multiplayer world, first built in the late 1970s, where players connect to a server and type commands to explore, fight and chat. MUDs established ideas such as persistent shared worlds, classes and levels that later graphical MMOs adopted.
**Usage:** "Building a small MUD is a nice way to learn server state without touching any graphics."
**Related:** MMO (massively multiplayer online game, MMORPG), interactive fiction (text adventure, IF), RPG (role-playing game)
**Plain:** An online adventure made only of text, where many people explore the same world by typing what they want to do.
**Simple:** A group storytelling game over written notes: you write "open the gate" and everyone in the room reads what happens.

### action roguelike
**Meaning:** A game that combines real-time combat with roguelike structure: procedurally varied runs, random upgrades and a fresh start after death. Many add permanent unlocks between runs, which purists would call roguelite.
**Usage:** "For the action roguelike, every run needs a build choice within the first two minutes."
**Related:** roguelike and roguelite (permadeath), traditional roguelike (grid-based roguelike), procedural generation
**Plain:** A fast fighting game where every attempt is laid out differently and dying sends you back to the start.
**Simple:** An obstacle course that is rearranged every time, and one fall means starting over with new gear.

### traditional roguelike (grid-based roguelike)
**Meaning:** A dungeon crawler in the style of the 1980 game Rogue: random levels on a grid, turn-based movement where enemies act when you do, permanent death and items whose effects you discover by using them.
**Usage:** "It's a traditional roguelike, so nothing moves until the player takes a step."
**Related:** action roguelike, roguelike and roguelite (permadeath), dungeon crawler
**Plain:** A turn-by-turn dungeon game on a square grid that is new every time, where dying ends your character for good.
**Simple:** A board game where the map is shuffled each time and the monsters only move after you have moved.

### card battler
**Meaning:** A game where fights are decided by playing cards that attack, defend or summon units, often limited by an energy or mana cost each turn. The cards may come from a prebuilt collection or be gathered during a run.
**Usage:** "Keep the card battler's hand at five, six doesn't fit on a phone screen."
**Related:** collectible card game (CCG, TCG), deckbuilder (roguelike deckbuilder), auto battler (auto chess)
**Plain:** A game where you fight by choosing cards, and each card does something like hit, block or call a helper.
**Simple:** A playground card game where the dragon card beats the knight card, and you choose which one to lay down.

### digital board game (board game adaptation)
**Meaning:** A software version of a tabletop game, or a new game built like one. The program enforces the rules, handles setup and scoring, and often adds computer opponents and online or asynchronous play, which makes hidden information and turn timing important.
**Usage:** "In the board game adaptation the server has to hold everyone's hand of cards, never send them to other clients."
**Related:** turn-based vs real-time (game time model), collectible card game (CCG, TCG), party game
**Plain:** A board game played on a screen, where the computer sets it up and makes sure everyone follows the rules.
**Simple:** Playing your favorite family board game on a tablet, with no lost pieces and nobody miscounting their points.

### turn-based strategy (TBS)
**Meaning:** A strategy genre where players command armies, cities or nations in alternating turns, with time to think before acting. Core concerns are resources, positioning and long-term planning, plus keeping computer turns and multiplayer waiting short.
**Usage:** "Late game AI turns take forty seconds, no TBS player will sit through that."
**Related:** RTS and 4X (real-time strategy, explore expand exploit exterminate), grand strategy, tactics RPG (SRPG, turn-based tactics)
**Plain:** A planning game where players take turns moving armies or building their country, with no clock rushing them.
**Simple:** Like chess on a much bigger scale: you think, make your moves, then wait for the other side.

### wargame
**Meaning:** A game that simulates military conflict in detail, covering unit types, terrain, supply, morale and command limits. It favors plausible behavior over quick balance and often recreates historical battles on hex or map-based boards.
**Usage:** "Wargame players will notice if tanks can refuel behind enemy lines, model the supply routes."
**Related:** grand strategy, turn-based strategy (TBS), cube coordinates (axial hex coordinates)
**Plain:** A serious strategy game about battles, where things like supplies, weather and ground matter as much as the soldiers.
**Simple:** Moving model soldiers around a table map, where troops that run out of food can no longer fight well.

### battle simulator (physics battle sandbox)
**Meaning:** A game where the player places units, often within a budget, then watches them fight on their own with little or no direct control. The appeal is in experimenting with matchups and enjoying the physics chaos.
**Usage:** "In the battle simulator, lock placement once the fight starts, watching is the whole point."
**Related:** auto battler (auto chess), physics game (ragdoll game), sandbox game and creative mode
**Plain:** You line up two armies, press start and watch what happens without steering anyone.
**Simple:** Setting up two rows of dominoes in clever shapes, then pushing the first one and watching which side falls.

### factory game (automation game)
**Meaning:** A game about building machines, conveyors and logistics that turn raw resources into ever more complex goods. Players hunt for bottlenecks and redesign layouts, and developers must simulate thousands of moving items cheaply.
**Usage:** "For the factory game we can't have one object per item on the belt, simulate belts as segments."
**Related:** programming game (automation puzzle game), management sim (tycoon), survival game (crafting survival)
**Plain:** A game where you build machines that make things on their own, then keep improving them so they make more.
**Simple:** Setting up a marble run that sorts marbles by itself, then adding ramps so more get through each minute.

### survival city builder
**Meaning:** A city builder where keeping the settlement alive is the main challenge. Players manage food, fuel, shelter and workers against winter, disease or disasters, and poor planning can cause a chain of failures that ends the game.
**Usage:** "The survival city builder needs a warning before winter, not a surprise wipe at year two."
**Related:** city builder and colony sim, survival game (crafting survival), management sim (tycoon)
**Plain:** You build a town and have to keep its people warm, fed and healthy while conditions work against you.
**Simple:** Running a campsite where you must gather enough firewood before the cold night, or everyone freezes.

### restaurant game (time management game)
**Meaning:** A game where the player handles orders, preparation and customers against timers, with pressure rising as more arrive. The fun comes from planning an efficient order of actions, often with upgrades between shifts or chaotic co-op.
**Usage:** "Customer patience drains too fast on level three, the time management curve needs a gentler step."
**Related:** party game, co-op (couch co-op, online co-op), management sim (tycoon)
**Plain:** A game where you serve people as fast as you can before they get tired of waiting.
**Simple:** Making breakfast for five hungry relatives at once, each wanting something different, while the toast is about to burn.

### job simulator (occupational simulation)
**Meaning:** A game that recreates the tasks of a job, such as cleaning, repairing or running a shop, either for relaxed satisfaction or for comedy and realism. Clear tools and visible progress on each task carry most of the appeal.
**Usage:** "In a job simulator the dirt has to come off exactly where the spray hits, that's the entire game."
**Related:** management sim (tycoon), cozy game (life sim, farming sim), vehicle simulator (truck and train simulation)
**Plain:** A game where you play at doing a job, like washing cars or fixing computers, for fun.
**Simple:** A child playing shop with toy money and a pretend cash register, enjoying the tasks that adults get paid for.

### space sim (space simulator)
**Meaning:** A game about piloting spacecraft, with flying, trading, mining or combat across large regions. Developers choose between realistic momentum and plane-like handling, and often need special techniques because distances break ordinary coordinate precision.
**Usage:** "Our space sim jitters far from the start, we need to shift the origin as the ship travels."
**Related:** flight simulator (flight sim), large coordinate jitter (floating-point precision loss), sandbox game and creative mode
**Plain:** A game where you fly a spaceship, visit distant places and trade or fight along the way.
**Simple:** Playing truck driver, but your truck is a spaceship and the towns you deliver to are planets.

### vehicle simulator (truck and train simulation)
**Meaning:** A game that recreates operating a vehicle such as a truck, train or bus with its controls, handling and rules: signals, timetables, speed limits and fuel. Players value accuracy and long calm drives, often with steering wheel hardware.
**Usage:** "The train sim crowd wants correct signal behavior more than prettier trees."
**Related:** flight simulator (flight sim), job simulator (occupational simulation), racing game (kart racer, sim racing)
**Plain:** A game that lets you drive a big vehicle the realistic way, following the same rules a real driver would.
**Simple:** A learner's practice drive on your screen, with red signals to wait at and a delivery to get there on time.

### extreme sports game (trick game)
**Meaning:** A game built around skateboarding, snowboarding or bike stunts, where players chain tricks into combos for points. Score multipliers reward longer chains while a bad landing loses them, creating a constant choice between risk and safety.
**Usage:** "In the trick game, let a manual keep the combo alive or players can't link two ramps."
**Related:** sports game, racing game (kart racer, sim racing), number go up (visible growth)
**Plain:** A stunt game where you pile up points by doing tricks one after another without crashing.
**Simple:** Keeping a balloon off the ground with fancier taps each time, where one miss throws away the whole streak.

### platform fighter
**Meaning:** A fighting game on stages with platforms where the goal is to knock opponents out of bounds, usually with knockback that grows as damage builds up. Movement and recovering back onto the stage matter as much as attacks.
**Usage:** "In a platform fighter, every character needs a recovery move or one hit off the ledge ends the match."
**Related:** fighting game (versus fighter), knockback, arena fighter (3D arena fighting)
**Plain:** A fighting game where you win by knocking others off the stage instead of draining a health bar.
**Simple:** A pillow fight on a raft: the more tired someone gets, the easier it is to shove them into the water.

### arena fighter (3D arena fighting)
**Meaning:** A fighting game set in open 3D arenas where players move freely around each other, with a camera behind or between them. It leans on dashes, ranged attacks and spectacle, and camera and lock-on quality strongly affect how it plays.
**Usage:** "The arena fighter's camera loses the opponent behind pillars, fade them out."
**Related:** fighting game (versus fighter), platform fighter, lock-on targeting (target lock, Z-targeting)
**Plain:** A fighting game where fighters can run anywhere in a wide space, not only left and right.
**Simple:** A game of tag in an open yard, compared with one played along a narrow hallway.

### run and gun
**Meaning:** A 2D action style where the character runs and jumps through levels while shooting almost nonstop at waves of enemies. Levels are built from memorable enemy placements and bosses, and a single hit is often deadly.
**Usage:** "It's run and gun, so let players aim in eight directions without stopping."
**Related:** shoot 'em up (shmup, bullet hell), platformer (platform game), arcade game (arcade-style)
**Plain:** A side-view game where you keep moving and firing at everything that comes at you.
**Simple:** Running through a sprinkler field with a water pistol, squirting targets as they pop up without ever pausing.

### cinematic platformer
**Meaning:** A side-view genre with lifelike, deliberate movement, where jumps and turns have weight and commitment. Players solve environmental puzzles and survive sudden traps, usually with little on-screen interface and frequent checkpoints.
**Usage:** "This is a cinematic platformer, the run-up before a long jump is intentional, don't make it snappy."
**Related:** puzzle platformer, precision platformer, animation-driven vs code-driven movement
**Plain:** A side-view adventure where the character moves like a real person and one careless step can be deadly.
**Simple:** Crossing a stream on stones in heavy boots: you plan each step because you can't change direction in midair.

### collectathon (3D platformer)
**Meaning:** A 3D platformer where progress comes from gathering large numbers of items such as stars, notes or gems spread across open levels. Good ones use collectibles to guide exploration and track them clearly, while filler pickups feel like chores.
**Usage:** "Put a trail of notes toward the tower, a collectathon should pull you with pickups, not arrows."
**Related:** platformer (platform game), open-zone design (semi-open world), magnetism for pickups (item vacuum)
**Plain:** A jumping and exploring game where you hunt for lots of hidden items to unlock new places.
**Simple:** An egg hunt in a big garden, where finding enough eggs opens the gate to the next garden.

### puzzle platformer
**Meaning:** A platformer where the challenge is working out how to get through, using switches, blocks, cloning, time or gravity tricks, more than fast reflexes. Rooms usually introduce one idea, then combine it with others.
**Usage:** "In a puzzle platformer the jump itself should be easy once you've figured out the solution."
**Related:** platformer (platform game), puzzle game (match-3), Sokoban (box-pushing puzzle)
**Plain:** A game of running and jumping where you have to think about how to reach the exit.
**Simple:** The cat is on a high shelf and you must decide which boxes to stack, in what order, to reach it.

### physics game (ragdoll game)
**Meaning:** A game where the fun comes from simulated bodies, joints and objects behaving in unpredictable ways, often with deliberately awkward controls. Developers tune for funny but stable results and guard against exploding or tunneling simulations.
**Usage:** "The ragdoll is hilarious until an arm goes through the wall, turn up the solver iterations."
**Related:** active ragdoll (physical animation), friendslop (chaotic co-op game), physics toy (fiddle factor)
**Plain:** A game where things wobble, fall and collide like in real life, and the chaos is what makes it funny.
**Simple:** Trying to carry a floppy puppet through a doorway by pulling its strings.

### bubble shooter
**Meaning:** A puzzle game where the player fires colored balls from the bottom into a cluster, removing groups of three or more of one color and dropping anything left hanging. Wall bounces and the preview of the next ball add planning.
**Usage:** "Show the bounce line in the bubble shooter, but cut it short on hard levels."
**Related:** puzzle game (match-3), reflection vector (bounce direction), casual game
**Plain:** You shoot colored balls upward and pop them by getting matching colors together.
**Simple:** Tossing red marbles at a bunch hanging from the ceiling, where three reds touching fall off and take their neighbors.

### merge game
**Meaning:** A game where the player combines two or more identical items into a better one, climbing long upgrade chains on a limited board. Space management and unlocking the next item drive play, often with a light story or decorating layer.
**Usage:** "The merge board fills up too fast, give players a bin or they'll just quit."
**Related:** idle game (incremental game, clicker), hybrid-casual game, puzzle game (match-3)
**Plain:** You join matching things to make a better thing, again and again.
**Simple:** Two small seeds make a sprout, two sprouts make a bush, and your garden only has so many pots.

### word game
**Meaning:** A game where players form, guess or connect words from letters or clues. Quality depends on a carefully filtered word list, fair difficulty and per-language content, so localizing it often means redesigning puzzles rather than translating them.
**Usage:** "We can't just translate the word game, German needs its own dictionary and letter values."
**Related:** logic puzzle game (nonogram, sudoku), trivia game (quiz game), plural rules (grammar in variables)
**Plain:** A game about finding or guessing words.
**Simple:** Making as many words as you can from the letters on a cereal box.

### trivia game (quiz game)
**Meaning:** A game where players answer knowledge questions, often against a timer or each other. Most of the work is a large, fact-checked question pool with difficulty ratings, and preventing repeats and quick lookup cheating in online play.
**Usage:** "The quiz game repeats questions by the third round, track what each player has already seen."
**Related:** party game, word game, educational game (serious game, edutainment)
**Plain:** A quiz you play as a game, scoring points for right answers.
**Simple:** A pub quiz night, with your phone keeping the score and asking the questions.

### logic puzzle game (nonogram, sudoku)
**Meaning:** A game of grid or rule puzzles solved by pure deduction from given clues, without guessing. A generator needs a solver to confirm that each puzzle has exactly one solution and to rate how hard the required reasoning is.
**Usage:** "Run every generated nonogram through the solver and drop the ones with two solutions."
**Related:** puzzle game (match-3), word game, procedural generation
**Plain:** A brain teaser where the clues are enough to work out the one right answer step by step.
**Simple:** Working out who sits where at dinner from hints like "the aunt is not next to the window".

### escape room game
**Meaning:** A puzzle game about getting out of a locked room or space by searching objects, combining items, reading clues and opening locks. Readable clues, feedback on interaction and a hint system keep players from getting stuck for too long.
**Usage:** "Add a hint after five minutes without progress, half the testers missed the key under the rug."
**Related:** point-and-click adventure, hidden object game (HOG), stuck spot (stuck point)
**Plain:** You are shut in a room and have to solve puzzles to find your way out.
**Simple:** The diary needs a code, the code is on the back of a painting, and the diary says where the key is.

### detective game (deduction game)
**Meaning:** A game where the player investigates a case by examining scenes, questioning characters and connecting evidence into conclusions. The hard design problem is letting players prove they worked it out, without guessing from a short list of options.
**Usage:** "Make them fill in the culprit, weapon and motive together, so they can't brute force the accusation."
**Related:** point-and-click adventure, visual novel (dating sim), social deduction game
**Plain:** A game where you play the investigator, collecting clues and deciding what really happened.
**Simple:** Muddy paw prints, an open pantry and a guilty-looking dog: you put them together to name who ate the cake.

### FMV game (full-motion video game)
**Meaning:** A game built around filmed video with real actors, where player choices or searches decide which clip plays next. Costs sit in scripting, shooting and editing branches, and a scene can't be cheaply changed after filming.
**Usage:** "In an FMV game every extra branch is another shooting day, so plan the tree before casting."
**Related:** interactive drama (cinematic choice game), visual novel (dating sim), detective game (deduction game)
**Plain:** A game made from real video footage, where what you choose decides which scene you see. FMV means full-motion video.
**Simple:** A film that stops to ask whether the hero takes the stairs or the elevator, then plays that version.

### interactive drama (cinematic choice game)
**Meaning:** A story-driven game presented like a film, where dialogue choices, timed decisions and quick button prompts shape relationships and events. Because branching content is expensive, paths often rejoin while remembering what the player did.
**Usage:** "The branches merge again in chapter four, but the character still brings up what you said."
**Related:** visual novel (dating sim), FMV game (full-motion video game), narrative design
**Plain:** A game that plays like a movie, where your decisions change how the characters act and how things turn out.
**Simple:** A bedtime story where the child decides whether the fox shares the food, and later characters remember it.

### psychological horror
**Meaning:** Horror that frightens through doubt, dread and an unreliable sense of reality more than through monsters or gore. Games use quiet changes to familiar rooms, misleading perception and withheld information, and let the player's imagination do the work.
**Usage:** "For psychological horror, move one chair while they're not looking instead of adding another jump scare."
**Related:** survival horror, liminal space horror, asymmetrical horror (one versus many)
**Plain:** A scary game that gets into your head by making you unsure what is real.
**Simple:** Coming home to find a photo turned face down, when you are sure you live alone.

### liminal space horror
**Meaning:** Horror set in empty in-between places such as endless corridors, indoor pools or offices that look familiar but wrong. Unease comes from repetition, missing people and impossible layouts, which also makes modular level kits a natural fit.
**Usage:** "Keep the liminal horror hallways almost identical, one wrong door is enough."
**Related:** psychological horror, walking simulator (narrative exploration game), modular level design
**Plain:** A scary game set in ordinary-looking places that feel wrong because they are empty and seem to go on forever.
**Simple:** A school at night with every light on and nobody there, and the same hallway around every corner.

### asymmetrical horror (one versus many)
**Meaning:** A multiplayer horror format where one player controls a powerful hunter and several others play weaker survivors who hide and cooperate to escape. Both roles need separate controls, cameras and balance, and matchmaking must fill each side.
**Usage:** "Queue times for survivors are long because nobody picks killer, add an incentive."
**Related:** asymmetric gameplay (asymmetric multiplayer), survival horror, social deduction game
**Plain:** A scary online game where one person is the monster and the others work together to get away.
**Simple:** Hide and seek where the seeker is much faster, and the hiders must fix the back door to escape.

### dance game
**Meaning:** A game where players follow dance moves in time with music, using a floor pad, motion camera, controller or phone. Timing windows, audio latency calibration and clear advance display of the next move decide whether it feels fair.
**Usage:** "The dance game marks good steps as late on TVs, we need a latency calibration screen."
**Related:** rhythm game, fitness game (exergame), party game
**Plain:** A game where you dance along to songs and score points for moving correctly and on time.
**Simple:** Copying a friend's steps to a song, with a scoreboard that notices when you fall behind the beat.

### fitness game (exergame)
**Meaning:** A game where physical exercise is the input, through motion controllers, cameras, VR or special equipment. Designers must handle warm-up, safe movements, fatigue and tracking errors, and give reasons to return over weeks.
**Usage:** "Add a cooldown stage to the fitness game, ending on squats feels awful."
**Related:** dance game, VR locomotion and comfort (room-scale, teleport locomotion), haptics (rumble, vibration feedback)
**Plain:** A game you play by actually moving your body, so you get exercise while having fun.
**Simple:** Punching the air to knock down flying targets on the screen until you are out of breath.

### location-based game (geolocation game)
**Meaning:** A game that uses the device's real position, so players walk to places to collect, capture or compete. It depends on map data and GPS accuracy and has to deal with battery use, location spoofing, privacy and player safety.
**Usage:** "GPS drifts indoors, so the location-based game needs a generous capture radius."
**Related:** alternate reality game (ARG), mobile game, creature collector (monster taming, monster collector)
**Plain:** A phone game where you have to go to real places to play. GPS is the satellite system that tells the phone where it is.
**Simple:** A treasure hunt through your own town, where the map on your phone shows which park bench hides the next prize.

### alternate reality game (ARG)
**Meaning:** A story told through real-world channels such as websites, phone numbers, videos and hidden codes, which a community solves together while treating it as real. It is often used in marketing and needs clear safety limits about what players may do.
**Usage:** "The ARG puzzle was cracked in two hours, have the next one ready before launch day."
**Related:** location-based game (geolocation game), marketing, detective game (deduction game)
**Plain:** A puzzle story that spills into real life, with clues on websites or in messages that people solve together.
**Simple:** A mystery where a phone number printed on a poster really answers and gives you the next clue.

### social casino game
**Meaning:** A game with casino-style play such as slots or poker using virtual chips that can't be cashed out. Revenue comes from selling chips and ads, and age ratings, store rules and local gambling laws still apply.
**Usage:** "Legal has to sign off on the social casino build for each region, even without real-money payouts."
**Related:** monetization, collectible card game (CCG, TCG), mobile game
**Plain:** A game that looks like gambling, but the chips are only part of the game and can't be turned back into money.
**Simple:** Playing poker with buttons at home, except you can pay for more buttons and never sell them back.

### .io game (io game)
**Meaning:** A lightweight multiplayer game that runs instantly in the browser with no install or account, named after the .io web domain many used. Players join a shared arena, grow stronger and start over quickly after losing.
**Usage:** "For the io game, a new player should be moving within three seconds of opening the page."
**Related:** web games, Snake clone (growing trail game), multiplayer netcode
**Plain:** A simple online game you play right away on a website with lots of other people.
**Simple:** A pickup game at the park: walk up, join in, and if you're out you just jump back in.

### voxel game (block-building game)
**Meaning:** A game whose world is a 3D grid of blocks that players can remove and place. The world is stored and meshed in chunks, and only changed chunks are rebuilt, which keeps large editable terrain playable.
**Usage:** "Only remesh the chunk you edited, plus the neighbor if the block sits on the border."
**Related:** sandbox game and creative mode, survival game (crafting survival), multithreading (multi-threading, running code on several threads)
**Plain:** A game where everything is made of little cubes that you can dig up and build with. A voxel is a pixel with depth.
**Simple:** A huge box of building bricks shaped into hills, where you can pull out any brick and put it elsewhere.

### virtual pet (pet simulator)
**Meaning:** A game about looking after a digital creature that gets hungry, bored or dirty over real or game time and reacts to care. Persistence and time elapsed while the game is closed are central, and neglect penalties are usually kept gentle.
**Usage:** "When the virtual pet app reopens, apply the hours that passed but cap it so it isn't starving after a vacation."
**Related:** cozy game (life sim, farming sim), creature collector (monster taming, monster collector), idle game (incremental game, clicker)
**Plain:** A make-believe animal on a screen that you feed and play with.
**Simple:** A houseplant that droops if you forget it for a day and perks up once you water it.

### dress-up game (fashion game)
**Meaning:** A game about combining clothes, hair and accessories on a character, for free play or to match a theme that is scored or voted on. Layering order and fitting every item to every body shape are the main technical work.
**Usage:** "The coat clips through the skirt, the dress-up game needs a proper layer order."
**Related:** cozy game (life sim, farming sim), casual game, character customization
**Plain:** A game where you pick outfits for a character and make them look the way you like.
**Simple:** Paper dolls with fold-on clothes, where a coat has to go over the sweater and not under it.

### open-zone design (semi-open world)
**Meaning:** A world split into several large, separate areas that the player can explore freely, connected by transitions or a hub, instead of one continuous map. It allows denser content, tighter pacing and easier memory budgets.
**Usage:** "Go open-zone with five regions, one seamless map is more than this team can fill."
**Related:** level streaming, metroidvania, collectathon (3D platformer)
**Plain:** A game world made of a few big areas you can roam, with doorways or loading points between them.
**Simple:** A theme park with separate lands: you wander freely inside one, then walk through a gate into the next.

### genre blending (genre mashup)
**Meaning:** Combining the core rules of two or more genres, such as tower defense with deckbuilding, into one game. It works when each part feeds the other, and fails when players of both genres feel shortchanged.
**Usage:** "The genre mashup only clicks if the cards you draft actually change how the towers behave."
**Related:** genre conventions (player expectations), deckbuilder (roguelike deckbuilder), core loop
**Plain:** Mixing two kinds of games to make something that feels new.
**Simple:** Chess boxing is a blend: it is only interesting because getting tired in one half hurts you in the other.

### genre conventions (player expectations)
**Meaning:** Features and controls players assume a genre will have, such as a map in a metroidvania or a dodge in a soulslike. Following them lowers the learning effort, and breaking one works best as a deliberate, clearly taught choice.
**Usage:** "Players of this genre expect to pause and check the map, if we remove it we need a good reason."
**Related:** genre blending (genre mashup), onboarding, target audience
**Plain:** The things people take for granted about a certain kind of game.
**Simple:** Everyone expects a fridge light to come on when the door opens, and notices at once when it doesn't.

### art game (experimental game)
**Meaning:** A game made to express an idea, mood or critique, where challenge and winning are secondary or deliberately subverted. It may use unusual input, very short playtimes or broken conventions, and is often shown at festivals.
**Usage:** "It's an art game, so the fact that you can't win is the point, not a bug."
**Related:** walking simulator (narrative exploration game), game jam, tech demo
**Plain:** A game made more like a piece of art, to make you feel or think something.
**Simple:** A painting asks you to look and wonder, and this kind of game asks you to do the same while pressing buttons.

### tech demo
**Meaning:** A small playable or viewable piece that shows what a technique, engine or device can do, without aiming to be a full game. It often cuts corners that a shipping game couldn't, so its performance may not carry over.
**Usage:** "The water looks great in the tech demo, but it eats half the frame budget on its own."
**Related:** proof of concept, prototype (gameplay prototype, paper prototype), vertical slice
**Plain:** A short showcase that proves a new visual effect or technology works. It isn't meant to be a complete game.
**Simple:** A show kitchen in a store: it looks amazing, but nobody has to cook in it every day.

### pinball (video pinball)
**Meaning:** A digital version of the table game where flippers keep a ball in play and targets, ramps and bumpers score points. It needs stable fast-ball physics, small timesteps and very low input delay, or flippers feel wrong.
**Usage:** "In video pinball the ball tunnels through the flipper unless we use continuous collision detection."
**Related:** arcade game (arcade-style), physics game (ragdoll game), responsiveness (input responsiveness)
**Plain:** The arcade game with a steel ball and flippers, played on a screen.
**Simple:** Keeping a ball from rolling down a drain by batting it back up with two little paddles.

### Snake clone (growing trail game)
**Meaning:** A remake of the classic game where a line moves across a grid, grows when it eats and dies on hitting itself or a wall. It is a common first project for learning the game loop, grid logic and input timing.
**Usage:** "In your Snake clone, queue the turns so two quick presses can't reverse the snake into itself."
**Related:** Pong clone, brick breaker (Breakout clone), game loop (main loop)
**Plain:** The well-known game of a snake that gets longer each time it eats, often the first game people program.
**Simple:** A conga line that picks up one more dancer at each stop and must not bump into its own tail.

### brick breaker (Breakout clone)
**Meaning:** A game where a paddle bounces a ball to destroy rows of bricks without letting the ball fall. As a beginner project it teaches collision detection, bouncing, level layouts from data and simple power-ups.
**Usage:** "In the brick breaker, change the bounce angle by where the ball hits the paddle so players can aim."
**Related:** Pong clone, reflection vector (bounce direction), circle and sphere overlap test
**Plain:** You move a bar to bounce a ball and knock out a wall of blocks.
**Simple:** Throwing a ball at a stack of cans again and again, catching each rebound so you get another try.

### one-button game
**Meaning:** A game controlled by a single input, such as tapping to flap, jump or switch direction, with timing and hold length carrying all the depth. The limit keeps scope small, which suits first projects and game jams, and helps accessibility.
**Usage:** "Make it a one-button game for the jam, then you only have to teach one thing."
**Related:** endless runner (infinite runner), hyper-casual game, game jam
**Plain:** A game you play with just one button or tap.
**Simple:** Skipping rope: the only move is to jump, and the whole challenge is when.

### Pong clone
**Meaning:** A remake of the early arcade table tennis game with two paddles, a ball and a score. It is the traditional first project because it needs input, movement, collision, scoring and perhaps a simple computer opponent, and little art.
**Usage:** "Start with a Pong clone, if you can finish that you've touched every part of a game loop."
**Related:** brick breaker (Breakout clone), Snake clone (growing trail game), game loop (main loop)
**Plain:** A very simple screen tennis game that many people build first when learning to make games.
**Simple:** Learning to cook by making scrambled eggs: small, but you use the pan, the heat and the timing.

### local multiplayer (same-screen play)
**Meaning:** Several players sharing one device and screen, with separate controllers or parts of the keyboard or touchscreen. The game must map each input to a player, handle joining and disconnects, and fit everyone into a shared or split view.
**Usage:** "Local multiplayer needs a press-to-join screen, don't assume controller one is player one."
**Related:** co-op (couch co-op, online co-op), party game, input handling
**Plain:** Friends playing together in the same room on the same screen, without going online.
**Simple:** Two children on one couch, each with their own controller, looking at the same television.
