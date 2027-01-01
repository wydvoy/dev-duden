# Level Design

Terms for building levels, spaces and encounters players move through.

### chokepoint (choke point)
**Meaning:** A narrow passage in a level that forces players or units through a limited space, concentrating combat and creating defensible positions. Designers place them deliberately and usually provide alternate routes to avoid stalemates.
**Usage:** "The bridge is the only chokepoint, so attackers stall; open a flanking route underneath."
**Related:** flanking routes, sightlines, level flow, lanes (map lanes)
**Plain:** A narrow spot on a game map that everyone has to pass through, which makes it easy to defend and a common place for fights.
**Simple:** A single doorway into a crowded room where everybody has to squeeze through.

### sightlines (sight lines)
**Meaning:** The lines along which players can see across a level, determining engagement distances, where snipers dominate and where cover is needed. Designers break long sightlines with props and walls to shape combat.
**Usage:** "That corridor gives a 90-metre sightline straight into spawn; add a crate to break it."
**Related:** high ground, chokepoint, cover system, level flow
**Plain:** The open views across a game level: which spots can see which others, and so where players can shoot each other from.
**Simple:** In a park, the paths where you can see far ahead versus where trees block your view.

### verticality (vertical level design)
**Meaning:** Use of multiple height levels in a level layout, such as stairs, balconies, ledges and drops, so movement and combat happen on several planes. It adds routes and tactical options but complicates navigation and readability.
**Usage:** "Add some verticality to the courtyard with a balcony, so defenders aren't all on the same floor."
**Related:** high ground, level flow, navigation mesh, character metrics
**Plain:** Building game levels with several heights, like rooftops, ledges and basements, so players move and fight up and down, not just across.
**Simple:** A climbing frame playground versus a flat football pitch.

### flanking routes (flank routes)
**Meaning:** Alternate paths that let players reach an enemy's side or rear, avoiding the main frontal approach. They prevent stalemates at chokepoints and reward map knowledge.
**Usage:** "Add a flanking route through the sewers so the middle chokepoint can't be held forever."
**Related:** chokepoint, lanes (map lanes), flanking and positioning AI
**Plain:** Side paths on a game map that let players sneak around and attack enemies from the side or behind.
**Simple:** Going around the back of the house when the front door is guarded.

### lanes (map lanes)
**Meaning:** The main routes connecting bases or objectives in a map, typically three in MOBAs and in many shooter layouts. Lanes structure where fights happen, with connectors between them for rotations.
**Usage:** "The middle lane is too short, so whoever wins it rotates to both sides before the others arrive."
**Related:** MOBA, chokepoint, flanking routes, level flow
**Plain:** The main paths across a game map that players use to travel between the two sides, where most fights happen.
**Simple:** The three main roads between two towns, with small side streets linking them.

### high ground (power position)
**Meaning:** An elevated position that gives better visibility, cover and angles over lower areas. Designers balance it with exposure, limited access or counters so it is strong but contestable.
**Usage:** "The tower is pure high ground with one ladder; give it an open side so it can be pushed."
**Related:** verticality, sightlines, chokepoint
**Plain:** A raised spot on a game map that lets you see and hit others more easily, so players fight to hold it.
**Simple:** Standing on a hill during a snowball fight: you see everyone and they struggle to reach you.

### spawn camping (spawn killing, spawn invulnerability)
**Meaning:** Waiting near enemy spawn points to kill players as soon as they appear. Games counter it with temporary invulnerability, safe spawn zones, dynamic spawn selection and covered exits.
**Usage:** "Give two seconds of spawn invulnerability and a second exit, because spawn camping is killing retention."
**Related:** spawn point (player start), respawn (death and respawn), level design
**Plain:** When players wait at the spot where opponents come back to life and attack them instantly. Games add short protection or safe areas to stop it.
**Simple:** Waiting right outside someone's front door with a water balloon every time they step out.

### hub world (hub area)
**Meaning:** A central area that connects levels, activities or game modes, where players return between missions to shop, upgrade, talk to characters and choose where to go next.
**Usage:** "Unlock one new door in the hub world after each boss so players see their progress."
**Related:** overworld, level design, level streaming
**Plain:** A central home base in a game that links to all the other levels, where you return between adventures.
**Simple:** An airport hub where you change flights to reach different cities.

### overworld (world map)
**Meaning:** The top-level map connecting a game's locations, levels or dungeons, either a navigable space or a menu-like map. Players travel across it and enter separate areas from it.
**Usage:** "Show completed levels as flags on the overworld so players can plan their route."
**Related:** hub world, dungeon, open world (open-world design)
**Plain:** The big map of a game's world that links its towns, levels and dungeons, which you travel across to reach them.
**Simple:** A board game map where you move your piece between cities before entering each one.

### dungeon (game dungeon)
**Meaning:** A self-contained area full of enemies, puzzles or treasure, typically entered from the overworld and ending in a boss or reward. In roguelikes and MMOs dungeons are often procedurally generated or instanced per group.
**Usage:** "Each dungeon teaches one new item, then the boss tests it."
**Related:** overworld, boss fight, procedural content generation (PCG), roguelike and roguelite
**Plain:** A closed-off area in a game, like a cave or castle, filled with enemies and puzzles and usually ending with a tough fight.
**Simple:** A haunted house ride at a fair: you go in, face the scares, and come out the other end.

### safe room (safe zone)
**Meaning:** An area where enemies cannot enter or attack, used for saving, resting, healing, shopping or managing inventory. Its contrast with dangerous areas paces tension and relief.
**Usage:** "Put a safe room right after the chase sequence so players can breathe and save."
**Related:** level flow, save systems, checkpoint
**Plain:** A protected place in a game where enemies can't reach you, so you can rest, save your progress or buy things.
**Simple:** The "home base" tree in a game of tag, where nobody can catch you.

### set piece (scripted sequence)
**Meaning:** A spectacular, designer-authored moment within gameplay, such as a collapsing bridge or a crashing aircraft, triggered at a specific point and often scripted with animations, cameras and effects.
**Usage:** "The set piece triggers when the player crosses the bridge; make sure it can't be skipped by jumping."
**Related:** cutscene, trigger volume, level flow
**Plain:** A big, dramatic, pre-planned event during play, like a building collapsing around you, that happens at a set point.
**Simple:** The fireworks finale at a theme park show, timed for when the crowd reaches the lake.

