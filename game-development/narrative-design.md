# Narrative Design

Terms for story, dialogue and narrative systems in games.

### narrative design
**Meaning:** The game development discipline that shapes how story is delivered through gameplay, structure, dialogue, systems and the world. Narrative designers connect writing to mechanics, deciding where story beats happen and how player choice affects them.
**Usage:** "Narrative design wants the betrayal to happen during a mission, not in a cutscene, so players feel it."
**Related:** branching narrative, story beat, environmental storytelling, dialogue system
**Plain:** The job of deciding how a game tells its story through what the player does, not just through written lines.
**Simple:** Like a theme park ride designer who makes the story unfold as you move through the rooms.

### branching narrative
**Meaning:** A story structure where player choices split the plot into different paths, scenes or outcomes. Because content grows quickly with each branch, designers usually merge branches back together or track state instead of fully separate storylines.
**Usage:** "We can't afford a full branching narrative, so choices change dialogue and the ending but rejoin at each chapter."
**Related:** dialogue system, multiple endings, storylets, narrative design
**Plain:** A game story that changes direction based on the choices the player makes.
**Simple:** Like a choose-your-own-adventure book: pick page 12 or page 40 and the story goes differently.

### ludonarrative dissonance
**Meaning:** A conflict between what a game's mechanics encourage the player to do and what its story says about the character or world. It can undermine immersion, and designers aim to align gameplay and narrative instead.
**Usage:** "The hero is meant to be a pacifist, yet the XP system rewards killing everyone; that's ludonarrative dissonance."
**Related:** narrative design, game feel, emergence (emergent gameplay)
**Plain:** When what a game makes you do clashes with the story it tells, so the two feel out of step.
**Simple:** A story says your character hates stealing, but the game rewards you for robbing every house.

### multiple endings
**Meaning:** A design where a game can finish in different ways depending on the player's choices, performance or completion. Endings are usually decided by tracked flags, morality or reputation values, and they encourage replay.
**Usage:** "Which ending you get depends on three flags; let's show players a hint about the hidden one after the credits."
**Related:** branching narrative, morality system, replayability, save state
**Plain:** A game that can end in different ways depending on what the player did along the way.
**Simple:** Like a stage play where the audience votes, and the ending changes from night to night.

### morality system (karma, alignment meter)
**Meaning:** A game system that tracks the ethical weight of player choices, often as a good-to-evil score, and changes dialogue, abilities, companions or endings based on it.
**Usage:** "Sparing the boss should move karma towards good, but right now it's not hooked into the morality system."
**Related:** branching narrative, reputation system, multiple endings, player choice
**Plain:** A game feature that keeps score of whether your choices are kind or cruel and changes the story because of it.
**Simple:** Like a hidden report card for behaviour that decides how characters treat you later.

### reputation system (faction standing)
**Meaning:** A system tracking the player's standing with groups or factions as numeric values or tiers. Actions raise or lower standing, which unlocks or blocks quests, vendors, areas and dialogue.
**Usage:** "Helping the smugglers should drop your reputation with the city guard below friendly."
**Related:** morality system, quest system, branching narrative, progression system
**Plain:** A game feature that tracks how much each group in the world likes or dislikes you, opening or closing options.
**Simple:** Like being a regular at one café who gets a free coffee, while the rival café down the road ignores you.

### dialogue wheel (radial dialogue menu)
**Meaning:** A radial conversation interface that shows short paraphrased options around a circle, often in consistent positions for tones like friendly or aggressive. It speeds choice selection on a controller but risks the spoken line differing from the paraphrase.
**Usage:** "Keep the aggressive option at the bottom of the dialogue wheel every time so players learn the layout."
**Related:** dialogue system, radial menu, branching narrative, game UI
**Plain:** A circle of short reply choices that pops up in a game conversation so you pick what your character says.
**Simple:** Like a clock face where each number is a different way to answer someone.

