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

### deckbuilding (building a deck)
**Meaning:** Choosing which cards go into your deck so they support one another and follow a plan. It happens before a match in collectible card games, or during a run in deckbuilding games, where adding and removing cards is the core progression.
**Usage:** "Deckbuilding in the run feels flat, players just take every card because there's no downside."
**Related:** deck archetype, synergy, card draw, card upgrade
**Plain:** You pick the cards you will play with. Good choices work together, and a smaller deck shows your best cards more often.
**Simple:** Packing a small backpack for a hike, each item should help the others. Extra stuff makes the useful things harder to find.

### deck archetype (aggro, control, midrange)
**Meaning:** A recognizable style of deck with a shared game plan. Aggro attacks early with cheap cards, control stops threats and wins late with powerful ones, and midrange trades efficiently and takes over in the middle turns. Designers balance cards so several archetypes stay playable.
**Usage:** "Aggro wins too fast this patch, so control decks never get to their big cards."
**Related:** deckbuilding, metagame, tempo, mana curve
**Plain:** These are common ways to play a card game: rush the opponent, slow things down and win later, or do a bit of both.
**Simple:** In a race one runner sprints from the start, one saves energy for the finish and one keeps a steady strong pace.

### card draw (card advantage)
**Meaning:** Taking new cards from your deck, and the edge you gain by having more useful cards than the opponent. More cards mean more options each turn, so effects that draw or make one card answer several are highly valued in design and balance.
**Usage:** "That two-cost card draws two, it's pure card advantage and goes in every deck."
**Related:** draw pile, tempo, resource management, board wipe
**Plain:** The more cards you hold, the more choices you have. Getting extra cards is like getting extra chances to do something smart.
**Simple:** Two players cook from their own shelves. The one who keeps getting new ingredients can still make something when the other runs out.

### board tempo (initiative)
**Meaning:** How well each turn and resource is turned into pressure on the board, so that the opponent has to react instead of following their own plan. A cheap answer to an expensive threat gains tempo, while a slow turn gives it away.
**Usage:** "Bouncing their six-drop for two mana is a huge tempo swing."
**Related:** card draw, mana system, board state, deck archetype
**Plain:** Tempo is who is setting the pace. The player who keeps the other busy defending is ahead in tempo.
**Simple:** In table tennis the player who attacks makes the other run after each ball and leaves them no time to set up a shot.

### mana screw and mana flood
**Meaning:** Being stuck with too few resource cards to play anything (screw) or drawing mostly resource cards and little to use them on (flood). It happens in games where resources come from the deck, and many newer designs grant mana automatically to avoid it.
**Usage:** "We gave every player one energy per turn so nobody loses to mana screw."
**Related:** mana system, mulligan, deckbuilding, randomness
**Plain:** In some card games you need special cards to pay for the others. Bad luck can give you far too few or far too many of them.
**Simple:** You have recipes but no stove gas, or a full gas tank and nothing to cook. Either way dinner doesn't happen.

### mana system in card games (energy per turn)
**Meaning:** The rule that limits how much a player can do each turn by giving a budget of points that cards cost. The budget often grows over the match or refills every turn, which paces the game and forces choices between many small plays and one big one.
**Usage:** "With three energy per turn, a two-cost card has to feel clearly better than two one-costs."
**Related:** mana curve, card cost, tempo, mana screw and mana flood
**Plain:** Each turn you get some points to spend, and every card has a price. You can't play everything at once.
**Simple:** With pocket money for the week you can buy several small snacks or save it all for one bigger treat.

### card types (creature, spell, item)
**Meaning:** Categories that decide how a card behaves, such as creatures that stay in play and fight, spells that act once and are discarded, and items or equipment that attach or persist. Other cards can refer to types, which creates synergies and counters.
**Usage:** "Is a trap a spell or its own card type? The discount card cares."
**Related:** keyword ability, card text, synergy, trigger
**Plain:** Cards come in groups that follow different rules. One kind puts a fighter on the table, another does something once and is gone.
**Simple:** In a toolbox, a hammer stays with you and a nail gets used once. Knowing which is which tells you what to expect.

