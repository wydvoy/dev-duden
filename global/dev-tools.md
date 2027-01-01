# Developer tools

Editors, services and tools developers use every day.

### code editor
**Meaning:** A text editor built for writing source code, with syntax highlighting, search across files, indentation help and usually extensions. An IDE adds more built-in tooling such as a debugger and refactoring.
**Usage:** "Open the folder in your code editor and search for the function name."
**Related:** Visual Studio Code (VS Code), syntax highlighting, code completion, editor extension
**Plain:** The program developers type their code in, with helpers that a normal writing app doesn't have.
**Simple:** A word processor is made for letters. A code editor is made for programs and points out things like a missing bracket.

### Visual Studio Code (VS Code)
**Meaning:** A free, widely used code editor from Microsoft that runs on Windows, macOS and Linux. Language support, debugging and other features are added through extensions. It is a separate product from the Visual Studio IDE.
**Usage:** "Install the recommended VS Code extensions when the workspace asks."
**Related:** code editor, editor extension, language server (LSP), dev container
**Plain:** A popular free program for writing code, which you can expand with add-ons.
**Simple:** A basic toolbox that you fill with extra tools depending on whether you fix bikes or build shelves.

### JetBrains IDEs (IntelliJ IDEA, PyCharm)
**Meaning:** A family of integrated development environments, each aimed at particular languages, such as IntelliJ IDEA for Java and Kotlin and PyCharm for Python. They are known for deep code analysis and refactoring.
**Usage:** "I use PyCharm here, its rename catches the references in the templates too."
**Related:** code editor, refactoring tool, code completion, go to definition
**Plain:** IDE means integrated development environment, one program with everything for writing and testing code. JetBrains is a company that makes several.
**Simple:** Instead of separate tools lying around, you get a fully fitted workshop made for one craft.

### code completion (autocomplete, IntelliSense)
**Meaning:** The editor suggests names, methods, parameters or whole lines while you type, based on the code's types and context. IntelliSense is Microsoft's name for it.
**Usage:** "Autocomplete doesn't show the method, I think the type isn't imported."
**Related:** language server (LSP), code snippet, type checker, GitHub Copilot
**Plain:** The editor guesses what you are about to type and lets you accept it with a key.
**Simple:** Your phone keyboard suggesting the next word, but aware of what your program contains.

### syntax highlighting
**Meaning:** Displaying keywords, strings, comments, names and other parts of source code in different colors or styles. It makes structure easier to see and mistakes such as an unclosed string easier to spot.
**Usage:** "Everything after line 12 turned green, you forgot to close a quote."
**Related:** code editor, language server (LSP), code formatter
**Plain:** Code is colored by the role each part plays, so it is easier to read.
**Simple:** Marking nouns blue and verbs red in a text makes a sentence's structure jump out.

### language server (LSP)
**Meaning:** A separate program that understands one language and provides errors, completion, go to definition and renaming to any editor through the Language Server Protocol, so each feature is built once per language instead of once per editor.
**Usage:** "Restart the language server, it still shows errors for a file I deleted."
**Related:** code completion, go to definition, type checker, code editor
**Plain:** A helper running in the background that reads your code and tells the editor what it knows about it.
**Simple:** One interpreter who knows French can assist many different visitors, instead of each learning French.

### code formatter (Prettier, Black)
**Meaning:** A tool that rewrites source code into a consistent layout, such as spacing, line breaks and quotes, without changing what it does. Running it on save or in CI ends style debates in reviews.
**Usage:** "Run the formatter before committing, half of this diff is whitespace."
**Related:** linter warning, EditorConfig, tabs versus spaces debate, watch mode
**Plain:** A program that tidies the appearance of code so everyone's looks alike.
**Simple:** Pressing one button so every document in the office gets the same margins and fonts.

### linter warning
**Meaning:** A message from a static analysis tool about code that runs but looks wrong, risky or against the team's rules, such as an unused variable or a missing await. It can be fixed or, with a reason, suppressed.
**Usage:** "Don't just silence the linter warning, that unhandled promise is a real bug."
**Related:** code formatter, type checker, go to definition, gotcha
**Plain:** A note from a checking tool saying "this looks suspicious", even if the program still works.
**Simple:** A spell checker underlining a repeated word: the sentence is readable but probably not what you meant.

