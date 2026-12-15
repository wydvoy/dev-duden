# iOS Core

### Xcode
**Meaning:** Apple's integrated development environment for building iOS, macOS, watchOS, and tvOS apps. Xcode manages projects, simulators, signing, and App Store submissions.
**Usage:** "Archive the build in Xcode and validate it before uploading."
**Related:** Project, Workspace, Simulator, Codesigning

### Xcode Project (.xcodeproj)
**Meaning:** The project file describing targets, sources, settings, and build phases. The .pbxproj inside it is a text plist edited by hand at your own risk.
**Usage:** "The new files are in the folder but not yet in the Xcode project."
**Related:** Target, Workspace, Build Settings, Scheme

### Workspace (.xcworkspace, CocoaPods / SPM)
**Meaning:** A container grouping multiple projects and dependencies, notably CocoaPods workspaces. Modern projects increasingly use Swift Package Manager embedded in the project.
**Usage:** "Open the .xcworkspace, not the project, or Pods won't link."
**Related:** CocoaPods, Swift Package Manager, Project, Dependencies

### Target
**Meaning:** A single build product definition (app, extension, framework, or tests) with its own settings and sources. One project holds many targets.
**Usage:** "Add the file to both the app target and the test target."
**Related:** Scheme, Build Settings, Entitlements, Bundle

### Scheme
**Meaning:** A named run/test/archive configuration selecting target, arguments, and environment. Schemes define what builds and runs for a given workflow.
**Usage:** "Use the Staging scheme with its environment variables for QA builds."
**Related:** Target, Configuration, xcconfig, Arguments

### Bundle (App Bundle)
**Meaning:** A structured directory containing the executable, resources, Info.plist, and metadata. iOS treats the bundle as a single signable unit.
**Usage:** "The image is in the bundle but missing from Copy Bundle Resources."
**Related:** Bundle ID, Info.plist, Resources, Code Signing

### Bundle ID
**Meaning:** The unique reverse-DNS identifier for an app, such as com.example.app. Bundle IDs tie provisioning, App Store Connect records, and entitlements together.
**Usage:** "Register the new Bundle ID before Xcode can sign the build."
**Related:** App ID, Provisioning Profile, Entitlements, Team ID

### Info.plist
**Meaning:** The property list declaring app metadata, permissions usage descriptions, background modes, and versioning. Many App Store policies key off Info.plist entries.
**Usage:** "Add the camera usage description to Info.plist or review rejects it."
**Related:** Privacy Manifest, Entitlements, Usage Description, Capabilities

### Swift
**Meaning:** Apple's primary programming language for iOS, with strong typing, optionals, protocols, and value types. Swift has largely replaced Objective-C for new code.
**Usage:** "Write the new screen in SwiftUI and bridge the legacy module."
**Related:** Objective-C, SwiftUI, Protocol, Optional

### Objective-C (Obj-C)
**Meaning:** Apple's older C-based object-oriented language underlying Cocoa frameworks. Much of UIKit and legacy code remains Objective-C.
**Usage:** "The legacy analytics code is Objective-C; leave it bridged, don't rewrite."
**Related:** Swift, Runtime, Bridging Header, NSObject

### Bridging Header
**Meaning:** The header exposing Objective-C and C code to Swift within the same module. Bridging headers import legacy APIs into Swift.
**Usage:** "Declare the C function in the bridging header so Swift can call it."
**Related:** Objective-C, Swift, Mixed-Language Target, Module Map

### SwiftUI
**Meaning:** Apple's declarative UI framework building interfaces from views describing state. SwiftUI uses observation and composition instead of imperative view-controller wiring.
**Usage:** "Rebuild the settings list in SwiftUI with a simple state struct."
**Related:** UIKit, View, State, Observable

### UIKit
**Meaning:** Apple's imperative UI framework for iOS touch interfaces, built on UIViewController. UIKit still underpins most production apps and SwiftUI interop.
**Usage:** "Host the SwiftUI view inside a UIKit controller for the navigation bar."
**Related:** SwiftUI, UIViewController, Storyboard, Hosting Controller