### card text (rules text, keywords)
**Meaning:** The words on a card that say what it does. Good rules text uses the same phrasing for the same effect, names timing and targets clearly and relies on defined keywords, so players and the rules engine read every card the same way.
**Usage:** "One card says destroy and another says remove. Fix the card text or players will expect different behavior."
**Related:** keyword ability, tooltip, trigger, localization
**Plain:** It is the instructions printed on a card. Clear and consistent wording prevents arguments about what should happen.
**Simple:** A recipe that sometimes says stir and sometimes mix for the same step makes you wonder if they differ.

### keyword ability (evergreen keyword)
**Meaning:** A single word or short phrase that stands for a defined rule, such as flying or taunt, so cards don't have to spell it out each time. Evergreen keywords appear in every set, while others show up only for a particular expansion.
**Usage:** "This effect is on twelve cards now, make it a keyword and add a hover tooltip."
**Related:** card text, tooltip, card types, card set rotation
**Plain:** It is a short label for a longer rule. Once players learn the word, they understand it on any card.
**Simple:** On a washing label one symbol means do not iron. You learn it once and read it on every shirt.

### stack (effect resolution order)
**Meaning:** In card games, the waiting line of played spells and abilities that resolve one at a time, last in first out, giving players a chance to respond before each one takes effect. Digital versions need it in the rules engine to settle interrupts and counters.
**Usage:** "The counterspell goes on the stack above the fireball, so it resolves first."
**Related:** trigger, priority, counterspell, card text
**Plain:** When cards react to each other, they wait in a pile. The one played last happens first, which lets it stop the ones below.
**Simple:** With a pile of plates, the one you put on last is the first one you take off again.

### trigger (on-play, on-death effect)
**Meaning:** An ability that starts by itself when a defined event happens, such as a card entering play, a unit dying or a turn ending. Games need clear ordering rules for triggers that fire at the same time and limits that stop endless loops.
**Usage:** "Two on-death triggers spawn each other forever, add a cap or a once per turn rule."
**Related:** stack, keyword ability, event system, combo
**Plain:** Some cards wait for something to happen and then react on their own. You don't have to activate them.
**Simple:** A motion sensor light switches on as soon as someone walks past. Nobody presses a button.

### summoning sickness
**Meaning:** The common card game rule that a unit can't attack on the turn it enters play. In some games it also blocks abilities that use the unit's action. It gives the opponent a turn to respond, and keywords such as charge or haste bypass it.
**Usage:** "The dragon has summoning sickness, so you get one turn to remove it before it swings."
**Related:** keyword ability, tempo, removal, haste
**Plain:** A newly played fighter has to wait until your next turn before attacking. The other player gets a chance to deal with it.
**Simple:** A new player who joins a board game mid-round has to wait for the next round before taking a turn.

### board state (board presence)
**Meaning:** Everything currently in play, including units, their stats and effects, and who has the stronger position. Board presence describes how much of it you control. The game logic, the UI and the AI all read the board state to decide what can happen next.
**Usage:** "Save the board state before resolving the combo so the replay can reproduce the bug."
**Related:** tempo, board wipe, lethal, game state
**Plain:** It is the picture of the table at this moment: what each player has out and who looks stronger.
**Simple:** Pausing a chess game and looking at the pieces shows who holds more of the board and what can happen next.

### board wipe (sweeper)
**Meaning:** A card or ability that removes many or all units at once. It lets a player who is behind reset the fight, and it punishes opponents who commit too much. Designers usually give it a high cost or a drawback.
**Usage:** "Aggro can't recover from a turn-four board wipe, push it to five mana."
**Related:** removal, board state, deck archetype, card draw
**Plain:** It is a single move that clears nearly everything off the table. It can rescue a player who was about to lose.
**Simple:** Sweeping all the pieces off a crowded table means both sides start building again.

### removal
**Meaning:** A card that gets rid of or disables one enemy unit, by destroying it, damaging it, returning it to hand or stopping it from acting. The amount and price of removal strongly affect whether big single threats are worth playing.
**Usage:** "There's so much cheap removal that nobody runs expensive creatures anymore."
**Related:** board wipe, tempo, counter, deck archetype
**Plain:** It is a card that deals with one of your opponent's fighters. You save it for the one that worries you most.
**Simple:** One fly swatter handles one fly. You wait to use it on the fly that bothers you most.