### lore and codex (in-game encyclopedia)
**Meaning:** Lore is the background history, cultures and rules of a game world; a codex is the in-game encyclopedia that collects lore entries as players discover them, letting optional story live outside the main path.
**Usage:** "Move the history of the war into codex entries so the main quest stays short."
**Related:** world-building, environmental storytelling, narrative design
**Plain:** Lore is the made-up history of a game world. A codex is an in-game book that collects those facts as you find them.
**Simple:** Like the appendix at the back of a fantasy novel, filling up as you read.

### quick time event (QTE)
**Meaning:** A sequence, usually inside a cutscene, where the game shows on-screen button prompts that the player must press within a short time window, with success or failure changing the scene. They mix cinematics with interaction but can feel shallow.
**Usage:** "Make the QTE window longer on easy and allow holding instead of mashing for accessibility."
**Related:** cutscene, input buffer, game accessibility, game feel
**Plain:** A moment in a game movie scene where a button appears on screen and you must press it quickly to succeed.
**Simple:** Like a game of Simon Says during a film: press the shown button in time or the hero trips.

### emergent narrative
**Meaning:** Stories that arise from the interaction of game systems and player actions rather than from authored scripts, as in simulations or strategy games where players recount unique events. Designers enable it through rich, interacting rules.
**Usage:** "The colony sim has no plot; all the drama is emergent narrative from moods, weather and raids."
**Related:** emergence (emergent gameplay), storylets, systemic design, simulation
**Plain:** Stories nobody wrote in advance that happen on their own because of how the game's rules mix with the player's choices.
**Simple:** Like a family camping trip where nothing was planned, yet everyone tells the story of the storm for years.

### story beat (narrative beat)
**Meaning:** A single meaningful event that moves a story forward, such as a revelation, decision or confrontation. Writers and designers plan beats to structure pacing and place them on a beat chart alongside gameplay.
**Usage:** "The reveal is the key story beat of act two; it shouldn't happen in an optional side room."
**Related:** beat chart, narrative design, pacing, cutscene
**Plain:** One important moment that pushes the story forward, like a twist or a big decision.
**Simple:** Like the chapter headlines of a book: the knight leaves home, meets the dragon, makes a choice.

### silent protagonist
**Meaning:** A player character who never or rarely speaks, letting players project themselves onto them and avoiding lines that clash with their choices. Other characters carry the dialogue and react to the protagonist.
**Usage:** "Since it's a silent protagonist, the companion has to voice the objective after each scene."
**Related:** narrative design, player agency, dialogue system
**Plain:** A main character in a game who doesn't talk, so the player can imagine themselves in that role.
**Simple:** Like a mascot costume: anyone can step inside, because it has no voice of its own.

### storylets (quality-based narrative)
**Meaning:** A narrative architecture where the story is made of small, self-contained chunks, each with conditions on game state (qualities) that decide when it is available and effects that change state. It scales better than hand-built branching trees.
**Usage:** "Each storylet checks trust above three and the harbour unlocked, so new content slots in without rewiring the tree."
**Related:** branching narrative, emergent narrative, game state, narrative scripting language
**Plain:** A way of building game stories from many small scenes, each of which appears only when certain things are true in the game.
**Simple:** Like a deck of event cards where only cards matching the current season and weather can be drawn.

### narrative scripting language (Ink, Yarn Spinner)
**Meaning:** A writer-focused language for branching dialogue and interactive story, with syntax for choices, variables, conditions and jumps. Runtimes such as Ink or Yarn Spinner run the script in the engine and let writers iterate without engineers.
**Usage:** "Writers edit the Yarn files directly; the engine just listens for the commands and shows the lines."
**Related:** dialogue system, branching narrative, storylets, scripting language
**Plain:** A simple text format writers use to write game conversations with choices, which the game can then run directly.
**Simple:** Like a play script with notes like 'if the hero said yes, skip to scene 4'.

### audio log (collectible note, found document)
**Meaning:** Story told through found recordings, letters or notes that players pick up at their own pace. Audio logs can play while exploring, but logs that explain everything replace showing with telling.
**Usage:** "Let the audio log keep playing while they walk, otherwise everyone skips it."
**Related:** environmental storytelling, lore and codex, collectibles, narrative design
**Plain:** Notes and recordings lying around in a game that tell you what happened there.
**Simple:** Like finding old letters in an attic and slowly working out the family secret.

