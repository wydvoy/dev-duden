# Android Core

### Activity
**Meaning:** A single screen in an Android app, the main entry point for user interaction. Activities are managed by the system and follow a lifecycle of creation, start, resume, pause, stop, and destroy.
**Usage:** "Move that settings screen into its own Activity so the back stack works."
**Related:** Fragment, Intent, Lifecycle, ActivityManager

### Fragment
**Meaning:** A reusable modular portion of an Activity's UI that has its own lifecycle. Fragments let a screen be composed of independent panels, especially on tablets.
**Usage:** "Split the detail pane into a Fragment so we can reuse it on phones and tablets."
**Related:** Activity, FragmentManager, ViewModel, Navigation Component

### Service
**Meaning:** A component that runs long operations in the background without a user interface. Services can be started or bound and can keep running when the app goes to the background.
**Usage:** "Move the upload to a foreground Service so Android doesn't kill it mid-transfer."
**Related:** Foreground Service, BroadcastReceiver, WorkerManager, Intent

### BroadcastReceiver
**Meaning:** A component that responds to system-wide or app-wide broadcast announcements, such as low battery or connectivity changes. Receivers can be declared in the manifest or registered at runtime.
**Usage:** "Register a BroadcastReceiver for connectivity changes to pause downloads offline."
**Related:** Intent, Service, ContentProvider, Manifest

### ContentProvider
**Meaning:** An interface for sharing structured data between apps through a standardized API. It exposes data as tables queryable with URIs, cursors, and SQL-like operations.
**Usage:** "Expose only the profile fields through the ContentProvider, never raw database access."
**Related:** URI, Permission, Cursor, SQLite

### Intent
**Meaning:** A messaging object describing an operation to perform or a component to start. Intents connect Activities, Services, and BroadcastReceivers, explicitly by class or implicitly by action.
**Usage:** "Fire an implicit Intent so any gallery app can handle the image pick."
**Related:** IntentFilter, Activity, PendingIntent, Deep Link

### Intent Filter
**Meaning:** A declaration of which implicit Intents a component can handle, matched by action, category, and data. The system uses filters to route intents to matching components.
**Usage:** "Add a VIEW intent filter so links to our domain open in the app."
**Related:** Intent, Deep Link, App Link, Manifest

### PendingIntent
**Meaning:** A token handed to another app granting it permission to start an Activity, Service, or broadcast as if the creator sent it. PendingIntents are commonly used in notifications.
**Usage:** "Make the notification's PendingIntent immutable so it can't be hijacked."
**Related:** Intent, Notification, BroadcastReceiver

### AndroidManifest.xml (Manifest)
**Meaning:** The XML file declaring an app's components, permissions, minimum SDK, and intent filters. The system reads it before the app process starts.
**Usage:** "Declare the new permission in the Manifest and describe why in the UI."
**Related:** Permission, Activity, Application class, Gradle

### Application Class
**Meaning:** The optional base class instantiated before any component, used for app-wide initialization such as dependency injection setup. Most apps keep it minimal.
**Usage:** "Initialize analytics in the Application class, not inside the first Activity."
**Related:** Manifest, Activity, Dependency Injection, Lifecycle

### ViewModel
**Meaning:** An Architecture Components class holding UI-related state that survives configuration changes. It separates presentation logic from Activities and Fragments.
**Usage:** "Move the screen state into the ViewModel so rotation doesn't wipe the form."
**Related:** Fragment, LiveData, StateFlow, Lifecycle

### LiveData
**Meaning:** An observable data holder that notifies active observers when its value changes and respects lifecycles. Often paired with ViewModel for UI updates.
**Usage:** "Observe the ViewModel's LiveData from the Fragment instead of polling."
**Related:** ViewModel, StateFlow, LifecycleOwner, Observer

### StateFlow
**Meaning:** A Kotlin coroutines state holder emitting the current value and updates to collectors. It replaces LiveData in many coroutine-based architectures.
**Usage:** "Expose the screen state as a StateFlow and collect it in the UI."
**Related:** LiveData, Flow, ViewModel, Coroutine

### Coroutine (Kotlin Coroutine)
**Meaning:** Lightweight threads managed by Kotlin for asynchronous code written in sequential style. Dispatchers control whether work runs on main, IO, or default threads.
**Usage:** "Wrap the network call in a coroutine on the IO dispatcher."
**Related:** Suspend Function, Dispatcher, LifecycleScope, Flow

### Suspend Function
**Meaning:** A Kotlin function that can pause and resume without blocking a thread. It marks asynchronous work that should be called from a coroutine.
**Usage:** "Mark the repository call suspend so the caller handles cancellation cleanly."
**Related:** Coroutine, Flow, Cancellation, Dispatcher