### type checker
**Meaning:** A tool or compiler stage that verifies values are used according to their types without running the program, for example catching a string passed where a number is expected. Examples include tsc for TypeScript and mypy for Python.
**Usage:** "The type checker fails the build because that value can be null."
**Related:** linter warning, language server (LSP), NullPointerException (NullReferenceException), code completion
**Plain:** A tool that checks whether different kinds of information are mixed up in code before the program ever runs.
**Simple:** A shape sorter toy: a square block won't go into the round hole, and you find out right away.

### go to definition (find references)
**Meaning:** Editor commands that jump from a name to where it is declared, or list every place it is used. They rely on analyzing the code, so they are more precise than a text search.
**Usage:** "Before changing that function, run find references and see who calls it."
**Related:** language server (LSP), refactoring tool, code editor
**Plain:** One click takes you to where something in the code was created, or shows everywhere it is used.
**Simple:** Tapping a name in a family tree to see that person, or to list everyone related to them.

### code snippet
**Meaning:** A short, reusable fragment of code, shared in chat or documentation or stored in the editor to be inserted with a shortcut. Pasted snippets should be understood and adapted before use.
**Usage:** "I saved a snippet for the test setup so I don't retype it every time."
**Related:** code completion, scaffolding, online playground (CodePen)
**Plain:** A small piece of code kept to be used again or shown to someone.
**Simple:** A favorite sentence you keep ready to paste into emails.

### refactoring tool (rename symbol)
**Meaning:** An editor feature that restructures code automatically while keeping behavior, such as renaming a symbol everywhere or extracting a function. It follows real references, though uses built from strings or reflection can be missed.
**Usage:** "Use rename symbol, not find and replace, or you'll change unrelated variables too."
**Related:** go to definition, language server (LSP), type checker
**Plain:** A tool that reorganizes code safely, for example changing a name in every place that means the same thing.
**Simple:** A pet gets a new name and every record about that pet is updated, but not records of other pets called the same.

### multi-cursor editing
**Meaning:** Placing several cursors in a file at once so that typing, deleting and selecting happen at all of them together. It speeds up repetitive edits on similar lines.
**Usage:** "Put a cursor on each line and add the quotes in one go."
**Related:** code editor, refactoring tool, code snippet
**Plain:** You can type in many places at the same time instead of repeating the same change.
**Simple:** Several pens tied together writing the same word on five name tags at once.

### editor extension (plugin)
**Meaning:** An add-on that gives a code editor or IDE new features, such as language support, themes, linting or database browsing. Extensions run with wide access, so install them from trusted publishers.
**Usage:** "There's an extension that shows who last changed each line."
**Related:** Visual Studio Code (VS Code), language server (LSP), code editor
**Plain:** An add-on you install to make your code editor do more.
**Simple:** Like clipping a new attachment onto a vacuum cleaner for a job the basic nozzle can't do.

### EditorConfig (.editorconfig)
**Meaning:** A small file in a project, named .editorconfig, that sets basics such as indentation, line endings, character encoding and final newline. Many editors apply it automatically or through an extension.
**Usage:** "Add an .editorconfig so Windows users stop committing different line endings."
**Related:** code formatter, tabs versus spaces debate, code editor
**Plain:** A shared settings file that makes everyone's editor handle basic layout the same way.
**Simple:** A note on the office printer saying "always A4, double sided", followed by whoever prints.

### dev container (development container)
**Meaning:** A container with the tools, runtimes and settings needed to work on a project, described in files in the repository, often devcontainer.json. Editors and cloud services open the project inside it, giving everyone the same setup.
**Usage:** "New here? Open the repo in the dev container and everything's installed."
**Related:** virtual environment (venv), version manager, Visual Studio Code (VS Code), seed data
**Plain:** A ready-prepared workspace in a box, so a new developer doesn't have to install everything by hand.
**Simple:** A furnished rental workshop where every tool is already in place, identical for whoever uses it.

