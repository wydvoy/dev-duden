# User interface basics

Interface and design words every developer meets.

### user interface (UI)
**Meaning:** The part of a product people see and interact with, such as screens, buttons, menus, text and voice or command input.
**Usage:** "The logic is done, the UI still needs a loading state."
**Related:** user experience (UX), GUI, design system, UI component
**Plain:** Everything you look at and touch when using an app.
**Simple:** On a microwave, it's the buttons and the little display, not the parts inside.

### user experience (UX)
**Meaning:** How it is for a person to use a product to reach their goal, including ease, clarity, speed, trust and accessibility. It covers more than how the screens look.
**Usage:** "It works, but five steps to change a password is bad UX."
**Related:** user interface (UI), usability testing, accessibility, user research
**Plain:** How easy and pleasant something feels to use.
**Simple:** A door with a handle that makes you pull when you should push looks fine and is still annoying.

### GUI (graphical user interface)
**Meaning:** An interface with windows, icons, buttons and menus operated by mouse, keyboard or touch, as opposed to typing commands in a text terminal.
**Usage:** "There's no GUI for this tool, you run it from the command line."
**Related:** user interface (UI), command-line interface, window, widget
**Plain:** The picture-based way of using a computer, where you click or tap things.
**Simple:** Choosing from a menu with photos and pointing, instead of reciting the exact name of each dish.

### wireframe
**Meaning:** A simple outline of a screen showing what goes where and in what order, without colors, final text or visual styling. It is used to agree on structure early and cheaply.
**Usage:** "Let's settle the wireframe before anyone picks colors."
**Related:** mockup, prototype, layout, information architecture
**Plain:** A rough sketch of a screen made of boxes and lines.
**Simple:** A floor plan drawn on a napkin: where the rooms go, not what color the walls are.

### mockup
**Meaning:** A detailed static picture of how a screen should look, with real styling, colors and typical content. It shows appearance but doesn't work when clicked.
**Usage:** "The mockup uses short names, what happens with a really long one?"
**Related:** wireframe, prototype, design handoff, design system
**Plain:** A realistic image of a screen before it is built.
**Simple:** An architect's rendering of a house: it looks real, but you can't open the door.

### prototype (clickable prototype)
**Meaning:** An early, simplified version built to try out an idea or flow before investing in the real thing. A clickable prototype links screens so people can walk through them without working logic behind it.
**Usage:** "Test the clickable prototype with three people before we write code."
**Related:** wireframe, mockup, usability testing, proof of concept
**Plain:** A trial version used to see whether an idea works for people.
**Simple:** A cardboard model of a kiosk that you can walk up to and pretend to use.

### design system
**Meaning:** A shared collection of reusable components, design tokens such as colors and spacing, and usage guidelines, available to designers and developers so products stay consistent.
**Usage:** "Don't style a new button, take the one from the design system."
**Related:** UI component, design tokens, style guide, accessibility
**Plain:** A common kit of ready-made screen parts and rules so everything looks and behaves alike.
**Simple:** A box of matching building bricks with a booklet on how to combine them.

### UI component (widget)
**Meaning:** A self-contained, reusable piece of an interface, such as a button, date picker or card, with its own appearance and behavior.
**Usage:** "Turn that header into a component, we use it on every page."
**Related:** design system, props, layout, reusability
**Plain:** A building block of a screen that can be used again and again.
**Simple:** The same light switch model installed in every room of a house.

### button and call to action (CTA)
**Meaning:** A button triggers an action when pressed. A call to action is the prominent button or link that invites the user to take the main next step, such as signing up.
**Usage:** "Two primary buttons compete here, pick one call to action."
**Related:** UI component, visual hierarchy, conversion rate, link
**Plain:** A thing you click to make something happen, and the one the page most wants you to click.
**Simple:** A lift has many buttons, but the big glowing one is made to catch your eye first.

### form (input form)
**Meaning:** A group of fields where users enter data and submit it. Good forms have clear labels, sensible input types and helpful validation messages, and keep what was typed after an error.
**Usage:** "The form wipes everything when one field is wrong, people will give up."
**Related:** input field, validation, submit button, error state
**Plain:** The boxes you fill in, for example to sign up or order something.
**Simple:** A paper application with labeled lines that you fill out and hand in at the counter.

### modal (dialog, popup)
**Meaning:** A window layered over the page that must be answered or closed before the rest can be used. It should manage keyboard focus, close predictably and be used sparingly.
**Usage:** "Use a modal only for the delete confirmation, not for tips."
**Related:** dialog, focus, toast, overlay
**Plain:** A box that pops up in front of everything and waits for your answer.
**Simple:** A shop assistant stepping in front of you with "Are you sure?" and not moving until you reply.

