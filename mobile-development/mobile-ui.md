# Mobile UI

Screens, layouts and interaction in mobile apps.

### UI (user interface)
**Meaning:** Everything a person sees and touches in a mobile app: screens, controls, text, images and the feedback they give. Mobile UI is shaped by small screens, fingers instead of a mouse and each platform's conventions.
**Usage:** "The logic works, now the UI needs to fit on the smallest phone."
**Related:** UX (user experience), screen, design system, Jetpack Compose vs XML views
**Plain:** The part of an app you look at and tap. UI means user interface.
**Simple:** The dashboard and steering wheel of a car, not the engine under the hood.

### UX (user experience)
**Meaning:** How easy, quick and pleasant it is to get something done with an app over the whole journey, including install, onboarding, permissions, waiting and errors. On phones it includes one-handed use, interruptions and poor connections.
**Usage:** "Asking for four permissions before showing anything is bad UX."
**Related:** UI (user interface), dark pattern, permission priming (pre-permission prompt, soft ask), loading state (spinner, progress bar)
**Plain:** How it feels to use an app: whether you get what you came for without getting lost or annoyed. UX means user experience.
**Simple:** Two doors look alike, but one opens the way you expect and the other makes you push when you wanted to pull.

### screen
**Meaning:** One full view of an app with its own purpose, such as login, a product list or a profile. In code it maps to a composable or SwiftUI view, a view controller, an activity or a fragment, and navigation moves between screens.
**Usage:** "The settings screen needs a loading and an error state too."
**Related:** in-app navigation, UIViewController (View Controller), Fragment, route (screen route)
**Plain:** One "page" of an app, the thing filling your phone right now.
**Simple:** Rooms in a house: you cook in one, sleep in another, and doors take you between them.

### view hierarchy (view tree)
**Meaning:** The nested tree of containers and elements that makes up a screen, where each parent positions and draws its children. Deep or complex trees can slow layout, and touch events travel through them.
**Usage:** "Flatten the view hierarchy, there are six wrappers around one text."
**Related:** ViewGroup, layout pass (measure and layout), Layout Inspector, view debugger (Debug View Hierarchy)
**Plain:** The way a screen is built from boxes inside boxes, down to single buttons and labels.
**Simple:** Nesting dolls of furniture: the room holds a cabinet, the cabinet a drawer, the drawer a spoon.

### declarative UI
**Meaning:** Building interfaces by describing what the screen should show for the current state, and letting the framework update it when that state changes. Jetpack Compose, SwiftUI, Flutter and React Native work this way.
**Usage:** "Don't hide the spinner by hand, in declarative UI you just render it when isLoading is true."
**Related:** imperative UI, Recomposition (Compose), Unidirectional Data Flow (UDF), SwiftUI
**Plain:** You tell the app what the screen should look like in each situation, and it makes the changes itself.
**Simple:** Setting a thermostat to 21 degrees instead of switching the heater on and off yourself.

### imperative UI
**Meaning:** Building interfaces by creating views once and then changing them step by step in code, for example setting text or hiding a button. Classic Android Views and UIKit work this way, so code must keep screen and data in sync.
**Usage:** "The old screen forgets to re-enable the button on error, a typical imperative UI bug."
**Related:** declarative UI, Android View (View), UIKit, ViewBinding
**Plain:** The programmer gives orders for every change on screen, one at a time.
**Simple:** A stagehand told "move the chair, now dim the lamp" for each scene, with a forgotten order leaving the chair behind.

### layout
**Meaning:** The rules that decide where each element sits and how big it is across screen sizes, orientations, text sizes and languages. It is expressed with containers, modifiers or constraints rather than fixed coordinates.
**Usage:** "The layout breaks in landscape because the image has a fixed height."
**Related:** constraint (layout constraint), adaptive layout (list-detail layout), Auto Layout, edge-to-edge display (WindowInsets)
**Plain:** The arrangement of things on a screen, designed so it still fits on small and large phones.
**Simple:** A seating plan written as "the couple in the middle, family beside them", which works in any size of hall.

### layout pass (measure and layout)
**Meaning:** The step where the framework asks each element how big it wants to be within its limits and then assigns positions, before drawing. Doing it repeatedly or in deeply nested trees costs frame time.
**Usage:** "Changing that height every frame forces a new layout pass, animate the offset instead."
**Related:** view hierarchy (view tree), Yoga (Layout Engine), dropped frame (slow frame), layout
**Plain:** Before painting the screen, the system works out how large everything is and where it goes.
**Simple:** Movers measure each piece and decide its spot before anything is set down.

### constraint (layout constraint)
**Meaning:** A rule that ties an element's position or size to another element or the parent, such as 16 points below the title. Auto Layout and ConstraintLayout solve these rules, and missing or conflicting ones cause odd results.
**Usage:** "Xcode logs unsatisfiable constraints, two of them fix the width differently."
**Related:** Auto Layout, ConstraintLayout, layout, points vs pixels
**Plain:** A rule like "keep this button just under that text" that the phone follows on any screen size.
**Simple:** Tying a balloon to a chair with a short string: move the chair and the balloon comes along.

### stack layout (row, column, HStack, VStack)
**Meaning:** Containers that place children next to each other horizontally, under each other vertically or on top of one another. Compose calls them Row, Column and Box, SwiftUI HStack, VStack and ZStack, and most screens are nested combinations.
**Usage:** "Put the icon and label in a Row, then stack the rows in a Column."
**Related:** LinearLayout, FrameLayout, Flexbox (Mobile), spacing scale (8-point grid)
**Plain:** The basic ways to arrange things: in a line across, in a line down, or piled on top of each other.
**Simple:** Books side by side on a shelf, plates in a pile, stickers layered on a laptop lid.

### FrameLayout
**Meaning:** A simple Android ViewGroup that draws its children on top of each other, positioned by gravity. It is used to hold a single child or fragment, or to overlay something such as a loading indicator on content.
**Usage:** "Wrap the list in a FrameLayout so the progress spinner can sit on top."
**Related:** LinearLayout, ViewGroup, fragment transaction (FragmentManager), z-order (elevation)
**Plain:** An Android container where items are stacked over one another like layers.
**Simple:** A picture frame with a photo inside and a sticky note placed on top of it.

### LinearLayout
**Meaning:** An Android ViewGroup that arranges its children in a single row or column, optionally sharing leftover space by weight. Nesting many of them deepens the view tree, where ConstraintLayout may be flatter.
**Usage:** "Give both buttons weight 1 in the LinearLayout so they split the width."
**Related:** FrameLayout, ConstraintLayout, XML layout (layout resource), ViewGroup
**Plain:** An Android container that lines things up one after another, either across or down.
**Simple:** A coat rail: items hang in one line, and wider coats can be given more of the rail.

### padding and margin
**Meaning:** Padding is space inside an element between its edge and its content, and margin is space outside separating it from neighbors. In Compose there is no separate margin, and the order of modifiers decides whether padding acts inside or outside a background.
**Usage:** "The tap area is tiny because you used margin where you wanted padding."
**Related:** spacing scale (8-point grid), Compose Modifier (Modifier chain), tap target size (touch target), layout
**Plain:** Breathing room inside a box versus the gap between that box and the next one.
**Simple:** The matting around a photo inside its frame is padding; the bare wall between two frames is margin.

