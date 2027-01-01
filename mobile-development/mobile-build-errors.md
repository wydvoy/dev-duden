# Mobile builds and errors

Gradle, Xcode and other build terms, and common errors.

### AAPT2 (Android Asset Packaging Tool)
**Meaning:** The Android build tool that compiles resources such as layouts, images and strings and links them with the manifest into the package, generating the resource IDs. Its errors usually point to bad XML, invalid file names or missing resources.
**Usage:** "AAPT2 fails because someone added an image with capital letters in its name."
**Related:** Android resources, R class, AndroidManifest.xml, Gradle
**Plain:** A tool that prepares an Android app's pictures, texts and screen layouts so the phone can use them.
**Simple:** Like a printer's assistant who checks every picture and caption, numbers them and binds them into the book.

### Application ID vs namespace
**Meaning:** In Android builds, the application ID identifies the installed app on devices and in the store, while the namespace is the package used for generated classes such as R. They are often equal but can differ, for example with debug suffixes.
**Usage:** "Change the application ID for staging, but leave the namespace alone so imports don't break."
**Related:** package name, R class, applicationIdSuffix, product flavors
**Plain:** One name tells phones and the store which app this is. The other is a name used inside the code.
**Simple:** A person's passport number versus the nickname used at the office: they serve different people and can differ.

### Gradle (Android builds)
**Meaning:** The build system Android projects use. Build files written in Kotlin or Groovy declare plugins, SDK levels, variants and dependencies, and Gradle downloads libraries and runs the tasks that produce an APK or app bundle.
**Usage:** "Add the library in Gradle and sync, then the import will resolve."
**Related:** Android Gradle Plugin, Gradle task (assembleDebug), Gradle sync, Maven repository
**Plain:** The program that gathers all the parts and assembles an Android app from instructions.
**Simple:** Like a site foreman with a work plan: orders the materials, then has each job done in the right order.

### Gradle sync
**Meaning:** The step in which Android Studio reads the Gradle files again and updates its picture of modules, dependencies and variants. It is needed after build file changes, and a failed sync leaves the editor with unresolved references.
**Usage:** "All the imports are red because the Gradle sync failed, check the first error."
**Related:** Android Studio, Gradle (Android builds), version catalog, build variant
**Plain:** The editor rereading the project's shopping list so it knows what parts the app now uses.
**Simple:** After you change a recipe, your kitchen helper rereads it and fetches any new ingredients before you start.

### Gradle task (assembleDebug)
**Meaning:** A named unit of build work that Gradle can run, with dependencies on other tasks. For Android, assembleDebug builds a debug APK, bundleRelease builds a release app bundle and test runs unit tests.
**Usage:** "Run ./gradlew assembleDebug on the command line and see if it fails outside the IDE too."
**Related:** Gradle wrapper, build variant, build artifact, CI/CD
**Plain:** One named job the build program can do, such as "make a test version of the app".
**Simple:** Like the programs on a washing machine: pick one by name and it runs all its steps.

### implementation vs api (Gradle dependency scopes)
**Meaning:** Two ways to declare a library dependency in Gradle. With implementation, the library stays an internal detail of the module, and with api its types are passed on to modules that depend on it. Preferring implementation speeds up builds and hides internals.
**Usage:** "The app module can't see that class because the core module added it as implementation, not api."
**Related:** transitive dependency, multi-module app (feature modules), java-library plugin, build time
**Plain:** A choice about whether a borrowed piece of code is kept private to one part of the app or shared onward.
**Simple:** Borrowing a friend's drill just for your own repairs, versus also lending it to everyone who visits you.

### Maven repository (Google Maven, Maven Central)
**Meaning:** A server that stores libraries under group, name and version so build tools can download them. Android projects list repositories in the settings file, mainly Google's for AndroidX and Play libraries and Maven Central for most open-source ones.
**Usage:** "Gradle can't find it because the SDK is in their own Maven repository, add that URL."
**Related:** Gradle (Android builds), Maven coordinates, AAR, dependency resolution
**Plain:** An online warehouse of ready-made code that the build program orders from.
**Simple:** Like a parts catalog: you give the maker, part name and model number, and the right piece is delivered.

### AAR (Android Archive)
**Meaning:** The package format for an Android library. Unlike a plain JAR it can carry resources, a manifest, native libraries and shrinker rules along with compiled code, which are merged into the app at build time.
**Usage:** "They sent us an AAR, drop it in and watch for a manifest merge conflict."
**Related:** JAR, Android library module, Manifest merger, consumer ProGuard rules
**Plain:** A bundle holding a reusable piece of an Android app, including its pictures and settings.
**Simple:** Like a boxed furniture kit with panels, screws and instructions, where a JAR would be only the panels.

### multi-module app (feature modules)
**Meaning:** An app split into several build modules, such as per feature plus shared core and design modules. It allows parallel and incremental builds, clearer ownership and enforced boundaries, at the price of more build setup and dependency planning.
**Usage:** "Since we split into feature modules, changing checkout no longer recompiles everything."
**Related:** Gradle (Android builds), Swift Package Manager, clean architecture, build time
**Plain:** Building the app as separate parts that fit together, instead of one giant block.
**Simple:** Like sectional furniture: you can rework the corner piece without taking apart the whole sofa.

### desugaring (core library desugaring)
**Meaning:** The Android build step that rewrites newer Java language features and library calls so they run on older Android versions. Core library desugaring adds support for APIs such as java.time and must be enabled in the build file.
**Usage:** "It crashes on old phones using java.time, turn on core library desugaring."
**Related:** D8, minimum supported version, backward compatibility, Gradle (Android builds)
**Plain:** The build tool translates newer code features into older forms that older phones understand.
**Simple:** Like rewriting a modern recipe so it works in grandma's oven without the new fan setting.

