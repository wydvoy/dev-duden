# Desktop testing

Testing and automating desktop apps.

### unit test (desktop logic)
**Meaning:** A fast automated test of view models, services and file formats that runs without opening a window. It works only if that logic is separated from controls and event handlers, which is a main reason for patterns such as MVVM.
**Usage:** "Write a unit test that checks Save stays disabled until the title is filled in."
**Related:** view model (ViewModel class), mock (fake file system, fake dialog), MVVM (Model-View-ViewModel), end-to-end test (UI automation test)
**Plain:** A small automatic check of one piece of the program's thinking, without showing anything on screen.
**Simple:** Testing a doorbell's battery and button on the workbench before mounting it on the door.

### end-to-end test (UI automation test)
**Meaning:** A test that starts the real desktop app and operates it through clicks, keystrokes and visible controls, usually via the system's accessibility interfaces. It covers the whole path but is slower and breaks more easily than unit tests.
**Usage:** "Keep the end-to-end tests to the main flows: open, edit, save, reopen."
**Related:** test automation ID (AutomationId, accessibilityIdentifier), flaky test (GUI test timing), unit test (desktop logic), UI Automation
**Plain:** A robot user works the program the way a person would and checks that the whole task succeeds.
**Simple:** Taking a new bicycle for a ride around the block, not just checking each part on the bench.

### test automation ID (AutomationId, accessibilityIdentifier)
**Meaning:** A fixed identifier set on a control so test tools can find it regardless of its visible text, position or language. Windows UI Automation calls it AutomationId and Apple platforms call it accessibilityIdentifier.
**Usage:** "Give the export button an automation ID, the test can't rely on the caption once it's translated."
**Related:** end-to-end test (UI automation test), accessible name (control name for screen readers), UI Automation, localization testing
**Plain:** A hidden name tag on a button or field, so automatic tests always find the right one.
**Simple:** A numbered sticker under each chair: you can move or repaint the chair and still know which one it is.

### Playwright for Electron
**Meaning:** Playwright's support for launching an Electron app from a test script, getting its windows as pages, clicking and asserting in them, and running code in the main process. Native menus and system dialogs are outside the web page and usually need stubbing.
**Usage:** "The Playwright test stubs the open-file dialog in the main process and returns a fixture path."
**Related:** Electron, end-to-end test (UI automation test), main process, mock (fake file system, fake dialog)
**Plain:** A testing tool that can start an app built with web technology and use it automatically, like a very fast tester.
**Simple:** A player piano working the keys from a roll, so you can hear whether each note still sounds.

### WebdriverIO (tauri-driver)
**Meaning:** A JavaScript test framework that drives apps through the WebDriver protocol. It can test Electron apps through its Electron service, and Tauri apps through tauri-driver, which wraps the platform's web view driver on Windows and Linux. macOS needs a different driver.
**Usage:** "Start tauri-driver and point WebdriverIO at the built binary."
**Related:** WebDriver, Tauri, Playwright for Electron, end-to-end test (UI automation test)
**Plain:** A tool that sends standard remote-control commands to an app to click and type for testing.
**Simple:** One universal remote control that works different TVs, as long as each has a receiver for it.

### WinAppDriver (Appium Windows driver)
**Meaning:** A Microsoft service that automates Windows apps through the WebDriver protocol and is used underneath Appium's Windows driver. Microsoft no longer maintains it, so teams often weigh alternatives such as FlaUI.
**Usage:** "Our old suite still runs on WinAppDriver, but new tests go to FlaUI."
**Related:** UI Automation, Appium, FlaUI, test automation ID (AutomationId, accessibilityIdentifier)
**Plain:** An older helper that lets test scripts click and type in Windows programs.
**Simple:** An aging stand-in who can still press the buttons on cue, though nobody is training them in new tricks.

