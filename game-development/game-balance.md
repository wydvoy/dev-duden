# Game Balance

Terms for tuning difficulty, power, economy and fairness in games.

### skill ceiling and skill floor
**Meaning:** The skill floor is the minimum skill needed to use a character or mechanic effectively; the skill ceiling is how much room it leaves to keep improving. Designers often aim for low floors and high ceilings.
**Usage:** "The new hero has a high floor and a low ceiling; hard to pick up, nothing to master."
**Related:** mastery curve (skill curve), depth vs complexity, game balance (balancing, nerf and buff), learning curve
**Plain:** Skill floor is how hard something is to start using well; skill ceiling is how good you can eventually become at it.
**Simple:** Chess has a low floor, since you learn the moves in minutes, and a sky-high ceiling, since masters keep improving forever.

### dominant strategy
**Meaning:** A strategy that is always at least as good as every alternative regardless of what opponents do. When one exists, players converge on it and other choices stop being meaningful, so designers work to remove it.
**Usage:** "Rushing is a dominant strategy on small maps; every top player opens the same way."
**Related:** degenerate strategy, meaningful choice, game balance (balancing, nerf and buff), intransitive mechanics
**Plain:** A plan that is always the best choice no matter what, so there is no reason to do anything else.
**Simple:** Rock-paper-scissors where rock always wins: everyone would just pick rock and the game would be pointless.

### counterplay
**Meaning:** The actions an opponent can take to avoid, respond to or defeat a mechanic, such as dodging, blocking or exploiting a weakness. Mechanics without counterplay feel unfair even when statistically balanced.
**Usage:** "The stun has no counterplay; give it a wind-up so players can dodge it."
**Related:** telegraphing, game balance (balancing, nerf and buff), intransitive mechanics, one-hit kill
**Plain:** The ways a player can fight back against something an opponent does, so no move feels impossible to deal with.
**Simple:** In tag, the person chasing is strong, but you can still dodge, hide or run around a tree.

### snowballing (snowball effect)
**Meaning:** When an early lead gives resources or power that make further gains easier, so the advantage grows until the game is effectively decided. It shortens games and frustrates the losing side.
**Usage:** "First kill gives too much gold; matches snowball after five minutes."
**Related:** positive and negative feedback loops, comeback mechanic, game economy, player retention
**Plain:** When getting ahead early makes it easier to get even further ahead, until the leader can't be caught.
**Simple:** A snowball rolling downhill picks up more snow the bigger it gets, growing faster and faster.

### positive and negative feedback loops (game design)
**Meaning:** Game loops that change advantages over time: a positive loop amplifies success, rewarding the leader and ending games faster; a negative loop dampens it, helping trailing players and keeping games close.
**Usage:** "Kill bounties are our negative feedback loop against the snowball from objectives."
**Related:** snowballing, comeback mechanic, core loop, dynamic difficulty adjustment (DDA, difficulty rubber-banding)
**Plain:** A positive loop makes winners win more; a negative loop helps whoever is behind catch up, so games stay close.
**Simple:** In a kart race, leaders getting faster is positive; the last place getting the best power-ups is negative.

### power creep
**Meaning:** The gradual inflation of power as new items, characters or cards outclass older ones, often to make new content attractive. Over time it makes old content obsolete and forces broader rebalancing.
**Usage:** "Every new legendary is a bit stronger; power creep made the launch set unplayable."
**Related:** game balance (balancing, nerf and buff), live service game, stat budget, cost curve
**Plain:** New things added to a game keep being a little stronger than old ones, until the old ones become useless.
**Simple:** Each new phone model is better, so last year's feels slow even though it hasn't changed.

### character build (build diversity)
**Meaning:** The combination of choices that defines a character, such as skills, stats, gear and talents. Build diversity is how many distinct builds are viable; low diversity means everyone converges on the same few setups.
**Usage:** "Telemetry shows 80% of endgame players on the same build; build diversity is gone."
**Related:** skill tree (talent tree, tech tree), dominant strategy, meta, character customization
**Plain:** The set of choices that makes up how your character plays, like skills and equipment. Build variety means many different setups are worth using.
**Simple:** Choosing toppings for a pizza; a good menu has many great combinations, not just one everyone orders.