### topdeck (lucky draw)
**Meaning:** Drawing exactly the card you need from the top of the deck just when it matters. Topdecking can also mean having an empty hand and playing whatever you draw each turn. It creates tense comebacks, and too much of it can feel random.
**Usage:** "They had nothing in hand and topdecked the one burn spell that finishes me."
**Related:** card draw, randomness, draw pile, lethal
**Plain:** It is the lucky moment when the next card is the very one that saves or wins the game.
**Simple:** You dig into a bag of mixed keys for one last try and pull out the right one first.

### lethal (lethal check)
**Meaning:** Having enough damage available this turn to finish the opponent. A lethal check is looking through hand and board for that line, and game AI or puzzle modes compute it by trying possible sequences of plays.
**Usage:** "The AI missed lethal because it traded units first, run the lethal check before anything else."
**Related:** board state, burn, game tree, combo
**Plain:** It means you can win right now if you use your cards in the right way. Players pause to count before moving.
**Simple:** You need 20 points to win the round. Before playing, you add up your hand to see if you can reach it now.

### constructed and limited formats (draft format)
**Meaning:** Two ways to play a trading card game. Constructed uses decks built in advance from your collection, while limited uses only cards opened or picked for the event, as in draft or sealed. Card strength often differs a lot between the two.
**Usage:** "That common is useless in constructed but a bomb in draft."
**Related:** card pack, card set rotation, deckbuilding, metagame
**Plain:** In one style you bring a deck you prepared at home. In the other, everyone builds from new cards on the spot.
**Simple:** One cooking contest lets you bring your own recipe and ingredients. Another hands everyone a surprise basket and starts the clock.

### card set rotation (standard format)
**Meaning:** A schedule on which older card sets stop being legal in the main ranked or tournament format, often called standard. It keeps the metagame changing and limits the pool designers must balance, while older cards usually stay playable in other formats.
**Usage:** "That combo goes away at rotation, so we can skip the emergency nerf."
**Related:** card pack, metagame, constructed and limited formats, balance patch
**Plain:** Every so often older cards can no longer be used in the main mode. This keeps the game fresh for everyone.
**Simple:** A clothing shop clears last year's collection from the front window to make room for the new one.

### card pack (booster pack)
**Meaning:** A sealed or randomized bundle of new cards, usually with set odds for each rarity. In digital games it is a reward or purchase that raises design and legal questions, so drop rates, duplicate protection and pity rules need care.
**Usage:** "Log every pack opening, we need to prove the drop rates match what the store shows."
**Related:** loot box, drop rate, rarity, pity system
**Plain:** It is a surprise bag of game cards. You don't know which ones you get until you open it, and rare ones show up less often.
**Simple:** A pack of collector stickers hides what is inside, and the shiny one is much harder to get than the plain ones.

### card upgrade
**Meaning:** Improving one card for the rest of a run or collection, for example by lowering its cost, raising its numbers or adding an effect. Deckbuilding games offer it as a choice against other rewards, such as healing or removing a card.
**Usage:** "The upgrade preview should show old and new values side by side."
**Related:** deckbuilding, meta-progression, roguelike, reward choice
**Plain:** You make one of your cards stronger, and it stays that way for the rest of your journey through the game.
**Simple:** Sharpening your favorite kitchen knife makes it work better every time you use it after that.

### curse card (status card)
**Meaning:** A harmful or useless card added to a deck, often by enemies or risky choices. It takes up draws and hand space or causes damage until removed. Designers use it as a price for strong rewards or as enemy pressure.
**Usage:** "The greedy shrine gives a relic but shuffles a curse card into your deck."
**Related:** deckbuilding, draw pile, risk and reward, card types
**Plain:** It is a bad card that gets in your way. Each time you draw it, you miss out on something useful.
**Simple:** A single sock with a hole in your drawer keeps turning up when you want a good pair.