### XCUITest (XCTest on Mac)
**Meaning:** The interface testing part of Apple's XCTest framework. For Mac apps it launches the app, finds windows, menus and controls through accessibility data, performs clicks and key presses, and checks the results from Xcode or the command line.
**Usage:** "The XCUITest opens File, New from the menu bar and checks that a second window appears."
**Related:** XCTest, Xcode, test automation ID (AutomationId, accessibilityIdentifier), end-to-end test (UI automation test)
**Plain:** Apple's built-in toolkit for writing automatic checks of Mac apps, including ones that click through the screen.
**Simple:** A checklist that carries itself out: open this menu, choose that item, confirm the window showed up.

### pytest-qt
**Meaning:** A pytest plugin for testing PyQt and PySide applications. Its qtbot fixture clicks and types into widgets and waits for signals, so tests can handle work that finishes later.
**Usage:** "Use qtbot.waitSignal so the test waits for the worker to finish instead of sleeping."
**Related:** Qt, signals and slots, PySide, unit test (desktop logic)
**Plain:** An add-on that lets Python developers test the windows of apps built with the Qt toolkit.
**Simple:** A stagehand who presses a button and then waits for the curtain to move before ticking the box.

### Dogtail (AT-SPI test automation)
**Meaning:** A Python library for automating Linux desktop apps through AT-SPI, the accessibility interface. It finds widgets by name and role, so controls that a screen reader can't see are also hard to test.
**Usage:** "Dogtail can't find the button because it has no accessible name."
**Related:** AT-SPI, accessible name (control name for screen readers), end-to-end test (UI automation test), Wayland compositor
**Plain:** A testing tool for Linux programs that finds buttons using the same descriptions that help blind users.
**Simple:** Finding a room by the signs on the doors: a door without a sign is easy to miss.

### screenshot test (visual regression test)
**Meaning:** A test that captures a window or control and compares it with an approved image, flagging changed pixels. On desktop, fonts, scaling and themes differ between systems, so baselines are usually kept per platform.
**Usage:** "The screenshot test failed, the new padding pushed the button down, approve it if that's intended."
**Related:** baseline image, font rendering (text antialiasing), scale factor (device pixel ratio), end-to-end test (UI automation test)
**Plain:** The computer takes a picture of the screen and compares it with a saved good one to spot unplanned changes.
**Simple:** A spot-the-difference puzzle solved by machine: yesterday's photo of the shop window next to today's.

### flaky test (GUI test timing)
**Meaning:** A test that passes and fails on the same code. In desktop UI tests the usual causes are clicking before a window is ready, animations, another window taking focus and fixed sleeps. Waiting for a specific condition is the normal cure.
**Usage:** "That test is flaky on the runner, replace the two-second sleep with a wait for the dialog."
**Related:** end-to-end test (UI automation test), focus stealing, explicit wait, CI runner for desktop builds (Windows and macOS runners)
**Plain:** A check that sometimes fails even though nothing is broken, so people stop trusting it.
**Simple:** Knocking before someone has reached the door: some days they're quick enough, other days you think nobody's home.

### smoke test (installer smoke test)
**Meaning:** A short check of the packaged release: install it, launch it, perform one basic action and uninstall. It catches missing files, runtime or signing problems that tests on the developer's build folder never see.
**Usage:** "Run the installer smoke test before publishing, last time a DLL was missing from the package."
**Related:** clean machine test (fresh VM), release pipeline (build, sign, notarize, publish), build artifact (installer artifact), upgrade test (old version to new)
**Plain:** A quick first check that the finished download installs and opens at all.
**Simple:** Switching on a new lamp in the shop before buying it: no deep inspection, just whether it lights.

### clean machine test (fresh VM)
**Meaning:** Installing and running a build on a system that has never had development tools or earlier versions, usually a fresh virtual machine. It reveals dependencies that only worked because the developer's computer happened to have them.
**Usage:** "Works on my PC, but the clean machine test says the Visual C++ runtime is missing."
**Related:** virtual machine snapshots (test VM), smoke test (installer smoke test), runtime dependency, Windows Sandbox
**Plain:** Trying the program on a computer with nothing extra on it, just like a new customer's.
**Simple:** Following your own recipe in a friend's bare kitchen shows which ingredients you forgot to list.

