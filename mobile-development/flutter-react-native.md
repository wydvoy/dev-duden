# Flutter and React Native

Terms from building apps with Flutter and React Native.

### widget tree
**Meaning:** The nested structure of Flutter widgets that describes a screen. Widgets are lightweight, immutable descriptions, and Flutter matches them against an element tree to update what is actually rendered.
**Usage:** "The widget tree is eight levels deep here, pull the card into its own widget."
**Related:** RenderObject (render tree), BuildContext, widget rebuild (unnecessary rebuilds), StatelessWidget
**Plain:** In Flutter, a screen is described as boxes inside boxes, each one a building block.
**Simple:** A set of nesting instructions: the page holds a column, the column holds a row, the row holds a button.

### RenderObject (render tree)
**Meaning:** The Flutter object that does the actual sizing, positioning, painting and hit testing. RenderObjects form the render tree, are longer lived than widgets and are created or updated by certain widgets through their elements.
**Usage:** "For that custom layout we may need our own RenderObject instead of stacking widgets."
**Related:** widget tree, BoxConstraints (constraints go down, sizes go up), CustomPainter, Element
**Plain:** The working part behind a Flutter building block that measures it and draws it on screen.
**Simple:** The widget is the order form, and this is the builder who measures and puts up the shelf.

### Flutter widget lifecycle (initState, dispose)
**Meaning:** The methods Flutter calls on a State object. initState runs once when it is inserted in the tree, build runs repeatedly, didUpdateWidget runs when the parent passes a new widget, and dispose releases controllers and subscriptions.
**Usage:** "Create the controller in initState and cancel the subscription in dispose."
**Related:** StatefulWidget, setState, mounted check, BuildContext across async gaps
**Plain:** The moments in a screen part's life when it is set up, redrawn and cleaned away.
**Simple:** Renting a stall: you set it up on opening day, serve customers, then pack everything when you leave.

### MaterialApp and Scaffold (Flutter)
**Meaning:** MaterialApp is the top-level Flutter widget that sets up theming, navigation and localization for a Material Design app. Scaffold gives a single screen its structure: app bar, body, drawer, bottom bar and floating action button.
**Usage:** "There's no Scaffold above this widget, that's why the snackbar call fails."
**Related:** ThemeData, widget tree, AppBar, Material Design
**Plain:** One sets up the whole app's look and page switching, the other lays out a single page.
**Simple:** The building's style rules versus the floor plan of one room with its shelf, table and door.

### Row, Column and Stack (Flutter)
**Meaning:** Flutter's basic layout widgets. Row places children side by side, Column places them top to bottom, and Stack lays them on top of each other, where Positioned can pin a child to an edge.
**Usage:** "Use a Stack to put the badge over the avatar, not nested Rows."
**Related:** Expanded and Flexible, widget tree, Positioned, RenderFlex overflowed (yellow and black stripes)
**Plain:** Three ways to arrange things on screen: across, down or one over another.
**Simple:** Books stand side by side on a shelf, the shelves sit one below another, and a sticker lies on top of a book cover.

### Expanded and Flexible
**Meaning:** Flutter widgets that share the free space inside a Row, Column or Flex according to their flex factor. Expanded forces its child to fill its share, while Flexible lets the child be smaller.
**Usage:** "Wrap the title in Expanded so long names don't push the icon off screen."
**Related:** Row, Column and Stack (Flutter), RenderFlex overflowed (yellow and black stripes), BoxConstraints (constraints go down, sizes go up)
**Plain:** They tell a part of the screen to take some of the leftover room, either all of its share or only what it needs.
**Simple:** Splitting a bench: one person must stretch over their whole portion, another may just sit in part of theirs.

### RenderFlex overflowed (yellow and black stripes)
**Meaning:** A Flutter layout error meaning the children of a Row or Column need more space than is available. In debug builds the overflow edge shows yellow and black stripes. Fixes include Expanded, Flexible, wrapping or scrolling.
**Usage:** "RenderFlex overflowed by 24 pixels as soon as the keyboard opens, make the form scrollable."
**Related:** Expanded and Flexible, SingleChildScrollView, BoxConstraints (constraints go down, sizes go up)
**Plain:** The screen parts don't fit in the space, and Flutter marks the spot with warning stripes while you build the app.
**Simple:** Too many suitcases for the car trunk: the lid won't close, and you can see exactly which side sticks out.

### ListView.builder
**Meaning:** A Flutter constructor that builds list items on demand as they scroll into view, using an item count and a builder function. It suits long or endless lists, unlike passing every child up front.
**Usage:** "Switch to ListView.builder, building two thousand tiles at once freezes the screen."
**Related:** ListView, LazyColumn, Sliver, widget rebuild (unnecessary rebuilds)
**Plain:** A scrolling list that only creates the rows you can currently see, plus a few nearby.
**Simple:** A waiter bringing dishes as you finish the last one, instead of setting the whole menu on the table.

### Container and SizedBox
**Meaning:** Two common Flutter box widgets. SizedBox only forces a width or height or adds a gap. Container combines padding, margin, decoration, alignment and size, so it is heavier and only needed when you use several of those.
**Usage:** "Use SizedBox for the gap, there's no reason for an empty Container."
**Related:** Padding, BoxDecoration, BoxConstraints (constraints go down, sizes go up)
**Plain:** One is a simple spacer of a set size, the other a box you can also color, pad and border.
**Simple:** A plain spacer block versus a picture frame with matting, border and background.

