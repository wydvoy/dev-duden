# Platform SDKs

### platform SDK (software development kit)
**Meaning:** The platform holder's package of libraries, tools, headers, samples and documentation for building console software. It is versioned, licensed and usually tied to specific hardware and firmware.
**Usage:** "Upgrade the platform SDK only after the build farm passes with the old version."
**Related:** toolchain, system libraries, API versioning, licence agreement

### SDK structure
**Meaning:** The layout of a platform SDK into target libraries, host tools, samples, headers and documentation. Structure matters because game code links target libraries but runs tools on the PC host.
**Usage:** "Keep platform-specific headers behind our abstraction; never include SDK headers in shared code."
**Related:** platform SDK, target libraries, host tools, abstraction layer

### system library (OS library)
**Meaning:** A supplied library implementing console operating-system services such as files, memory, threads, networking and graphics. Games link these instead of using a general-purpose desktop OS.
**Usage:** "Use the system library allocator, not malloc, if you want memory accounted to the game process."
**Related:** platform SDK, OS services, memory model, linking

### first-party middleware
**Meaning:** Libraries written or endorsed by the platform holder for common needs such as video codecs, networking, physics helpers or UI. They are tested against the SDK but still need game-side integration testing.
**Usage:** "The first-party middleware handles entitlement checks, but our wrapper caches failures."
**Related:** platform SDK, third-party middleware, system libraries, integration

### third-party middleware (platform middleware)
**Meaning:** Commercial or open-source libraries adapted for the console SDK, such as engines, renderers and audio tools. Middleware exposes platform differences that games inherit even when hidden.
**Usage:** "Third-party middleware abstracts the PC port, but its console backend still needs profiling."
**Related:** game engine, abstraction layer, platform SDK, porting

### target libraries
**Meaning:** Prebuilt libraries that run on the console, linked into the game executable or loaded as modules. They must match the SDK version, architecture and calling conventions of the target.
**Usage:** "A target library built against the old SDK will not link with the new headers."
**Related:** SDK structure, linking, platform SDK, ABI

### host tools
**Meaning:** PC programs supplied with the SDK for building assets, packaging, deploying and profiling. Host tools run on the workstation, never on the console itself.
**Usage:** "Run the host tools asset validator before packaging, or the console build will be rejected."
**Related:** SDK structure, asset pipeline, packaging tools, target manager

### shader compiler (platform shader compiler)
**Meaning:** The tool translating shader source into console GPU bytecode for a specific shader model and architecture. Compiler version and optimisation flags affect performance and correctness.
**Usage:** "The new shader compiler reordered our math and exposed a precision bug."
**Related:** shader model, GPU bytecode, toolchain, performance

### asset compiler (asset cooker, content builder)
**Meaning:** A host tool converting source assets into packed, optimised, console-ready data. It handles compression, alignment, streaming metadata and platform content limits.
**Usage:** "The asset compiler rejects textures that exceed the console's maximum dimension."
**Related:** host tools, cooking, packaging, streaming

### cooking (content cooking)
**Meaning:** Transforming authored assets into the binary format the console loads at runtime. Cooked data is platform-specific even when source assets are shared across platforms.
**Usage:** "Cook the console assets separately; the PC cooked format will not load on the kit."
**Related:** asset compiler, platform conversion, packaging, build pipeline

### packaging tool (package builder)
**Meaning:** A host tool assembling game code and cooked assets into an installable console package. It applies manifest data, signing options and content layout rules.
**Usage:** "Run the packaging tool in clean mode so stale files do not enter the submission."
**Related:** host tools, package format, signing, store packaging

### deployment tool
**Meaning:** An SDK utility that installs a package onto a devkit or testkit and launches it. It may support incremental deployment, rebooting and log capture.
**Usage:** "The deployment tool left the previous version running, so reboot the kit first."
**Related:** target manager, deployment, devkit, package

