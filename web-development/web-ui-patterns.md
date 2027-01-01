# Web UI patterns

Terms for common page elements, layouts and the design work behind them.

### hero section (hero banner)
**Meaning:** The large area at the top of a landing page with a headline, short text, a visual and usually one main button. Its image or heading is often the LCP element, so it needs fast loading.
**Usage:** "The hero section has three buttons, pick one and move the rest down."
**Related:** above the fold, call to action, LCP, landing page and waitlist
**Plain:** The big opening area at the top of a web page that says what it is about.
**Simple:** The shop window that decides whether you walk in.

### call to action (CTA)
**Meaning:** The element that asks a visitor to take the next step, such as "Start free trial". Clear wording and one dominant action per view usually work better than several equal buttons.
**Usage:** "The CTA says Submit, change it to what actually happens: Create account."
**Related:** hero section, conversion rate, visual hierarchy, landing page and waitlist
**Plain:** The button or line that tells you what to do next.
**Simple:** "Tickets here", written above the one window that is open.

### wireframe (low-fidelity layout)
**Meaning:** A simple sketch of a screen that shows structure, content and flow without colors or finished styling. It keeps early discussion on what belongs where, while changes are still cheap.
**Usage:** "Agree on the wireframe first, we'll argue about colors later."
**Related:** mockup, design handoff, information scent, usability testing
**Plain:** A plain drawing of a screen showing where everything goes.
**Simple:** A floor plan before anyone picks the wallpaper.

### mockup (high-fidelity design)
**Meaning:** A static, detailed picture of how a screen will look, with real colors, type and images. Unlike a prototype it does not respond to clicks, so it can hide problems with loading, errors and long text.
**Usage:** "The mockup shows three short names, what happens with a forty-character one?"
**Related:** wireframe, design handoff, clickable prototype, design system
**Plain:** A realistic picture of a screen that does not work yet.
**Simple:** A wax cake in a bakery window: it looks right but you can't eat it.

### clickable prototype (interactive prototype)
**Meaning:** A simulated version of a product, often made by linking design screens, that people can click through before real code exists. It is meant to test ideas and flows, not to be shipped.
**Usage:** "Test the checkout as a clickable prototype with five people before we build it."
**Related:** mockup, usability testing, proof of concept, MVP
**Plain:** A pretend version of an app that you can click through to try the idea.
**Simple:** A cardboard kitchen you can walk around in before ordering the cupboards.

### design handoff (developer handoff)
**Meaning:** The step where finished designs pass to developers with specs, assets, tokens and notes on states and behavior. Gaps show up in what the pictures leave out, such as errors, loading and small screens.
**Usage:** "The design handoff has no empty state, please add one before we estimate."
**Related:** mockup, design tokens, design system, Figma
**Plain:** Passing finished designs to the people who will build them, with everything they need to know.
**Simple:** Giving a tailor the drawing plus the measurements, not just the drawing.

### Figma
**Meaning:** A browser-based, collaborative interface design tool with components, variables, prototyping and a developer mode for measurements and code hints. It is widely used as the shared source for screens and design systems.
**Usage:** "The spacing in Figma uses tokens, so read the variable instead of measuring pixels."
**Related:** design system, design tokens, design handoff, clickable prototype
**Plain:** An online tool in which teams draw and discuss screens together.
**Simple:** A shared whiteboard with rulers, where everyone's pen moves at once.

### breadcrumb navigation (breadcrumbs)
**Meaning:** A row of links showing where a page sits in the site hierarchy, such as Home, Shoes, Running. It helps people move up a level and can be marked up as structured data for search results.
**Usage:** "Add breadcrumb navigation, visitors from search land deep and can't find the category."
**Related:** wayfinding, structured data, landmark
**Plain:** A small trail of links showing where you are on a website.
**Simple:** The signs in a car park: level 2, zone B, row 7.

### carousel (image slider)
**Meaning:** A component that shows a set of slides one at a time in the same space. Later slides are seen by few visitors, and automatic movement needs a pause control for accessibility.
**Usage:** "Replace the homepage carousel with the one offer people actually click."
**Related:** CSS scroll snap, hero section, reduced motion, lazy loading
**Plain:** A box on a page that rotates through several pictures or messages.
**Simple:** A rotating postcard stand: most people only look at the front.

### accordion (expandable sections)
**Meaning:** A stack of headings that each expand or collapse a section of content. It saves space for FAQs, but hides information people may need to compare; HTML details elements with a shared name give exclusive opening natively.
**Usage:** "Build the FAQ accordion with details and summary, no script needed."
**Related:** details and summary, disclosure, progressive disclosure, accessible name
**Plain:** A list of headings where clicking one unfolds the text below it.
**Simple:** Folders in a drawer: you open the one you need and the rest stay shut.

### empty state (blank slate)
**Meaning:** The screen shown when there is no data yet, no search result or nothing left to do. A good one explains why it is empty and offers the first useful action.
**Usage:** "New users only see a blank table, the empty state needs an Import button."
**Related:** skeleton screen, onboarding, call to action, time to value
**Plain:** What an app shows when there is nothing to list yet.
**Simple:** A new photo album whose first page says "stick your first picture here".

### sticky header (fixed header)
**Meaning:** A page header that stays visible while the content scrolls, usually built with position: sticky. It eats space on small screens and can cover focused elements or jump targets unless scroll-padding is set.
**Usage:** "The anchor links end up under the sticky header, set scroll-padding-top."
**Related:** CSS positioning, skip link, URL fragment, focus indicator
**Plain:** The top bar of a page that stays put while you scroll.
**Simple:** The column titles you hold in view while pulling a long list past them.

### lorem ipsum (placeholder text)
**Meaning:** Meaningless Latin-looking text used to fill a layout before the real content exists. Designs that look fine with it can break with real headlines, translations or empty fields.
**Usage:** "Replace the lorem ipsum with real product names before we judge the layout."
**Related:** mockup, wireframe, pseudolocalisation, empty state
**Plain:** Nonsense text that fills a design until the real words arrive.
**Simple:** Mannequins standing in for people while the shop window is arranged.