### spacing scale (8-point grid)
**Meaning:** A small set of allowed distances, usually multiples of 8 with 4 for fine steps, used for padding, gaps and sizes. It keeps screens consistent across developers and platforms and removes guesswork.
**Usage:** "13 isn't on our scale, use 12 or 16."
**Related:** design tokens, padding and margin, design system, dp and sp (density-independent pixels, scale-independent pixels)
**Plain:** An agreed list of gap sizes, so everything on screen is spaced in a tidy, repeatable way.
**Simple:** Tiles of a few standard sizes always line up, unlike pieces cut to any length.

### z-order (elevation)
**Meaning:** The front-to-back stacking of elements, deciding which one is drawn over another and receives touches first. On Android elevation also casts a shadow, while SwiftUI offers zIndex and stacking order.
**Usage:** "The snackbar appears behind the button, fix the elevation."
**Related:** FrameLayout, hit testing, Material Design (Material 3, Material You), overdraw
**Plain:** Which thing lies on top when items overlap, sometimes shown with a soft shadow.
**Simple:** Papers on a desk: the one laid down last covers the others and is the one your finger touches.

### text field (input field)
**Meaning:** The control where users type, such as TextField in Compose and SwiftUI or EditText in Android Views. On phones it must handle the on-screen keyboard, the right input type, autofill, errors and keeping itself visible.
**Usage:** "The keyboard covers the password text field, scroll it into view."
**Related:** keyboard type (input type), autofill, soft keyboard handling (on-screen keyboard, IME insets), form validation (mobile form)
**Plain:** A box you tap to type something, like your name or a search word.
**Simple:** The blank line on a paper form, except this one brings its own pen up when you touch it.

### keyboard type (input type)
**Meaning:** A hint on a text field that tells the system which on-screen keyboard to show, such as numbers, email or phone, and how to treat the text. It eases typing but doesn't validate input, since users can still paste anything.
**Usage:** "Set the email keyboard type so the @ key is right there."
**Related:** text field (input field), autofill, form validation (mobile form), soft keyboard handling (on-screen keyboard, IME insets)
**Plain:** The app tells the phone which keyboard to open, for example a number pad for a phone number.
**Simple:** An ATM shows only digits, because that is all you need to enter there.

### autofill
**Meaning:** The system or password manager filling fields with saved logins, addresses, cards or one-time codes. Apps enable it by marking fields with content types or autofill hints and, for logins, by linking the app to its website.
**Usage:** "Set the content type to one-time code so the SMS code shows up above the keyboard."
**Related:** Credential Manager (Android Jetpack library), text field (input field), Associated Domains (applinks), keyboard type (input type)
**Plain:** The phone types in saved details for you, such as your password or address.
**Simple:** A hotel that remembers your details and hands you the form already filled in.

### form validation (mobile form)
**Meaning:** Checking what users enter and showing a clear message next to the field that needs fixing, ideally after they leave it or submit. Server checks are still required, and on small screens the first error must be scrolled into view.
**Usage:** "Don't turn the email field red while they're still typing it."
**Related:** text field (input field), keyboard type (input type), error state (retry screen), autofill
**Plain:** The app checks your entries and tells you what is missing or wrong, right where it happens.
**Simple:** A clerk who points at the empty box on your form instead of just handing the whole thing back.

### button
**Meaning:** A tappable control that starts an action, such as Save or Buy. Mobile buttons need a clear label, a large enough touch area, visible pressed and disabled states and protection against double taps during slow requests.
**Usage:** "Disable the button while the order is sending, people tap it twice."
**Related:** icon button, tap target size (touch target), floating action button (FAB), loading state (spinner, progress bar)
**Plain:** Something on the screen you press to make the app do a thing.
**Simple:** An elevator call button that lights up, so you know it heard you and don't keep jabbing it.

### icon button
**Meaning:** A button that shows only a symbol, such as a trash can or a heart. Because there is no visible text, it needs an accessibility label and a touch area larger than the drawn icon.
**Usage:** "TalkBack just says 'button' for the share icon button, add a content description."
**Related:** button, accessibility label (content description), SF Symbols, tap target size (touch target)
**Plain:** A small picture you tap, without words. The app should still tell blind users what it does.
**Simple:** The little bell on a hotel desk: its shape says what it's for, but only if you can see it.

### checkbox, radio button and switch
**Meaning:** Controls for making choices: checkboxes pick any number of items, radio buttons pick exactly one from a group, and a switch turns a single setting on or off, usually with immediate effect.
**Usage:** "That's an on-off setting, use a switch, not a checkbox with a Save button."
**Related:** segmented control, dropdown menu (spinner), accessibility traits and roles, form validation (mobile form)
**Plain:** Three kinds of choosing: check several boxes, pick one option, or flip something on or off.
**Simple:** Pizza toppings are checkboxes, the pizza size is a radio button, and the oven light is a switch.

### slider (seek bar)
**Meaning:** A control where the user drags a thumb along a track to choose a value, such as volume, brightness or a position in a video. It suits approximate values, since a finger can't easily hit an exact number.
**Usage:** "A slider for the age field is painful, let people type it."
**Related:** picker (date picker, time picker), gesture, Media3 and ExoPlayer
**Plain:** A little handle you slide along a line to set how much of something you want.
**Simple:** A dimmer on a lamp: easy to set the mood, hard to set exactly 63 percent.

### picker (date picker, time picker)
**Meaning:** A control for choosing a date, time or list value through a calendar, clock or scrolling wheel instead of typing. Platform pickers respect the user's locale and accessibility settings, which custom ones often miss.
**Usage:** "Use the system date picker, ours shows months before days for everyone."
**Related:** dropdown menu (spinner), Number / Date Formatting (Locale), Time Zone Handling (Mobile), text field (input field)
**Plain:** A ready-made way to choose a date or time by tapping or scrolling, so you can't mistype it.
**Simple:** Turning the number wheels on a suitcase lock instead of writing the code down.

### dropdown menu (spinner)
**Meaning:** A control that shows the current choice and opens a short list of options when tapped. Classic Android calls the widget Spinner, and long lists are better on a separate searchable screen or sheet.
**Usage:** "Two hundred countries in a dropdown is cruel, open a searchable list."
**Related:** picker (date picker, time picker), segmented control, bottom sheet (modal bottom sheet), checkbox, radio button and switch
**Plain:** A small box that unfolds into a list when you tap it, so you can pick one item.
**Simple:** A folded menu card on the table: closed it shows little, open it lists the drinks.

### segmented control
**Meaning:** A row of joined buttons where one is selected, used to switch between a few closely related views or options, such as Day, Week and Month. SwiftUI offers it as a picker style and Material calls the equivalent segmented buttons.
**Usage:** "Replace the dropdown with a segmented control, there are only three options."
**Related:** bottom navigation bar (navigation bar, tab bar), checkbox, radio button and switch, dropdown menu (spinner)
**Plain:** A strip split into a few buttons where you tap the one you want to see.
**Simple:** The station presets on an old car radio: pressing one pops the others out.

### search bar
**Meaning:** A text field for finding content, often with suggestions, recent searches and results that update while typing. Apps debounce requests, cancel outdated ones and show clear empty and error results.
**Usage:** "Debounce the search bar and cancel the previous request, old results overwrite new ones."
**Related:** text field (input field), empty state, geocoding, keyboard dismissal
**Plain:** The box where you type to find something in the app.
**Simple:** A librarian who starts walking toward the shelf while you are still saying the title.

