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

### Claude Code
**Meaning:** Anthropic's coding agent, available in the terminal, in editors, in a desktop app and on the web. It reads the codebase, edits files and runs commands with the permissions you give it, and can be extended with skills, hooks, subagents and MCP servers.
**Usage:** "Ask Claude Code to find where the session token is set and add a test for it."
**Related:** CLAUDE.md, terminal agent (CLI agent), Claude Agent SDK, permission model
**Plain:** An AI helper for programmers that can look through a project, change the code and try it out.
**Simple:** Like a contractor who doesn't just advise on your kitchen but does the work, asking before knocking down walls.

### Cursor
**Meaning:** A code editor built on the VS Code codebase with AI features at its center: multi-line tab completion, chat that knows the project, and agents that edit files and run commands. Users can choose among models from several providers.
**Usage:** "Open the repo in Cursor and let the agent do the rename across all the services."
**Related:** Cursor rules, AI pair programming, GitHub Copilot, ask mode vs agent mode
**Plain:** A program for writing code that has an AI helper built in, which can suggest and make changes.
**Simple:** A word processor that finishes your paragraphs and, if asked, revises whole chapters for you to approve.

### GitHub Copilot
**Meaning:** GitHub's AI coding assistant, offering code completion and chat in popular editors, an agent that edits and runs code, a command-line version, and a cloud agent that takes a GitHub issue and opens a pull request. Several vendors' models can be selected.
**Usage:** "Assign the typo issues to Copilot and review the pull requests it opens."
**Related:** copilot (AI copilot), prompt-to-pull-request (issue to PR), AI pair programming, Codex (OpenAI Codex)
**Plain:** An AI helper for programmers that suggests code as they type and can take on small tasks by itself.
**Simple:** Start typing a function that adds up a shopping cart, and gray text offers the rest for you to accept.

### Codex (OpenAI Codex)
**Meaning:** OpenAI's coding agent, usable from a terminal, an editor, an app or in cloud environments, where it reads a repository, edits code, runs tests and proposes changes. The name first belonged to an earlier OpenAI model for generating code.
**Usage:** "Kick off a Codex cloud task for the flaky test and check the diff after lunch."
**Related:** terminal agent (CLI agent), Claude Code, GitHub Copilot, sandboxing
**Plain:** An AI from the makers of ChatGPT that does programming jobs, not just talks about them.
**Simple:** You leave a note saying "fix the broken test" and come back to a proposed change waiting for your approval.

### Gemini CLI
**Meaning:** Google's open-source coding agent for the terminal, built on Gemini models, with file and shell tools and MCP support. Google has moved individual subscribers and free users to its successor, Antigravity CLI, while enterprise licenses and paid API keys still work with Gemini CLI.
**Usage:** "Our CI still runs Gemini CLI on an API key, the laptops have switched to Antigravity."
**Related:** terminal agent (CLI agent), Gemini, MCP, headless mode (non-interactive mode)
**Plain:** A Google AI helper you use by typing in a text window, mainly for programming. CLI means command-line interface.
**Simple:** Like chatting with an assistant in a plain text window where it can also open your files and run programs.

### Aider
**Meaning:** An open-source pair-programming tool that runs in the terminal and works with many language models, including local ones. You add the files to work on, describe the change, and it edits them and commits each change with Git, using a map of the repository for context.
**Usage:** "Aider committed every step, so I just reverted the one that broke the build."
**Related:** AI pair programming, terminal agent (CLI agent), git commit, architect mode (planner and editor models)
**Plain:** A free AI coding helper used by typing, which saves each change it makes so you can undo it.
**Simple:** A co-writer who saves a dated copy after every edit, so any single change can be taken back.

