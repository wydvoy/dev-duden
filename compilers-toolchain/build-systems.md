### build graph (dependency graph)
**Meaning:** A directed acyclic graph of targets and their dependencies used to decide what must be built and in what order.
**Usage:** "the build graph shows why this archive rebuilds every time."
**Related:** target, dependency, topological sort

### build target
**Meaning:** A named unit of output such as an executable, library, test, or generated file that the build system knows how to produce.
**Usage:** "build the install target before packaging."
**Related:** rule, output, dependency

### build rule
**Meaning:** A declaration of how to transform inputs into an output, including the command to run.
**Usage:** "each object file has its own build rule."
**Related:** target, action, command

### build action
**Meaning:** A single concrete execution of a tool with declared inputs and outputs, the node the build system schedules.
**Usage:** "the action hash changes if any input file changes."
**Related:** rule, sandbox, caching

### dependency
**Meaning:** A prerequisite input that must exist and be current before a target's rule can run.
**Usage:** "the header is a dependency of every translation unit."
**Related:** build graph, dependency tracking, input

### dependency tracking
**Meaning:** Recording which inputs each output was built from so later changes trigger exactly the affected rebuilds.
**Usage:** "dependency tracking found the generated header the build missed."
**Related:** incremental build, timestamp, content hash

### incremental build
**Meaning:** A build that reuses previous outputs and only rebuilds what changed since the last successful run.
**Usage:** "the incremental build only recompiled the edited file."
**Related:** dependency tracking, caching, timestamp

### clean build
**Meaning:** A build from scratch with no previous outputs, used to verify reproducibility and catch hidden dependencies.
**Usage:** "run a clean build in CI to catch missing dependencies."
**Related:** incremental build, hermetic build, from-scratch build

### rebuild
**Meaning:** Re-running a target's rule because at least one input is newer or different than its output.
**Usage:** "touching the header forces a rebuild of its dependents."
**Related:** incremental build, dependency, stale output

### stale output
**Meaning:** A build artifact whose recorded inputs no longer match its current inputs and therefore cannot be trusted.
**Usage:** "the stale output was deleted so the rule re-ran."
**Related:** rebuild, dependency tracking, cache

### timestamp-based rebuild
**Meaning:** Detecting change by comparing modification times of inputs and outputs.
**Usage:** "timestamp-based rebuild misses changes made in the same second."
**Related:** incremental build, dependency tracking, content hash

### content-hash based rebuild
**Meaning:** Detecting change by hashing input contents rather than relying on modification times.
**Usage:** "content-hash rebuilds avoid clock skew problems across machines."
**Related:** hashing, caching, hermetic build

### build cache
**Meaning:** A store of previously built outputs keyed by input hashes that can be reused instead of recompiling.
**Usage:** "the build cache turned a full rebuild into a five-second restore."
**Related:** compiler caching, ccache, artifact cache

### artifact cache
**Meaning:** A content-addressed store for build outputs shared across machines and CI workers.
**Usage:** "the artifact cache is keyed by the action hash."
**Related:** build cache, remote cache, CAS

### compiler caching (ccache-style)
**Meaning:** Caching preprocessed or compiled output per compiler invocation so identical units are not recompiled.
**Usage:** "compiler caching made switching branches nearly instant."
**Related:** ccache, build cache, preprocessed output

### content-addressed storage (CAS)
**Meaning:** Storage where objects are retrieved by the hash of their contents rather than by name.
**Usage:** "outputs are stored in content-addressed storage by digest."
**Related:** artifact cache, hash, deduplication

### remote execution
**Meaning:** Running build actions on remote workers instead of the local machine, coordinated by a scheduler.
**Usage:** "remote execution parallelizes the firmware build across the fleet."
**Related:** action, sandbox, distributed build

### distributed build
**Meaning:** Spreading compilation and actions across many machines to shorten wall-clock build time.
**Usage:** "a distributed build cuts the monorepo compile to minutes."
**Related:** remote execution, parallelism, scheduler

