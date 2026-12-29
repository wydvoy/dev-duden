# macOS Frameworks

### Cocoa
**Meaning:** Apple's umbrella term for the Objective-C/Swift application frameworks on macOS, chiefly AppKit and Foundation.
**Usage:** "Most menus and windows are pure Cocoa even in our SwiftUI app."
**Related:** AppKit, Foundation, SwiftUI
**Plain:** Apple's collective name for the main building blocks Mac apps are made from, chiefly AppKit (windows and controls) and Foundation (basic data types like text and dates).
**Simple:** A Mac app gets its windows and buttons from one box of parts and its text and dates from another. Both boxes together are Cocoa.

### AppKit
**Meaning:** Apple's native macOS UI framework providing windows, views, events, and application lifecycle objects.
**Usage:** "AppKit's responder chain decides which view gets the keystroke."
**Related:** Cocoa, NSWindow, NSView, responder chain
**Plain:** Apple's ready-made toolkit for building Mac app interfaces. It provides windows, on-screen elements, handling of clicks and key presses, and the app's start-to-quit life.
**Simple:** A Mac notes app gets its window, buttons and key handling straight from Apple's toolkit instead of drawing them itself.

### Foundation
**Meaning:** Apple's base framework of core types (strings, collections, dates, URLs, notifications) below AppKit and SwiftUI.
**Usage:** "Foundation's URL and Data types do the heavy lifting under the UI."
**Related:** Cocoa, AppKit, SwiftUI
**Plain:** Apple's basic toolkit of everyday building blocks, such as text, lists, dates and web addresses. Interface toolkits like AppKit and SwiftUI are built on top of it.
**Simple:** A calendar app shows a pretty screen, but underneath, a basic toolkit handles the dates and the list of events.

### SwiftUI
**Meaning:** Apple's declarative UI framework expressing interface hierarchies and state-driven updates in Swift.
**Usage:** "The settings scene is SwiftUI; the document editor stays AppKit."
**Related:** AppKit, declarative UI, scenes
**Plain:** Apple's interface toolkit where you describe what the screen should look like for the current data, in the Swift language. The screen updates itself when that data changes.
**Simple:** You write "show a checkmark when the task is done." Tick a task, and the checkmark appears without any extra steps.

### NSWindow
**Meaning:** AppKit's class representing a macOS window, managing its frame, style mask, and lifecycle.
**Usage:** "NSWindow gives us traffic-light buttons and full-screen behavior for free."
**Related:** AppKit, NSView, style mask
**Plain:** The building block in Apple's Mac toolkit that represents one window. It handles the window's size and position, its look, and its opening and closing.
**Simple:** Every Mac window you drag, resize, or close with the red dot is one of these window pieces at work.

### NSView
**Meaning:** AppKit's base class for on-screen visual elements, handling drawing, layout, and hit-testing.
**Usage:** "Override drawRect in the custom NSView for the timeline canvas."
**Related:** NSWindow, responder chain, CALayer
**Plain:** The basic building block for anything visible inside a Mac window. Each one draws itself, arranges its space, and works out whether a click landed on it.
**Simple:** A drawing app's canvas is one piece that paints the picture and notices when your mouse clicks inside it.

### responder chain
**Meaning:** AppKit's delegation path passing an event up from a view through superviews to window and app.
**Usage:** "If nobody in the responder chain handles it, the menu gets it."
**Related:** NSView, keyDown, first responder
**Plain:** In Mac apps, the route an event like a key press travels. If one on-screen element can't handle it, the event passes up to its container, then the window, then the app.
**Simple:** You press a shortcut. The text box ignores it, so it goes up to the window, then the app, which finally opens a menu.

### first responder
**Meaning:** The object in the responder chain currently designated to receive key and action events.
**Usage:** "Make the search field first responder so typing goes straight there."
**Related:** responder chain, NSWindow, key event
**Plain:** The on-screen element currently chosen to receive typing and command shortcuts first, such as the text box that has keyboard focus.
**Simple:** Click the search box in a music app, and every letter you type now goes straight into that box.

### application bundle (.app bundle)
**Meaning:** A directory structured as a single app, containing Info.plist, executable, resources, and frameworks.
**Usage:** "The .app bundle is really a folder; Finder just hides the suffix."
**Related:** Info.plist, Contents folder, bundle identifier
**Plain:** On a Mac, an app is really a folder with a set layout, holding its settings file, the program itself, images and other parts. The Finder shows it as one icon.
**Simple:** Your Mac shows one "Calculator" icon, but right-click to open it and you find folders of pictures and pieces inside.

### bundle identifier (bundle ID)
**Meaning:** A reverse-DNS unique string identifying an app bundle and its data container.
**Usage:** "Changing the bundle ID orphans every user's saved preferences."
**Related:** Info.plist, app bundle, Team ID
**Plain:** A unique name for a Mac or iPhone app written like a reversed web address, such as com.example.notes. The system uses it to identify the app and its saved data.
**Simple:** Two apps both named "Notes" stay apart because each carries its own full name tag, like a different family name.

