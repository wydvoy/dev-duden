# Android Core

### Activity
**Meaning:** A single screen in an Android app, the main entry point for user interaction. Activities are managed by the system and follow a lifecycle of creation, start, resume, pause, stop, and destroy.
**Usage:** "Move that settings screen into its own Activity so the back stack works."
**Related:** Fragment, Intent, Lifecycle, ActivityManager
**Plain:** One screen in an Android app where the user interacts. Android itself creates, pauses, resumes and destroys it as the user moves around or leaves the app.
**Simple:** In a messaging app, the chat list is one screen and the settings page is another; pressing Back from settings returns to the list.

### Fragment
**Meaning:** A reusable modular portion of an Activity's UI that has its own lifecycle. Fragments let a screen be composed of independent panels, especially on tablets.
**Usage:** "Split the detail pane into a Fragment so we can reuse it on phones and tablets."
**Related:** Activity, FragmentManager, ViewModel, Navigation Component
**Plain:** A reusable piece of a screen with its own life cycle. Several can sit side by side on one screen, such as a list and a detail panel on a tablet.
**Simple:** On a tablet, the email list sits left and the open email right; on a phone, that same email panel fills the screen alone.

### Service
**Meaning:** A component that runs long operations in the background without a user interface. Services can be started or bound and can keep running when the app goes to the background.
**Usage:** "Move the upload to a foreground Service so Android doesn't kill it mid-transfer."
**Related:** Foreground Service, BroadcastReceiver, WorkerManager, Intent
**Plain:** An app part that does long work in the background with no screen of its own, and can keep running when the user leaves the app.
**Simple:** You start uploading vacation photos, then switch to a game; the upload keeps going quietly behind it.

### BroadcastReceiver
**Meaning:** A component that responds to system-wide or app-wide broadcast announcements, such as low battery or connectivity changes. Receivers can be declared in the manifest or registered at runtime.
**Usage:** "Register a BroadcastReceiver for connectivity changes to pause downloads offline."
**Related:** Intent, Service, ContentProvider, Manifest
**Plain:** An app part that listens for announcements sent across the phone or app, such as low battery or the network changing, and reacts to them.
**Simple:** Wi-Fi drops on the bus, and the podcast app hears the news and pauses its downloads.

### ContentProvider
**Meaning:** An interface for sharing structured data between apps through a standardized API. It exposes data as tables queryable with URIs, cursors, and SQL-like operations.
**Usage:** "Expose only the profile fields through the ContentProvider, never raw database access."
**Related:** URI, Permission, Cursor, SQLite
**Plain:** A standard doorway one app opens so other apps can read or change its organized data, asked for like rows in a table, without touching its files directly.
**Simple:** A messaging app asks the Contacts app for names and numbers, getting a tidy list instead of rummaging through its private files.

### Intent
**Meaning:** A messaging object describing an operation to perform or a component to start. Intents connect Activities, Services, and BroadcastReceivers, explicitly by class or implicitly by action.
**Usage:** "Fire an implicit Intent so any gallery app can handle the image pick."
**Related:** IntentFilter, Activity, PendingIntent, Deep Link
**Plain:** A message object saying what should happen, like opening a screen or starting a task. It can name an exact target, or just describe the action and let a matching app respond.
**Simple:** You tap Share on a photo, and a list of apps pops up that can all handle sending a picture.

### Intent Filter
**Meaning:** A declaration of which implicit Intents a component can handle, matched by action, category, and data. The system uses filters to route intents to matching components.
**Usage:** "Add a VIEW intent filter so links to our domain open in the app."
**Related:** Intent, Deep Link, App Link, Manifest
**Plain:** A declaration listing which kinds of described requests an app part can handle, by action, type and data. Android uses it to route requests to matching apps.
**Simple:** A map app announces it can open addresses; tap an address in an email and the map app is offered.

### PendingIntent
**Meaning:** A token handed to another app granting it permission to start an Activity, Service, or broadcast as if the creator sent it. PendingIntents are commonly used in notifications.
**Usage:** "Make the notification's PendingIntent immutable so it can't be hijacked."
**Related:** Intent, Notification, BroadcastReceiver
**Plain:** A permission slip an app gives another app or the system, letting it later trigger one of the app's actions as if the app did it itself. Notifications commonly use them.
**Simple:** You tap a delivery notification; the phone uses a slip the shopping app left earlier to open its order screen.

### AndroidManifest.xml (Manifest)
**Meaning:** The XML file declaring an app's components, permissions, minimum SDK, and intent filters. The system reads it before the app process starts.
**Usage:** "Declare the new permission in the Manifest and describe why in the UI."
**Related:** Permission, Activity, Application class, Gradle
**Plain:** A file inside every Android app listing its screens and other parts, the permissions it needs, the oldest Android version it supports, and what requests it handles. Android reads it before the app runs.
**Simple:** Before opening a new app, the phone checks its label sheet: it has three screens and wants the camera.

### Application Class
**Meaning:** The optional base class instantiated before any component, used for app-wide initialization such as dependency injection setup. Most apps keep it minimal.
**Usage:** "Initialize analytics in the Application class, not inside the first Activity."
**Related:** Manifest, Activity, Dependency Injection, Lifecycle
**Plain:** An optional app-wide starting point created before any screen or other app part. It is used for one-time setup that the whole app needs.
**Simple:** Before the first menu appears, a game loads its sound settings once, so every screen afterwards can use them.

### ViewModel
**Meaning:** An Architecture Components class holding UI-related state that survives configuration changes. It separates presentation logic from Activities and Fragments.
**Usage:** "Move the screen state into the ViewModel so rotation doesn't wipe the form."
**Related:** Fragment, LiveData, StateFlow, Lifecycle
**Plain:** A class that holds a screen's data so it survives changes like rotating the phone, keeping display logic separate from the screen code itself.
**Simple:** You fill half a sign-up form, turn the phone sideways, and everything you typed is still there.

