# Cross-Platform

### Cross-Platform Development
**Meaning:** Building one codebase that runs on Android and iOS (and sometimes web/desktop) sharing UI or logic. Strategies range from full UI sharing to shared business logic only.
**Usage:** "Cross-platform saves the team, but the camera flow stays native."
**Related:** React Native, Flutter, KMP, Native Bridge
**Plain:** Building one set of code that runs on Android and iPhone, sometimes web or desktop too. Teams choose how much to share, from whole screens to only the behind-the-scenes logic.
**Simple:** One recipe makes the same cake in two different ovens, so the bakery doesn't write two recipes.

### React Native
**Meaning:** Meta's framework rendering native UI from JavaScript/TypeScript using real platform components. React Native uses the bridge or, in the New Architecture, JSI/Fabric.
**Usage:** "The list is React Native; gestures use the native stack underneath."
**Related:** Bridge, Fabric, TurboModules, Hermes
**Plain:** Meta's tool for building apps in JavaScript that show the phone's own real buttons and lists. JavaScript talks to the phone's native side through a message link or a newer direct link.
**Simple:** You write one list of instructions, and an iPhone and an Android phone each draw it with their own real buttons.

### Flutter
**Meaning:** Google's UI toolkit drawing its own pixels via Skia/Impeller from Dart code, compiled ahead of time. Flutter ships identical UI on every platform.
**Usage:** "Flutter compiles Dart to native ARM: no JS bridge overhead."
**Related:** Dart, Skia, Impeller, Platform Channel
**Plain:** Google's tool for building apps in the Dart language that draws every pixel itself instead of using the phone's built-in buttons. The result looks the same on every platform.
**Simple:** An artist paints every button by hand, so the app looks identical on an iPhone and an Android phone.

### Dart
**Meaning:** The programming language of Flutter, designed for UI with sound typing and ahead-of-time compilation. Dart compiles to native code for mobile release builds.
**Usage:** "Profile the Dart isolate; the JSON parse blocks the frame."
**Related:** Flutter, AOT, Isolate, JIT (Dev)
**Plain:** The programming language used by Flutter, designed for building screens, with strict type checking. For release, Dart is turned into the phone's own machine code ahead of time.
**Simple:** You write a recipe in one language, and a translator turns it into the kitchen's native language before cooking starts.

### Kotlin Multiplatform (KMP)
**Meaning:** JetBrains technology sharing Kotlin logic across Android, iOS, desktop, and web while keeping native UIs. KMP shares data and business logic, not screens.
**Usage:** "Share the domain layer in KMP; each platform keeps its native UI."
**Related:** Kotlin/Native, Shared Module, expect/actual, Compose Multiplatform
**Plain:** A JetBrains technology that shares Kotlin code for data and rules across Android, iPhone, desktop and web, while each platform keeps its own native screens.
**Simple:** Two restaurants share one secret sauce recipe but each designs its own menu and dining room.

### Compose Multiplatform
**Meaning:** JetBrains' port of Jetpack Compose declaring shared UI for desktop, web, and iOS. Compose Multiplatform extends KMP into shared screens.
**Usage:** "Compose Multiplatform lets one design system serve mobile and desktop."
**Related:** KMP, Jetpack Compose, Declarative UI, Shared UI
**Plain:** JetBrains' tool for writing screens once in Kotlin and showing them on desktop, web and iPhone. It extends Kotlin Multiplatform from sharing logic to sharing screens too.
**Simple:** One set of furniture designs is built for the kitchen, the office and the porch alike.

### Kotlin/Native
**Meaning:** The Kotlin compiler producing native binaries for iOS and other platforms without a JVM. Kotlin/Native underpins KMP iOS targets.
**Usage:** "Kotlin/Native compiles the shared module into an iOS framework."
**Related:** KMP, Native Interop, Framework Export, CInterop
**Plain:** The part of Kotlin that turns code directly into programs for iPhones and other devices, without needing Java's runtime. It makes the iPhone side of Kotlin Multiplatform possible.
**Simple:** A writer's English book is translated straight into Japanese, so readers don't need a dictionary beside it.

### expect / actual
**Meaning:** KMP declarations where common code expects a platform implementation supplied by actual declarations per target. expect/actual abstracts platform differences.
**Usage:** "Declare the store expect; Android and iOS actuals wrap their keychains."
**Related:** KMP, Platform Abstraction, Source Sets, Multiplatform Hierarchy
**Plain:** In Kotlin Multiplatform, shared code declares a feature it needs (expect), and each platform supplies its own version (actual). This hides differences between platforms.
**Simple:** A recipe says "add a sweetener." One kitchen uses honey, another uses sugar, and the recipe works in both.

### Source Sets (KMP)
**Meaning:** KMP folders by target grouping (commonMain, androidMain, iosMain) with intermediate shared sets. Source sets organize platform-specific code hierarchically.
**Usage:** "Put the SQLDelight driver in iosMain; common code stays clean."
**Related:** expect/actual, Hierarchy Templates, Gradle KMP Plugin
**Plain:** Kotlin Multiplatform folders that sort code by target: shared code, Android-only, iPhone-only, plus in-between groups. They keep platform-specific code neatly organized in layers.
**Simple:** A family closet has a shared shelf, plus one shelf for each kid's own clothes.

### Shared Module
**Meaning:** The KMP library containing shared models, repositories, and business logic consumed by each native app. Shared modules maximize logic reuse with native UX.
**Usage:** "The shared module owns checkout logic for both platforms."
**Related:** KMP, Repository Pattern, Domain Layer, Framework Export
**Plain:** A Kotlin Multiplatform library holding shared data, storage access and business rules that each native app uses. It reuses as much logic as possible while screens stay native.
**Simple:** Two stores, one in each town, share a single price list and stock rules, but decorate their shops differently.

### Native Bridge (React Native Bridge)
**Meaning:** The asynchronous message queue passing calls between JavaScript and native modules in classic React Native. Bridge serialization is a known performance bottleneck.
**Usage:** "The bridge queues every keystroke event: that's the input lag."
**Related:** React Native, JSI, TurboModules, Serialization
**Plain:** In classic React Native, a message line carries calls back and forth between JavaScript and the phone's native code, one at a time. Packing and unpacking every message often slows things down.
**Simple:** Two people in separate rooms pass notes under the door. When notes pile up, replies arrive late.

### JSI (JavaScript Interface)
**Meaning:** React Native New Architecture's direct C++ interface letting JS call native synchronously without the bridge queue. JSI enables Fabric and TurboModules.
**Usage:** "JSI host calls run synchronously; the bridge lag disappears."
**Related:** Fabric, TurboModules, New Architecture, C++ Host Objects
**Plain:** A direct connection in React Native's newer design that lets JavaScript call the phone's native code instantly, skipping the old message line. It enables the newer screen drawing and module systems.
**Simple:** Instead of passing notes under a door, two coworkers now share one desk and just talk.

### Fabric (New Architecture Renderer)
**Meaning:** React Native's new renderer syncing React trees to native views via C++ and JSI. Fabric replaces the old shadow-thread UI manager.
**Usage:** "Fabric's concurrent rendering fixes the dropped frames on lists."
**Related:** JSI, TurboModules, Renderer, Reconciliation
**Plain:** React Native's newer screen-drawing system, which uses the direct JavaScript-to-native connection to keep the app's description of the screen in step with the real on-screen views.
**Simple:** A director's sketch of a stage is matched instantly by stagehands moving real props, instead of waiting for written notes.

### TurboModules
**Meaning:** React Native New Architecture native modules with codegen'd typed interfaces loaded lazily. TurboModules replace legacy bridge modules.
**Usage:** "Migrate the camera module to a TurboModule for typed JSI calls."
**Related:** JSI, Codegen, Native Modules, Lazy Loading
**Plain:** React Native's newer native modules, which have automatically generated, clearly typed connections and load only when first needed. They replace the older modules that used the message line.
**Simple:** A toolbox where each tool is labeled clearly and only taken out of storage the first time someone reaches for it.

### Codegen (React Native / Spec)
**Meaning:** Build-time generation of typed native interfaces from JavaScript/TypeScript specs. Codegen ensures bridge safety and New Architecture compatibility.
**Usage:** "Add the TurboModule spec and let codegen emit the C++ and ObjC."
**Related:** TurboModules, Fabric, Type Safety, Build Step
**Plain:** While building the app, a tool reads a description written in JavaScript or TypeScript and generates matching native code connections, so both sides agree on what can be called and with what values.
**Simple:** You fill in one order form, and a machine prints matching copies for the kitchen and the cashier.

### Expo
**Meaning:** The platform and hosted services around React Native: managed workflow, EAS Build/Submit, OTA updates, and config plugins. Expo trades native control for speed.
**Usage:** "Ship over-the-air updates with EAS Update instead of store cycles."
**Related:** Bare Workflow, EAS, OTA Updates, Config Plugins
**Plain:** A platform and set of online services around React Native that handle building, publishing and over-the-air updates. It speeds up work in exchange for less control over native code.
**Simple:** A meal-kit service hands you prepared ingredients and delivery. Cooking is faster, but you can't change the recipe's base.

### Bare Workflow (React Native)
**Meaning:** The un-managed React Native setup where developers own android/ios native projects directly. Bare workflow exposes full native customization.
**Usage:** "Eject to bare workflow so we can add the custom native module."
**Related:** Expo, Prebuild, Native Projects, Autolinking
**Plain:** A React Native setup where developers own and edit the Android and iPhone project folders directly. It allows any native customization, without a managed service handling things.
**Simple:** Instead of a furnished rental, you own the house and can knock down any wall you like.

### Autolinking
**Meaning:** Automatic discovery and linking of native dependencies for React Native and similar frameworks. Autolinking removes manual gradle/pod edits.
**Usage:** "Autolinking picked up the new module; just pod install and rebuild."
**Related:** Bare Workflow, Gradle, CocoaPods, Native Dependencies
**Plain:** Tools automatically find the native parts of newly added packages and connect them to the app's build, so developers don't have to edit build settings by hand.
**Simple:** You plug a new lamp into the wall and it just works, no rewiring the house.

### Platform Channel (Flutter)
**Meaning:** Flutter's named message channel between Dart and host native code using binary encoding (StandardMessageCodec). Platform channels carry method calls and events.
**Usage:** "Call the battery API over a platform channel from Dart."
**Related:** MethodChannel, EventChannel, StandardMessageCodec, Pigeon
**Plain:** In Flutter, a named message line between Dart code and the phone's native code, carrying requests and events as compact encoded data.
**Simple:** A labeled pneumatic tube runs between two offices. Each tube carries messages for one topic only.

### MethodChannel (Flutter)
**Meaning:** The Flutter platform channel for request-response method invocation between Dart and native. MethodChannels map Dart futures to native callbacks.
**Usage:** "Invoke 'getBattery' on the MethodChannel and await the reply."
**Related:** Platform Channel, EventChannel, Pigeon, Host API
**Plain:** A Flutter message line for asking the native side to do one thing and waiting for one answer back, like a function call across the boundary.
**Simple:** You ring the front desk, ask "How many towels left?", and wait on the line for their answer.

### EventChannel (Flutter)
**Meaning:** The stream variant of Flutter platform channels emitting continuous events from native. EventChannels carry sensor streams into Dart Stream controllers.
**Usage:** "Listen to the location EventChannel for continuous updates."
**Related:** Platform Channel, Stream, Sink, MethodChannel
**Plain:** A Flutter message line where the native side keeps sending a stream of updates, like sensor readings, into Dart for as long as someone listens.
**Simple:** A radio station keeps broadcasting weather updates. Your radio stays tuned and hears each new one.

### Pigeon
**Meaning:** Google's code generator producing type-safe platform channel interfaces for Flutter. Pigeon generates Dart, Kotlin/Swift, and C++ glue from one schema.
**Usage:** "Define the API in Pigeon; regenerate both native sides safely."
**Related:** Platform Channel, Codegen, Type Safety, MethodChannel
**Plain:** Google's tool that writes the message-line code for Flutter from one description, generating matching Dart, Kotlin or Swift, and C++ code so both sides stay type-safe.
**Simple:** You write one guest list, and a machine prints matching name tags and seating cards for every room.

### Engine (Flutter Engine)
**Meaning:** The C++ runtime hosting Dart, Skia/Impeller rendering, and platform embedding. The Flutter Engine is embedded per platform into each app.
**Usage:** "The engine powers warm-up; isolate startup inside onFirstFrame."
**Related:** Impeller, Skia, Embedding, Dart VM
**Plain:** The core program inside every Flutter app, written in C++, that runs Dart code, draws the screen and connects to each platform. A copy is built into each app.
**Simple:** The motor inside every toy car: the shell differs, but the same motor makes each one move.

### Embedding (Flutter / Host Embedding)
**Meaning:** Host-app integration code connecting the Flutter engine to Android/iOS lifecycles and plugins. Embeddings handle activity and view-controller hosting.
**Usage:** "Add-to-app embedding hosts a Flutter module inside the native shell."
**Related:** Flutter Engine, Add-to-App, Host App, Lifecycle
**Plain:** The connecting code that fits the Flutter engine into an Android or iPhone app, handling app start, pause and closing, plus plugins and the screen that hosts it.
**Simple:** An adapter plate fits a new engine into an older car's frame, so pedals and dashboard still work.

### Add-to-App
**Meaning:** Embedding a Flutter module (or React Native surface) inside an existing native app incrementally. Add-to-app enables phased cross-platform migration.
**Usage:** "Use add-to-app to ship the new Flutter screen inside the legacy app."
**Related:** Embedding, Hybrid App, Migration Strategy, Module
**Plain:** Putting a Flutter module, or React Native screen, inside an existing native app bit by bit. Teams can move to cross-platform code gradually instead of rewriting everything at once.
**Simple:** You renovate one room of your house at a time while still living in it.

### Hybrid App
**Meaning:** An app mixing web/native/cross-platform surfaces, e.g. WebView shells or native screens hosting Flutter modules. Hybrid apps balance reuse with native reach.
**Usage:** "The hybrid app keeps checkout native and content in WebViews."
**Related:** WebView, Add-to-App, Progressive Migration, Native Shell
**Plain:** An app that mixes web pages, native screens and cross-platform parts, for example a native shell showing web content. It trades some native feel for more code reuse.
**Simple:** A store built partly of brick and partly of tents: some rooms sturdy, others quick to set up.

### Capacitor
**Meaning:** Ionic's hybrid framework wrapping web apps in native shells with plugin APIs to device features. Capacitor ships web code with native bridge access.
**Usage:** "Capacitor plugins expose the camera to the Angular web app."
**Related:** Cordova, WebView, Native Bridge, Ionic
**Plain:** Ionic's tool that wraps a web app inside a native app shell and offers plugins to reach phone features like the camera. The same web code ships as a phone app.
**Simple:** A website gets placed inside a phone app wrapper, and a plugin lets it open the phone's camera.

### Cordova (PhoneGap)
**Meaning:** The legacy hybrid framework packaging web apps in WebViews with a plugin bridge. Cordova was largely superseded by Capacitor and cross-platform UI toolkits.
**Usage:** "Cordova plugins still run, but new work goes to Capacitor."
**Related:** Capacitor, Hybrid App, WebView, Plugin Bridge
**Plain:** An older tool that puts a web app inside a phone app's web view and uses plugins to reach phone features. Newer tools like Capacitor have mostly replaced it.
**Simple:** A website is boxed inside a phone app, and add-on pieces let it use the camera. Newer boxes have mostly replaced this one.

### Xamarin / .NET MAUI
**Meaning:** Microsoft's tools for building mobile and desktop apps in C# and XAML. Xamarin lost support in May 2024; its successor .NET MAUI uses one project for Android, iOS, macOS and Windows and maps controls to native ones.
**Usage:** "The Xamarin app can't be updated for new store requirements any more, so budget the move to MAUI."
**Related:** .NET, Blazor Hybrid, Native Controls, XAML
**Plain:** Microsoft's cross-platform toolkit (.NET MAUI, which replaced Xamarin) for building apps in C# and XAML (a screen layout language). Each platform shows its own real native controls.
**Simple:** One set of furniture plans gets built from local wood in each country, so every piece matches its surroundings.

### Blazor Hybrid
**Meaning:** .NET MAUI hosting Blazor web UI inside native shells with .NET APIs. Blazor Hybrid reuses web components in mobile apps.
**Usage:** "Blazor Hybrid reuses the admin web UI inside the tablet app."
**Related:** MAUI, WebView, Hybrid App, .NET
**Plain:** A .NET MAUI setup that shows Blazor web screens inside a native app shell while still using .NET features. Web components get reused in mobile apps.
**Simple:** A company's website dashboard gets dropped into a tablet app and works there unchanged.