### Main Thread (UI Thread)
**Meaning:** The thread every Android app starts with, responsible for drawing and handling input. Blocking it causes jank or an ANR dialog.
**Usage:** "That database query on the main thread is why the list stutters."
**Related:** ANR, Choreographer, Dispatcher, Handler

### ANR (Application Not Responding)
**Meaning:** A system dialog shown when the main thread is blocked too long, typically over five seconds for input events. Android kills the process if it stays unresponsive.
**Usage:** "The ANR trace shows the main thread waiting on a lock during startup."
**Related:** Main Thread, BroadcastReceiver Timeout, Choreographer, Profiler

### Choreographer
**Meaning:** The framework class scheduling work for the next vsync frame. It drives animations and reveals frame timing problems.
**Usage:** "Use Choreographer callbacks to measure frame times in the profiler."
**Related:** Main Thread, Jank, Vsync, Frame Metrics

### Jank
**Meaning:** Visible stutter caused by frames missing their vsync deadline. Jank usually comes from overdraw, expensive layout, or main-thread work.
**Usage:** "Profile the scroll view: there's jank every time the image decodes."
**Related:** Choreographer, Overdraw, Baseline Profile, Systrace

### ART (Android Runtime)
**Meaning:** The default runtime since Android 5.0 that compiles bytecode ahead of time or at runtime. ART manages execution, garbage collection, and AOT compilation.
**Usage:** "ART compiles hot methods ahead of time, so steady-state performance is better than Dalvik."
**Related:** Dalvik, AOT Compilation, Dex, Garbage Collection

### Dalvik
**Meaning:** The original Android virtual machine, replaced by ART as default in Android 5.0. Dalvik ran bytecode with a just-in-time compiler.
**Usage:** "Old crash stacks mention Dalvik, but every supported device now runs ART."
**Related:** ART, Dex, Bytecode, JIT

### Dex (Dalvik Executable)
**Meaning:** The bytecode format Android executes, packaged in .dex files inside the APK. The multi-dex limit historically constrained method counts.
**Usage:** "The build failed on the 64K method limit before we enabled multi-dex."
**Related:** APK, AAB, ART, ProGuard

### APK (Android Package)
**Meaning:** The self-contained Android application package containing code, resources, and manifest. An APK is what installs on a single device.
**Usage:** "Sideload the debug APK on the test phone to reproduce the crash."
**Related:** AAB, Split APK, Manifest, Signature

### AAB (Android App Bundle)
**Meaning:** Google Play's publishing format containing code and resources from which per-device APKs are generated. AABs enable dynamic delivery of feature modules.
**Usage:** "Upload the AAB; Play generates the right splits for each device."
**Related:** APK, Split APK, Dynamic Feature, Play Console

### Split APK
**Meaning:** An APK containing only the code and resources for a specific device configuration, such as ABI, density, or language. Splits reduce download size.
**Usage:** "The arm64 split is half the size of the universal APK."
**Related:** AAB, APK, ABI, Resource Shrinker

### ABI (Application Binary Interface)
**Meaning:** The CPU architecture ABI, such as arm64-v8a or x86_64, determining which native libraries an app can load. Mismatched ABIs cause install or load failures.
**Usage:** "Ship arm64-v8a only; the 32-bit ABI is dead on modern devices."
**Related:** NDK, Native Library, Split APK, Emulator Image

### NDK (Native Development Kit)
**Meaning:** Google's toolchain for building the native C/C++ parts of an app using JNI. The NDK provides headers, compilers, and packaging support.
**Usage:** "The codec lives in C++ via the NDK and is called through JNI."
**Related:** JNI, ABI, CMake, Native Library

### JNI (Java Native Interface)
**Meaning:** The bridge between Java/Kotlin code and native C/C++ code. JNI calls can be slow to cross and introduce crashes if references are mishandled.
**Usage:** "Keep JNI crossings batched; calling per pixel tanks performance."
**Related:** NDK, Native Library, Marshalling, Bridge

### WebView
**Meaning:** An embedded browser component rendering web content inside an app. WebViews share the app process unless isolated and have their own security surface.
**Usage:** "Load the help pages in a WebView instead of a custom browser tab."
**Related:** JavascriptInterface, Safe Browsing, Chromium, Deep Link

### Sandbox (App Sandboxing)
**Meaning:** Linux-based isolation giving each app its own user ID, private storage, and process. Sandboxing prevents apps from reading each other's private data.
**Usage:** "Sandboxing means another app can't read our private files even if it's installed."
**Related:** UID, Scoped Storage, SELinux, Permission