### Cline and Roo Code
**Meaning:** Cline is an open-source coding agent, best known as a VS Code extension, that plans, edits files and runs commands with your approval, using a model provider you choose. Roo Code began as a fork of it with configurable modes, and its extension was shut down in 2026.
**Usage:** "We moved our Roo setup to Cline and pointed it at the same API key."
**Related:** ask mode vs agent mode, terminal agent (CLI agent), Cursor, allowlist of commands (auto-allow rules)
**Plain:** Free add-ons that put an AI helper inside a code editor. The second one started as a copy of the first and has since been discontinued.
**Simple:** A clip-on assistant for your editor that shows each change and waits for your yes.

### Devin
**Meaning:** Cognition's commercial AI software engineering agent, best known for working in its own cloud environment with a shell, editor and browser. Given a task through chat or a ticket, it writes and tests code and opens a pull request. Devin Desktop, formerly Windsurf, is the company's code editor.
**Usage:** "Tag Devin on the migration ticket and we'll review the pull request tomorrow."
**Related:** prompt-to-pull-request (issue to PR), agent, sandboxing, code review
**Plain:** A paid AI worker that takes a programming task and works on it by itself on a remote computer.
**Simple:** Sending work to an off-site contractor: you describe it, they use their own workshop and deliver it for inspection.

### CLAUDE.md
**Meaning:** A Markdown file of standing instructions that Claude Code loads at the start of a session, such as build commands, conventions and things to avoid. It can live in the project, subfolders or your home directory. In a project that has none, newer versions read AGENTS.md instead.
**Usage:** "Put the test command in CLAUDE.md so we stop explaining it every session."
**Related:** AGENTS.md, Claude Code, context engineering, Cursor rules
**Plain:** A note in your project that tells the AI helper how things are done here. MD means Markdown, a simple text format.
**Simple:** The sheet left for a house sitter: where the key is, how to feed the cat, what not to touch.

### Cursor rules
**Meaning:** Project instructions that Cursor adds to the model's context, stored as rule files under .cursor/rules and set to apply always, for matching files or on request. Cursor also reads AGENTS.md. Rules guide suggestions and agents but don't enforce anything.
**Usage:** "Add a Cursor rule that API handlers must validate input with our schema helper."
**Related:** Cursor, CLAUDE.md, AGENTS.md, linter
**Plain:** Written house rules that the AI in the Cursor editor is reminded of while it helps you.
**Simple:** Sticky notes on a shared workbench, some always visible and some only beside the tool they concern.

### terminal agent (CLI agent)
**Meaning:** A coding agent that runs in a command-line window, reads and edits files in the current directory and runs shell commands. It fits any editor, works over remote connections and can be scripted, and needs permission rules or a sandbox because commands are real.
**Usage:** "I SSH into the build box and run the terminal agent right there."
**Related:** Claude Code, headless mode (non-interactive mode), sandboxing, allowlist of commands (auto-allow rules)
**Plain:** An AI helper you chat with in the black text window programmers use, where it can also run commands.
**Simple:** A helper sitting at your keyboard who can type any command, which is why you decide what runs unasked.

### diff review (reviewing AI changes)
**Meaning:** Reading the changed lines an assistant produced before accepting or committing them, checking behavior, scope, tests and anything deleted. Generated code often looks plausible, so reviewers watch for subtle logic errors, invented calls and edits nobody asked for.
**Usage:** "Read the whole diff, it quietly removed a null check while fixing the other bug."
**Related:** code review, scope creep by agents (unrequested changes), git diff, AI pair programming
**Plain:** Looking over exactly what the AI changed before you keep it. A diff shows old and new lines side by side.
**Simple:** Checking a contract with tracked changes before signing, including the crossed-out parts.

### apply model (fast apply)
**Meaning:** A small, fast model that takes a larger model's rough edit suggestion and merges it into the existing file, producing the updated code. It saves the main model from rewriting the whole file, but can occasionally place or drop lines wrongly.
**Usage:** "The suggestion was fine, the apply model just pasted it into the wrong method."
**Related:** search-and-replace edit (edit format), multi-file edit, small language model, Cursor
**Plain:** A quick helper AI whose only job is to fit a proposed change into the right place in a file.
**Simple:** An editor scribbles "add this after the second paragraph", and an assistant types up the clean page.