### Unity (Mobile Games / XR)
**Meaning:** The game engine widely used for mobile games, rendering via Vulkan/OpenGL/Metal with C# scripting. Unity mobile builds ship IL2CPP-compiled native code.
**Usage:** "Unity IL2CPP strips unused code so the APK stays under budget."
**Related:** IL2CPP, Mono, Metal, Unreal
**Plain:** A game engine widely used for mobile games, scripted in C# and drawing graphics with each phone's graphics system. Mobile builds turn the C# code into the phone's own machine code.
**Simple:** A game studio builds a racing game once, then releases it on both iPhones and Android phones.

### Unreal Engine (Mobile)
**Meaning:** Epic's engine running high-end mobile games on Vulkan/Metal with Blueprint/C++. Unreal mobile targets are C++ binaries with cooked content.
**Usage:** "Cook the Unreal content per-ABI so texture formats match each GPU."
**Related:** Unity, Cook, Vulkan, Metal
**Plain:** Epic's game engine for high-end mobile games, using visual scripting or C++. Mobile versions are compiled programs plus game content prepared specially for each phone.
**Simple:** A console-quality adventure game is squeezed onto a phone, with its textures repacked to suit each phone's graphics chip.

### IL2CPP
**Meaning:** Unity's toolchain translating C# Mono bytecode to C++ then native code. IL2CPP enables iOS deployment and better performance than JIT Mono.
**Usage:** "IL2CPP linking strips the unused assemblies from the build."
**Related:** Unity, AOT Compilation, Stripping, Mono
**Plain:** Unity's tool that converts C# game code, already compiled to an in-between form, into C++ and then into the phone's own machine code. This allows iPhone releases and faster games.
**Simple:** A play written in French is translated to English, then to Japanese, so a Tokyo theater can perform it.

### AOT Compilation (Ahead-of-Time, Mobile)
**Meaning:** Compiling code to native machine code at build time rather than interpreting at runtime. Mobile platforms mostly mandate AOT for performance and store rules.
**Usage:** "AOT compilation means no JIT: Flutter release builds ship native ARM."
**Related:** JIT, Flutter, GraalVM, IL2CPP
**Plain:** Turning code into the device's own machine instructions while building the app, instead of translating it while the app runs. Most mobile platforms require this for speed and store rules.
**Simple:** A speech is fully translated before the event, so the speaker reads it smoothly instead of waiting for a live interpreter.

### JIT Compilation (Mobile Contexts)
**Meaning:** Just-in-time compilation translating bytecode to native at runtime, restricted on iOS by W^X policy for native code. Android ART blends JIT with AOT profiling.
**Usage:** "iOS bans writable-executable JIT for native code, so JS engines interpret or cache carefully."
**Related:** AOT, ART, W^X, JavaScriptCore
**Plain:** While an app runs, a compiler can turn portable instructions into code the phone’s processor runs directly. Android can do this for frequently used code. iOS limits when apps can create runnable code.
**Simple:** Your Android game repeats a collision check. The phone translates that check while you play and reuses the result on later frames.

### W^X (Write XOR Execute)
**Meaning:** The policy forbidding memory pages being both writable and executable, blocking classic JITs on iOS. WKWebView and JavaScriptCore use out-of-process JIT under entitlements.
**Usage:** "W^X forces JavaScriptCore to run JIT in a separate entitled process."
**Related:** JIT, JavaScriptCore, Memory Protection, Sandbox
**Plain:** A rule that a piece of memory can be written to or run as code, but never both at once. On iPhones it blocks code that generates and runs instructions on the fly, except in special approved processes.
**Simple:** A notebook page is either for writing notes or for reading aloud as orders, never both at the same time.

### Hermes (React Native JS Engine)
**Meaning:** Meta's JavaScript engine optimized for React Native: ahead-of-time bytecode, fast startup, low memory. Hermes replaces JavaScriptCore in RN apps.
**Usage:** "Hermes bytecode cuts startup time versus JSC on Android."
**Related:** React Native, JSC, Bytecode, Startup Performance
**Plain:** Meta's JavaScript engine built for React Native. It turns code into a compact pre-processed form while building, so apps start faster and use less memory.
**Simple:** A cook preps all ingredients the night before, so breakfast is on the table moments after waking.

### JavaScriptCore (JSC)
**Meaning:** The WebKit JavaScript engine powering WKWebView and older React Native runtimes. JSC provides JIT under platform-specific entitlements.
**Usage:** "JSC runs the WebView scripts with its JIT confined to the web process."
**Related:** Hermes, WKWebView, JIT, W^X
**Plain:** The JavaScript engine from Apple's web browser engine, used in iPhone web views and older React Native apps. Its speed-up tricks run only where the platform allows them.
**Simple:** Safari runs a web page's scripts with this engine, and other apps that show web pages borrow the same engine.

### V8 (Android / Chrome Embedded)
**Meaning:** Google's high-performance JavaScript engine used by Chrome and some embedded runtimes. V8 powers WebViews on Android via Chromium and Node contexts.
**Usage:** "The Android WebView runs V8 inside Chromium's renderer sandbox."
**Related:** Chromium, JavaScriptCore, Hermes, WebView
**Plain:** Google's fast JavaScript engine used by Chrome and some other programs. On Android it runs web views through Chrome's browser core.
**Simple:** The same motor that runs Chrome's web pages also runs web pages shown inside Android apps.

### Bytecode (Mobile JS)
**Meaning:** Compact compiled instructions engines like Hermes execute instead of source text. Bytecode speeds parse time and shrinks bundle size.
**Usage:** "Ship Hermes bytecode; parsing savings show up in cold start."
**Related:** Hermes, AOT, Bundle, Source Maps
**Plain:** Compact, pre-processed instructions that engines like Hermes run instead of reading raw source code. Apps load faster and their bundles get smaller.
**Simple:** Instead of reading a long recipe, the cook follows short numbered steps on a card, finishing much quicker.

### Source Maps (Mobile Bundles)
**Meaning:** Files mapping minified/bundled code positions back to original sources for crash stacks. Mobile source maps are uploaded per build like dSYMs.
**Usage:** "Upload the JS source map with the build or JS stacks are line-one gibberish."
**Related:** Bundler, Minification, Stack Traces, dSYM Equivalent
**Plain:** Files that link positions in squashed, bundled code back to the original source lines, so crash reports make sense. Mobile teams upload one for every app build.
**Simple:** A coded shopping list comes with a key. When "item 7" is missing, the key says it was milk.

### Bundler (Metro / Webpack / Rollup)
**Meaning:** Tools bundling JS/TS modules, assets, and transforms into shippable artifacts. Metro is React Native's bundler; webpack serves web hybrid code.
**Usage:** "Metro's tree shaking still ships moment-timezone whole: configure it."
**Related:** Metro, Tree Shaking, Minification, Transpilation
**Plain:** Tools that combine JavaScript or TypeScript files, images and other assets into packages ready to ship. Metro does this for React Native; webpack does it for web code.
**Simple:** Packing a suitcase: you gather clothes from every room and pack them neatly into one bag for the trip.

### Metro (React Native Bundler)
**Meaning:** Meta's bundler serving React Native development and producing release bundles. Metro handles ASSET resolution, transpile, and fast refresh.
**Usage:** "Metro fast refresh reloads the screen without a full restart."
**Related:** Bundler, Fast Refresh, Hermes, Expo
**Plain:** Meta's bundler for React Native. It serves code during development, builds release packages, finds images and files, converts code, and powers instant reloading.
**Simple:** While you design, a helper keeps rebuilding the model kit and hands the latest version to the phone.

### Fast Refresh
**Meaning:** Development reloading edited components while preserving state. Fast Refresh speeds RN/Flutter hot-reload iteration loops.
**Usage:** "Fast Refresh kept the form state while we tweaked the component."
**Related:** Hot Reload, Metro, Dev Loop, State Preservation
**Plain:** During development, edited screen parts reload instantly in the running app while keeping what's currently shown, like typed form text. It speeds up trying changes.
**Simple:** You repaint a door while the house stays furnished. Nobody has to move out and back in.

### Hot Reload (Flutter)
**Meaning:** Flutter's development feature injecting modified Dart code into the running app preserving state. Hot reload is disabled in release profiles.
**Usage:** "Hot reload the UI tweak without losing the navigation stack."
**Related:** Fast Refresh, JIT, Dev Mode, Reassemble
**Plain:** A Flutter development feature that slips changed Dart code into the running app without losing its current state. It is turned off in release builds.
**Simple:** You change a button's color, and it updates on the phone without sending you back to the start screen.

### Tree Shaking
**Meaning:** Bundler/build elimination of unused code from the shipped artifact. Tree shaking is how icon libraries and utilities stay lean.
**Usage:** "Tree shaking dropped 300 KB of unused locale data from the bundle."
**Related:** Bundler, Dead Code Elimination, R8, IL2CPP Stripping
**Plain:** While building the app, tools remove code that is never used, so the shipped app is smaller. It keeps big libraries lean when only a few parts are needed.
**Simple:** You shake a tree and only the dead leaves fall, leaving the living branches.

### Minification (JS/Dart)
**Meaning:** Removing whitespace, shortening names, and compressing code for size and (light) obfuscation. Mobile release builds always minify JS bundles.
**Usage:** "Minification plus Hermes bytecode halved the JS payload."
**Related:** Tree Shaking, Obfuscation, Source Maps, Bundle Size
**Plain:** Removing spaces, shortening names and compressing code so it takes less space, which also makes it slightly harder to read. Mobile release builds shrink their JavaScript this way.
**Simple:** A long letter rewritten with initials and no spaces: still readable to the recipient, much smaller in the envelope.

### Transpilation (Babel / SWC)
**Meaning:** Converting modern language features to runtime-compatible older syntax. RN's Babel pipeline and Flutter's Dart compilation are transpilation stages.
**Usage:** "Babel transpiles the optional chaining for older Hermes versions."
**Related:** Babel, SWC, Polyfill, Compile Target
**Plain:** Converting code that uses newer language features into older equivalent code that the target runtime understands. React Native's Babel step and Flutter's Dart compiling include this.
**Simple:** A teen's message full of new slang gets rewritten in plain words so grandma understands it.

### Polyfill
**Meaning:** Shim code implementing newer APIs on older runtimes. Polyfills bridge feature gaps but must be audited for size and behavior drift.
**Usage:** "Polyfill Intl for the locales Hermes lacks natively."
**Related:** Transpilation, Runtime APIs, Compat, Feature Detection
**Plain:** Extra code that adds a newer feature to an older environment that lacks it. It fills gaps, but must be checked for added size and slightly different behavior.
**Simple:** An old phone has no flashlight button, so you install a small app that adds one.

### Feature Detection (Platform Capability Checks)
**Meaning:** Probing what the platform/device supports at runtime instead of version guessing. Feature detection survives OEM fragmentation better than model lists.
**Usage:** "Feature-detect the camera torch instead of listing device models."
**Related:** Capability Check, PackageManager.hasSystemFeature, OS Version Checks
**Plain:** Checking while the app runs whether this device actually supports a feature, instead of guessing from its model or version. It copes better with many differing phone makers.
**Simple:** Before taking a night photo, the app asks the phone, "Do you have a flashlight?" instead of checking a list of models.

### Platform Abstraction Layer (PAL)
**Meaning:** The internal interface isolating platform-specific implementations behind common APIs. KMP expect/actual and Flutter plugins are PAL instances.
**Usage:** "Hide file storage behind the PAL so tests use the in-memory fake."
**Related:** expect/actual, Platform Channel, Plugin Architecture, Ports and Adapters
**Plain:** An internal layer that hides each platform's different code behind one shared set of functions. Kotlin's expect/actual and Flutter plugins are examples.
**Simple:** A universal travel adapter: your charger plugs into it the same way, whatever country's wall socket is behind it.

### Plugin (Cross-Platform Plugin)
**Meaning:** A package exposing device capabilities to the cross-platform layer via native implementations. Flutter plugins and RN Capacitor plugins follow this model.
**Usage:** "Write the plugin once in Dart with Kotlin and Swift implementations."
**Related:** Platform Channel, Federated Plugin, Native Module, Pub.dev
**Plain:** A package that lets cross-platform code use phone features by supplying native code for each platform underneath. Flutter plugins and Capacitor plugins work this way.
**Simple:** A camera plugin lets one shared app say "take photo," and both iPhone and Android do it their own way.

### Federated Plugin (Flutter)
**Meaning:** A Flutter plugin split into app-facing package plus per-platform implementation packages. Federation lets platform maintainers own their implementations.
**Usage:** "The federated plugin's Android package is maintained by the OS vendor."
**Related:** Plugin, Platform Interface, Pub.dev, Endorsed Plugin
**Plain:** A Flutter plugin split into one package that apps use plus separate packages for each platform's implementation, so each platform's experts can maintain their own part.
**Simple:** A band's song has one lead sheet, but each instrument's part is written by that instrument's player.

### Endorsed Plugin
**Meaning:** A Flutter plugin officially endorsed/bundled by Google or a platform vendor, preferred in pub resolution. Endorsement signals maintained status.
**Usage:** "Prefer the endorsed camera plugin: support is guaranteed."
**Related:** Federated Plugin, Pub.dev, Official Plugin, Maintenance
**Plain:** A Flutter plugin implementation officially recommended by the plugin's makers, which apps pick up automatically. Endorsement signals it is actively maintained.
**Simple:** A phone case shop has a "recommended by the maker" sticker on one case, so buyers pick that one by default.

### Pub.dev
**Meaning:** The official Dart/Flutter package repository. Pub.dev hosts plugins with platform badges and example apps.
**Usage:** "Check pub.dev likes and platform support before adopting the plugin."
**Related:** npm Registry, CocoaPods Trunk, Plugin Ecosystem
**Plain:** The official online library of Dart and Flutter packages, showing which platforms each supports and offering example apps.
**Simple:** An app store, but for building blocks: you browse, check ratings and supported phones, then add one to your project.

### npm Registry (JS Packages)
**Meaning:** The central registry for JavaScript/TypeScript packages used by React Native and hybrid stacks. npm supply-chain hygiene matters for mobile builds.
**Usage:** "Lock the npm registry versions; a typosquat hit the build last week."
**Related:** Package Lock, Supply Chain, Yarn, pnpm
**Plain:** The central online library of JavaScript and TypeScript packages used by React Native and hybrid apps. Keeping it trustworthy matters because mobile builds pull code from it.
**Simple:** A giant public parts warehouse. Builders grab parts by name, so a fake part with a similar name could sneak in.

### Yarn / pnpm (JS Package Managers)
**Meaning:** Alternative npm-compatible package managers with workspace and speed improvements. Monorepo tooling often standardizes on pnpm workspaces.
**Usage:** "pnpm workspaces keep the monorepo installs deterministic."
**Related:** npm, Monorepo, Lockfile, Workspaces
**Plain:** Alternatives to npm for installing JavaScript packages, compatible with the same library but adding faster installs and better handling of many projects in one folder.
**Simple:** Two different delivery companies bring parts from the same warehouse; one is quicker and better at multi-house orders.

### Monorepo (Mobile)
**Meaning:** A single repository holding multiple apps/packages: shared KMP modules, RN packages, tooling. Monorepos power large cross-platform programs.
**Usage:** "The monorepo shares the design-token package across apps."
**Related:** Workspaces, Shared Modules, Nx, Turborepo
**Plain:** One shared code storage holding many apps and packages together, such as shared Kotlin modules, React Native packages and tools. Large cross-platform projects often work this way.
**Simple:** One big family garage holds everyone's bikes, tools and spare parts, so anyone can grab a shared wrench.

### Nx / Turborepo
**Meaning:** Monorepo build orchestration tools caching and task-graphing builds across projects. Nx/Turborepo keep giant mobile monorepos tractable.
**Usage:** "Turborepo caches the Android build per package hash."
**Related:** Monorepo, Remote Cache, Task Graph, CI
**Plain:** Tools that run builds across many projects in one shared code storage, figuring out what depends on what and reusing saved results so big setups stay manageable.
**Simple:** A kitchen manager knows which dishes need which prep and skips dishes already cooked from the same ingredients.

