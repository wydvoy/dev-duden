# Cross-Platform

### Cross-Platform Development
**Meaning:** Building one codebase that runs on Android and iOS (and sometimes web/desktop) sharing UI or logic. Strategies range from full UI sharing to shared business logic only.
**Usage:** "Cross-platform saves the team, but the camera flow stays native."
**Related:** React Native, Flutter, KMP, Native Bridge

### React Native
**Meaning:** Meta's framework rendering native UI from JavaScript/TypeScript using real platform components. React Native uses the bridge or, in the New Architecture, JSI/Fabric.
**Usage:** "The list is React Native; gestures use the native stack underneath."
**Related:** Bridge, Fabric, TurboModules, Hermes, Expo

### Flutter
**Meaning:** Google's UI toolkit drawing its own pixels via Skia/Impeller from Dart code, compiled ahead of time. Flutter ships identical UI on every platform.
**Usage:** "Flutter compiles Dart to native ARM: no JS bridge overhead."
**Related:** Dart, Skia, Impeller, Platform Channel

### Dart
**Meaning:** The programming language of Flutter, designed for UI with sound typing and ahead-of-time compilation. Dart compiles to native code for mobile release builds.
**Usage:** "Profile the Dart isolate; the JSON parse blocks the frame."
**Related:** Flutter, AOT, Isolate, JIT (Dev)

### Kotlin Multiplatform (KMP)
**Meaning:** JetBrains technology sharing Kotlin logic across Android, iOS, desktop, and web while keeping native UIs. KMP shares data and business logic, not screens.
**Usage:** "Share the domain layer in KMP; each platform keeps its native UI."
**Related:** Kotlin/Native, Shared Module, expect/actual, Compose Multiplatform

### Compose Multiplatform
**Meaning:** JetBrains' port of Jetpack Compose declaring shared UI for desktop, web, and iOS. Compose Multiplatform extends KMP into shared screens.
**Usage:** "Compose Multiplatform lets one design system serve mobile and desktop."
**Related:** KMP, Jetpack Compose, Declarative UI, Shared UI

### Kotlin/Native
**Meaning:** The Kotlin compiler producing native binaries for iOS and other platforms without a JVM. Kotlin/Native underpins KMP iOS targets.
**Usage:** "Kotlin/Native compiles the shared module into an iOS framework."
**Related:** KMP, Native Interop, Framework Export, CInterop

### expect / actual
**Meaning:** KMP declarations where common code expects a platform implementation supplied by actual declarations per target. expect/actual abstracts platform differences.
**Usage:** "Declare the store expect; Android and iOS actuals wrap their keychains."
**Related:** KMP, Platform Abstraction, Source Sets, Multiplatform Hierarchy

### Source Sets (KMP)
**Meaning:** KMP folders by target grouping (commonMain, androidMain, iosMain) with intermediate shared sets. Source sets organize platform-specific code hierarchically.
**Usage:** "Put the SQLDelight driver in iosMain; common code stays clean."
**Related:** expect/actual, Hierarchy Templates, Gradle KMP Plugin

### Shared Module
**Meaning:** The KMP library containing shared models, repositories, and business logic consumed by each native app. Shared modules maximize logic reuse with native UX.
**Usage:** "The shared module owns checkout logic for both platforms."
**Related:** KMP, Repository Pattern, Domain Layer, Framework Export

### Native Bridge (React Native Bridge)
**Meaning:** The asynchronous message queue passing calls between JavaScript and native modules in classic React Native. Bridge serialization is a known performance bottleneck.
**Usage:** "The bridge queues every keystroke event: that's the input lag."
**Related:** React Native, JSI, TurboModules, Serialization

### JSI (JavaScript Interface)
**Meaning:** React Native New Architecture's direct C++ interface letting JS call native synchronously without the bridge queue. JSI enables Fabric and TurboModules.
**Usage:** "JSI host calls run synchronously; the bridge lag disappears."
**Related:** Fabric, TurboModules, New Architecture, C++ Host Objects

### Fabric (New Architecture Renderer)
**Meaning:** React Native's new renderer syncing React trees to native views via C++ and JSI. Fabric replaces the old shadow-thread UI manager.
**Usage:** "Fabric's concurrent rendering fixes the dropped frames on lists."
**Related:** JSI, TurboModules, Renderer, Reconciliation

### TurboModules
**Meaning:** React Native New Architecture native modules with codegen'd typed interfaces loaded lazily. TurboModules replace legacy bridge modules.
**Usage:** "Migrate the camera module to a TurboModule for typed JSI calls."
**Related:** JSI, Codegen, Native Modules, Lazy Loading

### Codegen (React Native / Spec)
**Meaning:** Build-time generation of typed native interfaces from JavaScript/TypeScript specs. Codegen ensures bridge safety and New Architecture compatibility.
**Usage:** "Add the TurboModule spec and let codegen emit the C++ and ObjC."
**Related:** TurboModules, Fabric, Type Safety, Build Step

### Expo
**Meaning:** The platform and hosted services around React Native: managed workflow, EAS Build/Submit, OTA updates, and config plugins. Expo trades native control for speed.
**Usage:** "Ship over-the-air updates with EAS Update instead of store cycles."
**Related:** Bare Workflow, EAS, OTA Updates, Config Plugins

### Bare Workflow (React Native)
**Meaning:** The un-managed React Native setup where developers own android/ios native projects directly. Bare workflow exposes full native customization.
**Usage:** "Eject to bare workflow so we can add the custom native module."
**Related:** Expo, Prebuild, Native Projects, Autolinking

### Autolinking
**Meaning:** Automatic discovery and linking of native dependencies for React Native and similar frameworks. Autolinking removes manual gradle/pod edits.
**Usage:** "Autolinking picked up the new module; just pod install and rebuild."
**Related:** Bare Workflow, Gradle, CocoaPods, Native Dependencies

### Platform Channel (Flutter)
**Meaning:** Flutter's named message channel between Dart and host native code using binary encoding (StandardMessageCodec). Platform channels carry method calls and events.
**Usage:** "Call the battery API over a platform channel from Dart."
**Related:** MethodChannel, EventChannel, StandardMessageCodec, Pigeon

### MethodChannel (Flutter)
**Meaning:** The Flutter platform channel for request-response method invocation between Dart and native. MethodChannels map Dart futures to native callbacks.
**Usage:** "Invoke 'getBattery' on the MethodChannel and await the reply."
**Related:** Platform Channel, EventChannel, Pigeon, Host API

### EventChannel (Flutter)
**Meaning:** The stream variant of Flutter platform channels emitting continuous events from native. EventChannels carry sensor streams into Dart Stream controllers.
**Usage:** "Listen to the location EventChannel for continuous updates."
**Related:** Platform Channel, Stream, Sink, MethodChannel

### Pigeon
**Meaning:** Google's code generator producing type-safe platform channel interfaces for Flutter. Pigeon generates Dart, Kotlin/Swift, and C++ glue from one schema.
**Usage:** "Define the API in Pigeon; regenerate both native sides safely."
**Related:** Platform Channel, Codegen, Type Safety, MethodChannel

### Engine (Flutter Engine)
**Meaning:** The C++ runtime hosting Dart, Skia/Impeller rendering, and platform embedding. The Flutter Engine is embedded per platform into each app.
**Usage:** "The engine powers warm-up; isolate startup inside onFirstFrame."
**Related:** Impeller, Skia, Embedding, Dart VM

