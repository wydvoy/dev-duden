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

### Build Variants (Gradle build types, product flavors)
**Meaning:** The versions of an Android app that Gradle builds by combining a build type, such as debug or release, with product flavors, such as free or paid. Each variant can have its own code, resources, manifest entries and settings.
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

### Activity Result API (registerForActivityResult)
**Meaning:** The AndroidX API for launching another activity or a system request, such as picking a file or asking for a permission, and receiving its result through a registered callback. It replaces the deprecated startActivityForResult and onActivityResult pair.
**Usage:** "Swap startActivityForResult for registerForActivityResult with the GetContent contract for the photo picker."
**Related:** Activity, Intent, Runtime Permission, Fragment
**Plain:** An Android way for one screen to open another screen or system dialog, such as a file picker, and get the chosen result back safely.
**Simple:** Like sending a friend to the shop with a note, and they come back and hand you exactly what you asked for.

### AlarmManager
**Meaning:** An Android system service that schedules an Intent to fire at a specific time or interval, even if the app is not running. Exact alarms need special permission on newer versions; most deferrable work should use WorkManager instead.
**Usage:** "Use AlarmManager with setExactAndAllowWhileIdle for the medication reminder; WorkManager can't guarantee the minute."
**Related:** WorkManager, PendingIntent, Doze, JobScheduler
**Plain:** A part of Android that wakes an app at a chosen time, such as for a reminder, even if the app is closed.
**Simple:** Like setting an alarm clock that rings at 7:00 even though you are asleep and not watching it.

### Android Gradle Plugin (AGP)
**Meaning:** The Gradle plugin that knows how to build Android apps and libraries: compiling code and resources, merging manifests, running R8, and producing APKs and App Bundles. Its version must match compatible Gradle and Android Studio versions.
**Usage:** "Upgrading AGP to the new major forced a Gradle wrapper bump and a namespace in every module."
**Related:** Gradle, build.gradle.kts (Kotlin DSL build script), AAB (Android App Bundle), R8 / ProGuard (Code Shrinking)
**Plain:** The add-on to the Gradle build tool that knows all the steps needed to turn Android source code into an installable app.
**Simple:** Like a recipe card that teaches a general kitchen robot how to bake one specific kind of cake.

### Android Studio Profiler (Android Profiler)
**Meaning:** The profiling tools in Android Studio that record CPU activity, method and system traces, memory allocations and heap dumps for a running app. Developers use them to find jank, memory leaks and slow startup.
**Usage:** "Capture a system trace in the Android Studio Profiler while scrolling; the main thread is stuck in bitmap decoding."
**Related:** profiler, Systrace / Perfetto, Memory Leak, Macrobenchmark and Microbenchmark (Jetpack Benchmark)
**Plain:** Tools inside the main Android development program that show how a running app uses the phone's processor and memory, to find slowdowns and waste.
**Simple:** Like a car's engine diagnostics screen showing which part is working too hard or overheating while you drive.

### App widget (Jetpack Glance, RemoteViews)
**Meaning:** A small view of an Android app that lives on the home screen, updated by the app but rendered by the launcher process. It is built with RemoteViews or with Jetpack Glance, a Compose-style API that generates them.
**Usage:** "Rewrite the weather widget in Glance; maintaining the RemoteViews XML is painful."
**Related:** Jetpack Compose, PendingIntent, WorkManager, launcher
**Plain:** A small live piece of an app placed on the phone's home screen, such as a weather box or music controls, without opening the app.
**Simple:** Like a window display showing today's specials, so you know what's on without walking into the restaurant.

### background execution limits (Android background restrictions)
**Meaning:** Android rules that restrict what apps can do in the background, limiting background services, implicit broadcasts, location access and alarms to save battery. Work must instead use foreground services, WorkManager or JobScheduler.
**Usage:** "Our sync service crashes on startService from the background; background execution limits mean it has to be WorkManager now."
**Related:** Doze, Foreground Service, WorkManager, App Standby Bucket
**Plain:** Android stops apps from doing much while they are not on screen, so batteries last longer. Apps must use approved ways for background tasks.
**Simple:** Like a hotel switching off the lights in empty rooms; guests must ask the front desk to keep them on.

### build type (debug and release)
**Meaning:** A Gradle configuration in an Android project that defines how a variant is built, typically debug with debugging enabled and release with code shrinking, optimization and signing. Build types combine with product flavors into build variants.
**Usage:** "Enable minify only in the release build type, otherwise debugging gets painful."
**Related:** build variant (configuration), Android Gradle Plugin (AGP), R8 / ProGuard (Code Shrinking), BuildConfig
**Plain:** Settings that decide whether an app is built for testing, with extra checks and logs, or for real users, made smaller, faster and signed.
**Simple:** Like a dress rehearsal version of a play with the scripts on stage, versus opening night with everything polished.

### build.gradle.kts (Kotlin DSL build script)
**Meaning:** A Gradle build script written in the Kotlin DSL instead of Groovy, now the default for new Android projects. It gives static typing, IDE autocomplete and compile-time errors for build logic.
**Usage:** "Migrate the app module to build.gradle.kts so the IDE stops guessing at our Groovy config."
**Related:** Gradle, Android Gradle Plugin (AGP), version catalog (libs.versions.toml), Kotlin (Kotlin language)
**Plain:** The file that tells the build tool how to put an Android app together, written in the Kotlin programming language so mistakes show up early.
**Simple:** Like a recipe written in a strict template that flags a missing ingredient before you start cooking.

### CameraX and Camera2 (Android camera APIs)
**Meaning:** Android's camera APIs: Camera2 is the low-level, fine-grained framework API, while CameraX is a Jetpack library on top of it offering lifecycle-aware use cases like preview, image capture and analysis with consistent behavior across devices.
**Usage:** "Use CameraX for the barcode scanner; we don't need Camera2's manual control and it saves device-specific bugs."
**Related:** Jetpack, lifecycle-aware components, ML Kit, MediaStore
**Plain:** Tools that let Android apps use the phone's camera. One gives full manual control; the other is simpler and works reliably on most phones.
**Simple:** Like a camera with a fully manual mode and an automatic mode; most people get better photos on automatic.

### ConstraintLayout
**Meaning:** An Android ViewGroup that positions and sizes child views using constraints relative to each other and to the parent, allowing complex screens with a flat view hierarchy. It also supports chains, guidelines, barriers and MotionLayout animations.
**Usage:** "Flatten those nested LinearLayouts into one ConstraintLayout; the measure pass is killing scroll performance."
**Related:** ViewGroup, layout, Jetpack Compose, MotionLayout
**Plain:** A way to arrange items on an Android screen by saying how each one lines up with the others and with the screen edges.
**Simple:** Like arranging furniture by rules: the sofa faces the TV, and the lamp always sits right of the sofa.

### content URI (content:// URI)
**Meaning:** A URI with the content:// scheme that addresses data served by a ContentProvider rather than a file path. Apps access it through ContentResolver, and other apps can be granted temporary access without seeing the underlying file.
**Usage:** "Don't parse the file path; open an InputStream from the content URI through ContentResolver."
**Related:** ContentProvider, FileProvider, MediaStore, URI
**Plain:** An address that points to a piece of data another app manages, such as a photo, instead of to a file directly.
**Simple:** Like a coat-check ticket: you don't know where your coat hangs, but the ticket gets it back.

### DiffUtil and ListAdapter
**Meaning:** DiffUtil compares an old and new list and computes the minimal insert, remove, move and change operations; ListAdapter wraps it so RecyclerView updates and animates only the items that changed, running the diff on a background thread.
**Usage:** "Switch to ListAdapter with a DiffUtil callback so submitting the new page doesn't redraw the whole list."
**Related:** RecyclerView, RecyclerView Adapter (Adapter), ViewHolder pattern, Paging library (Paging 3)
**Plain:** A helper that compares an old list with a new one and updates only the rows on screen that actually changed.
**Simple:** Like a teacher updating the class list by crossing out one name and adding two, instead of rewriting the whole page.

### edge-to-edge display (WindowInsets)
**Meaning:** Drawing an app's content behind the status and navigation bars across the full screen, then using WindowInsets to pad or offset UI so nothing important is hidden under system bars, cutouts or the keyboard. It is enforced by default on recent Android versions.
**Usage:** "Since targeting the new SDK forces edge-to-edge, apply the system bar insets or the toolbar sits under the clock."
**Related:** display cutout, status bar, Jetpack Compose, ConstraintLayout
**Plain:** The app fills the whole screen, including behind the clock and navigation buttons, and moves its buttons so nothing important gets covered.
**Simple:** Like a poster printed to the edges of the frame, with the title placed where the frame's clips won't cover it.