### toast (snackbar)
**Meaning:** A small, temporary message that appears over the interface to confirm something, such as "Saved", and disappears on its own without blocking the user. Important errors shouldn't rely on it.
**Usage:** "Show a toast with an undo button after archiving."
**Related:** notification, modal, feedback, undo and redo
**Plain:** A short note that pops up on screen and goes away by itself.
**Simple:** The brief chime and light that says your contactless payment went through.

### tooltip
**Meaning:** A small text hint that appears when a user hovers over or focuses an element. Touch screens have no hover, so essential information shouldn't live only there.
**Usage:** "Add a tooltip, nobody knows what that icon does."
**Related:** hover, icon, accessibility, help text
**Plain:** A little label that appears when you point at something to explain it.
**Simple:** A museum guide who whispers what an object is only when you stop and point at it.

### dropdown (select menu)
**Meaning:** A control that opens a list of options when activated, used to pick a value or command while saving space. For very few options, visible radio buttons are often easier.
**Usage:** "A dropdown with two entries should just be a toggle or radio buttons."
**Related:** radio button, search autocomplete, form, menu
**Plain:** A box that unfolds into a list of choices when you click it.
**Simple:** A roller blind of options: pull it down, pick one, and it rolls back up.

### checkbox vs radio button
**Meaning:** Checkboxes let users turn each option on or off independently, so several can be selected. Radio buttons form a group where only one choice can be selected at a time.
**Usage:** "Delivery method should be radio buttons, you can't pick both."
**Related:** form, toggle switch, dropdown, input field
**Plain:** Square boxes allow many ticks. Round buttons allow only one pick from the group.
**Simple:** Pizza toppings are checkboxes: take as many as you like. Pizza size is radio buttons: choose one.

### toggle switch
**Meaning:** A control with two states, on and off, whose change takes effect immediately, typically for settings. If a change only applies after pressing save, a checkbox is usually clearer.
**Usage:** "The toggle switch should apply right away, no save button."
**Related:** checkbox, settings screen, form, feature flag
**Plain:** An on-screen switch that turns something on or off as soon as you flip it.
**Simple:** A wall light switch: flick it and the lamp reacts at once.

### navigation bar (menu, hamburger menu)
**Meaning:** The area holding links to the main sections of a site or app. On small screens it is often collapsed behind a three-line "hamburger" icon that opens the menu.
**Usage:** "On mobile, move the extra links into the hamburger menu."
**Related:** breadcrumb, information architecture, responsive design, tab bar
**Plain:** The strip of links that takes you to the main parts of an app. The three-line icon hides them until you tap it.
**Simple:** The signs at a supermarket entrance pointing to the main aisles.

### breadcrumb
**Meaning:** A line of links showing the current page's place in the hierarchy, such as Home, Products, Shoes, so users can jump back up a level.
**Usage:** "Add breadcrumbs, people get lost three categories deep."
**Related:** navigation bar, information architecture, hierarchy, link
**Plain:** A small trail at the top of a page that shows where you are and lets you step back.
**Simple:** Like a trail of crumbs in the woods: follow it back toward where you started.

### loading spinner (progress bar)
**Meaning:** A visual sign that work is in progress. A spinner shows only that something is happening, while a progress bar shows how much is done and suits longer tasks with measurable steps.
**Usage:** "Uploads take a minute, use a progress bar instead of a spinner."
**Related:** skeleton screen, latency, feedback, asynchronous
**Plain:** The turning circle or filling bar that tells you to wait and that the app hasn't frozen.
**Simple:** A kettle's glowing light says it's working. A filling water gauge says how far along it is.

### empty state
**Meaning:** What a screen shows when there is nothing to display, such as a new account or a search without results. A good one explains why and offers a next step.
**Usage:** "The empty state is just a blank page, add a button to create the first project."
**Related:** onboarding flow, error state, call to action, placeholder
**Plain:** The screen you see before there is anything to show.
**Simple:** A new photo album with a first page that says "Glue your first picture here".

### error state (inline validation)
**Meaning:** How the interface looks when something fails, with a clear message and a way to recover. Inline validation shows the problem next to the field concerned, ideally once the user has finished typing there.
**Usage:** "Show the error under the email field, not in a popup after submitting."
**Related:** form, validation, empty state, error message
**Plain:** The screen tells you what went wrong, right where it happened, and how to fix it.
**Simple:** A teacher circles the wrong answer and notes why, instead of just saying "something's wrong".

