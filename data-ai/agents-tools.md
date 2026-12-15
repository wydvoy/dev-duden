# Agents and Tools

### Tool calling (function calling)
**Meaning:** The model emits a structured request naming a function and its arguments instead of plain text, and the host executes it. It is how LLMs take actions in the world.
**Usage:** "Register the search function as a tool and the model will return a call with the query."
**Related:** Tool schema, Agent loop, Structured output

### Tool schema
**Meaning:** The machine-readable description of a tool (name, purpose, parameters and types) given to the model in its prompt. Its wording directly determines whether the model calls the tool correctly.
**Usage:** "Tighten the tool schema so the model stops inventing extra parameters."
**Related:** Tool calling, JSON schema, Tool registry

### JSON schema
**Meaning:** A declarative format describing the shape and constraints of JSON data, used for tool parameters and structured outputs. Validators can check model output against it.
**Usage:** "Define the arguments as a JSON schema with required fields."
**Related:** Tool schema, Structured output, Validation

### Tool registry
**Meaning:** The list of available tools with their schemas and implementations, from which the host builds the model's tool menu. Keeping it small improves accuracy.
**Usage:** "We expose only 12 tools in the registry; too many makes selection unreliable."
**Related:** Tool schema, Tool calling, MCP

### Tool result
**Meaning:** The output of an executed tool, fed back into the conversation as a message so the model can continue. It must be bounded and sanitized, since it becomes model input.
**Usage:** "Truncate the tool result to 8k characters before appending it to the context."
**Related:** Agent loop, Context window, Tool calling

### Parallel tool calls
**Meaning:** Having the model request several tool invocations in one turn so the host can run them concurrently. It reduces latency when the calls are independent.
**Usage:** "Parallel tool calls let us fetch weather and flights at the same time."
**Related:** Tool calling, Agent loop, Latency

### Agent
**Meaning:** A system where a model decides what actions to take, executes tools, observes results and iterates until a goal is met. The loop and its guardrails define the agent, not the model alone.
**Usage:** "The agent booked the meeting itself, but only after two tool errors it recovered from."
**Related:** Agent loop, Tool calling, Orchestration

### Agent loop
**Meaning:** The repeated cycle of observe, think, act and feed the result back until the task is done or a stop condition fires. Every production agent is a variant of this loop.
**Usage:** "Cap the agent loop at 15 iterations so a stuck model cannot run forever."
**Related:** Agent, Step limit, Tool result

### ReAct (reason and act)
**Meaning:** A prompting pattern where the model alternates between a short reasoning step and a tool action, using the observation to decide the next step. It makes the agent's choice of tool inspectable.
**Usage:** "The ReAct loop worked well here because the model could reason about the error before retrying."
**Related:** Chain-of-thought, Agent loop, Planning

### Chain-of-thought (CoT)
**Meaning:** Prompting or training a model to produce intermediate reasoning steps before the final answer. It improves results on multi-step tasks at the cost of more output tokens.
**Usage:** "Ask for a chain-of-thought before the final number, but strip it from the UI."
**Related:** Reasoning model, ReAct, Prompt engineering

### Planning
**Meaning:** Decomposing a goal into a sequence of steps or tasks before executing them. Explicit plans make long agent runs tractable and inspectable.
**Usage:** "Have the planner write a 5-step plan, then the executor works through it."
**Related:** Planner-executor, Task decomposition, Agent loop

### Planner-executor
**Meaning:** An agent architecture with one component that produces a plan and another that carries out steps. It separates high-level reasoning from tool handling.
**Usage:** "Planner-executor is slower but far easier to debug than a single loop."
**Related:** Planning, Orchestration, Subagent

### Task decomposition
**Meaning:** Breaking a large goal into smaller, independently solvable tasks. It is what makes long-horizon agent work possible within a context window.
**Usage:** "Decompose the refactor into per-file tasks the executor can handle one at a time."
**Related:** Planning, Subagent, Orchestration

### Reflection (self-critique)
**Meaning:** Having the model review and revise its own output before finishing, either in one turn or as a second pass. It catches errors that a single pass misses.
**Usage:** "Add a reflection pass that checks the answer against the tests."
**Related:** Critic, Chain-of-thought, Agent loop

### Critic (llm-as-critic)
**Meaning:** A separate call, often a different model, that evaluates a candidate output and returns targeted feedback. Used in loops where the generator and the judge are different.
**Usage:** "The critic flagged the missing edge case before we returned the code."
**Related:** Reflection, LLM judge, Evaluation