### Embedding (Flutter / Host Embedding)
**Meaning:** Host-app integration code connecting the Flutter engine to Android/iOS lifecycles and plugins. Embeddings handle activity and view-controller hosting.
**Usage:** "Add-to-app embedding hosts a Flutter module inside the native shell."
**Related:** Flutter Engine, Add-to-App, Host App, Lifecycle

### Add-to-App
**Meaning:** Embedding a Flutter module (or React Native surface) inside an existing native app incrementally. Add-to-app enables phased cross-platform migration.
**Usage:** "Use add-to-app to ship the new Flutter screen inside the legacy app."
**Related:** Embedding, Hybrid App, Migration Strategy, Module

### Hybrid App
**Meaning:** An app mixing web/native/cross-platform surfaces, e.g. WebView shells or native screens hosting Flutter modules. Hybrid apps balance reuse with native reach.
**Usage:** "The hybrid app keeps checkout native and content in WebViews."
**Related:** WebView, Add-to-App, Progressive Migration, Native Shell

### Capacitor
**Meaning:** Ionic's hybrid framework wrapping web apps in native shells with plugin APIs to device features. Capacitor ships web code with native bridge access.
**Usage:** "Capacitor plugins expose the camera to the Angular web app."
**Related:** Cordova, WebView, Native Bridge, Ionic

### Cordova (PhoneGap)
**Meaning:** The legacy hybrid framework packaging web apps in WebViews with a plugin bridge. Cordova was largely superseded by Capacitor and cross-platform UI toolkits.
**Usage:** "Cordova plugins still run, but new work goes to Capacitor."
**Related:** Capacitor, Hybrid App, WebView, Plugin Bridge

### Xamarin / .NET MAUI
**Meaning:** Microsoft's cross-platform stack (.NET MAUI) building native UIs from C# and XAML. MAUI compiles to platform binaries with native controls.
**Usage:** "MAUI handlers map the button to a native control per platform."
**Related:** .NET, Blazor Hybrid, Native Controls, XAML

### Blazor Hybrid
**Meaning:** .NET MAUI hosting Blazor web UI inside native shells with .NET APIs. Blazor Hybrid reuses web components in mobile apps.
**Usage:** "Blazor Hybrid reuses the admin web UI inside the tablet app."
**Related:** MAUI, WebView, Hybrid App, .NET

### Unity (Mobile Games / XR)
**Meaning:** The game engine widely used for mobile games, rendering via Vulkan/OpenGL/Metal with C# scripting. Unity mobile builds ship IL2CPP-compiled native code.
**Usage:** "Unity IL2CPP strips unused code so the APK stays under budget."
**Related:** IL2CPP, Mono, Metal, Unreal

### Unreal Engine (Mobile)
**Meaning:** Epic's engine running high-end mobile games on Vulkan/Metal with Blueprint/C++. Unreal mobile targets are C++ binaries with cooked content.
**Usage:** "Cook the Unreal content per-ABI so texture formats match each GPU."
**Related:** Unity, Cook, Vulkan, Metal

### IL2CPP
**Meaning:** Unity's toolchain translating C# Mono bytecode to C++ then native code. IL2CPP enables iOS deployment and better performance than JIT Mono.
**Usage:** "IL2CPP linking strips the unused assemblies from the build."
**Related:** Unity, AOT Compilation, Stripping, Mono

### AOT Compilation (Ahead-of-Time, Mobile)
**Meaning:** Compiling code to native machine code at build time rather than interpreting at runtime. Mobile platforms mostly mandate AOT for performance and store rules.
**Usage:** "AOT compilation means no JIT: Flutter release builds ship native ARM."
**Related:** JIT, Flutter, GraalVM, IL2CPP

### JIT Compilation (Mobile Contexts)
**Meaning:** Just-in-time compilation translating bytecode to native at runtime, restricted on iOS by W^X policy for native code. Android ART blends JIT with AOT profiling.
**Usage:** "iOS bans writable-executable JIT for native code, so JS engines interpret or cache carefully."
**Related:** AOT, ART, W^X, JavaScriptCore

### W^X (Write XOR Execute)
**Meaning:** The policy forbidding memory pages being both writable and executable, blocking classic JITs on iOS. WKWebView and JavaScriptCore use out-of-process JIT under entitlements.
**Usage:** "W^X forces JavaScriptCore to run JIT in a separate entitled process."
**Related:** JIT, JavaScriptCore, Memory Protection, Sandbox

### Hermes (React Native JS Engine)
**Meaning:** Meta's JavaScript engine optimized for React Native: ahead-of-time bytecode, fast startup, low memory. Hermes replaces JavaScriptCore in RN apps.
**Usage:** "Hermes bytecode cuts startup time versus JSC on Android."
**Related:** React Native, JSC, Bytecode, Startup Performance

### JavaScriptCore (JSC)
**Meaning:** The WebKit JavaScript engine powering WKWebView and older React Native runtimes. JSC provides JIT under platform-specific entitlements.
**Usage:** "JSC runs the WebView scripts with its JIT confined to the web process."
**Related:** Hermes, WKWebView, JIT, W^X

### V8 (Android / Chrome Embedded)
**Meaning:** Google's high-performance JavaScript engine used by Chrome and some embedded runtimes. V8 powers WebViews on Android via Chromium and Node contexts.
**Usage:** "The Android WebView runs V8 inside Chromium's renderer sandbox."
**Related:** Chromium, JavaScriptCore, Hermes, WebView

### Bytecode (Mobile JS)
**Meaning:** Compact compiled instructions engines like Hermes execute instead of source text. Bytecode speeds parse time and shrinks bundle size.
**Usage:** "Ship Hermes bytecode; parsing savings show up in cold start."
**Related:** Hermes, AOT, Bundle, Source Maps

### Source Maps (Mobile Bundles)
**Meaning:** Files mapping minified/bundled code positions back to original sources for crash stacks. Mobile source maps are uploaded per build like dSYMs.
**Usage:** "Upload the JS source map with the build or JS stacks are line-one gibberish."
**Related:** Bundler, Minification, Stack Traces, dSYM Equivalent

### Bundler (Metro / Webpack / Rollup)
**Meaning:** Tools bundling JS/TS modules, assets, and transforms into shippable artifacts. Metro is React Native's bundler; webpack serves web hybrid code.
**Usage:** "Metro's tree shaking still ships moment-timezone whole: configure it."
**Related:** Metro, Tree Shaking, Minification, Transpilation

### Metro (React Native Bundler)
**Meaning:** Meta's bundler serving React Native development and producing release bundles. Metro handles ASSET resolution, transpile, and fast refresh.
**Usage:** "Metro fast refresh reloads the screen without a full restart."
**Related:** Bundler, Fast Refresh, Hermes, Expo

### Fast Refresh
**Meaning:** Development reloading edited components while preserving state. Fast Refresh speeds RN/Flutter hot-reload iteration loops.
**Usage:** "Fast Refresh kept the form state while we tweaked the component."
**Related:** Hot Reload, Metro, Dev Loop, State Preservation

### Hot Reload (Flutter)
**Meaning:** Flutter's development feature injecting modified Dart code into the running app preserving state. Hot reload is disabled in release profiles.
**Usage:** "Hot reload the UI tweak without losing the navigation stack."
**Related:** Fast Refresh, JIT, Dev Mode, Reassemble

### Tree Shaking
**Meaning:** Bundler/build elimination of unused code from the shipped artifact. Tree shaking is how icon libraries and utilities stay lean.
**Usage:** "Tree shaking dropped 300 KB of unused locale data from the bundle."
**Related:** Bundler, Dead Code Elimination, R8, IL2CPP Stripping