### UIViewController (View Controller)
**Meaning:** The UIKit object managing a screen's view hierarchy and lifecycle. View controllers coordinate child controllers, presentation, and state restoration.
**Usage:** "Move the loading logic out of the view controller into the view model."
**Related:** UIKit, Lifecycle, Child View Controller, Navigation Controller

### App Lifecycle (UIApplicationDelegate / SceneDelegate)
**Meaning:** The sequence of states (not running, inactive, active, background, suspended) the system drives. SceneDelegate manages per-window scene lifecycles since iOS 13.
**Usage:** "Save state in scenePhase background; the delegate callback is legacy now."
**Related:** Scene, Foreground, Background Execution, State Restoration

### Scene (UIScene)
**Meaning:** An instance of a user interface on screen, allowing multiple windows on iPad. Each scene has its own lifecycle and state restoration.
**Usage:** "Restore each scene's state separately so iPad windows don't clobber each other."
**Related:** App Lifecycle, SceneDelegate, State Restoration, Multi-Window

### UIApplication
**Meaning:** The central app object coordinating events, lifecycle, and shared services. UIApplication owns the main run loop and background task assertions.
**Usage:** "Begin a background task on UIApplication before the upload finishes."
**Related:** App Lifecycle, Delegate, Background Modes, RunLoop

### RunLoop
**Meaning:** The event loop per thread processing timers, sources, and observer callbacks. The main run loop drives UI events and rendering.
**Usage:** "A retain cycle in the timer keeps the run loop firing after dismissal."
**Related:** Main Thread, Timer, GCD, CFRunLoop

### GCD (Grand Central Dispatch)
**Meaning:** Apple's low-level concurrency API scheduling blocks on dispatch queues. Serial and concurrent queues replace manual threading.
**Usage:** "Hop to the main queue with GCD after the image finishes decoding."
**Related:** DispatchQueue, OperationQueue, Concurrency, Actor

### Swift Concurrency (async/await, Actors)
**Meaning:** Swift's structured concurrency model with async functions, Tasks, and actors. Actors isolate mutable state, replacing locks and serial queues.
**Usage:** "Rewrite the callback chain as async/await with a Task per screen."
**Related:** Actor, Task, MainActor, Sendable

### MainActor
**Meaning:** A global actor confining work to the main thread for UI updates. @MainActor types and functions guarantee main-thread execution.
**Usage:** "Mark the view model @MainActor so published state updates on the UI thread."
**Related:** Swift Concurrency, Actor, UI Thread, @Published

### ARC (Automatic Reference Counting)
**Meaning:** Swift and Objective-C memory management counting strong references and releasing at zero. ARC inserts retain/release automatically; cycles leak memory.
**Usage:** "The closure captures self strongly, so ARC never releases the controller."
**Related:** Retain Cycle, Weak Reference, Deinit, Ownership

### Retain Cycle
**Meaning:** A loop of strong references preventing ARC from freeing objects. Common cycles involve delegates, closures, and child controllers.
**Usage:** "Break the retain cycle with a weak delegate and [weak self]."
**Related:** ARC, Weak Reference, Closure Capture, Memory Leak

### Weak Reference
**Meaning:** A reference not incrementing the retain count, becoming nil when the target dies. Weak references break cycles and model transient ownership.
**Usage:** "Declare the delegate weak so the presenter doesn't own the screen."
**Related:** ARC, Retain Cycle, Unowned Reference, Optional Binding

### Optional
**Meaning:** Swift's type-level encoding of absence, forcing explicit unwrapping or chaining. Optionals replace nil-pointer ambiguity.
**Usage:** "Chain the optionals instead of force-unwrapping the user object."
**Related:** Nil-Coalescing, Optional Chaining, Force Unwrap, Implicitly Unwrapped Optional

### Protocol
**Meaning:** A Swift contract defining required methods, properties, and associated types. Protocols enable polymorphism, test doubles, and dependency inversion.
**Usage:** "Depend on the Analytics protocol so tests can use a fake."
**Related:** Protocol-Oriented Programming, Existential, Dependency Injection, Mock

