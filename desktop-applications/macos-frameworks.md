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

### Xcode (Mac app development)
**Meaning:** Apple's development environment for Mac apps: editor, build system, Interface Builder, debugger, Instruments profiler and tools for signing, notarizing and submitting. It runs only on macOS.
**Usage:** "Open the project in Xcode, check the signing tab and archive a release build."
**Related:** xcodebuild, Interface Builder, Swift, notarization
**Plain:** Apple's main program for making Mac apps, from writing the code to packaging it for users.
**Simple:** A workshop with every tool on one bench: you design, build, test and box your product there.

### Swift (macOS)
**Meaning:** Apple's compiled, type-safe language and the usual choice for new Mac apps, used with SwiftUI and AppKit. It works alongside existing Objective-C code in the same project, so older apps can move over file by file.
**Usage:** "Write the new preferences window in Swift and leave the old document code in Objective-C for now."
**Related:** SwiftUI, AppKit, Objective-C
**Plain:** The programming language Apple recommends today for building Mac apps.
**Simple:** Renovating a house one room at a time: new rooms get the new material, old ones stay as they are.

### Objective-C (macOS)
**Meaning:** An object-oriented extension of C with message passing, long the main language for Mac apps and still behind much of AppKit. Developers meet it in older codebases, system headers and wrappers around C or C++ libraries.
**Usage:** "That AppKit sample is Objective-C, but the method names translate almost one to one to Swift."
**Related:** Swift, AppKit, bridging header
**Plain:** The older programming language of Apple computers, still found inside many Mac apps and the system itself.
**Simple:** An old house's wiring: newer additions look different, but much still runs through the original cables.

### app delegate (NSApplicationDelegate)
**Meaning:** The object that receives application-wide events from AppKit, such as finished launching, files or URLs to open, reopening from the Dock and a request to quit. Apps put their startup and shutdown behavior there.
**Usage:** "Handle the dropped file in the app delegate's open URLs method, not in the window."
**Related:** delegate, applicationShouldTerminate, run loop, AppKit
**Plain:** The one object in a Mac app that the system tells about big moments such as starting, opening a file or quitting.
**Simple:** A receptionist for the whole app: every message addressed to "the company" lands on their desk first.

### Interface Builder (storyboard, .xib, .nib)
**Meaning:** Xcode's visual editor for AppKit interfaces. It saves layouts as XML .xib or storyboard files, which the build compiles into nib form that is loaded at run time.
**Usage:** "Don't resolve the storyboard merge conflict by hand, redo the change in Interface Builder."
**Related:** outlet and action, Auto Layout, Xcode
**Plain:** A drag-and-drop editor for designing Mac windows. Its files describe what goes where.
**Simple:** Arranging furniture on a floor plan, and the movers later set up the real room exactly that way.

### outlet and action (IBOutlet, IBAction)
**Meaning:** The two connections between Interface Builder and code. An outlet is a property that points to an interface object so code can change it, and an action is a method a control calls when the user operates it.
**Usage:** "The button does nothing because the IBAction was never connected in the storyboard."
**Related:** Interface Builder, target-action, AppKit
**Plain:** Wires between what you see in a window and the code: one lets code change an item, the other lets an item trigger code.
**Simple:** Pressing a doorbell makes the bell ring: that is an action. The wire the house uses to light up the doorbell button is an outlet.

### target-action
**Meaning:** The Cocoa mechanism where a control or menu item stores a target object and a method, and calls it when activated. With no target set, the action travels up the responder chain until an object handles it.
**Usage:** "Leave the menu item's target empty so the action goes to whichever document window is active."
**Related:** responder chain, outlet and action, menu validation
**Plain:** Each button remembers whom to tell and what to ask for when it is clicked.
**Simple:** A "Copy" request with no name on it gets passed along until someone who has something selected takes it.

### delegate (Cocoa delegate pattern)
**Meaning:** A helper object that a framework object, such as a window or table view, asks for decisions or informs about events. You implement protocol methods in it instead of subclassing the control.
**Usage:** "Set the window's delegate and return false from windowShouldClose if there are unsaved changes."
**Related:** app delegate, protocol, data source
**Plain:** An assistant object that a part of the screen consults, for example to ask whether it may close.
**Simple:** A window is about to close and asks its assistant: "Any unsaved work? Should I really?"

### NotificationCenter (NSNotification)
**Meaning:** Foundation's broadcast system inside one app process: one object posts a named notification and every registered observer receives it, without the two knowing each other. It is unrelated to the notification banners users see.
**Usage:** "Post a notification when the theme changes and let every open window redraw itself."
**Related:** observer pattern, KVO, delegate
**Plain:** A way for one part of an app to announce news that other parts can choose to listen for.
**Simple:** An announcement over the office speakers: whoever cares reacts, the rest carry on.

### KVO (key-value observing)
**Meaning:** A Cocoa mechanism for being told when a particular property of an object changes. The property must be KVO compliant, which in Swift usually means an Objective-C visible dynamic property.
**Usage:** "Observe the progress object's fraction with KVO and update the bar from there."
**Related:** NotificationCenter, Cocoa bindings, @Observable
**Plain:** Asking to be alerted whenever one specific value in the program changes.
**Simple:** Watching a single parcel's tracking page: you hear the moment its status changes, and nothing about other parcels.

### run loop (NSRunLoop, CFRunLoop)
**Meaning:** The loop on a thread that waits for input, timers and other sources and dispatches them. The main run loop drives a Mac app's events, so long work on it freezes the interface, and timers can pause during menu tracking unless scheduled in common modes.
**Usage:** "The timer stops while the menu is open, add it to the run loop in common modes."
**Related:** main thread, event loop, Timer, spinning beach ball
**Plain:** The app's endless cycle of waiting for something to happen, handling it and waiting again.
**Simple:** A store clerk serving one customer at a time: if one takes ten minutes, the line stands still.