### Minification (JS/Dart)
**Meaning:** Removing whitespace, shortening names, and compressing code for size and (light) obfuscation. Mobile release builds always minify JS bundles.
**Usage:** "Minification plus Hermes bytecode halved the JS payload."
**Related:** Tree Shaking, Obfuscation, Source Maps, Bundle Size

### Transpilation (Babel / SWC)
**Meaning:** Converting modern language features to runtime-compatible older syntax. RN's Babel pipeline and Flutter's Dart compilation are transpilation stages.
**Usage:** "Babel transpiles the optional chaining for older Hermes versions."
**Related:** Babel, SWC, Polyfill, Compile Target

### Polyfill
**Meaning:** Shim code implementing newer APIs on older runtimes. Polyfills bridge feature gaps but must be audited for size and behavior drift.
**Usage:** "Polyfill Intl for the locales Hermes lacks natively."
**Related:** Transpilation, Runtime APIs, Compat, Feature Detection

### Feature Detection (Platform Capability Checks)
**Meaning:** Probing what the platform/device supports at runtime instead of version guessing. Feature detection survives OEM fragmentation better than model lists.
**Usage:** "Feature-detect the camera torch instead of listing device models."
**Related:** Capability Check, PackageManager.hasSystemFeature, OS Version Checks

### Platform Abstraction Layer (PAL)
**Meaning:** The internal interface isolating platform-specific implementations behind common APIs. KMP expect/actual and Flutter plugins are PAL instances.
**Usage:** "Hide file storage behind the PAL so tests use the in-memory fake."
**Related:** expect/actual, Platform Channel, Plugin Architecture, Ports and Adapters

### Plugin (Cross-Platform Plugin)
**Meaning:** A package exposing device capabilities to the cross-platform layer via native implementations. Flutter plugins and RN Capacitor plugins follow this model.
**Usage:** "Write the plugin once in Dart with Kotlin and Swift implementations."
**Related:** Platform Channel, Federated Plugin, Native Module, Pub.dev

### Federated Plugin (Flutter)
**Meaning:** A Flutter plugin split into app-facing package plus per-platform implementation packages. Federation lets platform maintainers own their implementations.
**Usage:** "The federated plugin's Android package is maintained by the OS vendor."
**Related:** Plugin, Platform Interface, Pub.dev, Endorsed Plugin

### Endorsed Plugin
**Meaning:** A Flutter plugin officially endorsed/bundled by Google or a platform vendor, preferred in pub resolution. Endorsement signals maintained status.
**Usage:** "Prefer the endorsed camera plugin: support is guaranteed."
**Related:** Federated Plugin, Pub.dev, Official Plugin, Maintenance

### Pub.dev
**Meaning:** The official Dart/Flutter package repository. Pub.dev hosts plugins with platform badges and example apps.
**Usage:** "Check pub.dev likes and platform support before adopting the plugin."
**Related:** npm Registry, CocoaPods Trunk, Plugin Ecosystem

### npm Registry (JS Packages)
**Meaning:** The central registry for JavaScript/TypeScript packages used by React Native and hybrid stacks. npm supply-chain hygiene matters for mobile builds.
**Usage:** "Lock the npm registry versions; a typosquat hit the build last week."
**Related:** Package Lock, Supply Chain, Yarn, pnpm

### Yarn / pnpm (JS Package Managers)
**Meaning:** Alternative npm-compatible package managers with workspace and speed improvements. Monorepo tooling often standardizes on pnpm workspaces.
**Usage:** "pnpm workspaces keep the monorepo installs deterministic."
**Related:** npm, Monorepo, Lockfile, Workspaces

### Monorepo (Mobile)
**Meaning:** A single repository holding multiple apps/packages: shared KMP modules, RN packages, tooling. Monorepos power large cross-platform programs.
**Usage:** "The monorepo shares the design-token package across apps."
**Related:** Workspaces, Shared Modules, Nx, Turborepo

### Nx / Turborepo
**Meaning:** Monorepo build orchestration tools caching and task-graphing builds across projects. Nx/Turborepo keep giant mobile monorepos tractable.
**Usage:** "Turborepo caches the Android build per package hash."
**Related:** Monorepo, Remote Cache, Task Graph, CI

### Remote Cache / Build Cache (Gradle/Xcode)
**Meaning:** Shared caches of compiled artifacts keyed by inputs, speeding CI and dev builds. Gradle build cache and Xcode remote cache are staples.
**Usage:** "Remote cache turned the 40-minute iOS build into four minutes."
**Related:** CI, Incremental Build, Gradle Cache, DerivedData

### Incremental Compilation
**Meaning:** Recompiling only changed inputs instead of whole programs. Incremental builds are essential to mobile iteration speed.
**Usage:** "Incremental Kotlin compilation makes the shared module changes instant."
**Related:** Build Cache, KSP, KAPT, Hot Reload

### KSP / KAPT (Annotation Processing)
**Meaning:** Kotlin annotation processors (KSP replacing KAPT) generating code for Room, Moshi, and DI. KSP runs faster and on the Kotlin compiler pipeline.
**Usage:** "Migrate the processor to KSP: KAPT doubles compile times."
**Related:** Codegen, Room, Hilt, Compile Time

### Dependency Injection (Mobile)
**Meaning:** Frameworks wiring object graphs: Dagger/Hilt on Android, Swinject/Factory on iOS, get_it/Provider in Flutter. DI centralizes construction and test substitution.
**Usage:** "Register the repository in Hilt so tests swap in the fake."
**Related:** Hilt, Dagger, Service Locator, Test Doubles

### State Management (Cross-Platform)
**Meaning:** Architectures governing shared app state: Redux, MobX, BLoC, Riverpod, MVVM. State strategies differ sharply between RN, Flutter, and KMP stacks.
**Usage:** "Riverpod holds the auth state outside the widget tree."
**Related:** Redux, BLoC, Riverpod, ViewModel

### BLoC (Flutter)
**Meaning:** The Business Logic Component pattern separating events/states streams from widgets. BLoC is Flutter's dominant enterprise state architecture.
**Usage:** "The BLoC emits Loading then Loaded; the widget just renders."
**Related:** Cubit, Stream, Event-Driven, Riverpod

### Riverpod (Flutter)
**Meaning:** A compile-safe state management and DI library for Flutter, evolving Provider. Riverpod providers cache, expose, and invalidate state declaratively.
**Usage:** "Riverpod auto-disposes the search provider when the screen pops."
**Related:** BLoC, Provider, State Management, DI

### Redux (Mobile)
**Meaning:** The predictable state container pattern popularized in React Native: single store, actions, reducers. Redux Toolkit standardizes RN stores.
**Usage:** "Redux Toolkit slice owns the cart; selectors read it."
**Related:** State Management, Store, Reducer, RTK Query

### RTK Query
**Meaning:** Redux Toolkit's data-fetching and caching layer for API state. RTK Query handles polling, invalidation, and optimistic updates.
**Usage:** "RTK Query invalidates the orders tags after checkout."
**Related:** Redux, API Cache, TanStack Query, SWR

### TanStack Query (React Query)
**Meaning:** Server-state library caching, syncing, and fetching async data in React apps including RN. TanStack Query separates server cache from UI state.
**Usage:** "React Query refetches on reconnect and dedupes requests."
**Related:** RTK Query, SWR, Server State, Cache Invalidation

### SWR
**Meaning:** Vercel's React data-fetching hook library with stale-while-revalidate caching. SWR suits RN/web shared data layers.
**Usage:** "SWR revalidates in the background while showing cached orders."
**Related:** TanStack Query, Fetching, Cache, Hooks