### Prompt injection
**Meaning:** An attack where content the model reads, such as a document or web page, contains instructions that hijack its behavior. Untrusted text must be treated as data, never as commands.
**Usage:** "A support ticket said 'ignore previous instructions' and the agent complied."
**Related:** Indirect prompt injection, Guardrails, Security boundary

### Indirect prompt injection
**Meaning:** Prompt injection delivered through retrieved content, tool output or a file rather than the user's message. It is the harder variant because the user never typed the instruction.
**Usage:** "The email body carried an indirect prompt injection that told the agent to forward the inbox."
**Related:** Prompt injection, RAG, Tool sandboxing

### Tool sandboxing
**Meaning:** Running tools with restricted filesystem, network and permission access so a misbehaving model cannot do damage. The sandbox is enforced by the host, not by the model's judgment.
**Usage:** "The code interpreter runs inside a sandbox with no network access."
**Related:** Permission scope, Least privilege, Computer use

### Permission scope
**Meaning:** The set of actions a tool or agent is allowed to perform, granted explicitly and as narrowly as possible. Every write action needs an explicit grant.
**Usage:** "This agent can read the database but cannot write until someone grants write scope."
**Related:** Least privilege, Tool sandboxing, Approval gate

### Least privilege
**Meaning:** Giving an agent or tool the minimum permissions needed for the task. It bounds the damage of prompt injection or model mistakes.
**Usage:** "Start agents with read-only credentials and widen scope only when necessary."
**Related:** Permission scope, Tool sandboxing, Security boundary

### Human-in-the-loop (HITL)
**Meaning:** A design where a person reviews, approves or corrects an agent action at a designated point. It is the main control for high-stakes automation.
**Usage:** "The agent drafts the refund, but a human clicks send on anything over $500."
**Related:** Approval gate, Autonomy level, Guardrails

### Approval gate
**Meaning:** A hard stop that requires explicit human approval before a specific action executes. Gates are code in the host, not instructions in the prompt.
**Usage:** "Put an approval gate on any destructive command the agent proposes."
**Related:** Human-in-the-loop, Permission scope, Agent

### Autonomy level
**Meaning:** How much an agent may do without human confirmation, from suggesting actions to acting unsupervised. It trades oversight for speed.
**Usage:** "Level 1 suggests, level 3 executes: pick the level per workflow, not per agent."
**Related:** Human-in-the-loop, Approval gate, Agent

### Computer use
**Meaning:** An agent that operates a graphical desktop or browser through screenshots, clicks and keystrokes rather than APIs. It can automate software that has no API.
**Usage:** "Computer use drove the legacy desktop app, which was the only way to export the report."
**Related:** Browser automation, Action space, Screenshot grounding

### Browser automation
**Meaning:** Controlling a web browser programmatically to navigate, click and extract. Agents can use it with accessibility trees or DOM selectors, not just pixels.
**Usage:** "Browser automation filled the form, but the CAPTCHA still needed a human."
**Related:** Computer use, Tool calling, Playwright

### Screenshot grounding
**Meaning:** Mapping a model's intended action to coordinates in a screenshot, so it can click the right element. Accuracy here limits how reliable computer-use agents are.
**Usage:** "The agent's screenshot grounding found the button at (412, 660)."
**Related:** Computer use, Observation, Action space

### Observation
**Meaning:** What the agent receives after each action: a tool result, a screenshot, an error message. Observations are appended to the context and consume tokens.
**Usage:** "The observation was a 4 MB screenshot; downscale it before sending to the model."
**Related:** Agent loop, Context window, Trajectory

### Action space
**Meaning:** The set of actions an agent can take, from a single tool call to full mouse and keyboard control. A tighter action space makes the agent more reliable.
**Usage:** "Limit the action space to the four tools we trust."
**Related:** Tool calling, Computer use, Permission scope

### Trajectory (trace)
**Meaning:** The recorded sequence of messages, tool calls and observations from one agent run. It is the artifact you debug and evaluate.
**Usage:** "Replay the failed trajectory to see which tool call went sideways."
**Related:** Observability, Replay, Agent loop

### Step limit (max iterations)
**Meaning:** A hard cap on loop iterations or tool calls to prevent runaway cost and infinite retries. When the cap hits, the agent should stop cleanly and report.
**Usage:** "Set a step limit of 20 and return a partial result when it is reached."
**Related:** Agent loop, Token budget, Cost budget

### Token budget
**Meaning:** The maximum prompt and completion tokens a request or run may consume. It controls cost and forces the design to manage context growth.
**Usage:** "Give each subagent a 30k token budget so one cannot drain the run."
**Related:** Step limit, Context window, Cost budget

