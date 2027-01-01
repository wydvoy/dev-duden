# iOS Core

### Xcode
**Meaning:** Apple's integrated development environment for building iOS, macOS, watchOS, and tvOS apps. Xcode manages projects, simulators, signing, and App Store submissions.
**Usage:** "Archive the build in Xcode and validate it before uploading."
**Related:** Project, Workspace, Simulator, Codesigning
**Plain:** Xcode is a tool that helps developers create apps for Apple devices. It handles tasks like managing app projects, testing on simulated devices, and preparing apps for the App Store.
**Simple:** Xcode is like a toolbox for making iPhone apps. It helps you test your app on a fake phone screen and send it to the App Store.

### Xcode Project (.xcodeproj)
**Meaning:** The project file describing targets, sources, settings, and build phases. The .pbxproj inside it is a text plist edited by hand at your own risk.
**Usage:** "The new files are in the folder but not yet in the Xcode project."
**Related:** Target, Workspace, Build Settings, Scheme
**Plain:** The file that describes an Apple app project: which code files belong to it, what it builds, its settings and its build steps. Editing its inner file by hand is risky.
**Simple:** A developer drops new photos into the folder, but the app ignores them until they are added to the project's master list.

### Workspace (.xcworkspace, CocoaPods / SPM)
**Meaning:** A container grouping multiple projects and dependencies, notably CocoaPods workspaces. Modern projects increasingly use Swift Package Manager embedded in the project.
**Usage:** "Open the .xcworkspace, not the project, or Pods won't link."
**Related:** CocoaPods, Swift Package Manager, Project, Dependencies
**Plain:** A container that groups several Xcode projects and their outside code libraries so they build together. Many newer projects skip it and add libraries directly inside one project.
**Simple:** A binder holds the app project plus three borrowed code packs. Open the binder, not the single project, or the borrowed parts are missing.

### Target
**Meaning:** A single build product definition (app, extension, framework, or tests) with its own settings and sources. One project holds many targets.
**Usage:** "Add the file to both the app target and the test target."
**Related:** Scheme, Build Settings, Entitlements, Bundle
**Plain:** One thing an Xcode project can build, such as the app, a widget, or a set of tests, each with its own settings and files. A single project often holds several.
**Simple:** One project makes the main app and also its home-screen widget, like one kitchen baking both a cake and cookies.

### Scheme
**Meaning:** A named run/test/archive configuration selecting target, arguments, and environment. Schemes define what builds and runs for a given workflow.
**Usage:** "Use the Staging scheme with its environment variables for QA builds."
**Related:** Target, Configuration, xcconfig, Arguments
**Plain:** A named recipe in Xcode that picks what to build and how to run, test or package it, including settings passed in. Different schemes suit different jobs.
**Simple:** Choosing "Testing" makes the app talk to a practice server; choosing "Real" makes the same app talk to the live one.

### Bundle (App Bundle)
**Meaning:** A structured directory containing the executable, resources, Info.plist, and metadata. iOS treats the bundle as a single signable unit.
**Usage:** "The image is in the bundle but missing from Copy Bundle Resources."
**Related:** Bundle ID, Info.plist, Resources, Code Signing
**Plain:** A folder with a fixed layout holding an app's program, images and description file. Apple's phones treat this whole folder as one item that gets signed and checked together.
**Simple:** An app looks like one icon, but inside it's a tidy folder of the program, pictures and a label file, sealed together.

### Bundle ID
**Meaning:** The unique reverse-DNS identifier for an app, such as com.example.app. Bundle IDs tie provisioning, App Store Connect records, and entitlements together.
**Usage:** "Register the new Bundle ID before Xcode can sign the build."
**Related:** App ID, Provisioning Profile, Entitlements, Team ID
**Plain:** A unique name for an app written like a reversed web address, such as com.example.app. Apple uses it to link the app to its signing, store listing and special permissions.
**Simple:** Two apps are both called "Notes", but one is com.alice.notes and the other com.bob.notes, so the store never mixes them up.

### Info.plist
**Meaning:** The property list declaring app metadata, permissions usage descriptions, background modes, and versioning. Many App Store policies key off Info.plist entries.
**Usage:** "Add the camera usage description to Info.plist or review rejects it."
**Related:** Privacy Manifest, Entitlements, Usage Description, Capabilities
**Plain:** A settings file inside every Apple app that lists its name, version, the reasons it asks for permissions, and what it may do in the background. Store reviews check many of these entries.
**Simple:** An app wants the camera, so its settings file says "to scan receipts". That sentence appears in the popup asking you to allow it.

### Swift
**Meaning:** Apple's primary programming language for iOS, with strong typing, optionals, protocols, and value types. Swift has largely replaced Objective-C for new code.
**Usage:** "Write the new screen in SwiftUI and bridge the legacy module."
**Related:** Objective-C, SwiftUI, Protocol, Optional
**Plain:** Apple's main programming language for building iPhone apps. It is strict about what kind of value each piece of data holds and marks "no value" clearly, and it has mostly replaced the older Objective-C for new code.
**Simple:** A developer starts a new weather screen using Swift, Apple's newer language, while the app's older screens stay in the older language.

### Objective-C (Obj-C)
**Meaning:** Apple's older C-based object-oriented language underlying Cocoa frameworks. Much of UIKit and legacy code remains Objective-C.
**Usage:** "The legacy analytics code is Objective-C; leave it bridged, don't rewrite."
**Related:** Swift, Runtime, Bridging Header, NSObject
**Plain:** Apple's older programming language, built on top of the C language. Much of Apple's own app-building code and many older apps are still written in it.
**Simple:** An old banking app still runs code written years ago in Objective-C; new screens get added in Swift beside it.

### Bridging Header
**Meaning:** The header exposing Objective-C and C code to Swift within the same module. Bridging headers import legacy APIs into Swift.
**Usage:** "Declare the C function in the bridging header so Swift can call it."
**Related:** Objective-C, Swift, Mixed-Language Target, Module Map
**Plain:** A special file that lets Swift code use Objective-C or C code within the same app. It lists the older code that Swift should be able to see and call.
**Simple:** A list on the fridge tells the new cook which of grandma's old recipes they can use. Swift reads that list.

### SwiftUI
**Meaning:** Apple's declarative UI framework building interfaces from views describing state. SwiftUI uses observation and composition instead of imperative view-controller wiring.
**Usage:** "Rebuild the settings list in SwiftUI with a simple state struct."
**Related:** UIKit, View, State, Observable
**Plain:** Apple's way of building app screens by describing what they should look like for the current data. When the data changes, the screen updates itself instead of being changed step by step.
**Simple:** You write "show a heart, filled if liked". Tap like, and the heart fills in on its own.

### UIKit
**Meaning:** Apple's imperative UI framework for iOS touch interfaces, built on UIViewController. UIKit still underpins most production apps and SwiftUI interop.
**Usage:** "Host the SwiftUI view inside a UIKit controller for the navigation bar."
**Related:** SwiftUI, UIViewController, Storyboard, Hosting Controller
**Plain:** Apple's older toolkit for building iPhone screens, where code directly creates and changes each piece. Most apps still rely on it, and it can host SwiftUI screens inside.
**Simple:** A developer adds a button, then writes code that moves it, colors it and changes its label when tapped, one instruction at a time.

### UIViewController (View Controller)
**Meaning:** The UIKit object managing a screen's view hierarchy and lifecycle. View controllers coordinate child controllers, presentation, and state restoration.
**Usage:** "Move the loading logic out of the view controller into the view model."
**Related:** UIKit, Lifecycle, Child View Controller, Navigation Controller
**Plain:** The UIKit object that runs one screen: it sets up what's shown, reacts as the screen appears or leaves, and manages screens nested inside it.
**Simple:** In a mail app, the inbox screen has one manager that loads emails when it appears and stops when you leave.

### App Lifecycle (UIApplicationDelegate / SceneDelegate)
**Meaning:** The states an iOS app moves through: not running, inactive, active, background and suspended. The app delegate handles the process, while scene delegates or SwiftUI's scenePhase handle each window. Apps built with the iOS 27 SDK must adopt the scene life cycle or they won't launch.
**Usage:** "It crashes at launch since we moved to the new SDK, because we never adopted the scene life cycle."
**Related:** Scene, Foreground, Background Execution, State Restoration
**Plain:** The series of states an iPhone app moves through, such as not running, active, in the background, or paused. The system moves the app between them and tells its code at each step.
**Simple:** You switch from a game to a text message. The game gets told "you're in the background" and saves your progress.

### Scene (UIScene)
**Meaning:** An instance of a user interface on screen, allowing multiple windows on iPad. Each scene has its own lifecycle and state restoration.
**Usage:** "Restore each scene's state separately so iPad windows don't clobber each other."
**Related:** App Lifecycle, SceneDelegate, State Restoration, Multi-Window
**Plain:** One copy of an app's interface on screen. On an iPad, an app can have several side by side, each with its own state and memory of where you were.
**Simple:** On an iPad, two Notes windows sit side by side, one showing a shopping list, the other a recipe.

### UIApplication
**Meaning:** The central app object coordinating events, lifecycle, and shared services. UIApplication owns the main run loop and background task assertions.
**Usage:** "Begin a background task on UIApplication before the upload finishes."
**Related:** App Lifecycle, Delegate, Background Modes, RunLoop
**Plain:** The single central object of an iPhone app that receives events, follows the app's state, and offers shared services such as asking for extra time to finish work in the background.
**Simple:** You leave a photo app mid-upload. The app asks its central object for a little extra time so the upload can finish.

### RunLoop
**Meaning:** The event loop per thread processing timers, sources, and observer callbacks. The main run loop drives UI events and rendering.
**Usage:** "A retain cycle in the timer keeps the run loop firing after dismissal."
**Related:** Main Thread, Timer, GCD, CFRunLoop
**Plain:** A loop that runs on each thread and keeps checking for work: timers, incoming events and callbacks. The main loop handles taps and redraws the screen.
**Simple:** A waiter keeps circling the room, checking each table for orders, refills or bills, over and over until closing.

### GCD (Grand Central Dispatch)
**Meaning:** Apple's low-level concurrency API scheduling blocks on dispatch queues. Serial and concurrent queues replace manual threading.
**Usage:** "Hop to the main queue with GCD after the image finishes decoding."
**Related:** DispatchQueue, OperationQueue, Concurrency, Actor
**Plain:** Apple's lower-level tool for running work at the same time. Code hands small blocks of work to queues, which run them one at a time or side by side, instead of managing threads by hand.
**Simple:** A photo app hands "shrink this picture" to a back-room queue, then hands "show it" back to the front queue.

### Swift Concurrency (async/await, Actors)
**Meaning:** Swift's structured concurrency model with async functions, Tasks, and actors. Actors isolate mutable state, replacing locks and serial queues.
**Usage:** "Rewrite the callback chain as async/await with a Task per screen."
**Related:** Actor, Task, MainActor, Sendable
**Plain:** Swift's built-in way of writing code that waits without blocking, using async functions, tasks and actors. Actors guard changeable data so only one piece of work touches it at a time.
**Simple:** A banking app waits for the balance to load while you keep scrolling, and two updates never scribble on the balance at once.

### MainActor
**Meaning:** A global actor confining work to the main thread for UI updates. @MainActor types and functions guarantee main-thread execution.
**Usage:** "Mark the view model @MainActor so published state updates on the UI thread."
**Related:** Swift Concurrency, Actor, UI Thread, @Published
**Plain:** A marker in Swift that makes code run on the main thread, the one that updates the screen. Code marked this way is guaranteed to run there.
**Simple:** Only the stage manager may move the scenery. Any helper with a change hands it to the stage manager first.

### ARC (Automatic Reference Counting)
**Meaning:** Swift and Objective-C memory management counting strong references and releasing at zero. ARC inserts retain/release automatically; cycles leak memory.
**Usage:** "The closure captures self strongly, so ARC never releases the controller."
**Related:** Retain Cycle, Weak Reference, Deinit, Ownership
**Plain:** Apple's automatic memory cleanup: it counts how many things hold on to each object and frees the object when the count reaches zero. Two objects holding each other are never freed.
**Simple:** A shared photo file stays stored while anyone still has it open. When the last person closes it, the file is deleted automatically.

### Retain Cycle
**Meaning:** A loop of strong references preventing ARC from freeing objects. Common cycles involve delegates, closures, and child controllers.
**Usage:** "Break the retain cycle with a weak delegate and [weak self]."
**Related:** ARC, Weak Reference, Closure Capture, Memory Leak
**Plain:** A loop of objects that hold on to each other firmly, so the automatic cleanup never frees any of them. The memory stays used even after nobody needs them.
**Simple:** Two friends each refuse to leave the party until the other leaves first, so neither ever goes home.

### Weak Reference
**Meaning:** A reference not incrementing the retain count, becoming nil when the target dies. Weak references break cycles and model transient ownership.
**Usage:** "Declare the delegate weak so the presenter doesn't own the screen."
**Related:** ARC, Retain Cycle, Unowned Reference, Optional Binding
**Plain:** A link to an object that does not keep it alive. When the object is freed, the link turns empty, which helps break loops of objects holding each other.
**Simple:** You keep a friend's phone number but don't hold their hand. If they move away, the number simply stops working.

### Optional
**Meaning:** Swift's type-level encoding of absence, forcing explicit unwrapping or chaining. Optionals replace nil-pointer ambiguity.
**Usage:** "Chain the optionals instead of force-unwrapping the user object."
**Related:** Nil-Coalescing, Optional Chaining, Force Unwrap, Implicitly Unwrapped Optional
**Plain:** A Swift type that may hold a value or hold nothing. The code must check which before using it, instead of accidentally using a missing value.
**Simple:** A mailbox might have a letter or might be empty. You open and look before reading anything.

### Protocol
**Meaning:** A Swift contract defining required methods, properties, and associated types. Protocols enable polymorphism, test doubles, and dependency inversion.
**Usage:** "Depend on the Analytics protocol so tests can use a fake."
**Related:** Protocol-Oriented Programming, Existential, Dependency Injection, Mock
**Plain:** A Swift agreement listing the functions and properties a type must provide. Any type that follows it can be used in its place, which makes swapping in test stand-ins easy.
**Simple:** Any device with a standard plug works in the socket, whether it's a lamp or a fan. Code works the same way.

### Extension
**Meaning:** Swift's mechanism adding methods and conformances to existing types without subclassing. Extensions organize code and add protocol conformance.
**Usage:** "Put the Codable conformance in an extension at the bottom of the file."
**Related:** Protocol, Retroactive Conformity, Convenience, Type Extension
**Plain:** A Swift feature that adds new functions or abilities to an existing type without creating a new subtype. It's also used to group related code neatly.
**Simple:** You can't rebuild your phone, but a snap-on case adds a stand and a card holder to it.

### Codable (Encodable / Decodable)
**Meaning:** Swift protocols for converting types to and from external representations such as JSON. Codable synthesis handles most model mapping automatically.
**Usage:** "Make the API model Codable and let JSONDecoder do the mapping."
**Related:** JSONDecoder, Marshal, DTO, Serialization
**Plain:** Swift's built-in rules for turning a type into a format like JSON and back again. For most data types, Swift writes this conversion automatically.
**Simple:** A weather app receives text saying "temp: 21" and Swift fills in a Weather object with temperature 21, without extra code.

### Sandbox (iOS App Sandbox)
**Meaning:** iOS isolation limiting each app to its container directory and entitled APIs. The sandbox plus code signing forms the core iOS security model.
**Usage:** "The sandbox blocks writing outside the container, even with a path guess."
**Related:** Container, Entitlements, Seatbelt, Code Signing
**Plain:** An iPhone rule that keeps each app inside its own private folder and lets it use only the features it was granted. Together with signing, this is the core of iPhone security.
**Simple:** A notes app tries to peek at your banking app's files and simply finds a locked wall.

### App Container
**Meaning:** The per-app directory holding documents, caches, and preferences, randomized in path. Containers are wiped on uninstall and backed up selectively.
**Usage:** "Find the simulator container path in the DerivedData logs."
**Related:** Sandbox, Documents Directory, Temporary Directory, FileManager
**Plain:** Each app's own private folder on the phone, holding its documents, temporary files and settings, at a hidden location. It is deleted when the app is removed and backed up only partly.
**Simple:** You delete a drawing app, and every saved sketch inside it vanishes with it.

### FileManager
**Meaning:** Foundation API for file operations in the app container and shared locations. FileManager resolves standard directories and handles coordination.
**Usage:** "Resolve the documents directory through FileManager, never hard-code it."
**Related:** App Container, Ubiquity, Coordinated Reading, URL
**Plain:** Apple's standard tool for working with files: creating, moving, deleting and finding the app's standard folders. Code asks it for locations instead of typing paths by hand.
**Simple:** An app asks, "where do I keep documents?" and gets the right folder, instead of guessing an address.