### unit counter (counter unit)
**Meaning:** A unit type that is strong against another type, such as spearmen against cavalry. A web of counters means no single army wins every fight, which rewards scouting and mixing unit types.
**Usage:** "Pikes are supposed to counter knights, but they die before they hit. Check the bonus damage."
**Related:** rock-paper-scissors balance, unit composition, scouting, balance
**Plain:** Some fighters are especially good at beating certain others. You choose yours based on what your opponent builds.
**Simple:** An umbrella beats rain but is no help against cold. You pick what to carry after looking at the sky.

### tech tree choice (branch choice)
**Meaning:** Deciding which upgrades or unlocks to research first when you can't afford everything at once. Meaningful branches trade economy, defense and offense against each other, and an obviously best path is a sign of poor balance.
**Usage:** "Everyone takes the cavalry branch first, so the other two branches need a buff."
**Related:** tech tree, build order, economy vs army, balance
**Plain:** You pick which new abilities to learn first. Choosing one means the others come later.
**Simple:** With time for only one course this term, you choose cooking or driving, and what you learn shapes your next months.

### economy vs army (greed vs safety)
**Meaning:** The central strategy tradeoff between spending on income, which pays off later, and spending on units, which protects or attacks now. Playing greedy grows faster but leaves you open to early attacks, and scouting tells you how much you can risk.
**Usage:** "They skipped units for a third base, that's greedy and we can punish it now."
**Related:** timing attack, worker unit, expansion base, scouting
**Plain:** You either invest to get richer later or defend yourself now. Doing too much of one leaves you weak in the other.
**Simple:** A farmer can plant more seed for a bigger harvest or spend the money on a fence before the deer arrive.

### worker unit (villager)
**Meaning:** A basic unit that gathers resources, constructs buildings and sometimes repairs. Workers drive the economy, so their number, safety and idle time matter, and games often add idle worker buttons and automatic gathering.
**Usage:** "Workers idle after finishing a barracks, send them back to the nearest resource."
**Related:** resource gathering, economy vs army, harassment, pathfinding
**Plain:** These are the little helpers that collect materials and build things. Without them you can't afford an army.
**Simple:** On a building site the people carrying bricks aren't fighting anyone, but nothing gets built without them.

### supply cap (population limit)
**Meaning:** The maximum number of units a player may have, often raised by building houses or depots up to a hard limit. It forces choices about army makeup and also keeps pathfinding, AI and rendering costs bounded.
**Usage:** "Lower the supply cap in eight-player matches, the simulation can't keep up."
**Related:** worker unit, production queue, unit upkeep, performance budget
**Plain:** You can only have so many units at once. To get more room you usually build houses, up to a fixed maximum.
**Simple:** A bus has a set number of seats. A second bus lets more people ride, but the road only fits so many buses.

### production queue
**Meaning:** The ordered list of units, buildings or research a structure will make one after another, often paid for when queued. The UI shows progress and allows canceling with a refund according to the game's rules.
**Usage:** "Canceling from the middle of the production queue refunds the wrong amount."
**Related:** build order, rally point, supply cap, resource management
**Plain:** You line up what you want made, and the building works through the list by itself.
**Simple:** A bakery takes cake orders in a row and bakes them one at a time while you get on with other things.

### fog exploration (scouting)
**Meaning:** Sending units or abilities into unexplored or hidden areas to learn the map and what opponents are building. The information guides counters and timing, and the fog of war logic must also stop clients from seeing what they shouldn't.
**Usage:** "Scout at two minutes, or you won't see the early rush coming."
**Related:** fog of war, line of sight, unit counter, timing attack
**Plain:** You send someone ahead to look around. What they find helps you prepare for what your opponent is doing.
**Simple:** In a dark house you shine a flashlight into each room to learn what is there before you walk in.

### expansion base (second base)
**Meaning:** An additional settlement placed near fresh resources to raise income. It costs money and time up front and spreads defenses thinner, so when to expand is a major decision in real-time strategy.
**Usage:** "The map needs a safer natural expansion, right now nobody dares to take one."
**Related:** economy vs army, worker unit, map control, harassment
**Plain:** You set up a second home base to collect more materials. It makes you richer but gives you more to protect.
**Simple:** A shop opens a second branch. It can earn more, but now two places need staff and locks.