### FileProvider
**Meaning:** An AndroidX ContentProvider that shares an app's private files with other apps through content URIs and temporary permission grants, instead of exposing raw file paths, which newer Android versions forbid.
**Usage:** "Share the PDF through FileProvider; passing a file:// URI throws FileUriExposedException."
**Related:** content URI (content:// URI), ContentProvider, Intent, scoped storage
**Plain:** A safe way for an Android app to let another app open one of its files, granting temporary access without revealing where it is stored.
**Simple:** Like a receptionist handing a visitor one document from the archive, rather than giving them the archive key.

### fragment transaction (FragmentManager)
**Meaning:** A batch of operations such as add, replace, remove, show or hide on fragments that FragmentManager applies together, optionally adding them to the back stack. Commits are asynchronous and must respect the host's saved state.
**Usage:** "Wrap the replace in a fragment transaction with addToBackStack so Back returns to the list."
**Related:** Fragment, Activity, back stack (task back stack), Navigation component (navigation graph)
**Plain:** A set of changes that swaps parts of an Android screen in one go and can be undone with the Back button.
**Simple:** Like rearranging a shop window in one move and noting the old layout so you can put it back.

### Fused Location Provider
**Meaning:** A Google Play services API that combines GPS, Wi-Fi, cell and sensor data to deliver device location with a requested accuracy and power trade-off. It is the recommended way to get location on Android devices with Play services.
**Usage:** "Request balanced power accuracy from the Fused Location Provider; we don't need GPS precision for city weather."
**Related:** GNSS / GPS (Global Navigation Satellite System), Geofence, Runtime Permission
**Plain:** A service on Android phones that works out where you are by mixing satellite signals, Wi-Fi and phone towers, saving battery where possible.
**Simple:** Like asking several neighbours for directions and combining their answers, rather than climbing a hill to look yourself.

### Handler and Looper (Android message loop)
**Meaning:** Looper runs a message loop on a thread, processing a queue of messages and runnables; a Handler posts work to a specific Looper, such as the main thread's. They underpin Android's UI thread and were the traditional way to switch threads.
**Usage:** "Post the UI update through a Handler on the main Looper; you can't touch views from the network thread."
**Related:** main thread (UI thread), event loop, Coroutine (Kotlin Coroutine), ANR (Application Not Responding)
**Plain:** A behind-the-scenes setup where one worker keeps a to-do queue and helpers drop tasks in, so jobs run one at a time in order.
**Simple:** Like the ticket rail in a diner kitchen: waiters clip orders on it, and the one cook handles them in turn.

### Hilt and Dagger (Android dependency injection)
**Meaning:** Dagger is a compile-time dependency injection framework that generates the code wiring objects together; Hilt is a Jetpack layer on Dagger with predefined components and scopes for Android classes such as activities and ViewModels.
**Usage:** "Annotate the repository with @Inject and let Hilt provide it to the ViewModel instead of building it by hand."
**Related:** Dependency Injection (Mobile), ViewModel, Koin, annotation processing
**Plain:** Tools that automatically hand each part of an Android app the other parts it needs, worked out when the app is built.
**Simple:** Like a stage manager who places every prop in the right spot before the actors walk on.

### image loading library (Glide, Coil)
**Meaning:** A library that downloads, decodes, resizes, caches in memory and on disk, and displays images in views or composables, handling lifecycle and recycling. Glide and Coil are the common choices on Android, Coil being Kotlin- and Compose-first.
**Usage:** "Load the avatars with Coil so they're downsampled and cached instead of decoding full-size bitmaps."
**Related:** RecyclerView, Jetpack Compose, OkHttp, caching
**Plain:** A ready-made tool that fetches pictures from the internet, shrinks them to fit, remembers them for next time and shows them in the app.
**Simple:** Like a photo shop that fetches, prints to the right frame size and keeps copies so the next order is instant.

### Intent extras
**Meaning:** Key-value data attached to an Android Intent through a Bundle, used to pass arguments such as IDs or flags to the activity, service or receiver it starts. Values must be primitives, strings, Parcelable or Serializable, and size is limited.
**Usage:** "Pass only the order ID as an Intent extra; the full object blew past the transaction size limit."
**Related:** Intent, Bundle, Parcel / Parcelable, PendingIntent
**Plain:** Small pieces of information attached to a request that opens another screen in an Android app, such as which item to show.
**Simple:** Like a note clipped to a work order saying 'room 12, urgent' so the next person knows exactly what to do.

### lazy list (LazyColumn, LazyRow)
**Meaning:** Jetpack Compose components that compose and lay out only the items currently visible in a scrolling list or row, reusing slots as the user scrolls. They replace RecyclerView in Compose UIs; stable item keys help preserve state and animations.
**Usage:** "Give the LazyColumn items stable keys so reordering doesn't reset each row's expanded state."
**Related:** Jetpack Compose, RecyclerView, Recomposition (Compose), Paging library (Paging 3)
**Plain:** A scrolling list that only builds the rows you can currently see, so even a list of thousands stays fast.
**Simple:** Like a train with only lit windows where passengers are looking; the dark carriages light up as you walk to them.

### LeakCanary
**Meaning:** An open-source Android library that detects memory leaks in debug builds by watching destroyed objects such as activities and fragments, dumping the heap when they are not garbage collected, and showing the reference chain that keeps them alive.
**Usage:** "LeakCanary shows the activity is held by a static listener; unregister it in onDestroy."
**Related:** Memory Leak, Heap Dump / Memory Search, garbage collection, Android Studio Profiler (CPU, memory, network, energy)
**Plain:** A testing tool that spots when an Android app keeps holding on to memory it no longer needs, and shows what is holding it.
**Simple:** Like a smoke alarm for a fridge left open: it beeps and points to the exact door that's still ajar.

### lifecycleScope and viewModelScope
**Meaning:** Kotlin coroutine scopes provided by AndroidX that are cancelled automatically when their owner ends: lifecycleScope when an activity or fragment is destroyed, viewModelScope when a ViewModel is cleared. They prevent leaked or orphaned background work.
**Usage:** "Launch the fetch in viewModelScope so it survives rotation and is cancelled when the screen is gone."
**Related:** Coroutine (Kotlin Coroutine), ViewModel, structured concurrency, Activity lifecycle (onCreate, onStart, onResume, onPause, onStop, onDestroy)
**Plain:** Ways to run background work in an Android app that stop automatically when the screen or its data holder goes away.
**Simple:** Like a babysitter whose shift ends automatically when the parents come home, so nobody is paid for idle hours.

### Media3 and ExoPlayer
**Meaning:** Media3 is the Jetpack media library family for Android, including ExoPlayer, a customizable player supporting HLS, DASH, DRM and adaptive streaming, plus session and UI components. Standalone ExoPlayer has been folded into Media3.
**Usage:** "Migrate the player to Media3 ExoPlayer so the MediaSession and notification controls come built in."
**Related:** video player (media player, player SDK), HLS (HTTP Live Streaming), Widevine, MediaSession
**Plain:** A set of Android tools for playing video and audio, including a flexible player that handles online streaming and protected content.
**Simple:** Like a universal DVD player that plays discs from every region and lets you swap in your own remote.

### Navigation component (navigation graph)
**Meaning:** A Jetpack library that defines an app's screens and the routes between them as a navigation graph, managing the back stack, arguments, deep links and transitions for fragments or Compose destinations.
**Usage:** "Add the settings route to the navigation graph instead of doing a manual fragment transaction."
**Related:** Fragment, Jetpack Compose, deep link, back stack (task back stack)
**Plain:** An Android tool where the app's screens and the paths between them are drawn as a map, and moving between screens follows that map.
**Simple:** Like a theme-park map showing every ride and path, so visitors always know how to get there and back.

### OkHttp
**Meaning:** An open-source HTTP client for Android and the JVM supporting HTTP/2, connection pooling, transparent compression, caching and retries. Interceptors let apps add headers, logging or authentication, and many libraries such as Retrofit build on it.
**Usage:** "Add an OkHttp interceptor to attach the bearer token and log failed requests."
**Related:** Retrofit, HTTP/2, interceptor, SSL Pinning (Certificate Pinning)
**Plain:** A widely used library that Android apps use to send and receive data over the internet efficiently.
**Simple:** Like a reliable courier company that reuses its vans, packs parcels small and retries if nobody answers the door.

### remember and mutableStateOf (Compose state)
**Meaning:** Jetpack Compose APIs for UI state: mutableStateOf creates an observable value that triggers recomposition when changed, and remember keeps that value across recompositions. rememberSaveable also survives configuration changes.
**Usage:** "The counter resets because you created mutableStateOf without remember."
**Related:** Jetpack Compose, Recomposition (Compose), state hoisting, ViewModel
**Plain:** Tools that let a screen hold a value, like whether a box is ticked, and redraw itself when that value changes.
**Simple:** Like a scoreboard that remembers the score between plays and updates the display the moment a goal is scored.

### Retrofit
**Meaning:** A type-safe HTTP client library for Android and Java that turns an annotated Kotlin or Java interface into API calls, converting JSON responses into objects and supporting coroutines. It runs on top of OkHttp.
**Usage:** "Declare the endpoint as a suspend function in the Retrofit interface and let the converter parse the JSON."
**Related:** OkHttp, REST API, Coroutine (Kotlin Coroutine), JSON
**Plain:** A library that lets Android apps talk to web services by describing each request in a short list, and turns the replies into usable data.
**Simple:** Like ordering from a printed menu by number; the kitchen handles details and returns the dish ready to eat.

### theme and style (Android themes)
**Meaning:** Resource-based styling in Android: a style sets attributes for one view, while a theme applies attributes such as colors, typography and shapes to a whole activity or app and can be inherited and overridden.
**Usage:** "Don't hardcode the color; reference ?attr/colorPrimary so it follows the theme in dark mode."
**Related:** Material Design (Material 3, Material You), dark mode, dynamic color (wallpaper-based theming)
**Plain:** Saved sets of visual settings, like colors and fonts, applied to one item or the whole app so everything looks consistent.
**Simple:** Like a house paint scheme: pick it once and every room follows, but one room can still get a feature wall.

### versionCode and versionName
**Meaning:** Two Android app version fields: versionCode is an internal integer that must increase with every release uploaded to a store, while versionName is the human-readable string such as 2.4.1 shown to users.
**Usage:** "The upload was rejected because versionCode wasn't bumped; versionName can stay 3.2.0."
**Related:** semantic versioning (semver), AAB (Android App Bundle), Android Gradle Plugin (AGP)
**Plain:** Every Android app has a hidden counting number that goes up with each release, and a friendly version label that users see.
**Simple:** Like a library book's catalogue number for staff, and the edition printed on the cover for readers.

### ViewBinding
**Meaning:** An Android build feature that generates a binding class for each XML layout, giving type-safe, null-safe references to its views. It replaces findViewById and has no expression language, unlike Data Binding.
**Usage:** "Turn on ViewBinding and drop the findViewById calls; a renamed ID will now fail at compile time."
**Related:** Android Data Binding Library, findViewById, Activity, Fragment
**Plain:** A feature that creates ready-made links to every element on an Android screen design, so code can't reach for one that doesn't exist.
**Simple:** Like a labeled keyring with one tag per door, instead of trying every key until one fits.

### ViewGroup
**Meaning:** An Android View that contains child views and is responsible for measuring and positioning them. Layouts such as LinearLayout, FrameLayout and ConstraintLayout are ViewGroups, and deep nesting of them slows rendering.
**Usage:** "Write a custom ViewGroup so the chips wrap onto new lines without nesting three layouts."
**Related:** ConstraintLayout, View, RecyclerView, layout pass
**Plain:** A container on an Android screen that holds other items and decides how big each is and where it goes.
**Simple:** Like a picture frame with several slots, deciding how large each photo is and where it sits.

### ViewHolder pattern
**Meaning:** An object that holds references to the subviews of one list item so they are looked up once and reused when the item view is recycled for new data. RecyclerView makes the pattern mandatory.
**Usage:** "Bind the data in onBindViewHolder; never call findViewById there, the ViewHolder already has the references."
**Related:** RecyclerView, RecyclerView Adapter (Adapter), DiffUtil and ListAdapter
**Plain:** A small helper that remembers where each piece of a list row is, so when a row is reused for new content it can be refilled quickly.
**Simple:** Like reusable name badges with fixed slots for name and company; you just slide in new cards for each guest.

### Android Auto and Android TV
**Meaning:** Android platform variants for cars and televisions. Android Auto projects templated, driver-safe media, messaging and navigation apps from the phone onto car displays, while Android TV runs apps with a lean-back, remote-controlled interface.
**Usage:** "Expose the podcast library through a MediaBrowserService so it shows up in Android Auto without custom UI."
**Related:** Wear OS, Leanback, MediaSession, D-pad navigation
**Plain:** Versions of Android made for car dashboards and televisions, with simpler controls suited to driving or using a remote.
**Simple:** Your phone's music app appears on the car screen with big, simple buttons you can tap safely at a red light.

### AsyncTask (deprecated)
**Meaning:** An old Android helper class for running background work and posting results to the UI thread. It was deprecated in API 30 because it leaked activities, mishandled rotation and serialized work, and is replaced by Kotlin coroutines or executors.
**Usage:** "Rip out that AsyncTask and use viewModelScope; it's leaking the activity on rotation."
**Related:** Coroutine (Kotlin Coroutine), Handler and Looper (Android message loop), lifecycleScope and viewModelScope
**Plain:** An old, retired Android tool for doing slow work in the background and then updating the screen. Newer tools replaced it.
**Simple:** Like an old kitchen timer that sometimes keeps ringing after you've left; newer ones switch off on their own.

### BuildConfig
**Meaning:** A Java class the Android Gradle Plugin generates per module and build variant, holding constants such as DEBUG, the application ID, version and custom fields. Since AGP 8 generation is opt-in via buildFeatures.
**Usage:** "Read the API base URL from BuildConfig so debug and release point at different servers."
**Related:** build type (debug and release), Android Gradle Plugin (AGP), build variant (configuration)
**Plain:** A small file the build tool creates automatically, holding fixed facts about this particular app build, like whether it is a test version.
**Simple:** Like the label on a cake box saying 'sample' or 'for sale' and the bake date, printed when it leaves the oven.

### Compose Preview (@Preview)
**Meaning:** An annotation that renders a Jetpack Compose function in the Android Studio design pane without running the app. Multiple previews can show themes, font scales, devices and sample data side by side.
**Usage:** "Add a dark-mode @Preview with a long name so we catch the truncation before QA does."
**Related:** Jetpack Compose, Previews (SwiftUI Previews), screenshot testing
**Plain:** A way to see how a piece of an app screen looks right inside the coding program, without running the app on a phone.
**Simple:** Like a fitting-room mirror showing an outfit in daylight and evening light without leaving the shop.

### Android Data Binding Library
**Meaning:** A Jetpack library that lets XML layouts bind views directly to data sources with expressions, including two-way binding and observable fields. It adds build time and is largely superseded by ViewBinding and Jetpack Compose.
**Usage:** "Since the layouts barely use expressions, swap the Data Binding Library for ViewBinding and speed up the build."
**Related:** ViewBinding, data binding (XAML binding), LiveData, MVVM (Model-View-ViewModel)
**Plain:** An Android tool that links what a screen shows directly to the app's data, so the screen updates when the data changes.
**Simple:** Like a scoreboard wired to the referee's whistle; each goal updates the display without anyone typing it in.

### Google Play Instant (Instant Apps)
**Meaning:** An Android feature that let users run a small, modular part of an app from a link or the Play Store without installing it. Google has since deprecated it, recommending App Links and lightweight installs instead.
**Usage:** "We dropped the instant app module; Play Instant is deprecated and the size limits were brutal."
**Related:** AAB (Android App Bundle), verified app links, dynamic feature module
**Plain:** A way to try part of an Android app straight from a web link without installing it. It is being retired.
**Simple:** Like test-driving a car around the block without buying it or taking it home.

### JobScheduler
**Meaning:** An Android system API that schedules background jobs to run when constraints such as network type, charging or idle state are met, batching work to save battery. WorkManager uses it under the hood on modern devices.
**Usage:** "Use WorkManager rather than raw JobScheduler unless you need a platform-only job type."
**Related:** WorkManager, AlarmManager, Doze, background execution limits (Android background restrictions)
**Plain:** A part of Android that runs an app's background chores later, at a good moment, such as when the phone is charging or on Wi-Fi.
**Simple:** Like running the dishwasher only overnight when electricity is cheap, instead of right after every meal.

### Macrobenchmark and Microbenchmark (Jetpack Benchmark)
**Meaning:** Jetpack libraries for measuring performance: Macrobenchmark drives a real app build to measure startup, scrolling and animation from outside, while Microbenchmark measures small code paths in loops with warm-up and stable clocks.
**Usage:** "Add a Macrobenchmark for cold startup in CI and compare it with and without the Baseline Profile."
**Related:** Baseline Profile, Benchmark, Android Studio Profiler (CPU, memory, network, energy), app startup time
**Plain:** Testing tools that measure how fast an Android app or a small piece of its code runs, in a repeatable way.
**Simple:** Like timing a whole relay race with a stopwatch, versus timing one runner's handover over and over.

### dynamic color (wallpaper-based theming)
**Meaning:** A Material 3 feature on Android 12 and later that derives an app's color scheme from the user's wallpaper, so apps share a personalised palette. Apps opt in and keep a fallback brand scheme on older devices.
**Usage:** "Enable dynamic color on Android 12+, but keep our brand palette as the fallback for older phones."
**Related:** Material Design (Material 3, Material You), theme and style (Android themes), dark mode
**Plain:** Apps pick their colors automatically from the phone's wallpaper, so everything on the phone matches.
**Simple:** Set a sunset photo as wallpaper, and your apps' buttons and menus turn warm oranges and pinks to match.

### MediaStore
**Meaning:** Android's system content provider indexing shared media collections such as images, video, audio and downloads. Apps query and insert into it through content URIs, which under scoped storage replaces direct file access to shared folders.
**Usage:** "Save the exported photo through MediaStore so it lands in the gallery without storage permission."
**Related:** content URI (content:// URI), ContentProvider, scoped storage, FileProvider
**Plain:** Android's shared catalogue of the photos, videos and music on a phone, which apps use to find or add media.
**Simple:** Like a building's shared photo album at reception; anyone may add photos or browse, but nobody rummages through flats.

### multidex (64K method limit)
**Meaning:** Splitting an Android app's compiled code across multiple DEX files because a single DEX file can reference at most 65,536 methods. It is built in from Android 5.0 and enabled automatically for minSdk 21 and above.
**Usage:** "The build fails with too many method references; either enable multidex or let R8 shrink the dependencies."
**Related:** DEX (Dalvik Executable), R8 / ProGuard (Code Shrinking), Android Gradle Plugin (AGP)
**Plain:** An Android app's code file has a limit on how many functions it can list, so large apps split their code into several files.
**Simple:** Like a phone book capped at 65,536 entries; a big city simply prints a second volume.

### Paging library (Paging 3)
**Meaning:** A Jetpack library that loads large data sets in pages from network or database as the user scrolls, exposing them as a Flow of PagingData with built-in loading states, retries and RemoteMediator for offline caching.
**Usage:** "Move the feed to Paging 3 so we only fetch the next page when the user nears the end of the list."
**Related:** RecyclerView, lazy list (LazyColumn, LazyRow), Room, pagination
**Plain:** A tool that loads a long list a bit at a time as you scroll, instead of downloading everything at once.
**Simple:** Like a waiter bringing dishes course by course as you eat, instead of covering the table with every plate at once.

### predictive back gesture
**Meaning:** An Android navigation feature, introduced in Android 13 and expanded later, that shows a preview animation of the destination, such as the previous screen or home, while the user is mid-swipe on Back. Apps opt in via OnBackPressedCallback or BackHandler.
**Usage:** "Migrate off onBackPressed so the predictive back gesture can preview the home screen."
**Related:** back stack (task back stack), Navigation component (navigation graph), Activity, gesture navigation
**Plain:** While swiping back on an Android phone, you see a peek of where you'll land, so you can let go or change your mind.
**Simple:** Like peeking around a door before walking through; if you don't like what you see, you step back.

### SharedFlow
**Meaning:** A hot Kotlin Flow that broadcasts emitted values to all active collectors, with configurable replay and buffer. It suits one-off events such as navigation or toasts, while StateFlow holds a current state.
**Usage:** "Expose the snackbar messages as a SharedFlow with replay 0 so they don't fire again after rotation."
**Related:** StateFlow, Kotlin Flow (Flow), Coroutine (Kotlin Coroutine), LiveData
**Plain:** A stream of messages in Kotlin that is sent out to everyone currently listening, whether or not anyone asked for it.
**Simple:** Like a stadium announcement: everyone present hears it, and anyone arriving later misses it unless it's repeated.

### SplashScreen API (Android 12 launch screen)
**Meaning:** The Android 12+ system API and its Jetpack compat library that show a standard launch screen with the app icon and background while the app starts. Apps can customize the icon and animation and keep it visible until data is ready.
**Usage:** "Delete the custom splash activity and use the SplashScreen API; Android 12 shows its own anyway."
**Related:** splash screen (title screen, launch logo), app startup time, Activity
**Plain:** The short screen with the app's icon that Android shows while an app opens, in a consistent style across apps.
**Simple:** Like a shop's open sign lighting up while the staff finish setting up inside.

### StrictMode
**Meaning:** An Android developer tool that detects accidental policy violations at runtime, such as disk or network access on the main thread or leaked closeable resources, and reports them by logging, flashing the screen or crashing in debug builds.
**Usage:** "Turn on StrictMode in debug; it caught SharedPreferences being read on the main thread at startup."
**Related:** ANR (Application Not Responding), main thread (UI thread), LeakCanary, SharedPreferences
**Plain:** A test setting in Android that warns developers when the app does slow work, like reading files, in a place that can freeze the screen.
**Simple:** Like a driving instructor tapping the brake whenever you look at your phone while driving.

### version catalog (libs.versions.toml)
**Meaning:** A Gradle feature that declares dependency coordinates, versions and plugins centrally in a TOML file, exposed to build scripts as type-safe accessors like libs.retrofit. It keeps versions consistent across modules.
**Usage:** "Add the new library to libs.versions.toml instead of hardcoding the version in the module's build file."
**Related:** Gradle, build.gradle.kts (Kotlin DSL build script), dependency management, BOM (bill of materials)
**Plain:** One shared list naming every outside library a project uses and which version, so all parts of the project stay in step.
**Simple:** Like a family's shared shopping list saying which brand and size of milk to buy, so nobody brings home different ones.

### Wear OS
**Meaning:** Google's Android-based operating system for smartwatches, with apps, tiles, complications and notifications designed for small round screens and short glances. Apps are typically built with Compose for Wear OS and must be battery-conscious.
**Usage:** "Show the workout timer as a Wear OS tile so runners don't have to open the app."
**Related:** Android Auto and Android TV, App widget (Jetpack Glance, RemoteViews), Health Services
**Plain:** A version of Android made for smartwatches, with apps designed for a tiny screen and quick glances.
**Simple:** Glancing at your wrist to see your step count or the next bus time without taking your phone out.

### Compose Modifier (Modifier chain)
**Meaning:** An ordered chain of instructions passed to a composable that sets its size, padding, background, click handling and more. Order matters: padding before background gives a different result from padding after it.
**Usage:** "Move the clickable modifier before the padding so the whole row reacts to taps."
**Related:** composable function, Jetpack Compose, view modifier, ConstraintLayout
**Plain:** A list of adjustments applied to something on screen, such as its size, spacing and colour. They are applied in order, so the order changes the result.
**Simple:** Putting on socks then shoes looks different from shoes then socks, though the items are the same.

### Compose side effects (LaunchedEffect, DisposableEffect, SideEffect)
**Meaning:** APIs for running work outside the pure drawing of a composable. LaunchedEffect starts a coroutine that restarts when its keys change, and DisposableEffect adds a cleanup step for when the composable leaves the screen.
**Usage:** "Load the profile in a LaunchedEffect keyed on the user ID, not directly in the composable body."
**Related:** Recomposition, composable function, remember and mutableStateOf, Coroutine
**Plain:** Controlled ways for a screen to start extra work, such as loading data, without starting it again on every redraw.
**Simple:** A shop light that switches on when you open and off when you leave, not each time a customer looks in.

### derivedStateOf
**Meaning:** A Compose function that computes state from other state and only notifies readers when the computed result changes. It helps when the input changes far more often than the output, such as scroll position against a yes or no flag.
**Usage:** "Wrap the show-button check in derivedStateOf so scrolling doesn't recompose the screen on every pixel."
**Related:** Recomposition, remember and mutableStateOf, lazy list, Compose stability
**Plain:** Works out a value from others and only reports when the answer really changes, which avoids needless redrawing.
**Simple:** A fuel light ignores every drop used and only comes on once the tank is actually low.

### CompositionLocal
**Meaning:** A Compose mechanism that makes a value available to everything below a point in the UI tree without passing it through each function. It suits themes and context; overuse hides dependencies.
**Usage:** "Read the spacing scale from a CompositionLocal rather than adding a parameter to every component."
**Related:** theme and style, state hoisting, InheritedWidget, SwiftUI environment
**Plain:** A way to share a setting with a whole section of the screen at once, rather than handing it to each part separately.
**Simple:** The thermostat sets the temperature for a whole floor, so nobody carries heat from room to room.

### Compose stability (stable and unstable types)
**Meaning:** The Compose compiler's judgement of whether a type's changes can be tracked. With strong skipping, unstable parameters are compared by instance instead of by equality, so newly created but equal objects still cause recomposition.
**Usage:** "The compiler report marks this list as unstable, so switch to an immutable collection."
**Related:** Recomposition, strong skipping mode, derivedStateOf, Jetpack Compose
**Plain:** Whether the system can tell for sure that some data has not changed. If it cannot, it may redraw parts of the screen for nothing.
**Simple:** A sealed jar needs no checking, but an open one has to be looked into every time.

### strong skipping mode
**Meaning:** A Compose compiler mode, on by default since Kotlin 2.0.20, that lets composables with unstable parameters skip recomposition and automatically remembers lambdas. It removes much manual tuning of stability.
**Usage:** "Since strong skipping became the default we could delete most of our hand-remembered lambdas."
**Related:** Compose stability, Recomposition, remember and mutableStateOf, Kotlin
**Plain:** A setting that lets the app leave more unchanged parts of the screen alone, so less is redrawn.
**Simple:** A cleaner who skips any room whose door has not been opened since yesterday.

### rememberSaveable
**Meaning:** A Compose function like remember that also stores the value in saved instance state, so it survives rotation and system-initiated process death. Only small, saveable values belong there.
**Usage:** "Use rememberSaveable for the search text, or it's gone when the user rotates the phone."
**Related:** remember and mutableStateOf, SavedState, Process Death, Configuration Change
**Plain:** Keeps small bits of information on screen, such as typed text, even if the phone is rotated or the system closes the app in the background.
**Simple:** A bookmark left in the book still marks your page after someone else closes it.

### collectAsStateWithLifecycle
**Meaning:** A function that turns a Kotlin Flow into Compose state and collects only while the screen is at least in the started state by default. It avoids wasted work when the app is in the background.
**Usage:** "Swap collectAsState for collectAsStateWithLifecycle so location updates stop when the app is backgrounded."
**Related:** Kotlin Flow, StateFlow, Activity lifecycle, remember and mutableStateOf
**Plain:** Lets a screen follow live data only while it is visible, which saves battery and data.
**Simple:** A TV that pauses the programme when you leave the room and resumes when you return.

### Compose BOM (Compose Bill of Materials)
**Meaning:** A Gradle artifact that pins a tested set of Compose library versions, so individual Compose dependencies can be declared without version numbers.
**Usage:** "Bump the Compose BOM and all the UI libraries move together."
**Related:** Jetpack Compose, version catalog, build.gradle.kts, Android Gradle Plugin
**Plain:** One version number that picks matching versions of many related building blocks.
**Simple:** Ordering a set menu instead of checking which starter, main and dessert go together.

### Navigation 3 (Nav3, NavDisplay)
**Meaning:** A Jetpack navigation library for Compose in which the app owns the back stack as an ordinary observable list, and NavDisplay renders it. It can show several destinations at once, which suits large screens.
**Usage:** "With Navigation 3, going back is just removing the last key from our list."
**Related:** Navigation component, back stack, NavigationStack, foldables and large screens
**Plain:** A way to manage which screen is shown, where the app itself keeps the simple list of screens the user has visited.
**Simple:** A stack of index cards on your desk: add one to go forward, lift one off to go back.

### Unidirectional Data Flow (UDF)
**Meaning:** A UI pattern where state flows down from a state holder to the screen and events flow back up. Because only one place changes the state, screens are easier to test and debug.
**Usage:** "Keep to unidirectional data flow: the button sends an event, and only the ViewModel changes state."
**Related:** ViewModel, state hoisting, MVI, StateFlow
**Plain:** Information travels in one direction to the screen, and user actions travel back in the other. Only one place is allowed to change the data.
**Simple:** Diners send orders to the kitchen, and only the kitchen sends out plates.

### MVI (Model-View-Intent)
**Meaning:** A UI architecture where user actions become intent objects, a reducer combines each with the current state, and the view renders one immutable state object. It is predictable but adds boilerplate.
**Usage:** "We picked MVI for checkout because every screen state can be replayed from its intents."
**Related:** Unidirectional Data Flow, MVVM, Redux, StateFlow
**Plain:** A strict way of building screens: each user action is recorded as a request, which produces a complete new picture of the screen.
**Simple:** A chess notation sheet: every move is written down, and the board always follows from the moves.

### UI state class (UiState)
**Meaning:** One immutable object or sealed type that describes everything a screen needs to draw, such as loading, content or error. Modelling it well makes contradictory combinations impossible.
**Usage:** "Make the UI state a sealed interface so we can't show the spinner and the error together."
**Related:** ViewModel, StateFlow, Unidirectional Data Flow, sealed class
**Plain:** A single description of what the screen should show right now, for example loading, finished or failed.
**Simple:** A traffic light has one current colour, so drivers never have to interpret red and green together.

### coroutine dispatcher (Dispatchers.Main, Dispatchers.IO)
**Meaning:** The part of Kotlin coroutines that decides which thread or thread pool runs the code. Main is for UI work, IO for blocking disk and network calls, and Default for heavy computation.
**Usage:** "Wrap the file read in the IO dispatcher so it doesn't block the main thread."
**Related:** Coroutine, Suspend Function, Main Thread, lifecycleScope and viewModelScope
**Plain:** Decides which worker inside the app handles a task, so slow jobs do not freeze the screen.
**Simple:** A post office clerk sends parcels to one counter and quick stamp sales to another.

### bottom sheet (modal bottom sheet)
**Meaning:** A panel that slides up from the bottom edge to show extra content or actions. A modal sheet blocks the screen behind it, while a standard one stays alongside it.
**Usage:** "Put the sort options in a bottom sheet instead of a full screen."
**Related:** navigation drawer, Material Design, snackbar, gesture recognizer
**Plain:** A panel that slides up from the bottom of the phone screen with more options.
**Simple:** Pulling out a kitchen drawer for a spoon without leaving the worktop.

### floating action button (FAB)
**Meaning:** A prominent button that floats above the content and triggers a screen's main action, such as composing a message. Material guidelines suggest reserving it for the most important action.
**Usage:** "Drop the second floating action button, because the screen only has one primary action."
**Related:** Material Design, bottom sheet, snackbar, bottom navigation bar
**Plain:** The eye-catching button hovering over a screen for its main action, such as writing a new message.
**Simple:** The big stop button on a bus pole: one obvious control for the one thing you usually need.

### snackbar
**Meaning:** A brief message at the bottom of the screen that can carry one action, such as Undo. Unlike a toast, it belongs to the app's own layout and can respond to a tap.
**Usage:** "Show a snackbar with Undo after archiving instead of asking for confirmation first."
**Related:** Toast, bottom sheet, floating action button, Material Design
**Plain:** A short message at the bottom of the screen that disappears by itself and may offer a button such as Undo.
**Simple:** A waiter says the plate is being cleared, giving you a second to say you are not finished.

### bottom navigation bar (navigation bar, tab bar)
**Meaning:** A row of three to five top-level destinations fixed at the bottom of a phone screen, within thumb reach. On larger screens it is often replaced by a rail or sidebar.
**Usage:** "Six items is too many for the bottom navigation bar, so move settings under profile."
**Related:** navigation drawer, Tab Bar Controller, foldables and large screens, floating action button
**Plain:** The row of icons at the bottom of an app for switching between its main sections.
**Simple:** The labelled floor buttons in a lift, always in the same place whichever floor you are on.

### window size class (compact, medium, expanded)
**Meaning:** A set of width and height breakpoints that sorts the app's window into broad sizes, so layouts follow available space rather than device type. It covers split screen and foldables as well as tablets.
**Usage:** "Switch to two panes on the expanded window size class, not on an is-tablet check."
**Related:** foldables and large screens, Size Classes, ConstraintLayout, bottom navigation bar
**Plain:** A simple label for how much room an app has, so it can pick a suitable layout on any device.
**Simple:** Clothes labelled small, medium and large rather than cut for each named customer.

### Android photo picker
**Meaning:** A system screen where users choose specific photos or videos to share with an app. The app gets access only to those items and needs no media permission.
**Usage:** "Use the photo picker for avatars and drop the storage permission completely."
**Related:** MediaStore, Scoped Storage, Runtime Permission, Activity Result API
**Plain:** A built-in gallery that lets you hand an app only the pictures you choose, not your whole collection.
**Simple:** Showing a guest three prints from an album instead of handing over the album.

### Credential Manager (Android Jetpack library)
**Meaning:** A Jetpack API that brings passkeys, saved passwords and federated sign-in together in one system sheet. It replaces several older sign-in libraries.
**Usage:** "Move login to Credential Manager so passkeys and Google sign-in share one prompt."
**Related:** Credential Provider, passkey, BiometricPrompt, Sign in with Apple
**Plain:** One standard sign-in window on Android that offers all the ways you can log in to an app.
**Simple:** One key cabinet by the door in place of keys scattered across five drawers.

### Health Connect
**Meaning:** Android's shared on-device service and API that lets fitness and health apps read and write shared data, such as steps and sleep, under per-type user permissions. Data is stored on the device.
**Usage:** "Read the step count from Health Connect instead of integrating every watch brand."
**Related:** HealthKit, Runtime Permission, Health App Rules, Wear OS
**Plain:** A shared place on Android where health apps can exchange data, with the user deciding which app sees what.
**Simple:** A family notice board where you decide who may read or pin each kind of note.

### ML Kit
**Meaning:** Google's mobile SDK with ready-made on-device features such as barcode scanning, text recognition, face detection and translation. No machine learning knowledge is needed to use it.
**Usage:** "Use ML Kit for the barcode scanner rather than training our own model."
**Related:** Core ML, on-device runtimes, CameraX and Camera2, Vision framework
**Plain:** A toolbox that lets apps read text, scan barcodes or translate directly on the phone.
**Simple:** A ready-made cake mix instead of growing the wheat yourself.

### Gemini Nano (AICore)
**Meaning:** Google's small language model that runs on supported Android devices through the AICore system service, so apps can summarise or rewrite text locally. Availability varies by device, so a fallback is needed.
**Usage:** "Summarise with Gemini Nano where it's available and call the server everywhere else."
**Related:** ML Kit, Foundation Models framework, on-device runtimes, AppFunctions
**Plain:** A small AI model built into some Android phones that can work with text without sending it to the internet.
**Simple:** A pocket phrasebook: it knows less than a full library but works with no signal.

### AppFunctions (Android AppFunctions)
**Meaning:** An Android platform API and Jetpack library, available from Android 16, for exposing app actions as functions that authorised assistants and agents can discover and run on the device. The Jetpack library reached 1.0 in November 2026, though parts of the API are still experimental.
**Usage:** "Expose create-note as an AppFunction so an assistant can call it without opening the UI."
**Related:** App Intents, Intent, Gemini Nano, Model Context Protocol
**Plain:** A way for an app to tell an assistant what it can do, so the assistant can carry out tasks in it for you.
**Simple:** A restaurant gives a concierge its menu so orders can be placed without the guest visiting.

### Material 3 Expressive
**Meaning:** An update to Google's Material 3 design system with springier motion, more shapes, stronger typography and new components. It extends Material 3 rather than replacing it, and its Compose components became stable in Material 3 version 1.5.
**Usage:** "The new button groups come from Material 3 Expressive, so check them against our theme."
**Related:** Material Design, dynamic color, floating action button, Liquid Glass
**Plain:** A livelier version of Google's design style, with bouncier movement and bolder shapes and text.
**Simple:** The same band playing the same song with more energy and brighter stage lights.

### Koin
**Meaning:** A lightweight dependency injection framework for Kotlin that is configured in plain Kotlin code. It is popular in Kotlin Multiplatform projects. Classic setups reveal missing dependencies only at runtime, while the newer Koin compiler plugin can check them at build time.
**Usage:** "Koin works in our shared module, where Hilt is not an option."
**Related:** Hilt and Dagger, Dependency Injection, Kotlin Multiplatform, Shared Module
**Plain:** A tool that hands each part of an app the other parts it needs, set up with ordinary code.
**Simple:** A stagehand who passes each actor the right prop, following a handwritten list.

### Ktor
**Meaning:** A Kotlin framework for building HTTP clients and servers with coroutines. Its client runs on Android, iOS, desktop and web, which makes it a common networking choice in shared Kotlin code.
**Usage:** "Use the Ktor client in the shared module so both apps get the same networking code."
**Related:** Retrofit, OkHttp, Kotlin Multiplatform, Kotlinx Serialization
**Plain:** A toolkit for sending and receiving data over the internet that works on many kinds of devices.
**Simple:** A travel adapter that lets one plug work in every country.

### Room migration (schema migration)
**Meaning:** Code or an auto-generated step that moves a Room database from one schema version to the next without losing data. If one is missing, the app crashes on open unless destructive fallback is enabled.
**Usage:** "You added a column without a Room migration, so existing users will crash on update."
**Related:** Room, SQLite, Core Data migration, data migration on update
**Plain:** Instructions for changing the layout of an app's stored data during an update, so nothing the user saved is lost.
**Simple:** Moving files into a new cabinet with extra drawers without throwing any of them away.

### Gradle wrapper (gradlew)
**Meaning:** A small script and settings file committed with a project that download and run the exact Gradle version it needs. Everyone, including CI, then builds with the same version.
**Usage:** "Run the build through the Gradle wrapper, not the version installed on your machine."
**Related:** Android Gradle Plugin, build.gradle.kts, version catalog, reproducible build
**Plain:** A small starter file that fetches the right version of the build tool, so it works the same on every computer.
**Simple:** A board game that comes with its own dice, so nobody plays with odd ones.

### Android Lint
**Meaning:** The static analysis tool in the Android build that flags problems such as missing translations, API calls newer than the minimum version and accessibility issues. Existing findings can be parked in a baseline file.
**Usage:** "Android Lint caught a call that would crash on our minimum API level."
**Related:** lint, Static Analysis, detekt, Android API level
**Plain:** An automatic check that reads an app's code and warns about likely mistakes before anyone runs it.
**Simple:** A proofreader marking errors in a manuscript before it goes to print.

### detekt (ktlint)
**Meaning:** detekt is a static analyser for Kotlin that reports code smells and complexity, while ktlint checks and fixes formatting. Many Android projects run both in CI.
**Usage:** "The build failed because detekt found a function above the complexity limit."
**Related:** Android Lint, Kotlin, SwiftLint, lint
**Plain:** Tools that automatically check Kotlin code for messy structure and inconsistent style.
**Simple:** One inspector checks whether the house is sound, another whether the paint is even.

### Play Feature Delivery (dynamic feature module)
**Meaning:** A Google Play mechanism for splitting an app into modules delivered at install, on demand or under conditions. It cuts the initial download but adds loading and failure states to handle.
**Usage:** "Ship the AR viewer through Play Feature Delivery so only people who open it download it."
**Related:** AAB, Split APK, On-Demand Resources, Play Asset Delivery
**Plain:** Lets an app download some features only when they are needed, so the first install is smaller.
**Simple:** Buying the basic train set and ordering the bridge only when you want it.

### Play Asset Delivery (asset packs)
**Meaning:** A Google Play feature that delivers large game assets in packs at install time, shortly after it or on demand, hosted by Play. It replaced the older expansion files.
**Usage:** "Move the late-game levels to an on-demand pack with Play Asset Delivery."
**Related:** Play Feature Delivery, AAB, On-Demand Resources, CDN
**Plain:** A way for the Play Store to send big files, such as game levels, separately from the app itself.
**Simple:** A series box where later volumes are posted to you as you get near them.

### in-app updates (Play In-App Updates API)
**Meaning:** A Play library that prompts users to update without leaving the app. The flexible flow downloads in the background, while the immediate flow blocks the app until the update is done.
**Usage:** "Trigger an immediate in-app update for the broken payment version and a flexible one otherwise."
**Related:** Force Upgrade, Staged Rollout, Google Play Store, optional update
**Plain:** A prompt inside an Android app that lets you update it on the spot.
**Simple:** A mechanic swaps your tyres in the car park while you carry on shopping.

### Custom Tabs (Chrome Custom Tabs)
**Meaning:** An Android feature that opens a web page in the user's browser inside the app, with custom colours and shared login cookies. It is safer than a WebView for third-party pages and sign-in.
**Usage:** "Open the OAuth login in Custom Tabs, since the provider blocks embedded WebViews."
**Related:** WebView, SFSafariViewController, OAuth, Trusted Web Activity
**Plain:** Opens a web page over an app using your real browser, so you stay signed in and the app cannot read what you type.
**Simple:** A shop calls a bank clerk to your table, so you never hand your PIN to the shop.

### Android XR
**Meaning:** Google's Android-based operating system for headsets and glasses. Existing Android apps can run as flat panels, while spatial features are added with the Jetpack XR libraries, Unity or OpenXR.
**Usage:** "Our tablet layout already runs as a panel on Android XR, so spatial features can come later."
**Related:** visionOS, Wear OS, OpenXR, foldables and large screens
**Plain:** A version of Android for headsets and smart glasses, which can also show ordinary Android apps.
**Simple:** A familiar theatre company performing on a round stage instead of a flat one.

### lifecycle-aware component (LifecycleOwner, LifecycleObserver)
**Meaning:** A class that watches the lifecycle of an activity or fragment and starts or stops its own work to match. The screen is the LifecycleOwner, and the component registers a LifecycleObserver to hear about changes, so the screen doesn't have to call it by hand.
**Usage:** "Make the location tracker lifecycle-aware, so it stops by itself when the screen goes to the background."
**Related:** ViewModel, activity lifecycle, repeatOnLifecycle, LiveData
**Plain:** A piece of code that notices when its screen appears or disappears. It switches itself on and off without being told each time.
**Simple:** A porch light with a motion sensor. It turns on when someone arrives and off after they leave, and nobody touches a switch.

### onSaveInstanceState
**Meaning:** A callback Android uses to let an activity or fragment write small UI data into a Bundle before the system may destroy it. The Bundle comes back when the screen is recreated. It is meant for things like typed text or scroll position, not large data.
**Usage:** "The form clears on rotation because we never put the draft into onSaveInstanceState."
**Related:** Bundle, activity lifecycle, process death, SavedStateHandle
**Plain:** A last chance for an app screen to jot down what you were doing. When the screen is rebuilt, it reads the note and puts things back.
**Simple:** Before closing a book you slip in a bookmark. You don't copy the whole book, only note where you were.

### SavedStateHandle
**Meaning:** A key-value store handed to a ViewModel whose contents survive the system killing the app process in the background. It uses the same saved-state mechanism as activities, so it suits small values such as a search query or a selected ID.
**Usage:** "Keep the selected order ID in SavedStateHandle so the detail screen still works after process death."
**Related:** ViewModel, onSaveInstanceState, process death, Bundle
**Plain:** A small memory for a screen's logic that lasts even if the phone shuts the app down to save memory. It holds only a few important facts.
**Simple:** You note your parking spot number on your phone. Even if you forget everything over lunch, the number gets you back to the car.

### Handler message and Runnable
**Meaning:** The two kinds of work you can send to an Android thread through a Handler. A Runnable carries the code to run, while a Message carries data such as a number code that the Handler's handleMessage method interprets. Both wait in the thread's queue and run one at a time.
**Usage:** "Just post a Runnable with a delay, and remember to remove it when the screen is destroyed."
**Related:** Handler, Looper, MessageQueue, main thread
**Plain:** Two ways of handing a job to a running part of an app. One hands over the instructions themselves, the other a short note that says which job to do.
**Simple:** You can give a helper written steps to follow, or just say "number three" from a list they already know.

### MessageQueue
**Meaning:** The list of pending messages and Runnables belonging to an Android thread that has a Looper, ordered by the time each is due. The Looper takes them out one by one, so a slow item on the main thread delays input handling and drawing behind it.
**Usage:** "The tap handler runs late because the MessageQueue is clogged with our progress updates."
**Related:** Looper, Handler message and Runnable, main thread, jank
**Plain:** The waiting line of jobs for one worker inside an app. Jobs are done in turn, so one slow job makes everything behind it wait.
**Simple:** A checkout line with one cashier. A customer with a huge cart holds up everyone, including the person buying a single banana.

### Java threads and ExecutorService
**Meaning:** The Java way to run Android work off the main thread. A Thread runs one piece of code, while an ExecutorService keeps a pool of threads and accepts tasks for them. Results must be posted back to the main thread, and cancellation has to be handled by hand.
**Usage:** "This legacy screen still uses an ExecutorService, so don't forget to shut it down."
**Related:** thread pool, Handler message and Runnable, coroutine, runOnUiThread
**Plain:** An older method for letting an app do slow things in the background. The programmer manages the background workers and brings results back to the screen.
**Simple:** Hiring a few helpers and handing each a task slip. You must tell them when to go home, or they stay on.

### runOnUiThread
**Meaning:** An Activity method that runs a piece of code on the main thread, right away if already there, otherwise by posting it to the queue. It is used when background work needs to update views, which Android only allows from the main thread.
**Usage:** "The crash is from setting the text inside the network callback, wrap it in runOnUiThread."
**Related:** main thread, Handler message and Runnable, Dispatchers.Main, CalledFromWrongThreadException
**Plain:** A way to say "do this part on the worker that draws the screen". Only that worker is allowed to change what you see.
**Simple:** A backstage helper may not walk onto the stage, so they pass the prop to the actor who is already out there.

### CoroutineScope
**Meaning:** The owner of a group of coroutines, defining how long they may live and on which context they run. Canceling the scope cancels everything started in it. Android provides viewModelScope and lifecycleScope, tied to a ViewModel and a screen.
**Usage:** "Launch it in viewModelScope, not a global scope, or the request keeps running after the user leaves."
**Related:** structured concurrency, viewModelScope, Job and cancellation (coroutine Job), Dispatchers
**Plain:** A container for background tasks in an app. Closing the container stops all the tasks inside it.
**Simple:** A power strip with several devices plugged in. Flip its one switch and they all go off together.

### Job and cancellation (coroutine Job)
**Meaning:** A Job is the handle returned when a coroutine is launched, used to check, wait for or cancel it. Cancellation is cooperative: the coroutine stops at a suspension point or when it checks isActive, and canceling a parent Job also cancels its children.
**Usage:** "Cancel the previous search Job before starting a new one, or old results can overwrite new ones."
**Related:** CoroutineScope, structured concurrency, launch vs async (coroutine builders), CancellationException
**Plain:** A remote control for a background task. You can ask it to stop, and a well-written task notices and stops.
**Simple:** You call a friend who is on the way to buy pizza and say never mind. It works only if they pick up the phone.

### launch vs async (coroutine builders)
**Meaning:** Two ways to start a Kotlin coroutine. launch returns a Job and is for work with no result, such as saving a setting. async returns a Deferred whose value you get with await, which is useful for running several requests side by side.
**Usage:** "Use async for the profile and the orders, then await both before building the screen."
**Related:** CoroutineScope, Job and cancellation (coroutine Job), Deferred, suspend function
**Plain:** One way starts a task and expects nothing back. The other starts a task and later collects its answer.
**Simple:** Asking someone to water the plants versus asking them to fetch the mail. Only the second ends with them handing you something.

### withContext
**Meaning:** A suspending Kotlin function that runs a block on another context, usually a different dispatcher, then resumes the caller with the block's result. In Android apps it moves file or database work to Dispatchers.IO without callbacks.
**Usage:** "Wrap the file read in withContext(Dispatchers.IO) so it stays off the main thread."
**Related:** Dispatchers, suspend function, CoroutineScope, main thread
**Plain:** It moves one step of a task to a background worker, waits for the answer and then carries on where it was.
**Simple:** You step into the storeroom to count boxes, then come back to the counter with the number and continue serving.

### structured concurrency
**Meaning:** The Kotlin coroutine rule that every coroutine starts inside a scope and has a parent. The parent waits for its children, canceling it cancels them, and a failure travels upward. On Android this keeps requests from running on after their screen is gone.
**Usage:** "With structured concurrency, closing the screen cancels the uploads it started without extra code."
**Related:** CoroutineScope, Job and cancellation (coroutine Job), viewModelScope, SupervisorJob
**Plain:** Every background task in the app has something in charge of it. When that ends, its tasks end too, so none are forgotten and left running.
**Simple:** A school trip where every child belongs to a group leader. The bus only leaves when each leader has collected their whole group.

### StateFlow vs LiveData
**Meaning:** Two holders of a current value that the UI can observe. LiveData is an Android class that follows the screen lifecycle by itself. StateFlow is part of Kotlin coroutines, needs an initial value, works outside Android and should be collected in a lifecycle-aware way.
**Usage:** "New ViewModels expose StateFlow, and we only keep LiveData where the XML screens already rely on it."
**Related:** ViewModel, repeatOnLifecycle, cold flow vs hot flow, Jetpack Compose
**Plain:** Both keep the latest value and tell the screen when it changes. One pauses for hidden screens by itself, the other needs the screen code to do that.
**Simple:** Two kinds of scoreboard. One dims itself when the room is empty, the other keeps glowing unless someone sets it to pause.

### cold flow vs hot flow
**Meaning:** A cold Kotlin Flow runs its producer only when collected, separately for each collector. A hot flow, such as StateFlow or SharedFlow, exists and can emit with or without collectors, and collectors share it. In apps this decides whether a request or sensor reading starts twice.
**Usage:** "That repository Flow is cold, so two screens collecting it fire two network calls."
**Related:** StateFlow vs LiveData, SharedFlow, stateIn, repeatOnLifecycle
**Plain:** A cold stream starts fresh for each listener. A hot stream is already running, and listeners join whatever is going on.
**Simple:** A recorded video starts from the beginning for each viewer. A live broadcast carries on whether you tune in or not.

### repeatOnLifecycle
**Meaning:** A suspending AndroidX function that runs a block each time a screen reaches a chosen lifecycle state and cancels it when the screen drops below that state. It is the usual way to collect flows in activities and fragments only while visible.
**Usage:** "Collect inside repeatOnLifecycle with STARTED, otherwise the screen keeps updating in the background."
**Related:** lifecycle-aware component (LifecycleOwner, LifecycleObserver), StateFlow vs LiveData, lifecycleScope, collectAsStateWithLifecycle
**Plain:** It lets an app listen for updates only while you can see the screen, and start listening again when you come back.
**Simple:** You pause your headphones when someone talks to you and press play when they're done, instead of letting the show run unheard.

### Channel (Kotlin Channel)
**Meaning:** A coroutine queue where one side sends values and the other receives them, each value going to only one receiver. Android code often uses it for one-off events such as showing a message, which shouldn't replay after rotation like state would.
**Usage:** "Send the navigation event through a Channel, so rotating the phone doesn't open the screen twice."
**Related:** coroutine, cold flow vs hot flow, SharedFlow, ViewModel
**Plain:** A pipe between two parts of an app. Something put in at one end is taken out once at the other.
**Simple:** A paper ticket in a tray. Whoever picks it up takes it away, so it can't be handled a second time.

### Mutex (Kotlin coroutine Mutex)
**Meaning:** A lock for coroutines that lets one at a time enter a section. A waiting coroutine suspends and frees its thread, so the main thread isn't blocked. Apps use it for things like making sure only one coroutine refreshes an expired login token.
**Usage:** "Guard the token refresh with a Mutex, or five failed requests will all refresh at once."
**Related:** withContext, coroutine, race condition, token refresh
**Plain:** A turn-taking rule for background tasks in an app. While one uses the shared thing, the others pause politely without tying up a worker.
**Simple:** People take a number at a counter and sit down to wait, rather than standing in the doorway and blocking it.

### null safety (Kotlin nullable types)
**Meaning:** Kotlin separates types that may hold null, written with a question mark, from types that can't, and the compiler makes you handle the missing case. Android code meets this often with intent extras and views, and values from Java can still slip through unchecked.
**Usage:** "The intent extra is a String?, so give it a fallback instead of forcing it with !!."
**Related:** safe call operator, Elvis operator, platform type, NullPointerException
**Plain:** The language makes the programmer say what happens when a value is empty, so the app is less likely to crash on a blank.
**Simple:** A form that won't let you submit until every box that might be empty has an answer for that case.

### data class
**Meaning:** A Kotlin class meant to hold values, for which the compiler writes equals, hashCode, toString and copy. App code uses it for UI state and API responses, where copy makes a changed version and equality helps skip needless screen updates.
**Usage:** "Make the UI state a data class and update it with copy instead of mutating fields."
**Related:** StateFlow vs LiveData, sealed class and sealed interface, immutability, recomposition
**Plain:** A short way to describe a bundle of related facts, such as a name and a price. The tools for comparing and copying come for free.
**Simple:** A contact card. Two cards with the same details count as the same, and you can photocopy one and change just the phone number.

### sealed class and sealed interface
**Meaning:** Kotlin types whose direct subtypes are all known at compile time, so a when expression can be checked to cover every case. Apps use them for screen states such as loading, success and error.
**Usage:** "Add an Empty case to the sealed interface and the compiler will point to every screen that ignores it."
**Related:** data class, enum, when expression, UI state
**Plain:** A fixed list of possible situations. The compiler warns if the code forgets to deal with one of them.
**Simple:** A traffic light can only be red, yellow or green, and a driver needs to know what to do for each.

### companion object
**Meaning:** A single object declared inside a Kotlin class whose members are called through the class name, used where Java would use static. Android code puts intent keys, log tags and factory functions such as newInstance there.
**Usage:** "Put the extra key in the companion object so the caller and the activity share the same constant."
**Related:** const val, object declaration, factory function, Intent
**Plain:** A shared corner of a class for things that belong to the class as a whole, not to any single copy of it.
**Simple:** A car model's brochure lists facts true for every car of that model, while each car has its own mileage.

### extension function (Kotlin)
**Meaning:** A function declared outside a type but called as if it were a member of it. It doesn't modify the class and can't reach its private parts. Android KTX uses many of them to shorten calls on framework classes.
**Usage:** "I added a View.hide() extension function so we stop repeating the visibility line."
**Related:** Android KTX, scope functions (let, apply, run, also, with), utility class
**Plain:** A way to teach an existing kind of object a new trick without opening it up and changing it.
**Simple:** Clipping a bottle opener onto your keyring. The keys are unchanged, but the ring can now do one more thing.

### lateinit and lazy
**Meaning:** Two ways to delay setting a Kotlin property. lateinit var is assigned later by your code, such as in onCreate, and throws if read too early. by lazy computes a val the first time it is read and then keeps it.
**Usage:** "The adapter is lateinit, and we crash because the callback reads it before onCreate sets it."
**Related:** null safety (Kotlin nullable types), property delegation, onCreate
**Plain:** One says "I promise to fill this in later". The other says "work this out only when someone first asks".
**Simple:** An empty name tag you must write on before the party, versus soup that is only cooked when the first person asks for it.

### scope functions (let, apply, run, also, with)
**Meaning:** Five Kotlin functions that run a block with one object in focus. They differ in how the block refers to it, as this or it, and in whether they return the object or the block's result. Android code uses apply to configure objects and let for nullable values.
**Usage:** "Build the Intent with apply, and please don't nest three scope functions inside each other."
**Related:** extension function (Kotlin), null safety (Kotlin nullable types), lambda
**Plain:** Small shortcuts for doing several things to one item without repeating its name every time.
**Simple:** Instead of saying "the car" before each step, you stand next to it and say: wash, dry, polish.

### Java in Android
**Meaning:** The original main language for Android apps. Kotlin is now Google's preferred choice, but many codebases and libraries are still Java, both can live in one project, and Android's runtime supports only the Java library features each platform level or desugaring provides.
**Usage:** "The payment module is still Java, so call it from Kotlin and migrate it file by file."
**Related:** Kotlin, Java-Kotlin interoperability, desugaring, ART
**Plain:** Java is the older language for building Android apps. Lots of existing apps still contain it, next to the newer language Kotlin.
**Simple:** An old house with some original wiring and some new. Both work together while rooms are updated one at a time.

### findViewById
**Meaning:** The classic Android method that searches a view hierarchy for the view with a given ID and returns it. It fails or returns null if the ID isn't in the current layout, which is why view binding is often preferred.
**Usage:** "findViewById returns null here because you're calling it before setContentView."
**Related:** view binding, setContentView and setContent, R class (R.id, R.string), View
**Plain:** The way old-style app code grabs a particular button or label on the screen by its name tag.
**Simple:** Walking through a coat room checking tags until you find number 27. If it isn't in this room, you come back empty-handed.

### setContentView and setContent
**Meaning:** The two calls that give an activity its UI. setContentView takes an XML layout or a View, while setContent from AndroidX takes a Compose lambda. Both are normally called in onCreate.
**Usage:** "Replace setContentView with setContent once the whole screen has moved to Compose."
**Related:** Activity, LayoutInflater (inflating a layout), Jetpack Compose, onCreate
**Plain:** The line that tells an empty app screen what to show. Older screens use a layout file, newer ones describe the screen in code.
**Simple:** Putting a picture into an empty frame. You can slot in a printed one or draw straight onto a blank card.

### LayoutInflater (inflating a layout)
**Meaning:** The Android class that reads a compiled XML layout and creates the matching tree of View objects in memory. It is used by setContentView, by list adapters creating rows and by custom views.
**Usage:** "Pass the parent to the LayoutInflater with attachToRoot false, or the row loses its margins."
**Related:** XML layout, RecyclerView, view binding, include, merge and ViewStub
**Plain:** The part that turns a written description of a screen into the actual buttons and text you can see and touch.
**Simple:** Following a furniture assembly sheet. The sheet only describes the chair, and assembling it produces one you can sit on.

### include, merge and ViewStub
**Meaning:** Three XML layout tools. include reuses another layout file, merge drops the extra wrapping container when a layout is included, and ViewStub is an invisible placeholder that inflates its layout only when asked.
**Usage:** "The error panel is rarely shown, so put it behind a ViewStub."
**Related:** LayoutInflater (inflating a layout), view hierarchy, XML layout
**Plain:** Ways to reuse a piece of a screen, avoid useless extra boxes around it, or build it only if it is really needed.
**Simple:** A tent you keep packed in the car and set up only if it rains. Until then it takes almost no room or effort.

### match_parent and wrap_content
**Meaning:** The two special size values in Android layouts. match_parent makes a view as big as its parent allows, and wrap_content makes it just big enough for what is inside.
**Usage:** "Set the button to wrap_content, it stretches across the whole tablet with match_parent."
**Related:** dp, ConstraintLayout, LinearLayout, XML layout
**Plain:** Two ways to size something on screen: fill all the room available, or take only the space the content needs.
**Simple:** A stretchy fitted sheet covers the whole mattress, while a gift box is only as big as the present inside.

### CoordinatorLayout
**Meaning:** An AndroidX container that lets its children react to each other through behaviors, such as a top bar collapsing while a list scrolls or a floating button moving out of the way of a snackbar.
**Usage:** "For the collapsing header, wrap the screen in a CoordinatorLayout and give the list the scrolling behavior."
**Related:** AppBarLayout, NestedScrollView, FloatingActionButton, Snackbar
**Plain:** A screen frame that makes parts move together, for example a large title that shrinks as you scroll.
**Simple:** Automatic doors linked to a floor mat. Stepping on one thing makes another thing move out of your way.

### NestedScrollView
**Meaning:** An Android scrolling container that supports nested scrolling, so it can pass scroll movement to parents such as a collapsing app bar. A RecyclerView placed inside it loses view recycling, because it is asked to lay out all its rows.
**Usage:** "Don't put the RecyclerView inside a NestedScrollView, it inflates all five hundred rows at once."
**Related:** CoordinatorLayout, RecyclerView, ScrollView, jank
**Plain:** A scrollable area that cooperates with the other moving parts of the screen around it.
**Simple:** A small wheel geared to a big one. Turning it can also move the larger part, so the two don't fight each other.

### ViewPager2
**Meaning:** The AndroidX component for swiping between full pages, horizontally or vertically. It is built on RecyclerView, takes a RecyclerView adapter or FragmentStateAdapter, and replaces the older ViewPager.
**Usage:** "The onboarding slides are a ViewPager2 with a dot indicator underneath."
**Related:** RecyclerView, TabLayout, FragmentStateAdapter, fragment
**Plain:** The part that lets you swipe from one full screen of content to the next, like flipping pages.
**Simple:** A photo album where each swipe of your finger turns to the next page.

### TabLayout
**Meaning:** The Material Components view that shows a row of tabs. It is often linked to a ViewPager2 with TabLayoutMediator, so tapping a tab changes the page and swiping the page moves the highlighted tab.
**Usage:** "Attach the TabLayout with a TabLayoutMediator, otherwise the tabs have no titles."
**Related:** ViewPager2, Material Design, bottom navigation
**Plain:** The strip of labels near the top of a screen that lets you switch between sections.
**Simple:** The colored index tabs on a folder. Pick one and you jump straight to that section.

### SurfaceView and TextureView
**Meaning:** Two Android views for content drawn by video, camera or game code. SurfaceView has its own surface composited separately, which is efficient. TextureView draws into the normal view hierarchy, so it can be rotated, faded and animated like other views at a higher cost.
**Usage:** "Use SurfaceView for the video player, we only need TextureView if the preview has to animate."
**Related:** SurfaceFlinger, RenderThread, Surface, CameraX
**Plain:** Two kinds of screen windows for fast moving pictures. One is cheaper to run, the other is easier to bend and animate along with the rest of the screen.
**Simple:** A TV set into a wall plays efficiently but stays put. A portable screen can be tilted and moved, but costs more effort.

### SurfaceFlinger
**Meaning:** The Android system service that collects the surfaces from apps and system UI and composes them into the picture on the display, in step with its refresh. App developers meet it in traces when frames arrive late.
**Usage:** "The trace shows our frame missed the SurfaceFlinger deadline, so it appeared one refresh later."
**Related:** RenderThread, VSync, Perfetto, Hardware Composer
**Plain:** The part of Android that stacks the app, the status bar and other layers into the single image you see.
**Simple:** Someone layering clear sheets on top of each other and showing the audience the combined picture.

### RenderThread
**Meaning:** A separate thread in each Android app process that takes the recorded drawing commands from the main thread and sends them to the GPU. Some animations, such as ripples, can keep running on it while the main thread is busy.
**Usage:** "The main thread is fine here, the time goes into RenderThread uploading that huge bitmap."
**Related:** main thread, SurfaceFlinger, jank, GPU overdraw
**Plain:** A helper inside every app that does the actual painting, so planning the screen and painting it can happen side by side.
**Simple:** An architect hands drawings to a painter. While the architect plans the next wall, the painter covers the current one.

### Scaffold (Compose)
**Meaning:** A Material composable that arranges a screen's standard parts in slots: top bar, bottom bar, floating action button, snackbar host and content. It passes padding values to the content so it isn't hidden behind the bars.
**Usage:** "Apply the Scaffold's inner padding to the list, or the last item hides under the bottom bar."
**Related:** Material Design, TopAppBar, Snackbar, Jetpack Compose
**Plain:** A ready-made frame for an app screen with places for the title bar, the buttons and the main content.
**Simple:** A printed planner page with fixed spaces for the date and notes. You only fill in the boxes.

### Composition and Composer (Compose phases)
**Meaning:** Compose builds a frame in phases: composition runs composable functions to decide what to show, layout measures and places it, and drawing paints it. The Composer is the internal object that records the composition and its changes.
**Usage:** "Read the scroll offset in the layout phase so we skip composition on every pixel."
**Related:** recomposition, Jetpack Compose, Compose compiler plugin, derivedStateOf
**Plain:** To show a screen, Compose first decides what is on it, then where each piece goes, and finally paints it.
**Simple:** Arranging a room: choose the furniture, decide where each piece stands, then look at the finished result with the lights on.

### rememberCoroutineScope
**Meaning:** A Compose function that returns a CoroutineScope tied to the place in the composition where it is called. It is used to start coroutines from event handlers such as clicks, and the scope is canceled when that composable leaves the screen.
**Usage:** "Get a scope with rememberCoroutineScope and launch the snackbar from the onClick."
**Related:** CoroutineScope, LaunchedEffect, Composition and Composer (Compose phases), Scaffold (Compose)
**Plain:** It gives a piece of the screen a way to start a background task when you tap something. The task stops if that piece disappears.
**Simple:** A hotel key card for errands that stops working once you check out.

### LazyColumn key
**Meaning:** A stable, unique value given to each item of a Compose lazy list. It lets Compose match rows to data after inserts, removals or reordering, so remembered state and item animations follow the right row. Without it, identity is based on position.
**Usage:** "Give the LazyColumn a key from the message ID, the checkboxes are jumping to other rows."
**Related:** LazyColumn, recomposition, remember, RecyclerView
**Plain:** A name tag for each row of a list, so the app knows which row is which even after the order changes.
**Simple:** Pupils swap seats. If the teacher tracks chairs, grades get mixed up, but tracking names keeps them right.

### AndroidView and ComposeView (view interop)
**Meaning:** The two bridges between classic Android views and Jetpack Compose. The AndroidView composable places a View, such as a map or ad banner, inside Compose, and ComposeView places Compose content inside an XML or view-based screen.
**Usage:** "There's no Compose version of that chart, so wrap it in AndroidView."
**Related:** Jetpack Compose, XML layout, Fragment, SurfaceView and TextureView
**Plain:** Adapters that let old and new ways of building screens appear together, so an app can change over bit by bit.
**Simple:** A travel plug adapter. Your old charger works in a new socket without being replaced.

### Compose compiler plugin
**Meaning:** A Kotlin compiler plugin that rewrites functions marked @Composable so the Compose runtime can track what they show and which state they read, and skip or rerun them when inputs change. Its reports help explain why something recomposes.
**Usage:** "Check the Compose compiler report, this class is marked unstable and that may stop skipping."
**Related:** recomposition, Composition and Composer (Compose phases), stability, Kotlin
**Plain:** A behind-the-scenes translator that turns the screen code you write into code that can update only the parts that changed.
**Simple:** A stage manager who marks up the script so each actor knows exactly when a scene needs redoing and when to stay put.

### mutableStateListOf
**Meaning:** A Compose function that creates a list whose additions, removals and replacements are observed, so composables reading it update. Changing a field inside an item is not noticed unless that field is itself state.
**Usage:** "A plain ArrayList won't refresh the screen, use mutableStateListOf or hold an immutable list in state."
**Related:** mutableStateOf, recomposition, LazyColumn key, StateFlow vs LiveData
**Plain:** A list that tells the screen whenever items are added or taken away, so what you see stays up to date.
**Simple:** A shop's order board that lights up when a ticket is pinned or removed, but not when someone scribbles on a ticket.

### snapshotFlow
**Meaning:** A Compose function that turns reads of Compose state into a cold Kotlin Flow. It emits a new value when the state read in its block changes to something different, so you can apply flow operators to things like scroll position.
**Usage:** "Use snapshotFlow on the first visible item index to log how far people scroll."
**Related:** cold flow vs hot flow, LaunchedEffect, derivedStateOf, mutableStateListOf
**Plain:** It turns "a value on screen changed" into a stream of updates that other code can filter and react to.
**Simple:** A clerk watching a thermometer who sends a note only when the reading is different from last time.

### resource qualifier (values-night, layout-land)
**Meaning:** A suffix on an Android resource folder that says when its files apply, such as night for dark theme, land for landscape, a language code or a minimum screen width. The system picks the best match for the device at runtime.
**Usage:** "Put the dark colors in values-night instead of checking the theme in code."
**Related:** R class (R.id, R.string), string resources, dark theme, configuration change
**Plain:** Labels on folders that tell the phone which version of a text, color or layout to use for this language or screen.
**Simple:** A wardrobe with shelves marked winter and summer. You reach for whichever fits today's weather.

### R class (R.id, R.string)
**Meaning:** A class generated by the Android build that gives every resource an integer ID, so code can write R.string.title or R.id.button. A broken resource file can stop it being generated and cause many unresolved references at once.
**Usage:** "All those red R references are one typo in an XML file, fix it and rebuild."
**Related:** findViewById, resource qualifier (values-night, layout-land), assets folder vs res folder, Gradle
**Plain:** An automatic index of all the app's texts, images and screen parts, so code can refer to them by name.
**Simple:** A catalog number for every item in a warehouse. You ask for the number and get the right box.

### assets folder vs res folder
**Meaning:** Files in res are compiled resources with IDs and can vary by qualifier such as language or theme. Files in assets are packed as they are, keep their folder structure and are opened by path through AssetManager.
**Usage:** "The offline map data goes in assets, we need to keep the folders and open files by name."
**Related:** R class (R.id, R.string), resource qualifier (values-night, layout-land), AssetManager, APK
**Plain:** One folder is organized by the system and swaps versions to suit the phone. The other is a box of files the app opens itself.
**Simple:** A librarian fetches cataloged books for you in your language, but your own shoebox of papers you dig through by name.

### themed icon (monochrome icon)
**Meaning:** An app icon that the Android launcher recolors to match the user's wallpaper and theme. The app supplies a single-color monochrome layer in its adaptive icon, and only its shape is used for the tint.
**Usage:** "Add a monochrome layer, our icon is the only full-color one on a themed home screen."
**Related:** adaptive icon, Material You, launcher
**Plain:** An app symbol that takes on the colors of your phone's look, so all icons on the home screen match.
**Simple:** A stencil. The shape stays the same, and the paint is whatever color the room is decorated in.

### foreground service type
**Meaning:** A declaration of what an Android foreground service is doing, such as location, media playback or phone call. Newer Android versions require it in the manifest, check matching permissions and limit what some types may do.
**Usage:** "The service crashes on start because we didn't declare a foreground service type for location."
**Related:** foreground service, AndroidManifest.xml, runtime permission, WorkManager
**Plain:** An app that keeps working where you can see it must say why, for example to play music or follow your route.
**Simple:** A parking permit that states the reason, such as delivery or repair, so the warden can check it fits.

### notification priority (channel importance)
**Meaning:** The level that sets how intrusive an Android notification is. On current versions it belongs to the notification channel as importance, from silent to popping up, and after the channel is created the user controls it, not the app.
**Usage:** "Raising the importance in code does nothing, the channel already exists on that phone."
**Related:** notification channel, heads-up notification, push notification, Do Not Disturb
**Plain:** How loudly a message from an app announces itself. The person using the phone has the final say.
**Simple:** A visitor may ring, knock or slip a note under the door, but you decide whether the bell is switched on.

### heads-up notification
**Meaning:** A notification shown briefly as a floating card over whatever is on screen. It generally needs a channel with high importance and is meant for urgent, timely things such as an incoming call or message.
**Usage:** "Order updates shouldn't be heads-up notifications, only the driver-is-outside one."
**Related:** notification priority (channel importance), notification channel, full-screen intent
**Plain:** The little banner that drops down from the top while you're doing something else.
**Simple:** A colleague leaning into your doorway to say your taxi is here, then stepping away again.

### ContentResolver
**Meaning:** The Android object an app uses to query, insert, update and delete data offered by content providers, addressed by content URIs. It is how apps reach contacts, media and files picked by the user, subject to permissions.
**Usage:** "Open the picked file's URI through the ContentResolver, there's no real file path to use."
**Related:** content provider, content URI, CursorLoader and Cursor, FileProvider
**Plain:** The front desk an app goes through to get information held by another part of the phone, such as your contacts.
**Simple:** You don't walk into the records room yourself. You hand the clerk a reference, and the clerk brings what you're allowed to see.

### CursorLoader and Cursor
**Meaning:** A Cursor is a pointer into the rows returned by a database or content provider query, read one row at a time and closed afterward. CursorLoader is an older helper that ran such queries in the background and is now largely replaced.
**Usage:** "Close that Cursor, we're leaking one every time the contact list reloads."
**Related:** ContentResolver, SQLite, Room, ViewModel
**Plain:** A finger moving down the rows of a result table, reading one line at a time.
**Simple:** Reading a long receipt with your thumb marking the current line, and putting the receipt away when you're done.

### bound service
**Meaning:** An Android service that other components connect to with bindService and then call through an interface. It lives as long as someone is bound to it, unless it was also started. Binding can work within one app or across processes.
**Usage:** "The player screen binds to the playback service to get the current position."
**Related:** foreground service, Binder, AIDL, Service
**Plain:** A background part of an app that others can plug into and ask to do things. When the last one unplugs, it can shut down.
**Simple:** A help line that stays open while callers are connected and closes after the last one hangs up.

### JobIntentService and IntentService (deprecated services)
**Meaning:** Two old Android classes that ran queued background tasks one at a time on a worker thread. Both are deprecated, and background execution limits made IntentService unreliable. New code normally uses WorkManager or coroutines.
**Usage:** "That sync still extends IntentService, move it to WorkManager before it bites us."
**Related:** WorkManager, background execution limits, foreground service, bound service
**Plain:** Older ways of doing chores in the background that are no longer recommended. Newer tools do the same job within the phone's current rules.
**Simple:** An old fax machine still in the office. It may work, but everyone has been asked to use email.

### PowerManager and battery optimization exemption
**Meaning:** PowerManager is the Android class for power state and wake locks, and it can tell whether an app is excluded from battery optimization. Apps may ask users for that exemption, but Google Play restricts the direct request to limited use cases.
**Usage:** "Check isIgnoringBatteryOptimizations before telling the user why their alarms arrive late."
**Related:** Doze mode, wake lock, App Standby, WorkManager
**Plain:** Phones hold apps back to save battery. An app can ask to be treated more freely, but needs a good reason.
**Simple:** A building switches off heating at night, and you ask for your office to be left on. Facilities only agree for special work.

### OnBackPressedDispatcher
**Meaning:** The AndroidX class that sends the back action to registered callbacks, the most recently added enabled one first. It replaces overriding onBackPressed and works with the predictive back gesture.
**Usage:** "Register a callback on the OnBackPressedDispatcher and enable it only while there are unsaved changes."
**Related:** predictive back, Navigation component, Activity, back stack
**Plain:** The part that decides what happens when you press or swipe back, such as closing a menu before leaving the screen.
**Simple:** The top sheet on a pile is dealt with first. Only when it's gone does back reach the one below.

### Google Play services (GMS)
**Meaning:** Google's background package on certified Android devices, updated through the Play Store, that gives apps APIs for things like location, Google sign-in, maps and push delivery. Devices without Google Mobile Services lack it, so apps must handle its absence.
**Usage:** "Push doesn't work on that test phone because it has no Google Play services."
**Related:** Firebase Cloud Messaging, Huawei Mobile Services (HMS), Google Play Store
**Plain:** A Google helper built into most Android phones that apps call on for maps, location, sign-in and messages.
**Simple:** Shared utilities in an apartment block. Tenants plug into them instead of each installing their own, and some buildings don't have them.

### Huawei Mobile Services (HMS)
**Meaning:** Huawei's set of services and APIs, including push, location, maps and app distribution through AppGallery, used on Huawei phones that ship without Google's services. Apps targeting them often need separate builds or an abstraction over both.
**Usage:** "Hide push behind an interface so the HMS build can swap in its own provider."
**Related:** Google Play services (GMS), AppGallery, build variant, push notification
**Plain:** Huawei's own helpers for apps on its phones that don't come with Google's.
**Simple:** A country with a different power socket. The appliance is the same, but it needs another plug to connect.

### Android TV D-pad navigation (Leanback)
**Meaning:** Controlling a TV app with the arrow and select buttons of a remote, by moving focus between items. Every control must be reachable and visibly focused. Leanback is the older TV UI library, with Compose for TV as the newer option.
**Usage:** "The settings button can't get focus, so D-pad users on Android TV can't reach it."
**Related:** focus management, Jetpack Compose, ten-foot interface
**Plain:** On a television there is no touching, so you move a highlight around with the remote's arrows and press OK.
**Simple:** Choosing a square on a board by hopping up, down, left or right until the glowing box is on the one you want.

### Bubbles
**Meaning:** An Android feature that shows a conversation as a floating icon over other apps, which expands into a small window. Chat bubbles are built on notifications linked to conversation shortcuts, and users decide whether to allow them. Newer Android versions can also open many other apps in a bubble.
**Usage:** "To support Bubbles, the chat notification needs a conversation shortcut and an embeddable activity."
**Related:** notification channel, conversation shortcut, heads-up notification
**Plain:** A small round chat picture that floats on the screen, so you can reply without leaving what you're doing.
**Simple:** A sticky note with a friend's face on the edge of your desk. Tap it to chat, then get back to work.

### Quick Settings tile
**Meaning:** A button an app can add to Android's pull-down settings panel through a TileService. It offers a fast toggle or shortcut, such as starting a recording, and the user chooses whether to place it.
**Usage:** "Add a Quick Settings tile so people can pause the VPN without opening the app."
**Related:** TileService, app shortcut, widget, notification shade
**Plain:** An extra button next to Wi-Fi and flashlight that controls something in an app.
**Simple:** A spare slot on the light switch panel by the door, wired to one thing you use often.
