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

### dialogue (game dialogue)
**Meaning:** The lines characters speak or display, which in a game also carry instructions, hints, reactions to player actions and character. Writers keep lines short because players may skip, interrupt or hear them many times, and conditions decide which line plays when.
**Usage:** "This dialogue tells the player where to go, so don't let it play while a fight is covering the audio."
**Related:** dialogue tree, bark, voice line, game script
**Plain:** What the characters in a game say. It tells the story and often helps the player know what to do.
**Simple:** A shopkeeper character who greets you, hints that wolves are out tonight and so nudges you to buy a torch.

### dialogue choice (player response)
**Meaning:** One of the replies or actions a player can pick during a conversation. A choice may change what is said next, a relationship or the plot, or only express attitude. The short label should match what the character then actually says.
**Usage:** "Players picked that dialogue choice expecting a joke and got a threat, rewrite the label."
**Related:** dialogue tree, branching narrative, persuasion check, delayed consequence
**Plain:** The answers you can pick when a game character talks to you.
**Simple:** A stranger asks for help and you choose between "Sure", "What's in it for me?" and walking away.

### game writer
**Meaning:** The person who writes a game's words: dialogue, barks, quest logs, item descriptions, tutorials and story scenes. The work includes fitting text to interface limits, voice recording and translation, and rewriting as levels and mechanics change.
**Usage:** "Ask the game writer before you cut that line, two later quests refer back to it."
**Related:** narrative designer, game script, story bible, localization
**Plain:** The person who writes what you read and hear in a game.
**Simple:** Like a screenwriter, except the audience can walk out of the room halfway through a sentence, so the script must cope.

### narrative designer
**Meaning:** The person who plans how the story reaches the player through levels, mechanics and choices, not only through text. They define quest structure, triggers and story states with designers and programmers, and make sure what the player does matches what the story says.
**Usage:** "The narrative designer wants the village to change after the fire, so we need a world state flag."
**Related:** game writer, level designer, quest, ludonarrative dissonance
**Plain:** Someone who decides how the story and the playing fit together, so the game tells it through what you do.
**Simple:** A museum planner who arranges rooms so visitors grasp the story just by walking through, not only by reading signs.

### story bible (lore bible)
**Meaning:** A living reference document with the facts of the game world: timeline, places, factions, characters, how they speak and what can and can't happen. The whole team checks it so that quests, art and dialogue don't contradict each other.
**Usage:** "Check the story bible, the northern clan isn't supposed to know iron yet."
**Related:** worldbuilding, canon, plot hole, game design document
**Plain:** The team's handbook of everything that is true in the game's world.
**Simple:** A family's shared photo album with names and dates, opened whenever two relatives remember an event differently.

### worldbuilding (fictional world design)
**Meaning:** Inventing the geography, history, cultures, economy and rules of a game's setting. In games the world has to explain what the player can do there, and only a small part of it needs to appear on screen.
**Usage:** "Our worldbuilding should explain why you respawn, or players will notice that nobody else does."
**Related:** story bible, lore, environmental storytelling, canon
**Plain:** Making up the world where the game takes place: its places, peoples, past and rules.
**Simple:** Planning an imaginary country, including why its bridges are made of rope, before letting visitors walk across them.

### protagonist and antagonist
**Meaning:** The protagonist is the main character the story follows, in games often the one the player controls. The antagonist is whoever or whatever opposes their goal: a villain, a faction, nature or an inner conflict. A clear opposition gives quests and boss fights their purpose.
**Usage:** "The antagonist only shows up in the last act, so players have no reason to care about beating him."
**Related:** player character, stakes, character motivation, boss fight
**Plain:** The hero of the story and the one standing in the hero's way.
**Simple:** A mountain climber is the protagonist. The opponent need not be a person: the storm near the summit will do.

### player character (avatar, PC)
**Meaning:** The character the player controls and through whom they act in the world. It may have a fixed personality and voice or be created by the player, which changes how dialogue is written. In this sense PC doesn't mean personal computer.
**Usage:** "Lines about the player character must not assume a gender, people choose it in the creator."
**Related:** NPC, character creator, blank slate character, protagonist and antagonist
**Plain:** The figure you steer in the game, your stand-in inside the story.
**Simple:** A hand puppet: it goes where you move your hand, though it may come with its own face and manners.