### backtracking
**Meaning:** Returning through areas already visited, often with new abilities or keys that open previously blocked paths. Done well it rewards map knowledge; done poorly it feels like padding.
**Usage:** "Add a shortcut back to the hub so the backtracking takes one minute, not five."
**Related:** metroidvania, shortcuts, ability gating
**Plain:** Going back through parts of a game you've already been to, often because a new power now lets you reach something there.
**Simple:** Returning to a locked shed once you finally find the key in the house.

### shortcuts (unlockable shortcut, loop-back)
**Meaning:** Paths, usually opened from the far side, that connect a later part of a level back to an earlier one, such as a door or lift. They shorten return trips and reward progress.
**Usage:** "Open the lift as a shortcut after the mini-boss so the run back to the checkpoint is ten seconds."
**Related:** backtracking, level flow, soulslike, checkpoint
**Plain:** Paths in a game you unlock later that link back to where you started, so you don't have to walk the long way again.
**Simple:** Unlocking a back gate from inside the garden so next time you skip the long walk around.

### point of no return
**Meaning:** A one-way transition after which earlier areas cannot be revisited, often before a finale. Games usually warn players beforehand and take care that it doesn't block quests or items.
**Usage:** "Show a warning before the point of no return and autosave in a separate slot."
**Related:** level flow, save systems, quest system
**Plain:** A moment in a game after which you can't go back to earlier areas, usually just before the ending.
**Simple:** Boarding a plane: once the doors close, you can't pop back to the shop.

### collectibles
**Meaning:** Optional items placed through levels, like hidden tokens, notes or figurines, that reward exploration and completion, often tracked in a menu with counts and tied to achievements.
**Usage:** "Put the third collectible behind a breakable wall so explorers get a reason to look around."
**Related:** achievements / trophies, level design, completionism
**Plain:** Optional items hidden around a game that you can find and collect, mostly for fun, rewards or bragging rights.
**Simple:** Hunting for chocolate eggs hidden around the garden at Easter.

### out of bounds (OOB)
**Meaning:** Areas a player was never meant to reach, such as behind walls or outside the map, reached through gaps in collision or movement exploits. QA logs these as bugs; speedrunners exploit them.
**Usage:** "QA found an out of bounds spot behind the rocks; extend the blocking collision up to the skybox."
**Related:** invisible wall, kill volume, collision, bug report
**Plain:** Places in a game the player was never supposed to get to, like outside the map or behind walls, usually reached through a bug.
**Simple:** Wandering backstage at a theatre and seeing the unpainted backs of the sets.

### invisible wall (blocking volume)
**Meaning:** Collision with no visible geometry that stops the player from leaving the playable space. Necessary in places, but players find it jarring, so designers prefer natural barriers that explain the limit.
**Usage:** "Swap the invisible wall for a cliff edge; players feel cheated when a meadow just stops."
**Related:** out of bounds, collision, level design
**Plain:** An unseen barrier in a game that blocks you from walking further, even though the world looks open.
**Simple:** Walking into a clean glass door you didn't notice.

### kill volume (kill Z, kill plane)
**Meaning:** A region, or a height below which, any player or object is destroyed or respawned, catching falls out of the world and pits. It prevents objects falling forever and wasting simulation time.
**Usage:** "Set the kill Z 50 metres below the lowest floor so ragdolls that fall through get cleaned up."
**Related:** out of bounds, respawn, trigger volume
**Plain:** An invisible zone in a game, often far below the level, that removes or resets anything that falls into it.
**Simple:** A safety net under a circus act that catches anything that falls.

### signposting (yellow paint, visual guidance)
**Meaning:** Visual and audio cues that guide players where to go or what is interactable, such as lighting, colour, landmarks and bright paint on climbable ledges. Too obvious, it feels patronising; too subtle, players get lost.
**Usage:** "Players miss the climbable pipe; add a bit of yellow paint and light it."
**Related:** affordance, weenie (visual magnet, landmark), level flow, readability
**Plain:** Clues built into a game's look, like bright colours or lights, that quietly show players where to go or what they can climb.
**Simple:** Glowing exit signs in a cinema that show the way out without anyone telling you.

### level flow (flow of play)
**Meaning:** How players move through a level and how intensity rises and falls along the way, including routes, combat beats, rest areas and reveals. Designers chart it to avoid dead ends, confusion and fatigue.
**Usage:** "The level flow sags after the second fight; cut the empty corridor and add a reveal."
**Related:** level design, signposting, safe room, critical path
**Plain:** How a player moves through a game level and how exciting or calm each part feels from start to finish.
**Simple:** A rollercoaster's climbs and drops, planned so the ride builds up and never gets boring.

### combat arena (arena lock, encounter space)
**Meaning:** A bounded area built for a fight, often sealing its exits until the enemies are defeated. Layout, cover and spawn positions are tuned for that encounter.
**Usage:** "Lock the arena doors when the last enemy wave spawns and open them on its death event."
**Related:** wave spawner, boss fight, level flow, trigger volume
**Plain:** A closed-off space in a game built for a fight, where the doors often lock until all enemies are beaten.
**Simple:** A boxing ring: you step in, the ropes keep you there, and you leave when the fight's over.

### character metrics (player metrics, level metrics)
**Meaning:** The fixed measurements of a player character's abilities, like jump height and distance, crouch and cover height, door width and step size, which level geometry must follow. They are documented early and used to build blockouts.
**Usage:** "Cover is 1.1 metres in the character metrics, so that 1.3-metre wall means players can't shoot over it."
**Related:** blockout (greybox, whitebox), level design, platformer, step offset
**Plain:** The exact sizes of what a game character can do, like how high they jump, which level builders must follow so everything fits.
**Simple:** Building kitchen counters at the right height for the people who will actually use them.

### linear vs non-linear level design
**Meaning:** Linear levels guide players along one main path for tight pacing and authored moments; non-linear levels offer multiple routes, order choices or open spaces for freedom, at the cost of control and more content.
**Usage:** "The tutorial stays linear, then the second act opens into non-linear level design with three districts."
**Related:** open world (open-world design), level flow, critical path
**Plain:** Some game levels lead you down one path; others let you choose different routes or explore in any order.
**Simple:** A guided museum tour versus being handed a map and told to wander.

### symmetric vs asymmetric maps
**Meaning:** Symmetric multiplayer maps mirror both sides so neither team has a layout advantage; asymmetric maps give sides different layouts or goals, which adds variety but needs careful balancing, often with side swaps.
**Usage:** "The map is asymmetric with attackers and defenders, so swap sides at half time."
**Related:** level design, lanes (map lanes), balance
**Plain:** Some team maps are mirror images so both sides are equal; others give each side a different layout, which is more varied but harder to keep fair.
**Simple:** A tennis court where both halves match, versus a game of castle attack where one side has walls.