### BoxConstraints (constraints go down, sizes go up)
**Meaning:** The minimum and maximum width and height a Flutter parent gives its child. The child picks a size within them and reports it back, then the parent decides where to place it. Many layout surprises come from this rule.
**Usage:** "Setting width does nothing because the parent passes tight constraints."
**Related:** RenderObject (render tree), LayoutBuilder, unbounded height error (Vertical viewport was given unbounded height)
**Plain:** The outer box says how big the inner one may be, the inner one chooses, and the outer one puts it in place.
**Simple:** A parent says spend between five and ten euros, the child picks a toy and shows the price, then the parent finds a shelf for it.

### unbounded height error (Vertical viewport was given unbounded height)
**Meaning:** A Flutter layout error raised when a scrolling widget, such as a ListView inside a Column, gets no height limit and can't decide how tall to be. Give it bounds with Expanded or a SizedBox, or combine the scrolling into one.
**Usage:** "Wrap the ListView in Expanded to fix the unbounded height error."
**Related:** BoxConstraints (constraints go down, sizes go up), ListView.builder, Expanded and Flexible, CustomScrollView
**Plain:** A scrolling list was told it may be as tall as it likes, and Flutter can't work with that.
**Simple:** Asking a painter for a scroll of any length without a wall size. They can't start until you give a limit.

### GestureDetector and InkWell
**Meaning:** Two Flutter widgets that react to touches. GestureDetector reports taps, drags and other gestures without visual feedback. InkWell handles taps and shows a Material ripple, and it needs a Material widget above it to draw on.
**Usage:** "Use InkWell here, users can't tell the card is tappable with a plain GestureDetector."
**Related:** Material Design, onTap, widget tree
**Plain:** Both make something respond to your finger. One stays silent on screen, the other shows a ripple.
**Simple:** A silent push plate versus a button that lights up when pressed so you know it heard you.

### MediaQuery and LayoutBuilder
**Meaning:** Two ways to adapt Flutter layouts. MediaQuery reads information about the screen or window, such as size, padding and text scale. LayoutBuilder gives the constraints of the parent, so a widget can respond to the space it actually has.
**Usage:** "On tablets the card sits in a narrow column, so use LayoutBuilder, not the screen width."
**Related:** BoxConstraints (constraints go down, sizes go up), responsive design, SafeArea
**Plain:** One asks how big the whole screen is, the other how much room this particular spot has.
**Simple:** Knowing the size of the house doesn't tell you whether a sofa fits the small study. You measure the room.

### ThemeData
**Meaning:** The Flutter object that holds an app's visual settings, such as color scheme, text styles and component styles. Set on MaterialApp, it is read anywhere below with Theme.of(context).
**Usage:** "Don't hardcode that blue, take it from ThemeData so dark mode works."
**Related:** MaterialApp and Scaffold (Flutter), ColorScheme, BuildContext, Material Design
**Plain:** One central list of the app's colors and text styles that every screen follows.
**Simple:** A school uniform rule: change it once and every pupil's outfit follows.

### const constructor (Flutter const widgets)
**Meaning:** A constructor that lets Dart create a widget at compile time when all its arguments are constant. Identical const widgets are the same instance, so Flutter can skip rebuilding that subtree when the parent rebuilds.
**Usage:** "Add const to those icons, the linter is flagging them and they rebuild for nothing."
**Related:** widget rebuild (unnecessary rebuilds), widget tree, Dart, StatelessWidget
**Plain:** Marking a screen part as never changing, so Flutter doesn't redo it every time.
**Simple:** A printed sign on a wall. While the menu board beside it is rewritten daily, nobody repaints the exit sign.

### widget rebuild (unnecessary rebuilds)
**Meaning:** Flutter calling a build method again after state or an inherited value changes. Rebuilds are normally cheap, but heavy work in build or too wide a rebuild can cause jank. Splitting widgets and using const limits them.
**Usage:** "Typing in the search field rebuilds the whole page, move the state down."
**Related:** const constructor (Flutter const widgets), setState, Flutter DevTools, jank
**Plain:** Flutter redrawing its description of the screen. Doing it for parts that didn't change wastes effort and can cause stutter.
**Simple:** Reprinting an entire newspaper to correct one headline, when one small patch would do.

### BuildContext across async gaps
**Meaning:** Using a widget's BuildContext after an await, by which time the widget may have been removed from the tree. The analyzer warns about it. Check mounted first, or capture what you need, such as a Navigator, before awaiting.
**Usage:** "Lint says BuildContext across async gaps, add a mounted check before the navigation."
**Related:** mounted check, Future (Dart Future), Flutter widget lifecycle (initState, dispose)
**Plain:** After waiting for something, the screen you started from may be gone, so don't use its address blindly.
**Simple:** You leave to fetch a coffee for a colleague, and when you return, check they are still at that desk.

### mounted check
**Meaning:** Testing whether a Flutter State or BuildContext is still in the widget tree, using its mounted property, before calling setState or using the context after asynchronous work. It prevents errors after the user has left the screen.
**Usage:** "Put if (!mounted) return right after the await."
**Related:** BuildContext across async gaps, setState, Flutter widget lifecycle (initState, dispose)
**Plain:** Asking "is this screen still showing?" before updating it.
**Simple:** Before posting a reply on a whiteboard, you look whether the board is still hanging on the wall.

### Future (Dart Future)
**Meaning:** A Dart object for a single value or error that arrives later, used for network calls, file access and plugin methods in Flutter. You read it with await, or show it with FutureBuilder.
**Usage:** "Create the Future in initState, or FutureBuilder fires the request on every rebuild."
**Related:** Stream (Dart Stream), async and await, FutureBuilder, Dart event loop and microtask queue
**Plain:** A promise that a result will come later, so the app can keep responding while it waits.
**Simple:** A pager from a food stand. It isn't the meal, but it will buzz when the meal is ready.