### card (UI card)
**Meaning:** A boxed container grouping related content and actions about one thing, such as a photo, title and price. Cards work well in feeds and grids and often open a detail screen when tapped.
**Usage:** "Make the whole card tappable, not just the tiny title."
**Related:** list (scrolling list), grid layout, z-order (elevation), shared element transition (hero animation)
**Plain:** A framed tile on screen holding the information about one item.
**Simple:** A recipe card: picture, name and ingredients for one dish, easy to shuffle among others.

### list (scrolling list)
**Meaning:** A vertical series of rows that scrolls, such as messages or settings. Long lists use lazy or recycling components like RecyclerView, LazyColumn or UITableView, which only build what is near the screen.
**Usage:** "Give the list items stable keys, or they jump around when one is deleted."
**Related:** RecyclerView, lazy list (LazyColumn, LazyRow), cell reuse (dequeueReusableCell), infinite scroll
**Plain:** Rows of things you scroll through with your finger, like your chats.
**Simple:** A paper towel roll: however long it is, you only see the sheet pulled out in front of you.

### grid layout
**Meaning:** Arranging items in columns and rows, common for photo galleries and shop catalogs. Adaptive grids choose the number of columns from the available width, so tablets and landscape show more.
**Usage:** "Set a minimum cell width and let the grid pick the column count."
**Related:** card (UI card), compositional layout (UICollectionViewCompositionalLayout), adaptive layout (list-detail layout), list (scrolling list)
**Plain:** Items shown side by side in neat rows and columns, like thumbnails in a photo app.
**Simple:** An egg carton: equal slots, and a bigger carton simply has more of them.

### carousel (view pager)
**Meaning:** A set of pages or cards swiped sideways, often snapping into place with dots showing the position. Android offers ViewPager2 and Compose pagers, and hidden items are easy to miss, so key content shouldn't live only there.
**Usage:** "Nobody swipes past the second carousel item, move the offer out of it."
**Related:** gesture conflict, onboarding, lazy list (LazyColumn, LazyRow), UICollectionView
**Plain:** A strip of pictures or pages you flick through from side to side.
**Simple:** A rotating postcard stand: you see a few at a time and spin to find the rest.

### infinite scroll
**Meaning:** Loading the next batch of items automatically as the user nears the end of a list. It relies on paginated APIs and needs loading and error rows, deduplication and a kept scroll position when returning.
**Usage:** "Infinite scroll fetches the same page twice, guard against requests already in flight."
**Related:** Paging library (Paging 3), cursor pagination, list (scrolling list), pull to refresh (swipe to refresh)
**Plain:** As you scroll down, more content keeps appearing, so you never reach a "next page" button.
**Simple:** A friend refilling your glass just before it's empty, so you never have to ask.

### empty state
**Meaning:** What a screen shows when there is nothing to display yet, such as no orders or no search results. A good one explains why and offers a next step, and is clearly different from loading or failure.
**Usage:** "The inbox is just white for new users, design an empty state with a 'write your first message' button."
**Related:** error state (retry screen), loading state (spinner, progress bar), skeleton screen (shimmer), search bar
**Plain:** The message you see when there's nothing here yet, ideally telling you what to do next.
**Simple:** A new photo album with a printed hint on the first page: "put your pictures here".

### loading state (spinner, progress bar)
**Meaning:** The feedback shown while work is still running. A spinner suits short waits of unknown length, and a progress bar suits tasks like uploads where the completed share can be measured.
**Usage:** "The upload takes a minute on mobile data, show a real progress bar, not a spinner."
**Related:** skeleton screen (shimmer), error state (retry screen), empty state, button
**Plain:** A spinning circle or filling bar that tells you the app is still busy and hasn't frozen.
**Simple:** The parcel tracker showing "on its way" so you don't call the store to ask whether they forgot you.

### skeleton screen (shimmer)
**Meaning:** Gray placeholder shapes in the layout of the coming content, often with a moving highlight, shown while data loads. It reduces layout jumps and makes waiting feel shorter, but shouldn't linger if loading fails.
**Usage:** "Use a skeleton that matches the card layout so nothing jumps when data arrives."
**Related:** loading state (spinner, progress bar), lazy loading, error state (retry screen), time to full display (TTFD)
**Plain:** Blank gray outlines where text and pictures will soon appear.
**Simple:** Pencil outlines on a wall before a mural is painted: you can already see where everything goes.

### error state (retry screen)
**Meaning:** What a screen shows when loading or saving fails: a plain explanation and a way forward, usually a retry button. On mobile, lost connections are normal, so cached content with a small notice is often better.
**Usage:** "Keep the cached list visible and show retry in a snackbar instead of a full error screen."
**Related:** empty state, loading state (spinner, progress bar), Offline-First (Mobile Architecture), snackbar
**Plain:** The message you get when something didn't work, with a button to try again.
**Simple:** A shop sign saying "card reader down, try again in a minute" instead of just a locked door.

### dialog (alert)
**Meaning:** A small window over the current screen that blocks interaction until the user answers, used for important decisions such as deleting data. Overusing it trains people to dismiss without reading.
**Usage:** "Don't use a dialog to say 'saved', a snackbar is enough."
**Related:** action sheet, modal presentation, snackbar, confirmation vs undo
**Plain:** A pop-up box that asks you something and waits for your answer.
**Simple:** A cashier stopping to ask "are you sure you want to throw away the receipt?" before going on.

### action sheet
**Meaning:** A panel sliding up from the bottom that offers several actions related to what the user just did, plus a way to cancel. iOS calls it an action sheet or confirmation dialog, and Android uses bottom sheets similarly.
**Usage:** "Long press should open an action sheet with share, rename and delete."
**Related:** bottom sheet (modal bottom sheet), dialog (alert), long press, share sheet (sharesheet)
**Plain:** A short list of choices that pops up from the bottom of the screen, within easy reach of your thumb.
**Simple:** A waiter holding out three options on a tray right beside your hand.

### modal presentation
**Meaning:** Showing a screen above the current one for a self-contained task, such as composing a message, which the user finishes or cancels before returning. iOS sheets and full screen covers are common forms.
**Usage:** "Present the editor modally so it has its own Cancel and Done."
**Related:** stack navigation (push and pop), dialog (alert), bottom sheet (modal bottom sheet), NavigationStack (SwiftUI navigation)
**Plain:** A new screen that comes up over the old one and must be finished or closed before you continue.
**Simple:** Stepping into a changing booth: you finish there and come out to where you were.

### popover and tooltip
**Meaning:** Small floating boxes anchored to an element: a popover holds content or actions, and a tooltip gives a short explanation. With no mouse hover on phones, tooltips appear on long press, and popovers often turn into sheets.
**Usage:** "The popover is fine on iPad, but on iPhone present it as a sheet."
**Related:** coach mark, long press, action sheet, TipKit
**Plain:** A little bubble that appears next to something to explain it or offer choices.
**Simple:** A speech balloon pointing at one object in a picture.