### Extension
**Meaning:** Swift's mechanism adding methods and conformances to existing types without subclassing. Extensions organize code and add protocol conformance.
**Usage:** "Put the Codable conformance in an extension at the bottom of the file."
**Related:** Protocol, Retroactive Conformity, Convenience, Type Extension

### Codable (Encodable / Decodable)
**Meaning:** Swift protocols for converting types to and from external representations such as JSON. Codable synthesis handles most model mapping automatically.
**Usage:** "Make the API model Codable and let JSONDecoder do the mapping."
**Related:** JSONDecoder, Marshal, DTO, Serialization

### Sandbox (iOS App Sandbox)
**Meaning:** iOS isolation limiting each app to its container directory and entitled APIs. The sandbox plus code signing forms the core iOS security model.
**Usage:** "The sandbox blocks writing outside the container, even with a path guess."
**Related:** Container, Entitlements, Seatbelt, Code Signing

### App Container
**Meaning:** The per-app directory holding documents, caches, and preferences, randomized in path. Containers are wiped on uninstall and backed up selectively.
**Usage:** "Find the simulator container path in the DerivedData logs."
**Related:** Sandbox, Documents Directory, Temporary Directory, FileManager

### FileManager
**Meaning:** Foundation API for file operations in the app container and shared locations. FileManager resolves standard directories and handles coordination.
**Usage:** "Resolve the documents directory through FileManager, never hard-code it."
**Related:** App Container, Ubiquity, Coordinated Reading, URL

### Entitlements
**Meaning:** Key-value permissions embedded in the signed binary granting special capabilities, such as push notifications or keychain access groups. The system enforces entitlements at launch.
**Usage:** "Add the push entitlement before the registration call can succeed."
**Related:** Capabilities, Provisioning Profile, Code Signing, Sandbox

### Provisioning Profile
**Meaning:** A signed document binding a Bundle ID, team, devices or store channel, and entitled capabilities. Profiles expire and gate development, ad-hoc, and enterprise distribution.
**Usage:** "The expired provisioning profile stopped the internal TestFlight build."
**Related:** Code Signing, Certificate, App ID, Distribution

### Code Signing
**Meaning:** Cryptographically signing an app binary with a certificate chained to Apple's root. iOS refuses to run unsigned or incorrectly signed code.
**Usage:** "Automatic signing fixed the team mismatch in the profile."
**Related:** Provisioning Profile, Certificate, Entitlements, Signing Identity

### Signing Identity / Certificate (Developer Certificate)
**Meaning:** The private key and certificate pair proving a developer or team identity. Apple issues development, distribution, and installer certificates through the portal.
**Usage:** "Renew the distribution certificate before it expires mid-release."
**Related:** Code Signing, Provisioning, Team ID, Keychain (macOS)

### Team ID
**Meaning:** The ten-character identifier for a developer account or organization. Team ID prefixes App IDs and keychain access groups.
**Usage:** "The keychain access group must start with our Team ID."
**Related:** Bundle ID, App ID Prefix, Provisioning, Keychain

### App ID (Explicit / Wildcard)
**Meaning:** The registered identifier tying a Bundle ID pattern to capabilities in the developer portal. Wildcard IDs suit development; explicit IDs are required for most features.
**Usage:** "Wildcard IDs can't use push, so register an explicit App ID."
**Related:** Bundle ID, Entitlements, Capabilities, Provisioning Profile

### TestFlight
**Meaning:** Apple's beta distribution platform delivering builds to internal and external testers through the TestFlight app. External testing requires App Review-style Beta App Review.
**Usage:** "Ship the release candidate to TestFlight external testers tonight."
**Related:** App Store Connect, Beta App Review, Build, Feedback

### App Store Connect
**Meaning:** Apple's web portal for managing apps, builds, pricing, metadata, analytics, and submissions. TestFlight and review live inside App Store Connect.
**Usage:** "Upload the build from Xcode and pick it in App Store Connect."
**Related:** TestFlight, App Review, Metadata, IPA