### Remote Cache / Build Cache (Gradle/Xcode)
**Meaning:** Shared caches of compiled artifacts keyed by inputs, speeding CI and dev builds. Gradle build cache and Xcode remote cache are staples.
**Usage:** "Remote cache turned the 40-minute iOS build into four minutes."
**Related:** CI, Incremental Build, Gradle Cache, DerivedData
**Plain:** Shared storage of already-built pieces, labeled by the exact inputs used. When the same inputs come up again, builds reuse the stored piece instead of rebuilding it.
**Simple:** A bakery keeps frozen dough from identical recipes, so a repeat order skips the mixing and goes straight to the oven.

### Incremental Compilation
**Meaning:** Recompiling only changed inputs instead of whole programs. Incremental builds are essential to mobile iteration speed.
**Usage:** "Incremental Kotlin compilation makes the shared module changes instant."
**Related:** Build Cache, KSP, KAPT, Hot Reload
**Plain:** Rebuilding only the parts of a program whose inputs changed, instead of the whole thing. It keeps the edit-and-try loop on mobile projects fast.
**Simple:** You fix a typo on one page and reprint only that page, not the whole book.

### KSP / KAPT (Annotation Processing)
**Meaning:** Kotlin annotation processors (KSP replacing KAPT) generating code for Room, Moshi, and DI. KSP runs faster and on the Kotlin compiler pipeline.
**Usage:** "Migrate the processor to KSP: KAPT doubles compile times."
**Related:** Codegen, Room, Hilt, Compile Time
**Plain:** Kotlin tools that read special labels in code and generate extra code from them, used by database and data-conversion libraries. KSP replaces the older, slower KAPT.
**Simple:** You stick a "needs a lid" note on a jar, and a helper automatically makes a lid that fits.

### Dependency Injection (Mobile)
**Meaning:** Frameworks wiring object graphs: Dagger/Hilt on Android, Swinject/Factory on iOS, get_it/Provider in Flutter. DI centralizes construction and test substitution.
**Usage:** "Register the repository in Hilt so tests swap in the fake."
**Related:** Hilt, Dagger, Service Locator, Test Doubles
**Plain:** Tools that build an app's objects and hand each one the parts it needs, from one central place. Tests can easily swap in fake parts.
**Simple:** A restaurant kitchen hands each chef their knife and pan. For a practice shift, it hands them plastic ones instead.

### State Management (Cross-Platform)
**Meaning:** Architectures governing shared app state: Redux, MobX, BLoC, Riverpod, MVVM. State strategies differ sharply between RN, Flutter, and KMP stacks.
**Usage:** "Riverpod holds the auth state outside the widget tree."
**Related:** Redux, BLoC, Riverpod, ViewModel
**Plain:** Ways of organizing the data an app shares across its screens and deciding how it changes. Approaches differ a lot between React Native, Flutter and Kotlin Multiplatform apps.
**Simple:** A shared family whiteboard tracks who's home and what's for dinner, with clear rules on who can change it.

### BLoC (Flutter)
**Meaning:** The Business Logic Component pattern separating events/states streams from widgets. BLoC is Flutter's dominant enterprise state architecture.
**Usage:** "The BLoC emits Loading then Loaded; the widget just renders."
**Related:** Cubit, Stream, Event-Driven, Riverpod
**Plain:** A Flutter pattern where a separate component receives events and sends out states, so screens only display what they're given. It is widely used in large Flutter apps.
**Simple:** You press "refresh". A helper says "loading," then "here are 5 messages," and the screen just shows what it's told.

### Riverpod (Flutter)
**Meaning:** A compile-safe state management and DI library for Flutter, evolving Provider. Riverpod providers cache, expose, and invalidate state declaratively.
**Usage:** "Riverpod auto-disposes the search provider when the screen pops."
**Related:** BLoC, Provider, State Management, DI
**Plain:** A Flutter library for managing shared data and supplying parts, which grew out of Provider and catches more mistakes before the app runs. It stores, shares and refreshes data automatically.
**Simple:** A shared fridge that labels each dish, hands it to whoever asks, and throws it out when nobody needs it anymore.

### Redux (Mobile)
**Meaning:** The predictable state container pattern popularized in React Native: single store, actions, reducers. Redux Toolkit standardizes RN stores.
**Usage:** "Redux Toolkit slice owns the cart; selectors read it."
**Related:** State Management, Store, Reducer, RTK Query
**Plain:** A pattern that keeps all app data in one store, changed only by sending described actions that rules turn into the new state. Redux Toolkit is today's standard way to set it up.
**Simple:** A bank teller is the only one allowed to change your balance, and only after you hand over a deposit slip.

### RTK Query
**Meaning:** Redux Toolkit's data-fetching and caching layer for API state. RTK Query handles polling, invalidation, and optimistic updates.
**Usage:** "RTK Query invalidates the orders tags after checkout."
**Related:** Redux, API Cache, TanStack Query, SWR
**Plain:** Redux Toolkit's part for fetching data from servers and saving copies. It handles regular re-checking, marking saved data as outdated, and showing expected results before the server confirms.
**Simple:** You place an order and the app shows it immediately, then quietly refreshes your order list once the shop confirms.

### TanStack Query (React Query)
**Meaning:** Server-state library caching, syncing, and fetching async data in React apps including RN. TanStack Query separates server cache from UI state.
**Usage:** "React Query refetches on reconnect and dedupes requests."
**Related:** RTK Query, SWR, Server State, Cache Invalidation
**Plain:** A library for React apps that fetches data from servers, saves copies and keeps them in sync, keeping server data separate from on-screen choices like open menus.
**Simple:** Your inbox shows saved emails instantly, then quietly checks for new ones when your phone reconnects.

### SWR
**Meaning:** Vercel's React data-fetching hook library with stale-while-revalidate caching. SWR suits RN/web shared data layers.
**Usage:** "SWR revalidates in the background while showing cached orders."
**Related:** TanStack Query, Fetching, Cache, Hooks
**Plain:** Vercel's React library for fetching data that shows the saved copy right away, then quietly checks the server for a newer version and updates.
**Simple:** A newspaper stand hands you yesterday's paper instantly while today's edition is being fetched from the truck.

### Hooks (React / RN)
**Meaning:** React functions subscribing to state and lifecycle: useState, useEffect, useMemo. Hook rules and dependency arrays govern correctness.
**Usage:** "The stale closure came from a missing dep in useEffect."
**Related:** React Native, Functional Components, Closures, Lifecycle
**Plain:** React functions that let screen parts remember values and react to events like appearing or changing. Following their rules, including listing what each depends on, keeps them working correctly.
**Simple:** A sticky note on a screen part remembers how many times its button was tapped.

### Widgets (Flutter)
**Meaning:** Flutter's immutable UI building blocks; everything is a widget composed into trees. Flutter widgets describe configuration, elements inflate rendering.
**Usage:** "Compose the screen from StatelessWidgets and one StatefulWidget."
**Related:** Flutter, Element Tree, BuildContext, Rebuild
**Plain:** Flutter's building blocks for screens. Each one is an unchangeable description, and screens are built by nesting them; Flutter uses these descriptions to create what's actually drawn.
**Simple:** Lego bricks: a button inside a row inside a card inside a page, all snapped together into one screen.

### Element Tree (Flutter)
**Meaning:** The persistent tree between widgets and render objects managing identity and lifecycle. Elements reconcile widget changes efficiently.
**Usage:** "Keys preserve State across the element tree during list reordering."
**Related:** Widgets, Keys, Reconciliation, BuildContext
**Plain:** Flutter's lasting layer between screen descriptions and what gets drawn. It keeps track of which part is which over time, and applies changes efficiently instead of rebuilding everything.
**Simple:** A stage manager keeps the same actors when the script changes, only swapping costumes as needed.

### Key (Flutter Widget Key)
**Meaning:** Identity hint helping framework match widgets across rebuilds, preserving state in lists. ValueKey vs UniqueKey semantics differ on reuse.
**Usage:** "Give each list item a ValueKey of its ID so state follows the item."
**Related:** Element Tree, ListView, State Preservation, Reconciliation
**Plain:** A label that helps Flutter match screen parts between rebuilds, so things like typed text stay with the right item when a list is reordered. Different key types behave differently.
**Simple:** Name tags on kids in a line: when they shuffle around, each kid keeps their own backpack.

### BuildContext (Flutter)
**Meaning:** The handle to a widget's location in the tree, used for Theme, MediaQuery, and Navigator lookups. Using stale contexts is a classic bug.
**Usage:** "The BuildContext was deactivated: guard async gaps with mounted."
**Related:** Element Tree, InheritedWidget, Navigator, Async Gap
**Plain:** A handle pointing to a screen part's place in Flutter's layout, used to look up shared things like the theme, screen size or navigation. Using an outdated handle is a common bug.
**Simple:** Your home address lets you find the nearest post office. Use an old address after moving, and the mail goes wrong.

### InheritedWidget
**Meaning:** Flutter's mechanism propagating data down the tree: Theme, MediaQuery, Provider base. InheritedWidgets trigger dependent rebuilds on change.
**Usage:** "Theme.of(context) reads the InheritedWidget above this subtree."
**Related:** Provider, BuildContext, Theme, MediaQuery
**Plain:** Flutter's way of passing data down to all screen parts below it, used for themes and screen size. When that data changes, the parts that use it rebuild.
**Simple:** A house thermostat setting reaches every room. Change it, and only rooms with heaters adjust.

### Provider (Flutter)
**Meaning:** The package exposing InheritedWidget-based DI and reactive state to Flutter apps. Provider is the base Riverpod evolved from.
**Usage:** "Provide the repository with ChangeNotifierProvider at the app root."
**Related:** Riverpod, InheritedWidget, ChangeNotifier, DI
**Plain:** A Flutter package built on InheritedWidget that hands shared data and parts down the screen layout and updates screens when data changes. Riverpod grew out of it.
**Simple:** A building's front desk holds the spare keys and gives one to any resident who asks.

### ChangeNotifier
**Meaning:** Flutter's observable class notifying listeners on mutation, typically consumed by Provider. ChangeNotifiers power simple MVVM-style Flutter state.
**Usage:** "Call notifyListeners after mutating the cart in ChangeNotifier."
**Related:** Provider, ValueNotifier, Listenable, MVVM
**Plain:** A Flutter class that tells everyone listening whenever its data changes, usually paired with Provider. It powers simple ways of organizing app data.
**Simple:** A doorbell on the fridge rings whenever someone adds food, so everyone listening knows to check.

### Isolate (Dart)
**Meaning:** Dart's unit of concurrent execution with no shared memory, communicating via ports. Isolates prevent race conditions at message-passing cost.
**Usage:** "Parse the big JSON in a background isolate to keep 60fps."
**Related:** Dart, Concurrency, Compute, Ports
**Plain:** Dart's isolate is a separate worker that runs code at the same time as others but shares no memory. Isolates only pass messages, which avoids clashing edits but costs time.
**Simple:** One cook works in a separate kitchen and passes finished bowls through a hatch, so the main cook never bumps into them.

### compute() (Flutter)
**Meaning:** Flutter helper spawning a one-off isolate for CPU-heavy work. compute offloads parsing/decoding from the UI isolate.
**Usage:** "Run the image decode through compute() on a background isolate."
**Related:** Isolate, Background Work, Jank, Offloading
**Plain:** A Flutter helper that starts a short-lived separate worker (an isolate) for one heavy job, like reading a big file, so the screen's own worker stays free to keep drawing smoothly.
**Simple:** You hand a huge jigsaw to a friend in another room, keep chatting with guests, and they bring it back finished.

### SwiftUI Interop (Hybrid Native)
**Meaning:** Embedding SwiftUI views in UIKit via UIHostingController and vice versa with UIViewRepresentable. Interop enables incremental modernization of iOS apps.
**Usage:** "Wrap the legacy map in UIViewRepresentable inside the SwiftUI screen."
**Related:** UIKit, UIHostingController, UIViewRepresentable, Incremental Migration
**Plain:** On iOS, screens built with the newer SwiftUI toolkit can be placed inside the older UIKit toolkit, and the reverse. This lets a team update an app one screen at a time.
**Simple:** Renovating a house room by room: the new kitchen connects to the old hallway, and the family keeps living there meanwhile.

### UIViewRepresentable
**Meaning:** SwiftUI's adapter wrapping a UIKit view as a SwiftUI view. Representables bridge lifecycle and updates between frameworks.
**Usage:** "Expose the MapKit view through UIViewRepresentable with an update coordinator."
**Related:** SwiftUI Interop, Coordinator, UIKit, Binder Pattern
**Plain:** A SwiftUI adapter that wraps an older UIKit screen piece so it can sit inside a SwiftUI screen. It passes setup and updates between the two toolkits.
**Simple:** A travel plug adapter lets your old lamp fit a new wall socket, and the lamp still switches on and off.

### Bridging (Java/Kotlin Interop)
**Meaning:** Calling platform code from the shared layer: JNI, CInterop, P/Invoke, platform channels. Bridging remains the tax on every cross-platform strategy.
**Usage:** "Bridge the secure-enclave call through cinterop on iOS."
**Related:** JNI, Platform Channel, CInterop, FFI
**Plain:** Shared code in a cross-platform app calls code written specifically for Android or iOS through a connecting layer. Every cross-platform approach needs this, and it adds extra work.
**Simple:** A team speaks one shared language, but for local errands they phone an interpreter who talks to the shopkeeper for them.

### FFI (Foreign Function Interface)
**Meaning:** Mechanisms calling native libraries directly from managed/shared code: Dart FFI, Kotlin CInterop. FFI avoids platform-channel hops for hot paths.
**Usage:** "Call the codec via dart:ffi instead of a slow platform channel."
**Related:** Bridging, CInterop, Native Assets, Performance
**Plain:** A way for code in one language, like Dart or Kotlin, to call a library written in another, like C, directly. Skipping the usual message hand-off makes frequently used calls faster.
**Simple:** Instead of passing notes through a receptionist, you walk straight into the expert's office and ask your question.

### Native Assets (Flutter)
**Meaning:** Flutter's build-hook system packaging native code compiled per platform into the app. Native assets replace manual plugin binary vendoring.
**Usage:** "The hooks build the Rust lib as a native asset automatically."
**Related:** FFI, Build Hooks, Plugin Packaging, Cross-Compile
**Plain:** Flutter's build step that compiles code written in other languages for each device type and packs it into the app automatically, instead of developers copying prebuilt files in by hand.
**Simple:** A meal kit company cooks the sauce fresh for each kitchen and packs it in the box, so you never buy it separately.

### CInterop (Kotlin/Native)
**Meaning:** Kotlin/Native's interface to C/Objective-C APIs and libraries. CInterop generates bindings from headers for shared modules.
**Usage:** "Generate CInterop bindings for the compression library header."
**Related:** Kotlin/Native, FFI, Bindings, Header Parsing
**Plain:** Kotlin/Native's tool for using libraries written in C or Objective-C. It reads the library's description files (headers) and generates Kotlin code that calls them.
**Simple:** A phrasebook made automatically from a foreign menu, so you can order every dish in your own words.

### SKSL / Shader Compilation (Flutter)
**Meaning:** Flutter's shader language and pipeline compiling GLSL to platform GPU formats, historically causing shader-compile jank. Impeller precompiles shaders to fix it.
**Usage:** "Warm up the shader pipeline at startup to avoid first-scroll jank."
**Related:** Impeller, Skia, GPU Pipeline, Warm-Up
**Plain:** Flutter used to convert its shaders (small drawing programs for the graphics chip) into each device's format while the app ran, causing stutters the first time. Impeller prepares them ahead of time.
**Simple:** The first time you open a menu, the animation stutters because the phone is still working out how to draw that effect.

### Impeller (Flutter Rendering Engine)
**Meaning:** Flutter's newer renderer replacing Skia with precompiled Metal/Vulkan shaders eliminating shader-compilation jank. Impeller is default on modern Flutter.
**Usage:** "Impeller killed the first-animation shader jank completely."
**Related:** Skia, SKSL, Rendering, Metal
**Plain:** Flutter's newer, default drawing engine, replacing Skia. It prepares its graphics-chip drawing programs before the app runs, so animations no longer stutter while those programs are built.
**Simple:** A baker who mixes all the dough before opening never makes the first customer wait longer than the rest.

