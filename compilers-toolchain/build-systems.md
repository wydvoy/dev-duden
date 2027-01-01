### build graph (dependency graph)
**Meaning:** A directed acyclic graph of targets and their dependencies used to decide what must be built and in what order.
**Usage:** "the build graph shows why this archive rebuilds every time."
**Related:** target, dependency, topological sort
**Plain:** A build graph shows which parts of a project depend on each other. It decides the order to rebuild them when something changes.
**Simple:** You change a file. The build graph checks what else needs updating and rebuilds only those parts.

### build target
**Meaning:** A named unit of output such as an executable, library, test, or generated file that the build system knows how to produce.
**Usage:** "build the install target before packaging."
**Related:** rule, output, dependency
**Plain:** A build target is a named thing a build system knows how to produce, such as a program, library, or test. You ask for it by name and the system makes it.
**Simple:** You type 'build app' in your project. The tool finds the instructions named 'app' and produces the finished program file.

### build rule
**Meaning:** A declaration of how to transform inputs into an output, including the command to run.
**Usage:** "each object file has its own build rule."
**Related:** target, action, command
**Plain:** A build rule says how to make an output from its inputs, including the exact command to run.
**Simple:** A rule says: to make the program, run the code-translating tool on the source file. You ask for the program; the tool follows the rule.

### build action
**Meaning:** A single concrete execution of a tool with declared inputs and outputs, the node the build system schedules.
**Usage:** "the action hash changes if any input file changes."
**Related:** rule, sandbox, caching
**Plain:** A build action is one specific run of a tool with set inputs and outputs. The build system schedules these actions as its individual steps.
**Simple:** The build system runs a resizer on photo.png to make thumb.png. You swap photo.png, so that run's fingerprint changes and it runs again.

### dependency
**Meaning:** A prerequisite input that must exist and be current before a target's rule can run.
**Usage:** "the header is a dependency of every translation unit."
**Related:** build graph, dependency tracking, input
**Plain:** A dependency is something that must be present and up to date for a task to start. If it's missing or outdated, the task can't run.
**Simple:** You need a recipe before you can bake a cake. If the recipe is missing or old, you can't make the cake.

### dependency tracking
**Meaning:** Recording which inputs each output was built from so later changes trigger exactly the affected rebuilds.
**Usage:** "dependency tracking found the generated header the build missed."
**Related:** incremental build, timestamp, content hash
**Plain:** A build system records which input files each output was made from. When one input changes, only the outputs that used it are rebuilt.
**Simple:** You edit a recipe card. The app updates only the dish that uses that card, not the whole cookbook.

### incremental build
**Meaning:** A build that reuses previous outputs and only rebuilds what changed since the last successful run.
**Usage:** "the incremental build only recompiled the edited file."
**Related:** dependency tracking, caching, timestamp
**Plain:** A build process that only rebuilds parts of a project that have changed since the last successful build, saving time by reusing previous results.
**Simple:** You change one line of code. The build only recompiles that part, not the whole project.

### clean build
**Meaning:** A build from scratch with no previous outputs, used to verify reproducibility and catch hidden dependencies.
**Usage:** "run a clean build in CI to catch missing dependencies."
**Related:** incremental build, hermetic build, from-scratch build
**Plain:** A clean build starts from the beginning, ignoring old files. It checks if all parts work together correctly and finds missing pieces.
**Simple:** You rebuild your app from the first step, deleting old files. If a part is missing, the build fails and shows which one.

### rebuild
**Meaning:** Re-running a target's rule because at least one input is newer or different than its output.
**Usage:** "touching the header forces a rebuild of its dependents."
**Related:** incremental build, dependency, stale output
**Plain:** A rebuild runs a build step again because an input is newer or different than the output it made. The old output is replaced with a fresh one.
**Simple:** You edit the recipe file. The tool sees it's newer than the cake, so it bakes the cake again and replaces the old one.

### stale output
**Meaning:** A build artifact whose recorded inputs no longer match its current inputs and therefore cannot be trusted.
**Usage:** "the stale output was deleted so the rule re-ran."
**Related:** rebuild, dependency tracking, cache
**Plain:** A file created by a build becomes outdated when the files it depends on change. The system can't trust it and will recreate it.
**Simple:** You change the recipe after baking. The old cake no longer matches it, so the chef treats it as untrustworthy and bakes a new one.

### timestamp-based rebuild
**Meaning:** Detecting change by comparing modification times of inputs and outputs.
**Usage:** "timestamp-based rebuild misses changes made in the same second."
**Related:** incremental build, dependency tracking, content hash
**Plain:** A build system checks when files were last changed. If input files are newer than the output, it rebuilds the output.
**Simple:** You edit a file, save it, and the system rebuilds the app because the file's last save time is newer than the old app version.

### content-hash based rebuild
**Meaning:** Detecting change by hashing input contents rather than relying on modification times.
**Usage:** "content-hash rebuilds avoid clock skew problems across machines."
**Related:** hashing, caching, hermetic build
**Plain:** A build system rebuilds only when a file's contents give a different fingerprint (hash), not when its modified time looks newer. This avoids trouble when computers' clocks disagree.
**Simple:** Your teammate's clock runs behind, so their saved file looks old. The build still sees its fingerprint changed and rebuilds.

### build cache
**Meaning:** A store of previously built outputs keyed by input hashes that can be reused instead of recompiling.
**Usage:** "the build cache turned a full rebuild into a five-second restore."
**Related:** compiler caching, ccache, artifact cache
**Plain:** A build cache stores earlier build results, labeled by a fingerprint of their inputs. When the same inputs appear again, the system reuses the stored result instead of rebuilding.
**Simple:** You switch back to code you built yesterday. The tool finds its saved result by matching fingerprint and copies it instead of compiling again.

### artifact cache
**Meaning:** A content-addressed store for build outputs shared across machines and CI workers.
**Usage:** "the artifact cache is keyed by the action hash."
**Related:** build cache, remote cache, CAS
**Plain:** An artifact cache is a shared store of build outputs, kept by content fingerprint. Different computers and build servers fetch finished files from it instead of rebuilding them.
**Simple:** Your coworker already built the game's sound library. Your build has identical inputs, so your computer downloads their finished copy instead of rebuilding.

### compiler caching (ccache-style)
**Meaning:** Caching preprocessed or compiled output per compiler invocation so identical units are not recompiled.
**Usage:** "compiler caching made switching branches nearly instant."
**Related:** ccache, build cache, preprocessed output
**Plain:** A caching tool saves the compiled result for each compiler run. If the same code and settings come up again, it reuses the saved result instead of compiling again.
**Simple:** You switch back to code you compiled earlier. The tool sees the same file and settings, so it returns the saved result without compiling.

### content-addressed storage (CAS)
**Meaning:** Storage where objects are retrieved by the hash of their contents rather than by name.
**Usage:** "outputs are stored in content-addressed storage by digest."
**Related:** artifact cache, hash, deduplication
**Plain:** Content-addressed storage finds a file by a fingerprint (hash) of its contents, not by its name. The same contents always get the same address.
**Simple:** You save a photo and the app files it under a fingerprint of its contents. Save an identical copy, and it lands at the same address.

### remote execution
**Meaning:** Running build actions on remote workers instead of the local machine, coordinated by a scheduler.
**Usage:** "remote execution parallelizes the firmware build across the fleet."
**Related:** action, sandbox, distributed build
**Plain:** Remote execution sends build tasks to other computers, called workers, which run them and return the results. A scheduler decides which worker gets each task.
**Simple:** You start a build. Instead of your laptop running every step, a scheduler sends steps to worker machines, and they send back finished files.

### distributed build
**Meaning:** Spreading compilation and actions across many machines to shorten wall-clock build time.
**Usage:** "a distributed build cuts the monorepo compile to minutes."
**Related:** remote execution, parallelism, scheduler
**Plain:** A build process uses multiple computers to compile code faster. Each machine handles part of the work, reducing total time.
**Simple:** You build a big project. Instead of one computer working alone, several work together, finishing much quicker.

### parallel build
**Meaning:** Executing independent actions concurrently to use multiple cores or workers.
**Usage:** "the parallel build saturated all cores after the graph was fixed."
**Related:** jobserver, concurrency, build graph
**Plain:** A build process runs separate tasks at the same time to use more computer power.
**Simple:** Building a house, each carpenter works on a different room at the same time.

### jobserver
**Meaning:** A coordination mechanism that limits total parallel jobs across nested make or compiler invocations.
**Usage:** "the jobserver stopped the inner builds from oversubscribing the machine."
**Related:** parallel build, token, load average
**Plain:** A jobserver limits how many tasks run at once across a build and any smaller builds inside it. This keeps too many jobs from starting and overloading the computer.
**Simple:** Several sub-builds each want to run jobs. The jobserver hands out a fixed number of permission slips, and a job starts only after getting one.

### hermetic build
**Meaning:** A build that depends only on declared inputs and runs in an isolated environment with pinned tools and no ambient state.
**Usage:** "a hermetic build reproduces byte-for-byte on any machine."
**Related:** reproducibility, sandbox, toolchain pinning
**Plain:** A hermetic build uses only the files you list and runs in a separate space with fixed tools, so it works the same way everywhere.
**Simple:** You make a cake using a recipe that lists every ingredient. No matter where you bake, the cake turns out the same.

### reproducible build
**Meaning:** A build whose outputs are bit-for-bit identical when given identical inputs, regardless of path or time.
**Usage:** "the reproducible build strips timestamps from the archive."
**Related:** hermetic build, deterministic, build-id
**Plain:** A reproducible build gives exactly the same output file every time from the same inputs, even on another day or in another folder. It avoids embedding details like timestamps.
**Simple:** You zip a folder on two different days. The zip files match exactly because the tool leaves out the save time.

### deterministic build
**Meaning:** A build with no sources of variation such as random ordering, timestamps, or absolute paths.
**Usage:** "sort the file list to keep the build deterministic."
**Related:** reproducible build, ordering, timestamps
**Plain:** A deterministic build removes sources of variation, such as random file order, timestamps, and full folder paths, so the same source always produces the same output.
**Simple:** You sort the file list before packing it. Now building twice packs files in the same order, so both results match.

### sandbox (build sandbox)
**Meaning:** An isolated execution environment with only declared inputs visible, preventing accidental host dependencies.
**Usage:** "the sandbox blocked reads of undeclared files."
**Related:** hermetic build, action, isolation
**Plain:** A build sandbox is an isolated space where a build can see only the inputs it declared. This stops it from accidentally depending on other files on the host computer.
**Simple:** A build tries to read a file you never listed. The sandbox hides it, so the build fails instead of quietly depending on your computer.

### toolchain
**Meaning:** The pinned set of compiler, linker, assembler, standard library, and supporting tools used for a build.
**Usage:** "pin the toolchain version so CI matches local builds."
**Related:** toolchain file, sysroot, cross-compilation
**Plain:** A toolchain is the set of tools that turns code into a working program, including the compiler, linker, assembler, and standard library. Teams fix their versions so every build uses the same ones.
**Simple:** You fix the tool versions in a file. Your laptop and the test server then compile with the same tools, so results match.

### toolchain file
**Meaning:** A configuration file declaring the compiler, linker, sysroot, and flags for a build, often used in cross-compilation.
**Usage:** "pass the toolchain file for the ARM cross build."
**Related:** CMake toolchain file, cross-compilation, sysroot
**Plain:** A toolchain file tells a computer's build system which tools to use when making software for a different type of device, like an ARM processor.
**Simple:** You're making an app for a robot. The toolchain file says to use the robot's special tools instead of your regular ones.

### sysroot
**Meaning:** A directory rooted at the target system's filesystem, holding its headers, libraries, and binaries for cross builds.
**Usage:** "point the compiler at the sysroot for the target."
**Related:** cross-compilation, toolchain file, target root
**Plain:** A sysroot is a folder laid out like the target system's files. It holds the headers, libraries, and programs a compiler uses when building software for that other system.
**Simple:** You build for a small board on your laptop. The compiler looks in the sysroot folder for the board's libraries, not your laptop's.

### cross-compilation
**Meaning:** Building a binary for a target platform different from the host that runs the compiler.
**Usage:** "cross-compilation produces the board image on a laptop."
**Related:** sysroot, toolchain file, target triple
**Plain:** Cross-compilation means building a program on one kind of computer so that it runs on a different kind, called the target. For example, a laptop can build software for a small board.
**Simple:** You build a program on your laptop for a small board. The board runs the result because the compiler targeted its chip.

### build configuration
**Meaning:** The chosen combination of options that parameterizes a build, such as debug or release, target CPU, and sanitizers.
**Usage:** "the debug configuration keeps symbols and disables optimizations."
**Related:** configuration, variant, presets
**Plain:** A build configuration is the set of options chosen for a build, such as debug or release, the target CPU, and extra checks. These choices change how the program is compiled.
**Simple:** You pick the debug setting before building. The program keeps extra labels and skips shortcuts, so you can trace problems line by line.

### configure step
**Meaning:** The phase that probes the environment and generates concrete build files from templates.
**Usage:** "the configure step detected the library and chose the flags."
**Related:** generated build files, CMake, meson
**Plain:** The configure step checks your system and creates files needed to build a program. It decides which settings to use based on what's available.
**Simple:** Before building a game, the setup checks your computer and writes a list of tools to use.

### generated build files
**Meaning:** Build descriptions produced by a generator tool, such as Makefiles or ninja files, from a higher-level configuration.
**Usage:** "regenerate the build files after adding a source file."
**Related:** configure step, generator, meta-build system
**Plain:** Generated build files are build instructions, such as Makefiles, that a tool writes from a higher-level project description. When the project changes, you may need to regenerate them.
**Simple:** You add a new code file. You rerun the tool that writes the build instructions, so the build now includes the new file.

### meta-build system
**Meaning:** A system that generates build files for another build tool, abstracting platform differences.
**Usage:** "the meta-build system emits both makefiles and project files."
**Related:** CMake, generated build files, configure step
**Plain:** A meta-build system writes build files for another build tool from one project description. This hides differences between operating systems and platforms.
**Simple:** You describe your project once. The meta-build system writes build instructions for Linux and for Windows, so each can build it.

### Makefile
**Meaning:** A make-family build description declaring targets, prerequisites, and recipes with tab-indented commands.
**Usage:** "the Makefile encodes the object dependencies by hand."
**Related:** make, rule, timestamp
**Plain:** A Makefile is a file that tells the make tool how to build a program. It lists targets, the files each one needs, and the commands that create it.
**Simple:** You write a rule: the program needs main.c, plus the command to compile it. Running make follows the rule and builds the program.

### make (GNU make)
**Meaning:** The classic timestamp-driven build tool executing recipes from Makefiles and built-in rules.
**Usage:** "run make with parallel jobs for the library."
**Related:** Makefile, incremental build, rule
**Plain:** Make checks when files were last changed. It runs tasks to rebuild only what needs updating based on those times.
**Simple:** You edit a file. Make sees the change and rebuilds just that part of your project.

