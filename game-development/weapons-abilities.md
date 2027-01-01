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

### weapon (weapon design)
**Meaning:** In game design, a tool defined by values such as damage, range, fire rate, accuracy and ammo, plus how it sounds, animates and feels. Its job is to offer a distinct choice with strengths and a clear weakness.
**Usage:** "This weapon does everything the other two do, so give it a real drawback."
**Related:** damage per second, weapon class, game balance, recoil
**Plain:** Something a character fights with, designed so each one plays differently.
**Simple:** Kitchen knives: a bread knife and a paring knife both cut, but you pick one for the job.

### weapon class (weapon archetypes)
**Meaning:** A family of weapons sharing a role and handling, such as rifles, shotguns, sniper rifles or melee weapons. Classes set player expectations about range and pace, and individual weapons vary within them.
**Usage:** "Shotguns shouldn't compete with rifles at mid range, that breaks the class."
**Related:** weapon, loadout, damage falloff, weapon balance
**Plain:** Groups of similar weapons, where each group is good at a different kind of fight.
**Simple:** Vehicle types: a van, a sports car and a tractor each suit different trips.

### magazine and reserve ammo
**Meaning:** Two ammo counts: the magazine holds rounds ready to fire, and the reserve holds what the player carries to refill it. Reloading moves rounds from reserve to magazine, which creates timing decisions and scarcity.
**Usage:** "Subtract only the missing rounds from the reserve on reload, not a full magazine."
**Related:** reload, ammo pickup, HUD, resource management
**Plain:** The bullets in the gun now, and the spare ones you carry to refill it.
**Simple:** Pens: one in your hand and a box in your bag for when it runs dry.

### infinite ammo and overheating (weapon heat)
**Meaning:** A design where a weapon never runs out but builds heat with each shot and locks or weakens when full, then cools. It limits sustained fire without ammo pickups and rewards firing in controlled bursts.
**Usage:** "Let heat drain faster when the player releases the trigger early."
**Related:** cooldown, magazine and reserve ammo, fire rate, resource meter
**Plain:** You never need more bullets, but shooting too long makes the weapon too hot to use for a moment.
**Simple:** A hair dryer that shuts off if run too long and works again once cool.

### projectile
**Meaning:** In games, an object such as an arrow, rocket or fireball that travels over time after being fired and checks for hits along its path. Players can see it and dodge it, unlike an instant hitscan shot.
**Usage:** "Sweep the projectile between frames or fast arrows will tunnel through thin walls."
**Related:** hitscan, travel time, tunneling, bullet drop
**Plain:** Anything shot or thrown that takes time to fly to its target.
**Simple:** A thrown snowball you can step out of the way of, unlike a flashlight beam that arrives at once.

### beam weapon (continuous laser)
**Meaning:** A weapon that fires a constant ray while the button is held, dealing damage in regular ticks to whatever it touches. It rewards keeping aim on target and is often limited by energy, heat or damage ramp-up.
**Usage:** "Apply beam damage per tick, not per frame, or high frame rates melt the boss."
**Related:** laser beam effect, hitscan, damage over time, infinite ammo and overheating
**Plain:** A weapon that sends out a steady line, hurting the target as long as you keep it pointed there.
**Simple:** A garden hose: the longer you keep it on the same spot, the wetter it gets.

### explosive barrel
**Meaning:** A level object that explodes when damaged, hurting and pushing everything nearby, including other barrels. It gives players a clever option and is usually colored distinctly so its danger and use are recognized at a glance.
**Usage:** "Put a barrel near the sniper nest, players love that shortcut."
**Related:** area of effect, chain reaction, environmental hazard, knockback
**Plain:** A container in the game world that blows up when shot, which can take out enemies standing near it.
**Simple:** A big red balloon full of paint: one pin and everyone around it gets splashed.

### grenade types (smoke, flash, frag)
**Meaning:** Thrown utility with different jobs: frag grenades deal blast damage, smoke blocks sight and flash grenades briefly blind. Having several types turns a throw into a tactical choice about damaging, hiding or opening a fight.
**Usage:** "Limit the loadout to one of each grenade type so players have to plan."
**Related:** flashbang, smoke screen, fuse timer, loadout
**Plain:** Different throwable items: one hurts, one creates a cloud to hide in, one dazzles.
**Simple:** Three tools in a bag, each solving a different problem: force, cover or distraction.