### map rotation (map pool)
**Meaning:** The ordered list or pool of maps a multiplayer server or matchmaking playlist cycles through between matches. Curating the pool controls variety, balance across modes and how often new or reworked maps appear.
**Usage:** "Pull the new desert map from the ranked map pool until the spawn exploit is fixed."
**Related:** level design, matchmaking, live ops, playlist
**Plain:** The set of game maps a multiplayer game takes turns playing, and in what order. Changing it controls which places players fight in.
**Simple:** Like a sports league deciding which stadiums host the season's games and in what order.

### environmental puzzle
**Meaning:** A puzzle built from the level itself, such as moving blocks, redirecting light or flooding a room, so players solve it by interacting with the world rather than a separate menu or minigame. It teaches mechanics and paces exploration.
**Usage:** "The water-level puzzle is the first time players learn the valve mechanic, so keep the solution readable from the doorway."
**Related:** level design, environmental storytelling, affordance, gating
**Plain:** A puzzle that is part of the game world itself, like pushing crates or turning valves, instead of a separate puzzle screen.
**Simple:** Getting over a wall by stacking boxes you find lying around the yard.

### environmental hazard (traps, level hazards)
**Meaning:** A level element that harms or hinders the player, such as spikes, lava, falling rocks or pressure-plate traps. Hazards add challenge and pacing and must be clearly telegraphed so failure feels fair.
**Usage:** "Players keep dying to the crusher before seeing it, so add a warning sound and a visible wind-up."
**Related:** level design, telegraphing, damage volume, checkpoint
**Plain:** Dangerous things placed in a game level, like spikes, fire or traps, that hurt the player if they are careless.
**Simple:** Like a hot stove in a kitchen: touch it and it hurts, so you learn to spot it and keep clear.

### beat chart (level beat sheet)
**Meaning:** A planning document, usually a table, listing each level or section with its gameplay beats, story beats, new mechanics, enemies and intended intensity. It lets a team see pacing and progression across the whole game before building content.
**Usage:** "The beat chart shows three combat-heavy levels in a row, so let's move the stealth section earlier."
**Related:** story beat, pacing, level design, intensity curve
**Plain:** A planning chart listing what happens in each part of a game, like fights, story moments and new skills, so the team can check the flow.
**Simple:** Like a teacher's lesson plan for a whole term, showing what each week covers.

### kill box (killzone)
**Meaning:** An area of a level where anyone entering can be shot from several angles with little cover, typically a choke point or open approach. Designers create them deliberately for defence or remove them when they make an objective unfair.
**Usage:** "The bridge to point B is a kill box; give attackers a flank route or some cover halfway."
**Related:** choke point, sightline, cover, level design
**Plain:** A spot in a game map where players get attacked from many sides with nowhere to hide.
**Simple:** Like walking into a courtyard while people throw snowballs at you from every window.

### test gym (metrics gym, playground level)
**Meaning:** A simple level holding every jump distance, slope, wall height and enemy type side by side, used to tune controls and check nothing broke after a change.
**Usage:** "Run through the test gym after each movement tweak, the four-metre gap must stay jumpable."
**Related:** character metrics, blockout, tuning knobs, automated gameplay testing
**Plain:** A practice level where the developers try out every move.
**Simple:** A driving school's training ground with cones and a small hill.

### bubble diagram (level flow diagram)
**Meaning:** A quick drawing of areas as circles and connections as lines, made before building, to check order, loops and dead ends.
**Usage:** "Two of the rooms in the bubble diagram have only one door, add a loop."
**Related:** level flow, beat chart, blockout, lock and key
**Plain:** A sketch of a level as circles joined by lines.
**Simple:** Drawing your family's flat as bubbles before you choose the furniture.

### interest curve (intensity curve)
**Meaning:** A plan of how exciting an experience is over time: a strong start, rises with pauses between them, a peak near the end and a short calm after it.
**Usage:** "There are three big fights in a row, put a quiet room in the interest curve."
**Related:** difficulty curve, beat chart, set piece, silence and dynamic contrast
**Plain:** A line showing when a game is exciting and when it is calm.
**Simple:** A roller coaster: slow climbs make the drops better.

### introduce, develop, twist, conclude (kishotenketsu level structure)
**Meaning:** A four-step way to build a level around one idea: show it safely, use it more seriously, turn it round in a surprising way and finish with a last test.
**Usage:** "Show the conveyor belt without a pit first, the twist comes in room three."
**Related:** teach by doing, difficulty curve, beat chart, environmental puzzle
**Plain:** Teach one idea, make it harder, surprise the player with it, then finish.
**Simple:** Learning a dance step, then doing it faster, then backwards, then on stage.

### vista (reveal view, landmark shot)
**Meaning:** A framed view, often after a narrow passage, that shows a goal or landmark and gives the player direction and reward.
**Usage:** "Bend the tunnel so the vista opens on the castle and not on the car park."
**Related:** weenie, leading lines, golden path, composition
**Plain:** A beautiful view, placed so that you see where to go.
**Simple:** Coming round a mountain bend and suddenly seeing the sea.

### framing with architecture and light
**Meaning:** Using doorways, arches, lines and brighter areas to lead the eye to what matters, instead of arrows and markers.
**Usage:** "Kill the marker, put a warm lamp in the doorway and dim the hall."
**Related:** leading lines, signposting, rim light, value hierarchy
**Plain:** Using light and shapes to show players where to look.
**Simple:** A spotlight on the singer in a dark theatre.

### denied space and foreshadowing (seen but unreachable)
**Meaning:** Showing a place or reward before it can be reached, which creates a goal and makes the later arrival satisfying.
**Usage:** "Let them see the chest behind the bars in the first minute."
**Related:** gating, backtracking, vista, metroidvania
**Plain:** Letting you see something that you can't get yet.
**Simple:** A cake in the shop window an hour before opening.

### negative space (rest area, visual rest)
**Meaning:** Deliberately empty or calm areas in a level or picture that make the important parts stand out and give the player time to breathe.
**Usage:** "The room is full of props, leave some negative space around the lever."
**Related:** clutter, composition, interest curve, set dressing
**Plain:** Empty room left on purpose.
**Simple:** The white margin that makes a page easy to read.