### Context compaction
**Meaning:** Summarizing or trimming older conversation and tool output to keep the prompt within the context window. Done badly it drops facts the agent still needs.
**Usage:** "Context compaction keeps the last 10k tokens verbatim and summarizes the rest."
**Related:** Context window, Memory, Summarization

### Knee of context
**Meaning:** The point where adding more context stops improving answers and starts hurting, whether from cost or from diluted attention. Effective context is often shorter than the advertised limit.
**Usage:** "We hit the knee of context at 6k tokens of retrieved text."
**Related:** Context window, Retrieval, Long-context

### Memory (agent)
**Meaning:** State an agent carries across steps or sessions, such as facts, preferences and past actions. Memory is either in the prompt or stored externally and retrieved.
**Usage:** "Memory is what separates a chatbot that forgets you from an assistant that does not."
**Related:** Short-term memory, Long-term memory, Context compaction

### Short-term memory
**Meaning:** The current conversation or run, held directly in the context window. It is fast to access but bounded and lost when the run ends.
**Usage:** "Short-term memory is just the message list: when it overflows, we compact it."
**Related:** Context window, Long-term memory, Context compaction

### Long-term memory (persistent memory)
**Meaning:** Information stored outside the context, in a database or vector store, and retrieved on demand across sessions. It lets an agent remember users, tasks and outcomes.
**Usage:** "Store user preferences in long-term memory and retrieve them at the start of each session."
**Related:** Memory, Episodic memory, Retrieval

### Episodic memory
**Meaning:** Remembered episodes of past interactions, such as what was tried and what worked. Useful for agents that learn from previous attempts.
**Usage:** "Episodic memory let the agent skip an approach that failed last week."
**Related:** Long-term memory, Semantic memory, Reflection

### Semantic memory
**Meaning:** Stored facts or knowledge about the world, as opposed to events. The model's weights plus any curated knowledge base.
**Usage:** "Semantic memory holds company policy; episodic memory holds this user's history."
**Related:** Long-term memory, Episodic memory, RAG

### Session state
**Meaning:** The server-side record of an ongoing user conversation, including messages, user ID and intermediate results. It is keyed per session and must be persisted to survive a restart.
**Usage:** "Persist session state so refreshes do not lose the agent's plan."
**Related:** Short-term memory, Trajectory, Agent

### Orchestration
**Meaning:** Coordinating multiple models, tools, agents or workflow steps to complete a task. It handles routing, sequencing, retries and state.
**Usage:** "The orchestrator fans out to four agents and merges their outputs."
**Related:** Workflow, Subagent, Agent

### Workflow
**Meaning:** A mostly deterministic sequence of steps, some invoking models, with fixed control flow. Preferred over open-ended agents when the path is known in advance.
**Usage:** "This is a workflow, not an agent: the steps are known, so keep the code simple."
**Related:** Orchestration, Agent, State machine

### Subagent (delegation)
**Meaning:** A child agent spawned by a parent with its own context and tools to handle a scoped task. It keeps the parent's context small and allows parallel work.
**Usage:** "The parent delegates the survey to three subagents and merges the findings."
**Related:** Orchestration, Task decomposition, Token budget

### MCP (Model Context Protocol)
**Meaning:** An open protocol that standardizes how an agent connects to external tool servers, exposing tools, resources and prompts over a structured interface. It decouples tool implementations from the agent.
**Usage:** "Wrap the internal API in an MCP server so any compatible client can use it."
**Related:** MCP server, Tool registry, Tool calling

### MCP server
**Meaning:** A process that exposes tools, resources or prompts over MCP to a client agent. Its capabilities are discovered at connect time.
**Usage:** "Start the filesystem MCP server and the agent gains read access to the repo."
**Related:** MCP, Tool registry, Transport

### MCP client
**Meaning:** The agent-side component that connects to MCP servers, lists their capabilities and routes tool calls. It manages server lifecycle and permissions.
**Usage:** "Configure the client with three servers and a per-server allow list."
**Related:** MCP, MCP server, Tool schema

### Transport (stdio, HTTP)
**Meaning:** The channel an MCP client and server talk over, either a local subprocess on stdin/stdout or a network connection such as streamable HTTP. Local stdio is simplest; HTTP supports remote and shared servers.
**Usage:** "Run the server over stdio for local tools and HTTP for the shared company tools."
**Related:** MCP, MCP server, Serving

### Tool error handling
**Meaning:** The host's policy for what happens when a tool fails: surface the error to the model, retry, or fail the run. Clear structured errors let the model recover; opaque ones cause loops.
**Usage:** "Return a structured error with the hint so the model can fix its arguments."
**Related:** Tool result, Agent loop, Retries