### LiveData
**Meaning:** An observable data holder that notifies active observers when its value changes and respects lifecycles. Often paired with ViewModel for UI updates.
**Usage:** "Observe the ViewModel's LiveData from the Fragment instead of polling."
**Related:** ViewModel, StateFlow, LifecycleOwner, Observer
**Plain:** A data container that tells screens watching it whenever its value changes, but only while those screens are actually visible and active.
**Simple:** A score changes in a sports app, and the open match screen updates by itself; a closed screen isn't bothered.

### StateFlow
**Meaning:** A Kotlin coroutines state holder emitting the current value and updates to collectors. It replaces LiveData in many coroutine-based architectures.
**Usage:** "Expose the screen state as a StateFlow and collect it in the UI."
**Related:** LiveData, Flow, ViewModel, Coroutine
**Plain:** A Kotlin data holder that always has a current value and sends every new value to whoever is collecting it. Many coroutine-based apps use it instead of LiveData.
**Simple:** A weather screen always shows the latest temperature; each new reading slides into place as it arrives.

### Coroutine (Kotlin Coroutine)
**Meaning:** Lightweight threads managed by Kotlin for asynchronous code written in sequential style. Dispatchers control whether work runs on main, IO, or default threads.
**Usage:** "Wrap the network call in a coroutine on the IO dispatcher."
**Related:** Suspend Function, Dispatcher, LifecycleScope, Flow
**Plain:** Lightweight background tasks in Kotlin that let waiting code be written top to bottom like normal code. Settings called dispatchers choose which kind of thread runs each piece.
**Simple:** Your app asks a server for messages, waits without freezing the screen, then shows them, all written as simple steps in order.

### Suspend Function
**Meaning:** A Kotlin function that can pause and resume without blocking a thread. It marks asynchronous work that should be called from a coroutine.
**Usage:** "Mark the repository call suspend so the caller handles cancellation cleanly."
**Related:** Coroutine, Flow, Cancellation, Dispatcher
**Plain:** A Kotlin function that can pause while waiting and resume later without tying up a thread. It must be called from a coroutine (a lightweight background task).
**Simple:** A recipe step says 'wait for the water to boil'; the cook chops vegetables meanwhile, then returns to that exact step.

### Main Thread (UI Thread)
**Meaning:** The thread every Android app starts with, responsible for drawing and handling input. Blocking it causes jank or an ANR dialog.
**Usage:** "That database query on the main thread is why the list stutters."
**Related:** ANR, Choreographer, Dispatcher, Handler
**Plain:** The one line of work every Android app starts with, which draws the screen and handles taps. If something slow runs on it, the app stutters or freezes.
**Simple:** An app loads a huge file right when you scroll, and the list freezes until the loading finishes.

### ANR (Application Not Responding)
**Meaning:** A system dialog shown when the main thread is blocked too long, typically over five seconds for input events. Android kills the process if it stays unresponsive.
**Usage:** "The ANR trace shows the main thread waiting on a lock during startup."
**Related:** Main Thread, BroadcastReceiver Timeout, Choreographer, Profiler
**Plain:** A warning box Android shows when an app's main line of work is stuck too long, such as not responding to a tap. If it stays stuck, Android may close the app.
**Simple:** You tap a button, nothing happens, and a box appears saying the app isn't responding, with Wait or Close.

### Choreographer
**Meaning:** The framework class scheduling work for the next vsync frame. It drives animations and reveals frame timing problems.
**Usage:** "Use Choreographer callbacks to measure frame times in the profiler."
**Related:** Main Thread, Jank, Vsync, Frame Metrics
**Plain:** The part of Android that lines up work to happen right before the next screen refresh. It drives animations and helps reveal when frames arrive late.
**Simple:** Like a conductor counting beats, it tells each animation exactly when to move so every step lands on the next screen refresh.

### Jank
**Meaning:** Visible stutter caused by frames missing their vsync deadline. Jank usually comes from overdraw, expensive layout, or main-thread work.
**Usage:** "Profile the scroll view: there's jank every time the image decodes."
**Related:** Choreographer, Overdraw, Baseline Profile, Systrace
**Plain:** Visible stutter that happens when the app fails to finish drawing a frame before the screen refreshes, often because of heavy drawing or slow work on the main thread.
**Simple:** You scroll a photo feed, and the list hiccups and jumps each time a new picture loads.

### ART (Android Runtime)
**Meaning:** The default runtime since Android 5.0 that compiles bytecode ahead of time or at runtime. ART manages execution, garbage collection, and AOT compilation.
**Usage:** "ART compiles hot methods ahead of time, so steady-state performance is better than Dalvik."
**Related:** Dalvik, AOT Compilation, Dex, Garbage Collection
**Plain:** The program that runs app code on Android since version 5.0. It turns app code into the phone's own instructions, either at install or while running, and cleans up unused memory.
**Simple:** You install an app, and the phone translates it into its own language ahead of time, so it opens faster later.

### Dalvik
**Meaning:** The original Android virtual machine, replaced by ART as default in Android 5.0. Dalvik ran bytecode with a just-in-time compiler.
**Usage:** "Old crash stacks mention Dalvik, but every supported device now runs ART."
**Related:** ART, Dex, Bytecode, JIT
**Plain:** The original program that ran app code on Android, replaced by ART in Android 5.0. Dalvik translated app code into the phone's instructions while the app was running.
**Simple:** Older phones translated each app's instructions on the fly while you used it, like a live interpreter at a meeting.

### Dex (Dalvik Executable)
**Meaning:** The bytecode format Android executes, packaged in .dex files inside the APK. The multi-dex limit historically constrained method counts.
**Usage:** "The build failed on the 64K method limit before we enabled multi-dex."
**Related:** APK, AAB, ART, ProGuard
**Plain:** The format of compiled app code that Android runs, stored as .dex files inside the app package. Each file can only hold a limited number of methods (named chunks of code), so large apps need several.
**Simple:** A huge app's instructions don't fit in one notebook, so they are split across several notebooks inside the package.

### APK (Android Package)
**Meaning:** The self-contained Android application package containing code, resources, and manifest. An APK is what installs on a single device.
**Usage:** "Sideload the debug APK on the test phone to reproduce the crash."
**Related:** AAB, Split APK, Manifest, Signature
**Plain:** The single file that holds an Android app's code, images, text and manifest, ready to install on one device.
**Simple:** A friend sends you a game file; you tap it, and the game installs on your phone.