### depth vs complexity
**Meaning:** A design distinction: depth is the richness of meaningful decisions and strategies that emerge from a game, while complexity is the amount of rules and information players must learn. Good design maximizes depth per unit of complexity.
**Usage:** "This rule adds complexity but no depth; nobody makes a different decision because of it."
**Related:** meaningful choice, emergence (emergent gameplay), skill ceiling and skill floor, elegance
**Plain:** Depth means a game offers lots of interesting decisions. Complexity means it has lots of rules to learn. The best games are deep without too many rules.
**Simple:** Go has very few rules but endless strategy; a tax form has many rules but no interesting choices.

### perfect vs imperfect information
**Meaning:** A game has perfect information when every player can see the whole game state, as in chess, and imperfect information when some is hidden, as with hands in poker or fog of war. Hidden information adds bluffing, scouting and inference.
**Usage:** "Show enemy cooldowns? That moves us toward perfect information and kills the mind games."
**Related:** fog of war, input randomness vs output randomness, game theory, meaningful choice
**Plain:** With perfect information, every player can see everything in the game. With imperfect information, some things are hidden, so players must guess.
**Simple:** Chess, where every piece is visible on the board, versus card games where you can't see others' hands.

### degenerate strategy
**Meaning:** An unintended strategy, often exploiting a rule or edge case, that beats intended play while making the game boring or one-dimensional. It differs from a dominant strategy in being both strong and against the design's spirit.
**Usage:** "Players stand on the rock where the boss can't path; that's a degenerate strategy, fix the navmesh."
**Related:** dominant strategy, exploit, cheese strategy, game balance (balancing, nerf and buff)
**Plain:** A sneaky, unintended way to win that works too well and makes the game dull, usually by taking advantage of a rule the designers didn't think through.
**Simple:** Winning hide-and-seek by hiding at home: technically never found, but not really playing.

### intransitive mechanics (rock-paper-scissors balance)
**Meaning:** Balance where no option is universally best: each beats some options and loses to others, like rock-paper-scissors. It supports counter-picking and keeps multiple choices viable, as in unit counters.
**Usage:** "Pikes beat cavalry, archers beat pikes, cavalry beat archers; keep that loop intransitive."
**Related:** dominant strategy, counterplay, game balance (balancing, nerf and buff), elemental damage and weaknesses
**Plain:** A balance system where every option beats some others and loses to others, so none is best overall.
**Simple:** Rock beats scissors, scissors beat paper, paper beats rock, so every choice can win.

### input randomness vs output randomness
**Meaning:** Input randomness happens before a player decides, such as a dealt hand or random map, so players plan around it; output randomness happens after a decision, such as a hit roll, and can override skill. Designers mix them deliberately.
**Usage:** "Missing at 95% feels awful; move the randomness to input with random objectives instead."
**Related:** pseudo-random distribution (PRD), RNG (random number generator), perfect vs imperfect information, meaningful choice
**Plain:** Some chance happens before you choose, like the cards you are dealt. Other chance happens after you choose, like a dice roll deciding if your attack hits.
**Simple:** Planning a picnic around the weather forecast, versus planning it and then hoping it doesn't rain.

### pseudo-random distribution (PRD)
**Meaning:** A chance system where the probability of an effect starts low and grows after each failed attempt, resetting on success, so the average rate matches the stated chance but long streaks of luck or bad luck are rare.
**Usage:** "Crits use PRD, so a 25% crit can't miss twenty times in a row."
**Related:** pseudo-random number generator (PRNG), bad luck protection, input randomness vs output randomness, proc chance
**Plain:** A way of handling chance in games where each miss makes the next try a bit more likely to succeed, so luck feels fairer.
**Simple:** A bus that is more likely to come with every minute you wait, so you're never stuck at the stop forever.

### bad luck protection (pity timer)
**Meaning:** A system that guarantees or increasingly boosts a rare reward after a number of failed attempts, such as loot drops or crafting rolls. It caps how unlucky a player can get without changing the average rate much.
**Usage:** "Add bad luck protection to the mount drop; some players have run that raid 200 times."
**Related:** gacha pity / soft pity, pseudo-random distribution (PRD), loot table (drop table), player retention
**Plain:** A rule that makes sure an unlucky player eventually gets the rare prize after enough tries.
**Simple:** A claw machine that hands you a prize after twenty failed tries, so nobody leaves empty-handed forever.