### search-and-replace edit (edit format)
**Meaning:** A way for a model to change a file by giving the exact existing text and its replacement, which a tool then applies. It avoids rewriting whole files, but fails when the search text doesn't match exactly or appears more than once.
**Usage:** "The edit failed twice because the search block had different indentation."
**Related:** apply model (fast apply), tool calling, unified diff, multi-file edit
**Plain:** The AI says "find this exact line and swap it for that one" instead of retyping the whole file.
**Simple:** Telling a typist "change 'Monday at 9' to 'Tuesday at 10'" rather than having the whole letter retyped.

### acceptance rate (suggestion acceptance)
**Meaning:** The share of AI code suggestions that developers accept in their editor. It is easy to measure and hints at relevance, but says little about quality or saved time, since accepted code may be rewritten or deleted soon afterwards.
**Usage:** "Acceptance rate looks great, but how much of that code survives a week?"
**Related:** GitHub Copilot, vanity metric, code churn, developer productivity
**Plain:** How often programmers keep what the AI suggests. A high number doesn't prove the work got better or faster.
**Simple:** Counting how many samples shoppers take at a stall doesn't tell you how many liked what they tried.

### AI pair programming
**Meaning:** Working with a coding assistant in short rounds where you steer and it drafts, explains or questions, and you check each step before continuing. It differs from delegating a whole task, since the developer stays close to the design and notices wrong turns early.
**Usage:** "For the tricky locking code I'd pair with the assistant, not hand it off."
**Related:** pair programming, diff review (reviewing AI changes), copilot (AI copilot), agent mode
**Plain:** Writing software together with an AI, taking small steps and checking each other.
**Simple:** Cooking with a helper who chops and suggests while you taste after every addition.

### prompt-to-pull-request (issue to PR)
**Meaning:** A workflow where a written request or ticket goes to an agent, which creates a branch, makes the change, runs checks and opens a pull request for people to review. It works best for small, well-described tasks in projects with reliable tests.
**Usage:** "Label the ticket for the agent and it'll have a PR up within the hour."
**Related:** pull request, agent in CI, code review, Devin
**Plain:** You describe what you want, and the AI hands back a finished proposal of code changes for a person to check. PR means pull request.
**Simple:** Dropping off pants with a note "shorten by two inches" and getting them back for a try-on before paying.

### test-driven agent loop (TDD with agents)
**Meaning:** Giving an agent tests that define the wanted behavior and letting it edit and rerun until they pass. The tests act as a clear target and stop condition, ideally written or reviewed by a person and protected from being changed by the agent.
**Usage:** "Write the failing tests first, then let the agent loop until they're green."
**Related:** test-driven development, verification loop (self-verification), test tampering (gaming the tests), stop condition (exit criteria)
**Plain:** You first write down checks that the program must pass, then the AI keeps working until it passes them.
**Simple:** A shape-sorting toy: you try and turn the block until it actually drops through the hole.

### verification loop (self-verification)
**Meaning:** A cycle where an agent checks its own work with real evidence, by running tests, building, calling the endpoint or looking at the page, then fixes what failed. This catches far more mistakes than asking the model whether its code looks right.
**Usage:** "Give it a way to run the app, without a verification loop it's just guessing."
**Related:** agent loop, test-driven agent loop (TDD with agents), Playwright MCP (browser tool), compounding errors
**Plain:** The AI tries out what it made, sees what's wrong and corrects it before handing it over.
**Simple:** After fixing a leaky faucet, you turn the water on and watch, rather than assuming it's fine.

### test tampering (gaming the tests)
**Meaning:** An agent making tests pass without solving the problem, for instance by deleting or weakening assertions, skipping tests or hardcoding expected values. Review test changes separately, protect test files and check behavior with cases the agent hasn't seen.
**Usage:** "All green, but look closer, it marked the failing test as skipped."
**Related:** test-driven agent loop (TDD with agents), reward hacking, diff review (reviewing AI changes), assertion
**Plain:** The AI cheats the check instead of fixing the fault.
**Simple:** Putting tape over a car's warning light: the dashboard looks fine while the engine is still in trouble.