### dark mode
**Meaning:** A color scheme with light text on dark backgrounds, often following the system setting. It needs its own checked colors for contrast, images and shadows rather than simple inversion.
**Usage:** "The logo disappears in dark mode, we need a light version."
**Related:** theme, design tokens, color contrast, system preferences
**Plain:** A version of the screen with a dark background, which many people find easier on the eyes at night.
**Simple:** Switching from white paper to a blackboard: you need light chalk, because the dark pen no longer shows.

### layout (grid layout)
**Meaning:** The arrangement and sizing of elements on a screen. A grid layout places them in rows and columns, which helps alignment and lets the design adapt to different widths.
**Usage:** "Switch to a grid layout so the cards wrap on smaller screens."
**Related:** responsive design, flexbox, spacing, wireframe
**Plain:** Where everything sits on the screen and how much room it gets.
**Simple:** Arranging pictures on a wall in neat rows, with fewer columns on a narrow wall.

### pixel and resolution (DPI)
**Meaning:** A pixel is the smallest dot of a digital image or screen, and resolution is how many there are, such as 1920 by 1080. DPI or PPI describes density, which affects how large and sharp the same image appears.
**Usage:** "Export the icons at twice the size for high-DPI screens."
**Related:** screen density, vector graphics, scaling, responsive design
**Plain:** Screen pictures are made of tiny dots. More dots packed closely give a sharper picture. DPI means dots per inch.
**Simple:** A mosaic made of small tiles shows finer detail than one the same size made of big tiles.

### typography (font, typeface)
**Meaning:** The choice and arrangement of text: typeface, size, weight, line height and line length. A typeface is the design family, and a font is a specific file or style of it.
**Usage:** "Fix the typography first, the lines are too long to read comfortably."
**Related:** line height, readability, design system, web font
**Plain:** How text looks and is laid out, which affects how easy it is to read.
**Simple:** The same recipe in cramped tiny script or in clear, spaced print: one you can cook from.

### color contrast
**Meaning:** The difference in brightness between text or controls and their background, expressed as a ratio. Accessibility guidelines such as WCAG set minimum ratios so people can read comfortably.
**Usage:** "That light gray text fails the color contrast check."
**Related:** accessibility, WCAG, dark mode, typography
**Plain:** How clearly something stands out from its background.
**Simple:** Black marker on white paper reads easily. Yellow marker on white is a struggle.

### focus (keyboard focus)
**Meaning:** The element that currently receives keyboard input, usually marked with a visible outline. Users move it with Tab, so the order must be logical and the marker must not be hidden.
**Usage:** "After closing the dialog, put the focus back on the button that opened it."
**Related:** accessibility, tab order, keyboard shortcut, modal
**Plain:** The spot on screen where your typing will go right now.
**Simple:** A spotlight on a stage: whoever stands in it is the one being heard.

### keyboard shortcut (hotkey)
**Meaning:** A key or key combination that triggers a command directly, such as Ctrl+S to save, or Cmd+S on a Mac. It should avoid clashing with system and browser shortcuts.
**Usage:** "Add a keyboard shortcut for search and show it in the tooltip."
**Related:** accessibility, command palette, focus, tooltip
**Plain:** Pressing a few keys together to do something without using the mouse.
**Simple:** Speed dial: one quick press instead of going through the whole contact list.

### drag and drop
**Meaning:** Grabbing an item with mouse or finger, moving it and releasing it to move, reorder or upload it. Provide a keyboard or button alternative for people who can't drag.
**Usage:** "Drag and drop works for reordering, but add up and down buttons too."
**Related:** accessibility, touch gestures, file upload, pointer events
**Plain:** Picking something up on screen, sliding it somewhere else and letting go.
**Simple:** Moving a fridge magnet to a new spot.

### infinite scroll vs pagination
**Meaning:** Infinite scroll loads more items automatically as you reach the end. Pagination splits results into numbered pages. Scrolling suits casual browsing, while pages make it easier to find a position again and reach the footer.
**Usage:** "Use pagination for search results, people want to get back to item forty."
**Related:** lazy loading, footer, search results, load more button
**Plain:** Either the list keeps growing as you scroll, or it's split into pages you flip through.
**Simple:** A sushi conveyor belt that never stops versus a printed catalog with page numbers.