### Entitlements
**Meaning:** Key-value permissions embedded in the signed binary granting special capabilities, such as push notifications or keychain access groups. The system enforces entitlements at launch. get-task-allow lets a debugger attach and must not be in a release build.
**Usage:** "Add the push entitlement before the registration call can succeed."
**Related:** Capabilities, Provisioning Profile, Code Signing, Sandbox
**Plain:** Special permissions built into a signed app that unlock features like push notifications or shared password storage. The system checks them when the app starts; a debugging-only one must not ship in public builds.
**Simple:** An app without the notification permission tries to send alerts, and the phone just never shows them.

### Provisioning Profile
**Meaning:** A signed document binding a Bundle ID, team, devices or store channel, and entitled capabilities. Profiles expire and gate development, ad-hoc, and enterprise distribution.
**Usage:** "The expired provisioning profile stopped the internal TestFlight build."
**Related:** Code Signing, Certificate, App ID, Distribution
**Plain:** A signed file from Apple linking an app's identity, a developer team, allowed devices or store, and permitted features. It expires, and controls who can install test or company builds.
**Simple:** A tester's phone won't open the test app because the permission slip that listed it has expired.

### Code Signing
**Meaning:** Cryptographically signing an app binary with a certificate chained to Apple's root. iOS refuses to run unsigned or incorrectly signed code.
**Usage:** "Automatic signing fixed the team mismatch in the profile."
**Related:** Provisioning Profile, Certificate, Entitlements, Signing Identity
**Plain:** Attaching a digital seal to an app, traced back to Apple, that proves who made it and that it wasn't changed. iPhones refuse to run apps without a valid seal.
**Simple:** An app's file is altered after release, the seal no longer matches, and the iPhone refuses to open it.

### Signing Identity / Certificate (Developer Certificate)
**Meaning:** The private key and certificate pair proving a developer or team identity. Apple issues development, distribution, and installer certificates through the portal.
**Usage:** "Renew the distribution certificate before it expires mid-release."
**Related:** Code Signing, Provisioning, Team ID, Keychain (macOS)
**Plain:** A pair of a secret key and a matching certificate that proves which developer or team built an app. Apple issues separate ones for testing, store release and installers.
**Simple:** Like a wax seal ring kept in a drawer: only its owner can press it, and everyone can recognize the stamp.

### Team ID
**Meaning:** The ten-character identifier for a developer account or organization. Team ID prefixes App IDs and keychain access groups.
**Usage:** "The keychain access group must start with our Team ID."
**Related:** Bundle ID, App ID Prefix, Provisioning, Keychain
**Plain:** A ten-character code naming one Apple developer account or company. It's placed at the start of app identifiers and shared password storage groups.
**Simple:** Every app from the same studio carries the same short code at the front, like a family surname.

### App ID (Explicit / Wildcard)
**Meaning:** The registered identifier tying a Bundle ID pattern to capabilities in the developer portal. Wildcard IDs suit development; explicit IDs are required for most features.
**Usage:** "Wildcard IDs can't use push, so register an explicit App ID."
**Related:** Bundle ID, Entitlements, Capabilities, Provisioning Profile
**Plain:** An identifier registered with Apple that ties an app name pattern to the features it may use. A wildcard one covers many apps for testing; most features need an exact one.
**Simple:** A pass saying "any of Bob's apps" lets you test, but push alerts need a pass naming exactly one app.

### App Store Connect
**Meaning:** Apple's web portal for managing apps, builds, pricing, metadata, analytics, and submissions. TestFlight and review live inside App Store Connect.
**Usage:** "Upload the build from Xcode and pick it in App Store Connect."
**Related:** TestFlight, App Review, Metadata, IPA
**Plain:** Apple's website where developers manage their apps, builds, prices, store descriptions, statistics and submissions. Test releases and store review also run there.
**Simple:** A developer uploads a new version, writes "Bug fixes", sets the price and presses Submit for Review on the website.

### IPA (iOS App Store Package)
**Meaning:** The archive format for an installed iOS app bundle, essentially a zipped Payload directory. IPAs are decrypted only from jailbroken devices, not from the store.
**Usage:** "The IPA from the device is encrypted; you can't just unzip the binary."
**Related:** App Bundle, Archive, FairPlay, Decryption
**Plain:** The file format for an iPhone app ready to install, which is basically a zipped folder holding the app. Copies taken from a phone are still locked by encryption.
**Simple:** Rename the app file to end in .zip, open it, and you find the app folder tucked inside.

### Archive (Xcode Archive)
**Meaning:** The packaged build product Xcode produces for distribution, containing the app and dSYMs. Archives feed Organizer validation and upload.
**Usage:** "Archive for 'Any iOS Device' so the simulator slice isn't included."
**Related:** IPA, dSYM, Organizer, Upload
**Plain:** The packaged build Xcode makes when an app is ready to share, holding the app plus files for reading crash reports. It gets checked and uploaded from there.
**Simple:** Like boxing up a finished cake with its recipe card taped inside, ready to deliver.

### dSYM (Debug Symbols)
**Meaning:** The separate symbol file mapping addresses back to source lines for crash reports. dSYMs are uploaded to symbol servers and kept per build.
**Usage:** "Upload the dSYM with the build or crash stacks stay unreadable."
**Related:** Symbolication, Crash Report, Archive, Breakpad
**Plain:** A separate file that translates memory addresses in a crash report back into readable code file names and lines. One is kept for each build.
**Simple:** A crash report says "failed at 0x4F2A". With the matching file, it reads "failed in Checkout, line 42".

### Simulator
**Meaning:** A Mac-hosted simulated iOS device running an x86/ARM build of the app. The Simulator differs from real devices in hardware APIs, performance, and sandboxing.
**Usage:** "The Simulator can't reproduce the camera bug: test on hardware."
**Related:** Device, DerivedData, Simulator Runtime, Architecture Slice
**Plain:** A pretend iPhone that runs on a Mac so developers can try their app. It differs from a real phone in hardware features, speed and some security limits.
**Simple:** A developer clicks Run and a fake iPhone appears in a Mac window, but its camera button shows nothing.

### Device (Physical Device)
**Meaning:** Real iPhone or iPad hardware running the native ARM build. Many bugs (thermals, camera, push) only reproduce on devices.
**Usage:** "Profile performance on a physical device; the Simulator lies."
**Related:** Simulator, Instruments, Provisioning, UDID
**Plain:** A real iPhone or iPad running the app. Many problems, like overheating, camera issues or notifications, only appear on real hardware.
**Simple:** On the pretend phone the game runs smoothly; on a real iPhone in the sun, it gets hot and slows down.

### UDID (Unique Device Identifier)
**Meaning:** The per-device hardware identifier used to register development devices in provisioning profiles. UDIDs gate development distribution to known hardware.
**Usage:** "Register the QA phones' UDIDs so the dev profile includes them."
**Related:** Provisioning Profile, Device Registration, Development Devices
**Plain:** A unique code for each physical Apple device, used to register phones allowed to install test builds. Only listed devices can run those builds.
**Simple:** Only the phones written on the guest list can open the test app. A new tester's phone gets added first.

### Instruments
**Meaning:** Apple's performance profiling suite: Time Profiler, Allocations, Leaks, Energy Log. Instruments traces run on devices from Xcode.
**Usage:** "Find the retain cycle with the Leaks instrument on a real device."
**Related:** Time Profiler, Allocations, Signposts, os_signpost
**Plain:** Apple's set of tools for measuring app performance, such as where time goes, how memory is used, memory leaks and battery drain. It records runs on a device from Xcode.
**Simple:** A developer records a scroll through a photo feed and sees a graph showing which step made it stutter.

### Signposts (os_signpost)
**Meaning:** Custom markers emitted into the Instruments timeline for measuring subsystems. Signposts reveal where time goes inside complex operations.
**Usage:** "Add signposts around decoding and rendering to split the frame budget."
**Related:** Instruments, os_log, Performance, Points of Interest
**Plain:** Custom markers that code places on the performance timeline in Instruments. They show exactly how long each section of a complex task takes.
**Simple:** Like pressing a stopwatch at the start and end of each relay leg, so you see which runner was slow.

### OSLog (os_log, Logger)
**Meaning:** Apple's unified logging system with categories, privacy levels, and Console.app filtering. Logger replaces NSLog in modern code.
**Usage:** "Log at .error with private interpolation so tokens never leak."
**Related:** Console, Privacy Redaction, Signposts, NSLog
**Plain:** Apple's shared logging system, where messages are tagged by category and privacy level and can be filtered in the Console app. Its Logger replaces the older way of printing messages.
**Simple:** An app writes "login failed for [hidden]". The developer filters the log to see only login messages.

### Storyboard
**Meaning:** A visual XML document laying out view controllers and segues graphically. Storyboards suit UIKit flows and are increasingly replaced by programmatic UI.
**Usage:** "The segue identifier in the storyboard must match the performSegue call."
**Related:** Segue, Nib/XIB, UIKit, Auto Layout
**Plain:** A visual file where developers lay out app screens and the moves between them by dragging, instead of writing code. Many teams now build screens in code instead.
**Simple:** A developer drags boxes onto a canvas for Login and Home, then draws an arrow from one to the other.

### Segue
**Meaning:** A storyboard-defined transition between view controllers. Segues pass data in prepare(for:) before the destination loads.
**Usage:** "Pass the model in prepare(for:) during the segue, not after."
**Related:** Storyboard, Navigation Controller, Presentation, Unwind Segue
**Plain:** A move from one screen to another, drawn in a storyboard. Just before the next screen appears, the code can hand it the data it needs.
**Simple:** Tap a contact in a list, and the move to the details screen carries that contact's name and number along.

### Auto Layout
**Meaning:** UIKit's constraint-based layout system positioning views by relations. Auto Layout powers adaptive interfaces across sizes and orientations.
**Usage:** "The missing trailing constraint is why the button overlaps on SE."
**Related:** Constraints, Safe Area, Size Classes, Stack View
**Plain:** UIKit's system that positions screen pieces by rules relating them to each other, like "10 points from the right edge". The rules let screens adapt to different sizes and rotations.
**Simple:** A rule says "button stays below the photo, centered". On a small or large phone, it lands in the right spot.

### Safe Area
**Meaning:** The inset region avoiding notches, home indicators, and bars. Views lay out within safe area unless edges are intentionally extended.
**Usage:** "Pin content to the safe area so the notch doesn't clip the header."
**Related:** Auto Layout, AdditionalSafeAreaInsets, Window Insets, Notch
**Plain:** The part of the screen not covered by the notch, the home bar or system bars. Content is placed inside it unless it is meant to stretch to the edges.
**Simple:** A game's score sits just below the notch, so the camera cutout never hides it.

### Size Classes
**Meaning:** Compact/regular classifications for width and height used to adapt layouts. Size classes drive iPhone-versus-iPad and split-view adaptations.
**Usage:** "Use the regular width size class to show the two-pane layout."
**Related:** Auto Layout, Traits, Adaptive Layout, Split View
**Plain:** Labels describing whether the available width and height are compact or regular. Apps use them to choose layouts, such as one column on iPhone and two panes on iPad.
**Simple:** A mail app shows just the inbox on a phone, but inbox and message side by side on an iPad.

### Trait Collection
**Meaning:** The set of environmental traits (size class, appearance, display scale) available to a view. Traits update when the environment changes.
**Usage:** "Respond to traitCollectionDidChange when dark mode toggles."
**Related:** Size Classes, Dark Mode, Interface Style, Dynamic Type
**Plain:** The bundle of current display details a screen piece can read, such as size labels, light or dark mode, and screen sharpness. It updates whenever those conditions change.
**Simple:** You switch your phone to dark mode, and the app's white background turns black right away.

### Dynamic Type
**Meaning:** Apple's system for scaling text with the user's preferred font size. Labels opting into Dynamic Type grow with accessibility settings.
**Usage:** "Support Dynamic Type up to AX5 or accessibility review fails us."
**Related:** Font Scaling, Accessibility, Content Size Category, ScaledMetrics
**Plain:** Apple's system that resizes app text to match the font size a person chose in settings. Text that supports it grows or shrinks with that setting.
**Simple:** Someone sets large text in settings, and the news app's headlines and articles all grow bigger.

### Navigation Controller
**Meaning:** A container managing a stack of pushed view controllers with a navigation bar. It handles back navigation and large-title behavior.
**Usage:** "Push the detail controller onto the navigation stack, don't present it modally."
**Related:** View Controller, Presentation, Back Stack, Coordinator
**Plain:** A container that keeps a stack of screens with a bar at the top. Opening a screen adds it on top, and the back button returns to the one below.
**Simple:** Settings, then Wi-Fi, then your home network: each tap stacks a page, and Back peels them off.

### Tab Bar Controller
**Meaning:** A container switching between top-level sections via a bottom tab bar. Tab bar apps keep controllers alive once created.
**Usage:** "Keep the tab controllers alive so badges and state persist."
**Related:** Navigation Controller, Root Controller, Badging, Scene
**Plain:** A container that switches between an app's main sections using a row of tabs at the bottom. Each section stays loaded once opened.
**Simple:** In a music app, you tap Search, then Library, then Search again, and your search is still there.

### Coordinator Pattern
**Meaning:** An architecture pattern extracting navigation and flow orchestration from view controllers into coordinator objects. Coordinators own child flows and dismissal.
**Usage:** "The onboarding coordinator presents and dismisses the whole flow."
**Related:** MVVM, Navigation, Flow Controller, Dependency Injection
**Plain:** A design approach that moves the job of deciding which screen comes next out of the screens and into separate coordinator objects that run whole flows.
**Simple:** A tour guide decides where the group walks next; the museum rooms just show their exhibits.

### MVVM (Model-View-ViewModel)
**Meaning:** The dominant iOS architecture separating models, views/view controllers, and view-model state logic. SwiftUI apps fold view and controller into views.
**Usage:** "Bind the view model outputs to the view and keep the controller thin."
**Related:** Coordinator, Combine, Observable, Binding
**Plain:** A common way to organize app code into data, screens, and a middle layer that prepares the data for the screen. In SwiftUI, the screen and its controller merge into one view.
**Simple:** A cafe's kitchen cooks, the waiter arranges plates nicely, and the table just shows what arrives.

### Combine
**Meaning:** Apple's reactive framework publishing values over time with cancellables and operators. Combine underpins @Published and many reactive pipelines.
**Usage:** "Debounce the search publisher before hitting the network."
**Related:** ReactiveCocoa, Publisher, Sink, @Published
**Plain:** Apple's framework for handling values that arrive over time as streams. Code reacts to each new value, transforming and combining the streams along the way.
**Simple:** As you type in a search box, the app waits until you pause, then searches using your latest words.

### Publisher / Subscriber Pipeline
**Meaning:** Combine's producer-consumer model where publishers emit values subscribers process. Pipelines chain transforms, error handling, and scheduling.
**Usage:** "Receive on the main scheduler at the end of the pipeline."
**Related:** Combine, Operator, Scheduler, Cancellation
**Plain:** Combine's model where producers send out values and subscribers receive and handle them. Steps in between can change values, catch errors and choose where work runs.
**Simple:** A radio station broadcasts songs; listeners tune in. A filter between them skips the ads before you hear anything.

### App Extension
**Meaning:** A separate executable bundled in the app providing system-visible features: widgets, share sheets, keyboards, notifications, VPN. Extensions run with restricted memory and process lifecycle.
**Usage:** "The widget extension can't import the whole app target: share the model module."
**Related:** WidgetKit, Share Extension, Notification Service Extension, NSExtension
**Plain:** A separate small program bundled inside an app that adds features the system shows elsewhere, such as widgets, share options or keyboards. It runs with tighter memory and lifetime limits.
**Simple:** A weather app adds a tiny forecast box to your home screen, even while the app itself is closed.

### Widget (WidgetKit)
**Meaning:** A home-screen or lock-screen glanceable UI provided by a widget extension. Widgets render timelines and update on budgets, not continuously.
**Usage:** "Refresh the widget timeline hourly; the system throttles aggressive updates."
**Related:** App Extension, Timeline, Reload, Mini Widget
**Plain:** A small glanceable display on the home or lock screen, provided by an app. It shows a planned series of snapshots and refreshes when the system allows, not constantly.
**Simple:** Your home screen shows a calendar box with "Dentist, 3 PM", which changes when the next event comes up.

### Today Extension / Notification Center Widget
**Meaning:** The legacy widget shown in Notification Center, superseded by WidgetKit. Today extensions appear in the old widgets list.
**Usage:** "Migrate the Today widget to WidgetKit; it's deprecated for new apps."
**Related:** WidgetKit, App Extension, Deprecated API
**Plain:** The older kind of widget shown in the Notification Center's widget list, now replaced by WidgetKit widgets.
**Simple:** Swiping to an old phone's widget page shows a stocks box that newer phones show on the home screen instead.

