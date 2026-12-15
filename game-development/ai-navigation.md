### behavior tree (BT)
**Meaning:** A hierarchical tree of nodes (selector, sequence, decorator, leaf) that AI agents traverse to decide actions; evaluative and reactive.
**Usage:** "The BT selector tries combat nodes first; if none are valid, it falls back to patrol behavior."
**Related:** selector, sequence, decorator, leaf node, AI state

### utility AI
**Meaning:** An AI planning approach that assigns utility scores to available actions; the highest-scoring action is executed each cycle.
**Usage:** "Utility AI scores each weapon swap; the rocket launcher has the highest utility at long range."
**Related:** action scoring, perception, decision budget, blackboard

### GOAP (Goal-Oriented Action Planning)
**Meaning:** A planning architecture that constructs a plan of actions to achieve a goal state; replans when the world changes.
**Usage:** "GOAP generates a 5-step plan to reach the flag carrier; the plan recomputes when spotted."
**Related:** action preconditions, world state, planning graph, heuristics

### navmesh (navigation mesh)
**Meaning:** A polygonal representation of walkable areas; agents find paths by steering across the mesh rather than waypoint graphs.
**Usage:** "The navmesh covers the entire level; agents cut corners and avoid off-mesh connections dynamically."
**Related:** walkable area, off-mesh link, pathfinding, agent radius

### A* (A-star)
**Meaning:** A graph search algorithm that finds the lowest-cost path using a heuristic; combines actual cost from start and estimated cost to goal.
**Usage:** "A* on the navmesh generates a path waypoints; the coroutine follows them with obstacle avoidance."
**Related:** heuristic, cost function, open set, closed set, path smoothing

### steering (steering behaviors)
**Meaning:** Local movement logic (seek, flee, arrive, wander) that produces gradual velocity changes for autonomous agents.
**Usage:** "Steering behaviors make the unit Arrive at the target position; smooth deceleration avoids overshoot."
**Related:** velocity, angular rotation, obstacle avoidance, kinematic agent

### perception
**Meaning:** The AI's representation of the world state; includes sight, hearing, and distance checks that influence decision-making.
**Usage:** "Perception checks the line-of-sight cone; the guard loses the player when the angle exceeds 45 degrees."
**Related:** sense organs, field-of-view, memory, stimuli

### spawning / director logic
**Meaning:** Scripted or rules-based systems that control when, where, and what entities appear in the world; often tied to player progress or difficulty.
**Usage:** "The director spawns a horde when the player reaches the midpoint; the count scales with player count."
**Related:** encounter design, difficulty ramp, pool management, wave spawn

### blackboard
**Meaning:** A key-value data store shared between AI agents; used for communication and state sharing across the decision-making system.
**Usage:** "The blackboard stores the player's last known position; all AI agents read from it when deciding to chase."
**Related:** key-value, state sharing, perception, decision making, AI communication

### flocking / boids
**Meaning:** A simulation of coordinated group movement using simple local rules (separation, alignment, cohesion) for each agent.
**Usage:** "Boids flock around the player; separation prevents crowding while cohesion keeps the group together."
**Related:** separation, alignment, cohesion, local rules, group behavior

### behavior tree services
**Meaning:** Nodes that tick every frame regardless of the BT traversal; used for continuous checks (e.g., health, distance).
**Usage:** "The health service node ticks every BT frame; if HP < 20%, the selector transitions to flee."
**Related:** BT traversal, selector, sequence, continuous check, frame tick

### inverted behavior tree
**Meaning:** A behavior tree that evaluates from leaves to root; commonly used for AI that reacts to stimuli rather than plans ahead.
**Usage:** "The inverted BT reacts to gunfire; the leaf node detects sound and triggers the selector."
**Related:** BT traversal, selector, stimulus response, reactive AI, stimulus

### decision making / choice architecture
**Meaning:** The systematic approach AI uses to choose between multiple available actions; can combine BT, utility, and GOAP.
**Usage:** "The decision architecture combines BT for high-level planning and utility for moment-to-moment action choice."
**Related:** AI planning, action selection, priority, strategy combination

### AI constraint
**Meaning:** A limitation or rule that restricts an AI's available actions or decisions (e.g., range, cooldown, resource cost).
**Usage:** "The AI constraint limits shooting to within 50 units and when the weapon cooldown has expired."
**Related:** range check, cooldown, resource cost, action restriction, AI behavior