### ninja
**Meaning:** A small, fast build executor driven by generated build.ninja files and a dependency graph, emphasizing speed over features.
**Usage:** "ninja rebuilds only the actions whose inputs changed."
**Related:** build graph, generated build files, action
**Plain:** Ninja is a tool that quickly runs build tasks based on a list of steps and what they depend on. It only rebuilds parts that need updating, making builds faster.
**Simple:** You change one line in your code. Ninja sees the change and only recompiles that part, not the whole project.

### CMake
**Meaning:** A cross-platform meta-build system that configures projects and generates native build files such as makefiles or ninja files.
**Usage:** "CMake found the package and generated the ninja files."
**Related:** meta-build system, configure step, toolchain file
**Plain:** CMake is a tool that reads a project's settings and writes native build files, such as makefiles or ninja files, for different platforms. Those files then tell the build tool how to compile the code.
**Simple:** You list your source files for CMake. It writes build instructions for make or ninja, and those tools then build your program.

### Meson
**Meaning:** A meta-build system using a simple domain-specific language to configure projects and generate ninja files quickly.
**Usage:** "Meson configured the project in a couple of seconds."
**Related:** meta-build system, ninja, configure step
**Plain:** Meson is a tool that reads a project description written in a simple language and generates ninja files. Those files tell another tool how to build the software.
**Simple:** You list your source files in Meson's simple language. Meson reads the list and writes build instructions that tell the ninja tool what to compile.

### Bazel (hermetic builds)
**Meaning:** A build system emphasizing hermetic, reproducible, content-addressed execution with remote caching across languages.
**Usage:** "Bazel cached the action remotely and skipped the compile."
**Related:** hermetic build, remote execution, action cache
**Plain:** Bazel is a build system that aims for consistent builds by tracking exact inputs. It saves results, including on a remote cache, and reuses them instead of repeating work.
**Simple:** A teammate already built this file with the same inputs. Bazel finds their saved result online and reuses it instead of compiling again.

### Buck (build system)
**Meaning:** A hermetic build system for large monorepos that parallelizes actions and shares a remote cache.
**Usage:** "Buck rebuilt only the affected cell in the monorepo."
**Related:** hermetic build, monorepo, remote execution
**Plain:** Buck is a build system for very large projects kept in one shared code repository. It runs build steps in parallel and reuses saved results, so it rebuilds only what a change affects.
**Simple:** You edit one library in a huge shared codebase. Buck rebuilds that library and what depends on it, and reuses saved results for the rest.

### SCons
**Meaning:** A Python-based build system that content-scans source files for dependencies and uses a Python configuration language.
**Usage:** "the SCons script reads the source tree to find dependencies."
**Related:** content scanning, Python, dependency tracking
**Plain:** SCons is a build tool you configure with Python scripts. It reads inside source files to find which other files they use, then rebuilds a file when something it uses changes.
**Simple:** A code file mentions another file it uses. SCons reads the code, spots that link, and rebuilds the first file when the other changes.

### Waf
**Meaning:** A Python-based meta-build framework that generates build descriptions and runs configure and build phases.
**Usage:** "Waf's configure step probes the compiler capabilities."
**Related:** Python, configure step, meta-build system
**Plain:** Waf is a tool that helps organize and automate the steps needed to compile software. It checks the system's tools and creates instructions for building the project.
**Simple:** Waf checks your computer's tools and writes a list of steps to build a program, like a recipe for cooking.

### Premake
**Meaning:** A generator that writes project and solution files for multiple IDEs and build tools from Lua scripts.
**Usage:** "Premake generated the Visual Studio and gmake projects."
**Related:** generator, project files, Lua
**Plain:** Premake reads a Lua script that describes a project and writes project files for several development tools, such as Visual Studio or make.
**Simple:** You write one Lua script describing your project. Premake reads it and creates a Visual Studio project and a makefile.

### qmake (Qt build tool)
**Meaning:** A Qt-provided tool that generates makefiles from .pro project files.
**Usage:** "qmake regenerated the makefile for the Qt app."
**Related:** Makefile, generator, project file
**Plain:** qmake reads a project file and creates a makefile that tells the system how to build the app.
**Simple:** You write a list of app parts. qmake reads it and writes instructions for building the app.

### Autotools (autoconf/automake)
**Meaning:** A portable configure-and-make toolchain that probes features at configure time and emits portable makefiles.
**Usage:** "Autotools configure found the headers on the target system."
**Related:** configure step, make, portability
**Plain:** Autotools is a set of tools that checks which features a computer has during setup, then writes makefiles suited to it. This helps the same source build on many systems.
**Simple:** You run the configure script on a new computer. It finds which libraries exist there and writes a makefile that matches them.

### build script (build.rs style)
**Meaning:** Executable configuration code run before compiling the main targets, typically generating code or probing the environment.
**Usage:** "the build script emitted the generated constants."
**Related:** code generation, configure step, codegen
**Plain:** A build script runs before compiling a program to prepare the environment or generate needed code. It checks for dependencies and creates files the compiler needs.
**Simple:** Before making a cake, you check the oven and mix ingredients. The build script checks tools and makes files the compiler needs.

### project file (.vcxproj/.csproj)
**Meaning:** An XML project description consumed by an IDE-integrated build system listing sources, settings, and targets.
**Usage:** "the project file lists every source the IDE compiles."
**Related:** MSBuild, IDE, generated build files
**Plain:** A project file is a structured text file listing the source files, settings, and build goals for a program. A coding app called an IDE reads it to know what to compile.
**Simple:** You add a new code file to the project file. The IDE reads that list, so the next build compiles the new file.

### MSBuild
**Meaning:** Microsoft's build engine executing XML project and solution files, with incremental and parallel support.
**Usage:** "MSBuild built the solution incrementally."
**Related:** project file, incremental build, Visual Studio
**Plain:** MSBuild is Microsoft's tool that reads XML project files and builds software from them. It can rebuild only what changed and run independent jobs at the same time.
**Simple:** You change one file and press build. MSBuild redoes only the affected steps, and can build unrelated projects at the same time.

### solution file (.sln)
**Meaning:** A Visual Studio file grouping multiple projects and their build order and configurations.
**Usage:** "build the solution to compile all the projects."
**Related:** MSBuild, project file, configuration
**Plain:** A Visual Studio file groups projects, sets their build order, and manages configurations. It ensures projects compile in the right sequence.
**Simple:** The .sln file tells Visual Studio which projects to build and in what order, like a recipe for baking multiple dishes at once.

### Gradle
**Meaning:** A JVM-ecosystem build system using Groovy or Kotlin scripts, dependency management, and task graphs.
**Usage:** "Gradle resolved the plugins and ran the test task."
**Related:** task graph, dependency management, JVM
**Plain:** Gradle is a tool that automates building software projects. It uses scripts to manage project parts, find needed tools, and run tasks in order.
**Simple:** You write a game in Kotlin. Gradle finds the needed tools and runs the tests automatically.

### Maven
**Meaning:** A convention-driven build and dependency-management system for JVM projects using a pom.xml lifecycle.
**Usage:** "Maven ran the lifecycle phases up to package."
**Related:** lifecycle, dependency management, pom
**Plain:** Maven automatically builds and manages parts of a Java project based on a file called pom.xml.
**Simple:** You write a Java app. Maven reads your pom.xml file and downloads needed parts, then builds your app.

### npm scripts (package scripts)
**Meaning:** Named commands in a JavaScript package manifest used as the project's build and test entry points.
**Usage:** "npm scripts run the bundler and the tests."
**Related:** package manager, task runner, lifecycle
**Plain:** npm scripts are named commands saved in a JavaScript project's package.json file. Running a name, such as build or test, starts the saved command.
**Simple:** You type npm run test. npm looks up the name "test" in your project's list and runs the saved command, so you don't retype it.

### package manager (build integration)
**Meaning:** A tool fetching external dependencies and integrating them into the build graph with pinned versions.
**Usage:** "the package manager pins the exact library versions the build uses."
**Related:** lockfile, dependency, vendoring
**Plain:** A package manager gets needed parts from the internet and adds them to the project with specific versions.
**Simple:** You need a special button for your game. The package manager finds it online and adds it to your project.

### lockfile
**Meaning:** A generated file recording exact resolved dependency versions so builds are reproducible.
**Usage:** "commit the lockfile so everyone builds the same versions."
**Related:** package manager, reproducibility, pinning
**Plain:** A lockfile records specific versions of software parts used in a project. This ensures everyone gets the same versions when they build the project.
**Simple:** You install a game mod. The lockfile saves which version of the mod you used, so your friend gets the same version when they install it.

### vendoring (vendored dependencies)
**Meaning:** Copying third-party dependencies' sources into the repository so builds need no network fetch.
**Usage:** "vendoring keeps the build working offline."
**Related:** hermetic build, package manager, offline build
**Plain:** A project includes copies of needed tools and libraries inside its files. This way, the project can be built without needing to download anything from the internet.
**Simple:** You copy a game's extra parts into your project folder. Now you can build the game even if your internet is off.

### offline build
**Meaning:** A build that does not access the network, relying on vendored or cached dependencies.
**Usage:** "an offline build fails fast if a download is attempted."
**Related:** hermetic build, vendoring, sandbox
**Plain:** A build process that works without internet access by using already downloaded dependencies.
**Simple:** You try to build a game without Wi-Fi. It uses old files and stops when it needs new ones.

### incremental linking
**Meaning:** Linking only changed objects against previously linked output to shorten the link step.
**Usage:** "incremental linking cut the relink from minutes to seconds."
**Related:** linker, incremental build, object files
**Plain:** Incremental linking reuses the last linked program and joins in only the compiled pieces that changed, instead of joining every piece again. This makes the final linking step faster.
**Simple:** You change one code file. The linker, which joins compiled pieces into one program, patches in that piece instead of joining everything again.

### unity build (jumbo build)
**Meaning:** Concatenating several source files into one translation unit to reduce repeated header inclusion and compile overhead.
**Usage:** "a unity build made the small library compile twice as fast."
**Related:** translation unit, preamble, compile time
**Plain:** A unity build combines multiple source files into one to speed up compilation by reducing repeated header checks.
**Simple:** You merge all your game code into one file so the compiler doesn't waste time checking the same headers over and over.

### precompiled header (PCH)
**Meaning:** A pre-parsed header snapshot reused across translation units to skip repeated parsing.
**Usage:** "the precompiled header cut the parse time for every file."
**Related:** unity build, parsing, compile time
**Plain:** A precompiled header is a saved version of a header file that has already been processed. It speeds up compilation by avoiding the need to reprocess the same header in every file.
**Simple:** You write a game with many levels. Each level uses the same starting code. You save that code once, and reuse it for all levels to save time.

### module (C++20 modules / units)
**Meaning:** Compilable units with explicit interfaces that replace textual header inclusion.
**Usage:** "convert the header pair into a module interface unit."
**Related:** header unit, import, translation unit
**Plain:** A module is a piece of code that clearly lists what it offers to other code. Instead of pasting in header text, the compiler imports that listed interface.
**Simple:** Your game file says 'import physics'. The compiler reads what physics offers directly, instead of pasting a whole header text file into your file.

### header unit
**Meaning:** A packaged legacy header compiled as a module so its declarations are shared efficiently.
**Usage:** "import the standard headers as header units."
**Related:** module, import, precompiled header
**Plain:** A header unit is an existing header file compiled once as a module. Other source files import it and share its declarations instead of re-reading the header text each time.
**Simple:** Ten game files all say import <vector>. The compiler processes that header once and shares the result, instead of re-reading it ten times.

### build variant (configuration)
**Meaning:** One selectable combination of build options such as debug, release, or release-with-debug-info.
**Usage:** "ship the release variant but keep its symbols."
**Related:** configuration, optimization level, debug info
**Plain:** A build variant is a set of choices that control how a program is compiled. It determines features like debugging tools or performance optimizations.
**Simple:** You choose to build a game with extra details for testing, but the final version has them removed for speed.

### build preset (CMake presets)
**Meaning:** A named, shareable configuration of generator, toolchain, cache variables, and environment settings.
**Usage:** "the CI preset mirrors the developer preset."
**Related:** CMake, configuration, toolchain file
**Plain:** A build preset is a saved setup for compiling code, including tools and settings. It lets teams use the same configuration across different environments.
**Simple:** A team saves their project setup as a preset. When someone else uses it, their computer builds the project the same way.

### generator expression
**Meaning:** A build-system expression evaluated per configuration to choose sources, flags, or paths conditionally.
**Usage:** "the generator expression picks the debug library suffix."
**Related:** CMake, configuration, conditional
**Plain:** A generator expression in a build system decides which files, settings, or paths to use based on the current build configuration.
**Simple:** You build in debug mode, and the expression picks the debug version of a library. In release mode, the same line picks the release version.

### conditional source selection
**Meaning:** Choosing which sources or libraries join a target based on configuration or platform.
**Usage:** "conditional source selection excludes the Windows files on Linux."
**Related:** configuration, target, platform
**Plain:** Conditional source selection lets a build choose which source files or libraries belong in a program, based on the chosen configuration or the platform being built for.
**Simple:** You build a Linux app. The build leaves out the Windows-only files, so they never get compiled.

### target platform (host vs target)
**Meaning:** The distinction between the machine running the build (host) and the machine the output runs on (target).
**Usage:** "host tools must not link against the target sysroot."
**Related:** cross-compilation, sysroot, toolchain
**Plain:** The build process runs on one computer (host) and creates software for another (target). The host uses tools that don't rely on the target's system files.
**Simple:** You build a game on your laptop (host) for a phone (target). Your laptop uses its own tools, not the phone's system files.

### host tool
**Meaning:** A build-time executable compiled for the host machine, such as a code generator, even in cross builds.
**Usage:** "build the code generator as a host tool for the cross build."
**Related:** cross-compilation, code generation, target
**Plain:** A host tool is a program that runs on the computer you're using to build software. It helps create or modify code, even when building for a different type of computer.
**Simple:** You use a special tool on your laptop to prepare code that will run on a phone, even though your laptop isn't the same as the phone.

### build step (task)
**Meaning:** A named unit of work in a task-graph build system, the equivalent of a rule with inputs and outputs.
**Usage:** "the codegen build step runs before compilation."
**Related:** task graph, action, rule
**Plain:** A build step is a specific task in a project's build process that takes inputs and produces outputs. It is part of a sequence of steps that compile and prepare the project for use.
**Simple:** You write a recipe. First, you chop veggies. Then you cook them. Each part of the recipe is a step in making the dish.

### task graph
**Meaning:** The scheduling graph of tasks in task-based build systems, resolved by declared dependencies.
**Usage:** "the task graph orders packaging after the tests."
**Related:** build graph, task, dependency
**Plain:** A task graph shows which steps must happen before others in a build process. It ensures that each task waits for its required tasks to finish first.
**Simple:** You build a house. You can't paint the walls until the frame is up. The task graph makes sure the frame goes up first.