### Skia
**Meaning:** The 2D graphics library historically powering Flutter and Chrome rendering. Skia draw commands underpin Flutter's canvas before Impeller.
**Usage:** "Skia rasterizes the custom paint; cache pictures for static layers."
**Related:** Impeller, Canvas, Rasterization, GPU
**Plain:** A 2D graphics library that draws shapes, text and images on screen. It long powered drawing in Flutter and the Chrome browser, before Flutter moved to Impeller.
**Simple:** An artist takes instructions like 'circle here, word there' and paints them onto the canvas for many different apps.

### Canvas / CustomPainter (Flutter)
**Meaning:** Flutter APIs for immediate-mode drawing of custom graphics. CustomPainter repaints via shouldRepaint comparisons.
**Usage:** "Draw the chart with CustomPainter and repaint only on data change."
**Related:** Skia, Impeller, RepaintBoundary, Canvas
**Plain:** Flutter tools for drawing your own graphics with direct commands like lines and shapes. A CustomPainter redraws only when its shouldRepaint check says something changed.
**Simple:** You sketch a bar chart by hand and only redraw it when the numbers on your sheet actually change.

### RepaintBoundary (Flutter)
**Meaning:** A widget isolating a subtree so repaints don't cascade to siblings. RepaintBoundaries localize expensive painting.
**Usage:** "Wrap the animated chart in a RepaintBoundary to stop page-wide repaints."
**Related:** CustomPainter, Layer Tree, Performance, Compositing
**Plain:** A Flutter widget that fences off part of the screen, so when that part redraws, the rest doesn't have to redraw too. It keeps costly drawing contained.
**Simple:** A spinning ad sits in a sealed frame on a wall; you repaint the picture inside without touching the rest of the wall.

### Platform View (Flutter Hybrid Composition)
**Meaning:** Embedding native Android/iOS views inside Flutter via hybrid composition. Platform views trade performance for native component access.
**Usage:** "Embed the native map as a platform view with hybrid composition."
**Related:** Embedding, UIViewRepresentable, Hybrid Composition, Perf Cost
**Plain:** A way to place a real Android or iOS screen piece, such as a native map, inside a Flutter app. You get the native component, but drawing gets slower.
**Simple:** Taping a real postcard into your hand-drawn scrapbook: it's genuine, but the page gets heavier to flip.

### SurfaceProducer / Hybrid Composition (Android)
**Meaning:** Android techniques compositing Flutter surfaces with native views efficiently. Hybrid composition balances texture sharing and input routing.
**Usage:** "Hybrid composition fixed touches on the platform-view map."
**Related:** Platform View, Texture Registry, Android Embedding, Input
**Plain:** Android techniques for combining Flutter's drawn content with native views on one screen. They balance sharing images between the two efficiently against sending taps to the correct one.
**Simple:** A map sits inside an app page: drag the map and it moves, tap the button beside it and the button responds.

### Texture Registry (Flutter)
**Meaning:** Flutter API registering external textures (camera, video) rendered into the Flutter scene. Texture registry feeds frames from native pipelines.
**Usage:** "Register the camera texture so frames display without copies."
**Related:** Platform View, Camera Frames, Zero-Copy, Video
**Plain:** A Flutter feature that lets native code, such as a camera or video player, feed its picture frames straight into the Flutter screen.
**Simple:** A live camera feed plays inside a window of your app, updating picture by picture.

### React Native New Architecture Migration
**Meaning:** Upgrading RN apps to Fabric/TurboModules/JSI with codegen specs and third-party library rewrites. Migration is the defining RN effort of this era.
**Usage:** "The New Architecture migration rewrote three bridge modules as TurboModules."
**Related:** Fabric, TurboModules, JSI, Codegen
**Plain:** Moving a React Native app to its newer internal design (Fabric, TurboModules, JSI). Teams generate connection code from descriptions and update or replace outside libraries that don't support it yet.
**Simple:** Rewiring an old house: every lamp and appliance needs a new plug before it works again.

### Hermes Bytecode / Profiling (RN)
**Meaning:** Hermes' optimized bytecode and sampling profiler integrated with React Native tooling. Profiling Hermes apps exposes JS-thread bottlenecks.
**Usage:** "Profile the Hermes JS thread to find the 200ms block."
**Related:** Hermes, Profiling, JS Thread, Systrace
**Plain:** Hermes is a JavaScript engine for React Native that runs precompiled code. Its built-in profiler takes regular snapshots of what's running to show which code holds up the app's JavaScript work.
**Simple:** Someone glances at the chef every few moments and notices they spend ages peeling one potato.

### JS Thread / UI Thread (React Native)
**Meaning:** RN's thread split: JavaScript thread executes app logic, UI/native thread renders. The bridge between them is the classic jank source.
**Usage:** "The JS thread is blocked parsing JSON: move it off startup."
**Related:** Bridge, JSI, Fabric, Threading Model
**Plain:** React Native usually runs app decisions and screen updates on separate tracks called threads. The screen may have to wait for the JavaScript code to finish a calculation before showing its result.
**Simple:** You tap Sort. The list still scrolls, but its order stays the same until the calculation sends back the sorted items.

### Shadow Thread / M shadow (Legacy RN)
**Meaning:** The legacy RN UI manager thread computing Yoga layouts off the UI thread. Fabric's C++ reconciliation largely replaces shadow-thread work.
**Usage:** "Legacy shadow-thread layout thrashes under Fabric migration testing."
**Related:** Yoga, Fabric, Layout Engine, Reconciliation
**Plain:** In older React Native, a separate worker calculated where every element goes on screen, away from the main screen worker. The newer Fabric design mostly takes over this job.
**Simple:** A planner in the back room measures where furniture goes, then hands the floor plan to the movers out front.

### Yoga (Layout Engine)
**Meaning:** Meta's cross-platform flexbox layout engine computing view frames for RN and other toolkits. Yoga converts CSS-like props to pixel frames.
**Usage:** "Yoga resolves the flex shrink differently than web: test the gap."
**Related:** Flexbox, Layout, Fabric, Cross-Platform UI
**Plain:** Meta's layout engine that takes web-style sizing rules (flexbox) and calculates each element's exact position and size in pixels. React Native and other toolkits use it.
**Simple:** You say 'three photos side by side, evenly spaced', and a helper measures the wall and marks exactly where each hangs.

### Flexbox (Mobile)
**Meaning:** The CSS-derived layout model dominant in RN and adapted in Flutter's Row/Column. Flex algorithms distribute space along axes.
**Usage:** "Flexbox shrink ate the label: set flexShrink: 0 on the icon."
**Related:** Yoga, Row/Column, Constraints, LayoutOverflow
**Plain:** A layout method from web design that arranges items in a row or column and shares out the available space among them. React Native uses it, and Flutter's Row and Column work similarly.
**Simple:** Books stand in one line on a shelf; add one more and the gaps between them shrink so everything still fits.

### OTA Updates (EAS Update / CodePush)
**Meaning:** Delivering new JavaScript and assets to installed apps without a store review, within store policy and without changes to native code. EAS Update is the common service for React Native, while Microsoft's hosted CodePush was shut down in 2025.
**Usage:** "Push the JS fix via OTA while the native hotfix waits in review."
**Related:** Expo, EAS, CodePush, staged rollout
**Plain:** Sending updated JavaScript or app files straight to installed apps without app store review. Changes to native code still need a store release, and store policies limit what can change.
**Simple:** A game fixes a typo in its menus overnight; you didn't download anything from the store, yet the text is corrected.

### CodePush (Microsoft / App Center)
**Meaning:** Microsoft's early over-the-air update service for React Native and Cordova apps. It was shut down together with App Center in March 2025; the server can still be self-hosted, and many teams moved to EAS Update or similar services.
**Usage:** "Updates stopped arriving because the app still points to CodePush, which has been switched off."
**Related:** OTA Updates, Staged Rollout, Channels, Rollback
**Plain:** An early Microsoft service for sending app updates directly to phones. It closed in 2025, and other services have taken its place.
**Simple:** The courier company has closed: your parcels wait until you choose another one.

### Runtime Permissions (Cross-Platform)
**Meaning:** Platform permission prompts surfaced through plugins (permission_handler, expo-permissions). Cross-platform permission APIs normalize statuses per platform.
**Usage:** "permission_handler maps permanentlyDenied differently per platform: handle both."
**Related:** TCC, Runtime Permission, Plugin API, Authorization Status
**Plain:** Plugins that show Android's and iOS's permission prompts, like camera or location access, from shared code. They turn each platform's different answers into one common set of statuses.
**Simple:** On either phone, the camera permission pop-up is answered, and the app sees the same plain label, like allowed or denied for good.

### Deep Linking (Cross-Platform)
**Meaning:** Unified link handling across RN Linking, Flutter app_links, and KMP URIs. Each framework wraps platform intent/URL mechanisms.
**Usage:** "app_links parses the universal link into GoRouter routes."
**Related:** Universal Link, App Link, Router, Linking API
**Plain:** Handling links that open a specific screen inside an app, with one approach in React Native, Flutter or Kotlin Multiplatform. Each framework wraps how Android and iOS deliver those links.
**Simple:** A friend texts you a recipe link, and tapping it opens the cooking app right on that recipe.

### GoRouter (Flutter)
**Meaning:** Flutter's declarative routing package built on Navigator 2.0. GoRouter manages URL-style deep links, redirects, and nested routes.
**Usage:** "GoRouter redirects unauthenticated users to /login automatically."
**Related:** Navigator 2.0, Deep Linking, Router API, Redirects
**Plain:** A Flutter package for moving between screens using web-address-style paths. It handles links into the app, automatic redirects, and screens nested inside other screens.
**Simple:** Tapping a link to your profile page sends you to the login page first, because you aren't signed in yet.

### Navigator 2.0 (Flutter)
**Meaning:** Flutter's declarative routing API modeling the page stack as data. Navigator 2.0 powers GoRouter and URL-driven apps.
**Usage:** "Navigator 2.0 declarative pages survive state restoration cleanly."
**Related:** GoRouter, Router Delegate, Page Stack, Deep Linking
**Plain:** Flutter's screen-navigation system where the stack of open pages is described as a list of data. Change the list and the screens follow; GoRouter is built on it.
**Simple:** A stack of cards always matches a written list: cross out the top name and that card disappears.

### Navigation (React Navigation)
**Meaning:** The dominant RN navigation library providing stack, tab, and drawer navigators in JS with native transitions. React Navigation owns RN routing conventions.
**Usage:** "React Navigation linking config maps URLs to nested stacks."
**Related:** Deep Linking, Stack Navigator, Linking Config, Navigation State
**Plain:** The main navigation library for React Native, offering stacked screens, tab bars and slide-out side menus, with smooth native-style transitions.
**Simple:** Tap a tab at the bottom to switch sections, open a page that slides in, then swipe back to return.

### SQLDelight (KMP)
**Meaning:** Square's type-safe SQL code generator for Kotlin Multiplatform. SQLDelight compiles .sq files to typed Kotlin APIs per platform.
**Usage:** "SQLDelight queries compile to type-safe Kotlin for both platforms."
**Related:** KMP, SQLite, Codegen, Type Safety
**Plain:** A tool from Square for Kotlin Multiplatform that reads database queries written in .sq files and generates Kotlin code for each platform that checks the right kind of data goes in and out.
**Simple:** You write a form once, and a helper prints copies for two offices that refuse a date typed into the phone-number box.

### Drift (Flutter / Dart SQLite)
**Meaning:** A reactive SQLite ORM for Flutter generating Dart database code with streams. Drift watches queries and emits updated rows.
**Usage:** "Drift watches the drafts table and streams updates to the UI."
**Related:** SQLite, Reactive DB, Codegen, Offline
**Plain:** A Flutter library for a local database (SQLite) that generates Dart code for you. It watches queries and sends fresh results whenever the matching rows change.
**Simple:** Your list of drafts refreshes by itself the moment you save a new one, without pulling down to reload.

### WatermelonDB
**Meaning:** A reactive SQLite database for React Native with lazy loading and sync protocols. WatermelonDB suits offline-first RN apps with big datasets.
**Usage:** "WatermelonDB lazy-loads thousands of records without jank."
**Related:** SQLite, Offline-First, Sync, Lazy Loading
**Plain:** A local database for React Native that loads records only when they're needed and can sync with a server. It suits offline-first apps holding lots of data.
**Simple:** A huge photo library scrolls smoothly because the app fetches each picture only as it comes into view.

### Offline-First (Mobile Architecture)
**Meaning:** Apps treating local storage as source of truth and syncing opportunistically. Offline-first design uses queues, CRDTs, and conflict resolution.
**Usage:** "Offline-first means edits queue locally and sync when connectivity returns."
**Related:** Sync Engine, CRDT, Outbox Pattern, WatermelonDB
**Plain:** An app design where data saved on the device is treated as the real version, and changes sync with the server whenever possible. It needs ways to settle conflicting edits.
**Simple:** On a plane you edit your to-do list; after landing, the changes quietly upload to your account.

### Sync Engine
**Meaning:** The subsystem reconciling local mutations with the server: pull, push, conflict handling. Sync engines range from simple last-write-wins to CRDT merges.
**Usage:** "The sync engine replays the outbox in order after reconnect."
**Related:** Offline-First, Outbox, Conflict Resolution, CRDT
**Plain:** The part of an app that matches changes made on the device with the server: pulling new data, pushing local changes, and settling conflicts, from simple 'latest wins' to automatic merging.
**Simple:** Back online, your phone sends the three notes you wrote in the tunnel and downloads the one your laptop added.

### Outbox Pattern (Mobile)
**Meaning:** Persisting outgoing changes locally in an outbox table, delivered and deleted on ack. The outbox guarantees at-least-once sync semantics.
**Usage:** "Write the mutation and outbox row in one transaction."
**Related:** Sync Engine, Transactional Outbox, Retry, Idempotency
**Plain:** Outgoing changes are first saved in a local outbox list. Each is sent to the server and removed only after the server confirms, so none is lost, though one may arrive twice.
**Simple:** Letters wait in your outbox tray, and you only throw one away after the post office hands you a receipt.

### CRDT (Conflict-Free Replicated Data Type)
**Meaning:** Data structures merging concurrent edits deterministically without central coordination. CRDTs power collaborative offline-first mobile features.
**Usage:** "CRDT text merging lets two users edit the note offline."
**Related:** Sync Engine, Offline-First, OT, Collaboration
**Plain:** Data structures designed so edits made separately on different devices merge automatically and always end up the same, without a central server deciding.
**Simple:** Two friends edit the same shopping list offline; when both phones reconnect, both lists show every item, identically.

### Operational Transformation (OT)
**Meaning:** The classic collaboration algorithm transforming concurrent operations against each other. OT underlies real-time document sync on mobile.
**Usage:** "OT transforms the insert against a concurrent delete cleanly."
**Related:** CRDT, Collaboration, Sync, Version Vectors
**Plain:** A classic method for real-time collaboration: when two people edit at the same moment, each edit is adjusted against the other so both copies end up matching.
**Simple:** You add a word at the start while a friend deletes one further on; their delete shifts over so it still removes the right word.

### Localization (Cross-Platform)
**Meaning:** Frameworks (intl, i18next, Fluent) externalizing strings, plurals, and formatting per locale. Cross-platform i18n must cover platform date/number formatters too.
**Usage:** "flutter_localizations plus intl handles plural rules per locale."
**Related:** i18n, l10n, ARB, ICU Messages
**Plain:** Tools that move an app's text, plural forms and formatting out of the code into per-language files. Cross-platform apps must also cover each platform's own date and number formatting.
**Simple:** Switch your phone to Spanish and the app's buttons, dates and 'three messages' all change to read naturally.

### ARB Files (Flutter Localization)
**Meaning:** JSON-based Application Resource Bundle files holding localized Flutter strings. ARB files drive gen-l10n code generation.
**Usage:** "Add the key to app_en.arb and regenerate the localizations."
**Related:** Localization, gen-l10n, Intl, AppLocalizations
**Plain:** Files in a simple text format (JSON) holding a Flutter app's translated text, one file per language. Flutter's gen-l10n tool reads them to generate code.
**Simple:** A notebook with one page per language, each listing 'greeting' and how to say it there.

### gen-l10n
**Meaning:** Flutter's tool generating localization Dart classes from ARB files. gen-l10n produces type-safe AppLocalizations accessors.
**Usage:** "Run gen-l10n after editing ARBs or the new strings won't compile."
**Related:** ARB, Localization, Codegen, AppLocalizations
**Plain:** A Flutter tool that reads the translation files (ARB files) and generates Dart code, so each piece of text is reached by a checked name instead of typed-out text.
**Simple:** After you add a new phrase to your translation pages, a helper updates the app's index so it can find that phrase by name.