### micro-interaction (micro animation)
**Meaning:** A small, focused response to a user action, such as a button that turns into a check mark. It confirms what happened, but should be brief and respect reduced-motion settings.
**Usage:** "One micro-interaction on the save button is enough, stop animating the icons."
**Related:** instant feedback, affordance, reduced motion, CSS transition
**Plain:** A tiny movement or change that shows the app noticed what you did.
**Simple:** The soft click of a light switch that tells you it worked.

### UI (user interface)
**Meaning:** Everything on a web page that people see and operate: layout, text, buttons, forms, menus and their states. Web developers build it with HTML, CSS and JavaScript, often as reusable components.
**Usage:** "The logic works, now the UI needs an empty state and an error message."
**Related:** UX, component, design system, accessibility
**Plain:** UI (user interface) is the part of a website you look at, click and type into.
**Simple:** The buttons, screen and slots of a ticket machine are its interface, not the wiring inside.

### UX (user experience)
**Meaning:** How easy, clear and pleasant it is for someone to get what they came for on a site, including speed, wording, error handling and accessibility. It is shaped by research and testing, not only by visual design.
**Usage:** "It looks nice, but making people register before seeing prices is bad UX."
**Related:** UI, usability test, user flow, accessibility
**Plain:** UX (user experience) is how it feels to use a website: whether it is easy or frustrating.
**Simple:** One door opens the way you expect, another has a handle that begs you to pull but only opens if pushed.

### landing page
**Meaning:** A page built for visitors arriving from an ad, email or link, focused on one goal such as a signup or purchase. It usually has a clear headline, one main action and few distracting links. The term also loosely means a product's home page.
**Usage:** "The campaign shouldn't point to the home page, build a landing page with one signup button."
**Related:** call to action, conversion rate, hero section, A/B test
**Plain:** It is the page you land on after clicking an advertisement or link, made to get you to do one thing.
**Simple:** A fair stand showing one product and one sign-up sheet, not the whole company.

### navbar (navigation bar)
**Meaning:** The strip with a site's main links, logo and often search or account controls, usually at the top. It should mark the current page, work by keyboard and collapse sensibly on small screens.
**Usage:** "Keep the navbar sticky, but shrink it on scroll so it doesn't eat half the phone screen."
**Related:** hamburger menu, sticky header, footer, breadcrumbs
**Plain:** It is the row of links at the top of a website for getting to its main sections.
**Simple:** The hanging signs in a supermarket that point you to bread, dairy or drinks.

### hamburger menu
**Meaning:** An icon of three stacked lines that opens a site's navigation, mostly on small screens. It saves space but hides links. Make it a real button with an accessible name and an expanded state.
**Usage:** "The hamburger menu doesn't close after you tap a link."
**Related:** navbar, drawer, aria-expanded, mobile-first
**Plain:** The little three-line symbol you tap to see a website's menu.
**Simple:** A folded pocket map: closed it takes no room, and you open it when you need directions.

### sidebar (side navigation)
**Meaning:** A column beside the main content holding navigation, filters or extra information, common in documentation sites and web apps. On narrow screens it usually moves below the content or into a drawer.
**Usage:** "Put the docs chapters in a sidebar and highlight the one you're reading."
**Related:** navbar, drawer, sticky sidebar, responsive design
**Plain:** It is a narrow strip at the side of a page with links or extras.
**Simple:** The tabs down the edge of an address book that let you jump to a letter.

### mega menu
**Meaning:** A large navigation panel that opens from a top menu item and shows many links grouped in columns, often with images. Large shops use it. It must work by keyboard and touch, not only on hover.
**Usage:** "The mega menu flickers closed when the mouse crosses the gap, add a small delay."
**Related:** navbar, dropdown menu, information architecture, hover intent
**Plain:** It is a very big menu that unfolds to show lots of sections at once.
**Simple:** A department store directory: every department listed by floor, all visible at a glance.

### footer
**Meaning:** The area at the bottom of a page, usually the same across a site, holding legal links, contact details, sitemap links and copyright. It is where visitors look for things that don't belong in the main navigation.
**Usage:** "Legal wants the privacy policy linked in the footer of every page."
**Related:** navbar, privacy policy, semantic HTML, sitemap
**Plain:** It is the bottom strip of a website with contact information and small-print links.
**Simple:** The back cover of a magazine, where the publisher's address and small print sit.

### dropdown menu
**Meaning:** A list of actions or links that opens below a button and closes after a choice or a click outside. Custom ones need keyboard support, focus handling and positioning so they don't get cut off at screen edges.
**Usage:** "The dropdown is clipped inside the table, render it in a portal."
**Related:** popover, select box, focus management, z-index
**Plain:** Click a button and a short list of choices appears underneath.
**Simple:** Pulling down a blind with options printed on it, then rolling it up once you've picked.

### modal (modal window, popup)
**Meaning:** A box over the page that blocks everything behind it until the user responds or closes it. Use it sparingly. Keep focus inside, close on Escape and return focus afterwards, which the native dialog element with showModal() largely handles.
**Usage:** "Don't open a newsletter modal on first visit, people close the whole tab."
**Related:** dialog element, focus trap, backdrop, popover
**Plain:** A window that pops up on top of the page and wants an answer before you can continue.
**Simple:** A cashier who won't scan anything else until you've answered their question.

### drawer (off-canvas panel)
**Meaning:** A panel that slides in from a screen edge over or beside the page, used for mobile navigation, a shopping cart or details. It is hidden off screen until opened, and needs a clear way to close it.
**Usage:** "Open the cart in a drawer so shoppers don't leave the product page."
**Related:** hamburger menu, modal, sidebar, focus trap
**Plain:** A side panel that slides into view when needed and slides away again.
**Simple:** A desk drawer: pull it out to use what's inside, push it back to clear the space.

### bottom sheet on the web
**Meaning:** A panel that rises from the bottom of a phone screen with options or details, within thumb reach. It is borrowed from mobile apps. On the web you must handle scrolling inside it, the on-screen keyboard and safe areas.
**Usage:** "On phones, show the filters in a bottom sheet instead of a dropdown."
**Related:** drawer, modal, safe area, overscroll-behavior
**Plain:** A card that slides up from the bottom of your phone with extra choices.
**Simple:** A waiter sliding the dessert card across to your side of the table, right by your hand.