### lifecycle phase (Maven/npm)
**Meaning:** An ordered sequence of named stages, where running a later phase runs all earlier ones.
**Usage:** "the verify lifecycle phase runs tests before packaging."
**Related:** Maven, task graph, phases
**Plain:** A build tool runs steps in a set order. Each later step includes all the earlier ones.
**Simple:** You build a house. Finishing the roof also means you already painted the walls and laid the floor.

### build pipeline (CI pipeline)
**Meaning:** The automated sequence of configure, build, test, and publish stages run on every change.
**Usage:** "the build pipeline fails if the artifact is not reproducible."
**Related:** continuous integration, artifact, publish
**Plain:** A build pipeline is a series of automated steps that check and prepare code changes. It runs every time code is updated, ensuring everything works as expected before releasing.
**Simple:** Every time you change your app's code, the pipeline checks for errors, builds the app, tests it, and sends it to the store.

### artifact (build output)
**Meaning:** A produced file or bundle retained for testing, signing, or distribution.
**Usage:** "upload the artifact with its checksum manifest."
**Related:** build target, package, checksum
**Plain:** An artifact is a file or package produced by a build. It is kept for testing, signing, or sharing the program.
**Simple:** You build your game. The build produces one file, and you send that file to friends so they can play it.

### packaging (build packaging)
**Meaning:** Assembling artifacts and resources into an installable or distributable bundle.
**Usage:** "packaging signed the bundle before upload."
**Related:** artifact, installer, bundle
**Plain:** Packaging is the build step that gathers a program's built files and resources into one bundle that can be installed or shared.
**Simple:** You finish a game. The packaging step puts its code, images, and sounds into one file, so a friend can install it easily.

### bundle (app bundle)
**Meaning:** A directory package grouping executable, libraries, resources, and metadata as one distributable unit.
**Usage:** "the app bundle carries its own libraries."
**Related:** packaging, artifact, framework
**Plain:** An app bundle is a folder that keeps an app's program, the shared code it relies on, its images, and a description file together as one unit to install or share.
**Simple:** You copy a game's bundle folder to a friend's computer. Its program, pictures, and the code it needs all come along.

### framework (Apple framework)
**Meaning:** A bundle combining a shared library with headers and resources under a versioned directory layout.
**Usage:** "link against the framework bundle for its headers."
**Related:** bundle, dylib, module map
**Plain:** An Apple framework is a bundle that keeps a shared library, its header files, and resources together in one folder with a versioned layout. Apps link to it to use its code.
**Simple:** You add a camera framework to your app. Its code, header files listing what it offers, and images sit in one folder.

### module map
**Meaning:** A Clang description mapping a framework's headers to modules for import.
**Usage:** "the module map exposes the public headers as one module."
**Related:** framework, module, Clang
**Plain:** A module map is a Clang file that lists which header files make up a module. Code can then import that module by name instead of including each header.
**Simple:** Your framework has several public headers. The module map groups them as one module, so a single import line gives your code all of them.

### build log
**Meaning:** The recorded output of a build invocation, including commands, warnings, and timings.
**Usage:** "the build log shows which action failed first."
**Related:** diagnostics, CI, logging
**Plain:** A build log records what happens during a project's build process. It shows commands used, any warnings, and how long each step took.
**Simple:** Your build stops with an error. You open the build log and see the first command that failed, so you know where to look.

### build timing (build profile)
**Meaning:** Per-action durations used to find bottlenecks in a build.
**Usage:** "the build profile blamed one huge translation unit."
**Related:** build log, optimization, bottleneck
**Plain:** A build profile shows how long each step takes during a build. It helps find which parts are slowing things down.
**Simple:** Your build feels slow. The profile lists each step's time and shows one huge source file taking longest, so you know what to fix first.

### critical path (build)
**Meaning:** The longest chain of dependent actions determining the minimum possible build time.
**Usage:** "the critical path runs through the code generator."
**Related:** build graph, parallel build, bottleneck
**Plain:** The critical path is the longest chain of build steps where each must wait for the one before. Even with many machines, the build can't finish faster than this chain takes.
**Simple:** A build generates code, compiles it, then bundles it. Each step waits for the last, so extra computers can't make this chain finish sooner.

### bottleneck action
**Meaning:** The action on the critical path taking the longest, limiting parallel speedup.
**Usage:** "split the bottleneck action to shorten the build."
**Related:** critical path, parallel build, optimization
**Plain:** A bottleneck action is the longest step on the critical path, where each step waits for the one before. Running more steps in parallel can't speed the build until this step is shortened or split.
**Simple:** One huge file takes far longer to compile than the rest, and later steps wait for it. Splitting that file lets pieces compile side by side.

### build scaling (monorepo scaling)
**Meaning:** Keeping build times acceptable as the repository grows through caching, remote execution, and finer-grained targets.
**Usage:** "build scaling is why the monorepo moved to remote caching."
**Related:** monorepo, caching, remote execution
**Plain:** As a project grows, build times can slow down. Techniques like caching and remote execution help keep builds fast by reusing past work and spreading tasks across machines.
**Simple:** Your company's code keeps growing and builds drag. A shared cache hands back finished results, so your computer only builds what changed.

### monorepo build
**Meaning:** Building many interdependent projects from one repository with shared targets and a unified graph.
**Usage:** "a monorepo build rebuilds only the affected targets."
**Related:** build graph, incremental build, cell
**Plain:** A monorepo build compiles many connected projects stored in one repository, using one shared map of what depends on what. After a change, it rebuilds only the parts affected.
**Simple:** You change a shared button library. The build rebuilds the apps that use it and skips the apps that don't.

### cell (Buck target cell)
**Meaning:** A top-level partition of a monorepo build space, such as fbcode or fbobjc cells in Buck.
**Usage:** "the target lives in another cell and is referenced by its path."
**Related:** monorepo, Buck, target
**Plain:** In Buck, a build tool, a cell is a top-level section of a large shared codebase, such as fbcode or fbobjc. A target (something buildable) in one cell can be referenced from another cell by its path.
**Simple:** Your repo has two cells (top-level sections). A build file in one names a library in the other by path, so it can use it.

### target pattern (bazel query pattern)
**Meaning:** A query expression selecting sets of targets such as //app/... for recursive matching.
**Usage:** "the target pattern builds every library under the app directory."
**Related:** query, recursion, build graph
**Plain:** A target pattern is a short expression that selects many build targets (things the tool can build) at once. For example, //app/... means every target under the app directory, including its subdirectories.
**Simple:** You type //app/... and the tool builds every buildable item under the app folder, including nested subfolders, so you don't name each one.

### build query (bazel query)
**Meaning:** A graph query over targets and dependencies, such as asking what depends on a library.
**Usage:** "run a build query to find everything that depends on the header."
**Related:** reverse dependency, build graph, rdeps
**Plain:** A build query asks questions about a project's targets and their dependencies, such as which targets depend on a given library. The answer shows how the parts connect.
**Simple:** You plan to change a header file. You run a build query and get a list of everything that depends on it.

### reverse dependencies (rdeps)
**Meaning:** The set of targets that directly or transitively depend on a given target.
**Usage:** "the rdeps of the crypto library are the services to retest."
**Related:** build query, dependency, impact analysis
**Plain:** Reverse dependencies are all targets that depend on a given target, directly or through other targets. When that target changes, these are the ones to rebuild or retest.
**Simple:** You fix a bug in the crypto library. Every service that uses it, directly or through another library, gets retested; the unrelated music app doesn't.

### impacted targets (affected targets)
**Meaning:** Targets whose transitive inputs intersect a change and therefore need rebuilding or retesting.
**Usage:** "compute the impacted targets from the changed files."
**Related:** dependency tracking, rdeps, incremental build
**Plain:** Impacted targets are the build targets that use a changed file, directly or through other targets. They are the ones that must be rebuilt or retested.
**Simple:** You edit one image file. The tool lists the app screens that use it and rebuilds only those, not screens that never touch it.

### changed-files detection (CI)
**Meaning:** Determining which files a commit or pull request touched to scope the build and tests.
**Usage:** "changed-files detection limited CI to the affected modules."
**Related:** impacted targets, CI, diff
**Plain:** Changed-files detection finds which files a commit or pull request touched. An automatic build-and-test system uses that list to build and test only the parts those files affect.
**Simple:** You edit one file in the payments module. The checker sees only that file changed, so automatic tests run for payments, not everything.

### build invalidation
**Meaning:** Discarding cached results whose inputs no longer match the recorded action key.
**Usage:** "touching the compiler flags invalidates the whole cache."
**Related:** cache key, action hash, rebuild
**Plain:** Build invalidation throws away saved build results when something they were made from has changed, so the step runs again. This stops the build from reusing outdated output.
**Simple:** You change a compiler flag, an option for how code is built. The saved results no longer match, so the build discards them and recompiles.

### action key (cache key)
**Meaning:** The hash of an action's command, inputs, and environment used to look up cached outputs.
**Usage:** "the action key includes the compiler version."
**Related:** content hash, build cache, invalidation
**Plain:** An action key is a fingerprint (hash) of a build step's command, inputs, and environment. The build system uses it to look up saved output; if anything changes, the key changes.
**Simple:** You upgrade the compiler version. The step's fingerprint changes, so the build can't find its old saved result and runs the step again.

### environment variables in builds
**Meaning:** Ambient variables such as PATH or flags names that can silently change build behavior and break hermeticity.
**Usage:** "undeclared environment variables made the build non-hermetic."
**Related:** hermetic build, configuration, reproducibility
**Plain:** Settings from the computer's surroundings, such as where tools are found, can quietly change how a build behaves. The same code may then build differently on another machine.
**Simple:** Two people bake the same recipe, but one oven runs hotter. Same instructions, different cake.

### build isolation
**Meaning:** Running a build with controlled environment and inputs so results do not depend on the host shell.
**Usage:** "build isolation runs with a clean environment."
**Related:** sandbox, hermetic build, venv
**Plain:** Build isolation runs a build with a controlled environment and declared inputs, so it doesn't depend on the settings of the computer or shell running it. This makes results more repeatable.
**Simple:** You run the build in a clean environment with none of your personal settings. A teammate runs it the same way, so your results match.

### virtual environment (build venv)
**Meaning:** An isolated Python environment with pinned packages for building a project.
**Usage:** "create a virtual environment so builds are reproducible."
**Related:** build isolation, pinning, packaging
**Plain:** A virtual environment is an isolated Python setup with its own pinned package versions. Builds inside it use those exact packages, so they don't depend on what else is installed on the computer.
**Simple:** You create a virtual environment and install a newer package version there. Another project on your computer keeps the older version, and neither breaks.

### interpreter selection (build Python)
**Meaning:** Choosing which Python executable a build uses, affecting available packages and native extensions.
**Usage:** "the interpreter selection failed because the pinned version was missing."
**Related:** toolchain, virtual environment, configuration
**Plain:** When building a Python project, you choose which Python version to use. This affects what tools and features are available.
**Simple:** You pick a Python version to run your code. If it's missing, the build can't find it and stops.

### native extension build
**Meaning:** Compiling a language module with a C or C++ core that must match the target interpreter ABI.
**Usage:** "the native extension build needs the matching interpreter headers."
**Related:** ABI, interpreter, wheel
**Plain:** A native extension build compiles a module whose core is written in C or C++ so a language like Python can load it. It must match the interpreter's version and use its header files.
**Simple:** You compile a C module using the header files of your installed Python. Run it with a different Python version and it may fail to load.

### wheel (Python wheel)
**Meaning:** A built binary distribution format for Python packages containing the compiled module and metadata.
**Usage:** "upload the wheel for each supported platform."
**Related:** sdist, packaging, native extension
**Plain:** A Python wheel is a pre-built package that includes compiled code and information about the package. It allows users to install the package without needing to compile it themselves.
**Simple:** You install a Python package that contains C code. Its wheel is already compiled, so your computer just copies it in and needs no compiler.

### sdist (source distribution)
**Meaning:** A source-form package tarball that builds the project from source on installation.
**Usage:** "the sdist includes the generated build files."
**Related:** wheel, packaging, source release
**Plain:** A source distribution is a package containing all the code needed to build a project from scratch. When someone installs it, their system compiles the code into a working program.
**Simple:** You share a puzzle box with all the pieces. Someone else gets it, spreads out the pieces, and builds the box themselves.

### build backend (PEP 517)
**Meaning:** The pluggable component a Python frontend calls to build wheels and sdists.
**Usage:** "the build backend is declared in the project configuration."
**Related:** PEP 517, frontend, wheel
**Plain:** A build backend is a swappable tool that actually builds a Python project into installable packages. A separate frontend tool calls it when you ask for a build.
**Simple:** You ask an installer to package your project. It hands the job to the builder named in your project settings, which returns the finished package.

### build frontend
**Meaning:** The tool that provisions an isolated environment and delegates building to a backend.
**Usage:** "the build frontend installs the backend in a clean venv."
**Related:** build backend, isolation, PEP 517
**Plain:** A build frontend is the tool you run to build a Python project. It creates a clean, isolated workspace, installs the backend there, and hands the building work to it.
**Simple:** You run a build command. The tool makes a clean, empty workspace, installs the builder there, and tells it to build, so leftovers can't interfere.

### esbuild-style bundling
**Meaning:** Fast JavaScript/TypeScript transpilation and bundling that produces optimized outputs and source maps.
**Usage:** "esbuild-style bundling keeps the dev loop fast."
**Related:** bundler, transpile, source map
**Plain:** A very fast tool converts JavaScript or TypeScript into code browsers can run and packs files together into optimized output. It also makes source maps, which link output back to your original code.
**Simple:** You save a change to your web code. The fast tool quickly repacks your files, so you refresh and see your edit sooner.

### bundler (JS bundler)
**Meaning:** A tool merging modules and assets into one or more optimized output bundles.
**Usage:** "the bundler tree-shakes dead exports from the output."
**Related:** module graph, tree shaking, code splitting
**Plain:** A bundler merges a project's code files and assets into one or more optimized output files. It follows imports and can drop exports nothing uses, which is called tree shaking.
**Simple:** Your site has many small script files. The bundler follows each import, merges them into a few output files, and leaves out functions nobody uses.

### tree shaking
**Meaning:** Removing unused exports from a bundle by analyzing the module graph.
**Usage:** "tree shaking dropped the unused library code from the bundle."
**Related:** bundler, dead code elimination, module graph
**Plain:** Tree shaking is when a bundler removes exports that nothing imports. It checks the graph of which files import which, then leaves the unused code out of the final bundle.
**Simple:** Your app imports one function from a big helper file. The bundler sees nothing else is used and leaves the rest of that file out.

### code splitting
**Meaning:** Emitting a bundle as multiple chunks loaded on demand, often per route or feature.
**Usage:** "code splitting defers the heavy chart chunk."
**Related:** bundler, lazy loading, chunk
**Plain:** A compiler divides a program into separate parts. Each part loads only when needed, like when a user visits a specific page.
**Simple:** A website loads the main menu first. When you click a game tab, it downloads the game files separately.