### Info.plist
**Meaning:** The XML or binary property list in a bundle declaring identity, version, capabilities, and usage descriptions.
**Usage:** "The camera usage string in Info.plist is what users read at the prompt."
**Related:** bundle identifier, entitlements, plist
**Plain:** A settings file inside a Mac app that declares its name, version, abilities, and the messages explaining why it asks for permissions like the camera.
**Simple:** A video app's settings file says "to record your clips." That exact sentence appears when the Mac asks to allow the camera.

### Contents folder
**Meaning:** The MacOS, Resources, and Frameworks subfolder inside an app bundle.
**Usage:** "Helper executables live under Contents/MacOS."
**Related:** app bundle, Resources folder, Frameworks folder
**Plain:** The folder inside a Mac app bundle that holds its main parts: the program files, the images and other resources, and the shared code pieces.
**Simple:** Open a Mac app like a box: inside is one main folder with drawers for the program, its pictures, and extra parts.

### nested code signing
**Meaning:** Signing every framework, helper, and binary inside the bundle, then sealing the outer bundle.
**Usage:** "An unsigned nested helper fails notarization even if the main app is signed."
**Related:** codesign, hardened runtime, seal
**Plain:** Digitally signing every piece of code inside a Mac app, including helpers and shared parts, then signing the whole app last so nothing inside can be changed unnoticed.
**Simple:** Each jar in a gift basket gets its own seal, then the whole basket is wrapped. Any opened jar shows.

### hardened runtime
**Meaning:** A code-signing mode enabling library-validation and runtime restrictions expected by notarization.
**Usage:** "Enable the hardened runtime or notarization rejects the build."
**Related:** codesign, entitlements, library validation
**Plain:** A Mac code-signing setting that turns on extra protections while the app runs, such as only loading trusted code. Apple's approval check for downloaded apps expects it.
**Simple:** A shop only lets in delivery people wearing approved badges. Strangers can't slip in and rearrange the shelves while it's open.

### library validation
**Meaning:** A hardened-runtime rule requiring loaded libraries to be signed by the app's team or Apple.
**Usage:** "Library validation blocked the third-party plugin with a foreign signature."
**Related:** hardened runtime, dynamic loading, codesign
**Plain:** A rule under Apple's hardened runtime: an app may only load shared code pieces signed by the same developer team or by Apple.
**Simple:** A photo app tries to load a plugin made by a stranger. The Mac refuses because the plugin isn't from the app's own maker.

### entitlements
**Meaning:** A plist of permissions (sandbox, network, camera, file access) embedded in the signed binary governing runtime access.
**Usage:** "Add the network.client entitlement or the sandbox drops every connection."
**Related:** sandbox, hardened runtime, TCC
**Plain:** A list of permissions, such as network, camera or file access, built into a signed Mac app. The system checks it while the app runs to decide what it may use.
**Simple:** A chat app's pass lists "internet" but not "camera." It can send messages, yet the camera button simply won't work.

### sandbox (macOS App Sandbox)
**Meaning:** The mandatory-for-Mac-App-Store isolation restricting an app to its container and declared entitlements.
**Usage:** "In the sandbox the app can only reach files the user explicitly picks."
**Related:** entitlements, container, security-scoped bookmark
**Plain:** A Mac protection, required for Mac App Store apps, that keeps an app inside its own private folder and limits it to the abilities it has declared.
**Simple:** A drawing app from the App Store can open only the pictures you hand it, not peek around the rest of your files.

### app container
**Meaning:** The per-app sandboxed directory holding data, preferences, and caches for a sandboxed macOS app.
**Usage:** "Logs live in the app container's Logs folder."
**Related:** sandbox, Application Support, preferences domain
**Plain:** The private folder a sandboxed Mac app gets for its own data, settings and temporary files. The app stores its things there.
**Simple:** A game keeps its saves and settings in its own locked drawer, separate from every other app's drawer.

### security-scoped bookmark
**Meaning:** A persisted, signed reference granting a sandboxed app continued access to a user-selected file.
**Usage:** "Resolve the security-scoped bookmark on launch to reopen the user's folder."
**Related:** sandbox, file picker, entitlement
**Plain:** A saved, signed note that lets a sandboxed Mac app keep access to a file or folder the user picked, even after the app restarts.
**Simple:** You pick your Photos folder once in an editing app. Next week it reopens that folder without asking you again.

### TCC (Transparency, Consent, and Control)
**Meaning:** macOS's permission system gating sensitive resources such as camera, microphone, contacts, and Documents access.
**Usage:** "TCC silently denies Documents access until the user grants it."
**Related:** entitlements, usage descriptions, privacy prompt
**Plain:** The Mac's permission system that blocks apps from sensitive things like the camera, microphone, contacts and Documents folder until the user allows it.
**Simple:** A video call app wants your microphone. The Mac pops up "Allow?" and the app hears nothing until you say yes.

### usage description strings
**Meaning:** Human-readable Info.plist explanations shown in TCC prompts for protected resources.
**Usage:** "Vague usage descriptions get rejected in App Review."
**Related:** TCC, Info.plist, privacy
**Plain:** Plain-language explanations an app provides in its settings file. The Mac shows them in permission pop-ups so users know why the app wants a protected resource.
**Simple:** A map app asks for your location, and the pop-up reads: "To show where you are on the map."