### blank slate character
**Meaning:** A main character with little or no defined personality, history or speech, so players can project themselves onto them. Writing then leans on other characters to react, to ask questions and to carry the emotional weight.
**Usage:** "With a silent blank slate character, the companions have to voice what the player might be feeling."
**Related:** player character, silent protagonist, immersion, headcanon
**Plain:** A hero with no set personality, so you can imagine they are you.
**Simple:** A coloring book figure with an empty face. Everyone who picks up a pencil gives it a different expression.

### unreliable narrator
**Meaning:** A storytelling voice whose account turns out to be mistaken, biased or a lie. Games can let what the player does and sees clash with the narration, then reveal the truth. The clues must be fair, or the twist feels like cheating.
**Usage:** "The unreliable narrator says the town was empty, but leave footprints in the level so sharp players doubt it."
**Related:** plot twist, foreshadowing, environmental storytelling, framing device
**Plain:** The one telling you the story can't be fully trusted.
**Simple:** A grandfather describing the enormous fish he caught, while a photo on the wall shows him holding a very small one.

### in medias res
**Meaning:** Starting the story in the middle of the action, before explaining who anyone is or how things got there. Games use it to hand over control and excitement quickly, then fill in context through play. The opening still has to teach the controls gently.
**Usage:** "Open in medias res on the sinking ship and explain the mutiny once they reach the shore."
**Related:** inciting incident, onboarding, playable flashback, narrative pacing
**Plain:** The story begins when something is already happening, and you learn the background later.
**Simple:** Walking into a room just as the cake falls off the table, and only afterwards hearing whose birthday it was.

### foreshadowing
**Meaning:** Planting small hints early that prepare a later event, so it feels earned when it arrives. Games can hide them in dialogue, item texts, level scenery or music, which rewards attentive players and replays.
**Usage:** "Add some foreshadowing in the first village: the guard's key ring should already have the crypt key on it."
**Related:** plot twist, environmental storytelling, item description storytelling, in medias res
**Plain:** Early clues about something that will happen later.
**Simple:** Dark clouds in the first scene of a picnic. Nobody pays attention until the rain, and then it makes sense.

### plot twist
**Meaning:** A revelation that changes how players understand what came before, such as an ally being the enemy. It works when earlier clues support it. In games it can also turn a mechanic or a trusted interface element on its head.
**Usage:** "The plot twist lands only if the merchant behaves helpfully for the first ten hours."
**Related:** foreshadowing, unreliable narrator, stakes, retcon
**Plain:** A surprise in the story that makes you see earlier events differently.
**Simple:** You spend the whole story carrying a locked box to safety, then learn you were the thief and the box was stolen.

### plot hole (continuity error)
**Meaning:** A contradiction or missing link in the story, such as a dead character still giving a quest or a hero forgetting a power that would solve everything. Branching games create them easily, because quests can be finished in unexpected orders.
**Usage:** "Plot hole: if you free the prisoner before talking to the mayor, the mayor still asks you to free him."
**Related:** story bible, canon, gated dialogue, quest state
**Plain:** A spot where the story doesn't add up or forgets its own facts.
**Simple:** A neighbor thanks you for returning their cat, and ten minutes later asks whether you have seen it.

### cliffhanger
**Meaning:** Ending a chapter, episode or mission on an unresolved threat or revelation so players want to continue. In games it helps to save progress right there and to remind returning players what was at stake, especially if the next part comes much later.
**Usage:** "End the episode on a cliffhanger, but autosave first so quitting there feels safe."
**Related:** episodic game, story recap, stakes, plot twist
**Plain:** The story stops at the most exciting moment, so you want to know what happens next.
**Simple:** A bedtime story that breaks off just as the door handle starts to turn.

### narrative pacing
**Meaning:** How story information, tension and quiet are spread over playtime. Designers alternate fights, exploration and talk, avoid long blocks of text right after action and remember that players control much of the speed, for instance by doing side content first.
**Usage:** "The narrative pacing sags in act two, three lore dumps in a row with nothing to do."
**Related:** tension and release, intensity curve, cutscene, subplot
**Plain:** The rhythm of the story: when it rushes, when it rests and when it tells you something new.
**Simple:** A good hike mixes steep climbs with flat stretches and views. All climbing exhausts you, all flat bores you.