### harassment (worker raid)
**Meaning:** Small, quick attacks that aim to disturb the opponent's economy and attention more than to win outright, often by killing workers. Fast or ranged units are typical, and designers add defenses so raids stay risky for both sides.
**Usage:** "Harassment with the fast scouts is free right now, turrets come too late."
**Related:** worker unit, economy vs army, micro, map control
**Plain:** These are little surprise attacks that make the other player lose resources and focus.
**Simple:** A seagull keeps grabbing fries at a picnic. It won't end the picnic, but everyone gets distracted and loses food.

### timing attack
**Meaning:** A strategy game attack launched during a short window when your army is temporarily stronger, for example right after an upgrade finishes or while the opponent invests in economy. It relies on a precise build order and on scouting.
**Usage:** "There's a timing attack the moment the armor upgrade lands, and defenders can't answer it."
**Related:** build order, economy vs army, scouting, balance
**Plain:** You strike at the exact moment you have an edge and your opponent isn't ready yet.
**Simple:** A team attacks just as the other side is changing players, before the new ones are in place.

### terrain bonus (defensive terrain)
**Meaning:** A change to combat or movement values based on the tile or ground a unit stands on, such as extra defense in forests or a penalty for crossing rivers. It makes position on the map part of the strategy.
**Usage:** "Show the terrain bonus in the combat preview so nobody wonders why the attack failed."
**Related:** zone of control, high ground, movement cost, combat forecast
**Plain:** Where a fighter stands can make them harder to hit or slower to move. Smart players use hills and forests.
**Simple:** In a snowball fight, the person behind a wall on a slope is much harder to hit than one on open ground.

### zone of control (ZOC)
**Meaning:** The area next to a unit where enemy movement is restricted, for example by stopping them when they enter or raising the cost to leave. It lets a few units hold a line and shapes flanking in turn-based strategy.
**Usage:** "Cavalry ignores zone of control, which is why it keeps reaching our archers."
**Related:** flanking bonus, movement range, hex grid, terrain bonus
**Plain:** A unit watches the spaces around it, so enemies can't just walk past. They have to stop or slow down.
**Simple:** In soccer, a defender standing close by means you can't simply stroll past them.

### flanking bonus (facing)
**Meaning:** Extra damage or accuracy for attacking a unit from its side or rear, or from opposite sides with an ally. Games that use facing track which way each unit looks, so positioning and turn order matter.
**Usage:** "Flanking bonus should only apply if the ally is still able to act."
**Related:** zone of control, terrain bonus, action points, hit chance
**Plain:** Attacking from the side or behind hurts more, because the target is looking the other way.
**Simple:** It is much easier to tap someone on the shoulder from behind than when they are looking at you.

### supply line (logistics)
**Meaning:** A connection from a unit back to a city or depot through land it can use. Games with logistics weaken or damage cut-off armies, so cutting routes becomes a goal, and the game must recalculate connectivity as territory changes.
**Usage:** "The supply line check runs every turn with a flood fill from each depot."
**Related:** flood fill, zone of control, map control, attrition
**Plain:** An army needs a path home for food and ammunition. If the path is cut, the army grows weak.
**Simple:** A garden hose that gets pinched stops the water, even though the tap and the nozzle are both fine.

### unit stacking limit (one unit per tile)
**Meaning:** A rule for how many units may occupy one tile. Allowing large stacks concentrates force in one spot, while a limit of one spreads armies into lines and makes terrain and chokepoints matter, at the cost of harder movement and AI.
**Usage:** "With one unit per tile the AI jams itself at the bridge every time."
**Related:** chokepoint, hex grid, pathfinding, zone of control
**Plain:** The game decides how many fighters can stand on the same square. A low number forces them to spread out.
**Simple:** Only one car fits in each parking space, so a busy lot fills outward and narrow lanes jam.

### victory types (domination, science, culture)
**Meaning:** Different conditions that can win a strategy game, such as conquering rivals, finishing a science project or spreading cultural influence. They support several play styles, and each needs progress displays so others can see it coming and react.
**Usage:** "Science victory sneaks up on people, add a warning when the last project starts."
**Related:** win condition, tech tree, diplomacy system, victory points
**Plain:** There is more than one way to win, for example by fighting, by inventing or by becoming popular.
**Simple:** At a school fair one stall prize goes to the fastest, another to the best cake, another to the most votes.