### version manager (nvm, pyenv)
**Meaning:** A tool that installs several versions of a language runtime side by side and switches between them per shell or project, for example nvm for Node.js and pyenv for Python.
**Usage:** "This project needs an older Node, just switch with nvm."
**Related:** virtual environment (venv), version conflict, dev container, command not found
**Plain:** A tool that lets you keep several editions of a programming language and pick the right one for each project.
**Simple:** Keeping several sizes of the same wrench and taking the one that fits this bolt.

### virtual environment (venv)
**Meaning:** An isolated folder with its own installed packages and a link to a Python interpreter, so one project's dependencies don't clash with another's. venv is Python's built-in tool for creating it.
**Usage:** "ModuleNotFoundError? You forgot to activate the venv."
**Related:** version manager, module not found (ImportError), version conflict, vendor directory
**Plain:** A separate box of add-on libraries for each project, so they don't get in each other's way.
**Simple:** Each hobby gets its own drawer, so paint never ends up among the sewing things.

### hot reload (live reload)
**Meaning:** Showing code changes in a running application without a manual restart. Hot reload swaps the changed parts and often keeps the current state, while live reload restarts or refreshes the whole app or page.
**Usage:** "With hot reload I can tweak the dialog without logging in again every time."
**Related:** watch mode, source map, static site generator
**Plain:** You save a change and see it appear in the running app almost immediately.
**Simple:** Repainting a shop sign while the shop stays open and customers keep browsing.

### watch mode (file watcher)
**Meaning:** A mode where a tool monitors files and automatically reruns its job, such as building or testing, whenever one is saved.
**Usage:** "Keep the tests running in watch mode while you refactor."
**Related:** hot reload, code formatter, static site generator
**Plain:** A tool keeps an eye on your files and redoes its work by itself each time you save.
**Simple:** A porch light with a motion sensor reacts on its own, with no switch to press.

### source map
**Meaning:** A file that maps positions in generated code, such as minified or transpiled JavaScript, back to the original source. Debuggers and error trackers use it to show readable file names and lines.
**Usage:** "Upload the source maps to the error tracker, otherwise the stack traces are gibberish."
**Related:** debugging, error tracking service, hot reload
**Plain:** A key that connects the machine-prepared version of code with what the developer actually wrote.
**Simple:** A legend on a shrunken map that tells you which spot on the full-size one each point belongs to.

### GitHub
**Meaning:** A Microsoft-owned platform for hosting Git repositories with pull requests, issues, code review, releases and automation. It hosts a very large share of open source. Git is the version control tool, GitHub is a service built around it.
**Usage:** "Open a pull request on GitHub and tag me for review."
**Related:** GitHub Actions, GitLab and Bitbucket, GitHub Copilot, Jira and Linear
**Plain:** A website where developers store their code, work on it together and share it.
**Simple:** A shared online workshop where everyone can see a project's history and suggest improvements before they are accepted.

### GitLab and Bitbucket
**Meaning:** Platforms that host Git repositories with code review and built-in pipelines, used as alternatives to GitHub. GitLab can be self-hosted and covers much of the delivery process. Bitbucket is Atlassian's service and connects closely with Jira.
**Usage:** "The client runs their own GitLab, so the pipeline goes in .gitlab-ci.yml."
**Related:** GitHub, GitHub Actions, Jira and Linear
**Plain:** Two other services, besides GitHub, where teams keep and review their code.
**Simple:** Different brands of the same kind of storage service: each keeps your boxes, with its own extras.

### GitHub Actions
**Meaning:** GitHub's built-in automation that runs workflows, written in YAML files under .github/workflows, in response to events such as a push or pull request or on a schedule. Common uses are tests, builds and deployment.
**Usage:** "The Actions run is red, a test fails only on Linux."
**Related:** GitHub, GitLab and Bitbucket, dev container
**Plain:** A feature that makes GitHub do chores automatically, such as testing new code as soon as it is sent in.
**Simple:** A doorbell that, when pressed, also switches on the light and starts the kettle.

### GitHub Copilot
**Meaning:** GitHub's AI coding assistant, which suggests code in the editor, answers questions about a codebase in chat and can carry out tasks as an agent. Its output can be wrong or insecure and needs review and tests.
**Usage:** "Copilot wrote a decent first draft of the parser, I still had to fix the edge cases."
**Related:** code completion, GitHub, editor extension
**Plain:** An AI (artificial intelligence) helper that proposes code while you work. A person still has to check it.
**Simple:** A quick assistant drafting your letters: helpful, but you read them before sending.