### AAB (Android App Bundle)
**Meaning:** Google Play's publishing format containing code and resources from which per-device APKs are generated. AABs enable dynamic delivery of feature modules.
**Usage:** "Upload the AAB; Play generates the right splits for each device."
**Related:** APK, Split APK, Dynamic Feature, Play Console
**Plain:** The format developers upload to Google Play. Play builds a smaller custom app file from it for each device and can deliver extra features later.
**Simple:** A developer uploads one bundle; your phone downloads only the pieces for its screen and language, not everyone's.

### Split APK
**Meaning:** An APK containing only the code and resources for a specific device configuration, such as ABI, density, or language. Splits reduce download size.
**Usage:** "The arm64 split is half the size of the universal APK."
**Related:** AAB, APK, ABI, Resource Shrinker
**Plain:** An app file holding only the code and images needed for one kind of device, such as one processor type, screen sharpness or language, making downloads smaller.
**Simple:** Your phone downloads only the English text and sharp-screen images, skipping the French text and blurry-screen pictures.

### ABI (Application Binary Interface)
**Meaning:** The CPU architecture ABI, such as arm64-v8a or x86_64, determining which native libraries an app can load. Mismatched ABIs cause install or load failures.
**Usage:** "Ship arm64-v8a only; the 32-bit ABI is dead on modern devices."
**Related:** NDK, Native Library, Split APK, Emulator Image
**Plain:** The type of phone processor, such as arm64-v8a or x86_64, which decides which pre-built native code an app can load. If they don't match, installing or loading fails.
**Simple:** A game includes parts built only for one chip type; on a phone with a different chip, it refuses to install.

### NDK (Native Development Kit)
**Meaning:** Google's toolchain for building the native C/C++ parts of an app using JNI. The NDK provides headers, compilers, and packaging support.
**Usage:** "The codec lives in C++ via the NDK and is called through JNI."
**Related:** JNI, ABI, CMake, Native Library
**Plain:** Google's set of tools for building the parts of an Android app written in C or C++. It supplies the compilers and packaging, and connects to Kotlin or Java through JNI.
**Simple:** A photo app writes its fast image filter in C++, then packs it into the app alongside the regular code.

### JNI (Java Native Interface)
**Meaning:** The bridge between Java/Kotlin code and native C/C++ code. JNI calls can be slow to cross and introduce crashes if references are mishandled.
**Usage:** "Keep JNI crossings batched; calling per pixel tanks performance."
**Related:** NDK, Native Library, Marshalling, Bridge
**Plain:** The bridge that lets Java or Kotlin code call C or C++ code, and back. Each crossing has a cost, and mishandled references across it can crash the app.
**Simple:** An app calls its C++ photo filter once per photo, not once per dot, because each trip across the bridge costs time.

### WebView
**Meaning:** An embedded browser component rendering web content inside an app. WebViews share the app process unless isolated and have their own security surface.
**Usage:** "Load the help pages in a WebView instead of a custom browser tab."
**Related:** JavascriptInterface, Safe Browsing, Chromium, Deep Link
**Plain:** A built-in web page viewer placed inside an app to show web content. It runs inside the app itself unless isolated, so it brings its own security concerns.
**Simple:** A shopping app shows its help pages inside the app, like a mini browser window, without opening Chrome.

### Sandbox (App Sandboxing)
**Meaning:** Linux-based isolation giving each app its own user ID, private storage, and process. Sandboxing prevents apps from reading each other's private data.
**Usage:** "Sandboxing means another app can't read our private files even if it's installed."
**Related:** UID, Scoped Storage, SELinux, Permission
**Plain:** Android gives each app its own user identity, private storage and separate process, so one app cannot read another app's private data.
**Simple:** Your diary app and a game sit on the same phone, but the game can't peek at your diary entries.

### UID (Linux User ID)
**Meaning:** The per-app Linux user ID assigned at install, typically starting at 10000. Shared UID was deprecated because it merged sandboxes.
**Usage:** "Both apps share a UID, so they effectively share one sandbox."
**Related:** Sandbox, SharedUserId, Permission, SELinux
**Plain:** A number Android gives each app at install, used as its user identity to keep its files private. Letting two apps share one number merged their protections, so that option was retired.
**Simple:** Each app gets its own locker number; two apps sharing one number would open each other's locker.

### SELinux
**Meaning:** The mandatory access-control system enforcing policies between processes and files on Android. SELinux confines apps even beyond Unix permissions.
**Usage:** "SELinux denies the read even though the file permissions look open."
**Related:** Sandbox, UID, Enforcing Mode, Policy
**Plain:** A set of strict, enforced rules deciding which programs may touch which files and other programs on Android, applied even when regular file permissions would allow access.
**Simple:** A door looks unlocked, but a guard still stops an app because the building's rulebook says that app can't enter that room.

### Permission Model
**Meaning:** Android's system for gating sensitive capabilities behind declared and granted permissions. Dangerous permissions also need a runtime grant on modern versions.
**Usage:** "Camera is a dangerous permission: ask at runtime with a rationale."
**Related:** Runtime Permission, Manifest, Normal Permission, Special Permission
**Plain:** Android's system that blocks sensitive features, like camera or location, unless the app declares it needs them and is granted access. Risky permissions also need the user's approval while the app runs.
**Simple:** A photo app must list the camera in its paperwork, and you still get asked 'Allow camera?' the first time.

### Runtime Permission
**Meaning:** A dangerous permission the user grants at runtime after install, starting with Android 6.0. Apps must handle denial and permanent denial gracefully.
**Usage:** "Check the runtime permission before opening the camera, and handle denial."
**Related:** Permission Model, Permission Denial, Rationale, Settings Intent
**Plain:** A sensitive permission the user approves while using the app, not at install, starting with Android 6.0. Apps must keep working sensibly when the user says no, or says never ask again.
**Simple:** You open a scanner app; it asks 'Allow camera?' You tap Deny, and it offers to pick a saved photo instead.