### parallel build
**Meaning:** Executing independent actions concurrently to use multiple cores or workers.
**Usage:** "the parallel build saturated all cores after the graph was fixed."
**Related:** jobserver, concurrency, build graph

### jobserver
**Meaning:** A coordination mechanism that limits total parallel jobs across nested make or compiler invocations.
**Usage:** "the jobserver stopped the inner builds from oversubscribing the machine."
**Related:** parallel build, token, load average

### hermetic build
**Meaning:** A build that depends only on declared inputs and runs in an isolated environment with pinned tools and no ambient state.
**Usage:** "a hermetic build reproduces byte-for-byte on any machine."
**Related:** reproducibility, sandbox, toolchain pinning

### reproducible build
**Meaning:** A build whose outputs are bit-for-bit identical when given identical inputs, regardless of path or time.
**Usage:** "the reproducible build strips timestamps from the archive."
**Related:** hermetic build, deterministic, build-id

### deterministic build
**Meaning:** A build with no sources of variation such as random ordering, timestamps, or absolute paths.
**Usage:** "sort the file list to keep the build deterministic."
**Related:** reproducible build, ordering, timestamps

### sandbox (build sandbox)
**Meaning:** An isolated execution environment with only declared inputs visible, preventing accidental host dependencies.
**Usage:** "the sandbox blocked reads of undeclared files."
**Related:** hermetic build, action, isolation

### toolchain
**Meaning:** The pinned set of compiler, linker, assembler, standard library, and supporting tools used for a build.
**Usage:** "pin the toolchain version so CI matches local builds."
**Related:** toolchain file, sysroot, cross-compilation

### toolchain file
**Meaning:** A configuration file declaring the compiler, linker, sysroot, and flags for a build, often used in cross-compilation.
**Usage:** "pass the toolchain file for the ARM cross build."
**Related:** CMake toolchain file, cross-compilation, sysroot

### sysroot
**Meaning:** A directory rooted at the target system's filesystem, holding its headers, libraries, and binaries for cross builds.
**Usage:** "point the compiler at the sysroot for the target."
**Related:** cross-compilation, toolchain file, target root

### cross-compilation
**Meaning:** Building a binary for a target platform different from the host that runs the compiler.
**Usage:** "cross-compilation produces the board image on a laptop."
**Related:** sysroot, toolchain file, target triple

### build configuration
**Meaning:** The chosen combination of options that parameterizes a build, such as debug or release, target CPU, and sanitizers.
**Usage:** "the debug configuration keeps symbols and disables optimizations."
**Related:** configuration, variant, presets

### configure step
**Meaning:** The phase that probes the environment and generates concrete build files from templates.
**Usage:** "the configure step detected the library and chose the flags."
**Related:** generated build files, CMake, meson

### generated build files
**Meaning:** Build descriptions produced by a generator tool, such as Makefiles or ninja files, from a higher-level configuration.
**Usage:** "regenerate the build files after adding a source file."
**Related:** configure step, generator, meta-build system

### meta-build system
**Meaning:** A system that generates build files for another build tool, abstracting platform differences.
**Usage:** "the meta-build system emits both makefiles and project files."
**Related:** CMake, generated build files, configure step

### Makefile
**Meaning:** A make-family build description declaring targets, prerequisites, and recipes with tab-indented commands.
**Usage:** "the Makefile encodes the object dependencies by hand."
**Related:** make, rule, timestamp

### make (GNU make)
**Meaning:** The classic timestamp-driven build tool executing recipes from Makefiles and built-in rules.
**Usage:** "run make with parallel jobs for the library."
**Related:** Makefile, incremental build, rule

### ninja
**Meaning:** A small, fast build executor driven by generated build.ninja files and a dependency graph, emphasizing speed over features.
**Usage:** "ninja rebuilds only the actions whose inputs changed."
**Related:** build graph, generated build files, action

### CMake
**Meaning:** A cross-platform meta-build system that configures projects and generates native build files such as makefiles or ninja files.
**Usage:** "CMake found the package and generated the ninja files."
**Related:** meta-build system, configure step, toolchain file

