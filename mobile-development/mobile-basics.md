# Mobile basics

Basic words every mobile developer meets.

### app (mobile app)
**Meaning:** A program installed on a phone or tablet, usually from a store, that runs in the system's sandbox with its own icon, storage and permissions. The system decides when it may run, use hardware or be removed from memory.
**Usage:** "Is this going to be a real app, or is a website enough for what they need?"
**Related:** app store, app sandbox, application package, mobile web vs native app
**Plain:** A program you put on your phone to do something, such as chatting or checking the bus times.
**Simple:** The weather icon you tap each morning opens an app that lives on your phone and fetches today's forecast.

### mobile development
**Meaning:** Building software for phones, tablets, watches and similar devices. It deals with touch input, small screens, limited battery, unreliable networks, many device types and the rules of app stores.
**Usage:** "Coming from web, the hardest part of mobile development was learning that the system can kill your app anytime."
**Related:** native app, cross-platform framework, app store review, app lifecycle
**Plain:** The work of making apps for phones and tablets.
**Simple:** Like designing furniture for a camper van instead of a house: everything has to be compact, save power and still work on a bumpy road.

### Android operating system (Android OS)
**Meaning:** Google's Linux-based operating system, used on phones, tablets, TVs, watches and cars by many manufacturers. App developers have to cope with different screen sizes, hardware, OS versions and vendor changes.
**Usage:** "It works on my Pixel, but this vendor's Android kills our background service."
**Related:** API level, Android SDK, Google Play, device fragmentation
**Plain:** The software that runs many phones from many different companies, and the base that their apps are built on.
**Simple:** Like one recipe cooked by many bakers: the cake is recognizably the same, but each adds their own twist.

### iOS platform (iPhone operating system)
**Meaning:** Apple's operating system for iPhone, together with its frameworks, design rules and distribution rules. Apps are usually written in Swift with SwiftUI or UIKit, built with Xcode and installed mainly through the App Store.
**Usage:** "We're launching on the iOS platform first and doing Android next quarter."
**Related:** Swift, Xcode, App Store, SwiftUI
**Plain:** The software that runs iPhones. People who make iPhone apps follow Apple's tools and rules.
**Simple:** Like a shopping mall with one owner, who decides how stores may look and checks each one before it opens.

### iPadOS
**Meaning:** Apple's operating system for the iPad, closely related to iOS but with resizable and side-by-side windows, pointer and keyboard support, Apple Pencil input and room for larger layouts. Apps need to adapt their layout to window sizes that change while running.
**Usage:** "On iPadOS the window can be any width, so stop checking whether the device is an iPad."
**Related:** size classes, multitasking, UIKit, Apple Pencil
**Plain:** The iPad's version of the iPhone software, with extra ways to use the bigger screen.
**Simple:** Like the same tool set laid out on a large workbench: you can keep two jobs side by side.

### mobile operating system
**Meaning:** The system software of a phone or tablet that manages apps, memory, battery, permissions and hardware such as the camera and radios. Unlike desktop systems, it freely suspends or kills background apps to save power and memory.
**Usage:** "You can't just keep a timer running forever, the mobile operating system will suspend you."
**Related:** Android, iOS, app lifecycle, app sandbox
**Plain:** The main software that makes a phone work and decides what each app is allowed to do.
**Simple:** Like a strict landlord who switches off the lights in rooms nobody is using, to keep the electricity bill down.

### install, update and uninstall
**Meaning:** The life of an app on a device. Installing adds the package and an empty data area, updating replaces the code but keeps the data, and uninstalling removes both. Backups, cloud sync or, on iOS, Keychain items can survive a removal.
**Usage:** "Test install, update and uninstall, the migration bug only shows up when you upgrade over the old version."
**Related:** app update, data migration, app sandbox, auto backup
**Plain:** Adding an app, getting a newer version and removing it. Your saved things stay through updates but usually go when you delete the app.
**Simple:** Like a tenant moving in, having the apartment repainted with furniture still inside, and finally moving out with everything.

### app update
**Meaning:** A new version of an app that replaces the installed one while its data stays on the device. Code must still read what older versions saved, and since users update at different times, the server has to support several versions at once.
**Usage:** "Don't remove that endpoint yet, plenty of people haven't installed the app update."
**Related:** data migration, version number, forced update, staged rollout
**Plain:** A newer copy of an app that fixes or adds things without wiping your information.
**Simple:** Like a new edition of a planner that keeps all your old notes. The notes still have to fit the new pages.

### app icon
**Meaning:** The small image that represents an app on the home screen, in the store and in settings. Each platform has its own sizes, shapes and layering rules, such as Android's adaptive icons with separate foreground and background.
**Usage:** "The logo gets cut off by the round mask, redo the app icon with more padding."
**Related:** adaptive icon, asset catalog, launch screen, store listing
**Plain:** The little picture you tap to open an app.
**Simple:** Like the sign above a shop door: small, but it's how people find you among all the others.

### home screen and launcher
**Meaning:** The home screen is the starting area of a phone, holding app icons and widgets. On Android it is drawn by a launcher app that users can replace, and an app appears there through an activity that declares the launcher intent filter.
**Usage:** "The icon is missing because no activity has the launcher intent filter."
**Related:** intent filter, app widget, app shortcut, app icon
**Plain:** The main screen with your app pictures. On Android, the program that draws it is called a launcher and can be swapped.
**Simple:** Like the top of your desk, where you put the things you reach for most. A different launcher is a different desk.

### app switcher (recents screen)
**Meaning:** The overview of recently used apps, from which users jump between them or swipe one away. A card there does not prove the app is still running, and what swiping does to background work differs between platforms and vendors.
**Usage:** "Swipe it away from the app switcher and check whether the upload still finishes."
**Related:** app lifecycle, force quit, process death, app switcher privacy screen
**Plain:** The screen showing small previews of apps you used lately, so you can hop back to one or close it.
**Simple:** Like a stack of open magazines on the table: some you're still reading, others are just lying there with the page marked.

### foreground and background
**Meaning:** An app in the foreground is visible and being used. In the background it is hidden, and the system restricts its CPU, network and sensor use and may suspend or kill it. Long work needs approved mechanisms to continue there.
**Usage:** "The music stops as soon as it goes to the background, we never set up the audio background mode."
**Related:** app lifecycle, background execution, foreground service, process death
**Plain:** Foreground means the app is on your screen now. Background means it's out of sight and allowed to do very little.
**Simple:** When you switch from a game to a phone call, the game waits in the background and may be closed to free memory.

### cold, warm and hot start
**Meaning:** The three ways an app opens. A cold start creates the process from nothing, a warm start reuses the process but rebuilds the screen, and a hot start just brings an existing screen back. Cold starts are the slowest and the main target for tuning.
**Usage:** "Measure cold start, not hot start, otherwise the numbers look way better than what new users see."
**Related:** startup time, splash screen, lazy initialization, process death
**Plain:** How long an app takes to open depends on how much of it the phone still has ready.
**Simple:** A car engine after a freezing night, after a short errand or still idling: each takes less effort to get going.