### Share Extension
**Meaning:** An app extension appearing in the iOS share sheet to receive shared content. Share extensions process incoming items inside their own container.
**Usage:** "Copy shared images into the shared app-group container for the main app."
**Related:** App Extension, App Groups, NSExtensionItem, Activation Rule
**Plain:** A small program inside an app that appears in the share menu and receives what you share, working in its own separate space.
**Simple:** In the photo gallery, you tap Share and pick a notes app, which saves the picture into a new note.

### App Groups
**Meaning:** Shared containers letting an app and its extensions share files and keychain items. App Groups require the entitlement on every member.
**Usage:** "Write tokens to the app-group container so the widget can read them."
**Related:** Entitlements, Shared Container, Keychain Access Group, Suite Defaults
**Plain:** A shared folder that lets an app and its add-ons, like widgets, read the same files and saved passwords. Each member needs permission to join.
**Simple:** A fitness app saves your step count in a shared drawer, so its home-screen widget can show it.

### Notification Service Extension (NSE)
**Meaning:** An extension intercepting remote notifications before display to modify content or download attachments. NSEs run under tight time and memory limits.
**Usage:** "Download the image attachment inside the notification service extension."
**Related:** APNs, Push Notification, Mutable Content, App Extension
**Plain:** A small add-on that catches incoming push notifications before they're shown, so it can change the text or download a picture. It has very little time and memory to work.
**Simple:** A message alert arrives, and the add-on quickly fetches the sender's photo so it appears in the notice.

### Background Modes
**Meaning:** Info.plist declarations allowing specific background execution: fetch, remote notification, audio, location, Bluetooth. iOS sharply limits each mode.
**Usage:** "Declare remote-notification background mode or silent pushes never wake us."
**Related:** Background Fetch, BGTaskScheduler, Silent Push, Wakeup
**Plain:** Entries in an app's settings file that ask permission to keep running certain jobs in the background, like playing audio or tracking location. iOS strictly limits each one.
**Simple:** A music app keeps playing after you lock the phone because it declared that it plays audio in the background.

### BGTaskScheduler (BackgroundTasks)
**Meaning:** The framework scheduling background app refresh and processing tasks with earliest-begin dates. It replaced unreliable background fetch timers.
**Usage:** "Submit a BGProcessingTask for the nightly sync instead of fetch."
**Related:** Background Modes, Background Fetch, Task Request, Expiration Handler
**Plain:** Apple's tool for asking the system to run background jobs, giving the earliest time they may start. The system picks the actual moment.
**Simple:** A notes app asks, "sync sometime after midnight", and the phone runs it later while charging overnight.

### Push Notification (APNs)
**Meaning:** Messages delivered through Apple Push Notification service to registered devices. APNs requires certificates/tokens, entitlements, and user authorization.
**Usage:** "Register for APNs after authorization; the token changes per environment."
**Related:** APNs Token, Entitlements, Notification Service Extension, Silent Push
**Plain:** Messages that Apple's notification service delivers to registered devices. Sending them requires credentials, the right app permission, and the person's agreement to receive them.
**Simple:** Your friend sends a message, and a banner pops up on your locked phone saying "New message from Sam".

### Silent Push (Background Remote Notification)
**Meaning:** A push with content-available flag waking the app briefly to fetch data without alerting the user. iOS throttles silent pushes aggressively.
**Usage:** "Silent pushes are best-effort: never rely on them for critical sync."
**Related:** APNs, Background Modes, BGTaskScheduler, Throttling
**Plain:** A push message that briefly wakes an app in the background to fetch new data, without showing anything to the person. iOS limits how often these get through.
**Simple:** Overnight a news app gets a quiet nudge and downloads headlines, so they're ready when you open it.

### Deep Link / Universal Link
**Meaning:** HTTPS links associated with an app via AASA (apple-app-site-association) files that open app content directly. Universal Links replace custom schemes for web traffic.
**Usage:** "Host the AASA file so our product links open in-app, not Safari."
**Related:** Entitlement, Associated Domains, Custom URL Scheme, Continuation
**Plain:** A regular web link that, when tapped, opens the matching page inside an app instead of the browser. The website hosts a small file proving which app the link belongs to.
**Simple:** You tap a shop link in a text message, and the shop's app opens straight to that jacket.

### Associated Domains (applinks)
**Meaning:** The entitlement listing domains whose links the app claims, verified by the AASA file. Mismatched domains silently fall back to the browser.
**Usage:** "Add the applinks domain entitlement or universal links won't trigger."
**Related:** Universal Link, AASA, Entitlements, Verification
**Plain:** A permission listing the websites whose links an app wants to open. Each site must confirm with a file; if they don't match, links quietly open in the browser instead.
**Simple:** The app claims shop.com, but the site's file doesn't list the app, so links keep opening in the browser.

### Custom URL Scheme
**Meaning:** A non-HTTP scheme, like myapp://, that opens an app from other apps and Safari. Custom schemes are claimable by any app and less secure than universal links.
**Usage:** "Support the custom scheme for OAuth callbacks from the provider app."
**Related:** Universal Link, URL Types, Info.plist, OpenURL
**Plain:** A made-up link prefix, like myapp://, that opens a specific app from other apps or the browser. Any app can claim the same prefix, so it's less safe than web-based app links.
**Simple:** Tapping "notesapp://new" in a browser opens the notes app on a blank note.

### URL Types
**Meaning:** The Info.plist declaration registering custom schemes and roles an app handles. URL Types define which schemes the app claims.
**Usage:** "Declare the OAuth callback scheme under URL Types in Info.plist."
**Related:** Custom URL Scheme, Info.plist, LSApplicationQueriesSchemes
**Plain:** The entry in an app's settings file that registers which made-up link prefixes the app handles.
**Simple:** The app's settings list says "I answer links starting with mygame://", so those links open the game.

### LSApplicationQueriesSchemes
**Meaning:** The Info.plist whitelist of schemes an app may query with canOpenURL. iOS returns false for unlisted schemes to protect privacy.
**Usage:** "Whitelist the maps scheme or canOpenURL lies and says unavailable."
**Related:** canOpenURL, Info.plist, Privacy, Scheme Probing
**Plain:** A list in an app's settings file naming other apps' link prefixes it may check for. For any prefix not listed, iOS always answers "not available" to protect privacy.
**Simple:** An app asks whether a maps app is installed. Without the name on its list, the phone just says no.

### UserDefaults
**Meaning:** Apple's key-value plist store for small preferences, per container or app-group suite. UserDefaults is unencrypted and unsuitable for secrets.
**Usage:** "Store the onboarding flag in UserDefaults; tokens go to the Keychain."
**Related:** Keychain, App Groups Suite, Preferences, plist
**Plain:** Apple's simple store for small settings, saved as key and value pairs. It is not encrypted, so it suits preferences but not passwords or secrets.
**Simple:** A game remembers you turned the music off by saving "music: off" in a small settings note.

### Core Data
**Meaning:** Apple's persistence framework modeling object graphs over SQLite or binary stores. NSPersistentContainer manages the stack.
**Usage:** "Migrate the Core Data model version before opening the store."
**Related:** SQLite, SwiftData, Migration, Managed Object Context
**Plain:** Apple's framework for saving and loading groups of connected data objects, usually stored in a database file on the device.
**Simple:** A to-do app saves lists and their tasks, linked together, and reloads them exactly the same after a restart.

### SwiftData
**Meaning:** Apple's newer declarative persistence framework integrated with SwiftUI. SwiftData models are plain Swift classes with @Model.
**Usage:** "Replace hand-written Core Data boilerplate with SwiftData models."
**Related:** Core Data, ModelContainer, @Query, @Model
**Plain:** Apple's newer way to save app data, built to work with SwiftUI. Data types are ordinary Swift classes marked with @Model.
**Simple:** A developer marks a Recipe type as savable, and the cooking app keeps recipes after the phone restarts.

### Codable Storage / File Storage
**Meaning:** Persisting small Codable models as JSON/plist files in the container. Simple file storage suits caches and drafts without a database.
**Usage:** "Cache the draft Codable struct as JSON in the documents directory."
**Related:** Codable, FileManager, Container, Atomic Write
**Plain:** Saving small pieces of app data as simple files, like JSON, in the app's own folder. It works well for drafts and caches that don't need a database.
**Simple:** A writing app saves your unfinished post as a small file, so it's still there tomorrow.

### Keychain Services (iOS)
**Meaning:** Apple's secure credential store for passwords, keys, and tokens, protected by device encryption. See ios-security for access control details.
**Usage:** "Store the refresh token in the Keychain with first-unlock accessibility."
**Related:** Keychain, Access Control, SecItem, Entitlements
**Plain:** Apple's secure storage for passwords, keys and login tokens, protected by the device's encryption.
**Simple:** An email app keeps your password in the phone's locked vault instead of a plain notes file.

### Secure Enclave
**Meaning:** A dedicated coprocessor isolated from the main CPU storing keys and performing biometric matching. The Secure Enclave never exposes raw keys to iOS.
**Usage:** "Generate the signing key inside the Secure Enclave so apps can't extract it."
**Related:** TEE, Biometrics, Key Generation, DeviceUnlocked
**Plain:** A separate chip kept apart from the main processor that stores secret keys and checks fingerprints or faces. It never hands out the raw keys.
**Simple:** A safe-deposit box that signs letters for you but never lets anyone, even the bank, take the stamp out.

### Biometrics (Face ID / Touch ID)
**Meaning:** Apple's biometric authentication using Face ID or Touch ID hardware verification in the Secure Enclave. Apps gate secrets behind LAContext evaluation.
**Usage:** "Require Face ID before releasing the Keychain item to the UI."
**Related:** LocalAuthentication, LAContext, Secure Enclave, Device Owner Authentication
**Plain:** Apple's way of confirming identity with a face scan or fingerprint, checked inside the Secure Enclave. Apps can lock secrets until this check succeeds.
**Simple:** A banking app shows your balance only after your phone recognizes your face.

### LocalAuthentication (LAContext)
**Meaning:** The framework evaluating device-owner authentication (biometrics or passcode) for an app. LAContext policies bind secrets to user presence.
**Usage:** "Evaluate the biometrics policy with fallback to passcode for unlock."
**Related:** Biometrics, LAContext, Device Owner Auth, Error Codes
**Plain:** Apple's framework that asks the phone to confirm the owner is present, using a face, fingerprint or passcode, before an app unlocks something.
**Simple:** A diary app asks for your fingerprint; if that fails, you can type your phone passcode instead.

### entitlements.plist / Capabilities
**Meaning:** The file listing an app's entitlements and capabilities toggled in Xcode's Signing & Capabilities editor. Xcode regenerates entitlements from capabilities.
**Usage:** "Enable Push Notifications capability and Xcode updates the entitlements."
**Related:** Entitlements, Provisioning Profile, Signing & Capabilities
**Plain:** The file listing an app's special permissions, which Xcode updates when developers turn features on or off in its settings screen.
**Simple:** A developer flips the "Push Notifications" switch in Xcode, and the permission list gains a matching line.

### Privacy Manifest (Required Reason APIs)
**Meaning:** A manifest declaring why an app uses certain APIs (such as UserDefaults timestamps) and which tracking domains it contacts. Apple requires privacy manifests since 2024.
**Usage:** "Add the required-reason API declaration to the privacy manifest."
**Related:** Info.plist, Privacy Nutrition Label, Tracking Domains, Reason Codes
**Plain:** A file inside an app explaining why it uses certain sensitive Apple features and which tracking web addresses it contacts. Apple requires it.
**Simple:** An app reads when a file was last changed, so its privacy file states the reason: "to show save time".

### Privacy Nutrition Label
**Meaning:** The App Store Connect data-collection summary shown on the product page. Labels must match the app's actual data practices. They also show which data is linked to the user's identity.
**Usage:** "Declare every SDK-collected identifier in the privacy nutrition label."
**Related:** Privacy Manifest, App Tracking Transparency, Data Collection, App Store Connect
**Plain:** The summary on an app's store page of what data it collects, including which data is tied to your identity. It must match what the app really does.
**Simple:** Before downloading a game, you see its store page listing "Location" and "Contact info" under data collected.

### App Tracking Transparency (ATT)
**Meaning:** Apple's prompt asking users before tracking across other companies' apps and websites. ATT replaced silent IDFA access.
**Usage:** "Request ATT authorization before initializing the ads SDK."
**Related:** IDFA, Tracking Authorization, Privacy, Consent Prompt
**Plain:** Apple's popup that asks a person's permission before an app tracks them across other companies' apps and websites. Before it, apps could read the ad ID without asking.
**Simple:** A game opens and asks "Allow this app to track your activity?" You tap Ask App Not to Track.

### IDFA (Identifier for Advertisers)
**Meaning:** Apple's advertising identifier, zeroed unless the user grants tracking permission. IDFA access is gated by ATT.
**Usage:** "Without ATT consent the IDFA is all zeros: design attribution accordingly."
**Related:** ATT, Advertising Identifier, SKAdNetwork, Attribution
**Plain:** Apple's advertising identifier for a device, which reads as all zeros unless the person allows tracking.
**Simple:** You tap "Don't track", and every app asking for your ad number just gets a row of zeros.

### SKAdNetwork
**Meaning:** Apple's privacy-preserving ad attribution framework reporting campaign conversions without device identifiers. SKAdNetwork handles post-install attribution.
**Usage:** "Configure SKAdNetwork conversion values for install attribution."
**Related:** IDFA, Attribution, AdCampain, Privacy
**Plain:** Apple's system for telling advertisers that an ad led to an app install, without revealing which device or person it was.
**Simple:** A game maker learns which installs came from their puzzle ad, but not who installed it.

### Simulator Runtime
**Meaning:** The downloaded iOS version image the Simulator boots. Multiple runtimes can be installed per Xcode version.
**Usage:** "Download the iOS 17 simulator runtime before testing on 17."
**Related:** Simulator, Xcode Components, Downloads
**Plain:** A downloadable iOS version that the Simulator runs. Several versions can be installed side by side.
**Simple:** A developer downloads an older iPhone system version so the pretend phone can test how the app behaved there.

### DerivedData
**Meaning:** Xcode's build-products and intermediates folder for a project. DerivedData caches build artifacts and can balloon to gigabytes.
**Usage:** "Delete DerivedData when objects go stale and builds get weird."
**Related:** Build Products, Index Store, Xcode, Clean Build Folder
**Plain:** Xcode's folder for build results and in-between files. It caches build pieces, can grow very large, and deleting it forces a fresh build.
**Simple:** A build acts strangely, so the developer clears Xcode's scratch folder, and the next build starts clean and works.

### XCFramework
**Meaning:** A distributable binary framework packaging slices for multiple platforms and architectures. XCFrameworks replaced fat frameworks for Apple distribution.
**Usage:** "Vendor the SDK as an XCFramework so it works for device and simulator."
**Related:** Framework, Fat Binary, Slice, Swift Package
**Plain:** A packaged, ready-built code library that holds versions for different Apple devices and chip types in one bundle. It replaced older combined formats.
**Simple:** One download of a map library works in the pretend phone on the Mac and on a real iPhone.

### Swift Package Manager (SPM)
**Meaning:** Apple's build tool and dependency manager integrated with Xcode and the command line. SPM packages define targets and dependencies in Package.swift.
**Usage:** "Add the dependency as a Swift package instead of a CocoaPod."
**Related:** Package.swift, CocoaPods, Carthage, Target
**Plain:** Apple's tool for building Swift code and fetching outside libraries, built into Xcode. Each package lists its parts and what it depends on in a file called Package.swift.
**Simple:** A developer pastes a library's web address into Xcode, and it downloads and adds that library to the app.

### CocoaPods
**Meaning:** A Ruby-based dependency manager for Apple platforms that reads a Podfile and generates a workspace. Its central package repository became read-only in December 2026: existing versions still install, but new ones no longer appear, so projects are moving to Swift Package Manager.
**Usage:** "The SDK's new version isn't on CocoaPods any more, switch that dependency to Swift Package Manager."
**Related:** Podfile, Workspace, SPM, Dependency Management
**Plain:** An older tool that downloads outside libraries for Apple apps. Its library catalog no longer accepts new versions, so projects are switching to Apple's own tool.
**Simple:** A shop that still sells what is on the shelves, but gets no new deliveries.

### Carthage
**Meaning:** A decentralized dependency framework building binary frameworks from GitHub repos. Carthage predates SPM and is now rarely chosen for new projects.
**Usage:** "Carthage still builds that legacy SDK that hasn't migrated to SPM."
**Related:** SPM, CocoaPods, Binary Framework, Cartfile
**Plain:** An older tool that fetches outside libraries from online code collections and builds them into ready-made packages, without changing the project itself. It's rarely chosen for new projects.
**Simple:** A developer lists three libraries; the tool builds each into a ready box, and the developer drags the boxes into the app.

