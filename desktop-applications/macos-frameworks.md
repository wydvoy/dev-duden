# macOS Frameworks

### Cocoa
**Meaning:** Apple's umbrella term for the Objective-C/Swift application frameworks on macOS, chiefly AppKit and Foundation.
**Usage:** "Most menus and windows are pure Cocoa even in our SwiftUI app."
**Related:** AppKit, Foundation, SwiftUI

### AppKit
**Meaning:** Apple's native macOS UI framework providing windows, views, events, and application lifecycle objects.
**Usage:** "AppKit's responder chain decides which view gets the keystroke."
**Related:** Cocoa, NSWindow, NSView, responder chain

### Foundation
**Meaning:** Apple's base framework of core types (strings, collections, dates, URLs, notifications) below AppKit and SwiftUI.
**Usage:** "Foundation's URL and Data types do the heavy lifting under the UI."
**Related:** Cocoa, AppKit, SwiftUI

### SwiftUI
**Meaning:** Apple's declarative UI framework expressing interface hierarchies and state-driven updates in Swift.
**Usage:** "The settings scene is SwiftUI; the document editor stays AppKit."
**Related:** AppKit, declarative UI, scenes

### NSWindow
**Meaning:** AppKit's class representing a macOS window, managing its frame, style mask, and lifecycle.
**Usage:** "NSWindow gives us traffic-light buttons and full-screen behavior for free."
**Related:** AppKit, NSView, style mask

### NSView
**Meaning:** AppKit's base class for on-screen visual elements, handling drawing, layout, and hit-testing.
**Usage:** "Override drawRect in the custom NSView for the timeline canvas."
**Related:** NSWindow, responder chain, CALayer

### responder chain
**Meaning:** AppKit's delegation path passing an event up from a view through superviews to window and app.
**Usage:** "If nobody in the responder chain handles it, the menu gets it."
**Related:** NSView, keyDown, first responder

### first responder
**Meaning:** The object in the responder chain currently designated to receive key and action events.
**Usage:** "Make the search field first responder so typing goes straight there."
**Related:** responder chain, NSWindow, key event

### application bundle (.app bundle)
**Meaning:** A directory structured as a single app, containing Info.plist, executable, resources, and frameworks.
**Usage:** "The .app bundle is really a folder; Finder just hides the suffix."
**Related:** Info.plist, Contents folder, bundle identifier

### bundle identifier (bundle ID)
**Meaning:** A reverse-DNS unique string identifying an app bundle and its data container.
**Usage:** "Changing the bundle ID orphans every user's saved preferences."
**Related:** Info.plist, app bundle, Team ID

### Info.plist
**Meaning:** The XML or binary property list in a bundle declaring identity, version, capabilities, and usage descriptions.
**Usage:** "The camera usage string in Info.plist is what users read at the prompt."
**Related:** bundle identifier, entitlements, plist

### Contents folder
**Meaning:** The MacOS, Resources, and Frameworks subfolder inside an app bundle.
**Usage:** "Helper executables live under Contents/MacOS."
**Related:** app bundle, Resources folder, Frameworks folder

### nested code signing
**Meaning:** Signing every framework, helper, and binary inside the bundle, then sealing the outer bundle.
**Usage:** "An unsigned nested helper fails notarization even if the main app is signed."
**Related:** codesign, hardened runtime, seal

### hardened runtime
**Meaning:** A code-signing mode enabling library-validation and runtime restrictions expected by notarization.
**Usage:** "Enable the hardened runtime or notarization rejects the build."
**Related:** codesign, entitlements, library validation

### library validation
**Meaning:** A hardened-runtime rule requiring loaded libraries to be signed by the app's team or Apple.
**Usage:** "Library validation blocked the third-party plugin with a foreign signature."
**Related:** hardened runtime, dynamic loading, codesign

### entitlements
**Meaning:** A plist of permissions (sandbox, network, camera, file access) embedded in the signed binary governing runtime access.
**Usage:** "Add the network.client entitlement or the sandbox drops every connection."
**Related:** sandbox, hardened runtime, TCC

### sandbox (macOS App Sandbox)
**Meaning:** The mandatory-for-Mac-App-Store isolation restricting an app to its container and declared entitlements.
**Usage:** "In the sandbox the app can only reach files the user explicitly picks."
**Related:** entitlements, container, security-scoped bookmark