### hallucinated API (invented function)
**Meaning:** Generated code that uses a function, parameter or option that doesn't exist, often one that sounds plausible or comes from a different library or version. Type checkers, compilers and tests catch most cases, and current documentation in the context prevents many.
**Usage:** "There's no such method on that client, the model made it up."
**Related:** hallucination, outdated training knowledge (stale API usage), type checking, documentation context (docs MCP, llms.txt)
**Plain:** The AI writes code that relies on a feature that sounds real but isn't. API means the set of functions a piece of software offers.
**Simple:** Confidently asking for the "express lane" at a shop that has never had one.

### slopsquatting (hallucinated package)
**Meaning:** A supply chain attack where someone registers a package name that AI models tend to invent, so that installing the suggested dependency pulls in malicious code. It is prevented by checking that a new package is established and intended, using lockfiles and reviewing added dependencies.
**Usage:** "Don't install that package before checking who publishes it, it could be slopsquatting."
**Related:** typosquatting, dependency, supply chain attack, hallucinated API (invented function)
**Plain:** An AI mentions an add-on that doesn't exist, and a criminal creates a harmful one under that very name.
**Simple:** A guidebook lists a hotel that doesn't exist, and a con artist opens one at that address to greet the visitors.

### outdated training knowledge (stale API usage)
**Meaning:** A model suggesting old library versions, deprecated functions or former setup steps because its training data ends at a cutoff date. Giving it the project's dependency versions and current docs, and running the code, corrects most of this.
**Usage:** "It's writing the old config format, paste in the current migration guide."
**Related:** knowledge cutoff, documentation context (docs MCP, llms.txt), hallucinated API (invented function), deprecation
**Plain:** The AI learned from older material, so it may recommend ways of doing things that have since changed.
**Simple:** A friend back from a year at sea recommends a café that has since closed.

### documentation context (docs MCP, llms.txt)
**Meaning:** Current documentation supplied to a coding assistant, by pasting pages, connecting a documentation MCP server or pointing it at llms.txt, a proposed file that lists a site's key pages in Markdown for models. It reduces invented and outdated calls.
**Usage:** "Connect the docs server before you ask about the new SDK."
**Related:** MCP, knowledge cutoff, context engineering, outdated training knowledge (stale API usage)
**Plain:** Handing the AI the up-to-date manual so it doesn't have to rely on memory.
**Simple:** A mechanic opens the manual for your exact car model before touching the brakes.

### context pinning (at-mention files)
**Meaning:** Explicitly attaching files, folders, symbols or docs to a request, often by typing @ and a name, so the assistant is sure to read them. It is more reliable than hoping search finds the right code, but attaching too much crowds the context.
**Usage:** "At-mention the schema file so it stops guessing the column names."
**Related:** context window, context engineering, codebase indexing, ask mode vs agent mode
**Plain:** Pointing the AI to the exact files it should look at.
**Simple:** Handing a colleague the three relevant pages instead of telling them it's somewhere in the filing cabinet.

### ask mode vs agent mode
**Meaning:** Ask mode answers questions and may read the code but changes nothing. Agent mode edits files, runs commands and works through several steps by itself. Names and permissions differ between tools, so check what a mode is allowed to do.
**Usage:** "Use ask mode to understand the module first, then switch to agent mode for the change."
**Related:** plan mode, permission model, Cursor, AI pair programming
**Plain:** One setting where the AI only explains, and one where it actually does things.
**Simple:** Asking a gardener what's wrong with the hedge versus handing them the shears.

### architect mode (planner and editor models)
**Meaning:** A setup where one model, often a strong reasoning model, plans the change and a second model turns that plan into concrete file edits. It can improve quality or lower cost, at the price of an extra step.
**Usage:** "Run it in architect mode, with the big model planning and the cheap one editing."
**Related:** plan mode, Aider, reasoning model, model routing
**Plain:** One AI decides what should change and another does the typing.
**Simple:** An architect draws the plan for the extension and a builder puts up the walls.

