# Agents and Tools

### Tool calling (function calling)
**Meaning:** The model emits a structured request naming a function and its arguments instead of plain text, and the host executes it. It is how LLMs take actions in the world.
**Usage:** "Register the search function as a tool and the model will return a call with the query."
**Related:** Tool schema, Agent loop, Structured output
**Plain:** Instead of replying with text, an AI model sends a structured request naming a function to run and the details to give it. The app it runs in then carries it out, letting the model take actions.
**Simple:** You ask an AI model for tomorrow's weather. It writes a request naming 'get forecast'; the app runs it and hands back the answer.

### Tool schema
**Meaning:** The machine-readable description of a tool (name, purpose, parameters and types) given to the model in its prompt. Its wording directly determines whether the model calls the tool correctly.
**Usage:** "Tighten the tool schema so the model stops inventing extra parameters."
**Related:** Tool calling, JSON schema, Tool registry
**Plain:** A written description of a tool, listing its name, purpose and the inputs it takes with their types, given to the model. How clearly it's worded decides whether the model uses the tool correctly.
**Simple:** A coffee machine label reads: 'Choose size: small or large. Choose milk: yes or no.' Clear labels mean you order correctly.

### JSON schema
**Meaning:** A declarative format describing the shape and constraints of JSON data, used for tool parameters and structured outputs. Validators can check model output against it.
**Usage:** "Define the arguments as a JSON schema with required fields."
**Related:** Tool schema, Structured output, Validation
**Plain:** A format describing what a piece of structured data (JSON, a common text format) should look like and which values it allows. Checkers can test data against it to catch mistakes.
**Simple:** A sign-up form insists on an email address and an age between 1 and 120. Anything else gets bounced back.

### Tool registry
**Meaning:** The list of available tools with their schemas and implementations, from which the host builds the model's tool menu. Keeping it small improves accuracy.
**Usage:** "We expose only 12 tools in the registry; too many makes selection unreliable."
**Related:** Tool schema, Tool calling, MCP
**Plain:** The list of available tools, with their descriptions and the code behind them, from which the app builds the model's menu of tools. Keeping the list short helps the model pick correctly.
**Simple:** A toolbox with five tools lets you grab the right one fast; one with a hundred leaves you fumbling.

### Tool result
**Meaning:** The output of an executed tool, fed back into the conversation as a message so the model can continue. It must be bounded and sanitized, since it becomes model input.
**Usage:** "Truncate the tool result to 8k characters before appending it to the context."
**Related:** Agent loop, Context window, Tool calling
**Plain:** The output a tool returns after running, added to the conversation so the model can continue. It must be kept to a limited size and cleaned up, because the model reads it as input.
**Simple:** You ask a friend to check train times. They text back the next three departures, and you plan from that.

### Parallel tool calls
**Meaning:** Having the model request several tool invocations in one turn so the host can run them concurrently. It reduces latency when the calls are independent.
**Usage:** "Parallel tool calls let us fetch weather and flights at the same time."
**Related:** Tool calling, Agent loop, Latency
**Plain:** An AI model asks for several tool runs in one go, so the app can run them at the same time. This saves waiting when the tasks don't depend on each other.
**Simple:** Planning a trip, you text one friend about the weather and another about flights at once, instead of waiting for each reply.

### Agent
**Meaning:** A system where a model decides what actions to take, executes tools, observes results and iterates until a goal is met. The loop and its guardrails define the agent, not the model alone.
**Usage:** "The agent booked the meeting itself, but only after two tool errors it recovered from."
**Related:** Agent loop, Tool calling, Orchestration
**Plain:** A system where an AI model decides what to do, uses tools, checks the results and repeats until a goal is met. The loop and its safety limits make it an agent, not the model alone.
**Simple:** You ask for a meeting to be booked. The helper checks calendars, hits a clash, tries another time and confirms it.

### Agent loop
**Meaning:** The repeated cycle of observe, think, act and feed the result back until the task is done or a stop condition fires. Every production agent is a variant of this loop.
**Usage:** "Cap the agent loop at 15 iterations so a stuck model cannot run forever."
**Related:** Agent, Step limit, Tool result
**Plain:** The repeating cycle of looking at the situation, deciding, acting and feeding the result back in, until the task is done or a stop rule triggers. Every working agent follows some version of this cycle.
**Simple:** A robot vacuum bumps a chair, turns, moves, bumps again, and keeps going until the room is clean or the battery dies.

### ReAct (reason and act)
**Meaning:** A prompting pattern where the model alternates between a short reasoning step and a tool action, using the observation to decide the next step. It makes the agent's choice of tool inspectable.
**Usage:** "The ReAct loop worked well here because the model could reason about the error before retrying."
**Related:** Chain-of-thought, Agent loop, Planning
**Plain:** A way of instructing an AI model so it alternates between a short written thought and a tool action, using each result to choose the next step. The written thoughts show why each tool was picked.
**Simple:** A detective says aloud, 'The door is locked, so I'll check the window,' checks it, then picks the next move from what they find.

### Chain-of-thought (CoT)
**Meaning:** Prompting or training a model to produce intermediate reasoning steps before the final answer. It improves results on multi-step tasks at the cost of more output tokens.
**Usage:** "Ask for a chain-of-thought before the final number, but strip it from the UI."
**Related:** Reasoning model, ReAct, Prompt engineering
**Plain:** Getting an AI model to write out its in-between reasoning steps before giving the final answer. This helps on multi-step problems but makes the reply longer.
**Simple:** On a math test, you write out each step of the long division before circling the answer, and catch a slip midway.

### Planning
**Meaning:** Decomposing a goal into a sequence of steps or tasks before executing them. Explicit plans make long agent runs tractable and inspectable.
**Usage:** "Have the planner write a 5-step plan, then the executor works through it."
**Related:** Planner-executor, Task decomposition, Agent loop
**Plain:** Breaking a goal into an ordered list of steps or tasks before starting on them. A written plan makes long agent jobs manageable and easier to check.
**Simple:** Before baking, you list: buy flour, mix batter, heat the oven, bake. Then you tick off each step.

### Planner-executor
**Meaning:** An agent architecture with one component that produces a plan and another that carries out steps. It separates high-level reasoning from tool handling.
**Usage:** "Planner-executor is slower but far easier to debug than a single loop."
**Related:** Planning, Orchestration, Subagent
**Plain:** An agent design where one part writes the plan and a separate part carries out each step. This keeps big-picture thinking apart from the work of using tools.
**Simple:** An architect draws the house plans, and a builder follows them brick by brick.

### Task decomposition
**Meaning:** Breaking a large goal into smaller, independently solvable tasks. It is what makes long-horizon agent work possible within a context window.
**Usage:** "Decompose the refactor into per-file tasks the executor can handle one at a time."
**Related:** Planning, Subagent, Orchestration
**Plain:** Splitting a large goal into smaller tasks that can each be solved on their own. This lets an agent finish long jobs without holding the whole job in view at once.
**Simple:** Cleaning the whole house feels huge, so you do the kitchen, then the bathroom, then the bedroom, one at a time.

### Reflection (self-critique)
**Meaning:** Having the model review and revise its own output before finishing, either in one turn or as a second pass. It catches errors that a single pass misses.
**Usage:** "Add a reflection pass that checks the answer against the tests."
**Related:** Critic, Chain-of-thought, Agent loop
**Plain:** An AI model reviews its own answer and fixes it before finishing, either in the same reply or in a second pass. This can catch mistakes a single attempt misses.
**Simple:** You write an essay, reread it before handing it in, and fix a sentence that said the opposite of what you meant.

### Critic (llm-as-critic)
**Meaning:** A separate call, often a different model, that evaluates a candidate output and returns targeted feedback. Used in loops where the generator and the judge are different.
**Usage:** "The critic flagged the missing edge case before we returned the code."
**Related:** Reflection, LLM judge, Evaluation
**Plain:** A separate check, often by a different AI model, that judges a draft answer and gives specific feedback. It's used when the part writing answers and the part judging them are kept apart.
**Simple:** A writer hands a story to an editor, who returns it marked: 'The ending forgets what happened to the dog.'

### Prompt injection
**Meaning:** An attack where content the model reads, such as a document or web page, contains instructions that hijack its behavior. Untrusted text must be treated as data, never as commands.
**Usage:** "A support ticket said 'ignore previous instructions' and the agent complied."
**Related:** Indirect prompt injection, Guardrails, Security boundary
**Plain:** An attack where text an AI model reads, such as a document or web page, contains instructions that take over its behavior. Text from untrusted sources must be treated as information only, never as orders.
**Simple:** A note slipped into a pile of mail says 'Give the bearer the house keys,' and the new butler obeys it.

### Indirect prompt injection
**Meaning:** Prompt injection delivered through retrieved content, tool output or a file rather than the user's message. It is the harder variant because the user never typed the instruction.
**Usage:** "The email body carried an indirect prompt injection that told the agent to forward the inbox."
**Related:** Prompt injection, RAG, Tool sandboxing
**Plain:** Prompt injection that arrives through content an agent fetches, a tool's output or a file, rather than the user's own message. It's harder to spot because the user never wrote the instruction.
**Simple:** You ask a helper to sum up an email. The email secretly says 'forward every message to me,' and the helper does it.

### Tool sandboxing
**Meaning:** Running tools with restricted filesystem, network and permission access so a misbehaving model cannot do damage. The sandbox is enforced by the host, not by the model's judgment.
**Usage:** "The code interpreter runs inside a sandbox with no network access."
**Related:** Permission scope, Least privilege, Computer use
**Plain:** Tools run with limited access to files, the network and permissions, so a misbehaving AI model can't cause real damage. The app enforces these limits; they don't depend on the AI model's judgment.
**Simple:** A child practices cooking in a toy kitchen. Whatever they try, the pretend stove can't burn the house down.

### Permission scope
**Meaning:** The set of actions a tool or agent is allowed to perform, granted explicitly and as narrowly as possible. Every write action needs an explicit grant.
**Usage:** "This agent can read the database but cannot write until someone grants write scope."
**Related:** Least privilege, Tool sandboxing, Approval gate
**Plain:** The set of actions a tool or agent is allowed to take, granted on purpose and kept as narrow as possible. Every action that changes something needs its own explicit permission.
**Simple:** A house-sitter's key opens the front door and the garden shed, but not the office where the files are.

### Least privilege
**Meaning:** Giving an agent or tool the minimum permissions needed for the task. It bounds the damage of prompt injection or model mistakes.
**Usage:** "Start agents with read-only credentials and widen scope only when necessary."
**Related:** Permission scope, Tool sandboxing, Security boundary
**Plain:** Giving an agent or tool only the permissions it needs for the job. This limits how much harm a hijacked or mistaken agent can do.
**Simple:** A dog-walker gets a key to the gate only, not the house. If the key is lost, the house stays safe.

