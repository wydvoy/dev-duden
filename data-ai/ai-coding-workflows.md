# AI Coding Workflows

Working with coding agents: harnesses, instruction files, permissions, loops, review and the habits around them.

### agent harness (harness, scaffold)
**Meaning:** The software around a language model that turns it into an agent: it builds the context, runs tool calls, enforces permissions, handles errors and decides when to stop. The same model can perform very differently in different harnesses.
**Usage:** "Same model, different harness, and the pass rate jumped because this one reruns the tests by itself."
**Related:** coding agent, agent loop, tool calling, context engineering
**Plain:** The program that wraps an AI model and lets it actually do things, like open files and run commands.
**Simple:** The model is an engine. The harness is the car with steering, brakes and a dashboard.

### harness engineering
**Meaning:** Improving the environment an agent works in, such as its tools, instructions, tests, linters and feedback signals, instead of only rewording prompts. Recurring agent mistakes are fixed by changing the setup so they cannot happen again.
**Usage:** "It keeps importing across layers, so do some harness engineering and add a lint rule that fails the build."
**Related:** agent harness, context engineering, eval-driven development, AGENTS.md
**Plain:** Making the workplace around an AI helper better so it makes fewer mistakes, not just asking it more nicely.
**Simple:** Putting guards on a saw instead of telling every apprentice to be careful.

### agentic engineering
**Meaning:** Professional software development in which agents write most of the code while engineers set goals, constraints and architecture and stay responsible for review and quality. It is used as the disciplined counterpart to vibe coding.
**Usage:** "This is agentic engineering, not vibe coding: every diff has a spec, tests and a reviewer."
**Related:** vibe coding, coding agent, spec-driven development, code review
**Plain:** Letting AI write the code while trained people plan it, check it and answer for the result.
**Simple:** An architect does not lay the bricks but still signs off the building.

### loop engineering
**Meaning:** Designing repeatable loops in which agents are started by a schedule or event, do a task, check it and continue, instead of being prompted by hand each time. The hard parts are the check, the stop condition and the cost limit.
**Usage:** "Stop prompting it every morning and do some loop engineering: nightly trigger, fix one flaky test, open a PR."
**Related:** Ralph loop, background agent, agent loop, step limit
**Plain:** Setting up AI work so it starts, checks itself and repeats without someone typing each request.
**Simple:** A sprinkler on a timer with a rain sensor, rather than walking out with a watering can.

### Ralph loop (Ralph Wiggum loop)
**Meaning:** Running a coding agent again and again with the same prompt, each time in a fresh context, while progress is kept in files and git, until a completion check passes. It is simple and persistent but can burn many tokens without a good check.
**Usage:** "Put the task list in a file and let a Ralph loop chew through it overnight with a cap of 30 iterations."
**Related:** loop engineering, context rot, step limit, coding agent
**Plain:** Giving an AI the same instructions over and over. Each round continues from the files the last one left.
**Simple:** A relay where every fresh runner reads the same note and carries on from where the baton lies.

### spec-driven development (SDD)
**Meaning:** A workflow where a written specification with requirements, constraints and acceptance criteria is agreed first, and an agent then plans and implements from it. The spec stays in the repository as the reference for review.
**Usage:** "Let's go spec-driven here: agree on the acceptance criteria, then let the agent build it."
**Related:** plan mode, acceptance criteria, coding agent, prompt-to-spec
**Plain:** Writing down exactly what should be built before the AI starts building.
**Simple:** A tailor takes measurements before cutting any cloth.

### AGENTS.md (rules file, agent instructions file)
**Meaning:** A Markdown file in a repository that tells coding agents how to build, test and follow the project's conventions, loaded at the start of a session. AGENTS.md is the cross-tool convention; some tools read their own file name instead. Long files cost context on every run.
**Usage:** "Add the test command to AGENTS.md so the agent stops guessing it."
**Related:** coding agent, system prompt, context engineering, agent skill
**Plain:** A note in the project that tells AI helpers how things are done there.
**Simple:** The laminated sheet on the fridge that every new babysitter reads first.