### level loop (loop-back design)
**Meaning:** A layout that leads back to a known place by a new route, saving a dull walk back and helping players understand how the space fits together.
**Usage:** "End the mine with a lift to the entrance, that closes the level loop."
**Related:** shortcuts, backtracking, hub world, level flow
**Plain:** A path that brings you back to where you began.
**Simple:** A round walk instead of going back along the same road.

### combat space readability (arena readability)
**Meaning:** Making it clear within a second where enemies, cover, exits and dangers are, through contrast, lighting, height and few distracting details.
**Usage:** "I died because the archers blend into the brick, lighten the wall behind them."
**Related:** readability, silhouette readability, combat arena, visual noise
**Plain:** Seeing at a glance what matters in a fight.
**Simple:** A football pitch: green floor, white lines, bright shirts.

### visual noise (busy detail)
**Meaning:** Too much fine detail or contrast everywhere, so that players can't tell the important from the decoration. Simplifying surfaces is often better than adding highlights.
**Usage:** "Lower the contrast in the grass texture, the visual noise hides the pickups."
**Related:** clutter, readability, value hierarchy, negative space
**Plain:** So much detail that you can't find the important thing.
**Simple:** Looking for your keys on a very messy desk.

### gated tutorial area (safe first level)
**Meaning:** An opening space that lets players try each action without danger and moves on only after they have used it, ideally without text boxes.
**Usage:** "The first gap has a floor under it, so nobody dies while learning to jump."
**Related:** first-time user experience, teach by doing, gating, difficulty curve
**Plain:** A safe beginning where you learn the controls.
**Simple:** The shallow end of the pool.

### diegetic guidance (wayfinding through the world)
**Meaning:** Leading players with things that belong to the world, such as wind, birds, footprints or light, instead of interface markers.
**Usage:** "The wind blowing towards the goal is the best diegetic guidance I've seen."
**Related:** signposting, diegetic interface, breadcrumbing, framing with architecture and light
**Plain:** The world itself shows you the way.
**Simple:** Following the smell of bread to the bakery.

### level designer
**Meaning:** The person who plans, builds, scripts and tests the spaces players move through, deciding layout, encounters, pacing and guidance. They work from blockouts to finished levels together with game designers, artists and programmers.
**Usage:** "Ask the level designer why the health pack sits behind the second door."
**Related:** game designer, blockout, level design document (LDD), greybox playtest
**Plain:** The person who builds the places in a game and decides what happens where.
**Simple:** Like someone designing a theme park ride: they choose what you see first, where you turn and when the surprise comes.

### map design (multiplayer map design)
**Meaning:** Shaping a competitive space so that routes, cover, sightlines and objectives give teams fair chances and readable choices. It is tested with many matches, since players quickly find spots that are too strong.
**Usage:** "Map design isn't done when it looks good, check the win rate for each side."
**Related:** sightline, choke point, spawn point, mid (middle control, map center)
**Plain:** Designing the battlefield of an online game so that neither team has an unfair edge.
**Simple:** Like laying out a sports field: both halves should offer the same chances, or teams would complain about which end they got.

### layout (level layout, top-down sketch)
**Meaning:** The arrangement of rooms, paths, entrances, objectives and obstacles in a level, usually drawn first as a top-down sketch. Designers settle flow and distances on this plan before building any detailed geometry.
**Usage:** "Send me the top-down layout before you block anything out."
**Related:** blockout, parti (level concept sketch), level flow, greybox playtest
**Plain:** The floor plan of a game level: what is where and how you get from one place to another.
**Simple:** Like moving furniture around on a paper sketch of a room before lifting a single sofa.

### parti (level concept sketch)
**Meaning:** A term borrowed from architecture for the one central idea of a space, drawn as a very simple shape such as a spiral, a ring or a hub with spokes. It helps designers keep later detail decisions consistent.
**Usage:** "The parti is a ring around a tower, so every path should keep the tower in view."
**Related:** layout (level layout, top-down sketch), level design document (LDD), weenie (visual magnet, landmark)
**Plain:** A tiny doodle that captures the main idea of a level before any details.
**Simple:** "It's a figure eight" drawn on a napkin: everything added later has to fit that shape.

### pacing (level pacing)
**Meaning:** The rhythm of a level as it alternates combat, exploration, puzzles and rest. Designers plan peaks and quiet stretches so tension builds, players can recover and new ideas get room to sink in.
**Usage:** "Three fights back to back is too much, put a quiet stretch before the boss."
**Related:** difficulty curve, compression and release (spatial contrast), finale level (climax), warm-up section (on-ramp)
**Plain:** How a level switches between exciting and calm moments so it never feels flat or exhausting.
**Simple:** Like a good movie: after a chase scene comes a quiet talk, so the next chase feels exciting again.

### cover placement (half cover, full cover)
**Meaning:** Deciding where players and enemies can shelter from fire. Half cover protects a crouching body while allowing shots over it, full cover blocks sight entirely, and spacing and angles decide whether a fight moves or stalls.
**Usage:** "There's so much full cover that nobody has a reason to move."
**Related:** sightline, cover system, flanking, arena shape (combat bowl, ring)
**Plain:** Choosing where to put walls and crates that characters can hide behind during a fight.
**Simple:** A low garden wall you can peek over versus a tall shed you have to walk around.

### arena shape (combat bowl, ring)
**Meaning:** The overall form of a fight space and its effect on tactics. A bowl puts the center lower and exposed, a ring encourages circling, and long rectangles favor ranged weapons.
**Usage:** "Make the boss arena a ring so there's always somewhere to keep running."
**Related:** combat arena, cover placement (half cover, full cover), open area vs corridor, sightline
**Plain:** Whether a battle area is round, long, sunken or has something in the middle changes how people fight in it.
**Simple:** Playing tag around a big table is very different from playing it in a narrow hallway.

### funnel (funneling players)
**Meaning:** Using converging walls, slopes, lighting or props to steer players from a wide area toward one exit or point, so a scripted event is seen or an important path isn't missed.
**Usage:** "Funnel them through the gate so everyone sees the bridge collapse."
**Related:** choke point, lighting as guidance (light leads the player), level flow, compression and release (spatial contrast)
**Plain:** Shaping a space so that players naturally end up where the designer wants them.
**Simple:** Like the zigzag ropes and narrowing entrance at a stadium that bring a loose crowd to a single door.