### fear / panic behavior
**Meaning:** AI state where the agent prioritizes escape or self-preservation over aggressive actions.
**Usage:** "When fear state triggers, the enemy drops its weapon and flees toward the nearest exit."
**Related:** emotional state, panic, flee, survival behavior, morale

### path following
**Meaning:** The process of following a computed path waypoint list with smoothing and obstacle avoidance.
**Usage:** "Path following uses steering to stay on the navmesh corridor; the agent corrects deviation each frame."
**Related:** waypoint list, corridor, steering, obstacle avoidance, smoothing

### off-mesh link
**Meaning:** A special navigation link that allows agents to transition between navmesh areas via actions like jumping, climbing, or crawling.
**Usage:** "The off-mesh link lets the player jump across the gap; the agent initiates the jump animation automatically."
**Related:** navmesh, jump, climb, crawl, transition

### navigation mesh baking
**Meaning:** The process of generating a navmesh from the level geometry; typically done at build time or when geometry changes.
**Usage:** "Navmesh baking takes 2 minutes for the outdoor level; the result is stored as a .nav file."
**Related:** build time, geometry changes, navmesh file, offline processing

### AI debugging / visualization
**Meaning:** Tools and visualization modes that show AI decision paths, perception cones, and navmesh boundaries during development.
**Usage:** "AI debugging draws the perception cone in the scene view; we can see what the guard can actually see."
**Related:** debug visualization, perception cone, navmesh overlay, Gizmos

---
### finite state machine (FSM)
**Meaning:** AI organized as discrete states with guarded transitions, where the current state decides behavior until a transition fires.
**Usage:** "The guard FSM goes Idle to Suspicious to Combat; the transition guards check perception memory."
**Related:** hierarchical FSM, state transitions, guard conditions, behavior states

### hierarchical state machine (HSM)
**Meaning:** A state machine nested into superstates, so common behavior (locomotion, reactions) is shared instead of duplicated per leaf state.
**Usage:** "Hierarchical states put locomotion in a superstate; combat and patrol both inherit it."
**Related:** FSM, superstate, nested states, transition inheritance

### selector node (behavior tree fallback node)
**Meaning:** A behavior-tree composite that runs children left to right until one succeeds, expressing priority-ordered alternatives.
**Usage:** "The selector tries Flee, then Attack, then Patrol; first success wins."
**Related:** sequence node, behavior tree, priority order, composite nodes

### sequence node (behavior tree)
**Meaning:** A behavior-tree composite that runs children in order and succeeds only if every child succeeds, expressing do-this-then-that plans.
**Usage:** "Sequence node: Aim, Fire, Reload; any failure aborts the whole branch."
**Related:** selector node, composite nodes, abort conditions, behavior tree

### decorator node (behavior tree condition / inverter)
**Meaning:** A wrapper node modifying a child's result or gating it on a condition, such as inverters, repeaters, and cooldowns.
**Usage:** "A cooldown decorator on Shoot stops the tree spamming the fire task every tick."
**Related:** behavior tree services, condition nodes, inverter, repeater decorators

### hierarchical task network (HTN)
**Meaning:** A planner that decomposes compound tasks into primitive actions using methods, choosing decompositions whose preconditions hold.
**Usage:** "HTN plans the heist: case the vault, cut power, crack the safe, exfiltrate; methods pick the subtasks."
**Related:** GOAP, planner, task decomposition, methods

### planner preconditions and effects
**Meaning:** For planning AI, the world facts an action requires before running and the facts it produces afterward.
**Usage:** "The planner can't pick Reload; its precondition, ammo in reserve, is false."
**Related:** GOAP, HTN, world state, action model

### consideration / response curve (utility scoring)
**Meaning:** Utility AI inputs mapped through response curves to scores, so distance, health, or ammo influence choices nonlinearly.
**Usage:** "The response curve makes Flee spike only below 30 percent health; linear scoring felt wrong."
**Related:** utility AI, scoring curves, inertia bonus, decision architecture