### comeback mechanic (catch-up mechanic)
**Meaning:** A system that helps the losing side regain ground, such as bonus rewards for defeating leaders, better items for trailing players or faster respawns. It keeps games tense but can feel unfair if it punishes a deserved lead.
**Usage:** "Shutdown gold is our comeback mechanic; killing a fed player pays triple."
**Related:** positive and negative feedback loops, snowballing, dynamic difficulty adjustment (DDA, difficulty rubber-banding), super meter
**Plain:** A rule that gives the player or team that is behind a chance to catch up, so games stay exciting.
**Simple:** A head start for the youngest runner in a family race, so everyone has a fair chance.

### power curve (power progression)
**Meaning:** How player, enemy or item power grows over levels, time or content, often modeled as a linear, exponential or logistic function. It is paired with the difficulty curve so challenge keeps pace with progression.
**Usage:** "Our power curve goes exponential after level 40 while enemy health is linear, so the endgame is trivial."
**Related:** difficulty curve (pacing curve), level scaling, stat budget, balance spreadsheet
**Plain:** How fast characters or items get stronger as the game goes on, planned so challenges stay matched to the player.
**Simple:** A child's pocket money rising each birthday, planned so it keeps pace with the bigger things they want to buy.

### stat budget (power budget, item budget)
**Meaning:** The total stat value an item, unit or card of a given level or rarity is allowed, with each stat assigned a cost. Designers spend the budget across stats so items differ in shape but match in overall power.
**Usage:** "This sword is twenty points over its stat budget; drop the crit or the attack speed."
**Related:** cost curve, power curve, balance spreadsheet, item level
**Plain:** A fixed number of points a game item can spend on its strengths, so items differ but none is simply better.
**Simple:** Building a fantasy football team with a fixed amount of money: you can buy one star or several good players.

### damage formula (damage calculation)
**Meaning:** The calculation turning attack stats, defense, multipliers, crits and modifiers into final damage, for example subtractive or divisive armor models. Its shape determines how stats scale and which builds become strong.
**Usage:** "Subtractive armor in the damage formula makes small hits do nothing against tanks; switch to divisive."
**Related:** damage system (damage types, resistances), armor and armor penetration, diminishing returns, balance spreadsheet
**Plain:** The math a game uses to work out how much damage an attack does, combining attack strength, defense and bonuses.
**Simple:** A shop's checkout total: base price, minus discounts, plus tax, gives what you actually pay.

### diminishing returns
**Meaning:** A balance rule where each additional point of a stat or repeated effect gives less benefit than the previous one, for example defense with hyperbolic scaling or crowd control that shortens on repeat. It prevents runaway stacking.
**Usage:** "Stuns get diminishing returns: half duration on the second, immune on the third."
**Related:** soft cap and hard cap, damage formula, stat budget, crowd control
**Plain:** Each extra bit of something helps a bit less than the last, so piling up too much of one thing stops being worth it.
**Simple:** The first slice of pizza is amazing, the fourth is okay, the eighth you barely enjoy.

### soft cap and hard cap (stat cap)
**Meaning:** Limits on a stat's value: past a soft cap each point gives reduced benefit, while a hard cap is an absolute maximum beyond which extra points do nothing. Caps keep specialized builds from breaking balance.
**Usage:** "Attack speed hits a soft cap at 200% and a hard cap at 250%."
**Related:** diminishing returns, level cap, stat budget, character build
**Plain:** A soft cap is the point where adding more of something starts helping less. A hard cap is a limit you simply cannot go past.
**Simple:** A motorway where driving faster saves little time after a point, and the car's top speed is the hard limit.

