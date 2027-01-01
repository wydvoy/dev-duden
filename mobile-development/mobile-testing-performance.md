# Mobile testing and performance

Testing apps and keeping them fast.

### unit test
**Meaning:** A small automated test of one function or class, run on the development machine without a phone or emulator. Mobile teams use it for logic such as view models, formatting and validation, keeping Android and iOS framework code behind interfaces so it stays testable.
**Usage:** "Move the price calculation out of the screen so we can unit test it in milliseconds."
**Related:** instrumented test (androidTest), mock, stub and fake, Robolectric, UI test
**Plain:** A quick automatic check that one small piece of the app gives the right answer.
**Simple:** Testing a single light bulb on the bench before screwing it into the ceiling.

### instrumented test (androidTest)
**Meaning:** An Android test that runs inside a real device or emulator, so it can use the actual framework, database and user interface. These tests live in the androidTest source set and are slower than local unit tests.
**Usage:** "The Room migration has to be an instrumented test, it needs a real SQLite."
**Related:** unit test, Espresso (Android UI Testing), AndroidX Test, Firebase Test Lab
**Plain:** A test that runs on an actual or simulated Android phone, not just on the developer's computer.
**Simple:** Trying a recipe in your own oven, because reading it through won't tell you whether the cake rises.

### UI test
**Meaning:** An automated test that drives an app's screens the way a user would, tapping, typing and checking what appears. Common tools are Espresso, XCUITest, Compose testing and Maestro, and such tests are slower and more fragile than unit tests.
**Usage:** "Keep the UI tests to login and checkout, the rest belongs in unit tests."
**Related:** Espresso (Android UI Testing), XCUITest (iOS UI Testing), test tag (accessibility identifier), flaky test
**Plain:** A program that clicks through the app by itself and checks that the screens show the right things.
**Simple:** A robot finger that fills in the sign-up form every night and complains if the welcome screen doesn't appear.

### end-to-end test (E2E test)
**Meaning:** A test of a complete user journey through the installed app, its network calls and a real or staging backend. It catches integration problems no smaller test sees, but it is slow and sensitive to test data and network trouble.
**Usage:** "The E2E run registers a fresh account, places an order and checks that it shows up in history."
**Related:** UI test, Maestro (Mobile E2E), Detox (RN E2E), test double for the API (mock server)
**Plain:** A check of a whole task from start to finish, with the app and the server working together.
**Simple:** Not just testing the doorbell button: press it, hear the chime, and see someone actually open the door.

### smoke test
**Meaning:** A short check that a new build installs, launches, signs in and opens its main screens without crashing. It runs on a real device before deeper testing or rollout, so obviously broken builds are caught early.
**Usage:** "Smoke test the release APK on a phone, minification might have broken something the debug build hides."
**Related:** regression test, Phased Rollout Monitoring, manual testing (QA pass), pre-launch report
**Plain:** A quick first look to see that the app starts and the most important screens work at all.
**Simple:** Turning the key to check that the car starts before planning the long road trip.

### regression test
**Meaning:** A test confirming that something that used to work still works after a change, often added when a bug is fixed. For apps it also covers upgrades from old installed versions, where stored data and settings must survive.
**Usage:** "Add a regression test that upgrades from the old database, that's where the last crash came from."
**Related:** Room migration (schema migration), smoke test, performance regression, unit test
**Plain:** A check that a new update hasn't broken something that was fine before.
**Simple:** After fixing the kitchen faucet, you also check that the shower still gets hot water.

### flaky test
**Meaning:** A test that sometimes passes and sometimes fails on the same code. In mobile projects common causes are animations, timing of background work, network dependence and slow emulators, and the fix is to control those rather than simply retry.
**Usage:** "That login test is flaky on CI because it taps before the keyboard has finished closing."
**Related:** idling resource, UI test, coroutine test (runTest), test double for the API (mock server)
**Plain:** A test you can't trust because its result changes although nothing was changed.
**Simple:** A smoke detector that sometimes beeps for toast and sometimes doesn't: soon everyone ignores it.

### mock, stub and fake
**Meaning:** Stand-ins used in tests for real dependencies such as servers, sensors or databases. A stub returns prepared values, a mock also verifies how it was called, and a fake is a simple working implementation, such as an in-memory repository.
**Usage:** "Use a fake location provider that emits a fixed route, mocking every call is painful."
**Related:** Mockito and MockK, test double for the API (mock server), Dependency Injection (Mobile), unit test
**Plain:** Pretend versions of parts of the app, so a test can run without the real server or real hardware.
**Simple:** A flight simulator: the pilot practices with pretend engines and weather, and nobody needs a real plane.