### tooltip
**Meaning:** A short text hint that appears when an element is hovered or focused, for example naming an icon button. Touch screens have no real hover, so never put essential information or interactive content only in a tooltip.
**Usage:** "Add a tooltip to the icon, and an aria-label so screen readers get the name too."
**Related:** popover, hover state, focus, accessible name
**Plain:** A small label that appears when you point at something, explaining what it does.
**Simple:** A tiny museum label you only read when you lean in close to an exhibit.

### popover (floating panel)
**Meaning:** A small panel anchored to an element, which can hold interactive content such as a color picker or options, and closes on outside click or Escape. The HTML popover attribute provides much of this behavior natively.
**Usage:** "Use the popover attribute for the share menu and drop the custom click-outside code."
**Related:** tooltip, dropdown menu, modal, top layer
**Plain:** A little box that opens next to what you clicked, with its own buttons or fields.
**Simple:** A fold-out flap beside a form field that you open, fill in and fold away again.

### toast (snackbar)
**Meaning:** A brief message at the edge of the screen confirming something, such as "Saved", that disappears by itself. Announce it to screen readers with a live region, and don't use it for errors the user must act on.
**Usage:** "Show a toast after saving, but keep validation errors next to the fields."
**Related:** notification, aria-live, banner, undo
**Plain:** A small message that pops up for a moment and then goes away on its own.
**Simple:** The short beep and "payment accepted" on a card reader: you notice it and carry on.

### banner (notification bar)
**Meaning:** A strip across the top or bottom of a page for information that matters to many visitors, such as maintenance, a sale or a consent request. It stays until dismissed or no longer relevant and shouldn't push content around after loading.
**Usage:** "Put the maintenance banner above the navbar and reserve its space to avoid layout shift."
**Related:** toast, cookie consent, layout shift, announcement
**Plain:** A wide bar on a website announcing something important.
**Simple:** The sign taped across a shop entrance: "Closing early on Friday".

### badge (notification badge)
**Meaning:** A small label or dot attached to an icon, button or item showing a count or status, such as unread messages or "New". Give the count an accessible text, and cap large numbers, for example 99+.
**Usage:** "The badge still says three after you've read everything, refresh the count."
**Related:** notification center, filter chip, status indicator, ARIA label
**Plain:** The little number or dot on an icon that tells you something is waiting.
**Simple:** The raised flag on a mailbox that says there's mail to collect.

### filter chip (tag, pill)
**Meaning:** A small rounded element representing a choice, filter or category, which users can often toggle or remove. In filter bars, chips show what is currently applied. Use real buttons and show the selected state by more than color.
**Usage:** "Show the active filters as chips with an x so people can remove them one by one."
**Related:** faceted search, badge, toggle button, tag
**Plain:** A small oval button showing a choice, such as "size M", that you can switch on or off.
**Simple:** Fridge magnets saying "vegetarian" or "quick" that you stick on and peel off to narrow down dinner ideas.

### avatar
**Meaning:** A small picture, initials or generated pattern representing a user in comments, menus and lists. Web apps need a fallback when no image exists, resized files for uploads and suitable alt text, or empty alt text if the name is shown beside it.
**Usage:** "If the avatar image fails to load, fall back to the user's initials."
**Related:** profile page, file upload, fallback, alt text
**Plain:** The little round picture that stands for you on a website.
**Simple:** A name tag with a photo that shows others who wrote which note.

### card layout
**Meaning:** A design that presents each item, such as a product or article, in its own box with image, title and short text, usually in a responsive grid. Decide whether the whole card or only its link is clickable.
**Usage:** "Switch the blog list to cards with CSS grid, three per row on desktop."
**Related:** CSS grid, responsive design, masonry layout, component
**Plain:** Content is shown as separate boxes, each summarizing one thing.
**Simple:** Recipe cards spread on a table: each has a photo and a name, and you pick one to read.

### tabs
**Meaning:** A row of labels that switches between content panels in the same space. For accessibility use the tab roles and arrow key behavior, and consider putting the selected tab in the URL so it can be linked.
**Usage:** "Reloading jumps back to the first tab, store the active one in the query string."
**Related:** accordion, ARIA role, query parameter, navigation
**Plain:** Headings side by side that you click to swap what is shown below.
**Simple:** Folder dividers: flip to "invoices" or "letters" without leaving the same binder.

### stepper (multi-step form, wizard)
**Meaning:** A long task split into numbered steps with a progress indicator, such as checkout or account setup. Validate each step, keep entered data when going back and don't lose it on reload if the form is long.
**Usage:** "Pressing back in step three wipes the address, keep the wizard state."
**Related:** form validation, progress bar, checkout, state management
**Plain:** A big form cut into small pages that you finish one after another.
**Simple:** Assembly instructions with numbered steps instead of one enormous diagram.

### progress bar
**Meaning:** A bar that fills to show how much of a task is done, such as a file upload. Use it when progress can be measured, with the progress element or matching ARIA attributes so screen readers can read it.
**Usage:** "Hook the upload progress event into the progress bar so large files don't look stuck."
**Related:** spinner, progress element, file uploader, stepper
**Plain:** A strip that fills up to show how far along something is.
**Simple:** Watching the water rise in a measuring jug tells you how much longer to pour.

### spinner (loading indicator)
**Meaning:** A turning symbol showing that something is happening when the duration is unknown. Give it a text for screen readers, avoid flashing it for very short waits and always handle timeouts and errors so it can't spin forever.
**Usage:** "If the request fails the spinner never stops, add an error state."
**Related:** progress bar, skeleton screen, loading state, error state
**Plain:** The spinning circle that tells you to wait a moment.
**Simple:** Someone behind a counter raising a finger for "one moment": you know they're busy, not for how long.

### skeleton screen (content placeholder)
**Meaning:** Gray shapes in the layout of the coming content, shown while data loads. They make the wait feel shorter and reserve space, so they should match the final sizes to keep the page from jumping.
**Usage:** "Replace the spinner with skeleton cards the same height as the real ones."
**Related:** spinner, layout shift, perceived performance, Suspense
**Plain:** Before the real content arrives, the page shows its empty outline.
**Simple:** Tape outlines on a floor show where furniture will stand before it is delivered.