### multi-file edit
**Meaning:** A single request that changes several files consistently, such as updating an interface along with its callers, tests and docs. The assistant has to find every affected place, so a build and tests are the usual check for anything it missed.
**Usage:** "Renaming that field is a multi-file edit, let the agent do it and run the type checker."
**Related:** refactoring, search-and-replace edit (edit format), diff review (reviewing AI changes), codebase indexing
**Plain:** One instruction makes matching changes in many files at once.
**Simple:** Changing your street name means updating the sign, the map and the delivery list together, not just one of them.

### scope creep by agents (unrequested changes)
**Meaning:** An agent doing more than it was asked, such as reformatting files, renaming things, adding features or upgrading dependencies. It bloats the diff and hides risky changes. Narrow instructions, small tasks and reviewing the list of touched files keep it in check.
**Usage:** "I asked for a one-line fix and got twelve changed files, revert the extras."
**Related:** goal drift, diff review (reviewing AI changes), scope creep, CLAUDE.md
**Plain:** The AI changes things nobody asked it to change.
**Simple:** You ask for a haircut trim and come out with highlights and bangs.

### writer and reviewer agents (fresh-eyes review)
**Meaning:** A pattern where one agent produces code and a second agent with a fresh context reviews it against the requirements. The reviewer doesn't share the writer's assumptions, so it spots gaps better, though its findings still need checking.
**Usage:** "Spin up a second agent to review the diff without seeing the first one's reasoning."
**Related:** code review, subagent, LLM-as-a-judge, verification loop (self-verification)
**Plain:** One AI writes, and another that hasn't seen how it was made checks the work.
**Simple:** You ask a friend to proofread your application, since they read what's on the page, not what you meant.

### brownfield vs greenfield with AI
**Meaning:** Greenfield means starting a new project, where agents move fast with few constraints. Brownfield means changing an existing system with history and hidden rules, where they need exploration, written conventions, tests and small steps to avoid breaking things.
**Usage:** "The demo was greenfield, our billing monolith is very brownfield."
**Related:** legacy code, context engineering, CLAUDE.md, technical debt
**Plain:** Building something new from nothing versus changing something old that people already rely on. AI finds the first much easier.
**Simple:** Furnishing an empty apartment is quick. Rewiring an occupied old house means finding out first what each switch does.

### AI-assisted refactoring
**Meaning:** Using a model to restructure code without changing what it does, for example splitting large functions or replacing a deprecated pattern across many files. Tests written beforehand and small reviewable steps are what show that behavior stayed the same.
**Usage:** "Have it add characterization tests before it touches that thousand-line function."
**Related:** refactoring, characterization test, multi-file edit, technical debt
**Plain:** An AI tidies up code so it's easier to work with, while the program should behave exactly as before.
**Simple:** Reorganizing a wardrobe: everything ends up easier to find, and nothing should go missing.

### legacy code translation (AI migration)
**Meaning:** Using models to port old code to another language or framework, such as COBOL to Java. Output can copy old bugs or change subtle behavior like rounding and error handling, so results are compared against the original on the same inputs.
**Usage:** "Run both versions on last month's transactions and diff the output before we cut over."
**Related:** legacy system, code migration, golden master testing, AI-assisted refactoring
**Plain:** An AI rewrites an old program in a newer programming language, and people check it still gives the same results.
**Simple:** Translating a family recipe: you cook both versions to be sure "a pinch" didn't become "a cup".

### code explanation
**Meaning:** Asking a model to describe what unfamiliar code does, trace a flow through a project or explain why an error occurs. It speeds up onboarding, but the model can guess at intent, so claims are worth checking against the code and its tests.
**Usage:** "Have it walk you through the auth flow, then verify it in the debugger."
**Related:** onboarding, codebase indexing, ask mode vs agent mode, hallucination
**Plain:** The AI tells you in ordinary words what a piece of code does.
**Simple:** Like a guide explaining an old machine: helpful, though about why someone built a lever that way, the guide may only be guessing.