### notarization
**Meaning:** Apple's automated malware scan and ticket issuance for Developer ID-signed apps distributed outside the Mac App Store.
**Usage:** "Staple the notarization ticket so Gatekeeper trusts the app offline."
**Related:** Gatekeeper, Developer ID, stapler
**Plain:** Apple's automatic check of a Mac app distributed outside the App Store. Apple scans the signed app for malicious software and, if it passes, issues an approval ticket.
**Simple:** You email your game to Apple's checker first. It finds nothing harmful, sends back an approval, and Macs open it without alarm.

### quarantine attribute (com.apple.quarantine)
**Meaning:** An extended attribute marking files downloaded from the internet, triggering Gatekeeper checks.
**Usage:** "Browsers set the quarantine attribute; our updater must preserve it."
**Related:** Gatekeeper, xattr, downloaded app
**Plain:** A hidden marker a Mac adds to files downloaded from the internet. When such a file is opened, the Mac's safety check (Gatekeeper) inspects it first.
**Simple:** You download a game from a website. The first time you open it, the Mac asks, "This came from the internet. Open anyway?"

### stapled ticket
**Meaning:** A notarization ticket embedded into the app so offline machines can verify approval.
**Usage:** "Staple the ticket into the DMG before publishing."
**Related:** notarization, spctl, Gatekeeper
**Plain:** Apple's approval ticket from notarization, attached directly to the app or installer, so a Mac can confirm the approval even with no internet connection.
**Simple:** A concert ticket comes stapled to your wristband. The guard checks it at the gate without phoning the box office.

### Developer ID
**Meaning:** Apple's outside-the-Store signing identity certifying a developer for direct distribution.
**Usage:** "Developer ID signing plus notarization lets users open the app without warnings."
**Related:** codesign, notarization, provisioning
**Plain:** Apple's signing identity for developers who give out Mac apps directly rather than through the App Store. It shows the app comes from a known, registered developer.
**Simple:** You download a painting app from its maker's website. The Mac sees a registered maker's signature and knows who built it.

### Team ID
**Meaning:** The ten-character identifier prefixing entitlements and certificates identifying a developer team.
**Usage:** "The keychain group entitlement must start with our Team ID."
**Related:** bundle identifier, entitlements, codesign
**Plain:** A ten-character code Apple assigns to a developer team. It appears in their certificates and at the start of their app permissions to show which team they belong to.
**Simple:** Every jersey on a sports team carries the same short team code, so referees know which side each player is on.

### codesign
**Meaning:** Apple's command-line tool signing binaries, bundles, and installers with a developer certificate.
**Usage:** "codesign --deep --sign signs the whole bundle tree at once."
**Related:** Developer ID, hardened runtime, seal
**Plain:** Apple's command-line tool for adding a developer's digital signature to programs, apps and installers, so others can confirm who made them and that they're unchanged.
**Simple:** Before shipping a Mac game, the developer runs one tool that stamps every file with their personal seal.

### spctl
**Meaning:** Apple's command-line tool assessing Gatekeeper policy for an app or installer.
**Usage:** "spctl --assess tells us exactly why Gatekeeper would reject this build."
**Related:** Gatekeeper, notarization, assessment
**Plain:** Apple's command-line tool that asks the Mac's safety check (Gatekeeper) whether it would allow an app or installer to open, and why or why not.
**Simple:** Before releasing an app, the developer asks the Mac's gatekeeper, "Would you let this in?" and reads the reason for its answer.

### launch agent
**Meaning:** A per-user background job defined by a plist in ~/Library/LaunchAgents, starting at login.
**Usage:** "The updater check runs as a launch agent every hour."
**Related:** launch daemon, launchd, plist
**Plain:** A background job for one Mac user, described in a settings file in their own Library folder. It starts when that user logs in.
**Simple:** After you log in, a small helper quietly starts and checks every so often for new versions of your music app.

### launch daemon
**Meaning:** A root-level background job defined by a plist in /Library/LaunchDaemons, independent of logins.
**Usage:** "The privileged helper installs as a launch daemon."
**Related:** launch agent, launchd, privileged helper
**Plain:** A background job that runs for the whole Mac with full system rights, described in a settings file in the system Library. It runs whether or not anyone is logged in.
**Simple:** A backup helper starts when the Mac powers on and keeps working even while nobody has signed in.

### launchd
**Meaning:** macOS's system daemon managing launch agents and daemons and their lifecycle.
**Usage:** "launchd restarts the agent with KeepAlive after it crashes."
**Related:** launch agent, launch daemon, SMAppService
**Plain:** The Mac's built-in manager of background jobs. It starts them, keeps them running and restarts them according to their settings files.
**Simple:** A helper app crashes. Moments later the Mac's background manager notices and starts it up again, as its settings asked.

### SMAppService
**Meaning:** Apple's modern API registering login items and helper daemons without raw plist drops.
**Usage:** "SMAppService replaced our fragile LaunchAgents plist copying."
**Related:** launchd, login item, helper tool
**Plain:** Apple's newer way for an app to register login items and background helpers by asking the system, instead of copying settings files into place by hand.
**Simple:** A menu-bar app adds itself to start at login with one request to the Mac, instead of hiding files in system folders.