### plan mode
**Meaning:** A mode of a coding agent in which it may read and research but not change anything, and ends with a proposed plan for approval. It catches a wrong approach before any code is written.
**Usage:** "Run this migration in plan mode first, I want to see which files it wants to touch."
**Related:** spec-driven development, permission mode, approval gate, planning
**Plain:** The AI may look around and suggest a plan, but not change anything until you agree.
**Simple:** The decorator walks through the flat and writes a quote before opening any paint.

### permission mode (approval mode)
**Meaning:** The setting that decides which actions a coding agent may take on its own and which need confirmation, for example ask every time, accept edits automatically, or run everything. Allow and deny lists refine it per command.
**Usage:** "Switch the permission mode to accept edits, but keep asking before any shell command."
**Related:** approval gate, permission scope, YOLO mode, plan mode
**Plain:** A setting for how much the AI may do without asking you first.
**Simple:** Handing a teenager the house key, but not the car key.

### YOLO mode (skip permissions, bypass permissions, auto-approve everything)
**Meaning:** Running a coding agent with all confirmation prompts disabled, so it executes any command without asking. It is fast, but a mistake or an injected instruction acts with the user's full rights, so it belongs in an isolated sandbox.
**Usage:** "Only use YOLO mode inside the container, never on a laptop with production credentials."
**Related:** permission mode, tool sandboxing, prompt injection, blast radius
**Plain:** Letting the AI do anything without asking. That is quick, but nobody catches a bad step.
**Simple:** Signing a stack of blank cheques because approving each one is annoying.

### approval fatigue (permission fatigue)
**Meaning:** The effect where people confirm an agent's permission requests without reading them because there are too many. The approval step then exists on paper but no longer protects anything.
**Usage:** "Allowlist the read-only commands, otherwise approval fatigue makes people click yes on the dangerous one too."
**Related:** approval gate, permission mode, human-in-the-loop, automation bias
**Plain:** Being asked so often that you say yes without looking.
**Simple:** After the tenth cookie banner of the day, you click accept without reading a word.

### agent hooks (lifecycle hooks)
**Meaning:** User-defined commands that a coding agent's harness runs at fixed points, such as before a tool call, after an edit or when the agent stops. Unlike instructions in a prompt they run deterministically, so they suit formatting, checks and blocking actions.
**Usage:** "Don't ask it to run the formatter, put it in a post-edit hook."
**Related:** agent harness, AGENTS.md, permission mode, linter
**Plain:** Automatic steps that always run at certain moments while the AI works, whatever the AI decides.
**Simple:** The car beeps until you buckle up. It does not rely on you remembering.

### background agent (cloud agent, async agent)
**Meaning:** A coding agent that works on its own in a remote or isolated environment while you do something else, and reports back with a branch or pull request. It needs a clear task and a way to test its own work, since nobody is there to correct it.
**Usage:** "Send the dependency bumps to a background agent and review the PRs after lunch."
**Related:** coding agent, loop engineering, parallel agents, pull request
**Plain:** An AI helper that goes off, does a task on another computer and comes back with the finished change.
**Simple:** Dropping clothes at the laundry and collecting them later, instead of standing at the machine.

### parallel agents (agents in worktrees, agent fleet)
**Meaning:** Running several coding agents at once on separate tasks, usually each in its own git worktree or sandbox so they do not overwrite each other's files. Tasks must be independent, and merging and review become the bottleneck.
**Usage:** "Three parallel agents, one worktree each, and none of them touches the shared schema."
**Related:** git worktree, background agent, subagent, merge conflict
**Plain:** Several AI helpers working at the same time, each in its own copy of the project.
**Simple:** Three cooks work faster only if each has their own chopping board.

### software factory (dark factory)
**Meaning:** A setup where agents turn tickets or specs into tested, shipped software through an automated pipeline. In a dark factory no human writes or reviews the code, so trust rests entirely on specs, tests and outcome checks.
**Usage:** "We run a software factory for dependency upgrades, but it's not a dark factory: a human still approves the merge."
**Related:** agentic engineering, background agent, release gate, spec-driven development
**Plain:** A production line where AI helpers build the software. In the dark version, no person checks the code.
**Simple:** A bakery that runs all night with the lights off because only machines work there.