### diplomacy system
**Meaning:** The rules for relations between factions: declaring war, making peace, alliances, trade and demands. It includes how AI players judge offers and remember past behavior, which players need to be able to read and predict.
**Usage:** "The diplomacy system lets the AI offer peace and declare war in the same turn."
**Related:** game AI, trade, victory types, reputation
**Plain:** It is how players or computer opponents talk, make deals and decide who is friend or enemy.
**Simple:** Children trading snacks remember who cheated last time and are less willing to swap with them again.

### simultaneous turns (WEGO)
**Meaning:** A turn structure where all players give orders at the same time and the game then resolves them together. It cuts waiting in multiplayer and adds prediction, but needs clear rules for conflicts, such as two units moving to one tile.
**Usage:** "With simultaneous turns, both sides can grab the same tile, so who gets it?"
**Related:** turn-based, turn order, lockstep, action resolution
**Plain:** Everyone plans their move in secret and then all moves happen at once. Nobody has to wait for others to finish.
**Simple:** In rock-paper-scissors both hands come out together, and you have to guess what the other will do.

### undo move (take-back)
**Meaning:** Letting a player reverse a move before it has lasting effects. It is easy with a stored history of commands or states, but usually disabled once hidden information was revealed or randomness was rolled, to prevent abuse.
**Usage:** "Allow undo for movement, but lock it as soon as the move uncovers fog."
**Related:** command pattern, turn-based, save state, replay system
**Plain:** It lets you take back a step you didn't mean to make, as long as you haven't learned anything new from it.
**Simple:** You can move your chess piece back while your finger is still on it, but not after your opponent has replied.

### worker placement
**Meaning:** A mechanic from board games where players take turns putting a limited number of pieces on action spaces to claim their effects. A taken space is usually blocked for others, so order and foresight matter. Digital strategy games use it too.
**Usage:** "Add a fourth action space, with three players the worker placement is too tight."
**Related:** turn order, resource management, engine building, action points
**Plain:** You have a few pawns and send each one to do a job. Once a job spot is taken, others have to choose something else.
**Simple:** With only one washing machine, whoever puts their clothes in first gets to use it this round.

### area control (area majority)
**Meaning:** A mechanic where players compete to hold the most presence in regions, and the leader in a region earns points or benefits when it is scored. It creates direct competition and decisions about where to spread or concentrate.
**Usage:** "Ties in area control score nothing right now, and players find that frustrating."
**Related:** victory points, map control, territory, scoring
**Plain:** The map is split into zones. Whoever has the most pieces in a zone gets the reward for it.
**Simple:** In a class vote each table decides together, and the side with the most hands at a table wins that table.

### engine building (tableau building)
**Meaning:** A design where players collect cards, buildings or upgrades that work together and produce more with each round. Early turns invest in the engine, later turns cash it in, and tableau building means laying these pieces out in front of you.
**Usage:** "The engine building takes off too late, matches end before combos pay out."
**Related:** combo, resource management, snowballing, victory points
**Plain:** You put together pieces that help each other, so you earn more and more as the game goes on.
**Simple:** A lemonade stand buys a juicer, then a bigger table. Each addition helps sell more cups every day.

### victory points
**Meaning:** A score gathered from many sources, such as territory, goals, buildings or cards, that decides the winner when the game ends or when someone reaches a target. It lets very different strategies compete on one scale.
**Usage:** "Hidden victory points keep the last round tense, nobody knows who's ahead."
**Related:** win condition, victory types, area control, scoring
**Plain:** You earn points for different achievements, and the one with the most at the end wins.
**Simple:** In a sports day, points from running, jumping and throwing are added up to pick the winning team.