### Stream (Dart Stream)
**Meaning:** A Dart sequence of values and errors delivered over time, used in Flutter for things like location updates, database watches and BLoC states. StreamBuilder rebuilds on each event, and manual subscriptions must be canceled.
**Usage:** "Cancel the location Stream subscription in dispose or it keeps running."
**Related:** Future (Dart Future), StreamBuilder, Bloc event and state, Flutter widget lifecycle (initState, dispose)
**Plain:** A flow of updates arriving one after another, which the app listens to.
**Simple:** A news ticker: items keep arriving, and you read them until you walk away from the screen.

### Dart event loop and microtask queue
**Meaning:** Each Dart isolate runs one thing at a time from two queues. After the current code finishes, all microtasks run first, then the next event, such as a timer, tap or I/O result. Long synchronous work blocks both and freezes the UI.
**Usage:** "await doesn't move the parsing off the main isolate, the event loop is still blocked."
**Related:** isolate, Future (Dart Future), async and await, jank
**Plain:** Dart works through its waiting jobs one at a time, with small urgent ones jumping ahead.
**Simple:** A single clerk first clears the sticky notes on the desk, then calls the next person in line.

### Dart null safety (late, ?, !)
**Meaning:** Dart's type rules that a variable can't hold null unless its type ends with a question mark. The ! operator asserts a value isn't null and throws if it is, and late delays initialization until before first use.
**Usage:** "That ! on the route argument is what crashes in production, handle the null properly."
**Related:** late variable, type promotion, Flutter widget lifecycle (initState, dispose)
**Plain:** The language forces you to say which values may be empty, and warns before an empty one is used by mistake.
**Simple:** A box labeled "may be empty" must be checked before you reach in. Saying "trust me" and being wrong hurts.

### Dart records and patterns
**Meaning:** Records are anonymous, immutable groups of values, such as a name and an age returned together. Patterns check the shape of data and unpack it into variables, in declarations, switch statements and if-case.
**Usage:** "Return a record with the items and the total instead of creating a class for it."
**Related:** switch expression, destructuring, sealed class and sealed interface, data class
**Plain:** A quick way to hand back several values at once and then take them apart by name or position.
**Simple:** A lunch tray with sandwich and drink handed over together, which you unpack into each hand.

### Dart mixin
**Meaning:** A unit of Dart code whose methods and fields can be added to several classes with the with keyword, without inheritance. Flutter uses mixins such as SingleTickerProviderStateMixin to supply an animation ticker to a State.
**Usage:** "Add SingleTickerProviderStateMixin to the State so the AnimationController gets a vsync."
**Related:** inheritance, AnimationController, State, TickerProvider
**Plain:** A bundle of ready abilities you can attach to different parts of a program.
**Simple:** A clip-on headlamp that a cyclist, a mechanic or a camper can each wear without changing jobs.

### Bloc event and state
**Meaning:** In the BLoC pattern for Flutter, events are inputs that describe what happened, such as a button press, and states are outputs describing what the UI should show. The Bloc maps events to new states.
**Usage:** "Add a RefreshRequested event and emit a loading state before fetching."
**Related:** Cubit, Stream (Dart Stream), state management, BlocBuilder
**Plain:** You report what happened, and a central part replies with how the screen should now look.
**Simple:** Press a button on a vending machine, and the display changes from "choose" to "dispensing".

### Cubit
**Meaning:** A lighter class from the Flutter bloc library that exposes methods which emit new states directly, without event objects. It suits simple logic, while a full Bloc helps when you need traceable events or event transformations.
**Usage:** "A Cubit is enough for the theme toggle, no need for events."
**Related:** Bloc event and state, state management, BlocProvider
**Plain:** A simpler way to keep screen data: you call a function and it updates what the screen shows.
**Simple:** A light switch you flip directly, instead of filing a request that someone else reads and acts on.

### GetX
**Meaning:** A third-party Flutter package combining state management, dependency injection and navigation with little boilerplate. It is popular for quick projects, and some teams avoid it because so much depends on one package with its own conventions.
**Usage:** "The app uses GetX for routing and state, so migrating means touching nearly every screen."
**Related:** state management, Riverpod, Bloc event and state, dependency injection
**Plain:** An add-on that handles several common jobs in a Flutter app at once.
**Simple:** A multitool instead of separate tools: handy in the pocket, but if you lose it you lose everything.

### Hive and Isar
**Meaning:** Local databases for Flutter and Dart. Hive is a lightweight key-value store, and Isar is an object database with indexes and queries from the same author. Check how actively a version is maintained before choosing it.
**Usage:** "Cache the catalog in Hive, we don't need SQL queries for it."
**Related:** shared_preferences, SQLite, drift, offline first
**Plain:** Ways for an app to store data on the phone itself and read it back quickly.
**Simple:** One is a drawer of labeled boxes, the other a filing cabinet with an index you can search.

### shared_preferences
**Meaning:** A Flutter plugin that stores small key-value settings using the platform's own preference storage, such as NSUserDefaults on iOS. It is not encrypted and not meant for large or sensitive data.
**Usage:** "Don't put the auth token in shared_preferences, use secure storage."
**Related:** secure storage, UserDefaults, Jetpack DataStore, Hive and Isar
**Plain:** A small notebook where an app keeps simple choices, like whether you picked dark mode.
**Simple:** A sticky note on the fridge: fine for "milk or oat", a bad place for your bank code.