### Scoped Storage
**Meaning:** Android 10+ rules restricting direct file-path access, forcing apps toward MediaStore and app-specific directories. Legacy external storage access is phased out.
**Usage:** "Scoped storage broke direct path writes; switch to MediaStore inserts."
**Related:** MediaStore, Storage Access Framework, App-Specific Directory, Permission
**Plain:** Rules since Android 10 that stop apps from freely reading and writing anywhere in shared storage. Apps use their own folders or the system's media collection instead.
**Simple:** A photo editor can save to your Pictures collection and its own folder, but can't wander through every file on your phone.

### Storage Access Framework (SAF)
**Meaning:** The system picker framework letting users grant access to documents and folders without broad storage permission. Apps receive URI grants.
**Usage:** "Let the user pick the backup folder through SAF instead of requesting all-files access."
**Related:** Scoped Storage, URI Grant, DocumentFile, Picker
**Plain:** A system file picker that lets the user hand an app access to specific files or folders they choose, without giving it broad access to all storage.
**Simple:** A notes app asks where to save backups; you pick one folder, and the app can touch only that folder.

### App-Specific Directory
**Meaning:** Internal or external per-app storage that needs no permission and is removed on uninstall. Internal storage is private; external app-specific storage is visible via USB.
**Usage:** "Cache downloads in the app-specific directory so they vanish on uninstall."
**Related:** Internal Storage, External Storage, Scoped Storage, Cache Directory
**Plain:** Storage space belonging to one app that needs no permission and is deleted when the app is uninstalled. The internal kind is private; the external kind can be seen over a USB cable.
**Simple:** A podcast app stores downloaded episodes in its own folder; uninstall the app and those episodes disappear too.

### Internal Storage
**Meaning:** Private on-device storage inaccessible to other apps or the user without root. Files here are protected by the sandbox and UID.
**Usage:** "Keep tokens in internal storage, never on shared external storage."
**Related:** Sandbox, Keystore, EncryptedFile, SharedPreferences
**Plain:** Private storage on the device that other apps and the user cannot open without special administrator access. The app's own identity and sandbox protect it.
**Simple:** A banking app keeps your sign-in pass in its private drawer, where no other app on the phone can reach it.

### SharedPreferences
**Meaning:** A simple key-value store for small primitive settings, backed by XML files. It is not suitable for large or secret data without encryption.
**Usage:** "Store the theme flag in SharedPreferences, but keep the token in the Keystore."
**Related:** DataStore, EncryptedSharedPreferences, Internal Storage
**Plain:** A simple store of small named settings, like on/off switches or numbers, saved in files. It is not meant for large data, or secrets unless they are encrypted.
**Simple:** A game remembers that you chose dark mode and turned the music off, and it's still that way next time.

### DataStore
**Meaning:** The modern replacement for SharedPreferences using coroutines and Flow, with Preferences and Proto variants. DataStore handles corruption and transactional updates.
**Usage:** "Migrate settings to DataStore so reads are async and type-safe."
**Related:** SharedPreferences, Proto DataStore, Flow, Preferences
**Plain:** The modern replacement for SharedPreferences for saving settings. It reads and writes in the background, guards against corrupted files, and applies each update completely or not at all.
**Simple:** You change your app's language setting while it's busy; the change saves fully in the background, never half-written.

### SQLite
**Meaning:** The embedded relational database Android ships for structured local storage. Room is the recommended abstraction over raw SQLite APIs. Cross-platform apps reach it through SQLDelight (KMP), Drift (Flutter) or op-sqlite (React Native).
**Usage:** "Cache articles in SQLite through Room so they survive offline."
**Related:** Room, Cursor, ContentProvider, Database Migration
**Plain:** A small database built into Android for storing organized data in tables on the device. Developers usually use Room on top of it, and cross-platform apps reach it through other libraries.
**Simple:** A recipe app saves hundreds of recipes in tidy tables on your phone, so you can search them without internet.

### Room
**Meaning:** Android Jetpack's SQLite abstraction generating boilerplate-free DAOs and database code. Room adds compile-time SQL verification and migration support.
**Usage:** "Add the entity to Room and write a migration for the new column."
**Related:** SQLite, DAO, Entity, Migration
**Plain:** A Jetpack library on top of SQLite that writes the repetitive database code for you. It checks database queries while building the app and helps move data when the table layout changes.
**Simple:** A to-do app adds a 'due date' column; the library checks the change and moves old tasks over safely.

### WorkManager
**Meaning:** A Jetpack API scheduling deferrable background work that survives reboots and process death. Constraints such as network or charging can gate execution.
**Usage:** "Schedule the sync with WorkManager requiring an unmetered network."
**Related:** Service, JobScheduler, Foreground Service, Constraints
**Plain:** A Jetpack tool for scheduling background jobs that can wait, and that still run after restarts or the app being closed. Jobs can wait for conditions like Wi-Fi or charging.
**Simple:** Your photo backup waits until the phone is charging on home Wi-Fi, even if you restarted it overnight.

### Foreground Service
**Meaning:** A Service with a persistent notification that the system keeps alive for user-visible ongoing work. Android 12+ restricts starting them from the background.
**Usage:** "Run navigation as a foreground Service with its ongoing notification."
**Related:** Service, Notification, Background Start Restrictions, WorkManager
**Plain:** A background task that shows an ongoing notification, so Android keeps it running because the user can see it working. Android 12 and later limit starting one from the background.
**Simple:** A map app keeps giving directions with a notification stuck in your shade while you're using music instead.

### Notification Channel
**Meaning:** A user-configurable category for notifications introduced in Android 8.0. Channels control importance, sound, and visibility per type.
**Usage:** "Create the alerts channel before posting anything, or the notification is dropped."
**Related:** Notification, Importance Level, PendingIntent, Toast
**Plain:** A category of notifications an app defines, introduced in Android 8.0. The user can control each category's importance, sound and visibility separately.
**Simple:** In a shopping app's settings you keep 'Order shipped' alerts loud but silence 'Deals' alerts completely.

### Deep Link
**Meaning:** A URI that opens a specific screen in an app, optionally verified as an App Link. Deep links power push notifications, emails, and web-to-app flows.
**Usage:** "The email button sends a deep link straight to the order screen."
**Related:** Intent, App Link, URI, Navigation
**Plain:** A web-style address that opens a specific screen inside an app instead of its home screen. Notifications, emails and websites use them to send people straight to content.
**Simple:** You tap 'Track order' in an email, and the shop app opens directly on that order's page.