### level cap (max level)
**Meaning:** The highest level a character can reach in a game or expansion. It bounds the power curve, marks the shift from leveling to endgame, and is often raised with new content.
**Usage:** "The expansion raises the level cap to 80, so every endgame item needs rescaling."
**Related:** power curve, endgame, experience points (XP), soft cap and hard cap
**Plain:** The highest level a player's character can reach.
**Simple:** The top belt in karate: once you reach it, you keep training, but there's no higher color to earn.

### level scaling (enemy scaling)
**Meaning:** Adjusting enemy stats, loot or content difficulty to match the player's level or party, either fully or within a range. It keeps content relevant but can erase the feeling of getting stronger if overused.
**Usage:** "With full level scaling, the starting wolves are as tough at level 50; cap the scaling per region."
**Related:** dynamic difficulty adjustment (DDA, difficulty rubber-banding), power curve, difficulty curve (pacing curve), open world
**Plain:** Enemies get stronger as your character gets stronger, so fights stay challenging.
**Simple:** A tennis coach who always plays just a little better than you, however much you improve.

### balance pass (tuning pass)
**Meaning:** A dedicated round of adjusting numbers such as damage, costs, cooldowns and rewards across a game or feature, usually using telemetry and playtest data. Passes are scheduled so changes are evaluated together, not piecemeal.
**Usage:** "Hold the damage tweaks; we'll fold them into next sprint's balance pass."
**Related:** game balance (balancing, nerf and buff), balance spreadsheet, tuning knobs, playtesting
**Plain:** A planned session where designers go through a game and adjust its numbers, like damage or prices, to make it fairer and more fun.
**Simple:** Tuning every string on a guitar together before a concert, rather than fixing one during the song.

### balance spreadsheet (tuning sheet)
**Meaning:** A spreadsheet model where designers define stats, formulas and curves for items, units and progression, compare options and export values into the game. It makes balance decisions explicit and testable before playtests.
**Usage:** "Change the curve in the balance spreadsheet and re-export; don't hand-edit the data files."
**Related:** data-driven design (table / asset-driven tuning), power curve, stat budget, damage formula
**Plain:** A big table where game designers set and compare all the numbers, like health and damage, to see if everything is fair.
**Simple:** A family budget spreadsheet showing at a glance whether spending on one thing leaves enough for the rest.

### tuning knobs (tunables, tuning variables)
**Meaning:** Values exposed to designers, through data files, editor fields or remote config, so gameplay can be adjusted without code changes. Good tunables are named clearly, have safe ranges and can be changed live during playtests.
**Usage:** "Make jump height a tuning knob so design can tweak it without a build."
**Related:** data-driven design (table / asset-driven tuning), remote config, balance pass, hot reload
**Plain:** Settings in a game that designers can change easily, without a programmer, to adjust how it plays.
**Simple:** Knobs on a stove: you change the heat while cooking without rebuilding the stove.

### cost curve (power-to-cost curve)
**Meaning:** A function mapping an item's or card's cost to the power it should deliver, used to balance cards, units and items consistently. Options above the curve are too efficient and those below are underpowered.
**Usage:** "This four-cost card is way above the cost curve; it plays like a six-drop."
**Related:** stat budget, power creep, power curve, balance spreadsheet
**Plain:** A rule of thumb that says how strong something should be for its price, so cheap things are weaker and expensive things stronger.
**Simple:** A bigger pizza should cost more; if a large costs the same as a small, everyone buys large.

### RNG (randomness in games)
**Meaning:** RNG, random number generator, is players' word for luck in a game: critical hits, loot drops, shuffles and spawns. Randomness adds variety, but large swings that decide outcomes feel unfair, so designers soften them.
**Usage:** "I lost that run to pure RNG, no healing dropped for three floors."
**Related:** pseudo-random number generator, seed, pity system, critical hit
**Plain:** The dice rolling behind the scenes that decides things by chance.
**Simple:** A board game die: it makes each round different, but losing only because of it feels rotten.

### additive vs multiplicative bonuses (percentage vs flat bonus)
**Meaning:** Flat bonuses add a fixed amount, percentage bonuses scale a value. Percentages can be summed together or multiplied one after another, and multiplication grows much faster, so the order of operations changes the result.
**Usage:** "Two +50 percent buffs give +100 if additive and +125 if multiplicative, pick one on purpose."
**Related:** base stats, damage formula, stacking, power creep
**Plain:** Bonuses can either be added up or applied on top of each other, and the second way grows much bigger.
**Simple:** Starting with 100 coins, adding 50 twice gives 200. Growing by half twice gives 225.