### valve (one-way drop)
**Meaning:** A passage that can only be crossed in one direction, such as a high ledge, a collapsing floor or a door that locks behind the player. It prevents backtracking and lets designers safely close off earlier areas.
**Usage:** "Add a drop after the courtyard so we can unload everything behind it."
**Related:** gating (ability gating, lock and key), level streaming, soft lock, level flow
**Plain:** A passage that only works one way: once you go through, you can't go back by the same route.
**Simple:** A playground slide: easy to go down, not a way back up.

### loop vs dead end
**Meaning:** A loop brings the player back to a known place by another route, while a dead end stops and forces a turn back. Loops keep movement flowing, and dead ends feel fine when they hold a reward or a clue.
**Usage:** "That side corridor is a dead end with nothing in it, loop it back or put loot there."
**Related:** shortcut, reward placement, secret room, level flow
**Plain:** Some paths circle back to where you were, others just stop. A path that stops should give you something for the walk.
**Simple:** A walk around the block brings you home without retracing steps. A blind alley makes you turn around.

### open area vs corridor
**Meaning:** Wide spaces offer choice, long views and flanking, while corridors control direction, sightlines and what the player sees next. Levels alternate them for contrast, and corridors also help hide loading and reduce what must be drawn.
**Usage:** "After the big field, use a tight corridor so the next reveal lands."
**Related:** compression and release (spatial contrast), arena shape (combat bowl, ring), occlusion culling, sightline
**Plain:** Big open places let you choose where to go. Narrow hallways lead you along.
**Simple:** A city square where you can wander anywhere, compared with the passage that leads into it.

### compression and release (spatial contrast)
**Meaning:** Leading the player through a low, narrow or dark space into a large bright one, so the second feels bigger and more important. The idea comes from architecture and is used before vistas, arenas and story reveals.
**Usage:** "Squeeze them through a cave first, then open up onto the valley."
**Related:** pacing (level pacing), open area vs corridor, vista, funnel (funneling players)
**Plain:** A tight space right before a huge one makes the huge one feel even bigger.
**Simple:** Stepping out of a small tunnel onto a mountain view feels grander than seeing it from a wide road.

### lighting as guidance (light leads the player)
**Meaning:** Placing brighter or differently colored light on doors, paths and objectives, since eyes are drawn to contrast. It steers players without markers, as long as bright spots aren't scattered where nothing happens.
**Usage:** "Put a warm lamp over the exit, testers keep walking past it."
**Related:** player attention (focal point), weenie (visual magnet, landmark), environmental storytelling, funnel (funneling players)
**Plain:** The game uses light to hint at where to go next.
**Simple:** At night you walk toward the one lit window, not into the dark yard next to it.

### affordance (level affordance)
**Meaning:** A visual signal that an object or surface can be used, such as a painted ledge that can be climbed or a cracked wall that can be broken. Players trust it only if the promised action works every time.
**Usage:** "That ledge looks climbable but isn't, that's a false affordance."
**Related:** consistency of interactables, signposting, climbing system, playtesting
**Plain:** The way a thing's looks tell you what you can do with it.
**Simple:** A door with a flat plate invites you to push. A handle invites you to pull.

### consistency of interactables
**Meaning:** The rule that things which look alike behave alike across the whole game: the same red barrel always explodes, the same marking always means climbable. Breaking it teaches players to distrust what they see and to try everything.
**Usage:** "If one crate with this texture breaks, they all have to break."
**Related:** affordance (level affordance), signposting, art bible, prop
**Plain:** If something looks the same, it should work the same everywhere in the game.
**Simple:** Green means go at every traffic light. If one meant stop, you would trust none of them.

### player attention (focal point)
**Meaning:** Where the player looks first, shaped by contrast, motion, light, color, framing and lines in the scene. Designers place the goal or threat there and keep unimportant details quiet so they don't compete.
**Usage:** "The waving banner steals the focal point from the boss entrance."
**Related:** lighting as guidance (light leads the player), vista, signposting, readability
**Plain:** What catches your eye in a scene, which designers arrange on purpose.
**Simple:** In a room of gray chairs, the one red chair is what you look at first.

### ambush
**Meaning:** An encounter where enemies strike from hidden positions once the player crosses a trigger. It works best when there are faint warning signs and room to react, so surprise doesn't turn into unfair damage.
**Usage:** "Trigger the ambush after they pick up the keycard, with a noise half a second before."
**Related:** trigger volume, monster closet, encounter design, enemy placement
**Plain:** Enemies hide and then jump out to attack you all at once.
**Simple:** A surprise party with unfriendly guests: everyone is hidden until you switch on the light.

### monster closet
**Meaning:** A hidden or sealed space that opens and releases enemies, often behind or beside the player, after a trigger. It is cheap to build, and overuse makes fights feel arbitrary and teaches players to check every wall.
**Usage:** "Replace the monster closet with enemies you can hear coming down the stairs."
**Related:** ambush, trigger volume, enemy spawning, encounter design
**Plain:** A secret little room where enemies wait until the game opens the door.
**Simple:** Like a haunted house where an actor waits behind a fake wall for you to walk past.

### encounter space reset (arena cleanup)
**Meaning:** Restoring a fight area when the player retries: enemies, doors, destroyed cover, pickups, triggers and leftover projectiles return to their starting state. Missing one of these causes bugs that only appear on the second attempt.
**Usage:** "After dying, the boss door stays shut. The arena reset doesn't cover it."
**Related:** checkpoint, trigger volume, respawn, soft lock
**Plain:** When you try a fight again, the room has to be put back the way it was.
**Simple:** Like setting the pins up again in bowling before the next turn.

### enemy placement
**Meaning:** Choosing where each enemy stands, faces and patrols, and in what mix. Position, height and distance decide which threat the player notices first and which tactics are open.
**Usage:** "Put the sniper in view of the entrance so players can plan around him."
**Related:** encounter design, spawn point, sightline, patrol layout (stealth level layout)
**Plain:** Deciding where the bad guys are and which way they are looking.
**Simple:** Like setting up chess pieces for a puzzle: the same pieces in other squares make a totally different problem.

### patrol layout (stealth level layout)
**Meaning:** The arrangement of guard routes, view directions, hiding spots and gaps in coverage. Routes repeat in readable cycles so a patient player can watch, find an opening and move through it.
**Usage:** "The two guards never both look away, there's no window to get past."
**Related:** stealth level design, waypoint, vision cone, enemy placement
**Plain:** Planning where guards walk so that sneaking past them is possible if you watch and wait.
**Simple:** Like crossing a road between regular buses: once you know the rhythm, you know when to go.