### Fastlane (xcodebuild / gym / match)
**Meaning:** The Ruby automation toolkit for building, signing, and delivering iOS apps. Match syncs signing assets in a git repo; gym builds archives.
**Usage:** "Run fastlane beta to bump, archive, sign, and upload to TestFlight."
**Related:** CI, Code Signing, Match, Deliver
**Plain:** A toolkit that automates the steps of releasing an iPhone app: building it, signing it, and sending it to the store. One part keeps signing files shared in a repository; another builds the app package.
**Simple:** One button press makes a fresh copy of your app, stamps it with your seal, and mails it to testers.

### xcodebuild
**Meaning:** The command-line driver for building schemes without the Xcode GUI. CI systems invoke xcodebuild for archives and tests.
**Usage:** "xcodebuild archive in CI with explicit destination and configuration."
**Related:** Fastlane, CI, Scheme, Archive
**Plain:** A command-line tool that builds and tests Xcode projects without opening the Xcode window. Automated build servers run it to produce release packages and run tests.
**Simple:** Instead of clicking Build in the app, you type one line and the same app gets built on its own.

### Test (XCTest / Unit & UI Tests)
**Meaning:** Apple's test frameworks: XCTest for unit and UI tests, with performance measures. UI tests drive the app through accessibility elements.
**Usage:** "Cover the view model with unit tests; keep UI tests to critical flows."
**Related:** XCTestCase, UI Test, Test Plan, Snapshot Test
**Plain:** Apple's testing tools for checking code. Unit tests check small pieces directly, and UI tests tap through the running app using the labels screen readers use.
**Simple:** A robot finger taps Log In, types a name, and checks that the welcome screen appears, every time you change the app.

### Snapshot Testing
**Meaning:** Tests comparing rendered views against stored reference images. Snapshot tests catch visual regressions across sizes and modes.
**Usage:** "Update the snapshot baselines after the dark-mode padding change."
**Related:** Preview, Trait Collection, Visual Regression, Reference Image
**Plain:** A test that draws a screen and compares the picture with a saved reference image. If anything looks different, the test fails, catching unwanted visual changes.
**Simple:** You save a photo of the sign-up screen. Tomorrow a button shifts two pixels, and the side-by-side comparison flags it.

### Previews (SwiftUI Previews)
**Meaning:** Canvas renderings of SwiftUI views inside Xcode without running the app. Previews support multiple traits and devices side by side.
**Usage:** "Add previews for light, dark, and AX5 sizes to the component."
**Related:** SwiftUI, Canvas, Trait Collection, Dynamic Type
**Plain:** Live drawings of SwiftUI screens shown inside Xcode without launching the app. Several versions, such as dark mode or different phone sizes, can appear side by side.
**Simple:** While you change a button's color, a small picture beside your code shows the new look instantly, in light and dark.

### Instruments Signpost / MetricKit
**Meaning:** MetricKit delivers aggregated performance and crash diagnostics from devices to the developer. MetricKit complements on-device Instruments traces.
**Usage:** "Enable MetricKit payloads to catch hang diagnostics in the field."
**Related:** Instruments, MXHangDiagnostic, Diagnostics, Field Data
**Plain:** MetricKit collects performance and crash reports from users' devices, combines them, and delivers them to the developer. It adds real-world data to the detailed timing recordings developers make on their own devices.
**Simple:** Each morning you get a summary: on players' phones, the shop screen froze a few times yesterday.

### Crash Reporting (MetricKit / Symbolication)
**Meaning:** Turning memory addresses in crash logs into source lines using dSYMs. Symbolication makes production crashes actionable.
**Usage:** "Symbolicate the report with the matching dSYM before triaging."
**Related:** dSYM, MetricKit, Breakpad, Stack Trace
**Plain:** Symbolication turns the raw memory addresses in a crash report into readable file names and line numbers, using matching debug files saved from the build. This shows developers where the crash happened.
**Simple:** A crash note says only "spot 0x4f2a". A lookup list turns it into "Checkout screen, line 88".

### Memory Graph / Leaks
**Meaning:** Xcode debugging views visualizing object graphs and leaked allocations. Memory graphs expose retain cycles directly.
**Usage:** "Open the memory graph after dismissing the screen to see what's retained."
**Related:** ARC, Retain Cycle, Leaks Instrument, Debugger
**Plain:** Xcode views that draw a map of objects in memory and which ones hold on to each other. They reveal leftover objects, including pairs that keep each other alive forever.
**Simple:** You close a photo screen, yet the map still shows it held by its own timer, which nobody can switch off.

### Swift closure
**Meaning:** A self-contained block of code in Swift that can be passed around and called later, capturing variables from its surrounding scope. Escaping closures that capture self strongly can cause retain cycles, so [weak self] is common.
**Usage:** "Capture [weak self] in that completion closure or the view controller never deallocates."
**Related:** Retain Cycle, Weak Reference, Swift
**Plain:** A small piece of code you can hand to something else to run later, which remembers the information around it when it was written.
**Simple:** A sealed note saying "call me when the parcel arrives", with your number already on it.

### delegate pattern (delegation)
**Meaning:** A design pattern where an object hands certain decisions or events to another object, its delegate, which conforms to a protocol. It is pervasive in Apple frameworks, such as UITableViewDelegate, and the delegate is usually held weakly.
**Usage:** "Mark the delegate property weak, or the cell and controller keep each other alive."
**Related:** Protocol, Weak Reference, UIKit, Coordinator Pattern
**Plain:** One part of an app passes certain jobs or decisions to a helper that agreed in advance to handle them.
**Simple:** A manager letting an assistant decide meeting times and reply to invitations on their behalf.

### Human Interface Guidelines (HIG)
**Meaning:** Apple's official design guidance for iOS, iPadOS, macOS, watchOS, tvOS and visionOS, covering layout, navigation, controls, typography, accessibility and platform conventions. App Review expects apps to follow its core expectations.
**Usage:** "The HIG says the tap target should be at least 44 points; ours is too small."
**Related:** Material Design, Review Guidelines (App Store Review Guidelines), Dynamic Type, Safe Area
**Plain:** Apple's official advice on how apps for its devices should look and behave, so they feel familiar and easy to use.
**Simple:** A style guide telling all shop signs in a mall which fonts and sizes to use.

### optional binding (if let, guard let)
**Meaning:** Swift syntax for safely unwrapping an Optional: if let or guard let binds the value to a non-optional constant only when it is not nil, avoiding force-unwrap crashes. guard let exits early when the value is missing.
**Usage:** "Use guard let for the user ID and return early instead of force-unwrapping it."
**Related:** Optional, Swift, null pointer dereference, Codable (Encodable / Decodable)
**Plain:** A safe way in Swift code to check whether a value actually exists before using it, so the app doesn't crash on missing data.
**Simple:** Checking the envelope actually contains a letter before you try to read it.

### property wrapper (@State, @Binding, @Published)
**Meaning:** A Swift feature that wraps a property's storage and access logic in a reusable type, applied with an @ attribute. SwiftUI uses wrappers like @State, @Binding and @Published to make view updates follow data changes.
**Usage:** "Mark it @Published so the SwiftUI view refreshes when the download finishes."
**Related:** SwiftUI, Combine, Swift, MVVM (Model-View-ViewModel)
**Plain:** A label added to a piece of data in Swift code that gives it extra built-in behaviour, such as refreshing the screen whenever it changes.
**Simple:** A thermostat clipped to a radiator: change the setting and the heat adjusts itself.

### UICollectionView
**Meaning:** A UIKit view that displays items in customizable layouts such as grids, carousels and lists, reusing cells as they scroll. Compositional layouts and diffable data sources are the modern way to configure it.
**Usage:** "Switch the gallery to a UICollectionView with a compositional layout so it adapts on iPad."
**Related:** UITableView, UIKit, Auto Layout, RecyclerView
**Plain:** An iPhone app building block for showing many items in grids or custom arrangements that scroll smoothly.
**Simple:** A photo wall where frames can be arranged in rows, columns or a mosaic.

### UITableView
**Meaning:** A UIKit view that shows a vertically scrolling list of rows grouped into sections, reusing cells as they scroll off-screen. A data source supplies the rows and a delegate handles selection and appearance.
**Usage:** "Dequeue the cell with the reuse identifier, or the UITableView will allocate thousands."
**Related:** UICollectionView, delegate pattern, UIKit, RecyclerView
**Plain:** An iPhone app building block for showing a scrolling list of rows, like the list in the Settings app.
**Simple:** A restaurant menu with sections for starters, mains and desserts.

### URLSession
**Meaning:** Apple's networking API for HTTP and HTTPS requests on its platforms, supporting data, upload, download and WebSocket tasks, async/await, configuration and background transfers that continue while the app is suspended.
**Usage:** "Use a background URLSession for the video upload so it survives the app being closed."
**Related:** Swift Concurrency, Codable (Encodable / Decodable), Background Modes, HTTP
**Plain:** The built-in tool Apple apps use to talk to servers on the internet, such as downloading data or uploading files.
**Simple:** A courier service the app calls to fetch and deliver parcels from websites.

### value type vs reference type (struct vs class)
**Meaning:** Value types, such as Swift structs and enums, are copied on assignment so each holder has its own data; reference types, such as classes, share one instance through references. Value types avoid shared-mutation bugs, while classes enable identity and inheritance.
**Usage:** "Make the model a struct so editing the copy in the form doesn't change the list."
**Related:** ARC (Automatic Reference Counting), Swift, Retain Cycle, immutability
**Plain:** Some data is copied when you pass it on, so changes don't affect the original; other data is shared, so everyone sees the same changes.
**Simple:** Photocopying a document versus sharing one online document everyone edits.

### SwiftUI object wrappers (@StateObject, @ObservedObject, @EnvironmentObject)
**Meaning:** SwiftUI property wrappers for ObservableObject models: @StateObject creates and owns the model across view updates, @ObservedObject receives one owned elsewhere, and @EnvironmentObject reads one injected into the view hierarchy.
**Usage:** "Use @StateObject here; with @ObservedObject the view model is recreated on every parent redraw."
**Related:** property wrapper (@State, @Binding, @Published), ObservableObject and @Observable, SwiftUI, MVVM (Model-View-ViewModel)
**Plain:** Three labels in Apple's SwiftUI that tell a screen whether it creates its own data helper, borrows one from its parent, or picks up a shared one.
**Simple:** Owning a car, borrowing a friend's car, or using the family car parked in the shared garage.

### actor isolation (Swift)
**Meaning:** The Swift concurrency rule that an actor's mutable state can only be accessed from within the actor, so outside callers must await, letting the compiler prevent data races; MainActor isolates code to the main thread.
**Usage:** "The compiler flags this because the cache is actor-isolated; you need to await the call."
**Related:** Swift Concurrency (async/await, Actors), MainActor, Sendable, data race
**Plain:** A Swift rule that only one piece of code at a time can touch an object's private data. Others must wait their turn, preventing mix-ups.
**Simple:** A shop clerk is the only one allowed behind the counter; customers ask and wait instead of grabbing items themselves.

### APNs auth key (.p8 token key, push certificate)
**Meaning:** Credentials a server uses to authenticate with Apple Push Notification service: a .p8 signing key that creates JWT tokens valid for all apps in a team and never expires, or the older per-app TLS certificate that expires yearly.
**Usage:** "Pushes stopped because the old certificate expired; switch to the .p8 auth key."
**Related:** Push Notification (APNs), JWT (JSON Web Token), Team ID, Signing Identity / Certificate (Developer Certificate)
**Plain:** The secret key a company's server needs to send alerts to iPhones through Apple's notification service (APNs). Without it, Apple won't deliver the alerts.
**Simple:** A courier only accepts parcels from senders with a valid account card; no card, no deliveries.

### ARKit and RealityKit
**Meaning:** Apple's augmented reality frameworks: ARKit tracks the device's position and understands the scene, such as planes, faces and depth, while RealityKit renders and simulates 3D content anchored into that real-world view.
**Usage:** "ARKit finds the floor plane, then RealityKit places the sofa model with proper lighting."
**Related:** augmented reality (AR), Core Motion, Swift, Core ML
**Plain:** Apple's tools for augmented reality: the phone understands the room around it and places 3D objects into the camera view so they look real.
**Simple:** Pointing your phone at your living room and seeing a virtual sofa standing on the floor before you buy it.

### asset catalog (.xcassets)
**Meaning:** An Xcode folder format that organizes images, app icons, named colors and data assets with variants for screen scale, dark mode and device, compiled into an optimized Assets.car file in the app bundle.
**Usage:** "Add the dark-mode variant of the logo to the asset catalog instead of switching images in code."
**Related:** Xcode, App Thinning (Slicing), Bundle (App Bundle), SF Symbols
**Plain:** A tidy folder in Apple's developer tool for an app's pictures, icons and colors, including versions for dark mode and different screen sizes.
**Simple:** A wardrobe with labelled shelves where each outfit has a summer and winter version ready to grab.

### AVFoundation
**Meaning:** Apple's framework for working with time-based audiovisual media: playback, capture from camera and microphone, editing, composition and export, underpinning higher-level players and camera features.
**Usage:** "The custom camera uses an AVFoundation capture session so we can control focus and exposure."
**Related:** AVPlayer, HLS (HTTP Live Streaming), Core ML, Swift
**Plain:** Apple's toolbox for apps that play, record or edit sound and video, like music players and camera apps.
**Simple:** The control room of a TV studio, with switches for cameras, microphones, playback and editing.

### background fetch (background app refresh)
**Meaning:** An iOS mechanism, now via BGAppRefreshTask, letting the system briefly wake an app at times it chooses based on usage patterns to download fresh content; apps cannot control the exact timing and users can disable it.
**Usage:** "Don't promise exact sync times: background refresh runs when iOS decides, not on our schedule."
**Related:** BGTaskScheduler (BackgroundTasks), Background Modes, Silent Push (Background Remote Notification), WorkManager
**Plain:** A way for an iPhone to briefly wake an app in the background to download new content, at times the phone chooses, so it's fresh when opened.
**Simple:** A newspaper slipped under your door overnight at a time the paperboy chooses, ready when you wake.

### build settings and build phases (Xcode)
**Meaning:** Xcode target configuration: build settings are key-value options controlling compiling, linking and signing per configuration, while build phases are the ordered steps such as compile sources, link libraries, copy resources and run scripts.
**Usage:** "Add a Run Script build phase to upload dSYMs, and set the deployment target in build settings."
**Related:** Xcode, Target, Scheme, xcodebuild
**Plain:** The options and steps that tell Apple's developer tool how to turn the code into an app: which switches to set and what to do in which order.
**Simple:** A recipe's oven settings plus its numbered steps: what temperature to use, then mix, bake and decorate in order.

### cell reuse (dequeueReusableCell)
**Meaning:** A list performance technique where cells scrolled off screen are recycled for incoming rows instead of creating new ones, as with UIKit's dequeueReusableCell; stale content must be reset when a cell is reconfigured.
**Usage:** "The wrong avatar flashes because the reused cell still shows the old image; clear it in prepareForReuse."
**Related:** UITableView, UICollectionView, RecyclerView, image caching
**Plain:** When scrolling a long list, the app reuses the same few row boxes and just changes their contents, instead of building new rows every time.
**Simple:** A waiter reusing the same few plates: wash, refill and serve again, instead of buying a new plate for every guest.

### CloudKit (iCloud database)
**Meaning:** Apple's cloud database service for apps, storing records in public, private and shared databases tied to users' iCloud accounts, used directly or as the sync engine behind Core Data and SwiftData.
**Usage:** "Turn on CloudKit sync for SwiftData so notes appear on the user's iPad too."
**Related:** Core Data, SwiftData, Sync Engine, MBaaS (mobile backend as a service)
**Plain:** Apple's online storage for app data, linked to each person's iCloud account, so their information syncs between their iPhone, iPad and Mac.
**Simple:** A shared family notebook kept in the cloud: write on your phone, read it on your tablet.

### Core Location
**Meaning:** Apple's framework for determining a device's location, altitude, heading and region entry or exit using GPS, Wi-Fi and cellular data, gated by user authorization levels such as when-in-use or always.
**Usage:** "Request when-in-use authorization first; ask for always only when geofencing is turned on."
**Related:** geofencing, MapKit, Permission Prompt (System Authorization Dialog), device sensors
**Plain:** Apple's tool that lets apps find where the phone is and which way it faces, using satellites, Wi-Fi and phone towers, with the user's permission.
**Simple:** A map app's blue dot showing exactly where you are standing on the street.

### Core ML
**Meaning:** Apple's framework for running trained machine learning models on device, using the CPU, GPU and Neural Engine, with models converted into the .mlmodel or .mlpackage format.
**Usage:** "Convert the classifier with coremltools so it runs on the Neural Engine without a network call."
**Related:** on-device inference, model quantization, Vision framework, ARKit and RealityKit
**Plain:** Apple's tool for running artificial intelligence models right on the phone, so features like photo recognition work fast and without sending data online.
**Simple:** Like having a cookbook in your kitchen instead of phoning a chef each time you need a recipe.