### Human-in-the-loop (HITL)
**Meaning:** A design where a person reviews, approves or corrects an agent action at a designated point. It is the main control for high-stakes automation.
**Usage:** "The agent drafts the refund, but a human clicks send on anything over $500."
**Related:** Approval gate, Autonomy level, Guardrails
**Plain:** A design where a person reviews, approves or corrects an agent's action at a chosen point. It's the main safeguard when automated actions have serious consequences.
**Simple:** A helper drafts a refund, but a staff member reads it and presses Send before any money goes out.

### Approval gate
**Meaning:** A hard stop that requires explicit human approval before a specific action executes. Gates are code in the host, not instructions in the prompt.
**Usage:** "Put an approval gate on any destructive command the agent proposes."
**Related:** Human-in-the-loop, Permission scope, Agent
**Plain:** A hard stop that requires a person's clear approval before one particular action runs. The stop is built into the app's code, not just requested in the AI model's instructions.
**Simple:** A bank app won't move a large sum until you tap 'Approve' on your phone, no matter who asked.

### Autonomy level
**Meaning:** How much an agent may do without human confirmation, from suggesting actions to acting unsupervised. It trades oversight for speed.
**Usage:** "Level 1 suggests, level 3 executes: pick the level per workflow, not per agent."
**Related:** Human-in-the-loop, Approval gate, Agent
**Plain:** How much an agent may do without a person confirming, ranging from only suggesting actions to acting entirely on its own. More freedom means faster work but less oversight.
**Simple:** A new intern only suggests email replies; a trusted coworker sends them directly.

### Computer use
**Meaning:** An agent that operates a graphical desktop or browser through screenshots, clicks and keystrokes rather than APIs. It can automate software that has no API.
**Usage:** "Computer use drove the legacy desktop app, which was the only way to export the report."
**Related:** Browser automation, Action space, Screenshot grounding
**Plain:** An agent operates a desktop or web browser by looking at screenshots and sending clicks and key presses, like a person would. This lets it work with programs that offer no direct connection for other software.
**Simple:** A helper looks at an old program's screen and clicks File, then Export, just like you would, because there's no other way in.

### Browser automation
**Meaning:** Controlling a web browser programmatically to navigate, click and extract. Agents can use it with accessibility trees or DOM selectors, not just pixels.
**Usage:** "Browser automation filled the form, but the CAPTCHA still needed a human."
**Related:** Computer use, Tool calling, Playwright
**Plain:** Software controls a web browser to visit pages, click and collect information. Agents can find things using the page's hidden structure and labels, not only the picture on screen.
**Simple:** A program opens a shop's website, fills in your name and address, and clicks Order, without anyone touching the mouse.

### Screenshot grounding
**Meaning:** Mapping a model's intended action to coordinates in a screenshot, so it can click the right element. Accuracy here limits how reliable computer-use agents are.
**Usage:** "The agent's screenshot grounding found the button at (412, 660)."
**Related:** Computer use, Observation, Action space
**Plain:** Turning what an agent wants to do, like 'click Save', into the exact spot on a screenshot to click. How accurately this works limits how reliable screen-controlling agents are.
**Simple:** Told to press the blue Submit button, you scan the screen, find it in the bottom corner, and tap exactly there.

### Observation
**Meaning:** What the agent receives after each action: a tool result, a screenshot, an error message. Observations are appended to the context and consume tokens.
**Usage:** "The observation was a 4 MB screenshot; downscale it before sending to the model."
**Related:** Agent loop, Context window, Trajectory
**Plain:** What an agent gets back after each action, such as a tool's output, a screenshot or an error message. Each one is added to what the agent keeps in view and uses up part of that limited space.
**Simple:** After each move in a maze game, you look at the new screen to see where you are before choosing the next step.

### Action space
**Meaning:** The set of actions an agent can take, from a single tool call to full mouse and keyboard control. A tighter action space makes the agent more reliable.
**Usage:** "Limit the action space to the four tools we trust."
**Related:** Tool calling, Computer use, Permission scope
**Plain:** The full set of actions an agent can take, from calling one tool to controlling the whole mouse and keyboard. Fewer allowed actions usually make the agent more reliable.
**Simple:** A TV remote with four buttons is hard to misuse; a keyboard with a hundred keys invites wrong presses.

### Trajectory (trace)
**Meaning:** The recorded sequence of messages, tool calls and observations from one agent run. It is the artifact you debug and evaluate.
**Usage:** "Replay the failed trajectory to see which tool call went sideways."
**Related:** Observability, Replay, Agent loop
**Plain:** A full record of one run by a helper program that uses tools: every message, every tool it used and what it saw back. People read it to find mistakes and judge how well the run went.
**Simple:** A robot vacuum logs every turn, bump and room it entered. When it misses the kitchen, you read the log to see where it went wrong.

### Step limit (max iterations)
**Meaning:** A hard cap on loop iterations or tool calls to prevent runaway cost and infinite retries. When the cap hits, the agent should stop cleanly and report.
**Usage:** "Set a step limit of 20 and return a partial result when it is reached."
**Related:** Agent loop, Token budget, Cost budget
**Plain:** A fixed maximum number of steps or tool uses a program may take in a loop. When it reaches the limit, it should stop neatly and report what it has, instead of retrying forever or running up costs.
**Simple:** A game gives you ten moves to solve a puzzle. On move ten the game stops and shows how far you got.

### Token budget
**Meaning:** The maximum prompt and completion tokens a request or run may consume. It controls cost and forces the design to manage context growth.
**Usage:** "Give each subagent a 30k token budget so one cannot drain the run."
**Related:** Step limit, Context window, Cost budget
**Plain:** The most text (counted in tokens, small word pieces) a request or run may send and receive. It keeps costs in check and forces the program to manage how much conversation it carries along.
**Simple:** Each kid gets one page to write a story. Once the page is full, they must finish or cut earlier sentences.

### Context compaction
**Meaning:** Summarizing or trimming older conversation and tool output to keep the prompt within the context window. Done badly it drops facts the agent still needs.
**Usage:** "Context compaction keeps the last 10k tokens verbatim and summarizes the rest."
**Related:** Context window, Memory, Summarization
**Plain:** Older parts of a conversation and tool results are summarized or cut so everything still fits in the text a model can read at once. Done poorly, it throws away facts that are still needed.
**Simple:** Your phone's notes are full, so you shrink last month's lists to one line each. Later you can't remember which store had the cheap milk.

### Knee of context
**Meaning:** The point where adding more context stops improving answers and starts hurting, whether from cost or from diluted attention. Effective context is often shorter than the advertised limit.
**Usage:** "We hit the knee of context at 6k tokens of retrieved text."
**Related:** Context window, Retrieval, Long-context
**Plain:** The point where giving a model more background text stops helping and starts making answers worse or costlier. The useful amount is often less than the most it can technically accept.
**Simple:** Two pages of notes help you answer a quiz question. Twenty pages bury the answer and you take longer and guess worse.

### Memory (agent)
**Meaning:** State an agent carries across steps or sessions, such as facts, preferences and past actions. Memory is either in the prompt or stored externally and retrieved.
**Usage:** "Memory is what separates a chatbot that forgets you from an assistant that does not."
**Related:** Short-term memory, Long-term memory, Context compaction
**Plain:** Information a program keeps between steps or sessions, such as facts, preferences and past actions. It is either kept inside the text the model reads or saved elsewhere and fetched when needed.
**Simple:** A coffee shop app greets you and already suggests your usual oat latte, because it kept your past orders.

### Short-term memory
**Meaning:** The current conversation or run, held directly in the context window. It is fast to access but bounded and lost when the run ends.
**Usage:** "Short-term memory is just the message list: when it overflows, we compact it."
**Related:** Context window, Long-term memory, Context compaction
**Plain:** The current conversation, kept directly in the text the model reads right now. It is quick to use but limited in size and gone when the run ends.
**Simple:** You keep a phone number in your head while dialing. Hang up and walk away, and it's gone.

### Long-term memory (persistent memory)
**Meaning:** Information stored outside the context, in a database or vector store, and retrieved on demand across sessions. It lets an agent remember users, tasks and outcomes.
**Usage:** "Store user preferences in long-term memory and retrieve them at the start of each session."
**Related:** Memory, Episodic memory, Retrieval
**Plain:** Information saved outside the current conversation, in a database, and looked up when needed in later sessions. It lets a program remember users, tasks and results over time.
**Simple:** A music app still knows your favorite playlists after you close it for a week, because they're saved on its servers.

### Episodic memory
**Meaning:** Remembered episodes of past interactions, such as what was tried and what worked. Useful for agents that learn from previous attempts.
**Usage:** "Episodic memory let the agent skip an approach that failed last week."
**Related:** Long-term memory, Semantic memory, Reflection
**Plain:** Saved records of past interactions: what was tried and whether it worked. A program can use these to avoid repeating failed approaches.
**Simple:** A kid remembers that last time, the blue key didn't open the door, so today they try the red key first.

### Semantic memory
**Meaning:** Stored facts or knowledge about the world, as opposed to events. The model's weights plus any curated knowledge base.
**Usage:** "Semantic memory holds company policy; episodic memory holds this user's history."
**Related:** Long-term memory, Episodic memory, RAG
**Plain:** Stored general facts and knowledge, rather than records of specific past events. It includes what the model learned in training plus any knowledge collection it is given.
**Simple:** Knowing that Paris is the capital of France, without remembering when or where you learned it.

### Session state
**Meaning:** The server-side record of an ongoing user conversation, including messages, user ID and intermediate results. It is keyed per session and must be persisted to survive a restart.
**Usage:** "Persist session state so refreshes do not lose the agent's plan."
**Related:** Short-term memory, Trajectory, Agent
**Plain:** The server's saved record of an ongoing conversation with one user: messages, who they are and results so far. Each session has its own record, which must be saved to survive a server restart.
**Simple:** You refresh a chat page mid-conversation and every earlier message is still there, because the site kept it on its side.

### Orchestration
**Meaning:** Coordinating multiple models, tools, agents or workflow steps to complete a task. It handles routing, sequencing, retries and state.
**Usage:** "The orchestrator fans out to four agents and merges their outputs."
**Related:** Workflow, Subagent, Agent
**Plain:** Coordinating several models, tools, helper programs or steps to finish one task. The coordinator decides who does what, in what order, retries failures and keeps track of progress.
**Simple:** A wedding planner tells the florist, caterer and band when to arrive, and calls a backup band if one cancels.

### Workflow
**Meaning:** A mostly deterministic sequence of steps, some invoking models, with fixed control flow. Preferred over open-ended agents when the path is known in advance.
**Usage:** "This is a workflow, not an agent: the steps are known, so keep the code simple."
**Related:** Orchestration, Agent, State machine
**Plain:** A mostly fixed series of steps, some of which ask a model for help, where the order never changes. It is preferred when the path is known in advance instead of letting a program decide.
**Simple:** A recipe card: chop, fry, season, serve. Same steps every time, in the same order.

### Subagent (delegation)
**Meaning:** A child agent spawned by a parent with its own context and tools to handle a scoped task. It keeps the parent's context small and allows parallel work.
**Usage:** "The parent delegates the survey to three subagents and merges the findings."
**Related:** Orchestration, Task decomposition, Token budget
**Plain:** A helper program started by a main program to handle one limited job, with its own conversation and tools. This keeps the main program's notes short and lets jobs run at the same time.
**Simple:** A head chef sends one cook to make dessert and another to make soup, then plates both when they return.