### App Link (Verified Link)
**Meaning:** An HTTPS deep link whose domain ownership the app proves via assetlinks.json. Verified links open directly in the app without a chooser.
**Usage:** "Verify the App Link so our URLs skip the app chooser dialog."
**Related:** Deep Link, Digital Asset Links, Intent Filter, assetlinks.json
**Plain:** A web link starting with https whose website owner proves the app belongs to them through a file on the site. Then the link opens straight in the app, without asking which app to use.
**Simple:** Tap a link to a store's website, and the store's own app opens instantly, with no 'Open with…' question.

### Binder
**Meaning:** Android's inter-process communication mechanism kernel driver and user-space library. Binder carries calls and data between processes safely by identity.
**Usage:** "The call crosses Binder, so keep the payload small and parcelable."
**Related:** AIDL, IPC, Parcel, ServiceManager
**Plain:** Android's system for passing calls and data between separate running programs. It also tells the receiver exactly who is calling.
**Simple:** A music app asks the phone's audio system to lower volume; a courier carries the request and shows the sender's ID badge.

### AIDL (Android Interface Definition Language)
**Meaning:** A language describing Binder interfaces that the build turns into proxies and stubs. AIDL defines cross-process service contracts.
**Usage:** "Define the player service in AIDL and generate the stub."
**Related:** Binder, IPC, Parcelable, Stub
**Plain:** A simple language for describing what calls one program can make to another. The build turns that description into ready-made code for both sides.
**Simple:** Two apps agree on a written menu of requests, like 'play' and 'pause', and the build prints matching order forms for both.

### Parcel / Parcelable
**Meaning:** Android's serialization mechanism for passing objects across Binder. Parcelable is faster and smaller than Java serialization for IPC.
**Usage:** "Make the model Parcelable; Serializable bloats Binder transactions."
**Related:** Binder, AIDL, Bundle, Marshal
**Plain:** Android's way of packing an object into a flat bundle of data so it can be sent to another program, then unpacked. It is faster and smaller than Java's general method.
**Simple:** An app flattens a contact card into a tidy envelope, sends it to another app, which unfolds it back into the card.

### Bundle
**Meaning:** A typed key-value map passed through Intents and lifecycle state. Bundles carry arguments between components and survive process death when saved.
**Usage:** "Pass the arguments in a Bundle so they restore after process death."
**Related:** Intent, SavedStateHandle, Parcelable, Arguments
**Plain:** A map of named values with fixed types, passed between app screens and parts. If saved, it can bring values back after Android closes the app in the background.
**Simple:** A shop app passes 'product = blue shoes' to the details screen, which opens showing those shoes.

### SavedState (Saved Instance State)
**Meaning:** State saved in a Bundle to restore UI after configuration changes or process death. SavedState survives death but not permanent removal of the screen.
**Usage:** "Save the draft text in savedState so rotation and killing don't lose it."
**Related:** Bundle, ViewModel, Process Death, SavedStateHandle
**Plain:** Small bits of screen data saved in a Bundle so the screen can rebuild itself after rotation or after Android closes the app in the background. It is discarded when the user closes the screen for good.
**Simple:** You type half a message, switch apps for an hour, come back, and your unfinished words are still in the box.

### Process Death
**Meaning:** The system killing an app process in the background to reclaim memory while the user is elsewhere. Returning restarts the process and restores saved state.
**Usage:** "Test process death with 'Don't keep activities': the form must restore."
**Related:** SavedState, Lifecycle, Low Memory Killer, Restoration
**Plain:** Android shuts down an app running in the background to free memory while the user is elsewhere. When the user returns, the app restarts and restores whatever it saved.
**Simple:** You leave a game for a long video; coming back, it reloads briefly but returns you to your saved level.

### Low Memory Killer (LMK)
**Meaning:** The kernel component killing cached processes under memory pressure, ranked by priority. Foreground processes are killed last.
**Usage:** "The LMK killed our background sync; move it to WorkManager with constraints."
**Related:** Process Death, OOM Adj Score, Memory Pressure, Cached Process
**Plain:** A part of the core of Android that closes cached background apps when memory runs low, choosing by priority. The app on screen is closed last.
**Simple:** Memory gets tight, and the phone quietly closes the app you used yesterday, leaving the one you're using alone.

### ActivityManager / Task Stack
**Meaning:** The system service managing Activities, tasks, and back-stack navigation. Task affinity and launch modes shape how screens stack.
**Usage:** "Set singleTask launch mode so the deep link reuses the existing Activity."
**Related:** Activity, Back Stack, Launch Mode, Recents
**Plain:** The system service that keeps track of screens, groups of screens called tasks, and the Back button order. Rules about which task a screen belongs to, and how it launches, shape the stack.
**Simple:** You open a link from email into a browser; pressing Back walks you through the stack to the email again.

### Launch Mode
**Meaning:** Rules governing whether a new Activity instance is created or an existing one reused. Standard, singleTop, singleTask, and singleInstance change stack behavior.
**Usage:** "singleTop stops duplicate detail screens stacking on rapid taps."
**Related:** Task Stack, Intent Flags, Activity, Back Stack
**Plain:** Rules deciding whether opening a screen creates a new copy of it or reuses one already open. Different modes change how screens stack for the Back button.
**Simple:** Tap a chat notification three times; instead of three copies of the chat, the same chat screen comes forward.

### Configuration Change
**Meaning:** A runtime change such as rotation, font scale, or dark mode requiring UI reload. Activities recreate unless they opt to handle the change manually.
**Usage:** "Rotation triggers a configuration change; the ViewModel keeps the state."
**Related:** Activity Recreation, ViewModel, Resources, Dark Mode
**Plain:** A change while the app runs, like rotating the phone, resizing text or switching dark mode, that needs the screen reloaded. Screens are rebuilt unless the app handles the change itself.
**Simple:** You switch on dark mode, and the open app redraws itself in dark colors right away.