### IPA (iOS App Store Package)
**Meaning:** The archive format for an installed iOS app bundle, essentially a zipped Payload directory. IPAs are decrypted only from jailbroken devices, not from the store.
**Usage:** "The IPA from the device is encrypted; you can't just unzip the binary."
**Related:** App Bundle, Archive, FairPlay, Decryption

### Archive (Xcode Archive)
**Meaning:** The packaged build product Xcode produces for distribution, containing the app and dSYMs. Archives feed Organizer validation and upload.
**Usage:** "Archive for 'Any iOS Device' so the simulator slice isn't included."
**Related:** IPA, dSYM, Organizer, Upload

### dSYM (Debug Symbols)
**Meaning:** The separate symbol file mapping addresses back to source lines for crash reports. dSYMs are uploaded to symbol servers and kept per build.
**Usage:** "Upload the dSYM with the build or crash stacks stay unreadable."
**Related:** Symbolication, Crash Report, Archive, Breakpad

### Simulator
**Meaning:** A Mac-hosted simulated iOS device running an x86/ARM build of the app. The Simulator differs from real devices in hardware APIs, performance, and sandboxing.
**Usage:** "The Simulator can't reproduce the camera bug: test on hardware."
**Related:** Device, DerivedData, Simulator Runtime, Architecture Slice

### Device (Physical Device)
**Meaning:** Real iPhone or iPad hardware running the native ARM build. Many bugs (thermals, camera, push) only reproduce on devices.
**Usage:** "Profile performance on a physical device; the Simulator lies."
**Related:** Simulator, Instruments, Provisioning, UDID

### UDID (Unique Device Identifier)
**Meaning:** The per-device hardware identifier used to register development devices in provisioning profiles. UDIDs gate development distribution to known hardware.
**Usage:** "Register the QA phones' UDIDs so the dev profile includes them."
**Related:** Provisioning Profile, Device Registration, Development Devices

### Instruments
**Meaning:** Apple's performance profiling suite: Time Profiler, Allocations, Leaks, Energy Log. Instruments traces run on devices from Xcode.
**Usage:** "Find the retain cycle with the Leaks instrument on a real device."
**Related:** Time Profiler, Allocations, Signposts, os_signpost

### Signposts (os_signpost)
**Meaning:** Custom markers emitted into the Instruments timeline for measuring subsystems. Signposts reveal where time goes inside complex operations.
**Usage:** "Add signposts around decoding and rendering to split the frame budget."
**Related:** Instruments, os_log, Performance, Points of Interest

### OSLog (os_log, Logger)
**Meaning:** Apple's unified logging system with categories, privacy levels, and Console.app filtering. Logger replaces NSLog in modern code.
**Usage:** "Log at .error with private interpolation so tokens never leak."
**Related:** Console, Privacy Redaction, Signposts, NSLog

### Storyboard
**Meaning:** A visual XML document laying out view controllers and segues graphically. Storyboards suit UIKit flows and are increasingly replaced by programmatic UI.
**Usage:** "The segue identifier in the storyboard must match the performSegue call."
**Related:** Segue, Nib/XIB, UIKit, Auto Layout

### Segue
**Meaning:** A storyboard-defined transition between view controllers. Segues pass data in prepare(for:) before the destination loads.
**Usage:** "Pass the model in prepare(for:) during the segue, not after."
**Related:** Storyboard, Navigation Controller, Presentation, Unwind Segue

### Auto Layout
**Meaning:** UIKit's constraint-based layout system positioning views by relations. Auto Layout powers adaptive interfaces across sizes and orientations.
**Usage:** "The missing trailing constraint is why the button overlaps on SE."
**Related:** Constraints, Safe Area, Size Classes, Stack View

### Safe Area
**Meaning:** The inset region avoiding notches, home indicators, and bars. Views lay out within safe area unless edges are intentionally extended.
**Usage:** "Pin content to the safe area so the notch doesn't clip the header."
**Related:** Auto Layout, AdditionalSafeAreaInsets, Window Insets, Notch