### test double for the API (mock server)
**Meaning:** A server running locally or in the test environment that answers the app's requests with prepared responses. It makes tests repeatable and lets developers trigger errors, slow replies and empty results that are hard to produce with the real backend.
**Usage:** "Point the debug build at the mock server and return a 500 to check the retry screen."
**Related:** MockWebServer, mock, stub and fake, error state (retry screen), end-to-end test (E2E test)
**Plain:** A pretend server that gives fixed answers, so the app can be tried out without the real one.
**Simple:** An actor playing an angry customer in staff training, on cue, as often as you need.

### MockWebServer
**Meaning:** A library from the OkHttp project that starts a small web server inside a test. You queue responses, point the app's HTTP client at its local address and then inspect which requests arrived, including paths, headers and bodies.
**Usage:** "Enqueue a 401 in MockWebServer and assert that the client refreshes the token and retries."
**Related:** OkHttp, Retrofit, test double for the API (mock server)
**Plain:** A tiny pretend web server used only in tests, so the network code can be checked without the internet.
**Simple:** A practice partner who serves exactly the balls you ordered and writes down how you returned them.

### Mockito and MockK
**Meaning:** Libraries that create mock objects in Java and Kotlin tests, letting you define return values and verify calls. MockK is designed for Kotlin features such as final classes, coroutines and extension functions, while Mockito is the long-established Java choice.
**Usage:** "Stub the repository with MockK using coEvery, it's a suspend function."
**Related:** mock, stub and fake, unit test, Kotlin (Kotlin language)
**Plain:** Tools that build pretend objects for tests and record what the code did with them.
**Simple:** A cardboard stand-in actor that says the lines you give it and notes who spoke to it.

### Turbine
**Meaning:** A small Kotlin library from Cash App for testing Flows. Inside a test block you await each emitted value, error or completion in order, and unconsumed events fail the test.
**Usage:** "Use Turbine to check the state goes Loading, then Success, with nothing in between."
**Related:** Kotlin Flow (Flow), coroutine test (runTest), StateFlow
**Plain:** A helper for checking a stream of values that arrive one after another over time.
**Simple:** Standing at a conveyor belt and checking off each package as it comes, and raising your hand if an extra one appears.

### coroutine test (runTest)
**Meaning:** Testing suspending code with runTest from the kotlinx-coroutines-test library, which uses virtual time so delays are skipped. A test dispatcher controls when coroutines run, and the main dispatcher is usually swapped out for it.
**Usage:** "With runTest the thirty second timeout test finishes instantly, because the delay is virtual."
**Related:** Coroutine (Kotlin Coroutine), coroutine dispatcher (Dispatchers.Main, Dispatchers.IO), Turbine, flaky test
**Plain:** A way to test code that waits, without actually waiting. The test's clock jumps ahead.
**Simple:** Fast-forwarding a film to the scene you care about instead of sitting through every minute.

### Compose test rule (createComposeRule)
**Meaning:** The JUnit rule that hosts composables in a test and gives access to their semantics tree. You set content, find nodes by text, tag or description, perform actions and assert, and the rule waits for the interface to become idle.
**Usage:** "Use createComposeRule to render just the card and check the button is disabled."
**Related:** Jetpack Compose, test tag (accessibility identifier), idling resource, composable function (@Composable)
**Plain:** The starting tool for automatically testing screens built with Compose, Android's newer way of making interfaces.
**Simple:** A small stage where you put up one piece of scenery, poke it and see how it reacts.

### test tag (accessibility identifier)
**Meaning:** A stable, invisible identifier attached to an interface element so tests can find it regardless of its text or position. Compose uses testTag, UIKit and SwiftUI use accessibility identifiers, and neither is read aloud to users.
**Usage:** "Don't match on the button text, it's translated. Give it a test tag."
**Related:** UI test, Compose test rule (createComposeRule), accessibility label (content description), XCUITest (iOS UI Testing)
**Plain:** A hidden name tag on a button or field so automatic tests can find it reliably.
**Simple:** The asset sticker under an office chair: nobody sitting there sees it, but the inventory check finds the chair anywhere.

### idling resource
**Meaning:** An object registered with Espresso that reports whether background work such as a network call is still running. Espresso waits until it says idle before continuing, which replaces fixed sleeps and reduces random failures.
**Usage:** "Register an idling resource for the sync job and delete that five second sleep."
**Related:** Espresso (Android UI Testing), flaky test, UI test
**Plain:** A signal that tells the automatic test "I'm still busy" or "you can carry on now".
**Simple:** The "occupied" light on a plane restroom: you wait until it goes off instead of guessing how long.

