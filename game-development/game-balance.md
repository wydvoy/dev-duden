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