### Resources (res/)
**Meaning:** Non-code assets such as layouts, drawables, and strings packaged from res/ and selected by qualifiers. Resource qualifiers pick density, language, and orientation variants.
**Usage:** "Add the -land layout qualifier for the landscape variant."
**Related:** Qualifiers, Density, APK, aapt2
**Plain:** Things in an app that aren't code, such as layouts, images and text, kept in the res/ folder. Android picks the right version by screen sharpness, language or orientation.
**Simple:** Your phone is set to Spanish, so the app shows its Spanish button labels instead of the English ones.

### Density / Screen Density (dpi)
**Meaning:** Screen pixel density classifying devices from mdpi to xxxhdpi. Drawable buckets let images scale correctly across screens.
**Usage:** "Ship xxhdpi drawables; mdpi-only assets look blurry on new phones."
**Related:** Resources, Qualifiers, Vector Drawable, Adaptive Icon
**Plain:** How many pixels a screen packs into each inch, grouped into levels from mdpi to xxxhdpi. Apps provide images for each level so they look the right size everywhere.
**Simple:** The same app icon looks crisp on a sharp new phone and an old cheap one, because each gets its own picture.

### Adaptive Icon
**Meaning:** An icon split into foreground and background layers that the launcher masks to device shapes. Adaptive icons standardize look across OEMs.
**Usage:** "Add an adaptive icon so every launcher shapes it consistently."
**Related:** Density, Resources, Launcher Icon, Monochrome Icon
**Plain:** An app icon made of a front layer and a back layer, which the home screen cuts into its own shape, so icons look consistent across phone brands.
**Simple:** On one phone every icon is a circle, on another every icon is a rounded square, all from the same two layers.

### Gradient / Build Variants (Product Flavors)
**Meaning:** Build variants combining build type and product flavor dimensions, such as debug/free and release/paid. Variants swap source sets, manifests, and Gradle config.
**Usage:** "The dev flavor points at staging; the release flavor needs the real keys."
**Related:** Gradle, Build Type, Source Set, Manifest Merger
**Plain:** Different versions of an app built from one project by combining a build type, like debug or release, with a flavor, like free or paid. Each can swap code, settings and manifest.
**Simple:** From one project, a developer builds a free version with ads and a paid version without them.

### AndroidX / Jetpack
**Meaning:** Google's library collection supporting modern Android development across API levels. Jetpack includes Lifecycle, Navigation, Room, WorkManager, and Compose.
**Usage:** "Use the Jetpack Navigation component instead of hand-rolled fragment transactions."
**Related:** Support Library, Lifecycle, Compose, Room
**Plain:** Google's collection of Android libraries that work the same across many Android versions. It includes tools for screen life cycles, navigation, databases, background work and Compose.
**Simple:** A developer grabs ready-made building blocks for saving data and moving between screens instead of building each from scratch.

### Jetpack Compose
**Meaning:** Android's declarative UI toolkit building interfaces from composable functions. Compose manages state, recomposition, and Material theming in Kotlin.
**Usage:** "Rewrite the row as a Compose LazyColumn with stable keys."
**Related:** Recomposition, State Hoisting, Material3, View Interop
**Plain:** Android's toolkit for building screens by describing what should appear for the current data, written as Kotlin functions. It redraws parts automatically when that data changes.
**Simple:** A developer writes 'show the cart count'; when you add a shoe, the number on screen updates by itself.

### Recomposition (Compose)
**Meaning:** Compose re-running composable functions when state they read changes. Unstable parameters or wide state reads cause wasteful recompositions.
**Usage:** "That lambda captures too much state, so the whole screen recomposes."
**Related:** Jetpack Compose, State Hoisting, Remember, Side Effect
**Plain:** Compose re-runs the screen-describing functions that read some data when that data changes. Poorly organized data can make it redraw far more than needed.
**Simple:** You tap a like button; only the heart and count redraw, not the whole feed.

### Emulator (Android Emulator)
**Meaning:** A virtual device running Android images on a developer machine, with configurable API level, ABI, and hardware profiles. Emulators support snapshots and hardware acceleration.
**Usage:** "Reproduce the crash on the API 34 emulator before blaming the device."
**Related:** AVD, System Image, ADB, Instrumentation Test
**Plain:** A pretend Android phone running on a developer's computer, set up with any Android version, chip type or hardware. It can save snapshots and use the computer's hardware to run faster.
**Simple:** A developer tests an app on a fake phone in a window on their laptop, then switches it to an older Android version.

### ADB (Android Debug Bridge)
**Meaning:** The command-line tool communicating with devices and emulators for install, shell, logs, and port forwarding. ADB is the primary device control channel.
**Usage:** "Grab the logcat over ADB to see the crash stack."
**Related:** Logcat, Device, Emulator, Wireless Debugging
**Plain:** A command-line tool that talks to a connected phone or pretend phone to install apps, run commands, read logs and pass network traffic through. It is the main way developers control devices.
**Simple:** A developer plugs in their phone, types one line on the laptop, and the new app version appears on the phone.

### Logcat
**Meaning:** Android's logging buffer collecting system and app logs. Logcat is filtered by tag, level, and package during debugging.
**Usage:** "Filter logcat by our tag at error level to find the failure."
**Related:** ADB, Logging, Timber, Crash Report
**Plain:** Android's running record of messages from the system and apps. Developers filter it by label, importance and app while tracking down problems.
**Simple:** An app crashes; the developer scrolls a running list of messages and finds the red line saying exactly where it broke.

### Systrace / Perfetto
**Meaning:** Tracing tools capturing system-wide timing events for performance analysis. Perfetto is the successor collecting scheduler, graphics, and app slices.
**Usage:** "Take a Perfetto trace during scroll to find the long frame."
**Related:** Choreographer, Jank, Frame Metrics, Profiler
**Plain:** Tools that record the timing of everything happening across the phone to find slowdowns. Perfetto, the newer one, records what the processor, graphics and app were each doing.
**Simple:** A developer records three seconds of scrolling and sees a timeline showing the exact moment image loading blocked drawing.

