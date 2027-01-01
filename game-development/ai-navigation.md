### behavior tree (BT)
**Meaning:** A hierarchical tree of nodes (selector, sequence, decorator, leaf) that AI agents traverse to decide actions; evaluative and reactive.
**Usage:** "The BT selector tries combat nodes first; if none are valid, it falls back to patrol behavior."
**Related:** selector, sequence, decorator, leaf node
**Plain:** A branching tree of steps that game characters walk through to decide what to do. Some branches try options in turn, others run steps in order, and the tree keeps re-checking as things change.
**Simple:** A guard asks: enemy nearby? Attack. Otherwise, heard a noise? Investigate. Otherwise, walk the usual patrol route.

### utility AI
**Meaning:** An AI planning approach that assigns utility scores to available actions; the highest-scoring action is executed each cycle.
**Usage:** "Utility AI scores each weapon swap; the rocket launcher has the highest utility at long range."
**Related:** action scoring, perception, decision budget, blackboard
**Plain:** A way for game characters to choose actions by giving each option a score for how useful it is right now. The highest-scoring action is picked each time the character decides.
**Simple:** A game character with low health rates "drink potion" above "attack" and drinks the potion.

### GOAP (Goal-Oriented Action Planning)
**Meaning:** A planning architecture that constructs a plan of actions to achieve a goal state; replans when the world changes.
**Usage:** "GOAP generates a 5-step plan to reach the flag carrier; the plan recomputes when spotted."
**Related:** action preconditions, world state, planning graph, heuristics
**Plain:** A way for game characters to build a sequence of actions that reaches a goal. When the world changes, the character makes a new plan.
**Simple:** A character wants to open a locked door: find key, walk over, unlock. If the key gets moved, it makes a new plan.

### navmesh (navigation mesh)
**Meaning:** A polygonal representation of walkable areas; agents find paths by steering across the mesh rather than waypoint graphs.
**Usage:** "The navmesh covers the entire level; agents cut corners and avoid off-mesh connections dynamically."
**Related:** walkable area, off-mesh link, pathfinding, agent radius
**Plain:** A map of where characters can walk, made of connected flat shapes covering the floor. Characters find routes by moving across these shapes instead of hopping between fixed points.
**Simple:** A game level's floor is covered in invisible tiles; characters stroll anywhere on them but never walk into walls or off cliffs.

### A* (A-star)
**Meaning:** A graph search algorithm that finds the lowest-cost path using a heuristic; combines actual cost from start and estimated cost to goal.
**Usage:** "A* on the navmesh generates a path waypoints; the coroutine follows them with obstacle avoidance."
**Related:** heuristic, cost function, open set, path smoothing
**Plain:** A search method that finds the cheapest route between two points. It adds the cost travelled so far to a guess of the remaining distance, checking the most promising routes first.
**Simple:** A delivery app picks the next street by adding how far you've driven to how far the destination still looks.

### steering (steering behaviors)
**Meaning:** Local movement logic (seek, flee, arrive, wander) that produces gradual velocity changes for autonomous agents.
**Usage:** "Steering behaviors make the unit Arrive at the target position; smooth deceleration avoids overshoot."
**Related:** velocity, angular rotation, obstacle avoidance, kinematic agent
**Plain:** Small movement rules such as seek, flee, arrive and wander nudge a game character's speed and direction a little each moment, so it moves toward or away from things smoothly instead of snapping.
**Simple:** A sheepdog in a game trots toward the gate, then slows down gently as it gets close, so it stops right at the gate.

### perception
**Meaning:** The AI's representation of the world state; includes sight, hearing, and distance checks that influence decision-making.
**Usage:** "Perception checks the line-of-sight cone; the guard loses the player when the angle exceeds 45 degrees."
**Related:** sense organs, field-of-view, memory, stimuli
**Plain:** A game character's sense of the world: checks of what it can see, what it can hear and how far things are. These checks shape what it decides to do next.
**Simple:** A museum guard in a game hears a footstep behind a statue, turns, and walks over to look.

### spawning / director logic
**Meaning:** Scripted or rules-based systems that control when, where, and what entities appear in the world; often tied to player progress or difficulty.
**Usage:** "The director spawns a horde when the player reaches the midpoint; the count scales with player count."
**Related:** encounter design, difficulty ramp, pool management, wave spawn
**Plain:** Rules that decide when, where and which characters or objects appear in a game world, often based on how far the player has got or how hard the game should be.
**Simple:** You open the last door in a level, and a swarm of zombies suddenly pours out from the alley ahead.

### blackboard
**Meaning:** A key-value data store shared between AI agents; used for communication and state sharing across the decision-making system.
**Usage:** "The blackboard stores the player's last known position; all AI agents read from it when deciding to chase."
**Related:** key-value, state sharing, perception, decision making
**Plain:** A shared notepad of named values that several game characters can read and write. They use it to pass information to each other while deciding what to do.
**Simple:** One guard spots you and writes your spot on a shared board; every other guard reads it and comes running there.

### flocking / boids
**Meaning:** A simulation of coordinated group movement using simple local rules (separation, alignment, cohesion) for each agent.
**Usage:** "Boids flock around the player; separation prevents crowding while cohesion keeps the group together."
**Related:** separation, alignment, cohesion, local rules
**Plain:** Group movement built from three simple rules each member follows: don't crowd your neighbors, head the same way as them, and stay near the group.
**Simple:** A flock of birds swirls around a tree; no bird leads, yet they turn together and never bump.