### chunk (bundle chunk)
**Meaning:** One output file of a bundler, produced for an entry point or a split boundary.
**Usage:** "the admin chunk loads only for admins."
**Related:** code splitting, bundler, entry point
**Plain:** A bundler splits code into separate files called chunks. Each chunk is for a specific part of the app, like a page or feature.
**Simple:** The app has two pages. When you go to the admin page, it loads a separate file with just the admin tools.

### module graph (bundler)
**Meaning:** The graph of import relationships the bundler traverses to build outputs.
**Usage:** "a cycle in the module graph bloats the bundle."
**Related:** bundler, dependency, cycle
**Plain:** A module graph is the map of which code files import which others. A bundler follows these links from a starting file to find every file it must include in the output.
**Simple:** File A imports from file B, and B imports from C. The bundler starts at A, follows both links, and includes all three files.

### transpiler
**Meaning:** A source-to-source compiler converting one language level to another, such as TypeScript to JavaScript.
**Usage:** "the transpiler downlevels the syntax for older browsers."
**Related:** source-to-source, lowering, source map
**Plain:** A transpiler rewrites source code into other source code at a different language level, such as TypeScript into JavaScript or new syntax into older syntax, so older systems can run it.
**Simple:** You write code using new features. The transpiler changes it into older code so older browsers can run it.

### minification
**Meaning:** Rewriting output to remove whitespace, shorten identifiers, and shrink size for distribution.
**Usage:** "minification halves the shipped bundle size."
**Related:** bundler, mangling, optimization
**Plain:** Minification shortens code by removing extra spaces and renaming parts, so the file is smaller to share or download.
**Simple:** A script has long names and blank lines. The tool strips the blanks and shortens the names, so visitors download a smaller file.

### name mangling (minifier)
**Meaning:** Renaming local identifiers to short generated names during minification.
**Usage:** "name mangling rewrote the locals to single letters."
**Related:** minification, bundler, scope
**Plain:** During minification, name mangling renames local variables and functions to short generated names, like single letters, so the code takes fewer characters.
**Simple:** Inside one function, a variable named totalPrice becomes t. Every use is renamed the same way, so the code works the same but is shorter.

### watch mode (build watch)
**Meaning:** A build mode that watches sources and rebuilds automatically after each change.
**Usage:** "watch mode re-bundles after every save."
**Related:** incremental build, file watcher, dev server
**Plain:** A build mode that watches your source files and rebuilds the project automatically each time one changes.
**Simple:** You save an edited file. The build tool notices and rebuilds on its own, so you don't type the build command again.

### file watcher
**Meaning:** A component reporting filesystem changes to trigger rebuilds, debounced to avoid partial writes.
**Usage:** "the file watcher fired twice for one save."
**Related:** watch mode, incremental build, debounce
**Plain:** A file watcher tracks changes to files and tells a program to rebuild when needed, but waits a short time to avoid reacting to incomplete changes.
**Simple:** You type in a code file. The watcher waits a moment, then tells the app to rebuild your project after you finish saving.

### dev server (build server)
**Meaning:** A local server serving the app with hot reloading after each rebuild.
**Usage:** "the dev server reloads the page after each bundle."
**Related:** watch mode, bundler, hot module replacement
**Plain:** A dev server runs your app on your own computer while you build it. After each rebuild, it refreshes or updates the open page for you.
**Simple:** You save a change to your site. The local server rebuilds it and reloads the open browser tab, so you see the edit without restarting.

### hot module replacement (HMR)
**Meaning:** Updating modules in a running page without a full reload during development.
**Usage:** "hot module replacement kept the form state while editing."
**Related:** dev server, bundler, watch mode
**Plain:** Hot module replacement swaps changed code into a running web page during development, without reloading the whole page. The page can keep its current state, like text typed in a form.
**Simple:** You fill in a form, then edit the page's code. The changed part updates in place, and your typed text stays because the page never reloaded.

### daemonized build (build server)
**Meaning:** A long-running build process that keeps state and caches between invocations for faster incremental builds.
**Usage:** "the daemonized build answered the second request instantly."
**Related:** incremental build, caching, daemon
**Plain:** A daemonized build keeps a build process running in the background between builds. It holds cached results in memory, so later builds can reuse earlier work and run faster.
**Simple:** You run a build, and a helper process stays running. On your next build, it reuses what it remembered instead of starting from nothing.

### build daemon
**Meaning:** The background process implementing daemonized builds, holding parsed state and cached analyses.
**Usage:** "restart the build daemon after changing the plugin."
**Related:** daemonized build, caching, server
**Plain:** A build daemon is a background process that keeps parsed code and cached results in memory between builds, so later builds can reuse them.
**Simple:** You change a build plugin. You restart the background helper, which clears what it remembered, so the next build starts with your change.

### remote build cache (CI cache)
**Meaning:** A shared cache across CI runs storing outputs so unchanged actions are restored instead of rerun.
**Usage:** "the remote build cache warmed every new CI worker."
**Related:** build cache, CI, action key
**Plain:** A remote build cache is shared storage for build results from earlier automated test-and-build runs (CI). If a step's inputs haven't changed, a new run downloads the saved result instead of redoing it.
**Simple:** A new build machine starts up. The step's files are unchanged, so it downloads the saved result another machine made instead of rebuilding it.

### artifact signing
**Meaning:** Cryptographically signing outputs so consumers can verify provenance and integrity.
**Usage:** "artifact signing proves the shipped binary came from CI."
**Related:** provenance, checksum, supply chain
**Plain:** Artifact signing attaches a cryptographic signature to a build output. Users can check it to confirm the file came from the expected builder and hasn't been changed since.
**Simple:** You download an app. Your computer checks the file's signature; if someone changed the file or it came from a stranger, the check fails.

### checksum (artifact checksum)
**Meaning:** A hash recorded with an artifact for integrity verification and cache keys.
**Usage:** "verify the artifact checksum before installing."
**Related:** hash, artifact, signing
**Plain:** A checksum is a short code calculated from a file's contents and stored with it. A different result when recalculated shows the file changed; build tools also use it to find saved results.
**Simple:** You download an installer with a listed checksum. Your computer recalculates the code from the file; if it doesn't match, the file was damaged or altered.

### provenance (build provenance)
**Meaning:** The recorded history of inputs, tools, and steps that produced an artifact, often in an attestation.
**Usage:** "the provenance attestation lists the exact builder and sources."
**Related:** artifact signing, SLSA, audit
**Plain:** Build provenance is a recorded history of the inputs, tools, and steps that produced a software file. It is often kept in a formal statement called an attestation.
**Simple:** A build system writes down which source files and tools made your app. Later, a reviewer reads that record and sees exactly what went into it.

### SBOM (software bill of materials)
**Meaning:** An inventory of components and dependencies in a build artifact for security and licensing audits.
**Usage:** "publish an SBOM alongside the release artifact."
**Related:** provenance, dependency, inventory
**Plain:** An SBOM is a list of the components and dependencies inside a software file. Teams use it to check for security problems and license requirements.
**Simple:** A security flaw is found in a library. The team checks the app's parts list and sees whether that library is inside.

### supply-chain security (build)
**Meaning:** Protecting the build pipeline against tampered tools, dependencies, and artifacts.
**Usage:** "supply-chain security is why builds are hermetic and signed."
**Related:** provenance, signing, hermetic build
**Plain:** Build supply-chain security protects the steps that make software from tampered tools, dependencies, and outputs. Teams use sealed builds that ignore outside changes, and signed results.
**Simple:** A build downloads a helper tool. The system checks the tool matches a known fingerprint, and stops if someone swapped it for a fake.

### reproducible toolchain pinning
**Meaning:** Fixing exact compiler and tool versions, often via lockfiles and hashes, so builds repeat identically.
**Usage:** "toolchain pinning is in the lockfile every build reads."
**Related:** lockfile, hermetic build, reproducibility
**Plain:** Reproducible toolchain pinning fixes exact compiler and tool versions, often in lockfiles with hashes, so the same project builds identically each time.
**Simple:** Two teammates build the same project. The lockfile, a saved list of exact tool versions, makes both use identical compilers, so both builds match.

### build-time code generation
**Meaning:** Generating sources during the build from schemas, templates, or data files.
**Usage:** "build-time code generation produces the parsers from the grammar."
**Related:** codegen, generated sources, build script
**Plain:** Build-time code generation creates source code during the build from inputs like schemas, templates, or data files. The generated code is then compiled as part of the program.
**Simple:** You write a grammar listing valid commands. During the build, a tool turns it into code that reads and checks those commands.

### generated sources
**Meaning:** Source files produced by tools during the build rather than checked in.
**Usage:** "generated sources must be regenerated before compilation."
**Related:** code generation, build script, artifacts
**Plain:** Tools create source files during the build process, which are not stored in version control. These files need to be recreated if the project is rebuilt.
**Simple:** A tool writes code into a folder while building. If you delete that folder, the tool must rewrite the code next time.

### build-time dependency (tool dependency)
**Meaning:** A tool or library needed only while building, distinct from a runtime dependency of the output.
**Usage:** "the code generator is a build-time dependency of the library."
**Related:** host tool, dependency, toolchain
**Plain:** A tool needed only during the building process, not needed when the final product runs.
**Simple:** You use a special tool to make your game, but players don't need it to play the game.

### runtime dependency
**Meaning:** A library or file the produced program needs at execution time.
**Usage:** "the runtime dependency must ship next to the binary."
**Related:** shared library, packaging, loader
**Plain:** A program needs certain files to work when it's running. These files are included with the program so it can function properly.
**Simple:** A game needs a special sound file to play music. The file is placed in the same folder as the game.

### build-time vs runtime configuration
**Meaning:** The separation between settings consumed by tools during the build and settings read when the program runs.
**Usage:** "the path is baked at build time, not read at runtime."
**Related:** configuration, embedding, constants
**Plain:** Build-time settings are fixed into the program when it is made. Runtime settings are read each time the program runs, so they can differ between runs.
**Simple:** A game is built with its level folder fixed inside, so moving the folder breaks it. A startup settings file would let you change it.

### embedding (build-time embedding)
**Meaning:** Baking data such as files or configuration into the binary at build time.
**Usage:** "embedding the certificate avoids a runtime file read."
**Related:** resources, constant pool, build-time
**Plain:** A compiler includes files or settings directly into the program during building. This removes the need to access them later.
**Simple:** You add a picture to your app. When you build it, the picture becomes part of the app, so it doesn't need to load it later.

### resource embedding
**Meaning:** Including assets inside the executable or archive at build time via generated code or linker sections.
**Usage:** "resource embedding puts the shader in the binary."
**Related:** embedding, linker, section
**Plain:** Resource embedding puts files like images or sounds inside the finished program or archive during the build, using generated code or reserved storage areas. The program can read them from itself.
**Simple:** A game is built with its picture packed inside. When it runs, it reads the picture from itself, so no separate file is needed.

### linker section for resources (incbin style)
**Meaning:** Placing embedded data in a named section emitted from an assembly include or generated object.
**Usage:** "the resource lives in its own linker section."
**Related:** resource embedding, section, object file
**Plain:** Data such as an image or font is placed inside the finished program file in its own labeled area, so the program finds it there without loading a separate file.
**Simple:** A board game box has a labeled pocket holding the rule booklet, so the rules always travel with the game.

### post-build step
**Meaning:** A command run after the main outputs are produced, such as signing, stripping, or copying.
**Usage:** "a post-build step copies the DLL next to the executable."
**Related:** step, packaging, signing
**Plain:** A post-build step is a command that runs after the main program is built. It does finishing jobs, such as copying a needed file next to the program or signing it.
**Simple:** The game builds, then a finishing command copies a needed library file next to the game program, so the game can find it.

### pre-build step
**Meaning:** A command run before compilation, such as generating headers or checking versions.
**Usage:** "the pre-build step stamped the version header."
**Related:** step, code generation, build script
**Plain:** A pre-build step is a command that runs before compiling, such as creating a header file or stamping a version number into it.
**Simple:** Before compiling the app, a command writes its current version number into a small file. The app is then built with that number inside.

### build failure (action failure)
**Meaning:** An action exiting nonzero, reported with its command and diagnostics and halting dependent actions.
**Usage:** "the build failure stopped at the failing compilation."
**Related:** error, diagnostics, build log
**Plain:** A build failure happens when a step exits with an error. The build shows which command failed and why, and does not run the steps that depend on it.
**Simple:** The oven fails to heat, so the baking step that needs it never starts. The cook gets a note saying which step failed.

### build warning (compiler warning policy)
**Meaning:** A non-fatal diagnostic treated as a failure by policy in strict builds.
**Usage:** "warnings as errors turned one warning into a build failure."
**Related:** diagnostics, -Werror, policy
**Plain:** A compiler warning is a message about possible issues in code. In strict builds, these warnings are treated as errors, stopping the build process.
**Simple:** You write code with a small mistake. The compiler says it's a warning, but in strict mode, this stops your project from building.

### dirty flag (build system)
**Meaning:** A marker that a target's output is out of date and needs rebuilding.
**Usage:** "the dirty flag was set when the header changed."
**Related:** rebuild, stale output, dependency tracking
**Plain:** A build system checks if a file's output is outdated. If it is, it marks the file with a dirty flag to trigger a rebuild.
**Simple:** You change a recipe in a cookbook. The system notices and marks the dish as needing to be remade.

### target family (bazel)
**Meaning:** A set of related targets generated from one macro definition, such as aliases per platform.
**Usage:** "the macro emitted a target family for each platform."
**Related:** macro, Bazel, alias
**Plain:** A target family is a group of related build targets, meaning things the build can produce, all made from one reusable shortcut called a macro. For example, one may exist per platform.
**Simple:** You write one shortcut in the build file. It creates several related build items at once, such as one for Windows and one for Mac.

### build macro
**Meaning:** A reusable function in a build description language expanding into multiple targets and rules.
**Usage:** "the build macro adds the tests and the library together."
**Related:** target family, Starlark, rules
**Plain:** A build macro is a shortcut in a build description language that automatically creates multiple targets and rules when used.
**Simple:** You write a single line to add tests and a library, and the tool does the rest.

### Starlark
**Meaning:** The restricted Python-like language Bazel uses for build and rule definitions.
**Usage:** "Starlark macros generate the per-language targets."
**Related:** Bazel, build macro, rule
**Plain:** Starlark is the small, restricted Python-like language Bazel uses to write build instructions and custom rules.
**Simple:** A builder writes a few Python-like lines in a Bazel file, and Bazel reads them to learn how to build each part.

### BUILD file
**Meaning:** A Bazel or Buck file declaring targets and their dependencies in a directory.
**Usage:** "add the new library to the BUILD file."
**Related:** Bazel, target, cell
**Plain:** A BUILD file lists all the parts of a project and what they need to work. It tells the tool which files to include and how they connect.
**Simple:** The BUILD file is like a recipe list. It says which ingredients (files) are needed for each dish (program part) in the kitchen (project folder).