### badge (notification badge)
**Meaning:** A small number or dot on an app icon, tab or button signaling unread or new items. The count must be kept in sync, often through the push payload, and cleared once the user has seen the items.
**Usage:** "The icon badge still says 3 after I read everything."
**Related:** notification payload, bottom navigation bar (navigation bar, tab bar), notification fatigue, Notification Channel
**Plain:** The little red dot or number that says something new is waiting.
**Simple:** The blinking number on an answering machine: you know how many messages are waiting before you play any.

### chip (filter chip)
**Meaning:** A small rounded element representing a tag, filter, choice or entered item, such as a recipient. Filter chips toggle on and off and are often shown in a sideways scrolling row above results.
**Usage:** "Add filter chips for size and color above the product grid."
**Related:** segmented control, search bar, checkbox, radio button and switch, Material Design (Material 3, Material You)
**Plain:** A small pill-shaped label you can tap, for example to narrow down a list.
**Simple:** Colored sticky tabs in a binder that you flip on to see only those pages.

### divider
**Meaning:** A thin line that separates rows or groups of content. Platforms often prefer spacing or backgrounds, and a divider should use a theme color so it remains visible but quiet in dark mode.
**Usage:** "Drop the dividers between cards, the spacing already separates them."
**Related:** list (scrolling list), spacing scale (8-point grid), color resource and semantic color
**Plain:** A fine line that keeps sections apart so the screen is easier to scan.
**Simple:** The thin bar you put on a supermarket belt between your groceries and the next person's.

### avatar (profile picture)
**Meaning:** A small, usually round image representing a user or contact. Apps load a downscaled version, cache it and fall back to initials or a generic icon when there is no picture.
**Usage:** "Show initials while the avatar loads, and keep them if it fails."
**Related:** image loading library (Glide, Coil), image caching (mobile image cache), image scale modes (fit, fill, crop), gallery access (photo library access)
**Plain:** The little picture that stands for a person in an app.
**Simple:** A name badge with a photo, so you know at a glance who is talking.

### app bar (top bar, toolbar)
**Meaning:** The strip at the top of a screen showing its title, a back or menu button and a few actions. It is TopAppBar in Compose, Toolbar in Android Views and the navigation bar on iOS.
**Usage:** "Only two actions fit in the app bar on small phones, put the rest in the overflow menu."
**Related:** status bar, collapsing toolbar (large title), Navigation Controller, system navigation bar
**Plain:** The band at the top of an app with the page name and its main buttons.
**Simple:** The sign above a shop aisle, with the way back to the entrance marked at one end.

### status bar
**Meaning:** The system strip at the very top showing time, battery, signal and notification indicators. Apps can draw behind it and must keep content clear of it and its icons readable against their background.
**Usage:** "White status bar icons on our white header, set the dark icon style."
**Related:** edge-to-edge display (WindowInsets), display cutout (notch, punch-hole camera), system navigation bar
**Plain:** The thin line at the top of the phone with the clock and battery.
**Simple:** The instrument strip a car keeps in view whatever station the radio plays below it.

### system navigation bar
**Meaning:** The Android area at the bottom with back, home and recent apps, either as three buttons or a gesture handle. Apps drawing edge to edge must pad controls so they don't sit under it.
**Usage:** "The checkout button hides behind the system navigation bar on three-button phones."
**Related:** edge-to-edge display (WindowInsets), home indicator, predictive back gesture
**Plain:** The strip at the bottom of an Android phone for going back or home. It belongs to the phone, not the app.
**Simple:** The fixed exit doors of a movie theater: every film plays inside, and you mustn't put seats in front of them.

### home indicator
**Meaning:** The short horizontal line at the bottom of iPhones without a home button, marking where to swipe up to leave an app. Layouts keep controls inside the safe area above it.
**Usage:** "The tab buttons overlap the home indicator, respect the safe area."
**Related:** Safe Area, system navigation bar, edge-to-edge display (WindowInsets), gesture conflict
**Plain:** The small bar at the bottom of an iPhone screen that you swipe up to go home.
**Simple:** A handle on a drawer: pull it upward and you're out, so don't glue other knobs over it.

### in-app navigation
**Meaning:** How users move between an app's screens and back, including stacks, tabs, modals and deep links. A navigation library keeps the history and passes arguments, and the platform's back behavior must stay predictable.
**Usage:** "Keep navigation decisions out of the view models, emit an event and let the screen navigate."
**Related:** stack navigation (push and pop), bottom navigation bar (navigation bar, tab bar), Navigation component (navigation graph), Deep Linking (Cross-Platform)
**Plain:** The way you get from one page of an app to another and back again.
**Simple:** Signposts and corridors in a museum that let you visit rooms and find your way out.

### stack navigation (push and pop)
**Meaning:** A navigation model where opening a screen pushes it on top of a stack and going back pops it off, revealing the previous one with its state. Deep links may need to build the stack first.
**Usage:** "After logout, clear the stack so back doesn't return to the account screen."
**Related:** back stack (task back stack), Navigation Controller, modal presentation, bottom navigation bar (navigation bar, tab bar)
**Plain:** New pages are laid on top of old ones, and "back" removes the top one.
**Simple:** A pile of magazines: you read the top one, and lifting it off shows the one you had before.

### back button behavior
**Meaning:** What happens on the back button or gesture: closing a sheet or keyboard, returning to the previous screen or leaving the app. Android apps register back callbacks where needed and shouldn't trap users or lose typed input.
**Usage:** "Back on the draft screen should ask before discarding, not exit silently."
**Related:** predictive back gesture, back stack (task back stack), stack navigation (push and pop), confirmation vs undo
**Plain:** What "back" does in an app. People expect it to undo their last step, not surprise them.
**Simple:** Retracing your steps through a building: one door at a time, not suddenly out on the street.

### nested navigation
**Meaning:** A navigation flow inside another one, such as a sign-up wizard or a tab with its own stack. It keeps related destinations together, but back handling and deep links must account for both levels.
**Usage:** "Put the whole checkout in a nested graph so we can pop it in one go."
**Related:** Navigation component (navigation graph), bottom navigation bar (navigation bar, tab bar), stack navigation (push and pop), route (screen route)
**Plain:** A small set of pages with its own "back" trail inside a bigger app.
**Simple:** A department store inside a mall: you wander its floors, then leave it and are still in the mall.

### navigation argument (route parameter)
**Meaning:** A value passed to a destination screen, such as a product ID. Passing small identifiers and loading the data there keeps navigation state light and lets it survive process death and work with deep links.
**Usage:** "Pass the order ID as the argument, not the whole order object."
**Related:** route (screen route), Bundle, Process Death, URL encoding of deep link parameters
**Plain:** A small piece of information handed to the next page so it knows what to show.
**Simple:** A coat check number: you pass the ticket along, not the coat.

### route (screen route)
**Meaning:** The string or typed object that identifies a destination in a navigation system and declares its parameters. Type-safe routes let the compiler catch missing or wrong arguments.
**Usage:** "Switch to typed routes, a typo in the string route crashed the app."
**Related:** navigation argument (route parameter), Navigation 3 (Nav3, NavDisplay), GoRouter (Flutter), Expo Router
**Plain:** The name the app uses for a particular page so it can be told to go there.
**Simple:** A room number in a hotel: say it and anyone can take you to the right door.