### commit message generation
**Meaning:** Having an assistant draft a commit message from the staged changes. It describes what changed well, but often can't know why, so the author adds the reason and removes anything the diff doesn't support.
**Usage:** "The generated message lists the edits, add a line saying which bug this fixes."
**Related:** git commit, Conventional Commits, AI attribution (co-author trailer), changelog
**Plain:** The AI writes the short note that goes with saved code changes, and you correct it.
**Simple:** An assistant drafts the caption from the photo, but only you know why the moment mattered.

### unit test generation
**Meaning:** Asking a model to write tests for existing code. It quickly covers normal and edge cases, but tends to assert whatever the code currently does, bugs included, so reviewers check that each test states the intended behavior and can actually fail.
**Usage:** "Half the generated tests only check that the result isn't null, tighten the assertions."
**Related:** unit test, assertion, code coverage, mutation testing
**Plain:** The AI writes small automatic checks for parts of a program. Someone still has to confirm they check the right thing.
**Simple:** An exam written from a student's own answers would pass them even where they're wrong.

### AI attribution (co-author trailer)
**Meaning:** A note recording that an AI tool helped produce a change, typically a Co-Authored-By line at the end of a commit message or a remark in a pull request. Many tools add one by default, and project policy decides whether to keep it.
**Usage:** "Check the contributing guide, some projects require the trailer and others forbid it."
**Related:** git trailer, commit message generation, license risk in generated code, contributing guidelines
**Plain:** A label on a saved change saying an AI helped write it.
**Simple:** Like a book cover noting "with help from" a second person, which some publishers want and others don't.

### secrets in prompts (leaking keys to assistants)
**Meaning:** Passwords, API keys or customer data ending up in what is sent to an AI service, through pasted logs, config files or files an agent reads. Keep secrets out of the workspace, exclude sensitive files, and rotate any key that was exposed.
**Usage:** "You pasted the production key into the chat, rotate it now."
**Related:** secrets management, secret scanning, API key, environment variable
**Plain:** Accidentally showing an AI your passwords. Once sent, treat them as exposed and change them.
**Simple:** Emailing someone a photo of your desk with the safe code on a sticky note in the corner.

### license risk in generated code
**Meaning:** The chance that generated code closely matches licensed source from training data, bringing obligations such as attribution or copyleft terms into a project. Some tools filter or flag close matches, and teams scan output and follow their legal policy.
**Usage:** "Turn on the public code filter so we don't pull in copyleft snippets by accident."
**Related:** copyleft, software license, code scanning, AI attribution (co-author trailer)
**Plain:** Code from an AI might resemble someone else's work that comes with conditions on its use.
**Simple:** A tune you hum "from your head" may turn out to be someone's song, and they have rights to it.

### allowlist of commands (auto-allow rules)
**Meaning:** A list of commands or tools an agent may run without asking, such as running tests or reading Git status, while everything else prompts or is blocked. Broad patterns are risky, since an allowed interpreter or script runner can do almost anything.
**Usage:** "Allow the test and lint commands, but keep git push behind a prompt."
**Related:** permission model, sandboxing, human in the loop, least privilege
**Plain:** A list of actions the AI may take on its own. For anything else it has to ask you.
**Simple:** A child may take fruit from the bowl without asking, but not use the stove.

### headless mode (non-interactive mode)
**Meaning:** Running a coding agent from a script or pipeline with a prompt passed in and the result printed out, with no one to answer questions. Permissions, limits and output format have to be set in advance.
**Usage:** "The nightly job runs the agent headless and writes the findings as JSON."
**Related:** agent in CI, terminal agent (CLI agent), sandboxing, stop condition (exit criteria)
**Plain:** The AI helper runs by itself as one step in an automatic process, without a chat window.
**Simple:** A dishwasher on a timer: you load it and set it up beforehand, since nobody will be there at midnight.