### force quit (force stop)
**Meaning:** The user ending an app on purpose. Android's force stop halts the process and cancels scheduled work until the app is opened again, and on iOS swiping an app away stops most background launches. Apps must not rely on running afterwards.
**Usage:** "They force stopped it, that's why the reminders never fired."
**Related:** app switcher (recents screen), background execution, push notification, WorkManager
**Plain:** Shutting an app down completely. Afterwards it may not be able to remind you or fetch news until you open it again.
**Simple:** Like sending an assistant home for the day: they won't handle anything for you until you call them back in.

### state (app state)
**Meaning:** The data that describes what an app currently shows and knows, such as the signed-in user, form input or the selected tab. Developers decide which parts live only in memory and which must be saved to survive rotation, navigation or process death.
**Usage:** "The form clears when you rotate, that state needs to move into the ViewModel or saved state."
**Related:** state management, ViewModel, state restoration, single source of truth
**Plain:** Everything the app is remembering right now, like what you typed or which page you're on.
**Simple:** A half-filled form is state. If the app forgets it when you answer a call, you have to type it all again.

### session (user session)
**Meaning:** Either one stretch of app use, usually ended after some time in the background, which analytics counts, or the period during which a user stays signed in, held by tokens. Mobile sign-in sessions often last weeks, so expiry and remote sign-out need handling.
**Usage:** "The user session expired overnight, refresh the token instead of dumping them on the login screen."
**Related:** refresh token, analytics event, authentication, app lifecycle
**Plain:** A single visit to an app, or the time you stay logged in without typing your password again.
**Simple:** A wristband at a festival: you stay admitted while it's valid, however often you step out and come back.

### event (UI event)
**Meaning:** Something the app reacts to, such as a tap, swipe, key press or system message, delivered to the code that handles it. In UI architectures it often means a user action sent to the view model, and in analytics a tracked action.
**Usage:** "Send a single event to the ViewModel when the button is tapped and let it decide what to do."
**Related:** event loop, gesture recognizer, callback, unidirectional data flow
**Plain:** Anything that happens that the app should respond to, like you touching the screen.
**Simple:** A doorbell ringing is an event: nothing happens until someone rings, and then somebody answers.

### event loop (main loop)
**Meaning:** The loop on the main thread that takes the next touch, timer or posted task from a queue, handles it and waits for more. Android calls its parts Looper and MessageQueue, and Apple platforms call it the run loop. A slow task delays everything queued behind it.
**Usage:** "That parsing sits on the main loop, so taps just pile up until it's done."
**Related:** run loop, Looper and Handler, main thread, frame drop
**Plain:** The app's constant cycle of "what happened next?", handling one thing at a time, such as a tap or a redraw.
**Simple:** A single receptionist working through a line of visitors. One long conversation makes everyone behind wait.

### thread
**Meaning:** A separate line of execution inside an app's process. Mobile apps have one main thread that draws and updates the UI, and other threads for network, disk and heavy computation. Only the main thread should touch views.
**Usage:** "Which thread is this callback on? If it's not main, you can't update the label here."
**Related:** main thread, coroutine, Grand Central Dispatch (GCD), thread pool
**Plain:** One worker inside an app that follows instructions step by step. An app has several, and one of them is in charge of the screen.
**Simple:** In a theater, only the performer on stage faces the audience, while helpers prepare props elsewhere and hand them over.

### multithreading (background threads)
**Meaning:** Doing slow work such as network calls, database access or image decoding off the main thread, then handing the result back to update the screen. Developers usually do this with Kotlin coroutines, Swift concurrency or dispatch queues rather than creating raw threads.
**Usage:** "Decode the photos on a background thread and only set the image on main, that'll fix the stutter."
**Related:** main thread, Kotlin coroutines, async/await, Grand Central Dispatch (GCD)
**Plain:** The app does several jobs at once, so the screen keeps responding while slow things happen behind the scenes.
**Simple:** You keep scrolling your chat while a photo is still downloading, because another worker is handling the download.

### blocking the main thread
**Meaning:** Running slow work on the thread that draws the screen and handles input, so touches and animations freeze until it finishes. Short blocks cause dropped frames, long ones an ANR on Android or a hang report or watchdog kill on iOS.
**Usage:** "You're blocking the main thread with that file read, move it to a background dispatcher."
**Related:** ANR (Application Not Responding), frame drop, StrictMode, coroutine dispatcher
**Plain:** The part of the app that listens to your finger is busy with something else, so the app seems stuck.
**Simple:** The only cashier walks off to count stock in the back, and the line just stands there until they return.

### concurrency (mobile concurrency)
**Meaning:** Managing tasks whose lifetimes overlap, such as downloads, database writes and screen updates. On mobile this mostly means structured tools like coroutines or Swift tasks that tie work to a screen, cancel it when the user leaves and keep shared data safe.
**Usage:** "Our concurrency is messy, requests keep running after the screen is gone."
**Related:** structured concurrency, coroutine scope, async/await, actor
**Plain:** Handling several ongoing jobs during the same period without them tripping over each other.
**Simple:** A parent cooking, answering the door and watching a child: switching between jobs and dropping one that's no longer needed.

### asynchronous code (async)
**Meaning:** Code that starts an operation and continues when the result arrives, without blocking the waiting thread. In apps it appears as suspend functions in Kotlin, async/await in Swift and Dart, and callbacks in older APIs. The screen may have changed by the time the result comes back.
**Usage:** "That call is async, so the list is still empty on the very next line."
**Related:** async/await, callback, suspend function, Future
**Plain:** The app asks for something and carries on with other things until the answer shows up.
**Simple:** You order at a café, get a buzzer and sit down to read until it goes off, instead of standing at the counter.

### callback
**Meaning:** A function you hand to the system or a library to be called later, when a tap happens, a download ends or a sensor delivers a value. In mobile code, check which thread it arrives on and whether the screen still exists.
**Usage:** "The location callback fires after the view is destroyed, unregister it in onStop."
**Related:** listener, delegate, closure, async/await
**Plain:** Instructions you leave behind saying "when this happens, do that".
**Simple:** You leave your number with a repair shop so they can call when your bike is ready.

### race condition
**Meaning:** A bug where the outcome depends on the order in which overlapping tasks finish. In apps a typical case is an old search response arriving after a newer one and overwriting the screen. Cancelling stale work or serializing access to the state prevents it.
**Usage:** "Type fast and you get results for the old query, classic race condition between the two requests."
**Related:** request cancellation, mutex, actor, Thread Sanitizer and Address Sanitizer
**Plain:** Two jobs finish in an unexpected order, and the app ends up showing or saving the wrong thing.
**Simple:** You send a friend "meet at five" and then "make it six". If the messages arrive swapped, they show up an hour early.

### deadlock
**Meaning:** Two or more tasks each waiting for something the other holds, so none can continue. In apps it often happens when code blocks the main thread while waiting for work that itself needs the main thread, which freezes the screen for good.
**Usage:** "Calling DispatchQueue.main.sync from the main thread is an instant deadlock."
**Related:** mutex, dispatch queue, ANR (Application Not Responding), hang
**Plain:** Everyone is waiting for someone else to go first, so nothing ever happens and the app stays stuck.
**Simple:** Two people meet in a narrow doorway, and each politely refuses to move until the other has gone through.