### subplot
**Meaning:** A smaller story line that runs beside the main plot, often about a companion or a place, and is frequently delivered through optional side quests. It adds depth and contrast, and it should still make sense if the player skips parts of it.
**Usage:** "The blacksmith subplot pays off in the finale, but only if the player did at least the first two quests."
**Related:** side quest, companion, story theme, narrative pacing
**Plain:** A side story that happens alongside the main one.
**Simple:** While the crew sails to find treasure, the cook is quietly trying to patch things up with a brother on board.

### epilogue (ending slides)
**Meaning:** A closing section after the climax that shows what became of characters and places. Role-playing games often assemble it from still images with narration, picking each one according to flags set by the player's decisions.
**Usage:** "Each ending slide checks its own flag, so the epilogue can mix outcomes without a hundred full videos."
**Related:** branching narrative, delayed consequence, secret ending, world state
**Plain:** A short wrap-up at the very end that tells you what happened to everyone afterwards.
**Simple:** The photos with captions at the end of a film: "She opened her bakery. He never did fix that roof."

### secret ending (true ending)
**Meaning:** A hidden or hard-to-reach conclusion that unlocks only when special conditions are met, such as finding certain items, sparing characters or finishing the game again. A true ending usually reveals more of the story than the normal one.
**Usage:** "The secret ending needs all seven letters, so make sure none of them can be lost for good."
**Related:** New Game Plus, branching narrative, canon, collectibles
**Plain:** An extra ending that you only see if you do something special.
**Simple:** A hidden track on an album that only plays for people who let the silence after the last song run on.

### canon (canonical ending)
**Meaning:** The events and facts that the creators treat as official. When a game has several endings, a sequel may declare one canonical, import the player's choices from a save or stay vague so every version still fits.
**Usage:** "Which ending is canon? The sequel pitch assumes the king survived."
**Related:** story bible, retcon, world state, secret ending
**Plain:** What officially "really happened" in a story.
**Simple:** Several cousins tell different versions of a family tale, and the one written in grandmother's diary is treated as the true one.

### retcon
**Meaning:** Short for retroactive continuity: a later installment or update changes or reinterprets facts that were already established. Live games retcon to fix contradictions or open new story paths, which can upset players who care about the old version.
**Usage:** "We can retcon her death as a cover story, but we need to plant a reason in the next update."
**Related:** canon, plot hole, story bible, live service game
**Plain:** Changing the story's past after it has already been told.
**Simple:** A friend who earlier said they have no siblings now mentions a twin, and explains that they only just found out.

### flavor text
**Meaning:** Short descriptive writing that adds mood, humor or lore without affecting the rules, for example the italic line under a weapon's stats. It should be clearly separated from functional text so players don't mistake a joke for an effect.
**Usage:** "That flavor text says the ring burns enemies, and three testers thought it was a real effect."
**Related:** item description storytelling, tooltip, lore, tone
**Plain:** A little sentence that makes something feel more alive but changes nothing in how it works.
**Simple:** The poetic note on a tea box about misty mountains. The tea brews the same either way.

### item description storytelling
**Meaning:** Telling history and character through the text attached to objects, so players piece the story together from what they collect. It is optional and cheap to produce, but the key facts shouldn't exist only there, since many players never read it.
**Usage:** "The whole fall of the order is told through item descriptions on the armor sets."
**Related:** environmental storytelling, flavor text, lore, foreshadowing
**Plain:** Reading the notes on the things you find and slowly learning what happened in the world.
**Simple:** Sorting an attic: a ticket stub, a ring and an unsent letter together tell you about someone's lost summer.

### show, don't tell
**Meaning:** The writing principle of letting the audience understand through what they see and experience instead of being told. In games it means a ruined bridge, a character's behavior or a changed mechanic can replace an explanation, and doing beats watching.
**Usage:** "Don't have the guard say the city is starving, show, don't tell: empty stalls and a fight over bread."
**Related:** environmental storytelling, vignette scene, cutscene, narrative designer
**Plain:** Let players notice things for themselves rather than explaining everything in words.
**Simple:** Nobody needs to say the dog is happy when its tail is knocking cups off the table.