### bluffing and hidden information
**Meaning:** Play built around things opponents can't see, such as cards in hand or face-down units, where you can mislead them about your strength or plans. Online versions must keep secret data on the server so modified clients can't read it.
**Usage:** "Don't send the opponent's hand to the client, hidden information stays on the server."
**Related:** fog of war, server authority, social deduction roles, game theory
**Plain:** Some things are kept secret, so you can act stronger or weaker than you are and make others guess.
**Simple:** In a guessing game you keep a straight face with bad cards, hoping the others think you hold good ones.

### auction mechanic (bidding)
**Meaning:** A mechanic where players offer money, points or other resources to win an item, turn order or right. Bids can be open or secret, and the format decides who pays what, which lets players set prices and balance themselves.
**Usage:** "Use a sealed bid auction for the draft so nobody waits on the last second."
**Related:** resource management, in-game economy, turn order, trade
**Plain:** Players compete by offering what they have, and the highest offer usually gets the prize.
**Simple:** At a charity sale two people keep raising their offer for a painting until one decides it costs too much.

### push your luck
**Meaning:** A mechanic where the player keeps choosing between taking what has been won so far or continuing for more at a rising risk of losing it. It creates tension from simple rules, and needs visible or learnable odds to feel fair.
**Usage:** "The dungeon is push your luck now: leave with the loot or go one floor deeper."
**Related:** risk and reward, randomness, probability, roguelike
**Plain:** You can stop and keep your winnings or try again for more, knowing one bad result can wipe them out.
**Simple:** You stack one more block on a tall tower for extra points, knowing it might all fall.

### social deduction roles (hidden roles)
**Meaning:** Secret identities given to players, some on a hidden team, who must work out or hide who is who through talk, votes and actions. Online games assign roles on the server and reveal only what each player should know.
**Usage:** "The traitor role leaks through the network packets, only send it to that player."
**Related:** bluffing and hidden information, matchmaking, voice chat, server authority
**Plain:** Everyone gets a secret part to play. Some try to fool the group while the others try to find them.
**Simple:** One child secretly ate the cookie, and everyone else asks questions to figure out who.

### tower placement (maze building)
**Meaning:** Choosing where towers go in tower defense. Where players may block paths, towers form a maze that lengthens the enemy route, so the game must recompute pathfinding and refuse placements that seal the route completely.
**Usage:** "Reject the tower placement if the A-star search finds no path to the exit."
**Related:** tower defense, A* pathfinding, creep wave, chokepoint
**Plain:** You decide where to build defenses. Clever spots force enemies to walk the long way past more of them.
**Simple:** Rearranging chairs makes someone zigzag across a room instead of walking straight, which gives you more time.

### bench and shop reroll (auto battler economy)
**Meaning:** In auto battlers, the bench stores units that aren't fighting, and the shop offers random units that can be bought or refreshed for gold. Managing both lets players collect copies to upgrade units within a shared or weighted pool.
**Usage:** "Rerolling is too cheap, everyone has upgraded units by mid game."
**Related:** auto battler, interest and win streak gold, drop rate, unit upgrade
**Plain:** You have a shelf of spare fighters and a shop with changing offers. Paying a little shows you new choices.
**Simple:** At a flea market you pay to see a fresh table of goods and keep spare finds in your bag for later.

### interest and win streak gold (auto battler income)
**Meaning:** Extra income in auto battlers: interest pays more the more gold you keep unspent, up to a cap, and streak bonuses reward several wins or losses in a row. It turns saving, spending and even losing into strategy.
**Usage:** "Loss streak gold is so high that throwing early rounds is the best play."
**Related:** bench and shop reroll, in-game economy, auto battler, comeback mechanic
**Plain:** You can earn bonus money by saving some of it or by winning or losing several times in a row.
**Simple:** A piggy bank that adds a coin for every ten you leave inside makes you think twice before spending.

### positioning in tactics games (threat range)
**Meaning:** Placing units with an eye on where enemies can move and attack next turn. Many tactics games highlight this threat range on the grid, computed from movement plus attack reach, so players can judge safe tiles.
**Usage:** "The threat range overlay ignores the archer's extra reach from high ground."
**Related:** movement range, grid-based combat, zone of control, flood fill
**Plain:** You look at which squares enemies can reach and hit, then decide where your fighters should stand.
**Simple:** Knowing how far a dog's leash stretches tells you where you can safely stand in the yard.