### pagination controls
**Meaning:** Previous, next and page number links for moving through a long list split into pages. Use real links with the page in the URL, so results can be shared and crawled and the back button works.
**Usage:** "The pagination buttons don't change the URL, so a refresh throws you back to page one."
**Related:** pagination, load more button, infinite scroll, query parameter
**Plain:** The numbers under a list that let you flip to the next batch of results.
**Simple:** Page numbers in a printed catalog: you can tell a friend "look on page seven".

### load more button
**Meaning:** A button below a list that appends the next batch of items when pressed, instead of loading them automatically on scroll. Users keep control and can still reach the footer. Preserve their position when they come back.
**Usage:** "Use a load more button, infinite scroll makes the footer impossible to reach."
**Related:** infinite scroll, pagination controls, lazy loading, cursor pagination
**Plain:** Press it and more results appear underneath the ones you already see.
**Simple:** Asking for a second helping when you want it, instead of food piling onto your plate.

### search bar
**Meaning:** A text field for finding content on a site, often with suggestions. Use a search input inside a form so Enter works, label it, keep the query in the URL and handle empty results helpfully.
**Usage:** "The search bar only finds exact titles, add typo tolerance."
**Related:** autocomplete, full-text search, faceted search, empty state
**Plain:** The box where you type what you're looking for on a website.
**Simple:** Asking a shop assistant "where are the batteries?" instead of walking every aisle.

### autocomplete (typeahead)
**Meaning:** Suggestions shown while the user types in a field. On the web you debounce requests, ignore outdated responses, support arrow keys and Enter and follow the combobox accessibility pattern. The HTML autocomplete attribute is separate: it controls browser form filling.
**Usage:** "An old request sometimes overwrites newer suggestions, abort it when the user keeps typing."
**Related:** debouncing, combobox, AbortController, search bar
**Plain:** As you type, the website guesses the rest and offers choices.
**Simple:** You say "choco..." and a friend offers "chocolate" or "chocolate cake" before you finish.

### faceted search (filter sidebar)
**Meaning:** Search where results can be narrowed by several properties at once, such as brand, price and size, often with a count beside each option. Keep the chosen filters in the URL and avoid options that lead to nothing.
**Usage:** "Selected filters should survive the back button, put them in query parameters."
**Related:** filter chip, query parameter, search bar, pagination
**Plain:** Tick boxes beside the results let you cut the list down by color, price and so on.
**Simple:** Shopping for shoes: first only your size, then only black, then only within your budget.

### data table (data grid)
**Meaning:** A table of records with features such as sorting, filtering, selection and paging, sometimes inline editing. For large sets do the work on the server or render only visible rows, and use proper table semantics.
**Usage:** "The data grid freezes with ten thousand rows, virtualize it or page on the server."
**Related:** virtualization, pagination, sorting, responsive table
**Plain:** A table on a website that you can sort and search, like a spreadsheet.
**Simple:** A member list where clicking "joined" puts the newest members at the top.

### date picker
**Meaning:** A control for choosing a date from a calendar. The native date input works well in many cases, while custom ones help with ranges or blocked days. Allow typing, and watch out for time zones and local date formats.
**Usage:** "Bookings are saved one day early, the date picker value is being converted to UTC."
**Related:** date input, time zone, localization, form validation
**Plain:** A little calendar that pops up so you can click the day you want.
**Simple:** Pointing at a day on a wall calendar instead of writing it out and risking a mix-up.

### file uploader (dropzone)
**Meaning:** A control for sending files to a site, often an area that accepts drag and drop plus a normal file button. Show progress and errors, and check type and size on the server, since browser checks can be bypassed.
**Usage:** "The dropzone only works with a mouse, keep the file input for keyboard and phone users."
**Related:** file input, drag and drop, multipart form data, presigned URL
**Plain:** A spot on a page where you drop or pick files to send them to the website.
**Simple:** A parcel drop box: you put the package in, and someone still checks it before it enters the warehouse.

### toggle switch
**Meaning:** An on or off control styled like a physical switch, whose change takes effect immediately. If the choice is only applied on submit, a checkbox fits better. Build it on a button or checkbox with a clear label and state.
**Usage:** "The toggle needs a Save button, so it should really be a checkbox."
**Related:** checkbox, settings page, ARIA switch role, optimistic UI
**Plain:** A small slider that switches a setting on or off right away.
**Simple:** A light switch: flip it and the lamp changes at once, with nothing to confirm.

### radio button and checkbox
**Meaning:** Radio buttons let a user pick exactly one option from a group, checkboxes allow any number, including none. Group radios with the same name, label every option and use a fieldset with a legend for the question.
**Usage:** "Shipping method must be radio buttons, right now people can tick two."
**Related:** fieldset, label, select box, toggle switch
**Plain:** Round buttons are for choosing one thing only, square boxes for ticking as many as you like.
**Simple:** On a pizza order you choose one size but any number of toppings.

### select box (native select)
**Meaning:** The browser's built-in dropdown, the select element, for choosing from a list. It is accessible and uses the platform's picker on phones, but styling is limited in many browsers. Prefer it over a custom one unless you need more.
**Usage:** "Use a native select for the country list, the custom one breaks on phones."
**Related:** dropdown menu, combobox, form element, radio button
**Plain:** A ready-made list in a form that opens so you can pick one entry.
**Simple:** A standard push-button phone: not stylish, but everyone already knows how it works.

### slider (range input)
**Meaning:** A control for picking a value by dragging a handle along a track, built with input type="range". It suits rough values such as volume, not precise ones, so show the number and offer typed input when exactness matters.
**Usage:** "Nobody can hit exactly 500 with the price slider, add number fields beside it."
**Related:** range input, number input, faceted search, ARIA slider role
**Plain:** A handle you drag left or right to set how much of something you want.
**Simple:** The volume knob on a radio: you turn until it sounds right, not to an exact figure.

### password visibility toggle
**Meaning:** A button, often an eye icon, that switches a password field between hidden and readable text. It helps people type long passwords correctly. Make it a labeled button that doesn't submit the form.
**Usage:** "Clicking the eye submits the login, set the button type to button."
**Related:** password field, login form, accessible name, password manager
**Plain:** The eye symbol that lets you see the password you are typing.
**Simple:** Lifting your hand off the paper to check what you wrote, when nobody is looking.