### ICU MessageFormat
**Meaning:** The Unicode-standard syntax for plurals, genders, and selects in localized messages. ICU patterns keep translations grammatically correct.
**Usage:** "ICU plural syntax picks one/few/many forms per language rules."
**Related:** Localization, Plurals, ARB, i18next
**Plain:** A standard way of writing translatable messages that change with a number, gender or other choice. It lets each language follow its own grammar, like separate forms for one, few or many.
**Simple:** The app shows '1 message' or '5 messages', picking the right ending for whatever number arrives.

### i18next (RN/Web)
**Meaning:** The internationalization framework for JavaScript apps including React Native. i18next handles namespaces, interpolation, and pluralization.
**Usage:** "i18next namespaces split settings strings from onboarding copy."
**Related:** Localization, ICU, react-i18next, Plurals
**Plain:** A translation framework for JavaScript apps, including React Native. It groups text into sections, inserts values like names into sentences, and picks the right plural form.
**Simple:** The app greets 'Hi Sam, you have 2 new messages' in English or German, filling in your name and count.

### RTL (Right-to-Left Layout)
**Meaning:** Mirrored layouts for Arabic/Hebrew locales flipping directionality. Cross-platform frameworks mirror flex rows and icons automatically.
**Usage:** "RTL mirroring flipped the back chevron; check the progress indicator too."
**Related:** Localization, Directionality, Flexbox, Text Direction
**Plain:** For languages read right to left, such as Arabic and Hebrew, the layout is mirrored. Cross-platform frameworks flip rows and direction-pointing icons automatically.
**Simple:** Switch the phone to Arabic and the back arrow jumps to the right side, pointing the other way.

### Accessibility (Cross-Platform)
**Meaning:** Screen-reader and switch-access support via Semantics (Flutter), accessibilityElements (RN), traits (KMP/native). Cross-platform a11y APIs map to platform services.
**Usage:** "Add semantics labels so TalkBack reads the cart button correctly."
**Related:** Semantics, TalkBack, VoiceOver, Accessibility Audit
**Plain:** Support for screen readers and switch controls, added through each framework's accessibility tools. These tools pass the information on to Android's and iOS's own accessibility services.
**Simple:** A blind user's phone says 'Add to cart, button' aloud when their finger touches it.

### Semantics (Flutter Accessibility)
**Meaning:** Flutter's accessibility tree describing widgets to screen readers. Semantics nodes carry labels, hints, and actions.
**Usage:** "Wrap the icon button in Semantics(label: 'Close') for VoiceOver."
**Related:** Accessibility, TalkBack, VoiceOver, SemanticsService
**Plain:** Flutter's description of the screen for screen readers, kept as a tree of nodes. Each node carries a label, a hint, and the actions someone can perform.
**Simple:** An X icon is quietly tagged 'Close', so the phone says 'Close' aloud when someone touches it.

### TalkBack / VoiceOver (Mobile Screen Readers)
**Meaning:** Android's TalkBack and iOS's VoiceOver screen readers consuming accessibility trees. Cross-platform apps must populate both trees correctly.
**Usage:** "Test the whole checkout with VoiceOver and TalkBack before release."
**Related:** Semantics, Accessibility, Screen Reader, A11y Audit
**Plain:** The built-in screen readers on Android (TalkBack) and iOS (VoiceOver). They read an app's accessibility descriptions aloud, so cross-platform apps must fill in both platforms' descriptions correctly.
**Simple:** With the reader turned on, sliding a finger across the screen makes the phone announce each button and heading.

### Testing (Cross-Platform)
**Meaning:** Framework-specific test stacks: Jest + Detox for RN, flutter_test/integration_test for Flutter, commonTest for KMP. Shared logic tests run per platform CI.
**Usage:** "Detox drives the RN E2E flow on a real emulator farm nightly."
**Related:** Jest, Detox, commonTest, Golden Tests
**Plain:** Each cross-platform framework has its own testing tools: Jest and Detox for React Native, flutter_test for Flutter, commonTest for Kotlin Multiplatform. Tests of shared code run on each platform's automated builds.
**Simple:** A recipe gets taste-tested in both the city kitchen and the beach kitchen, because their ovens differ.

### Detox (RN E2E)
**Meaning:** Graybox end-to-end testing for React Native synchronizing with the JS bridge for deterministic waits. Detox eliminates flaky sleeps in RN UI tests.
**Usage:** "Detox waits for network idle instead of sleeping in tests."
**Related:** E2E Testing, Jest, Synchronization, Maestro
**Plain:** A tool for testing React Native apps from start to finish. It knows when the app is busy and waits until it's idle, instead of pausing for guessed lengths of time.
**Simple:** A test robot taps 'Log in' and waits exactly until the next screen settles, never guessing 'wait three seconds'.

### Maestro (Mobile E2E)
**Meaning:** The YAML-based cross-platform UI testing framework driving flows on Android and iOS emulators/devices. Maestro flows are readable non-code tests.
**Usage:** "Maestro flow covers signup on both platforms from one script."
**Related:** Detox, E2E, UI Automator, XCUITest
**Plain:** A testing tool that steps through app screens on Android and iOS devices or simulators, using simple readable step files (YAML) instead of code.
**Simple:** A checklist says 'tap Sign up, type email, tap Next', and a robot follows it on two different phones.

### Golden Tests (Flutter)
**Meaning:** Flutter screenshot tests comparing rendered frames against golden PNGs. Goldens catch pixel regressions in shared widgets.
**Usage:** "Golden tests fail when the font metrics change: update baselines."
**Related:** Snapshot Testing, Pixel Comparison, Widget Tests, Regression
**Plain:** Flutter tests that draw part of the screen and compare it with a saved reference picture. Any pixel difference makes the test fail.
**Simple:** You compare today's photo of a button with the approved photo and spot one letter that shifted slightly.

### commonTest (KMP)
**Meaning:** KMP's shared test source set run on every target platform. commonTest assertions execute per platform in CI matrices.
**Usage:** "Put the pricing tests in commonTest so iOS and Android both run them."
**Related:** KMP, Source Sets, Test Matrix, CI
**Plain:** The shared folder of tests in a Kotlin Multiplatform project. These tests run separately on every target platform, such as Android and iOS.
**Simple:** One quiz is handed to two classes, and each class takes it separately.

### Jest (RN Unit Tests)
**Meaning:** The JavaScript test runner standard for React Native unit tests. Jest mocks native modules commonly in RN suites.
**Usage:** "Mock the native module in Jest before rendering the component."
**Related:** Testing Library, Mocks, Detox, Unit Tests
**Plain:** The standard JavaScript tool for running small, quick tests in React Native projects. These tests often swap phone-only features for stand-ins (mocks).
**Simple:** Rehearsing a play with a cardboard phone instead of a real one, so nobody needs to make actual calls.

### React Native Testing Library
**Meaning:** Component testing utilities querying RN elements by role/text like Testing Library web. RNTL encourages user-centric component tests.
**Usage:** "RNTL fireEvent.press the button found by role."
**Related:** Jest, Testing Library, Component Tests, Queries
**Plain:** Tools for testing React Native components the way a user would: finding elements by visible text or role, such as 'button', rather than by internal details.
**Simple:** A test finds the button labeled 'Pay' just as you would by looking, then presses it.

### Widget Test (Flutter)
**Meaning:** Flutter tests pumping widgets in a test binding without a device. Widget tests assert rendering and interactions headlessly.
**Usage:** "Pump the widget and tap the button in a widget test."
**Related:** Golden Tests, Integration Test, Test Binding, Finder
**Plain:** Flutter tests that build part of the interface in a simulated setting, with no phone or screen. They check what appears and what happens on taps.
**Simple:** Rehearsing a puppet show without a stage or audience, checking each puppet moves when its string is pulled.

### Integration Test (Flutter)
**Meaning:** Flutter tests running the real app on device/emulator via integration_test. Integration tests cover platform channels end-to-end.
**Usage:** "Integration test drives the camera plugin on a physical device."
**Related:** Widget Test, E2E, Device Farm, Maestro
**Plain:** Flutter tests that run the real, complete app on a phone or emulator (a simulated phone), including the parts that talk to the device itself, like the camera.
**Simple:** A robot opens the full app on a real phone, takes a photo with the camera, and checks it was saved.

### Build Flavors / Schemes (Cross-Platform)
**Meaning:** Per-environment builds (dev/staging/prod) in Gradle flavors, Xcode schemes, and Flutter --flavor. Flavor systems parameterize endpoints and keys.
**Usage:** "The staging flavor injects the staging base URL at build time."
**Related:** Build Variants, Dart Defines, xcconfig, Environment Config
**Plain:** Separate versions of an app built for different stages, like development, testing and the live release. Each version gets its own server addresses and keys without changing the code.
**Simple:** A tester's phone shows two copies of the same app: one talks to the practice server, the other to the real one.

### Dart Defines (--dart-define)
**Meaning:** Compile-time key-value constants injected into Flutter builds for environment values. Dart defines parameterize flavors without code changes.
**Usage:** "Pass API_BASE via --dart-define for the staging flavor build."
**Related:** Build Flavors, Environment, CI Secrets, Config
**Plain:** Fixed name-and-value settings passed in when a Flutter app is built, such as which server address to use. They let different versions be built without editing the code.
**Simple:** You write 'Happy Birthday, Mia' on the order form, and the same cake recipe comes out personalized.

### Environment Config (Secrets in Mobile Builds)
**Meaning:** Managing per-env endpoints and public keys versus true secrets that must never ship in binaries. Mobile env config holds only public values.
**Usage:** "API keys in the mobile build are public by definition: scope them down."
**Related:** Secrets Scanning, Dart Defines, Gradle Properties, xcconfig
**Plain:** Managing settings like server addresses that differ per stage. Anything packed into a mobile app can be read by its users, so only public values belong there, never true secrets.
**Simple:** Anything printed on a flyer is public, so you'd never print your safe's code on it.

### CI/CD for Cross-Platform (Codemagic / Bitrise / GitHub Actions)
**Meaning:** Continuous integration building both platforms per change with signing and store automation. Cross-platform CI matrices multiply build time and cache needs.
**Usage:** "Codemagic builds both platforms and uploads to both stores per merge."
**Related:** Fastlane, EAS Build, GitHub Actions, Build Matrix
**Plain:** Automated services that build both the Android and iOS app after each change, sign them, and send them to the stores. Building for both multiplies build time and the need to reuse saved work.
**Simple:** Every time a change is approved, a machine bakes both versions of the app and delivers them to both shops.

### EAS Build (Expo Application Services)
**Meaning:** Expo's hosted cloud build service producing signed Android/iOS artifacts. EAS Build handles credentials, queues, and store submissions.
**Usage:** "Trigger EAS Build for a production profile on merge to main."
**Related:** Expo, CI/CD, Credentials, Store Submit
**Plain:** Expo's online service that builds signed Android and iOS app files on its own computers. It manages signing credentials, a waiting line of builds, and sending apps to the stores.
**Simple:** You send your recipe to a bakery that bakes, seals and labels the cake, then puts it on the store shelf.

### Code Signing (Cross-Platform)
**Meaning:** Platform signing handled per target (Gradle keystores for Android, profiles/certificates for iOS) automated by fastlane match or EAS credentials. Cross-platform pipelines must secure both identities.
**Usage:** "EAS credentials sync the iOS profile so CI never prompts."
**Related:** Keystore, Provisioning Profile, Match, Signing Identity
**Plain:** Each platform requires apps to carry a digital signature proving who made them: Android uses keystore files, iOS uses certificates and profiles. Tools like fastlane match or EAS automate both, and both must be protected.
**Simple:** Two shops each demand a different wax seal on your parcel, so you keep both seals locked away safely.

### Store Submission Automation
**Meaning:** Pipelines uploading bundles/IPAs with metadata via store APIs (Fastlane deliver/supply, EAS Submit, Gradle Play Publisher). Automation covers versioning, changelogs, and rollout control.
**Usage:** "Supply uploads the AAB and promotes the track automatically."
**Related:** Fastlane, Play Developer API, App Store Connect API, Rollout
**Plain:** Automated steps that upload finished app files and their store details through the app stores' own services. They also handle version numbers, change notes and how widely a release goes out.
**Simple:** A machine uploads the new app version, fills in 'What's new', and releases it to a few users first.

### Performance Budget (Mobile)
**Meaning:** Enforced limits on APK/IPA size, startup time, and frame drops per release. Budgets fail CI when regressions creep in.
**Usage:** "The performance budget rejects builds over a 25 MB download size."
**Related:** APK Size, Startup, Frame Metrics, CI Gates
**Plain:** Set limits on app size, launch time and dropped animation frames for each release. When a new build goes over a limit, the automated checks fail it.
**Simple:** A bag on the check-in scale weighs too much, so it can't board until something comes out.

### Startup Time (Cold Start)
**Meaning:** Time from tap to first interactive frame, dominated by process creation, dex/class loading, and init work. Warm/hot starts reuse processes and caches.
**Usage:** "Cold start regressed 400 ms after the new SDK init: defer it."
**Related:** Baseline Profile, App Startup Library, Deferred Init, Frame Metrics
**Plain:** The time from tapping an app's icon to its first usable screen when the app wasn't already running. Starting the app, loading its code and setup work take most of it; warm starts reuse what's loaded.
**Simple:** Opening an app first thing in the morning takes longer than switching back to it a minute later.

### Frame Budget (60/90/120 Hz)
**Meaning:** The per-frame time budget (16.7 ms at 60 Hz, 8.3 ms at 120 Hz) displays demand. Exceeding it drops frames and janks scrolling.
**Usage:** "At 120 Hz the frame budget halves; the blur pass no longer fits."
**Related:** Choreographer, Jank, Vsync, Impeller
**Plain:** The time an app has to draw each picture on screen, set by how often the display refreshes; faster screens leave less time. Missing it skips pictures, and scrolling stutters.
**Simple:** A flipbook needs a new page on every beat; if one drawing isn't ready in time, the motion jerks.

### Memory Footprint (Mobile)
**Meaning:** RAM consumption shaping kill risk and thermal behavior on constrained devices. Footprint budgets matter most on low-RAM Android tiers.
**Usage:** "Memory footprint doubled after caching full-res thumbnails globally."
**Related:** LMK, Image Cache, Downsampling, Low-RAM Devices
**Plain:** How much working memory (RAM) an app uses. On phones with little memory, a large footprint makes the system more likely to close the app and affects how hot the phone gets.
**Simple:** A guest who spreads luggage across every room is the first one the host asks to leave.

### Battery Impact (Mobile Perf)
**Meaning:** Energy cost of wake locks, polling, and radios measured in drain and Battery Historian. Background work is metered by the OS aggressively.
**Usage:** "Battery Impact flagged the 5-second polling loop overnight."
**Related:** Doze, WakeLock, JobScheduler Constraints, Background Fetch
**Plain:** How much battery an app's work uses, such as keeping the phone awake, checking for news repeatedly, or using wireless radios. The phone's operating system strictly limits work done in the background.
**Simple:** An app that checks for messages every few seconds all night leaves your phone nearly empty by morning.

### Thermal Throttling
**Meaning:** CPU/GPU frequency reductions under heat, slowing sustained mobile workloads. Benchmarks must account for thermal state on devices.
**Usage:** "Thermal throttling cut sustained fps 30% after two minutes of play."
**Related:** Sustained Performance, Benchmarks, Headroom, FPS
**Plain:** When a phone's chips get hot, the phone lowers their speed to cool down. Long, heavy tasks then slow, so speed tests must account for how warm the device is.
**Simple:** After a long gaming session the phone feels warm and the game starts running choppier.

### Device Fragmentation (Android)
**Meaning:** The diversity of OEMs, OS versions, GPUs, and skins complicating Android QA. Fragmentation drives matrix testing and compat layers.
**Usage:** "Device fragmentation means the GPU driver bug only hits one OEM."
**Related:** Matrix Testing, OEM Skins, API Levels, Compatibility
**Plain:** Android runs on phones from many makers, with different system versions, graphics chips and custom looks. This variety makes testing harder, so teams test many combinations.
**Simple:** Your game looks perfect on your phone but shows a black screen on one brand you never tried.