### queue (work queue)
**Meaning:** An ordered list of tasks waiting to be run, such as blocks on a dispatch queue, pending uploads or messages for the main thread. A serial queue runs one at a time, and a persistent one keeps unsent changes until the network returns.
**Usage:** "Put offline edits in a work queue and flush it when we're back online."
**Related:** dispatch queue, serial queue, WorkManager, offline mode
**Plain:** A waiting line for jobs, so they get done in order and none are forgotten.
**Simple:** Letters you write on a flight wait in a pile and all get mailed once you land.

### cache (app cache)
**Meaning:** Copies of images, responses and computed data kept in memory or in the app's cache folder so screens load faster and partly work offline. The system may delete cached files when space runs low, so nothing important belongs there.
**Usage:** "Keep thumbnails in the app cache, but the user's drafts need to go somewhere permanent."
**Related:** image caching, cache invalidation, offline mode, file storage in apps
**Plain:** A stash of things the app already fetched, so it doesn't have to fetch them again. It can be thrown away safely.
**Simple:** Keeping a few snacks in your bag saves a trip to the shop, and nothing is lost if someone empties it.

### clear cache and clear data
**Meaning:** Two buttons in Android's app settings. Clear cache removes temporary files the app can recreate, while clear data (or clear storage) wipes everything it saved, including settings, databases and logins, leaving it like a fresh install.
**Usage:** "Try clear data and log in again, I want to see if the bug survives a clean start."
**Related:** app cache, SharedPreferences, local database, uninstall
**Plain:** One button empties temporary files. The other erases everything the app remembers about you.
**Simple:** Emptying the wastebasket on your desk versus clearing out the whole desk, including your notebooks.

### latency (mobile latency)
**Meaning:** The delay between asking for something and starting to get the answer. On phone networks it can be high and uneven, especially when the radio wakes from idle, so apps cut round trips, show cached data and give instant feedback on taps.
**Usage:** "Latency on cellular kills us, that screen makes five requests one after another."
**Related:** round trip, optimistic update, prefetching, HTTP/2
**Plain:** The waiting time before a reply starts to arrive. On a phone it can be long, and you notice it after every tap.
**Simple:** Talking to someone over a long-distance radio: each question takes a moment to get there and back, however short it is.

### memory leak
**Meaning:** Memory that stays held after it is no longer needed, typically a closed screen still referenced by a listener, static field or strong closure capture. It builds up as the user navigates until the system kills the app for using too much.
**Usage:** "Every time you open and close that screen memory climbs, something is holding on to the activity."
**Related:** retain cycle, weak reference, LeakCanary, OutOfMemoryError
**Plain:** The app forgets to throw away things it has finished with, slowly filling the phone's short-term memory.
**Simple:** Taking a new plate for every snack and never washing or returning any, until there's no room left on the table.

### crash
**Meaning:** The app closing unexpectedly because of an unhandled exception, an invalid memory access or the system ending it. Teams find crashes through reporting tools that collect stack traces from users' devices, and store visibility can suffer if crash rates are high.
**Usage:** "The new release has a crash on startup for older phones, halt the rollout."
**Related:** crash report, stack trace, symbolication, staged rollout
**Plain:** The app suddenly shuts down while you're using it because something went wrong inside it.
**Simple:** You tap "pay" and the screen jumps back to your home screen, with whatever you'd typed gone.

### freeze (app hang)
**Meaning:** A period in which the app stops reacting to touches and redrawing, usually because the main thread is busy or waiting. Android may show an "app isn't responding" dialog, and Apple's tools report it as a hang.
**Usage:** "It's not crashing, it's an app hang of a few seconds when opening the history."
**Related:** ANR (Application Not Responding), main thread, hang rate, Instruments
**Plain:** The app is still on screen but ignores you for a while.
**Simple:** You keep tapping a button and nothing moves, like talking to someone who is deep in a phone call.

### bug report
**Meaning:** A description of a problem with the steps to reproduce it, what was expected, what happened, and the device, OS version, app version and logs. On mobile those details matter because many bugs show up only on certain hardware or versions. Android can also generate a full system report.
**Usage:** "I can't reproduce it from this bug report, which phone and which app version was it?"
**Related:** crash report, logcat, sysdiagnose, steps to reproduce
**Plain:** A note telling developers what went wrong, how to make it happen again and on which phone.
**Simple:** Like telling a doctor when the pain started, what you were doing and where it hurts, instead of just "I feel bad".

### client (mobile client)
**Meaning:** The app seen as the side that sends requests to a server and shows the answers. Because it runs on the user's device and old versions stay installed, the server must not trust it and has to keep supporting them.
**Usage:** "Don't check the price in the mobile client only, someone can tamper with it. Validate it on the server."
**Related:** backend, API, request, app update
**Plain:** The app on your phone that asks a distant computer for information and shows it to you.
**Simple:** Like a diner ordering from a menu: you can ask for anything, but the other side decides what you actually get.

### backend (mobile backend)
**Meaning:** The servers behind an app that hold accounts and shared data, enforce rules, send push notifications and check purchases. Teams either write their own or use a hosted service that provides these pieces.
**Usage:** "The screen is done, we're just waiting for the backend to return the order history."
**Related:** API, Backend as a Service (BaaS), push notification, BFF (backend for frontend)
**Plain:** The part of an app you never see, running on computers elsewhere, that stores your account and shares data between people.
**Simple:** When you send a photo to a friend, it goes to the app's computers first, which pass it on to their phone.

### API (mobile API use)
**Meaning:** The defined interface an app calls, either a server's endpoints for data or the operating system's functions for things like the camera and location. Server APIs must stay compatible with old app versions, and system APIs depend on the OS version.
**Usage:** "That camera API only exists on newer Android versions, check the level before calling it."
**Related:** endpoint, API level, API versioning, SDK
**Plain:** An agreed way for the app to ask something else, a server or the phone itself, to do a job. API is short for application programming interface.
**Simple:** Like the buttons on a vending machine: you press a defined choice and get a result without opening the machine.

### SDK (software development kit)
**Meaning:** A package of libraries, tools and documentation for a platform or service. The Android and iOS SDKs let you build apps at all, and third-party SDKs add features such as payments or analytics, along with their size, permissions and data collection.
**Usage:** "Adding that ad SDK changes our privacy declarations, read what it collects first."
**Related:** third-party library, Android SDK, privacy manifest, dependency
**Plain:** A ready-made kit for developers, with the building blocks and instructions for a certain system or service.
**Simple:** Instead of building your own payment machinery, you plug in the payment company's kit, which comes with its own rules.

### framework (app framework)
**Meaning:** A larger body of code that sets the structure of an app and calls your code at the right moments, such as UIKit, Jetpack Compose or Flutter. On Apple platforms the word also means a packaged library with its resources.
**Usage:** "Pick the app framework early, switching from UIKit to Flutter later means rewriting the screens."
**Related:** SwiftUI, Jetpack Compose, Flutter, lifecycle callback
**Plain:** A ready-made skeleton for an app. You fill in your own parts, and it decides when to use them.
**Simple:** Like a prefab house frame: the walls and openings are set, and you choose what goes inside each room.