### autorelease pool (@autoreleasepool)
**Meaning:** A scope that collects Objective-C objects marked for later release and releases them when it ends. The main run loop provides one per cycle; loops creating many temporary objects, or background threads you manage, need their own.
**Usage:** "Wrap each image in an @autoreleasepool, or memory climbs until the batch finishes."
**Related:** ARC, memory footprint, run loop
**Plain:** A basket for short-lived data that gets emptied at a set moment, which frees the memory.
**Simple:** Clearing the table after each course instead of stacking every dirty plate until dinner ends.

### Core Foundation (CF types, toll-free bridging)
**Meaning:** Apple's C library of basic types such as CFString and CFArray, used by many lower-level Mac APIs. Toll-free bridging lets certain CF types be used directly as their Foundation counterparts, with ownership rules you must state correctly.
**Usage:** "This API returns a CFString, take ownership properly when you bridge it or it leaks."
**Related:** Foundation, ARC, CFRunLoop
**Plain:** An older, lower-level set of building blocks in macOS. Some of them can be swapped directly with the newer ones.
**Simple:** One key that opens two doors: the same object works in the old room and the new one.

### Mac Catalyst
**Meaning:** Apple's technology for building a Mac version of an iPad app from the same project, using UIKit. The app can be adapted with Mac menus, window behavior and control styles, but still differs from a pure AppKit app.
**Usage:** "We turned on Mac Catalyst and got a working build, now we need real menus and keyboard shortcuts."
**Related:** UIKit, AppKit, Designed for iPad app on Mac
**Plain:** A way to turn an iPad app into a Mac app without writing it all again.
**Simple:** Turning a delivery van into a camper: the same vehicle, with a bed and a kitchen added for its new use.

### Designed for iPad app on Mac
**Meaning:** An iPad app that runs unchanged on Apple silicon Macs, offered through the Mac App Store unless the developer opts out. It needs no separate Mac build, but touch-based design can feel awkward with mouse and keyboard.
**Usage:** "Test it as a Designed for iPad app on a Mac, or opt out if the camera flow breaks there."
**Related:** Mac Catalyst, Apple silicon, Mac App Store
**Plain:** Newer Macs can run many iPad apps as they are, without the developer changing anything.
**Simple:** A tablet game appears in a window on your laptop, and your mouse stands in for your finger.

### Metal (macOS)
**Meaning:** Apple's low-level API for using the GPU for drawing and computation. Mac apps use it directly for custom rendering such as editors and visualizations, and SwiftUI and Core Animation build on it underneath.
**Usage:** "The waveform view is too slow in Core Graphics, let's draw it with Metal."
**Related:** MetalKit view, shader, GPU
**Plain:** Apple's way for programs to give work straight to the graphics chip, for fast drawing and calculations.
**Simple:** Instead of painting thousands of dots one by one, you hand the job to a team that paints them all at once.

### MetalKit view (MTKView)
**Meaning:** A view from Apple's MetalKit framework that provides a drawable surface for Metal and calls your delegate to render each frame. It can redraw continuously or only when asked, which saves energy in ordinary apps.
**Usage:** "Set the MTKView to draw on demand, we don't need sixty frames of a static chart."
**Related:** Metal, delegate, CADisplayLink
**Plain:** A ready-made area in a Mac window where graphics drawn by the graphics chip appear.
**Simple:** A canvas already set on an easel: you only do the painting, not the carpentry.

### Core Image (CIFilter)
**Meaning:** Apple's framework for image processing. You chain CIFilter objects such as blur or color adjustment, and Core Image combines them and renders the result, usually on the GPU, only when needed.
**Usage:** "Chain the exposure and blur CIFilters and render once, don't export after every step."
**Related:** Metal, CIImage, image processing
**Plain:** A built-in toolbox of photo effects that Mac apps can use.
**Simple:** Stacking colored glass in front of a lamp: you see the combined effect when the light goes through.

### AVFoundation (Mac media apps)
**Meaning:** Apple's framework for playing, capturing, editing and exporting audio and video. A Mac app uses it for a player, a recorder or a converter, and needs the user's permission before using the camera or microphone.
**Usage:** "Use an AVFoundation export session for the conversion instead of bundling another encoder."
**Related:** AVPlayer, Core Audio, camera permission
**Plain:** Apple's ready-made tools for working with sound and video in apps.
**Simple:** A screen recorder app uses it to take the picture and sound and save them as one video file.

### Core Audio (Audio Unit, AUv3)
**Meaning:** The low-level audio system of Apple platforms. Audio Units are its plugins for effects and instruments, and AUv3 packages them as app extensions that music apps can load.
**Usage:** "Ship the reverb as an AUv3 so it loads inside people's music software."
**Related:** App extension, AVFoundation, audio latency
**Plain:** The part of the Mac that handles sound at a very detailed level. An Audio Unit is a sound add-on for music programs.
**Simple:** A guitar effect pedal in software: you slot it into your recording app and the sound changes.

### Core Text
**Meaning:** Apple's low-level engine for laying out and drawing text: fonts, glyphs, lines and complex scripts. Most apps use higher-level text views, while custom editors and renderers use it for precise control.
**Usage:** "TextKit is too slow for our log viewer, so we lay out the visible lines with Core Text."
**Related:** TextKit, glyph, font fallback
**Plain:** The part of the Mac that decides where every letter goes when text is drawn.
**Simple:** A typesetter placing each letter by hand, so lines break and accents sit exactly right.

### NSEvent (event monitor)
**Meaning:** AppKit's object describing a key press, click, scroll or gesture. A local event monitor sees events headed to your app, and a global one observes events sent to other apps, which may require user permission for keyboard input.
**Usage:** "Add a local NSEvent monitor to catch Escape before the text field swallows it."
**Related:** responder chain, Input Monitoring permission, global hotkey
**Plain:** The record of something you did with mouse or keyboard. An app can also ask to watch these as they happen.
**Simple:** A popup closes when you click somewhere else, because the app noticed that click.

