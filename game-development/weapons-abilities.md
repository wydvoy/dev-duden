# Weapons and abilities

Terms for how weapons, attacks and special abilities work and are tuned.

### fire modes (semi-automatic, burst, full auto)
**Meaning:** How a weapon fires while the trigger is pressed or held: one shot per press, a fixed group, or continuously. Queuing a press slightly early keeps fast single shots from being lost.
**Usage:** "Buffer the semi-auto click by 50 milliseconds, it feels like the gun ignores me."
**Related:** rounds per minute, input buffering, recoil and spread, loadout
**Plain:** Whether a gun shoots once, a few times or without stopping when you pull the trigger.
**Simple:** A stapler, a triple stamp and a garden hose.

### rounds per minute (RPM, fire rate)
**Meaning:** How many shots a weapon can fire in a minute. At very high rates several shots can fall into one frame, so the code must fire by elapsed time and not once per frame.
**Usage:** "The 3,000 RPM minigun does less damage at 30 FPS because we only fire once per frame."
**Related:** damage per second, fire modes, frame-rate independence, time to kill
**Plain:** How fast a weapon shoots.
**Simple:** A drummer's speed: beats counted in one minute.

### reload and reload cancelling
**Meaning:** Refilling a weapon from carried ammunition, and interrupting that action. Designers choose the exact moment in the animation at which the ammunition counts, because players will cancel right after it.
**Usage:** "Add the ammo when the magazine clicks in, not at the end of the reload animation."
**Related:** animation cancelling, ammo economy, active reload, animation notifiers
**Plain:** Filling a weapon again, and stopping halfway if danger comes.
**Simple:** Refilling a water pistol while keeping an eye on your brother.

### active reload (timed reload bonus)
**Meaning:** A reload with a small timing game: pressing at the right moment finishes faster or adds damage, while a miss costs time.
**Usage:** "Make the active reload window wider on controller, the delay is higher there."
**Related:** reload and reload cancelling, risk versus reward, quick time event, frame-perfect
**Plain:** Pressing the button at the right moment makes you reload faster.
**Simple:** Catching the toast exactly as it pops up.

### recoil pattern (spray pattern)
**Meaning:** A fixed or partly fixed path along which a weapon climbs during continuous fire, so skilled players can learn to pull against it. Pure randomness can't be learned.
**Usage:** "Make the first ten bullets a fixed recoil pattern and only randomise after that."
**Related:** recoil and spread, skill ceiling and skill floor, input randomness vs output randomness, screen shake
**Plain:** The path a gun's aim takes while firing, which you can learn to counter.
**Simple:** A shopping trolley that always pulls left: after a while you steer against it.

### weapon sway and bob
**Meaning:** Small movements of the held weapon following breathing, walking and looking around, which make it feel heavy and alive. The shot should still go where the crosshair points.
**Usage:** "Lag the gun a little behind the mouse, but keep the crosshair honest."
**Related:** first-person camera, head bob, spring damper, weight
**Plain:** The gentle swinging of the weapon on the screen as you move.
**Simple:** A full shopping bag that swings a bit after you turn.

### charged attack (hold to charge)
**Meaning:** An attack that gets stronger the longer the button is held, trading safety for power. It needs clear stages in sound and picture so the player knows when it's ready.
**Usage:** "Play a click at full charge, players release the bow too early."
**Related:** telegraphing, risk versus reward, hold vs tap, projectile physics
**Plain:** Holding the button makes the hit stronger.
**Simple:** Pulling a slingshot further back before letting go.

### homing projectile (guided missile)
**Meaning:** A shot that steers towards its target with a limited turn rate, so it can still be dodged. Unlimited turning looks like magnetism and leaves no counterplay.
**Usage:** "Cap the homing at 90 degrees per second and stop it in the last metre."
**Related:** projectile physics, turn rate, steering, counterplay
**Plain:** A shot that follows its target, but can't turn endlessly.
**Simple:** A dog chasing a ball that overshoots when you change direction.

### target leading (predictive aiming)
**Meaning:** Aiming at where a moving target will be when the projectile arrives, calculated from distance, projectile speed and target velocity. AI that does it perfectly is unfair, so error is added.
**Usage:** "The archers use target leading, so walking in a straight line gets you killed; changing direction doesn't."
**Related:** projectile physics, AI handicaps, hitscan, extrapolation
**Plain:** Shooting at the spot where something will be, not where it is now.
**Simple:** Throwing a ball ahead of a running friend.

### penetration and ricochet (bullet through and bounce)
**Meaning:** Rules for shots that pass through targets or thin walls with less damage, or bounce off surfaces at flat angles. Both need several traces for each shot and a limit on the number of hits.
**Usage:** "Limit ricochet to three bounces or that corridor melts the CPU."
**Related:** hitscan, damage falloff, surface type, reflection vector
**Plain:** Whether a shot goes through things or bounces off them.
**Simple:** A stone skipping across water, and one that breaks the paper.