### library (third-party library)
**Meaning:** Reusable code written by someone else and added to an app, for tasks such as image loading or networking. It saves work but adds download size, possible version conflicts, security exposure and the risk of being abandoned.
**Usage:** "Do we need a third-party library for this, or is it twenty lines of our own?"
**Related:** dependency, SDK, transitive dependency, app size
**Plain:** Code someone else already wrote that you borrow for your app, so you don't build everything yourself.
**Simple:** Buying a ready-made door instead of carpentering one: quicker, but you depend on the maker if the hinge breaks.

### dependency (app dependency)
**Meaning:** An external package an app needs to build, declared in Gradle, Swift Package Manager, CocoaPods or pubspec with a version. The build downloads it and what it depends on, and ships the code inside the app.
**Usage:** "Updating one app dependency dragged in a new minimum OS version."
**Related:** transitive dependency, Gradle, Swift Package Manager, lock file
**Plain:** Outside code your app cannot be built without. A tool fetches it automatically from a list you write.
**Simple:** Like a recipe that calls for a ready-made sauce: no sauce, no dish, and if the sauce changes, so does the taste.

### toolchain (mobile toolchain)
**Meaning:** The set of tools that turns source code into an installable, signed app and gets it onto a device: compilers, build system, SDKs, signing tools and device utilities. Versions must fit together, so teams often pin them.
**Usage:** "The build works on your laptop and not on CI because the mobile toolchain versions differ."
**Related:** compiler, Gradle, Xcode, adb
**Plain:** All the programs a developer needs to turn written code into an app on a phone.
**Simple:** Like a print shop's line of machines: one sets the text, one prints, one binds, and each has to accept the previous one's output.

### IDE for mobile
**Meaning:** An integrated development environment such as Android Studio or Xcode that combines the code editor, layout previews, device and emulator control, debugger, profilers and signing setup. Cross-platform projects often use a lighter editor alongside these.
**Usage:** "Write the Flutter code wherever you like, but you'll still need the IDE for mobile signing on iOS."
**Related:** Android Studio, Xcode, debugger, emulator
**Plain:** The main program developers work in to write an app, try it out and find mistakes. IDE means integrated development environment.
**Simple:** Like a fully fitted workshop in one room: bench, tools and test stand, so you don't carry the piece from shed to shed.

### build
**Meaning:** The process of compiling code, processing resources and packaging them into something a device can install, and also the result of that process. Each uploaded build needs its own build number so stores and testers can tell them apart.
**Usage:** "Which build are you testing? The fix only went into the one from this afternoon."
**Related:** build number, release build, Gradle, archive
**Plain:** Turning the written code into a working app. The finished package is also called a build.
**Simple:** Like baking from a recipe: the recipe is the code, baking is building, and each numbered tray of rolls is one build.

### project structure (mobile project layout)
**Meaning:** How a mobile project arranges source code, resources, manifests or property lists, build settings and tests into folders, modules and targets. Cross-platform projects usually add separate android and ios folders beside the shared code.
**Usage:** "New here? The project structure is one module per feature, and shared UI lives in the design module."
**Related:** multi-module app, build target, resource folder, AndroidManifest.xml
**Plain:** Where everything is kept inside an app's project, so people can find the code, pictures and settings.
**Simple:** Like a well-organized toolbox with labeled drawers: screws in one, drills in another, so a newcomer finds things quickly.

### emulator vs simulator
**Meaning:** An emulator imitates a device including its hardware and runs a full system image, as the Android Emulator does. Apple's Simulator runs apps built for the Mac's processor against iOS frameworks, so hardware behavior and performance differ. Neither replaces testing on a real phone.
**Usage:** "It passes in the simulator, but the camera code needs a real device."
**Related:** AVD (Android Virtual Device), iOS Simulator, real device testing, system image
**Plain:** Both show a pretend phone on your computer. One imitates the whole machine, the other mostly just how its software behaves.
**Simple:** A flight simulator with a rebuilt cockpit and engine behavior, versus one that only shows the same screens and controls.

### USB debugging
**Meaning:** An Android developer option that lets a computer connected by cable talk to the phone through adb, to install apps, read logs and debug. The phone asks the user to approve each new computer, and it is best switched off when not needed.
**Usage:** "The device doesn't show up in Android Studio, did you turn on USB debugging?"
**Related:** adb, developer options, device unauthorized (adb unauthorized), wireless debugging
**Plain:** A phone setting that lets a connected computer install test apps and look inside for problems.
**Simple:** Like unlocking the hood of a car for your mechanic. Handy for repairs, but you wouldn't leave it open in a parking lot.

### developer options (Developer settings)
**Meaning:** A hidden Android settings menu, revealed by tapping the build number several times, with switches for USB debugging, animation speed, background process limits and drawing overlays. Developers use it to test conditions that are hard to trigger otherwise.
**Usage:** "Turn on 'Don't keep activities' in developer options and see if your screen survives."
**Related:** USB debugging, wireless debugging, process death, GPU overdraw
**Plain:** A secret extra menu on Android phones with tools for people who make apps.
**Simple:** Like the service menu on a TV that only a technician opens, with switches normal viewers never need.

### wireless debugging
**Meaning:** Running, inspecting and debugging an app on a phone over Wi-Fi with no cable. Android pairs the computer through a code or QR code for adb, and Xcode can connect to paired Apple devices on the network. Both sides must be able to reach each other.
**Usage:** "Wireless debugging keeps dropping on the office Wi-Fi, just plug the cable in."
**Related:** adb, USB debugging, Xcode, device pairing
**Plain:** Testing an app on your phone from your computer through the Wi-Fi instead of a cable.
**Simple:** Like cordless headphones: you pair them once, then work without the wire, as long as you stay in range.

### logging (app logs)
**Meaning:** Writing messages from the app to help find problems, read through Logcat on Android or Apple's unified logging. Release builds should log little, and never passwords, tokens or personal data, since logs can end up in bug reports.
**Usage:** "Add logging around the sync, I need to see which step fails on their phone."
**Related:** logcat, unified logging (os_log), crash report, breadcrumbs
**Plain:** The app keeps short notes about what it's doing, which developers read when something breaks.
**Simple:** Like a ship's logbook: time and event written down, so you can trace later what happened before the trouble.

### breakpoint
**Meaning:** A marker set in the IDE where a running app pauses so you can inspect variables and step through code. On a phone, a long pause can make network requests time out or change timing enough to hide a threading bug.
**Usage:** "Put a breakpoint in onResume and see whether the user ID is set by then."
**Related:** debugger, stepping, LLDB po command, logging
**Plain:** A bookmark that tells the app "stop here" so the developer can look at what's going on inside.
**Simple:** Pausing a video right before the magic trick's key moment to check where everyone's hands are.

### minimum supported version
**Meaning:** The oldest OS version an app can be installed on, set as minSdk on Android or the deployment target on Apple platforms. Raising it allows newer APIs and less testing but stops some users from getting updates.
**Usage:** "Can we raise the minimum supported version? That old release is causing half our layout bugs."
**Related:** minSdk, deployment target, target SDK, OS version distribution
**Plain:** How old a phone's software may be and still run the app.
**Simple:** Like a "you must be this tall" sign at a ride: older phones below the line are turned away.