### login item
**Meaning:** An app or helper registered to launch automatically at user login.
**Usage:** "The login item opens the menu-bar app silently at sign-in."
**Related:** SMAppService, launch agent, autostart
**Plain:** An app or helper set to open automatically when the user logs in to the computer.
**Simple:** You sign in to your Mac, and your chat app opens on its own, ready in the menu bar.

### menu bar extra (NSStatusItem)
**Meaning:** AppKit's status-bar icon and menu for persistent utility apps.
**Usage:** "Our NSStatusItem menu holds connect and quit."
**Related:** AppKit, status item, Dock icon
**Plain:** A small icon an app places in the Mac's top menu bar, with its own menu. It suits utility apps that keep running in the background.
**Simple:** A weather app shows a sun icon in the Mac's top bar. Click it for today's forecast and a Quit option.

### Dock tile
**Meaning:** The Dock representation of a running or pinned app, customizable with badges and menus.
**Usage:** "Badge the Dock tile with the unread count."
**Related:** NSApp, application icon, badge
**Plain:** An app's icon in the Mac's Dock, shown while it runs or when pinned there. Apps can add a number badge or a custom menu to it.
**Simple:** Your email icon in the Dock shows a red "5" for unread messages. Right-click it for quick options.

### Universal Binary (fat binary)
**Meaning:** A single executable containing slices for multiple architectures, such as arm64 and x86_64.
**Usage:** "Ship a Universal Binary so Intel and Apple Silicon share one download."
**Related:** architecture slice, lipo, arm64
**Plain:** One program file that contains separate versions for different kinds of processors, such as Apple's chips and Intel's. The computer runs the version that matches it.
**Simple:** One game download works on both old and new Macs. Each computer quietly picks the copy built for its own chip.

### Mach-O
**Meaning:** The native executable format for macOS binaries and libraries.
**Usage:** "Inspect the Mach-O headers to see which architectures are bundled."
**Related:** dylib, Universal Binary, frameworks folder
**Plain:** The standard file layout for programs and shared code on macOS. It tells the system how to load and run them.
**Simple:** Every Mac program follows the same packing layout, so the Mac always knows where to find the instructions inside.

### dylib
**Meaning:** A macOS dynamic library, typically loaded via a rpath-relative path inside the bundle.
**Usage:** "The dylib's install name uses @rpath so the bundle relocates cleanly."
**Related:** Mach-O, rpath, Frameworks folder
**Plain:** A shared code file on macOS that a program loads while running. Inside an app it is usually found through a path relative to the app's own location.
**Simple:** A video app keeps its sound-handling code in a separate file it grabs when it starts, from a folder inside the app.

### framework (.framework)
**Meaning:** A self-contained bundle of code, headers, and resources loaded as a unit on macOS.
**Usage:** "Embed the framework in Frameworks/ and set its rpath."
**Related:** dylib, app bundle, dynamic loading
**Plain:** On a Mac, a self-contained bundle of shared code plus its descriptions and resources, like images, that a program loads as one unit.
**Simple:** A game includes a physics kit folder holding the code and pictures it needs, all loaded together when the game starts.

### rpath (@rpath, @executable_path)
**Meaning:** Runtime search-path placeholders letting a bundle find its libraries after relocation.
**Usage:** "@executable_path/../Frameworks resolves the helper library anywhere."
**Related:** dylib, framework, code signing
**Plain:** Placeholders in a Mac program's list of where to find its shared code. They are filled in while it runs, so the program still finds its parts after the app is moved.
**Simple:** You move an app from Downloads to Applications. It still finds its extra pieces because it looks "next to itself," not at a fixed spot.

### Auto Layout
**Meaning:** AppKit/SwiftUI constraint-based layout deriving view frames from relationships.
**Usage:** "Auto Layout constraints broke when the window shrank below the minimum width."
**Related:** constraints, NSView, SwiftUI layout
**Plain:** An Apple layout system where you describe relationships between on-screen elements, like "10 points below" or "equal width," and it works out their sizes and positions.
**Simple:** You say "the button stays centered under the photo." Resize the window, and the button follows along by itself.

### Core Animation (CALayer)
**Meaning:** Apple's layer-based compositing and animation system underpinning AppKit/SwiftUI rendering.
**Usage:** "Animate the CALayer opacity instead of redrawing the whole view."
**Related:** NSView, compositing, animation
**Plain:** Apple's system for drawing on-screen elements as stacked layers and animating them. Mac interface toolkits rely on it to put the final picture on screen.
**Simple:** A card fades out smoothly by changing how see-through its layer is, without repainting the whole picture each moment.

### NSUserNotification / UserNotifications framework
**Meaning:** Apple's system for presenting alerts in Notification Center from apps.
**Usage:** "Request notification authorization before the first UserNotifications post."
**Related:** authorization, UNUserNotificationCenter, banner
**Plain:** Apple's ways for apps to show alerts in Notification Center. NSUserNotification is the older one; the UserNotifications toolkit is the current one.
**Simple:** Your calendar app pops a banner in the corner: "Meeting in 10 minutes," and it waits in the notification list.

### UNUserNotificationCenter
**Meaning:** The modern UserNotifications class managing notification authorization, requests, and categories.
**Usage:** "UNUserNotificationCenter schedules the reminder even if the app quits."
**Related:** UserNotifications framework, authorization
**Plain:** The main part of Apple's current notification toolkit. It asks the user for permission, schedules alerts and groups them into types with their own buttons.
**Simple:** A to-do app schedules a reminder for 6 pm. Even though you closed the app, the alert still appears on time.