### Baseline Profile
**Meaning:** A profile of hot code paths compiled ahead of time at install to improve startup and frame timing. Baseline Profiles ship with the app or via Play delivery.
**Usage:** "Generate a Baseline Profile from the startup path benchmark."
**Related:** ART, AOT Compilation, Macrobenchmark, Startup
**Plain:** A list of the app's most-used code that gets translated ahead of time at install, so the app starts faster and animates more smoothly. It ships with the app or through Play.
**Simple:** An app arrives with notes saying which parts run first, so the phone prepares those parts during install.

### APK Analyzer
**Meaning:** Android Studio tool inspecting APK contents, sizes, dex methods, and resources. It finds bloat from unused libraries and oversized assets.
**Usage:** "Run the APK Analyzer: the image folder is 40 MB of the size."
**Related:** APK, AAB, Shrinker, Dex
**Plain:** An Android Studio tool that opens an app file to show what's inside: file sizes, code and images. It helps find unused libraries and oversized pictures.
**Simple:** A developer opens their app file and discovers one forgotten background image takes up half the download.

### R8 / ProGuard (Code Shrinking)
**Meaning:** R8 is the default optimizer shrinking, obfuscating, and optimizing bytecode for release builds. ProGuard rules keep reflection and JNI entry points.
**Usage:** "R8 stripped the class reflection needs; add a keep rule."
**Related:** Resource Shrinker, Obfuscation, Minify, Keep Rules
**Plain:** R8 shrinks app code for release by removing unused parts, renaming things to short meaningless names, and tidying the rest. Rules tell it what to keep because it's reached in hidden ways.
**Simple:** Before publishing, a tool strips unused pages from a game's code and renames 'playerHealth' to 'a', making the download smaller.

### Resource Shrinking
**Meaning:** Removal of unused resources in release builds, shrinking APK size. It requires code shrinking to determine what is reachable.
**Usage:** "Enable resource shrinking so unused drawables don't ship."
**Related:** R8, APK Size, AAB, Shrinking Mode
**Plain:** Removing unused images, layouts and other non-code files from release builds to make the app smaller. It needs code shrinking first to know what is still used.
**Simple:** After unused code is cut, the build also throws out the pictures only that code ever showed.

### Manifest Merger
**Meaning:** The build step merging library and flavor manifests into one final manifest. Conflicts are resolved with tools:replace and merge markers.
**Usage:** "The merger conflict is the library's exported flag; override it in our manifest."
**Related:** Manifest, Build Variants, Gradle, Library Manifest
**Plain:** A build step that combines the manifests from the app, its libraries and its versions into one final manifest. Special markers settle conflicts between them.
**Simple:** Three ingredient lists from different cooks get combined into one recipe card, with notes deciding whose salt amount wins.

### Exported Component
**Meaning:** A component other apps can start or bind to, declared with android:exported since Android 12. Exported components are an attack surface needing permission protection.
**Usage:** "That exported Activity takes untrusted extras: validate everything."
**Related:** Intent, Permission, Deep Link, Component Exposure
**Plain:** An app part that other apps are allowed to start or connect to, marked as such since Android 12. Because outsiders can reach it, it should be protected with permissions.
**Simple:** A taxi app lets other apps open its booking screen, but checks a permission so random apps can't misuse it.

### Toast
**Meaning:** A brief floating message giving short feedback without interaction. Toasts are being displaced by snackbars and in-app banners for richer feedback.
**Usage:** "Replace the Toast with a Snackbar so the user can undo."
**Related:** Snackbar, Notification, Feedback, UI Message
**Plain:** A short message that briefly floats on screen and disappears without needing a tap. Apps increasingly use richer banners or snackbars instead.
**Simple:** You save a photo, and 'Saved to gallery' floats up at the bottom for a moment, then fades.

### Activity lifecycle (onCreate, onStart, onResume, onPause, onStop, onDestroy)
**Meaning:** The sequence of callbacks Android invokes on an Activity as it is created, becomes visible, gains or loses focus, goes to the background and is destroyed. Apps use them to acquire and release resources and save state.
**Usage:** "Release the camera in onPause, or the next app won't be able to open it."
**Related:** Activity, Configuration Change, SavedState (Saved Instance State), Process Death
**Plain:** The fixed series of stages an Android screen goes through as it opens, appears, gets hidden and closes, with a chance for the app to react at each step.
**Simple:** A shop opening, unlocking doors, closing for lunch, then locking up for the night.

### RecyclerView Adapter (Adapter)
**Meaning:** The Android class that connects a data set to a RecyclerView, creating ViewHolders for item views and binding data to them as items scroll into view. ListAdapter with DiffUtil computes minimal updates when the data changes.
**Usage:** "Use a ListAdapter with DiffUtil so only the changed rows rebind."
**Related:** RecyclerView, View, ViewModel, Jetpack Compose
**Plain:** The piece of an Android app that takes a list of data and fills in each row on screen as you scroll.
**Simple:** A waiter taking dishes from the kitchen and placing each on the right table.

### Android Studio
**Meaning:** The official IDE for Android development, built on IntelliJ IDEA, with Gradle build integration, layout and Compose previews, an emulator manager, profilers and debugging tools.
**Usage:** "Open the Profiler in Android Studio and look at memory during the scroll."
**Related:** IDE (integrated development environment), Emulator (Android Emulator), Gradle, Kotlin
**Plain:** The main program developers use to write, build and test Android apps.
**Simple:** A carpenter's full workshop, purpose-built for making one kind of furniture.

### Android API level (SDK version, minSdk, targetSdk)
**Meaning:** An integer identifying each Android framework version, such as API 34 for Android 14. Apps declare minSdk, the oldest supported version, and targetSdk, the version whose behaviour rules they opt into, and gate newer calls with version checks.
**Usage:** "That API was added in level 33, so wrap it in a version check for older devices."
**Related:** Target API Level Requirement, AndroidManifest.xml (Manifest), Device Fragmentation (Android), Runtime Permission
**Plain:** A number that identifies each Android version. Apps state the oldest number they support and the newest they are designed for.
**Simple:** Like a board game box saying "ages 8 and up" and "made for the 2024 rules".