### Hooks (React / RN)
**Meaning:** React functions subscribing to state and lifecycle: useState, useEffect, useMemo. Hook rules and dependency arrays govern correctness.
**Usage:** "The stale closure came from a missing dep in useEffect."
**Related:** React Native, Functional Components, Closures, Lifecycle

### Widgets (Flutter)
**Meaning:** Flutter's immutable UI building blocks; everything is a widget composed into trees. Flutter widgets describe configuration, elements inflate rendering.
**Usage:** "Compose the screen from StatelessWidgets and one StatefulWidget."
**Related:** Flutter, Element Tree, BuildContext, Rebuild

### Element Tree (Flutter)
**Meaning:** The persistent tree between widgets and render objects managing identity and lifecycle. Elements reconcile widget changes efficiently.
**Usage:** "Keys preserve State across the element tree during list reordering."
**Related:** Widgets, Keys, Reconciliation, BuildContext

### Key (Flutter Widget Key)
**Meaning:** Identity hint helping framework match widgets across rebuilds, preserving state in lists. ValueKey vs UniqueKey semantics differ on reuse.
**Usage:** "Give each list item a ValueKey of its ID so state follows the item."
**Related:** Element Tree, ListView, State Preservation, Reconciliation

### BuildContext (Flutter)
**Meaning:** The handle to a widget's location in the tree, used for Theme, MediaQuery, and Navigator lookups. Using stale contexts is a classic bug.
**Usage:** "The BuildContext was deactivated: guard async gaps with mounted."
**Related:** Element Tree, InheritedWidget, Navigator, Async Gap

### InheritedWidget
**Meaning:** Flutter's mechanism propagating data down the tree: Theme, MediaQuery, Provider base. InheritedWidgets trigger dependent rebuilds on change.
**Usage:** "Theme.of(context) reads the InheritedWidget above this subtree."
**Related:** Provider, BuildContext, Theme, MediaQuery

### Provider (Flutter)
**Meaning:** The package exposing InheritedWidget-based DI and reactive state to Flutter apps. Provider is the base Riverpod evolved from.
**Usage:** "Provide the repository with ChangeNotifierProvider at the app root."
**Related:** Riverpod, InheritedWidget, ChangeNotifier, DI

### ChangeNotifier
**Meaning:** Flutter's observable class notifying listeners on mutation, typically consumed by Provider. ChangeNotifiers power simple MVVM-style Flutter state.
**Usage:** "Call notifyListeners after mutating the cart in ChangeNotifier."
**Related:** Provider, ValueNotifier, Listenable, MVVM

### Isolate (Dart)
**Meaning:** Dart's unit of concurrent execution with no shared memory, communicating via ports. Isolates prevent race conditions at message-passing cost.
**Usage:** "Parse the big JSON in a background isolate to keep 60fps."
**Related:** Dart, Concurrency, Compute, Ports

### compute() (Flutter)
**Meaning:** Flutter helper spawning a one-off isolate for CPU-heavy work. compute offloads parsing/decoding from the UI isolate.
**Usage:** "Run the image decode through compute() on a background isolate."
**Related:** Isolate, Background Work, Jank, Offloading

### SwiftUI Interop (Hybrid Native)
**Meaning:** Embedding SwiftUI views in UIKit via UIHostingController and vice versa with UIViewRepresentable. Interop enables incremental modernization of iOS apps.
**Usage:** "Wrap the legacy map in UIViewRepresentable inside the SwiftUI screen."
**Related:** UIKit, UIHostingController, UIViewRepresentable, Incremental Migration

### UIViewRepresentable
**Meaning:** SwiftUI's adapter wrapping a UIKit view as a SwiftUI view. Representables bridge lifecycle and updates between frameworks.
**Usage:** "Expose the MapKit view through UIViewRepresentable with an update coordinator."
**Related:** SwiftUI Interop, Coordinator, UIKit, Binder Pattern

### Bridging (Java/Kotlin Interop)
**Meaning:** Calling platform code from the shared layer: JNI, CInterop, P/Invoke, platform channels. Bridging remains the tax on every cross-platform strategy.
**Usage:** "Bridge the secure-enclave call through cinterop on iOS."
**Related:** JNI, Platform Channel, CInterop, FFI

### FFI (Foreign Function Interface)
**Meaning:** Mechanisms calling native libraries directly from managed/shared code: Dart FFI, Kotlin CInterop. FFI avoids platform-channel hops for hot paths.
**Usage:** "Call the codec via dart:ffi instead of a slow platform channel."
**Related:** Bridging, CInterop, Native Assets, Performance

### Native Assets (Flutter)
**Meaning:** Flutter's build-hook system packaging native code compiled per platform into the app. Native assets replace manual plugin binary vendoring.
**Usage:** "The hooks build the Rust lib as a native asset automatically."
**Related:** FFI, Build Hooks, Plugin Packaging, Cross-Compile

### CInterop (Kotlin/Native)
**Meaning:** Kotlin/Native's interface to C/Objective-C APIs and libraries. CInterop generates bindings from headers for shared modules.
**Usage:** "Generate CInterop bindings for the compression library header."
**Related:** Kotlin/Native, FFI, Bindings, Header Parsing

### SKSL / Shader Compilation (Flutter)
**Meaning:** Flutter's shader language and pipeline compiling GLSL to platform GPU formats, historically causing shader-compile jank. Impeller precompiles shaders to fix it.
**Usage:** "Warm up the shader pipeline at startup to avoid first-scroll jank."
**Related:** Impeller, Skia, GPU Pipeline, Warm-Up

### Impeller (Flutter Rendering Engine)
**Meaning:** Flutter's newer renderer replacing Skia with precompiled Metal/Vulkan shaders eliminating shader-compilation jank. Impeller is default on modern Flutter.
**Usage:** "Impeller killed the first-animation shader jank completely."
**Related:** Skia, SKSL, Rendering, Metal

### Skia
**Meaning:** The 2D graphics library historically powering Flutter and Chrome rendering. Skia draw commands underpin Flutter's canvas before Impeller.
**Usage:** "Skia rasterizes the custom paint; cache pictures for static layers."
**Related:** Impeller, Canvas, Rasterization, GPU

### Canvas / CustomPainter (Flutter)
**Meaning:** Flutter APIs for immediate-mode drawing of custom graphics. CustomPainter repaints via shouldRepaint comparisons.
**Usage:** "Draw the chart with CustomPainter and repaint only on data change."
**Related:** Skia, Impeller, RepaintBoundary, Canvas

### RepaintBoundary (Flutter)
**Meaning:** A widget isolating a subtree so repaints don't cascade to siblings. RepaintBoundaries localize expensive painting.
**Usage:** "Wrap the animated chart in a RepaintBoundary to stop page-wide repaints."
**Related:** CustomPainter, Layer Tree, Performance, Compositing

### Platform View (Flutter Hybrid Composition)
**Meaning:** Embedding native Android/iOS views inside Flutter via hybrid composition. Platform views trade performance for native component access.
**Usage:** "Embed the native map as a platform view with hybrid composition."
**Related:** Embedding, UIViewRepresentable, Hybrid Composition, Perf Cost

### SurfaceProducer / Hybrid Composition (Android)
**Meaning:** Android techniques compositing Flutter surfaces with native views efficiently. Hybrid composition balances texture sharing and input routing.
**Usage:** "Hybrid composition fixed touches on the platform-view map."
**Related:** Platform View, Texture Registry, Android Embedding, Input

### Texture Registry (Flutter)
**Meaning:** Flutter API registering external textures (camera, video) rendered into the Flutter scene. Texture registry feeds frames from native pipelines.
**Usage:** "Register the camera texture so frames display without copies."
**Related:** Platform View, Camera Frames, Zero-Copy, Video