### UID (Linux User ID)
**Meaning:** The per-app Linux user ID assigned at install, typically starting at 10000. Shared UID was deprecated because it merged sandboxes.
**Usage:** "Both apps share a UID, so they effectively share one sandbox."
**Related:** Sandbox, SharedUserId, Permission, SELinux

### SELinux
**Meaning:** The mandatory access-control system enforcing policies between processes and files on Android. SELinux confines apps even beyond Unix permissions.
**Usage:** "SELinux denies the read even though the file permissions look open."
**Related:** Sandbox, UID, Enforcing Mode, Policy

### Permission Model
**Meaning:** Android's system for gating sensitive capabilities behind declared and granted permissions. Dangerous permissions also need a runtime grant on modern versions.
**Usage:** "Camera is a dangerous permission: ask at runtime with a rationale."
**Related:** Runtime Permission, Manifest, Normal Permission, Special Permission

### Runtime Permission
**Meaning:** A dangerous permission the user grants at runtime after install, starting with Android 6.0. Apps must handle denial and permanent denial gracefully.
**Usage:** "Check the runtime permission before opening the camera, and handle denial."
**Related:** Permission Model, Permission Denial, Rationale, Settings Intent

### Scoped Storage
**Meaning:** Android 10+ rules restricting direct file-path access, forcing apps toward MediaStore and app-specific directories. Legacy external storage access is phased out.
**Usage:** "Scoped storage broke direct path writes; switch to MediaStore inserts."
**Related:** MediaStore, Storage Access Framework, App-Specific Directory, Permission

### Storage Access Framework (SAF)
**Meaning:** The system picker framework letting users grant access to documents and folders without broad storage permission. Apps receive URI grants.
**Usage:** "Let the user pick the backup folder through SAF instead of requesting all-files access."
**Related:** Scoped Storage, URI Grant, DocumentFile, Picker

### App-Specific Directory
**Meaning:** Internal or external per-app storage that needs no permission and is removed on uninstall. Internal storage is private; external app-specific storage is visible via USB.
**Usage:** "Cache downloads in the app-specific directory so they vanish on uninstall."
**Related:** Internal Storage, External Storage, Scoped Storage, Cache Directory

### Internal Storage
**Meaning:** Private on-device storage inaccessible to other apps or the user without root. Files here are protected by the sandbox and UID.
**Usage:** "Keep tokens in internal storage, never on shared external storage."
**Related:** Sandbox, Keystore, EncryptedFile, SharedPreferences

### SharedPreferences
**Meaning:** A simple key-value store for small primitive settings, backed by XML files. It is not suitable for large or secret data without encryption.
**Usage:** "Store the theme flag in SharedPreferences, but keep the token in the Keystore."
**Related:** DataStore, EncryptedSharedPreferences, Internal Storage

### DataStore
**Meaning:** The modern replacement for SharedPreferences using coroutines and Flow, with Preferences and Proto variants. DataStore handles corruption and transactional updates.
**Usage:** "Migrate settings to DataStore so reads are async and type-safe."
**Related:** SharedPreferences, Proto DataStore, Flow, Preferences

### SQLite
**Meaning:** The embedded relational database Android ships for structured local storage. Room is the recommended abstraction over raw SQLite APIs. Cross-platform apps reach it through SQLDelight (KMP), Drift (Flutter) or op-sqlite (React Native).
**Usage:** "Cache articles in SQLite through Room so they survive offline."
**Related:** Room, Cursor, ContentProvider, Database Migration

### Room
**Meaning:** Android Jetpack's SQLite abstraction generating boilerplate-free DAOs and database code. Room adds compile-time SQL verification and migration support.
**Usage:** "Add the entity to Room and write a migration for the new column."
**Related:** SQLite, DAO, Entity, Migration

### WorkManager
**Meaning:** A Jetpack API scheduling deferrable background work that survives reboots and process death. Constraints such as network or charging can gate execution.
**Usage:** "Schedule the sync with WorkManager requiring an unmetered network."
**Related:** Service, JobScheduler, Foreground Service, Constraints

### Foreground Service
**Meaning:** A Service with a persistent notification that the system keeps alive for user-visible ongoing work. Android 12+ restricts starting them from the background.
**Usage:** "Run navigation as a foreground Service with its ongoing notification."
**Related:** Service, Notification, Background Start Restrictions, WorkManager

### Notification Channel
**Meaning:** A user-configurable category for notifications introduced in Android 8.0. Channels control importance, sound, and visibility per type.
**Usage:** "Create the alerts channel before posting anything, or the notification is dropped."
**Related:** Notification, Importance Level, PendingIntent, Toast