### iOS crash log (.ips crash report)
**Meaning:** The crash report file iOS and macOS produce when an app terminates abnormally, now in JSON-based .ips format, containing the exception type, termination reason and thread backtraces that need symbolication with matching dSYMs.
**Usage:** "Pull the .ips file from the device's Analytics Data and symbolicate it against the release dSYM."
**Related:** dSYM (Debug Symbols), Crash Reporting (MetricKit / Symbolication), stack trace, symbolication
**Plain:** A file an iPhone or Mac saves when an app crashes, recording what went wrong and which code was running at that moment.
**Simple:** An airplane's black box: after something goes wrong, investigators read it to see what happened just before.

### data source pattern (UIKit data source)
**Meaning:** A UIKit delegation pattern where a view asks a separate object, conforming to a data source protocol, for its content: number of sections, rows and the cell for each index path.
**Usage:** "The table crashes because the data source reports more rows than the array holds."
**Related:** delegate pattern (delegation), UITableView, UICollectionView, Diffable data source
**Plain:** A way of building iPhone lists where the list itself holds nothing and keeps asking a helper object: how many rows, and what goes in each?
**Simple:** A quiz show host who reads every question off cards handed by a producer instead of memorising them.

### diffable data source (UICollectionViewDiffableDataSource)
**Meaning:** A UIKit data source driven by snapshots of section and item identifiers; applying a new snapshot makes the framework compute the differences and animate inserts, deletes and moves safely.
**Usage:** "Switch to a diffable data source and the batch-update crashes go away."
**Related:** data source pattern, UICollectionView, UITableView, Compositional layout
**Plain:** A way for iPhone apps to update lists by handing over the complete new list; the system works out what changed and animates only those rows.
**Simple:** Giving a new class photo to someone who spots who joined and who left, then updates the yearbook page.

### force unwrap (!, Swift)
**Meaning:** Using the ! operator to extract the value from a Swift optional while asserting it is not nil; if it is nil, the program traps and crashes immediately.
**Usage:** "That crash is a force unwrap on a nil URL; use guard let and handle the failure."
**Related:** Optional, optional binding (if let, guard let), null pointer exception, Swift
**Plain:** In Swift, a way of saying "I'm sure this value is there, just use it". If it turns out to be missing, the app crashes.
**Simple:** Grabbing a box off the shelf without checking it's empty, then dropping everything when it is.

### Interface Builder (XIB / NIB)
**Meaning:** Xcode's visual editor for designing UIKit and AppKit interfaces, saving single views in XIB files, compiled to NIBs, and multi-screen flows in storyboards, connected to code through outlets and actions.
**Usage:** "Move this cell from the XIB to code so merge conflicts stop breaking it."
**Related:** Storyboard, Auto Layout, Xcode, Target-action
**Plain:** The drag-and-drop screen designer inside Apple's developer tool, where you place buttons and labels visually instead of writing code for each one.
**Simple:** Arranging furniture on a floor plan by dragging shapes, instead of describing each position in words.

### KVO (Key-Value Observing)
**Meaning:** An Objective-C runtime mechanism, usable from Swift for @objc dynamic properties, that notifies observers when a named property of an object changes.
**Usage:** "Observe the player's status with KVO to know when the video is ready to play."
**Related:** Objective-C (Obj-C), Combine, observer pattern, NotificationCenter (iOS)
**Plain:** KVO (Key-Value Observing) lets one piece of an Apple app watch a setting on another object and be told automatically whenever it changes.
**Simple:** Asking a shop to text you the moment the price of one specific item changes.

### launch screen (LaunchScreen.storyboard)
**Meaning:** A static screen iOS shows instantly while an app starts, defined by a storyboard or Info.plist keys; it should resemble the first real screen rather than act as a branded splash with content.
**Usage:** "Keep the launch screen to the plain background and nav bar so the transition to the first screen feels instant."
**Related:** Startup Time (Cold Start), Storyboard, Info.plist, splash screen
**Plain:** The simple picture an iPhone shows the moment you tap an app, while the app is still getting ready behind it.
**Simple:** A theatre's closed curtain with the set's outline painted on it, shown while the stage is being prepared.

### MapKit
**Meaning:** Apple's framework for embedding interactive maps in apps, with annotations, overlays, user location, search, directions and Look Around, available in both UIKit and SwiftUI.
**Usage:** "Show the stores as MapKit annotations and cluster them when zoomed out."
**Related:** Core Location, geofencing, SwiftUI, UIKit
**Plain:** Apple's tool for putting a map inside an app, with pins, routes and the user's own location shown on it.
**Simple:** Pinning store locations on a paper map, except the map zooms, scrolls and shows where you're standing.

### NavigationStack (SwiftUI navigation)
**Meaning:** A SwiftUI container that presents a stack of views driven by a path of values, supporting programmatic push, pop and deep linking via navigationDestination, replacing the older NavigationView.
**Usage:** "Store the NavigationStack path in the router so the deep link can push three screens at once."
**Related:** SwiftUI, Navigation Controller, Deep Link / Universal Link, Coordinator Pattern
**Plain:** The part of Apple's SwiftUI that handles moving forward to new screens and back again, keeping track of the order you came through.
**Simple:** A stack of cards: each new screen goes on top, and going back takes the top card away.

### NotificationCenter (Foundation)
**Meaning:** A Foundation mechanism for in-process broadcast messaging: objects post named notifications and any number of observers receive them, used for system events like keyboard changes; unrelated to user-visible notifications.
**Usage:** "Listen for the keyboard-will-show notification on NotificationCenter to adjust the bottom inset."
**Related:** observer pattern, KVO (Key-Value Observing), Combine, UNUserNotificationCenter
**Plain:** An internal message board inside an Apple app where one part announces an event and any other part that cares hears about it. Users never see it.
**Simple:** A school loudspeaker: the office makes one announcement and every classroom that is listening hears it.

### ObservableObject and @Observable (SwiftUI observation)
**Meaning:** Ways to make model types observable by SwiftUI: the older ObservableObject protocol publishes changes through @Published properties, while the @Observable macro tracks exactly which properties a view reads, refreshing fewer views.
**Usage:** "Migrate the view model to @Observable so editing the title no longer redraws the whole list."
**Related:** property wrapper (@State, @Binding, @Published), SwiftUI, Swift Macros
**Plain:** Ways of marking an app's data so Apple's SwiftUI screens automatically refresh when that data changes.
**Simple:** A thermometer wired to a display: when the temperature changes, the display updates on its own.

### protocol-oriented programming (POP)
**Meaning:** A Swift design approach that models behaviour with protocols, default implementations in protocol extensions and value types, favouring composition of capabilities over class inheritance hierarchies.
**Usage:** "Make it protocol-oriented: a Cacheable protocol with a default extension beats another base class."
**Related:** Protocol, Extension, composition over inheritance, value type vs reference type (struct vs class)
**Plain:** A style of programming in Swift where you describe what things can do, like skills, and mix those skills together instead of building family trees of types.
**Simple:** Hiring by skills listed on badges, such as driver or cook, rather than by which family someone comes from.

### Sendable (Swift strict concurrency)
**Meaning:** A Swift protocol marking types whose values can be safely passed across concurrency domains such as tasks and actors; with strict concurrency checking, the compiler rejects sharing non-Sendable mutable state.
**Usage:** "Make the config a struct so it's Sendable; the class with mutable fields can't cross into the actor."
**Related:** actor isolation, Swift Concurrency (async/await, Actors), data race, value type vs reference type (struct vs class)
**Plain:** A Swift label saying a piece of data is safe to hand between tasks running at the same time without them messing it up.
**Simple:** A sealed letter can be passed between people safely; a shared whiteboard everyone scribbles on cannot.

### SF Symbols
**Meaning:** Apple's library of thousands of configurable vector icons designed to align with the San Francisco system font, supporting weights, scales, rendering modes and animations across Apple platforms.
**Usage:** "Use the SF Symbol for the share icon so it matches the text weight and Dynamic Type."
**Related:** asset catalog (.xcassets), Human Interface Guidelines (HIG), Dynamic Type, Accessibility (Cross-Platform)
**Plain:** A huge free set of icons from Apple that match the system's lettering and grow or shrink with text size.
**Simple:** A font made of pictures: a heart or a bin icon you type like a letter, matching the words around it.

### String Catalog (.xcstrings, Localizable.strings)
**Meaning:** Apple's localization resource formats: the older key-value Localizable.strings and .stringsdict files, and the newer .xcstrings String Catalog, which Xcode fills by extracting strings from code and tracks translation state per language.
**Usage:** "Xcode added the new button text to the String Catalog; it's marked untranslated for German."
**Related:** Localization (Cross-Platform), Plurals (Android / ICU), String Resources (Android res/values), Pseudolocalization
**Plain:** The files where an Apple app keeps all its text in each language, so the app can show the right words for every user's language.
**Simple:** A phrasebook with every sentence in English and its translation into each language side by side.

### target-action (UIKit)
**Meaning:** A UIKit and AppKit pattern where a control stores a target object and an action selector, and sends that message to the target when an event like a tap occurs.
**Usage:** "Wire the button with addTarget for touchUpInside instead of a gesture recognizer."
**Related:** UIKit, delegate pattern (delegation), Interface Builder (XIB / NIB), gesture recognizer
**Plain:** In Apple's older app toolkit, a button is told whom to notify and what to say when it's pressed, then sends that message every time.
**Simple:** A doorbell wired to one specific room: pressing it always rings there with the same chime.

### Task and TaskGroup (Swift structured concurrency)
**Meaning:** Swift's units of asynchronous work: Task starts concurrent work that can be awaited or cancelled, while TaskGroup runs a dynamic number of child tasks whose lifetimes are bound to the parent scope.
**Usage:** "Fetch the thumbnails in a TaskGroup so cancelling the screen cancels every download."
**Related:** Swift Concurrency (async/await, Actors), structured concurrency, cancellation, actor isolation
**Plain:** Ways in Swift to run several jobs at the same time and wait for them, so they all stop together if the main job is cancelled.
**Simple:** A team leader hands tasks to helpers; if the project is called off, every helper stops too.

### view modifier (SwiftUI)
**Meaning:** A SwiftUI method like padding, font or onTapGesture that wraps a view and returns a new modified view; order matters, and custom modifiers bundle reusable styling or behaviour.
**Usage:** "Put the background modifier after padding, otherwise the color won't cover the inset."
**Related:** SwiftUI, Result builder (@ViewBuilder), Previews (SwiftUI Previews), decorator pattern
**Plain:** In Apple's SwiftUI, a small instruction added to a screen element to change it, such as adding space, color or a tap action.
**Simple:** Wrapping a gift: paper first, then ribbon; swap the order and it looks different.

### App Clips
**Meaning:** Small, fast-loading parts of an iOS app, under a strict size limit, that users launch without installing the full app via NFC tags, QR codes, links or Maps, for a quick task like paying for parking.
**Usage:** "The parking meter's NFC tag opens the App Clip; after paying it offers the full app."
**Related:** NFC (Near Field Communication), Deep Link / Universal Link, Associated Domains (applinks), Instant Apps
**Plain:** A tiny piece of an iPhone app you can use instantly, without installing the whole app, for one quick job like renting a scooter.
**Simple:** Tasting a sample at a market stall instead of buying the whole cheese wheel.

### App Intents (Siri Shortcuts)
**Meaning:** Apple's framework for exposing app actions and data as intents that Siri, the Shortcuts app, Spotlight, widgets and the Action button can invoke, replacing the older SiriKit intent definitions.
**Usage:** "Expose 'Start timer' as an App Intent so users can trigger it from Shortcuts and Siri."
**Related:** app shortcuts (quick actions), Widget (WidgetKit), Siri, Deep Link / Universal Link
**Plain:** A way for an iPhone app to tell the system what actions it can do, so you can trigger them by asking Siri or building a shortcut.
**Simple:** Giving the receptionist a list of jobs you can do, so they can send callers straight to you.

### AsyncSequence and AsyncStream (Swift)
**Meaning:** Swift's protocol for sequences whose elements arrive asynchronously and are consumed with for await, with AsyncStream as a convenient way to bridge callbacks or delegates into one.
**Usage:** "Wrap the location delegate in an AsyncStream and iterate it with for await."
**Related:** Swift Concurrency (async/await, Actors), Combine, Kotlin Flow (Flow), Task and TaskGroup
**Plain:** In Swift, a list of values that arrive one by one over time, like incoming messages, that code can wait for and handle in order.
**Simple:** A conveyor belt delivering parcels one at a time; you handle each as it arrives.

### compositional layout (UICollectionViewCompositionalLayout)
**Meaning:** A declarative UIKit layout API that builds collection views from items, groups and sections, supporting grids, carousels with orthogonal scrolling and mixed layouts without subclassing a custom layout.
**Usage:** "Use a compositional layout for the horizontally scrolling rows instead of nesting collection views."
**Related:** UICollectionView, diffable data source, Auto Layout, UIKit
**Plain:** An Apple tool for arranging items on a screen by describing building blocks, such as items inside groups inside sections, to make grids and sliding rows.
**Simple:** Building a bookshelf from boxes: books go in boxes, boxes on shelves, and some shelves slide sideways.

### HealthKit
**Meaning:** Apple's framework and encrypted on-device store for health and fitness data such as steps, heart rate and workouts, with per-data-type read and write permissions controlled by the user.
**Usage:** "Request HealthKit read access only for steps; asking for everything gets the app rejected."
**Related:** device sensors, Health App Rules, watchOS, Privacy Manifest (Required Reason APIs)
**Plain:** Apple's secure place on the iPhone for health and fitness information. Apps may read or add data only with the person's permission for each type.
**Simple:** A medical folder kept at home where you decide which doctor may read or add which pages.

### Live Activities (Dynamic Island)
**Meaning:** An iOS feature showing real-time, glanceable updates for an ongoing event on the Lock Screen and in the Dynamic Island, built with ActivityKit and WidgetKit and updated locally or by push.
**Usage:** "Start a Live Activity when the order ships so the courier's ETA shows on the Lock Screen."
**Related:** Widget (WidgetKit), Push Notification (APNs), local notification, SwiftUI
**Plain:** A small, constantly updating card on the iPhone lock screen or top of the screen showing something happening now, like a delivery or a match score.
**Simple:** A scoreboard visible from the street, so you see the score without entering the stadium.

### Mac Catalyst
**Meaning:** Apple technology that lets an iPad app built with UIKit run natively on macOS, adding Mac-specific behaviours like menus, windows and keyboard shortcuts while sharing most of the codebase.
**Usage:** "Enable Mac Catalyst and add a menu bar; the iPad code runs on the Mac almost unchanged."
**Related:** UIKit, Cross-Platform Development, SwiftUI, Xcode
**Plain:** A way to turn an iPad app into a Mac app using mostly the same code, with Mac touches like menus added.
**Simple:** Moving into a new flat with the same furniture, just adding a few things that suit the new room.

### Main Thread Checker
**Meaning:** An Xcode runtime diagnostic that detects calls to UIKit, AppKit and other main-thread-only APIs from background threads and pauses or logs at the offending call.
**Usage:** "Main Thread Checker caught us updating the label from the network callback."
**Related:** Main Thread (UI Thread), MainActor, GCD (Grand Central Dispatch), Thread Sanitizer (TSan)
**Plain:** A checking tool in Apple's developer software that warns when code tries to change the screen from the wrong part of the program.
**Simple:** A stage manager stopping a stagehand who tries to move scenery while the actors are mid-scene.

### result builder (@ViewBuilder)
**Meaning:** A Swift language feature that turns a block of statements, including if and switch, into a combined value through static build methods; @ViewBuilder uses it to compose SwiftUI views declaratively.
**Usage:** "Mark the helper with @ViewBuilder so it can return different views from each branch."
**Related:** SwiftUI, view modifier, domain-specific language (DSL), Swift Macros
**Plain:** A Swift feature that lets you list things one after another, and the language quietly combines them into one result, like a screen made of parts.
**Simple:** Writing a shopping list line by line and having it automatically turned into one packed bag.

### Swift Macros
**Meaning:** Compile-time code generation in Swift 5.9 and later: macros, implemented with SwiftSyntax and run by the compiler, expand into ordinary Swift code, as with @Observable or #Preview.
**Usage:** "Write a macro to generate the Codable boilerplate instead of hand-writing coding keys."
**Related:** Swift, ObservableObject and @Observable, code generation, metaprogramming
**Plain:** A Swift feature where short markers in code are expanded by the build tools into longer code automatically, saving programmers repetitive typing.
**Simple:** A rubber stamp that prints a whole address block, so you don't handwrite it on every envelope.