### base stats (base damage)
**Meaning:** The starting values of a character, item or skill before levels, equipment and temporary effects are applied. Bonuses often calculate from them, so a change to a base value ripples through the whole system.
**Usage:** "Don't raise base damage, every percentage modifier will amplify it."
**Related:** modifiers, additive vs multiplicative bonuses, attributes, scaling
**Plain:** The numbers something begins with, before any upgrades.
**Simple:** A plain pizza's price before you add any toppings.

### experience curve (XP curve)
**Meaning:** The function or table giving how many experience points each level needs. It usually rises, so early levels come quickly and later ones take longer, and it must be tuned against how fast XP is earned.
**Usage:** "The XP curve gets steep at level 20 and players drop off right there."
**Related:** experience points, level cap, grind, linear vs exponential growth
**Plain:** A plan for how much you have to do to reach each next level.
**Simple:** Saving for a bike, then a scooter, then a car: each next goal takes more pocket money than the last.

### linear vs exponential growth
**Meaning:** Linear growth adds the same amount each step, exponential growth multiplies by a factor each step. Games often use curves for costs and power, and exponential ones quickly produce huge numbers that make older content trivial.
**Usage:** "Upgrade costs are linear but income is exponential, so money stops mattering."
**Related:** experience curve, economy, scaling, power creep
**Plain:** Growing by the same step each time stays modest, while doubling each time explodes.
**Simple:** Adding one coin a day gives 30 coins in a month. Doubling daily gives hundreds of millions.

### effective health (EHP)
**Meaning:** How much raw damage a character can actually take once armor, resistances, shields and avoidance are counted alongside health. It lets designers compare defensive options that work differently.
**Usage:** "With 50 percent damage reduction the tank's EHP doubles."
**Related:** health, armor, damage reduction, time to kill
**Plain:** The real toughness of a character, counting protection as well as health.
**Simple:** A person with a thick coat can take twice as many snowballs before feeling cold.

### win rate
**Meaning:** The share of matches won by a character, deck, weapon or side. Balance teams read it together with pick rate, skill level and sample size, and they usually exclude mirror matches.
**Usage:** "The knight's win rate is high at low ranks but average at the top."
**Related:** pick rate and ban rate, mirror match, matchup, telemetry
**Plain:** How often something wins out of all the times it was played.
**Simple:** If your lucky racket wins seven of ten games, that's encouraging, though ten games don't prove much.

### pick rate and ban rate
**Meaning:** Pick rate is how often an option is chosen, ban rate how often players exclude it during draft. Together with win rate they show what is popular, feared or ignored, which may differ from what is strongest.
**Usage:** "Nobody picks the healer, and the assassin gets banned almost every game."
**Related:** win rate, draft phase, meta, balance
**Plain:** Counts of how often players choose something and how often they forbid it.
**Simple:** At an ice cream stand, some flavors are ordered constantly and some never, whatever the chef thinks is best.

### mirror match
**Meaning:** A match where both sides use the same character, faction or deck. Differences then come from skill, luck and turn order, and balance statistics usually leave these games out because their win rate is fixed at half.
**Usage:** "Filter out mirror matches before you look at the archer's win rate."
**Related:** matchup, win rate, first-mover advantage, pick rate and ban rate
**Plain:** Both players play with exactly the same thing.
**Simple:** Two people race in identical go-karts, so the car can't be the excuse.

### matchup (matchup chart)
**Meaning:** The expected advantage between two specific characters, decks or strategies. A matchup chart lists these as ratios or ratings, showing counters and characters that struggle against many others.
**Usage:** "That matchup is something like 3-7 for the grappler, they can't get in."
**Related:** counter pick, win rate, tier list, mirror match
**Plain:** How well one choice does against another particular one.
**Simple:** Rock does great against scissors and badly against paper. A chart writes down who beats whom and by how much.