### WORKSPACE (bazel workspace)
**Meaning:** The file that used to mark the root of a Bazel project and declare its external dependencies. Bzlmod with a MODULE.bazel file replaced it; Bazel 8 switched WORKSPACE off by default and Bazel 9 removed it.
**Usage:** "Bazel 9 ignores the WORKSPACE file, so move the dependency to MODULE.bazel."
**Related:** Bzlmod, Bazel, external repository, toolchain
**Plain:** An older file that listed the outside code a Bazel project needs. Newer versions of Bazel use a different file instead.
**Simple:** The old address book is no longer read, so every contact has to be copied into the new one.

### external repository (declared dependency)
**Meaning:** Third-party code fetched or referenced from outside the workspace with a pinned version.
**Usage:** "the external repository is fetched by its recorded hash."
**Related:** WORKSPACE, pinning, vendoring
**Plain:** An app uses code from outside its main folder, with a specific version locked in place.
**Simple:** You add a game's special effects from a separate folder, and it always uses the exact version you chose.

### repository rule
**Meaning:** A Bazel rule that downloads and materializes an external repository during setup.
**Usage:** "the repository rule fetched the compiler archive by hash."
**Related:** external repository, WORKSPACE, fetch
**Plain:** A repository rule is a step in a build process that gets external code from a remote place. It downloads and sets up the code so the project can use it.
**Simple:** You need a special tool. The rule downloads it from the internet and puts it in your project folder so you can build your app.

### toolchain resolution
**Meaning:** Selecting which concrete toolchain satisfies a registered toolchain type for a target platform.
**Usage:** "toolchain resolution picked the hermetic compiler for Linux."
**Related:** toolchain, Bazel, registration
**Plain:** A toolchain resolution chooses the right set of tools to build software for a specific platform. It ensures the correct tools are used based on the project's needs.
**Simple:** You build an app for Linux. The system picks the right compiler and tools to make sure everything works on that platform.

### registered toolchain
**Meaning:** A toolchain declared available for a platform so the build system can select it automatically.
**Usage:** "register the toolchain once for all targets."
**Related:** toolchain resolution, registration, platform
**Plain:** A registered toolchain is a set of tools that are declared as available for a platform, allowing the build system to automatically choose the right one when needed.
**Simple:** You tell your computer which tools to use for building apps. When you start a project, it picks the right tools automatically.

### platform definition (target platform)
**Meaning:** A description of target constraints such as CPU, OS, and ABI that toolchains and flags attach to.
**Usage:** "the platform definition carries the CPU and OS constraints."
**Related:** target platform, toolchain resolution, constraints
**Plain:** A platform definition describes a target machine by traits like its processor and operating system. The build uses it to choose matching tools and settings.
**Simple:** The build form says: Android, phone processor. The build then picks tools that make a game for those, not your laptop.

### constraint setting
**Meaning:** A Bazel concept grouping allowed platform values, such as CPU architectures or operating systems.
**Usage:** "each constraint setting lists its allowed values."
**Related:** platform definition, constraints, Bazel
**Plain:** In Bazel, a tool for building software, a constraint setting names one feature of a computer or device. It groups the possible values for that feature.
**Simple:** You describe a laptop to Bazel. “Operating system” is the setting. Linux and Windows are two possible values.

### constraint value
**Meaning:** One permissible value of a constraint setting, for example x86_64 or linux.
**Usage:** "the constraint value encodes the required CPU."
**Related:** constraint setting, platform, Bazel
**Plain:** A constraint value is one allowed choice for a platform trait, such as x86_64 for the processor or linux for the operating system.
**Simple:** A form asks for processor type, and you pick x86_64. The build then looks for tools that make programs for that processor.

### transition (build transition)
**Meaning:** A rule modifying a target's configuration, such as changing platform for a dependency.
**Usage:** "the transition builds the code generator for the host platform."
**Related:** configuration, host tool, platform
**Plain:** A transition changes the settings used to build part of a project, such as building a dependency for a different platform than the main program.
**Simple:** Building a phone app needs a code-making helper that runs on your computer. A transition builds that helper for the computer, not the phone.

### exec platform
**Meaning:** The platform describing where build actions execute, as opposed to the target platform of outputs.
**Usage:** "the exec platform is the CI machine, not the board."
**Related:** transition, host, target platform
**Plain:** The exec platform is where the build process runs. It's different from the platform where the final product will work.
**Simple:** You build a robot app on your computer. The app runs on the robot, but the building happens on your computer.

### target platform (config)
**Meaning:** The platform description for the artifacts being produced, driving toolchain and flag selection.
**Usage:** "the target platform selects the cross compiler."
**Related:** exec platform, transition, configuration
**Plain:** A target platform tells the compiler what kind of device the code will run on. This decides which tools and settings to use.
**Simple:** You write code for a phone. The target platform tells the compiler to make it work on Android.

### configuration split transition
**Meaning:** A transition that splits one dependency into multiple configurations, typically per platform or mode.
**Usage:** "the split transition builds one copy per platform."
**Related:** transition, configuration, multi-platform
**Plain:** A split transition takes one dependency and builds it several times, once for each configuration, such as each platform or mode. Each copy gets its own settings.
**Simple:** A phone app and a laptop app both need one shared library. The build makes one copy for the phone and another for the laptop.

### alias target
**Meaning:** A target that redirects to another target, often choosing between variants by configuration.
**Usage:** "the alias target picks the platform library."
**Related:** target, Bazel, configuration
**Plain:** An alias target is a name that points to another target. It can point to different variants depending on the build configuration.
**Simple:** A label says 'sound library'. In a phone build it points to the phone version. In a laptop build it points to the laptop version.

### C/C++ package manager (Conan, vcpkg)
**Meaning:** Tools that fetch, build and cache native C and C++ libraries with consistent compiler settings and integrate them into CMake or MSBuild. Conan and vcpkg are the most widely used.
**Usage:** "Pull zlib and fmt through vcpkg instead of vendoring the source into the repo."
**Related:** Package manager, CMake, transitive dependency, ABI (Application Binary Interface)
**Plain:** Tools that download and set up the ready-made code libraries a C or C++ project needs, built to match your setup.
**Simple:** Like an app store for code libraries, which also adjusts each one to fit your particular machine.

### Cargo (Rust build tool)
**Meaning:** Rust's official build system and package manager: it resolves dependencies from crates.io via Cargo.toml and Cargo.lock, compiles crates, and runs tests, benchmarks and docs with commands like cargo build and cargo test.
**Usage:** "Add the crate to Cargo.toml and run cargo update; the lockfile pins the exact version."
**Related:** lockfile, Package manager, semantic versioning (semver)
**Plain:** The standard tool Rust programmers use to download libraries, build their programs and run tests.
**Simple:** Like a kitchen assistant who fetches all the ingredients, cooks the recipe and taste-tests it with one command.

### header-only library
**Meaning:** A C or C++ library shipped entirely as header files, with templates and inline functions, so users just include it with no separate build or linking. Easy to adopt but can increase compile times.
**Usage:** "It's header-only, so drop the folder on the include path and you're done."
**Related:** inline function (inline keyword), include path (-I), template instantiation, compile time vs runtime
**Plain:** A code library that you use just by adding its files to your project, with no separate building step.
**Simple:** Like a recipe you copy into your notebook, versus a ready meal you must collect and plug into your kitchen.

### include path (-I)
**Meaning:** The list of directories the compiler searches when resolving #include directives, set with -I or /I and project settings. Order matters: the first match wins, which can pick up the wrong header.
**Usage:** "It's picking up the old header because /usr/include comes before our -I path."
**Related:** header file, preprocessor, compilation database (compile_commands.json), pkg-config
**Plain:** The list of folders the compiler looks in to find shared code files a program asks for.
**Simple:** Like telling someone which shelves to search for a book, in order; they take the first copy they find.

### pkg-config
**Meaning:** A tool that reports the compiler and linker flags needed to use an installed library, read from .pc files, for example pkg-config --cflags --libs openssl. Build systems call it to locate system dependencies.
**Usage:** "CMake couldn't find libpng; install the -dev package so pkg-config sees the .pc file."
**Related:** include path (-I), compiler flags (CFLAGS, compiler options), CMake, shared library (dynamic library)
**Plain:** A helper program that tells the build which settings it needs to use a library already installed on the computer.
**Simple:** Like asking a librarian exactly which shelf and code a book is under, instead of guessing.

### transitive dependency
**Meaning:** A package your project depends on indirectly, because one of your direct dependencies needs it. Transitive dependencies often make up most of the tree and bring version conflicts and supply-chain risk.
**Usage:** "We don't import that library ourselves; it's a transitive dependency of the HTTP client."
**Related:** dependency graph (dep graph), diamond dependency, lockfile, supply chain security (software supply chain, SBOM)
**Plain:** Code your project relies on without asking for it directly, because something you use needs it.
**Simple:** You hire a caterer, and the caterer hires a bakery; you now rely on that bakery too.

### version constraint (version range)
**Meaning:** A rule in a manifest specifying which versions of a dependency are acceptable, such as ^1.2.0, ~1.2, >=2,<3 or an exact pin. The resolver picks a version satisfying all constraints, recorded in the lockfile.
**Usage:** "The caret range let it pull 1.9, which broke us; pin it with a tighter version constraint."
**Related:** semantic versioning (semver), lockfile, dependency resolution, diamond dependency
**Plain:** A rule saying which versions of an outside library your project accepts, like 'any 1.x but not 2.0'.
**Simple:** Like telling a shop 'any size 9 from this brand, but not the new model'.

### Canadian cross
**Meaning:** A cross-compilation setup involving three different machines: on machine A, build a compiler that runs on machine B and produces code for machine C. The name refers to Canada having three national political parties when the term was coined.
**Usage:** "We're doing a Canadian cross: build on x86 Linux a GCC that runs on Windows and targets ARM."
**Related:** cross-compilation, target triple, toolchain triple naming (arm-none-eabi), self-hosting compiler (bootstrapping)
**Plain:** Building, on one kind of computer, a compiler that runs on a second kind and makes programs for a third kind.
**Simple:** Like a workshop in one country making a machine for a factory in another that produces parts for a third.

### diamond dependency
**Meaning:** A dependency graph shape where two of your dependencies both depend on a shared library, possibly requiring incompatible versions of it. Depending on the ecosystem this causes resolution failures, duplicate copies or runtime breakage.
**Usage:** "Both SDKs need protobuf but at different majors, a classic diamond dependency."
**Related:** transitive dependency, version constraint (version range), Dependency resolution, dependency graph (dep graph)
**Plain:** When two parts your project uses both need the same third part, but may want different versions of it.
**Simple:** Two friends both bring you a phone charger cable, but they're different plug types and you have one socket.

### multilib
**Meaning:** A toolchain arrangement that ships several builds of the runtime libraries for different ABIs or word sizes, such as 32-bit and 64-bit, or soft- and hard-float, so one compiler can target them all.
**Usage:** "Install gcc-multilib if you need -m32 builds on the 64-bit CI image."
**Related:** ABI (Application Binary Interface), toolchain, cross-compilation
**Plain:** Having several versions of the basic system libraries side by side, so one compiler can build programs for different processor variants.
**Simple:** Like a toolbox holding both metric and imperial spanners, so one mechanic can fix either kind of car.

### sccache (shared compiler cache)
**Meaning:** A compiler cache that stores compilation results keyed by a hash of inputs and flags, locally or in cloud storage shared across machines and CI. It works for C, C++ and Rust and also supports distributed compilation.
**Usage:** "With sccache backed by the bucket, CI hits cached objects and the Rust build dropped from 20 to 6 minutes."
**Related:** compiler caching (ccache-style), distributed compilation (IncrediBuild, FASTBuild, distcc), build caching (incremental build), incremental build
**Plain:** A tool that remembers compiled pieces of code and shares them between computers, so identical work isn't repeated.
**Simple:** Like a shared freezer of pre-cooked meals: if someone already made that exact dish, you just reheat it.

### toolchain triple naming (arm-none-eabi)
**Meaning:** The convention of naming cross toolchains and targets by architecture, vendor, operating system and ABI, such as arm-none-eabi-gcc or x86_64-linux-gnu-gcc. 'none' means bare metal with no OS.
**Usage:** "Use the arm-none-eabi toolchain for the microcontroller; the linux-gnueabihf one assumes an OS."
**Related:** target triple, cross-compilation, ABI (Application Binary Interface)
**Plain:** A naming pattern for compiler tools that spells out the processor, maker, operating system and data rules they build for.
**Simple:** Like a shipping label stating country, city and street, so the parcel reaches exactly the right place.

### out-of-source build (build directory)
**Meaning:** Writing all generated files to a directory separate from the source tree. It keeps the checkout clean, allows debug and release builds side by side, and lets you reset by deleting one folder.
**Usage:** "Do an out-of-source build with cmake -B build, so nothing generated ends up in git."
**Related:** CMake, clean build, build variant, generated build files
**Plain:** Everything the computer produces goes into its own folder, away from the originals.
**Simple:** Cooking on a separate counter so the pantry stays tidy.

### usage requirements (CMake PUBLIC, PRIVATE, INTERFACE)
**Meaning:** The include paths, flags and libraries that a CMake target passes on to whatever links to it. PRIVATE applies only to the target itself, INTERFACE only to its users, and PUBLIC to both.
**Usage:** "Link zlib as PRIVATE, because our headers don't expose it and users shouldn't inherit it."
**Related:** CMake, transitive dependency, include path, build target
**Plain:** Rules that say which settings a component keeps for itself and which it passes on to its users.
**Simple:** House rules: some for residents, some for guests, some for everybody.

### FetchContent (CMake FetchContent)
**Meaning:** A CMake module that downloads a dependency at configure time and builds it as part of your project. It is simple and uses the same compiler flags everywhere, but it lengthens clean builds, and the first project to declare a dependency decides its version.
**Usage:** "Pin FetchContent to a commit hash, so a moved tag can't change our build."
**Related:** CMake, find_package, C/C++ package manager, vendoring
**Plain:** A way for a build to fetch and build the parts it needs by itself.
**Simple:** A meal kit that orders its own missing ingredients before cooking starts.

### find_package (CMake find_package)
**Meaning:** The CMake command that locates an installed library through a package's own config file or a Find module and provides targets to link. When it fails, CMAKE_PREFIX_PATH usually needs to point to the install location.
**Usage:** "find_package picks up the system OpenSSL, so set the prefix path to our build."
**Related:** CMake, pkg-config, FetchContent, library search path
**Plain:** A command that looks for a needed component already installed on the computer.
**Simple:** Checking the garage for a ladder before buying one.

### phony target (.PHONY)
**Meaning:** A make target that names an action such as clean or test rather than a file. Declaring it .PHONY makes it run every time, even if a file with the same name exists.
**Usage:** "make test says up to date because there's a test folder; mark it as a phony target."
**Related:** make, Makefile, build target, timestamp-based rebuild
**Plain:** A command name in a build file that doesn't stand for a real file.
**Simple:** Calling "lights off!" in a theatre: it's an instruction, so nobody goes looking for a box with that label.