### profiling tools (performance analyser)
**Meaning:** SDK instruments measuring CPU, GPU, memory, storage and network behaviour on target hardware. Console profilers report fixed-budget usage that PC tools cannot infer.
**Usage:** "Open the capture in the profiling tools and sort GPU passes by duration."
**Related:** platform graphics, hardware budgets, performance counters, devkit

### crash analysis tool (crash viewer)
**Meaning:** A host tool that opens console crash dumps with symbol files and shows stacks, threads and registers. It is the standard path from on-kit failure to source line.
**Usage:** "Load the dump into the crash analysis tool before assigning the bug."
**Related:** crash dump, symbol file, remote debugging, diagnostics

### API versioning (SDK versioning)
**Meaning:** The scheme by which a platform evolves SDK APIs across releases without breaking shipped games. Version numbers signal compatibility, deprecations and required firmware.
**Usage:** "That API changed name in the latest SDK versioning pass, so update the wrapper once."
**Related:** platform SDK, deprecation, backward compatibility, firmware

### SDK release (SDK version)
**Meaning:** A numbered, tested release of platform libraries and tools for a defined console generation. Studios pin a release per project and milestone rather than tracking latest blindly.
**Usage:** "Pin the SDK release in the project manifest so every build machine matches."
**Related:** API versioning, toolchain pairing, compatibility, release notes

### toolchain pairing (SDK/toolchain pairing)
**Meaning:** The requirement that a specific SDK release works with particular compiler, linker and host-tool versions. Mixing generations causes opaque link, ABI or packaging failures.
**Usage:** "Toolchain pairing forbids the newer compiler with this SDK, whatever the IDE suggests."
**Related:** platform SDK, compiler version, ABI, build configuration

### toolchain (development toolchain)
**Meaning:** The compiler, linker, assembler, libraries and utilities that turn source into a console executable. Console toolchains are platform-supplied and target-specific, not general desktop defaults.
**Usage:** "The console toolchain rejects the extension our PC compiler accepted silently."
**Related:** platform SDK, target libraries, compiler, linker

### compiler version pinning
**Meaning:** Fixing the exact compiler release a project uses for a target. Unpinned upgrades can change optimisation, ABI, shader output and floating-point behaviour.
**Usage:** "Compiler version pinning saved us when an upgrade changed inlining across the engine."
**Related:** toolchain pairing, reproducibility, build configuration, optimisation

### headers (SDK headers)
**Meaning:** The C/C++ declarations exposing platform APIs to game code. Console headers often hide implementation details behind opaque handles and versioned structs.
**Usage:** "Include the SDK headers last; they define macros that pollute the shared code."
**Related:** platform SDK, API surface, abstraction layer, system libraries

### API surface
**Meaning:** The full set of public functions, types and constants a platform SDK exposes. A small, stable surface is replaced on PC by dozens of operating-system APIs.
**Usage:** "Keep the API surface behind our platform layer so the port stays a backend swap."
**Related:** headers, abstraction layer, platform SDK, porting

### stub library (stub SDK)
**Meaning:** Placeholder implementations of platform APIs letting code compile or run on a host PC without console hardware. Stubs log calls or return canned results instead of real services.
**Usage:** "The stub library returns fake achievements, so never trust host results for entitlement logic."
**Related:** simulator, mock service, host build, platform abstraction

### mock service (mock platform service)
**Meaning:** A fake implementation of a platform service, such as accounts or saves, designed for host testing. Mocks must simulate errors and offline states, not only success.
**Usage:** "Extend the mock service to fail sign-in, or the offline path will never be tested."
**Related:** stub library, simulator, platform services, error handling

### sample code (samples)
**Meaning:** Platform-supplied example programs demonstrating API use, often minimal and intentionally incomplete as games. Samples show correct ordering, lifetime and error handling for system calls.
**Usage:** "Copy the sample's suspend handling exactly; the docs omit the resume ordering."
**Related:** documentation, reference implementation, system calls, tutorials