### Meson
**Meaning:** A meta-build system using a simple domain-specific language to configure projects and generate ninja files quickly.
**Usage:** "Meson configured the project in a couple of seconds."
**Related:** meta-build system, ninja, configure step

### Bazel (hermetic builds)
**Meaning:** A build system emphasizing hermetic, reproducible, content-addressed execution with remote caching across languages.
**Usage:** "Bazel cached the action remotely and skipped the compile."
**Related:** hermetic build, remote execution, action cache

### Buck (build system)
**Meaning:** A hermetic build system for large monorepos that parallelizes actions and shares a remote cache.
**Usage:** "Buck rebuilt only the affected cell in the monorepo."
**Related:** hermetic build, monorepo, remote execution

### SCons
**Meaning:** A Python-based build system that content-scans source files for dependencies and uses a Python configuration language.
**Usage:** "the SCons script reads the source tree to find dependencies."
**Related:** content scanning, Python, dependency tracking

### Waf
**Meaning:** A Python-based meta-build framework that generates build descriptions and runs configure and build phases.
**Usage:** "Waf's configure step probes the compiler capabilities."
**Related:** Python, configure step, meta-build system

### Premake
**Meaning:** A generator that writes project and solution files for multiple IDEs and build tools from Lua scripts.
**Usage:** "Premake generated the Visual Studio and gmake projects."
**Related:** generator, project files, Lua

### qmake (Qt build tool)
**Meaning:** A Qt-provided tool that generates makefiles from .pro project files.
**Usage:** "qmake regenerated the makefile for the Qt app."
**Related:** Makefile, generator, project file

### Autotools (autoconf/automake)
**Meaning:** A portable configure-and-make toolchain that probes features at configure time and emits portable makefiles.
**Usage:** "Autotools configure found the headers on the target system."
**Related:** configure step, make, portability

### build script (build.rs style)
**Meaning:** Executable configuration code run before compiling the main targets, typically generating code or probing the environment.
**Usage:** "the build script emitted the generated constants."
**Related:** code generation, configure step, codegen

### project file (.vcxproj/.csproj)
**Meaning:** An XML project description consumed by an IDE-integrated build system listing sources, settings, and targets.
**Usage:** "the project file lists every source the IDE compiles."
**Related:** MSBuild, IDE, generated build files

### MSBuild
**Meaning:** Microsoft's build engine executing XML project and solution files, with incremental and parallel support.
**Usage:** "MSBuild built the solution incrementally."
**Related:** project file, incremental build, Visual Studio

### solution file (.sln)
**Meaning:** A Visual Studio file grouping multiple projects and their build order and configurations.
**Usage:** "build the solution to compile all the projects."
**Related:** MSBuild, project file, configuration

### Gradle
**Meaning:** A JVM-ecosystem build system using Groovy or Kotlin scripts, dependency management, and task graphs.
**Usage:** "Gradle resolved the plugins and ran the test task."
**Related:** task graph, dependency management, JVM

### Maven
**Meaning:** A convention-driven build and dependency-management system for JVM projects using a pom.xml lifecycle.
**Usage:** "Maven ran the lifecycle phases up to package."
**Related:** lifecycle, dependency management, pom

### npm scripts (package scripts)
**Meaning:** Named commands in a JavaScript package manifest used as the project's build and test entry points.
**Usage:** "npm scripts run the bundler and the tests."
**Related:** package manager, task runner, lifecycle

### package manager (build integration)
**Meaning:** A tool fetching external dependencies and integrating them into the build graph with pinned versions.
**Usage:** "the package manager pins the exact library versions the build uses."
**Related:** lockfile, dependency, vendoring

### lockfile
**Meaning:** A generated file recording exact resolved dependency versions so builds are reproducible.
**Usage:** "commit the lockfile so everyone builds the same versions."
**Related:** package manager, reproducibility, pinning

### vendoring (vendored dependencies)
**Meaning:** Copying third-party dependencies' sources into the repository so builds need no network fetch.
**Usage:** "vendoring keeps the build working offline."
**Related:** hermetic build, package manager, offline build