### Dio
**Meaning:** A popular HTTP client package for Dart with interceptors, cancellation, timeouts, form data and download progress. Flutter apps often use interceptors to attach tokens and retry after a refresh.
**Usage:** "Add a Dio interceptor that refreshes the token on a 401 and retries once."
**Related:** http package, interceptor, Future (Dart Future), REST API
**Plain:** A helper that sends and receives data over the internet for an app, with many extras built in.
**Simple:** A courier who adds your return address to every parcel, tracks progress and tries again if delivery fails.

### Flutter DevTools
**Meaning:** The suite of debugging tools for Flutter and Dart, including the widget inspector, performance timeline, CPU and memory profilers, network view and logging. It connects to a running app in debug or profile mode.
**Usage:** "Open DevTools in profile mode and check which frames are over budget."
**Related:** Flutter debug, profile and release mode, widget rebuild (unnecessary rebuilds), jank
**Plain:** A dashboard that lets developers look inside a running Flutter app to find layout and speed problems.
**Simple:** A mechanic's diagnostic screen showing what each part of the engine is doing while it runs.

### Flutter debug, profile and release mode
**Meaning:** The three Flutter build modes. Debug compiles just in time with checks and hot reload, profile is compiled ahead of time but keeps performance tooling, and release is optimized for users with debugging removed.
**Usage:** "Never judge scrolling performance in debug mode, run a profile build on a real phone."
**Related:** hot restart (Flutter), Flutter DevTools, AOT compilation, JIT compilation
**Plain:** Three ways to build the same app: for fixing bugs, for measuring speed and for handing to users.
**Simple:** A rehearsal with stops and notes, a timed run-through, and the actual performance.

### flutter doctor
**Meaning:** A Flutter command that checks the development setup, such as the SDK, Android toolchain, Xcode, connected devices and IDE plugins, and reports what is missing or needs attention.
**Usage:** "Run flutter doctor first, my guess is the Android licenses aren't accepted."
**Related:** Flutter SDK, Android SDK, Xcode, flutter clean
**Plain:** A health check that tells you what is missing on your computer before you can build Flutter apps.
**Simple:** A preflight checklist that ticks off fuel, doors and instruments and flags whatever is not ready.

### flutter pub get
**Meaning:** The command that resolves the dependencies listed in pubspec.yaml, downloads the packages and records the chosen versions in pubspec.lock. Run it after pulling changes that add or update packages.
**Usage:** "The import is red because you haven't run flutter pub get since the merge."
**Related:** pubspec.yaml, pubspec.lock, pub.dev, Flutter package vs plugin
**Plain:** Tells the computer to fetch all the ready-made code the app depends on.
**Simple:** Shopping from a recipe's ingredient list and keeping the receipt that says exactly which brands you bought.

### flutter clean
**Meaning:** A command that deletes the project's build outputs and generated caches, such as the build and .dart_tool folders. The next build starts fresh, which helps with stale artifacts but takes longer.
**Usage:** "Weird native build error after switching branches? Try flutter clean, then pub get."
**Related:** flutter pub get, Gradle cache, pod install, Flutter debug, profile and release mode
**Plain:** Throws away old build leftovers so the app is rebuilt from scratch.
**Simple:** Wiping the workbench of yesterday's offcuts before starting the piece again.

### hot restart (Flutter)
**Meaning:** Reloading the Dart code and restarting the app from main, which resets all state in a few seconds. Hot reload instead injects changed code and keeps state. Native code changes need a full rebuild.
**Usage:** "You changed initState, so hot reload won't show it, do a hot restart."
**Related:** hot reload, Flutter debug, profile and release mode, Flutter widget lifecycle (initState, dispose), JIT compilation
**Plain:** A quick way to start the app over with your new code, forgetting what was on screen.
**Simple:** Reloading swaps a chapter while you keep your place. Restarting opens the updated book at page one.

### MissingPluginException
**Meaning:** A Flutter error saying no native handler was found for a method called over a platform channel. Common causes are adding a plugin without fully rebuilding, an unsupported platform or a plugin not registered in a background isolate or test.
**Usage:** "MissingPluginException right after adding the package, stop the app and rebuild it."
**Related:** platform channel, Flutter package vs plugin, hot restart (Flutter), native code
**Plain:** The app asked the phone side of an add-on to do something, and nothing there answered.
**Simple:** Dialing an extension that was added to the phone list but not yet wired into the switchboard.

### Flutter web and desktop
**Meaning:** Running the same Flutter project in browsers and on Windows, macOS and Linux. Layouts, input methods and plugin support differ, and on the web it suits app-like interfaces better than content pages.
**Usage:** "The admin tool ships with Flutter web, but the camera plugin has no desktop version."
**Related:** MediaQuery and LayoutBuilder, Flutter package vs plugin, responsive design
**Plain:** The same app code can also run in a web browser or on a computer, not only on phones.
**Simple:** One board game sold in travel, table and giant sizes: same rules, but pieces and layout need adjusting.

### FlutterFlow
**Meaning:** A commercial visual builder where you assemble Flutter screens and connect data by drag and drop, then publish or export the generated code. It speeds up simple apps, while complex behavior often needs custom code.
**Usage:** "The prototype is in FlutterFlow, export the code before we add custom logic."
**Related:** widget tree, low code, Flutter package vs plugin, Firebase
**Plain:** A tool for building phone apps by arranging pieces on screen instead of writing all the code.
**Simple:** Designing a kitchen by dragging units in a planner, then calling a carpenter for the odd corner.

### Flutter package vs plugin
**Meaning:** A package is reusable Dart code, possibly including Flutter widgets. A plugin is a package that also has platform-specific code, such as Kotlin or Swift, to reach device features. Plugins must support each platform you target.
**Usage:** "This is a plugin, so check it supports iOS before we rely on it."
**Related:** platform channel, pubspec.yaml, MissingPluginException, FFI
**Plain:** Some add-ons are only app code. Others also talk directly to the phone, for things like the camera.
**Simple:** A recipe book works in any kitchen. A gadget needs the right socket for each kitchen you use it in.