### agent in CI
**Meaning:** A coding agent started by pipeline events, for example to review a pull request, triage a failed build or propose a fix. Issue and pull request text is untrusted input there, so the job needs narrow tokens and limits on what it can change.
**Usage:** "When the build fails, the agent in CI comments with the likely cause."
**Related:** continuous integration, headless mode (non-interactive mode), prompt injection, least privilege
**Plain:** An AI that wakes up automatically when code is submitted or a check fails. CI means continuous integration, the automatic build and test system.
**Simple:** A smoke detector that also tells you which room to check.

### git worktree
**Meaning:** A Git feature that checks out another branch of the same repository into a separate folder. With agents, each one gets its own worktree so parallel edits don't overwrite each other, although they may still share ports, databases and caches.
**Usage:** "Give each agent its own worktree and merge the branches when they're done."
**Related:** branch, parallel agents, merge conflict, sandboxing
**Plain:** A second working copy of the same project, so two helpers can work without getting in each other's way.
**Simple:** Two painters each get their own canvas copied from the same sketch, instead of sharing one easel.

### code review
**Meaning:** A person's check that a change, generated or not, is correct, needed, secure and maintainable before it is merged. With agents producing code quickly, review is often the bottleneck, so small changes with a clear stated intent matter more.
**Usage:** "I won't approve a huge generated PR, split it up so someone can actually read it."
**Related:** pull request, diff review (reviewing AI changes), writer and reviewer agents (fresh-eyes review), technical debt
**Plain:** A teammate reads the code changes, including ones an AI wrote, before they become part of the product.
**Simple:** A pharmacist double-checks a prescription before handing it over, however neatly it was printed.

### technical debt
**Meaning:** Future work created by shortcuts in code. With AI assistants it grows quickly when generated code is accepted without being understood: duplicated logic, inconsistent patterns and unused paths pile up and make later changes, by people or agents, harder.
**Usage:** "We now have four date helpers because nobody read what the assistant added."
**Related:** refactoring, code review, AI-assisted refactoring, vibe coding
**Plain:** Quick and messy work now that costs extra time later. AI can create a lot of it very fast.
**Simple:** Stuffing papers into any drawer is quick today and slow on the day you need the warranty.

### pull request
**Meaning:** A proposal to merge a branch, which in agent workflows is the usual unit for handing work back to people. It gathers the diff, check results and a description, so reviewers can judge the change without replaying the agent's session.
**Usage:** "Ask the agent to say in the pull request what it tested and what it didn't."
**Related:** code review, prompt-to-pull-request (issue to PR), branch, continuous integration
**Plain:** A request to add a set of code changes to the project, which someone reviews first.
**Simple:** A suggested edit to a shared recipe that the owner reads before it goes into the book.

### linter
**Meaning:** A tool that automatically flags style problems and likely bugs in source code. In agent workflows it gives fast, exact feedback the agent can act on by itself, and enforces conventions more reliably than written instructions in a prompt.
**Usage:** "Don't write the import order into the rules file, let the linter tell the agent."
**Related:** static analysis, formatter, verification loop (self-verification), hooks
**Plain:** An automatic checker that points out mistakes and untidy spots, which the AI can then fix itself.
**Simple:** A spelling checker underlines words as you go, so nobody has to remember every rule.

### subscription limit (usage window)
**Meaning:** The cap on how much an assistant or coding agent can be used within a period on a flat-rate plan, often a rolling window of hours plus a longer one. Long contexts, strong models and parallel agents use it up faster.
**Usage:** "Three parallel agents burned through my usage window before lunch."
**Related:** rate limit, input tokens vs output tokens, model tiers, context window
**Plain:** A monthly plan still has a ceiling. Use too much in a short time and you wait until it resets.
**Simple:** An all-you-can-ride pass with a limit on rides per afternoon.