### Android SDK Manager
**Meaning:** The tool, in Android Studio or as the sdkmanager command, that installs and updates SDK platforms, build tools, platform tools, emulator images and the NDK. Builds fail when the required platform or license acceptance is missing.
**Usage:** "CI says the platform isn't installed, add it with the Android SDK Manager and accept the licenses."
**Related:** Android SDK, Android Studio, AVD (Android Virtual Device), NDK
**Plain:** A downloader for the Android parts a developer needs. SDK means software development kit.
**Simple:** Like picking which tool heads to add to a drill: you fetch only the ones your current job needs.

### AVD (Android Virtual Device)
**Meaning:** A saved configuration for the Android Emulator: device profile, screen, system image, memory and storage. Teams create several to check different API levels and screen sizes, and can wipe or cold boot one that misbehaves.
**Usage:** "Make an AVD with the oldest API level we support and a small screen."
**Related:** Android Emulator, emulator vs simulator, system image, Device Manager
**Plain:** A made-up Android phone on your computer, with settings you choose, for trying apps.
**Simple:** Like a character you set up in a game: pick its size and age once, then load it whenever you want.

### adb logcat and adb shell (common adb commands)
**Meaning:** adb is the command line bridge to a connected Android device. logcat streams the system and app logs, shell runs commands on the device, and install, uninstall and devices handle apps and list what is connected.
**Usage:** "Run adb logcat while you reproduce it and send me the stack trace."
**Related:** logging, USB debugging, dumpsys, Logcat
**Plain:** Typed commands on a computer that let you read a connected phone's diary and tell it what to do.
**Simple:** Like a walkie-talkie to the phone: you can listen to what it reports and give it instructions.

### dumpsys
**Meaning:** A command run through adb shell that prints the current state of Android system services, such as activity, meminfo, battery, alarm or jobscheduler. Developers use it to see memory use, the activity stack or why background work is not running.
**Usage:** "Check dumpsys jobscheduler to see which constraint is holding our job back."
**Related:** adb logcat and adb shell, JobScheduler, Memory Profiler, Doze mode
**Plain:** A command that asks an Android phone for a detailed status report about what its parts are doing.
**Simple:** Like asking the front desk for the full list of who's in the building and what room they're in.

### ActivityNotFoundException
**Meaning:** The exception Android throws when an app starts an intent and no activity can handle it, for example no browser or mail app is available, or your own activity is missing from the manifest. Catch it or offer another path.
**Usage:** "Wrap the email intent, on that tablet it throws ActivityNotFoundException because there's no mail app."
**Related:** implicit intent, intent filter, AndroidManifest.xml, package visibility
**Plain:** The app asked the phone to open something, and nothing on the phone knows how.
**Simple:** Asking at a hotel desk for someone to repair a violin, when nobody in the building does that.

### ambiguous layout (unsatisfiable constraints)
**Meaning:** Auto Layout problems where the rules for a view are incomplete, giving more than one valid position, or contradict each other, so the system breaks one and logs it. The view debugger and the console messages show which constraints are involved.
**Usage:** "The console prints unsatisfiable constraints, the fixed height fights the top and bottom pins."
**Related:** Auto Layout, constraint priority, view hierarchy debugger, UIStackView
**Plain:** The instructions for where things go on screen are either incomplete or impossible to follow all at once.
**Simple:** Telling a painter to hang a picture one meter from the floor and also two meters from it.

### mixed-language target (Swift and Objective-C)
**Meaning:** An app or framework target that compiles both Swift and Objective-C. Swift sees Objective-C through a bridging header or module map, and Objective-C sees Swift through a generated header, limited to declarations that Objective-C can express.
**Usage:** "In our mixed-language target the Swift struct isn't visible to Objective-C, make it a class."
**Related:** bridging header, Objective-C, @objc, interoperability
**Plain:** One part of an app written in two programming languages that have to understand each other.
**Simple:** A team where some speak only one language, so a phrase book decides which messages can pass between them.

### static vs dynamic framework
**Meaning:** A static framework's code is copied into the app binary when it is built, while a dynamic framework stays a separate file loaded when the app runs. Many dynamic ones can slow launch, and static linking into several targets duplicates code.
**Usage:** "Launch got slower after adding all those dynamic frameworks, link some statically."
**Related:** linker, cold start, dyld, XCFramework
**Plain:** Borrowed code is either glued into the app when it's made or kept separate and fetched as the app starts.
**Simple:** Copying a recipe into your own notebook, versus keeping a separate cookbook you must open each time you cook.

### xcconfig
**Meaning:** A plain text file of Xcode build settings that can be assigned to a project or target per configuration. It keeps settings readable in version control and differing per environment, though values set directly in the project override it.
**Usage:** "Put the base URL in the staging xcconfig, and clear the override in the project or it's ignored."
**Related:** build configuration, Info.plist, scheme, environment
**Plain:** A small text file that holds the settings Xcode, Apple's developer program, uses to build an app.
**Simple:** Like a card of oven settings for each dish, kept in a drawer instead of remembered on the dial.

