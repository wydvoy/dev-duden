# Strategy, card and roguelike systems

Terms for the systems behind strategy games, card games, roguelikes and factory games.

### unit selection (box select, marquee select)
**Meaning:** Choosing units by click, by dragging a rectangle or by double-clicking a type. Good versions prefer fighters over workers and never select enemy units by accident.
**Usage:** "Box select grabs the workers too, filter them out when soldiers are in the rectangle."
**Related:** RTS and 4X, control groups, world-to-screen projection, input handling
**Plain:** Drawing a box around the units that you want to command.
**Simple:** Lassoing the sheep, but not the dog.

### control groups (RTS hotkey groups)
**Meaning:** Saved selections bound to number keys, so a player can pick an army or building again at once, and often jump the camera there with a double press.
**Usage:** "Dead units have to be removed from their control group or key 2 crashes."
**Related:** unit selection, RTS and 4X, micro and macro, keybinding
**Plain:** A number key that remembers a team of units.
**Simple:** Speed dial on an old phone.

### attack-move (A-move)
**Meaning:** An order to walk to a point and fight anything met on the way, unlike a plain move, which ignores enemies.
**Usage:** "Our testers right-click into the base and lose everything, teach attack-move in mission one."
**Related:** RTS and 4X, target selection and threat scoring, aggro radius, rally point
**Plain:** Go there, but fight whoever gets in your way.
**Simple:** Walking to the shop and greeting everyone you meet, rather than rushing past.

### rally point
**Meaning:** The place newly produced units walk to by themselves, or the resource they start to collect.
**Usage:** "Set the rally point on the gold mine and the new workers start alone."
**Related:** unit selection, build order, attack-move, spawn point
**Plain:** The spot where new units gather.
**Simple:** "Everyone who arrives, please wait by the fountain."

### formation movement
**Meaning:** Keeping a group of units in an arrangement while moving, by giving each one a slot relative to a leader and matching speeds. Narrow passages need rules for breaking up and forming again.
**Usage:** "Let the formation collapse to a column at the bridge, or they fight over one slot."
**Related:** flocking / boids, steering, squad AI, path following
**Plain:** Units walk together in a fixed shape.
**Simple:** A marching band that gets thinner to pass through the gate.

### build order (opening)
**Meaning:** The planned sequence of buildings, workers and units in the first minutes of a strategy game. AI opponents often use scripted build orders before switching to general rules.
**Usage:** "Give the medium AI three build orders and let it pick by map size."
**Related:** RTS and 4X, metagame, economy balance, zerg rush and turtling
**Plain:** The order in which you build things at the start.
**Simple:** Laying the foundation, then the walls, then the roof.

### territory control (area influence)
**Meaning:** A system in which players own areas that give income, sight or points, taken by presence, buildings or influence spreading over the map.
**Usage:** "Territory should decay slowly when nobody is in it, otherwise there are no front lines."
**Related:** influence map, multiplayer game modes, 4X, resource nodes and gathering
**Plain:** Owning parts of the map and getting something for it.
**Simple:** Whose towel is on the deckchair.

### resource nodes and gathering
**Meaning:** Places in the world where players or workers collect materials, with a limited amount, a growth time or a rate per worker. Their position decides where conflict happens.
**Usage:** "Put the rich resource nodes in the middle so both sides have to leave home."
**Related:** virtual currency sinks and faucets, crafting system, territory control, respawn
**Plain:** Spots where you can collect things such as wood or ore.
**Simple:** Berry bushes that need a week until they are full again.

### automation and production chains (factory game systems)
**Meaning:** Gameplay in which machines turn inputs into outputs and pass them on, so the player's task becomes balancing rates and removing bottlenecks. Thousands of moving items require simplified simulation.
**Usage:** "Don't simulate every item on the belt as an object, store gaps per lane."
**Related:** management sim, throughput, resource nodes and gathering, data-oriented design
**Plain:** Building machines that make things and hand them on to other machines.
**Simple:** A sushi belt where each cook adds one part.

### placement preview (ghost building)
**Meaning:** A transparent copy of an object shown before building, coloured by whether the position is valid, with snapping and rotation. The server must check the position again when it's placed.
**Usage:** "Tell the player why the preview is red, 'blocked' isn't enough."
**Related:** base building, snapping, overlap query, server validation
**Plain:** A see-through version of a building that shows where it will stand.
**Simple:** Holding a picture against the wall before hammering in the nail.