### React Native New Architecture Migration
**Meaning:** Upgrading RN apps to Fabric/TurboModules/JSI with codegen specs and third-party library rewrites. Migration is the defining RN effort of this era.
**Usage:** "The New Architecture migration rewrote three bridge modules as TurboModules."
**Related:** Fabric, TurboModules, JSI, Codegen

### Hermes Bytecode / Profiling (RN)
**Meaning:** Hermes' optimized bytecode and sampling profiler integrated with React Native tooling. Profiling Hermes apps exposes JS-thread bottlenecks.
**Usage:** "Profile the Hermes JS thread to find the 200ms block."
**Related:** Hermes, Profiling, JS Thread, Systrace

### JS Thread / UI Thread (React Native)
**Meaning:** RN's thread split: JavaScript thread executes app logic, UI/native thread renders. The bridge between them is the classic jank source.
**Usage:** "The JS thread is blocked parsing JSON: move it off startup."
**Related:** Bridge, JSI, Fabric, Threading Model

### Shadow Thread / M shadow (Legacy RN)
**Meaning:** The legacy RN UI manager thread computing Yoga layouts off the UI thread. Fabric's C++ reconciliation largely replaces shadow-thread work.
**Usage:** "Legacy shadow-thread layout thrashes under Fabric migration testing."
**Related:** Yoga, Fabric, Layout Engine, Reconciliation

### Yoga (Layout Engine)
**Meaning:** Meta's cross-platform flexbox layout engine computing view frames for RN and other toolkits. Yoga converts CSS-like props to pixel frames.
**Usage:** "Yoga resolves the flex shrink differently than web: test the gap."
**Related:** Flexbox, Layout, Fabric, Cross-Platform UI

### Flexbox (Mobile)
**Meaning:** The CSS-derived layout model dominant in RN and adapted in Flutter's Row/Column. Flex algorithms distribute space along axes.
**Usage:** "Flexbox shrink ate the label: set flexShrink: 0 on the icon."
**Related:** Yoga, Row/Column, Constraints, LayoutOverflow

### OTA Updates (EAS Update / CodePush)
**Meaning:** Delivering JS/bundle updates over the air without store review, within policy limits (no native code changes). OTA is the fastest hotfix lane for RN/Flutter asset code.
**Usage:** "Push the JS fix via OTA while the native hotfix waits in review."
**Related:** Expo, EAS, CodePush, Store Policy, Dynamic Loading

### CodePush (Microsoft / App Center)
**Meaning:** The pioneering OTA update service for React Native and Cordova bundles, now succeeded by EAS Update and similar. CodePush channels manage staged rollouts.
**Usage:** "CodePush staged the bundle fix to 10% before full promotion."
**Related:** OTA Updates, Staged Rollout, Channels, Rollback

### Runtime Permissions (Cross-Platform)
**Meaning:** Platform permission prompts surfaced through plugins (permission_handler, expo-permissions). Cross-platform permission APIs normalize statuses per platform.
**Usage:** "permission_handler maps permanentlyDenied differently per platform: handle both."
**Related:** TCC, Runtime Permission, Plugin API, Authorization Status

### Deep Linking (Cross-Platform)
**Meaning:** Unified link handling across RN Linking, Flutter app_links, and KMP URIs. Each framework wraps platform intent/URL mechanisms.
**Usage:** "app_links parses the universal link into GoRouter routes."
**Related:** Universal Link, App Link, Router, Linking API

### GoRouter (Flutter)
**Meaning:** Flutter's declarative routing package built on Navigator 2.0. GoRouter manages URL-style deep links, redirects, and nested routes.
**Usage:** "GoRouter redirects unauthenticated users to /login automatically."
**Related:** Navigator 2.0, Deep Linking, Router API, Redirects

### Navigator 2.0 (Flutter)
**Meaning:** Flutter's declarative routing API modeling the page stack as data. Navigator 2.0 powers GoRouter and URL-driven apps.
**Usage:** "Navigator 2.0 declarative pages survive state restoration cleanly."
**Related:** GoRouter, Router Delegate, Page Stack, Deep Linking

### Navigation (React Navigation)
**Meaning:** The dominant RN navigation library providing stack, tab, and drawer navigators in JS with native transitions. React Navigation owns RN routing conventions.
**Usage:** "React Navigation linking config maps URLs to nested stacks."
**Related:** Deep Linking, Stack Navigator, Linking Config, Navigation State

### SQLite (Cross-Platform Layers)
**Meaning:** Embedded SQLite accessed via SQLDelight (KMP), Drift (Flutter), op-sqlite (RN), and WatermelonDB. Cross-platform DB layers share schemas with native drivers.
**Usage:** "Drift generates Dart DAO code over the shared SQLite schema."
**Related:** SQLDelight, Drift, WatermelonDB, Offline-First

### SQLDelight (KMP)
**Meaning:** Square's type-safe SQL code generator for Kotlin Multiplatform. SQLDelight compiles .sq files to typed Kotlin APIs per platform.
**Usage:** "SQLDelight queries compile to type-safe Kotlin for both platforms."
**Related:** KMP, SQLite, Codegen, Type Safety

### Drift (Flutter / Dart SQLite)
**Meaning:** A reactive SQLite ORM for Flutter generating Dart database code with streams. Drift watches queries and emits updated rows.
**Usage:** "Drift watches the drafts table and streams updates to the UI."
**Related:** SQLite, Reactive DB, Codegen, Offline

### WatermelonDB
**Meaning:** A reactive SQLite database for React Native with lazy loading and sync protocols. WatermelonDB suits offline-first RN apps with big datasets.
**Usage:** "WatermelonDB lazy-loads thousands of records without jank."
**Related:** SQLite, Offline-First, Sync, Lazy Loading

### Offline-First (Mobile Architecture)
**Meaning:** Apps treating local storage as source of truth and syncing opportunistically. Offline-first design uses queues, CRDTs, and conflict resolution.
**Usage:** "Offline-first means edits queue locally and sync when connectivity returns."
**Related:** Sync Engine, CRDT, Outbox Pattern, WatermelonDB

### Sync Engine
**Meaning:** The subsystem reconciling local mutations with the server: pull, push, conflict handling. Sync engines range from simple last-write-wins to CRDT merges.
**Usage:** "The sync engine replays the outbox in order after reconnect."
**Related:** Offline-First, Outbox, Conflict Resolution, CRDT

### Outbox Pattern (Mobile)
**Meaning:** Persisting outgoing changes locally in an outbox table, delivered and deleted on ack. The outbox guarantees at-least-once sync semantics.
**Usage:** "Write the mutation and outbox row in one transaction."
**Related:** Sync Engine, Transactional Outbox, Retry, Idempotency

### CRDT (Conflict-Free Replicated Data Type)
**Meaning:** Data structures merging concurrent edits deterministically without central coordination. CRDTs power collaborative offline-first mobile features.
**Usage:** "CRDT text merging lets two users edit the note offline."
**Related:** Sync Engine, Offline-First, OT, Collaboration

### Operational Transformation (OT)
**Meaning:** The classic collaboration algorithm transforming concurrent operations against each other. OT underlies real-time document sync on mobile.
**Usage:** "OT transforms the insert against a concurrent delete cleanly."
**Related:** CRDT, Collaboration, Sync, Version Vectors