### first-mover advantage (going first)
**Meaning:** The edge the player who acts first gains in a turn-based or symmetric game. Designers offset it with extra cards or resources for the second player, turn order swaps, bidding or side selection.
**Usage:** "Going first wins too much, give the second player one extra coin."
**Related:** komi, turn order, win rate, handicap system
**Plain:** Whoever starts may have a head start, so the game often gives the other player something in return.
**Simple:** The first child to the toy box gets the best pick, so the second gets to choose two.

### opportunity cost
**Meaning:** What a player gives up by making a choice, such as the other upgrade that slot or gold could have bought. Designers use it to make options meaningful even when none has a direct downside.
**Usage:** "The ring seems strong, but the opportunity cost of that slot is huge."
**Related:** trade-off, sidegrade, economy, build
**Plain:** When you choose one thing, you miss out on whatever else you could have had.
**Simple:** Spending Saturday at the zoo means not going to the beach, even though the zoo ticket was free.

### sidegrade
**Meaning:** An alternative that is different rather than better, trading one strength for another, such as more damage for slower fire. Sidegrades add variety and choice without power creep.
**Usage:** "Make the new rifle a sidegrade, or everyone will feel forced to unlock it."
**Related:** upgrade, trade-off, power creep, opportunity cost
**Plain:** A new option that is good at something else instead of simply stronger.
**Simple:** Swapping a big backpack for a small light one: less room, easier walking.

### strictly better
**Meaning:** Said of an option that is at least as good as another in every respect and better in at least one, at the same cost. The weaker one is then never the right pick, unless the rules give a reason.
**Usage:** "This sword has more damage, more speed and the same price, it's strictly better."
**Related:** dominant strategy, sidegrade, power creep, balance
**Plain:** One choice beats another on every point, so nobody would sensibly pick the other.
**Simple:** Two identical chocolate bars at the same price, but one is bigger. The small one just sits on the shelf.

### payoff matrix
**Meaning:** A table listing the outcome for every combination of choices by two players, such as attack, block and throw. Designers use it to spot options that are always best or never worth choosing.
**Usage:** "Write the payoff matrix for block, throw and strike before tuning numbers."
**Related:** game theory, Nash equilibrium, mix-up, dominant strategy
**Plain:** A grid showing what happens to each side for every pair of moves.
**Simple:** A small chart for rock, paper, scissors: find your throw on one side, theirs on top, and read who wins.

### game theory
**Meaning:** The mathematical study of decisions where each player's outcome depends on others' choices. Game designers use it to analyze mixed strategies, bluffing and incentives, knowing real players don't always act rationally.
**Usage:** "Basic game theory says if throw beats block too hard, nobody will block."
**Related:** payoff matrix, Nash equilibrium, zero-sum game, strategy
**Plain:** A branch of math about making choices when your result depends on what others do.
**Simple:** Deciding which way to dive for a penalty kick depends on guessing what the kicker guesses you'll do.

### Nash equilibrium
**Meaning:** A set of strategies where no player can do better by changing only their own. In games with counters it is often a mix of choices at certain frequencies, which designers can shift by changing rewards.
**Usage:** "Make the grab hit harder and the equilibrium shifts toward more jumping."
**Related:** game theory, payoff matrix, mixed strategy, meta
**Plain:** A standoff in which nobody gains by switching tactics on their own.
**Simple:** In rock, paper, scissors, both picking each at random a third of the time leaves neither anything better to try.

### zero-sum game
**Meaning:** A situation where one side's gain equals the other's loss, so the total stays the same. Many duels are zero-sum, while cooperative and economy games can create or destroy value for everyone.
**Usage:** "Loot stealing makes it zero-sum, and that's why the co-op mood turned sour."
**Related:** game theory, cooperative play, competition, payoff matrix
**Plain:** Whatever one player wins, the other loses.
**Simple:** Two people share one cake: a bigger slice for you means a smaller one for me.

### kingmaking
**Meaning:** In games with three or more players, a player who can no longer win decides which of the others does. Hidden scores, limited direct attacks and reasons to keep competing reduce it.
**Usage:** "The last player just attacks the leader out of spite, that's kingmaking."
**Related:** multiplayer design, runaway leader, player elimination, hidden information
**Plain:** Someone who has already lost gets to choose who wins.
**Simple:** The third runner can't win, but can step aside for one friend and block the other.