### navigation state restoration
**Meaning:** Saving the current screens and their key values so that after the system kills a background app, reopening it returns the user to the same place. It is easy to miss in testing because it only happens under memory pressure.
**Usage:** "Enable 'Don't keep activities' and check that we come back to the same screen."
**Related:** Process Death, SavedState (Saved Instance State), rememberSaveable, stack navigation (push and pop)
**Plain:** When the phone has closed an app in the background, it reopens where you left off.
**Simple:** A bookmark that survives even after someone tidied your book back onto the shelf.

### gesture
**Meaning:** A finger movement the app recognizes as a command, such as tap, double tap, swipe, drag, pinch or long press. Since gestures are invisible, important actions also need a visible control and an accessible alternative.
**Usage:** "Don't hide delete behind a gesture only, add it to the menu too."
**Related:** gesture recognizer (gesture detector, gesture detection), long press, swipe to delete (swipe action), gesture conflict
**Plain:** A way of moving your finger on the screen that tells the phone what you want.
**Simple:** Hand signals to a crane operator: a particular movement means a particular thing.

### tap target size (touch target)
**Meaning:** The touchable area of a control, which can be larger than what is drawn. Apple recommends at least 44 by 44 points and Android at least 48 by 48 dp, so fingers hit the intended element.
**Usage:** "The close icon is 20 points, pad the touch target to at least 44."
**Related:** icon button, padding and margin, hit testing, dp and sp (density-independent pixels, scale-independent pixels)
**Plain:** How big the spot is that reacts to your finger. Too small and you keep missing it.
**Simple:** A light switch the size of a grain of rice would be maddening, even if it worked perfectly.

### long press
**Meaning:** Holding a finger still on an element for a moment to get extra options, start selection or begin dragging. It is hard to discover, so it should offer shortcuts rather than the only path.
**Usage:** "Long press on a message enters multi-select, with a little haptic tick."
**Related:** gesture, action sheet, drag and drop, haptic feedback
**Plain:** Pressing and holding something to get more choices.
**Simple:** Tapping a friend's shoulder says hello; keeping your hand there says you want a longer word.

### swipe to delete (swipe action)
**Meaning:** Sliding a list row sideways to reveal or trigger actions such as delete or archive. It needs a clear color and icon, an undo or confirmation and an accessible alternative for people who can't swipe.
**Usage:** "A full swipe archives, and we show undo in a snackbar."
**Related:** gesture, confirmation vs undo, list (scrolling list), gesture conflict
**Plain:** Flick a row to the side to remove it or get more options.
**Simple:** Sweeping one crumb off the table with a finger, with a chance to catch it before it hits the floor.

### drag and drop
**Meaning:** Picking up an element with a held finger, moving it and releasing it elsewhere, for reordering lists or moving content, including between apps on larger screens. It needs lift feedback, auto-scroll and an accessible alternative.
**Usage:** "Add drag handles so people know they can reorder the playlist."
**Related:** long press, split-screen and multi-window, gesture conflict, haptic feedback
**Plain:** Hold something, move it with your finger and let go where you want it.
**Simple:** Picking up a fridge magnet and sticking it in a new spot.

### pinch to zoom
**Meaning:** A two-finger gesture where moving the fingers apart enlarges content and bringing them together shrinks it. Apps implement it for images, maps and documents, keeping the point between the fingers steady.
**Usage:** "The photo jumps to the corner on pinch to zoom, scale around the focal point."
**Related:** gesture, nested scrolling, image scale modes (fit, fill, crop), gesture recognizer (gesture detector, gesture detection)
**Plain:** Spread two fingers to make something bigger, pinch them to make it smaller.
**Simple:** Stretching a rubber sheet with a picture on it between your thumb and forefinger.

### gesture conflict
**Meaning:** Two parts of a screen, or the app and the system, claiming the same finger movement, such as a carousel inside a swipeable tab or a drawer against the back gesture. The developer must decide who wins.
**Usage:** "Swiping the image slider changes tabs instead, we have a gesture conflict."
**Related:** nested scrolling, predictive back gesture, gesture recognizer (gesture detector, gesture detection), carousel (view pager)
**Plain:** One swipe could mean two things, and the phone picks the wrong one.
**Simple:** Two people reach for the same door handle, one to push and one to pull.

### nested scrolling
**Meaning:** A scrollable area inside another, where finger movement has to be shared between inner and outer content. Frameworks offer nested scroll support, but same-direction nesting often causes jank, lost lazy loading or stuck gestures.
**Usage:** "A lazy list inside a scroll view measures every row, merge them into one list."
**Related:** gesture conflict, ScrollView vs lazy list, collapsing toolbar (large title), slivers (CustomScrollView, Flutter)
**Plain:** A scrolling box within a scrolling page, where it can be unclear which one your finger moves.
**Simple:** Walking on a moving walkway inside a moving train: which movement takes you where?

### touch event (MotionEvent)
**Meaning:** The raw data about a finger touching, moving or lifting, delivered on Android as MotionEvent objects and on iOS as UITouch. It passes through the view tree, where containers may intercept it before a child handles it.
**Usage:** "The parent intercepts the MotionEvent once it moves, so the child never sees the swipe."
**Related:** hit testing, gesture recognizer (gesture detector, gesture detection), responder chain, view hierarchy (view tree)
**Plain:** The phone's report of where your finger is and what it is doing, many times a second.
**Simple:** A sports commentator calling each moment: down here, moving left, now lifted.

### hit testing
**Meaning:** Working out which element lies under a touch point, taking position, stacking order, visibility and enabled state into account. Custom shapes and invisible overlays often cause taps to reach the wrong element.
**Usage:** "An invisible loading overlay still wins the hit test and swallows taps."
**Related:** touch event (MotionEvent), z-order (elevation), responder chain, tap target size (touch target)
**Plain:** Figuring out what you actually touched.
**Simple:** A dart hits the board and the scorer checks which segment, on the topmost layer, it landed in.

### responder chain
**Meaning:** The path iOS follows to find an object that handles an event: from the first responder up through its parent views, view controllers, window and application. The keyboard and untargeted actions rely on it.
**Usage:** "Send the action with a nil target and the responder chain finds whoever implements it."
**Related:** target-action (UIKit), hit testing, focus (input focus), UIViewController (View Controller)
**Plain:** If one part of the screen doesn't know what to do with your action, it passes it up until something does.
**Simple:** A question goes from the new clerk to the supervisor to the manager until someone can answer it.

### focus (input focus)
**Meaning:** The state of one element currently receiving keyboard input or remote and switch navigation. Apps move it between form fields, show it visibly and set it sensibly when screens or dialogs appear.
**Usage:** "Move focus to the next field when they press Next on the keyboard."
**Related:** keyboard dismissal, focus order (reading order), text field (input field), switch access and voice control
**Plain:** The one item that is "active" right now, where your typing will go.
**Simple:** A stage spotlight: only one performer is lit, and the next line comes from there.

### keyboard dismissal
**Meaning:** Hiding the on-screen keyboard when the user taps elsewhere, scrolls, submits or leaves the screen. Platforms differ in what happens automatically, especially on iOS, where number pads have no return key.
**Usage:** "There's no way to close the number pad, add a Done button above it."
**Related:** soft keyboard handling (on-screen keyboard, IME insets), focus (input focus), keyboard type (input type), edge-to-edge display (WindowInsets)
**Plain:** Getting the keyboard out of the way once you've finished typing.
**Simple:** Putting the pen cap back on and pushing the notepad aside so you can see the table again.