### deprecated API
**Meaning:** A system or library function that still works but is marked for replacement and may be removed or limited later. Mobile teams meet these after OS and SDK upgrades, and should migrate before a new target version changes the behavior.
**Usage:** "The build is full of deprecated API warnings, fix the permission ones before we raise the target SDK."
**Related:** target SDK, availability check, migration guide, backward compatibility
**Plain:** An old way of doing something that still works for now, but the maker is asking you to switch.
**Simple:** Like a road marked for closure: you can still drive it today, but plan your new route before the barriers go up.

### backward compatibility (older OS versions)
**Meaning:** Keeping an app working on older OS versions while using newer features. Developers check availability at runtime, use compatibility libraries such as AndroidX and provide fallbacks, because calling a missing API can crash the app.
**Usage:** "Wrap that call in an availability check, or backward compatibility goes out the window on older phones."
**Related:** minimum supported version, AndroidX, availability check, desugaring
**Plain:** Making sure a newer app still works on phones that haven't had the latest software.
**Simple:** A new building with both stairs and an elevator: visitors still get upstairs even if they can't use the newer option.

### phone hardware (SoC, RAM, sensors)
**Meaning:** The physical parts an app runs on: the system on a chip with CPU and GPU, limited RAM, storage, battery, cameras, radios and sensors. It varies widely between devices, so apps check for features and adapt their workload.
**Usage:** "Not every phone has a barometer, check the phone hardware before you show that screen."
**Related:** SoC (system on a chip), sensor, uses-feature, low-end device
**Plain:** The actual parts inside a phone. SoC is the main chip, RAM is short-term working memory, and sensors notice things like movement or light.
**Simple:** A recipe that works in a big kitchen may fail on a camping stove, so you check what equipment you have first.

### mobile CPU architecture (arm64)
**Meaning:** The instruction set of the processor that native code is compiled for. Current phones mostly use 64-bit ARM, called arm64-v8a on Android, while emulators may use x86_64. Native libraries must be included for each architecture you support.
**Usage:** "The library only ships x86, so it fails on every real arm64 phone."
**Related:** ABI, NDK, UnsatisfiedLinkError, fat binary
**Plain:** The kind of "language" a phone's main chip understands. Some parts of an app have to be prepared for exactly that kind.
**Simple:** Like plugs and sockets: a charger made for another country's outlet won't fit, however good it is.

### battery drain
**Meaning:** An app using more power than it should, typically through frequent wakeups, constant location updates, polling, held wake locks or heavy drawing. Users notice it in the battery settings and uninstall, and the system may restrict the app.
**Usage:** "Reviews mention battery drain, check whether we ever stop location updates."
**Related:** wake lock, Doze mode, background execution, energy profiling
**Plain:** The app empties the phone's battery faster than it should, often by working when you aren't using it.
**Simple:** Like a car left idling in the driveway: going nowhere, still burning fuel.

### storage space (device storage)
**Meaning:** The permanent memory on a phone shared by the system, apps and the user's files. When it is nearly full, saving files, writing to the database or updating the app can fail, so apps handle write errors and clean up their own data.
**Usage:** "The crash happens when device storage is full, we never catch the write exception."
**Related:** app cache, file storage in apps, app size, out of space error
**Plain:** The room on a phone for apps, photos and files. When it runs out, apps may not be able to save anything.
**Simple:** A full suitcase: you can't add the souvenir until you take something else out.

### notification
**Meaning:** A message an app shows through the system outside its own screens, in the status bar, lock screen or banner. It can be local or delivered by push, needs user permission on current systems, and should open the relevant screen when tapped.
**Usage:** "Tapping the notification drops people on the home screen, it should open the message."
**Related:** push notification, local notification, notification channel, deep link
**Plain:** A short alert that pops up on your phone even when you're not in the app.
**Simple:** A note slipped under your door: "Your parcel is here." You see it without going to the shop.

### permission (app permission)
**Meaning:** The user's approval that an app needs before using protected features or data such as the camera, location or contacts. Ask at the moment the feature is used, explain why, and keep the app usable if the answer is no.
**Usage:** "Don't request the camera permission on launch, ask when they tap 'scan'."
**Related:** runtime permission, purpose string, permission prompt, data minimization
**Plain:** The phone asks you before an app may use something private. You can say no.
**Simple:** A visitor asks "May I use your phone?" instead of just picking it up from the table.

### settings screen (in-app settings)
**Meaning:** The place inside an app where users change its behavior, such as notifications, theme, account and privacy choices. Options the system controls, like permissions, are better linked to the system settings than duplicated.
**Usage:** "Add a toggle on the settings screen, and link to system settings for the location permission."
**Related:** preferences, UserDefaults, Jetpack DataStore, account deletion
**Plain:** The page in an app where you adjust how it works for you.
**Simple:** Like the dials on your car dashboard: seat, mirrors and radio set the way you like them, and remembered.

### user account (sign-in)
**Meaning:** The identity a person signs into so their data and purchases follow them across devices. In apps it brings token storage, password reset and, where the app lets users create accounts, a required way to delete them on the major stores.
**Usage:** "Without a user account their progress is gone when they switch phones."
**Related:** authentication, guest mode, account deletion, social login
**Plain:** Your personal login in an app, so your things are still there on a new phone.
**Simple:** A locker with your name on it: whichever day or door you come through, your stuff is inside.

### guest mode
**Meaning:** Letting people use an app before creating an account, with data kept locally or under a temporary identity. The app then needs a way to carry that data over when the user signs up, without losing or duplicating it.
**Usage:** "Keep guest mode, and merge the cart when they finally sign up."
**Related:** user account, account linking, onboarding, anonymous authentication
**Plain:** Trying out an app without signing up first.
**Simple:** Trying on clothes in a shop before you join its loyalty program, and keeping what's in your basket when you do.

### onboarding
**Meaning:** The first screens a new user sees, introducing the app, gathering needed choices and sometimes asking for permissions or sign-up. Each extra step loses some people, so teams measure where users drop off and keep it short or skippable.
**Usage:** "Half the installs quit during onboarding, move the account step to later."
**Related:** first launch, guest mode, conversion funnel, permission prompt
**Plain:** The welcome tour an app shows the first time, to get you set up.
**Simple:** A short tour on your first day at a new gym. Make it an hour long and people leave before they train.

### MVP (minimum viable product)
**Meaning:** The smallest version of an app that real users can use, built to test whether the idea is worth continuing. For mobile it often means one platform or a shared codebase, few screens and enough quality to pass store review.
**Usage:** "For the MVP, ship login, search and booking. Chat can wait."
**Related:** prototype, beta testing, feature flag, user feedback
**Plain:** A first, simple version of an app that does the one main thing, to see if people want it.
**Simple:** Selling lemonade from a folding table before renting a shop, to find out if anyone is thirsty.

### wireframe and mockup
**Meaning:** A wireframe is a rough sketch of a screen's layout and flow, and a mockup is a detailed static picture with real colors, type and images. Mobile versions should also show empty, loading and error states and small screens.
**Usage:** "The mockup only shows the happy path, what does this screen look like with no data?"
**Related:** prototype, design handoff, user flow, design system
**Plain:** Drawings of the app's screens made before building it: first a rough sketch, then a realistic picture.
**Simple:** A pencil floor plan of an apartment, followed by a colored illustration of the furnished rooms.