### distributed notifications
**Meaning:** Cross-process broadcast notifications through NSDistributedNotificationCenter, used by the OS and some apps.
**Usage:** "Listen for distributed notifications to react to system appearance changes."
**Related:** NotificationCenter, Darwin notifications
**Plain:** On a Mac, announcements sent from one program to all listening programs, through a shared message board. The system and some apps use them.
**Simple:** You switch your Mac to dark mode. The system announces it, and every listening app changes its colors at once.

### NSWorkspace
**Meaning:** AppKit's interface to the desktop environment: launching apps, URLs, and observing system changes.
**Usage:** "NSWorkspace opens the folder in Finder for the reveal action."
**Related:** AppKit, URL opening, running applications
**Plain:** The part of Apple's Mac toolkit that connects an app to the rest of the desktop. It opens other apps, files and web links, and watches for system changes.
**Simple:** You click "Show in Finder" in a music app, and a Finder window opens with your song selected.

### Apple Events / Automation permission
**Meaning:** The TCC-gated mechanism letting an app script or send Apple Events to other apps.
**Usage:** "Automating Finder needs the Apple Events entitlement and user consent."
**Related:** TCC, entitlements, NSAppleEventDescriptor
**Plain:** A Mac mechanism letting one app send commands to control another app. The Mac's permission system asks the user before allowing it.
**Simple:** A file-sorting app wants to tell Finder to move files. The Mac first asks you, "Allow this app to control Finder?"

### Services (NSSharingService)
**Meaning:** AppKit's system-sharing extension points letting apps offer actions like Share and Services to other apps.
**Usage:** "Register a Services menu item so other apps can send text to us."
**Related:** AppKit, sharing, extension points
**Plain:** Mac features that let apps offer actions to other apps, such as Share options or items in the Services menu, so content can be passed along.
**Simple:** You highlight text in a browser, choose "Add to Notes" from the menu, and it lands in your notes app.

### XPC service
**Meaning:** macOS's IPC mechanism connecting an app to sandboxed helper processes (XPCServices).
**Usage:** "The privileged work happens in an XPC service behind a Mach service name."
**Related:** launch daemon, IPC, sandbox, helper tool
**Plain:** A Mac way for an app to talk with separate helper programs, each running in its own protected space. Risky or special work is handed to the helper.
**Simple:** A photo app sends tricky image files to a small helper. If a file crashes the helper, the main app keeps running.

### privileged helper tool
**Meaning:** A root daemon installed to perform operations requiring elevation, reached via XPC or SMJobBless.
**Usage:** "The privileged helper validates bundle identifiers before acting."
**Related:** XPC service, launch daemon, SMAppService
**Plain:** A background helper installed with full system rights to do tasks the main app is not allowed to do. The app reaches it through approved messaging channels.
**Simple:** A disk tool needs to repair a system drive. Its trusted helper, holding the master key, does the repair on request.

### SMJobBless (legacy)
**Meaning:** The deprecated API installing privileged helper tools with LaunchDaemons plists.
**Usage:** "SMJobBless is legacy; new code uses SMAppService daemons."
**Related:** privileged helper tool, launch daemon, deprecated API
**Plain:** An older, now-retired Apple method for installing helper programs with full system rights, using a settings file for system background jobs.
**Simple:** An old app installed its trusted helper the old way; newer apps use a simpler official request instead.

### Apple Silicon (arm64 Mac)
**Meaning:** Apple's ARM-based M-series chips used in Macs since 2020; apps need an arm64 or universal build to run natively, while x86_64-only builds run through Rosetta 2 translation with some performance cost.
**Usage:** "The plugin only ships x86_64, so on Apple Silicon the whole app falls back to Rosetta."
**Related:** Rosetta 2, Universal Binary (fat binary), ARM64, macOS
**Plain:** The chips Apple has put in Macs since 2020. Programs built for older Intel Macs still run through a translator, but programs built for these chips run faster.
**Simple:** Like a film dubbed into your language versus one with live interpreting: both work, but the dubbed one runs smoother.

### AppleScript (osascript)
**Meaning:** Apple's English-like scripting language for automating macOS apps by sending them Apple Events; scripts run from Script Editor, Shortcuts or the osascript command, and controlling another app needs the user's Automation permission.
**Usage:** "Just call osascript to tell Finder to reveal the file instead of writing Objective-C."
**Related:** Apple Events / Automation permission, Shortcuts, automation, launchd
**Plain:** A simple scripting language on Macs that lets you tell apps what to do, like opening files or sending emails, so repetitive tasks run by themselves.
**Simple:** Like leaving a note for a helpful assistant: open Mail, write to Sam, attach the report.

### Application Support folder (~/Library/Application Support)
**Meaning:** The standard per-user macOS directory where apps store data files, databases and state they create, while preferences go in ~/Library/Preferences and disposable data in ~/Library/Caches. Sandboxed apps get an equivalent path inside their container.
**Usage:** "Store the database under Application Support, not in Documents, so users don't see it."
**Related:** UserDefaults, App Sandbox, macOS, cache directory
**Plain:** The usual hidden folder on a Mac where programs keep their own working files, like saved data and databases, separate from your documents.
**Simple:** Like the staff room in a shop: the shop keeps its supplies there, out of the customers' way.