### flashbang (blind effect)
**Meaning:** A thrown item that whites out the screen and muffles sound for players who were looking at or near the burst, fading over a few seconds. How strong it is depends on distance, view angle and whether walls block it. Accessibility options can soften the flash.
**Usage:** "Check line of sight, people are getting flashed through walls."
**Related:** grenade types, line of sight, crowd control, photosensitivity
**Plain:** A burst that leaves you unable to see or hear well for a moment.
**Simple:** A camera flash right in your eyes, followed by spots that slowly clear.

### smoke screen
**Meaning:** A temporary cloud that blocks sight for players and, if designed to, for AI. The visuals and the gameplay blocking volume must match, or some players can see through while others can't.
**Usage:** "Low graphics settings thin out the smoke, which is an unfair advantage."
**Related:** grenade types, line of sight, AI perception, competitive integrity
**Plain:** A cloud used to hide movement, so others can't see what is behind it.
**Simple:** Drawing a curtain across a room for a few seconds while you slip past.

### land mine (proximity mine)
**Meaning:** A placed trap that detonates when an enemy touches it or comes within range, often after a short arming delay. Fair designs give a visible or audible tell, limit how many can be active and let them be destroyed.
**Usage:** "Add a beep and a red light so the mine isn't just a random death."
**Related:** trigger volume, area of effect, arming delay, area denial
**Plain:** A hidden explosive that goes off when someone walks too close.
**Simple:** A mousetrap left by the door: it waits until something comes near enough.

### sticky bomb (remote detonation)
**Meaning:** An explosive that attaches to a surface, object or character and is set off later by the player or a timer. It rewards planning and ambushes, and needs rules for how many can be placed and what happens when the owner dies.
**Usage:** "Attach the bomb to the hit bone so it moves with the enemy instead of floating."
**Related:** land mine, area of effect, attachment, fuse timer
**Plain:** An explosive you stick on something and set off when you choose.
**Simple:** A sticky note with an alarm: put it where you want and trigger it when the moment is right.

### boomerang weapon (returning projectile)
**Meaning:** A thrown weapon that flies out and comes back to the user, often able to hit enemies in both directions. While it is away the player may be unable to attack with it, which is the built-in cost.
**Usage:** "Clear the hit list when it turns around so the same enemy can be hit on the way back."
**Related:** projectile, spline path, hit detection, cooldown
**Plain:** A weapon you throw that returns to your hand.
**Simple:** A yo-yo: it goes out, does its thing and comes home before you can use it again.

### dual wielding
**Meaning:** Carrying and using a weapon in each hand at once, such as two pistols or two swords. Games usually balance the added damage with costs like lower accuracy, slower reloads or losing a shield.
**Usage:** "Dual pistols out-damage the rifle, widen their spread."
**Related:** weapon, loadout, off-hand, weapon balance
**Plain:** Fighting with one weapon in each hand.
**Simple:** Painting with a brush in both hands: more paint on the wall, less careful strokes.

### passive ability
**Meaning:** A power that works by itself without a button press, such as slow health regeneration or bonus damage from behind. It shapes how a character is played and should be communicated through icons or effects so players know it exists.
**Usage:** "Nobody notices the passive, add a glow when it triggers."
**Related:** active ability, perk, buff, proc
**Plain:** A built-in talent that is always working without you doing anything.
**Simple:** A thermos keeps drinks warm all day without being switched on.

### active ability (activated skill)
**Meaning:** A power the player deliberately triggers, such as a dash, shield or fireball, usually limited by a cooldown, resource cost or charges. Deciding when to use it is the core of its gameplay value.
**Usage:** "Queue the input so the ability fires right after the attack animation ends."
**Related:** passive ability, cooldown, mana, input buffering
**Plain:** A special move you use by pressing a button, and then often have to wait before using again.
**Simple:** A fire extinguisher on the wall: powerful when you grab it at the right moment, and it needs refilling after.

### toggle ability (switchable ability)
**Meaning:** A power switched on by one press and off by another, staying active in between. It usually drains a resource or trades one stat for another, so leaving it on is a decision.
**Usage:** "Auto-disable the toggle when mana hits zero and play a sound."
**Related:** active ability, mana, stance, upkeep cost
**Plain:** A special mode you turn on and off like a switch, often at some ongoing price.
**Simple:** Car headlights left on: useful while driving, but they drain the battery if forgotten.