### NSWindow style mask (titled, closable, fullSizeContentView)
**Meaning:** The set of flags that defines a Mac window's frame and abilities: title bar, close, minimize and resize, and whether content extends under the title bar with fullSizeContentView. A borderless window has none of the title bar flags.
**Usage:** "Add fullSizeContentView to the style mask and make the title bar transparent for that edge-to-edge look."
**Related:** NSWindow, traffic light buttons, NSToolbar
**Plain:** A list of switches that says what a window looks like and what you can do with it.
**Simple:** Ordering a window with options: tick "can close", tick "can resize", leave "has a title" off.

### traffic light buttons (standardWindowButton)
**Meaning:** The red, yellow and green close, minimize and zoom buttons of a Mac window. Code reaches them with standardWindowButton to hide or move them, and custom title bars must leave room for them.
**Usage:** "Our custom header overlaps the traffic light buttons, add some left padding."
**Related:** NSWindow style mask, custom title bar, NSToolbar
**Plain:** The three colored dots in the corner of every Mac window for closing, shrinking and enlarging it.
**Simple:** If you design your own window top, leave a parking space for the three dots.

### NSToolbar (unified toolbar)
**Meaning:** AppKit's native toolbar of buttons, search fields and other items, which users can often customize. In the unified style it shares one strip with the title bar, as in many Apple apps.
**Usage:** "Use NSToolbar rather than a row of custom buttons, then overflow and customization come for free."
**Related:** NSWindow style mask, toolbar item, traffic light buttons
**Plain:** The strip of buttons at the top of a Mac window, built the standard way.
**Simple:** Shrink the window and the buttons that no longer fit move into a little overflow menu by themselves.

### NSSplitViewController (sidebar on Mac)
**Meaning:** The AppKit controller for side-by-side resizable panes. A split item marked as a sidebar gets the standard appearance, collapsing behavior and toolbar alignment users know from Finder and Mail.
**Usage:** "Make the file list a sidebar item in the NSSplitViewController and collapsing works out of the box."
**Related:** NSToolbar, NSOutlineView, NavigationSplitView
**Plain:** The standard way to give a Mac window a side list next to the main content.
**Simple:** A mail window: folders on the left, messages on the right, and a divider you can drag.

### NSCollectionView
**Meaning:** AppKit's view for showing many items in a grid or another flexible arrangement, reusing item views as you scroll. A layout object decides the placement and a data source supplies the content.
**Usage:** "The photo grid stutters, check that NSCollectionView is reusing items and we load thumbnails off the main thread."
**Related:** data source, NSTableView, virtualization
**Plain:** A Mac building block for showing lots of similar things, such as pictures, in rows and columns.
**Simple:** A contact sheet of photos that only prints the pictures you're currently looking at.

### NSAlert
**Meaning:** AppKit's standard alert dialog with a message, explanation, icon and buttons. It is usually presented as a sheet attached to the window it concerns, and can offer a "don't ask again" checkbox.
**Usage:** "Show the delete warning as an NSAlert sheet on that window, not as a floating dialog."
**Related:** sheet, modal dialog, NSOpenPanel and NSSavePanel
**Plain:** The standard Mac warning or question box.
**Simple:** "Do you want to save your changes?" sliding down from the top of the window you're closing.

### NSOpenPanel and NSSavePanel
**Meaning:** The standard Mac dialogs for choosing files to open and where to save. In a sandboxed app they run outside the app, and the user's choice grants access to exactly those files.
**Usage:** "Let the user pick the folder in an NSOpenPanel, then store a security-scoped bookmark."
**Related:** App Sandbox, security-scoped bookmark, NSAlert
**Plain:** The usual "Open" and "Save" windows. Picking a file there also gives a restricted app permission to use it.
**Simple:** A librarian fetches exactly the book you point at; you never get the key to the whole archive.

### NSPasteboard
**Meaning:** The AppKit object behind copy, paste and drag and drop. It can hold the same content in several types, such as rich text and plain text, and the receiving app takes the best one it understands.
**Usage:** "Write both HTML and plain text to the NSPasteboard so pasting into a terminal still works."
**Related:** drag and drop, Uniform Type Identifier, clipboard
**Plain:** The Mac's clipboard: the holding place for what you copy or drag.
**Simple:** You copy a table, and a spreadsheet pastes cells while a note app pastes plain words.

### NSImage (SF Symbols)
**Meaning:** NSImage is AppKit's image class, able to hold several representations for different resolutions. It can also load SF Symbols, Apple's set of icons that scale and match text weight.
**Usage:** "Use the SF Symbol for the toolbar icon, it adapts to dark mode without extra assets."
**Related:** asset catalog, template image, NSToolbar
**Plain:** How Mac apps handle pictures. SF Symbols is a large set of ready-made icons from Apple.
**Simple:** Icons that grow and thicken along with the text next to them, like letters in a font.

### asset catalog (Assets.xcassets)
**Meaning:** A folder in an Xcode project that manages images, icons and named colors, with variants for resolution or light and dark appearance. The build compiles it into an optimized file inside the app bundle.
**Usage:** "Define the accent color in the asset catalog with a dark variant instead of hardcoding it."
**Related:** application icon, app bundle, dark mode
**Plain:** An organized drawer in the project for all its pictures and colors.
**Simple:** Ask for "background color" and you get the light or dark one, depending on the user's setting.

### application icon (AppIcon, Icon Composer)
**Meaning:** The picture representing a Mac app in Finder and the Dock. It is supplied in the AppIcon set of the asset catalog or, for the newer layered design, as a file made with Apple's Icon Composer tool.
**Usage:** "Redo the application icon in Icon Composer so the layers look right on the newest macOS."
**Related:** asset catalog, Liquid Glass, Dock
**Plain:** The little picture you click to start an app.
**Simple:** A book cover: it has to be recognizable both large on a table and tiny on a shelf.