### test coverage of app code
**Meaning:** The share of an app's lines or branches that automated tests execute, measured with tools such as JaCoCo, Kover or Xcode's coverage report. It shows untested areas but says nothing about whether the assertions are good.
**Usage:** "Coverage is decent overall, but the payment module has almost none."
**Related:** unit test, Coverage (Code Coverage in Analysis), regression test
**Plain:** How much of the app's code gets run during testing. A high number doesn't prove there are no bugs.
**Simple:** Knowing which rooms the inspector walked into tells you nothing about how carefully they looked.

### manual testing (QA pass)
**Meaning:** People using the app on real devices to check features before release, following a checklist or their own judgment. It finds problems automation misses, such as awkward gestures, glitches with poor signal or interruptions from calls.
**Usage:** "Do a QA pass on a small old phone and a tablet before we submit."
**Related:** exploratory testing, smoke test, beta tester, test matrix (device and OS matrix)
**Plain:** Real people try the app by hand to find things that are broken or feel wrong. QA means quality assurance.
**Simple:** A test drive: sensors can check the engine, but a person notices that the seat squeaks.

### exploratory testing
**Meaning:** Testing without a fixed script, where a tester probes the app and decides the next step from what they observe. On phones that means rotating mid-upload, switching apps, losing signal or denying permissions to see what breaks.
**Usage:** "Half an hour of exploratory testing with airplane mode toggling found two crashes."
**Related:** manual testing (QA pass), monkey test (UI Exerciser Monkey), Process Death, Configuration Change
**Plain:** Trying odd things on purpose, without a checklist, to discover problems nobody thought of.
**Simple:** A curious child with a new remote presses combinations the manual never mentioned.

### test matrix (device and OS matrix)
**Meaning:** The chosen set of devices, OS versions, screen sizes and languages that an app is tested on. Teams base it on their users' actual devices and add edge cases, since testing every combination is impossible.
**Usage:** "Add the oldest supported API level and one foldable to the matrix."
**Related:** Device Fragmentation (Android), Device Farm (Testing), Android API level (SDK version, minSdk, targetSdk), manual testing (QA pass)
**Plain:** The list of phone models and system versions the team checks the app on.
**Simple:** A shoe maker fits a handful of typical feet plus a very wide and a very narrow one, not every foot on earth.

### BrowserStack and Sauce Labs (device cloud)
**Meaning:** Commercial services that give remote access to many real phones and emulators over the internet, for manual sessions and automated test runs. Teams use them to cover devices and OS versions they don't own.
**Usage:** "Only one user reports it, on a phone we don't have. Open that model in the device cloud."
**Related:** Device Farm (Testing), Firebase Test Lab, test matrix (device and OS matrix), Appium
**Plain:** A website where you borrow real phones that sit in a data center and control them from your computer.
**Simple:** A tool library: borrow the rare drill for an afternoon instead of buying every drill there is.

### monkey test (UI Exerciser Monkey)
**Meaning:** Firing random taps, swipes and system events at an app to provoke crashes and freezes. Android's Monkey tool runs through adb, and giving it a seed lets you replay the same event sequence.
**Usage:** "Run Monkey overnight with a fixed seed so we can reproduce whatever it breaks."
**Related:** ADB (Android Debug Bridge), exploratory testing, ANR (Application Not Responding), pre-launch report
**Plain:** A program that jabs at the screen at random to see whether the app falls over.
**Simple:** Letting a toddler loose on the keyboard, with a recording so you can see which keys did the damage.

### dogfooding
**Meaning:** The team and wider company using their own app daily, usually through an internal testing track or TestFlight, before users get the update. It surfaces annoyances and crashes early, though staff devices and habits may differ from those of real users.
**Usage:** "We've been dogfooding the new editor for a week and everyone hates the save button's position."
**Related:** Internal Testing (Play), TestFlight (Distribution), beta tester, Firebase App Distribution
**Plain:** The makers use their own app before anyone else, so they feel the problems themselves.
**Simple:** A chef eats the new dish for lunch all week before putting it on the menu.

### beta tester
**Meaning:** Someone outside or inside the team who installs a pre-release version and reports bugs and impressions. Apps reach them through TestFlight, Google Play testing tracks or direct distribution services.
**Usage:** "A beta tester says the widget goes blank after a reboot."
**Related:** beta version, TestFlight (Distribution), Open Testing (Play), tester feedback and invite link
**Plain:** A person who tries an app early and tells the makers what goes wrong.
**Simple:** A friend who reads your draft letter and points out the typos before you send it.