### AI code review (review bot)
**Meaning:** Automatic review of a pull request by a language model that comments on likely bugs, security problems and style. It catches issues early but produces false alarms and should not be the only reviewer of agent-written code.
**Usage:** "The AI code review found the missing await, but two of its five comments were noise."
**Related:** code review, coding agent, false positive, LLM judge
**Plain:** An AI reads code changes and points out possible mistakes before a person looks at them.
**Simple:** A spellchecker for a letter: useful, but you still read it before posting.

### comprehension debt (cognitive debt)
**Meaning:** The growing gap between how much code a project contains and how much of it the team understands, widened when generated code is merged without being understood. It stays invisible until someone has to debug or change that code.
**Usage:** "The feature works, but the comprehension debt is huge: nobody can explain the retry logic."
**Related:** tech debt, vibe coding, AI code review, bus factor
**Plain:** Having code that works but that nobody on the team really understands.
**Simple:** Owning a house where nobody knows which pipe the main tap shuts off.

### AI slop (slop)
**Meaning:** Low-effort AI-generated content or code published without checking: generic, bloated or subtly wrong. In repositories it shows up as needless abstractions, redundant comments and pull requests that cost maintainers more time than they save.
**Usage:** "Close it, that PR is AI slop: four helper classes for a one-line fix."
**Related:** vibe coding, AI code review, hallucination, code smell
**Plain:** Careless, mass-produced AI output that nobody checked and that wastes other people's time.
**Simple:** Junk mail, except it now arrives as code.

### one-shotting (one-shot a feature)
**Meaning:** Getting a complete, working result from an agent with a single prompt and no follow-up corrections. It is a popular demo and a rough measure of model strength, but not the same as one-shot prompting, which means giving one example.
**Usage:** "It one-shotted the settings page, but the payment flow took six rounds."
**Related:** coding agent, few-shot prompting, one-shot game prompt, vibe coding
**Plain:** The AI gets the whole job right the first time you ask.
**Simple:** A hole in one: great when it happens, but nobody plans the round around it.

### tab completion (ghost text, inline completion, next edit suggestion)
**Meaning:** AI suggestions shown greyed out at the cursor while you type and accepted with the Tab key. Newer variants also predict the next edit elsewhere in the file. It keeps the developer in control but only works in small steps.
**Usage:** "I still use tab completion for boilerplate and an agent for anything across several files."
**Related:** AI coding assistant, fill-in-the-middle, coding agent, latency
**Plain:** The editor guesses what you are about to write, and one key press accepts it.
**Simple:** A phone keyboard suggesting the next word, but for code.

### codebase indexing (semantic code search)
**Meaning:** Preprocessing a repository into embeddings or a symbol index so that an assistant can find relevant code by meaning instead of exact text. The index must be kept in step with edits, or it returns outdated code.
**Usage:** "Reindex after the big rename, codebase indexing still points at the old module."
**Related:** embedding, semantic search, agentic search, repo map
**Plain:** Preparing a project so the AI can find the right spot by meaning, not just by exact words.
**Simple:** A librarian who finds the book about that ship that sank, without needing the title.

### repo map (repository map)
**Meaning:** A compact overview of a codebase, such as file names with their main classes and function signatures, given to a model so it knows what exists without reading every file. It trades detail for a small token cost.
**Usage:** "The repo map fits in two thousand tokens and stops it from writing a second date helper."
**Related:** codebase indexing, context engineering, abstract syntax tree, token budget
**Plain:** A short overview of a project so the AI knows where things are without reading it all.
**Simple:** The floor plan at a shopping centre's entrance.

### rewind (agent checkpoint, checkpoint restore)
**Meaning:** Returning a coding agent session to an earlier point, restoring the conversation, the edited files or both. It is often better than arguing with an agent that took a wrong turn, but it usually does not undo side effects such as database changes.
**Usage:** "Don't try to talk it out of that refactor, just rewind to before it and rephrase."
**Related:** coding agent, clearing context, version control, rollback
**Plain:** Going back to an earlier moment in the AI's work and trying again from there.
**Simple:** Reloading a saved game, although anything you posted to a friend meanwhile stays sent.