### relics and passive items (run modifiers)
**Meaning:** Items collected during a run that change rules or add effects for the rest of it. Interesting ones change how you play and don't just add numbers.
**Usage:** "Plus five percent damage is a boring relic, make it 'first card each turn is free'."
**Related:** roguelike and roguelite, synergy, perks and talents, deckbuilder
**Plain:** Finds that change the rules for the rest of your run.
**Simple:** Joker cards that you keep on the table all evening.

### synergy (build synergy)
**Meaning:** When two or more items, cards or abilities are together worth more than separately. It is the main fun of build games and the main source of balance problems.
**Usage:** "Poison and multi-hit is the synergy everyone finds, give the others some help."
**Related:** character build, relics and passive items, combo system, degenerate strategy
**Plain:** Two things that become much stronger when used together.
**Simple:** Peanut butter and jam.

### enemy intent display
**Meaning:** Showing what each enemy will do next turn, which turns guessing into planning. It became a standard of deck-building games.
**Usage:** "Show the intent with the real number after armour, players calculate it wrong."
**Related:** deckbuilder, telegraphing, perfect vs imperfect information, turn order and initiative
**Plain:** The game shows what the enemy will do before it happens.
**Simple:** Playing against someone who says "I'm about to take your rook".

### exhaust and discard (card piles)
**Meaning:** Rules for where used cards go. Discarded cards are shuffled back later, while exhausted ones are gone for the fight, which allows strong effects without endless loops.
**Usage:** "The infinite combo goes away if the energy card exhausts."
**Related:** drafting, deckbuilder, infinite combo, draw pile
**Plain:** Whether a played card comes back later or is gone for now.
**Simple:** Washing a plate, compared with using a paper one.

### deck thinning
**Meaning:** Removing weak cards so the good ones are drawn more often. When a small deck is always best, designers make removal costly or reward larger decks.
**Usage:** "Removing a card should cost more each time, deck thinning is an auto-pick now."
**Related:** drafting, deckbuilder, dominant strategy, probability
**Plain:** Throwing out weak cards so that you see the good ones more often.
**Simple:** Clearing out your wardrobe until every shirt is a favourite.

### mana curve (cost curve of a deck)
**Meaning:** The spread of card costs in a deck, chosen so that there is something useful to play at every stage of the game.
**Usage:** "Your mana curve starts at four, so you do nothing for three turns."
**Related:** drafting, collectible card game, mana and resource systems, cost curve
**Plain:** Having cheap and expensive cards in a good mixture.
**Simple:** Coins and notes in a purse, so you can pay for everything.

### infinite combo
**Meaning:** A chain of effects that pays for itself and can be repeated without end. It is either forbidden by limits or accepted as a rare reward, but it must not freeze the game.
**Usage:** "Cap triggers at 100 per action so the infinite combo doesn't hang the client."
**Related:** synergy, combo system, degenerate strategy, exhaust and discard
**Plain:** A trick that you can repeat for ever.
**Simple:** A coin machine that always gives your coin back and a sweet too.

### branching run map (node map)
**Meaning:** A map of connected stops such as fights, shops and rest sites, where the player picks a path. It gives choice and planning with little level building.
**Usage:** "Guarantee a shop before the boss on every path of the node map."
**Related:** roguelike and roguelite, procedural content generation, risk versus reward, directed acyclic graph
**Plain:** A map of dots and lines where you choose your next stop.
**Simple:** A tube map on which you pick your own line home.

### choose one of three (reward draft)
**Meaning:** Offering a small random selection from which the player takes one, so chance and decision meet. Weighting the offer towards what already fits avoids useless choices.
**Usage:** "One of the three should always match a card they already have."
**Related:** drafting, roguelike and roguelite, meaningful choice, weighted random selection
**Plain:** You see three rewards and may keep one.
**Simple:** Three wrapped presents, and you may open only one.

### run-based structure (run)
**Meaning:** Dividing a game into complete attempts of limited length, each with a fresh start, so losing is cheap and variety matters more than length.
**Usage:** "Runs take 70 minutes, that's too long to lose to one bad boss."
**Related:** roguelike and roguelite, meta-progression, session length and session frequency, replayability
**Plain:** A game made of short full attempts, each beginning anew.
**Simple:** Rounds of cards with new hands each time.

### weighted random selection (weight table)
**Meaning:** Choosing from a list in which each entry has a weight, by adding up the weights and seeing where a random number lands. Changing one weight changes the chance of all the others.
**Usage:** "Rare has weight 5 out of 200 in total, so 2.5 percent, not 5."
**Related:** loot table, pseudo-random distribution, shuffle bag, gameplay RNG streams
**Plain:** Picking by chance, but with some things more likely than others.
**Simple:** A bag with ten red sweets and one gold one.