### splash damage (explosion falloff)
**Meaning:** Damage in a radius around an impact that falls with distance, usually blocked by walls through a line-of-sight test. Many games reduce it against the player who fired.
**Usage:** "The grenade hurts through the wall, trace from the splash centre to the chest."
**Related:** area of effect, damage falloff, line of sight, knockback
**Plain:** An explosion hurts everyone nearby, less the further away they stand.
**Simple:** Jumping in a puddle: those closest get wettest.

### deployables (turrets, traps, mines)
**Meaning:** Objects a player places that act by themselves or wait to be triggered. Limits on number, lifetime and placement keep them from filling the map and the server.
**Usage:** "Only two deployables per engineer, otherwise the last match had 60 turrets."
**Related:** summons, hazard, placement preview, tower defense
**Plain:** Things you put down that keep working on their own, such as a turret or a trap.
**Simple:** Setting a mousetrap and going to bed.

### summons (minions, pets in combat)
**Meaning:** Allies created by an ability that fight for the player for a time or until killed. They need rules for control, targeting, blocking and whether their damage counts as the player's.
**Usage:** "The summons block the doorway, let the player walk through their own minions."
**Related:** companion AI, deployables, aggro, cooldown
**Plain:** Helpers you call into the fight.
**Simple:** Whistling for your dogs when you need them.

### hyper armor (super armor)
**Meaning:** A state in which a character still takes damage but isn't interrupted by hits, usually during the heavy part of a slow attack.
**Usage:** "Give the greatsword hyper armor from frame 12, it never gets a swing out."
**Related:** poise, hitstun and blockstun, frame data, invincibility frames
**Plain:** You still get hurt, but nothing can stop your move.
**Simple:** A snowplough: you can throw snowballs at it, but it keeps going.

### riposte and execution (finisher)
**Meaning:** A strong follow-up attack that becomes possible after a parry, a broken guard or low enemy health, often with a paired animation and protection from other enemies.
**Usage:** "Make the player invincible during the execution or the archers ruin it."
**Related:** parry, blocking and guard break, motion warping, invincibility frames
**Plain:** A special final hit you may do when the enemy is open.
**Simple:** Scoring an open goal after the goalkeeper slips.

### perfect dodge (just dodge, witch time)
**Meaning:** A dodge in the last moment before a hit, rewarded with slow motion, a counterattack or energy. It turns defence into something players look for.
**Usage:** "The perfect dodge window is six frames, show it with a flash and a deeper sound."
**Related:** dodge roll, invincibility frames, time scale, risk versus reward
**Plain:** Dodging at the very last moment and getting a reward for it.
**Simple:** A bullfighter's step aside with the crowd cheering.

### elemental reactions (status combinations)
**Meaning:** Effects triggered when two elements meet on one target, such as water and lightning, so players combine attacks and characters. The number of pairs grows quickly with every new element.
**Usage:** "Seven elements are 21 possible reactions, do we really want to design them all?"
**Related:** elemental damage and weaknesses, buffs and debuffs, emergence, synergy
**Plain:** Two different effects mix and create a new, stronger one.
**Simple:** Vinegar and baking soda: harmless alone, a foam volcano together.

### status buildup (ailment gauge)
**Meaning:** A hidden or visible bar that fills with each hit of a type such as poison or bleed and triggers the effect when full, then usually resets with higher resistance.
**Usage:** "Show the bleed buildup under the health bar, people don't know why they explode."
**Related:** buffs and debuffs, damage over time, diminishing returns, health bar
**Plain:** Small hits add up until the effect suddenly happens.
**Simple:** Drops filling a glass until it runs over.

### damage type and resistance table
**Meaning:** A matrix of multipliers saying how strongly each attack type affects each kind of armour or enemy, usually kept in a sheet and not in code.
**Usage:** "Silver against undead is 1.5 in the resistance table, not hard-coded in the ghost."
**Related:** damage formula, elemental damage and weaknesses, data-driven design, balance spreadsheet
**Plain:** A list that says which attacks hurt which enemies most.
**Simple:** Rock, paper, scissors written out as a table.

### buff stacking rules
**Meaning:** How several copies or sources of an effect combine: refreshing the time, adding up, multiplying or keeping only the strongest. Unclear rules cause most runaway builds.
**Usage:** "Two haste buffs must not multiply, take the strongest and write the stacking rule in the tooltip."
**Related:** buffs and debuffs, stats and attributes system, diminishing returns, soft cap and hard cap
**Plain:** What happens when you get the same bonus twice.
**Simple:** Two umbrellas don't keep you twice as dry.

### skillshot (aimed ability)
**Meaning:** An ability that must be aimed and can miss or be dodged, unlike one that hits its target automatically. It can be stronger because it takes skill.
**Usage:** "Turn the stun into a skillshot, a guaranteed two-second stun has no counterplay."
**Related:** tab-target vs action combat, counterplay, telegraphing, projectile physics
**Plain:** An attack you have to aim yourself and that can miss.
**Simple:** Throwing a dart instead of pressing a doorbell.