### automatic signing
**Meaning:** The Xcode option that creates and updates certificates, App IDs and provisioning profiles for you based on the team and capabilities. It suits individual development, while CI and large teams often manage signing explicitly to keep builds predictable.
**Usage:** "Leave automatic signing on for debug, but CI uses a fixed profile."
**Related:** provisioning profile, signing certificate, fastlane, entitlement
**Plain:** Xcode takes care of the digital paperwork that proves who made the app.
**Simple:** Like a travel agent handling your visas: easy, until you need to know exactly which papers you hold.

### Xcode Organizer
**Meaning:** The Xcode window for archived builds and field data. You validate and upload archives there and read crash reports and metrics such as energy use, launch time and hangs from users who share diagnostics.
**Usage:** "Open the Xcode Organizer and check whether hangs went up after the last release."
**Related:** archive, crash report, dSYM, MetricKit
**Plain:** A screen in Apple's developer program that keeps finished app packages and shows how they behave for real users.
**Simple:** Like a filing cabinet of every shipment you sent, with the complaint slips that came back attached to each.

### LLDB po command
**Meaning:** A debugger command, short for print object, that evaluates an expression while the app is paused and shows its description. It can run code with side effects, and in some cases v or p is faster and more reliable for inspecting variables.
**Usage:** "Type po user in the console at that breakpoint and see if the email is nil."
**Related:** LLDB, breakpoint, Xcode debugger, CustomDebugStringConvertible
**Plain:** A short command typed while an app is paused to show what's inside a particular item.
**Simple:** Pausing the kitchen and lifting one pot lid to see what's in it right now.

### Thread Sanitizer and Address Sanitizer
**Meaning:** Runtime checkers you switch on in the scheme's diagnostics. Thread Sanitizer reports data races between threads, and Address Sanitizer reports use of freed memory and out of bounds access. They slow the app, cannot run together and only see code that actually executes.
**Usage:** "That random crash smells like memory corruption, run the tests with Address Sanitizer."
**Related:** race condition, EXC_BAD_ACCESS, Xcode diagnostics, Main Thread Checker
**Plain:** Extra watchdogs used during testing that point out dangerous mistakes with memory or with tasks running at once.
**Simple:** Like a smoke detector fitted during renovation: it names the room where trouble starts, but only if something happens there.

### Gradle build failed
**Meaning:** The general message that an Android build stopped. The real cause is usually higher up in the output, at the first error line or the "What went wrong" section, and running the task with --stacktrace or --info adds detail.
**Usage:** "'Gradle build failed' tells us nothing, scroll up to the first red line."
**Related:** Gradle task (assembleDebug), build log, Gradle wrapper, clean build and invalidate caches
**Plain:** The app couldn't be put together. The reason is written somewhere earlier in the long list of messages.
**Simple:** Like a car's warning light: it says something is wrong, and you need the detailed readout to know what.

### Could not resolve dependency
**Meaning:** A Gradle error saying a requested library or version cannot be found or downloaded. Typical causes are a typo in the coordinates, a missing repository, offline mode, a proxy or credentials problem, or incompatible variant attributes.
**Usage:** "Could not resolve that dependency, are we even pointing at the repository it's published to?"
**Related:** Maven repository, dependency conflict (version clash), version catalog, Gradle offline mode
**Plain:** The build program tried to fetch a piece of borrowed code and couldn't get it.
**Simple:** An online order that fails because the part number is wrong, the shop isn't on your list or the internet is down.

### duplicate class error
**Meaning:** An Android build error saying the same fully qualified class arrives from two places, often because one library exists under two names or an old and new artifact are both included. Aligning versions or excluding one dependency fixes it.
**Usage:** "We get a duplicate class error since adding that SDK, it bundles an old copy of the same library."
**Related:** transitive dependency, dependency conflict (version clash), exclude rule, Gradle dependency tree
**Plain:** Two borrowed packages each bring a piece with the exact same name, and the build doesn't know which to use.
**Simple:** Two guests on the list with identical names and only one chair reserved: someone has to be crossed off.

### dependency conflict (version clash)
**Meaning:** Two parts of an app require different versions of the same library or SDK. The build tool picks one or refuses, and a wrong pick can cause build errors or crashes at runtime. Dependency trees show who asks for what.
**Usage:** "Two plugins pin different versions of the same pod, we have a version clash."
**Related:** transitive dependency, lock file, semantic versioning, Gradle dependency tree
**Plain:** Different pieces of borrowed code each insist on a different edition of something they share.
**Simple:** Two roommates need the one thermostat set differently: it can only be at one temperature, and someone may suffer.

### transitive dependency
**Meaning:** A library your app gets because another library needs it, not because you asked for it. It still ships in the app and can add size, permissions, privacy declarations, vulnerabilities or version conflicts, so inspect the dependency tree.
**Usage:** "We never added that tracker, it came in as a transitive dependency of the ad SDK."
**Related:** dependency, Manifest merger failed, privacy manifest, Gradle dependency tree
**Plain:** Borrowed code that arrives along with other borrowed code, without you choosing it directly.
**Simple:** You invite one friend to dinner and they bring their dog. You now have a dog in your apartment.

### lock file (Podfile.lock, pubspec.lock)
**Meaning:** A file written by the package manager that records the exact versions resolved, so every machine and CI build the same app. Apps should commit it, and it changes on purpose when you update dependencies.
**Usage:** "Commit the Podfile.lock, otherwise CI pulls newer pods than we tested."
**Related:** CocoaPods, pub, Package.resolved, reproducible build
**Plain:** A list of exactly which editions of borrowed code were used, so everyone gets the same ones.
**Simple:** A shopping receipt naming brand and size, so the next person buys precisely the same items and not just "some flour".