### prototype (clickable prototype)
**Meaning:** A tappable imitation of an app, made in a design tool or quick code, that fakes data and logic so flows can be tested early. Trying it on a real phone shows problems with thumb reach and navigation.
**Usage:** "Put the clickable prototype on a phone and watch five people try to check out."
**Related:** wireframe and mockup, usability testing, user flow, MVP
**Plain:** A pretend version of the app you can tap through, to check the idea before building the real thing.
**Simple:** Like a cardboard model of a kitchen that you walk around in to see whether the fridge door hits the table.

### handoff (design handoff)
**Meaning:** The step where designers give developers the screens with spacing, colors, type, assets, states and behavior. Tools show measurements, but both sides still need to settle platform differences, dynamic text and edge cases.
**Usage:** "The design handoff is missing the error states and the dark theme colors."
**Related:** design tokens, wireframe and mockup, design system, image assets
**Plain:** The designer passing the finished look of the app to the person who builds it, with all the details.
**Simple:** An architect handing the builder plans with measurements and materials, not just a pretty picture of the house.

### feature parity
**Meaning:** Offering the same functions in the Android and iOS versions, or in a rewritten app and the old one. Parity does not mean identical screens, since each platform has its own controls and some features exist on one side only.
**Usage:** "We can't retire the old app until the new one reaches feature parity."
**Related:** platform conventions, cross-platform framework, roadmap, app modernization
**Plain:** Both versions of the app can do the same things, even if they look a bit different.
**Simple:** A car sold with the steering wheel left or right: same abilities, arranged to suit where it's driven.

### platform conventions
**Meaning:** The habits users of Android or iOS expect, such as how back navigation works, where tabs and main actions sit and how dialogs, sharing and pickers look. Following them makes an app feel familiar and reduces review and accessibility problems.
**Usage:** "That custom back button ignores the swipe gesture, it breaks platform conventions."
**Related:** Human Interface Guidelines, Material Design, predictive back gesture, feature parity
**Plain:** The usual ways things work on a certain kind of phone, which people expect without thinking.
**Simple:** Doors that open the way people expect: if yours needs a pull where everyone pushes, they bump into it.

### mobile-first
**Meaning:** Designing and building for the small touch screen and mobile conditions before larger displays. It forces a clear priority of content, large touch targets and care about data use, then adds layouts for tablets and desktop.
**Usage:** "We're mobile-first, so if the feature doesn't work one-handed, rethink it."
**Related:** responsive layout, touch target, size classes, progressive enhancement
**Plain:** Planning for phones first and bigger screens afterwards.
**Simple:** Packing for a trip with only a small backpack first: you keep what matters, and a bigger bag just adds comfort.

### responsive layout
**Meaning:** A screen arrangement that adjusts to window size, orientation, folding, split screen and the user's text size. In apps it is built with constraints, flexible containers and size classes rather than fixed positions.
**Usage:** "Use a responsive layout here, the button disappears with large text on small phones."
**Related:** size classes, window size classes, Auto Layout, dynamic type
**Plain:** The screen rearranges itself to fit, whether the phone is small, turned sideways or set to big letters.
**Simple:** Like water taking the shape of its glass: the same content flows into a narrow or wide space.

### low-end device
**Meaning:** A cheap or old phone with little memory, a slow processor, little storage and often an older OS. Problems such as slow startup, dropped frames and apps being killed in the background show up there first, so test on one.
**Usage:** "It's smooth on your flagship, try it on a low-end device before you call it done."
**Related:** OutOfMemoryError, app size, frame drop, baseline profile
**Plain:** A budget or older phone. If your app works well there, it will likely work well on better ones.
**Simple:** Like test-driving a loaded trailer uphill in a small car: weaknesses you never felt on flat roads show up.

### mobile web vs native app
**Meaning:** The choice between a website opened in the phone's browser and an app installed on the device. The web needs no install or store review and is found through links, while a native app gets deeper hardware access, better offline behavior and a home screen presence.
**Usage:** "For a one-off event signup, mobile web beats a native app, nobody wants to install that."
**Related:** Progressive Web App (PWA), hybrid app, native app, deep link
**Plain:** A website you visit on your phone compared with an app you download and keep.
**Simple:** Buying a ticket at a kiosk you walk past, versus carrying a membership card because you go there every week.

### in-app browser
**Meaning:** A web page shown inside an app instead of in the separate browser. Custom Tabs and SFSafariViewController use the real browser engine and hide page contents from the app, while an embedded WebView lets the app see and change the page.
**Usage:** "Open the login in an in-app browser tab, not a raw WebView, providers often block that."
**Related:** Custom Tabs, SFSafariViewController, WebView, OAuth login (mobile)
**Plain:** A mini browser window that opens within an app, so you can read a page without leaving it.
**Simple:** Like a shop window inside a hotel lobby: you look in without going out to the street.

### super app
**Meaning:** A single app that bundles many services, such as messaging, payments, transport and shopping, often through mini programs from other companies. It raises questions of app size, modularity, permissions shared across services and store rules.
**Usage:** "They want a super app, which means we need a host platform that other teams can plug into."
**Related:** mini program (mini app), multi-module app, dynamic feature delivery, app size
**Plain:** One app that does a lot of unrelated things, so you rarely need to leave it.
**Simple:** Like a shopping center with a bank, cinema and food court, all behind one entrance.

### mini program (mini app)
**Meaning:** A small app that runs inside a larger host app and uses the host's runtime, login and payment features. It is usually written in web-like technology, downloaded on demand and reviewed under the host platform's rules.
**Usage:** "Ship the ordering flow as a mini program so people don't have to install anything."
**Related:** super app, WebView, JavaScript bridge, App Clip
**Plain:** A tiny app you open inside another app, without downloading it separately from the store.
**Simple:** A pop-up stall inside a department store that borrows the store's tills instead of building its own shop.

### white-label app
**Meaning:** One app codebase released under several brands, each with its own name, icon, colors, configuration and often its own store listing and signing setup. Build variants or targets keep the differences apart, and stores may reject near-identical copies.
**Usage:** "It's a white-label app, so never hardcode the brand color, read it from the flavor config."
**Related:** product flavors, build variant, build target, theming
**Plain:** The same app sold to different companies, each putting its own name and look on it.
**Simple:** Like a supermarket's store-brand cookies: one bakery, many different wrappers.

### kiosk mode (lock task mode)
**Meaning:** A setup that keeps a phone or tablet locked to one app or a small set, as on shop terminals or museum guides. Android offers lock task mode through device management, and Apple devices have Guided Access and Single App Mode.
**Usage:** "The tablet at the counter needs kiosk mode, people keep swiping out to the browser."
**Related:** device owner, mobile device management (MDM), Guided Access, enterprise app
**Plain:** The device is limited to one app, so whoever uses it can't wander off into other things.
**Simple:** Like a ticket machine: it only sells tickets, however much you poke at it.

### enterprise app (in-house app)
**Meaning:** An app made for an organization's own staff and distributed privately, through device management, managed store listings or an enterprise signing program. It often needs single sign-on, VPN access and company security rules.
**Usage:** "It's an in-house app, so push it through MDM instead of the public store."
**Related:** mobile device management (MDM), Apple Developer Enterprise Program, managed Google Play, single sign-on (SSO)
**Plain:** An app only for a company's employees, which the public can't simply download.
**Simple:** Like a staff-only door: the room exists in the building, but customers have no way in.