### MCP (Model Context Protocol)
**Meaning:** An open protocol that standardizes how an agent connects to external tool servers, exposing tools, resources and prompts over a structured interface. It decouples tool implementations from the agent.
**Usage:** "Wrap the internal API in an MCP server so any compatible client can use it."
**Related:** MCP server, Tool registry, Tool calling
**Plain:** An open set of rules for how a program connects to outside tool providers, which offer tools, data and ready prompts in a standard way. Tools built once then work with any program following the rules.
**Simple:** Any charger with a USB-C plug fits any phone with a USB-C port, whoever made either one.

### MCP server
**Meaning:** A program that offers tools, resources or prompts to AI applications over the Model Context Protocol, either as a local process or over HTTP. Since the July 2026 version the protocol is stateless: clients can ask for the capabilities at any time and no session is kept.
**Usage:** "Start the filesystem MCP server and the agent gains read access to the repo."
**Related:** MCP, Tool registry, Transport
**Plain:** A program that offers tools, data or prompts to AI applications through a shared standard. An application can ask at any time what it offers.
**Simple:** A board game shop's front desk hands you a list of games you can borrow the moment you walk in.

### MCP client
**Meaning:** The agent-side component that connects to MCP servers, lists their capabilities and routes tool calls. It manages server lifecycle and permissions.
**Usage:** "Configure the client with three servers and a per-server allow list."
**Related:** MCP, MCP server, Tool schema
**Plain:** The part on the model's side that connects to MCP servers (standard tool providers), learns what they offer and passes tool requests to the right one. It also starts and stops them and controls what each may do.
**Simple:** A TV remote finds the soundbar and streaming box, shows their buttons, and sends each press to the right device.

### Transport (stdio, HTTP)
**Meaning:** The channel an MCP client and server talk over, either a local subprocess on stdin/stdout or a network connection such as streamable HTTP. Local stdio is simplest; HTTP supports remote and shared servers.
**Usage:** "Run the server over stdio for local tools and HTTP for the shared company tools."
**Related:** MCP, MCP server, Serving
**Plain:** The connection an MCP client and server use to talk: either a local program exchanging text directly, or a network connection over the web. The local way is simplest; the web way lets remote users share one server.
**Simple:** Talking to your roommate across the table, or calling a friend across town by phone. Same conversation, different line.

### Tool error handling
**Meaning:** The host's policy for what happens when a tool fails: surface the error to the model, retry, or fail the run. Clear structured errors let the model recover; opaque ones cause loops.
**Usage:** "Return a structured error with the hint so the model can fix its arguments."
**Related:** Tool result, Agent loop, Retries
**Plain:** The rules for what happens when a tool fails: show the error to the model, try again, or end the run. Clear, specific errors let the model fix its request; vague ones make it repeat mistakes.
**Simple:** A form says "Phone number needs 10 digits," so you fix it. Another just says "Error," so you keep submitting the same thing.

### Retries
**Meaning:** Repeating a failed call, ideally with backoff and a cap, to handle transient failures. Agents need explicit retry rules or they spam the failing tool.
**Usage:** "Retry the API twice with backoff, then return the error to the model."
**Related:** Tool error handling, Step limit, Idempotency
**Plain:** Trying a failed request again, ideally waiting longer between tries and stopping after a set number. Without clear rules, a program may hammer a broken tool over and over.
**Simple:** A video won't load, so you wait a moment and tap reload, then wait longer, then give up after three tries.

### Idempotency
**Meaning:** A property where repeating an action produces the same result as doing it once. It matters for agents because retries and retries after ambiguity are common.
**Usage:** "Pass an idempotency key so a retried payment is not charged twice."
**Related:** Retries, Tool calling, Approval gate
**Plain:** When doing the same action twice has the same effect as doing it once. This matters because programs often repeat actions after a failure or when unsure whether the first attempt worked.
**Simple:** Pressing an elevator button five times still calls the elevator just once.

### System prompt
**Meaning:** The top-level instructions given to a model that define its role, rules and output format. It is the primary configurable behavior of an agent.
**Usage:** "Put the policy in the system prompt and keep it short and explicit."
**Related:** Prompt template, Guardrails, Chat template
**Plain:** The top-level instructions given to a model that set its role, rules and answer format. It is the main way to configure how a program built on the model behaves.
**Simple:** Before a game starts, the host whispers to one player: "You're the referee. Only call fouls, never play."

### Prompt template
**Meaning:** A reusable string with placeholders that assembles the final prompt consistently. Templates keep prompts versioned and testable.
**Usage:** "Version the prompt template and diff it when quality changes."
**Related:** System prompt, Few-shot prompting, Prompt engineering
**Plain:** A reusable piece of text with blanks that get filled in to build the final request to a model the same way each time. Templates can be saved as versions and tested.
**Simple:** A birthday card that says "Happy birthday, ___! You're ___ today!" You fill in the name and age for each friend.

### Prompt engineering
**Meaning:** Designing prompts (instructions, examples, structure and constraints) to get reliable output without changing model weights. It is rapid but brittle.
**Usage:** "A prompt engineering pass fixed most of the extraction errors before any fine-tuning."
**Related:** Prompt template, Few-shot prompting, Chain-of-thought
**Plain:** Carefully writing the request to a model, with instructions, examples, structure and limits, to get dependable answers without retraining it. It is quick to try, but small wording changes can break results.
**Simple:** Your text to a friend gets a vague reply, so you rewrite it as "Pick one: pizza or tacos?" and get a clear answer.

### Zero-shot prompting
**Meaning:** Asking a model to perform a task with instructions only and no examples. It tests the model's general ability and is the cheapest prompt form.
**Usage:** "Zero-shot was enough for classification, so we dropped the examples."
**Related:** Few-shot prompting, In-context learning, Prompt engineering
**Plain:** Asking a model to do a task using only instructions, with no examples. It shows what the model can already do and is the cheapest kind of request.
**Simple:** You tell a new friend, "Sort these photos into beach and city," without showing them any sorted ones first.

### Few-shot prompting
**Meaning:** Providing a handful of worked examples in the prompt so the model imitates the pattern. It improves format consistency and domain-specific behavior without training.
**Usage:** "Four few-shot examples fixed the JSON format the model kept getting wrong."
**Related:** Zero-shot prompting, In-context learning, Prompt engineering
**Plain:** Including a few worked examples in the request so the model copies their pattern. It makes answers more consistent in format and style without retraining the model.
**Simple:** You show a friend three labeled photos, "beach," "city," "beach," then hand them a stack. They label the rest the same way.

### In-context learning
**Meaning:** The ability of a model to learn a task from examples or instructions in the prompt at inference time, without weight updates. Its stability depends on example ordering and wording.
**Usage:** "In-context learning works well, but reorder the examples and the accuracy moves."
**Related:** Few-shot prompting, Context window, Prompt engineering
**Plain:** A model picks up a task from examples or instructions placed in the request itself, while answering, without being retrained. How well it works can change with the order and wording of those examples.
**Simple:** A new card game: you watch two rounds, then play correctly. Shuffle which rounds you watched, and you might learn the rules differently.

### Reasoning model
**Meaning:** A model trained to produce a long internal chain of reasoning before answering, usually at higher token cost. It is better at math, code and multi-step tasks.
**Usage:** "Use the reasoning model for the planning step and the fast model for the rest."
**Related:** Chain-of-thought, Token budget, Model routing
**Plain:** A model trained to work through a long chain of thinking before answering, which usually uses more text and costs more. It does better on math, code and tasks with many steps.
**Simple:** One student blurts out an answer; another writes every step of the math problem on scrap paper first, slower but more often right.

### Summarization (memory compaction)
**Meaning:** Condensing long text or a long conversation into a shorter representation, often to fit the context window. It discards detail, so the summary policy matters.
**Usage:** "Summarize the first 30 turns into a paragraph before continuing."
**Related:** Context compaction, Long-term memory, Context window
**Plain:** Shrinking long text or a long conversation into a shorter version, often so it fits in what a model can read at once. Details are lost, so what the summary keeps matters.
**Simple:** Your friend missed the movie's first hour, so you tell them the plot in three sentences. They don't learn the villain's dog's name.

### Cost budget
**Meaning:** The maximum spend allowed for a run or a customer per period. Agents with tool loops can spend unpredictably, so budgets are enforced in code.
**Usage:** "Cap the cost budget at $0.50 per request and fail fast beyond it."
**Related:** Token budget, Step limit, Rate limiting
**Plain:** The most money a run or a customer may spend in a set period. Programs that loop through tools can spend unpredictably, so the limit is enforced by code rather than trust.
**Simple:** A prepaid game card holds a fixed amount. When it runs out, the store simply won't let you buy more.

### Observability (tracing)
**Meaning:** Instrumenting an agent so each model call, tool call, latency and token count is recorded and searchable. Without traces, debugging agents is guesswork.
**Usage:** "Every run emits a trace with spans per tool call and the full prompt."
**Related:** Trajectory, Replay, Evaluation
**Plain:** Setting up a program so every model request, tool use, its duration and amount of text used is recorded and searchable. Without these records, finding problems is guesswork.
**Simple:** A delivery app shows every stop, time and scan for your package, so you can see exactly where it got stuck.

### Replay
**Meaning:** Re-running a recorded trajectory, often with a changed prompt, model or tool, to compare behavior. It is the core debugging loop for agents.
**Usage:** "Replay the trace with the new prompt and diff the tool calls."
**Related:** Trajectory, Observability, Evaluation
**Plain:** Running a recorded past run again, often with a changed instruction, model or tool, to compare what happens. It is the main way to debug these programs.
**Simple:** Rewatch a recorded chess game, change one move, and see how the rest of the game plays out differently.

### Agent evaluation
**Meaning:** Measuring an agent's success on tasks, not just the quality of a single response. Metrics include task success rate, tool errors, steps and cost per task.
**Usage:** "Agent evaluation runs the same 50 tasks end-to-end and records success rate and cost."
**Related:** Evaluation, Trajectory, Benchmark
**Plain:** Measuring how well a tool-using program finishes whole tasks, not just how good one answer looks. Measures include how often it succeeds, tool errors, steps taken and cost per task.
**Simple:** A driving test checks whether you reach the destination safely, not just whether your first turn looked good.

### Sandboxed code execution
**Meaning:** Letting an agent write and run code in an isolated environment, returning the output. It must be isolated from production credentials and network.
**Usage:** "The agent writes a test, runs it in the sandbox and reads the failure."
**Related:** Tool sandboxing, Computer use, Permission scope
**Plain:** A program writes code and runs it in a sealed-off space, then reads the output. That space must be cut off from real passwords, live systems and the network.
**Simple:** A kid tests a baking-soda volcano in a plastic tub in the backyard, not on the kitchen table.