### stealth level design
**Meaning:** Building spaces for avoiding notice, with several routes, shadows, cover, vantage points to observe from and places to retreat after being spotted. Players need to read what enemies can see before they commit.
**Usage:** "Good stealth level design gives you a balcony to study the room first."
**Related:** patrol layout (stealth level layout), vision cone, cover placement (half cover, full cover), immersive sim
**Plain:** Making levels where you can sneak, hide and choose a way past enemies.
**Simple:** Like hide and seek in a house with curtains, big furniture and more than one door into each room.

### puzzle room
**Meaning:** A contained space built around one problem, with the goal, the tools and the obstacles visible or close by. Keeping unrelated objects out helps players understand what can matter.
**Usage:** "Show the locked exit as soon as they enter the puzzle room, so the goal is clear."
**Related:** puzzle gating (puzzle dependency chart), red herring, environmental puzzle, soft lock
**Plain:** A room with one riddle to solve, where everything you need is nearby.
**Simple:** Like an escape room: the locked door tells you the goal, and the things around you are your clues.

### puzzle gating (puzzle dependency chart)
**Meaning:** Planning which puzzle solutions unlock others, drawn as a diagram of steps and dependencies. It exposes long single chains, dead ends and moments where the player has nothing else to try.
**Usage:** "The dependency chart shows one bottleneck in act two, open a second puzzle branch."
**Related:** puzzle room, gating (ability gating, lock and key), point-and-click adventure, soft lock
**Plain:** A map of which riddle you must solve before you can try the next one.
**Simple:** Like a recipe chart: the dough must rise before baking, but you can chop the toppings any time.

### red herring
**Meaning:** A clue, object or path that looks relevant to a puzzle but isn't. Used sparingly it adds mystery, but if players can't tell it is useless they waste time and start doubting the real clues.
**Usage:** "Everyone thinks the painting is a clue, it's a red herring we should remove."
**Related:** puzzle room, signposting, environmental puzzle, playtesting
**Plain:** A false clue that sends you looking in the wrong place.
**Simple:** An impressive old chest that turns out to be just decoration while the key sits under the doormat.

### leap of faith
**Meaning:** A jump the player must take without seeing where it lands, usually because the camera doesn't show the destination. It is generally avoided unless the game hints clearly that something safe is below.
**Usage:** "That's a leap of faith, pull the camera out or put coins along the fall."
**Related:** camera framing, signposting, fall damage, trial-and-error gameplay
**Plain:** Jumping without being able to see if there is ground to land on.
**Simple:** Like hopping off a wall in the dark: you just have to hope there's no hole on the other side.

### spike pit (instant death hazard)
**Meaning:** A hazard that ends the attempt on contact. To be fair it should be clearly visible, have a forgiving collision shape and come with a nearby checkpoint, especially where players are still learning the jump.
**Usage:** "Shrink the spike hitbox a bit and move the checkpoint next to the pit."
**Related:** checkpoint, hitbox, moving hazard timing, forgiving collision
**Plain:** A trap that makes you start over as soon as you touch it.
**Simple:** Like "the floor is lava": one touch and you're out, so you need to see clearly where the lava is.

### moving hazard timing
**Meaning:** The cycle of saws, lasers, crushers and similar dangers, including warning, active and safe phases. Predictable rhythms let players read and pass them, and offsetting several cycles raises the challenge.
**Usage:** "The crushers drift out of sync after pausing, drive the timing from one game clock."
**Related:** spike pit (instant death hazard), telegraphing, game clock, difficulty curve
**Plain:** How moving traps repeat, so you can learn when it's safe to go.
**Simple:** Like jumping into a turning jump rope: you watch the swing, then move in at the right beat.

### secret room
**Meaning:** A hidden area off the main path, found through subtle hints such as a cracked wall, a draft or an odd gap. It rewards curiosity and should never hold anything required to finish the game.
**Usage:** "There's a secret room behind the waterfall, give it a faint sound cue."
**Related:** reward placement, collectible, signposting, loop vs dead end
**Plain:** A hidden place with a bonus for players who look carefully.
**Simple:** Like finding a loose floorboard with old coins under it.

### reward placement
**Meaning:** Deciding where loot, upgrades and collectibles go so that effort and curiosity pay off. Rewards can also pull players toward side paths or show off a move, and their value should match the difficulty of getting them.
**Usage:** "That climb takes five minutes for one coin, improve the reward placement."
**Related:** secret room, collectible, loop vs dead end, resource placement (health and ammo placement)
**Plain:** Putting prizes in the spots where players deserve to find them.
**Simple:** On a treasure hunt, the best prize sits where it was hardest to look.

### resource placement (health and ammo placement)
**Meaning:** Positioning health, ammunition and other supplies around expected fights: some before to prepare, some inside to force movement and some after to recover. It strongly affects difficulty without changing any enemy.
**Usage:** "Move the ammo to the far side so they have to push out of cover."
**Related:** encounter design, reward placement, pickup, dynamic difficulty adjustment
**Plain:** Choosing where players find healing and ammunition.
**Simple:** Like water stations in a marathon: where they stand decides when runners can recover.

### mid (middle control, map center)
**Meaning:** The central lane or area of a competitive map that links several routes. The team that holds it can see more, move between objectives faster and attack from more angles.
**Usage:** "We lost mid early, so they could split onto either site."
**Related:** map design (multiplayer map design), choke point, rotating between objectives (rotate timing), callouts (map location names)
**Plain:** The middle of the map. Whoever controls it can reach other places more easily.
**Simple:** Like the central hallway of a school: stand there and you can get to any classroom quickly.

### bombsite (objective site)
**Meaning:** A marked area in attack-and-defend shooters where attackers try to plant a device and defenders stop or defuse it. Its entrances, cover and sightlines decide how it can be taken and held.
**Usage:** "This bombsite has one entrance too few, it's almost impossible to take."
**Related:** map design (multiplayer map design), choke point, off-angle (common angles), rotating between objectives (rotate timing)
**Plain:** The spot on the map that one team attacks and the other protects.
**Simple:** Like the goal in soccer: one side tries to get something in there, the other guards it.

### rotating between objectives (rotate timing)
**Meaning:** Moving defenders or attackers from one objective to another, and the time that takes. Designers tune path lengths so help can arrive, but not so fast that a fake attack has no value.
**Usage:** "The rotate is so short that faking one site never pays off."
**Related:** bombsite (objective site), mid (middle control, map center), timing maps (first contact), level metrics testing (walk time)
**Plain:** Running from one important spot to another, and how long it takes.
**Simple:** A single lifeguard watching two pools: if the walk between them is long, help at the other pool comes too late.