### Size Classes
**Meaning:** Compact/regular classifications for width and height used to adapt layouts. Size classes drive iPhone-versus-iPad and split-view adaptations.
**Usage:** "Use the regular width size class to show the two-pane layout."
**Related:** Auto Layout, Traits, Adaptive Layout, Split View

### Trait Collection
**Meaning:** The set of environmental traits (size class, appearance, display scale) available to a view. Traits update when the environment changes.
**Usage:** "Respond to traitCollectionDidChange when dark mode toggles."
**Related:** Size Classes, Dark Mode, Interface Style, Dynamic Type

### Dynamic Type
**Meaning:** Apple's system for scaling text with the user's preferred font size. Labels opting into Dynamic Type grow with accessibility settings.
**Usage:** "Support Dynamic Type up to AX5 or accessibility review fails us."
**Related:** Font Scaling, Accessibility, Content Size Category, ScaledMetrics

### Navigation Controller
**Meaning:** A container managing a stack of pushed view controllers with a navigation bar. It handles back navigation and large-title behavior.
**Usage:** "Push the detail controller onto the navigation stack, don't present it modally."
**Related:** View Controller, Presentation, Back Stack, Coordinator

### Tab Bar Controller
**Meaning:** A container switching between top-level sections via a bottom tab bar. Tab bar apps keep controllers alive once created.
**Usage:** "Keep the tab controllers alive so badges and state persist."
**Related:** Navigation Controller, Root Controller, Badging, Scene

### Coordinator Pattern
**Meaning:** An architecture pattern extracting navigation and flow orchestration from view controllers into coordinator objects. Coordinators own child flows and dismissal.
**Usage:** "The onboarding coordinator presents and dismisses the whole flow."
**Related:** MVVM, Navigation, Flow Controller, Dependency Injection

### MVVM (Model-View-ViewModel)
**Meaning:** The dominant iOS architecture separating models, views/view controllers, and view-model state logic. SwiftUI apps fold view and controller into views.
**Usage:** "Bind the view model outputs to the view and keep the controller thin."
**Related:** Coordinator, Combine, Observable, Binding

### Combine
**Meaning:** Apple's reactive framework publishing values over time with cancellables and operators. Combine underpins @Published and many reactive pipelines.
**Usage:** "Debounce the search publisher before hitting the network."
**Related:** ReactiveCocoa, RxSwift, Publisher, Sink, @Published

### Publisher / Subscriber Pipeline
**Meaning:** Combine's producer-consumer model where publishers emit values subscribers process. Pipelines chain transforms, error handling, and scheduling.
**Usage:** "Receive on the main scheduler at the end of the pipeline."
**Related:** Combine, Operator, Scheduler, Cancellation

### App Extension
**Meaning:** A separate executable bundled in the app providing system-visible features: widgets, share sheets, keyboards, notifications, VPN. Extensions run with restricted memory and process lifecycle.
**Usage:** "The widget extension can't import the whole app target: share the model module."
**Related:** WidgetKit, Share Extension, Notification Service Extension, NSExtension

### Widget (WidgetKit)
**Meaning:** A home-screen or lock-screen glanceable UI provided by a widget extension. Widgets render timelines and update on budgets, not continuously.
**Usage:** "Refresh the widget timeline hourly; the system throttles aggressive updates."
**Related:** App Extension, Timeline, Reload, Mini Widget

### Today Extension / Notification Center Widget
**Meaning:** The legacy widget shown in Notification Center, superseded by WidgetKit. Today extensions appear in the old widgets list.
**Usage:** "Migrate the Today widget to WidgetKit; it's deprecated for new apps."
**Related:** WidgetKit, App Extension, Deprecated API

### Share Extension
**Meaning:** An app extension appearing in the iOS share sheet to receive shared content. Share extensions process incoming items inside their own container.
**Usage:** "Copy shared images into the shared app-group container for the main app."
**Related:** App Extension, App Groups, NSExtensionItem, Activation Rule

### App Groups
**Meaning:** Shared containers letting an app and its extensions share files and keychain items. App Groups require the entitlement on every member.
**Usage:** "Write tokens to the app-group container so the widget can read them."
**Related:** Entitlements, Shared Container, Keychain Access Group, Suite Defaults