### Deep Link
**Meaning:** A URI that opens a specific screen in an app, optionally verified as an App Link. Deep links power push notifications, emails, and web-to-app flows.
**Usage:** "The email button sends a deep link straight to the order screen."
**Related:** Intent, App Link, URI, Navigation

### App Link (Verified Link)
**Meaning:** An HTTPS deep link whose domain ownership the app proves via assetlinks.json. Verified links open directly in the app without a chooser.
**Usage:** "Verify the App Link so our URLs skip the app chooser dialog."
**Related:** Deep Link, Digital Asset Links, Intent Filter, assetlinks.json

### Binder
**Meaning:** Android's inter-process communication mechanism kernel driver and user-space library. Binder carries calls and data between processes safely by identity.
**Usage:** "The call crosses Binder, so keep the payload small and parcelable."
**Related:** AIDL, IPC, Parcel, ServiceManager

### AIDL (Android Interface Definition Language)
**Meaning:** A language describing Binder interfaces that the build turns into proxies and stubs. AIDL defines cross-process service contracts.
**Usage:** "Define the player service in AIDL and generate the stub."
**Related:** Binder, IPC, Parcelable, Stub

### Parcel / Parcelable
**Meaning:** Android's serialization mechanism for passing objects across Binder. Parcelable is faster and smaller than Java serialization for IPC.
**Usage:** "Make the model Parcelable; Serializable bloats Binder transactions."
**Related:** Binder, AIDL, Bundle, Marshal

### Bundle
**Meaning:** A typed key-value map passed through Intents and lifecycle state. Bundles carry arguments between components and survive process death when saved.
**Usage:** "Pass the arguments in a Bundle so they restore after process death."
**Related:** Intent, SavedStateHandle, Parcelable, Arguments

### SavedState (Saved Instance State)
**Meaning:** State saved in a Bundle to restore UI after configuration changes or process death. SavedState survives death but not permanent removal of the screen.
**Usage:** "Save the draft text in savedState so rotation and killing don't lose it."
**Related:** Bundle, ViewModel, Process Death, SavedStateHandle

### Process Death
**Meaning:** The system killing an app process in the background to reclaim memory while the user is elsewhere. Returning restarts the process and restores saved state.
**Usage:** "Test process death with 'Don't keep activities': the form must restore."
**Related:** SavedState, Lifecycle, Low Memory Killer, Restoration

### Low Memory Killer (LMK)
**Meaning:** The kernel component killing cached processes under memory pressure, ranked by priority. Foreground processes are killed last.
**Usage:** "The LMK killed our background sync; move it to WorkManager with constraints."
**Related:** Process Death, OOM Adj Score, Memory Pressure, Cached Process

### ActivityManager / Task Stack
**Meaning:** The system service managing Activities, tasks, and back-stack navigation. Task affinity and launch modes shape how screens stack.
**Usage:** "Set singleTask launch mode so the deep link reuses the existing Activity."
**Related:** Activity, Back Stack, Launch Mode, Recents

### Launch Mode
**Meaning:** Rules governing whether a new Activity instance is created or an existing one reused. Standard, singleTop, singleTask, and singleInstance change stack behavior.
**Usage:** "singleTop stops duplicate detail screens stacking on rapid taps."
**Related:** Task Stack, Intent Flags, Activity, Back Stack

### Configuration Change
**Meaning:** A runtime change such as rotation, font scale, or dark mode requiring UI reload. Activities recreate unless they opt to handle the change manually.
**Usage:** "Rotation triggers a configuration change; the ViewModel keeps the state."
**Related:** Activity Recreation, ViewModel, Resources, Dark Mode

### Resources (res/)
**Meaning:** Non-code assets such as layouts, drawables, and strings packaged from res/ and selected by qualifiers. Resource qualifiers pick density, language, and orientation variants.
**Usage:** "Add the -land layout qualifier for the landscape variant."
**Related:** Qualifiers, Density, APK, aapt2

### Density / Screen Density (dpi)
**Meaning:** Screen pixel density classifying devices from mdpi to xxxhdpi. Drawable buckets let images scale correctly across screens.
**Usage:** "Ship xxhdpi drawables; mdpi-only assets look blurry on new phones."
**Related:** Resources, Qualifiers, Vector Drawable, Adaptive Icon

### Adaptive Icon
**Meaning:** An icon split into foreground and background layers that the launcher masks to device shapes. Adaptive icons standardize look across OEMs.
**Usage:** "Add an adaptive icon so every launcher shapes it consistently."
**Related:** Density, Resources, Launcher Icon, Monochrome Icon