### JSX in React Native
**Meaning:** The syntax extension that lets React Native components be written like markup inside JavaScript or TypeScript. Tags such as View and Text map to native elements, not HTML, and text must sit inside a Text component.
**Usage:** "The crash is a stray string in the JSX, it has to be wrapped in Text."
**Related:** View, Text and Image (React Native core components), props and state (React Native), React component
**Plain:** A way to describe what a phone screen looks like using tags mixed into the program code.
**Simple:** Writing a stage layout as labeled brackets: a room, inside it a table, on it a card with words.

### View, Text and Image (React Native core components)
**Meaning:** The basic React Native building blocks. View is a container for layout and touch, Text displays strings and Image shows pictures. Each is rendered with the corresponding native element on Android and iOS.
**Usage:** "Put a Text inside the View, bare strings aren't allowed there."
**Related:** JSX in React Native, StyleSheet (React Native), native module (React Native), FlatList
**Plain:** The three simplest pieces of a screen: a box, some writing and a picture.
**Simple:** A noticeboard: the board holds things, a note carries words and a photo is pinned next to it.

### StyleSheet (React Native)
**Meaning:** The React Native API for defining style objects with camelCase properties, layout based on Flexbox and density-independent units. Styles don't cascade as in CSS, apart from some text styles inside nested Text.
**Usage:** "Move those inline styles into a StyleSheet so the component is readable."
**Related:** Flexbox, View, Text and Image (React Native core components), Platform.select and .ios/.android files
**Plain:** A list describing how screen parts look: colors, spacing and sizes.
**Simple:** A paint and measurement sheet that each room refers to by name, without one room's colors leaking into the next.

### props and state (React Native)
**Meaning:** Props are values a parent passes into a component and the component shouldn't change. State is data the component owns and updates with a setter. A change to either renders the component again.
**Usage:** "Lift the selected tab into the parent's state and pass it down as a prop."
**Related:** useEffect and useState in React Native, re-render (React Native), Zustand and Jotai
**Plain:** Some information is handed to a screen part from outside, and some it keeps and changes itself.
**Simple:** A scoreboard is told the team names, but keeps its own running score.

### useEffect and useState in React Native
**Meaning:** Two React Hooks. useState holds a value that triggers a re-render when set. useEffect runs side effects such as subscriptions after rendering, and its cleanup function removes them. On mobile, screens in a stack may stay mounted when out of view.
**Usage:** "Return a cleanup from useEffect or the listener piles up every time."
**Related:** re-render (React Native), props and state (React Native), React Navigation, useFocusEffect
**Plain:** One remembers a value on screen, the other runs extra tasks such as listening for updates and stops them afterward.
**Simple:** A counter on the wall, and a radio you switch on when entering the room and off when you leave.

### re-render (React Native)
**Meaning:** React calling a component again to work out its new output after its state, props or context changed. Only real differences are applied to native views, but frequent heavy re-renders keep the JavaScript thread busy.
**Usage:** "The whole list re-renders on every keystroke, that's why typing lags."
**Related:** memoization (React.memo, useCallback, useMemo), props and state (React Native), FlatList, React DevTools Profiler
**Plain:** The app working out again what a screen part should look like because something changed.
**Simple:** Rechecking your whole shopping bill because one price changed, then correcting only that line.

### memoization (React.memo, useCallback, useMemo)
**Meaning:** Caching in React Native so unchanged work is skipped. React.memo skips a component whose props are the same, while useMemo keeps a computed value and useCallback keeps a function identity. It matters most in long lists on slower phones.
**Usage:** "Wrap the row in React.memo and the press handler in useCallback."
**Related:** re-render (React Native), React Compiler in React Native, FlatList, useEffect and useState in React Native
**Plain:** Remembering an earlier answer so the app doesn't work it out again when nothing has changed.
**Simple:** Keeping the total of last week's receipts written down instead of adding them up every time someone asks.

### React Compiler in React Native
**Meaning:** A build-time tool from the React team that memoizes components and values automatically, reducing the need for manual useMemo and useCallback. It relies on code following the Rules of React and is enabled through the build setup.
**Usage:** "With the React Compiler on, delete that manual useCallback only after checking the profiler."
**Related:** memoization (React.memo, useCallback, useMemo), re-render (React Native), Babel plugin
**Plain:** A tool that adds speed-up shortcuts to the code for you while the app is being built.
**Simple:** An editor who adds bookmarks in all the right places so you don't have to mark them by hand.

### Pressable and TouchableOpacity
**Meaning:** React Native components that respond to taps. TouchableOpacity fades its child while pressed. Pressable is the newer, more flexible option that exposes the pressed state and supports hit slop for a larger touch area.
**Usage:** "Use Pressable and add hitSlop, the close icon is too small to tap."
**Related:** View, Text and Image (React Native core components), React Native Gesture Handler, accessibility
**Plain:** Parts that make something on screen react when you tap it.
**Simple:** A doorbell: one kind just dims when pushed, the other can tell you whether a finger is still on it.

### KeyboardAvoidingView
**Meaning:** A React Native component that shifts or resizes its content when the on-screen keyboard appears, so inputs stay visible. Its behavior prop often needs different values on iOS and Android.
**Usage:** "The password field hides behind the keyboard on iPhone, wrap the form in KeyboardAvoidingView."
**Related:** SafeAreaView, ScrollView, TextInput, Platform.select and .ios/.android files
**Plain:** It moves typing boxes out of the way when the phone's keyboard pops up.
**Simple:** Shifting your paper up the desk when someone slides a tray onto the lower half.

