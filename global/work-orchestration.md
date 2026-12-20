### lane (workstream, swimlane)
**Meaning:** A line of work with one owner and its own area, which can move forward for several tasks without waiting for the others.
**Usage:** "Sound is its own lane, because it only needs the event names and touches no rendering code."
**Related:** write set, wave, critical path
**Plain:** A lane is one stream of work with a single owner and its own area. It can finish several tasks in a row without waiting on other lanes.
**Simple:** In a kitchen, one cook only makes desserts at their own counter, so they keep going while the others cook the main dishes.

### write set (ownership boundary)
**Meaning:** The files, data and decisions a task is allowed to change. Two tasks can run in parallel only when their write sets do not overlap.
**Usage:** "Both tasks have the config file in their write set, so they cannot run at the same time."
**Related:** lane, git worktree, merge conflict
**Plain:** The files, data and decisions a task is allowed to change. Two tasks can run at the same time only if their allowed areas don't overlap.
**Simple:** Two kids paint the same wall at once and bump brushes. Give each a different wall and both can paint together.

### walking skeleton
**Meaning:** The smallest version of a system that runs through every major part from end to end, built first so everything after it plugs into something that works.
**Usage:** "The walking skeleton sends one fake order from the form to the printed label."
**Related:** tracer bullet, vertical slice, contract-first development
**Plain:** The smallest working version of a system that passes through every major part from start to finish, built first so later pieces plug into something that already runs.
**Simple:** Before decorating, you build a plain toy train loop with one bare car that makes it all the way around.

### vertical slice
**Meaning:** A piece of work that delivers one behaviour through all layers it needs, instead of one layer for all behaviours.
**Usage:** "Cut it as a vertical slice: "cancel a booking" with screen, rule and storage, not "all the tables"."
**Related:** walking skeleton, task decomposition, acceptance criteria
**Plain:** A piece of work that delivers one complete feature through every layer it needs, rather than building one layer for every feature at once.
**Simple:** Instead of baking all the cake layers first, you make one full slice with sponge, cream and icing that someone can eat.

### contract-first development (interface first)
**Meaning:** Agreeing on the shapes, names and example data between parts before building them, so each side can work against a stand-in for the other.
**Usage:** "Contract-first means the map lane uses ten recorded routes until the real planner exists."
**Related:** contract, consumer contract, lane, test double
**Plain:** Teams first agree on the names, shapes and sample data their parts will exchange. Then each side builds against a stand-in for the other until the real part is ready.
**Simple:** Two friends agree on the exact shape of the edge where their puzzle halves meet, then each cuts their half alone using a cardboard copy.

### critical path (project schedule)
**Meaning:** The longest chain of tasks that depend on each other. It sets the shortest possible duration, and extra workers elsewhere do not shorten it.
**Usage:** "The critical path has nine tasks, so a fifth lane would only wait."
**Related:** Amdahl's law, lane, wave
**Plain:** The longest chain of tasks where each must wait for the one before. It sets the shortest possible project time, and adding workers elsewhere won't shorten it.
**Simple:** Dinner can't be ready before the roast finishes cooking, no matter how many friends help chop the salad.

### WIP limit (work in progress limit)
**Meaning:** A cap on how many tasks may be open at once, so finished work gets reviewed and merged before new work starts.
**Usage:** "Our WIP limit is three, because one reviewer cannot keep up with more."
**Related:** Little's law, lane, bottleneck
**Plain:** A cap on how many tasks may be open at the same time (WIP means work in progress), so finished work gets reviewed and merged before new work starts.
**Simple:** A cafe allows only three orders on the counter. The cook can't start a fourth until one is handed out.

### wave (parallel wave)
**Meaning:** A group of tasks that can all run at the same time, followed by a point where the results are joined, checked and learned from.
**Usage:** "Wave 2 has four tasks in three lanes and ends with the first full playthrough."
**Related:** integration gate, lane, rolling-wave planning
**Plain:** A group of tasks that all run at the same time, followed by a stop where their results are combined, checked and learned from before the next group.
**Simple:** Four friends each build one room of a doll house, then everyone pauses to fit the rooms together and see what works.

### integration gate
**Meaning:** The check between two waves that runs the combined product, not the parts, and must pass before the next wave starts.
**Usage:** "Every part was green, but the integration gate failed because both lanes used different units."
**Related:** regression gate, wave, continuous integration
**Plain:** A check between two waves of work that tests the whole combined product, not its separate parts. It must pass before the next wave can start.
**Simple:** Every bike part looks fine alone, but before anyone builds more, someone puts the bike together and rides it around the block.