### Liquid Glass
**Meaning:** Apple's translucent interface design introduced with macOS 26 Tahoe and its sibling systems. Toolbars, sidebars and controls refract the content behind them; apps using standard components pick up much of it when built with the newer SDK, while custom controls need checking.
**Usage:** "Our custom toolbar background fights with Liquid Glass, remove it and let the system draw it."
**Related:** SwiftUI, NSToolbar, application icon
**Plain:** A newer Apple look where bars and buttons seem made of glass, showing what is behind them.
**Simple:** A frosted glass pane over a photo: you see the colors underneath shifting as you scroll.

### NSUndoManager (UndoManager)
**Meaning:** The Cocoa class that records how to reverse each action and replays it for Undo and Redo. Document apps register an inverse operation with every change, and the Edit menu and unsaved state follow from that.
**Usage:** "Register the delete with the UndoManager, or Cmd+Z will skip right past it."
**Related:** NSDocument, Edit menu, command pattern
**Plain:** The part of a Mac app that remembers your steps so you can take them back.
**Simple:** A trail of breadcrumbs: each step leaves a note on how to walk it back.

### window restoration (NSWindowRestoration)
**Meaning:** The AppKit mechanism that reopens an app's windows with their state after a quit or restart, if system settings ask for it. Each window saves identifying data, and a restoration class recreates it at next launch.
**Usage:** "The inspector window doesn't come back after reboot, it has no window restoration set up."
**Related:** NSWindow, NSDocument, application state
**Plain:** When you restart your Mac, apps can bring back the windows you had open, where you left them.
**Simple:** A desk left exactly as it was: same papers open, same positions, next morning.

### NSScreen
**Meaning:** AppKit's description of each connected display: its frame, the visible area excluding menu bar and Dock, and its scale factor. Apps use it to place windows, and the list changes when monitors are plugged in or removed.
**Usage:** "Clamp the saved window position to an NSScreen that still exists, the external monitor may be gone."
**Related:** backing scale factor, window restoration, Retina display
**Plain:** The information a Mac app gets about each screen: how big it is and where windows can go.
**Simple:** You unplug your monitor, and a good app moves its stranded window back onto the laptop screen.

### open command (macOS open)
**Meaning:** The macOS terminal command that opens files, folders, URLs and apps as if double-clicked. Options choose the app (-a), start a new instance (-n) or pass arguments (--args).
**Usage:** "Launch the build with open so it behaves like a Finder launch, not like a child of your terminal."
**Related:** Launch Services, URL scheme, app bundle
**Plain:** A typed command that does what double-clicking does.
**Simple:** Type open followed by a photo's name, and the photo appears in your usual viewer.

### window level (NSWindow.Level)
**Meaning:** The layer that decides which windows sit above which, regardless of which is active. Normal, floating, status bar and screen saver are examples, used for palettes, overlays and always-on-top windows.
**Usage:** "Set the mini player's window level to floating so it stays above the editor."
**Related:** NSWindow, collection behavior, always on top
**Plain:** A setting that says how high a window floats over the others.
**Simple:** Papers on a desk with a few trays above it: whatever is in a higher tray stays visible.

### collection behavior (NSWindow.CollectionBehavior)
**Meaning:** Flags that control how a window behaves with Spaces, full screen and Mission Control, such as appearing on all Spaces or being allowed beside a full-screen app.
**Usage:** "Add canJoinAllSpaces to the collection behavior so the timer follows the user between desktops."
**Related:** window level, Spaces, full screen mode
**Plain:** Settings that decide whether a window stays on one virtual desktop or shows up everywhere.
**Simple:** A wall clock hangs in one room; a wristwatch comes with you to every room.

### activation policy (regular, accessory, prohibited)
**Meaning:** The setting that decides how a Mac app presents itself. Regular apps appear in the Dock with a menu bar, accessory apps have no Dock icon but can show windows and take focus, and prohibited apps cannot be activated at all.
**Usage:** "Switch the menu bar utility to accessory, then the Dock icon disappears but its settings window still works."
**Related:** LSUIElement, menu bar app, Dock
**Plain:** Whether an app shows up in the row of icons at the bottom of the screen and can come to the front.
**Simple:** A shop with a sign, a side door without a sign, or a back room nobody can enter.

### applicationShouldTerminate
**Meaning:** The app delegate method AppKit calls before quitting. It can allow, cancel or delay termination; when delaying, the app must later reply to say whether it may quit. A forced kill never calls it.
**Usage:** "Return terminate later from applicationShouldTerminate while the upload finishes, then reply."
**Related:** app delegate, graceful shutdown, Force Quit
**Plain:** The Mac asks the app "may I close you now?" and the app can say yes, no or wait.
**Simple:** You press Quit during an upload, and the app asks for a moment to finish before closing.

### applicationWillFinishLaunching
**Meaning:** An app delegate method called before launch is complete and before pending open events are delivered. Apps use it to register handlers that must exist early, such as for a URL that started the app.
**Usage:** "Register the Apple event handler in applicationWillFinishLaunching, or the first deep link is lost."
**Related:** app delegate, applicationDidFinishLaunching, deep link
**Plain:** An early moment during startup where the app can get ready before anything asks it to do work.
**Simple:** Setting up the mailbox before moving in, so the first letter has somewhere to go.

### quit vs close window (macOS)
**Meaning:** On macOS closing a window and quitting an app are separate actions. Many apps keep running with no windows until the user chooses Quit, and should reopen a window when their Dock icon is clicked.
**Usage:** "Don't exit on last window close on Mac, users expect quit vs close window to behave natively."
**Related:** app delegate, Dock, close to tray, Command key conventions
**Plain:** On a Mac, the red button usually only closes the window. The app stays open until you quit it.
**Simple:** Shutting a book is not the same as leaving the library: you're still there, ready to open another.