### OEM Skin (Android)
**Meaning:** Manufacturer UI/process modifications atop AOSP: Samsung One UI, Xiaomi HyperOS. Skins alter background-kill aggressiveness and permission flows.
**Usage:** "The OEM skin kills our service; request battery-whitelisting in onboarding."
**Related:** Fragmentation, Battery Optimization, Background Limits, Vendor Differences
**Plain:** A phone maker's own changes to the basic Android system, such as Samsung's One UI. These change how aggressively background apps get closed and how permission requests work.
**Simple:** Your step counter works all day on one brand of phone, but another brand closes it to save battery.

### Device Farm (Testing)
**Meaning:** Cloud/lab fleets of physical devices for automated and manual testing at scale. Device farms cover the fragmentation matrix CI cannot emulate.
**Usage:** "Run the smoke suite on the device farm across 30 models nightly."
**Related:** Emulator, Matrix Testing, Firebase Test Lab, BrowserStack
**Plain:** A large collection of real phones, in the cloud or a lab, used for automated and manual testing. It covers the many device models that simulated phones can't reproduce.
**Simple:** A room with shelves of hundreds of different phones, all running your app's test at once.

### Firebase Test Lab
**Meaning:** Google's device-farm testing service running instrumentation on real hardware in cloud labs. Test Lab preflight checks gate Play uploads.
**Usage:** "Test Lab preflight caught the crash on a low-end Galaxy."
**Related:** Device Farm, Instrumentation, Preflight, Robolectric
**Plain:** Google's service that runs Android app tests on real phones in its cloud labs. Its pre-launch checks on apps uploaded to Google Play can catch problems before release.
**Simple:** You upload your app, and before launch a report says it crashes on one older, cheaper phone.

### Robolectric
**Meaning:** JVM-based Android test framework simulating framework behavior on the JVM without an emulator. Robolectric shadows Android APIs for fast unit tests.
**Usage:** "Robolectric runs the repository tests in seconds on the JVM."
**Related:** Unit Tests, Shadows, AndroidX Test, Emulator
**Plain:** A testing tool that imitates Android's behavior on an ordinary computer, so Android code can be tested quickly without starting an emulator (a simulated phone).
**Simple:** Practicing driving in a simulator at home instead of booking a real car for every lesson.

### AndroidX Test
**Meaning:** Google's libraries for instrumentation and UI testing (Espresso, UI Automator, JUnit rules). AndroidX Test is the standard device-test toolkit.
**Usage:** "Espresso from AndroidX Test drives the login form in instrumentation."
**Related:** Espresso, UI Automator, Instrumentation Test, Robolectric
**Plain:** Google's standard set of libraries for testing Android apps on devices, including Espresso and UI Automator, for checking how screens behave.
**Simple:** A toolbox for checking a car: one tool presses the pedals, another watches the dashboard lights.

### Espresso (Android UI Testing)
**Meaning:** AndroidX's synchronous UI testing framework matching views and asserting actions. Espresso syncs with the main thread to avoid flakiness.
**Usage:** "Espresso clicks through checkout without a single sleep."
**Related:** AndroidX Test, UI Automator, Idling Resource, Instrumentation
**Plain:** An Android testing framework that finds screen elements, performs actions like taps, and checks results. It waits for the app's main work to finish before each step, so tests don't fail randomly.
**Simple:** A tester taps 'Pay' only after the page fully settles, so the test never trips over a half-loaded screen.

### UI Automator
**Meaning:** AndroidX framework driving apps and system UI black-box via accessibility. UI Automator suits cross-app and installer flows Espresso cannot reach.
**Usage:** "UI Automator grants the permission dialog the app test cannot forge."
**Related:** Espresso, Accessibility, Black-Box Testing, System UI
**Plain:** An Android testing framework that controls apps from the outside using accessibility information, including the phone's own screens. It handles steps across apps, like permission pop-ups, that Espresso can't reach.
**Simple:** A test robot taps 'Allow' on the phone's own permission pop-up, something a tester stuck inside the app can't touch.

### XCUITest (iOS UI Testing)
**Meaning:** Apple's UI testing framework driving apps via accessibility snapshots. XCUITest powers iOS E2E in Xcode test plans.
**Usage:** "XCUITest scrolls the table and taps the first cell by identifier."
**Related:** XCTest, UI Test, Accessibility, Maestro
**Plain:** Apple's framework for testing iOS app screens. It controls the app from outside using the accessibility description of what's on screen, and runs from Xcode, Apple's developer app.
**Simple:** A robot scrolls a list of contacts and taps the first name, just like your thumb would.

### Accessibility Audit (Mobile)
**Meaning:** Systematic checks of labels, contrast, target sizes, and screen-reader flows per WCAG/platform guidance. Audits gate store accessibility badges and legal exposure.
**Usage:** "The accessibility audit failed 12 screens on contrast and labels."
**Related:** Semantics, TalkBack, VoiceOver, WCAG
**Plain:** A systematic check of an app for missing labels, weak color contrast, small tap targets and screen-reader problems, following accessibility guidelines. The results affect store accessibility badges and legal risk.
**Simple:** An inspector finds grey text on a white button too faint to read, and a button too tiny to tap.

### WCAG (Web Content Accessibility Guidelines, Mobile)
**Meaning:** The accessibility standard referenced by mobile accessibility law and store expectations. WCAG contrast and focus rules apply to native apps too.
**Usage:** "WCAG AA contrast is our design-system minimum for text."
**Related:** Accessibility Audit, Contrast, Focus Order, Legal Compliance
**Plain:** The main accessibility standard, referred to by accessibility laws and app store expectations. Its rules on color contrast and on which item is selected for keyboard-style control apply to phone apps too.
**Simple:** Text must stand out enough from its background that someone with weaker eyesight can still read it.

### Internationalization (i18n) / Localization (l10n) Distinction
**Meaning:** i18n is designing the app for many locales; l10n is translating and adapting for one. Platforms separate the engineering from the translation work.
**Usage:** "i18n prep this sprint, l10n for German next sprint."
**Related:** Localization, ICU, ARB Files, Globalization
**Plain:** Internationalization is engineering an app so it can support many languages and regions; localization is translating and adapting it for one of them.
**Simple:** First a builder adds adjustable shelves to a shop; later the owner fills them with local products for Germany.

### Globalization (g11n)
**Meaning:** The umbrella term covering internationalization, localization, and access language support. g11n programs coordinate engineering and translation vendors.
**Usage:** "g11n budget covers translation, review, and locale testing."
**Related:** i18n, l10n, Translation Workflow, Locale Testing
**Plain:** An umbrella term covering internationalization (preparing an app for many languages), localization (adapting it for one) and language support. Such programs coordinate engineers with translation companies.
**Simple:** A company launching in five countries plans it all: building the app to fit, translating it, and checking each country's version.

### Pseudolocalization
**Meaning:** Fake-locale testing transforming strings (accents, expansion) to expose hard-coded text and layout breaks. Pseudo builds catch i18n bugs without translations.
**Usage:** "Pseudolocalization expanded German strings 40% and broke the header."
**Related:** Localization Testing, String Formatting, Layout, Hard-Coded Strings
**Plain:** Testing with a fake language that adds accents and lengthens text. It reveals text that never gets translated and layouts that break with longer words, without needing real translations.
**Simple:** 'Settings' shows up as '[Šéţţîñĝš!!!]'; any plain 'Settings' still showing was forgotten when making the app translatable.

### Hard-Coded Strings
**Meaning:** User-facing text embedded in code instead of resource/localization files. Hard-coded strings block translation and cause layout overflow in other locales.
**Usage:** "Hard-coded strings in layouts are why half the app is English-only."
**Related:** Resources, Localization, Pseudolocalization, ARB Files
**Plain:** Text shown to users written directly into the code instead of separate translation files. It can't be translated, and layouts may break when other languages need more space.
**Simple:** The whole app switches to French, but one button still says 'Buy now' in English.

### String Resources (Android res/values)
**Meaning:** Android string declarations in values/strings.xml per locale. String resources feed translation pipelines and lint checks.
**Usage:** "Move the label to string resources so translations pick it up."
**Related:** Resources, Localization, Lint, Translation Files
**Plain:** On Android, an app's text is listed in strings.xml files, one per language. Translation tools and automatic code checks read these files.
**Simple:** Each phrase sits in a labeled jar, with a matching shelf of jars for every language.

### Plurals (Android / ICU)
**Meaning:** Locale-specific quantity strings selected by count rules. Plurals resources encode zero/one/other forms per language grammar.
**Usage:** "Use plurals resources: '1 items' fails review in every locale."
**Related:** ICU MessageFormat, Localization, Quantity Strings, Grammar
**Plain:** Text that changes with a count, chosen by each language's grammar rules. Plural resources list forms like zero, one and other for every language.
**Simple:** The app shows '1 item' and '3 items', never '1 items'.

### Number / Date Formatting (Locale)
**Meaning:** Per-locale rendering of numbers, currencies, and dates via platform formatters. Hand formatting breaks across regions and calendars.
**Usage:** "Format amounts with NumberFormat; manual commas break in de-DE."
**Related:** ICU, Locale, Currency, DateTime Formatters
**Plain:** Showing numbers, money and dates the way each region expects, using the platform's built-in formatters. Formatting by hand breaks across regions and calendars.
**Simple:** The same price shows as 1,234.50 for an American and 1.234,50 for a German.

### Time Zone Handling (Mobile)
**Meaning:** Storing instants in UTC and rendering in device/user zone with DST awareness. Time-zone bugs cluster around DST transitions and travel.
**Usage:** "Store UTC, render local: the DST bug came from storing wall time."
**Related:** UTC, DST, ISO 8601, Calendar APIs
**Plain:** Saving moments in time in one universal clock (UTC) and showing them in the user's local time, accounting for daylight saving. Bugs cluster around clock changes and travel.
**Simple:** A party invite shows 8 p.m. for your friend in Paris and 2 p.m. for you in New York.

### ISO 8601 (Mobile Dates)
**Meaning:** The international date-time format mobile APIs exchange. ISO 8601 strings with offsets prevent timezone ambiguity.
**Usage:** "Send ISO 8601 with offset; naive strings broke the scheduler."
**Related:** Time Zone Handling, Serialization, UTC, API Contracts
**Plain:** The international standard way of writing dates and times as text, like 2026-12-19T09:30+01:00. Including the time-zone offset removes doubt about which moment is meant.
**Simple:** Instead of '03/04', which could mean March or April, everyone writes year, month, day in one fixed order.

### DTO / API Models (Cross-Platform)
**Meaning:** Data transfer objects mirroring backend schemas, mapped to domain models per platform. DTOs isolate wire-format churn from app logic.
**Usage:** "Keep the DTO Codable/KSerializable; map to domain at the boundary."
**Related:** Codable, Kotlinx Serialization, Mapping Layer, API Contracts
**Plain:** Simple data shapes that match exactly what the server sends, then converted into the app's own models. This keeps changes in the server's format from spreading through the app.
**Simple:** A delivery arrives in the shipper's boxes; you unpack it into your own drawers, so new box styles don't matter.

### Kotlinx Serialization
**Meaning:** Kotlin's official serialization library supporting JSON, ProtoBuf, and custom formats across JVM/Native/JS. kotlinx.serialization powers KMP models (formerly kotlinx.serialization wasn't in stdlib).
**Usage:** "Declare the model @Serializable and let kotlinx handle JSON."
**Related:** DTO, KMP, JSON, ProtoBuf
**Plain:** Kotlin's official library for turning data into text or compact formats, like JSON, and back again, on every platform Kotlin runs on. Kotlin Multiplatform apps use it for shared data.
**Simple:** Packing a toy flat into a box to ship and rebuilding it exactly at the other end.

### ProtoBuf (Protocol Buffers, Mobile)
**Meaning:** Google's binary serialization for compact, schema-evolved mobile payloads. ProtoBuf suits high-frequency sync and gRPC mobile APIs.
**Usage:** "ProtoBuf fields carry evolution rules; never reuse field numbers."
**Related:** Serialization, gRPC, Schema Evolution, Wire Format
**Plain:** Google's compact binary format for sending data, defined by a schema (a written list of fields). Numbered fields let the format change over time while old and new apps still understand each other.
**Simple:** Instead of writing 'name: Sam', both sides agree 'box 1 is the name', so the messages stay tiny.

### gRPC (Mobile)
**Meaning:** RPC framework over HTTP/2 with ProtoBuf contracts, used by mobile clients for efficient APIs. gRPC streaming suits chatty mobile sync.
**Usage:** "gRPC bidirectional streaming powers the live order tracking."
**Related:** ProtoBuf, HTTP/2, Streaming RPC, API Layer
**Plain:** A framework for apps to call server functions over the web, using ProtoBuf descriptions of each call. Its streaming keeps a connection open so many small messages flow both ways.
**Simple:** A delivery app keeps a line open, so the driver's dot on the map moves without you refreshing.

### GraphQL (Mobile)
**Meaning:** Query language letting clients request exact field trees from one endpoint. Mobile GraphQL clients cache normalized responses per entity.
**Usage:** "Apollo caches the GraphQL product fragments offline."
**Related:** Apollo, REST, Normalized Cache, Field Selection
**Plain:** A query language letting an app ask one server address for exactly the nested fields it needs. Mobile apps save the answers, organized by item, for reuse.
**Simple:** Ordering a sandwich by naming exactly the fillings you want, instead of picking a fixed menu meal.

### Apollo (Mobile GraphQL)
**Meaning:** The GraphQL client ecosystem (Apollo Kotlin/Android, Apollo iOS, Apollo Client RN). Apollo handles cache normalization and optimistic updates.
**Usage:** "Apollo Kotlin codegen generates typed operations from the schema."
**Related:** GraphQL, Normalized Cache, Codegen, Optimistic Updates
**Plain:** A family of GraphQL tools for Android, iOS and React Native. They store each item from answers once for reuse, and can show the expected result before the server confirms it.
**Simple:** Tap 'like' and the heart turns red instantly; if the server later refuses, it turns back.

### REST API (Mobile Clients)
**Meaning:** HTTP resource-oriented APIs consumed by mobile apps with JSON payloads. REST remains the default mobile backend style despite GraphQL/gRPC alternatives.
**Usage:** "Version the REST API; mobile clients in the wild lag releases."
**Related:** HTTP, JSON, Versioning, API Contracts
**Plain:** A common way for apps to talk to servers over the web: each kind of data has its own address, and data usually travels as JSON text. It remains the default for mobile backends.
**Simple:** A library where each shelf has an address; ask for shelf 'books/42' and you get that book's details.

### API Versioning (Mobile Backends)
**Meaning:** Compatibility strategies (URL, header, media-type) because installed apps cannot force-update. Mobile backends support old versions for years.
**Usage:** "Keep v1 alive until install-share drops below 1%."
**Related:** DTO, Schema Evolution, Force Upgrade, Compatibility Window
**Plain:** Keeping older ways of talking to the server working, because installed apps can't be forced to update. Mobile backends support old versions for years, marking the version in the address or message details.
**Simple:** A shop keeps the old door open for customers with old keys while new customers use the new entrance.

### Force Upgrade (Forced Update)
**Meaning:** Blocking old app versions with a mandatory-update wall when backends break compatibility. Force-upgrade needs store-review-friendly messaging and tolerance analysis.
**Usage:** "Force upgrade below build 400: the old auth flow is deprecated."
**Related:** Min Version Check, Remote Config, API Versioning, Upgrade Prompt
**Plain:** Blocking old app versions with a screen that demands an update, used when the server stops supporting them. The message must satisfy store reviewers, and teams first weigh how many users it affects.
**Simple:** You open the game and a screen says 'Please update to keep playing', with only one button: Update.

### Remote Config (Firebase Remote Config)
**Meaning:** Server-driven key-value configuration fetched at runtime to tune features and kill switches. Remote Config risks accidental behavior changes without rollout discipline.
**Usage:** "Gate the new checkout behind Remote Config at 5%."
**Related:** Feature Flags, Kill Switch, A/B Testing, Gradual Rollout
**Plain:** Settings stored on a server that the app downloads while running, to adjust features or switch them off. Changing them without a careful rollout can alter app behavior by accident.
**Simple:** Overnight the shopping app's sale banner changes color for everyone, with no new download.

### Feature Flag (Mobile)
**Meaning:** Runtime toggles enabling/disabling features per user segment without redeploying. Flags coordinate cross-platform releases and experiments.
**Usage:** "The feature flag holds the redesign at 10% while we watch vitals."
**Related:** Remote Config, A/B Testing, Rollout, Kill Switch
**Plain:** Switches checked while the app runs that turn features on or off for chosen groups of users, without a new release. Teams use them to coordinate releases across platforms and run experiments.
**Simple:** Only some of your friends see the game's new map, until the team decides everyone gets it.