### pilot task (first article)
**Meaning:** Doing one item of a batch completely before starting the rest, to find the mistakes the others would repeat.
**Usage:** "The pilot task showed the letters were twice too long, before nine more were written."
**Related:** batching, lessons log, wave
**Plain:** Finishing one item of a batch completely before starting the rest, so mistakes are found once instead of repeated in every item.
**Simple:** Before printing a hundred party invites, you print just one and spot the wrong date.

### task brief
**Meaning:** A self-contained description of one task: goal, area, inputs, limits, check and what to report, readable without earlier conversation.
**Usage:** "The task brief did not name the test command, so the agent made up its own."
**Related:** acceptance criteria, write set, Subagent
**Plain:** A self-contained description of one task: its goal, area, inputs, limits, how to check it and what to report. Someone can follow it without reading earlier conversations.
**Simple:** A note for the babysitter lists bedtime, allowed snacks and when to text you, so they never need to call and ask.

### git worktree
**Meaning:** A second working folder of the same repository on its own branch, so several people or agents can work side by side without sharing files.
**Usage:** "Give each lane its own git worktree and merge after every task."
**Related:** lane, trunk-based development, merge conflict
**Plain:** A second working folder of the same project, set to its own branch (a separate line of changes). Several people or agents can work side by side without sharing files.
**Simple:** Two cooks each get their own copy of the family recipe book to scribble in, and later the good changes are copied back.

### independent verification (maker-checker, four-eyes principle)
**Meaning:** Having a result checked by someone who did not produce it, on the real product instead of the report about it.
**Usage:** "Independent verification found that the "passing" test never opened the file."
**Related:** blind review, code review, integration gate
**Plain:** A result is checked by someone who did not make it, by testing the real product instead of reading the report about it.
**Simple:** Your friend says the cake is done. You cut it open yourself and find it still raw in the middle.

### rolling-wave planning
**Meaning:** Planning the next stretch in detail and the rest in outline, and refining the outline when results arrive.
**Usage:** "With rolling-wave planning only the next three tasks have full briefs."
**Related:** wave, critical path, agile
**Plain:** Planning the next stretch of work in detail and the rest only in outline, then filling in the outline as results arrive.
**Simple:** On a road trip you plan today's stops exactly, but only pick cities for later days and book hotels once you get closer.

### lessons log
**Meaning:** A short list of what finished tasks taught, each with the check, rule or plan change it led to, read before new work starts.
**Usage:** "The lessons log says the exporter needs UTF-8, so that line is in every new brief."
**Related:** retro, double-loop learning, decision log
**Plain:** A short list of what finished tasks taught, each paired with the check, rule or plan change it led to. People read it before starting new work.
**Simple:** After burning cookies, you write 'oven runs hot, set it lower' on the recipe card and read it before every batch.

### double-loop learning
**Meaning:** Correcting the assumption or rule behind a mistake, not only the mistake itself.
**Usage:** "Retrying the import is single-loop. Asking why we import at all is double-loop learning."
**Related:** lessons log, root cause, postmortem
**Plain:** Fixing the assumption or rule that caused a mistake, not just the mistake itself.
**Simple:** Your plant keeps wilting. Watering more fixes nothing, so you question the dark corner and move it to the window.

### rework rate
**Meaning:** The share of finished tasks that had to be opened again, used to see whether tasks are too large or briefs too vague.
**Usage:** "The rework rate in wave 1 was 40 percent, so we halved the tasks and added examples to the briefs."
**Related:** WIP limit, task brief, integration gate
**Plain:** The share of finished tasks that had to be reopened. A high share suggests tasks are too large or their descriptions too vague.
**Simple:** Out of ten homework sheets you handed in, the teacher gave back three to redo.

### Conway's law
**Meaning:** Systems end up shaped like the communication structure of the people who build them, so the split of work becomes the split of the product.
**Usage:** "By Conway's law three lanes will give us three modules, so choose the lanes as carefully as the modules."
**Related:** lane, contract, write set
**Plain:** Systems end up shaped like the way their builders talk to each other, so however the work is split between groups becomes how the product is split.
**Simple:** Three friends each write one chapter without talking, and the book reads like three separate stories stitched together.