### back stack (task back stack)
**Meaning:** The last-in, first-out stack of activities or navigation destinations within a task; pressing Back pops the top entry and returns to the previous screen. Launch modes, intent flags and navigation actions control what is pushed or cleared.
**Usage:** "After login, clear the back stack so Back doesn't return to the sign-in screen."
**Related:** Activity, Launch Mode, ActivityManager / Task Stack, Navigation Controller
**Plain:** The list of screens an app remembers you visited, so the Back button can take you to the previous one.
**Simple:** A stack of plates: you always take the most recently added one off the top.

### composable function (@Composable)
**Meaning:** A Kotlin function annotated with @Composable that describes part of the UI in Jetpack Compose. It reads state and emits UI; when that state changes, Compose re-runs only the affected composables through recomposition.
**Usage:** "Keep the composable stateless and hoist the text field state into the screen."
**Related:** Jetpack Compose, Recomposition (Compose), StateFlow, ViewModel
**Plain:** A small piece of code in a modern Android app that describes one part of the screen and redraws itself when its data changes.
**Simple:** A scoreboard panel that updates by itself whenever a team scores.

### Android Context
**Meaning:** An Android object giving access to the app's environment: resources, assets, files, preferences, system services and the ability to start components. Activity and Application are both Contexts; holding an Activity context too long causes memory leaks.
**Usage:** "Pass the application context to the singleton, not the Activity, or you'll leak the whole screen."
**Related:** Activity, Application Class, Resources (res/), memory leak
**Plain:** An Android object that lets code reach the app's settings, files, images and phone features.
**Simple:** A hotel key card that opens your room, the gym and the pool.

### dp and sp (density-independent pixels, scale-independent pixels)
**Meaning:** Android size units: dp scales with screen density so layouts look the same physical size on any screen (1 dp equals 1 px at 160 dpi), and sp also scales with the user's font-size setting, so it is used for text.
**Usage:** "Use sp for that label so it grows when the user picks large text."
**Related:** Density / Screen Density (dpi), Dynamic Type, Resources (res/), View
**Plain:** Android measurement units that keep buttons and text the same real-world size on any screen; the text unit also follows the user's chosen text size.
**Simple:** Measuring in centimetres instead of "number of tiles", so it fits any floor.

### Kotlin Flow (Flow)
**Meaning:** A cold asynchronous stream type in Kotlin coroutines that emits values over time and runs only when collected. Operators like map and filter transform it, and StateFlow and SharedFlow are hot variants for state and events.
**Usage:** "Expose the search results as a Flow and collect it in the UI with lifecycle awareness."
**Related:** Coroutine (Kotlin Coroutine), StateFlow, Suspend Function, LiveData
**Plain:** A way in Kotlin code to deliver a series of values over time, such as updates, that only starts flowing when something listens.
**Simple:** A tap that only runs when someone holds a glass under it.

### Kotlin (Kotlin language)
**Meaning:** A statically typed JVM language with null safety, concise syntax, coroutines and full Java interoperability. It is the preferred language for Android development and also targets the server, JavaScript and native platforms.
**Usage:** "New Android code is Kotlin only; we just keep the old Java modules until they're rewritten."
**Related:** Coroutine (Kotlin Coroutine), Android Studio, JNI (Java Native Interface), Jetpack Compose
**Plain:** A modern programming language mainly used to build Android apps. It is designed to be shorter and safer to write than older Java code.
**Simple:** A newer edition of a recipe book with the same dishes, clearer steps and fewer mistakes.

### Material Design (Material 3, Material You)
**Meaning:** Google's open design system of guidelines, components, colour, typography and motion for Android, web and Flutter apps. Material 3 adds dynamic colour derived from the user's wallpaper.
**Usage:** "Use the Material 3 top app bar instead of building a custom one."
**Related:** Jetpack Compose, Human Interface Guidelines (HIG), design system, Adaptive Icon
**Plain:** A set of design rules and ready-made building blocks from Google so apps look and behave in a consistent, familiar way.
**Simple:** A furniture catalogue where every piece matches in style, so any room looks coherent.

### Android notification
**Meaning:** A message an app posts through NotificationManager that appears in the status bar, notification shade and lock screen, optionally with actions, images or progress. It must belong to a notification channel, and posting needs a runtime permission on newer Android.
**Usage:** "The notification doesn't show on Android 13 because we never asked for POST_NOTIFICATIONS."
**Related:** Notification Channel, PendingIntent, Foreground Service, Firebase Cloud Messaging (FCM)
**Plain:** A message from an app that pops up at the top of an Android phone's screen and stays in the pull-down list until dismissed.
**Simple:** A doorbell chime with a note saying who is at the door.

### RecyclerView
**Meaning:** An Android view for efficiently displaying long or large scrolling lists and grids by reusing item views that scroll off-screen instead of creating new ones. A LayoutManager arranges items and an Adapter binds data.
**Usage:** "The feed stutters because onBindViewHolder decodes images on the main thread inside the RecyclerView."
**Related:** RecyclerView Adapter, View, Jank, Jetpack Compose
**Plain:** An Android list component that stays fast even with thousands of items by reusing the rows that scroll out of sight.
**Simple:** A ferris wheel: the same few cabins keep coming round with new riders.

### Android View (View)
**Meaning:** The base class for Android's classic UI toolkit: every widget, such as TextView or Button, and container, through ViewGroup, is a View that measures, lays out, draws itself and handles input events.
**Usage:** "It's a custom View, so override onMeasure or it won't size correctly in the layout."
**Related:** XML layout, Jetpack Compose, RecyclerView, Main Thread (UI Thread)
**Plain:** The basic building block of an Android screen. Every button, text label or image you see is one.
**Simple:** Each piece in a LEGO model: a window, a door or a wall.

### XML layout (layout resource)
**Meaning:** An XML file under res/layout that declares a screen's View hierarchy and attributes, inflated at runtime into objects. It is the classic Android UI approach, increasingly replaced by Jetpack Compose.
**Usage:** "That screen still uses an XML layout, so use view binding instead of findViewById."
**Related:** Android View, Resources (res/), Jetpack Compose, dp and sp
**Plain:** A text file describing what an Android screen looks like, which buttons and labels go where, that the app turns into the real screen.
**Simple:** A seating plan that the event staff use to set out the tables.