### ability targeting (self, unit, ground target)
**Meaning:** The rule for how an ability picks where it acts: on the caster, on a chosen character, at a point on the ground or in a direction. It determines the needed input, range indicator and whether it can miss or be dodged.
**Usage:** "Make the heal unit-targeted and the meteor ground-targeted with a circle preview."
**Related:** area of effect, targeting reticle, quick cast, skillshot
**Plain:** How you tell the game where your power should go: yourself, someone else or a spot on the floor.
**Simple:** Putting on sunscreen, handing someone a drink or watering one patch of the garden.

### quick cast (smart cast)
**Meaning:** A control option where pressing an ability key casts it immediately at the cursor or current aim, skipping the targeting preview and confirm click. It is faster but gives less chance to check range before committing.
**Usage:** "Offer quick cast per ability, some people want the preview on the ultimate."
**Related:** ability targeting, input latency, targeting reticle, key binding
**Plain:** One press and the power goes straight to where your mouse points.
**Simple:** Taking a snapshot at once instead of first framing it on screen and then pressing.

### invisibility (cloak)
**Meaning:** A state that hides a character from enemy view, usually ending on attack, damage or a timer and countered by detection abilities. In multiplayer the server should withhold hidden positions where possible, so cheats can't reveal them.
**Usage:** "Keep a faint shimmer on moving cloaked players so there's counterplay."
**Related:** stealth, detection, counterplay, fog of war
**Plain:** A power that makes a character hard or impossible to see until they act or are found.
**Simple:** Playing hide and seek under a sheet that gives you away once you start moving around noisily.

### healing ability
**Meaning:** A skill that restores health to the caster or allies, instantly, over time or in an area. Its cost, cooldown and reduction effects strongly affect how long fights last and how much a team needs a support role.
**Usage:** "Healing outpaces damage in duels, add a longer cooldown."
**Related:** health regeneration, support role, healing reduction, time to kill
**Plain:** A power that gives back lost health to you or your teammates.
**Simple:** A first aid kit that a teammate can use on someone mid-game to keep them going.

### damage buff window (burst window)
**Meaning:** A short period when damage is raised, by a buff or an enemy weakness, that players try to fill with their strongest attacks. It creates rhythm in combat: build up, burst, recover.
**Usage:** "The boss stagger gives a burst window, save your ultimate for it."
**Related:** buff, cooldown alignment, vulnerability phase, damage per second
**Plain:** A brief moment when your hits count for more, so you use your best moves then.
**Simple:** A flash sale: for a short time everything you do is worth more, so you act quickly.

### ability upgrade path (ability augments)
**Meaning:** Choices that improve or change an ability over a run or a career, such as splitting a projectile or trading range for power. Good paths change how it is used, not only its numbers.
**Usage:** "Make the second augment a real fork, not ten more percent damage."
**Related:** skill tree, build variety, perk, progression system
**Plain:** Ways to grow a special power, often by picking one of several options that change what it does.
**Simple:** Choosing whether your bicycle gets a basket or racing tires: each changes how you use it.

### signature weapon (iconic weapon)
**Meaning:** A weapon strongly identified with a particular character or game through its look, sound and unique behavior. It carries identity and marketing value, so designers give it a special role that ordinary weapons don't fill.
**Usage:** "The hero's hammer needs its own sound set, it's the signature weapon."
**Related:** character identity, silhouette, audio design, weapon feel
**Plain:** The one weapon you instantly connect with a certain hero or game.
**Simple:** A detective's hat and magnifying glass: you know who it is from the object alone.

### weapon mastery (weapon progression)
**Meaning:** A progression system where using a weapon earns experience that unlocks attachments, perks, cosmetics or titles for it. It rewards commitment and encourages variety, but locking important stats behind it can disadvantage new players.
**Usage:** "Mastery should unlock sidegrades and skins, not straight power."
**Related:** experience points, unlock, progression system, weapon skin
**Plain:** The more you use a weapon, the more options and rewards you get for it.
**Simple:** A loyalty card for one café: keep going back and you earn extras there.

### weapon skin (weapon camo)
**Meaning:** A cosmetic change to a weapon's appearance, such as a texture, pattern or model variant, that leaves its stats alone. Skins are rewards or store items, and designers keep them from hiding what the weapon is.
**Usage:** "This skin makes the shotgun look like a rifle, that confuses opponents."
**Related:** cosmetic item, monetization, battle pass, texture swap
**Plain:** A new paint job for a weapon that changes how it looks, not how it performs.
**Simple:** A phone case: different style, same phone.