### Notification Service Extension (NSE)
**Meaning:** An extension intercepting remote notifications before display to modify content or download attachments. NSEs run under tight time and memory limits.
**Usage:** "Download the image attachment inside the notification service extension."
**Related:** APNs, Push Notification, Mutable Content, App Extension

### Background Modes
**Meaning:** Info.plist declarations allowing specific background execution: fetch, remote notification, audio, location, Bluetooth. iOS sharply limits each mode.
**Usage:** "Declare remote-notification background mode or silent pushes never wake us."
**Related:** Background Fetch, BGTaskScheduler, Silent Push, Wakeup

### BGTaskScheduler (BackgroundTasks)
**Meaning:** The framework scheduling background app refresh and processing tasks with earliest-begin dates. It replaced unreliable background fetch timers.
**Usage:** "Submit a BGProcessingTask for the nightly sync instead of fetch."
**Related:** Background Modes, Background Fetch, Task Request, Expiration Handler

### Push Notification (APNs)
**Meaning:** Messages delivered through Apple Push Notification service to registered devices. APNs requires certificates/tokens, entitlements, and user authorization.
**Usage:** "Register for APNs after authorization; the token changes per environment."
**Related:** APNs Token, Entitlements, Notification Service Extension, Silent Push

### Silent Push (Background Remote Notification)
**Meaning:** A push with content-available flag waking the app briefly to fetch data without alerting the user. iOS throttles silent pushes aggressively.
**Usage:** "Silent pushes are best-effort: never rely on them for critical sync."
**Related:** APNs, Background Modes, BGTaskScheduler, Throttling

### Deep Link / Universal Link
**Meaning:** HTTPS links associated with an app via AASA (apple-app-site-association) files that open app content directly. Universal Links replace custom schemes for web traffic.
**Usage:** "Host the AASA file so our product links open in-app, not Safari."
**Related:** Entitlement, Associated Domains, Custom URL Scheme, Continuation

### Associated Domains (applinks)
**Meaning:** The entitlement listing domains whose links the app claims, verified by the AASA file. Mismatched domains silently fall back to the browser.
**Usage:** "Add the applinks domain entitlement or universal links won't trigger."
**Related:** Universal Link, AASA, Entitlements, Verification

### Custom URL Scheme
**Meaning:** A non-HTTP scheme, like myapp://, that opens an app from other apps and Safari. Custom schemes are claimable by any app and less secure than universal links.
**Usage:** "Support the custom scheme for OAuth callbacks from the provider app."
**Related:** Universal Link, URL Types, Info.plist, OpenURL

### URL Types
**Meaning:** The Info.plist declaration registering custom schemes and roles an app handles. URL Types define which schemes the app claims.
**Usage:** "Declare the OAuth callback scheme under URL Types in Info.plist."
**Related:** Custom URL Scheme, Info.plist, LSApplicationQueriesSchemes

### LSApplicationQueriesSchemes
**Meaning:** The Info.plist whitelist of schemes an app may query with canOpenURL. iOS returns false for unlisted schemes to protect privacy.
**Usage:** "Whitelist the maps scheme or canOpenURL lies and says unavailable."
**Related:** canOpenURL, Info.plist, Privacy, Scheme Probing

### UserDefaults
**Meaning:** Apple's key-value plist store for small preferences, per container or app-group suite. UserDefaults is unencrypted and unsuitable for secrets.
**Usage:** "Store the onboarding flag in UserDefaults; tokens go to the Keychain."
**Related:** Keychain, App Groups Suite, Preferences, plist

### Core Data
**Meaning:** Apple's persistence framework modeling object graphs over SQLite or binary stores. NSPersistentContainer manages the stack.
**Usage:** "Migrate the Core Data model version before opening the store."
**Related:** SQLite, SwiftData, Migration, Managed Object Context

### SwiftData
**Meaning:** Apple's newer declarative persistence framework integrated with SwiftUI. SwiftData models are plain Swift classes with @Model.
**Usage:** "Replace hand-written Core Data boilerplate with SwiftData models."
**Related:** Core Data, ModelContainer, @Query, @Model