### SafeAreaView
**Meaning:** A component that pads content away from notches, status bars, rounded corners and home indicators. The built-in React Native version is deprecated, so apps generally use the react-native-safe-area-context library.
**Usage:** "The header sits under the notch on Android, use SafeAreaView from safe-area-context."
**Related:** KeyboardAvoidingView, safe area insets, edge-to-edge, React Navigation
**Plain:** It keeps text and buttons away from the camera cutout and screen edges.
**Simple:** Leaving a margin on a poster so the frame doesn't cover the words.

### React Native Gesture Handler
**Meaning:** A library that recognizes gestures such as pans, pinches and swipes with the platform's native touch system instead of on the JavaScript thread. It is often paired with Reanimated so the UI follows the finger smoothly.
**Usage:** "The swipe to delete stutters with PanResponder, rebuild it with Gesture Handler."
**Related:** Worklet (Reanimated worklet), Pressable and TouchableOpacity, react-native-screens
**Plain:** An add-on that makes dragging, pinching and swiping feel smooth and immediate.
**Simple:** A dance partner who follows your movements directly, instead of waiting for someone to relay each step.

### Worklet (Reanimated worklet)
**Meaning:** A small JavaScript function that Reanimated runs on the UI thread, marked with the worklet directive or created automatically for its hooks. It lets animations and gesture responses keep going while the JavaScript thread is busy.
**Usage:** "You can't call that regular function from a worklet, schedule it back on the JS thread."
**Related:** React Native Gesture Handler, Reanimated, shared value, UI thread
**Plain:** A tiny piece of app code that runs right where the screen is drawn, so movement stays smooth.
**Simple:** Giving the stagehand a short cue card of their own, so lights change on time even while the director is busy.

### react-native-screens
**Meaning:** A library that puts each app screen in a native screen container, so the system can manage memory and transitions natively. Navigation libraries such as React Navigation and Expo Router build on it.
**Usage:** "Update react-native-screens, the header flicker on back is a known issue in our version."
**Related:** React Navigation, Expo Router, native stack, React Native Gesture Handler
**Plain:** An add-on that lets the phone handle each app page the way it handles native pages.
**Simple:** Putting each exhibit in its own room so the lights can go off in rooms nobody is visiting.

### React Native Paper and gluestack (component libraries)
**Meaning:** Libraries of ready-made UI components for React Native. Paper follows Material Design, while gluestack offers customizable components styled with utility classes. Teams use them to avoid building buttons, inputs and dialogs from scratch.
**Usage:** "Take the dialog from React Native Paper instead of writing our own."
**Related:** Tamagui, Material Design, StyleSheet (React Native), design system
**Plain:** Collections of finished screen parts that you can drop into an app and restyle.
**Simple:** Buying ready-made cabinet doors in a chosen style rather than cutting each one yourself.

### Zustand and Jotai
**Meaning:** Two small state management libraries used with React and React Native. Zustand keeps state in a store you select slices from, and Jotai builds state from small independent atoms. Both help limit re-renders.
**Usage:** "The cart lives in a Zustand store and each badge selects only the count."
**Related:** props and state (React Native), Redux, re-render (React Native), React context
**Plain:** Light tools for sharing information between different parts of an app.
**Simple:** One shared family whiteboard you read one line from, versus many little sticky notes each watched separately.

### Platform.select and .ios/.android files
**Meaning:** Two ways to write platform-specific React Native code. Platform.select picks a value for the current system inside one file, while files ending in .ios.js or .android.js are resolved automatically by Metro at build time.
**Usage:** "The date picker differs too much, split it into .ios and .android files."
**Related:** Metro, Platform.OS, native module (React Native), StyleSheet (React Native)
**Plain:** Ways to give iPhone and Android users different code where the phones really differ.
**Simple:** A form letter with one line chosen per country, or two separate letters when almost everything differs.

### native module (React Native)
**Meaning:** Platform code in Kotlin, Java, Swift, Objective-C or C++ exposed to JavaScript, used for features React Native lacks. The current approach is Turbo Native Modules, with typed specs that generate the glue code.
**Usage:** "There's no library for that sensor, so we'll write a native module."
**Related:** Turbo Modules, Expo Modules API, bridgeless mode, JSI
**Plain:** A piece written in the phone's own language that the rest of the app can call.
**Simple:** Calling in a local specialist who speaks the building's language to operate a machine your team can't.

### Expo Modules API
**Meaning:** Expo's API for writing native modules and views in Swift and Kotlin with a compact declarative definition. It works with React Native's New Architecture and can be used in any React Native app that installs Expo.
**Usage:** "Write the haptics wrapper with the Expo Modules API, it's far less boilerplate."
**Related:** native module (React Native), Expo SDK, Turbo Modules, config plugin
**Plain:** A simpler way to connect an app to phone features using the languages Apple and Android developers use.
**Simple:** A ready-made fitting that lets you attach your own part with a few screws instead of welding it.

### bridgeless mode
**Meaning:** A React Native runtime mode in which JavaScript and native code communicate through JSI without the old asynchronous JSON bridge. It is part of the New Architecture, and old libraries rely on a compatibility layer.
**Usage:** "That library assumes the bridge and breaks in bridgeless mode."
**Related:** JSI, New Architecture, Turbo Modules, native module (React Native)
**Plain:** The app's two halves talk to each other directly rather than passing notes through a go-between.
**Simple:** Speaking face to face instead of writing messages that a runner carries between two rooms.