### Android Gradle Plugin and Gradle version mismatch
**Meaning:** A build failure because the Android Gradle Plugin and the Gradle version in the wrapper are not a supported pair. Each plugin release needs a minimum Gradle version and certain JDK and Android Studio versions, listed in the compatibility table.
**Usage:** "After bumping the plugin we hit a Gradle version mismatch, update the wrapper too."
**Related:** Gradle wrapper, Android Gradle Plugin, JAVA_HOME and JDK version, AGP Upgrade Assistant
**Plain:** Two build tools that work as a pair are on editions that don't fit each other.
**Simple:** A new phone charger plug with an old socket: both are fine on their own but won't connect.

### unsupported class file major version
**Meaning:** An error meaning a tool met compiled Java code of a version it cannot read. In Android builds it usually means the JDK running Gradle is newer than that Gradle or plugin supports, or a library was compiled for a newer Java.
**Usage:** "Unsupported class file major version again, your terminal is using a newer JDK than the IDE."
**Related:** JAVA_HOME and JDK version, Gradle wrapper, Android Gradle Plugin, bytecode
**Plain:** One tool was handed a file made by a newer Java than it knows how to read.
**Simple:** An old player given a disc in a newer format: nothing wrong with the disc, the player just can't read it.

### JAVA_HOME and JDK version
**Meaning:** JAVA_HOME is the environment variable pointing at the Java Development Kit that command line builds use. Android Studio has its own Gradle JDK setting, so a build can work in one place and fail in the other.
**Usage:** "It builds in Studio but not in the terminal, check what JAVA_HOME points to."
**Related:** Gradle JDK setting, Java toolchain, unsupported class file major version, CI/CD
**Plain:** A setting that tells the computer which copy of Java to use for building. JDK means Java Development Kit.
**Simple:** Two kettles in the kitchen and a note saying which to use. Change the note and you boil with the other one.

### Manifest merger failed
**Meaning:** A build error raised when the app's AndroidManifest.xml and those of its libraries or variants declare conflicting values, such as different minimum SDKs or attributes. The merged manifest view shows the source, and tools attributes can override it.
**Usage:** "Manifest merger failed on allowBackup, add tools:replace if we want our value to win."
**Related:** AndroidManifest.xml, AAR, minimum supported version, build variant
**Plain:** The app and its borrowed parts each filled in the same settings form differently, and the build won't guess.
**Simple:** Two people fill in one event form with different start times, and it can't be printed until someone decides.

### INSTALL_FAILED_UPDATE_INCOMPATIBLE
**Meaning:** An Android install error saying an app with the same application ID is already on the device but signed with a different key. Uninstall the old one, which deletes its data, or sign with the original key.
**Usage:** "You've got the store version on there, that's why the debug install says update incompatible."
**Related:** APK signing, debug keystore, Application ID, Play App Signing
**Plain:** The phone won't replace an app with one that seems to come from someone else.
**Simple:** A courier may not swap your parcel for another unless the sender's seal matches the original.

### INSTALL_FAILED_VERSION_DOWNGRADE
**Meaning:** An Android install error saying the APK has a lower versionCode than the installed app. Uninstall first, which removes its data, or raise the version code. adb can allow a downgrade for debuggable builds with the -d option.
**Usage:** "Switching back to the old branch gives version downgrade, uninstall the app first."
**Related:** versionCode, adb, install, update and uninstall, build number
**Plain:** The phone already has a newer copy of the app and refuses to put an older one over it.
**Simple:** A library won't replace its latest edition with an older printing unless you remove the new one first.

### INSTALL_PARSE_FAILED_NO_CERTIFICATES
**Meaning:** An Android install error meaning the package manager found no valid signature in the APK. Common causes are an unsigned release build, a file modified after signing or a signature scheme the device's version does not understand.
**Usage:** "You installed the unsigned release APK, add a signing config for that build type."
**Related:** APK signing, signing config, apksigner, release build
**Plain:** The app file has no valid digital signature, so the phone won't accept it.
**Simple:** An unsigned check: the amount may be right, but the bank won't take it.

### App not installed
**Meaning:** A vague message Android shows after a failed APK install. Causes include a conflicting signature, a lower version, not enough storage, an incompatible CPU architecture or minimum version, or a damaged file. Installing with adb shows the specific error code.
**Usage:** "'App not installed' could be anything, plug it in and use adb install to get the real reason."
**Related:** adb, INSTALL_FAILED_UPDATE_INCOMPATIBLE, sideloading, mobile CPU architecture
**Plain:** The phone says it couldn't add the app but doesn't tell you why.
**Simple:** A shop's card reader that only says "declined": you have to ask the bank to learn the reason.

### device unauthorized (adb unauthorized)
**Meaning:** adb sees the phone but the phone has not accepted this computer's debugging key. Unlock the screen and allow the prompt. If none appears, revoke USB debugging authorizations, reconnect or restart the adb server.
**Usage:** "adb devices says unauthorized, look at the phone, there's a popup waiting."
**Related:** USB debugging, adb, developer options, RSA key fingerprint
**Plain:** The computer can see the phone, but the phone hasn't said yes to trusting it.
**Simple:** Someone rings your doorbell and you haven't looked through the peephole and let them in yet.

### NullPointerException (NPE)
**Meaning:** The exception thrown when code uses a reference that holds no object. In Android apps it often comes from Java code, forced unwrapping with !! in Kotlin, or touching a view binding after the view was destroyed.
**Usage:** "The NPE is in the callback, the fragment's view is already gone by then."
**Related:** null safety, Kotlin, view binding, stack trace
**Plain:** The app tried to use something that wasn't there, and stopped.
**Simple:** Reaching to sit on a chair that someone has already carried out of the room.