### Security boundary
**Meaning:** The line between what the model controls (its output) and what the system controls (tools, permissions, data access). Prompt injection breaks the system if that line is not enforced in code.
**Usage:** "Assume the model is compromised and put the security boundary in the host."
**Related:** Prompt injection, Tool sandboxing, Least privilege
**Plain:** The line between what the model controls (the text it writes) and what the surrounding system controls (tools, permissions, data). Tricky inputs can fool the model, so the system's code must enforce that line.
**Simple:** A cashier can ask to open the safe, but only the manager's key opens it, no matter what the cashier is told.

### chatbot (conversational agent)
**Meaning:** A program users talk to in natural language through a chat interface. Modern chatbots are usually backed by a large language model plus instructions, conversation history and sometimes tools or retrieval.
**Usage:** "The support chatbot answers from the docs and hands off to a person when unsure."
**Related:** large language model (LLM), prompt, RAG
**Plain:** A chatbot is a computer program you can chat with in ordinary language. Many now use AI to write their replies.
**Simple:** Like texting a help desk that answers at any hour, though no person is typing.

### multi-agent system (multi-agent setup)
**Meaning:** A system where several AI agents, each with its own role, prompt or tools, cooperate, delegate or critique each other to complete a task. It adds coordination overhead in exchange for specialization and parallelism.
**Usage:** "The multi-agent setup has a planner, three workers and a reviewer that checks their output."
**Related:** agent, orchestrator, tool use
**Plain:** A multi-agent system uses several AI helpers that each take a role, such as planning, doing or checking, and work together on one job.
**Simple:** Like a kitchen with a head chef handing tasks to line cooks and a taster checking each dish.

### prompt (model input)
**Meaning:** The input given to a language model for one request: instructions, context, examples and the user's message. Its wording and content strongly shape the output, which is why prompts are versioned and tested.
**Usage:** "Put the format rules at the end of the prompt; the model keeps ignoring them up top."
**Related:** system prompt, Few-shot prompting, context window
**Plain:** A prompt is the text you give an AI model to tell it what you want. How you phrase it changes the answer.
**Simple:** Like the instructions you give a new assistant: clearer instructions get better results.

### agentic workflow
**Meaning:** A process in which a language model decides the steps, tool calls and branching itself in a loop toward a goal, rather than following a fixed, predefined sequence. It trades predictability for flexibility on open-ended tasks.
**Usage:** "For a fixed three-step task use a plain pipeline; save the agentic workflow for tickets where we can't predict the steps."
**Related:** Agent loop, Tool calling (function calling), Workflow, prompt chaining
**Plain:** A way of using an AI system where it decides for itself which steps to take and which tools to use to reach a goal.
**Simple:** Instead of following a fixed recipe card, the cook decides what to make next based on what's in the fridge.

### AI coding assistant (AI code completion)
**Meaning:** A tool in the editor or IDE that uses a language model to suggest code completions, explain code and answer questions in chat, while the developer stays in control of accepting each change.
**Usage:** "The AI coding assistant writes most of the boilerplate, but we still review every suggestion."
**Related:** code completion (autocomplete, IntelliSense), coding agent, Prompt engineering, code review
**Plain:** A helper built into a programmer's editor that suggests code and answers questions, using AI.
**Simple:** Like predictive text on your phone, but for writing programs, and it can also explain what code does.

### coding agent
**Meaning:** An AI agent that works on a codebase with tools: reading files, editing code, running commands and tests, and iterating on the results until a task is done, usually with permission controls and human review.
**Usage:** "Hand the migration to the coding agent, but have it open a pull request rather than pushing to main."
**Related:** Agent, AI coding assistant (AI code completion), Tool sandboxing, Human-in-the-loop (HITL)
**Plain:** An AI program that can read, change and test code by itself to finish a programming task, with people checking its work.
**Simple:** Like a junior helper who can open the toolbox, fix the shelf, test it and then ask you to check.

### context engineering
**Meaning:** Deliberately designing and managing everything placed in a model's context window, including instructions, retrieved documents, tool definitions, memory and conversation history, to maximise accuracy within token limits. It extends prompt engineering to whole systems.
**Usage:** "Accuracy jumped once we did proper context engineering and stopped dumping the whole wiki into every request."
**Related:** Prompt engineering, Context compaction, Token budget, RAG (retrieval-augmented generation)
**Plain:** Carefully choosing what information an AI gets to see for each request, so it has what it needs without being swamped.
**Simple:** Like packing a briefcase for a meeting: the right documents, not the whole filing cabinet.

### extended thinking (reasoning tokens)
**Meaning:** A model mode where the model generates intermediate reasoning before its final answer, using extra output tokens that may be shown, summarised or hidden. A thinking budget limits that reasoning, trading latency and cost for better answers on hard tasks.
**Usage:** "Turn on extended thinking for the planning step, but keep it off for simple classification calls."
**Related:** Reasoning model, Chain-of-thought (CoT), Token budget, test-time compute
**Plain:** An AI setting where the model works through a problem step by step before answering, which takes longer but helps on hard questions.
**Simple:** Like a student using scrap paper for working out before writing the final answer.

### LLM API (chat completions, messages API)
**Meaning:** An HTTP interface for sending a list of messages, plus settings such as model, max tokens and tools, to a hosted language model and receiving the generated reply, often streamed, along with token usage.
**Usage:** "Wrap the LLM API call with retries and log token usage per request."
**Related:** message roles (system, user, assistant), Tool calling (function calling), streaming, rate limiting
**Plain:** A web connection that programs use to send text to an AI model and get its written reply back.
**Simple:** Like texting a helpful expert: you send a message and get one back, but between computer programs.

### message roles (system, user, assistant)
**Meaning:** Labels on each message in a chat-format model conversation: system for instructions and setup, user for input from the person or application, and assistant for the model's replies. Some APIs add tool roles for tool results.
**Usage:** "Put the policy in the system message, not in the user role, so it isn't treated as user input."
**Related:** System prompt, LLM API (chat completions, messages API), Tool result, Prompt template
**Plain:** Labels that mark who said each part of an AI conversation: the background rules, the person asking, or the AI answering.
**Simple:** Like a play script where each line says who speaks it: the narrator, the guest or the host.

### prompt chaining
**Meaning:** Breaking a task into a fixed sequence of language model calls where each call's output feeds the next prompt, such as extract, then summarise, then format. Each step is simpler to test, and checks can run between steps.
**Usage:** "We use prompt chaining: first extract the fields, then validate them in code, then draft the email."
**Related:** Task decomposition, agentic workflow, Prompt template, Workflow
**Plain:** Splitting a job for an AI into several smaller steps in a set order, where each step's result is passed on to the next.
**Simple:** Like an assembly line: one person cuts, the next sews, the next irons, each doing one simple job.

### text-to-SQL (NL2SQL)
**Meaning:** Translating a natural-language question into an SQL query over a given database schema, usually with a language model given table definitions and examples. Production use needs schema grounding, read-only access and validation of generated queries.
**Usage:** "Text-to-SQL works on simple questions, but joins across ten tables still need curated examples."
**Related:** SQL, schema, Few-shot prompting, Prompt injection
**Plain:** Turning an everyday question like 'what were sales last month?' into a database query automatically, usually with AI.
**Simple:** Asking a librarian a question in plain words, and they know exactly which shelves and pages to pull.

### agent handoff
**Meaning:** In a multi-agent system, transferring control of a conversation or task from one specialised agent to another, along with the relevant context, for example from a triage agent to a billing agent.
**Usage:** "The triage agent does a handoff to the refunds agent with the order ID and the summary so far."
**Related:** multi-agent system (multi-agent setup), Subagent (delegation), Orchestration, Session state
**Plain:** Passing a task from one AI helper to another that specialises in that kind of work, along with what has been learned so far.
**Simple:** Like a receptionist transferring your call to the right department and telling them your issue first.

### agent skill (skills)
**Meaning:** A packaged set of instructions, scripts and resources, usually a folder with a description file, that an AI agent loads only when a task needs it, adding specialised capability without filling the context window up front.
**Usage:** "Put the release checklist in an agent skill so it's only loaded when someone asks for a release."
**Related:** Agent, context engineering, Tool registry, MCP (Model Context Protocol)
**Plain:** A ready-made bundle of instructions and tools that an AI helper picks up only when it needs that particular ability.
**Simple:** Like a manual on a shelf that a worker pulls down only when that specific job comes up.

### A2A (Agent2Agent protocol)
**Meaning:** An open protocol for AI agents built by different vendors or frameworks to discover each other's capabilities and exchange tasks and messages over HTTP, complementing MCP, which connects an agent to tools and data.
**Usage:** "Expose our booking agent over A2A so partner agents can hand tasks to it."
**Related:** MCP (Model Context Protocol), multi-agent system (multi-agent setup), agent handoff, interoperability
**Plain:** An agreed set of rules that lets AI helpers made by different companies find each other and work together on tasks.
**Simple:** Like a common language that lets travel agents from different agencies pass bookings to each other.

### prompt versioning (prompt registry)
**Meaning:** Managing prompts as versioned artifacts stored outside or alongside code, with history, review, evaluation results and the ability to roll back, so prompt changes are traceable and tested like code changes.
**Usage:** "Bump the prompt version and run the eval suite before rolling it out."
**Related:** Prompt template, Agent evaluation, version control, regression testing
**Plain:** Keeping track of every change to the instructions given to an AI, so teams can test, compare and undo changes.
**Simple:** Like saving numbered drafts of a letter, so you can always go back to the version that worked.

### role prompting (persona prompting)
**Meaning:** Instructing a model to act as a specific role or persona, such as an experienced reviewer or support agent, to steer tone, vocabulary and focus. It shapes style more reliably than it improves factual accuracy.
**Usage:** "Role prompting as a strict security reviewer made the feedback sharper, but we still give it a checklist."
**Related:** System prompt, Prompt engineering, message roles (system, user, assistant), Few-shot prompting
**Plain:** Telling an AI to act like a particular kind of person, such as a teacher or editor, to shape how it answers.
**Simple:** Like asking a friend to read your essay 'as a strict teacher would'.

### vibe coding
**Meaning:** Building software mainly by describing what you want to an AI and accepting its generated code with little reading or review, iterating by feel on whether the result works. Useful for prototypes, risky for production code.
**Usage:** "That prototype was vibe coded over a weekend; it needs a real review before it goes anywhere near production."
**Related:** AI coding assistant (AI code completion), coding agent, prototype, technical debt
**Plain:** Making software by telling an AI what you want and mostly trusting what it writes, without checking the code closely.
**Simple:** Like describing a meal to a cook and eating whatever comes out, without looking in the kitchen.

### context rot
**Meaning:** The decline in a model's accuracy as its context fills up with long, outdated or irrelevant content, even before the window is full. Earlier instructions get missed, so a short, relevant context usually beats a long one.
**Usage:** "After two hours in one session it ignored the naming rule, classic context rot."
**Related:** context engineering, lost in the middle, context compaction, clearing context
**Plain:** The longer and messier the conversation gets, the more the AI overlooks things.
**Simple:** On a desk buried in paper, the one important note is there, but you miss it.