### stack trace (crash trace)
**Meaning:** The list of method calls that were active when an app failed, with class, method and often line numbers. Mobile developers read it from Logcat, Xcode or a crash reporting tool, looking for the first frame in their own code.
**Usage:** "The top frames are framework code, scroll down to our first line in the trace."
**Related:** Crash Reporting (MetricKit / Symbolication), Logcat, Breadcrumbs (Crash Reports), Firebase Crashlytics
**Plain:** A trail showing which steps the app was in the middle of when it broke.
**Simple:** Footprints leading to the broken vase, showing which rooms someone walked through to get there.

### non-fatal error (handled exception)
**Meaning:** A failure the app catches and survives but still records in its crash reporting tool, such as a server response it couldn't parse. It reveals problems users feel that never show up in crash numbers.
**Usage:** "Log it as a non-fatal so we can see how often the payment screen silently fails."
**Related:** Crash Reporting SDK (Mobile), Firebase Crashlytics, Crash-Free Rate / ANR Rate (Vitals), error state (retry screen)
**Plain:** Something went wrong inside the app, but it kept running. The developers still get a note about it.
**Simple:** A waiter drops a spoon, fetches a new one and jots it down: dinner goes on, but the manager learns of it.

### tombstone (native crash dump)
**Meaning:** A report Android writes when native C or C++ code crashes, containing the signal, registers, backtrace and memory details of the process. Developers symbolize it with the unstripped native libraries from the same build.
**Usage:** "It's a SIGSEGV in the tombstone, run ndk-stack against our symbols."
**Related:** NDK (Native Development Kit), Crash Reporting (MetricKit / Symbolication), Logcat, JNI (Java Native Interface)
**Plain:** A detailed record Android keeps when the low-level part of an app crashes, so developers can work out why.
**Simple:** The flight recorder of a crashed process: it shows what the instruments read at the last moment.

### ANR trace
**Meaning:** A dump of all thread stacks taken when Android declares an app not responding. It shows what the main thread was doing or waiting for, such as disk access, a lock held by another thread or a slow broadcast receiver.
**Usage:** "The ANR trace shows main blocked on a lock the database thread is holding."
**Related:** ANR (Application Not Responding), Main Thread (UI Thread), StrictMode, Android Vitals
**Plain:** A snapshot of what every part of the app was doing at the moment it froze. ANR means Application Not Responding.
**Simple:** A photo of a traffic jam from above, showing which car is blocking the intersection.

### profiling (app profiling)
**Meaning:** Measuring where a running app spends CPU time, memory, network and battery, using tools such as Android Studio Profiler or Instruments. Useful results come from release-like builds on real, preferably modest, devices.
**Usage:** "Profile a release build on the cheap phone, the debug numbers on your flagship mean nothing."
**Related:** Instruments, Android Studio Profiler (Android Profiler), memory profiler, benchmark (mobile benchmark)
**Plain:** Watching an app while it runs to find out what makes it slow or drains the phone.
**Simple:** An energy meter on each appliance, so you learn it's the old freezer running up the bill.

### memory profiler
**Meaning:** A tool that shows an app's memory use over time, lists allocated objects and lets you capture heap snapshots. It helps find leaks, such as screens that stay in memory after they were closed.
**Usage:** "Open and close the screen five times in the memory profiler, five activity instances are still there."
**Related:** LeakCanary, Memory Graph / Leaks, heap, Retain Cycle
**Plain:** A tool that shows what is filling up the app's working memory and what never gets cleared away.
**Simple:** Checking the fridge shelf by shelf and finding last month's leftovers that nobody threw out.

### heap
**Meaning:** The memory area where an app's objects are allocated. On Android each app has a capped Java heap that varies by device, so large images or leaks can exhaust it even when the phone has plenty of free RAM.
**Usage:** "The heap keeps climbing each time we open the gallery, something isn't released."
**Related:** garbage collection pause, out-of-memory error (OOM), ARC (Automatic Reference Counting), memory profiler
**Plain:** The part of memory where an app keeps the things it creates while running. A phone only gives each app so much.
**Simple:** Your own shelf in a shared fridge: the fridge may have room, but your shelf is full.