### app menu (About, Settings, Quit menu)
**Meaning:** The bold menu named after the app, next to the Apple menu. Users expect About, Settings, Services, the Hide commands and Quit there, so ports from other systems should move those items into it.
**Usage:** "Move Preferences out of the File menu into the app menu, and call it Settings."
**Related:** menu bar, Command key conventions, Edit menu
**Plain:** The first menu at the top of the screen with the app's own name, where you find its settings and the quit command.
**Simple:** Every Mac app puts "Quit" in the same spot, like light switches beside the door.

### Command key conventions (Cmd+, and Cmd+W)
**Meaning:** The standard Mac shortcuts built on the Command key, such as Cmd+Q to quit, Cmd+W to close a window, Cmd+, for settings and Cmd+Z to undo. Cross-platform apps need to map Ctrl shortcuts to these.
**Usage:** "Cmd+, doesn't open our settings, Mac users will notice that in the first minute."
**Related:** app menu, keyboard shortcut, menu accelerator
**Plain:** The usual keyboard shortcuts on a Mac. They use the Command key where Windows mostly uses Control.
**Simple:** Like pedals in cars: drivers expect the brake in the same place, whatever the brand.

### Edit menu (Mac menu roles, copy and paste menu items)
**Meaning:** On macOS, shortcuts such as Cmd+C and Cmd+V reach the focused field through Edit menu items. Webview-based apps without that menu, often created from predefined menu roles, can find that copy and paste stop working.
**Usage:** "Paste is broken only in the Mac build, we removed the default menu and lost the Edit roles."
**Related:** responder chain, app menu, webview
**Plain:** The menu with Cut, Copy and Paste. On a Mac the keyboard shortcuts for them depend on it being there.
**Simple:** Remove the switch panel and the lamps still exist, but nothing turns them on.

### Dock menu (applicationDockMenu)
**Meaning:** The menu shown when a user right-clicks an app's Dock icon. An app can add its own entries, such as a new window or recent items, by returning a menu from applicationDockMenu.
**Usage:** "Add 'New Note' to the Dock menu so people don't have to switch to the app first."
**Related:** app delegate, Dock, jump list
**Plain:** The shortcuts that appear when you right-click an app's icon at the bottom of the screen.
**Simple:** Right-click the music app and choose "Pause" without opening its window.

### Shortcuts app actions (App Intents on Mac)
**Meaning:** Actions a Mac app exposes to Apple's Shortcuts, Spotlight and Siri through the App Intents framework. Each intent declares its parameters and what it does, so users can combine it with other apps' actions.
**Usage:** "Expose 'Export as PDF' as an App Intent and people can batch it in Shortcuts."
**Related:** App Intents, Shortcuts, AppleScript
**Plain:** Ways to let people automate an app: its features become blocks they can chain together.
**Simple:** One shortcut: take today's photos, resize them with your app, then email them.

### WidgetKit (macOS widgets)
**Meaning:** Apple's framework for widgets, built in SwiftUI, that appear on the Mac desktop or in Notification Center. The widget is an app extension that supplies a timeline of snapshots the system displays, not a continuously running view.
**Usage:** "The widget shows old numbers because we never ask WidgetKit to reload the timeline."
**Related:** App extension, app group container, SwiftUI
**Plain:** Small information tiles from an app that sit on your Mac screen, such as weather or tasks.
**Simple:** A printed timetable on the wall that gets swapped at set times, not a live camera.

### StoreKit (Mac in-app purchase)
**Meaning:** Apple's framework for selling purchases and subscriptions inside apps. Mac App Store apps use it to list products, buy them, verify transactions and restore previous purchases.
**Usage:** "The Mac App Store build uses StoreKit, the direct download keeps our own license keys."
**Related:** Mac App Store, receipt validation, license key
**Plain:** The tool that lets a Mac app from Apple's store sell upgrades or subscriptions inside the app.
**Simple:** The checkout counter inside the app, run by Apple, where you buy the "Pro" version.

### NetworkExtension (VPN and filter apps)
**Meaning:** Apple's framework for apps that provide VPN tunnels, proxies, DNS settings or content filters. It requires specific entitlements and user approval, and on the Mac often runs as an app or system extension.
**Usage:** "Our VPN client needs the NetworkExtension entitlement, the old kernel extension approach is out."
**Related:** system extension, entitlement, kernel extension
**Plain:** The official way for a Mac app to steer or filter internet traffic, for example as a VPN (a private tunnel).
**Simple:** A checkpoint your traffic passes, set up only after you agree to it.

### IOKit
**Meaning:** Apple's framework for communicating with hardware drivers and devices. Mac apps use it to find USB or HID devices, read power and battery information and create power assertions that delay sleep.
**Usage:** "Use IOKit to get notified when our USB dongle is plugged in."
**Related:** DriverKit, caffeinate, hidapi
**Plain:** A part of macOS that lets programs talk to the machine's hardware and plugged-in gadgets.
**Simple:** A switchboard: ask it for the connected devices, and it puts you through to the right one.

### Hypervisor framework (Virtualization framework)
**Meaning:** Two Apple frameworks for virtual machines. Hypervisor gives low-level access to the CPU's virtualization support, while Virtualization is a higher-level API that sets up Linux or macOS guests with virtual disks, network and display.
**Usage:** "Use the Virtualization framework for the Linux sandbox, we don't need to write a machine emulator."
**Related:** virtual machine, entitlement, Apple silicon
**Plain:** Apple's built-in tools for running a computer inside your computer.
**Simple:** A Linux system running in a window on your Mac, as if it were just another app.

