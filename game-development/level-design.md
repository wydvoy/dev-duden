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