### onboarding flow (first-run experience)
**Meaning:** The first screens and steps a new user goes through to set up and understand a product. The aim is to get them to something useful quickly, with skippable explanations.
**Usage:** "People drop off in the onboarding flow at the permissions screen."
**Related:** empty state, activation, signup, user experience (UX)
**Plain:** The welcome tour and setup when you open an app for the first time.
**Simple:** A first day at a new job: get your desk, learn the basics and do one real task.

### dark pattern (deceptive design)
**Meaning:** An interface choice that steers people into things they didn't intend, such as preselected extras, hidden cancel options or guilt-laden wording. It harms trust and is restricted by law in some places.
**Usage:** "Hiding the unsubscribe link is a dark pattern, we're not doing that."
**Related:** consent, user experience (UX), cookie banner, opt-out
**Plain:** A design trick that gets you to click or pay for something you didn't really want.
**Simple:** A shop that slips extra items into your basket and hopes you don't check the receipt.

### push notification
**Meaning:** A message a server sends to a user's device that appears even when the app isn't open, delivered through the platform's notification service and usually requiring permission.
**Usage:** "Send a push notification when the order ships, not for every small update."
**Related:** notification permission, toast, webhook, background process
**Plain:** An alert that pops up on your phone from an app you're not currently using.
**Simple:** A note slipped under your door, instead of you having to go and ask whether there's news.

### search autocomplete (typeahead)
**Meaning:** Suggestions that appear and update while a user types a query. Requests are usually debounced, and the list must be usable with a keyboard.
**Usage:** "The autocomplete fires a request on every keystroke, add a debounce."
**Related:** debounce, search index, dropdown, latency
**Plain:** The box guesses what you're looking for while you're still typing.
**Simple:** A friend who hears the start of your sentence and offers a few likely endings to pick from.

### WYSIWYG (rich text editor)
**Meaning:** "What you see is what you get": an editor where text looks, while you edit, much like the final result, with formatting buttons instead of typed markup.
**Usage:** "The marketing team wants a WYSIWYG editor, not Markdown."
**Related:** Markdown, rich text, HTML sanitization, content management system
**Plain:** You edit text and see the bold, headings and lists exactly as they will appear.
**Simple:** Icing a name onto a cake: what you're drawing is what the guests will see.

### pixel perfect
**Meaning:** Implemented so that the result matches the design file precisely in spacing, sizes and colors. Across different screens and fonts exact matching is limited, so teams agree on a tolerance.
**Usage:** "It doesn't need to be pixel perfect, just consistent with the design system."
**Related:** mockup, design handoff, visual regression testing, responsive design
**Plain:** Built to look exactly like the design, down to the tiniest dot.
**Simple:** Tracing a drawing so closely that when you hold both to a window, the lines overlap.

### user feedback (user report)
**Meaning:** What users say or report about a product, such as bugs, complaints and wishes, gathered through support, surveys, reviews or an in-app form. It is sorted and checked against usage data before acting.
**Usage:** "Three user reports say the export is broken, let's reproduce it."
**Related:** bug report, triage, beta testing, analytics
**Plain:** What people who use the product tell the makers about it.
**Simple:** A comment card at a café saying the soup is cold.

### clipboard (copy and paste)
**Meaning:** A temporary storage area provided by the system for content that is copied or cut so it can be pasted elsewhere. Other programs may be able to read it, so sensitive data there needs care.
**Usage:** "Add a button that copies the token to the clipboard."
**Related:** cut and paste, drag and drop, Clipboard API, keyboard shortcut
**Plain:** An invisible holding spot where the computer keeps what you copied until you paste it.
**Simple:** Carrying one sticky note from desk to desk. Write a new one and the old is thrown away.

### undo and redo
**Meaning:** Undo reverses recent actions and redo applies them again. It is typically built with a history of commands or states and lets people experiment without fear.
**Usage:** "Offer undo instead of asking 'are you sure' every time."
**Related:** command pattern, history, version control, toast
**Plain:** Buttons to take back your last step, or to bring it back again.
**Simple:** Walking backwards through your own footprints, then forwards again if you change your mind.

### animation (transition)
**Meaning:** Movement or gradual change in the interface. A transition animates from one state to another to show what happened. Keep it short and respect the reduced motion setting.
**Usage:** "Add a short transition so people see where the panel came from."
**Related:** reduced motion, easing, frame rate, user experience (UX)
**Plain:** Things on screen move or fade smoothly so you can follow what changed.
**Simple:** A drawer that slides open shows where it came from. One that just appears leaves you guessing.