### Codable Storage / File Storage
**Meaning:** Persisting small Codable models as JSON/plist files in the container. Simple file storage suits caches and drafts without a database.
**Usage:** "Cache the draft Codable struct as JSON in the documents directory."
**Related:** Codable, FileManager, Container, Atomic Write

### Keychain Services (iOS)
**Meaning:** Apple's secure credential store for passwords, keys, and tokens, protected by device encryption. See ios-security for access control details.
**Usage:** "Store the refresh token in the Keychain with first-unlock accessibility."
**Related:** Keychain, Access Control, SecItem, Entitlements

### Secure Enclave
**Meaning:** A dedicated coprocessor isolated from the main CPU storing keys and performing biometric matching. The Secure Enclave never exposes raw keys to iOS.
**Usage:** "Generate the signing key inside the Secure Enclave so apps can't extract it."
**Related:** TEE, Biometrics, Key Generation, DeviceUnlocked

### Biometrics (Face ID / Touch ID)
**Meaning:** Apple's biometric authentication using Face ID or Touch ID hardware verification in the Secure Enclave. Apps gate secrets behind LAContext evaluation.
**Usage:** "Require Face ID before releasing the Keychain item to the UI."
**Related:** LocalAuthentication, LAContext, Secure Enclave, Device Owner Authentication

### LocalAuthentication (LAContext)
**Meaning:** The framework evaluating device-owner authentication (biometrics or passcode) for an app. LAContext policies bind secrets to user presence.
**Usage:** "Evaluate the biometrics policy with fallback to passcode for unlock."
**Related:** Biometrics, LAContext, Device Owner Auth, Error Codes

### entitlements.plist / Capabilities
**Meaning:** The file listing an app's entitlements and capabilities toggled in Xcode's Signing & Capabilities editor. Xcode regenerates entitlements from capabilities.
**Usage:** "Enable Push Notifications capability and Xcode updates the entitlements."
**Related:** Entitlements, Provisioning Profile, Signing & Capabilities

### Privacy Manifest (Required Reason APIs)
**Meaning:** A manifest declaring why an app uses certain APIs (such as UserDefaults timestamps) and which tracking domains it contacts. Apple requires privacy manifests since 2024.
**Usage:** "Add the required-reason API declaration to the privacy manifest."
**Related:** Info.plist, Privacy Nutrition Label, Tracking Domains, Reason Codes

### Privacy Nutrition Label
**Meaning:** The App Store Connect data-collection summary shown on the product page. Labels must match the app's actual data practices.
**Usage:** "Declare every SDK-collected identifier in the privacy nutrition label."
**Related:** Privacy Manifest, App Tracking Transparency, Data Collection, App Store Connect

### App Tracking Transparency (ATT)
**Meaning:** Apple's prompt asking users before tracking across other companies' apps and websites. ATT replaced silent IDFA access.
**Usage:** "Request ATT authorization before initializing the ads SDK."
**Related:** IDFA, Tracking Authorization, Privacy, Consent Prompt

### IDFA (Identifier for Advertisers)
**Meaning:** Apple's advertising identifier, zeroed unless the user grants tracking permission. IDFA access is gated by ATT.
**Usage:** "Without ATT consent the IDFA is all zeros: design attribution accordingly."
**Related:** ATT, Advertising Identifier, SKAdNetwork, Attribution

### SKAdNetwork
**Meaning:** Apple's privacy-preserving ad attribution framework reporting campaign conversions without device identifiers. SKAdNetwork handles post-install attribution.
**Usage:** "Configure SKAdNetwork conversion values for install attribution."
**Related:** IDFA, Attribution, AdCampain, Privacy

### Simulator Runtime
**Meaning:** The downloaded iOS version image the Simulator boots. Multiple runtimes can be installed per Xcode version.
**Usage:** "Download the iOS 17 simulator runtime before testing on 17."
**Related:** Simulator, Xcode Components, Downloads