### inertia bonus and hysteresis in AI choice
**Meaning:** A bias favoring the current choice so AI does not thrash between near-equal options every tick.
**Usage:** "Inertia bonus stopped the guard flip-flopping between two equally tempting patrol points."
**Related:** utility AI, hysteresis, choice stability, scoring

### sensory memory (short- and long-term stimulus memory)
**Meaning:** Remembering perceived stimuli, decaying over time, so an agent acts on where a target was, not only where it is.
**Usage:** "Sensory memory holds the last known position for 8 seconds while the guard investigates."
**Related:** perception, last known position, stimulus decay, investigation

### hearing stimulus and noise events
**Meaning:** Sound-based perception events with radius and intensity, attenuated by walls and state, feeding suspicion and investigation.
**Usage:** "Sprinting emits hearing stimuli at 15 meters; crouch-walking barely registers."
**Related:** perception, noise radius, stealth states, stimulus intensity

### vision cone (field of view, FOV perception)
**Meaning:** The angular and distance limits of agent vision, combined with line-of-sight checks to decide visibility.
**Usage:** "Widen the vision cone FOV to 120 degrees; players kept walking into the blind spot edge."
**Related:** line of sight, peripheral vision, perception cone, detection

### line of sight (LOS check)
**Meaning:** An unobstructed straight-line test, usually a raycast, confirming an agent can actually see a target with no wall between.
**Usage:** "LOS raycast says blocked behind the pillar; the guard correctly lost the target."
**Related:** vision cone, occlusion check, raycast perception, visibility

### last known position (LKP)
**Meaning:** The most recent confirmed location of a target, used by agents to search when visual contact is lost.
**Usage:** "Guard reached the last known position, looked around, then gave up back to patrol."
**Related:** sensory memory, investigation behavior, search behavior

### investigation behavior (search after losing target)
**Meaning:** Behavior where an agent moves to a stimulus or last known position and scans, before returning to its default task.
**Usage:** "Investigation behavior sends the guard to the noise point; he finds nothing and resets."
**Related:** last known position, alert escalation, patrol, stimulus

### alert level escalation (unaware / suspicious / combat)
**Meaning:** Graded awareness states that rise with stimuli: unaware ignores, suspicious investigates, combat engages.
**Usage:** "Alert level rose to suspicious on the glimpse; full combat needs a confirmed sighting."
**Related:** detection meter, stealth states, perception memory, investigation

### detection meter (awareness fill)
**Meaning:** A fill rate based on distance, angle, and visibility that gradually raises awareness instead of instant spotting.
**Usage:** "Detection meter fills faster up close; the stealth tuning lives in those rates."
**Related:** alert escalation, vision cone, peripheral detection, stealth tuning

### target selection and threat scoring
**Meaning:** Choosing which enemy to engage by scoring threats (damage dealt, distance, danger to self or allies) and picking the highest.
**Usage:** "Threat scoring makes the tank pick the rogue who just backstabbed the healer."
**Related:** utility AI, focus target, priority scoring, combat positioning

### focus target (shared squad target)
**Meaning:** A target designated by a leader or squad system so multiple agents coordinate fire and movement on one enemy.
**Usage:** "Squad focus target lets the whole squad suppress the same doorway."
**Related:** target selection, squad AI, coordination, suppression

### cover selection (scoring cover points)
**Meaning:** Choosing a cover position by scoring nearby cover points for enemy direction, distance, and escape routes.
**Usage:** "Cover selection scored the crates highest; the soldier peek-fires from behind them."
**Related:** peek behavior, combat positioning, point scoring, suppression

### peek behavior (cover peeking)
**Meaning:** Briefly exposing from cover to observe or shoot, then returning, timed by cooldowns and threat state.
**Usage:** "Peek behavior every 2 seconds; peek too often and the player just pre-aims the corner."
**Related:** cover selection, suppression fire, exposure timing

### suppression fire behavior
**Meaning:** Firing at a position to pin enemies in cover rather than necessarily to hit them, used by squads to advance safely.
**Usage:** "Suppression fire pins the rifleman while the assault pair flanks through the alley."
**Related:** squad AI, cover behavior, focus target, battlefield roles

### flanking and positioning AI
**Meaning:** Combat movement that seeks angles on the target, spreads out, or takes advantageous positions instead of clustering in front.
**Usage:** "Flanking logic reserves the side door for the second trooper so they don't stack."
**Related:** combat positioning, formation, steering, separation