### fourth wall break
**Meaning:** A moment where a character or the game addresses the player directly or admits it is a game, for instance by mentioning the controller or reacting to a reload. It can be funny or unsettling, but overuse weakens immersion.
**Usage:** "The villain remembering your last save is our big fourth wall break, use it only once."
**Related:** immersion, player character, tone, plot twist
**Plain:** The game suddenly talks to you, the person playing, and shows it knows it is a game.
**Simple:** A puppet turning to the audience and asking who gave the child in the front row a whistle.

### voice line
**Meaning:** A single recorded piece of character speech, usually one sentence or less, stored as its own audio file with an ID and subtitle text. The game plays it from dialogue or when an event triggers it, often choosing among variants to avoid repetition.
**Usage:** "That reload voice line fires every few seconds, add a cooldown and a few variants."
**Related:** bark, line ID, voice actor, subtitle
**Plain:** One short sentence a game character says out loud.
**Simple:** Like one card from a stack of prerecorded answers: the game pulls the one that suits the moment.

### voice actor (voice acting)
**Meaning:** A performer who records character lines, and effort sounds such as grunts and shouts. Production covers casting, direction in a studio, takes and audio editing. Actors often get lines without the surrounding scene, so the script needs context notes.
**Usage:** "Tell the voice actor that this line is shouted across a battlefield, or we'll get a calm indoor take."
**Related:** voice line, game script, line ID, localization
**Plain:** The person who lends a game character their voice.
**Simple:** An actor on stage who can't be seen: everything the character feels has to come through the voice alone.

### game script (dialogue script)
**Meaning:** The organized list of all spoken and written lines, each with speaker, ID, context, trigger conditions and direction notes. It is often a spreadsheet or database export that feeds voice recording, translation and the game itself.
**Usage:** "Export the game script with a context column, translators can't tell whether 'Fire!' is an order or a warning."
**Related:** line ID, voice actor, localization, dialogue system
**Plain:** The big list of everything characters say, with notes on who says it and when.
**Simple:** A theater script, except the scenes can happen in many orders, so each line needs a label saying when to use it.

### line ID (dialogue ID)
**Meaning:** A unique, stable key for one line of dialogue that ties together its source text, audio file, subtitle and translations. Code refers to the key rather than the words, so writers can edit text without breaking references. IDs shouldn't be reused for different lines.
**Usage:** "Don't rename the line ID after recording, every localized audio file is named after it."
**Related:** string table, voice line, game script, localization
**Plain:** A label that stays the same for each sentence, so the game can find its text and sound in every language.
**Simple:** A coat check ticket: whatever language you speak, number 47 always gets you the same coat.

### combinatorial explosion (branching explosion)
**Meaning:** The rapid growth of story variants when each choice creates separate paths that branch again, until the content can't be written, voiced or tested. Writers contain it by merging branches back, tracking choices as flags and varying small details instead.
**Usage:** "Ten yes or no choices with separate paths gives us over a thousand endings, that's a branching explosion."
**Related:** branching narrative, flag, foldback structure, delayed consequence
**Plain:** Every choice splits the story, and the splits multiply so fast that nobody could create them all.
**Simple:** Fold a sheet of paper again and again: after a few folds the number of layers has grown far beyond what you expected.

### delayed consequence
**Meaning:** An effect of a player's choice that appears much later, such as a spared enemy returning as an ally. The game stores the decision in its save data and checks it later, and should remind the player which choice caused it.
**Usage:** "The delayed consequence falls flat because nobody remembers sparing that bandit thirty hours ago."
**Related:** flag, world state, dialogue choice, epilogue
**Plain:** Something you decided early in the game comes back to matter much later.
**Simple:** You skip watering a plant in spring and only in late summer find there are no tomatoes.

### timed dialogue (silence as an answer)
**Meaning:** A conversation where the player has limited time to choose a reply, and doing nothing is treated as staying silent. It keeps talk tense and natural, but needs an option to extend or disable the timer for players who read slowly.
**Usage:** "In timed dialogue, write a real reaction for silence instead of picking the first answer for the player."
**Related:** dialogue choice, quick time event, accessibility, branching narrative
**Plain:** You only have a few seconds to answer, and saying nothing also counts as an answer.
**Simple:** A friend asks "Did you like my song?" and your long pause says plenty before you open your mouth.