### off-angle (common angles)
**Meaning:** A holding position slightly away from the spots attackers usually check and pre-aim. It gains the defender a moment of surprise, and map geometry with alcoves and props determines how many such positions exist.
**Usage:** "He was holding an off-angle next to the crate, nobody cleared it."
**Related:** sightline, bombsite (objective site), cover placement (half cover, full cover), callouts (map location names)
**Plain:** Waiting in a spot where the enemy doesn't expect you.
**Simple:** Hiding beside the door instead of behind the sofa, where everyone looks first.

### callouts (map location names)
**Meaning:** Short agreed names for places on a multiplayer map that teammates use to report enemies quickly. Distinct shapes, colors and signs help players invent clear names, and some games show them on screen.
**Usage:** "Give that red container a clear look, it'll end up as a callout."
**Related:** map design (multiplayer map design), weenie (visual magnet, landmark), ping system, voice chat
**Plain:** Nicknames for spots on a map so teammates can say quickly where an enemy is.
**Simple:** "He's at the fountain!" is much faster than describing which corner of which yard.

### timing maps (first contact)
**Meaning:** Charting how far each team can get in a given number of seconds from spawn, to find where they first meet. Designers move walls or spawns until neither side reaches key positions unfairly early.
**Usage:** "The timing map shows attackers hit the chokepoint before defenders can set up."
**Related:** level metrics testing (walk time), spawn point, choke point, rotating between objectives (rotate timing)
**Plain:** Working out where two teams will first run into each other after a match starts.
**Simple:** Two people walking toward each other from opposite ends of a street: their speeds decide where they meet.

### map overview image (radar image)
**Meaning:** A top-down picture of a map used as the base of the minimap, loading screens and planning tools. It is rendered or drawn to match world coordinates and shows walkable areas and levels clearly.
**Usage:** "Update the radar image, the new wall isn't on it."
**Related:** minimap, layout (level layout, top-down sketch), world coordinates, callouts (map location names)
**Plain:** A bird's-eye picture of the level, often shown in a corner of the screen.
**Simple:** Like the "you are here" map in a shopping mall.

### level metrics testing (walk time)
**Meaning:** Checking distances and sizes against movement: how many seconds a walk takes, how far a jump reaches, how tall cover must be. A test room with marked measurements lets designers verify these before building many levels.
**Usage:** "It's a forty second walk with nothing in it, shorten the road."
**Related:** level metrics, blockout, jump (jumping), walk speed and run speed
**Plain:** Measuring the level in terms of how long it takes your character to get around.
**Simple:** Like saying the shop is "five minutes on foot" rather than giving the distance in meters.

### greybox playtest
**Meaning:** Playing a level built only from plain blocks and placeholder objects to check layout, flow, difficulty and timing before art is made. Problems found now are cheap to fix.
**Usage:** "The greybox playtest showed nobody finds the side path, move it before art starts."
**Related:** blockout, playtesting, art lock (gameplay lock), placeholder asset
**Plain:** Trying out a level while it still looks like gray boxes, to see if it plays well.
**Simple:** Like taping a floor plan onto the ground and walking through it before any wall is built.

### art lock (gameplay lock)
**Meaning:** Milestones that freeze parts of a level. At gameplay lock, layout, paths and collision stop changing so artists can detail the level without losing work. Art lock comes later and freezes the visuals too. Changes after a lock need agreement.
**Usage:** "We hit gameplay lock on Friday, layout changes go through the lead from now on."
**Related:** greybox playtest, art pass, blockout, milestone
**Plain:** The points where first the shape and later the look of a level are declared final.
**Simple:** In a house, you stop moving walls before painting starts, and stop repainting before the guests arrive.

### collision blocking pass (clip pass)
**Meaning:** A step where designers add simple invisible collision over detailed scenery, smoothing stairs, ledges and clutter and closing gaps that lead out of bounds. Players then slide along surfaces instead of catching on them.
**Usage:** "Do a clip pass on the market stalls, I get stuck on every second crate."
**Related:** collision mesh, snagging (geometry snag), invisible wall, out of bounds
**Plain:** Adding unseen smooth shapes around objects so characters don't get stuck or fall through gaps.
**Simple:** Like laying a smooth ramp over a pile of cables so a cart rolls across without jolting.

### snagging (geometry snag)
**Meaning:** A character catching or stopping on a small edge, prop or seam in the collision while moving. It feels like a control bug and is fixed with simpler collision shapes, step-up logic or invisible ramps.
**Usage:** "You snag on the doorframe when sprinting through, round off the collision."
**Related:** collision blocking pass (clip pass), collision mesh, character controller, step offset
**Plain:** Your character gets caught on a tiny bit of the scenery and stops for no clear reason.
**Simple:** Like your sleeve catching on a door handle as you walk past.

### biome (themed region)
**Meaning:** A region of a game world with its own terrain, climate, plants, enemies, resources and music, such as desert or swamp. In generated worlds, values like temperature and moisture often decide which biome appears where.
**Usage:** "Iron only spawns in the mountain biome."
**Related:** procedural generation, world layout (region map planning), noise map, asset set
**Plain:** A part of the game world with its own look and inhabitants, such as a forest or a snowfield.
**Simple:** Like the themed areas of a zoo: walk into the polar section and the scenery and animals change together.

### world layout (region map planning)
**Meaning:** Planning where regions, settlements, roads, water and key locations sit in a large game world. Distances, difficulty order, sightlines to landmarks and travel shortcuts are decided here.
**Usage:** "In the world layout the hard swamp borders the starting village, add a river between them."
**Related:** open world, biome (themed region), weenie (visual magnet, landmark), fast travel
**Plain:** Drawing the big map of the game world and deciding what goes where.
**Simple:** Like planning a vacation route on a map so the sights come in a sensible order.

### interior design in games (interior layout)
**Meaning:** Arranging rooms and furniture for play: ceilings, doors and corridors are usually larger than real ones so the camera and character can move, while the space still has to look lived in and believable.
**Usage:** "Widen the hallway, the third person camera keeps clipping into the walls."
**Related:** camera collision, level metrics testing (walk time), environmental storytelling, set dressing
**Plain:** Furnishing indoor places so they look real but are still easy to move around in.
**Simple:** A stage living room has extra space between the furniture so the actors don't bump into it.