### illusion of choice (false choice)
**Meaning:** Options that seem to matter but lead to the same outcome, used to give players a sense of influence without the cost of full branches. It works while reactions acknowledge the pick and collapses when players compare notes.
**Usage:** "Both doors lead to the same room, but at least let the guard comment on the choice."
**Related:** branching narrative, player agency, meaningful choice, branch and bottleneck
**Plain:** A decision that feels important although the result is the same either way.
**Simple:** Like asking a toddler whether they want to go to bed hopping or walking.

### branch and bottleneck (foldback structure)
**Meaning:** A story structure in which paths split and then rejoin at key events, while variables remember what the player did. It keeps content manageable and still lets later scenes react to earlier choices.
**Usage:** "Use branch and bottleneck: three ways into the castle, one throne room, different dialogue."
**Related:** branching narrative, illusion of choice, story flags, golden path
**Plain:** The story splits into several paths that all meet again at important moments.
**Simple:** Like a hike with several trails that all pass through the same mountain hut for lunch.

### story flags (narrative state, quest variables)
**Meaning:** Stored values that record what has happened, such as a met character or a kept promise, and which dialogue and quests check. Without naming rules and a list they become contradictory and hard to test.
**Usage:** "The baker greets you as a stranger because nobody sets the met-baker flag in the side quest."
**Related:** dialogue system, quest system, save systems, storylets
**Plain:** Little notes the game keeps about what you've done, so characters can react later.
**Simple:** Like a waiter's notepad: no onions, birthday, already paid. Everyone who reads it knows how to act.

### exposition (info dump)
**Meaning:** Information about the world and earlier events that players need to understand the story. Delivered in long blocks it becomes an info dump, so good games spread it across play, conflict and places.
**Usage:** "Cut the two-minute exposition; let the burned village and one line from the smith do the job."
**Related:** environmental storytelling, lore and codex, teach by doing, cutscene
**Plain:** Background facts the audience needs to follow the story.
**Simple:** Like explaining the family tree at a wedding: one hint at a time, or people's eyes glaze over.

### three-act structure (setup, confrontation, resolution)
**Meaning:** A classic plot model that introduces the situation, escalates the conflict and then resolves it. In games the long middle dominates, so quests and gameplay need their own smaller arcs to keep it moving.
**Usage:** "Act two is twenty hours long, so give every region its own little three-act structure."
**Related:** story beat, hero's journey, interest curve, beat chart
**Plain:** A story in three parts: beginning, struggle and ending.
**Simple:** Cat climbs tree, cat can't get down, firefighter arrives: that's all three acts.

### hero's journey (monomyth)
**Meaning:** A story pattern in which a hero leaves an ordinary world, faces trials with helpers and enemies and returns changed. It fits levelling and quests well, but followed step by step it feels predictable.
**Usage:** "We're following the hero's journey so closely that testers predicted the mentor's death."
**Related:** three-act structure, story beat, quest system, character arc
**Plain:** An old story pattern: someone leaves home, survives adventures and comes back a different person.
**Simple:** Like a school exchange year in epic form: a nervous goodbye, odd food, new friends, and a changed you.

### character arc
**Meaning:** The inner change of a character over a story, for example from selfish to loyal. In games it must fit with what the player does in between, or the character's growth feels like it happens to someone else.
**Usage:** "Her arc is about trust, so let the player hand her the key instead of showing it in a cutscene."
**Related:** story beat, companion, ludonarrative dissonance, hero's journey
**Plain:** How a person in a story changes on the inside from beginning to end.
**Simple:** Like the grumpy neighbour who, by the last page, is baking you a cake.

### MacGuffin
**Meaning:** An object everyone in the story wants and that drives the plot, although what it actually is hardly matters. In games players expect an object they chased for hours to do something, so a pure MacGuffin can disappoint.
**Usage:** "The crystal is a MacGuffin right now; at least let players use it in the last level."
**Related:** fetch quest, story beat, exposition, main quest and side quests
**Plain:** A thing all the characters chase, whose exact purpose hardly matters.
**Simple:** Like the last chair in musical chairs: nobody needs that chair, but everyone runs.