### Core Graphics (Quartz 2D)
**Meaning:** Apple's low-level C drawing API for paths, gradients, images, transforms and PDF output, using a CGContext with a bottom-left origin; it underlies higher-level drawing in AppKit and UIKit.
**Usage:** "Render the chart with Core Graphics into a CGContext and cache the bitmap."
**Related:** Core Animation, AppKit, UIKit, 2D rendering
**Plain:** Apple's basic toolkit for drawing shapes, lines, pictures and text onto the screen or into a PDF.
**Simple:** Like a set of pens, rulers and stencils that every Mac app can borrow to draw what it needs.

### document-based app (NSDocument)
**Meaning:** A macOS app architecture where each window edits one document, with NSDocument handling reading, writing, autosave, versions, undo and dirty-state tracking, and NSDocumentController managing open documents and recent files.
**Usage:** "Make it a document-based app and NSDocument gives us autosave and Revert To for free."
**Related:** AppKit, autosave, undo manager, NSWindowController / NSViewController
**Plain:** A way of building Mac apps where every window shows one file. The system then handles saving, autosave and file history automatically.
**Simple:** Like a word processor where each open letter gets its own window and saves itself in the background.

### kernel extension (kext)
**Meaning:** A loadable macOS kernel module bundle, used for drivers and low-level hooks, that runs with full kernel privileges; Apple has deprecated kexts in favour of user-space system extensions and requires explicit user approval to load them.
**Usage:** "The old VPN client still installs a kext, so it needs reduced security on Apple Silicon."
**Related:** system extension (DriverKit, Network Extension), kernel module, device driver, macOS
**Plain:** An add-on that plugs directly into the core of macOS with full control. Apple is phasing these out because a buggy one can crash or endanger the whole machine.
**Simple:** Like letting a contractor work inside the building's engine room instead of at a service window outside.

### NSApplication (NSApp)
**Meaning:** The AppKit singleton, reachable as NSApp, that runs a macOS app's main event loop, dispatches events to windows, manages the menu bar, activation and termination, and forwards lifecycle callbacks to its delegate.
**Usage:** "Call NSApp.activate before showing the window or it opens behind everything."
**Related:** AppKit, message loop, NSMenu (NSMenuItem), app delegate
**Plain:** The single object in every Mac app that runs the app: it receives clicks and key presses, manages the menu bar and tells the app when to start or quit.
**Simple:** Like a receptionist who answers every call and sends each to the right desk.

### NSMenu (NSMenuItem)
**Meaning:** The AppKit class for menus; the app's main menu is an NSMenu shown in the global macOS menu bar, with NSMenuItems wired to actions through the responder chain and validated before display.
**Usage:** "The menu item stays grey because nothing in the responder chain implements its action."
**Related:** NSApplication (NSApp), responder chain, keyboard shortcut, AppKit
**Plain:** The part of a Mac app that builds menus, including the menu bar at the top of the screen that changes with the app in front.
**Simple:** Like the specials board at a café that changes depending on which café you walk into.

### NSWindowController (NSViewController)
**Meaning:** AppKit controller classes: NSWindowController owns and manages a window's lifecycle and loading, while NSViewController manages one view hierarchy within it, enabling modular screens and storyboard-based layouts.
**Usage:** "Split the inspector into its own NSViewController instead of stuffing it into the window controller."
**Related:** AppKit, view controller, document-based app (NSDocument), MVC
**Plain:** Helper pieces in Mac apps: one looks after a whole window, another looks after one section inside it, keeping the code tidy.
**Simple:** Like a building manager for the whole flat and separate room keepers for each room.

### system extension (DriverKit, Network Extension)
**Meaning:** A macOS extension that runs in user space instead of the kernel, such as DriverKit drivers, Network Extension filters and VPNs, and Endpoint Security clients, installed from an app bundle with user approval as the replacement for kexts.
**Usage:** "Port the USB driver to DriverKit so it ships as a system extension, not a kext."
**Related:** kernel extension (kext), Endpoint Security framework, device driver, macOS
**Plain:** A safer kind of Mac add-on for drivers, VPNs and security tools that runs outside the system's core, so a bug cannot bring down the whole computer.
**Simple:** Like serving customers through a hatch instead of letting them into the kitchen.

### Cocoa Bindings
**Meaning:** An AppKit technology that connects view properties to model values declaratively via key-value coding and observing, often through NSController objects, so UI and data stay in sync with little glue code.
**Usage:** "The table updates by itself because it's wired up with Cocoa Bindings to the array controller."
**Related:** data binding (XAML binding), KVO (key-value observing), AppKit, MVVM (Model-View-ViewModel)
**Plain:** A Mac feature that links what's on screen to the app's data, so changing one automatically updates the other without extra code.
**Simple:** Like a thermostat display that changes the moment the heating setting does, and the other way round.