### Kill Switch
**Meaning:** A remote flag instantly disabling a broken feature, SDK, or endpoint. Kill switches are incident-response essentials in mobile apps.
**Usage:** "Flip the kill switch on the sharing SDK before the crash spreads."
**Related:** Feature Flag, Remote Config, Incident Response, Rollback
**Plain:** A remote setting that instantly turns off a broken feature, add-on library or server connection. It is a key emergency tool in mobile apps.
**Simple:** The share button starts crashing the app, so the team switches it off remotely and the button disappears.

### A/B Testing (Experiments, Mobile)
**Meaning:** Randomized experiments comparing variants on conversion/retention metrics. Mobile A/B platforms must respect store rules on metadata and prompts.
**Usage:** "A/B testing the paywall price across 50k users this week."
**Related:** Feature Flag, Experimentation, Metrics, Remote Config
**Plain:** Experiments where users are randomly split to see different versions, then compared on results like purchases or return visits. Mobile experiments must follow app store rules on listings and prompts.
**Simple:** Half the players see a price of three coins, half see five; the team counts which group buys more.

### Analytics SDK (Mobile)
**Meaning:** Instrumentation libraries (Firebase Analytics, Amplitude, Mixpanel) capturing product events. Analytics SDKs are Data Safety declaration items.
**Usage:** "The analytics SDK ships device IDs: declare them in Data Safety."
**Related:** Event Taxonomy, Attribution, Privacy Labels, SDK Inventory
**Plain:** A ready-made code package added to a mobile app that records what people do in it, such as taps and purchases. App stores ask developers to declare these packages in their privacy forms.
**Simple:** A shop app quietly notes every time someone taps "Add to cart", so the makers can count which buttons people really use.

### Event Taxonomy (Mobile Analytics)
**Meaning:** The governed naming/schema system for app events and properties. Taxonomies prevent dashboard chaos as event volume grows.
**Usage:** "Freeze the event taxonomy in a registry before adding checkout_v2."
**Related:** Analytics SDK, Event Schema, Data Governance, Tracking Plan
**Plain:** An agreed set of naming rules for the actions an app records and the details attached to them. Without it, similar actions get different names and the reports become a mess.
**Simple:** One team logs "BuyClick", another logs "purchase_tapped" for the same tap. A shared naming list makes everyone write "purchase_tapped".

### Tracking Plan (Analytics)
**Meaning:** The documented contract of events, properties, and owners for product analytics. Tracking plans version with app releases.
**Usage:** "Update the tracking plan before shipping the new funnel events."
**Related:** Event Taxonomy, Analytics, Schema Registry, Governance
**Plain:** A written agreement listing which actions an app records, what details each carries, and who is responsible for each one. It gets updated along with each new app version.
**Simple:** Before the new sign-up screen launches, the team adds "signup_started" and "signup_finished" to a shared checklist with an owner beside each.

### Session Replay (Mobile UX Tools)
**Meaning:** Tools recording UI interactions (with masking) for debugging and funnel analysis. Session replay raises privacy review requirements.
**Usage:** "Session replay is banned until field-level masking passes privacy review."
**Related:** Analytics, Privacy, Masking, UX Research
**Plain:** A tool that records what people tap and see in an app, hiding sensitive fields, so developers can replay it later to find bugs. Because it captures so much, it needs a privacy review.
**Simple:** A developer watches a replay of someone's taps through a recipe app, with the password box blurred out, and spots where they got stuck.

### Crash Reporting SDK (Mobile)
**Meaning:** Libraries (Crashlytics, Sentry) capturing crashes, breadcrumbs, and device state. Crash SDKs feed the release-quality loop.
**Usage:** "Crashlytics grouped the new ANR under one issue overnight."
**Related:** Symbolication, dSYM, ANR, Issue Tracking
**Plain:** A code package added to an app that captures each crash along with recent actions and details about the device. Developers use these reports to judge and improve each release.
**Simple:** A game freezes on someone's phone. Minutes later the makers get a report showing the phone model and what was happening right before.

### Breadcrumbs (Crash Reports)
**Meaning:** Timestamped trail of user actions and logs attached to crashes. Breadcrumbs reconstruct the path to failure.
**Usage:** "The breadcrumbs show the user tapped checkout twice before the crash."
**Related:** Crash Reporting SDK, Breadcrumb Trail, Symbolication, ANR
**Plain:** A time-stamped trail of recent user actions and log messages attached to a crash report. It lets developers retrace the steps that led to the failure.
**Simple:** The crash report reads: opened cart, tapped Pay, tapped Pay again, then crash. The double tap is the clue.

### Firebase Cloud Messaging (FCM)
**Meaning:** Google's cross-platform service for sending push notifications and data messages from a server to Android, iOS and web apps. Each app instance gets a registration token; on iOS, delivery goes through APNs.
**Usage:** "The FCM token rotated after reinstall, so the backend was still sending to the old one."
**Related:** Push Notification (APNs), Android notification, Firebase, Silent Push (Background Remote Notification)
**Plain:** FCM (Firebase Cloud Messaging) is a Google service that lets an app's server send alerts and messages to phones and browsers.
**Simple:** A postal service that delivers a company's notices straight to each customer's letterbox.

### Firebase
**Meaning:** Google's app development platform offering managed backend services such as authentication, Firestore and Realtime Database, cloud functions, hosting, analytics, crash reporting and push messaging, with SDKs for mobile and web.
**Usage:** "For the prototype, use Firebase Auth and Firestore so we don't have to run a backend."
**Related:** Firebase Cloud Messaging (FCM), Backend-as-a-Service, crash reporter, serverless
**Plain:** A set of ready-made online services from Google that apps can plug into for sign-in, storing data and sending messages, without running their own servers.
**Simple:** Renting a fully equipped office instead of building one from scratch.

### native app (native mobile app)
**Meaning:** An app built with a platform's own SDKs and languages, such as Swift with UIKit or SwiftUI on iOS and Kotlin with Android SDK or Compose on Android. It gets full API access and platform look and performance, at the cost of separate codebases.
**Usage:** "The camera features push us toward a native app; the cross-platform plugin can't do RAW capture."
**Related:** cross-platform framework, Swift, Kotlin, WebView
**Plain:** An app built specifically for one type of phone, using that phone maker's own tools, so it fits and runs best there.
**Simple:** A suit tailored to one person versus an off-the-rack one meant to fit everyone.

### StatefulWidget and StatelessWidget (Flutter)
**Meaning:** Flutter's two basic widget kinds: a StatelessWidget's output depends only on its configuration, while a StatefulWidget has a separate State object that holds mutable data and triggers a rebuild when setState is called.
**Usage:** "Make the counter a StatefulWidget; the header can stay a StatelessWidget."
**Related:** Flutter, BuildContext (Flutter), composable function, Recomposition (Compose)
**Plain:** In Flutter apps, some screen pieces never change once drawn, while others remember information and redraw when it changes.
**Simple:** A printed sign versus a scoreboard that updates every time someone scores.

### background sync (mobile)
**Meaning:** Synchronizing data between a mobile app and its server while the app is not in the foreground, using OS schedulers such as WorkManager, BackgroundTasks or push-triggered fetches that respect battery and network constraints.
**Usage:** "Schedule background sync with WorkManager on unmetered networks so the offline cache is fresh when the app opens."
**Related:** WorkManager, push notifications (remote notifications), offline-first, Doze
**Plain:** A phone app quietly updates its data with the server while you are not using it, so things are up to date when you open it.
**Simple:** Like the newspaper delivered overnight, so it's waiting on your doorstep when you wake up.

### Firebase Crashlytics
**Meaning:** A crash reporting service in Firebase that collects crashes and non-fatal errors from mobile apps, groups them by root cause, symbolicates stack traces and reports crash-free user rates per release.
**Usage:** "Crashlytics shows the new release dropped to 98 percent crash-free users; it's the null in the checkout fragment."
**Related:** Crash Reporting SDK (Mobile), Firebase, Crash-Free Rate / ANR Rate (Vitals), symbolication
**Plain:** A service that automatically collects reports whenever a phone app crashes, groups similar crashes, and shows developers where in the code it broke.
**Simple:** Like a black box flight recorder that reports every crash to the airline with the exact moment things went wrong.

### foldables and large screens (adaptive layout for foldables and tablets)
**Meaning:** Designing apps to adapt to foldable phones, tablets and resizable windows by reacting to window size classes, hinge posture and fold state instead of assuming one fixed phone screen.
**Usage:** "When the device unfolds, switch to a two-pane list-detail layout instead of stretching the phone UI."
**Related:** Size Classes, Configuration Change, Screen orientation, Device Category / Form Factor
**Plain:** Making an app look right on phones that fold open, on tablets and in resizable windows. The layout changes to use the extra space well.
**Simple:** A newspaper folded shows one column; opened flat, it shows two columns side by side instead of one giant stretched column.

### gesture recognizer (gesture detector, gesture detection)
**Meaning:** A component that interprets raw touch events into higher-level gestures such as tap, double tap, long press, swipe, pan, pinch and rotate, and resolves conflicts when several gestures compete for the same touches.
**Usage:** "The swipe-to-delete fights the scroll view, so require the pan gesture recognizer to fail first."
**Related:** UIKit, Jetpack Compose, Pull to refresh, Target-action
**Plain:** Code that watches finger movements on a touchscreen and decides what the person meant: a tap, a swipe, a pinch to zoom or a long press.
**Simple:** Like a friend reading your hand signals: a wave means hello, a thumbs-up means yes, even though both are just hand movements.

### image caching (mobile image cache)
**Meaning:** Storing downloaded or decoded images in an in-memory cache and an on-disk cache so lists can show them again without re-downloading or re-decoding, usually with size limits, eviction and request deduplication handled by an image-loading library.
**Usage:** "Scrolling back up refetches every avatar; the image loader isn't hitting its disk cache."
**Related:** Cache Eviction, LRU Cache, Cell reuse, Memory Footprint (Mobile)
**Plain:** Keeping copies of pictures the app already downloaded, in memory and on the phone's storage, so they appear instantly next time without using the internet again.
**Simple:** Keeping photos you look at often on your desk instead of fetching them from the attic every time.

### local notification (scheduled notification)
**Meaning:** A notification the app schedules on the device itself, triggered by a time, calendar date or location, without any server or push service involved.
**Usage:** "Use a local notification for the workout reminder; it doesn't need the backend at all."
**Related:** Push Notification (APNs), Android notification, UNUserNotificationCenter, Notification Channel
**Plain:** A reminder an app sets up on the phone itself to pop up later, at a time or place, without needing any message from the internet.
**Simple:** Setting an alarm on your own clock instead of asking someone to phone you at seven.

### navigation drawer (side drawer, hamburger menu)
**Meaning:** A panel that slides in from the screen edge, usually opened by a hamburger icon or an edge swipe, listing the app's top-level destinations; it saves space but hides navigation, so many apps prefer bottom navigation.
**Usage:** "Move settings and help into the navigation drawer and keep the bottom bar for the four main tabs."
**Related:** Tab Bar Controller, Material Design (Material 3, Material You), Navigation (React Navigation), gesture recognizer
**Plain:** A menu that slides out from the side of the screen when you tap the three-line icon, listing the main sections of the app.
**Simple:** Like a kitchen drawer: the utensils are hidden until you pull it open, which keeps the counter tidy but easy to forget.

### NFC (Near Field Communication)
**Meaning:** A short-range radio standard working within a few centimetres, used by phones to read and write tags, exchange small data and make contactless payments through card emulation, exposed via platform APIs like Core NFC and Android's NFC stack.
**Usage:** "Tapping the poster's NFC tag opens the app link straight to the event page."
**Related:** Bluetooth / BLE, RF (Radio Frequency), Deep Link, Secure Enclave
**Plain:** NFC (Near Field Communication) is a radio that works only when two things almost touch. Phones use it to pay at a till or read small tags.
**Simple:** Tapping your phone on the card reader to pay for coffee, which only works when they nearly touch.

### permission priming (pre-permission prompt, soft ask)
**Meaning:** Showing an app's own explanation screen before triggering the one-time system permission dialog, so users understand the benefit and the app can defer the real prompt until the user is likely to accept.
**Usage:** "Add a priming screen before the camera prompt; a denied system dialog is hard to undo."
**Related:** Permission Prompt (System Authorization Dialog), Runtime Permission, Usage Description (Privacy - Camera Usage Description), App Tracking Transparency (ATT)
**Plain:** Before the phone's official "Allow access?" box appears, the app first explains in its own words why it needs the access, so people can decide calmly.
**Simple:** A waiter explaining why they need your coat before asking for it, rather than just reaching for it.

### pubspec.yaml (Dart package manifest)
**Meaning:** The manifest file of a Dart or Flutter project declaring its name, version, SDK constraints, dependencies, dev dependencies and assets such as images and fonts; pub get resolves it into pubspec.lock.
**Usage:** "Bump the http package in pubspec.yaml, run flutter pub get, and commit the updated lock file."
**Related:** Flutter, Dart, Pub.dev, lockfile
**Plain:** A settings file in a Flutter or Dart app that lists the project's name, version, the add-on libraries it needs and the pictures and fonts it ships.
**Simple:** A recipe card's ingredient list at the top that says exactly which items and amounts to buy before cooking.

### pull to refresh (swipe to refresh)
**Meaning:** A gesture where the user drags a scrollable list down past its top to trigger a reload, shown with a spinner until the new data arrives.
**Usage:** "Pull to refresh should bypass the cache, otherwise it just redraws the same stale feed."
**Related:** gesture recognizer, Offline-First (Mobile Architecture), SWR, TanStack Query (React Query)
**Plain:** Dragging a list down from the top and letting go to make the app check for new content, while a little spinner shows it is working.
**Simple:** Like shaking a mailbox to check for new letters: you tug, wait a moment while it looks, then see anything new.

### screen orientation (portrait and landscape, rotation handling)
**Meaning:** Whether the device displays content upright (portrait) or sideways (landscape); apps can lock orientation or handle rotation by relayouting and preserving state, which on Android triggers a configuration change by default.
**Usage:** "Rotating the phone resets the form because the activity is recreated; keep the input in a ViewModel."
**Related:** Configuration Change, Size Classes, foldables and large screens, SavedState (Saved Instance State)
**Plain:** Whether the phone is held upright or on its side. Apps either rearrange themselves when it turns or stay fixed one way.
**Simple:** Turning a photo frame sideways: the picture should rotate to fit, not get squashed or lose what was in it.

### setState (Flutter)
**Meaning:** A method on a State object that runs a callback updating local fields and marks the widget dirty, so Flutter rebuilds it on the next frame; suited to local UI state, not app-wide state.
**Usage:** "You changed the counter but never called setState, so the widget didn't rebuild."
**Related:** StatefulWidget and StatelessWidget (Flutter), State Management (Cross-Platform), Provider (Flutter), BuildContext (Flutter)
**Plain:** In Flutter apps, the instruction that says "this piece of the screen's data changed, please redraw it". Without it, the screen keeps showing old values.
**Simple:** Updating the score on a scoreboard and then flipping the switch so the display actually shows the new number.

### soft keyboard handling (on-screen keyboard, IME insets)
**Meaning:** Managing the on-screen keyboard (input method) on mobile: resizing or scrolling layouts so focused fields stay visible, choosing keyboard types and return actions, and dismissing it, typically via window insets or keyboard-avoiding views.
**Usage:** "The submit button is hidden behind the soft keyboard; apply the IME insets to the bottom padding."
**Related:** Safe Area, Configuration Change, Jetpack Compose, Accessibility (Cross-Platform)
**Plain:** Making sure the typing keyboard that pops up on a phone screen doesn't cover the box you are typing in, and shows the right keys.
**Simple:** When a tablecloth gets laid over half the table, you slide your plate up so you can still see your food.

### state hoisting
**Meaning:** Moving a component's state up to its caller, which passes the value and change callbacks back down, so the child becomes stateless, reusable and testable while one owner remains the single source of truth.
**Usage:** "Hoist the selected tab into the screen so both the header and the pager read the same state."
**Related:** Jetpack Compose, composable function (@Composable), single source of truth, StatefulWidget and StatelessWidget (Flutter)
**Plain:** Instead of each screen part remembering its own information, a parent keeps it and hands it down, so everything shows the same values.
**Simple:** A thermostat on the wall decides the temperature, and each radiator just follows it instead of choosing its own.