### JS bundle
**Meaning:** The single packaged file of an app's JavaScript that Metro builds and React Native loads at startup. Release builds ship it inside the app, often as Hermes bytecode, while development builds fetch it from the Metro server.
**Usage:** "The JS bundle doubled after that date library, check what got pulled in."
**Related:** Metro, Hermes, over the air update, libapp.so and index.android.bundle
**Plain:** All the app's program code rolled into one package that is read when the app opens.
**Simple:** Instead of fetching loose pages one by one, the whole script is bound into one booklet handed over at the door.

### red screen and LogBox
**Meaning:** React Native's in-app error display during development. Fatal errors fill the screen with a red message and stack trace, while LogBox presents warnings and errors in a dismissible list. Neither appears in release builds.
**Usage:** "Read the top of the red screen before guessing, it names the component."
**Related:** stack trace, React Native DevTools, Invariant Violation (React Native), error boundary
**Plain:** The warning page a developer sees in the app when something goes wrong while building it.
**Simple:** A smoke alarm in the workshop that also says which room, but isn't fitted in the finished product.

### Unable to resolve module
**Meaning:** A Metro bundler error saying an import can't be matched to a file or package. Common causes are a missing install, a wrong path or letter case, and a stale cache after moving files.
**Usage:** "Unable to resolve module usually means you pulled a branch and didn't install the new package."
**Related:** Metro, JS bundle, node_modules, Metro cache
**Plain:** The app tool was told to use a file or add-on and can't find it.
**Simple:** A recipe calls for "sauce from page 40", and there is no page 40 in your copy.

### No bundle URL present
**Meaning:** A React Native error on iOS meaning the app couldn't find JavaScript to run: the Metro server isn't reachable and no bundle is packed in the app. Check Metro is running and the device can reach the computer.
**Usage:** "No bundle URL present on the phone, are you on the same Wi-Fi as your laptop?"
**Related:** Metro, JS bundle, Xcode, adb reverse
**Plain:** The app started but couldn't get its instructions from your computer or from inside itself.
**Simple:** A presenter arrives with no slides on the laptop and can't reach the server where they are stored.

### Invariant Violation (React Native)
**Meaning:** An error React Native throws when an internal rule is broken, for example when the app name in AppRegistry doesn't match the native one or a component isn't registered. The message after it states the specific problem.
**Usage:** "Invariant Violation says the component was never registered, check the app name."
**Related:** red screen and LogBox, AppRegistry, Metro, stack trace
**Plain:** The app's own safety check noticed something that should never happen and stopped with a message.
**Simple:** A clerk refusing to continue because a form's name doesn't match the one on file, and telling you which.

### pod install
**Meaning:** The CocoaPods command that installs the iOS native libraries listed in the Podfile and updates Podfile.lock. React Native projects that use CocoaPods need it after adding a package with native iOS code, unless the tooling runs it for you.
**Usage:** "The module is null on iOS because nobody ran pod install after adding it."
**Related:** CocoaPods, Podfile, Xcode workspace, native module (React Native)
**Plain:** A command that fetches the extra iPhone parts an add-on needs and plugs them into the project.
**Simple:** After buying a new appliance you still have to go and fetch its matching fittings before it works.

### React Native DevTools
**Meaning:** The official debugger for React Native apps running on Hermes, with breakpoints, a console, network and performance inspection depending on version, and React component and profiler panels. It is opened from the dev menu or Metro.
**Usage:** "Set a breakpoint in React Native DevTools instead of adding more console logs."
**Related:** Hermes, red screen and LogBox, React DevTools Profiler, Flipper
**Plain:** A window on your computer that lets you pause a running phone app and look at what it is doing.
**Simple:** Pausing a film frame by frame to see exactly where the scene goes wrong.

### React Native upgrade helper
**Meaning:** A community web tool that shows the file differences in a fresh React Native project between two versions. Developers apply those changes to their own app's native and config files during an upgrade.
**Usage:** "Open the upgrade helper and walk through the Gradle and Podfile changes one by one."
**Related:** Expo SDK, Gradle, Podfile, app.json and app.config.js
**Plain:** A page showing exactly what changed in a starter project between versions, so you can copy the changes.
**Simple:** A marked-up copy of the old and new house rules, with every changed line highlighted.

### Expo SDK
**Meaning:** A set of maintained libraries for React Native that cover phone features such as camera, notifications, file system and location. Each SDK release is tied to a React Native version.
**Usage:** "Upgrade the whole Expo SDK at once, don't bump single packages by hand."
**Related:** Expo Modules API, EAS Submit, app.json and app.config.js, config plugin
**Plain:** A ready toolbox of phone abilities that app builders can use without writing them.
**Simple:** A furnished kitchen where oven, fridge and sink already fit each other.

### EAS Submit
**Meaning:** Expo's hosted service that uploads a finished app build to Google Play or App Store Connect from the command line or CI, using configured store credentials. Store review and release still follow each store's rules.
**Usage:** "Add EAS Submit to the release job so nobody uploads builds by hand."
**Related:** Expo SDK, App Store Connect, Google Play Console, TestFlight
**Plain:** A service that sends your finished app to the app stores for you.
**Simple:** A courier who takes the parcel to the right counter, though the counter still decides whether to accept it.

### app.json and app.config.js
**Meaning:** Expo configuration files holding the app's name, identifiers, icons, splash screen, permissions and config plugins. app.config.js is code, so it can set values from environment variables.
**Usage:** "Switch the bundle ID for staging in app.config.js using an environment variable."
**Related:** config plugin, Expo SDK, bundle identifier, build flavors
**Plain:** The settings sheet for an app: its name, picture and what it asks the phone to allow.
**Simple:** A registration form for the app. The second kind can fill some boxes in automatically.