### Gradient / Build Variants (Product Flavors)
**Meaning:** Build variants combining build type and product flavor dimensions, such as debug/free and release/paid. Variants swap source sets, manifests, and Gradle config.
**Usage:** "The dev flavor points at staging; the release flavor needs the real keys."
**Related:** Gradle, Build Type, Source Set, Manifest Merger

### AndroidX / Jetpack
**Meaning:** Google's library collection supporting modern Android development across API levels. Jetpack includes Lifecycle, Navigation, Room, WorkManager, and Compose.
**Usage:** "Use the Jetpack Navigation component instead of hand-rolled fragment transactions."
**Related:** Support Library, Lifecycle, Compose, Room

### Jetpack Compose
**Meaning:** Android's declarative UI toolkit building interfaces from composable functions. Compose manages state, recomposition, and Material theming in Kotlin.
**Usage:** "Rewrite the row as a Compose LazyColumn with stable keys."
**Related:** Recomposition, State Hoisting, Material3, View Interop

### Recomposition (Compose)
**Meaning:** Compose re-running composable functions when state they read changes. Unstable parameters or wide state reads cause wasteful recompositions.
**Usage:** "That lambda captures too much state, so the whole screen recomposes."
**Related:** Jetpack Compose, State Hoisting, Remember, Side Effect

### Emulator (Android Emulator)
**Meaning:** A virtual device running Android images on a developer machine, with configurable API level, ABI, and hardware profiles. Emulators support snapshots and hardware acceleration.
**Usage:** "Reproduce the crash on the API 34 emulator before blaming the device."
**Related:** AVD, System Image, ADB, Instrumentation Test

### ADB (Android Debug Bridge)
**Meaning:** The command-line tool communicating with devices and emulators for install, shell, logs, and port forwarding. ADB is the primary device control channel.
**Usage:** "Grab the logcat over ADB to see the crash stack."
**Related:** Logcat, Device, Emulator, Wireless Debugging

### Logcat
**Meaning:** Android's logging buffer collecting system and app logs. Logcat is filtered by tag, level, and package during debugging.
**Usage:** "Filter logcat by our tag at error level to find the failure."
**Related:** ADB, Logging, Timber, Crash Report

### Systrace / Perfetto
**Meaning:** Tracing tools capturing system-wide timing events for performance analysis. Perfetto is the successor collecting scheduler, graphics, and app slices.
**Usage:** "Take a Perfetto trace during scroll to find the long frame."
**Related:** Choreographer, Jank, Frame Metrics, Profiler

### Baseline Profile
**Meaning:** A profile of hot code paths compiled ahead of time at install to improve startup and frame timing. Baseline Profiles ship with the app or via Play delivery.
**Usage:** "Generate a Baseline Profile from the startup path benchmark."
**Related:** ART, AOT Compilation, Macrobenchmark, Startup

### APK Analyzer
**Meaning:** Android Studio tool inspecting APK contents, sizes, dex methods, and resources. It finds bloat from unused libraries and oversized assets.
**Usage:** "Run the APK Analyzer: the image folder is 40 MB of the size."
**Related:** APK, AAB, Shrinker, Dex

### R8 / ProGuard (Code Shrinking)
**Meaning:** R8 is the default optimizer shrinking, obfuscating, and optimizing bytecode for release builds. ProGuard rules keep reflection and JNI entry points.
**Usage:** "R8 stripped the class reflection needs; add a keep rule."
**Related:** Resource Shrinker, Obfuscation, Minify, Keep Rules

### Resource Shrinking
**Meaning:** Removal of unused resources in release builds, shrinking APK size. It requires code shrinking to determine what is reachable.
**Usage:** "Enable resource shrinking so unused drawables don't ship."
**Related:** R8, APK Size, AAB, Shrinking Mode

### Manifest Merger
**Meaning:** The build step merging library and flavor manifests into one final manifest. Conflicts are resolved with tools:replace and merge markers.
**Usage:** "The merger conflict is the library's exported flag; override it in our manifest."
**Related:** Manifest, Build Variants, Gradle, Library Manifest

### Exported Component
**Meaning:** A component other apps can start or bind to, declared with android:exported since Android 12. Exported components are an attack surface needing permission protection.
**Usage:** "That exported Activity takes untrusted extras: validate everything."
**Related:** Intent, Permission, Deep Link, Component Exposure

### Toast
**Meaning:** A brief floating message giving short feedback without interaction. Toasts are being displaced by snackbars and in-app banners for richer feedback.
**Usage:** "Replace the Toast with a Snackbar so the user can undo."
**Related:** Snackbar, Notification, Feedback, UI Message