### pattern rule (make automatic variables, `$@`, `$<`, `$^`)
**Meaning:** A make rule with a % placeholder, such as %.o: %.c, that covers every matching file. Automatic variables fill in the details: `$@` is the target, `$<` the first prerequisite and `$^` all of them.
**Usage:** "Replace the twelve compile lines with one pattern rule."
**Related:** Makefile, build rule, build target, depfile
**Plain:** One instruction that applies to all files of a kind, with blanks filled in automatically.
**Simple:** A form letter: one text, with the name and address filled in for each recipient.

### depfile (-MMD, .d file)
**Meaning:** A small file, written by the compiler, that lists every header a source file included. Build tools such as make and Ninja read it so that editing a header rebuilds exactly the files that use it; without it, builds go stale.
**Usage:** "Header edits don't trigger a rebuild because the Makefile never includes the depfiles."
**Related:** dependency tracking, incremental build, stale output, ninja
**Plain:** A list the compiler writes down of everything a file depends on, so later changes are noticed.
**Simple:** The ingredient list on a sauce: when one ingredient is recalled, you know which jars to replace.

### Bzlmod (MODULE.bazel)
**Meaning:** Bazel's external dependency system, in which each project declares its direct dependencies in MODULE.bazel and Bazel resolves versions, usually through the Bazel Central Registry. It replaced the WORKSPACE file, which was removed in Bazel 9.
**Usage:** "We can't move to Bazel 9 until the last WORKSPACE rules are ported to Bzlmod."
**Related:** Bazel, WORKSPACE, external repository, lockfile
**Plain:** The way the build tool Bazel keeps track of the outside components a project needs.
**Simple:** A shared shopping list where the shop works out one brand that suits every recipe.

### Buck2
**Meaning:** Meta's open-source build system, a Rust rewrite of Buck whose language rules are all written in Starlark. It keeps the whole build in one incremental graph and is designed around remote execution.
**Usage:** "Buck2 only rebuilt the two affected targets, and the remote workers did the compiling."
**Related:** Buck, Bazel, Starlark, remote execution
**Plain:** A tool from Meta that builds very large software projects quickly by redoing only what changed.
**Simple:** A kitchen brigade that only remakes the one dish that was changed.

### Pants (Pants build)
**Meaning:** An open-source build system for monorepos, strongest for Python and also supporting Go, Java, Scala, Kotlin and Docker. It infers most dependencies from import statements, so build files stay short.
**Usage:** "Pants figured out the test's dependencies from its imports, so there's nothing to list by hand."
**Related:** Bazel, monorepo build, impacted targets, build graph
**Plain:** A tool that builds and tests many related projects together and works out for itself what belongs to what.
**Simple:** A librarian who reads the footnotes to see which books belong together.

### Nix (Nix flakes)
**Meaning:** A package manager and build tool in which each package is built in isolation from declared inputs and stored under a path containing a hash. Versions can coexist, and a shell or whole system can be recreated from a file; flakes pin the inputs with a lockfile.
**Usage:** "Run nix develop and you'll get the same compiler and linker versions as CI."
**Related:** hermetic build, reproducible build, lockfile, sandbox
**Plain:** A tool that sets up software so exactly that it comes out the same on every computer.
**Simple:** A vending machine where each slot is numbered by recipe, so one code always gives the same snack.

### Cargo workspace
**Meaning:** A set of Rust packages that share one Cargo.lock and one target directory and can be built and tested together. Dependency versions and lints can be declared once at the top.
**Usage:** "Move the tools into the Cargo workspace, so they reuse the compiled dependencies."
**Related:** Cargo, crate, lockfile, Monorepo
**Plain:** Several Rust projects that live together and share their building blocks.
**Simple:** Flatmates with one fridge instead of a fridge in every room.

### Cargo features (feature unification)
**Meaning:** Named options in a Rust package that switch optional code and dependencies on at compile time. When several crates enable different features of one dependency, Cargo generally builds it once with all of them, so features must only add things, never exclude each other.
**Usage:** "Something in the tree enables that Cargo feature, so our minimal build still pulls in OpenSSL."
**Related:** Cargo, conditional source selection, crate, transitive dependency
**Plain:** On-off options that decide which parts of a component are included when it is built.
**Simple:** Ordering pizza for the table: everyone's extra toppings end up on the same pizza.

### build tags (Go build constraints, //go:build)
**Meaning:** Conditions at the top of a Go file that decide whether it is compiled, for example only on Linux or only for integration tests. File name endings such as _windows.go work the same way.
**Usage:** "Put the slow tests behind an integration build tag, so go test stays fast."
**Related:** conditional source selection, preprocessor, Go, target platform
**Plain:** Labels that say in which situations a file should be included in the program.
**Simple:** Pages in a manual marked "only for the diesel model".

### go.mod (Go modules, go.sum)
**Meaning:** The file that names a Go module, its minimum Go version and its dependencies; go.sum records their checksums. Go uses minimal version selection: it picks the lowest version that satisfies everyone, so builds don't change just because something new was released.
**Usage:** "Run go mod tidy, because go.mod still lists a package we removed."
**Related:** lockfile, version constraint, transitive dependency, Go
**Plain:** A file that lists which outside components a Go project needs, and in which versions.
**Simple:** A team that agrees on the oldest edition of the textbook that still covers everyone's homework.

### pyproject.toml
**Meaning:** The standard configuration file of a Python project, holding its metadata, dependencies and build backend as well as settings for tools such as linters and test runners. It replaces most uses of setup.py and setup.cfg.
**Usage:** "Move the linter settings into pyproject.toml, so there's one config file left."
**Related:** build backend, uv, TOML, wheel
**Plain:** One file that describes a Python project: its name, what it needs and how to build it.
**Simple:** The label on the front of a machine: model, parts needed, and who services it.

### pip
**Meaning:** Python's standard package installer, which downloads packages from the Python Package Index and installs them into the current environment. A plain requirements file does not pin indirect dependencies unless you freeze or lock it.
**Usage:** "Run pip inside the virtual environment, or you'll change the system Python."
**Related:** virtual environment, wheel, uv, lockfile
**Plain:** The usual command for adding extra components to Python.
**Simple:** An app store you use by typing the app's name.

### uv
**Meaning:** A fast Python package and project manager written in Rust. It covers installing packages, creating virtual environments, lockfiles, running tools and downloading Python versions, combining jobs that used to need pip, venv, pipx and pyenv.
**Usage:** "CI setup dropped from two minutes to ten seconds after we switched from pip to uv."
**Related:** pip, virtual environment, lockfile, Ruff
**Plain:** A quick all-in-one tool for setting up Python projects.
**Simple:** A Swiss army knife replacing a drawer full of single-purpose gadgets.

### manylinux wheel
**Meaning:** A prebuilt Python package whose compiled parts run on many Linux distributions, because they are built against an old glibc and bundle other libraries. The tag names the glibc version; Alpine, which uses musl, needs musllinux wheels instead.
**Usage:** "There's no manylinux wheel for ARM, so pip is compiling the package from source."
**Related:** wheel, glibc, native extension build, ABI compatibility
**Plain:** A ready-made Python component that works on most kinds of Linux without being built first.
**Simple:** A travel plug designed for the oldest sockets, so it also fits the new ones.

### Rolldown
**Meaning:** A JavaScript bundler written in Rust with a Rollup-compatible plugin API, built on the Oxc parser and transformer. It is the bundler inside Vite 8, where it replaced the earlier combination of esbuild and Rollup.
**Usage:** "After the Vite upgrade, one old plugin broke because Rolldown handles that hook differently."
**Related:** bundler, Vite, Oxc, tree shaking
**Plain:** A fast tool that packs a website's many code files into a few.
**Simple:** One removal firm handling both packing and driving, instead of two that must coordinate.

### Turbopack
**Meaning:** An incremental JavaScript bundler written in Rust, developed for Next.js, where it became the default bundler in version 16. It caches work at the level of individual functions; most webpack loaders work, but webpack plugins do not. Next.js 17, planned for early 2027, is set to drop webpack entirely.
**Usage:** "Our build uses a custom webpack plugin, so we can't switch to Turbopack yet."
**Related:** webpack, Rolldown, incremental build, hot module replacement
**Plain:** A fast tool that prepares website code and redoes only the parts that changed.
**Simple:** A tailor who re-sews one button instead of remaking the coat.

### Rspack
**Meaning:** A JavaScript bundler written in Rust that aims to be largely compatible with webpack's configuration, loaders and plugins. Teams use it to speed up large webpack projects without rewriting their build setup.
**Usage:** "Try Rspack first, since it can reuse most of our webpack config."
**Related:** webpack, bundler, Turbopack, Loader
**Plain:** A faster stand-in for an older tool that packs website code.
**Simple:** Swapping the engine but keeping the same dashboard and pedals.

### just (justfile)
**Meaning:** A command runner that keeps a project's common commands as named recipes in a justfile. It looks like make, but it does not track files or timestamps, so it is not a build system.
**Usage:** "Type just test instead of remembering that long docker command."
**Related:** make, phony target, npm scripts, shell
**Plain:** A tool that lets a team start long commands by a short name.
**Simple:** Speed-dial buttons for commands nobody wants to type out.

### build time (slow builds)
**Meaning:** How long you wait from starting a build until the result is ready. It shapes daily work, so teams measure it and shorten it with caching, parallel jobs, incremental builds and fewer dependencies between files.
**Usage:** "A one-line change costs six minutes of build time, that has to come down."
**Related:** incremental build, build cache, make -j (parallel jobs), header dependency hell (include explosion)
**Plain:** Build time is the wait while the computer turns program code into a working program. Long waits slow down every change a developer tries.
**Simple:** If every taste test of a soup meant waiting an hour, a cook would adjust the seasoning far less often.

### topological sort (build order)
**Meaning:** An ordering of a dependency graph in which every target comes after everything it depends on. Build tools use it to decide what to compile first and which steps can run side by side. It only exists when the graph has no cycles.
**Usage:** "The build system does a topological sort, so the generator is built before the code that needs its output."
**Related:** dependency graph, circular dependency (dependency cycle), build tool (build system), make -j (parallel jobs)
**Plain:** It is a way of putting tasks in order so that nothing starts before the things it needs are finished.
**Simple:** When getting dressed, socks go on before shoes and a shirt before the jacket. Any order that respects this works.

### circular dependency (dependency cycle)
**Meaning:** A loop in the build graph where two or more targets or libraries need each other, directly or through others, so none can be built first. Build tools report it as an error. The usual fix is to move the shared part into a third target.
**Usage:** "Core links to UI and UI links to core, so move the shared types into their own library."
**Related:** topological sort (build order), dependency graph, target_link_libraries, forward declaration
**Plain:** Two parts of a program each need the other to be finished first, so the computer cannot start with either one.
**Simple:** A key to the shed is locked inside the shed. You need the shed open to get what opens it.

### make install (install prefix, PREFIX)
**Meaning:** A conventional make target that copies built programs, libraries, headers and documentation to where the system expects them. The prefix sets the root folder, often /usr/local by default, and can point to a directory in your home to avoid needing administrator rights.
**Usage:** "Set PREFIX to a folder in your home directory, then make install won't need sudo."
**Related:** ./configure && make && make install, DESTDIR, make clean (clean target), PATH (compiler lookup)
**Plain:** After a program has been built, this step puts its files in the right places so you can run it from anywhere. The prefix is the main folder they go into.
**Simple:** Flat-pack furniture is assembled in the hallway, then carried into the room where it belongs. The prefix is which room.

### make clean (clean target)
**Meaning:** A conventional make target that deletes generated files such as object files and binaries, so the next build starts from scratch. It exists only if the Makefile defines it, and it helps when stale outputs cause strange errors.
**Usage:** "The struct changed but one object file didn't rebuild, so run make clean and try again."
**Related:** incremental build, Nothing to be done (up to date), make install (install prefix, PREFIX), phony target
**Plain:** This command throws away everything the computer produced earlier and keeps your own code, so it can all be built fresh.
**Simple:** You wipe the whiteboard and redo the calculation because an old number might still be hiding somewhere.

### make -j (parallel jobs)
**Meaning:** The make option that runs several independent recipes at once, for example make -j8 for up to eight. It shortens builds on multi-core machines, but it can expose missing dependencies that a serial build hid, and too many jobs can exhaust memory.
**Usage:** "It builds fine serially but fails with make -j, so a dependency is missing somewhere."
**Related:** topological sort (build order), build time (slow builds), out of memory during build (killed compiler), distcc and Incredibuild
**Plain:** The computer compiles several files at the same time instead of one after another. The number says how many at once.
**Simple:** Four people peel potatoes instead of one. The mashing still has to wait until all the peeling is done.

### make variables (CC, CXX, CFLAGS)
**Meaning:** Named settings that Makefiles use in their recipes. By convention CC is the C compiler, CXX the C++ compiler, CFLAGS and CXXFLAGS their options and LDFLAGS linker options. They can be overridden from the environment or the command line, depending on how the Makefile assigns them.
**Usage:** "Run make CC=clang CFLAGS=-g and see whether the warning shows up there too."
**Related:** Makefile, cross compiler, LDFLAGS, compiler optimization (code optimization)
**Plain:** These are adjustable slots in the build instructions. They say which translator program turns your code into a program and with which options.
**Simple:** A recipe says 'use your oven at your setting'. Each cook fills in which oven and how hot without rewriting the recipe.

### recursive make
**Meaning:** A Makefile layout where a top-level make calls make again in each subfolder. Each run sees only its own part of the dependency graph, so cross-folder dependencies get missed, order has to be set by hand and parallel builds suffer.
**Usage:** "With recursive make, editing the shared header doesn't rebuild the tools folder."
**Related:** Makefile, dependency graph, make -j (parallel jobs), incremental build
**Plain:** The main build script starts a separate build script in every folder, and none of them knows the whole picture.
**Simple:** Each department plans its own schedule without seeing the others, so painters arrive before the walls are up.

### CMakeLists.txt
**Meaning:** The text file in which a CMake project declares its targets, source files, dependencies and compile settings. CMake reads it, including any in added subdirectories, and generates files for a build tool such as Ninja or Make.
**Usage:** "Add the new source file to CMakeLists.txt or it won't be compiled."
**Related:** add_executable and add_library, target_link_libraries, CMake generator (-G), CMakeCache.txt (CMake cache variables)
**Plain:** This file is the description of your project that the CMake tool reads. It lists what to build and what it is built from.
**Simple:** It is like the parts list and plan for a shed, which a builder turns into concrete work steps for the site.

### CMakeCache.txt (CMake cache variables)
**Meaning:** A file CMake writes in the build directory to remember settings such as found library paths, the compiler and user options. Later runs reuse these values, so changing a default in CMakeLists.txt may have no effect until the entry or the cache is removed.
**Usage:** "It still finds the old library, delete CMakeCache.txt and configure again."
**Related:** CMakeLists.txt, CMAKE_BUILD_TYPE, CMake generator (-G), out-of-source build
**Plain:** CMake keeps notes about what it decided last time. If those notes are outdated, it keeps following them until you delete them.
**Simple:** A phone remembers an old Wi-Fi password and keeps trying it, even after the router got a new one, until you make it forget.