### animation (UI animation)
**Meaning:** Movement or change over time that shows where things came from, confirms actions and guides attention. Mobile animations should be short, interruptible, run smoothly at the display's rate and respect reduced motion settings.
**Usage:** "The animation blocks taps until it ends, make it interruptible."
**Related:** easing (interpolator), spring animation, screen transition, reduced motion
**Plain:** Things on screen moving or fading so changes are easy to follow.
**Simple:** Watching a drawer slide open tells you where the scissors came from, unlike having them appear.

### easing (interpolator)
**Meaning:** The function that changes an animation's speed over its duration, for example starting slowly and settling gently. Android calls it an interpolator or easing, and iOS offers timing curves.
**Usage:** "Linear feels robotic, use ease-out for things entering the screen."
**Related:** animation (UI animation), spring animation, screen transition, Material Design (Material 3, Material You)
**Plain:** How movement speeds up and slows down, so it looks natural.
**Simple:** A bus pulls away gently and brakes softly instead of jumping to full speed and stopping dead.

### spring animation
**Meaning:** An animation driven by a simulated spring with stiffness and damping instead of a fixed duration. It can carry over a gesture's velocity and change target mid-flight without a visible jolt.
**Usage:** "Use a spring so the card keeps the speed of the fling."
**Related:** easing (interpolator), animation (UI animation), gesture, Reanimated (React Native Reanimated)
**Plain:** Movement that behaves like something on a spring, with a soft settle or a little bounce.
**Simple:** Pull a screen door and let go: it swings back faster or slower depending on how hard you pulled.

### screen transition
**Meaning:** The animation between two screens, such as sliding in on push or rising from the bottom for a modal. It signals the relationship and direction, and should match platform conventions and the back gesture.
**Usage:** "Use the default push transition so swipe back feels right on iOS."
**Related:** shared element transition (hero animation), predictive back gesture, stack navigation (push and pop), animation (UI animation)
**Plain:** The way one page slides or fades into the next.
**Simple:** Turning a page in a book: the direction tells you whether you're going forward or back.

### shared element transition (hero animation)
**Meaning:** A transition where an element such as a photo or card appears to travel and resize from one screen into its place on the next. Flutter calls it a Hero animation, and it helps users keep their bearings.
**Usage:** "The thumbnail should grow into the header image with a shared element transition."
**Related:** screen transition, animation (UI animation), card (UI card), Widgets (Flutter)
**Plain:** The picture you tapped flies and grows into its spot on the next page.
**Simple:** Picking a photo off a table and bringing it close to your face: it's clearly the same one.

### reduced motion
**Meaning:** A system accessibility setting asking apps to avoid large movement, zooming and parallax that can cause dizziness. Apps read it and swap such effects for simple fades or no animation.
**Usage:** "With reduced motion on, crossfade instead of zooming."
**Related:** animation (UI animation), parallax effect, Accessibility (Cross-Platform), screen transition
**Plain:** A phone setting for people who feel unwell from lots of movement on screen.
**Simple:** Asking the driver to take the curves gently because you get carsick.

### parallax effect
**Meaning:** Layers moving at different speeds while scrolling or tilting the device, creating a sense of depth, such as a header image drifting slower than the text. It costs drawing work and should be off under reduced motion.
**Usage:** "Add a subtle parallax to the header, half the scroll speed."
**Related:** collapsing toolbar (large title), reduced motion, animation (UI animation), overdraw
**Plain:** The background moves more slowly than the front, which makes the screen feel deep.
**Simple:** From a train window, nearby poles whip past while distant hills barely move.

### collapsing toolbar (large title)
**Meaning:** A tall header that shrinks into a compact bar as content scrolls up and expands again at the top. iOS offers large titles, and Android provides collapsing app bars in Views and Material components.
**Usage:** "The large title should collapse with the list, not jump."
**Related:** app bar (top bar, toolbar), nested scrolling, sticky header, parallax effect
**Plain:** A big heading that becomes small as you scroll, leaving more room for content.
**Simple:** A shop awning that rolls up to a slim strip once you walk past it into the store.

### sticky header
**Meaning:** A section title that stays pinned at the top while its rows scroll beneath it, until the next section pushes it away. Compose, SwiftUI and UIKit lists support it directly.
**Usage:** "Make the date headers sticky so you always know which day you're reading."
**Related:** list (scrolling list), collapsing toolbar (large title), lazy list (LazyColumn, LazyRow), UITableView
**Plain:** A heading that stays visible while you scroll through its part of the list.
**Simple:** The column names at the top of a timetable that stay in sight as you run your finger down.

### design system
**Meaning:** A shared set of components, styles, rules and documentation that designers and developers use to build consistent screens. In mobile teams it must map onto both platforms' conventions, often as a common component library per platform.
**Usage:** "Don't build a new button, the design system already has one with loading and disabled states."
**Related:** design tokens, theme and style (Android themes), Human Interface Guidelines (HIG), Material Design (Material 3, Material You)
**Plain:** A team's agreed kit of buttons, colors and rules, so every screen looks and behaves alike.
**Simple:** A box of matching building bricks with a guide, instead of everyone carving their own.

### design tokens
**Meaning:** Named values for colors, spacing, type, corner radius and motion, stored in one platform-neutral source and generated into Android, iOS and web code. Changing a token updates every place that uses it.
**Usage:** "Use the surface-primary token, not a hex value, so dark mode works."
**Related:** design system, theme and style (Android themes), color resource and semantic color, spacing scale (8-point grid)
**Plain:** Labels for design choices, such as "main color", so all apps use the same value and it can be changed in one place.
**Simple:** A paint shop sells "house blue" by name: remix it once and every new can matches.

### color resource and semantic color
**Meaning:** A color stored under a name, ideally describing its role such as error or background, with variants for light, dark and high contrast. The system picks the matching value at runtime.
**Usage:** "That's hard-coded black text, swap it for the semantic label color."
**Related:** theme and style (Android themes), design tokens, asset catalog (.xcassets), color contrast
**Plain:** Colors are named by their job, not their shade, so they can change automatically in dark mode.
**Simple:** "Chalk color" is white on a blackboard and dark on a whiteboard, but always means "writing".

### typography scale (text styles)
**Meaning:** A fixed set of named text styles, such as title, body and caption, each with size, weight and line height. Using system-aware styles lets text grow with the user's font size setting.
**Usage:** "Use the body text style instead of 15 points, so Dynamic Type works."
**Related:** Dynamic Type, font scaling (large text), custom font, design tokens
**Plain:** A small menu of text sizes for headings, normal text and notes.
**Simple:** A newspaper uses the same few sizes for headline, story and caption every day.

### custom font
**Meaning:** A typeface shipped inside the app or downloaded, used instead of the system font. It adds size, needs a license covering app embedding, must include the required languages and should still scale with system text settings.
**Usage:** "The custom font has no Cyrillic, so Ukrainian text falls back and looks mixed."
**Related:** typography scale (text styles), font scaling (large text), app size (download size vs install size), Localization (Cross-Platform)
**Plain:** The app brings its own lettering style instead of using the phone's usual one.
**Simple:** A café writes its menu in its own hand lettering, and must check it has every letter it needs.