### mobile game
**Meaning:** A game made for phones and tablets, designed around touch, short interrupted sessions, limited battery and heat, and many screen sizes. It must pause and save safely when a call arrives, and store rules shape how it earns money.
**Usage:** "In a mobile game you have to save the moment it goes to the background, the system might not give it back."
**Related:** game loop, thermal throttling, in-app purchase, app lifecycle
**Plain:** A game you play on your phone, often in short breaks, by touching the screen.
**Simple:** Like a pocket card game: quick rounds you can put away the second your bus arrives.

### location services (GPS)
**Meaning:** The system's way of finding the device's position from satellites, Wi-Fi networks and cell towers, with a permission and an accuracy level chosen by the user. More precise and more frequent updates cost more battery, especially in the background.
**Usage:** "We don't need exact GPS for a weather screen, request approximate location."
**Related:** FusedLocationProviderClient, Core Location, geofencing, approximate location
**Plain:** The phone works out where you are, using satellites and nearby signals, if you allow it.
**Simple:** Like finding your spot by landmarks and street signs: outdoors with a clear view it's easy, deep inside a building it's a guess.

### QR code scanning
**Meaning:** Reading a square code with the camera to open a link, pair a device, sign in or pay. Apps use a system or library scanner and must treat the content as untrusted input, since a code can point anywhere.
**Usage:** "Add QR code scanning for pairing, but show the address before opening it."
**Related:** deep link, camera permission, AVFoundation, ML Kit
**Plain:** Pointing your camera at a square pattern so the phone reads the link or information inside. QR stands for quick response.
**Simple:** Scanning the code on a café table opens the menu, so nobody has to type a web address.

### haptic feedback (vibration)
**Meaning:** Short, shaped vibrations that confirm a touch or signal success, warning or error. Platforms offer predefined effects, which feel better than a raw vibration, and users can turn them off, so never rely on haptics alone.
**Usage:** "Add a light haptic when the item snaps into place."
**Related:** Core Haptics, UIFeedbackGenerator, VibrationEffect, accessibility
**Plain:** The little buzz or tap you feel from the phone when something happens.
**Simple:** Like the click of a light switch: you feel that it worked without looking.

### biometric login
**Meaning:** Letting users unlock an app or confirm an action with face or fingerprint. The app never sees the biometric data. It asks the system to verify, ideally releasing a Keychain or Keystore protected key, and offers a fallback.
**Usage:** "After the first password sign-in, offer biometric login for next time."
**Related:** LocalAuthentication, BiometricPrompt, secure token storage, passkey
**Plain:** Getting into an app with your face or finger instead of typing a password. The phone does the checking.
**Simple:** A doorman who recognizes you and fetches your key, without the shop ever keeping your photo.

### dark mode
**Meaning:** A dark color version of an app's interface that follows the system setting or an in-app choice. It needs semantic colors and matching images instead of hardcoded values, and contrast has to be checked separately.
**Usage:** "The icon vanishes in dark mode because someone hardcoded black."
**Related:** semantic colors, color resources, asset catalog, theming
**Plain:** A look with dark backgrounds and light text, which many people prefer at night.
**Simple:** Like a car dashboard dimming after sunset: the same dials, easier on the eyes in the dark.

### offline mode
**Meaning:** An app staying useful without a connection by showing stored data and queuing changes to send later. It needs local storage, clear signs of what is not yet synced and rules for conflicting edits.
**Usage:** "Inspectors work in basements, so offline mode isn't optional."
**Related:** offline-first, local database, queue (work queue), conflict resolution
**Plain:** The app still works with no internet and sends your changes once you're back online.
**Simple:** Writing in a notebook on a hike and typing it up when you get home.

### airplane mode (testing without network)
**Meaning:** Switching on the phone's airplane mode as a quick way to see how an app behaves with no connection: error messages, cached content and queued actions. It does not reproduce slow or flaky networks, which need throttling.
**Usage:** "Turn on airplane mode and open the app cold, I bet it spins forever."
**Related:** offline mode, network throttling (Network Link Conditioner), flaky network, error state
**Plain:** Cutting all the phone's connections on purpose to check what the app does without internet.
**Simple:** Like shutting off the main water valve to see which things in the house stop working.

### metadata (app metadata)
**Meaning:** The information that describes an app rather than its code: name, description, screenshots, category, ratings answers and privacy details in the store, plus version and identifiers in the package. Wrong or misleading store metadata can get a submission rejected.
**Usage:** "The build is fine, they rejected the metadata because a screenshot shows a feature we removed."
**Related:** store listing, app store review, version number, App Store Connect
**Plain:** The facts about an app, such as its name, pictures and description on the store page.
**Simple:** Like the label and blurb on a jar: not the jam itself, but what people read before buying it.

### configuration (app configuration)
**Meaning:** Values that change an app's behavior without changing its logic, such as server addresses, feature switches and keys. Some are fixed at build time per variant and others fetched remotely, and anything shipped in the app can be read by users.
**Usage:** "Move the base URL into the configuration so the staging build doesn't hit production."
**Related:** build variant, xcconfig, remote config, feature flag
**Plain:** The settings the developers choose for how the app should behave, separate from the program itself.
**Simple:** The same thermostat set differently for the office and the greenhouse, without rewiring anything.

### environment (dev, staging, production)
**Meaning:** A separate set of servers, data and settings that an app build talks to. Development and staging allow testing without touching real users, often with their own app identifiers so the builds install side by side.
**Usage:** "Which environment is that TestFlight build pointing at? I see real customer data."
**Related:** build variant, product flavors, configuration, test data
**Plain:** A separate practice world or the real one. Developers try things in the practice one first.
**Simple:** Flight students practice in a simulator before taking passengers up. Staging is the simulator, production is the real flight.

### tech stack (mobile tech stack)
**Meaning:** The combination chosen to build an app: language, UI framework, architecture, storage, networking, backend and build and release tools. The choice affects hiring, performance, access to platform features and how long the app stays easy to maintain.
**Usage:** "Our mobile tech stack is Swift and SwiftUI on iOS, Kotlin and Compose on Android."
**Related:** native app, cross-platform framework, framework (app framework), toolchain
**Plain:** The set of tools and technologies a team picks to make its app.
**Simple:** Like choosing materials for a house: wood or brick, which heating, which roof. Changing later is expensive.

### legacy app
**Meaning:** An older app still in use whose code relies on outdated languages, libraries or patterns, often with few tests. On mobile, yearly OS changes and store requirements force such code to be updated even when no features are added.
**Usage:** "It's a legacy app in Objective-C with no tests, so budget time before promising changes."
**Related:** technical debt, app modernization, deprecated API, interoperability
**Plain:** An old app that people still depend on but that is harder to change than a new one.
**Simple:** An old house you still live in: the wiring works, but every repair reveals another surprise behind the wall.