### Jira and Linear
**Meaning:** Issue trackers where teams record tasks and bugs, assign them, set priorities and follow them through states on boards. Jira, from Atlassian, is highly configurable. Linear focuses on speed and a simpler workflow.
**Usage:** "Put it in Jira, otherwise it'll be forgotten by Monday."
**Related:** known issue, estimate (effort estimation), Notion and Confluence, feature creep
**Plain:** Digital to-do boards where a team keeps track of who is doing what.
**Simple:** Sticky notes on a wall moved from "to do" to "doing" to "done", but online.

### Slack and Teams (ChatOps)
**Meaning:** Slack and Microsoft Teams are workplace chat tools with channels, calls and integrations. ChatOps means triggering and watching operational tasks such as deployments from the chat, where the whole team sees what happened.
**Usage:** "Type the deploy command in the release channel so everyone can follow it."
**Related:** async communication, ping someone, GitHub Actions
**Plain:** Chat programs for work, which can also be set up to start computer tasks from a message.
**Simple:** A group chat where writing "turn on the heating" actually turns it on, and everyone sees who asked.

### Notion and Confluence (wiki)
**Meaning:** Tools for shared, linked pages that hold team knowledge such as setup guides, decisions and runbooks. Notion combines pages with databases, Confluence is Atlassian's wiki. Their value depends on pages being kept current.
**Usage:** "The onboarding steps are in the wiki, though half of it is probably outdated."
**Related:** documentation rot, tribal knowledge, knowledge silo, Jira and Linear
**Plain:** Online notebooks a whole team can read and edit.
**Simple:** A shared family recipe binder that anyone can add to, correct and look things up in.

### Figma (design handoff)
**Meaning:** A browser-based interface design tool. In the handoff, developers inspect the designers' files for sizes, spacing, colors and assets, and comment on open points before building.
**Usage:** "Check the Figma file, the hover state is on the second page."
**Related:** UX designer vs UI designer, developer experience (DX), Jira and Linear
**Plain:** A tool where app and website screens are drawn, and from which developers read how to build them.
**Simple:** An architect's plan with measurements that the builder looks at while putting up the walls.

### Postman (API client)
**Meaning:** A program for composing and sending requests to an API, inspecting responses, saving collections and writing checks, so you can try an endpoint without writing an application. API means application programming interface.
**Usage:** "Reproduce it in Postman first, then we know if it's the frontend or the server."
**Related:** mock server, 400 Bad Request, 401 Unauthorized vs 403 Forbidden, online playground
**Plain:** A tool for sending test messages to a service and seeing what it answers.
**Simple:** Calling a hotline yourself to hear what it says before you tell customers to use it.

### Jupyter notebook
**Meaning:** A document made of cells that mixes runnable code, its output, charts and explanatory text, run against a live kernel. It is popular for data exploration. Running cells out of order can leave hidden state that others can't reproduce.
**Usage:** "I prototyped the analysis in a notebook, now we turn it into a proper script."
**Related:** online playground (CodePen), cannot reproduce, data warehouse
**Plain:** A page where you write a bit of code, run it and see the result right below, along with notes.
**Simple:** A lab notebook where each experiment, its result and your comment sit together on the page.

### online playground (CodePen)
**Meaning:** A website that runs code in the browser with nothing to install, used to try ideas, learn and share small reproductions. CodePen focuses on HTML, CSS and JavaScript, and many languages have their own playgrounds.
**Usage:** "Can you make a CodePen that shows the layout bug?"
**Related:** code snippet, regex tester, compiler explorer, Jupyter notebook
**Plain:** A web page where you can type code and instantly see what it does.
**Simple:** A test drive at a car dealer: you try it on the spot without owning anything.

### compiler explorer (Godbolt)
**Meaning:** A website that compiles a snippet with a chosen compiler and options and shows the resulting assembly or intermediate code next to the source. It is used to check what optimizations really do. Godbolt is its common nickname.
**Usage:** "Paste it into Godbolt and see whether the loop gets vectorized."
**Related:** online playground (CodePen), code snippet, debugging
**Plain:** A site that shows the low-level instructions a computer gets from your code.
**Simple:** Like seeing a recipe rewritten as every single hand movement the cook has to make.