### DerivedData
**Meaning:** Xcode's build-products and intermediates folder for a project. DerivedData caches build artifacts and can balloon to gigabytes.
**Usage:** "Delete DerivedData when objects go stale and builds get weird."
**Related:** Build Products, Index Store, Xcode, Clean Build Folder

### XCFramework
**Meaning:** A distributable binary framework packaging slices for multiple platforms and architectures. XCFrameworks replaced fat frameworks for Apple distribution.
**Usage:** "Vendor the SDK as an XCFramework so it works for device and simulator."
**Related:** Framework, Fat Binary, Slice, Swift Package

### Swift Package Manager (SPM)
**Meaning:** Apple's build tool and dependency manager integrated with Xcode and the command line. SPM packages define targets and dependencies in Package.swift.
**Usage:** "Add the dependency as a Swift package instead of a CocoaPod."
**Related:** Package.swift, CocoaPods, Carthage, Target

### CocoaPods
**Meaning:** The Ruby-based third-party dependency manager generating workspaces and Podfiles. CocoaPods predates SPM and still hosts many legacy libraries.
**Usage:** "Run pod install after editing the Podfile to update the workspace."
**Related:** Podfile, Workspace, SPM, Dependency Management

### Carthage
**Meaning:** A decentralized dependency framework building binary frameworks from GitHub repos. Carthage predates SPM and is now rarely chosen for new projects.
**Usage:** "Carthage still builds that legacy SDK that hasn't migrated to SPM."
**Related:** SPM, CocoaPods, Binary Framework, Cartfile

### Fastlane (xcodebuild / gym / match)
**Meaning:** The Ruby automation toolkit for building, signing, and delivering iOS apps. Match syncs signing assets in a git repo; gym builds archives.
**Usage:** "Run fastlane beta to bump, archive, sign, and upload to TestFlight."
**Related:** CI, Code Signing, Match, Deliver, Gym

### xcodebuild
**Meaning:** The command-line driver for building schemes without the Xcode GUI. CI systems invoke xcodebuild for archives and tests.
**Usage:** "xcodebuild archive in CI with explicit destination and configuration."
**Related:** Fastlane, CI, Scheme, Archive

### Test (XCTest / Unit & UI Tests)
**Meaning:** Apple's test frameworks: XCTest for unit and UI tests, with performance measures. UI tests drive the app through accessibility elements.
**Usage:** "Cover the view model with unit tests; keep UI tests to critical flows."
**Related:** XCTestCase, UI Test, Test Plan, Snapshot Test

### Snapshot Testing
**Meaning:** Tests comparing rendered views against stored reference images. Snapshot tests catch visual regressions across sizes and modes.
**Usage:** "Update the snapshot baselines after the dark-mode padding change."
**Related:** Preview, Trait Collection, Visual Regression, Reference Image

### Previews (SwiftUI Previews)
**Meaning:** Canvas renderings of SwiftUI views inside Xcode without running the app. Previews support multiple traits and devices side by side.
**Usage:** "Add previews for light, dark, and AX5 sizes to the component."
**Related:** SwiftUI, Canvas, Trait Collection, Dynamic Type

### Instruments Signpost / MetricKit
**Meaning:** MetricKit delivers aggregated performance and crash diagnostics from devices to the developer. MetricKit complements on-device Instruments traces.
**Usage:** "Enable MetricKit payloads to catch hang diagnostics in the field."
**Related:** Instruments, MXHangDiagnostic, Diagnostics, Field Data

### Crash Reporting (MetricKit / Symbolication)
**Meaning:** Turning memory addresses in crash logs into source lines using dSYMs. Symbolication makes production crashes actionable.
**Usage:** "Symbolicate the report with the matching dSYM before triaging."
**Related:** dSYM, MetricKit, Breakpad, Stack Trace

### Memory Graph / Leaks
**Meaning:** Xcode debugging views visualizing object graphs and leaked allocations. Memory graphs expose retain cycles directly.
**Usage:** "Open the memory graph after dismissing the screen to see what's retained."
**Related:** ARC, Retain Cycle, Leaks Instrument, Debugger