### conversation hub (topic list)
**Meaning:** A dialogue structure where the talk keeps returning to a menu of questions the player can ask in any order. Asked topics are marked or removed, new ones appear as the player learns things, and one option leaves the conversation.
**Usage:** "Gray out asked topics in the conversation hub, players keep clicking them to find the new one."
**Related:** dialogue tree, gated dialogue, dialogue choice, exposition
**Plain:** A list of things you can ask a character about, which you return to after each answer.
**Simple:** An information desk where you work through your list of questions and walk away whenever you've heard enough.

### gated dialogue (dialogue conditions)
**Meaning:** Lines or options that appear only when conditions are met, such as a quest stage, an item, a relationship level or an earlier choice. Each condition reads game state, so writers need debug tools to force states and find lines that can never appear.
**Usage:** "That gated dialogue requires both flags, and one of them is only set on a path that closes the other."
**Related:** flag, quest state, persuasion check, conversation hub
**Plain:** Some things characters say only show up after you have done or found something.
**Simple:** A shopkeeper only mentions the back room to customers who have already bought the old map.

### persuasion check (speech check)
**Meaning:** A dialogue option whose success depends on a character skill, attribute or dice roll, common in role-playing games. The game may show the odds, and failure should lead somewhere interesting so players don't simply reload.
**Usage:** "If the persuasion check fails, the guard should ask for a bribe instead of ending the quest."
**Related:** dialogue choice, skill tree, RNG, save scumming
**Plain:** A try to talk someone into something, which works or not depending on how good your character is at talking.
**Simple:** Asking for a later bedtime: a smooth talker often gets it, a clumsy one gets sent to brush their teeth.

### interruptible dialogue (dialogue resume)
**Meaning:** Conversation that can be cut off by combat, walking away or another event and later picks up in a sensible place. The system remembers which lines were finished and may add a bridging phrase such as a reminder of what was being said.
**Usage:** "After the fight the companion should say 'Anyway, as I was saying' and not restart the whole story."
**Related:** dialogue system, walk-and-talk, party banter, bark
**Plain:** If something happens while a character is talking, they stop and later carry on where it makes sense.
**Simple:** A friend telling a story stops when the kettle boils, pours the tea and continues from the same point.

### walk-and-talk
**Meaning:** Story conversation that plays while the player keeps moving, instead of stopping for a cutscene. Writers match its length to the route, the companion adjusts speed to the player and lines must survive the player wandering off or arriving early.
**Usage:** "The walk-and-talk is longer than the corridor, so the ending gets cut off at the door."
**Related:** interruptible dialogue, cutscene, companion, narrative pacing
**Plain:** Characters chat while you walk together, so the story continues without taking control away.
**Simple:** Catching up with an old friend on a stroll rather than sitting them down for a formal talk.

### vignette scene (environmental vignette)
**Meaning:** A small arrangement of objects, poses and damage that suggests a moment that happened there, without any text or cutscene. Players read it at their own pace. One clear idea per scene works better than clutter.
**Usage:** "Add a vignette scene in the cabin: two chairs, one knocked over, and an unfinished game of cards."
**Related:** environmental storytelling, level art, set dressing
**Plain:** A still scene in the game world that hints at what happened, just by how things are arranged.
**Simple:** Muddy paw prints leading to an empty plate tell you exactly who ate the sausage.

### playable flashback
**Meaning:** A section where the player controls events from the past, often as a younger or different character. It shows backstory through action. Since the outcome is already fixed, designers have to avoid promising choices that cannot matter.
**Usage:** "Make the siege a playable flashback, and take away the late-game abilities so it feels like the past."
**Related:** backstory, in medias res, framing device, cutscene
**Plain:** A part of the game where you play something that happened earlier in the story.
**Simple:** Instead of hearing grandpa describe his first day at work, you get to live that day yourself.

### headcanon (player-authored story)
**Meaning:** Details and explanations that players invent for themselves to fill gaps, such as a personality for a silent hero or a history for a colony member. Games encourage it with names, open questions and memorable events, without confirming everything.
**Usage:** "Leave the scout's past open, players love building headcanon around her scar."
**Related:** blank slate character, emergent narrative, canon, immersion
**Plain:** The story you make up in your head about things the game never says.
**Simple:** A child deciding that one toy soldier is the brave cook and giving him a whole life nobody printed on the box.