### Apple platform OSes (watchOS, tvOS, visionOS)
**Meaning:** Apple's operating systems for Vision Pro headsets, Apple Watch and Apple TV, sharing much of the iOS SDK, Swift and SwiftUI, each with its own interaction model, constraints and App Store requirements.
**Usage:** "Most of the SwiftUI views compile for watchOS, but the layout needs a separate glanceable design."
**Related:** SwiftUI, Mac Catalyst, ARKit and RealityKit, Xcode
**Plain:** The systems running Apple's headset, watch and TV box. Apps for them use the same tools as iPhone apps but are designed for each device.
**Simple:** The same cook preparing a meal for a picnic, a dinner party and a cinema snack: same skills, different serving.

### Xcode Cloud
**Meaning:** Apple's hosted continuous integration and delivery service built into Xcode and App Store Connect, running workflows that build, test, archive and distribute apps to TestFlight on Apple-managed machines.
**Usage:** "Xcode Cloud builds each pull request and pushes main to TestFlight automatically."
**Related:** CI/CD (Continuous Integration / Continuous Delivery), TestFlight (Distribution), App Store Connect, Fastlane (xcodebuild / gym / match)
**Plain:** Apple's online service that automatically builds, tests and sends out app versions to testers every time developers change the code.
**Simple:** A bakery robot that bakes and taste-tests every new recipe version and ships good batches to testers.

### zombie objects (NSZombie)
**Meaning:** An Xcode debugging mode that keeps deallocated Objective-C objects as zombies, so any message sent to them is reported instead of crashing unpredictably, exposing use-after-free bugs.
**Usage:** "Enable Zombie Objects in the scheme; it shows the delegate is called after deallocation."
**Related:** ARC (Automatic Reference Counting), use-after-free, Memory Graph / Leaks, Instruments
**Plain:** A debugging setting for Apple apps that leaves a marker where deleted data used to be, so the app reports anyone still trying to use it.
**Simple:** Leaving a "moved out" sign on an old flat door, so anyone still knocking is noticed and redirected.

### Liquid Glass
**Meaning:** Apple's design language introduced with iOS 26 and its sister systems, in which bars and controls use a translucent material that bends light and adapts to the content beneath. Standard controls adopt it when rebuilt with the new SDK.
**Usage:** "Our custom tab bar clashes with Liquid Glass, so go back to the system one."
**Related:** Human Interface Guidelines, Material 3 Expressive, vibrancy, SwiftUI
**Plain:** Apple's see-through, glass-like look for buttons and bars across its devices.
**Simple:** A magnifying glass on a newspaper: you see the tool and the text shifting beneath it.

### Foundation Models framework (Apple on-device LLM API)
**Meaning:** A Swift framework introduced with iOS 26 that gives apps access to the on-device language model behind Apple Intelligence, with structured output and tool calling. The on-device model works offline on supported devices; since iOS 27 the same API can also use other models, including server ones.
**Usage:** "Use the Foundation Models framework for tagging notes, with a plain keyword fallback on older phones."
**Related:** Core ML, Gemini Nano, Swift Macros, App Intents
**Plain:** Lets apps use the AI model built into newer Apple devices, which works even without internet.
**Simple:** A clerk in your own office who drafts letters without posting them to an agency.

### Swift Testing (@Test, #expect)
**Meaning:** Apple's newer testing framework for Swift, built on macros, with parameterised tests and parallel runs by default. It coexists with XCTest, which is still used for performance tests and many existing suites; UI tests can use Swift Testing since Xcode 27.3.
**Usage:** "Write new unit tests in Swift Testing and leave the existing UI tests on XCTest for now."
**Related:** Test, Swift Macros, XCUITest, parameterized test
**Plain:** A modern way to write automatic checks for apps built in Swift.
**Simple:** A new checklist form with clear tick boxes, used alongside the old logbook.

### SwiftUI environment (@Environment, EnvironmentValues)
**Meaning:** A set of values, such as colour scheme, locale or custom dependencies, passed implicitly down the SwiftUI view tree. A child reads one with @Environment, and any ancestor can override it.
**Usage:** "Read the colour scheme from the SwiftUI environment instead of passing it to each view."
**Related:** property wrapper, CompositionLocal, InheritedWidget, view modifier
**Plain:** Shared settings that every part of a screen can read without being handed them directly.
**Simple:** Background music in a shop: every aisle hears it without anyone carrying a speaker around.

### GeometryReader
**Meaning:** A SwiftUI container that gives its content the size and position offered by the parent. It takes all available space, so careless use breaks layouts, and newer modifiers cover many of its uses.
**Usage:** "The card stretched because GeometryReader grabbed the full height."
**Related:** SwiftUI, view modifier, SwiftUI preferences, Auto Layout
**Plain:** A way for part of a screen to find out how much space it has, so it can size itself.
**Simple:** Measuring the alcove before you order the shelf.

### SwiftUI preferences (PreferenceKey)
**Meaning:** A mechanism for passing values up the SwiftUI view tree from children to ancestors, the reverse of the environment. It is often used to report a child's size or a title.
**Usage:** "Report the header height through a preference key so the parent can offset the list."
**Related:** SwiftUI environment, GeometryReader, view modifier
**Plain:** Lets a small part of the screen report information back to the part that contains it.
**Simple:** Team members write their shirt sizes on a sheet, and the organiser reads the combined list.

### opaque return type (some View)
**Meaning:** A Swift return type written with some that hides the concrete type while the compiler still knows it. It lets SwiftUI bodies return deeply nested view types without spelling them out.
**Usage:** "Both branches must return the same type here, because the function has an opaque return type."
**Related:** existential type, Protocol, SwiftUI, type parameter
**Plain:** A promise that a function always returns one particular kind of thing, without naming it to the caller.
**Simple:** A mystery flavour ice cream: the maker knows the exact recipe, and you only know it is ice cream.

### default actor isolation (MainActor by default)
**Meaning:** A Swift 6.2 compiler setting that chooses the isolation of code with no annotation, either nonisolated or the main actor. With MainActor as the default, app code meets fewer data race errors, but background work must opt out explicitly.
**Usage:** "With default actor isolation set to MainActor, mark the image decoder @concurrent."
**Related:** MainActor, actor isolation, Sendable, Swift Concurrency
**Plain:** A setting that can keep app code in one safe lane by default, so it only runs in parallel where the developer says so.
**Simple:** A swimming class stays in the shallow lane unless the coach sends someone to the deep end.

### nonisolated
**Meaning:** A Swift keyword marking a function or property as not belonging to its type's actor, so it can be called without waiting for that actor. It cannot directly touch the actor's protected state.
**Usage:** "Mark the ID property nonisolated so we can read it without an await."
**Related:** actor isolation, MainActor, Sendable, default actor isolation
**Plain:** Marks a part of the code that anyone may use straight away, because it touches nothing that needs guarding.
**Simple:** The opening hours on a bank's door can be read without queuing for a clerk.

### Swift Charts
**Meaning:** Apple's framework for building charts such as lines, bars and points in SwiftUI with a declarative syntax. It provides axes, scales and basic accessibility support automatically.
**Usage:** "Replace the third-party graph with Swift Charts and get VoiceOver support along the way."
**Related:** SwiftUI, view modifier, Accessibility, HealthKit
**Plain:** A ready-made way to draw graphs in Apple apps.
**Simple:** You give the numbers to a sign maker who already knows how to draw the axes.

### TipKit
**Meaning:** An Apple framework for showing short in-app tips that point out features, with rules on when and how often each appears. It remembers dismissed tips so users are not nagged.
**Usage:** "Use TipKit to mention the long-press menu after the third visit."
**Related:** SwiftUI, tooltip, permission priming, onboarding
**Plain:** A tool for showing small hints in an app at the right moment, and not repeating them endlessly.
**Simple:** A museum guide who mentions the hidden staircase once, when you are standing near it.

### Vision framework (Apple Vision)
**Meaning:** An Apple framework for analysing images on the device, including text recognition, barcodes, faces, body poses and object tracking. It can also run custom Core ML models on images.
**Usage:** "Run the receipt through the Vision framework and parse the recognised lines."
**Related:** Core ML, ML Kit, AVFoundation, VisionKit
**Plain:** Lets Apple apps recognise text, faces and objects in pictures without sending them away.
**Simple:** A sorter who reads each envelope's address without opening the letter.

### WatchConnectivity (WCSession)
**Meaning:** The framework an iPhone app and its Apple Watch app use to exchange messages, files and state. Instant messages need the counterpart to be reachable, while background transfers arrive when the system allows.
**Usage:** "Send the workout settings through WatchConnectivity as application context, not as a live message."
**Related:** Apple platform OSes, HealthKit, Background Modes, Wear OS
**Plain:** The link that lets an iPhone app and its watch version share information.
**Simple:** Two colleagues who talk when both are at their desks and leave notes when one is out.

### CarPlay
**Meaning:** Apple's system for showing selected iPhone apps on a car's display. Third-party apps need an entitlement for their category and mostly use fixed templates designed to limit driver distraction.
**Usage:** "Apply for the CarPlay entitlement early, because we can't test in a car without it."
**Related:** Android Auto and Android TV, Scene, Entitlements, Human Interface Guidelines
**Plain:** Shows suitable iPhone apps on a car's screen in a simplified form that is safer while driving.
**Simple:** A drive-through menu: fewer choices and bigger letters than the one inside.

### CallKit (PushKit, VoIP push)
**Meaning:** CallKit shows a calling app's calls in the system phone interface, and PushKit delivers the VoIP pushes that wake it. The app must normally report a call for each such push or the system terminates it; since iOS 26.4, push metadata says whether a report is required.
**Usage:** "The app is being killed because we get the VoIP push but don't report the call to CallKit."
**Related:** Push Notification, Silent Push, Background Modes, VoIP
**Plain:** Makes calls from internet calling apps ring and look like normal phone calls.
**Simple:** An outside caller put through the office switchboard, so your desk phone rings as usual.

### Core Bluetooth
**Meaning:** Apple's framework for finding, connecting to and exchanging data with Bluetooth Low Energy devices. An app usually acts as the central that reads characteristics offered by a peripheral.
**Usage:** "Core Bluetooth finds the sensor, but we never subscribe to its characteristic."
**Related:** Bluetooth Low Energy, Background Modes, Usage Description, NFC
**Plain:** The tool Apple apps use to talk to nearby wireless gadgets such as heart rate straps.
**Simple:** A listener tunes in to a small radio station and picks which programmes to follow.

### SFSafariViewController
**Meaning:** A system view controller that shows a web page inside an app with Safari's interface and protections. The app cannot see what the user does there, unlike in a WKWebView it controls.
**Usage:** "Open the help article in SFSafariViewController rather than building our own browser."
**Related:** WKWebView, Custom Tabs, ASWebAuthenticationSession, UIViewController
**Plain:** Shows a web page inside an iPhone app using Safari, while keeping what you do there private from the app.
**Simple:** A shop lends you a private phone booth instead of listening in at the counter.

### ASWebAuthenticationSession
**Meaning:** An Apple API for running a web-based login, such as OAuth, in a secure browser sheet and returning the result to the app through a callback. It can share existing browser sessions or run a private one.
**Usage:** "Use ASWebAuthenticationSession for single sign-on so the app never touches the password."
**Related:** OAuth, SFSafariViewController, Custom Tabs, Custom URL Scheme
**Plain:** A safe window for signing in to an app through a website, which then sends you back to the app.
**Simple:** You collect a stamped visitor pass at reception and return to the meeting room with it.

### background URLSession (background transfer)
**Meaning:** A URLSession configuration that hands uploads and downloads to a system process, so they continue while the app is suspended. The system relaunches the app to report completion, except after the user force quits it.
**Usage:** "Large video uploads belong in a background URLSession, or they die when the user switches apps."
**Related:** URLSession, Background Modes, BGTaskScheduler, resumable download
**Plain:** Lets an iPhone finish a large upload or download even after you leave the app.
**Simple:** You drop a parcel at the depot and go home, and the courier finishes the trip.

### Core Data migration (lightweight migration)
**Meaning:** Updating a stored Core Data database to a new model version. Lightweight migration is inferred automatically for simple changes such as added attributes, while bigger changes need a mapping or staged steps.
**Usage:** "Renaming that attribute needs a renaming identifier, or lightweight migration will drop the data."
**Related:** Core Data, SwiftData, Room migration, schema version
**Plain:** Changing how an app organises its saved data during an update, without losing what is already there.
**Simple:** Relabelling a filing cabinet and moving the folders so everything can still be found.

### jetsam (out-of-memory termination, OOM kill)
**Meaning:** The iOS mechanism that kills processes when memory runs low or an app exceeds its limit. It leaves a jetsam event report rather than a normal crash log, so users just see the app vanish.
**Usage:** "There's no crash log because it was jetsam: we decoded forty full-size photos at once."
**Related:** Low Memory Killer, Memory Footprint, iOS crash log, MetricKit
**Plain:** The iPhone closes an app that uses too much memory, often without an ordinary crash report.
**Simple:** A bouncer removes the guest taking up too many chairs when the club is full.

### Tuist (XcodeGen)
**Meaning:** Tools that generate Xcode projects from a readable manifest instead of keeping the project file by hand. This avoids merge conflicts in project files; Tuist also adds caching and other tools for large codebases.
**Usage:** "We moved to Tuist after the third project file merge conflict in a week."
**Related:** Xcode Project, Swift Package Manager, Monorepo, build settings and build phases
**Plain:** Tools that build the project setup file for iPhone apps automatically from a short description.
**Simple:** Printing a fresh seating plan from the guest list instead of three people editing one chart.

### SwiftLint
**Meaning:** A community tool that checks Swift code against style and convention rules, with autocorrection for some of them. It usually runs as a build step or in CI.
**Usage:** "SwiftLint fails the build on force unwraps, so handle the optional properly."
**Related:** Swift, force unwrap, detekt, lint
**Plain:** An automatic checker that keeps Swift code tidy and consistent.
**Simple:** A spellchecker for a team that agreed on one house style.

### Apple Developer account
**Meaning:** An Apple account enrolled in the Apple Developer Program, which has a yearly fee and gives access to distribution certificates, provisioning, TestFlight and App Store publishing. Organizations can add team members with roles.
**Usage:** "Your device build works, but TestFlight needs a paid Apple Developer account."
**Related:** provisioning profile, code signing, TestFlight, App Store Connect
**Plain:** The membership you need with Apple before you can share or sell iPhone apps.
**Simple:** A market trader's license: you can cook at home without it, but not sell at the stall.

### iOS SDK version and deployment target
**Meaning:** The SDK version is the set of Apple APIs you build against, while the deployment target is the oldest iOS version the app will install on. Newer APIs need availability checks when the target is older.
**Usage:** "Raising the deployment target drops some users, check the analytics first."
**Related:** availability check, Xcode, backward compatibility, minSdk
**Plain:** One number says which toolbox you build with, the other how old a phone can be and still run the app.
**Simple:** You can cook from the newest cookbook, but must skip or replace recipes that old ovens can't handle.

### AppDelegate
**Meaning:** The object that receives app-level events in iOS, such as launch finishing, push notification registration and background download callbacks. SwiftUI apps add one with UIApplicationDelegateAdaptor when they need these.
**Usage:** "Register the push token in the AppDelegate, SwiftUI has no modifier for that."
**Related:** SceneDelegate, SwiftUI App protocol (@main, WindowGroup), push notification, app lifecycle
**Plain:** The app's front desk for messages from the system, such as "you've started" or "here is your notification address".
**Simple:** A building receptionist who takes deliveries and announcements on behalf of everyone inside.

### viewDidLoad
**Meaning:** A UIViewController method called once after its view hierarchy has been loaded into memory. It suits one-time setup such as adding subviews and constraints, but final view sizes aren't known yet.
**Usage:** "Don't calculate frames in viewDidLoad, the size isn't final there."
**Related:** viewWillAppear and viewDidAppear, UIViewController, Auto Layout, viewDidLayoutSubviews
**Plain:** The moment a screen has been built for the first time, before anyone necessarily sees it.
**Simple:** Furnishing a shop once before opening. The shelves go up then, not each time a customer walks in.

### viewWillAppear and viewDidAppear
**Meaning:** UIViewController callbacks that run every time a screen is about to show and after it has appeared. Use the first to refresh content and the second to start things like animations or analytics.
**Usage:** "Reload the list in viewWillAppear so edits from the detail screen show up."
**Related:** viewDidLoad, viewWillDisappear, UINavigationController, UIViewController
**Plain:** Two signals: "you're about to be seen" and "you're on screen now". Both repeat each time you return.
**Simple:** A performer checks the costume as the curtain rises, and starts the act once it is fully up.