### Endpoint Security (Mac security client)
**Meaning:** Apple's C API for security products to observe, and in some cases block, system events such as process launches and file access. Using it requires a special entitlement from Apple, and it usually runs as a system extension.
**Usage:** "The antivirus vendor moved from a kernel extension to Endpoint Security."
**Related:** system extension, entitlement, Full Disk Access
**Plain:** The official channel for Mac security software to watch what programs are doing.
**Simple:** A security guard who may see who enters and stop some, but only with a badge issued by Apple.

### FileManager (NSFileManager)
**Meaning:** The Foundation class for creating, moving, copying and deleting files and for finding standard folders such as Application Support and Caches. It returns correct paths for both sandboxed and non-sandboxed apps.
**Usage:** "Ask FileManager for the Application Support URL instead of building the path from the home folder."
**Related:** Application Support folder, App Sandbox, URL
**Plain:** The Mac's standard helper for handling files and folders from within an app.
**Simple:** Ask it where the app's storage drawer is, rather than guessing which cupboard it's in.

### app group container (Group Containers)
**Meaning:** A folder under the user's Library that apps and extensions from the same developer team can share, granted by an app group entitlement. It is how a sandboxed app and its widget or helper exchange data.
**Usage:** "The widget can't see the data because it's still in the app's private container, move it to the app group."
**Related:** App Sandbox, App extension, entitlement, WidgetKit
**Plain:** A shared folder that an app and its companion pieces are all allowed to use.
**Simple:** A shared shelf between roommates, while each still has a private room.

### App extension (.appex on Mac)
**Meaning:** A separate bundle inside an app, ending in .appex, that the system loads to add a feature elsewhere, such as a share action, widget or Quick Look preview. It runs in its own sandboxed process with limited memory and lifetime.
**Usage:** "The share sheet entry is an appex, so debug that process, not the main app."
**Related:** app bundle, app group container, XPC, WidgetKit
**Plain:** A small add-on that comes with an app and lets one of its features appear in other places on the Mac.
**Simple:** Installing a photo app also adds a "Send to this app" button in other apps' share menus.

### Safari Web Extension
**Meaning:** A Safari browser extension built with the common WebExtensions APIs and shipped inside a Mac app. The user installs the app and then enables the extension in Safari's settings, and it can message its native app.
**Usage:** "We converted the Chrome extension into a Safari Web Extension and wrapped it in a small Mac app."
**Related:** App extension, native messaging host, WebExtensions
**Plain:** An add-on for Apple's web browser that arrives as part of a normal Mac app.
**Simple:** A password app installs, and with one switch it can also fill in forms in your browser.

### NSAppleEventsUsageDescription
**Meaning:** The Info.plist key holding the text shown when an app asks permission to control another app with Apple events. Without it the request fails, and hardened runtime apps also need the matching automation entitlement.
**Usage:** "Our AppleScript silently does nothing, add NSAppleEventsUsageDescription and the entitlement."
**Related:** Apple events, Info.plist, hardened runtime, TCC
**Plain:** The sentence that explains to the user why one app wants to operate another.
**Simple:** "This app wants to control your mail program to create a draft." You press Allow or Don't Allow.

### local network permission (macOS Sequoia)
**Meaning:** The consent macOS has required since Sequoia before an app may discover or contact devices on the local network. If refused, connections to printers, servers or other LAN devices fail, often with unclear errors.
**Usage:** "Discovery finds nothing on Sequoia, check that the local network permission wasn't denied."
**Related:** local network, Bonjour, privacy prompt
**Plain:** The Mac asks before letting an app look for other devices in your home or office network.
**Simple:** The app can't find your speaker until you answer "Allow" to the question about your network.

### Input Monitoring permission
**Meaning:** The macOS privacy setting that an app needs to read keyboard input while other apps are in front, for example through an event tap or HID access. The user grants it in Privacy & Security.
**Usage:** "The text expander gets no key events until Input Monitoring is switched on."
**Related:** Accessibility permission, event tap, global hotkey, TCC
**Plain:** Consent to let an app notice what you type even when you're using a different app.
**Simple:** Someone may only read over your shoulder if you've clearly said it's fine.

### app management permission (App Management)
**Meaning:** The macOS privacy control that an app needs to modify or delete other apps installed on the Mac, with exceptions for software signed by the same developer team or explicitly allowed by the app. Updaters and cleanup tools run into it.
**Usage:** "The updater fails because the helper is signed by a different team and hits App Management."
**Related:** TCC, code signing, updater
**Plain:** The Mac only lets one app change or remove another if you allow it.
**Simple:** A cleaner may clean your apartment but needs your okay before throwing away your neighbor's parcel.

### damaged and can't be opened
**Meaning:** A Gatekeeper message that usually means a downloaded, quarantined app fails its signature check: it is unsigned on Apple silicon, was altered after signing or was packaged wrongly. Proper signing and notarization prevents it.
**Usage:** "Users get 'damaged and can't be opened' because the zip step broke the signature."
**Related:** Gatekeeper, notarization, quarantine attribute, code signing
**Plain:** The Mac refuses to open a downloaded app because its seal doesn't check out. The file often isn't actually broken.
**Simple:** A parcel with a torn security seal gets rejected, even if the contents are fine.

### unidentified developer warning
**Meaning:** The Gatekeeper warning for an app that is not signed with a Developer ID and notarized. The system blocks the normal launch, and the user must deliberately approve it in Privacy & Security settings.
**Usage:** "Get a Developer ID certificate and notarize, so nobody sees the unidentified developer warning."
**Related:** Gatekeeper, Developer ID, notarization
**Plain:** A warning that the Mac can't confirm who made an app, so it won't just open it.
**Simple:** A stranger at the door without ID: you'd have to decide on purpose to let them in.