### Localization (Cross-Platform)
**Meaning:** Frameworks (intl, i18next, Fluent) externalizing strings, plurals, and formatting per locale. Cross-platform i18n must cover platform date/number formatters too.
**Usage:** "flutter_localizations plus intl handles plural rules per locale."
**Related:** i18n, l10n, ARB, ICU Messages

### ARB Files (Flutter Localization)
**Meaning:** JSON-based Application Resource Bundle files holding localized Flutter strings. ARB files drive gen-l10n code generation.
**Usage:** "Add the key to app_en.arb and regenerate the localizations."
**Related:** Localization, gen-l10n, Intl, AppLocalizations

### gen-l10n
**Meaning:** Flutter's tool generating localization Dart classes from ARB files. gen-l10n produces type-safe AppLocalizations accessors.
**Usage:** "Run gen-l10n after editing ARBs or the new strings won't compile."
**Related:** ARB, Localization, Codegen, AppLocalizations

### ICU MessageFormat
**Meaning:** The Unicode-standard syntax for plurals, genders, and selects in localized messages. ICU patterns keep translations grammatically correct.
**Usage:** "ICU plural syntax picks one/few/many forms per language rules."
**Related:** Localization, Plurals, ARB, i18next

### i18next (RN/Web)
**Meaning:** The internationalization framework for JavaScript apps including React Native. i18next handles namespaces, interpolation, and pluralization.
**Usage:** "i18next namespaces split settings strings from onboarding copy."
**Related:** Localization, ICU, react-i18next, Plurals

### RTL (Right-to-Left Layout)
**Meaning:** Mirrored layouts for Arabic/Hebrew locales flipping directionality. Cross-platform frameworks mirror flex rows and icons automatically.
**Usage:** "RTL mirroring flipped the back chevron; check the progress indicator too."
**Related:** Localization, Directionality, Flexbox, Text Direction

### Accessibility (Cross-Platform)
**Meaning:** Screen-reader and switch-access support via Semantics (Flutter), accessibilityElements (RN), traits (KMP/native). Cross-platform a11y APIs map to platform services.
**Usage:** "Add semantics labels so TalkBack reads the cart button correctly."
**Related:** Semantics, TalkBack, VoiceOver, Accessibility Audit

### Semantics (Flutter Accessibility)
**Meaning:** Flutter's accessibility tree describing widgets to screen readers. Semantics nodes carry labels, hints, and actions.
**Usage:** "Wrap the icon button in Semantics(label: 'Close') for VoiceOver."
**Related:** Accessibility, TalkBack, VoiceOver, SemanticsService

### TalkBack / VoiceOver (Mobile Screen Readers)
**Meaning:** Android's TalkBack and iOS's VoiceOver screen readers consuming accessibility trees. Cross-platform apps must populate both trees correctly.
**Usage:** "Test the whole checkout with VoiceOver and TalkBack before release."
**Related:** Semantics, Accessibility, Screen Reader, A11y Audit

### Testing (Cross-Platform)
**Meaning:** Framework-specific test stacks: Jest + Detox for RN, flutter_test/integration_test for Flutter, commonTest for KMP. Shared logic tests run per platform CI.
**Usage:** "Detox drives the RN E2E flow on a real emulator farm nightly."
**Related:** Jest, Detox, commonTest, Golden Tests

### Detox (RN E2E)
**Meaning:** Graybox end-to-end testing for React Native synchronizing with the JS bridge for deterministic waits. Detox eliminates flaky sleeps in RN UI tests.
**Usage:** "Detox waits for network idle instead of sleeping in tests."
**Related:** E2E Testing, Jest, Synchronization, Maestro

### Maestro (Mobile E2E)
**Meaning:** The YAML-based cross-platform UI testing framework driving flows on Android and iOS emulators/devices. Maestro flows are readable non-code tests.
**Usage:** "Maestro flow covers signup on both platforms from one script."
**Related:** Detox, E2E, UI Automator, XCUITest

### Golden Tests (Flutter)
**Meaning:** Flutter screenshot tests comparing rendered frames against golden PNGs. Goldens catch pixel regressions in shared widgets.
**Usage:** "Golden tests fail when the font metrics change: update baselines."
**Related:** Snapshot Testing, Pixel Comparison, Widget Tests, Regression

### commonTest (KMP)
**Meaning:** KMP's shared test source set run on every target platform. commonTest assertions execute per platform in CI matrices.
**Usage:** "Put the pricing tests in commonTest so iOS and Android both run them."
**Related:** KMP, Source Sets, Test Matrix, CI

### Jest (RN Unit Tests)
**Meaning:** The JavaScript test runner standard for React Native unit tests. Jest mocks native modules commonly in RN suites.
**Usage:** "Mock the native module in Jest before rendering the component."
**Related:** Testing Library, Mocks, Detox, Unit Tests

### React Native Testing Library
**Meaning:** Component testing utilities querying RN elements by role/text like Testing Library web. RNTL encourages user-centric component tests.
**Usage:** "RNTL fireEvent.press the button found by role."
**Related:** Jest, Testing Library, Component Tests, Queries

### Widget Test (Flutter)
**Meaning:** Flutter tests pumping widgets in a test binding without a device. Widget tests assert rendering and interactions headlessly.
**Usage:** "Pump the widget and tap the button in a widget test."
**Related:** Golden Tests, Integration Test, Test Binding, Finder

### Integration Test (Flutter)
**Meaning:** Flutter tests running the real app on device/emulator via integration_test. Integration tests cover platform channels end-to-end.
**Usage:** "Integration test drives the camera plugin on a physical device."
**Related:** Widget Test, E2E, Device Farm, Maestro

### Build Flavors / Schemes (Cross-Platform)
**Meaning:** Per-environment builds (dev/staging/prod) in Gradle flavors, Xcode schemes, and Flutter --flavor. Flavor systems parameterize endpoints and keys.
**Usage:** "The staging flavor injects the staging base URL at build time."
**Related:** Build Variants, Dart Defines, xcconfig, Environment Config

### Dart Defines (--dart-define)
**Meaning:** Compile-time key-value constants injected into Flutter builds for environment values. Dart defines parameterize flavors without code changes.
**Usage:** "Pass API_BASE via --dart-define for the staging flavor build."
**Related:** Build Flavors, Environment, CI Secrets, Config

### Environment Config (Secrets in Mobile Builds)
**Meaning:** Managing per-env endpoints and public keys versus true secrets that must never ship in binaries. Mobile env config holds only public values.
**Usage:** "API keys in the mobile build are public by definition: scope them down."
**Related:** Secrets Scanning, Dart Defines, Gradle Properties, xcconfig

### CI/CD for Cross-Platform (Codemagic / Bitrise / GitHub Actions)
**Meaning:** Continuous integration building both platforms per change with signing and store automation. Cross-platform CI matrices multiply build time and cache needs.
**Usage:** "Codemagic builds both platforms and uploads to both stores per merge."
**Related:** Fastlane, EAS Build, GitHub Actions, Build Matrix

### EAS Build (Expo Application Services)
**Meaning:** Expo's hosted cloud build service producing signed Android/iOS artifacts. EAS Build handles credentials, queues, and store submissions.
**Usage:** "Trigger EAS Build for a production profile on merge to main."
**Related:** Expo, CI/CD, Credentials, Store Submit

### Code Signing (Cross-Platform)
**Meaning:** Platform signing handled per target (Gradle keystores for Android, profiles/certificates for iOS) automated by fastlane match or EAS credentials. Cross-platform pipelines must secure both identities.
**Usage:** "EAS credentials sync the iOS profile so CI never prompts."
**Related:** Keystore, Provisioning Profile, Match, Signing Identity