### kiting behavior (ranged spacing AI)
**Meaning:** Ranged agents maintaining a preferred distance band, backing away when approached and closing when too far.
**Usage:** "Kiting keeps the archer at 18 meters; too-close triggers a blink away."
**Related:** preferred range, spacing behavior, ranged AI, retreat threshold

### flee / rout threshold (morale-based retreat)
**Meaning:** Agents break and flee when morale or health crosses a threshold, softened by allies nearby and leader presence.
**Usage:** "Rout threshold at half health; the captain alive nearby holds the line longer."
**Related:** morale, panic behavior, retreat, berserk threshold

### obstacle avoidance (whisker / feeler steering)
**Meaning:** Steering casts short feelers ahead and steers away from obstacles the navmesh path does not already avoid.
**Usage:** "Whisker avoidance saved the chargers from spearing the market stalls mid-path."
**Related:** steering behaviors, local avoidance, RVO, path following

### crowd avoidance (RVO / ORCA local avoidance)
**Meaning:** Reciprocal velocity avoidance letting many agents negotiate collisions locally without central coordination.
**Usage:** "ORCA local avoidance untangled the evacuation crowd at the door bottleneck."
**Related:** obstacle avoidance, separation steering, crowd simulation, velocity obstacles

### path smoothing (funnel / string pulling)
**Meaning:** Simplifying a corridor path from a navmesh into straight segments agents can follow directly, cutting corners safely.
**Usage:** "Funnel smoothing cut twelve waypoints to three; movement stopped looking robotic."
**Related:** path following, navmesh corridor, string pulling, waypoint reduction

---
### navigation cost field (traversal cost)
**Meaning:** Per-area traversal cost biasing paths toward preferred routes and away from danger, water, or steep ground.
**Usage:** "Navigation cost field makes squads prefer the covered alley over the open plaza."
**Related:** navmesh baking, pathfinding cost, dynamic obstacles, preferred routes

### dynamic obstacle carving (navmesh carving)
**Meaning:** Cutting holes or updating navigation meshes at runtime when doors close or geometry moves, so agents do not path through blockers.
**Usage:** "Dynamic obstacle carving seals the gate in the navmesh when it closes; agents reroute."
**Related:** navmesh, off-mesh links, runtime replanning, obstacle avoidance

### partial path handling (unreachable target fallback)
**Meaning:** When no complete path exists, accepting the closest reachable point and reporting partial success to the behavior.
**Usage:** "Partial path handling sends the medic to the nearest reachable cover instead of freezing."
**Related:** path following, stuck detection, unreachable targets, fallback behavior

### stuck detection and unblock behavior
**Meaning:** Detecting an agent making no progress toward its goal and applying recovery: sidestep, jump, reverse, or replan.
**Usage:** "Stuck detection nudged the carrier around the crate; without unblock behavior it pushed forever."
**Related:** partial path handling, path replanning, obstacle avoidance, recovery behaviors

### staggered AI updates (LOD ticking)
**Meaning:** Spreading expensive perception and planning updates across frames by distance and relevance instead of every agent every tick.
**Usage:** "Staggered AI updates tick distant squads every sixth frame; combat actors stay full rate."
**Related:** AI tick cost, distance LOD, perception scheduling, frame budgets

### rubber-banding AI (difficulty catch-up)
**Meaning:** Dynamically adjusting AI speed or skill to keep racers or opponents competitive, easing off when ahead and pressing when behind.
**Usage:** "Rubber-banding AI in the arcade racer keeps the pack together; racers feel the catch-up as aggression."
**Related:** dynamic difficulty, racing AI, pacing, player catch-up mechanics

### AI director pacing (dynamic intensity director)
**Meaning:** A system pacing encounters by spawning, resting, and escalating pressure based on player state and recent intensity.
**Usage:** "AI director pacing gives breathers after a horde before the next wave lands."
**Related:** spawning director logic, intensity curves, wave management, pacing

### racing line (optimal path for racing AI)
**Meaning:** The fastest drivable trajectory through corners, precomputed or optimized per track for racing agents to follow.
**Usage:** "Racing line apex markers let CPU cars brake late without cutting corners into walls."
**Related:** path following, vehicle AI, waypoint racing, speed control