### app shortcuts (quick actions, home screen quick actions)
**Meaning:** Menu items shown when the user long-presses an app icon that jump straight to a specific feature, defined statically in the app's configuration or added dynamically at runtime on iOS and Android.
**Usage:** "Add a 'New note' quick action so people can skip the home screen entirely."
**Related:** Deep Link, App Intents / Siri Shortcuts, Intent, Info.plist
**Plain:** Extra options that pop up when you press and hold an app's icon, letting you jump straight to one task, like writing a new message.
**Simple:** A speed-dial button on a phone: one press calls a chosen person without going through the contacts list.

### Cupertino widgets and Material widgets (Flutter)
**Meaning:** Flutter's two built-in widget libraries: Material implements Google's Material Design components, and Cupertino mimics Apple's iOS look; apps choose one or adapt per platform.
**Usage:** "Use the adaptive switch so Android gets the Material toggle and iOS gets the Cupertino one."
**Related:** Widgets (Flutter), Material Design (Material 3, Material You), Human Interface Guidelines (HIG), Flutter
**Plain:** Two ready-made sets of buttons and screens in Flutter: one looks like Android apps, the other looks like iPhone apps.
**Simple:** A clothing shop selling the same shirt in two styles, so each customer gets the look they're used to.

### display cutout (notch, punch-hole camera)
**Meaning:** An area of the screen that cannot show content because of camera or sensor hardware; apps read cutout or safe-area insets to keep important content and touch targets clear of it.
**Usage:** "The toolbar title slides under the notch in landscape; respect the display cutout insets."
**Related:** Safe Area, screen orientation, soft keyboard handling, foldables and large screens
**Plain:** The part of a phone screen taken up by the front camera, like a notch or a small hole. Apps must avoid putting text or buttons there.
**Simple:** Hanging a poster around a light switch: you leave that spot clear so nothing important is hidden behind it.

### Ionic (Ionic Framework)
**Meaning:** An open-source UI toolkit for building mobile and desktop apps with web technologies (HTML, CSS, JavaScript) and Angular, React or Vue, packaged as native apps through Capacitor or Cordova inside a WebView.
**Usage:** "The Ionic app reuses our web components; Capacitor handles the camera plugin."
**Related:** Capacitor, Hybrid App, Cordova (PhoneGap), WebView
**Plain:** A toolkit for building phone apps out of website code. The app is really a web page wrapped inside a phone app shell.
**Simple:** Putting a website inside a picture frame shaped like an app, so it sits on your phone's home screen like any other app.

### MBaaS (mobile backend as a service)
**Meaning:** A hosted backend platform giving mobile apps ready-made authentication, databases, file storage, push notifications and serverless functions through SDKs, so teams avoid building and running their own servers.
**Usage:** "For the prototype we'll use an MBaaS for auth and sync instead of standing up our own API."
**Related:** Firebase, Backend as a Service (BaaS), Firebase Cloud Messaging (FCM), Serverless
**Plain:** MBaaS (mobile backend as a service) is a rented online service that handles logins, saved data and alerts for a phone app, so the team doesn't run its own servers.
**Simple:** Renting a fully equipped kitchen instead of building your own restaurant kitchen before you can sell food.

### NativeScript
**Meaning:** An open-source framework for building iOS and Android apps in JavaScript or TypeScript, optionally with Angular or Vue, that renders real native UI components and gives direct access to native platform APIs from JavaScript.
**Usage:** "With NativeScript we can call the iOS API directly from TypeScript without writing a plugin."
**Related:** React Native, Cross-Platform Development, Native Bridge (React Native Bridge), Capacitor
**Plain:** A tool for writing phone apps in JavaScript that still shows the phone's own real buttons and screens, not a web page.
**Simple:** Writing a letter in English that a translator turns into each country's own language, so locals read it natively.

### Realm (mobile object database)
**Meaning:** An embedded object database for mobile apps in which stored data appears as live objects that update automatically. MongoDB ended Atlas Device Sync and its support for the Realm SDKs in September 2025, so the local database lives on only as open source.
**Usage:** "Realm still works offline, but sync is gone, so choose another database for the rewrite."
**Related:** Core Data, SQLite, Room, Offline-First (Mobile Architecture)
**Plain:** A database inside a phone app that keeps information as live objects. The company behind it has stopped supporting it, so new apps usually choose another one.
**Simple:** A clever notebook that updates itself, but the factory no longer makes refills.

### device sensors (SensorManager, Core Motion)
**Meaning:** Hardware such as the accelerometer, gyroscope, magnetometer, barometer and step counter, read through platform APIs like Android's SensorManager and Apple's Core Motion, often fused into orientation or activity data.
**Usage:** "Lower the sensor sampling rate when the screen is off; the gyroscope drains the battery."
**Related:** Core Location, Battery Impact (Mobile Perf), screen orientation, HealthKit
**Plain:** The tiny measuring parts inside a phone that notice movement, tilting, direction and air pressure. Apps read them to count steps or tilt a game.
**Simple:** A spirit level in your pocket: the phone feels which way it's tilted, just like the bubble shows a level.

### Expo Go
**Meaning:** A ready-made app for opening Expo projects by scanning a code, without building native code first. It contains a fixed set of native modules and, on iPhone, supports only one Expo SDK version at a time, so many projects need a development build.
**Usage:** "That library has native code, so it won't load in Expo Go."
**Related:** Expo, development build, Fast Refresh, EAS Build
**Plain:** A viewer app that lets developers try their project on a phone straight away, within certain limits.
**Simple:** A demo kitchen where you can test any recipe, as long as it uses the ingredients already there.

### development build (Expo dev client)
**Meaning:** A debug version of your own app that includes the Expo developer tools and all of the project's native modules. It works like Expo Go but matches the real app much more closely.
**Usage:** "Make a new development build after adding the camera module, because a reload won't be enough."
**Related:** Expo Go, EAS Build, Continuous Native Generation, Autolinking
**Plain:** A test version of your app with developer tools inside, used while building it.
**Simple:** A driving-school car: your future car, plus an extra set of pedals for the instructor.

### Continuous Native Generation (CNG, expo prebuild)
**Meaning:** An Expo approach where the iOS and Android folders are generated from the app config and plugins whenever needed, not edited by hand. Upgrades get simpler, but manual native edits are lost on a clean regenerate.
**Usage:** "We use Continuous Native Generation, so put that change in a config plugin, not in the iOS folder."
**Related:** config plugin, Expo, Bare Workflow, development build
**Plain:** The phone-specific project files are created automatically from settings, so nobody maintains them by hand.
**Simple:** Reprinting a document from its template instead of correcting each printed copy in pen.

### config plugin (Expo config plugin)
**Meaning:** A JavaScript function that changes the generated native projects during prebuild, for example adding a permission or an entitlement. Libraries ship them so users never open native project files.
**Usage:** "Write a small config plugin to add the background mode to Info.plist."
**Related:** Continuous Native Generation, Expo, Info.plist, AndroidManifest.xml
**Plain:** A small script that adds the right phone-specific settings whenever the project files are generated.
**Simple:** A standing note to the baker that every cake leaving the oven gets a candle.

### Expo Router
**Meaning:** A file-based router for React Native and web built on React Navigation. Each file in the app directory becomes a screen with its own URL, so deep links work without a separate mapping.
**Usage:** "Add a file under the app folder and Expo Router gives you the screen and its deep link."
**Related:** Navigation, Expo, Deep Linking, GoRouter
**Plain:** Turns files in a folder into app screens, each with its own address.
**Simple:** A street where building a house automatically gives it a house number.

### FlatList (SectionList)
**Meaning:** React Native's built-in list component that renders only the rows near the visible area. It needs stable keys, and long or complex lists can still show blank space during fast scrolling.
**Usage:** "Don't map over a thousand items in a ScrollView, use a FlatList."
**Related:** FlashList, RecyclerView, lazy list, React Native
**Plain:** Shows a long scrolling list by drawing only the rows near what you can see.
**Simple:** A theatre that builds only the scenery in front of the audience.

### FlashList
**Meaning:** An open-source React Native list component that recycles row views instead of creating new ones, as a mostly drop-in replacement for FlatList. Rows that keep local state need care, because their views are reused.
**Usage:** "Scrolling got much smoother after we switched the feed to FlashList."
**Related:** FlatList, cell reuse, RecyclerView, JS Thread / UI Thread
**Plain:** A faster scrolling list for phone apps that reuses rows as they leave the screen.
**Simple:** A sushi belt that refills the same plates instead of buying new ones each lap.

### Reanimated (React Native Reanimated)
**Meaning:** A React Native library that runs animations and gesture logic in worklets on the UI thread. Movement stays smooth even while the JavaScript thread is busy.
**Usage:** "Move the drag logic into Reanimated so it doesn't stutter while the data loads."
**Related:** Worklet, JS Thread / UI Thread, gesture recognizer, Lottie
**Plain:** A tool that keeps app animations smooth even while the app is busy with other work.
**Simple:** A drummer who keeps the beat while the singer deals with a broken microphone.

### AsyncStorage
**Meaning:** A simple asynchronous key-value store for React Native, now a community package. It is not encrypted, so tokens and other secrets belong in the platform keychain or keystore instead.
**Usage:** "Don't keep the refresh token in AsyncStorage, because it's stored in plain text."
**Related:** MMKV, UserDefaults, SharedPreferences, insecure data storage
**Plain:** A simple way for an app to remember small things on the phone. It is not a safe place for secrets.
**Simple:** Sticky notes on the fridge: handy for reminders, wrong for your bank PIN.

### MMKV
**Meaning:** A fast key-value storage library based on memory-mapped files, created for WeChat. In React Native it offers synchronous reads and is often used in place of AsyncStorage.
**Usage:** "Read the theme from MMKV so there's no flash before the first render."
**Related:** AsyncStorage, DataStore, memory-mapped file, SharedPreferences
**Plain:** A very quick way for apps to store and read small pieces of information on the phone.
**Simple:** A notepad open on your desk rather than a folder in the archive.

### NativeWind
**Meaning:** A library that brings Tailwind CSS utility classes to React Native by turning class names into native styles. Teams use it to share styling habits between web and mobile.
**Usage:** "With NativeWind the web team can style mobile screens using the classes they already know."
**Related:** Tailwind CSS, React Native, Flexbox, Expo
**Plain:** Lets developers style phone apps using the same short codes they use for websites.
**Simple:** Cooking abroad with your home recipes because the shop labels everything in your language.

### Lynx (ReactLynx)
**Meaning:** An open-source cross-platform UI framework from ByteDance that renders native interfaces from web-style markup and CSS. It splits work between a main thread for UI and a background thread for app logic.
**Usage:** "We tried Lynx for one screen because its first frame doesn't wait for the app logic."
**Related:** React Native, JS Thread / UI Thread, Fabric, Flutter
**Plain:** A toolkit from the company behind TikTok for building phone apps with web-style code.
**Simple:** A waiter brings bread at once while the kitchen is still cooking the meal.

### Skip (Swift to Android)
**Meaning:** A toolchain for building Android apps from a Swift and SwiftUI codebase, by compiling Swift natively or translating it to Kotlin. SwiftUI screens become Jetpack Compose on Android.
**Usage:** "Skip let us ship Android from our SwiftUI code, but the custom views needed Compose versions."
**Related:** Swift SDK for Android, SwiftUI, Jetpack Compose, Kotlin Multiplatform
**Plain:** A tool for making an Android app out of code written for iPhone.
**Simple:** An interpreter who gives your speech in another language, using that audience's own expressions.

### Swift SDK for Android
**Meaning:** The official toolchain, first released with Swift 6.3, for cross-compiling Swift code to run natively on Android. It is often used for shared logic, which Kotlin or Java reaches through generated bindings.
**Usage:** "Compile the sync engine with the Swift SDK for Android and keep the UI in Compose."
**Related:** Swift, NDK, JNI, Skip
**Plain:** Lets code written in Apple's Swift language run inside Android apps.
**Simple:** The same engine fitted into two different makes of car.

### klib (Kotlin library artifact)
**Meaning:** The file format Kotlin uses to package compiled multiplatform libraries for native and web targets, holding intermediate code and metadata rather than machine code. A library must publish one for each target you use.
**Usage:** "The build fails because that library has no klib for the iOS simulator target."
**Related:** Kotlin/Native, Kotlin Multiplatform, CInterop, Source Sets
**Plain:** A packaged building block for Kotlin apps that run on several kinds of devices.
**Simple:** Flat-pack furniture: finished parts that still get assembled at each destination.

### FutureBuilder and StreamBuilder (Flutter)
**Meaning:** Flutter widgets that rebuild from the latest state of a one-off async result or an ongoing stream. Creating the future inside build is a classic mistake that restarts the work on every rebuild.
**Usage:** "Create the future in initState, because this FutureBuilder refetches on every rebuild."
**Related:** setState, StatefulWidget and StatelessWidget, Riverpod, BuildContext
**Plain:** Parts of a Flutter screen that update themselves when awaited data arrives.
**Simple:** An airport board shows waiting, then boarding, as news about the flight comes in.

### AnimationController (Flutter)
**Meaning:** A Flutter object that drives an animation by producing values over a set duration on each screen frame. It needs a ticker provider and must be disposed, or it leaks.
**Usage:** "Dispose the AnimationController, or it keeps ticking after the page closes."
**Related:** StatefulWidget and StatelessWidget, RepaintBoundary, Lottie, Frame Budget
**Plain:** The part of a Flutter app that starts, stops and times an animation.
**Simple:** A conductor sets the tempo and must also signal the orchestra to stop.

### slivers (CustomScrollView, Flutter)
**Meaning:** Scrollable building blocks in Flutter that lay out only the part near the viewport. Combining them in a CustomScrollView allows collapsing headers, grids and lists in one scroll area.
**Usage:** "Use slivers so the header collapses and the grid stays lazy in the same scroll view."
**Related:** lazy list, CoordinatorLayout, Widgets, RepaintBoundary
**Plain:** Pieces of a scrolling Flutter page that are only built as you get near them.
**Simple:** A long scarf made of different patterns, knitted just ahead of where you are looking.

### build_runner (Dart code generation, Freezed)
**Meaning:** The Dart tool that runs code generators, such as those for JSON parsing or Freezed data classes, and writes extra Dart files. Outdated output is a common cause of puzzling compile errors.
**Usage:** "Rerun build_runner, because the generated model is missing the new field."
**Related:** Dart, KSP / KAPT, source generator, pubspec.yaml
**Plain:** A helper that writes repetitive code automatically from short descriptions.
**Simple:** A rubber stamp that prints the return address so you don't write it on every envelope.

### Lottie
**Meaning:** A JSON-based animation format and set of players for showing vector animations, typically exported from After Effects, in mobile and web apps. Files are usually small and scale cleanly, though not every effect is supported.
**Usage:** "Export the success tick as Lottie instead of a GIF, so it stays sharp on every screen."
**Related:** Rive, Reanimated, Skia, AnimationController
**Plain:** A small file format for smooth animations in apps that stay sharp at any size.
**Simple:** Sending sheet music instead of a recording: tiny, and performed fresh each time.

### Rive
**Meaning:** A design tool and runtime for interactive vector animations driven by state machines. App code changes inputs, and the animation blends between states by itself.
**Usage:** "The Rive character reacts to the password field through a single input."
**Related:** Lottie, animation state machine, AnimationController, Skia
**Plain:** A tool for animations that respond to what the user does, rather than just playing from start to end.
**Simple:** A puppet that reacts when you pull its strings, not a film of a puppet.

### Trusted Web Activity (TWA)
**Meaning:** A way to show your own web app full screen inside an Android app through the user's browser, so it can be listed in Google Play. Digital Asset Links must prove you own both the site and the app.
**Usage:** "We put the PWA in the Play Store as a Trusted Web Activity."
**Related:** Custom Tabs, Digital Asset Links, progressive web app, WebView
**Plain:** A way to put a website into the Play Store as an app, once you have proved that the site is yours.
**Simple:** A food truck gets a stall in the mall after showing it owns the brand.

### Appium
**Meaning:** An open-source automation server for testing mobile and desktop apps through the WebDriver protocol. Separate drivers use each platform's own tools underneath, so one test language covers several systems.
**Usage:** "Our Appium suite runs the same login test on Android and iOS."
**Related:** XCUITest, UI Automator, Maestro, Detox
**Plain:** A tool that operates apps the way a person would, to check that they work.
**Simple:** A universal remote that presses the right buttons on TVs of different brands.