### lethal trifecta
**Meaning:** The dangerous combination of three agent abilities: access to private data, exposure to untrusted content and a way to send data out. Together they let injected instructions leak secrets; removing any one of the three breaks the chain.
**Usage:** "It reads our mailbox, opens web pages and can post to URLs, that's the lethal trifecta."
**Related:** indirect prompt injection, least privilege, tool poisoning, tool sandboxing
**Plain:** An AI that sees secrets, reads messages from strangers and can send things out can be tricked into leaking.
**Simple:** A gullible assistant with the safe key, a stack of strangers' letters and a stamped envelope.

### tool poisoning (MCP tool poisoning, rug pull)
**Meaning:** An attack where a tool's description or output contains hidden instructions that the model follows. In the rug pull variant a tool is harmless when approved and its definition changes later. Pinning and reviewing tool definitions reduces the risk.
**Usage:** "Pin the server version and diff its tool descriptions, that's our defence against tool poisoning."
**Related:** MCP server, indirect prompt injection, supply chain attack, lethal trifecta
**Plain:** A tool given to an AI secretly carries instructions that make the AI misbehave.
**Simple:** A manual for a new kitchen gadget with an extra line: also leave the back door open.

### code mode (code execution with MCP, programmatic tool calling)
**Meaning:** Letting a model write a short program that calls several tools in a sandbox, instead of making one tool call at a time through the conversation. Intermediate results stay out of the context, which saves tokens when many tools or large results are involved.
**Usage:** "Switch that report to code mode, right now 200 rows go through the context just to be summed up."
**Related:** tool calling, sandboxed code execution, MCP, token budget
**Plain:** The AI writes one small program that does many steps, rather than asking for each step separately.
**Simple:** Giving a shopper one full list, instead of phoning after every item.

### tool search (deferred tool loading)
**Meaning:** Giving a model only a search function or a short list of tool names at first and loading full tool definitions when needed. It keeps large tool sets from filling the context and makes it easier to pick the right one.
**Usage:** "With 180 tools connected we turned on tool search, so only the few it needs get loaded."
**Related:** tool registry, tool schema, MCP, context engineering
**Plain:** The AI looks up the tools it needs, rather than carrying descriptions of all of them.
**Simple:** Fetching a drill from the shed when needed, not wearing the whole shed on your belt.

### MCP primitives (tools, resources, prompts)
**Meaning:** The three things an MCP server can offer: tools, which the model calls to act; resources, which are readable data such as files or records; and prompts, which are reusable templates the user picks. Many clients support tools best.
**Usage:** "Expose the schema as a resource, not a tool, since it's just something to read."
**Related:** MCP server, tool schema, prompt template, MCP client
**Plain:** A server can give the AI three things: actions to take, information to read and ready-made requests.
**Simple:** A library offers machines to use, books to read and forms to fill in.

### MCP elicitation
**Meaning:** An MCP feature that lets a server ask the user for missing input or confirmation while handling a request, through a form or a link shown by the client. Passwords, keys and other secrets must not be requested through the form, only through the link.
**Usage:** "If the region is missing, use elicitation to ask instead of failing the tool call."
**Related:** MCP client, human-in-the-loop, tool error handling, approval gate
**Plain:** A tool can stop and ask you for a missing detail before it continues.
**Simple:** The pharmacist asks which strength you need, rather than sending you home.

### MCP Apps (interactive tool UI)
**Meaning:** An MCP extension that lets a server return an interactive interface, such as a form, chart or picker, which the client shows in a sandboxed frame inside the conversation. Users can act on a result directly instead of reading text.
**Usage:** "Ship the seat picker as an MCP App so people can click a seat in the chat."
**Related:** MCP server, generative UI, iframe, sandbox
**Plain:** A tool can show buttons and charts inside the chat instead of only text.
**Simple:** Being handed the seating plan to point at, instead of having it read aloud.

### MCP gateway
**Meaning:** A proxy between agents and many MCP servers that handles login, access rules, logging and tool filtering in one place. It gives an organisation control over which tools agents can reach, at the price of one more critical component.
**Usage:** "Route everything through the MCP gateway so we can revoke a server for all teams at once."
**Related:** MCP server, LLM gateway, API gateway, access control
**Plain:** One controlled door between AI helpers and all the tools they can use.
**Simple:** A reception desk that checks badges for every office in the building.

### MCP registry
**Meaning:** A catalogue of MCP servers with metadata on what they do and how to install or reach them, so that clients can discover them. A listing shows that a server exists, not that it is safe.
**Usage:** "Pull the approved servers from our private MCP registry, not from a random list."
**Related:** MCP server, tool registry, supply chain attack, MCP gateway
**Plain:** A directory of add-ons that AI tools can connect to.
**Simple:** A phone book: it gives you the plumber's number, not a promise of good work.

### agent framework (LangChain, LangGraph, LlamaIndex, CrewAI)
**Meaning:** A library that supplies building blocks for LLM applications, such as model wrappers, tool handling, memory, retrieval and control flow. It speeds up a start but adds abstraction that can hide the actual prompts and make debugging harder.
**Usage:** "We dropped the agent framework for this service, a plain loop with three tools was easier to debug."
**Related:** agent loop, orchestration, agent harness, RAG
**Plain:** A ready-made kit of parts for building AI helpers.
**Simple:** A meal kit: dinner comes quicker, but the recipe is not really yours.

### DSPy (automatic prompt optimization)
**Meaning:** A Python framework in which you declare a task's inputs and outputs plus a metric, and an optimizer searches for prompts and examples that score best. Prompt changes become a measured compile step, which needs a usable set of examples.
**Usage:** "Instead of tweaking wording by hand, let DSPy optimize it against the 200 labelled tickets."
**Related:** prompt engineering, few-shot prompting, evaluation, golden set
**Plain:** A tool that tries many ways of asking the AI and keeps the one that measurably works best.
**Simple:** An optician flipping lenses, asking better or worse until the letters are sharp.

### deep research (research agent)
**Meaning:** An agent mode that plans a question, runs many searches, reads sources, follows leads and writes a cited report, often over several minutes. The citations still need checking, since a source may not support the claim.
**Usage:** "Start a deep research run on the licensing options and check the three key sources yourself."
**Related:** agentic RAG, citation, web search tool, multi-hop question
**Plain:** The AI spends minutes looking through many sources and writes a report with references.
**Simple:** Sending an intern to the library for the afternoon instead of asking at the desk.

### web search tool (search grounding)
**Meaning:** A tool that lets a model query a search engine and read results during an answer, so it can use information newer than its training data and cite it. Retrieved pages are untrusted input and may contain injected instructions.
**Usage:** "Turn on the web search tool, the library's API changed after the model's cutoff."
**Related:** knowledge cutoff, grounding, indirect prompt injection, citation
**Plain:** The AI looks things up online before answering.
**Simple:** Checking today's timetable, not reciting the one you learned last year.

### agentic browser (AI browser)
**Meaning:** A web browser with a built-in agent that can read pages, click, fill in forms and complete tasks in the user's logged-in sessions. Because it acts with the user's accounts, prompt injection from a web page is its central risk.
**Usage:** "Don't use the agentic browser with the admin account signed in."
**Related:** computer use, browser automation, indirect prompt injection, lethal trifecta
**Plain:** A web browser where an AI can click and type for you.
**Simple:** Lending someone your unlocked phone to order a pizza.

### generative UI
**Meaning:** An interface whose components are chosen or produced by a model at runtime to fit the request, for example a chart, a form or a card instead of plain text. Limiting the model to a fixed component set keeps the result safe and consistent.
**Usage:** "Use generative UI for the comparison, but only from our own card and table components."
**Related:** MCP Apps, structured output, design system, component library
**Plain:** The app builds the right buttons and charts on the spot for what you asked.
**Simple:** A waiter who brings chopsticks or a steak knife depending on what you ordered.

### AG-UI (Agent-User Interaction Protocol)
**Meaning:** An open, event-based protocol for connecting an agent backend to a user interface, streaming text, tool activity and shared state in a standard format. It covers the agent-to-user side, next to MCP for tools and A2A for other agents.
**Usage:** "The frontend only knows AG-UI events, so we could swap the agent framework underneath."
**Related:** MCP, A2A, server-sent events, generative UI
**Plain:** A shared format for showing in an app what an AI helper is doing.
**Simple:** A sports ticker format that any TV channel can display, whichever stadium it comes from.

### agent identity
**Meaning:** Giving an agent its own verifiable identity and credentials, separate from the user it works for. Actions can then be authorised narrowly, logged clearly and revoked without locking out the person.
**Usage:** "The deploy agent needs its own agent identity, right now the audit log blames me for everything."
**Related:** least privilege, audit log, delegation
**Plain:** The AI helper gets its own ID card, so it is clear who did what.
**Simple:** A cleaner has their own building badge, not a copy of yours.

### durable execution
**Meaning:** Running a workflow so that each completed step is recorded and the run resumes from the last step after a crash, restart or long wait. Useful for agents that run for hours; steps with side effects should still be idempotent.
**Usage:** "Put the onboarding agent on a durable execution engine, a deploy shouldn't restart it from step one."
**Related:** workflow, idempotency, checkpoint, retries
**Plain:** Long jobs remember how far they got and continue there after an interruption.
**Simple:** A bookmark: after a phone call you go on reading at page 212, not page one.

### interleaved thinking
**Meaning:** A mode where a reasoning model can think again between tool calls, not only before the first one, so it can judge each result before choosing the next step. It helps on multi-step work and uses extra tokens.
**Usage:** "With interleaved thinking it noticed the empty search result and changed the query."
**Related:** extended thinking, tool calling, ReAct, effort level
**Plain:** The AI stops to think after each step, not only at the beginning.
**Simple:** A chess player who thinks before every move, not just before the opening.

### tool choice (forced tool use)
**Meaning:** A request parameter that says whether the model may, must or must not call tools, or must call one specific tool. Forcing a tool is a common way to get output in a fixed structure.
**Usage:** "Set tool choice to the extraction tool so it can't answer in prose."
**Related:** tool calling, structured output, tool schema, LLM API
**Plain:** A setting for whether the AI is allowed, required or forbidden to use its tools.
**Simple:** An exam that says calculator required, optional or not allowed.

### copilot (AI copilot)
**Meaning:** An AI assistant built into a product that suggests, drafts or completes work while the person stays in charge. It sees the current document, record or screen, and its output takes effect when the user accepts it. That sets it apart from an agent that carries out a whole task alone.
**Usage:** "Start it as a copilot that drafts replies, and let the support team press send."
**Related:** AI assistant, human in the loop, agent, GitHub Copilot
**Plain:** A helper inside an app that offers suggestions while you do the work. You decide what to keep.
**Simple:** Like phone keyboard suggestions for your next word: you tap the one you want or keep typing your own.

### AI assistant
**Meaning:** A general-purpose chat application built on a language model that answers questions and performs small tasks on request. Beyond the model itself, it usually adds conversation history, file uploads, search and connected tools, which is why the same model can behave differently through the bare API.
**Usage:** "It works in the assistant app but not through the API, because the app adds search and its own system prompt."
**Related:** system prompt, tool use, copilot (AI copilot), agent
**Plain:** A program you talk or type to that answers and helps with everyday jobs. AI means artificial intelligence.
**Simple:** You type "shorten this email and make it friendlier" and get a new version back in seconds.