### CMAKE_BUILD_TYPE
**Meaning:** A CMake variable that picks the build variant for single-configuration generators, commonly Debug, Release, RelWithDebInfo or MinSizeRel. It decides default optimization and debug flags. Multi-configuration generators such as Visual Studio ignore it and choose at build time.
**Usage:** "You never set CMAKE_BUILD_TYPE, so this benchmark ran without optimization."
**Related:** debug build vs release build, CMake generator (-G), CMakeCache.txt (CMake cache variables)
**Plain:** This setting tells CMake whether you want a version that is easy to inspect for mistakes or one that runs fast.
**Simple:** Like choosing draft or high quality when printing. The page is the same, but speed and result differ.

### CMake generator (-G)
**Meaning:** The part of CMake that decides which kind of build files get written, such as Ninja files, Unix Makefiles or a Visual Studio solution. You choose it with -G on the first configure, and changing it requires a fresh build directory.
**Usage:** "Configure with -G Ninja, it's noticeably faster for incremental builds."
**Related:** CMakeLists.txt, Ninja, CMakeCache.txt (CMake cache variables), Makefile
**Plain:** CMake does not compile anything itself. The generator chooses which other build program it writes instructions for.
**Simple:** One author writes a story, and you choose whether it is printed as a book, an e-book or an audiobook script.

### add_executable and add_library
**Meaning:** The two CMake commands that create build targets from source files. add_executable defines a program you can run, add_library defines a static, shared or other kind of library that further targets can link against.
**Usage:** "Put the logic in add_library so both the app and the tests can link it."
**Related:** target_link_libraries, CMakeLists.txt, static library, shared library
**Plain:** One command tells the build tool to make a program you can start. The other makes a bundle of code that programs can borrow.
**Simple:** One order to the workshop is for a finished bicycle, the other for a wheel that several bicycle models can use.

### target_link_libraries
**Meaning:** The CMake command that states which libraries a target uses. With PUBLIC, PRIVATE or INTERFACE it also controls whether include paths, definitions and further libraries pass on to targets that link against this one.
**Usage:** "Make that dependency PRIVATE in target_link_libraries, users of our library never see it."
**Related:** add_executable and add_library, transitive dependency, CMakeLists.txt, linker
**Plain:** This line in a project file says which ready-made code a program needs, and whether others who use your code need it too.
**Simple:** A cake shop lists flour as its own business, but a nut ingredient is declared to every customer who eats the cake.

### ./configure && make && make install
**Meaning:** The classic three steps for building Unix software from source. The configure script checks the system and writes Makefiles, make compiles, and make install copies the results into place. The && runs each step only if the one before succeeded.
**Usage:** "There's no package for this version, so download the tarball and do configure, make, make install."
**Related:** autoconf, make install (install prefix, PREFIX), Makefile, source vs binary package
**Plain:** These are three commands in a row that prepare, build and install a program from its code on Unix-like systems such as Linux.
**Simple:** First measure the room, then build the shelf to fit, then hang it on the wall. A failed step stops the rest.

### libtool
**Meaning:** A GNU script that wraps compiling and linking so a project can build static and shared libraries the same way on different Unix-like systems. It is usually used together with Autoconf and Automake and hides platform differences in flags and naming.
**Usage:** "Don't run the file in the build folder directly, it's a libtool wrapper, not the real binary."
**Related:** shared library, static library, autoconf, automake
**Plain:** Systems differ in how they make shared bundles of code. This helper lets one set of build instructions work on all of them.
**Simple:** A travel plug adapter lets the same charger work in sockets of different countries.

### Xcode build settings (.xcconfig, xcodebuild)
**Meaning:** Options that control how Apple targets are compiled, signed and packaged, set per project, target and configuration. They can be moved into text files ending in .xcconfig, and xcodebuild runs builds from the command line, for example on a build server.
**Usage:** "Put the version settings in an .xcconfig file so they stop causing merge conflicts in the project file."
**Related:** build configuration, code signing, Xcode Command Line Tools, continuous integration build (CI build)
**Plain:** These are the switches for how an app for Apple devices gets built. They can be kept in a readable text file and run without opening the editor.
**Simple:** A washing machine's program settings written on a card, so anyone can start the same wash without guessing.

### NuGet
**Meaning:** The package manager for .NET. A project file lists package references, and restore downloads those packages and their dependencies from a feed before the build, where they provide assemblies and sometimes extra build steps.
**Usage:** "The build fails on the server because NuGet restore can't reach our private feed."
**Related:** package manager, transitive dependency, MSBuild, dependency conflict (version conflict)
**Plain:** NuGet fetches ready-made code that a .NET project needs, so developers do not have to download and copy it by hand.
**Simple:** You write the ingredients on a list, and a delivery service brings them, plus whatever those ingredients themselves require.

### pom.xml
**Meaning:** The Project Object Model file of a Maven project. It declares the group, artifact and version, the dependencies, plugins and build settings, and can inherit from a parent POM or list modules of a larger project.
**Usage:** "Bump the version in the parent pom.xml so every module gets the same one."
**Related:** Maven local repository (.m2, Maven Central), build tool (build system), transitive dependency, fat JAR (uber JAR, shading)
**Plain:** This file tells the Maven build tool what a Java project is called, what outside code it needs and how to build it.
**Simple:** It is like a passport and packing list for the project: who it is and what it brings along.

### build.gradle and Gradle wrapper (gradlew)
**Meaning:** build.gradle, or build.gradle.kts in Kotlin, is the script that configures a Gradle build with plugins, dependencies and tasks. The wrapper is a small launcher in the repository that downloads and runs the Gradle version the project specifies.
**Usage:** "Use ./gradlew instead of your installed Gradle so we all build with the same version."
**Related:** build tool (build system), dependency resolution (version solver), pom.xml, incremental build
**Plain:** One file describes how to build the project. A small starter program makes sure everyone uses the same version of the build tool.
**Simple:** A board game box includes its own rulebook edition, so all players follow the same rules whatever they played before.

### Maven local repository (.m2, Maven Central)
**Meaning:** Maven stores downloaded libraries and locally installed builds under .m2/repository in your home folder. Maven Central is the main public server they come from. A damaged or stale file in the local cache can break a build.
**Usage:** "Delete that artifact's folder under .m2 and let Maven download it again."
**Related:** pom.xml, package manager, build cache, dependency resolution (version solver)
**Plain:** Your computer keeps a copy of every outside code package it has downloaded for Java projects, so it does not fetch them again each time.
**Simple:** A pantry at home stocked from the supermarket. If a jar in the pantry is spoiled, you throw it out and buy a new one.

### fat JAR (uber JAR, shading)
**Meaning:** A single Java archive that contains the application's classes together with those of its dependencies, so it runs on its own with java -jar. Shading also renames bundled packages to avoid clashes with other versions of the same library.
**Usage:** "Build a fat JAR so ops only has to copy one file to the server."
**Related:** JAR, dependency conflict (version conflict), pom.xml, static linking
**Plain:** All the pieces a Java program needs are packed into one file, so there is nothing else to gather before running it.
**Simple:** A boxed meal with food, sauce and cutlery together, instead of collecting each from a different shelf.

### Cargo.toml and Cargo.lock
**Meaning:** Cargo.toml is the manifest of a Rust package, with its name, features and allowed dependency version ranges. Cargo.lock records the exact versions Cargo resolved, so later builds use the same ones until you update them.
**Usage:** "Commit Cargo.lock for the service so CI builds exactly what you tested."
**Related:** crate (crates.io), semantic versioning (SemVer), dependency resolution (version solver), lock file
**Plain:** One file says which outside code a Rust project wants. The other notes exactly which versions were picked.
**Simple:** A shopping list says 'some apples'. The receipt shows exactly which kind you bought, so you can get the same again.

### crate (crates.io)
**Meaning:** A crate is the unit the Rust compiler compiles at once, producing a library or a program. The word also means a package shared through crates.io, the public registry from which Cargo downloads dependencies.
**Usage:** "Split the parser into its own crate, then changes elsewhere won't recompile it."
**Related:** Cargo.toml and Cargo.lock, rustc, translation unit, package manager
**Plain:** A crate is one bundle of Rust code that is turned into a program or reusable part. Many are shared on a public website.
**Simple:** A single module of a modular sofa: built as one piece, and you can order ready ones from a catalog.

### cargo check
**Meaning:** A Cargo command that type-checks and borrow-checks a Rust project without generating the final machine code. It reports most compile errors much faster than a full build, so it suits the edit and fix loop, though it produces nothing to run.
**Usage:** "Run cargo check while refactoring and only do a real build when it's clean."
**Related:** Cargo.toml and Cargo.lock, rustc, compiler error (compile error), build time (slow builds)
**Plain:** This command looks for mistakes in Rust code without building the program, so you get feedback sooner.
**Simple:** Proofreading a manuscript before printing it costs much less time than printing the whole book to find typos.

### Cargo profile (dev, release)
**Meaning:** A named set of compiler settings in Cargo, such as optimization level, debug info and link-time optimization. A plain cargo build uses the dev profile, which compiles quickly, while cargo build --release uses the release profile, which produces faster code.
**Usage:** "It's only slow because you're on the dev profile, try it with --release."
**Related:** debug build vs release build, link-time optimization, cargo check, debug info (debug symbols)
**Plain:** A profile is a preset for building a Rust program: quick to build while you work, or fast to run when you ship it.
**Simple:** A quick pencil sketch while trying ideas, and a careful ink drawing for the version you hang up.

### go build
**Meaning:** The Go command that compiles packages and their dependencies. For a main package it writes an executable, usually self-contained, and it caches compiled packages so unchanged code is not rebuilt.
**Usage:** "Just go build it and copy the binary over, there's nothing to install on the server."
**Related:** static linking, build cache, cross compiler, CGO_ENABLED (cgo)
**Plain:** This command turns Go code into a program file that you can usually run on its own.
**Simple:** Like packing a tent with its poles and pegs in one bag, so you need nothing else at the campsite.

### CGO_ENABLED (cgo)
**Meaning:** An environment setting that turns cgo, Go's bridge to C code, on or off. With 1, Go packages may call C and need a C compiler. With 0, the build is pure Go, which eases cross-compiling and static binaries.
**Usage:** "Set CGO_ENABLED=0 so the binary runs in the minimal container image."
**Related:** go build, static linking, cross compiler, foreign function interface (FFI)
**Plain:** This switch decides whether a Go program may include code written in the C language. Without it the program is easier to move between systems.
**Simple:** Cooking with only what is in your own kit works at any campsite. Needing a special local stove limits where you can cook.

### npm, pnpm and Yarn
**Meaning:** Three package managers for JavaScript projects. They read package.json, install dependencies, write a lock file and run named scripts. They differ in how they store and link packages, for example pnpm shares one content store between projects.
**Usage:** "The repo has a pnpm lock file, so don't run npm install in it."
**Related:** package.json, node_modules, lock file, dependency resolution (version solver)
**Plain:** These tools download the outside code a JavaScript project needs and start its build commands. You normally pick one per project.
**Simple:** Three different delivery services can bring the same shopping, but mixing their order lists causes confusion.

### package.json
**Meaning:** The manifest file of a JavaScript package. For building, its scripts section holds named commands such as build and test, and its dependency fields tell the package manager what to install and which version ranges are allowed.
**Usage:** "Check the scripts in package.json to see what npm run build really does."
**Related:** npm, pnpm and Yarn, node_modules, lock file, semantic versioning (SemVer)
**Plain:** This file is the label of a JavaScript project. It lists what outside code it uses and which commands build and test it.
**Simple:** The front page of a recipe binder listing the ingredients and which page to open for each dish.

### node_modules
**Meaning:** The folder where a package manager puts a JavaScript project's installed dependencies, which Node.js and bundlers search when resolving imports. It is generated from package.json and the lock file, so it is not committed and can be deleted and reinstalled.
**Usage:** "Remove node_modules and reinstall before you blame the bundler."
**Related:** package.json, npm, pnpm and Yarn, module not found (bundler error), transitive dependency
**Plain:** This is the folder holding all the downloaded code a JavaScript project relies on. It is often very large and can always be fetched again.
**Simple:** A rented tool shed filled from a list. If things get messy, you empty it and order the list again.

### Webpack
**Meaning:** A JavaScript module bundler that follows imports from entry points and emits bundles for the browser. Loaders transform files such as TypeScript or CSS, and plugins hook into the build to split code, minify or generate files.
**Usage:** "Webpack needs a loader for that file type, that's why the import fails."
**Related:** bundler loader and plugin, Vite, Rollup, code splitting
**Plain:** Webpack gathers the many files of a web application and packs them into a few that a browser can load.
**Simple:** Movers sort a houseful of items into a small number of labeled boxes, wrapping special things their own way.

### Rollup
**Meaning:** A JavaScript bundler built around ES modules, popular for publishing libraries. It removes unused exports through tree shaking, can emit several module formats from one source and is extended with plugins.
**Usage:** "We build the library with Rollup so users get both ESM and CommonJS."
**Related:** tree shaking, ES modules, Webpack, Vite
**Plain:** Rollup combines JavaScript files into neat packages and leaves out parts nobody uses. Library authors often choose it.
**Simple:** Packing for a trip, you lay out everything and only put into the suitcase what you will really wear.

### Vite
**Meaning:** A build tool for web projects. During development its server serves source files as native ES modules and transforms them on demand, so it starts quickly. For production it bundles and optimizes the application.
**Usage:** "Switching to Vite cut our dev server startup to almost nothing."
**Related:** ES modules, hot module replacement, Rollup, Webpack
**Plain:** Vite is a tool that shows your website while you work on it and later packs it up for publishing.
**Simple:** A food stall cooks each dish only when someone orders it during the day, and packs full boxes for the big delivery.

### source vs binary package
**Meaning:** A source package ships code and build instructions that you compile on your own machine, while a binary package ships files already compiled for a certain platform. Source adapts to more systems and options, binaries install much faster.
**Usage:** "There's no binary package for this architecture, so pip is compiling it from source."
**Related:** prebuilt binary, package manager, ./configure && make && make install, application binary interface (ABI)
**Plain:** One kind of download gives you the instructions to make the program yourself. The other gives you the finished program.
**Simple:** A bread mix you bake at home versus a baked loaf. The loaf is quicker, the mix lets you add seeds.

### prebuilt binary
**Meaning:** A library or program that someone else already compiled, downloaded instead of building it locally. It saves time and tool setup but only works on a matching processor, operating system and ABI, and you trust whoever built it.
**Usage:** "Grab the prebuilt binary, compiling the whole compiler yourself takes forever."
**Related:** source vs binary package, application binary interface (ABI), checksum, target triple
**Plain:** This is a ready-made program file you download and use right away. It has to fit your kind of computer.
**Simple:** Buying a finished key saves cutting one yourself, but it only helps if it matches your lock.