### reference implementation
**Meaning:** A complete platform or middleware implementation showing intended API usage patterns. It is authoritative for ordering and lifecycle even when performance is not game-ready.
**Usage:** "Follow the reference implementation for package mounting; our first attempt leaked handles."
**Related:** sample code, documentation, lifecycle, handles

### documentation (SDK documentation)
**Meaning:** Platform-holder manuals, API references and guides describing libraries, tools and rules. Console documentation is the contract for behaviour that differs from PC norms.
**Usage:** "The documentation says the call is asynchronous, so do not block the render thread."
**Related:** sample code, API reference, platform SDK, guidelines

### API reference
**Meaning:** The precise listing of functions, parameters, return codes and lifetime rules for an SDK. Error codes and threading guarantees live here, not in tutorials.
**Usage:** "Check the API reference for the exact error code before retrying the save."
**Related:** documentation, system calls, error codes, headers

### release notes
**Meaning:** A per-release list of changes, fixes, deprecations and known issues for SDK components. Engineers check them before upgrading because silent behaviour changes are common.
**Usage:** "The release notes warn that the allocator now fails instead of returning null."
**Related:** SDK release, API versioning, deprecation, known issues

### deprecation (API deprecation)
**Meaning:** Marking an API as scheduled for removal in a future SDK while it still works now. Deprecations warn teams to migrate before a forced upgrade.
**Usage:** "That save API is in deprecation, so move to the versioned save calls now."
**Related:** API versioning, migration, backward compatibility, release notes

### migration guide (upgrade guide)
**Meaning:** Instructions for moving a project from one SDK release to the next, listing breaking changes and replacement patterns. Budget migration time; it is rarely a header-only change.
**Usage:** "Follow the migration guide for the new memory allocator before touching gameplay code."
**Related:** SDK upgrade, API versioning, deprecation, breaking change

### SDK upgrade (platform SDK upgrade)
**Meaning:** Adopting a newer platform SDK release, including toolchain, libraries, samples and firmware expectations. Upgrades require full regression on kits, not a PC compile check.
**Usage:** "Schedule the SDK upgrade between milestones, with a week for kit regression."
**Related:** migration guide, toolchain pairing, regression testing, firmware

### breaking change (API break)
**Meaning:** An SDK change invalidating existing code, binaries or assets, such as altered layouts, removed calls or new signing rules. Console SDK breaks are managed by version pinning.
**Usage:** "The allocator layout is a breaking change, so every target library must rebuild."
**Related:** API versioning, deprecation, ABI, migration guide

### ABI (application binary interface)
**Meaning:** The agreed binary conventions for calling code across libraries: register use, struct layout, alignment and ownership. Mismatched ABIs link or load yet corrupt memory silently.
**Usage:** "Never mix libraries built with different ABI settings, even if the linker accepts them."
**Related:** toolchain pairing, system libraries, linking, calling convention

### calling convention
**Meaning:** The rules for passing arguments, returning values and preserving registers in a platform ABI. Console calling conventions differ from desktop defaults and are fixed by the toolchain.
**Usage:** "The middleware used the wrong calling convention and corrupted the stack on entry."
**Related:** ABI, toolchain, platform SDK, function pointers

### static linking (static libraries)
**Meaning:** Copying library code directly into the game executable at link time. Console games usually link platform and middleware libraries statically for a self-contained package.
**Usage:** "Static linking bloats the executable, so strip symbols into a separate file."
**Related:** linking, target libraries, executable, package size

### dynamic linking (shared libraries, modules)
**Meaning:** Loading library code at runtime from a separate module rather than embedding it. Consoles restrict dynamic loading far more than PC, tied to signing and sandbox rules.
**Usage:** "Dynamic linking is not a free escape hatch here; unsigned modules will not load."
**Related:** static linking, module loading, signing, sandboxing

### library version skew
**Meaning:** Linking or loading libraries built against incompatible SDK releases. Symptoms range from link errors to subtle struct-layout corruption at runtime.
**Usage:** "Version skew between the engine and middleware explains the phantom crash."
**Related:** ABI, toolchain pairing, SDK release, breaking change