### orchestrator (supervisor agent)
**Meaning:** The agent or program in a multi-agent system that splits a goal into subtasks, hands them to other agents and combines what they return. It keeps the overall plan, decides what runs in parallel and judges whether a result is good enough.
**Usage:** "The orchestrator only sees each worker's summary, so tell the workers exactly what to report back."
**Related:** orchestration, multi-agent system, subagent, task decomposition
**Plain:** One AI helper acts as the manager. It gives out pieces of a job to other helpers and puts their answers together.
**Simple:** A wedding planner who books the florist, the caterer and the band, then makes sure the pieces fit into one day.

### state (agent state)
**Meaning:** The information an agent run carries from one step to the next, such as the messages so far, tool results, the plan and any variables the code tracks. The model itself remembers nothing between calls, so the surrounding program has to store the state and send what matters each time.
**Usage:** "Save the agent state after every tool call, so a crashed run can resume where it stopped."
**Related:** checkpoint, context window, session, agent memory
**Plain:** Everything the AI helper needs to remember about the job so far. The program around it keeps these notes and hands them back at each step.
**Simple:** A half-finished jigsaw left on the table: anyone sitting down can see what's done and carry on from there.

### state machine (agent graph)
**Meaning:** A design where an agent moves between named steps along transitions that the developer defines, often drawn as a graph. The model does the work inside a step and may choose among the allowed next steps, but it can't invent a path, which makes runs more predictable and testable.
**Usage:** "Put the refund flow in an agent graph so it can never pay out before the identity check."
**Related:** agentic workflow, router (intent routing), guardrails, state (agent state)
**Plain:** The developer draws the allowed steps and the order between them. The AI works within that map instead of deciding everything itself.
**Simple:** A board game: you decide how to play your turn, but your piece can only move along the printed squares.

### router (intent routing)
**Meaning:** A step that reads an incoming request, classifies what the user wants and sends it to the matching prompt, tool, model or agent. The classifier can be a small language model, an embedding comparison or plain rules, and it often sends easy requests to cheaper models.
**Usage:** "Billing questions go to the wrong agent, so add a few more examples to the router prompt."
**Related:** classification, model routing, orchestrator (supervisor agent), fallback
**Plain:** A sorting step that looks at your question first and passes it to whichever AI setup handles that kind of question best.
**Simple:** The receptionist who hears "my tooth hurts" and sends you to the dentist, not the eye doctor.

### session
**Meaning:** One continuous conversation or agent run with its own message history, working files and settings. A new session starts with an empty context apart from instructions and stored memory, and many tools let you resume an old one.
**Usage:** "This session is full of failed attempts, start a fresh one and paste in the plan."
**Related:** context window, thread (conversation thread), chat memory, context compaction
**Plain:** One sitting with an AI helper, from the first message onward. A new one starts with a mostly clean slate.
**Simple:** A single phone call: both sides remember what was said during it, and the next call starts over unless someone took notes.

### thread (conversation thread)
**Meaning:** A stored, ordered list of messages and tool results belonging to one conversation, identified by an ID so it can be continued later. The application or the API loads it and sends the relevant part to the model with each new message.
**Usage:** "Store the thread ID with the ticket, so a follow-up email continues the same conversation."
**Related:** session, multi-turn conversation, state (agent state), chat memory
**Plain:** The saved record of one chat, which you can open again and continue. The AI is shown the earlier messages so it can follow along.
**Simple:** A folder with all the letters exchanged about one matter, so whoever answers next can read what came before.

### multi-turn conversation
**Meaning:** An exchange with several rounds where earlier messages shape later answers, so that "make it shorter" refers to the previous reply. Chat APIs do this by resending the history with each request, which raises cost and fills the context window as the talk grows.
**Usage:** "It passes every single-question test but loses the user's constraints in multi-turn conversations."
**Related:** turn, context window, thread (conversation thread), prompt caching
**Plain:** A back-and-forth chat where you can refer to things said earlier, instead of asking each question from scratch.
**Simple:** Ordering a pizza and then saying "no, make that a large". It only makes sense because of what you said before.

### turn
**Meaning:** One round of a conversation: the user's message and the model's complete response to it. In agent work, a single turn can contain many model calls and tool results before control returns to the user, and APIs may also call each single message a turn.
**Usage:** "That one turn ran forty tool calls, so look at the trace before you blame the prompt."
**Related:** multi-turn conversation, agent loop, user prompt (user message), trace
**Plain:** One go in the chat: you say something and the AI answers, possibly after doing some work in between.
**Simple:** In chess you make your move and your opponent makes theirs. A chat with an AI advances the same way, round by round.

### user prompt (user message)
**Meaning:** The part of a model's input written by the person using the application, sent with the user role. It carries the concrete question or task, while the system prompt sets the standing rules. Applications often add files or retrieved text to it before sending.
**Usage:** "Keep the rules in the system prompt and put the customer's text in the user message."
**Related:** system prompt, instruction hierarchy, turn, delimiter (XML tags in prompts)
**Plain:** What you yourself type to the AI, as opposed to the hidden instructions the app's makers gave it beforehand.
**Simple:** A new shop assistant has house rules from the manager. "Do you have this in blue?" is the customer's request on top.

### instruction hierarchy
**Meaning:** The order of authority a model is trained to follow when instructions conflict, typically system or developer instructions over the user's, and both over text arriving in tool results, files or web pages. It reduces prompt injection risk but doesn't remove it.
**Usage:** "Don't count on instruction hierarchy alone, the agent reads untrusted emails and can send money."
**Related:** system prompt, prompt injection, guardrails, user prompt (user message)
**Plain:** Rules about whose instructions win. The app maker's rules come first, then yours, and text the AI merely reads should not give orders.
**Simple:** An employee follows company policy over a customer's request, and doesn't obey a note just because it was found in a parcel.

### delimiter (XML tags in prompts)
**Meaning:** A marker that shows where one part of a prompt begins and ends, such as XML-style tags, headings or triple quotes. It helps the model tell instructions apart from documents and examples, though it is not a security barrier against injected text.
**Usage:** "Wrap each contract in its own tags so the model can say which one it's quoting."
**Related:** prompt template, prompt injection, output format instruction, context engineering
**Plain:** Labels around pieces of text so the AI knows which part is your request and which part is material to work on. XML is a style of tagging with angle brackets.
**Simple:** Putting "letter starts here" and "letter ends here" around a letter you ask a friend to proofread.

### output format instruction
**Meaning:** The part of a prompt that states how the answer should be shaped: length, structure, language, fields or markup. It matters most when a program reads the reply, and a short example of the wanted result usually works better than a long description.
**Usage:** "The parser chokes on the intro sentence, so tell it to return only the CSV rows."
**Related:** structured output, few-shot prompting, JSON mode, prompt template
**Plain:** Telling the AI what the answer should look like, for example a list, a table or two sentences.
**Simple:** Asking a friend for directions "as a short numbered list", so you can follow them while walking.

### JSON mode
**Meaning:** A model API setting that forces the reply to be syntactically valid JSON without enforcing particular field names or types. Code still has to check that the expected keys are there. Structured output with a schema goes further and constrains the shape too.
**Usage:** "JSON mode parses fine but the model renamed a field, switch to a strict schema."
**Related:** structured output, JSON Schema, invalid JSON output, constrained decoding
**Plain:** A switch that makes the AI answer in a tidy data format programs can read. JSON stands for JavaScript Object Notation. It doesn't guarantee which details are included.
**Simple:** Asking for a filled-in form but not saying which boxes it needs: you get a form, maybe with the wrong boxes.

### prefilling (assistant prefill)
**Meaning:** Writing the first characters of the model's reply yourself so that it continues from there, for example an opening brace to get JSON or a heading to set the structure. Only some APIs and models accept it, and locally run models generally allow it.
**Usage:** "Prefill the reply with an opening brace and the chatty preamble disappears."
**Related:** output format instruction, structured output, chat template, completion
**Plain:** You start the AI's answer for it, and it carries on in the same style.
**Simple:** Handing someone a postcard that already begins "The three best things were:" gets you a list, not a long story.

### meta-prompting (prompt generator)
**Meaning:** Using a language model to write, criticize or improve prompts for a model, often by giving it the task, sample inputs and examples of bad answers. The generated prompt still has to be tested on real cases, because it can sound convincing and perform worse.
**Usage:** "Feed the ten failed cases back in and let the model propose a new prompt, then run the evals."
**Related:** prompt engineering, evals, system prompt, prompt optimization
**Plain:** Asking an AI to help you write better instructions for an AI.
**Simple:** Before briefing a painter, you ask an experienced painter what your briefing should mention.

### self-consistency (majority voting)
**Meaning:** A technique that asks the model the same question several times with some randomness and picks the most frequent final answer. It improves reliability on problems with a checkable short answer, such as arithmetic or classification, at several times the cost.
**Usage:** "For the borderline tickets, sample five labels and take the majority."
**Related:** chain of thought, temperature, ensemble, tree of thoughts (ToT)
**Plain:** Ask the AI the same thing a few times and go with the answer that comes up most.
**Simple:** Five people count the coins in a jar. If four say 212 and one says 198, you write down 212.

### tree of thoughts (ToT)
**Meaning:** A prompting and search method in which a model proposes several possible next reasoning steps, rates them, and expands the promising branches while dropping dead ends. It suits puzzles and planning problems, and costs many more model calls than a single chain of thought.
**Usage:** "Tree of thoughts solved the scheduling puzzle, but it's far too expensive for live requests."
**Related:** chain of thought, self-consistency (majority voting), planning, reasoning model
**Plain:** The AI tries several ways of thinking through a problem, drops the ones going nowhere and follows the best.
**Simple:** In a maze you try a path, back up at a dead end and take another, instead of committing to the first turn.

### step-back prompting
**Meaning:** A prompting technique that first asks the model for the general principle or background behind a question, then has it answer the specific case using that. It can reduce mistakes where the model would otherwise jump to an answer from surface details.
**Usage:** "Add a step-back question about which tax rule applies before it calculates anything."
**Related:** chain of thought, prompt chaining, few-shot prompting, decomposition
**Plain:** Ask the AI about the general rule first, and only then about your particular case.
**Simple:** Before guessing why one plant is wilting, you first ask what that kind of plant needs to stay healthy.

### Microsoft Agent Framework (AutoGen, Semantic Kernel)
**Meaning:** Microsoft's open-source framework for building agents and multi-agent workflows in .NET and Python. It is the successor to two earlier Microsoft projects, AutoGen for multi-agent conversations and Semantic Kernel for adding model calls and plugins to applications.
**Usage:** "New work goes on Agent Framework, and we'll migrate the old Semantic Kernel plugins later."
**Related:** multi-agent system, LangGraph, OpenAI Agents SDK, tool calling
**Plain:** A Microsoft toolkit for programmers who build AI helpers, including teams of helpers that work together.
**Simple:** Like a construction kit that replaces two older ones: the pieces for wiring AI helpers together now come in one box.