### semantic versioning (SemVer)
**Meaning:** A version scheme of major.minor.patch where a major change may break existing code, a minor one adds features compatibly and a patch fixes bugs. Package managers use it to decide which updates a build may pick up, though it relies on authors following it.
**Usage:** "It's a major version bump under SemVer, so expect some call sites to stop compiling."
**Related:** dependency resolution (version solver), lock file, dependency conflict (version conflict), API
**Plain:** The three numbers of a version tell you how risky an update is. A change in the first number warns that things may stop working.
**Simple:** A new first number is like a new shape of wall plug: your old devices may no longer fit.

### dependency resolution (version solver)
**Meaning:** The step where a package manager picks one version of each direct and indirect dependency so that all stated version ranges and platform conditions are met. If no combination works, it reports which requirements clash.
**Usage:** "The solver is stuck backtracking, pin the version of that one package."
**Related:** lock file, semantic versioning (SemVer), transitive dependency, dependency conflict (version conflict)
**Plain:** The tool works out which versions of all the outside code pieces can live together before building.
**Simple:** Finding one dinner date that suits every guest, where each guest has their own list of possible days.

### dependency conflict (version conflict)
**Meaning:** A situation where two parts of a project require versions of the same library that cannot both be satisfied, or where one replaces the other at build time. It shows up as a resolver error, a compile error or a missing method at runtime.
**Usage:** "Two of our libraries want different major versions of the JSON package."
**Related:** dependency resolution (version solver), transitive dependency, fat JAR (uber JAR, shading), semantic versioning (SemVer)
**Plain:** Two pieces of outside code each insist on a different version of a third piece, and the project cannot please both.
**Simple:** Two roommates share one thermostat. One needs it at 18 degrees, the other at 24, and it can only show one number.

### continuous integration build (CI build)
**Meaning:** A build that a server runs automatically for each pushed change or merge request, compiling from a clean checkout and running tests. It catches missing files, platform problems and broken code before they spread to the team.
**Usage:** "It compiles for me, but the CI build fails because I forgot to commit the new header."
**Related:** build agent (build machine, CI runner), build matrix (CI matrix), broken build (red build), pipeline
**Plain:** Every time someone submits changed code, another computer builds and tests it to check that nothing broke. CI means continuous integration.
**Simple:** A spell checker that runs on every draft handed in, so errors are found before the newspaper is printed.

### nightly build
**Meaning:** A build produced automatically on a schedule, usually once a day, from the latest code. It can run slow tests or optimizations that are too costly for every change, and compilers often publish nightlies with experimental features.
**Usage:** "That feature only works on the nightly build of the compiler for now."
**Related:** continuous integration build (CI build), release channel, regression test, build number (version stamping)
**Plain:** Each night a computer builds the newest version of the program, so people can try fresh changes early.
**Simple:** A bakery that bakes a test batch every night from the day's recipe changes, so problems show up by morning.

### build agent (build machine, CI runner)
**Meaning:** A physical or virtual machine, or a container, that takes build jobs from a CI system and runs them. Its installed tools, disk and memory affect the result, so teams keep agents consistent or create a fresh one per job.
**Usage:** "Only one build agent has the old SDK, that's why it fails every third run."
**Related:** continuous integration build (CI build), build container (Docker build image), build matrix (CI matrix), build cache
**Plain:** It is a computer that does the building for the team, so nobody has to do it on their own machine.
**Simple:** A shared copy shop where you send your files. If one of its printers is set up differently, some copies come out wrong.

### broken build (red build)
**Meaning:** The state where the shared branch no longer compiles or its tests fail, often shown as a red status in CI. It blocks others from trusting new changes, so teams usually fix or revert the cause first.
**Usage:** "Main has been red since lunch, please revert that merge until it's fixed."
**Related:** continuous integration build (CI build), revert, flaky test, works on my machine
**Plain:** The team's common copy of the code currently does not work, and everyone who builds on it is affected.
**Simple:** One blocked machine on an assembly line holds up everyone behind it until it is cleared.

### works on my machine
**Meaning:** The phrase for a build or program that succeeds for one developer but fails elsewhere. Typical causes are different compiler or library versions, environment variables, leftover files, uncommitted changes or case sensitivity of file names.
**Usage:** "It works on my machine, so let's compare compiler versions with the CI runner."
**Related:** build container (Docker build image), reproducible build, lock file, continuous integration build (CI build)
**Plain:** The program runs on the author's computer but not on others, because the two computers are set up differently.
**Simple:** A cake turns out fine in your oven but burns in a friend's, because their oven runs hotter than the dial says.

### build container (Docker build image)
**Meaning:** A container image holding the exact compiler, libraries and tools a project needs, used to run builds. Developers and CI get the same environment, as long as the image is pinned to a specific version or digest.
**Usage:** "Don't install the toolchain locally, just build inside the build container."
**Related:** Dockerfile multi-stage build, works on my machine, build agent (build machine, CI runner), reproducible build
**Plain:** It is a sealed, ready-prepared workspace with all the building tools in it, identical for everyone.
**Simple:** A mobile workshop with every tool in its place. Wherever you park it, you work with the same equipment.

### Dockerfile multi-stage build
**Meaning:** A Dockerfile with several FROM stages, where one image with compilers builds the software and a later, smaller image copies in only the results. The final image is smaller and does not carry source code or build tools.
**Usage:** "Use a multi-stage build so the production image doesn't ship the whole compiler."
**Related:** build container (Docker build image), container image, base image, static linking
**Plain:** The program is built in one well-equipped box, and only the finished product is moved into a lean box for use.
**Simple:** A table is made in a carpentry shop, and only the table is delivered to your home, not the saws and sawdust.

### SOURCE_DATE_EPOCH
**Meaning:** An environment variable holding a Unix timestamp that cooperating build tools use instead of the current time when they embed dates. Setting it, often to the last commit time, helps two builds of the same source give identical output.
**Usage:** "Set SOURCE_DATE_EPOCH from the commit date so the package hashes match."
**Related:** reproducible build, build number (version stamping), predefined macro (__FILE__, __LINE__, _WIN32), checksum
**Plain:** It is a fixed date you hand to the build, so the finished files don't differ just because they were made at another moment.
**Simple:** Stamping documents with the date of the contract, not the date you photocopy it, so all copies look alike.

### SLSA (Supply-chain Levels for Software Artifacts)
**Meaning:** A framework of levels that describes how well a build process is protected against tampering. It centers on provenance, a record of which source, builder and steps produced an artifact, with higher levels requiring stronger guarantees about that record.
**Usage:** "To reach the next SLSA level our builds need signed provenance from the CI platform."
**Related:** provenance, reproducible build, software supply chain, code signing
**Plain:** SLSA is a rating scheme for how trustworthy the making of a piece of software was, including whether you can prove where it came from.
**Simple:** Like a food label that traces which farm and factory the product passed through, with stricter labels checked more carefully.

### distcc and Incredibuild
**Meaning:** Tools that spread compilation across several machines on a network. distcc is an open source wrapper for C and C++ compilers, and Incredibuild is a commercial product for distributing builds. Both help large projects when local cores are not enough.
**Usage:** "With distcc the office machines chip in and the full rebuild is far shorter."
**Related:** make -j (parallel jobs), build cache, build time (slow builds), translation unit
**Plain:** These tools let other computers help compile your program, so the work finishes sooner.
**Simple:** Friends each take home a stack of envelopes to stuff, and you collect them all for one mailing.

### Turborepo and Nx
**Meaning:** Task runners for repositories holding many packages, common in JavaScript and TypeScript. They understand which projects depend on which, run only affected tasks, run them in parallel and reuse cached results locally or from a shared cache.
**Usage:** "Nx only rebuilt the two packages I touched and took the rest from cache."
**Related:** monorepo, build cache, dependency graph, npm, pnpm and Yarn
**Plain:** When many small projects live in one place, these tools redo only the work that a change actually affects.
**Simple:** Repainting only the room you scratched, not the whole house, while the other rooms stay as they were.

### response file (@file)
**Meaning:** A text file of command-line arguments that a compiler or linker reads when given @ followed by the file name. Build tools use it when hundreds of paths and flags would exceed the system's command length limit.
**Usage:** "The link command is too long on Windows, turn on response files."
**Related:** linker, build tool (build system), VERBOSE=1 (verbose build output), command line
**Plain:** Instead of typing a very long list of options into a command, you put them in a file and point the program to it.
**Simple:** Rather than reading a hundred names over the phone, you send a sheet and say 'use this list'.

### build number (version stamping)
**Meaning:** A counter, commit hash or similar identifier written into a binary during the build. With it, a crash report or bug can be traced to the exact source and debug symbols that produced the file.
**Usage:** "Which build number is in that crash report? I need the matching symbols."
**Related:** debug info (debug symbols), semantic versioning (SemVer), SOURCE_DATE_EPOCH, core dump (crash dump)
**Plain:** Every built copy of a program gets a label, so you can later find out exactly which code it was made from.
**Simple:** The batch code on a yogurt pot lets the dairy find the day and machine that made it.

### VERBOSE=1 (verbose build output)
**Meaning:** A switch that makes many Makefile based builds, including CMake's generated Makefiles, print the full compiler and linker commands instead of short progress lines. Other tools have their own option, such as -v for Ninja.
**Usage:** "Run make VERBOSE=1 and check whether the include path is really passed."
**Related:** Makefile, CMake generator (-G), response file (@file), make variables (CC, CXX, CFLAGS)
**Plain:** This setting makes the build show every command it runs, which helps you find out why something goes wrong.
**Simple:** Asking for an itemized bill instead of just the total, so you can spot the wrong line.

### -ftime-trace (ClangBuildAnalyzer)
**Meaning:** A Clang option that writes a JSON timeline per compiled file showing time spent on headers, templates and optimization. ClangBuildAnalyzer combines these files into a summary of the most expensive parts of a whole build.
**Usage:** "Build with -ftime-trace, I bet one template header eats half the time."
**Related:** build time (slow builds), header dependency hell (include explosion), template instantiation, precompiled header
**Plain:** This makes the compiler keep a stopwatch log of where its time goes, so you know what to speed up.
**Simple:** Wearing a step tracker for a day shows which errands took the most walking.

### glob (source globbing)
**Meaning:** Selecting source files with a wildcard pattern such as src/*.cpp instead of listing them. It is handy, but some build systems, CMake among them, may not notice added or removed files until they are reconfigured.
**Usage:** "We glob the sources, so rerun CMake after adding a file."
**Related:** CMakeLists.txt, Makefile, wildcard, incremental build
**Plain:** Instead of naming each file, you tell the build to take all files that match a pattern. New files can be missed.
**Simple:** A guest list saying 'everyone in the choir', written down once, leaves out whoever joins the choir later.

### Visual Studio Build Tools
**Meaning:** A Microsoft download with the MSVC compiler, linker, MSBuild and related SDK components, without the Visual Studio editor. It is used on build servers and by tools that need to compile native code on Windows.
**Usage:** "The pip install fails on Windows because the Visual Studio Build Tools aren't there."
**Related:** Developer Command Prompt (vcvarsall), MSBuild, build agent (build machine, CI runner), Xcode Command Line Tools
**Plain:** This is the set of Microsoft programs that turn code into Windows software, without the large editing application.
**Simple:** Buying just the engine workshop without the showroom, because you only need to get the work done.

### Developer Command Prompt (vcvarsall)
**Meaning:** A Windows shell in which environment variables such as PATH, INCLUDE and LIB are already set for the Microsoft toolchain. The vcvarsall.bat script sets them up for a chosen target architecture in an ordinary console.
**Usage:** "cl isn't found because you're not in the Developer Command Prompt."
**Related:** Visual Studio Build Tools, PATH (compiler lookup), command not found (compiler not installed), cross compiler
**Plain:** It is a special command window on Windows that already knows where Microsoft's building tools are.
**Simple:** A workbench where the tools are already laid out, instead of a table where you first have to fetch them.

### PATH (compiler lookup)
**Meaning:** The environment variable listing the folders searched when you type a command such as gcc or clang. The first match wins, so the order decides which of several installed compilers a build uses.
**Usage:** "An old gcc comes first in your PATH, check with which gcc."
**Related:** command not found (compiler not installed), make variables (CC, CXX, CFLAGS), toolchain, environment variable
**Plain:** PATH is the list of places the computer looks for a program when you only type its name.
**Simple:** You search the kitchen drawer, then the hall cupboard, and take the first pair of scissors you find.

### setuptools and scikit-build-core
**Meaning:** Two Python build backends that turn a project into installable packages. setuptools is the long-standing general one and can compile C extensions, while scikit-build-core drives CMake to build native extensions.
**Usage:** "Our extension already has CMake files, so we switched to scikit-build-core."
**Related:** pyproject.toml, wheel, CMakeLists.txt, prebuilt binary
**Plain:** These tools package Python code so others can install it, including any parts written in faster languages such as C.
**Simple:** Two packing services: one does everyday parcels, the other specializes in bulky machinery that needs assembly first.

### build matrix (CI matrix)
**Meaning:** A CI setup that runs the same job for every combination of chosen values, such as operating system, compiler and build type. It finds platform-specific breakage, at the cost of many more jobs.
**Usage:** "Only the Windows plus Clang cell of the build matrix is failing."
**Related:** continuous integration build (CI build), build agent (build machine, CI runner), cross compiler, portability
**Plain:** The same code is built and tested on a whole grid of different setups, to make sure it works on all of them.
**Simple:** Trying a new recipe in a gas oven and an electric oven, each with two kinds of flour: four bakes in total.

### bundler loader and plugin
**Meaning:** The two common ways to extend a JavaScript bundler. A loader or transform converts individual files, such as compiling TypeScript, while a plugin hooks into the wider build to emit files, change output or resolve imports. Exact terms vary by tool.
**Usage:** "A loader handles the SVG import, but generating the HTML file needs a plugin."
**Related:** Webpack, Rollup, Vite, SWC
**Plain:** These are add-ons for the tool that packs a website's files. One kind converts single files, the other changes the packing process itself.
**Simple:** One helper translates each letter before it goes in the box, another decides how all boxes are labeled and sealed.

### building software (build, compiling a project)
**Meaning:** Turning source files and dependencies into something runnable or shippable. Depending on the project it includes code generation, compiling, linking, bundling, copying resources and packaging, normally driven by one command.
**Usage:** "Pull the latest changes and do a fresh build before you report the bug."
**Related:** compiler, linker, build tool (build system), artifact
**Plain:** Building means turning the text programmers wrote into a program people can actually run.
**Simple:** Flour, eggs and a written recipe are not a cake yet. Building is everything between them and the cake on the plate.

### build tool (build system)
**Meaning:** A program that reads a description of targets and dependencies, works out which steps are out of date and runs them in a valid order. Make, Ninja, Gradle and Cargo are examples.
**Usage:** "Which build tool does this repo use? I see both a Makefile and Gradle files."
**Related:** dependency graph, incremental build, topological sort (build order), Makefile
**Plain:** A build tool is the organizer that runs all the steps needed to make a program, and skips the ones already done.
**Simple:** A kitchen manager who knows the sauce comes before the plating and doesn't remake stock that is still fresh.