### garbage collection pause
**Meaning:** A brief stop of app threads while the Android runtime frees objects that are no longer referenced. Modern collectors work mostly concurrently, but heavy allocation still causes frequent collections that can contribute to stutter.
**Usage:** "The trace shows GC running during every scroll, we're allocating in onDraw."
**Related:** ART (Android Runtime), allocation churn, heap, dropped frame (slow frame)
**Plain:** The system briefly tidies up unused memory, and the app may hiccup for a moment while it does.
**Simple:** A barber pauses mid-haircut to sweep up, because the floor has become too full to stand on.

### allocation churn
**Meaning:** Creating and discarding many short-lived objects in a short time, often inside scrolling, drawing or recomposition code. It keeps the garbage collector busy and costs CPU time, which can show up as stutter.
**Usage:** "Move the date formatter out of the row, creating one per bind is pure allocation churn."
**Related:** garbage collection pause, jank, memory profiler, ViewHolder pattern
**Plain:** The app keeps making things and throwing them away at once, which wastes effort and can make it jerky.
**Simple:** Using a new paper cup for every sip and then having to empty the trash every few minutes.

### bitmap memory
**Meaning:** The memory a decoded image occupies, roughly width times height times bytes per pixel, regardless of how small the compressed file is. A 4000 by 3000 photo at 4 bytes per pixel needs about 48 MB, so apps decode at display size.
**Usage:** "We're decoding the full photo for a thumbnail, that's why bitmap memory explodes."
**Related:** image loading library (Glide, Coil), image caching (mobile image cache), out-of-memory error (OOM), heap
**Plain:** A picture takes far more space in the phone's memory than its file suggests, because every dot is stored on its own.
**Simple:** A folded tent fits in a small bag but covers half the lawn once you set it up.

### out-of-memory error (OOM)
**Meaning:** A failure where an app can't get more memory, either because its Android heap limit is reached or because the system kills it for using too much. Large bitmaps, leaks and unbounded caches are typical causes.
**Usage:** "Low-end users hit OOM when they attach ten photos at once."
**Related:** bitmap memory, jetsam (out-of-memory termination, OOM kill), Low Memory Killer (LMK), memory warning (didReceiveMemoryWarning, onTrimMemory)
**Plain:** The app asks for more memory than the phone will give it and gets shut down.
**Simple:** Trying to pack one more suitcase into a car that is already full to the roof: the trip is off.

### frame rate (mobile FPS)
**Meaning:** How many new pictures per second the app and screen produce, which matters most during scrolling, gestures and animations. The target depends on the display, commonly 60 or 120, and idle screens may refresh more slowly to save power.
**Usage:** "The list drops well below 60 FPS when the shadows are on."
**Related:** dropped frame (slow frame), high refresh rate (ProMotion, 120 Hz), Frame Budget (60/90/120 Hz), vsync
**Plain:** How many pictures the screen shows each second. FPS means frames per second, and more looks smoother.
**Simple:** A flip book: flip many pages a second and the figure walks, flip few and it jerks.

### dropped frame (slow frame)
**Meaning:** A frame the app didn't finish before the display needed it, so the previous picture stays up one refresh longer. Several in a row are noticed as stutter, usually from heavy work on the main thread or costly drawing.
**Usage:** "We drop frames right when the images come in, decoding is happening on the main thread."
**Related:** jank, frozen frame, vsync, Main Thread (UI Thread)
**Plain:** The app was too slow preparing the next picture, so the screen showed the old one again and you saw a hitch.
**Simple:** A drummer misses one beat because they were turning a page, and everyone on the dance floor notices.

### frozen frame
**Meaning:** In Android's performance metrics, a frame that takes longer than 700 milliseconds to render, so the app appears stuck. It is far worse than an ordinary slow frame and often points to blocking work on the main thread.
**Usage:** "Vitals shows frozen frames on the settings screen, we read a large file there synchronously."
**Related:** dropped frame (slow frame), ANR (Application Not Responding), Android Vitals, jank
**Plain:** The picture stands still for most of a second or more, and the app feels like it has hung.
**Simple:** A video call where your friend's face is stuck mid-word long enough for you to ask "are you still there?"

### high refresh rate (ProMotion, 120 Hz)
**Meaning:** Displays that refresh up to 120 times per second, leaving about 8 milliseconds to prepare each frame instead of about 16 at 60. ProMotion is Apple's name, and these screens adjust their rate to the content to save power.
**Usage:** "It's smooth at 60 but misses the 120 Hz deadline on the newer phones."
**Related:** frame rate (mobile FPS), vsync, dropped frame (slow frame), Frame Budget (60/90/120 Hz)
**Plain:** Some screens update twice as often as usual. Motion looks smoother, but the app has half the time for each picture.
**Simple:** A juggler throwing twice as fast: prettier to watch, and half as long to catch each ball.