### refactoring (app modernization)
**Meaning:** Improving the structure of existing app code without changing what it does, often migrating screen by screen from old approaches such as XML views to Compose or UIKit to SwiftUI. Small releasable steps and tests keep the app shippable.
**Usage:** "No big rewrite, we're refactoring one screen per sprint and keeping the old navigation."
**Related:** legacy app, interoperability, unit test, technical debt
**Plain:** Tidying and updating the insides of an app while it looks and works the same for users.
**Simple:** Renovating a busy restaurant one corner at a time, so it never has to close.

### singleton
**Meaning:** A class with one shared instance used across the whole app, such as a database or network client. Overusing it hides dependencies and complicates tests, and on mobile it can hold screens in memory and loses its contents after process death.
**Usage:** "Don't stash the current user in a singleton, it's gone after the system restarts the process."
**Related:** dependency injection, memory leak, process death, Application class
**Plain:** A single shared object that every part of the app uses, instead of each making its own.
**Simple:** One shared office whiteboard: convenient, until everyone scribbles on it and nobody knows who changed what.

### main entry point
**Meaning:** The place where an app's own code starts. Swift apps mark a type with @main, Flutter and C-style code have a main function, and on Android the system creates the Application object and then the requested component, such as an activity.
**Usage:** "Initialize crash reporting at the main entry point so you catch startup crashes."
**Related:** Application class, app delegate, cold start, AndroidManifest.xml
**Plain:** The first bit of the app's code that runs when it starts.
**Simple:** The front door of a building: everyone begins there before going to other rooms.

### lifecycle callback
**Meaning:** A method the system or framework calls when a screen or app changes state, such as being created, shown, hidden or destroyed. Code uses them to start and stop work and save data, and should not assume a final one always runs.
**Usage:** "Start the camera in the lifecycle callback for resume and release it on pause."
**Related:** app lifecycle, activity lifecycle, view controller life cycle, memory leak
**Plain:** Moments when the phone tells the app "you're now visible" or "you're hidden", so it can react.
**Simple:** A shopkeeper's routine: lights on when opening, register locked when closing, triggered by the door sign.

### app architecture
**Meaning:** How an app's code is divided into screens, state, business rules and data access, and which parts may depend on which. Good separation helps testing, survives lifecycle events and lets teams work on features without colliding.
**Usage:** "Agree on the app architecture before three people build three different ways to load data."
**Related:** MVVM, clean architecture, unidirectional data flow, repository pattern
**Plain:** The plan for how an app's code is organized, so it stays understandable as it grows.
**Simple:** A floor plan that decides where cooking, sleeping and washing happen, so you don't end up with a shower in the kitchen.

### MVC (Model-View-Controller, massive view controller)
**Meaning:** A pattern that splits code into data (model), display (view) and a controller that connects them, the classic approach in UIKit. Because view controllers also handle lifecycle and navigation, they tend to swell, jokingly called massive view controllers.
**Usage:** "This MVC screen has networking, parsing and layout in one view controller, split it up."
**Related:** UIViewController, MVVM, coordinator pattern, separation of concerns
**Plain:** A way of dividing an app into information, what you see, and a go-between. The go-between often ends up doing too much.
**Simple:** A receptionist meant to pass messages who ends up also doing the accounts, repairs and cleaning.

### Model-View-Presenter (MVP pattern)
**Meaning:** A pattern where a passive view forwards user actions to a presenter, which fetches data and tells the view what to show through an interface. It was common on Android before MVVM, and makes logic testable without a device.
**Usage:** "The old screens use MVP, so detach the view from the presenter when the activity is destroyed."
**Related:** MVVM, MVC, unit test, view binding
**Plain:** A design where the screen only displays things and a separate helper decides what it should display.
**Simple:** A puppet and puppeteer: the puppet shows and reports pokes, the puppeteer decides every move.

### VIPER
**Meaning:** An iOS architecture that splits each feature into View, Interactor, Presenter, Entity and Router. It gives very clear responsibilities and testable parts, at the cost of many files and protocols for even a simple screen.
**Usage:** "VIPER for a settings page means five files to show a toggle."
**Related:** clean architecture, MVVM, router, use case (interactor)
**Plain:** A very strict way to organize each screen of an iPhone app into five parts, each with one job.
**Simple:** Like a film crew where separate people hold the camera, the script and the clapperboard, even for a short clip.

### TCA (The Composable Architecture)
**Meaning:** A Swift library from Point-Free that builds apps from state, actions and reducers, with side effects described separately. Features compose into larger ones and can be tested step by step, but teams must learn its concepts.
**Usage:** "With TCA you can assert every state change in a test, including the effects."
**Related:** reducer, unidirectional data flow, SwiftUI, Redux
**Plain:** A toolkit for iPhone apps where every change happens through clearly named actions.
**Simple:** Like a board game where pieces only move by playing a card, so you can replay the whole game from the cards.

### clean architecture (presentation, domain and data layers)
**Meaning:** A layered design where the domain layer holds business rules and knows nothing about screens or storage. Presentation shows state, data implements repositories and network or database access, and dependencies point toward the domain.
**Usage:** "The domain module imports Android classes, that breaks clean architecture."
**Related:** use case (interactor), repository pattern, dependency injection, multi-module app
**Plain:** Organizing an app so its important rules sit in the middle, separate from the screens and from where data is kept.
**Simple:** A board game's rules stay the same whether you play on wood, cardboard or a screen.

### use case (interactor)
**Meaning:** A small class that performs one business action, such as placing an order, by combining repositories and rules. View models call it, which avoids repeating logic across screens, though trivial pass-through use cases add little.
**Usage:** "Two screens do checkout differently, pull it into one use case."
**Related:** clean architecture, repository pattern, ViewModel, business logic
**Plain:** One piece of code for one thing the user wants done, like "send this order".
**Simple:** A checklist for closing the shop: whoever is on shift follows the same one.

### observer pattern (observable)
**Meaning:** A design where screens subscribe to data and are told when it changes, as with StateFlow, LiveData or Swift's Observation. Subscriptions should follow the screen's lifecycle, or updates reach views that are gone and memory leaks.
**Usage:** "Make the cart observable so the badge updates itself."
**Related:** StateFlow, LiveData, Combine, Observable macro
**Plain:** The screen signs up to hear about changes, so it updates without having to keep asking.
**Simple:** Subscribing to a newsletter: you don't check the website daily, the new issue comes to you.

### reactive programming (RxJava, RxSwift)
**Meaning:** Treating events and data as streams that code subscribes to, transforms and combines. RxJava and RxSwift made it popular in mobile apps, and newer code often uses Kotlin Flow, Combine or async sequences for the same ideas.
**Usage:** "Debounce the search field with a stream operator instead of juggling timers."
**Related:** Kotlin Flow, Combine, observer pattern, backpressure
**Plain:** Writing an app so it reacts to a flow of happenings, like typing or new data, as they arrive.
**Simple:** A conveyor belt where each station sorts or changes items as they pass, without waiting for the whole delivery.

### business logic
**Meaning:** The rules of what the app actually does, such as how a price, discount or booking limit is worked out, kept apart from screens and storage. Rules involving money or access must also be enforced on the server.
**Usage:** "The discount calculation is business logic, get it out of the button handler."
**Related:** use case (interactor), clean architecture, unit test, backend
**Plain:** The actual rules behind an app, apart from how it looks.
**Simple:** A cinema's rule that students pay less applies whether you buy at the counter or online.