### offline build
**Meaning:** A build that does not access the network, relying on vendored or cached dependencies.
**Usage:** "an offline build fails fast if a download is attempted."
**Related:** hermetic build, vendoring, sandbox

### incremental linking
**Meaning:** Linking only changed objects against previously linked output to shorten the link step.
**Usage:** "incremental linking cut the relink from minutes to seconds."
**Related:** linker, incremental build, object files

### unity build (jumbo build)
**Meaning:** Concatenating several source files into one translation unit to reduce repeated header inclusion and compile overhead.
**Usage:** "a unity build made the small library compile twice as fast."
**Related:** translation unit, preamble, compile time

### precompiled header (PCH)
**Meaning:** A pre-parsed header snapshot reused across translation units to skip repeated parsing.
**Usage:** "the precompiled header cut the parse time for every file."
**Related:** unity build, parsing, compile time

### module (C++20 modules / units)
**Meaning:** Compilable units with explicit interfaces that replace textual header inclusion.
**Usage:** "convert the header pair into a module interface unit."
**Related:** header unit, import, translation unit

### header unit
**Meaning:** A packaged legacy header compiled as a module so its declarations are shared efficiently.
**Usage:** "import the standard headers as header units."
**Related:** module, import, precompiled header

### build variant (configuration)
**Meaning:** One selectable combination of build options such as debug, release, or release-with-debug-info.
**Usage:** "ship the release variant but keep its symbols."
**Related:** configuration, optimization level, debug info

### build preset (CMake presets)
**Meaning:** A named, shareable configuration of generator, toolchain, cache variables, and environment settings.
**Usage:** "the CI preset mirrors the developer preset."
**Related:** CMake, configuration, toolchain file

### generator expression
**Meaning:** A build-system expression evaluated per configuration to choose sources, flags, or paths conditionally.
**Usage:** "the generator expression picks the debug library suffix."
**Related:** CMake, configuration, conditional

### conditional source selection
**Meaning:** Choosing which sources or libraries join a target based on configuration or platform.
**Usage:** "conditional source selection excludes the Windows files on Linux."
**Related:** configuration, target, platform

### target platform (host vs target)
**Meaning:** The distinction between the machine running the build (host) and the machine the output runs on (target).
**Usage:** "host tools must not link against the target sysroot."
**Related:** cross-compilation, sysroot, toolchain

### host tool
**Meaning:** A build-time executable compiled for the host machine, such as a code generator, even in cross builds.
**Usage:** "build the code generator as a host tool for the cross build."
**Related:** cross-compilation, code generation, target

### build step (task)
**Meaning:** A named unit of work in a task-graph build system, the equivalent of a rule with inputs and outputs.
**Usage:** "the codegen build step runs before compilation."
**Related:** task graph, action, rule

### task graph
**Meaning:** The scheduling graph of tasks in task-based build systems, resolved by declared dependencies.
**Usage:** "the task graph orders packaging after the tests."
**Related:** build graph, task, dependency

### lifecycle phase (Maven/npm)
**Meaning:** An ordered sequence of named stages, where running a later phase runs all earlier ones.
**Usage:** "the verify lifecycle phase runs tests before packaging."
**Related:** Maven, task graph, phases

### build pipeline (CI pipeline)
**Meaning:** The automated sequence of configure, build, test, and publish stages run on every change.
**Usage:** "the build pipeline fails if the artifact is not reproducible."
**Related:** continuous integration, artifact, publish

### artifact (build output)
**Meaning:** A produced file or bundle retained for testing, signing, or distribution.
**Usage:** "upload the artifact with its checksum manifest."
**Related:** build target, package, checksum

### packaging (build packaging)
**Meaning:** Assembling artifacts and resources into an installable or distributable bundle.
**Usage:** "packaging signed the bundle before upload."
**Related:** artifact, installer, bundle

### bundle (app bundle)
**Meaning:** A directory package grouping executable, libraries, resources, and metadata as one distributable unit.
**Usage:** "the app bundle carries its own libraries."
**Related:** packaging, artifact, framework