### NetworkOnMainThreadException
**Meaning:** The exception Android throws when an app performs network access on the main thread. Move the request to a background thread, coroutine dispatcher or a networking library's asynchronous call, and update the UI when it returns.
**Usage:** "NetworkOnMainThreadException, that blocking call needs to run on the IO dispatcher."
**Related:** blocking the main thread, coroutine dispatcher, StrictMode, asynchronous code
**Plain:** Android stops the app from waiting for the internet on the part that keeps the screen responding.
**Simple:** A lifeguard isn't allowed to leave the pool to stand in line at the post office: someone else has to go.

### IllegalStateException after onSaveInstanceState
**Meaning:** The crash when a fragment transaction is committed after the activity has saved its state, often from a delayed callback while the app is in the background. Run UI changes only while the lifecycle is active.
**Usage:** "The dialog shows when the download finishes in the background, hence the IllegalStateException."
**Related:** FragmentManager, activity lifecycle, repeatOnLifecycle, saved instance state
**Plain:** The app tried to change the screen after the phone had already noted down how it looked and set it aside.
**Simple:** Moving furniture after the insurance photos were taken: the record no longer matches, so it isn't allowed.

### CalledFromWrongThreadException
**Meaning:** The Android crash raised when code changes a view from a thread other than the one that created it, normally the main thread. Post the update back to the main thread or collect results in a main-dispatcher coroutine.
**Usage:** "You're setting the text from the OkHttp callback, that's your CalledFromWrongThreadException."
**Related:** main thread, runOnUiThread, Dispatchers.Main, callback
**Plain:** Only one worker in the app may change what's on the screen, and another one tried.
**Simple:** A stagehand walking on mid-play to rearrange the set, when only the actor on stage may touch it.

### Resources.NotFoundException
**Meaning:** The Android exception for a resource ID that cannot be loaded. Typical causes are passing a number where a string ID is expected, such as setText with an integer, or a resource that exists only for some configurations or was removed by shrinking.
**Usage:** "setText(count) throws Resources.NotFoundException, it thinks the number is a string ID."
**Related:** R class, Android resources, resource qualifiers, resource shrinking
**Plain:** The app asked for a piece of text or a picture that it can't find.
**Simple:** Asking a cloakroom for ticket number 57 when no coat was ever hung under that number.

### SecurityException (missing permission)
**Meaning:** The exception Android throws when a call needs a permission the app does not hold, either because the manifest lacks it or a runtime permission was denied or revoked. Check the grant right before using the protected feature.
**Usage:** "It's a SecurityException on the scan, we never request the nearby devices permission."
**Related:** runtime permission, AndroidManifest.xml, permission prompt, checkSelfPermission
**Plain:** The phone blocked something the app isn't allowed to do.
**Simple:** Your badge doesn't open that door, and trying it sets off a beep instead of letting you in.

### ClassNotFoundException after minification
**Meaning:** A crash in release builds because the code shrinker removed or renamed a class that is looked up by name at runtime, through reflection, serialization or the manifest of a library. A matching keep rule fixes it.
**Usage:** "Only release crashes with ClassNotFoundException, R8 renamed a model we load by name."
**Related:** code shrinking (R8), keep rule, reflection, mapping file
**Plain:** While slimming down the app, the build tool threw away or renamed a part the app later asks for.
**Simple:** Relabeling every box when moving house, then searching for the one still called "kitchen".

### keep rule (ProGuard rules)
**Meaning:** A line in a shrinker configuration file, read by R8, that protects named classes or members from being removed, renamed or optimized. Keep them narrow, because broad rules undo the size savings. Libraries can ship their own rules.
**Usage:** "Add a keep rule for the model package so the JSON field names survive release builds."
**Related:** code shrinking (R8), code obfuscation, reflection, ClassNotFoundException after minification
**Plain:** A note to the build tool saying "leave this part exactly as it is" while it trims the app.
**Simple:** Sticky notes saying "do not throw out" on things before someone clears the attic.

### TransactionTooLargeException
**Meaning:** An Android exception when data sent between processes through Binder exceeds its limited buffer, often from large bitmaps or lists in intent extras or saved state. Pass an ID or file reference and load the data on the other side.
**Usage:** "Stop putting the whole photo list in the bundle, that's the TransactionTooLargeException."
**Related:** Binder, Bundle, saved instance state, intent extra
**Plain:** The app tried to hand too much information from one screen or part of the system to another at once.
**Simple:** Trying to push a sofa through a mail slot. Send a note saying where the sofa is instead.

### CancellationException (coroutines)
**Meaning:** The exception Kotlin coroutines use to signal that a job was cancelled. It is normal behavior and must be allowed to propagate, so a catch of all exceptions should rethrow it, or cancelled work may carry on.
**Usage:** "Your catch block swallows CancellationException, so the loop keeps running after the screen closes."
**Related:** Kotlin coroutines, structured concurrency, coroutine scope, request cancellation
**Plain:** A message inside the app saying "stop this job". If the code ignores it, the job keeps going.
**Simple:** A "stop cooking, the guest left" call. A cook who shrugs it off wastes food on an empty table.