### xcode-select (Command Line Tools)
**Meaning:** A command that shows or switches which developer tools macOS uses, and installs Apple's Command Line Tools with xcode-select --install. Those provide compilers, headers and git without the full Xcode.
**Usage:** "The native module won't build, run xcode-select --install first."
**Related:** Xcode, xcodebuild, clang
**Plain:** A small command for installing or choosing Apple's basic programming tools.
**Simple:** Before you can build anything, you fetch the toolbox, and this tells the Mac which toolbox to use.

### xcodebuild (archive and export)
**Meaning:** The command-line interface to Xcode's build system. In release pipelines, its archive action creates an .xcarchive and -exportArchive turns that into a signed app or package for distribution.
**Usage:** "CI runs xcodebuild archive, then exports with the Developer ID options and notarizes."
**Related:** Xcode, notarization, code signing, continuous integration
**Plain:** A way to build and package an Apple app by typing commands, so a machine can do it automatically.
**Simple:** The same steps you'd click through in the editor, written as a recipe a build server follows every time.

### provisioning profile (Mac)
**Meaning:** A file from Apple that ties an app ID and signing certificates to the restricted entitlements the app may use. Mac apps need one for capabilities such as push notifications or iCloud; simple directly distributed apps often need none.
**Usage:** "The app is killed at launch because the entitlement isn't in the embedded provisioning profile."
**Related:** entitlement, code signing, Developer ID, App ID
**Plain:** A permission slip from Apple saying which special features a signed app is allowed to use.
**Simple:** A festival wristband: your ticket proves who you are, the band says which areas you may enter.

### Swift Package Manager (SPM, SwiftPM)
**Meaning:** Swift's built-in tool for declaring and fetching library dependencies, integrated into Xcode. A package is described in Package.swift and referenced by source repository and version.
**Usage:** "Add the updater library through Swift Package Manager and pin the version."
**Related:** Package.swift, CocoaPods and Carthage, XCFramework
**Plain:** The tool that downloads other people's ready-made code into your Swift project.
**Simple:** A shopping list of parts: the tool reads it and brings the right versions to your workbench.

### CocoaPods and Carthage (legacy Mac dependencies)
**Meaning:** Older dependency managers for Apple projects. CocoaPods generates a workspace that integrates libraries, and Carthage builds frameworks you add yourself. Existing apps still use them, but new work usually chooses Swift Package Manager.
**Usage:** "Moving off CocoaPods to SwiftPM is on the list, two libraries are blocking it."
**Related:** Swift Package Manager, XCFramework, Podfile
**Plain:** Earlier tools for adding other people's code to a Mac app, still found in older projects.
**Simple:** An old filing system in an office: it still works, but new files go into the new one.

### XCFramework
**Meaning:** A bundle format that packs builds of one library for several Apple platforms and architectures, with headers or module interfaces. Xcode picks the right slice when building, which suits shipping closed-source binaries.
**Usage:** "Ask the vendor for an XCFramework, the old fat binary doesn't work on Apple silicon simulators."
**Related:** universal binary, Swift Package Manager, framework bundle
**Plain:** One package holding versions of the same code library for different Apple devices.
**Simple:** A travel adapter kit: one box, and you take out the plug that fits where you are.

### install_name_tool
**Meaning:** A command that edits the library paths recorded inside Mach-O files: a library's install name, references to dependencies and run-path entries. Used when bundling third-party libraries into an app, after which the file must be signed again.
**Usage:** "The dylib still points at the build machine, fix it with install_name_tool and re-sign."
**Related:** Mach-O, otool, RPATH, dylib
**Plain:** A tool that changes where a Mac program looks for the pieces of code it needs.
**Simple:** Correcting the address on a label so the program looks inside its own box, not on your desk.

### @Observable (ObservableObject, SwiftUI state)
**Meaning:** Ways to tell SwiftUI which data to watch. The @Observable macro tracks the properties a view actually reads, while the older ObservableObject protocol publishes changes through @Published properties. Either makes affected views redraw when values change.
**Usage:** "Switch the model to @Observable, right now every tiny change redraws the whole sidebar."
**Related:** @State and @Binding, SwiftUI, data binding
**Plain:** A label on your app's data saying: when this changes, update what's on screen.
**Simple:** A scoreboard wired to the referee's notes: change the score there and the board updates itself.

### @State and @Binding
**Meaning:** SwiftUI property wrappers for view data. @State stores a value that a view owns and keeps across redraws, and @Binding gives a child view read and write access to a value owned elsewhere.
**Usage:** "Keep the toggle as @State in the parent and pass a @Binding down to the row."
**Related:** @Observable, SwiftUI, @AppStorage
**Plain:** One marks a value a part of the screen keeps for itself, the other lets another part change that same value.
**Simple:** The parent owns the lamp; the child gets a switch wired to that lamp, not a second lamp.

### @AppStorage
**Meaning:** A SwiftUI property wrapper that reads and writes a value in user defaults and updates the view when it changes. It suits small preferences, not large data or secrets.
**Usage:** "Bind the 'show line numbers' checkbox to @AppStorage and it's remembered for free."
**Related:** UserDefaults, @State and @Binding, Settings scene
**Plain:** A shortcut that makes a setting stick, so the app remembers it after you quit.
**Simple:** You tick "dark theme", close the app, and it's still dark tomorrow.

### SwiftUI commands (CommandMenu)
**Meaning:** The SwiftUI way to customize the Mac menu bar: the commands modifier on a scene, with CommandMenu for new menus and CommandGroup to add to or replace standard items, each with optional keyboard shortcuts.
**Usage:** "Add a CommandMenu called Playback and give Play the space bar."
**Related:** app menu, keyboardShortcut, SwiftUI scenes
**Plain:** How apps written with Apple's newer interface toolkit add their own items to the menus at the top of the screen.
**Simple:** Adding a new section to a restaurant's printed menu, with a quick order number for each dish.