### IBOutlet and IBAction
**Meaning:** Annotations that connect code to Interface Builder. An IBOutlet is a property referring to a view in a storyboard or XIB, and an IBAction is a method triggered by a control's event.
**Usage:** "The app crashes with a nil outlet because the storyboard connection got broken."
**Related:** storyboard, XIB, UIViewController, selector (#selector)
**Plain:** Wires between the drawn screen and the code: one lets code reach an item, the other lets a tap reach code.
**Simple:** A labeled cord to a lamp so you can dim it, and a bell push wired back to you.

### UIStackView
**Meaning:** A UIKit view that lays out its arranged subviews in a row or column, with configurable distribution, alignment and spacing, creating the Auto Layout constraints for you. Hidden views are removed from the layout.
**Usage:** "Put the labels in a UIStackView and hiding one will close the gap."
**Related:** Auto Layout, content hugging and compression resistance, NSLayoutConstraint and layout anchors, SwiftUI stacks (VStack, HStack, ZStack)
**Plain:** A container that lines things up neatly in a row or a column without you placing each one.
**Simple:** A tray with slots: take one item out and the others slide together.

### UIScrollView
**Meaning:** The UIKit view that lets users pan and zoom content larger than its frame. With Auto Layout its content size comes from constraints to the content layout guide. Table and collection views build on it.
**Usage:** "The page won't scroll because nothing ties the content to the bottom of the UIScrollView."
**Related:** UITableView, UICollectionView, content size, Auto Layout
**Plain:** A window you can slide to see content that doesn't fit on screen.
**Simple:** Looking at a large map through a small frame and dragging the map underneath.

### UILabel and UIButton
**Meaning:** Basic UIKit views. UILabel shows read-only text, and UIButton is a control that sends actions when tapped, with titles and styles per state. Both should support Dynamic Type and accessibility labels where needed.
**Usage:** "Use a UIButton, not a tappable UILabel, so VoiceOver announces it properly."
**Related:** UIControl, Dynamic Type, VoiceOver, IBOutlet and IBAction
**Plain:** The two everyday iPhone pieces: a bit of writing, and something you press.
**Simple:** A name plate on a door tells you something. The bell beside it does something when pushed.

### CALayer and Core Animation
**Meaning:** Every UIKit view is backed by a CALayer that holds its visual content and properties such as corner radius and shadow. Core Animation composites the layers and animates their properties on a separate render server.
**Usage:** "The shadow stutters, set a shadowPath on the CALayer."
**Related:** UIView, UIView.animate, offscreen rendering, frame drops
**Plain:** Behind each item on an iPhone screen is a drawing sheet that the system can move and fade smoothly.
**Simple:** Cartoon makers move transparent sheets over a background instead of redrawing the whole picture.

### UIHostingController
**Meaning:** A UIViewController that displays a SwiftUI view inside a UIKit app. It is the usual way to adopt SwiftUI screen by screen, presented or embedded like any other view controller.
**Usage:** "Wrap the new settings view in a UIHostingController and push it onto the existing stack."
**Related:** UIViewRepresentable, child view controller (container view controller), UINavigationController
**Plain:** An adapter that lets a screen made the new Apple way sit inside an older app.
**Simple:** A picture frame that fits the old wall hooks but holds a new print.

### child view controller (container view controller)
**Meaning:** A view controller added inside another, which manages part of its screen. The container calls addChild, adds the child's view and then didMove(toParent:), so lifecycle events are forwarded correctly.
**Usage:** "Make the map a child view controller so this file stops growing."
**Related:** UIViewController, UIHostingController, UITabBarController, viewWillAppear and viewDidAppear
**Plain:** One screen section with its own manager, living inside a bigger screen.
**Simple:** A shop-in-shop: the department store hosts it, but it has its own staff and counter.

### setNeedsLayout and layoutIfNeeded
**Meaning:** Two UIView methods. setNeedsLayout marks a view so layout happens in the next update cycle, while layoutIfNeeded performs pending layout immediately. Calling layoutIfNeeded inside an animation block animates constraint changes.
**Usage:** "Update the constraint, then call layoutIfNeeded inside the animation block."
**Related:** layoutSubviews, Auto Layout, CALayer and Core Animation, NSLayoutConstraint and layout anchors
**Plain:** One says "tidy up soon", the other says "tidy up right now".
**Simple:** Adding a chore to tonight's list, or stopping to do it before the guests walk in.

### intrinsic content size
**Meaning:** The natural size a UIKit view reports based on its content, such as a label's text or a button's title and padding. Auto Layout uses it, so such views often need no explicit width or height.
**Usage:** "The custom badge collapses to zero until we override intrinsicContentSize."
**Related:** content hugging and compression resistance, Auto Layout, UILabel and UIButton
**Plain:** The size something would like to be, judging by what is inside it.
**Simple:** A parcel wrapped around a book is naturally book-sized unless someone forces it into another box.

### content hugging and compression resistance
**Meaning:** Auto Layout priorities that settle competition for space. Higher hugging stops a view growing beyond its content, and higher compression resistance stops it being squeezed below it.
**Usage:** "Raise the compression resistance on the price label so the title truncates instead."
**Related:** intrinsic content size, Auto Layout, UIStackView, layout priority
**Plain:** Rules for who gets stretched or squeezed when things don't fit exactly.
**Simple:** On a crowded bench, one person refuses to be squashed and another happily takes up the spare room.

### NSLayoutConstraint and layout anchors
**Meaning:** The code form of Auto Layout rules. Anchors such as topAnchor create NSLayoutConstraint objects concisely. Set translatesAutoresizingMaskIntoConstraints to false on code-created views and activate the constraints.
**Usage:** "Nothing shows because you forgot to activate the constraints from those anchors."
**Related:** Auto Layout, safe area layout guide, setNeedsLayout and layoutIfNeeded, UIStackView
**Plain:** Written instructions such as "keep this 16 points below that", which the iPhone uses to place items.
**Simple:** Hanging pictures by rules like "a hand's width under the shelf", so they stay right if the shelf moves.

### IndexPath
**Meaning:** A value identifying a position in a list or grid by section and row or item. Table and collection views pass it to data source and delegate methods. It is a position, not a stable identity.
**Usage:** "Don't store the IndexPath across an update, the row may have moved."
**Related:** UITableView, UICollectionView, diffable data source, Identifiable and Hashable
**Plain:** An address for a row in a list: which group, and which place within it.
**Simple:** "Third shelf, fifth book" finds a spot, but after rearranging, a different book may sit there.

### SwiftUI stacks (VStack, HStack, ZStack)
**Meaning:** SwiftUI containers that arrange views vertically, horizontally or on top of each other, with spacing and alignment options. VStack and HStack create all their children at once, so long scrolling content needs lazy versions.
**Usage:** "Overlay the badge with a ZStack and keep the text in a VStack."
**Related:** LazyVStack, List and ForEach (SwiftUI), Spacer, UIStackView
**Plain:** Three ways to arrange things on an iPhone screen: down, across or layered.
**Simple:** Building a sandwich top to bottom, setting plates side by side, or placing a sticker on a lid.

### List and ForEach (SwiftUI)
**Meaning:** List is SwiftUI's scrolling, platform-styled list of rows. ForEach generates views from a collection and needs stable identifiers so SwiftUI can track each row through inserts, moves and deletes.
**Usage:** "Don't use the array index as the id in ForEach, swipe to delete will misbehave."
**Related:** Identifiable and Hashable, LazyVStack, SwiftUI view identity (id modifier), NavigationStack
**Plain:** Ways to turn a collection of items into rows on screen, each with its own identity.
**Simple:** Printing a guest list where every guest has a ticket number, so crossing one out removes the right person.

### LazyVStack
**Meaning:** A SwiftUI vertical stack that creates child views only as they are needed for display, normally inside a ScrollView. It lacks List's built-in features such as swipe actions and separators.
**Usage:** "Use a LazyVStack for the feed, the plain VStack builds every post at once."
**Related:** SwiftUI stacks (VStack, HStack, ZStack), ScrollView, List and ForEach (SwiftUI), LazyColumn
**Plain:** A column that builds each row only when you are about to scroll to it.
**Simple:** A guide who sets up each exhibit just before the group walks up to it.

### SwiftUI view identity (id modifier)
**Meaning:** How SwiftUI decides whether a view in a new update is the same as before, by its place in the code or an explicit id. Changing the id makes it a new view, resetting its state.
**Usage:** "Give the form an id tied to the user, so switching accounts clears the fields."
**Related:** @State, List and ForEach (SwiftUI), SwiftUI body re-evaluation, transition
**Plain:** SwiftUI's way of knowing whether something is the old item updated or a brand new one.
**Simple:** Same name tag, same guest who keeps their seat. A new tag means a new guest with an empty plate.

### SwiftUI body re-evaluation
**Meaning:** SwiftUI calls a view's body again when state it depends on changes, then updates only what differs. body should be cheap and free of side effects, since it can run often.
**Usage:** "Move the date formatting out of body, it runs on every update."
**Related:** @State, @Observable, SwiftUI view identity (id modifier), Instruments
**Plain:** The screen's description is worked out again whenever the information behind it changes.
**Simple:** A spreadsheet cell recalculates when its inputs change, so it shouldn't also send an email each time.

### onAppear and task modifier
**Meaning:** SwiftUI modifiers for starting work when a view shows. onAppear runs synchronous code, while task starts an async task that SwiftUI cancels when the view goes away, and can restart it when a given id changes.
**Usage:** "Load the data in task so the request is canceled if the user backs out."
**Related:** async let, Task cancellation (Task.isCancelled), SwiftUI view identity (id modifier), scenePhase
**Plain:** Hooks that say "when this shows up, do this". One can also stop its work when the view leaves.
**Simple:** Entering a room flips on a kettle, and the smarter version switches it off when you walk out.

### SwiftUI sheet and fullScreenCover
**Meaning:** Modifiers that present a screen modally when a Boolean or optional item becomes set. A sheet can usually be swiped down and leaves the context visible, while fullScreenCover takes the whole screen.
**Usage:** "Drive the editor sheet with an optional item so it always gets the right record."
**Related:** NavigationStack, @State, @Binding, presentationDetents
**Plain:** Ways to slide a temporary screen over the current one, either partly or completely.
**Simple:** A note laid on top of your work, versus a screen pulled down that hides the whole desk.

### withAnimation
**Meaning:** A SwiftUI function that wraps a state change so the resulting view differences animate, with a chosen curve or spring. It animates everything affected by that change.
**Usage:** "Wrap the toggle in withAnimation and the panel slides instead of jumping."
**Related:** transition, animation modifier, matchedGeometryEffect, SwiftUI body re-evaluation
**Plain:** It makes a screen change happen smoothly rather than all at once.
**Simple:** Dimming lights with a slow turn of the knob instead of flicking the switch.

### matchedGeometryEffect
**Meaning:** A SwiftUI modifier that links views sharing an id and namespace so that, on a state change, one appears to move and resize into the other. It suits expanding cards and sliding selection indicators.
**Usage:** "Use matchedGeometryEffect so the thumbnail grows into the header image."
**Related:** withAnimation, transition, SwiftUI view identity (id modifier), Namespace
**Plain:** It makes an item seem to glide and grow from one place on screen to another.
**Simple:** A magician's smooth swap: two different cards, but your eye sees one card travel.

### Identifiable and Hashable
**Meaning:** Swift protocols used by SwiftUI. Identifiable gives a value a stable id for lists and ForEach. Hashable lets values be compared and hashed, which navigation paths, selections and sets require.
**Usage:** "Make Product Identifiable with the server ID, not a UUID created on each load."
**Related:** List and ForEach (SwiftUI), NavigationStack, Codable, IndexPath
**Plain:** Labels that let an app tell items apart and keep track of which one you picked.
**Simple:** A passport number identifies the person, and a fingerprint-like code lets you look them up quickly in a file.

### SwiftUI App protocol (@main, WindowGroup)
**Meaning:** The entry point of a SwiftUI app: a struct marked @main that conforms to App and returns scenes. WindowGroup defines the main window content and can allow several windows on iPad and Mac.
**Usage:** "Inject the model container on the WindowGroup in the App struct."
**Related:** AppDelegate, scenePhase, SwiftData, Scene
**Plain:** The starting point that tells the system what the app shows when it opens.
**Simple:** The cover page and floor plan of a building: where you enter and which rooms open first.

### scenePhase
**Meaning:** A SwiftUI environment value reporting whether a scene is active, inactive or in the background. Apps use it to save data, pause timers or refresh when returning.
**Usage:** "Save the draft when scenePhase changes to background."
**Related:** SwiftUI App protocol (@main, WindowGroup), UIBackgroundTask (beginBackgroundTask), onAppear and task modifier, app lifecycle
**Plain:** It tells the app whether you're using it, briefly looking away or have switched to something else.
**Simple:** A shop knowing if a customer is at the counter, glancing at their phone or gone home.

### UIBackgroundTask (beginBackgroundTask)
**Meaning:** A request for extra execution time when an iOS app moves to the background, made with beginBackgroundTask. You must call endBackgroundTask when done or when the expiration handler runs, or the system may kill the app.
**Usage:** "Wrap the final upload in a background task so leaving the app doesn't cut it off."
**Related:** BGTaskScheduler, background URLSession, app lifecycle, scenePhase
**Plain:** The app asks the iPhone for a little more time to finish something after you switch away.
**Simple:** "Just one minute to lock up" as the building closes. Stay too long and security shows you out.

### Operation and OperationQueue
**Meaning:** Foundation classes for units of work and the queue that runs them, with dependencies between operations, a limit on concurrent work and cancellation. New Swift code often uses structured concurrency instead.
**Usage:** "The image pipeline uses an OperationQueue with maxConcurrentOperationCount set to three."
**Related:** DispatchQueue (main queue, global queue), serial vs concurrent queue, Task cancellation (Task.isCancelled)
**Plain:** An older iPhone system for lining up jobs, deciding their order and how many run at once.
**Simple:** A workshop job board where painting can't start until sanding is done, and only three benches work.

### DispatchQueue (main queue, global queue)
**Meaning:** The Grand Central Dispatch object that starts submitted blocks in order of arrival. The main queue runs on the main thread and handles UI, while global queues run work concurrently on background threads.
**Usage:** "Decode on a global queue, then hop back with DispatchQueue.main.async to update the label."
**Related:** serial vs concurrent queue, quality of service (QoS classes), MainActor, Grand Central Dispatch
**Plain:** Lines where an iPhone app leaves tasks. One line updates the screen, others do heavy work out of sight.
**Simple:** A front counter that only serves customers, and back rooms where the slow preparation happens.

### serial vs concurrent queue
**Meaning:** A serial queue runs one task at a time in order, which can protect shared data. A concurrent queue starts tasks in order but lets several run at once, so they can finish in any order.
**Usage:** "Put the cache writes on a serial queue and the race disappears."
**Related:** DispatchQueue (main queue, global queue), data race safety (Swift 6 language mode), actor, OperationQueue
**Plain:** One line handles jobs one by one, the other lets several be worked on together.
**Simple:** A single ticket window versus a row of self-service machines where whoever is quick leaves first.

### quality of service (QoS classes)
**Meaning:** Priority labels on iOS work, from userInteractive and userInitiated to utility and background. They tell the system how urgent a task is, affecting CPU scheduling and energy use.
**Usage:** "Give the prefetch utility QoS so it doesn't compete with scrolling."
**Related:** DispatchQueue (main queue, global queue), priority inversion, TaskPriority, Time Profiler
**Plain:** Tags that tell the iPhone which jobs matter right now and which can wait.
**Simple:** Mail marked urgent goes by express, while holiday catalogs can ride the slow truck.

### sync on main queue deadlock
**Meaning:** Calling DispatchQueue.main.sync while already on the main queue. The caller waits for a block that can't start until the caller finishes, so neither proceeds and the app stops responding or crashes.
**Usage:** "That crash is a sync on main queue deadlock, the helper is sometimes called from the main thread."
**Related:** DispatchQueue (main queue, global queue), deadlock, serial vs concurrent queue, watchdog termination
**Plain:** The screen's worker waits for itself to finish something, so nothing ever happens and the app freezes.
**Simple:** You lock your car key in the car and wait for yourself to hand it over.

### async let
**Meaning:** A Swift construct that starts a child task at the point of declaration so several async calls run concurrently, with the results awaited later. Unawaited children are canceled when the scope ends.
**Usage:** "Use async let for the avatar and the posts, there's no reason to fetch them one after another."
**Related:** TaskGroup, structured concurrency, Task cancellation (Task.isCancelled), onAppear and task modifier
**Plain:** Starts several slow jobs together and collects their results when they are needed.
**Simple:** Starting the laundry and boiling water at the same time, then picking up each when ready.

### Task cancellation (Task.isCancelled)
**Meaning:** Swift task cancellation is cooperative: canceling only sets a flag. Code must check Task.isCancelled or call Task.checkCancellation, though many system async APIs respond by throwing.
**Usage:** "The old search keeps running, check Task.isCancelled before applying the results."
**Related:** async let, onAppear and task modifier, structured concurrency, CancellationError
**Plain:** Asking a background job to stop only works if the job looks for the request.
**Simple:** A "please stop" note on a worker's desk does nothing until they glance at it.

### continuation (withCheckedContinuation)
**Meaning:** A bridge that turns callback or delegate-based APIs into async functions in Swift. The continuation must be resumed exactly once, and the checked version reports misuse.
**Usage:** "Wrap the old location callback in withCheckedThrowingContinuation and resume on every path."
**Related:** async and await, delegate pattern, Task cancellation (Task.isCancelled)
**Plain:** An adapter that lets old "call me back" code be used in the newer waiting style.
**Simple:** Handing a phone caller a numbered ticket: you must call back once, never twice and never not at all.

### data race safety (Swift 6 language mode)
**Meaning:** Compile-time checks in the Swift 6 language mode that reject code where mutable data could be accessed from several concurrency domains unsafely. Fixes use actors, MainActor isolation and Sendable types.
**Usage:** "Switching to Swift 6 mode flagged the shared cache, make it an actor."
**Related:** actor, Sendable, MainActor, serial vs concurrent queue
**Plain:** The compiler refuses code where two things might change the same information at once.
**Simple:** A building rule that won't approve plans where two doors open into the same spot.

### unowned reference
**Meaning:** A Swift reference that doesn't keep its object alive, like weak, but is assumed to always point to a live object. Accessing it after the object is freed crashes the app.
**Usage:** "Use weak there, unowned will crash if the request finishes after the screen closes."
**Related:** capture list ([weak self]), ARC, retain cycle, deinit
**Plain:** A pointer to something the app doesn't own and expects to still exist. If it doesn't, the app stops.
**Simple:** Walking into a friend's apartment without knocking because you're sure they still live there.

### capture list ([weak self])
**Meaning:** Syntax at the start of a Swift closure that controls how it captures values. [weak self] keeps a closure from retaining the object, which prevents retain cycles that would leak screens.
**Usage:** "The view controller never deallocates, add [weak self] to that observer closure."
**Related:** unowned reference, retain cycle, deinit, escaping closure (@escaping)
**Plain:** A note telling a stored piece of code not to hold on tightly to the screen, so it can be cleared away.
**Simple:** Keeping a friend's phone number rather than holding their arm, so they can leave whenever they like.

### deinit
**Meaning:** A Swift method on classes that runs just before an instance is freed, when no strong references remain. It is useful for cleanup and for checking that screens are really released.
**Usage:** "Add a log in deinit and see if the screen goes away after you dismiss it."
**Related:** ARC, retain cycle, capture list ([weak self]), Allocations and Leaks instruments
**Plain:** A last message an object sends as it is thrown away.
**Simple:** The note you leave when checking out of a room: lights off, keys returned.

### escaping closure (@escaping)
**Meaning:** A closure parameter that may be stored or run after the function has returned, such as a completion handler for a network call. Swift requires the @escaping mark and makes self captures in it explicit in classes.
**Usage:** "The completion is saved for later, so it has to be @escaping."
**Related:** capture list ([weak self]), trailing closure, completion handler, retain cycle
**Plain:** A piece of code handed over to be run later, after the job that received it has finished.
**Simple:** Leaving instructions with a neighbor to follow when the parcel arrives, long after you've left.

### trailing closure
**Meaning:** Swift syntax that lets a final closure argument be written after the parentheses, which can be omitted if it is the only argument. SwiftUI's container views rely on it heavily.
**Usage:** "That VStack block is just a trailing closure building the content."
**Related:** SwiftUI stacks (VStack, HStack, ZStack), escaping closure (@escaping), result builder
**Plain:** A neater way of writing code where the last instruction block sits outside the brackets.
**Simple:** Putting the long attachment after the letter rather than squeezing it into the middle of a sentence.

### enum with associated values
**Meaning:** A Swift enum whose cases each carry their own data, such as loading, loaded with items or failed with an error. A switch must handle every case, so UI states stay explicit.
**Usage:** "Model the screen as an enum with associated values instead of three optionals."
**Related:** sealed class and sealed interface, switch, Result type (Swift Result), guard statement
**Plain:** A fixed set of choices, each of which can bring its own details along.
**Simple:** A delivery update is either "on the way, with arrival time" or "failed, with reason", never both.

### guard statement
**Meaning:** A Swift statement that requires a condition or optional binding to succeed, otherwise its else block must leave the scope. It keeps the normal path unindented and unwrapped values remain available.
**Usage:** "Start with a guard statement for the missing URL and return early."
**Related:** optional binding, enum with associated values, if let, throws, try and catch (Swift errors)
**Plain:** A check at the door: if something needed is missing, stop here and leave.
**Simple:** No ticket, no entry. Everyone past the gate can be assumed to have one.

### Swift generics
**Meaning:** Functions and types written with type placeholders, optionally constrained to protocols, so one implementation works with many types while keeping type checking. Arrays, optionals and many SwiftUI APIs use them.
**Usage:** "Make the loader generic over Decodable so we don't copy it for every endpoint."
**Related:** protocol, existential type (any keyword), associated type, JSONDecoder
**Plain:** Writing one piece of code that works for many kinds of things without losing safety.
**Simple:** A box mold that works for chocolates or soap, but each box holds only one kind.

### existential type (any keyword)
**Meaning:** A Swift value typed as any Protocol, whose concrete type is only known at runtime. It allows mixed collections but adds indirection and loses some type information compared with generics.
**Usage:** "Store the services as any Logger, but prefer generics in the hot loop."
**Related:** Swift generics, protocol, opaque type, dynamic dispatch
**Plain:** A slot that accepts anything able to do a certain job, without saying exactly what it is.
**Simple:** Hiring "any licensed driver": flexible, but you only learn who turns up on the day.

### Result type (Swift Result)
**Meaning:** A Swift enum with success and failure cases, each carrying a value. It is handy for completion handlers and for storing an outcome, while async code usually just returns or throws.
**Usage:** "The old completion gives a Result, switch on it and handle the failure case."
**Related:** throws, try and catch (Swift errors), enum with associated values, continuation (withCheckedContinuation)
**Plain:** A package that holds either what you wanted or the reason it went wrong.
**Simple:** An envelope from the lab containing either the test result or a note saying why the sample failed.

### throws, try and catch (Swift errors)
**Meaning:** Swift's error handling: a function marked throws can fail with an Error, callers use try and handle it in do-catch or pass it up. try? turns a failure into nil, and try! crashes on error.
**Usage:** "Don't use try? on the decode, we lose the reason it failed."
**Related:** Result type (Swift Result), JSONDecoder, guard statement, Error protocol
**Plain:** A way for code to report that something went wrong and for the caller to decide what to do.
**Simple:** A courier who may come back saying "nobody home", and you choose to retry, reroute or tell the sender.

### computed property and property observer (didSet)
**Meaning:** A computed property works out its value each time it is read and stores nothing. A property observer such as willSet or didSet runs code when a stored property changes.
**Usage:** "Reload the label in didSet, and make the full name a computed property."
**Related:** property wrapper, @State, UILabel and UIButton, stored property
**Plain:** One kind of value is calculated when asked for. The other kind lets you react when someone changes it.
**Simple:** Age worked out from a birthday each time, versus a thermostat that switches the fan when you move the dial.

### access control (private, internal, public)
**Meaning:** Swift keywords limiting where code can be used. private restricts to the enclosing declaration and its extensions in the file, internal, the default, to the module, and public or open to other modules.
**Usage:** "The app can't see your new function from the package, mark it public."
**Related:** Swift module and import, fileprivate, encapsulation, Swift Package Manager
**Plain:** Rules for which parts of a program may use which other parts.
**Simple:** Your diary, the office noticeboard and the shop window: each is visible to a different crowd.

### CodingKeys
**Meaning:** An enum conforming to CodingKey that maps Swift property names to different keys in encoded data, such as JSON. It also lets you leave properties out, provided they have defaults.
**Usage:** "Add CodingKeys so user_id maps to userID."
**Related:** Codable, JSONDecoder, JSONEncoder, keyDecodingStrategy
**Plain:** A small translation table between the names in the app and the names in the data it receives.
**Simple:** A list saying that the form's "surname" box is the same thing as your database's "last name".

### JSONDecoder
**Meaning:** The Foundation class that turns JSON data into Swift types conforming to Decodable, with settings for key and date formats. It throws a DecodingError describing what didn't match.
**Usage:** "The JSONDecoder fails on the date, set the dateDecodingStrategy."
**Related:** CodingKeys, Codable, throws, try and catch (Swift errors), URLSession
**Plain:** A converter that reads data sent over the internet and builds app objects from it. JSON is a common text format for data.
**Simple:** Unpacking a flat box by its instructions into a finished chair, and complaining when a screw is missing.

### Documents, Caches and tmp directories
**Meaning:** Folders in an iOS app's sandbox with different rules. Documents holds user data and is backed up, Library/Caches holds recreatable files that the system may delete, and tmp is for short-lived files.
**Usage:** "Put downloaded thumbnails in Caches, not Documents, or we bloat users' backups."
**Related:** app sandbox, FileManager, iCloud backup, UserDefaults
**Plain:** Three drawers in an app: one for things to keep, one for things that can be fetched again and one for scraps.
**Simple:** Family albums go in the safe, takeout menus go in a drawer, and wrapping paper lies by the trash can.

### NSManagedObjectContext
**Meaning:** The Core Data workspace where objects are fetched, created and changed, with nothing persisted until save is called. Each context is tied to a queue, so use perform and don't pass its objects across threads.
**Usage:** "Import on a background context and merge the changes into the view context."
**Related:** Core Data, NSPredicate, NSPersistentContainer, NSManagedObject
**Plain:** A working desk for stored app data: you edit copies there and then save them for good.
**Simple:** Editing a shared draft on your desk. Nothing reaches the archive until you file it.

### NSPredicate
**Meaning:** A Foundation object describing a filter condition, used in Core Data fetch requests and to filter collections. Pass values as format arguments rather than building the string yourself.
**Usage:** "Add an NSPredicate to fetch only unread messages."
**Related:** NSManagedObjectContext, NSFetchRequest, NSSortDescriptor, SwiftData
**Plain:** A written rule that picks which items to show, such as only the unread ones.
**Simple:** Telling a librarian "only books published this year", and receiving just those.

### NSObject and @objc
**Meaning:** NSObject is the root class of most Objective-C based types, and @objc exposes Swift members to the Objective-C runtime. They are needed for selectors, some delegates and key-value observing.
**Usage:** "The timer target method needs @objc or the selector won't compile."
**Related:** selector (#selector), Objective-C runtime, method swizzling, KVO
**Plain:** A base and a label that let newer Swift code be used by Apple's older system.
**Simple:** Adding your extension to the old office phone directory so the old switchboard can call you.

### selector (#selector)
**Meaning:** The name of an Objective-C method, written in Swift with #selector, passed so another object can call it later. iOS uses it for target-action on controls, timers, gesture recognizers and notifications.
**Usage:** "Hook the button with addTarget and a #selector to the save method."
**Related:** NSObject and @objc, IBOutlet and IBAction, target-action, closure
**Plain:** A written-down method name that the system can use to call your code when something happens.
**Simple:** Leaving a note saying "when the bell rings, call the baker" with the job's name on it.

### Objective-C category
**Meaning:** An Objective-C feature that adds methods to an existing class, even a system one, without subclassing. A method name that clashes with another can override it unpredictably, so prefixes are used.
**Usage:** "Prefix the methods in that category so they don't collide with a system one."
**Related:** extension function (Kotlin), Objective-C runtime, method swizzling, Swift extension
**Plain:** A way to give an existing kind of object extra abilities without rebuilding it.
**Simple:** Taping a new instruction card to a machine. If two cards share a title, nobody knows which applies.

### method swizzling
**Meaning:** Exchanging the implementations of two Objective-C methods at runtime, so calls to one run the other's code. Some SDKs use it to hook lifecycle events, and it can cause hard-to-trace conflicts.
**Usage:** "Two analytics SDKs swizzle viewDidAppear, that's where the double event comes from."
**Related:** Objective-C runtime, NSObject and @objc, Objective-C category, third-party SDK
**Plain:** Secretly swapping what two commands do while the app runs. It is powerful and easy to break.
**Simple:** Swapping the labels on two light switches' wires. Everyone flips the same switch and gets a different lamp.

### Swift module and import
**Meaning:** A module is a unit of code distributed together, such as an app target, framework or package product. import makes its public declarations available in a file.
**Usage:** "Split networking into its own module so previews build faster."
**Related:** access control (private, internal, public), Swift Package Manager, framework, build target
**Plain:** Code packed as one unit that other code can ask to use.
**Simple:** A toolbox you bring to the bench: you say which box you want, and only its outside-facing tools are offered.

### Time Profiler
**Meaning:** The Instruments template that samples an app's call stacks at short intervals to show where CPU time is spent. Profile a release build on a real device for meaningful numbers.
**Usage:** "Run Time Profiler while scrolling and look at what the main thread is doing."
**Related:** Instruments, Allocations and Leaks instruments, main thread, hitches
**Plain:** A measuring tool that shows which parts of an app keep the processor busiest.
**Simple:** Glancing at a team every few seconds and noting what each is doing, to learn where the day goes.

### Allocations and Leaks instruments
**Meaning:** Two Instruments tools for memory. Allocations tracks objects created and still alive, and Leaks finds memory that can no longer be reached. Growth that is still referenced, such as a retain cycle or cache, may need the memory graph.
**Usage:** "Open and close the screen ten times in Allocations and watch whether the count keeps rising."
**Related:** Instruments, retain cycle, deinit, Memory Graph Debugger
**Plain:** Tools that show what an app is holding in memory and whether it forgets to let things go.
**Simple:** Counting the cups in the office each evening to see whether some never come back to the cupboard.

### UIPasteboard
**Meaning:** The UIKit class for reading and writing the iOS clipboard. iOS tells the user or asks permission when an app reads content copied elsewhere, so read only on a clear user action.
**Usage:** "Use UIPasteControl or we'll trigger the paste permission prompt at launch."
**Related:** UIPasteControl, clipboard, privacy, runtime permission
**Plain:** The iPhone's clipboard. The phone lets you know when an app looks at what you copied.
**Simple:** Someone peeking at the note in your pocket sets off a little announcement.

### PhotosPicker and PHPicker
**Meaning:** The system photo choosers on iOS: PHPickerViewController for UIKit and PhotosPicker for SwiftUI. They run outside the app, which receives only the selected items, so no photo library permission is needed.
**Usage:** "Replace the custom gallery with PhotosPicker and drop the library permission."
**Related:** Android photo picker, PhotoKit, UIImagePickerController, least privilege (app permissions)
**Plain:** Apple's own photo chooser, so an app only gets the pictures you tap.
**Simple:** A waiter brings the menu and you order two dishes. You never walk into their kitchen, nor they into yours.

### UNUserNotificationCenter
**Meaning:** The iOS class that manages notifications: asking permission, scheduling local ones, reading settings and, through its delegate, handling taps and foreground delivery.
**Usage:** "Set the UNUserNotificationCenter delegate at launch or we miss the tap."
**Related:** push notification, AppDelegate, local notification, APNs
**Plain:** The iPhone's central desk for an app's alerts: permission, timing and what happens when you tap one.
**Simple:** A secretary who asks if you want reminders, books them and tells the app which one you opened.

### StandBy and Lock Screen widgets
**Meaning:** iOS places for glanceable widgets beyond the Home Screen. Lock Screen accessory widgets are small and often tinted, while StandBy shows large widgets when a charging iPhone rests on its side. Both come from WidgetKit.
**Usage:** "Add accessory families so our widget shows on the Lock Screen."
**Related:** WidgetKit, Live Activities, widget timeline, Dynamic Island
**Plain:** Little info panels you can read on a locked or charging iPhone without opening the app.
**Simple:** A clock on the wall you check in passing, rather than taking out your calendar.

### SwiftUI on macOS (AppKit interop)
**Meaning:** Using SwiftUI to share views between iOS and Mac apps, adapting to windows, menus and pointer input. Where SwiftUI falls short, NSViewRepresentable or NSHostingView connect it with AppKit.
**Usage:** "The text editor needs AppKit, wrap it in NSViewRepresentable for the Mac target."
**Related:** AppKit, UIHostingController, SwiftUI App protocol (@main, WindowGroup), Mac Catalyst
**Plain:** Reusing iPhone app screens on a Mac, and borrowing older Mac parts where needed.
**Simple:** Taking your home furniture to an office: most fits, but you buy one proper office desk.

### Apple Intelligence (Writing Tools, Image Playground)
**Meaning:** Apple's system AI features, available on supported devices. Standard text views get Writing Tools for proofreading and rewriting, apps can present Image Playground to generate images and App Intents expose actions to the system.
**Usage:** "Check availability before showing the Image Playground button, many users' devices don't support it."
**Related:** App Intents, Siri, on-device model, UIKit
**Plain:** Apple's built-in smart helpers for writing and pictures, which apps can plug into on newer devices.
**Simple:** A shared office assistant every department can call on, as long as the building has one.