### UnsatisfiedLinkError
**Meaning:** The error Java or Kotlin code gets when a native library cannot be loaded or a native method cannot be found. Usual causes are a missing .so file for the device's processor, a wrong library name or mismatched JNI function signatures.
**Usage:** "UnsatisfiedLinkError only on old phones, we never built the 32-bit library."
**Related:** JNI, NDK, mobile CPU architecture (arm64), CMake in Android projects
**Plain:** The app looked for a specially compiled part and it wasn't there or didn't fit this phone.
**Simple:** A toy that needs a battery: the box has none inside, or one of the wrong size.

### unexpectedly found nil while unwrapping an Optional
**Meaning:** The Swift runtime message when code force unwraps an Optional that has no value, with ! or an implicitly unwrapped property such as a storyboard outlet. Use if let, guard let or a default where absence is possible.
**Usage:** "Unexpectedly found nil on the label, the outlet isn't connected in the storyboard."
**Related:** Optional, optional binding, forced unwrapping, IBOutlet
**Plain:** The code insisted something was there, it wasn't, and the app stopped.
**Simple:** Confidently opening a gift box and biting into the cake you assumed was inside, only to find it empty.

### index out of range
**Meaning:** A crash from reading a list position that does not exist. In apps it often happens when the data behind a scrolling list changes, perhaps from a background update, while the screen still uses the old item count or position.
**Usage:** "Index out of range after deleting a row, the table wasn't told the data changed."
**Related:** RecyclerView, diffable data source, race condition, bounds check
**Plain:** The app asked for item number ten in a list that only has nine.
**Simple:** Walking to seat 31 in a bus that was just swapped for one with only 30 seats.

### EXC_BAD_ACCESS
**Meaning:** An iOS crash type for an invalid memory access, such as using a freed object, following a bad pointer or overflowing the stack. Address Sanitizer, zombie objects and a symbolicated crash report help find the cause.
**Usage:** "EXC_BAD_ACCESS in release only, smells like an unowned reference outliving its object."
**Related:** Thread Sanitizer and Address Sanitizer, unowned reference, Zombie objects, symbolication
**Plain:** The app reached into a part of memory it had no right to, and the system shut it down.
**Simple:** Going to your old apartment with the old key after someone else has moved in.

### SIGABRT
**Meaning:** The signal a process receives when it aborts itself. On iOS it typically follows an uncaught exception, a failed assertion or a fatal framework check, so the console message or last exception backtrace says far more than the signal.
**Usage:** "SIGABRT alone tells us nothing, look for the exception reason just above it."
**Related:** NSException, crash report, assertion, exception breakpoint
**Plain:** The app noticed something was badly wrong and deliberately stopped itself.
**Simple:** A factory worker hitting the emergency stop: the red button isn't the problem, whatever they saw is.

### unrecognized selector sent to instance
**Meaning:** An Objective-C runtime crash when an object receives a message for a method it does not implement. Typical causes are a renamed action still wired in Interface Builder, a wrong type after casting or a freed object's memory being reused.
**Usage:** "Unrecognized selector when you tap the button, the storyboard still points at the old method name."
**Related:** selector, Objective-C, IBAction, message passing
**Plain:** The app asked something to do a task it has no idea how to do.
**Simple:** Asking the mail carrier to fix your sink: wrong person for that request.

### Publishing changes from background threads is not allowed
**Meaning:** A runtime warning from SwiftUI and Combine when an observed property changes off the main thread. Updates may be lost or the app may misbehave, so mark the model with @MainActor or switch to the main actor before assigning.
**Usage:** "Purple warning about publishing changes from background threads, annotate the view model with @MainActor."
**Related:** MainActor, ObservableObject, Published, async/await
**Plain:** Information shown on screen was changed by a worker that isn't allowed to touch the screen.
**Simple:** Only the announcer may update the scoreboard: others must hand over the new score instead of climbing up.

### watchdog termination (0x8badf00d)
**Meaning:** iOS killing an app whose main thread stays unresponsive too long during launch, resume or another system transition. Crash reports show the code 0x8badf00d. Move slow work off startup. The debugger usually disables the watchdog, so test without it.
**Usage:** "The 0x8badf00d reports are all at launch, we run a database migration on the main thread."
**Related:** blocking the main thread, cold start, crash report, data migration
**Plain:** The system lost patience with an app that took too long to respond and closed it.
**Simple:** A referee ending a player's turn because the clock ran out while they were still thinking.

### No such module
**Meaning:** An Xcode error saying an imported module cannot be found. Check that the package or pod is added to this target, that you opened the workspace for CocoaPods, that the module built for this platform and that search paths are correct.
**Usage:** "No such module, did you open the .xcodeproj instead of the workspace?"
**Related:** Swift Package Manager, CocoaPods, build target, derived data
**Plain:** The code asks for a borrowed part by name, and the developer program can't find it.
**Simple:** A recipe says "use the sauce from the top shelf" and there's no such jar in this kitchen.

### Command PhaseScriptExecution failed
**Meaning:** An Xcode error meaning a run script build phase exited with a failure, often from CocoaPods, Flutter, React Native or code generation. The real message is in the script's output above it in the build log.
**Usage:** "PhaseScriptExecution failed, expand the log, the script can't find Node."
**Related:** build script (custom build step), build phase, CocoaPods, build log
**Plain:** One of the extra automatic steps in putting the app together broke. The details are further up in the messages.
**Simple:** On an assembly line, the alarm only says "station three stopped". You walk there to see why.

### undefined symbol (Xcode linker error)
**Meaning:** A link error saying code refers to a function or type whose compiled implementation is not found. A file may be missing from the target, a library or framework not linked, or a binary lacks the architecture being built.
**Usage:** "Undefined symbol for the simulator build only, that library has no simulator slice."
**Related:** linker (mobile builds), build target, XCFramework, fat binary
**Plain:** The app mentions a piece of code that never made it into the final package.
**Simple:** A book says "see chapter nine", but the printer left chapter nine out when binding.