### mid-run steering (course correction, message queueing)
**Meaning:** Sending a coding agent new guidance while it is still working, so it changes course without being stopped and restarted. Good tools fold the message in at the next step.
**Usage:** "It was editing the wrong service, so I steered it mid-run instead of killing the session."
**Related:** coding agent, human-in-the-loop, agent loop, interrupt
**Plain:** Giving the AI a correction while it is still working, instead of starting over.
**Simple:** Calling left here from the passenger seat, without stopping the car.

### clearing context (fresh session)
**Meaning:** Ending an agent's conversation and starting with an empty context window, so old attempts and irrelevant files no longer influence it. Anything the next session needs must first be written to a file.
**Usage:** "New task, so clear the context, it's still thinking about the CSS bug."
**Related:** context compaction, context rot, handoff document, session state
**Plain:** Starting a new, empty conversation so old clutter does not confuse the AI.
**Simple:** Wiping the whiteboard before the next meeting, after taking a photo of what matters.

### handoff document (handoff file, session notes)
**Meaning:** A file that one agent session writes for the next, stating goal, decisions, current status, open points and relevant paths. It lets a new session continue without the old conversation.
**Usage:** "Write a handoff document before we run out of context, including what already failed."
**Related:** clearing context, context compaction, agent handoff, long-term memory
**Plain:** Notes one AI session leaves so the next one can carry on without starting from zero.
**Simple:** A nurse's shift notes: the next nurse was not there but knows what to do.

### AI app builder (prompt-to-app tool)
**Meaning:** A hosted product that generates a running web or mobile app from a description and lets you refine it by chat, usually with hosting, database and login included. It is quick for prototypes; exporting the code, access rules and later maintenance need checking.
**Usage:** "The founder built the demo in an AI app builder, now we need to add real access rules."
**Related:** vibe coding, coding agent, code generation
**Plain:** A website where you describe an app and it is built for you.
**Simple:** Ordering a furnished flat: you can move in today, but moving walls is harder.

### bring your own key (BYOK, model API key)
**Meaning:** A product setup where users enter their own model provider API key, so usage is billed to their account rather than through the tool's subscription. The tool must store the key safely. In cloud security, BYOK means supplying your own encryption key.
**Usage:** "Offer BYOK so heavy users pay the provider directly and don't blow up our margin."
**Related:** LLM API, API key, inference cost, rate limiting
**Plain:** You use the tool with your own access to the AI service and pay that service directly.
**Simple:** A restaurant that lets you bring your own wine and only charges for the food.

### effort level (reasoning effort)
**Meaning:** A setting that controls how much a reasoning model thinks and works before it answers. Higher effort tends to help on hard tasks but costs more tokens and time, and it adds little on simple ones.
**Usage:** "Drop the effort level to low for the commit messages and keep high for the race condition."
**Related:** extended thinking, reasoning model, test-time compute, inference cost
**Plain:** A dial for how long the AI should think before it answers.
**Simple:** Checking a shopping bill at a glance, but going through a tax return line by line.

### tokenmaxxing
**Meaning:** Pushing AI token usage as high as possible, often because usage is tracked or ranked, on the assumption that more tokens mean more productivity. As a metric it rewards consumption instead of results.
**Usage:** "The usage leaderboard just encourages tokenmaxxing, let's track merged and kept changes instead."
**Related:** Goodhart's law, inference cost, token budget, metric gaming
**Plain:** Using as much AI as possible to look productive, whether or not it helps.
**Simple:** Judging a driver by how much petrol they burn.

### Agent Client Protocol (ACP)
**Meaning:** An open protocol, started by the Zed editor, that lets code editors talk to coding agents in a standard way, covering sessions, edits, tool activity and permission requests. An agent that supports it can run in any supporting editor.
**Usage:** "It speaks ACP, so you can use the same agent in Zed and in JetBrains IDEs."
**Related:** MCP, LSP, coding agent, A2A
**Plain:** A shared language that lets any code editor work with any AI coding helper.
**Simple:** One socket standard, so any lamp works in any room.
