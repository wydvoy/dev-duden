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