### No signing certificate or profile found
**Meaning:** An Xcode error meaning it lacks a certificate with its private key, or a matching provisioning profile, for the chosen team and bundle ID. Check the team selection, install or create them, or import the key from whoever made the certificate.
**Usage:** "New laptop, no signing certificate found, you need the private key and not just the certificate."
**Related:** signing certificate, provisioning profile, automatic signing, fastlane
**Plain:** The developer program can't find the digital ID that proves who is building the app.
**Simple:** A notary who has the form but left the official stamp at another office: nothing can be certified.

### provisioning profile doesn't include the entitlement
**Meaning:** A signing error raised when the app requests a capability, such as push or app groups, that the profile does not grant. Enable the capability on the App ID, then regenerate and download the profile.
**Usage:** "We added push, but the provisioning profile doesn't include the entitlement yet, regenerate it."
**Related:** entitlement, App ID, provisioning profile, capability
**Plain:** The app wants to use a special feature that its permission slip doesn't list.
**Simple:** Your concert pass says floor only, and you're trying to walk backstage. You need a new pass.

### Could not launch app (untrusted developer)
**Meaning:** A failure to run a development or enterprise signed app on an iPhone because the signing developer has not been trusted on the device. The user approves it under the VPN and Device Management settings, and Developer Mode may also need enabling.
**Usage:** "Xcode installed it but can't launch, go into settings and trust the developer profile."
**Related:** Developer Mode, provisioning profile, signing certificate, sideloading
**Plain:** The iPhone won't open a test app until you confirm you trust whoever made it.
**Simple:** A new babysitter arrives, and they wait at the door until you've said it's fine to let them in.

### missing compliance (export compliance)
**Meaning:** The App Store Connect status that holds a build from testing until you answer questions about the encryption it uses, as export rules require. Setting ITSAppUsesNonExemptEncryption in Info.plist answers it in advance, if the answer is accurate.
**Usage:** "The build is stuck on missing compliance in TestFlight, someone has to answer the encryption question."
**Related:** TestFlight, App Store Connect, Info.plist, encryption
**Plain:** Before testers get the app, Apple asks whether it scrambles data, because laws limit exporting some of that technology.
**Simple:** A customs form on a parcel: it waits on the counter until you tick what's inside.

### ITMS error (App Store upload error)
**Meaning:** A code beginning with ITMS that Apple returns by message or email when an uploaded build fails automated checks, for example a missing usage description, an invalid icon, a reused build number or an undeclared API reason. The text names what to fix.
**Usage:** "Got an ITMS email, we're missing a purpose string that one of the SDKs needs."
**Related:** App Store Connect, purpose string, privacy manifest, build number
**Plain:** A numbered rejection note from Apple saying something in the uploaded app package is wrong.
**Simple:** A form returned by the office with a stamped code showing which box you filled in incorrectly.

### clean build and invalidate caches
**Meaning:** Deleting old build output and IDE indexes so everything is rebuilt, using Gradle clean or Android Studio's Invalidate Caches, or Xcode's Clean Build Folder and derived data. It fixes stale state, not real code errors, and the next build is slow.
**Usage:** "The class exists but the IDE can't see it, invalidate caches before you lose the afternoon."
**Related:** derived data, Gradle build cache, incremental build, Gradle sync
**Plain:** Throwing away leftovers from earlier builds so the app is assembled fresh.
**Simple:** Wiping the whiteboard and redoing the sum when old scribbles are confusing you.

### build time (slow builds)
**Meaning:** How long it takes to compile and package the app, which grows with code size, modules, annotation processing and scripts. Measure with build reports, then use incremental builds, caching, modularization and fewer generators.
**Usage:** "A one-line change takes five minutes, we need to look at build time before adding more code generation."
**Related:** incremental build, Gradle build cache, multi-module app, Kotlin Symbol Processing (KSP)
**Plain:** The waiting time while the computer turns code into an app. Long waits slow every change down.
**Simple:** If every tweak to a dish means cooking the whole banquet again, you taste and improve far less often.

### linker (mobile builds)
**Meaning:** The tool that joins compiled object files and native libraries into one binary and resolves references between them. It matters most in Xcode and NDK builds, where it produces undefined or duplicate symbol errors and can strip unused code.
**Usage:** "The linker dropped the category methods from that static library, add the -ObjC flag."
**Related:** undefined symbol (Xcode linker error), static vs dynamic framework, symbol, dead code stripping
**Plain:** The program that fits all the separately built pieces of an app together into one.
**Simple:** The last step of a jigsaw: every piece that expects a neighbor has to find it, or there's a hole.

### fat binary (universal binary)
**Meaning:** A single file containing machine code for several processor architectures. On Apple platforms lipo can inspect or combine them, but it cannot hold device and simulator variants of the same architecture, which is why XCFrameworks are used.
**Usage:** "A fat binary won't work here, the device and simulator are both arm64, ship an XCFramework."
**Related:** XCFramework, mobile CPU architecture (arm64), app thinning, lipo
**Plain:** One file that carries versions of a program for different kinds of processor chips.
**Simple:** A manual printed in several languages inside one cover: each reader uses only their own pages.

