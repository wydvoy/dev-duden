### lane (workstream, swimlane)
**Meaning:** A line of work with one owner and its own area, which can move forward for several tasks without waiting for the others.
**Usage:** "Sound is its own lane, because it only needs the event names and touches no rendering code."
**Related:** write set, wave, critical path

### write set (ownership boundary)
**Meaning:** The files, data and decisions a task is allowed to change. Two tasks can run in parallel only when their write sets do not overlap.
**Usage:** "Both tasks have the config file in their write set, so they cannot run at the same time."
**Related:** lane, git worktree, merge conflict

### walking skeleton
**Meaning:** The smallest version of a system that runs through every major part from end to end, built first so everything after it plugs into something that works.
**Usage:** "The walking skeleton sends one fake order from the form to the printed label."
**Related:** tracer bullet, vertical slice, contract-first development

### vertical slice
**Meaning:** A piece of work that delivers one behaviour through all layers it needs, instead of one layer for all behaviours.
**Usage:** "Cut it as a vertical slice: "cancel a booking" with screen, rule and storage, not "all the tables"."
**Related:** walking skeleton, task decomposition, acceptance criteria

### contract-first development (interface first)
**Meaning:** Agreeing on the shapes, names and example data between parts before building them, so each side can work against a stand-in for the other.
**Usage:** "Contract-first means the map lane uses ten recorded routes until the real planner exists."
**Related:** contract, consumer contract, lane, test double

### critical path (project schedule)
**Meaning:** The longest chain of tasks that depend on each other. It sets the shortest possible duration, and extra workers elsewhere do not shorten it.
**Usage:** "The critical path has nine tasks, so a fifth lane would only wait."
**Related:** Amdahl's law, lane, wave

### WIP limit (work in progress limit)
**Meaning:** A cap on how many tasks may be open at once, so finished work gets reviewed and merged before new work starts.
**Usage:** "Our WIP limit is three, because one reviewer cannot keep up with more."
**Related:** Little's law, lane, bottleneck

### wave (parallel wave)
**Meaning:** A group of tasks that can all run at the same time, followed by a point where the results are joined, checked and learned from.
**Usage:** "Wave 2 has four tasks in three lanes and ends with the first full playthrough."
**Related:** integration gate, lane, rolling-wave planning

### integration gate
**Meaning:** The check between two waves that runs the combined product, not the parts, and must pass before the next wave starts.
**Usage:** "Every part was green, but the integration gate failed because both lanes used different units."
**Related:** regression gate, wave, continuous integration

### pilot task (first article)
**Meaning:** Doing one item of a batch completely before starting the rest, to find the mistakes the others would repeat.
**Usage:** "The pilot task showed the letters were twice too long, before nine more were written."
**Related:** batching, lessons log, wave

### task brief
**Meaning:** A self-contained description of one task: goal, area, inputs, limits, check and what to report, readable without earlier conversation.
**Usage:** "The task brief did not name the test command, so the agent made up its own."
**Related:** acceptance criteria, write set, Subagent

### git worktree
**Meaning:** A second working folder of the same repository on its own branch, so several people or agents can work side by side without sharing files.
**Usage:** "Give each lane its own git worktree and merge after every task."
**Related:** lane, trunk-based development, merge conflict

### independent verification (maker-checker, four-eyes principle)
**Meaning:** Having a result checked by someone who did not produce it, on the real product instead of the report about it.
**Usage:** "Independent verification found that the "passing" test never opened the file."
**Related:** blind review, code review, integration gate

### rolling-wave planning
**Meaning:** Planning the next stretch in detail and the rest in outline, and refining the outline when results arrive.
**Usage:** "With rolling-wave planning only the next three tasks have full briefs."
**Related:** wave, critical path, agile

### lessons log
**Meaning:** A short list of what finished tasks taught, each with the check, rule or plan change it led to, read before new work starts.
**Usage:** "The lessons log says the exporter needs UTF-8, so that line is in every new brief."
**Related:** retro, double-loop learning, decision log

### double-loop learning
**Meaning:** Correcting the assumption or rule behind a mistake, not only the mistake itself.
**Usage:** "Retrying the import is single-loop. Asking why we import at all is double-loop learning."
**Related:** lessons log, root cause, postmortem

### rework rate
**Meaning:** The share of finished tasks that had to be opened again, used to see whether tasks are too large or briefs too vague.
**Usage:** "The rework rate in wave 1 was 40 percent, so we halved the tasks and added examples to the briefs."
**Related:** WIP limit, task brief, integration gate

### Conway's law
**Meaning:** Systems end up shaped like the communication structure of the people who build them, so the split of work becomes the split of the product.
**Usage:** "By Conway's law three lanes will give us three modules, so choose the lanes as carefully as the modules."
**Related:** lane, contract, write set