### app container
**Meaning:** The per-app sandboxed directory holding data, preferences, and caches for a sandboxed macOS app.
**Usage:** "Logs live in the app container's Logs folder."
**Related:** sandbox, Application Support, preferences domain

### security-scoped bookmark
**Meaning:** A persisted, signed reference granting a sandboxed app continued access to a user-selected file.
**Usage:** "Resolve the security-scoped bookmark on launch to reopen the user's folder."
**Related:** sandbox, file picker, entitlement

### TCC (Transparency, Consent, and Control)
**Meaning:** macOS's permission system gating sensitive resources such as camera, microphone, contacts, and Documents access.
**Usage:** "TCC silently denies Documents access until the user grants it."
**Related:** entitlements, usage descriptions, privacy prompt

### usage description strings
**Meaning:** Human-readable Info.plist explanations shown in TCC prompts for protected resources.
**Usage:** "Vague usage descriptions get rejected in App Review."
**Related:** TCC, Info.plist, privacy

### notarization
**Meaning:** Apple's automated malware scan and ticket issuance for Developer ID-signed apps distributed outside the Mac App Store.
**Usage:** "Staple the notarization ticket so Gatekeeper trusts the app offline."
**Related:** Gatekeeper, Developer ID, stapler

### Gatekeeper
**Meaning:** macOS's enforcement checking signatures and notarization before launching downloaded apps.
**Usage:** "Gatekeeper blocks the DMG if the ticket was never stapled."
**Related:** notarization, quarantine, codesign

### quarantine attribute (com.apple.quarantine)
**Meaning:** An extended attribute marking files downloaded from the internet, triggering Gatekeeper checks.
**Usage:** "Browsers set the quarantine attribute; our updater must preserve it."
**Related:** Gatekeeper, xattr, downloaded app

### stapled ticket
**Meaning:** A notarization ticket embedded into the app so offline machines can verify approval.
**Usage:** "Staple the ticket into the DMG before publishing."
**Related:** notarization, spctl, Gatekeeper

### Developer ID
**Meaning:** Apple's outside-the-Store signing identity certifying a developer for direct distribution.
**Usage:** "Developer ID signing plus notarization lets users open the app without warnings."
**Related:** codesign, notarization, provisioning

### Team ID
**Meaning:** The ten-character identifier prefixing entitlements and certificates identifying a developer team.
**Usage:** "The keychain group entitlement must start with our Team ID."
**Related:** bundle identifier, entitlements, codesign

### codesign
**Meaning:** Apple's command-line tool signing binaries, bundles, and installers with a developer certificate.
**Usage:** "codesign --deep --sign signs the whole bundle tree at once."
**Related:** Developer ID, hardened runtime, seal

### spctl
**Meaning:** Apple's command-line tool assessing Gatekeeper policy for an app or installer.
**Usage:** "spctl --assess tells us exactly why Gatekeeper would reject this build."
**Related:** Gatekeeper, notarization, assessment

### launch agent
**Meaning:** A per-user background job defined by a plist in ~/Library/LaunchAgents, starting at login.
**Usage:** "The updater check runs as a launch agent every hour."
**Related:** launch daemon, launchd, plist

### launch daemon
**Meaning:** A root-level background job defined by a plist in /Library/LaunchDaemons, independent of logins.
**Usage:** "The privileged helper installs as a launch daemon."
**Related:** launch agent, launchd, privileged helper

### launchd
**Meaning:** macOS's system daemon managing launch agents and daemons and their lifecycle.
**Usage:** "launchd restarts the agent with KeepAlive after it crashes."
**Related:** launch agent, launch daemon, SMAppService

### SMAppService
**Meaning:** Apple's modern API registering login items and helper daemons without raw plist drops.
**Usage:** "SMAppService replaced our fragile LaunchAgents plist copying."
**Related:** launchd, login item, helper tool

### login item
**Meaning:** An app or helper registered to launch automatically at user login.
**Usage:** "The login item opens the menu-bar app silently at sign-in."
**Related:** SMAppService, launch agent, autostart

### menu bar extra (NSStatusItem)
**Meaning:** AppKit's status-bar icon and menu for persistent utility apps.
**Usage:** "Our NSStatusItem menu holds connect and quit."
**Related:** AppKit, status item, Dock icon