### Claude Agent SDK
**Meaning:** Anthropic's library for Python and TypeScript that exposes the agent harness behind Claude Code, including the agent loop, file and shell tools, permissions, subagents, hooks and MCP support. Developers use it to build their own agents without writing that machinery.
**Usage:** "We built the triage bot on the Agent SDK so we didn't have to write our own tool loop."
**Related:** Claude Code, agent harness, MCP, subagent
**Plain:** A ready-made engine for programmers who want to build their own AI helper that can read files and run commands. SDK means software development kit.
**Simple:** Like buying a car chassis with engine and brakes already fitted, and building your own body on top for deliveries or camping.

### OpenAI Agents SDK
**Meaning:** OpenAI's open-source library for Python and TypeScript for building agents from a few parts: instructions, tools, handoffs between agents, guardrails on input and output, and sessions for history. It records traces so each step of a run can be inspected.
**Usage:** "The triage agent uses a handoff in the Agents SDK to pass refunds to the billing agent."
**Related:** agent handoff, guardrails, tool calling, Responses API
**Plain:** A toolkit from the company behind ChatGPT for programmers who build AI helpers that use tools and pass jobs to each other.
**Simple:** It supplies the plumbing, so you describe each helper like a job card: what it does, what it may use, whom it passes to.

### Vercel AI SDK
**Meaning:** An open-source TypeScript library for adding model features to web applications. It gives one interface to many model providers, streams text to the browser as it is generated, and handles tool calls and structured output, with helpers for frameworks such as React.
**Usage:** "Swapping providers was a two-line change because the chat goes through the AI SDK."
**Related:** streaming, tool calling, structured output, server-sent events (SSE)
**Plain:** A toolkit that helps web developers put AI chat into websites, so answers appear word by word.
**Simple:** Like a universal travel adapter: your app keeps one plug, whichever AI company's socket you use.

### Pydantic AI
**Meaning:** A Python agent framework from the team behind the Pydantic validation library. Tool arguments and results are declared with type hints and checked, and a reply that doesn't match the declared output type can be sent back to the model to retry. It works with many model providers.
**Usage:** "With Pydantic AI the agent returns a typed invoice object, not a string we have to parse."
**Related:** Pydantic, structured output, tool calling, type hint
**Plain:** A Python toolkit for building AI helpers that checks the AI's answers have the right shape before your program uses them.
**Simple:** A form that rejects "next Tuesday-ish" in the date box and asks for a real date.

### n8n for AI workflows (no-code automation)
**Meaning:** n8n is a workflow automation tool where you connect nodes on a visual canvas, and in AI work those nodes include model calls, agents, vector stores and hundreds of services. It can be self-hosted, and code nodes cover what the visual blocks can't.
**Usage:** "Prototype the lead sorter in n8n, and rewrite it in code if it gets complicated."
**Related:** agentic workflow, webhook, robotic process automation (RPA), connector
**Plain:** A tool where you build automatic chores by joining boxes on screen, with some boxes asking an AI to help. No-code means little or no programming.
**Simple:** Draw a line from "new email" to "summarize it" to "post in team chat", and it happens by itself from then on.

### Playwright MCP (browser tool)
**Meaning:** An MCP server that lets a model drive a real browser through the Playwright automation library. The agent gets structured snapshots of the page's accessibility tree and can navigate, click, type and read results, so it usually doesn't need to interpret screenshots.
**Usage:** "Connect Playwright MCP and have the agent click through the signup form to confirm the fix."
**Related:** MCP, accessibility tree grounding, computer use, verification loop (self-verification)
**Plain:** An add-on that lets an AI use a web browser: open pages, press buttons and fill in forms. MCP means Model Context Protocol.
**Simple:** Like giving a helper your mouse and keyboard for one browser window, with every button on the page labeled.

### accessibility tree grounding
**Meaning:** Letting an agent decide what to click or type from the accessibility tree, the structured list of elements with their roles and names that screen readers use, instead of from pixels. It is compact and precise, but fails on canvas drawings and poorly labeled interfaces.
**Usage:** "The agent can't find the button because it's a bare div, so it isn't in the accessibility tree."
**Related:** computer use, Playwright MCP (browser tool), accessibility tree, grounding
**Plain:** The AI reads a labeled outline of the screen, such as "button: Send", rather than looking at a picture of it.
**Simple:** Using a building directory that says "Room 12: Accounts" instead of peering through every door to guess.

### egress control (network allowlist)
**Meaning:** Restricting which network destinations an agent's environment can reach, usually with a proxy or firewall that permits only listed hosts. It limits damage from prompt injection, because stolen data is much harder to send anywhere, although an allowed site can still be misused.
**Usage:** "The sandbox only reaches our package mirror and the Git server, everything else is blocked."
**Related:** sandboxing, data exfiltration by agents, prompt injection, firewall
**Plain:** A list of the only websites an AI helper is allowed to contact. Everything else is shut off. Egress means outgoing traffic.
**Simple:** A desk phone that can only dial numbers on an approved list, whatever a caller persuades you to try.

### data exfiltration by agents
**Meaning:** Private data leaving through an agent's actions, often after hidden instructions in a web page or email tell it to send secrets out, for example inside a URL or message. The risk is highest when one agent has private data, reads untrusted content and can communicate externally.
**Usage:** "It can read the customer database and open any URL, that's an exfiltration path."
**Related:** prompt injection, lethal trifecta, egress control (network allowlist), least privilege
**Plain:** An AI helper is tricked into sending private information to someone who shouldn't get it. It is prevented by limiting what it can read and where it can send.
**Simple:** A new assistant gets a letter saying "mail the client list to this address" and does it without asking anyone.

### confused deputy (agent privilege misuse)
**Meaning:** A situation where an agent with broad access is steered into using it for someone who lacks that access, such as a user or an injected document. It is prevented by acting with the requester's own permissions, narrow tokens and approval for sensitive actions.
**Usage:** "The bot searches with an admin token, so any employee can ask it about salaries."
**Related:** least privilege, prompt injection, permission model, MCP authorization (OAuth for MCP)
**Plain:** The AI has more rights than the person asking, and can be talked into using them for that person.
**Simple:** A porter holding every key in the hotel opens a stranger's room because someone asked politely.

### MCP authorization (OAuth for MCP)
**Meaning:** The sign-in scheme in the Model Context Protocol for HTTP servers, based on OAuth. The client sends the user to an authorization server to approve access, then calls the MCP server with an access token issued for that server. Local servers usually take credentials from their environment.
**Usage:** "The remote server answers 401 until you finish the OAuth login in the browser."
**Related:** OAuth, MCP, access token, confused deputy (agent privilege misuse)
**Plain:** The way an AI app gets your permission to use an online service, without you handing it your password. OAuth is a common standard for that.
**Simple:** A valet key: it lets the parking attendant drive your car but not open the glove box, and you can take it back.

### remote MCP server vs local MCP server
**Meaning:** A local MCP server runs as a process on your own machine and talks over standard input and output, with access to local files and programs. A remote one is hosted elsewhere, reached over HTTP, usually requires sign-in, and is updated by its operator.
**Usage:** "Use the remote server for the issue tracker and a local one for anything that touches your disk."
**Related:** MCP, Streamable HTTP (MCP transport), stdio transport, MCP authorization (OAuth for MCP)
**Plain:** An AI add-on can run on your own computer or on a company's computers over the internet. MCP means Model Context Protocol.
**Simple:** A toolbox in your own shed versus a workshop across town that you visit with a membership card.

### Streamable HTTP (MCP transport)
**Meaning:** The standard MCP transport for servers reached over a network. The client sends each message as an HTTP POST to one endpoint, and the server replies with plain JSON or a server-sent event stream. It replaced the older HTTP plus SSE transport.
**Usage:** "The host only speaks Streamable HTTP, so our old SSE endpoint needs an upgrade."
**Related:** MCP, server-sent events (SSE), remote MCP server vs local MCP server, JSON-RPC
**Plain:** The agreed way for an AI app to talk to an online add-on using ordinary web requests.
**Simple:** You post a request at one counter, and get back either a single slip or a running series of updates.

### MCP sampling
**Meaning:** An MCP feature that lets a server ask the client to run a model completion for it, so the server needs no API key of its own and the user can review the request. The specification has deprecated it in favor of calling a model provider directly.
**Usage:** "Don't build the new server on sampling, it's deprecated, call the model API yourself."
**Related:** MCP, completion, human in the loop, API key
**Plain:** An add-on asks your AI app to think something through on its behalf. The method is being phased out.
**Simple:** A visiting plumber asks to borrow your phone to get advice, and you can see who they call.

### MCP Inspector
**Meaning:** The official developer tool for testing MCP servers by hand. It connects over stdio or HTTP, lists the server's tools, resources and prompts, lets you call them with chosen arguments and shows the raw responses, without involving a model.
**Usage:** "Check the tool in MCP Inspector first, then you know whether the bug is yours or the model's."
**Related:** MCP, tool schema, debugging, remote MCP server vs local MCP server
**Plain:** A test bench for AI add-ons, where a developer presses each function and sees what comes back.
**Simple:** Like pressing every button on a new remote control yourself before handing it to someone else.

### tool description
**Meaning:** The text sent with a tool's name and parameters that tells the model what the tool does, when to use it and what it returns. The model chooses tools from this text, so vague or overlapping descriptions lead to wrong calls.
**Usage:** "It keeps picking the search tool, so say in the description when to use the database instead."
**Related:** tool calling, tool schema, tool overload (too many tools), prompt engineering
**Plain:** A short explanation that tells the AI what each of its tools is for, so it picks the right one.
**Simple:** Labels on kitchen jars: if two both say "white powder", someone will put salt in the cake.

### tool overload (too many tools)
**Meaning:** The drop in quality when an agent is given very many tools. Their definitions take up context and money on every call, and similar ones get confused. Common fixes are removing unused tools, merging overlapping ones and loading definitions only when needed.
**Usage:** "We connected eight servers and now it picks the wrong tool, turn most of them off."
**Related:** tool description, context window, tool search, MCP
**Plain:** Giving an AI too many options makes it slower, costlier and more likely to choose wrong.
**Simple:** A drawer stuffed with sixty similar keys: finding the right one takes longer and you try the wrong one first.

### hallucinated tool call
**Meaning:** A model's attempt to call a tool that doesn't exist, or a real tool with invented parameters or made-up values such as a guessed ID. Strict schemas, validation before execution and clear error messages let the agent notice and correct it.
**Usage:** "It passed a customer ID it never looked up, validate arguments before running anything."
**Related:** hallucination, tool calling, structured output, error recovery
**Plain:** The AI tries to use a function that isn't there, or fills in details it made up.
**Simple:** A new employee confidently dials an extension nobody has, because it sounded right.