### backstory
**Meaning:** What happened to characters and places before the game begins, explaining how they behave now. Only the parts that affect present choices need to surface, usually bit by bit through dialogue, items and flashbacks rather than an opening lecture.
**Usage:** "Nobody needs the merchant's full backstory, just why he refuses to cross the river."
**Related:** character motivation, playable flashback, exposition, story bible
**Plain:** A character's past, before your adventure with them starts.
**Simple:** Knowing that a neighbor was once bitten explains why they cross the street when they see a dog.

### character motivation
**Meaning:** The want, need or fear that drives what a character does. In games the protagonist's motivation should also explain what players are asked to do, otherwise urgent stakes clash with an afternoon spent collecting mushrooms.
**Usage:** "Her motivation is finding her brother, so why would she stop to enter a fishing contest?"
**Related:** stakes, backstory, protagonist and antagonist, ludonarrative dissonance
**Plain:** The reason a character does what they do.
**Simple:** A student who studies all night wants something: perhaps the grade, perhaps to finally make a parent proud.

### archetype (character archetype)
**Meaning:** A familiar character role such as the mentor, the trickster, the rival or the loyal companion, which players understand at a glance. Writers use it as a starting point and add specific wishes and flaws so the character isn't a stereotype.
**Usage:** "He's the mentor archetype, which is why players already expect him to die in act two."
**Related:** protagonist and antagonist, NPC, character motivation, companion
**Plain:** A well-known kind of character that you recognize quickly, like the wise old teacher.
**Simple:** In any school story there is the strict teacher. You know roughly what to expect before they say a word.

### party banter
**Meaning:** Short exchanges between companions while the group travels or rests, triggered by place, events or time. It builds relationships without stopping play. The system should avoid repeats and hold back during combat or important scenes.
**Usage:** "Party banter is triggering over the boss intro, block it while story audio plays."
**Related:** companion, bark, interruptible dialogue, walk-and-talk
**Plain:** The characters traveling with you chat and tease each other as you go.
**Simple:** Friends on a long car ride arguing about snacks. Nobody planned it, but you learn who they are.

### tone (narrative tone)
**Meaning:** The overall mood and attitude of the writing, such as grim, playful or dry. It has to stay consistent across dialogue, item texts and interface messages, and match art and music, unless a break is intended.
**Usage:** "The tone slips here, a pun on the death screen right after that scene feels wrong."
**Related:** story theme, flavor text, game writer, art direction
**Plain:** The feeling the words give off: serious, silly, scary or warm.
**Simple:** "We lost the map" can be a joke among friends or a very frightening sentence, depending on how it is told.

### story theme (central theme)
**Meaning:** The underlying idea the whole story explores, such as loss, loyalty or the cost of power. In a game the mechanics can express it too, and it gives the team a test for which quests and characters belong.
**Usage:** "Our story theme is letting go, so why does the inventory reward hoarding everything?"
**Related:** tone, subplot, stakes, design pillars
**Plain:** The big idea a story is really about, underneath what happens.
**Simple:** A tale about a race to a mountain top may really be about friendship, and whether anyone waits for the slowest climber.

### stakes
**Meaning:** What can be lost or gained if the characters fail or succeed. Stakes that are personal and concrete, such as a friend or a home the player has spent time in, usually matter more than an abstract threat to the world.
**Usage:** "Saving the world is vague stakes, let them spend time in the village before it's threatened."
**Related:** character motivation, inciting incident, cliffhanger, protagonist and antagonist
**Plain:** What is at risk, the reason it matters whether you succeed.
**Simple:** A card game for nothing is relaxing. Play for who does the dishes and everyone suddenly pays attention.

### inciting incident
**Meaning:** The event that disrupts the protagonist's normal life and sets the main story going, such as an attack, a letter or a disappearance. Games often place it after a short introduction so players know what they are fighting to restore.
**Usage:** "The inciting incident comes two hours in, players think the game is only about farming."
**Related:** in medias res, stakes, onboarding, narrative pacing
**Plain:** The thing that happens and starts the whole adventure.
**Simple:** Everything is an ordinary morning until the dog comes home carrying a key that fits no door you know.