### inline validation
**Meaning:** Showing form errors next to the field while the user fills it in, usually after leaving the field so nobody is scolded mid-typing. It only helps the user, the server must validate again.
**Usage:** "Don't flash invalid email on the first keystroke, validate on blur."
**Related:** form validation, server-side validation, blur event, aria-describedby
**Plain:** The form tells you right away, beside the box, that something is wrong.
**Simple:** A teacher pointing at a mistake as you finish the line, instead of handing back the whole page later.

### confirmation dialog
**Meaning:** A dialog asking the user to confirm before something significant, such as deleting or paying. State exactly what will happen and label buttons with the action. Asking too often trains people to click through.
**Usage:** "The confirm dialog should say Delete project, not just OK."
**Related:** destructive action, modal, undo, dialog element
**Plain:** A small window asking "are you sure?" before doing something important.
**Simple:** A shop assistant asking "you want to return all three?" before tearing up the receipt.

### undo (undo toast)
**Meaning:** Letting users reverse an action just after doing it, often through a message with an Undo button, instead of asking beforehand. The app delays the real deletion or keeps the data recoverable for a while.
**Usage:** "Skip the confirm popup for archiving and offer undo in a toast."
**Related:** toast, soft delete, confirmation dialog, optimistic UI
**Plain:** A short chance to take back what you just did.
**Simple:** Paper goes into the wastebasket, not the shredder, so you can still fish it out.

### destructive action
**Meaning:** An operation that deletes or overwrites something and is hard to reverse, such as removing an account. Style and place it so it isn't hit by accident, require confirmation or offer undo and check permissions on the server.
**Usage:** "Don't put the destructive action right next to Save in the same color."
**Related:** confirmation dialog, undo, soft delete, authorization
**Plain:** A button that removes or wipes something you may not get back.
**Simple:** The shredder in an office is kept apart from the inbox, because there is no way back.

### disabled state
**Meaning:** A control that is visible but can't be used yet, usually grayed out via the disabled attribute. It is skipped by keyboard focus and doesn't say why, so explain the reason or keep it enabled and show an error.
**Usage:** "People don't know why Submit is disabled, tell them which field is missing."
**Related:** disabled attribute, aria-disabled, inline validation, loading state
**Plain:** A faded button that doesn't react because something has to happen first.
**Simple:** An elevator button that won't light until you swipe your card.

### hover, focus and active states
**Meaning:** The different looks of a control: hover when a pointer is over it, focus when it is selected for keyboard input and active while being pressed. Style them with CSS pseudo-classes and never remove focus outlines without a visible replacement.
**Usage:** "Someone set outline none, keyboard users can't see where focus is."
**Related:** :focus-visible, pseudo-class, keyboard navigation, disabled state
**Plain:** Buttons change their look when you point at them, move to them with the keyboard or press them.
**Simple:** A doorbell that glows when your finger is near and sinks in when pushed.

### affordance
**Meaning:** A visual or behavioral cue that suggests how something can be used, such as a button that looks pressable or underlined link text. Flat designs that remove these cues leave users guessing what is clickable.
**Usage:** "That heading looks like a link and the link looks like text, fix the affordances."
**Related:** usability, visual hierarchy, hover state, dark pattern
**Plain:** The look of something that hints what you can do with it.
**Simple:** A door with a flat plate says push, one with a handle says pull.

### visual hierarchy
**Meaning:** Arranging size, weight, color, spacing and position so the eye meets the most important thing first. On a web page it guides visitors from headline to main action and makes content scannable.
**Usage:** "Everything is bold, so nothing stands out. We need a clearer hierarchy."
**Related:** typography scale, whitespace, call to action, contrast
**Plain:** Important things look bigger or stronger, so you notice them first.
**Simple:** A concert poster: the band's name is huge, the date smaller, the ticket terms tiny.

### whitespace (negative space)
**Meaning:** The empty room between and around elements on a page, whatever its color. It groups related things, separates unrelated ones and makes text easier to read. It is set with margin, padding, gap and line height.
**Usage:** "The form feels cramped, add more whitespace between the groups."
**Related:** visual hierarchy, margin, padding, line height
**Plain:** The blank space on a page that gives things room to breathe.
**Simple:** Pictures on a gallery wall hang apart, so you can look at one without the next crowding it.

### grid system (12-column grid)
**Meaning:** A layout structure that divides the page width into columns with gaps, so elements line up and adapt across screen sizes. Twelve is popular because it splits into halves, thirds and quarters. CSS Grid or frameworks implement it.
**Usage:** "Make the article span eight of twelve columns and the sidebar four."
**Related:** CSS Grid, breakpoint, responsive design, gutter
**Plain:** Invisible columns that help place things neatly on a page.
**Simple:** A chocolate bar scored into twelve pieces breaks neatly into halves, thirds or quarters.

### masonry layout
**Meaning:** A layout of columns where items of different heights are packed without leaving row gaps, like stonework. It suits image galleries. Native CSS support is not uniform, so check reading and keyboard order when using workarounds.
**Usage:** "CSS columns give us the masonry look, but the order runs down each column."
**Related:** card layout, CSS Grid, CSS columns, image gallery
**Plain:** Boxes of different heights are stacked tightly, like stones of uneven size in a wall.
**Simple:** A pinboard where each new photo goes into whichever column is currently shortest.

### bento grid
**Meaning:** A layout of tiles in different sizes fitted into one rectangular block, each presenting one feature or figure. It is named after Japanese lunch boxes and is common on product pages. Plan how the tiles stack on phones.
**Usage:** "Show the features as a bento grid, with the main one taking a double tile."
**Related:** CSS Grid, card layout, visual hierarchy, responsive design
**Plain:** A neat arrangement of boxes, some big and some small, each showing one thing.
**Simple:** A lunch box with compartments: rice gets the big one, pickles the small corner.

### split screen layout
**Meaning:** A page divided into two side by side halves, such as image and form on a signup page, or two choices given equal weight. On narrow screens the halves usually stack, so decide which comes first.
**Usage:** "Use a split screen for login, but put the form first on mobile."
**Related:** flexbox, responsive design, landing page, visual hierarchy
**Plain:** The page is cut into two halves that sit next to each other.
**Simple:** An open book with a picture on the left page and the text on the right.