### framework (Apple framework)
**Meaning:** A bundle combining a shared library with headers and resources under a versioned directory layout.
**Usage:** "link against the framework bundle for its headers."
**Related:** bundle, dylib, module map

### module map
**Meaning:** A Clang description mapping a framework's headers to modules for import.
**Usage:** "the module map exposes the public headers as one module."
**Related:** framework, module, Clang

### build log
**Meaning:** The recorded output of a build invocation, including commands, warnings, and timings.
**Usage:** "the build log shows which action failed first."
**Related:** diagnostics, CI, logging

### build timing (build profile)
**Meaning:** Per-action durations used to find bottlenecks in a build.
**Usage:** "the build profile blamed one huge translation unit."
**Related:** build log, optimization, bottleneck

### critical path (build)
**Meaning:** The longest chain of dependent actions determining the minimum possible build time.
**Usage:** "the critical path runs through the code generator."
**Related:** build graph, parallel build, bottleneck

### bottleneck action
**Meaning:** The action on the critical path taking the longest, limiting parallel speedup.
**Usage:** "split the bottleneck action to shorten the build."
**Related:** critical path, parallel build, optimization

### build scaling (monorepo scaling)
**Meaning:** Keeping build times acceptable as the repository grows through caching, remote execution, and finer-grained targets.
**Usage:** "build scaling is why the monorepo moved to remote caching."
**Related:** monorepo, caching, remote execution

### monorepo build
**Meaning:** Building many interdependent projects from one repository with shared targets and a unified graph.
**Usage:** "a monorepo build rebuilds only the affected targets."
**Related:** build graph, incremental build, cell

### cell (Buck target cell)
**Meaning:** A top-level partition of a monorepo build space, such as fbcode or fbobjc cells in Buck.
**Usage:** "the target lives in another cell and is referenced by its path."
**Related:** monorepo, Buck, target

### target pattern (bazel query pattern)
**Meaning:** A query expression selecting sets of targets such as //app/... for recursive matching.
**Usage:** "the target pattern builds every library under the app directory."
**Related:** query, recursion, build graph

### build query (bazel query)
**Meaning:** A graph query over targets and dependencies, such as asking what depends on a library.
**Usage:** "run a build query to find everything that depends on the header."
**Related:** reverse dependency, build graph, rdeps

### reverse dependencies (rdeps)
**Meaning:** The set of targets that directly or transitively depend on a given target.
**Usage:** "the rdeps of the crypto library are the services to retest."
**Related:** build query, dependency, impact analysis

### impacted targets (affected targets)
**Meaning:** Targets whose transitive inputs intersect a change and therefore need rebuilding or retesting.
**Usage:** "compute the impacted targets from the changed files."
**Related:** dependency tracking, rdeps, incremental build

### changed-files detection (CI)
**Meaning:** Determining which files a commit or pull request touched to scope the build and tests.
**Usage:** "changed-files detection limited CI to the affected modules."
**Related:** impacted targets, CI, diff

### build invalidation
**Meaning:** Discarding cached results whose inputs no longer match the recorded action key.
**Usage:** "touching the compiler flags invalidates the whole cache."
**Related:** cache key, action hash, rebuild

### action key (cache key)
**Meaning:** The hash of an action's command, inputs, and environment used to look up cached outputs.
**Usage:** "the action key includes the compiler version."
**Related:** content hash, build cache, invalidation

### environment variables in builds
**Meaning:** Ambient variables such as PATH or flags names that can silently change build behavior and break hermeticity.
**Usage:** "undeclared environment variables made the build non-hermetic."
**Related:** hermetic build, configuration, reproducibility

### build isolation
**Meaning:** Running a build with controlled environment and inputs so results do not depend on the host shell.
**Usage:** "build isolation runs with a clean environment."
**Related:** sandbox, hermetic build, venv

### virtual environment (build venv)
**Meaning:** An isolated Python environment with pinned packages for building a project.
**Usage:** "create a virtual environment so builds are reproducible."
**Related:** build isolation, pinning, packaging