### runaway leader
**Meaning:** A player who gains so much advantage that others can't realistically catch up, often because winning gives resources that produce more winning. Catch-up mechanics, shorter games or limits on snowballing help.
**Usage:** "Whoever takes the first mine is a runaway leader by minute ten."
**Related:** snowballing, catch-up mechanic, rubber banding, positive feedback loop
**Plain:** One player gets so far ahead that the rest of the game feels decided.
**Simple:** In Monopoly-like games, the richest player collects rent and buys even more, while others only fall behind.

### stalemate
**Meaning:** A state where neither side can make progress, for example two defensive teams waiting or units that can't hurt each other. Rules such as timers, shrinking zones, overtime or repetition limits force an ending.
**Usage:** "Both teams camp their base, add sudden death to break the stalemate."
**Related:** turtling, sudden death, win condition, overtime
**Plain:** Nobody can move the game forward, so it drags on without a winner.
**Simple:** Two people in a narrow doorway, each waiting politely for the other to go first.

### Monte Carlo simulation (automated balance simulation)
**Meaning:** Running thousands of automated fights or runs with random outcomes to estimate win rates, damage or economy results. It compares options quickly, but only as well as the bots imitate real player decisions.
**Usage:** "Simulate ten thousand duels overnight and flag anything far from even."
**Related:** RNG, win rate, bot, playtesting
**Plain:** Letting the computer play a situation over and over to see how it usually turns out.
**Simple:** Rolling dice ten thousand times to learn which total shows up most, instead of guessing.

### perceived fairness
**Meaning:** What players feel is fair, which can differ from the math. Streaks of bad luck or unseen hits feel rigged even when correct, so games use feedback and gentler randomness.
**Usage:** "The odds are right, but perceived fairness is terrible after three misses in a row."
**Related:** RNG, fudged odds, pity system, feedback
**Plain:** Whether a game feels fair to the person playing, whatever the numbers say.
**Simple:** A coin can land tails five times honestly, but you'll still suspect it.

### asymmetric balance
**Meaning:** Balancing sides that have different abilities, units or goals so each has a comparable chance to win. It creates variety and identity but needs much more testing than mirrored sides.
**Usage:** "One player is the monster and four are hunters, so asymmetric balance is the whole project."
**Related:** asymmetric gameplay, faction, matchup, win rate
**Plain:** The sides play very differently but should have an equal shot at winning.
**Simple:** A cat and a mouse game where the cat is faster but the mouse fits through holes.

### skill bracket balance
**Meaning:** The fact that an option's strength depends on player skill. Something easy to use may dominate beginners while a demanding one only shines at the top, so data is split by rank before changes.
**Usage:** "The turret is oppressive in low brackets and useless for pros, which one do we balance for?"
**Related:** skill floor, skill ceiling, win rate, matchmaking
**Plain:** What's strong for new players may be weak for experts, and the other way around.
**Simple:** Training wheels win among small children and only slow down a racing cyclist.

### rework (character rework)
**Meaning:** A substantial redesign of a character, weapon or system, changing abilities and how it plays because number tweaks can't fix it. It can alienate players who liked the old version.
**Usage:** "Numbers won't save the summoner, they need a rework."
**Related:** balance patch, game balance, buff, game design
**Plain:** Rebuilding something in the game instead of just making it a bit stronger or weaker.
**Simple:** If a chair keeps wobbling however you tighten the screws, you redesign the legs.

### shots to kill (STK)
**Meaning:** The number of hits needed to defeat a target with a given weapon, at a given range and hit location. Small damage changes matter mainly when they cross a threshold that changes this number.
**Usage:** "Against 100 health, going from 33 to 34 damage makes it three shots instead of four."
**Related:** time to kill, damage falloff, fire rate, breakpoint
**Plain:** How many hits it takes to take someone out.
**Simple:** Knocking down a fence post takes three hammer blows. A slightly harder swing only matters if it saves one of them.