### vsync
**Meaning:** The signal tied to the display's refresh that tells the system when to start and show frames. On Android, Choreographer delivers it to apps, and iOS offers CADisplayLink, so drawing stays in step with the screen.
**Usage:** "Drive the animation from the vsync callback, not from a timer."
**Related:** Choreographer, frame rate (mobile FPS), dropped frame (slow frame), tearing
**Plain:** A steady tick from the screen saying "ready for the next picture", so the app draws in time with it.
**Simple:** Rowers pull on the caller's beat, so the oars don't clash halfway through a stroke.

### GPU rendering profile (HWUI bars)
**Meaning:** An Android developer option that overlays colored bars showing how long each stage of every frame took. Bars above the reference line mark frames that missed their deadline, giving a quick check before deeper tracing.
**Usage:** "Turn on profile HWUI rendering and scroll, the spikes line up with each new card."
**Related:** dropped frame (slow frame), Systrace / Perfetto, overdraw, jank
**Plain:** A setting that draws a little live chart on the screen showing which pictures took too long to make. GPU is the graphics chip.
**Simple:** A lap time board beside the track: any bar over the line shows that round was too slow.

### Layout Inspector
**Meaning:** An Android Studio tool that shows the live view or composable tree of a running app, with each element's properties and position. For Compose it can also show how often composables recompose or were skipped.
**Usage:** "Open Layout Inspector to see which parent is adding that mysterious padding."
**Related:** view hierarchy (view tree), recomposition count, view debugger (Debug View Hierarchy), Android Studio
**Plain:** A tool that lets a developer look inside a running screen and see what each part is and why it sits there.
**Simple:** An X-ray of a piece of furniture, showing which hidden screw holds the shelf crooked.

### view debugger (Debug View Hierarchy)
**Meaning:** Xcode's tool that pauses a running app and shows its views as layers you can rotate in 3D. It helps find hidden, overlapping, clipped or wrongly sized views and their constraints.
**Usage:** "The button doesn't respond because an invisible view sits on top, you can see it in the view debugger."
**Related:** Auto Layout, view hierarchy (view tree), Layout Inspector, Xcode
**Plain:** A view in Apple's developer program that pulls a screen apart into layers so you can see what covers what.
**Simple:** Lifting the sheets of a layered paper collage one by one to find the piece hiding underneath.

### recomposition count
**Meaning:** How many times a Compose function has run again since the screen appeared. A count that climbs quickly while nothing visible changes suggests unstable parameters or state being read too high in the tree.
**Usage:** "The header's recomposition count goes up on every scroll pixel, read the offset lower down."
**Related:** Recomposition (Compose), Compose stability (stable and unstable types), Layout Inspector, derivedStateOf
**Plain:** A counter of how often a piece of the screen was redone. Redoing it needlessly wastes effort.
**Simple:** If you rewrite the whole shopping list every time you add milk, a tally of rewrites would give you away.

### lazy loading
**Meaning:** Creating screens, data, images or modules only when they are first needed instead of at startup. In mobile apps it shortens launch and saves memory and mobile data, but needs placeholders and handling for slow or failed loads.
**Usage:** "Lazy load the map screen's setup, most sessions never open it."
**Related:** lazy list (LazyColumn, LazyRow), app startup optimization (deferred init), skeleton screen (shimmer), Paging library (Paging 3)
**Plain:** The app fetches or builds things only when you actually get to them, so it starts faster.
**Simple:** A waiter brings dessert when you order it, not all at once with the soup.

### app startup optimization (deferred init)
**Meaning:** Shortening launch by doing only what the first screen needs and postponing the rest, such as SDK setup, cache warming or database work, until later or to a background thread. The App Startup library and Baseline Profiles help on Android.
**Usage:** "Five SDKs initialize in Application.onCreate, defer everything that isn't needed for the first screen."
**Related:** Startup Time (Cold Start), Baseline Profile, time to initial display (TTID), Application Class
**Plain:** Making an app open faster by leaving less urgent chores for after the first screen is visible.
**Simple:** A shop unlocks the door first and restocks the back room while early customers browse.