### defaults (macOS defaults command)
**Meaning:** A macOS command-line tool that reads, writes and deletes user preference values stored in plist domains, such as defaults write com.example.app Key -bool true, often used to set hidden settings.
**Usage:** "Run defaults delete on the app's domain to reset its preferences."
**Related:** UserDefaults, plist, Info.plist, Terminal
**Plain:** A Mac command that lets you see or change an app's saved settings, including hidden ones, by typing in the terminal.
**Simple:** Like opening the back panel of a TV to flip switches that the remote doesn't show.

### key window (main window)
**Meaning:** On macOS the key window is the one receiving keyboard input, while the main window is the frontmost document window that menu commands act on; they differ when a panel like an inspector has focus.
**Usage:** "The find panel is key, but Save still targets the main window behind it."
**Related:** NSPanel (NSPopover), responder chain, focus, AppKit
**Plain:** On a Mac, the key window is where your typing goes, and the main window is the document that menu commands work on. Usually the same, sometimes not.
**Simple:** Like talking to a cashier while your shopping basket stays at the main counter.

### LSUIElement (agent app)
**Meaning:** An Info.plist key that marks a macOS app as an agent: it runs without a Dock icon or main menu bar, typical for menu bar utilities and background helpers, while still able to show windows.
**Usage:** "Set LSUIElement so the menu bar app doesn't put an icon in the Dock."
**Related:** Info.plist, menu bar extra (status item), launchd, background app
**Plain:** A setting that hides a Mac app from the Dock, so it lives quietly as a small icon in the top menu bar or works in the background.
**Simple:** Like a doorman who stays outside the main hall but is always there when you need help.

### NSPanel (NSPopover)
**Meaning:** AppKit classes for auxiliary UI: NSPanel is a window subclass for floating utility windows like inspectors and palettes, and NSPopover shows transient content anchored to a view with an arrow.
**Usage:** "Show the colour picker in an NSPopover anchored to the swatch instead of a separate window."
**Related:** key window (main window), sheet (macOS sheet dialog), AppKit, tooltip
**Plain:** Small helper windows in Mac apps: floating tool palettes, and pop-up bubbles that point at a button and disappear when you click elsewhere.
**Simple:** Like a sticky note attached to a page, pointing at a word, removed when you're done.

### sheet (macOS sheet dialog)
**Meaning:** A document-modal dialog that slides from a window's title bar and blocks only that window, not the whole app, commonly used for save panels and confirmations; it is presented with beginSheet and ends with a completion handler.
**Usage:** "Show the save dialog as a sheet so the other documents stay usable."
**Related:** modal dialog, NSPanel (NSPopover), document-based app (NSDocument), AppKit
**Plain:** A pop-up question that drops down from the top of one Mac window and only blocks that window, so the rest of the app keeps working.
**Simple:** Like a note clipped to one folder that you must answer before working on that folder, while other folders stay open.

### vibrancy (NSVisualEffectView)
**Meaning:** The macOS translucent material effect that blurs and tints content behind a window or sidebar, provided by NSVisualEffectView with materials such as sidebar or menu, and adjusting text contrast to stay legible.
**Usage:** "Put the sidebar in an NSVisualEffectView so it gets the standard vibrancy."
**Related:** Mica (Acrylic, Windows materials), dark mode integration, AppKit, blur
**Plain:** The frosted-glass look on Mac sidebars and menus, where whatever is behind shows through softly blurred.
**Simple:** Like looking through a frosted bathroom window: you see colours and shapes but not details.

### WindowGroup (SwiftUI Window scene)
**Meaning:** The SwiftUI scene that defines an app's main window type and lets macOS open several copies of it. The separate Window scene is for a single, unique window.
**Usage:** "Use a Window scene for the activity monitor, since WindowGroup lets users open duplicates."
**Related:** SwiftUI, NSWindow, Settings scene, Scene
**Plain:** A description of an app window that the Mac can open as many times as the user wants.
**Simple:** A cookie cutter makes as many identical cookies as you ask for.

### MenuBarExtra (SwiftUI menu bar item)
**Meaning:** A SwiftUI scene that adds an item to the macOS menu bar, shown as a menu or a small window. It covers many uses that previously needed NSStatusItem code.
**Usage:** "The timer is just a MenuBarExtra in window style, with no Dock icon."
**Related:** menu bar extra, LSUIElement, SwiftUI, WindowGroup
**Plain:** A simple way to give a Mac app a small icon at the top of the screen.
**Simple:** A light switch by the door, so you need not walk to the fuse box.

### Settings scene (SwiftUI Settings window)
**Meaning:** A SwiftUI scene that supplies the standard macOS settings window, with its menu item and Command-comma shortcut added automatically.
**Usage:** "Move preferences into a Settings scene and we get Command-comma for free."
**Related:** WindowGroup, preferences storage, SwiftUI, defaults
**Plain:** A ready-made settings window for Mac apps that opens the way users expect.
**Simple:** A hotel room where the light switch is by the bed, exactly where you reach.

### NSViewRepresentable and NSHostingView (SwiftUI and AppKit bridging)
**Meaning:** The two bridges between UI frameworks on macOS: NSViewRepresentable wraps an AppKit view for SwiftUI, while NSHostingView puts SwiftUI content inside AppKit.
**Usage:** "Wrap the text view in NSViewRepresentable, because SwiftUI's editor lacks line numbers."
**Related:** UIViewRepresentable, AppKit, SwiftUI, NSView
**Plain:** Adapters that let old and new kinds of Mac interface parts work in the same window.
**Simple:** A plug adapter with versions for both directions of travel.