### virtual machine snapshots (test VM)
**Meaning:** Saved states of a test virtual machine that can be restored quickly. Testers take one before installing, try an installer or upgrade, then roll back to get the same untouched Windows or Linux system again.
**Usage:** "Revert to the clean snapshot before you test the next installer build."
**Related:** virtual machine, clean machine test (fresh VM), upgrade test (old version to new), hypervisor
**Plain:** A bookmark of a pretend computer's exact condition, so you can jump back after experimenting.
**Simple:** Saving a game before a tricky level and reloading it as often as you like.

### test matrix (OS version matrix)
**Meaning:** The list of combinations a release is tested on, such as operating system versions, x64 and ARM processors, display scaling, languages and install types. Since testing everything is impractical, it is chosen from what users actually run.
**Usage:** "Add Windows on ARM with 150 percent scaling to the test matrix."
**Related:** system requirements, CI runner for desktop builds (Windows and macOS runners), scale factor (device pixel ratio), GitHub Actions matrix build
**Plain:** A table of the different kinds of computers the team promises to try before releasing.
**Simple:** A shoe maker trying a new model on several foot sizes and widths, not only their own.

### upgrade test (old version to new)
**Meaning:** Installing a new release over older versions that hold real settings and documents, then checking that data migrates, the update succeeds and nothing is left doubled. Users skip versions, so test from more than just the previous one.
**Usage:** "The upgrade test from two versions back lost the recent files list."
**Related:** data migration, auto-update, backward compatibility, virtual machine snapshots (test VM)
**Plain:** Checking that people who already use the app can move to the new version without losing anything.
**Simple:** Moving house and checking on arrival that every box from the old place is there and unbroken.

### beta tester (beta program)
**Meaning:** A person outside the team who uses prerelease builds on their own computer and reports problems. A desktop beta program usually has its own update channel, a way to send logs and a route back to stable.
**Usage:** "Push the build to the beta channel and let the testers try it on their odd setups for a week."
**Related:** release channel, dogfooding, TestFlight for Mac, crash reporting
**Plain:** Someone who tries a new version early, knowing it may have faults, and tells the makers what they find.
**Simple:** Friends who taste a new recipe before it goes on the menu and say what's off.

### TestFlight for Mac
**Meaning:** Apple's service for distributing beta builds of Mac apps through App Store Connect. Testers are invited by email or a public link, install through the TestFlight app and can send feedback. External testing requires a beta review.
**Usage:** "Upload the build to App Store Connect and add it to the external TestFlight group."
**Related:** App Store Connect, beta tester (beta program), Mac App Store, notarization
**Plain:** Apple's official way to let invited people try a Mac app before it is released.
**Simple:** A preview screening: invited guests see the film early and hand back comment cards.

### CI runner for desktop builds (Windows and macOS runners)
**Meaning:** A machine that builds and tests the app automatically in continuous integration (CI). Desktop projects need a runner per target system, since Mac builds and signing require macOS, and UI tests need a logged-in graphical session.
**Usage:** "The macOS runner is the bottleneck, both the build and notarization wait on it."
**Related:** GitHub Actions matrix build, self-hosted runner, release pipeline (build, sign, notarize, publish), code signing in CI
**Plain:** An automatic worker computer that builds the program. For Windows and Mac versions you normally need one of each.
**Simple:** Baking bread and making ice cream: you need an oven for one and a freezer for the other.

### GitHub Actions matrix build
**Meaning:** A GitHub Actions workflow whose matrix strategy runs the same job for several combinations, such as Windows, macOS and Linux runners or different processor architectures, so one push produces installers for each platform.
**Usage:** "Add ubuntu to the matrix and the workflow will build the AppImage too."
**Related:** CI runner for desktop builds (Windows and macOS runners), build artifact (installer artifact), workflow, test matrix (OS version matrix)
**Plain:** You write the build steps once, and the service repeats them on each kind of computer you list.
**Simple:** One set of instructions handed to three bakers, each with a different oven, all working at the same time.