### time to initial display (TTID)
**Meaning:** The time from launching an app until its first frame is drawn, even if that frame shows only a skeleton or loading indicator. Android logs it automatically as the "Displayed" line, and it differs between cold, warm and hot starts.
**Usage:** "TTID looks great, but that's just our spinner appearing."
**Related:** time to full display (TTFD), Startup Time (Cold Start), Macrobenchmark and Microbenchmark (Jetpack Benchmark), SplashScreen API (Android 12 launch screen)
**Plain:** How long it takes after tapping the icon until the app shows anything of its own.
**Simple:** The time until the theater curtain goes up, even if the actors aren't on stage yet.

### time to full display (TTFD)
**Meaning:** The time from launch until the real content is loaded and usable. Android can't guess that moment, so the app reports it with reportFullyDrawn, which also lets the system and benchmarks optimize for it.
**Usage:** "Call reportFullyDrawn when the feed is on screen so we can track TTFD."
**Related:** time to initial display (TTID), Baseline Profile, skeleton screen (shimmer), performance monitoring (Firebase Performance)
**Plain:** How long until you can actually read and use what you opened the app for.
**Simple:** Not when the restaurant seats you, but when the food is on the table.

### app size (download size vs install size)
**Meaning:** Download size is the compressed data transferred from the store, and install size is the space the app takes on the device before user data grows. Both depend on the device, since stores deliver only the needed resources and architectures.
**Usage:** "The bundle is big, but check the per-device download size in the console, that's what users see."
**Related:** App Thinning (Slicing), AAB (Android App Bundle), Resource Shrinking, APK Analyzer
**Plain:** One number is how much you have to download. The other is how much room the app then takes on your phone.
**Simple:** A flat-packed wardrobe is a slim box in the car and a large object in the bedroom.

### Battery Historian and energy log
**Meaning:** Tools for finding power drain: Battery Historian charts Android bug report data such as wakelocks, jobs and radio use over time, while Apple's Instruments and MetricKit report energy-related activity. Newer Android Studio versions show similar information in the profiler.
**Usage:** "The battery chart shows we wake the phone every minute all night."
**Related:** wakelock, Battery Impact (Mobile Perf), Doze, Instruments
**Plain:** Tools that show what used up the battery and when, so developers can fix the greedy parts.
**Simple:** An itemized phone bill for electricity: each line shows which activity cost you and at what hour.

### wakelock
**Meaning:** An Android mechanism that keeps the CPU, or in older forms the screen, awake while the device would otherwise sleep. A wakelock that is never released drains the battery badly, and Android Vitals flags excessive use.
**Usage:** "Release the wakelock in a finally block, or an exception leaves the phone awake all night."
**Related:** Doze, WorkManager, Foreground Service, Android Vitals
**Plain:** A request that tells the phone "don't doze off yet". Forget to cancel it and the battery runs down.
**Simple:** Propping open a fridge door while you unpack: fine for a minute, expensive if you walk away.

### startup trace (Perfetto trace)
**Meaning:** A timeline recording of threads, system events and app sections during launch, viewed in the Perfetto UI. It shows what blocks the first frame, such as class loading, disk reads or lock contention.
**Usage:** "The startup trace shows 300 ms of main thread time just inflating the hidden drawer."
**Related:** Systrace / Perfetto, app startup optimization (deferred init), time to initial display (TTID), Baseline Profile
**Plain:** A detailed timeline of everything that happens while the app opens, used to spot the slow steps.
**Simple:** Filming your morning routine to discover that ten minutes go on searching for keys.

### benchmark (mobile benchmark)
**Meaning:** A repeatable measurement of speed, such as startup time or scrolling smoothness, run many times on a real device under controlled conditions. Jetpack Macrobenchmark and XCTest performance tests are typical tools.
**Usage:** "Run the startup benchmark before and after, ten iterations on the same phone."
**Related:** Macrobenchmark and Microbenchmark (Jetpack Benchmark), performance regression, profiling (app profiling), Thermal Throttling
**Plain:** A fair, repeated timing test that tells whether a change made the app faster or slower.
**Simple:** Timing your run on the same track several times, not once downhill with the wind behind you.

### performance monitoring (Firebase Performance)
**Meaning:** Collecting speed data from real users' devices, such as app start, screen rendering and network request times. Firebase Performance Monitoring is one SDK for this, letting you break results down by device, version and country.
**Usage:** "In production monitoring the checkout request is slow only on mobile networks."
**Related:** Firebase, Android Vitals, Instruments Signpost / MetricKit, Phased Rollout Monitoring
**Plain:** Measuring how fast the app is on people's own phones, not just in the office.
**Simple:** A delivery firm tracking how long real parcels take, instead of trusting one trial run on an empty road.