### Dock tile
**Meaning:** The Dock representation of a running or pinned app, customizable with badges and menus.
**Usage:** "Badge the Dock tile with the unread count."
**Related:** NSApp, application icon, badge

### Universal Binary (fat binary)
**Meaning:** A single executable containing slices for multiple architectures, such as arm64 and x86_64.
**Usage:** "Ship a Universal Binary so Intel and Apple Silicon share one download."
**Related:** architecture slice, lipo, arm64

### Mach-O
**Meaning:** The native executable format for macOS binaries and libraries.
**Usage:** "Inspect the Mach-O headers to see which architectures are bundled."
**Related:** dylib, Universal Binary, frameworks folder

### dylib
**Meaning:** A macOS dynamic library, typically loaded via a rpath-relative path inside the bundle.
**Usage:** "The dylib's install name uses @rpath so the bundle relocates cleanly."
**Related:** Mach-O, rpath, Frameworks folder

### framework (.framework)
**Meaning:** A self-contained bundle of code, headers, and resources loaded as a unit on macOS.
**Usage:** "Embed the framework in Frameworks/ and set its rpath."
**Related:** dylib, app bundle, dynamic loading

### rpath (@rpath, @executable_path)
**Meaning:** Runtime search-path placeholders letting a bundle find its libraries after relocation.
**Usage:** "@executable_path/../Frameworks resolves the helper library anywhere."
**Related:** dylib, framework, code signing

### Auto Layout
**Meaning:** AppKit/SwiftUI constraint-based layout deriving view frames from relationships.
**Usage:** "Auto Layout constraints broke when the window shrank below the minimum width."
**Related:** constraints, NSView, SwiftUI layout

### Core Animation (CALayer)
**Meaning:** Apple's layer-based compositing and animation system underpinning AppKit/SwiftUI rendering.
**Usage:** "Animate the CALayer opacity instead of redrawing the whole view."
**Related:** NSView, compositing, animation

### NSUserNotification / UserNotifications framework
**Meaning:** Apple's system for presenting alerts in Notification Center from apps.
**Usage:** "Request notification authorization before the first UserNotifications post."
**Related:** authorization, UNUserNotificationCenter, banner

### UNUserNotificationCenter
**Meaning:** The modern UserNotifications class managing notification authorization, requests, and categories.
**Usage:** "UNUserNotificationCenter schedules the reminder even if the app quits."
**Related:** UserNotifications framework, authorization

### distributed notifications
**Meaning:** Cross-process broadcast notifications through NSDistributedNotificationCenter, used by the OS and some apps.
**Usage:** "Listen for distributed notifications to react to system appearance changes."
**Related:** NotificationCenter, Darwin notifications

### NSWorkspace
**Meaning:** AppKit's interface to the desktop environment: launching apps, URLs, and observing system changes.
**Usage:** "NSWorkspace opens the folder in Finder for the reveal action."
**Related:** AppKit, URL opening, running applications

### Apple Events / Automation permission
**Meaning:** The TCC-gated mechanism letting an app script or send Apple Events to other apps.
**Usage:** "Automating Finder needs the Apple Events entitlement and user consent."
**Related:** TCC, entitlements, NSAppleEventDescriptor

### Services (NSSharingService)
**Meaning:** AppKit's system-sharing extension points letting apps offer actions like Share and Services to other apps.
**Usage:** "Register a Services menu item so other apps can send text to us."
**Related:** AppKit, sharing, extension points

### XPC service
**Meaning:** macOS's IPC mechanism connecting an app to sandboxed helper processes (XPCServices).
**Usage:** "The privileged work happens in an XPC service behind a Mach service name."
**Related:** launch daemon, IPC, sandbox, helper tool

### privileged helper tool
**Meaning:** A root daemon installed to perform operations requiring elevation, reached via XPC or SMJobBless.
**Usage:** "The privileged helper validates bundle identifiers before acting."
**Related:** XPC service, launch daemon, SMAppService

### SMJobBless (legacy)
**Meaning:** The deprecated API installing privileged helper tools with LaunchDaemons plists.
**Usage:** "SMJobBless is legacy; new code uses SMAppService daemons."
**Related:** privileged helper tool, launch daemon, deprecated API