### SDK licence check
**Meaning:** Runtime or build-time validation that the builder is licensed for the SDK and target. Checks can block builds, deployment or tool execution when accounts lapse.
**Usage:** "The SDK licence check failed on the build machine after the organisation rename."
**Related:** licence server, provisioning, platform SDK, developer account

### evaluation kit (evaluation SDK)
**Meaning:** A limited SDK or devkit offered to prospective partners for feasibility assessment. Evaluation terms usually forbid shipping and restrict documentation access.
**Usage:** "The evaluation kit proves throughput, but it cannot produce a submission build."
**Related:** devkit, licence agreement, confidentiality, platform SDK

### platform abstraction layer (platform layer, HAL)
**Meaning:** Game-engine code isolating platform APIs behind a small internal interface, with one backend per target. It is what makes a PC-to-console port a backend exercise instead of a rewrite.
**Usage:** "Put every SDK call behind the platform abstraction layer before adding the console backend."
**Related:** API surface, stub library, porting, system libraries

### platform backend
**Meaning:** The implementation of a game's platform layer using a specific SDK's calls. Each backend owns threads, files, graphics, input and services for its target.
**Usage:** "The console backend reuses gameplay but rewrites memory, suspend and package handling."
**Related:** platform abstraction layer, porting, system calls, platform SDK

### feature detection (capability detection)
**Meaning:** Querying at runtime which hardware or OS features a console supports, such as storage speed or display modes. Console feature sets vary by model where PC code assumes one machine.
**Usage:** "Use feature detection for the enhanced model; do not branch on the marketing name."
**Related:** kit configuration, hardware model, compatibility, system libraries

### SDK-provided middleware versus engine middleware
**Meaning:** The distinction between platform-holder libraries and game-engine middleware that both sit under gameplay. Confusing the two blames the wrong vendor for platform behaviour.
**Usage:** "Ask whether that video failure is platform middleware or our engine's decoder."
**Related:** first-party middleware, third-party middleware, platform SDK, game engine

### documentation terms (platform terminology)
**Meaning:** The platform holder's precise words for concepts that sound generic on PC, such as package, entitlement or suspend. Using the platform term matters in support, certification and store tooling.
**Usage:** "Use the documentation term 'package', not 'installer', in the submission report."
**Related:** documentation, API reference, platform holder, certification

### known issues (SDK known issues)
**Meaning:** Documented SDK defects or limitations with workarounds, listed per release. Reading them prevents rediscovering platform bugs as if they were game bugs.
**Usage:** "The known issues list already covers that profiler hang on the current SDK."
**Related:** release notes, workarounds, platform SDK, debugging

### workaround (platform workaround)
**Meaning:** A game-side adjustment avoiding a documented or observed platform limitation without changing the platform. Workarounds must be isolated and removed when the platform fixes the cause.
**Usage:** "Keep the framebuffer workaround behind a flag until the next SDK fixes the driver."
**Related:** known issues, platform SDK, technical debt, conditional compilation

### SDK symbol packages (symbol bundles)
**Meaning:** Debug symbol sets shipped alongside an SDK release for libraries and system components. They let crash stacks cross from game code into platform libraries.
**Usage:** "Install the SDK symbol packages or crashes inside system libraries stay nameless."
**Related:** symbol file, crash dump, platform SDK, debugging

### SDK installation (tool installation)
**Meaning:** Installing platform tools, licences and target libraries on a workstation or build machine. Console SDK installs are often entitlement-gated and machine-bound.
**Usage:** "SDK installation needs admin rights because it registers the target manager service."
**Related:** devkit provisioning, licence server, build farm, toolchain pairing

### version stamp (build stamp)
**Meaning:** Metadata recording SDK, toolchain and source versions inside a build or package. Stamps make a reproduced bug report actionable months later.
**Usage:** "Check the version stamp in the crash report before arguing about which SDK built it."
**Related:** reproducibility, build metadata, SDK release, diagnostics