### ejecting (expo eject)
**Meaning:** The old term for leaving Expo's managed setup by generating the native Android and iOS projects. The expo eject command has been replaced by prebuild, and using native code no longer means leaving Expo.
**Usage:** "That guide talks about ejecting, these days you just run npx expo prebuild."
**Related:** prebuild, config plugin, Expo SDK, native module (React Native)
**Plain:** An older way of saying you take over the phone-specific parts of the project yourself.
**Simple:** Taking the training wheels off used to mean leaving the club. Now you can do it and stay.

### Solito and universal apps
**Meaning:** A universal app shares React code between web and native mobile. Solito is a library that unifies navigation between Next.js on the web and React Navigation or Expo Router on phones.
**Usage:** "With Solito the product screen is one component for the site and the app."
**Related:** Tamagui, Next.js, Expo Router, React Native Web
**Plain:** One app codebase that serves both the website and the phone versions.
**Simple:** A recipe written once that works on both a gas stove and an electric one, with a small adapter for the dials.

### Tamagui
**Meaning:** A styling system and component library for React and React Native that shares one set of design tokens across web and mobile. An optional compiler optimizes styles at build time.
**Usage:** "Define the spacing tokens in Tamagui once and use them on web and phone."
**Related:** Solito and universal apps, design tokens, React Native Paper and gluestack (component libraries), React Native Web
**Plain:** A toolkit for making screens look the same on websites and phone apps.
**Simple:** One paint catalog used for both the shop front and the delivery van, so the brand colors match.

### Capacitor plugin
**Meaning:** A package that exposes native phone features, such as the camera or filesystem, to the web code of a Capacitor app through a JavaScript API, with Swift and Kotlin or Java implementations and often a web fallback.
**Usage:** "Is there a Capacitor plugin for biometrics, or do we write our own?"
**Related:** Capacitor, WebView performance in hybrid apps, native module (React Native), Ionic
**Plain:** An add-on that lets an app built like a website use the phone's own features.
**Simple:** A remote control that lets someone in the living room open the garage without going into it.

### WebView performance in hybrid apps
**Meaning:** Hybrid apps render their UI in the system's web view, so startup, heavy DOM updates, long lists and JavaScript work can feel slower than native. Virtualized lists, smaller bundles and transform-based animations help.
**Usage:** "The list lags because we render every row in the WebView, virtualize it."
**Related:** Capacitor plugin, DOM, virtualized list, cold start
**Plain:** Apps that are really web pages inside a shell can feel sluggish if the page does too much.
**Simple:** Serving a meal through a hatch works fine for snacks, but a banquet passed through it gets slow.

### iosMain and androidMain
**Meaning:** Source sets in a Kotlin Multiplatform project holding platform-specific code. Shared code lives in commonMain and can declare expected functions, which androidMain and iosMain implement with each platform's APIs.
**Usage:** "Declare expect in commonMain and put the keychain call in iosMain."
**Related:** commonMain, expect and actual, Kotlin Multiplatform, source set
**Plain:** Two separate folders for code that only makes sense on Android or only on iPhone.
**Simple:** A shared house rulebook, plus a page each for the two households with their own appliances.

### SKIE and Swift export
**Meaning:** Two ways to improve how Swift sees Kotlin Multiplatform code. SKIE is a compiler plugin that adds Swift-friendly enums, sealed classes, async calls and flows. Swift export is Kotlin's own direct export to Swift, without Objective-C headers.
**Usage:** "With SKIE the iOS team can switch over our sealed class like a Swift enum."
**Related:** iosMain and androidMain, Kotlin Multiplatform, Objective-C interop, Swift module and import
**Plain:** Tools that make shared Android-style code feel more natural to iPhone developers.
**Simple:** A good interpreter who renders idioms properly instead of translating word by word.

### Ktor client engine
**Meaning:** The platform-specific networking implementation under the shared Ktor HTTP client. In mobile projects, Android typically uses OkHttp or the Android engine, and iOS uses Darwin, which is built on NSURLSession.
**Usage:** "Add the Darwin engine dependency in iosMain or the client won't start on iPhone."
**Related:** iosMain and androidMain, OkHttp, URLSession, Kotlin Multiplatform
**Plain:** The part under the shared internet code that actually does the sending on each kind of phone.
**Simple:** The same delivery company using vans in one country and bikes in another, with an identical order form.

### MVVM in .NET MAUI (XAML binding)
**Meaning:** The pattern where XAML pages bind controls to properties and commands on a view model. The view model raises PropertyChanged so the UI updates, which keeps logic out of code-behind and makes it testable.
**Usage:** "The label doesn't update because the property never raises PropertyChanged."
**Related:** .NET MAUI, XAML, INotifyPropertyChanged, data binding
**Plain:** The screen is wired to a separate object holding the data. MVVM stands for Model, View and ViewModel, three parts with separate jobs.
**Simple:** A departure board linked to the station's schedule: change the schedule and the board follows.

### choosing a cross-platform framework
**Meaning:** Weighing options such as Flutter, React Native, Kotlin Multiplatform or .NET MAUI by team skills, how much UI and logic can be shared, needed native features, performance, hiring and long-term maintenance.
**Usage:** "Before choosing a cross-platform framework, prototype the hardest native feature in the top two."
**Related:** Flutter, React Native, Kotlin Multiplatform, native development
**Plain:** Deciding which tool will build your app for iPhone and Android at once, based on what your team and app need.
**Simple:** Picking a vehicle: a van, a bike or a car depends on the load, the road and who can drive it.