### episodic game
**Meaning:** A game whose story is released in separate parts over time, each with its own arc and usually a hook for the next. Choices and saves must carry between episodes, and long gaps call for recaps.
**Usage:** "As an episodic game, episode two has to read the decisions from the first save."
**Related:** cliffhanger, story recap, save file, season pass
**Plain:** A game that comes out in chapters, like a TV series.
**Simple:** A magazine serial: you read one part, wait for the next issue and remember where the hero was left hanging.

### drama manager (adaptive narrative)
**Meaning:** A system that watches what the player has done and the current state, then picks which story event or line should happen next to keep tension and relevance. It selects from authored pieces, each with conditions and priorities.
**Usage:** "The drama manager should hold the ambush back if the player just survived two fights."
**Related:** AI director, storylet, emergent narrative, narrative pacing
**Plain:** Part of the game that acts like a storyteller and decides what should happen next, based on how you play.
**Simple:** A game master at a tabletop who sees that the players are bored and has a stranger knock at the door.

### skippable cutscene (cutscene skip)
**Meaning:** A story scene the player can pass over, typically by holding a button so it isn't skipped by accident. Skipping must leave the game in the same state as watching, and a pause option or a short summary helps people keep up.
**Usage:** "Skipping that cutscene never opens the gate, the script only does it at the end of the animation."
**Related:** cutscene, story recap, replay value, soft lock
**Plain:** You can jump past a movie scene in the game, and everything that happens in it still counts.
**Simple:** Skipping to the next chapter of an audiobook you've heard before: the plot still happened, you just didn't sit through it.

### story recap
**Meaning:** A reminder of recent events and current goals shown when a player loads a save or starts a new chapter. It may be a short text, a quest journal or a replayed scene, built from what that player actually did.
**Usage:** "Show a story recap if the save hasn't been loaded for a few weeks."
**Related:** quest log, save file, episodic game, onboarding
**Plain:** A quick "last time on" summary so you remember what was going on.
**Simple:** A friend catching you up before you continue a board game you both abandoned last month.

### content warning (trigger warning)
**Meaning:** A notice before play or a scene that the game deals with distressing material such as violence, self-harm or abuse. Good versions name the topics without spoiling the plot and may offer to hide or skip the scenes.
**Usage:** "Put the content warning on the start screen and add a toggle to skip the hospital sequence."
**Related:** age rating, accessibility, skippable cutscene, tone
**Plain:** A heads-up that some parts may be upsetting, so you can decide whether and how to play.
**Simple:** A label saying a dish contains nuts: most people carry on, and those who need to know can choose.

### framing device
**Meaning:** An outer situation that explains why and how the story is being told, such as a narrator recalling events, a diary or a simulation. It can justify game conventions like retrying after death and can set up a twist.
**Usage:** "The framing device is an old soldier telling it, so dying is just him saying 'no, that's not how it went'."
**Related:** unreliable narrator, playable flashback, fourth wall break, in medias res
**Plain:** A story around the story that explains why you are hearing it.
**Simple:** A grandparent at the fireside telling an adventure: you keep returning to the fire between the exciting parts.

### localization-friendly writing
**Meaning:** Writing text so it translates cleanly: whole sentences instead of glued fragments, few puns that carry essential information, placeholders with context and room for longer translations. Plural and gender rules differ between languages, so the text system must allow variants.
**Usage:** "Don't build 'You found ' plus item name plus 's', that's not localization-friendly writing."
**Related:** localization, string table, pluralization, game script
**Plain:** Writing in a way that can be turned into other languages without breaking.
**Simple:** A recipe that says "two eggs" is easy to translate. A joke that only rhymes in one language is not.

### Dialogue Manager (Godot add-on)
**Meaning:** A Godot add-on for writing branching dialogue as script-like text in the editor. It supports responses, conditions, jumps and calls into game code, and the game asks it for the next line and shows it in its own or an example dialogue box.
**Usage:** "With Dialogue Manager, the writer edits the dialogue file directly and we only handle the balloon UI."
**Related:** Godot, dialogue tree, Ink, Yarn Spinner
**Plain:** An extra tool for the Godot game engine that helps you write conversations and show them in your game.
**Simple:** You type the conversation like a play, mark the choices, and the tool reads it out line by line as the player clicks.