### town design (hub layout)
**Meaning:** Arranging a safe area's shops, quest givers, storage and exits so frequent errands take little walking, while the place still feels inhabited. Landmarks and consistent signs help players learn it.
**Usage:** "Put the blacksmith next to the storage chest, that trip gets made constantly."
**Related:** hub world, non-player character (NPC), weenie (visual magnet, landmark), fast travel
**Plain:** Planning a game town so the things you visit often are close together.
**Simple:** Like a good kitchen, where the things you use all day are within a few steps of each other.

### traversal flow (parkour line)
**Meaning:** The placement of ledges, walls, bars and gaps so moves chain into one continuous run without stopping. Spacing is tuned to jump and climb distances, and players must be able to read the line at speed.
**Usage:** "The parkour line breaks at that fence, add a crate so the vault connects."
**Related:** parkour system (freerunning), level metrics testing (walk time), momentum-based movement, affordance (level affordance)
**Plain:** Setting up obstacles so you can run, jump and climb through them smoothly.
**Simple:** Like stepping stones spaced to your stride: you cross without pausing to work out the next step.

### racetrack design (track layout)
**Meaning:** Shaping corners, straights, width, elevation and sightlines so racing is readable and offers overtaking chances and skill differences. It is tuned to the vehicle handling, since a great track for one car model can fail for another.
**Usage:** "Add a long straight before the hairpin to create an overtaking spot."
**Related:** checkpoint race layout, racing line, vehicle physics, rubber banding
**Plain:** Designing the road in a racing game so that driving it is fun and passing is possible.
**Simple:** A long straight followed by a tight bend invites a driver to brake later than the one in front.

### checkpoint race layout
**Meaning:** Placing gates or markers that racers must pass in order, which defines the route, stops illegal shortcuts and tracks positions and lap counts. Gates need to be wide enough and visible early.
**Usage:** "You can skip half the lap, add a checkpoint at the far bend."
**Related:** racetrack design (track layout), trigger volume, lap timer, respawn
**Plain:** Putting invisible or visible gates along a race so everyone has to drive the real route.
**Simple:** Like a charity run where you collect a stamp at each station to prove you went the whole way.

### level editor for players (in-game editor)
**Meaning:** A building tool shipped inside the game that lets players place pieces, set rules, test and share their own levels. It needs simpler controls than developer tools, limits on size and a check of uploaded content.
**Usage:** "Require creators to beat their own level in the editor before publishing."
**Related:** user-generated levels (community levels), modding, undo stack, content moderation
**Plain:** A tool inside the game that lets players make their own levels.
**Simple:** Like a box of building bricks included with the game, plus a shelf where others can try what you built.

### user-generated levels (community levels)
**Meaning:** Levels made and shared by players. The game or platform has to store them, let others search, rate and report them, and keep old creations working after updates change the rules.
**Usage:** "Sort community levels by completion rate and ratings, not only newest."
**Related:** level editor for players (in-game editor), content moderation, modding, difficulty of a level (challenge rating)
**Plain:** Levels that players build themselves and share with everyone else.
**Simple:** Like a recipe website: anyone can add a dish, and ratings help you find the good ones.

### difficulty of a level (challenge rating)
**Meaning:** An estimate of how hard a level is, based on designer judgment and on data such as completion rate, deaths, retries and time. It is used to order levels, spot spikes and match player-made content to skill.
**Usage:** "Level seven has triple the deaths of level eight, swap their order."
**Related:** difficulty curve, playtesting, game analytics, user-generated levels (community levels)
**Plain:** How hard a level is, often judged by how many players get through it.
**Simple:** Like hiking trails marked easy or hard, so you pick one you can finish.

### warm-up section (on-ramp)
**Meaning:** A short, low-risk stretch at the start of a level or session that lets players recall the controls or meet its new idea safely before it is tested for real.
**Usage:** "Give them a warm-up with one moving platform over solid ground before the chasm."
**Related:** pacing (level pacing), tutorial level, difficulty curve, onboarding
**Plain:** An easy beginning that gets you ready for the harder part.
**Simple:** Athletes jog and stretch before a race. A level lets you try a jump where falling doesn't hurt.

### finale level (climax)
**Meaning:** The last and most intense level or stretch, which combines skills and mechanics taught earlier and brings the story to a head. It usually avoids introducing complex new rules at the last moment.
**Usage:** "The finale should use the grapple and the dash together, they've learned both."
**Related:** pacing (level pacing), boss fight, difficulty curve, set piece
**Plain:** The big final level where everything you learned comes together.
**Simple:** Like the last act of a concert, where the whole band plays its biggest song.

### one-screen level (single-screen design)
**Meaning:** A level that fits entirely in the camera view, so the player sees all hazards, goals and tools at once and can plan. It suits puzzles and quick arcade challenges, with instant retries.
**Usage:** "Keep each one-screen level to a single new trick."
**Related:** puzzle room, arcade game, instant restart, camera framing
**Plain:** A whole level visible at once, without the view scrolling.
**Simple:** Like a board game: the whole playing field is on the table in front of you.

### procedural vs handmade levels
**Meaning:** Generated levels give variety and replay value at low cost per level, while handmade ones give precise control over pacing and story. Many games mix them, for example by assembling hand-built rooms in random order.
**Usage:** "Go hybrid: handmade rooms, procedural connections."
**Related:** procedural generation, roguelike, random seed, level designer
**Plain:** Levels can be built by a person one by one, or put together by rules and chance by the computer.
**Simple:** A tailored suit fits exactly. Mixing shirts and pants from a wardrobe gives many outfits with less work.

### level design document (LDD)
**Meaning:** A short plan for one level describing its goal, layout sketch, beats, encounters, teaching moments, mood and references. It lets the team agree before building and is updated as testing changes things.
**Usage:** "The level design document says this area teaches the grapple, so why is there none?"
**Related:** game design document, layout (level layout, top-down sketch), reference gathering (location research), level designer
**Plain:** A written plan of what a level should contain and how it should feel.
**Simple:** Like a storyboard and shopping list made before filming a scene.

### reference gathering (location research)
**Meaning:** Collecting photos, floor plans, maps and examples of real places or other designs before building a space. It gives believable scale and detail and a shared picture for designers and artists.
**Usage:** "Spend a day on reference gathering before you block out the harbor."
**Related:** mood board, art bible, level design document (LDD), blockout
**Plain:** Looking at real places and pictures first, so the game's version feels convincing.
**Simple:** An artist looks at photos of real lighthouses before drawing one, to get the stairs and railings right.