### damage variance (min-max damage)
**Meaning:** The random spread of damage between a minimum and maximum. A small spread adds texture, while a large one makes outcomes less predictable and planning harder, especially near lethal thresholds.
**Usage:** "With 10 to 90 damage variance, tactics don't matter, tighten the range."
**Related:** RNG, critical hit, shots to kill, damage formula
**Plain:** Each hit does a somewhat different amount within set limits.
**Simple:** Scooping sweets by hand: you always get some, but never quite the same number.

### fudged odds (hidden luck help)
**Meaning:** Secretly adjusting random results so they feel right to players, such as treating a shown 90 percent as higher or preventing long miss streaks. It eases frustration but can damage trust if discovered, especially where money is involved.
**Usage:** "We fudge the odds in single player, but never for paid loot boxes."
**Related:** perceived fairness, pity system, RNG, pseudo-random distribution
**Plain:** The game quietly tilts luck in your favor while showing a different number.
**Simple:** A grown-up lets the dice "accidentally" roll again when a child has been unlucky all evening.

### reward schedule (reward pacing)
**Meaning:** The plan for when and how often players receive rewards, at fixed or variable intervals and in different sizes. It shapes motivation, and manipulative variable rewards tied to spending raise ethical and legal concerns.
**Usage:** "There's nothing new between hour two and five, fix the reward schedule."
**Related:** progression, loot table, retention, variable reward
**Plain:** The timing of the treats a game hands out, such as new items or levels.
**Simple:** A hike with a view every so often keeps you walking more than one view at the very end.

### difficulty spike
**Meaning:** A sudden jump in challenge compared with what came before, which can stall or drive away players. Playtests and death or retry data locate it, and fixes include practice beforehand, checkpoints or tuning.
**Usage:** "Deaths triple at the bridge, that's a difficulty spike."
**Related:** difficulty curve, checkpoint, playtesting, heatmap
**Plain:** A point where the game suddenly becomes much harder.
**Simple:** A gentle hill walk that turns into a ladder up a cliff.

### handicap system
**Meaning:** Rules that give a weaker player an advantage, such as extra health, points or pieces, so mismatched opponents can have a close game. It works best when chosen openly.
**Usage:** "Add a handicap slider so friends of different skill can still play together."
**Related:** matchmaking, difficulty, rating, first-mover advantage
**Plain:** A deliberate head start for the less experienced player.
**Simple:** A parent starts a race ten steps behind their child, so both have to try.

### economy simulation
**Meaning:** A model of how currency and resources are earned and spent over many hours, in a spreadsheet or code. It reveals inflation, shortages and how long goals take for different kinds of players.
**Usage:** "The economy sim says everyone is swimming in gold by hour eight."
**Related:** currency sink, faucet, inflation, time to max
**Plain:** Calculating in advance how players' money in a game will come in and go out.
**Simple:** Planning a household budget for the whole year to see in which month the money runs out.

### time to max (progression length)
**Meaning:** The playing time needed to reach the level cap, unlock everything or finish a progression track. Designers estimate it for casual and dedicated players to judge pacing and grind.
**Usage:** "Time to max is 400 hours, most players will never see the last weapons."
**Related:** experience curve, grind, level cap, battle pass
**Plain:** How long it takes until you've earned all there is.
**Simple:** How many weeks of stickers it takes to fill the whole album.

### buff vs nerf philosophy (buff over nerf)
**Meaning:** The choice between strengthening weak options or weakening strong ones. Buffing feels better to players but repeated buffs cause power creep, so healthy balancing usually uses both.
**Usage:** "Buff over nerf sounds nice until every hero can one-shot you."
**Related:** buff, power creep, game balance, balance patch
**Plain:** Whether to raise up the weak or rein in the strong when things are uneven.
**Simple:** One chair leg is too long: you could lengthen three or trim one.

### elegance (elegant design)
**Meaning:** Getting much depth and variety from few, simple rules that interact well, without many exceptions. Designers judge a mechanic by what it adds compared with what players must learn.
**Usage:** "Cut that special case, the rule is more elegant without it."
**Related:** emergent gameplay, depth vs complexity, game design, mechanics
**Plain:** A game that's quick to learn yet offers lots of interesting choices.
**Simple:** A ball and two goals give endless different matches with very little to explain.