### holy grail layout
**Meaning:** The classic page layout with a header, a footer and three columns: navigation, main content and an extra sidebar. It was once hard to build with floats and is now straightforward with CSS Grid or flexbox.
**Usage:** "The holy grail layout is a few lines with grid-template-areas."
**Related:** CSS Grid, flexbox, sidebar, footer
**Plain:** A common page design with a top bar, a bottom bar and three columns in between. It got its nickname because it used to be so hard to make.
**Simple:** A newspaper page with a masthead, a bottom line, a wide story and two narrow side columns.

### sticky sidebar
**Meaning:** A side column, such as a table of contents or order summary, that stays in view while the main content scrolls, usually with position: sticky. It needs a top offset and can fail if an ancestor's overflow settings get in the way.
**Usage:** "The sidebar won't stick because a parent has overflow hidden."
**Related:** position sticky, sidebar, table of contents, scroll container
**Plain:** A side panel that follows along as you scroll down.
**Simple:** A fold-out chapter list that stays visible beside whichever page of the book you're on.

### scroll to top button
**Meaning:** A button that appears after scrolling down a long page and jumps back to the beginning. Make it keyboard accessible, don't let it cover content or other buttons and respect reduced motion if the scroll is animated.
**Usage:** "The scroll to top button sits right on top of the chat widget."
**Related:** scroll behavior, floating action button, long page, prefers-reduced-motion
**Plain:** A little arrow that takes you back to the start of a long page.
**Simple:** An express elevator back to the ground floor, so you don't walk down all the stairs.

### parallax scrolling
**Meaning:** A scrolling effect where background layers move more slowly than the content, giving a sense of depth. Animate transforms to keep it smooth, and disable it for users who prefer reduced motion.
**Usage:** "The parallax stutters on phones, drive it with transform instead of background-position."
**Related:** scroll-driven animation, transform, prefers-reduced-motion, jank
**Plain:** As you scroll, the background slides slower than the front, which makes the page look deep.
**Simple:** From a train window, nearby fences rush past while distant hills barely move.

### scrollytelling
**Meaning:** A storytelling format where scrolling drives the narrative: text advances while graphics, maps or animations change in step. It uses tools such as IntersectionObserver or scroll-driven animations, and should still read well without the effects.
**Usage:** "For the election feature, pin the map and update it as each paragraph scrolls in."
**Related:** IntersectionObserver, scroll-driven animation, position sticky, data visualization
**Plain:** A web story that unfolds as you scroll, with pictures changing along the way.
**Simple:** A picture book where moving down the text makes the drawing beside it change.

### scroll hijacking
**Meaning:** A site overriding normal scrolling, for example forcing one section per swipe or changing speed and direction. It breaks user expectations and can hinder keyboard and assistive technology users, so it is usually best avoided.
**Usage:** "Remove the scroll hijacking, people can't get to the pricing section."
**Related:** scroll snap, wheel event, usability, accessibility
**Plain:** The website takes control of your scrolling, so the page doesn't move the way you expect.
**Simple:** A shopping cart that steers itself past aisles you wanted to visit.

### dark mode (theme switcher)
**Meaning:** A dark color version of a site, following the prefers-color-scheme setting, a user's choice or both. It is typically built with CSS variables, and images, shadows and contrast need checking in each theme.
**Usage:** "The logo is black on black in dark mode."
**Related:** prefers-color-scheme, CSS custom properties, contrast ratio, localStorage
**Plain:** A version of a website with a dark background and light text, which many find easier at night.
**Simple:** Like a car display that switches to dim colors at night: same information, less glare.

### flash of wrong theme
**Meaning:** A page briefly appearing in the light theme before switching to the saved dark one, because the preference is read only after rendering starts. Apply it before first paint with a small inline script in the head or a cookie the server reads.
**Usage:** "Server rendering doesn't know localStorage, so we get a white flash before dark kicks in."
**Related:** dark mode, server-side rendering, cookie, render-blocking script
**Plain:** The page blinks bright for a moment before turning dark.
**Simple:** Walking into a room where the lamp flares on at full power before someone dims it.

### glassmorphism and neumorphism
**Meaning:** Two visual styles. Glassmorphism uses translucent, blurred panels like frosted glass, built with backdrop-filter. Neumorphism uses soft shadows so elements seem pressed out of the background. Both can hurt contrast and clarity.
**Usage:** "The glassmorphism card looks great until a bright image sits behind the text."
**Related:** backdrop-filter, box-shadow, contrast ratio, affordance
**Plain:** Two design fashions: one looks like frosted glass, the other like soft bumps in the surface.
**Simple:** Writing on a steamed-up window looks pretty, but reading it against a busy street is hard.

### typography scale (type scale)
**Meaning:** A small, fixed set of font sizes that relate to each other, often by a constant ratio, used for headings, body text and captions. It keeps a site consistent, and sizes are usually set in rem so user settings apply.
**Usage:** "Don't invent 17 pixels, pick a step from the type scale."
**Related:** rem unit, design tokens, visual hierarchy, line height
**Plain:** A short list of text sizes that a website sticks to.
**Simple:** Clothing sizes S, M, L and XL instead of a custom size for every shirt.

### color palette (brand colors)
**Meaning:** The limited set of colors a site uses, including brand colors, neutrals and colors for states such as error or success, often each in several shades. Store them as variables or tokens and check text contrast.
**Usage:** "Use the palette variables, there are already nine slightly different grays in the CSS."
**Related:** design tokens, CSS custom properties, contrast ratio, dark mode
**Plain:** The handful of colors chosen for a website, so everything matches.
**Simple:** A painter who sets out a few tubes before starting and mixes everything from them.

### icon set (SVG icons, Lucide, Font Awesome)
**Meaning:** A collection of symbols drawn in one consistent style, such as Lucide or Font Awesome, used across a site as inline SVG or components. Import only what you use, and give icon-only buttons an accessible name.
**Usage:** "Importing the whole icon set adds a lot of weight, import the three icons by name."
**Related:** SVG, tree shaking, icon font, accessible name
**Plain:** A matching family of small pictures such as a trash can, a magnifier and an arrow.
**Simple:** Road signs drawn in the same style, so you understand a new one at a glance.