### animation priority vs responsiveness (commitment)
**Meaning:** The choice of whether an attack must play out once started or can be interrupted by moving, dodging or other input. Long commitment feels weighty, and early cancelling feels quick.
**Usage:** "Our combat is stuck between the two: pick commitment or let dodge cancel everything."
**Related:** animation cancelling, responsiveness, weight, frame data
**Plain:** Whether you can change your mind after starting a move.
**Simple:** Jumping off a diving board, compared with walking down the stairs.

### weapon attachments (gunsmith, mods)
**Meaning:** Parts such as scopes, barrels and grips that change a weapon's stats, look or behaviour. Good attachments trade one strength for another; purely positive ones become mandatory.
**Usage:** "The long barrel needs a downside, or it isn't a choice but a tax."
**Related:** loadout, meaningful choice, recoil and spread, socket
**Plain:** Add-ons for a game weapon, such as a better scope, that change how it handles.
**Simple:** Like bicycle accessories: a basket carries more, but you won't win the race with it.

### pellet spread (shotgun pattern)
**Meaning:** The way a shotgun's shot is split into several pellets with their own directions and damage. A fixed pattern gives predictable results, while a random one can make identical shots deal very different damage.
**Usage:** "Use a fixed pellet spread; random shotguns feel unfair at mid range."
**Related:** recoil and spread, hitscan, damage falloff, input randomness vs output randomness
**Plain:** How the many small shots from one shotgun blast spread out.
**Simple:** Like throwing a handful of gravel: up close it all hits, from far away only a few stones do.

### sniper glint (scope glint)
**Meaning:** A bright flash shown to others when a player aims a powerful scope at them, warning of danger from long range. It gives targets a fair chance to react and discourages endless waiting.
**Usage:** "Without a glint nobody knows what killed them; turn it on above four times zoom."
**Related:** telegraphing, counterplay, aim down sights, camping
**Plain:** A flash of light that gives away someone aiming at you from far off.
**Simple:** Like sunlight blinking off binoculars on a hill: suddenly you know you're being watched.

### grenade cooking (fuse timing)
**Meaning:** Holding a live grenade before throwing so that it explodes sooner after landing and the target cannot run away. The longer the hold, the bigger the risk to the thrower.
**Usage:** "Show a ticking ring while cooking, so players know how close they are to losing a hand."
**Related:** charged attack, risk versus reward, splash damage, trajectory preview
**Plain:** Waiting a moment before throwing a grenade so that the enemy has no time to flee.
**Simple:** Like holding a water balloon with a leak: wait long enough, but not until it bursts on you.

### trajectory preview (throw arc, aim arc)
**Meaning:** A drawn curve that shows where a thrown object or jump will land, calculated by stepping the same physics forward in time. If the preview uses different drag or gravity from the real throw, players miss and blame the game.
**Usage:** "The trajectory preview ignores drag, so every throw lands short of the marker."
**Related:** projectile physics, jump arc from height and time, physics prediction, target leading
**Plain:** A dotted line that shows where your throw will land before you let go.
**Simple:** Like the chalk line a mini golf course would draw if it felt sorry for you.

### bow draw (draw weight, charge release)
**Meaning:** A ranged weapon pattern in which holding the button pulls the string and longer draws give more speed and damage. It demands a decision between a quick weak shot and a slow strong one, often limited by stamina.
**Usage:** "Full bow draw should take just under a second, with a small click when it's ready."
**Related:** charged attack, projectile physics, stamina system, feedback layering
**Plain:** Holding the button to pull a bow back further, which makes the arrow fly harder.
**Simple:** Like a rubber band on your finger: the further you pull, the more it stings on the other end.

### melee lunge (attack magnetism, soft lock)
**Meaning:** Automatically moving or turning an attacker a short distance toward the target so that a melee swing connects. It hides small aiming errors and animation gaps, but too much makes characters slide unnaturally.
**Usage:** "Cap the melee lunge at two metres; right now people fly across the street with a knife."
**Related:** motion warping, lock-on targeting, aim assist, melee hit detection
**Plain:** The game nudges you toward an enemy when you strike, so the hit lands.
**Simple:** Like magnets in toy trains: get close enough and the last bit happens by itself.

### weapon swap and holster (weapon switching)
**Meaning:** Changing the active weapon, including the lowering and raising animations and the time in which nothing can be fired. Swap speed is a balance value, and cancelling a slow recovery with a swap is a classic exploit.
**Usage:** "Swapping to the pistol must stay faster than reloading, or the sidearm has no job."
**Related:** reload and reload cancelling, loadout, animation cancelling, hotbar
**Plain:** Putting one weapon away and taking out another, which takes a short moment.
**Simple:** Like a cook putting down the pan and picking up the knife: quick, but not both at once.