### interpreter selection (build Python)
**Meaning:** Choosing which Python executable a build uses, affecting available packages and native extensions.
**Usage:** "the interpreter selection failed because the pinned version was missing."
**Related:** toolchain, virtual environment, configuration

### native extension build
**Meaning:** Compiling a language module with a C or C++ core that must match the target interpreter ABI.
**Usage:** "the native extension build needs the matching interpreter headers."
**Related:** ABI, interpreter, wheel

### wheel (Python wheel)
**Meaning:** A built binary distribution format for Python packages containing the compiled module and metadata.
**Usage:** "upload the wheel for each supported platform."
**Related:** sdist, packaging, native extension

### sdist (source distribution)
**Meaning:** A source-form package tarball that builds the project from source on installation.
**Usage:** "the sdist includes the generated build files."
**Related:** wheel, packaging, source release

### build backend (PEP 517)
**Meaning:** The pluggable component a Python frontend calls to build wheels and sdists.
**Usage:** "the build backend is declared in the project configuration."
**Related:** PEP 517, frontend, wheel

### build frontend
**Meaning:** The tool that provisions an isolated environment and delegates building to a backend.
**Usage:** "the build frontend installs the backend in a clean venv."
**Related:** build backend, isolation, PEP 517

### esbuild-style bundling
**Meaning:** Fast JavaScript/TypeScript transpilation and bundling that produces optimized outputs and source maps.
**Usage:** "esbuild-style bundling keeps the dev loop fast."
**Related:** bundler, transpile, source map

### bundler (JS bundler)
**Meaning:** A tool merging modules and assets into one or more optimized output bundles.
**Usage:** "the bundler tree-shakes dead exports from the output."
**Related:** module graph, tree shaking, code splitting

### tree shaking
**Meaning:** Removing unused exports from a bundle by analyzing the module graph.
**Usage:** "tree shaking dropped the unused library code from the bundle."
**Related:** bundler, dead code elimination, module graph

### code splitting
**Meaning:** Emitting a bundle as multiple chunks loaded on demand, often per route or feature.
**Usage:** "code splitting defers the heavy chart chunk."
**Related:** bundler, lazy loading, chunk

### chunk (bundle chunk)
**Meaning:** One output file of a bundler, produced for an entry point or a split boundary.
**Usage:** "the admin chunk loads only for admins."
**Related:** code splitting, bundler, entry point

### module graph (bundler)
**Meaning:** The graph of import relationships the bundler traverses to build outputs.
**Usage:** "a cycle in the module graph bloats the bundle."
**Related:** bundler, dependency, cycle

### transpiler
**Meaning:** A source-to-source compiler converting one language level to another, such as TypeScript to JavaScript.
**Usage:** "the transpiler downlevels the syntax for older browsers."
**Related:** source-to-source, lowering, source map

### minification
**Meaning:** Rewriting output to remove whitespace, shorten identifiers, and shrink size for distribution.
**Usage:** "minification halves the shipped bundle size."
**Related:** bundler, mangling, optimization

### name mangling (minifier)
**Meaning:** Renaming local identifiers to short generated names during minification.
**Usage:** "name mangling rewrote the locals to single letters."
**Related:** minification, bundler, scope

### watch mode (build watch)
**Meaning:** A build mode that watches sources and rebuilds automatically after each change.
**Usage:** "watch mode re-bundles after every save."
**Related:** incremental build, file watcher, dev server

### file watcher
**Meaning:** A component reporting filesystem changes to trigger rebuilds, debounced to avoid partial writes.
**Usage:** "the file watcher fired twice for one save."
**Related:** watch mode, incremental build, debounce

### dev server (build server)
**Meaning:** A local server serving the app with hot reloading after each rebuild.
**Usage:** "the dev server reloads the page after each bundle."
**Related:** watch mode, bundler, hot module replacement

### hot module replacement (HMR)
**Meaning:** Updating modules in a running page without a full reload during development.
**Usage:** "hot module replacement kept the form state while editing."
**Related:** dev server, bundler, watch mode