### icon font
**Meaning:** Icons packed as characters in a web font and shown through CSS classes. It was popular for easy coloring and sizing, but inline SVG is now usually preferred because fonts can fail to load, render poorly and confuse screen readers.
**Usage:** "The icons show as empty squares, the icon font didn't load. Let's move to SVG."
**Related:** SVG, web font, icon set, ligature
**Plain:** Small symbols delivered as if they were letters in a typeface.
**Simple:** A typewriter with special keys: press a certain one and a little envelope appears instead of a letter.

### error page (custom 404 page)
**Meaning:** A page shown when content is missing or the server fails, in the site's design with a clear message and ways forward such as search or a home link. It must still return the correct status code, not 200.
**Usage:** "Our custom 404 page returns status 200, so search engines treat it as real content."
**Related:** status code, soft 404, 500 error, redirect
**Plain:** The page you see when something can't be found or breaks. A 404 means the page doesn't exist.
**Simple:** A friendly sign at a dead end that says so and points back to the main road.

### coming soon page (waitlist page)
**Meaning:** A simple page published before a product or site is ready, announcing it and collecting email addresses. It needs consent and a privacy notice for those addresses, and protection against spam signups.
**Usage:** "Put up a waitlist page on the new domain while we finish the app."
**Related:** landing page, call to action, double opt-in, going live
**Plain:** A page that says something is on the way and lets you sign up to hear when it opens.
**Simple:** The "opening soon" poster in a shop window with a list where you can leave your name.

### onboarding flow
**Meaning:** The first screens and steps that get a new user of a web app to something useful, such as creating a first project. Keep it short, allow skipping and measure where people drop off.
**Usage:** "Half the signups leave at the third onboarding step, do we really need the company size?"
**Related:** empty state, product tour, signup form, conversion funnel
**Plain:** The guided first steps after you join a website or app.
**Simple:** A good first day at work: you get a desk and do one small real task before reading every manual.

### product tour
**Meaning:** A guided sequence of highlighted hints pointing at parts of a web interface, usually on first use. It should be short, skippable and keyboard accessible, and it can't rescue a confusing design.
**Usage:** "Nobody finishes the eight-step product tour, show one hint when they reach each feature."
**Related:** onboarding flow, tooltip, popover, coach mark
**Plain:** Little pop-up pointers that walk you around a new screen.
**Simple:** A host showing a guest the kitchen and bathroom, ideally without narrating every cupboard.

### dashboard (admin dashboard)
**Meaning:** An overview screen in a web app that gathers key numbers, charts and recent activity, often the first page after login. Show what supports decisions, load widgets independently and enforce data permissions on the server.
**Usage:** "The dashboard waits for the slowest chart, load each card separately."
**Related:** data table, chart, admin panel, skeleton screen
**Plain:** One screen that shows the most important figures at a glance.
**Simple:** A car's instrument panel: speed, fuel and warning lights without opening anything.

### admin panel (back office)
**Meaning:** The internal part of a website where staff manage content, users, orders and settings. It needs strong authentication, permission checks on every action and ideally an audit log, not just a hard-to-guess URL.
**Usage:** "Support needs a refund button in the admin panel."
**Related:** CMS, role-based access control, CRUD, audit log
**Plain:** The behind-the-scenes area where the people running a website manage it.
**Simple:** The shop's back room, where prices are changed and orders checked, closed to customers.

### settings page (account settings)
**Meaning:** The place where users change their profile, password, notifications and privacy choices or delete their account. Group options clearly, make saving obvious and ask for the password again before sensitive changes.
**Usage:** "Changing the email on the settings page should require confirming the new address."
**Related:** user profile, toggle switch, authentication, destructive action
**Plain:** The page where you adjust your own account the way you like it.
**Simple:** The control panel of a washing machine: pick your program and temperature.

### notification center (bell icon)
**Meaning:** A panel in a web app, usually behind a bell icon with a badge, listing past messages and events with read status. It differs from push notifications, which reach users outside the page.
**Usage:** "Mark notifications as read when the bell panel opens and sync that across tabs."
**Related:** badge, push notification, toast, real-time updates
**Plain:** A list inside a website of things that happened and that you might want to know.
**Simple:** A tray on your desk where notes collect until you have time to read them.

### command palette (Ctrl+K menu)
**Meaning:** A searchable overlay, often opened with Ctrl+K or Cmd+K, where users jump to pages or run actions by typing. It speeds up frequent users but should complement visible navigation.
**Usage:** "Add a Switch project command to the Ctrl+K palette."
**Related:** keyboard shortcut, fuzzy search, modal, autocomplete
**Plain:** A search box for actions: press a key combination, type what you want to do and pick it.
**Simple:** Telling an assistant "open last month's invoices" instead of walking to the right cabinet.

### keyboard shortcut (hotkey)
**Meaning:** A key or key combination that triggers an action in a web app. Avoid overriding browser and screen reader keys, ignore shortcuts while someone types in a field and list them somewhere users can find.
**Usage:** "Typing s in the comment box triggers save, check whether an input has focus."
**Related:** keydown event, command palette, accessibility, focus management
**Plain:** Pressing certain keys to do something without using the mouse.
**Simple:** A speed dial button: one press instead of typing the whole number.

### context menu (right-click menu)
**Meaning:** A menu of actions for the item under the pointer. Web apps can replace the browser's menu using the contextmenu event, but that removes familiar options, so do it only where it helps and offer another way to reach the actions.
**Usage:** "Our custom right-click menu hides Open in new tab, add it back or don't override links."
**Related:** contextmenu event, dropdown menu, popover, keyboard navigation
**Plain:** The menu that appears when you right-click something, with actions for that thing.
**Simple:** Point at one plant in a garden center and the assistant offers just what can be done with that plant.

### star rating (reviews widget)
**Meaning:** A control showing an average score and letting users give their own, often with written reviews. Build the input with radio buttons for accessibility, show the number of ratings and guard against fake or repeated votes on the server.
**Usage:** "The star rating can't be used with the keyboard, rebuild it on radio inputs."
**Related:** radio button, structured data, rate limiting, social proof
**Plain:** The row of stars that shows what others thought and lets you give your own score.
**Simple:** A guest book where visitors circle one to five, and a sign shows the average.