### regex tester
**Meaning:** A tool, often a website, where you enter a regular expression and sample text and see matches and captured groups, often with an explanation of each part. The chosen regex flavor must match your language.
**Usage:** "Try the pattern in a regex tester before it goes into the validation."
**Related:** data validation, online playground (CodePen), unexpected token (parse error)
**Plain:** A place to try out a text search pattern and see exactly what it catches.
**Simple:** Trying a sieve on a handful of sand and pebbles to see what stays behind before using it on the whole pile.

### mock server (fake API)
**Meaning:** A stand-in server that answers like a real API with predefined or generated responses. It lets teams develop and test before the real service exists, and simulate errors and delays on demand.
**Usage:** "The backend isn't ready, point the app at the mock server for now."
**Related:** dummy data, Postman (API client), dependency injection (DI), tunnel to localhost
**Plain:** A pretend service that gives prepared answers so work can go on without the real one.
**Simple:** Practicing a job interview with a friend who plays the interviewer.

### tunnel to localhost
**Meaning:** A service or command that gives a program running on your computer a temporary public address by forwarding traffic to it, useful for testing webhooks or showing work. Anyone with the address may reach it, so protect and close it.
**Usage:** "Open a tunnel so the payment provider can send its webhook to your laptop."
**Related:** mock server, remote debugging, port already in use (EADDRINUSE)
**Plain:** A temporary doorway from the internet to a program on your own machine. Localhost means your own computer.
**Simple:** Giving a courier a temporary code for your garage so a parcel can reach you, then changing the code.

### error tracking service
**Meaning:** A service that receives exceptions and crash reports from running applications, groups identical ones, and shows stack traces, affected versions and frequency. It alerts the team to faults users may never report.
**Usage:** "The error tracker shows that crash started right after yesterday's release."
**Related:** logging, source map, debugging, NullPointerException (NullReferenceException)
**Plain:** A tool that automatically notes when an app breaks for someone and tells the developers.
**Simple:** A smoke detector in every apartment that reports to the caretaker, who sees which alarm goes off most.

### static site generator
**Meaning:** A tool that turns content files, often Markdown, and templates into finished HTML pages at build time. The result can be served by any file host or CDN, with no server code run per request.
**Usage:** "The docs are built with a static site generator and deployed on every merge."
**Related:** scaffolding, watch mode, hot reload
**Plain:** A program that builds all the pages of a website in advance from simple text files.
**Simple:** Printing all copies of a brochure beforehand instead of writing one out each time someone asks.

### scaffolding (project template, starter kit)
**Meaning:** Generating the initial files, folders and configuration of a project or feature from a template, usually with a command. It saves setup time, but the generated code becomes yours to understand and maintain.
**Usage:** "Use the CLI to scaffold the project, then delete the example page."
**Related:** static site generator, code snippet, CRUD app
**Plain:** A tool sets up the basic skeleton of a new project so you don't start from an empty folder.
**Simple:** A flat-pack frame that is already standing, waiting for you to add doors and shelves.

### vendor directory (vendoring, node_modules)
**Meaning:** A folder inside a project that holds copies of third-party code. Vendoring usually means committing those copies to version control for control and offline builds. node_modules is where npm installs packages and is normally not committed.
**Usage:** "Delete node_modules and reinstall, something in there is half updated."
**Related:** virtual environment (venv), version conflict, module not found (ImportError)
**Plain:** A folder where the ready-made code your project relies on is kept.
**Simple:** Keeping your own stock of spare parts in the garage instead of ordering them each time.

### dotenv file (.env)
**Meaning:** A text file of KEY=value lines that supplies environment variables such as database addresses and API keys to an application locally. It should be listed in .gitignore, with a placeholder example file committed instead.
**Usage:** "Copy .env.example to .env and fill in your own keys."
**Related:** command not found, personally identifiable information (PII), dev container
**Plain:** A local file holding settings and passwords for an app, which should never be shared with the code.
**Simple:** A private note with your Wi-Fi password kept at home, while the manual only says "write password here".