### Store Submission Automation
**Meaning:** Pipelines uploading bundles/IPAs with metadata via store APIs (Fastlane deliver/supply, EAS Submit, Gradle Play Publisher). Automation covers versioning, changelogs, and rollout control.
**Usage:** "Supply uploads the AAB and promotes the track automatically."
**Related:** Fastlane, Play Developer API, App Store Connect API, Rollout

### Performance Budget (Mobile)
**Meaning:** Enforced limits on APK/IPA size, startup time, and frame drops per release. Budgets fail CI when regressions creep in.
**Usage:** "The performance budget rejects builds over a 25 MB download size."
**Related:** APK Size, Startup, Frame Metrics, CI Gates

### Startup Time (Cold Start)
**Meaning:** Time from tap to first interactive frame, dominated by process creation, dex/class loading, and init work. Warm/hot starts reuse processes and caches.
**Usage:** "Cold start regressed 400 ms after the new SDK init: defer it."
**Related:** Baseline Profile, App Startup Library, Deferred Init, Frame Metrics

### Frame Budget (60/90/120 Hz)
**Meaning:** The per-frame time budget (16.7 ms at 60 Hz, 8.3 ms at 120 Hz) displays demand. Exceeding it drops frames and janks scrolling.
**Usage:** "At 120 Hz the frame budget halves; the blur pass no longer fits."
**Related:** Choreographer, Jank, Vsync, Impeller

### Memory Footprint (Mobile)
**Meaning:** RAM consumption shaping kill risk and thermal behavior on constrained devices. Footprint budgets matter most on low-RAM Android tiers.
**Usage:** "Memory footprint doubled after caching full-res thumbnails globally."
**Related:** LMK, Image Cache, Downsampling, Low-RAM Devices

### Battery Impact (Mobile Perf)
**Meaning:** Energy cost of wake locks, polling, and radios measured in drain and Battery Historian. Background work is metered by the OS aggressively.
**Usage:** "Battery Impact flagged the 5-second polling loop overnight."
**Related:** Doze, WakeLock, JobScheduler Constraints, Background Fetch

### Thermal Throttling
**Meaning:** CPU/GPU frequency reductions under heat, slowing sustained mobile workloads. Benchmarks must account for thermal state on devices.
**Usage:** "Thermal throttling cut sustained fps 30% after two minutes of play."
**Related:** Sustained Performance, Benchmarks, Headroom, FPS

### Device Fragmentation (Android)
**Meaning:** The diversity of OEMs, OS versions, GPUs, and skins complicating Android QA. Fragmentation drives matrix testing and compat layers.
**Usage:** "Device fragmentation means the GPU driver bug only hits one OEM."
**Related:** Matrix Testing, OEM Skins, API Levels, Compatibility

### OEM Skin (Android)
**Meaning:** Manufacturer UI/process modifications atop AOSP: Samsung One UI, Xiaomi HyperOS. Skins alter background-kill aggressiveness and permission flows.
**Usage:** "The OEM skin kills our service; request battery-whitelisting in onboarding."
**Related:** Fragmentation, Battery Optimization, Background Limits, Vendor Differences

### Device Farm (Testing)
**Meaning:** Cloud/lab fleets of physical devices for automated and manual testing at scale. Device farms cover the fragmentation matrix CI cannot emulate.
**Usage:** "Run the smoke suite on the device farm across 30 models nightly."
**Related:** Emulator, Matrix Testing, Firebase Test Lab, BrowserStack

### Firebase Test Lab
**Meaning:** Google's device-farm testing service running instrumentation on real hardware in cloud labs. Test Lab preflight checks gate Play uploads.
**Usage:** "Test Lab preflight caught the crash on a low-end Galaxy."
**Related:** Device Farm, Instrumentation, Preflight, Robolectric

### Robolectric
**Meaning:** JVM-based Android test framework simulating framework behavior on the JVM without an emulator. Robolectric shadows Android APIs for fast unit tests.
**Usage:** "Robolectric runs the repository tests in seconds on the JVM."
**Related:** Unit Tests, Shadows, AndroidX Test, Emulator

### AndroidX Test
**Meaning:** Google's libraries for instrumentation and UI testing (Espresso, UI Automator, JUnit rules). AndroidX Test is the standard device-test toolkit.
**Usage:** "Espresso from AndroidX Test drives the login form in instrumentation."
**Related:** Espresso, UI Automator, Instrumentation Test, Robolectric

### Espresso (Android UI Testing)
**Meaning:** AndroidX's synchronous UI testing framework matching views and asserting actions. Espresso syncs with the main thread to avoid flakiness.
**Usage:** "Espresso clicks through checkout without a single sleep."
**Related:** AndroidX Test, UI Automator, Idling Resource, Instrumentation

### UI Automator
**Meaning:** AndroidX framework driving apps and system UI black-box via accessibility. UI Automator suits cross-app and installer flows Espresso cannot reach.
**Usage:** "UI Automator grants the permission dialog the app test cannot forge."
**Related:** Espresso, Accessibility, Black-Box Testing, System UI

### XCUITest (iOS UI Testing)
**Meaning:** Apple's UI testing framework driving apps via accessibility snapshots. XCUITest powers iOS E2E in Xcode test plans.
**Usage:** "XCUITest scrolls the table and taps the first cell by identifier."
**Related:** XCTest, UI Test, Accessibility, Maestro

### Accessibility Audit (Mobile)
**Meaning:** Systematic checks of labels, contrast, target sizes, and screen-reader flows per WCAG/platform guidance. Audits gate store accessibility badges and legal exposure.
**Usage:** "The accessibility audit failed 12 screens on contrast and labels."
**Related:** Semantics, TalkBack, VoiceOver, WCAG

### WCAG (Web Content Accessibility Guidelines, Mobile)
**Meaning:** The accessibility standard referenced by mobile accessibility law and store expectations. WCAG contrast and focus rules apply to native apps too.
**Usage:** "WCAG AA contrast is our design-system minimum for text."
**Related:** Accessibility Audit, Contrast, Focus Order, Legal Compliance

### Internationalization (i18n) / Localization (l10n) Distinction
**Meaning:** i18n is designing the app for many locales; l10n is translating and adapting for one. Platforms separate the engineering from the translation work.
**Usage:** "i18n prep this sprint, l10n for German next sprint."
**Related:** Localization, ICU, ARB Files, Globalization

### Globalization (g11n)
**Meaning:** The umbrella term covering internationalization, localization, and access language support. g11n programs coordinate engineering and translation vendors.
**Usage:** "g11n budget covers translation, review, and locale testing."
**Related:** i18n, l10n, Translation Workflow, Locale Testing

### Pseudolocalization
**Meaning:** Fake-locale testing transforming strings (accents, expansion) to expose hard-coded text and layout breaks. Pseudo builds catch i18n bugs without translations.
**Usage:** "Pseudolocalization expanded German strings 40% and broke the header."
**Related:** Localization Testing, String Formatting, Layout, Hard-Coded Strings

### Hard-Coded Strings
**Meaning:** User-facing text embedded in code instead of resource/localization files. Hard-coded strings block translation and cause layout overflow in other locales.
**Usage:** "Hard-coded strings in layouts are why half the app is English-only."
**Related:** Resources, Localization, Pseudolocalization, ARB Files

### String Resources (Android res/values)
**Meaning:** Android string declarations in values/strings.xml per locale. String resources feed translation pipelines and lint checks.
**Usage:** "Move the label to string resources so translations pick it up."
**Related:** Resources, Localization, Lint, Translation Files