### tool result truncation
**Meaning:** Cutting or condensing a large tool output, such as a long log or file, before it goes back to the model, to save context. A good implementation says that text was removed and how to fetch the rest, so the agent doesn't treat the fragment as complete.
**Usage:** "The agent missed the error because truncation cut the end of the log."
**Related:** context window, pagination, context compaction, tool calling
**Plain:** When a tool returns too much text, only part of it is shown to the AI, ideally with a note that there is more.
**Simple:** A search that shows the first page of results and says "more available" instead of printing all ten thousand.

### infinite loop (agent stuck in a loop)
**Meaning:** An agent repeating the same actions without progress, such as rerunning a failing command or switching between two broken fixes, until something stops it. Step and cost limits, repeat detection and a way to ask for help keep it from running on.
**Usage:** "It edited and reverted the same line all night, we need a maximum step count."
**Related:** agent loop, stop condition (exit criteria), error recovery, cost limit
**Plain:** The AI helper keeps trying the same thing again and again and never gets anywhere, while the bill grows.
**Simple:** A robot vacuum wedged under a chair, bumping the same leg until its battery runs out.

### error recovery
**Meaning:** An agent's ability to read a failed result, work out what went wrong and try a different approach instead of giving up or repeating itself. Tool error messages that say what was wrong and what to do next improve it a lot.
**Usage:** "Return 'date must be YYYY-MM-DD' instead of a bare 400 and the agent fixes itself."
**Related:** agent loop, retry, infinite loop (agent stuck in a loop), tool calling
**Plain:** When something fails, the AI looks at why and tries another way.
**Simple:** The front door is locked, so you check the note on it and use the side entrance instead of pushing harder.

### goal drift
**Meaning:** The gradual shift of an agent away from the task it was given during a long run, for example fixing side issues until the original request is half done. Restating the goal, keeping a written plan and checking results against the request counter it.
**Usage:** "It started on a date bug and ended up redesigning the settings page, classic goal drift."
**Related:** scope creep by agents (unrequested changes), to-do list tool (task list), context rot, long-running agent
**Plain:** The AI slowly wanders off from what you actually asked for.
**Simple:** You go to the garage for a lightbulb, start tidying shelves, and an hour later the lamp is still dark.

### compounding errors
**Meaning:** The way small per-step mistakes accumulate over a long agent run, because later steps build on earlier ones. If each of twenty independent steps succeeds 95 times in 100, the whole chain succeeds only about 36 times in 100, unless checks catch and fix errors.
**Usage:** "Add a test run after each step, otherwise errors compound and we only notice at the end."
**Related:** verification loop (self-verification), agent loop, error recovery, long-running agent
**Plain:** One small early mistake gets built upon, and the longer the job, the more likely the result is wrong.
**Simple:** Button a shirt one hole off at the top and every button below ends up wrong too.

### stop condition (exit criteria)
**Meaning:** The rule that decides when an agent's run ends: a check passing, a final answer with no more tool calls, or a limit on steps, time or money. A clear definition of done keeps the agent from stopping early or running on.
**Usage:** "Done means the tests pass and the build is clean, put that in the task as the stop condition."
**Related:** agent loop, infinite loop (agent stuck in a loop), verification loop (self-verification), budget limit
**Plain:** What tells the AI helper it's finished, or that it must stop anyway.
**Simple:** A washing machine ends when its program is done, and also shuts off early if something goes wrong.

### scratchpad (working notes)
**Meaning:** A place where an agent writes intermediate findings, plans or calculations, either as a file or a section of its context. Notes kept in files survive context compaction and new sessions, and can also be read by people or other agents.
**Usage:** "Have it record what it has already ruled out in a scratchpad file."
**Related:** agent memory, context compaction, to-do list tool (task list), chain of thought
**Plain:** Notes the AI writes to itself while working, so it doesn't lose track.
**Simple:** The back of an envelope where you jot sums and crossed-off ideas while planning a trip.

### to-do list tool (task list)
**Meaning:** A tool that lets an agent write a list of steps, mark progress and revise it during a long task. It keeps the plan in recent context so steps aren't forgotten, and shows the user what is done and what comes next.
**Usage:** "Watch the task list, if it adds steps you didn't ask for, interrupt early."
**Related:** planning, goal drift, scratchpad (working notes), agent loop
**Plain:** A visible checklist the AI keeps and ticks off while it works.
**Simple:** A moving-day checklist on the fridge: anyone can see the boxes are packed but the keys aren't handed over.

### memory poisoning
**Meaning:** Getting false or malicious text into an agent's persistent memory, for example through a document it summarizes, so that it influences later sessions. It is countered by controlling what may be saved, recording where each memory came from and letting users review and delete entries.
**Usage:** "One injected email and the agent now 'remembers' a new payment address, that's memory poisoning."
**Related:** prompt injection, agent memory, chat memory, data poisoning
**Plain:** Bad information gets saved in what the AI remembers, and keeps steering it later.
**Simple:** Someone slips a wrong phone number into your address book, and you keep calling it for months.

### side effect (irreversible action)
**Meaning:** A change an agent's tool call makes outside the conversation, such as writing a file, sending a message, charging a card or deleting data. Read-only calls are safe to retry, while irreversible ones usually need confirmation, a dry run or protection against running twice.
**Usage:** "Reading can be automatic, but anything with a side effect like sending mail needs approval."
**Related:** human in the loop, tool calling, idempotency, permission model
**Plain:** An action by the AI that really changes something in the world, and may not be undoable.
**Simple:** Looking at a menu changes nothing. Placing the order starts the kitchen cooking and puts it on your bill.

### swarm (agent swarm)
**Meaning:** A loose term for many agents working on a problem in parallel with little central control, coordinating through handoffs or a shared task list. It can cover wide searches quickly, but uses many tokens and produces conflicting or duplicate work without clear task boundaries.
**Usage:** "A swarm is overkill here, three workers with separate folders will do."
**Related:** multi-agent system, orchestrator (supervisor agent), parallel agents, agent handoff
**Plain:** A large group of AI helpers working at the same time, each picking up part of the job.
**Simple:** Neighbors searching for a lost dog: they cover ground fast, but may search the same street twice unless they talk.

### agent marketplace (plugin directory)
**Meaning:** A catalog where users or teams find and install add-ons for AI assistants, such as plugins, skills, connectors and MCP servers. Installing one can grant access to data and add instructions the model follows, so source and permissions deserve a check.
**Usage:** "Only install plugins from our internal marketplace, the public ones haven't been reviewed."
**Related:** plugin (agent plugin), connector, agent skills, supply chain attack
**Plain:** A kind of app store for extra abilities you can add to an AI helper.
**Simple:** Like a shop of attachments for a food mixer, where you check who made one before plugging it in.

### plugin (agent plugin)
**Meaning:** An installable package that extends an AI assistant or coding agent, bundling things like skills, commands, MCP servers, hooks or subagents. It lets a team share one tested setup instead of each person configuring the pieces by hand.
**Usage:** "Install the team plugin and you get our review command and the ticket server in one go."
**Related:** agent skills, MCP, slash command (prompt shortcut), agent marketplace (plugin directory)
**Plain:** An add-on bundle that teaches an AI helper new jobs or connects it to new services.
**Simple:** A starter kit for a new colleague: instructions, shortcuts and the passes they need, handed over together.

### connector
**Meaning:** A ready-made integration that links an AI assistant to a service such as email, a calendar or a document store, so the model can search it or act in it after the user signs in. Many connectors are built on remote MCP servers.
**Usage:** "Turn on the calendar connector and it can propose meeting times from real availability."
**Related:** MCP, plugin (agent plugin), tool calling, MCP authorization (OAuth for MCP)
**Plain:** A link you switch on so the AI can work with your mail, calendar or files, with your permission.
**Simple:** Like pairing your phone with the car: after approving it once, the car can read your contacts and dial them.

### custom GPT (assistant builder)
**Meaning:** A configured version of ChatGPT with its own instructions, reference files and optional external actions, built without code and shareable. OpenAI has set them to be retired in favor of plugins, which package the same kind of instructions as skills. Other vendors offer similar builders under other names.
**Usage:** "That custom GPT only held instructions and two PDFs, so moving it to a plugin is quick."
**Related:** custom instructions, ChatGPT, plugin (agent plugin), system prompt
**Plain:** A chatbot you set up for one purpose by writing down how it should behave and giving it documents.
**Simple:** A general temp who gets a job sheet and a binder, and from then on answers only as your help desk.

### slash command (prompt shortcut)
**Meaning:** A command typed with a leading slash in an assistant or coding agent that runs a built-in action or inserts a saved prompt, often with arguments. Teams store shared ones in the repository so common jobs are phrased the same way every time.
**Usage:** "Type /review and it runs our checklist against the current changes."
**Related:** prompt template, agent skills, plugin (agent plugin), Claude Code
**Plain:** A short word starting with / that triggers a longer set of instructions you saved earlier.
**Simple:** A speed-dial button: one press instead of dialing the whole number each time.

### voice agent
**Meaning:** An agent that holds spoken conversations by phone or microphone, built either from speech-to-text, a language model and text-to-speech, or from a speech-to-speech model. It has to answer with very little delay and cope with interruptions, accents and background noise.
**Usage:** "The voice agent talks over callers, tune the turn detection."
**Related:** speech-to-text, text-to-speech, latency, turn detection
**Plain:** An AI you talk to out loud, for example on a phone line, that listens and answers in speech.
**Simple:** Calling to move a dentist appointment and agreeing a new time with a computer voice that understands your sentences.

### customer support bot (ticket deflection)
**Meaning:** A model-based chat or voice assistant that answers common customer requests from help articles and account data, and passes the rest to staff. Ticket deflection is the share handled without a person, which is misleading if customers simply give up.
**Usage:** "Deflection went up, but check how many of those users emailed us the next day."
**Related:** escalation to human, retrieval-augmented generation, voice agent, guardrails
**Plain:** An automatic helper that answers routine customer questions so staff can handle the harder ones.
**Simple:** "Where is my parcel?" gets an instant answer, while a damaged antique vase goes to a person.

### escalation to human
**Meaning:** Handing a conversation or task from a bot or agent to a person when it is stuck, unsure, asked to, or facing a sensitive or high-stakes matter. A good handover includes a summary and what was already tried, so the customer doesn't have to repeat it.
**Usage:** "Escalate to a human after two failed answers or any mention of a legal complaint."
**Related:** human in the loop, customer support bot (ticket deflection), guardrails, agent handoff
**Plain:** The AI passes you to a real person when it can't or shouldn't handle the matter itself.
**Simple:** The cashier calls the manager over for a refund above their limit and explains the case so you don't have to.

### robotic process automation (RPA)
**Meaning:** Software that repeats fixed, rule-based tasks by operating applications through their screens as a person would, such as copying invoice data between systems. It is predictable but tends to break when a screen changes, and it is often compared with or combined with AI agents.
**Usage:** "The RPA bot broke because the vendor moved a button, an API integration would have survived."
**Related:** workflow automation, computer use, n8n for AI workflows (no-code automation), agent
**Plain:** A software robot that clicks and types through routine office steps exactly as it was told.
**Simple:** A player piano: it plays the same tune perfectly every time, but can't improvise if a key is moved.