### performance regression
**Meaning:** A change that makes a newer app version slower, heavier or more power hungry than the one before. Teams catch it with benchmarks in CI and by comparing field metrics between releases.
**Usage:** "Startup got noticeably slower in this release, bisect it before the rollout continues."
**Related:** benchmark (mobile benchmark), Performance Budget (Mobile), Phased Rollout Monitoring, regression test
**Plain:** An update that makes the app slower than it used to be.
**Simple:** After new shoes, your usual walk to work suddenly takes longer: something in the change is holding you back.

### memory warning (didReceiveMemoryWarning, onTrimMemory)
**Meaning:** A callback from the operating system asking an app to give back memory, for example by clearing image caches. Apps that ignore pressure are more likely to be killed, and newer Android versions send fewer trim levels than older ones.
**Usage:** "Empty the thumbnail cache on a memory warning, we can reload it from disk."
**Related:** Low Memory Killer (LMK), jetsam (out-of-memory termination, OOM kill), image caching (mobile image cache), out-of-memory error (OOM)
**Plain:** The phone tells the app it is running short of memory and asks it to let go of what it can.
**Simple:** "We need the space": you clear your spare chairs from the hall before someone else carries you out with them.

### thermal state
**Meaning:** The system's report of how hot the device is and how much it is throttling, available through thermal APIs on iOS and Android. Apps can respond by lowering frame rate, video quality or background work before the system forces it.
**Usage:** "When the thermal state turns serious, drop the camera preview to a lower resolution."
**Related:** Thermal Throttling, frame rate (mobile FPS), Battery Impact (Mobile Perf)
**Plain:** A reading of how warm the phone is. A hot phone slows down, so a good app eases off.
**Simple:** A cyclist on a hot day shifts to an easier gear before they are forced to stop.

### user feedback (in-app feedback)
**Meaning:** A way for users to send comments or bug reports from inside the app, often with a screenshot, app version, device model and logs attached. It gathers problems privately before they turn into store reviews.
**Usage:** "The in-app report includes the device and build number, so we don't have to ask."
**Related:** shake to report, Ratings & Reviews Prompt (In-App Review), Breadcrumbs (Crash Reports), tester feedback and invite link
**Plain:** A button in the app for telling the makers what is wrong, with useful technical details sent along.
**Simple:** A comment card on the café table that already has your table number and order printed on it.

### shake to report
**Meaning:** A gesture that opens a bug report form when the user shakes the phone, often attaching a screenshot and logs. It is common in internal and beta builds, and apps that keep it in production should let users turn it off.
**Usage:** "QA, just shake the phone when it glitches and the logs come with the ticket."
**Related:** user feedback (in-app feedback), debug menu (developer menu), dogfooding
**Plain:** Shake the phone and a form pops up to report a problem.
**Simple:** Like shaking a vending machine that ate your coin, except this one asks politely what happened.

### debug menu (developer menu)
**Meaning:** A hidden screen in test builds for switching servers, toggling feature flags, viewing logs or resetting state. It should be compiled out of release builds or protected, because it can expose internals.
**Usage:** "Point the app at staging from the debug menu, no need for a new build."
**Related:** Build Variants (Gradle build types, product flavors), Feature Flag (Mobile), Environment Config (Secrets in Mobile Builds), shake to report
**Plain:** A secret settings page for developers and testers that ordinary users shouldn't see.
**Simple:** The service panel behind an elevator's locked flap: technicians use it, passengers never need it.

### Flipper
**Meaning:** A desktop debugging platform from Meta for inspecting mobile apps, including layouts, network traffic, databases and logs, through plugins. React Native once bundled it but has moved to React Native DevTools, so new projects rarely set it up.
**Usage:** "Remove the Flipper setup during the upgrade, it only breaks the iOS build now."
**Related:** React Native, Charles Proxy and Proxyman, Layout Inspector
**Plain:** A computer program for peeking inside a running phone app. It is used much less than before.
**Simple:** An older diagnostic box a mechanic plugged into cars, mostly replaced by a newer built-in one.

### Charles Proxy and Proxyman
**Meaning:** Desktop programs that sit between a phone or simulator and the internet to show the app's HTTP and HTTPS requests during development. Reading HTTPS requires installing and trusting their certificate, which Android apps only accept if their network security config allows it.
**Usage:** "Check in Proxyman whether the app sends the auth header at all."
**Related:** Traffic Interception (MITM Proxy), mitmproxy, Network Security Config, SSL Pinning (Certificate Pinning)
**Plain:** Tools that let a developer read what their app sends to and receives from the server.
**Simple:** A mail room where you open your own outgoing letters to check what actually went into them.