### daemonized build (build server)
**Meaning:** A long-running build process that keeps state and caches between invocations for faster incremental builds.
**Usage:** "the daemonized build answered the second request instantly."
**Related:** incremental build, caching, daemon

### build daemon
**Meaning:** The background process implementing daemonized builds, holding parsed state and cached analyses.
**Usage:** "restart the build daemon after changing the plugin."
**Related:** daemonized build, caching, server

### remote build cache (CI cache)
**Meaning:** A shared cache across CI runs storing outputs so unchanged actions are restored instead of rerun.
**Usage:** "the remote build cache warmed every new CI worker."
**Related:** build cache, CI, action key

### artifact signing
**Meaning:** Cryptographically signing outputs so consumers can verify provenance and integrity.
**Usage:** "artifact signing proves the shipped binary came from CI."
**Related:** provenance, checksum, supply chain

### checksum (artifact checksum)
**Meaning:** A hash recorded with an artifact for integrity verification and cache keys.
**Usage:** "verify the artifact checksum before installing."
**Related:** hash, artifact, signing

### provenance (build provenance)
**Meaning:** The recorded history of inputs, tools, and steps that produced an artifact, often in an attestation.
**Usage:** "the provenance attestation lists the exact builder and sources."
**Related:** artifact signing, SLSA, audit

### SBOM (software bill of materials)
**Meaning:** An inventory of components and dependencies in a build artifact for security and licensing audits.
**Usage:** "publish an SBOM alongside the release artifact."
**Related:** provenance, dependency, inventory

### supply-chain security (build)
**Meaning:** Protecting the build pipeline against tampered tools, dependencies, and artifacts.
**Usage:** "supply-chain security is why builds are hermetic and signed."
**Related:** provenance, signing, hermetic build

### reproducible toolchain pinning
**Meaning:** Fixing exact compiler and tool versions, often via lockfiles and hashes, so builds repeat identically.
**Usage:** "toolchain pinning is in the lockfile every build reads."
**Related:** lockfile, hermetic build, reproducibility

### build-time code generation
**Meaning:** Generating sources during the build from schemas, templates, or data files.
**Usage:** "build-time code generation produces the parsers from the grammar."
**Related:** codegen, generated sources, build script

### generated sources
**Meaning:** Source files produced by tools during the build rather than checked in.
**Usage:** "generated sources must be regenerated before compilation."
**Related:** code generation, build script, artifacts

### build-time dependency (tool dependency)
**Meaning:** A tool or library needed only while building, distinct from a runtime dependency of the output.
**Usage:** "the code generator is a build-time dependency of the library."
**Related:** host tool, dependency, toolchain

### runtime dependency
**Meaning:** A library or file the produced program needs at execution time.
**Usage:** "the runtime dependency must ship next to the binary."
**Related:** shared library, packaging, loader

### build-time vs runtime configuration
**Meaning:** The separation between settings consumed by tools during the build and settings read when the program runs.
**Usage:** "the path is baked at build time, not read at runtime."
**Related:** configuration, embedding, constants

### embedding (build-time embedding)
**Meaning:** Baking data such as files or configuration into the binary at build time.
**Usage:** "embedding the certificate avoids a runtime file read."
**Related:** resources, constant pool, build-time

### resource embedding
**Meaning:** Including assets inside the executable or archive at build time via generated code or linker sections.
**Usage:** "resource embedding puts the shader in the binary."
**Related:** embedding, linker, section

### linker section for resources (incbin style)
**Meaning:** Placing embedded data in a named section emitted from an assembly include or generated object.
**Usage:** "the resource lives in its own linker section."
**Related:** resource embedding, section, object file

### post-build step
**Meaning:** A command run after the main outputs are produced, such as signing, stripping, or copying.
**Usage:** "a post-build step copies the DLL next to the executable."
**Related:** step, packaging, signing

### pre-build step
**Meaning:** A command run before compilation, such as generating headers or checking versions.
**Usage:** "the pre-build step stamped the version header."
**Related:** step, code generation, build script

### build failure (action failure)
**Meaning:** An action exiting nonzero, reported with its command and diagnostics and halting dependent actions.
**Usage:** "the build failure stopped at the failing compilation."
**Related:** error, diagnostics, build log