### behavior tree services
**Meaning:** Nodes that tick every frame regardless of the BT traversal; used for continuous checks (e.g., health, distance).
**Usage:** "The health service node ticks every BT frame; if HP < 20%, the selector transitions to flee."
**Related:** BT traversal, selector, sequence, continuous check
**Plain:** Nodes in a behavior tree (a branching chart of a character's choices) that keep running regular checks, like health or distance, separately from the step-by-step choosing.
**Simple:** While a game soldier is busy patrolling, a little helper keeps glancing at its health bar and shouts when it gets low.

### inverted behavior tree
**Meaning:** A behavior tree that evaluates from leaves to root; commonly used for AI that reacts to stimuli rather than plans ahead.
**Usage:** "The inverted BT reacts to gunfire; the leaf node detects sound and triggers the selector."
**Related:** BT traversal, selector, stimulus response, reactive AI
**Plain:** A behavior tree (a branching chart of choices) that is checked from the small end points up to the top, so the character reacts to what it senses rather than planning ahead.
**Simple:** A game deer hears a twig snap; that sound alone sets off its whole reaction, and it bolts.

### decision making / choice architecture
**Meaning:** The systematic approach AI uses to choose between multiple available actions; can combine BT, utility, and GOAP.
**Usage:** "The decision architecture combines BT for high-level planning and utility for moment-to-moment action choice."
**Related:** AI planning, action selection, priority, strategy combination
**Plain:** The overall way a game character picks one action from several options. It can mix different methods, such as a branching chart of choices, scores for each option, or a planner.
**Simple:** A game knight weighs three options: attack, heal or run. It picks one each moment based on what is happening.

### AI constraint
**Meaning:** A limitation or rule that restricts an AI's available actions or decisions (e.g., range, cooldown, resource cost).
**Usage:** "The AI constraint limits shooting to within 50 units and when the weapon cooldown has expired."
**Related:** range check, cooldown, resource cost, action restriction
**Plain:** A rule that limits what a game character is allowed to do, such as how far it can reach, how long it must wait between uses, or what an action costs.
**Simple:** A game archer sees you far away but won't shoot until you step closer and its bow is ready again.

### fear / panic behavior
**Meaning:** AI state where the agent prioritizes escape or self-preservation over aggressive actions.
**Usage:** "When fear state triggers, the enemy drops its weapon and flees toward the nearest exit."
**Related:** emotional state, panic, flee, survival behavior
**Plain:** A mode in which a game character cares most about escaping and staying alive, putting that ahead of attacking.
**Simple:** A goblin with almost no health drops its club and sprints for the cave instead of fighting.

### path following
**Meaning:** The process of following a computed path waypoint list with smoothing and obstacle avoidance.
**Usage:** "Path following uses steering to stay on the navmesh corridor; the agent corrects deviation each frame."
**Related:** waypoint list, corridor, steering, obstacle avoidance
**Plain:** A game character moves along a planned route of points, smoothing the turns and stepping around things in its way.
**Simple:** A delivery robot in a game follows its route through town, rounding corners smoothly and sidestepping a parked cart.

### off-mesh link
**Meaning:** A special navigation link that allows agents to transition between navmesh areas via actions like jumping, climbing, or crawling.
**Usage:** "The off-mesh link lets the player jump across the gap; the agent initiates the jump animation automatically."
**Related:** navmesh, jump, climb, transition
**Plain:** A special connection between two walkable areas of a level that tells game characters they can cross by jumping, climbing or crawling, not just walking.
**Simple:** A game cat reaches the gap between two rooftops and leaps across, because the game marked that spot as jumpable.

### navigation mesh baking
**Meaning:** The process of generating a navmesh from the level geometry; typically done at build time or when geometry changes.
**Usage:** "Navmesh baking takes 2 minutes for the outdoor level; the result is stored as a .nav file."
**Related:** build time, geometry changes, navmesh file, offline processing
**Plain:** Automatically working out a map of where characters can walk, from the shape of the level. This is usually done before the game ships, or again when the level changes.
**Simple:** You build a castle level; the editor scans every floor and stair and colors in where guards can walk.

### AI debugging / visualization
**Meaning:** Tools and visualization modes that show AI decision paths, perception cones, and navmesh boundaries during development.
**Usage:** "AI debugging draws the perception cone in the scene view; we can see what the guard can actually see."
**Related:** debug visualization, perception cone, navmesh overlay, Gizmos
**Plain:** Tools that draw a game character's thinking on screen while the game is being made: the route it plans, what it can see, and where it can walk.
**Simple:** A game maker turns on a view mode and sees a colored cone showing exactly where the guard is looking.

---
### finite state machine (FSM)
**Meaning:** AI organized as discrete states with guarded transitions, where the current state decides behavior until a transition fires.
**Usage:** "The guard FSM goes Idle to Suspicious to Combat; the transition guards check perception memory."
**Related:** hierarchical FSM, state transitions, guard conditions, behavior states
**Plain:** A game character's behavior split into separate modes, like idle or attacking. The current mode controls what it does until a condition switches it to another mode.
**Simple:** A guard stands idle, hears a noise and switches to searching, then spots you and switches to fighting.

### hierarchical state machine (HSM)
**Meaning:** A state machine nested into superstates, so common behavior (locomotion, reactions) is shared instead of duplicated per leaf state.
**Usage:** "Hierarchical states put locomotion in a superstate; combat and patrol both inherit it."
**Related:** FSM, superstate, nested states, transition inheritance
**Plain:** A state machine (a set of modes a character switches between) where modes are grouped inside bigger parent modes, so shared behavior like walking is written once and reused.
**Simple:** A soldier's patrol mode and fight mode both sit inside one 'on foot' mode, so both get the same walking.

### selector node (behavior tree fallback node)
**Meaning:** A behavior-tree composite that runs children left to right until one succeeds, expressing priority-ordered alternatives.
**Usage:** "The selector tries Flee, then Attack, then Patrol; first success wins."
**Related:** sequence node, behavior tree, priority order, composite nodes
**Plain:** A part of a behavior tree (a branching chart of choices) that tries its options in priority order, left to right, and stops at the first one that works.
**Simple:** A game rabbit tries to hide; no bush nearby, so it tries running; that works, so it stops trying.

### sequence node (behavior tree)
**Meaning:** A behavior-tree composite that runs children in order and succeeds only if every child succeeds, expressing do-this-then-that plans.
**Usage:** "Sequence node: Aim, Fire, Reload; any failure aborts the whole branch."
**Related:** selector node, composite nodes, abort conditions, behavior tree
**Plain:** A part of a behavior tree (a branching chart of choices) that runs its steps in order and only succeeds if every step succeeds; one failure stops it.
**Simple:** A chef in a game chops, cooks, then plates. If the chopping fails, the meal is never cooked.

### decorator node (behavior tree condition / inverter)
**Meaning:** A wrapper node modifying a child's result or gating it on a condition, such as inverters, repeaters, and cooldowns.
**Usage:** "A cooldown decorator on Shoot stops the tree spamming the fire task every tick."
**Related:** behavior tree services, condition nodes, inverter, repeater decorators
**Plain:** A wrapper in a behavior tree (a branching chart of choices) that changes one step's result or only allows it under a condition, such as flipping the result, repeating it or adding a wait.
**Simple:** A game turret may fire, but a wrapper makes it wait two beats between shots instead of firing nonstop.

### hierarchical task network (HTN)
**Meaning:** A planner that decomposes compound tasks into primitive actions using methods, choosing decompositions whose preconditions hold.
**Usage:** "HTN plans the heist: case the vault, cut power, crack the safe, exfiltrate; methods pick the subtasks."
**Related:** GOAP, planner, task decomposition, methods
**Plain:** A planner that breaks big jobs into smaller ones until only simple actions remain. It picks a way of breaking each job down whose starting conditions are true.
**Simple:** A game thief's job 'rob the bank' splits into sneak in, open the safe, grab the gold and escape.

### planner preconditions and effects
**Meaning:** For planning AI, the world facts an action requires before running and the facts it produces afterward.
**Usage:** "The planner can't pick Reload; its precondition, ammo in reserve, is false."
**Related:** GOAP, HTN, world state, action model
**Plain:** For a planning game character, each action lists what must be true before it can run and what becomes true after it runs.
**Simple:** A game cook can't choose 'bake bread' because there is no flour; after 'buy flour', baking becomes possible.

### consideration / response curve (utility scoring)
**Meaning:** Utility AI inputs mapped through response curves to scores, so distance, health, or ammo influence choices nonlinearly.
**Usage:** "The response curve makes Flee spike only below 30 percent health; linear scoring felt wrong."
**Related:** utility AI, scoring curves, inertia bonus, decision architecture
**Plain:** In score-based game decisions, each input like distance, health or ammo is passed through a curve that turns it into a score, so it can matter a lot more at some values than others.
**Simple:** A game wolf barely thinks about running while healthy, but once badly hurt, the urge to flee shoots up fast.

### inertia bonus and hysteresis in AI choice
**Meaning:** A bias favoring the current choice so AI does not thrash between near-equal options every tick.
**Usage:** "Inertia bonus stopped the guard flip-flopping between two equally tempting patrol points."
**Related:** utility AI, hysteresis, choice stability, scoring
**Plain:** A small extra preference for the option a game character already chose, so it doesn't keep flipping between two choices that score almost the same.
**Simple:** A guard picks the left hallway and sticks with it, instead of turning back and forth between two equally good hallways.

### sensory memory (short- and long-term stimulus memory)
**Meaning:** Remembering perceived stimuli, decaying over time, so an agent acts on where a target was, not only where it is.
**Usage:** "Sensory memory holds the last known position for 8 seconds while the guard investigates."
**Related:** perception, last known position, stimulus decay, investigation
**Plain:** A game character remembers what it noticed, and the memory fades over time, so it can act on where a target was, not only where it is now.
**Simple:** You duck behind a wall; the guard still walks to where it last saw you, then slowly forgets.

### hearing stimulus and noise events
**Meaning:** Sound-based perception events with radius and intensity, attenuated by walls and state, feeding suspicion and investigation.
**Usage:** "Sprinting emits hearing stimuli at 15 meters; crouch-walking barely registers."
**Related:** perception, noise radius, stealth states, stimulus intensity
**Plain:** Sound events in a game that spread out a certain distance with a certain loudness, muffled by walls, and make nearby characters suspicious or go look.
**Simple:** You run on gravel and a guard down the hall turns; you tiptoe instead and nobody notices.

### vision cone (field of view, FOV perception)
**Meaning:** The angular and distance limits of agent vision, combined with line-of-sight checks to decide visibility.
**Usage:** "Widen the vision cone FOV to 120 degrees; players kept walking into the blind spot edge."
**Related:** line of sight, peripheral vision, perception cone, detection
**Plain:** The limits of how wide and how far a game character can see, combined with a check that nothing blocks the view.
**Simple:** You sneak behind a guard, just outside the wedge in front of its face, and it never sees you.

### line of sight (LOS check)
**Meaning:** An unobstructed straight-line test, usually a raycast, confirming an agent can actually see a target with no wall between.
**Usage:** "LOS raycast says blocked behind the pillar; the guard correctly lost the target."
**Related:** vision cone, occlusion check, raycast perception, visibility
**Plain:** A test of whether a straight line from a character to its target is clear, so it can really see the target with no wall in between.
**Simple:** You hide behind a pillar; the guard looks right at it, but the pillar blocks the view, so you're safe.

### last known position (LKP)
**Meaning:** The most recent confirmed location of a target, used by agents to search when visual contact is lost.
**Usage:** "Guard reached the last known position, looked around, then gave up back to patrol."
**Related:** sensory memory, investigation behavior, search behavior
**Plain:** The last place a game character was sure its target was. The character goes there to search after losing sight of the target.
**Simple:** You vanish around a corner; the guard runs to that corner and looks around for you.

### investigation behavior (search after losing target)
**Meaning:** Behavior where an agent moves to a stimulus or last known position and scans, before returning to its default task.
**Usage:** "Investigation behavior sends the guard to the noise point; he finds nothing and resets."
**Related:** last known position, alert escalation, patrol, stimulus
**Plain:** Behavior where a game character goes to a noise or to where it last saw someone, looks around, and then returns to its usual job.
**Simple:** A guard hears a vase break, walks over, finds nothing, shrugs and goes back to its rounds.

### alert level escalation (unaware / suspicious / combat)
**Meaning:** Graded awareness states that rise with stimuli: unaware ignores, suspicious investigates, combat engages.
**Usage:** "Alert level rose to suspicious on the glimpse; full combat needs a confirmed sighting."
**Related:** detection meter, stealth states, perception memory, investigation
**Plain:** Steps of awareness that rise as a game character notices more: unaware characters ignore things, suspicious ones go look, and those in combat fight.
**Simple:** A guard glimpses a shadow and walks over to check; only when it clearly sees you does it start shooting.

### detection meter (awareness fill)
**Meaning:** A fill rate based on distance, angle, and visibility that gradually raises awareness instead of instant spotting.
**Usage:** "Detection meter fills faster up close; the stealth tuning lives in those rates."
**Related:** alert escalation, vision cone, peripheral detection, stealth tuning
**Plain:** A gauge that fills up over time, faster when you are closer, more in view or easier to see, so a game character notices you gradually instead of instantly.
**Simple:** A bar over the guard's head fills slowly as you creep past far away, but races up when you walk close.

### target selection and threat scoring
**Meaning:** Choosing which enemy to engage by scoring threats (damage dealt, distance, danger to self or allies) and picking the highest.
**Usage:** "Threat scoring makes the tank pick the rogue who just backstabbed the healer."
**Related:** utility AI, focus target, priority scoring, combat positioning
**Plain:** A game character picks which enemy to fight by scoring each one, for things like damage dealt, distance and danger to itself or its friends, then picking the highest score.
**Simple:** A game knight ignores the far-off archer and turns on the thief who just stabbed its healer friend.

### focus target (shared squad target)
**Meaning:** A target designated by a leader or squad system so multiple agents coordinate fire and movement on one enemy.
**Usage:** "Squad focus target lets the whole squad suppress the same doorway."
**Related:** target selection, squad AI, coordination, suppression
**Plain:** One enemy is marked by a leader or squad system so several game characters aim and move against the same target together.
**Simple:** A squad leader points at one goblin, and all four soldiers turn and fire at that same goblin.

### cover selection (scoring cover points)
**Meaning:** Choosing a cover position by scoring nearby cover points for enemy direction, distance, and escape routes.
**Usage:** "Cover selection scored the crates highest; the soldier peek-fires from behind them."
**Related:** peek behavior, combat positioning, point scoring, suppression
**Plain:** A game character chooses where to take shelter by scoring nearby hiding spots on direction to the enemy, distance and ways to escape.
**Simple:** Under fire, a game soldier picks the stack of crates facing the enemy with a back door nearby, and crouches there.

### peek behavior (cover peeking)
**Meaning:** Briefly exposing from cover to observe or shoot, then returning, timed by cooldowns and threat state.
**Usage:** "Peek behavior every 2 seconds; peek too often and the player just pre-aims the corner."
**Related:** cover selection, suppression fire, exposure timing
**Plain:** A game character briefly leans out from shelter to look or shoot, then ducks back, with timing set by waits and how dangerous things are.
**Simple:** A soldier behind a wall leans out, fires twice, then ducks back before you can aim at it.

### suppression fire behavior
**Meaning:** Firing at a position to pin enemies in cover rather than necessarily to hit them, used by squads to advance safely.
**Usage:** "Suppression fire pins the rifleman while the assault pair flanks through the alley."
**Related:** squad AI, cover behavior, focus target, battlefield roles
**Plain:** Shooting at a spot to keep enemies hiding behind shelter, not always to hit them, so teammates can move up more safely.
**Simple:** One game soldier keeps firing at a window so the enemy stays down, while two friends run around the side.

### flanking and positioning AI
**Meaning:** Combat movement that seeks angles on the target, spreads out, or takes advantageous positions instead of clustering in front.
**Usage:** "Flanking logic reserves the side door for the second trooper so they don't stack."
**Related:** combat positioning, formation, steering, separation
**Plain:** Fighting movement where game characters look for angles on the target, spread out or take better spots instead of bunching up in front.
**Simple:** Two game soldiers split up; one comes through the front door while the other sneaks in the side door.

### kiting behavior (ranged spacing AI)
**Meaning:** Ranged agents maintaining a preferred distance band, backing away when approached and closing when too far.
**Usage:** "Kiting keeps the archer at 18 meters; too-close triggers a blink away."
**Related:** preferred range, spacing behavior, ranged AI, retreat threshold
**Plain:** Game characters that attack from a distance keep a preferred gap: they back away when you come close and move in when you get too far.
**Simple:** You charge at a game archer; it backs off, still shooting. You retreat, and it follows to stay in range.

### flee / rout threshold (morale-based retreat)
**Meaning:** Agents break and flee when morale or health crosses a threshold, softened by allies nearby and leader presence.
**Usage:** "Rout threshold at half health; the captain alive nearby holds the line longer."
**Related:** morale, panic behavior, retreat, berserk threshold
**Plain:** Game characters give up and run once their courage or health drops below a set point. Nearby friends or a leader help them hold out longer.
**Simple:** Goblins fight until half are hurt; when their chief falls, the rest scatter and run away.

### obstacle avoidance (whisker / feeler steering)
**Meaning:** Steering casts short feelers ahead and steers away from obstacles the navmesh path does not already avoid.
**Usage:** "Whisker avoidance saved the chargers from spearing the market stalls mid-path."
**Related:** steering behaviors, local avoidance, RVO, path following
**Plain:** A game character sends out short invisible feelers ahead and steers away from anything they touch that its planned route did not already avoid.
**Simple:** A charging game horse's whiskers brush a fruit stand ahead, so it swerves around the stand instead of crashing through.

### crowd avoidance (RVO / ORCA local avoidance)
**Meaning:** Reciprocal velocity avoidance letting many agents negotiate collisions locally without central coordination.
**Usage:** "ORCA local avoidance untangled the evacuation crowd at the door bottleneck."
**Related:** obstacle avoidance, separation steering, crowd simulation, velocity obstacles
**Plain:** Many game characters each adjust their own speed and direction, expecting others to share the effort, so they avoid bumping without one boss directing them.
**Simple:** A crowd squeezes through a single doorway in a game; each person slows or shifts a bit, and nobody collides.

### path smoothing (funnel / string pulling)
**Meaning:** Simplifying a corridor path from a navmesh into straight segments agents can follow directly, cutting corners safely.
**Usage:** "Funnel smoothing cut twelve waypoints to three; movement stopped looking robotic."
**Related:** path following, navmesh corridor, string pulling, waypoint reduction
**Plain:** Turning a zigzag route made of many points into a few straight lines a character can walk directly, cutting corners where it is safe.
**Simple:** Instead of a game character zigzagging tile by tile across a room, it walks one straight line to the door.

---
### navigation cost field (traversal cost)
**Meaning:** Per-area traversal cost biasing paths toward preferred routes and away from danger, water, or steep ground.
**Usage:** "Navigation cost field makes squads prefer the covered alley over the open plaza."
**Related:** navmesh baking, pathfinding cost, dynamic obstacles, preferred routes
**Plain:** Each area of a game map gets a cost for crossing it, so characters pick routes that avoid danger, water or steep ground when they can.
**Simple:** Game soldiers take the longer shaded alley instead of crossing the open square where snipers could see them.

### dynamic obstacle carving (navmesh carving)
**Meaning:** Cutting holes or updating navigation meshes at runtime when doors close or geometry moves, so agents do not path through blockers.
**Usage:** "Dynamic obstacle carving seals the gate in the navmesh when it closes; agents reroute."
**Related:** navmesh, off-mesh links, runtime replanning, obstacle avoidance
**Plain:** While the game runs, the map of walkable ground is updated when a door closes or an object moves, so characters don't try to walk through it.
**Simple:** A gate slams shut in a game; the guards instantly pick another way around instead of walking into the bars.

### partial path handling (unreachable target fallback)
**Meaning:** When no complete path exists, accepting the closest reachable point and reporting partial success to the behavior.
**Usage:** "Partial path handling sends the medic to the nearest reachable cover instead of freezing."
**Related:** path following, stuck detection, unreachable targets, fallback behavior
**Plain:** When there's no full route to a target, a game character goes to the closest point it can reach and tells its decision-making it only partly succeeded.
**Simple:** A game medic can't reach a soldier on a cliff, so it runs to the cliff's edge instead of standing frozen.

### stuck detection and unblock behavior
**Meaning:** Detecting an agent making no progress toward its goal and applying recovery: sidestep, jump, reverse, or replan.
**Usage:** "Stuck detection nudged the carrier around the crate; without unblock behavior it pushed forever."
**Related:** partial path handling, path replanning, obstacle avoidance, recovery behaviors
**Plain:** Noticing that a game character is no longer getting closer to its goal and trying a fix, such as stepping sideways, jumping, backing up or planning a new route.
**Simple:** A game cart keeps pushing against a crate; the game notices, backs it up, and steers it around.

### staggered AI updates (LOD ticking)
**Meaning:** Spreading expensive perception and planning updates across frames by distance and relevance instead of every agent every tick.
**Usage:** "Staggered AI updates tick distant squads every sixth frame; combat actors stay full rate."
**Related:** AI tick cost, distance LOD, perception scheduling, frame budgets
**Plain:** Spreading costly checks like looking around and planning across several frames, updating far-away or less important game characters less often than every moment.
**Simple:** Enemies near you react instantly, while soldiers across the map only think again every few moments, and no one notices.

### rubber-banding AI (difficulty catch-up)
**Meaning:** Dynamically adjusting AI speed or skill to keep racers or opponents competitive, easing off when ahead and pressing when behind.
**Usage:** "Rubber-banding AI in the arcade racer keeps the pack together; racers feel the catch-up as aggression."
**Related:** dynamic difficulty, racing AI, pacing, player catch-up mechanics
**Plain:** Changing computer opponents' speed or skill during play to keep the race close: easing off when they lead and pushing harder when they trail.
**Simple:** In a kart race you pull far ahead, and the computer karts suddenly speed up to catch you.

### AI director pacing (dynamic intensity director)
**Meaning:** A system pacing encounters by spawning, resting, and escalating pressure based on player state and recent intensity.
**Usage:** "AI director pacing gives breathers after a horde before the next wave lands."
**Related:** spawning director logic, intensity curves, wave management, pacing
**Plain:** A system that controls the pace of a game by adding enemies, giving quiet breaks and raising pressure, based on how the player is doing and how intense things were recently.
**Simple:** After a wild zombie wave, the game gives you a calm minute to heal before the next one arrives.

### racing line (optimal path for racing AI)
**Meaning:** The fastest drivable trajectory through corners, precomputed or optimized per track for racing agents to follow.
**Usage:** "Racing line apex markers let CPU cars brake late without cutting corners into walls."
**Related:** path following, vehicle AI, waypoint racing, speed control
**Plain:** The fastest path a car can drive through a track's corners, worked out ahead of time or tuned per track, for computer drivers to follow.
**Simple:** Computer cars swing wide before each bend, cut close at the middle, and exit wide, like a pro driver.

### aggro (threat, enmity)
**Meaning:** Which target a hostile NPC is focused on, decided by perception or by threat values that actions like damage, healing and taunts generate. Pulling and holding aggro is central to tank roles in group combat.
**Usage:** "The healer keeps pulling aggro; lower the threat that heals generate."
**Related:** NPC, perception system, tank, AI targeting
**Plain:** Whether an enemy in a game is angry at you and chasing you, and the hidden score that decides which player it attacks.
**Simple:** Like a guard dog that chases whoever annoyed it most, until someone else annoys it more.

### NPC (non-player character)
**Meaning:** Any character controlled by the game rather than a human player, from shopkeepers and quest givers to enemies and companions. Their behaviour comes from AI systems such as state machines, behaviour trees and navigation.
**Usage:** "The vendor NPC needs a schedule so it closes the shop at night."
**Related:** behavior tree, pathfinding, dialogue system, aggro
**Plain:** NPC (non-player character) is any character in a game controlled by the computer instead of a person.
**Simple:** Like the extras and shopkeepers in a theme park show, following a script while visitors wander through.

### pathfinding
**Meaning:** Finding a route for an agent from one point to another through a level while avoiding obstacles, usually by running a search such as A* over a navmesh or grid, then smoothing and following the path.
**Usage:** "Pathfinding fails because the bridge isn't connected to the navmesh."
**Related:** navmesh (navigation mesh), A* (A-star), steering, NPC
**Plain:** How a game works out a route for a character to walk from where it is to where it wants to go without bumping into walls.
**Simple:** Like a satnav planning a route through streets around closed roads.

### environment query (EQS, spatial query for AI)
**Meaning:** An AI technique, formalised in Unreal's Environment Query System, that generates candidate points or actors around an agent, scores them with tests such as distance, visibility and path length, and returns the best one, for example a cover spot or flank position.
**Usage:** "The EQS for cover scores points by distance to player and line of sight; weight the LOS test higher."
**Related:** utility AI, line of sight (LOS check), tactical pathfinding, behavior tree (BT)
**Plain:** A way for a game character to pick a good spot by checking many nearby places against rules, like 'hidden from the player' and 'close by', and choosing the best.
**Simple:** Like choosing a picnic spot by checking several patches for shade, flat ground and distance from the car.

### flow field pathfinding (vector field navigation)
**Meaning:** A pathfinding method that computes, once per goal, a grid where each cell stores the direction toward the target, usually from a Dijkstra cost field; any number of units can then follow the arrows, which suits RTS crowds heading to one destination.
**Usage:** "With 2,000 units going to the same rally point, a flow field is way cheaper than 2,000 A* queries."
**Related:** pathfinding, A* (A-star), flocking / boids, crowd avoidance (RVO / ORCA local avoidance)
**Plain:** A way to guide many game units at once by painting the whole map with arrows that point toward the goal, so each unit just follows the arrow it stands on.
**Simple:** Like a festival with signs at every corner pointing to the main stage, so the whole crowd finds it without maps.

### fog of war
**Meaning:** A mechanic, common in strategy games, that hides map areas and enemy units outside the vision range of a player's units; usually implemented as a visibility grid or texture updated from unit sight radii and line of sight.
**Usage:** "Fog of war updates on a 64 by 64 grid every 200 ms; enemy units outside it aren't even sent to the client."
**Related:** line of sight (LOS check), minimap (overview map), vision cone (field of view, FOV perception), interest management
**Plain:** A game feature that hides parts of the map you can't currently see, so you only know what your own units are close enough to spot.
**Simple:** Like a dark house where you only see the rooms where someone is holding a flashlight.

### influence map
**Meaning:** A grid or graph laid over the game world where each cell holds values spread from units or events, such as threat, control or danger, that decay with distance; AI reads it to pick safe paths, front lines or attack targets.
**Usage:** "Add enemy turret ranges to the threat influence map so the scouts route around them."
**Related:** tactical pathfinding, utility AI, flow field pathfinding (vector field navigation), heat map
**Plain:** A hidden map that shows how strong each side is in every area, which game AI uses to decide where it's safe and where the danger is.
**Simple:** Like a weather map where dark red patches show storms, so you plan your drive around them.

### minimax and alpha-beta pruning (game tree search)
**Meaning:** Minimax searches a tree of possible moves in a two-player turn-based game, assuming each side plays its best reply; alpha-beta pruning skips branches that cannot change the result, giving the same answer far faster.
**Usage:** "The chess AI does minimax to depth 6 with alpha-beta, and move ordering makes the pruning actually work."
**Related:** Monte Carlo tree search (MCTS), depth-first search (DFS), heuristic, evaluation function
**Plain:** A way for a computer opponent to pick moves in turn-based games by imagining your best answers to each move, and skipping options that clearly can't be better.
**Simple:** Like a chess player thinking: if I move here, you'd take my queen, so forget that move and check the others.

### navmesh agent settings (agent radius, height, step height)
**Meaning:** The size and movement parameters of a navigating character type, such as radius, height, maximum step height and slope, used to bake a navmesh and to follow paths; different agent sizes usually need separate navmeshes.
**Usage:** "The ogre needs its own agent radius; on the default navmesh it walks into doorways it can't fit."
**Related:** navmesh (navigation mesh), pathfinding, off-mesh link, character controller
**Plain:** The size and climbing ability of a game character, used to work out where it can walk, so a big monster doesn't try to squeeze through a tiny gap.
**Simple:** Like giving a moving van's height and width to a route planner so it avoids low bridges and narrow alleys.

### Recast and Detour (navmesh library)
**Meaning:** A widely used open-source navigation library: Recast builds navmeshes by voxelising level geometry and extracting walkable polygons, and Detour queries them for pathfinding, string pulling and crowd steering; several major engines build on it.
**Usage:** "Our navmesh is Recast under the hood, so tweak cell size and walkable climb before blaming the AI."
**Related:** navmesh (navigation mesh), pathfinding, runtime navmesh generation (tiled navmesh), crowd avoidance (RVO / ORCA local avoidance)
**Plain:** A free, widely used toolkit that works out where game characters can walk in a level and then finds routes through it.
**Simple:** Like a surveyor who maps every walkable path in a park, plus a guide who uses that map to give directions.

### attack token system (kung-fu circle)
**Meaning:** A combat AI technique that limits how many enemies may attack the player at once by handing out a small number of attack tokens; enemies without a token circle, taunt or wait, which keeps fights readable and fair.
**Usage:** "Only two attack tokens on Normal; the other grunts should strafe at mid range until one frees up."
**Related:** squad AI (squad tactics), AI director, utility AI, game feel
**Plain:** A rule that only lets a few enemies attack you at the same moment, while the rest wait their turn, so fights feel exciting but not unfair.
**Simple:** Like an action movie where the thugs politely attack the hero one or two at a time.

### squad AI (squad tactics)
**Meaning:** AI where a group of agents coordinates as a unit, sharing knowledge and assigning roles such as suppress, flank or advance, often through a squad-level planner or blackboard above each member's own behaviour.
**Usage:** "The squad blackboard assigns one flanker; right now all four guys try to flank at once."
**Related:** blackboard, attack token system (kung-fu circle), behavior tree (BT), tactical pathfinding
**Plain:** Game enemies that work together as a team, with different jobs like covering fire or sneaking around the side, instead of each acting alone.
**Simple:** Like a football team where one player blocks, one passes and one runs, instead of everyone chasing the ball.

### companion AI (buddy AI)
**Meaning:** AI for a friendly character that accompanies the player, handling following, staying out of the way, helping in combat and reacting to the player's actions, while avoiding frustrations such as blocking doorways or alerting enemies.
**Usage:** "Make the companion teleport behind the player if it's off screen and stuck, nobody wants an escort mission."
**Related:** NPC (non-player character), pathfinding, behavior tree (BT), squad AI (squad tactics)
**Plain:** The computer control behind a friendly character who travels with you in a game, helping out without getting in your way.
**Simple:** Like a good hiking buddy who keeps pace, hands you water and never stands in the middle of the narrow trail.

### task node (behavior tree leaf, action node)
**Meaning:** A leaf node in a behavior tree that performs actual work, such as moving to a location, playing an animation or waiting, and reports success, failure or running back to its parent composite node.
**Usage:** "Write a custom task node for reloading; it returns running until the montage finishes."
**Related:** behavior tree (BT), selector node (behavior tree fallback node), sequence node (behavior tree), decorator node (behavior tree condition / inverter)
**Plain:** The parts at the very ends of a game character's decision tree that actually do something, like walk, attack or wait, then report whether it worked.
**Simple:** Like the actual chores on a to-do list, such as 'buy milk', as opposed to the headings that organise them.

### LLM-powered NPCs (generative AI characters)
**Meaning:** Non-player characters whose dialogue or decisions are generated at runtime by a large language model, usually given a persona, memory and game-state context, and constrained by guardrails and scripted hooks to keep them on topic and on budget.
**Usage:** "The LLM-powered NPC can chat freely, but quest state changes only go through tool calls we validate."
**Related:** large language model (LLM), NPC (non-player character), dialogue system (dialogue tree, branching dialogue), guardrails
**Plain:** Game characters that talk using an AI text generator (a large language model), so they can answer what players say instead of reading fixed lines.
**Simple:** Like a shopkeeper actor who improvises answers to any question, instead of reading the same three lines from a card.

### hierarchical pathfinding (HPA*)
**Meaning:** A pathfinding approach that splits the map into clusters, precomputes paths between cluster entrances, plans first on this coarse graph and then refines only the needed local pieces, making long paths on large maps much cheaper than plain A*.
**Usage:** "Cross-map paths take 40 ms with plain A*; HPA* gets them under one millisecond."
**Related:** A* (A-star), pathfinding, jump point search (JPS), navmesh (navigation mesh)
**Plain:** A faster way to find long routes in big game worlds: plan roughly between regions first, then work out the detailed steps only where needed.
**Simple:** Like planning a road trip city to city first, then checking street directions only when you arrive in each town.

### jump point search (JPS)
**Meaning:** An optimisation of A* for uniform-cost grid maps that skips over runs of symmetric equivalent paths and only expands special jump points, often speeding up grid pathfinding by an order of magnitude while still finding optimal paths.
**Usage:** "The tile map is uniform cost, so swap A* for JPS and the open list barely grows."
**Related:** A* (A-star), hierarchical pathfinding (HPA*), pathfinding, grid
**Plain:** A shortcut for finding routes on square-grid game maps that skips over boring straight stretches and only stops at corners where choices matter.
**Simple:** Like walking down a long hallway without checking every floor tile, and only stopping to think at the doors.

### Monte Carlo tree search (MCTS)
**Meaning:** A game AI search method that grows a move tree by repeatedly selecting promising branches, playing random or guided simulations to the end and backing up the results; it needs no hand-made evaluation function and handles huge branching factors.
**Usage:** "Minimax can't cope with the card game's branching, so the AI runs MCTS with a 50 ms budget per turn."
**Related:** minimax and alpha-beta pruning (game tree search), Monte Carlo simulation, Reinforcement learning (RL), heuristic
**Plain:** A way for a computer opponent to choose moves by playing out many quick pretend games from each option and favouring the ones that win most often.
**Simple:** Like testing a board game move by quickly playing it out a hundred times in your head and seeing how often you win.

### reinforcement learning agents in games (ML-Agents)
**Meaning:** Game characters or test bots trained by reinforcement learning, which learn behaviour from rewards over many simulated episodes; toolkits such as Unity ML-Agents connect a game environment to training code and run the trained policy in-game.
**Usage:** "We train the racing bots with RL overnight, then ship the frozen policy as an ONNX model."
**Related:** Reinforcement learning (RL), policy (reinforcement learning policy), automated playtesting, NPC (non-player character)
**Plain:** Game characters that learn how to play by trial and error, getting rewards for good results, instead of having every action written by a programmer.
**Simple:** Like a dog learning tricks from treats: try something, get rewarded, try that again more often.

### smart objects (usable world objects)
**Meaning:** World objects that advertise the interactions they offer, such as sit, use or open, together with slots, animations and rules, so AI agents can find and use them without each character hard-coding how; popularised by life-simulation games.
**Usage:** "Make the bench a smart object with two slots; the NPC schedule just asks for any free seat nearby."
**Related:** NPC schedules (daily routines), utility AI, interaction system, environment query (EQS, spatial query for AI)
**Plain:** Things in a game world, like chairs or vending machines, that tell nearby characters how to use them, so the characters don't need to know in advance.
**Simple:** Like a chair with a little sign saying 'sit here, facing this way', so any visitor knows what to do.

### StateTree (Unreal)
**Meaning:** Unreal Engine's general-purpose hierarchical state machine system that combines state-machine transitions with behavior-tree style selection and tasks; it is used for AI, Mass entities and gameplay logic, and is lighter than a full behavior tree.
**Usage:** "Move the turret logic from the behavior tree to a StateTree; it's really just three states."
**Related:** hierarchical state machine (HSM), behavior tree (BT), Mass Entity (Unreal Mass, MassAI), Finite State Machine (FSM)
**Plain:** A tool in Unreal Engine for describing how a game character switches between modes, like idle, alert and attacking, organised in nested groups.
**Simple:** Like a traffic light plan with sub-steps: 'green' has its own small routine before switching to 'yellow'.

### NPC schedules (daily routines)
**Meaning:** A system that gives non-player characters time-based routines, such as working, eating and sleeping at set in-game hours and places, so the world feels alive and characters can be found where expected.
**Usage:** "The blacksmith's schedule sends him home at 20:00, so the quest marker has to follow him."
**Related:** NPC (non-player character), smart objects (usable world objects), day-night cycle, utility AI
**Plain:** Daily timetables for game characters, so the baker works in the morning, eats at noon and goes home at night, just like real people.
**Simple:** Like a town where the postman always walks the same route at nine and the café owner opens at seven.

### parallel node (behavior tree)
**Meaning:** A behavior tree composite that runs several children at the same time, with a policy deciding when it finishes, for example when the main task completes or when any or all children succeed; Unreal calls its version Simple Parallel.
**Usage:** "Use a parallel node so the enemy keeps shooting while it moves to cover."
**Related:** behavior tree (BT), sequence node (behavior tree), selector node (behavior tree fallback node), task node (behavior tree leaf, action node)
**Plain:** A part of a game character's decision tree that lets it do several things at once, like running and shooting at the same time.
**Simple:** Like walking while talking on the phone, instead of finishing one before starting the other.

### observer aborts (behavior tree aborts)
**Meaning:** A behavior tree feature where a decorator keeps watching its condition and, when it changes, interrupts the running branch (self), lower-priority branches, or both, so the AI reacts at once instead of waiting for the current task to end.
**Usage:** "Set the 'has target' decorator to abort lower priority, otherwise the guard finishes the whole patrol before noticing you."
**Related:** decorator node (behavior tree condition / inverter), behavior tree (BT), blackboard, selector node (behavior tree fallback node)
**Plain:** A rule in a game character's decision tree that interrupts what it is doing the moment something important changes, like spotting the player.
**Simple:** Like stopping the vacuum mid-room the moment you hear the doorbell, instead of finishing the carpet first.

### context steering
**Meaning:** A steering technique where each behaviour writes interest and danger values into a small set of direction slots around the agent; the agent masks out dangerous directions and picks the most interesting remaining one, avoiding the deadlocks of summed steering forces.
**Usage:** "Switching the drones to context steering fixed them jittering between the wall and the target."
**Related:** steering (steering behaviors), obstacle avoidance (whisker / feeler steering), crowd avoidance (RVO / ORCA local avoidance), flocking / boids
**Plain:** A way for game characters to choose which way to move by rating each direction for how appealing and how dangerous it is, then picking the safest good one.
**Simple:** Like a cyclist glancing all around, ruling out the directions with cars, then heading the best remaining way toward home.

### tactical pathfinding (cover-aware paths)
**Meaning:** Pathfinding that adds tactical costs, such as enemy exposure, threat or distance from cover, to path edges so agents prefer safer or sneakier routes rather than just the shortest one.
**Usage:** "With tactical pathfinding the soldiers hug the crates instead of jogging across the open courtyard."
**Related:** influence map, pathfinding, A* (A-star), cover system
**Plain:** Route finding for game characters that prefers safe paths, like moving behind walls, instead of simply taking the shortest way into danger.
**Simple:** Like walking home the long way under the shop awnings because it's raining, instead of crossing the open square.

### asynchronous pathfinding (path request queue)
**Meaning:** Running path searches off the main game thread or spread over several frames through a request queue with a per-frame budget, so many agents can request paths without causing frame-time spikes; results arrive later via callback.
**Usage:** "Path requests go through the async queue with a 1 ms budget, so the zombie horde no longer hitches the frame."
**Related:** pathfinding, job system, frame timing budget, time slicing
**Plain:** Working out game characters' routes in the background a bit at a time, so the game keeps running smoothly even when many characters need directions.
**Simple:** Like a busy café taking orders at the counter and calling your name later, instead of making everyone wait while each coffee is made.

### 3D navigation for flying AI (sparse voxel octree navigation)
**Meaning:** Navigation for agents that move freely in three dimensions, such as drones or spaceships, usually built on a sparse voxel octree that marks free and blocked space at varying resolution and is searched with A*, since walkable navmeshes cannot represent volume.
**Usage:** "The flying drones need SVO navigation; the navmesh only knows about the floor."
**Related:** octree, navmesh (navigation mesh), A* (A-star), pathfinding
**Plain:** Route finding for flying game characters, using a map of empty and blocked 3D space split into boxes of different sizes, since floor maps don't work in the air.
**Simple:** Like a bird knowing which pockets of air are open between tree branches, not just which ground is walkable.

### runtime navmesh generation (tiled navmesh)
**Meaning:** Building or rebuilding the navigation mesh while the game runs, usually in fixed-size tiles so only areas near changed geometry are regenerated; needed for procedural levels, destructible environments and player building.
**Usage:** "The base-building mode needs runtime navmesh; rebuild only the tiles under the placed wall."
**Related:** navmesh (navigation mesh), dynamic obstacle carving (navmesh carving), Recast and Detour (navmesh library), procedural generation
**Plain:** Updating the map of walkable areas while the game is being played, piece by piece, so characters can handle walls that get built or blown up.
**Simple:** Like a city updating its online map for one street when it closes for repairs, not redrawing the whole city.

### AI handicaps (reaction delay, aim error)
**Meaning:** Deliberate limits added to game AI so it feels fair and beatable, such as reaction delays, aim spread that tightens over time, missed first shots or slower decisions, often tuned per difficulty level.
**Usage:** "Give the snipers a 0.6 second reaction delay and a deliberate first miss on Normal."
**Related:** AI cheating (omniscient AI), difficulty curve, dynamic difficulty adjustment (DDA), game feel
**Plain:** Weaknesses added on purpose to computer opponents, like slower reactions or imperfect aim, so players have a fair chance and the game stays fun.
**Simple:** Like a parent playing table tennis gently with a child so the rally lasts and the child can win.

### AI cheating (omniscient AI)
**Meaning:** When game AI uses information or advantages unavailable to the player, such as seeing through fog of war, knowing the player's exact position or getting resource bonuses; often used to raise difficulty cheaply but disliked when players notice.
**Usage:** "Players think the AI cheats; the patrol does read the player's position directly, so route it through perception instead."
**Related:** AI handicaps (reaction delay, aim error), fog of war, perception, rubber-banding
**Plain:** When a computer opponent secretly knows or gets things a human player couldn't, like seeing through walls, to make it harder to beat.
**Simple:** Like a card player who sneaks a peek at your hand.

### patrol route (waypoint path)
**Meaning:** A sequence of points that an AI character walks along, with pauses, glances and small activities. Predictable routes let stealth players plan, while slight variations stop guards from looking like clockwork.
**Usage:** "Give the patrol a three second stop at the window, so there's a safe moment to cross."
**Related:** NPC schedules, stealth game, path following, investigation behavior
**Plain:** The path a guard walks again and again in a game.
**Simple:** Like a night watchman's round: door, stairs, window, coffee, door again.

### wander, seek, flee and pursue (basic steering behaviors)
**Meaning:** The simple building blocks of steering: move toward a point, away from it, toward where a target will be, or aimlessly with small changes of direction. Added together with weights they already produce lifelike movement.
**Usage:** "Use pursue instead of seek for the wolf, so it cuts the corner instead of trailing behind."
**Related:** steering, flocking / boids, target leading, context steering
**Plain:** Simple movement rules such as go there, run away, chase or stroll around.
**Simple:** Like children playing tag: one chases, one runs away and one just wanders off to look at a beetle.

### Dijkstra map (distance field pathfinding, scent map)
**Meaning:** A grid in which each cell stores its distance to the nearest goal, so that any number of characters can simply step to a lower neighbour. Combined or inverted maps give fleeing, exploring and keeping distance.
**Usage:** "One Dijkstra map from the player and all eighty zombies know the way."
**Related:** flow field pathfinding, influence map, grid and hex movement, flood fill
**Plain:** A map with a number on each square that says how far it is to the target, so everyone just walks downhill.
**Simple:** Like water on a hilly field: no drop knows the route, each simply runs to the lower spot.

### fuzzy logic (game AI)
**Meaning:** Decision rules with degrees instead of yes or no, for example fairly close and slightly injured, which are combined into a smooth result. It avoids abrupt switches at thresholds, though utility scoring has largely taken over its role.
**Usage:** "With fuzzy logic he hesitates at half health instead of flipping from brave to coward."
**Related:** utility AI, inertia bonus and hysteresis in AI choice, flee / rout threshold, finite state machine
**Plain:** A way for a computer to reason with words such as fairly, almost or very instead of only yes or no.
**Simple:** Like judging bathwater: not hot or cold, but a bit too warm, so a little more cold.

### genetic algorithm (evolutionary algorithm in games)
**Meaning:** An optimisation method that tests many candidate solutions, keeps the best, mixes and mutates them and repeats. In games it tunes AI parameters or evolves creatures, usually offline, because each generation needs many trials.
**Usage:** "Let a genetic algorithm tune the bot's weights overnight against the old version."
**Related:** reinforcement learning agents in games, Monte Carlo tree search, tuning knobs, automated gameplay testing
**Plain:** A method that improves solutions step by step, as breeding does: keep the best, mix them, try again.
**Simple:** Like improving a chilli recipe by cooking ten versions and combining the two best every week.

### boss AI (phase script, attack pattern selection)
**Meaning:** The logic that picks a boss's attacks, usually from weighted patterns by distance, phase and recent use, rather than smart reasoning. Fairness comes from readable cues, gaps and a ban on impossible combinations.
**Usage:** "Never let the boss AI pick the floor wave right after the jump; there's no way to dodge both."
**Related:** boss fight, telegraphing, weighted random selection, enrage timer
**Plain:** The rules that decide which attack a boss uses next.
**Simple:** Like a drummer with five known beats: you learn each one, but not which comes next.

### enemy AI
**Meaning:** The code that decides what opponents perceive, choose and do, such as moving, attacking, dodging or retreating. Its goal is an enjoyable, readable challenge, not the strongest possible play.
**Usage:** "The enemy AI just walks straight at you, give the archers a reason to keep their distance."
**Related:** finite state machine, behavior tree, pathfinding
**Plain:** The rules that make computer-controlled opponents act. AI here means artificial intelligence, usually simple hand-written logic.
**Simple:** A guard follows his orders: see an intruder, shout, run after them, go back if they escape.

### AI state (idle, patrol, chase, attack)
**Meaning:** One mode a computer-controlled character is in, with its own behavior and rules for switching to others. A first enemy is often written as a few states with conditions such as seeing the player or losing sight.
**Usage:** "It's stuck in chase because nothing sends it back to patrol when you hide."
**Related:** finite state machine, state transition, enemy AI
**Plain:** What the enemy is busy with right now, such as waiting, walking a route or attacking. It does one at a time.
**Simple:** A house cat is napping, then stalking, then pouncing, and something has to happen for it to switch.

### chase behavior (pursue the player)
**Meaning:** Behavior in which an enemy moves toward the player, following a path around obstacles and updating it as the target moves. It ends when the enemy gets in range, loses sight for a while or reaches its leash limit.
**Usage:** "Don't repath every frame during the chase, a few times a second is enough."
**Related:** pathfinding, leash range, attack decision
**Plain:** The enemy runs after you until it catches up or gives up.
**Simple:** In a game of tag, the chaser keeps steering toward wherever you are now, not where you started.

### attack decision (attack range check)
**Meaning:** The logic that decides whether and how an enemy strikes now, based on distance, line of sight, facing, cooldowns and what other enemies are doing. With several attacks, each can be scored or weighted for the situation.
**Usage:** "The boss swings at empty air because the range check ignores height."
**Related:** cooldown, line of sight, attack token
**Plain:** The enemy checks if you are close enough and if it is ready, then picks which move to use.
**Simple:** A fencer waits until the opponent is within reach, then chooses a thrust or a step back.

### AI difficulty tuning (AI skill levels)
**Meaning:** Adjusting how well opponents play through behavior, such as aim error, reaction delay, aggression, use of abilities or search depth. This often feels better than only raising health and damage.
**Usage:** "On easy, let only one enemy attack at a time and widen their aim error."
**Related:** AI handicaps, difficulty curve, attack token
**Plain:** Making computer opponents play smarter or clumsier so beginners and experts both get a fitting challenge.
**Simple:** A tennis coach can play gently with a child and hard with a rival without changing the rules.

### believable AI (illusion of intelligence)
**Meaning:** The design principle that characters only need to appear to think in ways the player can notice. Visible reactions, voice lines, pauses and plausible mistakes often do more than complex hidden reasoning.
**Usage:** "Nobody can tell the flanking is scripted, it reads as believable because the guy shouts about it."
**Related:** barks, predictable AI, AI handicaps
**Plain:** What matters is that a character seems clever and alive to you, even if the rules behind it are simple.
**Simple:** A stage actor glances at a fake window and says it looks like rain, and you believe there is a sky outside.

### predictable AI (readable behavior)
**Meaning:** Opponent behavior consistent enough that players can learn its patterns and plan around them. Clear tells and stable rules make wins feel earned, while a little variation keeps it from becoming rote.
**Usage:** "Keep the patrol predictable, the stealth puzzle falls apart if guards turn at random."
**Related:** telegraphing, patrol route, believable AI
**Plain:** Enemies act in ways you can learn, so you can outsmart them with practice.
**Simple:** A skipping rope turned at a steady rhythm lets you time your jump in.

### heuristic (A* heuristic)
**Meaning:** In game pathfinding, the function that estimates the remaining cost from a cell or node to the goal so A* explores promising directions first. If it never overestimates, the path found is shortest. Overestimating searches faster but can give worse routes.
**Usage:** "Use octile distance as the heuristic since units can move diagonally."
**Related:** A* pathfinding, Manhattan distance, Dijkstra's algorithm
**Plain:** A quick guess of how far it still is to the destination, which helps a character search for a route in the right direction first.
**Simple:** Walking in a strange town toward a tall church tower: you try streets that head that way before others.

### waypoint graph (node graph navigation)
**Meaning:** Navigation using points placed in a level and links between those a character can travel between. Path search runs over the graph. It is cheap and controllable, but movement can look rigid and changes to the level mean updating points.
**Usage:** "The drones fly on a waypoint graph, there's no navmesh up there."
**Related:** navigation mesh, A* pathfinding, patrol route
**Plain:** Designers mark spots in the level and which ones connect, and characters travel from spot to spot.
**Simple:** A subway map: you can only go from station to station along the drawn lines.

### grid pathfinding (tile pathfinding)
**Meaning:** Finding routes across a level divided into cells, each passable or blocked and optionally with a movement cost. A search such as BFS, Dijkstra or A* expands through neighboring cells, with rules for diagonals and corners.
**Usage:** "Stop diagonal moves from cutting between two walls in the grid pathfinding."
**Related:** A* pathfinding, breadth-first search, tilemap
**Plain:** The map is treated like graph paper, and the computer works out which squares to step through to get somewhere.
**Simple:** Solving a maze drawn on squared paper by filling in which boxes you can reach next.

### breadth-first search (BFS)
**Meaning:** A search that visits all cells one step away, then two steps, and so on. On grids where every move costs the same it finds shortest paths, and tactics games use it to highlight every tile a unit can reach.
**Usage:** "Run a BFS from the knight with a depth of four and color the tiles it visits."
**Related:** grid pathfinding, Dijkstra's algorithm, flood fill
**Plain:** Checking all nearby squares first, then the ones a step further, spreading outward evenly.
**Simple:** Ripples from a pebble in a pond reach everything close before anything far.

### depth-first search (DFS)
**Meaning:** A search that follows one branch as far as it goes before backing up to try another. Games use it to carve mazes, check which regions connect and explore decision trees, but it doesn't guarantee the shortest path.
**Usage:** "The maze generator is a randomized DFS, which is why you get those long winding corridors."
**Related:** procedural generation, breadth-first search, backtracking
**Plain:** Going down one route to its end, then stepping back to the last fork and trying the next.
**Simple:** Exploring a cave with a string: walk one tunnel until it stops, rewind, take another.

### Dijkstra's algorithm
**Meaning:** A search that always expands the cheapest reached node next, giving lowest-cost paths when no cost is negative. Games use it for terrain costs, movement ranges and distance maps toward many targets, where A* with a single goal doesn't fit.
**Usage:** "Run Dijkstra from all the exits once and let the whole crowd follow the distance map downhill."
**Related:** flow field pathfinding, heuristic, breadth-first search
**Plain:** A method for finding the cheapest route when some ground, such as mud, is slower to cross than other ground.
**Simple:** A hiker always extends whichever trail has cost the least time so far, so the first arrival at the hut is the quickest way.

### raycast sensor (wall and edge detection)
**Meaning:** A short invisible ray cast from a character to sense its surroundings, such as forward to find walls or downward ahead of its feet to find ledges. Simple enemies turn around based on what it hits.
**Usage:** "Point a second ray down past the front foot so the slime stops walking off platforms."
**Related:** raycast, collision layer, patrol route
**Plain:** The character pokes an invisible line into the world to feel for a wall or a drop before walking on.
**Simple:** A person with a white cane taps ahead to find a step before putting a foot there.

### field of view check (dot product test)
**Meaning:** Testing whether a target is within a character's viewing cone by comparing its forward direction with the direction to the target, often via a dot product, plus a distance limit. A raycast then confirms nothing blocks the view.
**Usage:** "Compare the dot product with the cosine of half the view angle, no need to compute the angle itself."
**Related:** dot product, line of sight, raycast
**Plain:** The game checks whether you are in front of the enemy, close enough and not hidden, before it counts as seen.
**Simple:** A flashlight beam: things inside the cone and not behind a wall get lit, everything else stays unseen.

### civilian AI (crowd AI)
**Meaning:** Behavior for non-combatant characters who walk routines, avoid each other, react to events and flee danger. Because there are many, their logic is kept cheap and is often simplified or removed far from the player.
**Usage:** "The civilians keep strolling through the gunfight, hook them up to the panic event."
**Related:** crowd simulation, NPC routine, AI level of detail
**Plain:** The everyday people in a game who go about their business and run away when things get dangerous.
**Simple:** Extras in a movie street scene: they chat and stroll, and scatter when the action starts.

### traffic AI (vehicle traffic system)
**Meaning:** A system that moves computer-driven vehicles along lane data, keeping distance, obeying signals and reacting to obstacles. Cars far from the player are often simulated crudely or despawned to save processing time.
**Usage:** "Two cars are deadlocked at the junction, neither one yields."
**Related:** spline, crowd simulation, AI level of detail
**Plain:** The other cars in the game drive by themselves, stop at lights and try not to hit each other.
**Simple:** Toy cars on a slot track that also know to brake when the one ahead slows.

### wildlife AI (animal behavior)
**Meaning:** Behavior for animals driven by senses and needs, such as grazing, drinking, sleeping, hunting, fleeing and moving in herds. It makes a world feel inhabited and gives hunting or taming systems something to read.
**Usage:** "The deer should smell you when you're upwind, not only see you."
**Related:** flocking, needs-based AI, AI perception
**Plain:** Rules that make animals in a game act like animals, feeding, resting and running from danger.
**Simple:** One startled bird takes off and the rest of the flock goes with it.

### sports AI (team AI)
**Meaning:** Logic controlling teammates and opponents in a sports game, where a team layer picks tactics and positions and each athlete decides to pass, mark, run or shoot. It must look like the sport while leaving the user in charge.
**Usage:** "The wingers all crowd the ball, the team AI isn't holding its shape."
**Related:** utility AI, formation movement, steering behaviors
**Plain:** The computer plays the other team and your teammates, deciding where to stand and whom to pass to.
**Simple:** A coach sets who covers which part of the field, and each player still decides what to do with the ball.

### card game AI
**Meaning:** A computer opponent for a card game that picks plays without seeing hidden cards. It uses rules and heuristics or simulates many possible deals, and an honest one doesn't peek at the player's hand.
**Usage:** "The card game AI samples possible hands for you and picks the play that does best on average."
**Related:** Monte Carlo tree search, evaluation function, hidden information
**Plain:** The computer player has to guess what you are holding from what has been played, then choose its best card.
**Simple:** A card player remembers which aces are gone and bets on where the rest probably are.

### strategy game AI (computer opponent)
**Meaning:** An opponent that manages economy, research, expansion and armies, usually as layers: long-term plans, mid-level tasks and individual unit control. On high difficulty many games also grant it resource or vision bonuses.
**Usage:** "The AI never expands past two bases, its economy planner stalls when wood runs out."
**Related:** goal-oriented action planning, utility AI, fog of war
**Plain:** The computer rival that gathers resources, builds and attacks, trying to beat you at running an empire.
**Simple:** A general plans the campaign, captains handle battles and soldiers handle the next step.

### chess engine (game-playing engine)
**Meaning:** A program that finds moves by searching possible continuations and scoring positions with hand-written rules or a neural network. Despite the name it is not a game engine, and it is usually paired with a separate board interface.
**Usage:** "Plug the chess engine into the UI and cap its depth for the beginner level."
**Related:** minimax, alpha-beta pruning, evaluation function
**Plain:** The thinking part of a computer chess player: it looks many moves ahead and picks the most promising one.
**Simple:** Before moving a piece, you imagine the replies and your answers to them, only it imagines millions.

### evaluation function
**Meaning:** A function that gives a game position a score from one side's view, based on features such as material, position and safety, or a trained model. Search algorithms use it when they can't play to the end.
**Usage:** "The AI trades its queen for a pawn, something is off in the evaluation function."
**Related:** minimax, chess engine, heuristic
**Plain:** A way for the computer to judge how good the situation on the board is for it.
**Simple:** Glancing at a half-played board game and saying "red is clearly ahead" by counting pieces and good spots.

### emotion model (NPC mood)
**Meaning:** Internal values such as fear, anger or trust that change with events, fade over time and influence a character's choices, animation and dialogue. NPC means non-player character.
**Usage:** "Let fear build with each fallen ally and make the bandit flee past a threshold."
**Related:** NPC memory, needs-based AI, utility AI
**Plain:** Computer-controlled characters keep track of feelings, which change how they behave toward you.
**Simple:** A neighbor's dog is wary at first, warms up after treats and stays cross for a while after a stepped-on tail.

### NPC memory (remembering the player)
**Meaning:** Stored facts about what a non-player character has seen or experienced, such as a theft, a favor or the player's last known position, used later in decisions and dialogue. Some memories expire and important ones are saved with the game.
**Usage:** "The shopkeeper forgets the theft after a reload because NPC memory isn't in the save data."
**Related:** world state, emotion model, save data
**Plain:** Characters in the game remember what you did and treat you accordingly.
**Simple:** A baker who recalls that you paid the missing coin yesterday greets you warmly today.

### learning AI (adaptive enemies)
**Meaning:** Opponents that change tactics based on what the player does, often by counting habits and shifting weights, not by training a large model. Changes are bounded so behavior stays fair and testable.
**Usage:** "If you keep attacking from the left, the adaptive enemies start guarding that side."
**Related:** player modeling, dynamic difficulty adjustment, utility AI
**Plain:** Enemies that notice your favorite tricks and start countering them.
**Simple:** A friend who has lost three times to your opening move finally blocks it.

### player modeling
**Meaning:** Estimating a player's skill, preferences or play style from data such as accuracy, deaths, routes and choices, so the game can adapt difficulty or content and designers can study behavior.
**Usage:** "The model thinks they're a cautious explorer, so spawn more side paths."
**Related:** dynamic difficulty adjustment, telemetry, learning AI
**Plain:** The game builds a rough picture of how you play and adjusts to it.
**Simple:** A good waiter notices you always skip dessert and stops pushing the cake.

### needs-based AI (motives)
**Meaning:** A decision approach where characters have needs such as hunger, energy or fun that drain over time, and choose the action or object expected to satisfy the most pressing ones. It is common in life simulations.
**Usage:** "The villagers never sleep because the bed advertises less value than the snack table."
**Related:** utility AI, smart object, NPC routine
**Plain:** Characters decide what to do based on what they are lacking, such as food, rest or company.
**Simple:** You notice you're hungrier than you are tired, so you eat before going to bed.

### world state (AI world model)
**Meaning:** The set of facts a game AI works from while deciding, such as whether the door is locked or where the player was last seen. It may be outdated or wrong on purpose, and planners simulate actions by changing a copy of it.
**Usage:** "The guard still thinks the alarm is off, nothing writes that into his world state."
**Related:** goal-oriented action planning, blackboard, NPC memory
**Plain:** What a computer character believes is true right now, which is not always what is really happening.
**Simple:** You think the milk is in the fridge because you saw it this morning, so you plan coffee around it.

### AI perception sharing (alert propagation)
**Meaning:** Passing one character's detection of a threat to others nearby, by shout range, radio or a shared alarm. Delays and distance limits keep a single sighting from instantly alerting the whole level.
**Usage:** "Delay the alert spread by a second so a quick takedown can stop it."
**Related:** AI perception, squad AI, barks
**Plain:** When one enemy spots you, it warns others close by.
**Simple:** One meerkat barks and the ones near it look up, then the ones near them.

### enemy spawning fairness (spawn out of sight)
**Meaning:** Rules that choose spawn points so new enemies don't appear in view or on top of the player, checking camera visibility, line of sight and minimum distance, sometimes adding a visible or audible warning.
**Usage:** "A zombie popped into existence in front of me, filter out spawn points the camera can see."
**Related:** spawn point, line of sight, telegraphing
**Plain:** The game places new enemies where you can't watch them appear and not right next to you.
**Simple:** Stagehands move the set while the curtain is closed, never in front of the audience.

### pathfinding jitter (path oscillation)
**Meaning:** A unit flickering between directions because repeated path searches alternate between routes of similar cost, or because avoidance and path following fight each other. Adding hysteresis, repathing less often or keeping the current route unless clearly worse helps.
**Usage:** "The tank wiggles at the fork, only switch paths if the new one is noticeably shorter."
**Related:** pathfinding, local avoidance, hysteresis
**Plain:** A character keeps changing its mind about which way to go and twitches on the spot.
**Simple:** Two people in a hallway keep sidestepping the same way, left, right, left, and nobody gets past.

### doorway jam (AI traffic jam)
**Meaning:** Characters getting stuck at a narrow passage because they all want the same space and their avoidance pushes against each other. Queuing, priority rules, slot reservation or wider openings fix it.
**Usage:** "Five guards are wedged in the door, let one reserve it while the others wait."
**Related:** local avoidance, crowd simulation, navigation mesh
**Plain:** Too many characters try to squeeze through one small opening at once and nobody moves.
**Simple:** A crowd rushing a single bus door gets on slower than a line would.

### AI sandbox level (AI test arena)
**Meaning:** A small level built only for developing and observing AI, with simple geometry, cover, doors and controls to spawn characters, change conditions and show debug drawings, so behavior problems can be reproduced quickly.
**Usage:** "Reproduce it in the AI sandbox level before digging through the full map."
**Related:** debug visualization, test level, greyboxing
**Plain:** A bare practice room where developers watch computer characters and check they behave properly.
**Simple:** A driving school's empty lot with a few cones, where mistakes are easy to spot.

### bot personality (AI personality traits)
**Meaning:** Parameters that bias a computer opponent's choices, such as aggression, caution, greed or preferred weapons, so bots sharing the same logic play noticeably differently.
**Usage:** "Same behavior tree, just give this bot high aggression and no patience."
**Related:** utility AI, AI difficulty tuning, behavior tree
**Plain:** Settings that make one computer player bold and another careful, so they don't all feel the same.
**Simple:** Two card players know the same rules, but one bets big and one folds early.