### Retries
**Meaning:** Repeating a failed call, ideally with backoff and a cap, to handle transient failures. Agents need explicit retry rules or they spam the failing tool.
**Usage:** "Retry the API twice with backoff, then return the error to the model."
**Related:** Tool error handling, Step limit, Idempotency

### Idempotency
**Meaning:** A property where repeating an action produces the same result as doing it once. It matters for agents because retries and retries after ambiguity are common.
**Usage:** "Pass an idempotency key so a retried payment is not charged twice."
**Related:** Retries, Tool calling, Approval gate

### System prompt
**Meaning:** The top-level instructions given to a model that define its role, rules and output format. It is the primary configurable behavior of an agent.
**Usage:** "Put the policy in the system prompt and keep it short and explicit."
**Related:** Prompt template, Guardrails, Chat template

### Prompt template
**Meaning:** A reusable string with placeholders that assembles the final prompt consistently. Templates keep prompts versioned and testable.
**Usage:** "Version the prompt template and diff it when quality changes."
**Related:** System prompt, Few-shot prompting, Prompt engineering

### Prompt engineering
**Meaning:** Designing prompts (instructions, examples, structure and constraints) to get reliable output without changing model weights. It is rapid but brittle.
**Usage:** "A prompt engineering pass fixed most of the extraction errors before any fine-tuning."
**Related:** Prompt template, Few-shot prompting, Chain-of-thought

### Zero-shot prompting
**Meaning:** Asking a model to perform a task with instructions only and no examples. It tests the model's general ability and is the cheapest prompt form.
**Usage:** "Zero-shot was enough for classification, so we dropped the examples."
**Related:** Few-shot prompting, In-context learning, Prompt engineering

### Few-shot prompting
**Meaning:** Providing a handful of worked examples in the prompt so the model imitates the pattern. It improves format consistency and domain-specific behavior without training.
**Usage:** "Four few-shot examples fixed the JSON format the model kept getting wrong."
**Related:** Zero-shot prompting, In-context learning, Prompt engineering

### In-context learning
**Meaning:** The ability of a model to learn a task from examples or instructions in the prompt at inference time, without weight updates. Its stability depends on example ordering and wording.
**Usage:** "In-context learning works well, but reorder the examples and the accuracy moves."
**Related:** Few-shot prompting, Context window, Prompt engineering

### Reasoning model
**Meaning:** A model trained to produce a long internal chain of reasoning before answering, usually at higher token cost. It is better at math, code and multi-step tasks.
**Usage:** "Use the reasoning model for the planning step and the fast model for the rest."
**Related:** Chain-of-thought, Token budget, Model routing

### Summarization (memory compaction)
**Meaning:** Condensing long text or a long conversation into a shorter representation, often to fit the context window. It discards detail, so the summary policy matters.
**Usage:** "Summarize the first 30 turns into a paragraph before continuing."
**Related:** Context compaction, Long-term memory, Context window

### Cost budget
**Meaning:** The maximum spend allowed for a run or a customer per period. Agents with tool loops can spend unpredictably, so budgets are enforced in code.
**Usage:** "Cap the cost budget at $0.50 per request and fail fast beyond it."
**Related:** Token budget, Step limit, Rate limiting

### Observability (tracing)
**Meaning:** Instrumenting an agent so each model call, tool call, latency and token count is recorded and searchable. Without traces, debugging agents is guesswork.
**Usage:** "Every run emits a trace with spans per tool call and the full prompt."
**Related:** Trajectory, Replay, Evaluation

### Replay
**Meaning:** Re-running a recorded trajectory, often with a changed prompt, model or tool, to compare behavior. It is the core debugging loop for agents.
**Usage:** "Replay the trace with the new prompt and diff the tool calls."
**Related:** Trajectory, Observability, Evaluation

### Agent evaluation
**Meaning:** Measuring an agent's success on tasks, not just the quality of a single response. Metrics include task success rate, tool errors, steps and cost per task.
**Usage:** "Agent evaluation runs the same 50 tasks end-to-end and records success rate and cost."
**Related:** Evaluation, Trajectory, Benchmark

### Sandboxed code execution
**Meaning:** Letting an agent write and run code in an isolated environment, returning the output. It must be isolated from production credentials and network.
**Usage:** "The agent writes a test, runs it in the sandbox and reads the failure."
**Related:** Tool sandboxing, Computer use, Permission scope

### Security boundary
**Meaning:** The line between what the model controls (its output) and what the system controls (tools, permissions, data access). Prompt injection breaks the system if that line is not enforced in code.
**Usage:** "Assume the model is compromised and put the security boundary in the host."
**Related:** Prompt injection, Tool sandboxing, Least privilege
