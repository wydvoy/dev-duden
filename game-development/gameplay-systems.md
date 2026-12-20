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