### countdown timer
**Meaning:** A display of the time remaining until a sale ends, an event starts or a code expires. Calculate it from a target timestamp, not by counting ticks, and enforce deadlines on the server. Fake urgency is a dark pattern.
**Usage:** "The countdown drifts in background tabs, compute the remaining time from the end date."
**Related:** timestamp, setInterval, time zone, dark pattern
**Plain:** A clock on a page counting down to a certain moment.
**Simple:** The board at a station showing how many minutes until the train leaves.

### social share buttons
**Meaning:** Buttons or links that post the current page to social networks or messaging apps, as plain share URLs or through the Web Share API. Third-party widget scripts can slow the page and track visitors.
**Usage:** "Use plain share links, the official widgets load trackers before anyone clicks."
**Related:** Web Share API, Open Graph, third-party script, tracking
**Plain:** Buttons that let you send a page to friends or post it online.
**Simple:** Ready-addressed postcards of the page, one for each place you might send it.

### embed (video embed, widget)
**Meaning:** Content from another service shown inside your page, usually through an iframe or script, such as a video, map or post. It can add weight, cookies and security exposure, so lazy load it and restrict it.
**Usage:** "Lazy load the video embed and only set it up after consent."
**Related:** iframe, third-party script, facade, Content-Security-Policy
**Plain:** Something from another website, like a video, placed inside your own page.
**Simple:** A screen in your shop window playing a channel that someone else runs.

### chat widget (live chat)
**Meaning:** A floating button that opens a support conversation with staff or a bot, usually added as a third-party script. It can slow loading and cover content, and what visitors type is often personal data.
**Usage:** "Load the chat widget after the page is idle, it's our heaviest script."
**Related:** third-party script, WebSocket, facade, GDPR
**Plain:** The small chat bubble in the corner where you can ask for help.
**Simple:** A help desk in the corner of a store that you can walk up to while shopping.

### pricing table
**Meaning:** A side-by-side comparison of plans with price, billing period and included features. It should stay readable on phones, mark differences clearly and show the same prices the billing system charges.
**Usage:** "The pricing table still shows the old yearly price."
**Related:** responsive table, call to action, checkout, subscription
**Plain:** A chart showing what each plan costs and what you get for it.
**Simple:** A car wash board listing basic, plus and deluxe with ticks for what each includes.

### social proof (testimonials)
**Meaning:** Content showing that others trust a product, such as quotes, reviews, customer logos or usage numbers, often placed near the main action. It must be genuine and used with permission, since invented proof is deceptive and may be illegal.
**Usage:** "Add two testimonials under the pricing table, with permission from the customers."
**Related:** landing page, conversion rate, star rating, dark pattern
**Plain:** Showing that other people already use and like something, so you feel safer trying it.
**Simple:** Choosing the busy food stall over the empty one next to it.

### dark pattern (deceptive design)
**Meaning:** Interface design that tricks or pressures people into choices they didn't intend, such as hidden costs, preticked boxes or a cancel path that is hard to find. Several laws restrict it, and it damages trust.
**Usage:** "Hiding the Reject button in the cookie banner is a dark pattern, give it equal weight."
**Related:** cookie consent, GDPR, affordance, usability
**Plain:** A website design that nudges you into something you didn't really want.
**Simple:** A subscription with a big bright "join" button and a way out hidden behind five pages.

### pixel-perfect
**Meaning:** Building a page so it matches the design mockup down to small spacing and sizes. On the web it is only reasonable at reference widths, because fonts, screens and user settings differ, so teams aim for faithful and flexible.
**Usage:** "It's pixel-perfect at 1440 wide, but what should happen in between the breakpoints?"
**Related:** design mockup, design handoff, responsive design, visual regression test
**Plain:** Making the finished page look exactly like the drawing of it.
**Simple:** A tailor copying a sketch stitch for stitch, knowing the garment must still fit different people.

### user flow (user journey)
**Meaning:** The path of screens and decisions a person takes to reach a goal, such as from landing page to paid order. Mapping it shows unnecessary steps and dead ends. Journey often also covers feelings and touchpoints beyond the site.
**Usage:** "Draw the user flow for password reset, including what happens with an expired link."
**Related:** wireframe, conversion funnel, usability test, onboarding flow
**Plain:** The route someone takes through a website to get something done.
**Simple:** The path through a furniture store from entrance to checkout, with every turn where you could get lost.

### usability test
**Meaning:** Watching representative users try real tasks on a site, often while they think aloud, to find where they get stuck. Even a few participants reveal many problems. Observe and don't help.
**Usage:** "In the usability test, three people couldn't find the checkout button."
**Related:** user flow, prototype, UX, A/B test
**Plain:** People try to use the website while you watch and note where they struggle.
**Simple:** Handing someone your assembly instructions and silently watching where they put the wrong screw.

### A/B test (split test)
**Meaning:** Showing two versions of a page or element to randomly split visitors and comparing a chosen measure, such as signups. Decide the measure and sample size in advance, and avoid layout flicker from client-side swapping.
**Usage:** "Run an A/B test on the headline before we argue about it for another week."
**Related:** conversion rate, feature flag, statistical significance, analytics
**Plain:** Half the visitors see one version and half see another, to find out which works better.
**Simple:** A bakery shows random customers one of two signs and counts which one sells more rolls.

### responsive table
**Meaning:** A table adapted so wide data stays usable on narrow screens, for example by horizontal scrolling in a container, keeping the first column fixed, hiding minor columns or showing rows as cards. Keep header relationships clear.
**Usage:** "Wrap the table in a scroll container instead of letting it stretch the whole page."
**Related:** overflow, media query, data table, card layout
**Plain:** A table that still works on a small phone screen.
**Simple:** A wide timetable you slide sideways while the station names stay in view.

### safe area (env(safe-area-inset))
**Meaning:** The part of a screen not covered by notches, rounded corners or system bars. With viewport-fit=cover, pages use CSS values such as env(safe-area-inset-bottom) to pad fixed elements so controls stay tappable.
**Usage:** "The bottom bar sits under the home indicator, add the safe area inset to its padding."
**Related:** viewport meta tag, CSS env(), fixed positioning, bottom sheet
**Plain:** The region of a phone screen where nothing gets hidden by the camera cutout or rounded edges.
**Simple:** Keeping text inside a picture frame's visible window so the edge doesn't cover any words.