### font scaling (large text)
**Meaning:** Respecting the user's system text size, which can be much larger than default. Layouts must wrap, scroll or rearrange instead of clipping, using sp on Android and Dynamic Type on iOS.
**Usage:** "At the largest font size the price disappears, let the row stack vertically."
**Related:** Dynamic Type, dp and sp (density-independent pixels, scale-independent pixels), text truncation (ellipsis), Accessibility Audit (Mobile)
**Plain:** Some people make the phone's text much bigger, and the app has to cope without cutting things off.
**Simple:** A large-print book needs more pages, not the same pages with words running off the edge.

### text truncation (ellipsis)
**Meaning:** Cutting text that doesn't fit and marking the cut with three dots, at the end or sometimes the middle. Longer translations and large fonts trigger it often, so key information like prices shouldn't be truncated.
**Usage:** "Truncate the file name in the middle so the extension stays visible."
**Related:** font scaling (large text), Pseudolocalization, layout
**Plain:** When words don't fit, the app shows the beginning followed by "..."
**Simple:** A luggage tag too small for your full address shows the start and trails off.

### vector drawable
**Meaning:** An Android XML resource describing an image as paths, so it scales sharply to any screen density from one file. It suits icons and simple graphics, while complex artwork is slow to render this way.
**Usage:** "Import the SVG as a vector drawable and delete the five PNG copies."
**Related:** Density / Screen Density (dpi), SF Symbols, app size (download size vs install size), Adaptive Icon
**Plain:** A picture stored as drawing instructions, so it stays crisp at any size.
**Simple:** "Draw a circle in the middle" works on a stamp or a billboard, unlike an enlarged photo.

### image scale modes (fit, fill, crop)
**Meaning:** The rules for placing an image in a frame of a different shape: fit shows all of it with empty space, fill or crop covers the frame and cuts edges, and stretching distorts it.
**Usage:** "Use crop for avatars and fit for product photos, we're cutting off the shoes."
**Related:** aspect ratio, avatar (profile picture), image loading library (Glide, Coil), bitmap memory
**Plain:** Whether a picture is shrunk to fit whole, trimmed to fill the space or squashed.
**Simple:** Putting a wide postcard in a square frame: leave strips blank or snip the sides.

### points vs pixels
**Meaning:** Points on iOS, like dp on Android, are layout units that stay roughly the same physical size across screens, while pixels are the actual dots. The scale factor says how many pixels make one point.
**Usage:** "The design is 390 points wide, not 390 pixels, don't divide again."
**Related:** dp and sp (density-independent pixels, scale-independent pixels), 2x and 3x images (Retina scale factors), Density / Screen Density (dpi), tap target size (touch target)
**Plain:** Apps measure in a unit that looks the same size on every phone, even though sharper screens use more dots for it.
**Simple:** A one-inch square can be filled with a few large mosaic tiles or many tiny ones.

### aspect ratio
**Meaning:** The proportion of width to height of a screen, image or video, such as 16:9 or 4:3. Phones, foldables and tablets differ widely, so apps crop, letterbox or adapt layouts instead of assuming one shape.
**Usage:** "Lock the video container to 16:9 so the page doesn't jump when it loads."
**Related:** image scale modes (fit, fill, crop), screen orientation (portrait and landscape, rotation handling), foldables and large screens (adaptive layout for foldables and tablets)
**Plain:** The shape of a rectangle: how wide it is compared with how tall.
**Simple:** A paperback and a panorama photo are both rectangles, but one won't fill the other without cutting or gaps.

### accessibility label (content description)
**Meaning:** Text that a screen reader speaks for an element that has no readable text of its own, such as an icon or image. It is contentDescription on Android and accessibilityLabel on iOS, and decorative images should have none.
**Usage:** "VoiceOver reads the file name of that image, set a proper label."
**Related:** TalkBack / VoiceOver (Mobile Screen Readers), icon button, accessibility traits and roles, Semantics (Flutter Accessibility)
**Plain:** A hidden description that the phone reads aloud to people who can't see the button or picture.
**Simple:** Braille next to an elevator button: the symbol means nothing to a blind passenger without it.

### accessibility traits and roles
**Meaning:** Information telling assistive technology what an element is and its state, such as button, header, selected or disabled. Custom controls need it set explicitly, or they sound like plain text.
**Usage:** "Your clickable card has no button role, TalkBack users don't know it does anything."
**Related:** accessibility label (content description), custom view, focus order (reading order), Accessibility (Cross-Platform)
**Plain:** The app tells the screen reader whether something is a button, a heading or switched on.
**Simple:** A door sign saying "push" and "occupied" tells you what it is and what state it's in.

### color contrast
**Meaning:** The difference in brightness between text or icons and their background, expressed as a ratio. WCAG asks for at least 4.5 to 1 for normal text and 3 to 1 for large text, which matters on phones in sunlight.
**Usage:** "Light gray on white fails contrast, darken the hint text."
**Related:** WCAG (Web Content Accessibility Guidelines, Mobile), safe color for color blindness, color resource and semantic color, Accessibility Audit (Mobile)
**Plain:** How clearly text stands out from what is behind it.
**Simple:** Yellow chalk on a blackboard is easy to read; yellow marker on a yellow note is not.

### focus order (reading order)
**Meaning:** The sequence in which a screen reader or keyboard moves through elements. It should follow the visual and logical flow, and custom layouts or overlays may need grouping or explicit ordering.
**Usage:** "VoiceOver reads the price before the product name, group the card and fix the order."
**Related:** focus (input focus), accessibility traits and roles, TalkBack / VoiceOver (Mobile Screen Readers), modal presentation
**Plain:** The order in which the phone reads out the things on screen.
**Simple:** A tour guide should walk the rooms in sensible order, not jump from the attic to the porch and back.

### switch access and voice control
**Meaning:** Assistive features for people who can't tap precisely: switch control steps through items using one or a few buttons, and voice control acts on spoken names. Both depend on proper labels and focusable controls.
**Usage:** "Voice Control can't activate it because the visible text and the label differ."
**Related:** accessibility label (content description), focus order (reading order), tap target size (touch target), Accessibility Service Abuse
**Plain:** Ways to use a phone without touching exact spots, by pressing a big button or by speaking.
**Simple:** A cursor moves along the choices and you slap one large button when it reaches yours.

### safe color for color blindness
**Meaning:** Designing so meaning never depends on color alone, by adding icons, labels or patterns, and choosing pairs that remain distinct with color vision deficiencies. Red against green is the classic trap.
**Usage:** "The status dot is only red or green, add an icon."
**Related:** color contrast, accessibility label (content description), WCAG (Web Content Accessibility Guidelines, Mobile), design system
**Plain:** Some people can't tell certain colors apart, so the app also uses shapes or words.
**Simple:** Traffic lights still work for many colorblind drivers because red is always at the top.

### custom view
**Meaning:** A UI element you build yourself by combining existing ones or drawing and handling touches directly, when standard components don't fit. You also take on measuring, state saving and accessibility.
**Usage:** "The chart is a custom view, so TalkBack sees nothing unless we add semantics."
**Related:** Canvas drawing (Android Canvas), composable function (@Composable), Android View (View), accessibility traits and roles
**Plain:** A screen part the developer makes from scratch because no ready-made one does the job.
**Simple:** Building a shelf to fit an odd corner, and then being the one who has to make sure it holds.