### openWindow (SwiftUI environment action)
**Meaning:** An action a SwiftUI view reads from the environment to open a window declared as a scene, identified by an ID or by the type of value to show. An existing matching window is usually brought forward.
**Usage:** "Call openWindow with the document ID instead of creating an NSWindow by hand."
**Related:** SwiftUI scenes, WindowGroup, SwiftUI commands
**Plain:** The instruction a newer-style Mac app uses to open one of its windows.
**Simple:** Click "About" and the app opens that window; click again and the same one comes to the front.

### CVDisplayLink (CADisplayLink on Mac)
**Meaning:** Callbacks synchronized to a display's refresh, used to draw animation frames at the right moment. CVDisplayLink is the older Core Video API, now deprecated; current Mac code can get a CADisplayLink from a view, window or screen.
**Usage:** "Drive the animation from a display link, a repeating timer drifts and drops frames."
**Related:** frame pacing, MetalKit view, refresh rate, NSScreen
**Plain:** A signal that tells the app "the screen is about to update, draw the next picture now".
**Simple:** A drummer keeping time for the animation, one beat for every screen refresh.

### CGWindowList (window list API)
**Meaning:** A Core Graphics function family that lists on-screen windows with their owner, position and layer. Reading window titles or contents of other apps needs Screen Recording permission, and capturing images has moved to ScreenCaptureKit.
**Usage:** "Use the window list to find which windows overlap our capture area."
**Related:** ScreenCaptureKit, Screen Recording permission, AXUIElement
**Plain:** A way for an app to ask which windows are currently open and where they are.
**Simple:** A seating chart of the screen: who sits where and who is in front.

### AXUIElement
**Meaning:** The macOS accessibility API object representing an interface element of any app. With Accessibility permission, tools use it to read titles and text, press buttons or move and resize other apps' windows.
**Usage:** "The window manager moves windows by setting the position attribute on their AXUIElement."
**Related:** Accessibility permission, CGWindowList, UI automation
**Plain:** A handle on a button or window of another app, made for assistive tools and also used for automation.
**Simple:** A window snapping tool grabs your browser window and places it on the left half for you.

### Carbon (RegisterEventHotKey)
**Meaning:** Apple's old C-based Mac API, mostly deprecated. Its RegisterEventHotKey function is still widely used to register system-wide keyboard shortcuts, because it works without accessibility or input monitoring permission.
**Usage:** "For the global shortcut we still call Carbon's RegisterEventHotKey through a small wrapper."
**Related:** global hotkey, AppKit, NSEvent
**Plain:** An old Mac programming toolkit. One small part of it is still used to make a keyboard shortcut work everywhere.
**Simple:** An old tool at the back of the drawer that still does one job better than the new ones.

### macOS version names (Sequoia, Tahoe)
**Meaning:** Apple's marketing names for macOS releases, each matching a major version number, for example Sequoia is 15, Tahoe is 26 and Golden Gate is 27. Code and deployment targets use the numbers, while users often report the names.
**Usage:** "The user says Sequoia, so that's macOS 15, and our minimum target covers it."
**Related:** deployment target, availability check, SDK
**Plain:** Each yearly Mac system gets a name as well as a number. Developers translate between the two.
**Simple:** Like storms with names: people remember the name, the records need the number.

### arch command (arch -x86_64)
**Meaning:** A macOS command that runs a program using a chosen architecture from a universal binary. On Apple silicon, arch -x86_64 starts the Intel version under Rosetta, which is handy for testing that half.
**Usage:** "Run it with arch -x86_64 to see if the crash also happens in the Intel slice."
**Related:** universal binary, Rosetta 2, Apple silicon
**Plain:** A command that picks which of two built-in versions of a Mac program runs.
**Simple:** A film disc with two language tracks: you choose which one plays, here to check the other one works.

### caffeinate (IOPMAssertion)
**Meaning:** caffeinate is a macOS command that prevents sleep while it or a given command runs. Apps do the same from code with IOPMAssertion or ProcessInfo activity APIs, and should release it when the work ends.
**Usage:** "Prefix the long build with caffeinate -i so the Mac doesn't nod off."
**Related:** App Nap, IOKit, power events
**Plain:** Ways to keep a Mac awake until a task is done.
**Simple:** A cup of coffee for your computer: it stays up until the download finishes, then rests.

### plutil (PlistBuddy)
**Meaning:** Command-line tools for property list files. plutil checks syntax and converts between XML, binary and JSON formats, and PlistBuddy reads and edits individual keys, which is common in build scripts.
**Usage:** "Bump the version in Info.plist with PlistBuddy, then run plutil -lint on it."
**Related:** property list, Info.plist, defaults command
**Plain:** Two tools that check and change the settings files Mac apps use.
**Simple:** One proofreads the form and can reformat it, the other changes a single field on it.

### mdls and mdfind
**Meaning:** Terminal access to Spotlight. mdls lists the metadata attributes of a file, and mdfind searches the Spotlight index by text or attribute, for example to locate an app by its bundle identifier.
**Usage:** "Use mdfind with the bundle ID to see how many copies of our app are lying around."
**Related:** Spotlight, Uniform Type Identifier, bundle identifier
**Plain:** Two commands: one shows the hidden facts about a file, the other searches the Mac quickly.
**Simple:** One reads the label on a jar, the other finds every jar with that label.

### Intel Mac support (x86_64 Mac phase-out)
**Meaning:** The decision how long an app keeps building and testing for Intel Macs now that new macOS versions, starting with macOS 27, run only on Apple silicon. It depends on your users' hardware, the minimum macOS version and how much the second architecture costs to maintain.
**Usage:** "Check how many users are still on Intel before we drop Intel Mac support."
**Related:** universal binary, Rosetta 2, deployment target, Apple silicon
**Plain:** Choosing when to stop making an app work on older Macs with Intel processors.
**Simple:** A shop deciding how long to stock spare parts for an older model that some customers still own.