### Plurals (Android / ICU)
**Meaning:** Locale-specific quantity strings selected by count rules. Plurals resources encode zero/one/other forms per language grammar.
**Usage:** "Use plurals resources: '1 items' fails review in every locale."
**Related:** ICU MessageFormat, Localization, Quantity Strings, Grammar

### Number / Date Formatting (Locale)
**Meaning:** Per-locale rendering of numbers, currencies, and dates via platform formatters. Hand formatting breaks across regions and calendars.
**Usage:** "Format amounts with NumberFormat; manual commas break in de-DE."
**Related:** ICU, Locale, Currency, DateTime Formatters

### Time Zone Handling (Mobile)
**Meaning:** Storing instants in UTC and rendering in device/user zone with DST awareness. Time-zone bugs cluster around DST transitions and travel.
**Usage:** "Store UTC, render local: the DST bug came from storing wall time."
**Related:** UTC, DST, ISO 8601, Calendar APIs

### ISO 8601 (Mobile Dates)
**Meaning:** The international date-time format mobile APIs exchange. ISO 8601 strings with offsets prevent timezone ambiguity.
**Usage:** "Send ISO 8601 with offset; naive strings broke the scheduler."
**Related:** Time Zone Handling, Serialization, UTC, API Contracts

### DTO / API Models (Cross-Platform)
**Meaning:** Data transfer objects mirroring backend schemas, mapped to domain models per platform. DTOs isolate wire-format churn from app logic.
**Usage:** "Keep the DTO Codable/KSerializable; map to domain at the boundary."
**Related:** Codable, Kotlinx Serialization, Mapping Layer, API Contracts

### Kotlinx Serialization
**Meaning:** Kotlin's official serialization library supporting JSON, ProtoBuf, and custom formats across JVM/Native/JS. kotlinx.serialization powers KMP models (formerly kotlinx.serialization wasn't in stdlib).
**Usage:** "Declare the model @Serializable and let kotlinx handle JSON."
**Related:** DTO, KMP, JSON, ProtoBuf

### ProtoBuf (Protocol Buffers, Mobile)
**Meaning:** Google's binary serialization for compact, schema-evolved mobile payloads. ProtoBuf suits high-frequency sync and gRPC mobile APIs.
**Usage:** "ProtoBuf fields carry evolution rules; never reuse field numbers."
**Related:** Serialization, gRPC, Schema Evolution, Wire Format

### gRPC (Mobile)
**Meaning:** RPC framework over HTTP/2 with ProtoBuf contracts, used by mobile clients for efficient APIs. gRPC streaming suits chatty mobile sync.
**Usage:** "gRPC bidirectional streaming powers the live order tracking."
**Related:** ProtoBuf, HTTP/2, Streaming RPC, API Layer

### GraphQL (Mobile)
**Meaning:** Query language letting clients request exact field trees from one endpoint. Mobile GraphQL clients cache normalized responses per entity.
**Usage:** "Apollo caches the GraphQL product fragments offline."
**Related:** Apollo, REST, Normalized Cache, Field Selection

### Apollo (Mobile GraphQL)
**Meaning:** The GraphQL client ecosystem (Apollo Kotlin/Android, Apollo iOS, Apollo Client RN). Apollo handles cache normalization and optimistic updates.
**Usage:** "Apollo Kotlin codegen generates typed operations from the schema."
**Related:** GraphQL, Normalized Cache, Codegen, Optimistic Updates

### REST API (Mobile Clients)
**Meaning:** HTTP resource-oriented APIs consumed by mobile apps with JSON payloads. REST remains the default mobile backend style despite GraphQL/gRPC alternatives.
**Usage:** "Version the REST API; mobile clients in the wild lag releases."
**Related:** HTTP, JSON, Versioning, API Contracts

### API Versioning (Mobile Backends)
**Meaning:** Compatibility strategies (URL, header, media-type) because installed apps cannot force-update. Mobile backends support old versions for years.
**Usage:** "Keep v1 alive until install-share drops below 1%."
**Related:** DTO, Schema Evolution, Force Upgrade, Compatibility Window

### Force Upgrade (Forced Update)
**Meaning:** Blocking old app versions with a mandatory-update wall when backends break compatibility. Force-upgrade needs store-review-friendly messaging and tolerance analysis.
**Usage:** "Force upgrade below build 400: the old auth flow is deprecated."
**Related:** Min Version Check, Remote Config, API Versioning, Upgrade Prompt

### Remote Config (Firebase Remote Config)
**Meaning:** Server-driven key-value configuration fetched at runtime to tune features and kill switches. Remote Config risks accidental behavior changes without rollout discipline.
**Usage:** "Gate the new checkout behind Remote Config at 5%."
**Related:** Feature Flags, Kill Switch, A/B Testing, Gradual Rollout

### Feature Flag (Mobile)
**Meaning:** Runtime toggles enabling/disabling features per user segment without redeploying. Flags coordinate cross-platform releases and experiments.
**Usage:** "The feature flag holds the redesign at 10% while we watch vitals."
**Related:** Remote Config, A/B Testing, Rollout, Kill Switch

### Kill Switch
**Meaning:** A remote flag instantly disabling a broken feature, SDK, or endpoint. Kill switches are incident-response essentials in mobile apps.
**Usage:** "Flip the kill switch on the sharing SDK before the crash spreads."
**Related:** Feature Flag, Remote Config, Incident Response, Rollback

### A/B Testing (Experiments, Mobile)
**Meaning:** Randomized experiments comparing variants on conversion/retention metrics. Mobile A/B platforms must respect store rules on metadata and prompts.
**Usage:** "A/B testing the paywall price across 50k users this week."
**Related:** Feature Flag, Experimentation, Metrics, Remote Config

### Analytics SDK (Mobile)
**Meaning:** Instrumentation libraries (Firebase Analytics, Amplitude, Mixpanel) capturing product events. Analytics SDKs are Data Safety declaration items.
**Usage:** "The analytics SDK ships device IDs: declare them in Data Safety."
**Related:** Event Taxonomy, Attribution, Privacy Labels, SDK Inventory

### Event Taxonomy (Mobile Analytics)
**Meaning:** The governed naming/schema system for app events and properties. Taxonomies prevent dashboard chaos as event volume grows.
**Usage:** "Freeze the event taxonomy in a registry before adding checkout_v2."
**Related:** Analytics SDK, Event Schema, Data Governance, Tracking Plan

### Tracking Plan (Analytics)
**Meaning:** The documented contract of events, properties, and owners for product analytics. Tracking plans version with app releases.
**Usage:** "Update the tracking plan before shipping the new funnel events."
**Related:** Event Taxonomy, Analytics, Schema Registry, Governance

### Session Replay (Mobile UX Tools)
**Meaning:** Tools recording UI interactions (with masking) for debugging and funnel analysis. Session replay raises privacy review requirements.
**Usage:** "Session replay is banned until field-level masking passes privacy review."
**Related:** Analytics, Privacy, Masking, UX Research

### Crash Reporting SDK (Mobile)
**Meaning:** Libraries (Crashlytics, Sentry) capturing crashes, breadcrumbs, and device state. Crash SDKs feed the release-quality loop.
**Usage:** "Crashlytics grouped the new ANR under one issue overnight."
**Related:** Symbolication, dSYM, ANR, Issue Tracking

### Breadcrumbs (Crash Reports)
**Meaning:** Timestamped trail of user actions and logs attached to crashes. Breadcrumbs reconstruct the path to failure.
**Usage:** "The breadcrumbs show the user tapped checkout twice before the crash."
**Related:** Crash Reporting SDK, Breadcrumb Trail, Symbolication, ANR