### Canvas drawing (Android Canvas)
**Meaning:** Painting lines, shapes, text and bitmaps yourself with Canvas and Paint in a view's onDraw or a Compose Canvas. It gives full control but runs on the drawing path, so avoid allocations and heavy work there.
**Usage:** "Draw the progress ring on a Canvas and don't create Paint objects inside onDraw."
**Related:** custom view, allocation churn, overdraw, Canvas / CustomPainter (Flutter)
**Plain:** The app draws its own graphics dot by dot and line by line, like on a blank sheet.
**Simple:** Sketching a dial with compass and pen instead of sticking on a ready-made picture.

### overdraw
**Meaning:** Painting the same pixel several times in one frame, typically through stacked backgrounds and hidden layers. It wastes GPU time and power, and Android has a developer option that colors affected areas.
**Usage:** "The window, the container and the card all paint white, remove two to cut overdraw."
**Related:** GPU rendering profile (HWUI bars), view hierarchy (view tree), z-order (elevation), dropped frame (slow frame)
**Plain:** The phone paints over the same spot again and again, though only the top layer is seen.
**Simple:** Painting a wall three colors in a row when only the last one will ever show.

### ScrollView vs lazy list
**Meaning:** A scroll view builds and keeps all its content at once, which suits short forms and articles. A lazy or recycling list creates only visible rows, which long or growing collections need to stay fast.
**Usage:** "Five settings are fine in a ScrollView, a thousand messages need a lazy list."
**Related:** lazy list (LazyColumn, LazyRow), RecyclerView, nested scrolling, lazy loading
**Plain:** Either the app prepares the whole page in advance, or only the part you're looking at.
**Simple:** Laying out every book on the floor at once, versus pulling each from the shelf as you reach it.

### split-screen and multi-window
**Meaning:** The app sharing the display with others and being resized at runtime, on tablets, foldables and desktop-style modes. Layouts must follow the window size, not the device, and keep state across changes.
**Usage:** "In split screen we still render the tablet layout, check the window width instead of the device type."
**Related:** window size class (compact, medium, expanded), Configuration Change, foldables and large screens (adaptive layout for foldables and tablets), drag and drop
**Plain:** Two apps side by side, so each gets only part of the screen.
**Simple:** Sharing a desk: your papers need to rearrange themselves when a colleague takes half.

### adaptive layout (list-detail layout)
**Meaning:** A layout that changes structure with the available space, for example showing a list or its detail on a phone and both side by side on a wide window. Selection and back behavior must work in both.
**Usage:** "Use a list-detail scaffold so rotating a tablet doesn't lose the open email."
**Related:** window size class (compact, medium, expanded), tablet layout, split-screen and multi-window, Size Classes
**Plain:** The screen shows one panel when narrow and two when there's room.
**Simple:** A newspaper folded shows one column; opened flat, the index sits next to the story.

### tablet layout
**Meaning:** A design that uses a large screen well, with multiple panes, side navigation, limited line lengths and keyboard and pointer support, instead of a stretched phone screen. Stores and users notice the difference.
**Usage:** "The tablet layout is just our phone form stretched a foot wide."
**Related:** adaptive layout (list-detail layout), window size class (compact, medium, expanded), navigation drawer (side drawer, hamburger menu), grid layout
**Plain:** A version of the app arranged to make good use of a bigger screen.
**Simple:** Moving into a larger apartment, you add rooms and furniture rather than stretching your old sofa.

### Jetpack Compose vs XML views
**Meaning:** Two ways to build Android interfaces: Compose describes UI in Kotlin functions that update with state, while the older system defines views in XML and changes them from code. Both can be mixed during migration.
**Usage:** "New screens are Compose, the old XML ones stay until we touch them anyway."
**Related:** Jetpack Compose, XML layout (layout resource), declarative UI, ViewBinding
**Plain:** A newer and an older method for making Android screens.
**Simple:** A live map that redraws itself as you move, compared with a paper map you mark by hand.

### SwiftUI vs UIKit
**Meaning:** Apple's two UI frameworks: SwiftUI is declarative and updates views from state, while UIKit is older, imperative and built around view controllers. Apps often combine them through hosting controllers and representable wrappers.
**Usage:** "We build it in SwiftUI and wrap the camera view from UIKit."
**Related:** SwiftUI, UIKit, UIViewRepresentable, declarative UI
**Plain:** A newer and an older toolkit for building iPhone screens, which can work together.
**Simple:** An automatic gearbox and a manual one in the same garage: less effort with one, finer control with the other.

### in-app message
**Meaning:** A banner, card or dialog shown inside the app while someone is using it, often targeted and managed remotely. Unlike push it needs no notification permission, but it shouldn't interrupt important tasks.
**Usage:** "Announce the new filter with an in-app message, not a push."
**Related:** coach mark, Remote Config (Firebase Remote Config), notification fatigue, dialog (alert)
**Plain:** A note from the app that appears while you're using it.
**Simple:** A shop assistant mentioning an offer while you're inside, rather than calling you at home.

### coach mark
**Meaning:** An overlay that highlights a control and explains it to first-time users, often as part of a short tour. Show it when the feature is relevant, allow skipping and don't repeat it.
**Usage:** "The coach mark keeps coming back after reinstall and points at a button that moved."
**Related:** popover and tooltip, onboarding, TipKit, in-app message
**Plain:** A little spotlight with a hint that shows you what a button does the first time.
**Simple:** A friend points at the trunk release in your rental car once, then leaves you to drive.

### dark pattern
**Meaning:** Interface design that steers people into choices they didn't intend, such as a hidden close button on a paywall or hard-to-find cancellation. Store rules and consumer law forbid many of them.
**Usage:** "A gray 'no thanks' the size of an ant is a dark pattern, review will flag it."
**Related:** paywall, free trial, GDPR consent in apps (consent management platform), Deceptive Behavior Policy
**Plain:** A design trick that gets you to pay, agree or stay when you didn't mean to.
**Simple:** A shop where the exit is painted to look like a wall and the only obvious door leads to the register.

### confirmation vs undo
**Meaning:** Two ways to protect against mistakes: asking before an action, or doing it at once and offering to reverse it for a short time. Undo suits frequent, reversible actions; confirmation suits rare, permanent ones.
**Usage:** "Archive gets an undo snackbar, deleting the account gets a confirmation."
**Related:** dialog (alert), snackbar, swipe to delete (swipe action), soft delete
**Plain:** Either the app asks "are you sure?" first, or it lets you take the action back afterwards.
**Simple:** A pencil with an eraser needs no questions; before shredding a document you stop and check.

### 2x and 3x images (Retina scale factors)
**Meaning:** Bitmap versions of an image at two or three times its point size for high-density iOS screens, kept in the asset catalog. A 40 point icon needs 80 and 120 pixel files unless a vector is used.
**Usage:** "The logo looks soft on the Pro, the 3x image is missing."
**Related:** points vs pixels, asset catalog (.xcassets), Density / Screen Density (dpi), SF Symbols
**Plain:** Extra sharp copies of a picture for screens with very fine dots. Retina is Apple's name for such screens.
**Simple:** A finer weave needs more threads to show the same pattern without blur.