### CMake in Android projects
**Meaning:** The tool Android's native build commonly uses to compile C and C++ code with the NDK. A CMakeLists.txt file lists sources and libraries, and Gradle runs it for each processor architecture to produce .so files.
**Usage:** "Add the new .cpp file to CMakeLists, otherwise it never gets compiled."
**Related:** NDK, JNI, CMakeLists.txt, UnsatisfiedLinkError
**Plain:** A helper that builds the parts of an Android app written in the C or C++ programming languages.
**Simple:** A separate work order for the metal workshop: the carpenters' plan only says to fetch the finished hinges.

### build script (custom build step)
**Meaning:** An extra automated command in the app build, such as generating code, uploading symbol files or setting version numbers, added as a Gradle task or Xcode run script phase. Declare its inputs and outputs or it may run needlessly or stale.
**Usage:** "The build script runs on every incremental build because we never declared its outputs."
**Related:** Command PhaseScriptExecution failed, Gradle task (assembleDebug), build phase, build time
**Plain:** A small program of your own that runs while the app is being put together, to do an extra chore.
**Simple:** Like telling the bakery to stamp today's date on every box as it comes down the line.

### GitHub Actions for mobile builds
**Meaning:** Using GitHub's workflow automation to build, test and release apps. Android jobs run on Linux runners, iOS jobs need macOS runners, and caching Gradle or package downloads and storing signing material as secrets keep them quick and safe.
**Usage:** "The iOS job in Actions needs a macOS runner, Linux can't run xcodebuild."
**Related:** CI/CD, workflow, runner, signing secrets in CI
**Plain:** A service on the code-sharing site GitHub that builds your app automatically following a written list of steps.
**Simple:** Like a recurring cleaning schedule pinned to the door: whenever the trigger happens, the listed jobs get done.

### Mac requirement for iOS builds
**Meaning:** Compiling and signing iOS apps relies on Xcode, which runs only on macOS. Teams on Windows or Linux use a Mac for builds, a cloud Mac or a hosted build service, including for cross-platform projects.
**Usage:** "You can write the Flutter app on Windows, but the iOS release has to build on a Mac."
**Related:** Xcode, macOS runner, CI/CD, EAS Build
**Plain:** To make an iPhone app package, a Mac computer has to be involved somewhere, even a rented one.
**Simple:** Like a recipe that only works in one brand of oven: you may prep anywhere but must bake there.

### signing secrets in CI
**Meaning:** The keystores, certificates, private keys and store API keys a build server needs to sign and publish. Keep them in the CI secret store, decode them only during the job, limit who can trigger release workflows and never print or commit them.
**Usage:** "The keystore is in the repo, move it into signing secrets in CI and rotate the passwords."
**Related:** keystore, Play App Signing, fastlane, environment variable
**Plain:** The private digital keys that prove an app is really yours, which the automatic build computer must guard carefully.
**Simple:** A company stamp kept in a safe, taken out only for the moment of stamping and put straight back.

### build artifact (mobile artifact)
**Meaning:** A file produced by a build, such as an APK, app bundle or IPA, plus symbol and mapping files. CI stores them with the version and commit so a tested build can be released unchanged and crashes decoded later.
**Usage:** "Don't rebuild for production, promote the build artifact that QA signed off."
**Related:** Android App Bundle (AAB), IPA file, mapping file, dSYM
**Plain:** The finished files that come out of building an app, ready to install or upload.
**Simple:** The packed, labeled box leaving a factory, kept on the shelf so the exact same one gets shipped.

### mapping file (mapping.txt)
**Meaning:** The file R8 writes that links shortened class and method names back to the originals. Crash reports from obfuscated releases are unreadable without the mapping from that exact build, so archive it or upload it to the crash tool.
**Usage:** "These stack traces are all a.b.c, did the mapping file get uploaded for this release?"
**Related:** code obfuscation, symbolication, code shrinking (R8), crash report
**Plain:** A translation list that turns the shortened names inside a finished app back into the ones developers wrote.
**Simple:** The key to a coded seating plan: without it, "guest 14" means nothing to anyone.

### Gradle properties (gradle.properties, local.properties)
**Meaning:** Two key-value files in Android projects. gradle.properties holds shared build settings such as JVM memory and feature switches, while local.properties holds machine paths like the SDK location and should stay out of version control.
**Usage:** "Raise the JVM memory in gradle.properties, and stop committing your local.properties."
**Related:** Gradle (Android builds), Android SDK, JAVA_HOME and JDK version, build time
**Plain:** Small settings files for the build program: one shared by the team, one just for your own computer.
**Simple:** The house rules on the fridge for everyone, and your own note saying where you keep your keys.

### API key in an app
**Meaning:** Any key compiled into an app can be extracted from the package or seen in traffic, however it is hidden. Ship only keys meant to be public and restrict them by app and usage, and keep real secrets on your server.
**Usage:** "That payment secret can't be an API key in the app, route the call through our backend."
**Related:** secure token storage, backend, key restriction, reverse engineering
**Plain:** A password-like code built into an app can be dug out by anyone who has the app.
**Simple:** A spare key taped inside every copy of a product you sell: sooner or later a buyer finds it.

### .env file in mobile projects
**Meaning:** A file of key-value settings that cross-platform or build tooling reads to inject values per environment. Whatever the app uses ends up inside the shipped package, so the file separates configuration but hides nothing from users.
**Usage:** "Putting it in the .env file keeps it out of git, not out of the app bundle."
**Related:** environment, configuration, API key in an app, build variant
**Plain:** A small list of settings kept outside the code. Anything the app takes from it still travels with the app.
**Simple:** Writing the alarm code on a separate card, then gluing the card inside every product box.