### build warning (compiler warning policy)
**Meaning:** A non-fatal diagnostic treated as a failure by policy in strict builds.
**Usage:** "warnings as errors turned one warning into a build failure."
**Related:** diagnostics, -Werror, policy

### dirty flag (build system)
**Meaning:** A marker that a target's output is out of date and needs rebuilding.
**Usage:** "the dirty flag was set when the header changed."
**Related:** rebuild, stale output, dependency tracking

### target family (bazel)
**Meaning:** A set of related targets generated from one macro definition, such as aliases per platform.
**Usage:** "the macro emitted a target family for each platform."
**Related:** macro, Bazel, alias

### build macro
**Meaning:** A reusable function in a build description language expanding into multiple targets and rules.
**Usage:** "the build macro adds the tests and the library together."
**Related:** target family, Starlark, rules

### Starlark
**Meaning:** The restricted Python-like language Bazel uses for build and rule definitions.
**Usage:** "Starlark macros generate the per-language targets."
**Related:** Bazel, build macro, rule

### BUILD file
**Meaning:** A Bazel or Buck file declaring targets and their dependencies in a directory.
**Usage:** "add the new library to the BUILD file."
**Related:** Bazel, target, cell

### WORKSPACE (bazel workspace)
**Meaning:** The root definition of a Bazel workspace declaring external repositories and toolchains.
**Usage:** "declare the external repository in the WORKSPACE file."
**Related:** Bazel, toolchain, external dependency

### external repository (declared dependency)
**Meaning:** Third-party code fetched or referenced from outside the workspace with a pinned version.
**Usage:** "the external repository is fetched by its recorded hash."
**Related:** WORKSPACE, pinning, vendoring

### repository rule
**Meaning:** A Bazel rule that downloads and materializes an external repository during setup.
**Usage:** "the repository rule fetched the compiler archive by hash."
**Related:** external repository, WORKSPACE, fetch

### toolchain resolution
**Meaning:** Selecting which concrete toolchain satisfies a registered toolchain type for a target platform.
**Usage:** "toolchain resolution picked the hermetic compiler for Linux."
**Related:** toolchain, Bazel, registration

### registered toolchain
**Meaning:** A toolchain declared available for a platform so the build system can select it automatically.
**Usage:** "register the toolchain once for all targets."
**Related:** toolchain resolution, registration, platform

### platform definition (target platform)
**Meaning:** A description of target constraints such as CPU, OS, and ABI that toolchains and flags attach to.
**Usage:** "the platform definition carries the CPU and OS constraints."
**Related:** target platform, toolchain resolution, constraints

### constraint setting
**Meaning:** A Bazel concept grouping allowed platform values, such as CPU architectures or operating systems.
**Usage:** "each constraint setting lists its allowed values."
**Related:** platform definition, constraints, Bazel

### constraint value
**Meaning:** One permissible value of a constraint setting, for example x86_64 or linux.
**Usage:** "the constraint value encodes the required CPU."
**Related:** constraint setting, platform, Bazel

### transition (build transition)
**Meaning:** A rule modifying a target's configuration, such as changing platform for a dependency.
**Usage:** "the transition builds the code generator for the host platform."
**Related:** configuration, host tool, platform

### exec platform
**Meaning:** The platform describing where build actions execute, as opposed to the target platform of outputs.
**Usage:** "the exec platform is the CI machine, not the board."
**Related:** transition, host, target platform

### target platform (config)
**Meaning:** The platform description for the artifacts being produced, driving toolchain and flag selection.
**Usage:** "the target platform selects the cross compiler."
**Related:** exec platform, transition, configuration

### configuration split transition
**Meaning:** A transition that splits one dependency into multiple configurations, typically per platform or mode.
**Usage:** "the split transition builds one copy per platform."
**Related:** transition, configuration, multi-platform

### alias target
**Meaning:** A target that redirects to another target, often choosing between variants by configuration.
**Usage:** "the alias target picks the platform library."
**Related:** target, Bazel, configuration