### NSTextView (TextKit)
**Meaning:** AppKit's rich text editing view, built on the TextKit layout system. Touching older layout manager APIs switches a TextKit 2 view back to TextKit 1 compatibility mode.
**Usage:** "Something accesses layoutManager, so the NSTextView silently fell back to TextKit 1."
**Related:** NSView, font fallback integration, IME, spelling / grammar integration
**Plain:** The Mac's built-in text editing area, with fonts, spelling and undo included.
**Simple:** A ready-made writing desk that already has pens, paper and an eraser.

### NSTableView (NSOutlineView)
**Meaning:** AppKit's table control with reusable row views, sorting, selection and column resizing. NSOutlineView extends it for expandable trees such as sidebars.
**Usage:** "Use an NSTableView here, because ten thousand rows are sluggish in the SwiftUI list."
**Related:** data grid, tree view, UITableView, diffable data source
**Plain:** The Mac's standard way to show rows and columns, including lists that fold open.
**Simple:** A filing cabinet whose drawers you can sort by date or by name.

### ScreenCaptureKit
**Meaning:** Apple's framework for capturing screens, windows or apps with system audio, with filters for what to include. It replaced older CGWindow capture functions and needs the Screen Recording permission.
**Usage:** "Capture just the one window with ScreenCaptureKit and leave our own controls out."
**Related:** Screen Recording permission, screen capture exclusion, PipeWire, AVFoundation
**Plain:** The Mac's built-in way for apps to record or share the screen, or just one window.
**Simple:** A camera operator told to film only the violinist, not the whole orchestra.

### event tap (CGEventTap)
**Meaning:** A Core Graphics facility for observing or changing keyboard and mouse events across macOS. It needs user permission, and the system disables a tap that responds too slowly.
**Usage:** "The shortcut stops working after a while because macOS disabled our event tap for timing out."
**Related:** Accessibility permission, Windows hook, globalShortcut, NSEvent
**Plain:** Lets a Mac app see or change key presses and clicks everywhere, if the user allows it.
**Simple:** A toll booth on a road: if it works too slowly, the authorities shut it and wave traffic through.

### app translocation (Gatekeeper path randomization)
**Meaning:** A macOS protection that runs a freshly downloaded, quarantined app from a random read-only location until the user moves it, typically to Applications. Self-updating then fails.
**Usage:** "Updates fail from the Downloads folder because of app translocation, so offer to move the app."
**Related:** Gatekeeper, quarantine attribute, Sparkle, DMG
**Plain:** The Mac runs newly downloaded apps from a temporary protected place until you move them yourself.
**Simple:** A parcel is opened in the mail room first and only then brought to your desk.

### notarytool
**Meaning:** Apple's command-line tool for submitting Mac software to the notary service and reading the result. It replaced altool for notarization and is followed by stapling the ticket to the app or disk image.
**Usage:** "Run notarytool with the wait flag in CI, then staple the ticket."
**Related:** notarization, stapled ticket, hardened runtime, Developer ID
**Plain:** The command developers use to send a Mac app to Apple for an automatic malware check.
**Simple:** Handing your car keys to the inspection station and waiting for the sticker.

### lipo
**Meaning:** A macOS command-line tool that creates, inspects and splits universal binaries containing code for several architectures.
**Usage:** "Check with lipo whether that dylib really contains an arm64 slice."
**Related:** Universal Binary, Mach-O, Apple Silicon, XCFramework
**Plain:** A tool that joins or separates versions of a Mac program made for different chips.
**Simple:** Binding the English and French editions into one book, or splitting them again.

### Finder Sync extension (FinderSync)
**Meaning:** A macOS app extension that adds badges, context menu items and toolbar buttons to chosen folders in Finder. It suits status display, while cloud files on demand belong in a File Provider extension.
**Usage:** "The green ticks come from our Finder Sync extension, which the user has to enable."
**Related:** icon overlay handler, Finder / Explorer integration, File Provider extension, App Extension
**Plain:** Lets an app add small status icons and menu entries to folders on a Mac.
**Simple:** Coloured stickers on office folders that show which are finished.

### File Provider extension (macOS and iOS)
**Meaning:** An Apple extension type that shows remote storage as ordinary files, downloading content only when it is opened. Cloud drive apps on the Mac use it instead of kernel extensions.
**Usage:** "Port the drive client to a File Provider extension so files download on first open."
**Related:** placeholder file, Cloud Files API, Finder Sync extension, kernel extension
**Plain:** Shows files stored online as if they were on your device and fetches each one when you open it.
**Simple:** A library catalogue where every book is listed but fetched from storage only on request.

### launchctl
**Meaning:** The macOS command for loading, starting, stopping and inspecting launchd jobs. Current usage names a domain, as in bootstrap and bootout, while load and unload are legacy.
**Usage:** "Use launchctl print to see why the helper keeps exiting."
**Related:** launchd, launch agent, launch daemon, systemd
**Plain:** The command for controlling background programs on a Mac.
**Simple:** A stage manager's headset for telling crew when to start, stop or report.