### build artifact (installer artifact)
**Meaning:** A file a pipeline run produces and keeps, such as an MSI, DMG, AppImage or the debug symbols that go with it. Testing and publishing the same stored file ensures that what ships is what was checked.
**Usage:** "Don't rebuild for release, promote the installer artifact that QA already tested."
**Related:** release pipeline (build, sign, notarize, publish), GitHub Actions matrix build, debug symbols, checksum
**Plain:** The finished product that comes out of the automatic build, saved so it can be tested and handed out.
**Simple:** The printed proof of a poster that everyone approved, which is then the exact one copied.

### code signing in CI
**Meaning:** Signing release files automatically in the pipeline while keeping private keys protected. Common setups keep keys in a hardware module or cloud signing service, or inject certificates as secrets only for trusted release jobs.
**Usage:** "Forks must never get the signing secrets, so signing runs only on tagged builds from our repo."
**Related:** code signing certificate, secrets management, hardware security module, release pipeline (build, sign, notarize, publish)
**Plain:** The build machine stamps the program with the maker's digital signature without handing the stamp to anyone who asks.
**Simple:** An assistant can have letters sealed at a locked stamping machine but never takes the seal home.

### release pipeline (build, sign, notarize, publish)
**Meaning:** The automated steps that turn a tagged commit into a downloadable desktop release: build per platform, sign, notarize the Mac build with Apple, package, upload and update the feed that the auto-updater reads.
**Usage:** "Tag the commit and the release pipeline does the rest, including the update feed."
**Related:** code signing in CI, notarization, auto-update, build artifact (installer artifact)
**Plain:** A fixed chain of automatic steps that turns the programmers' code into a file you can safely download.
**Simple:** A bottling line: fill, cap, label and box, in the same order every time with no step skipped.

### mock (fake file system, fake dialog)
**Meaning:** A stand-in for something a test can't or shouldn't use for real, such as the file system, a file picker, the clock or the tray. The app reaches these through interfaces, and the test supplies controlled answers, including errors.
**Usage:** "Use a fake dialog service that returns Cancel and check nothing gets written."
**Related:** dependency injection (DI container in desktop apps), unit test (desktop logic), test double, interface
**Plain:** A pretend version of a part of the computer, so tests can run without touching real files or opening windows.
**Simple:** A fire drill uses a pretend fire: you see how people react without burning anything.

### bug report template (steps to reproduce)
**Meaning:** A form that asks reporters for the app version, operating system, steps to reproduce, expected and actual behavior, and logs. For desktop apps, display setup, install method and plugins are often what explains the problem.
**Usage:** "The report has no steps to reproduce, ask them to fill in the template."
**Related:** about dialog (version info), logging (app log file), issue tracker, crash reporting
**Plain:** A short list of questions that helps you describe a problem well enough for someone else to see it happen.
**Simple:** A doctor asking where it hurts, since when and what you did before, instead of guessing from "I feel bad".

### accessibility testing (keyboard and screen reader pass)
**Meaning:** Checking that the app works without a mouse and without sight: Tab through every screen, then use it with Narrator, NVDA or VoiceOver. Also test high contrast and large text. Automated checkers find only part of the problems.
**Usage:** "Do a keyboard-only pass on the new dialog, I got trapped in the color picker."
**Related:** keyboard navigation (full keyboard access), accessible name (control name for screen readers), focus ring (focus indicator), color contrast (contrast ratio)
**Plain:** Trying the program the way people with disabilities would, to make sure they can use it too.
**Simple:** Pushing a stroller through a building to find the spots where only stairs lead onward.

### localization testing
**Meaning:** Running the app in each supported language and region to check that translations fit their controls, nothing stays untranslated, and dates, numbers, sorting and right-to-left layouts behave. Pseudolocalization catches many problems before translation.
**Usage:** "German strings are cut off in the toolbar, localization testing should have caught that."
**Related:** pseudolocalization, text truncation (ellipsis), bidirectional text (bidi), locale
**Plain:** Checking that the program still looks and reads right in other languages and countries.
**Simple:** Trying a translated board game to see that the longer words still fit on the cards.
