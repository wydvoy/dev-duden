# Accessibility and Internationalisation

WCAG, ARIA, assistive technology, keyboard and focus patterns, and localisation vocabulary.

### Accessibility (a11y)
**Meaning:** Making interfaces usable by people with disabilities (visual, auditory, motor, cognitive) through semantics, keyboard support, contrast, and assistive-tech compatibility. `a11y` is the shorthand.
**Usage:** "a11y is a release gate now, axe runs in CI on every PR."
**Related:** WCAG, ARIA, screen reader
**Plain:** Making apps and websites usable by people with disabilities: seeing, hearing, movement or thinking. This means clear structure, keyboard use, readable colors and working with helper tools.
**Simple:** A blind shopper hears each button read aloud, and a shopper who can't hold a mouse finishes checkout using only the keyboard.

### WCAG (Web Content Accessibility Guidelines)
**Meaning:** The W3C standard defining levels A, AA, AAA and principles (perceivable, operable, understandable, robust) for web accessibility. AA is the common legal and procurement bar.
**Usage:** "The contract requires WCAG 2.2 AA, audit against it before launch."
**Related:** WCAG level, conformance, POUR principles
**Plain:** The main international guidelines for making websites accessible. They set three levels of strictness; the middle level is the usual bar in contracts and laws.
**Simple:** Before launch, a team walks through a checklist making sure every button, picture and form can be used by people with disabilities.

### WCAG level A / AA / AAA
**Meaning:** Conformance tiers: A is the floor (keyboard operable, labels), AA widens it (contrast 4.5:1, resize), AAA is the enhanced tier rarely required wholesale. Conformance means meeting a level and all below it.
**Usage:** "We ship AA, AAA contrast and reading level stay out of scope."
**Related:** WCAG, conformance
**Plain:** Three levels of accessibility rules: A covers the basics, AA adds more, such as stronger color contrast, and AAA is the strictest. Meeting a level means meeting every level below it too.
**Simple:** Like belt colors in karate: earning the middle belt means you've passed every test for the first belt as well.

### Conformance (accessibility conformance)
**Meaning:** Satisfying every success criterion of a WCAG level across full pages and processes, not spot pages. Partial conformance claims are a known legal trap.
**Usage:** "A conformance claim covers the whole checkout flow, not the homepage."
**Related:** WCAG, accessibility statement
**Plain:** Meeting every rule of an accessibility level across whole pages and full tasks, not just a few pages. Claiming only partial success can cause legal trouble.
**Simple:** A shop says it's wheelchair friendly. That only counts if the entrance, aisles and checkout all work, not just the front door.

### Accessibility statement (VPAT/ACR)
**Meaning:** The public declaration of a product's WCAG conformance, known gaps, and feedback route; enterprise buyers ask for the VPAT/ACR form. It is a dated snapshot, not a guarantee.
**Usage:** "Procurement wants the ACR, schedule the audit before the renewal."
**Related:** conformance, WCAG, procurement
**Plain:** A public document saying how well a product meets accessibility rules, what gaps remain and how to report problems. Business buyers often require a form of it, and it reflects one date only.
**Simple:** A company hands a buyer a dated report card: these parts work with screen readers, these two forms don't yet, email us problems.

### ARIA (Accessible Rich Internet Applications)
**Meaning:** The W3C attributes (`role`, `aria-label`, `aria-expanded`, `aria-live`) that expose custom-widget semantics to assistive tech. Native HTML semantics beat ARIA where they exist.
**Usage:** "No ARIA is better than bad ARIA, use a real button first."
**Related:** ARIA role, accessibility tree, native semantics
**Plain:** Extra labels added to web page code that tell helper tools, like screen readers, what custom controls are and what state they're in. Built-in page elements are preferred when they exist.
**Simple:** A homemade dropdown gets a hidden note saying it's a menu and is open, so a screen reader can tell a blind user.

### ARIA role
**Meaning:** An explicit widget or structure role (`button`, `tab`, `dialog`, `listbox`) overriding an element's implicit semantics in the accessibility tree. Wrong roles mislead screen readers worse than none.
**Usage:** "That div with `role=button` still needs keyboard handling and focus."
**Related:** ARIA, implicit role, widget pattern
**Plain:** A label that states what a page element is, such as button, tab or dialog, replacing what helper tools would assume. A wrong label misleads screen readers worse than none.
**Simple:** A plain box on a page gets labeled as a button, so a screen reader announces it as something you can press.

### Implicit role
**Meaning:** The accessibility role an element carries natively: `<button>` is a button, `<nav>` a navigation landmark. Prefer elements whose implicit role suffices.
**Usage:** "`<button>` already is a button, the role attribute adds nothing."
**Related:** ARIA role, semantic HTML
**Plain:** The role a page element has automatically, without extra labels, such as a real button already being known as a button. Using such elements is preferred.
**Simple:** Using a real button means screen readers already say “button”. No extra label needed, like a door everyone recognizes as a door.

### Accessibility tree
**Meaning:** The browser-computed tree of roles, names, and states exposed to assistive technologies, derived from the DOM and ARIA. It is what screen readers actually navigate.
**Usage:** "Inspect the accessibility tree in devtools, sighted testing misses it."
**Related:** DOM, ARIA, computed name
**Plain:** The browser builds a simplified map of a page listing each element's role, name and state. Screen readers and other helper tools read this map, not the visual page.
**Simple:** A screen reader lists the page as “heading, link, button: Buy”. That list is what the blind user actually moves through.

### Accessible name
**Meaning:** The label assistive tech announces for a control, computed from its text content, `aria-label`, `aria-labelledby`, or `<label>`. Unnamed controls are unusable by screen-region navigation.
**Usage:** "The icon button has no accessible name, screen readers just say 'button'."
**Related:** accessible description, aria-label, label element
**Plain:** The label a helper tool reads out for a control, taken from its text or an attached label. A control with no name is nearly unusable.
**Simple:** A magnifying-glass icon button with no label: the screen reader just says “button”. Name it “Search” and it says that.

### Accessible description
**Meaning:** The longer explanation announced after the name, from `aria-describedby`, `title`, or similar. It carries instructions and error hints.
**Usage:** "Put the format hint in the accessible description, not only in placeholder text."
**Related:** accessible name, aria-describedby
**Plain:** A longer explanation a screen reader reads after a control's name, such as instructions or what went wrong.
**Simple:** A screen reader says “Phone number, edit text”, then adds “Include area code” so the user knows the format.

### Screen reader
**Meaning:** Assistive software (JAWS, NVDA, VoiceOver, TalkBack) speaking or brailling the accessibility tree. Testing in one does not generalise perfectly to others.
**Usage:** "Test the flow in NVDA and VoiceOver, their verbosity differs."
**Related:** accessibility tree, assistive technology, browse mode
**Plain:** Software that reads a screen's content aloud or shows it on a braille display, so blind or low-vision users can use apps. Different screen readers behave differently.
**Simple:** A blind user swipes across a phone screen and a voice reads each app name and button out loud.

### Assistive technology (AT)
**Meaning:** The umbrella for screen readers, magnifiers, switch controls, voice control, and alternative keyboards. Compatibility is tested per pairing, not assumed.
**Usage:** "Full AT testing needs the matrix, screen reader alone is not coverage."
**Related:** screen reader, voice control, switch access
**Plain:** The umbrella name for tools that help people with disabilities use computers: screen readers, magnifiers, switches, voice control and special keyboards. Each must be tested with the product.
**Simple:** One person zooms the screen huge, another controls the phone by voice, a third uses a single big button to pick items.

### Browse mode / virtual cursor
**Meaning:** The screen-reader mode reading the page as linear text you navigate by headings and links, versus focus mode interacting with controls. Mode confusion breaks form support.
**Usage:** "In browse mode arrows read text, press Space to enter focus on the field."
**Related:** screen reader, focus mode, heading navigation
**Plain:** A screen reader mode that reads the page like a document, letting you jump between headings and links. A separate mode is used to type into fields and work controls.
**Simple:** A blind user arrows through an article line by line, then presses a key to switch modes and type into the search box.

### Heading navigation (headings outline)
**Meaning:** Jumping through a page by its `h1`-`h6` structure, the primary screen-reader skim technique. Skipped levels and styled divs wreck the outline.
**Usage:** "One `h1`, then descend without skipping, the headings outline is the table of contents."
**Related:** landmark, semantic HTML, screen reader
**Plain:** Screen reader users skim a page by jumping from heading to heading. Skipped heading levels or fake headings break this outline.
**Simple:** Like flipping a cookbook by chapter titles: a blind user jumps from “Starters” to “Desserts” without hearing every recipe.

### Landmark
**Meaning:** A region role (`header`, `nav`, `main`, `aside`, `footer` and their ARIA equivalents) letting AT users jump between page sections. Each landmark type should appear once, labelled if repeated.
**Usage:** "Two navs need labels or the landmark list is ambiguous."
**Related:** heading navigation, ARIA role, main element
**Plain:** A labeled region of a page, such as header, navigation, main content or footer, that helper-tool users can jump between. Repeated types need distinct labels.
**Simple:** A blind user presses a key and jumps straight from the top menu to the main article, skipping everything between.

### Keyboard navigation
**Meaning:** Operating the entire interface with keyboard alone: Tab order, arrow keys in composite widgets, visible focus, and shortcuts. It is a WCAG A requirement, not an enhancement.
**Usage:** "Keyboard navigation dead-ends at the modal, focus never gets trapped or freed."
**Related:** focus management, tab order, roving tabindex
**Plain:** Using the whole interface with only a keyboard: Tab moves between controls, arrows move inside some, and the current spot is visible. It's a basic accessibility requirement.
**Simple:** Without touching a mouse, someone tabs through a sign-up form, fills each box, and presses Enter on Submit.

### Tab order (tabindex)
**Meaning:** The sequence Tab visits focusable elements, in document order by default, scrambled by positive `tabindex` values. Positive values are almost always a bug.
**Usage:** "Remove the positive `tabindex`, the tab order now follows reading order."
**Related:** focus management, tabindex, keyboard navigation
**Plain:** The order the Tab key visits clickable items, normally the order they appear in the page. Setting manual numbers to change it almost always causes confusion.
**Simple:** Pressing Tab on a form jumps from Name to Submit to Email, because someone shuffled the order by hand.

### tabindex (tab index management)
**Meaning:** The attribute controlling focusability: `0` adds to tab order, `-1` allows programmatic focus only, positives reorder (avoid). Composite widgets use roving tabindex.
**Usage:** "`tabindex=-1` on the panel so the dialog can focus it programmatically."
**Related:** tab order, roving tabindex, focus management
**Plain:** A setting on page elements that controls whether Tab can reach them: 0 adds to the normal order, -1 allows focus only from code, higher numbers reorder (best avoided).
**Simple:** A popup panel can't be tabbed to, but when the popup opens, the page moves the cursor onto it automatically.

### Roving tabindex
**Meaning:** The composite-widget pattern storing one tab stop in a widget and moving it with arrow keys, as in tabs, toolbars, and listboxes. Only the active item is in the tab order.
**Usage:** "Tabs use roving tabindex, arrows move within, Tab leaves the widget."
**Related:** tabindex, keyboard navigation, APG pattern
**Plain:** A group of controls, like tabs or a toolbar, keeps only one stop in the Tab order. Arrow keys move between items inside; Tab leaves the group.
**Simple:** In a row of tabs, arrow keys hop between Photos, Videos and Music. One Tab press jumps past the whole row.

### Focus management
**Meaning:** Deliberately moving, trapping, and restoring focus: into dialogs on open, back to the trigger on close, to error summaries on failed submit. It is where SPA routing commonly breaks a11y.
**Usage:** "Focus management on route change: move focus to the new `h1`."
**Related:** focus trap, focus visible, SPA routing
**Plain:** Deliberately deciding where the keyboard cursor goes: into a popup when it opens, back to the button when it closes, or to errors after a failed submit.
**Simple:** You close a settings popup and the keyboard cursor lands back on the gear button you pressed, not at page top.

### Focus trap (modal focus trap)
**Meaning:** Keeping Tab cycling inside an open modal so focus cannot wander to the inert page behind. Closing must restore focus to the opener.
**Usage:** "The focus trap missed the Shift-Tab escape hatch, fix both directions."
**Related:** focus management, dialog, inert
**Plain:** While a popup window is open, Tab keeps cycling through its controls only, never reaching the page behind. Closing it returns the cursor to what opened it.
**Simple:** In a “Delete file?” popup, Tab loops between Cancel and Delete. It never wanders to the page behind until you close it.

### Inert (inert attribute)
**Meaning:** The attribute making a subtree unfocusable, unclickable, and removed from the accessibility tree while a modal is open. It is the platform's modal-background switch.
**Usage:** "Mark the background `inert` while the dialog is open."
**Related:** focus trap, dialog, accessibility tree
**Plain:** A setting that makes a part of the page unclickable, unreachable by keyboard and hidden from helper tools, usually while a popup is open.
**Simple:** A popup opens, and the page behind it goes still: clicks, Tab presses and screen readers all ignore it.

### Focus visible (`:focus-visible`)
**Meaning:** The pseudo-class styling the focus ring only for keyboard modality, not mouse clicks. Browsers approximate keyboard use; author styles should not fight it.
**Usage:** "Style `:focus-visible` with a real outline, `outline: none` is a WCAG fail."
**Related:** focus indicator, keyboard navigation
**Plain:** A styling rule that shows the outline around the selected control when someone uses the keyboard, but not after a mouse click.
**Simple:** Clicking a button with the mouse shows no ring, but pressing Tab to reach it draws a clear outline around it.

### Focus indicator (visible focus)
**Meaning:** The visible outline showing the current focus position, required by WCAG 2.4.7 (AA). Thin, clipped, or transparent indicators fail low-vision users.
**Usage:** "The custom button removed the outline, the focus indicator vanished."
**Related:** :focus-visible, WCAG, contrast
**Plain:** The visible outline showing which control the keyboard is on. Accessibility rules require it; thin, cut-off or invisible outlines fail people with low vision.
**Simple:** Pressing Tab moves a bright box from link to link, so you always see where Enter will act.

### Skip link (skip to content)
**Meaning:** A visually-hidden-until-focused link jumping keyboard users past repeated navigation to the main content. It is the classic bypass-block pattern.
**Usage:** "The skip link is the first focusable element, it must stay first."
**Related:** landmark, keyboard navigation, bypass blocks
**Plain:** A link hidden until the keyboard reaches it, which jumps past the repeated menu straight to the main content.
**Simple:** On the first Tab press, “Skip to content” appears. Press Enter and you leap past the whole menu straight to the article.

### Bypass blocks
**Meaning:** The requirement to let users skip repeated blocks (menus, headers) present on many pages. Landmarks, skip links, and heading structure are the mechanisms.
**Usage:** "Bypass blocks failed because the nav rebuild reset focus to the top."
**Related:** skip link, landmark, WCAG
**Plain:** A rule that users must be able to skip blocks repeated on many pages, like menus. Skip links, landmarks and headings make this possible.
**Simple:** On every page of a site, a keyboard user jumps over the same long menu instead of tabbing through it again.

### Native semantics first (first rule of ARIA)
**Meaning:** The guidance to use built-in HTML elements and their implicit roles before reaching for ARIA. A `<button>` already works with keyboard, focus, and AT.
**Usage:** "First rule of ARIA: if a button element exists, use it."
**Related:** ARIA, implicit role, semantic HTML
**Plain:** Use the built-in page elements, which already have their roles, before adding extra accessibility labels. A real button already works with keyboard and helper tools.
**Simple:** Instead of painting a box to look like a button and wiring it up, you just use a real button that already works.

### ARIA attributes (selected, expanded, pressed, live)
**Meaning:** State and property attributes: `aria-expanded`, `aria-pressed`, `aria-selected`, `aria-checked`, `aria-disabled`, `aria-live`, `aria-hidden`. Each must mirror the visual state it describes.
**Usage:** "`aria-expanded` is stale after the toggle, the screen reader announces the old state."
**Related:** ARIA role, live region, state reflection
**Plain:** Labels that tell helper tools a control's current state, such as open, pressed, selected, checked, disabled or hidden. Each must match what's shown on screen.
**Simple:** A menu opens on screen, but its label still says “closed”, so the screen reader tells a blind user the wrong thing.

### Live region (`aria-live`)
**Meaning:** A page region assistive tech announces when its content changes without moving focus, in `polite` or `assertive` urgency. Toasts and async results belong here.
**Usage:** "Put the saved confirmation in a polite live region, assertive interrupts typing."
**Related:** ARIA attributes, toast, async feedback
**Plain:** An area of the page whose changes a screen reader announces automatically, without moving the cursor there. It can wait politely or interrupt right away.
**Simple:** You click Save, and a screen reader says “Saved” while you stay right where you were typing.

### Assertive / polite announcement
**Meaning:** `aria-live=assertive` interrupts current speech for urgent alerts; `polite` queues after. Default to polite; assertive is for errors and safety.
**Usage:** "Assertive on every toast shouted over the form, switch to polite."
**Related:** live region, announcement
**Plain:** Two urgency settings for automatic announcements: assertive interrupts whatever is being read, for urgent errors; polite waits its turn. Polite is the default.
**Simple:** A screen reader finishes reading your sentence before saying “Draft saved”, but cuts in immediately with “Payment failed”.

### Alertdialog / alert role
**Meaning:** The ARIA roles for interruptive messages (`alert`) and modal confirmations (`alertdialog`) that must grab attention and often focus. Overuse trains users to ignore them.
**Usage:** "Reserve `role=alert` for failures, successes go to the polite region."
**Related:** live region, dialog, focus management
**Plain:** Roles for urgent messages: alert for a message that must be noticed, alertdialog for a popup that needs a response. Using them too often teaches people to ignore them.
**Simple:** A screen reader breaks in with “Card declined”. A popup then asks “Retry payment?” and waits for an answer.

### Dialog pattern (modal dialog)
**Meaning:** The APG pattern for modal windows: labelled dialog, focus trap or inert background, Esc to close, focus restore. Native `<dialog>` implements most of it.
**Usage:** "Use the native dialog element, the hand-rolled focus trap keeps leaking."
**Related:** focus trap, inert, APG pattern
**Plain:** The standard recipe for a popup window: it has a label, keeps keyboard focus inside, closes with Escape, then returns focus. The built-in dialog element provides most of this.
**Simple:** A “Rename file” popup opens with the cursor inside, Escape closes it, and you're back on the Rename button.

### APG (ARIA Authoring Practices Guide)
**Meaning:** WAI-ARIA's pattern library for widgets (tabs, menus, comboboxes, sliders) with keyboard contracts per widget. 'Follow the APG' is the complete keyboard spec.
**Usage:** "The combobox keyboard contract is in the APG, implement aria-expanded arrows."
**Related:** ARIA role, keyboard navigation, widget pattern
**Plain:** A guide of recommended designs for interactive controls like tabs, menus and sliders, each with the exact keys that should work.
**Simple:** Building a dropdown, a developer checks a recipe book that says which keys should open it, move through it and close it.

### Widget pattern (composite widget)
**Meaning:** A multi-part control (tablist, menubar, listbox) with internal keyboard behaviour and one external tab stop. Its parts follow specific roles and key maps.
**Usage:** "The widget pattern is why arrows move inside the tablist."
**Related:** APG, roving tabindex, ARIA role
**Plain:** A control made of several parts, like a row of tabs or a list, with its own arrow-key behavior inside and only one Tab stop from outside.
**Simple:** In a list of songs, arrow keys move between tracks, and one Tab press leaves the whole list.

### Disclosure (disclosure widget)
**Meaning:** A button controlling a section's visibility with `aria-expanded` and `aria-controls`, as in FAQs and navs. It is not a link and must not navigate.
**Usage:** "That FAQ toggle is a disclosure, it needs `aria-expanded`, not a hash link."
**Related:** ARIA attributes, button, APG pattern
**Plain:** A button that shows or hides a section and reports whether it's open. It changes the current page, so it is not a link.
**Simple:** In an FAQ, tapping “How do refunds work?” unfolds the answer below; tapping again folds it away.

### Combobox pattern
**Meaning:** The APG pattern for text-input-with-suggestions: input, listbox popup, arrow navigation, `aria-activedescendant`. Autocomplete failures here strand keyboard and SR users.
**Usage:** "The combobox ignores `aria-activedescendant`, SR users never hear options."
**Related:** APG, listbox, autocomplete
**Plain:** The standard recipe for a text box that shows suggestions: type, a list pops up, arrow keys move through choices. If done wrong, keyboard and screen reader users get stuck.
**Simple:** Typing “Par” in a travel app shows Paris and Parma; arrow keys move between them, and a screen reader reads each one.

### Label element (`<label>`)
**Meaning:** The native form label associated by `for`/id or wrapping, giving the control its accessible name and a larger click target. Placeholder text is not a label.
**Usage:** "Placeholder is not a label, associate a `<label>` with the input."
**Related:** accessible name, form accessibility
**Plain:** A form label tied to its input box. It gives the box a name helper tools read, and clicking the label also selects the box, unlike gray hint text inside it.
**Simple:** Clicking the word “Remember me” ticks its checkbox, and a screen reader says “Remember me, checkbox” when you reach it.

### Fieldset / legend
**Meaning:** Grouping related controls (radio sets, checkbox groups) with `<fieldset>` and a `<legend>` caption AT announces as context. Group names belong to the group, not repeated per item.
**Usage:** "Wrap the radios in a fieldset, the group question was otherwise unspoken."
**Related:** label element, form accessibility, grouping
**Plain:** Related form choices, like a set of radio buttons, are wrapped in a group with a caption. Helper tools announce that caption as the question the choices answer.
**Simple:** A screen reader says “Shipping speed” before reading “Standard”, “Express”, “Overnight”, so the user knows what's being asked.

### Error identification (accessible errors)
**Meaning:** Describing form errors in text tied to fields (`aria-describedby`, `aria-invalid`), summarised with focus moved to them, not colour alone. WCAG 3.3.1/3.3.3 territory.
**Usage:** "Errors are red-only today, add text and link the summary to each field."
**Related:** aria-invalid, aria-describedby, focus management
**Plain:** Form errors are explained in words, attached to the right field, and gathered in a summary the cursor moves to. Color alone is not enough.
**Simple:** After a failed sign-up, a message says “Email is missing”, and clicking it jumps you to the empty email box.

### aria-invalid / aria-describedby (error wiring)
**Meaning:** The attributes marking a field invalid and pointing at its error/hint ids so AT announces them with the control. Both must update when validity changes.
**Usage:** "Set `aria-invalid=true` and describeby the error id on failed submit."
**Related:** error identification, accessible name
**Plain:** Two attributes: one marks a field as invalid, the other points to its error or hint text, so helper tools read them with the field. Both must update as the field changes.
**Simple:** After a wrong entry, a screen reader reaching the box says “Email, invalid, must include an @ sign”.

### Contrast ratio (WCAG text contrast)
**Meaning:** The luminance ratio between text and background: 4.5:1 for normal text at AA, 3:1 for large text and UI components. Placeholder and disabled-text grey routinely fails.
**Usage:** "That grey is 2.8:1, bump the text colour to pass the contrast ratio."
**Related:** WCAG AA, colour alone, non-text contrast
**Plain:** How much lighter or darker text is than its background, as a ratio. Accessibility rules set minimums, stricter for normal text than large text; pale gray often fails.
**Simple:** Light gray words on a white page are hard to read in sunlight. Darker words make them pop out clearly.

### Colour alone (use of colour)
**Meaning:** Conveying meaning by colour only (red errors, green success) which fails colour-blind and low-vision users. Pair colour with icons or text (WCAG 1.4.1).
**Usage:** "Colour alone fails: add the icon and the words to the status."
**Related:** contrast ratio, error identification
**Plain:** Showing meaning only through color, like red for errors, which fails color-blind and low-vision users. Add an icon or words alongside the color.
**Simple:** A form marks mistakes only in red. A color-blind user sees no difference until a warning icon and “Required” are added.

### Reduced motion (`prefers-reduced-motion`)
**Meaning:** The media query and OS setting signalling vestibular sensitivity, disabling non-essential animation, parallax, and autoplay movement. Honouring it is WCAG 2.3.3-adjacent practice.
**Usage:** "Gate the parallax behind `prefers-reduced-motion: no-preference`."
**Related:** animation, vestibular disorders, media query
**Plain:** A device setting that people sensitive to motion can turn on. Websites can detect it and switch off decorative animation, scrolling effects and moving autoplay.
**Simple:** Someone who gets dizzy turns on “Reduce motion” on their phone, and a website's swooping backgrounds stay still.

### Target size (pointer targets)
**Meaning:** The minimum clickable area: 24×24 CSS px at WCAG 2.2 AA (44 px recommended AAA/platform guidance). Dense icon rows are the usual failure.
**Usage:** "Those 16 px icons fail target size, pad the hit area."
**Related:** WCAG 2.2, motor accessibility, touch targets
**Plain:** The minimum size of a clickable area. Accessibility rules set a small minimum and design guides recommend larger, and rows of tiny icons are the usual failure.
**Simple:** A row of tiny icons makes you tap the wrong one with your thumb. Bigger tap areas fix it.

### Touch target
**Meaning:** The effective tappable region, including padding, independent of the visible glyph. Small glyphs with big padding pass; big glyphs mislead the audit.
**Usage:** "The glyph is 16 px but the touch target is 44 with padding, we're fine."
**Related:** target size, motor accessibility
**Plain:** The area you can actually tap, including the invisible padding around an icon, not just the icon's drawn shape. A small icon with generous padding can still be easy to tap.
**Simple:** A tiny X icon is easy to hit because tapping anywhere in the space around it still closes the window.

### Resize text / reflow (400% zoom)
**Meaning:** Content surviving 200% text resize and 320 CSS px-wide reflow without two-dimensional scrolling. Fixed-height cards and `100vh` layouts break here.
**Usage:** "At 400% zoom the card clips, reflow needs min-heights and wrapping."
**Related:** WCAG, responsive design, zoom
**Plain:** Content must stay usable when text is enlarged or the page is zoomed far in, rearranging to fit without scrolling sideways. Fixed-height boxes often cut off text.
**Simple:** Someone zooms a news site very large, and the columns stack into one so they only scroll down, never sideways.

### Internationalisation (i18n)
**Meaning:** Designing software so it can be localised: externalised strings, locale-aware dates/numbers/plurals, no hardcoded copy or concatenation. It is engineering, not translation.
**Usage:** "i18n first: pull every string into a message catalogue before translation."
**Related:** localisation, locale, message format
**Plain:** Building software so it can later be adapted to other languages and regions: text kept outside the code, and dates, numbers and plurals formatted by region.
**Simple:** An app's button words sit in one list file, so adding Spanish means writing a new list, not rewriting the app.

### Localisation (l10n)
**Meaning:** Adapting a product to a locale: translation, formats, imagery,ce direction. l10n consumes i18n; it cannot rescue hardcoded strings.
**Usage:** "l10n vendor ships de/fr/ja from the same string catalogue."
**Related:** i18n, translation, locale
**Plain:** Adapting a product for a specific language and region: translating, using local date and number formats, images and text direction. It depends on software being built for it.
**Simple:** A game launches in Japan with Japanese menus, prices in yen and dates written year first.

### Locale
**Meaning:** The xx-YY/Unicode tag (e.g. `de-DE`, `pt-BR`) selecting language, region, and format conventions. A bare language is not a locale for numbers and dates.
**Usage:** "Format amounts with the user's locale, not the server's default."
**Related:** i18n, Intl API, language tag
**Plain:** A short code naming a language and region together, like de-DE or pt-BR. It decides how text, dates and numbers are shown, since a language alone isn't enough for formats.
**Simple:** The same price shows as 1,234.50 for a US user and 1.234,50 for a German user.

### Language tag (BCP 47)
**Meaning:** The standard identifier `lang`/`xml:lang` uses, e.g. `en-GB` or `zh-Hant`. Setting it on `<html>` and on inline language switches lets AT pronounce correctly.
**Usage:** "Set `lang` on the html element, and on the Welsh quote inside the English page."
**Related:** locale, screen reader, html lang
**Plain:** A standard code naming a language, like en-GB or zh-Hant. Setting it on the page, and on passages in other languages, helps screen readers pronounce words correctly.
**Simple:** An English page quotes a Welsh poem. Marking the poem as Welsh lets the screen reader switch to Welsh pronunciation.

### `lang` attribute
**Meaning:** Declaring the natural language of content for browsers, translators, and screen readers. Missing or wrong values make AT mispronounce whole pages.
**Usage:** "The missing `lang` made the French names read as English gibberish."
**Related:** language tag, screen reader
**Plain:** A page setting declaring what language the content is in, for browsers, translators and screen readers. A missing or wrong value makes screen readers mispronounce everything.
**Simple:** A French page wrongly marked English: the screen reader reads “Bonjour” with an English accent, garbling the whole page.

### Intl API (ECMAScript internationalisation)
**Meaning:** The platform APIs (`Intl.NumberFormat`, `DateTimeFormat`, `PluralRules`, `ListFormat`) formatting per locale correctly. Hand-rolled formats break on the second locale.
**Usage:** "Use `Intl.DateTimeFormat`, our manual formatter reversed Arabic dates."
**Related:** locale, i18n, pluralisation
**Plain:** Built-in JavaScript tools that format numbers, dates, plurals and lists correctly for each language and region, instead of hand-written formatting.
**Simple:** A shopping app shows “3 March 2026” in Britain and “March 3, 2026” in the US without any custom code.

### Pluralisation
**Meaning:** Locale-specific plural categories (one/other, Arabic's six forms) handled by ICU message formats, not `if (n > 1) "s"`. English rules exported globally produce wrong grammar.
**Usage:** "Pluralisation via ICU, the naive suffix broke Russian and Arabic."
**Related:** ICU MessageFormat, i18n, locale
**Plain:** Languages have different rules for plural forms; some have one or two, others many. These need language-aware message formats, not just adding an “s”.
**Simple:** A message says “1 files” in English and shows nonsense in Russian, because the app just added an “s”.

### ICU MessageFormat
**Meaning:** The message syntax for localised strings with plurals, selects, and typed placeholders (`{count, plural, ...}`). It is what message catalogues compile to in most frameworks.
**Usage:** "Write the sentence as one ICU message, concatenating parts scrambles word order."
**Related:** pluralisation, i18n, string catalogue
**Plain:** A way of writing app messages with built-in slots and rules for plurals and choices, so each language can phrase the whole sentence its own way.
**Simple:** One message template turns into “You have 1 message” or “You have 5 messages” depending on the number.

### String concatenation (i18n anti-pattern)
**Meaning:** Building sentences from translated fragments in code, which breaks word order, gender, and plural rules in other languages. Whole sentences belong in the catalogue.
**Usage:** "String concatenation killed the German word order, catalogue full sentences."
**Related:** ICU MessageFormat, i18n
**Plain:** Building sentences by gluing translated pieces together in code. Other languages need different word order, gender and plurals, so the result reads wrong; translate whole sentences instead.
**Simple:** Gluing “Delete” + “3” + “files” works in English, but in German the words land in the wrong order.

### RTL (right-to-left) / bidi
**Meaning:** Layout and text direction for Arabic, Hebrew, Persian and others, driven by `dir=rtl`, logical CSS properties, and the bidi algorithm. Mirroring must be intentional, not automatic everywhere.
**Usage:** "Switch to logical properties so `dir=rtl` flips layout without mirrored icons breaking."
**Related:** logical properties, locale, i18n
**Plain:** Layout and text that run right to left, for languages like Arabic, Hebrew and Persian. Pages switch direction with settings; flipping things should be done on purpose.
**Simple:** An Arabic version of a shopping app puts the menu on the right and text reads from right to left.

### Logical properties (CSS)
**Meaning:** Direction-aware CSS (`margin-inline-start`, `inset-inline-end`, `text-align: start`) replacing physical left/right so RTL layouts follow `dir`. Physical properties need manual mirroring.
**Usage:** "Logical properties made the RTL stylesheet free."
**Related:** RTL, CSS, i18n
**Plain:** Styling rules written as “start” and “end” instead of left and right, so a layout flips automatically when the page switches to a right-to-left language.
**Simple:** A profile photo sits at the start of the line: on the left in English, on the right in Hebrew, with no extra work.

### Pseudolocalisation
**Meaning:** A fake-locale build that accents, expands, and brackets strings to expose hardcoded text, truncation, and concatenation before real translations arrive. Expansion teaches layout the worst case.
**Usage:** "Pseudolocalisation found six hardcoded strings and three overflowing buttons."
**Related:** i18n, localisation QA, string catalogue
**Plain:** A test build that replaces every bit of text with stretched, accented, bracketed versions. It exposes words not set up for translation, cut-off text and glued sentences before real translations arrive.
**Simple:** Every button reads “[Śàvé ţĥîš]”. One button still says plain “Save”, and another's longer label spills out of its box.

### String catalogue / message bundle
**Meaning:** The keyed store of localised strings per locale (JSON, ICU, `.po`), loaded by the app. Keys name meaning, not English text.
**Usage:** "Key strings by meaning like `checkout.payCta`, not by their English words."
**Related:** i18n, ICU MessageFormat, extraction
**Plain:** A store of all the app's text for each language, each line filed under a key. The app loads the right set; keys should describe meaning, not the English wording.
**Simple:** The app looks up “checkout.pay” and shows “Pay now” in English or “Jetzt bezahlen” in German.

### Extraction (string extraction)
**Meaning:** The build step collecting marked strings from source into the catalogue for translators. Unmarked strings never reach translation.
**Usage:** "Run extraction in CI so a new hardcoded string fails the build."
**Related:** string catalogue, i18n
**Plain:** A build step scans the code and gathers every piece of text marked for translation into one list for translators. Text that was never marked is skipped and never gets translated.
**Simple:** Before a school play gets translated, someone collects every line with a sticky note. Lines without a note stay in English.

### Pseudo-locale expansion (layout stress)
**Meaning:** The critical use of pseudolocalisation: 30-40% longer strings reveal truncation in buttons, nav, and tables early. German is the classic stress test.
**Usage:** "German expansion is our layout stress test, if it fits, French will."
**Related:** pseudolocalisation, responsive design
**Plain:** Test text is made roughly a third longer than the real wording, to show where labels get cut off or spill over in buttons, menus and tables before real translations arrive.
**Simple:** You make every button label a third longer than normal. The word on the Pay button spills past its edge, so you fix it early.

### Voice control (voice access)
**Meaning:** Operating the UI by spoken commands ("click Save"), which needs visible labels to match accessible names ("label in name", WCAG 2.5.3). Hidden icon labels defeat it.
**Usage:** "Voice control needs the visible text inside the accessible name."
**Related:** accessible name, WCAG, speech input
**Plain:** People run an app by speaking commands like "click Save". This only works when the words shown on screen match the hidden name the app gives each button.
**Simple:** You say "tap Send" to your phone, and the message goes. If the button secretly had another name, nothing would happen.

### Label in name (WCAG 2.5.3)
**Meaning:** The rule that a control's visible label must appear in its accessible name, so voice-control users saying the label activate it. Icon-only buttons need the words somewhere visible or in the name verbatim.
**Usage:** "Label-in-name failed: the visible 'Save draft' isn't in the aria-label."
**Related:** voice control, accessible name
**Plain:** An accessibility rule: the words you see on a button must also be part of the name read out to helper tools, so someone saying those words can trigger it.
**Simple:** A button shows "Save draft". You say "Save draft" aloud and it works, because the button answers to the same words you see.

### Switch access / scanning
**Meaning:** Single- or two-switch operation where the UI auto-highlights items and the user selects, used with severe motor disabilities. Predictable focus order is the whole game.
**Usage:** "Switch access scanning follows visual order, our DOM order must match."
**Related:** assistive technology, keyboard navigation, focus order
**Plain:** People who can press only one or two buttons use the screen as it highlights items one by one, then press to pick. The highlight must move in a predictable order.
**Simple:** A light hops across the screen: Home, Search, Music. You press your one big button when it reaches Music, and Music opens.

### Cognitive accessibility
**Meaning:** Designing for memory, attention, and comprehension differences: plain language, consistent patterns, error forgiveness, no time-pressured traps. WCAG covers pieces, not the whole.
**Usage:** "Cognitive accessibility: one action per screen, undo everywhere, plain words."
**Related:** WCAG, plain language, error identification
**Plain:** Designing so people with memory, attention or understanding difficulties can use an app: simple words, steady layouts, easy ways to fix mistakes, and no rushed time limits.
**Simple:** An app shows one clear step per screen, keeps buttons in the same spot, and lets you undo a wrong tap.

### Plain language
**Meaning:** Clear, short, everyday wording of instructions and errors, recommended across accessibility and localisation. Jargon defeats both screen-reader and translated users.
**Usage:** "Rewrite the error in plain language, then translate it."
**Related:** cognitive accessibility, localisation
**Plain:** Writing instructions and error messages in short, everyday words. This helps people using screen readers and people reading a translation, because jargon confuses both.
**Simple:** Instead of "Authentication failure", the screen says "Wrong password. Try again." Everyone gets it right away.

### Accessibility audit (manual + automated)
**Meaning:** Evaluating against WCAG with automated scans (axe, Lighthouse) plus manual keyboard, zoom, and screen-reader testing. Automation finds roughly a third of issues; the rest needs hands.
**Usage:** "The automated audit passed, manual NVDA testing found the dialog bug."
**Related:** axe, WCAG, conformance
**Plain:** Checking a website against accessibility rules with automatic scanning tools plus people testing by keyboard, zoom and screen reader. The scanners catch only part of the problems; people find the rest.
**Simple:** A spell checker finds typos, but a friend reading aloud notices a sentence that makes no sense. You need both.

### axe (accessibility checker)
**Meaning:** The dominant automated a11y rule engine embeddable in CI and devtools. Green axe is necessary, never sufficient.
**Usage:** "axe in CI catches the missing labels, the SR pass catches the rest."
**Related:** accessibility audit, Lighthouse, CI
**Plain:** A widely used tool that automatically checks web pages for accessibility problems, during builds or in the browser. Passing it is required but does not prove a page is fully accessible.
**Simple:** A robot inspector checks every door has a handle. It cannot tell whether the door is too heavy to open.

### alt text (alt attribute)
**Meaning:** The text alternative given in an image's alt attribute, read by screen readers and shown if the image fails to load. It should describe the image's purpose; decorative images get an empty alt="".
**Usage:** "The chart needs real alt text, not 'image1.png'."
**Related:** accessibility, HTML attribute, screen reader
**Plain:** A short written description of a picture on a web page, read aloud for people who cannot see it and shown if the picture doesn't load.
**Simple:** Like a caption read aloud on a radio show describing a photo the listeners can't see.

### locale negotiation (language negotiation)
**Meaning:** Choosing which supported locale to serve by matching the user's ranked preferences, usually from the Accept-Language header, a stored setting or the URL, against the app's available locales, falling back step by step (pt-BR to pt to default).
**Usage:** "Locale negotiation should prefer the saved profile language over Accept-Language."
**Related:** Locale, Content negotiation, fallback locale (default locale), Header: Accept-Language / Content-Language
**Plain:** Deciding which language and regional format to show someone, by comparing the languages their browser or settings ask for with the ones the site offers.
**Simple:** A waiter hears you prefer Brazilian Portuguese, has only European Portuguese menus, and hands you that instead of English.

### ADA compliance (web accessibility law)
**Meaning:** Meeting the accessibility obligations of the US Americans with Disabilities Act for websites and apps. The law names no technical standard for private businesses, so courts and settlements in practice measure compliance against WCAG 2.1 or 2.2 level AA.
**Usage:** "Legal wants an ADA compliance audit after the demand letter, so we're testing against WCAG AA."
**Related:** WCAG (Web Content Accessibility Guidelines), Section 508, WCAG level A / AA / AAA
**Plain:** Following the US disability rights law so that people with disabilities can use a website. In practice it means meeting the common web accessibility guidelines.
**Simple:** Like a ramp at a shop entrance, but for a website: the law expects everyone to be able to get in.

### aria-hidden
**Meaning:** An ARIA attribute that, when set to true, removes an element and its children from the accessibility tree so screen readers ignore it, while it stays visible. It must not be put on focusable elements, or keyboard users land on something announced as nothing.
**Usage:** "Put aria-hidden on the decorative icon; the button already has a text label."
**Related:** ARIA attributes (selected, expanded, pressed, live), Screen reader, visually hidden (sr-only)
**Plain:** A marker that tells screen-reading software to skip a part of the page, even though sighted people can still see it. Useful for purely decorative pictures.
**Simple:** Like telling a tour guide not to mention the wallpaper pattern, because it adds nothing to the tour.

### aria-label / aria-labelledby
**Meaning:** ARIA attributes that give an element its accessible name, the text a screen reader announces. aria-label sets the name directly as a string; aria-labelledby points to the id of other visible elements whose text becomes the name.
**Usage:** "The icon-only close button needs an aria-label, otherwise it's announced as just 'button'."
**Related:** Accessible name, ARIA (Accessible Rich Internet Applications), Screen reader
**Plain:** Ways to give a button or other part of a page a name that screen-reading software can read aloud, especially when it shows only an icon.
**Simple:** Like putting a spoken name tag on a button that only shows an X, so a blind visitor hears 'Close'.

### color vision deficiency (color blindness)
**Meaning:** Reduced ability to tell certain colors apart, most often red from green, affecting roughly 1 in 12 men and 1 in 200 women. Interfaces should never rely on color alone and should be checked with simulators.
**Usage:** "Add an icon to the error state; red versus green alone fails for color vision deficiency."
**Related:** Contrast ratio (WCAG text contrast), WCAG (Web Content Accessibility Guidelines), high contrast mode
**Plain:** Some people cannot easily tell certain colors apart, often red and green. Websites should use labels, icons or patterns too, not just color.
**Simple:** A chart with only red and green lines can look like two identical brown lines to a colorblind reader.

### European Accessibility Act (EAA)
**Meaning:** An EU directive, applied since June 2025, requiring many products and services, including e-commerce, banking, e-books and transport ticketing, to be accessible. Digital services are usually assessed against the standard EN 301 549, which builds on WCAG.
**Usage:** "The EAA covers our checkout since we sell to EU consumers, so the audit is not optional anymore."
**Related:** EN 301 549, WCAG (Web Content Accessibility Guidelines), ADA compliance (web accessibility law)
**Plain:** A European Union law that requires many online shops, banking apps and similar services to be usable by people with disabilities, since mid-2025.
**Simple:** Like building rules that require lifts in new buildings, but applied to online shops and banking apps across Europe.

### fallback locale (default locale)
**Meaning:** The locale whose strings and formats are used when a translation or locale data is missing for the requested one, typically in a chain such as fr-CA to fr to en. It keeps the UI from showing raw keys or blanks.
**Usage:** "Half the new settings page shows English because fr-CA falls back to the default locale."
**Related:** Locale, locale negotiation (language negotiation), Internationalisation (i18n)
**Plain:** The backup language a site uses when a piece of text has not been translated yet, so the page shows something readable instead of a blank.
**Simple:** A Canadian French menu missing a dish name shows the French one, and if that's missing too, the English one.

### gettext (.po / .mo files)
**Meaning:** A long-standing GNU internationalization system in which source strings are wrapped in a translation call, extracted to .pot templates, translated in human-readable .po files and compiled to binary .mo files. It supports plural forms and translator context.
**Usage:** "Run the extractor so the new strings land in the .pot before translators pull the .po files."
**Related:** Internationalisation (i18n), translation management system (TMS), Pluralisation
**Plain:** An older, widely used way to translate software. Text in the program is collected into files that translators fill in, one file per language.
**Simple:** Like a phrasebook: the original sentence on the left, the translator writes each language's version on the right.

### keyboard trap
**Meaning:** An accessibility failure where keyboard focus enters a component, such as an embedded player or widget, and cannot leave it using standard keys. WCAG 2.1.2 forbids it; intentional focus traps in modals must still allow Escape or a close control.
**Usage:** "The embedded map is a keyboard trap: once you tab in, Tab never leaves the iframe."
**Related:** Focus trap (modal focus trap), Focus management, WCAG (Web Content Accessibility Guidelines)
**Plain:** A bug where someone using only a keyboard gets stuck inside one part of a page and cannot move on to anything else.
**Simple:** Like a revolving door that lets you in but never lets you out unless someone else pushes.

### POUR principles (perceivable, operable, understandable, robust)
**Meaning:** The four principles WCAG is organized around: content must be perceivable by some sense, operable by different input methods, understandable in language and behavior, and robust enough to work with current and future assistive technologies.
**Usage:** "Captions cover perceivable, but the drag-only slider still fails operable under POUR."
**Related:** WCAG (Web Content Accessibility Guidelines), success criterion (WCAG success criterion), Screen reader
**Plain:** Four basic goals for accessible websites: people can sense the content, use it, understand it, and it works with the tools they rely on.
**Simple:** Like a good sign: you can see it or touch it, reach it, read it clearly, and it lasts in any weather.

### Section 508
**Meaning:** The section of the US Rehabilitation Act requiring federal agencies' information and communication technology to be accessible. Since the 2017 refresh it incorporates WCAG 2.0 level AA, and vendors selling to agencies document conformance in an ACR or VPAT.
**Usage:** "The agency contract requires a Section 508 VPAT before we can bid."
**Related:** WCAG (Web Content Accessibility Guidelines), ADA compliance (web accessibility law), WCAG level A / AA / AAA
**Plain:** A US rule saying government agencies must use websites and software that people with disabilities can use. Companies selling to them must show they meet it.
**Simple:** Like a government office that only buys chairs that fit wheelchairs: suppliers must prove their chairs qualify.

### success criterion (WCAG success criterion)
**Meaning:** One numbered, testable requirement in WCAG, such as 1.4.3 Contrast (Minimum), assigned a conformance level A, AA or AAA. Audits report pass or fail per success criterion.
**Usage:** "The audit lists eleven failed success criteria, most of them 1.3.1 Info and Relationships."
**Related:** WCAG (Web Content Accessibility Guidelines), WCAG level A / AA / AAA, POUR principles (perceivable, operable, understandable, robust)
**Plain:** A single checkable rule in the main web accessibility guidelines, like 'text must have enough contrast'. Audits check a page against each rule.
**Simple:** Like one line on a car inspection checklist: brakes pass, headlights fail.

### visually hidden (sr-only)
**Meaning:** A CSS utility pattern that hides content from sighted users while keeping it in the accessibility tree, typically by clipping it to a 1px area instead of using display:none. It adds context such as extra link text for screen reader users.
**Usage:** "Add a visually hidden span so each 'Read more' link says which article it opens."
**Related:** aria-hidden, Screen reader, Skip link (skip to content)
**Plain:** A way to hide text on screen but still let screen-reading software read it out, adding helpful context that sighted users don't need.
**Simple:** Like whispered notes a guide gives only to the visitor wearing headphones, while the room looks the same for everyone.

### accessibility overlay
**Meaning:** A third-party script, often a toolbar widget, that claims to make a website accessible automatically by modifying it at runtime. Accessibility experts and many disabled users widely criticize overlays because they do not fix underlying code and can interfere with assistive technology.
**Usage:** "An accessibility overlay won't get us to WCAG AA; we need to fix the markup."
**Related:** WCAG (Web Content Accessibility Guidelines), Screen reader, ADA compliance (web accessibility law)
**Plain:** An add-on tool that promises to make a website usable for people with disabilities in one step. Experts say it usually doesn't work and can make things worse.
**Simple:** Like painting a ramp onto stairs: it looks like access in a photo, but nobody can roll up it.

### CLDR (Common Locale Data Repository)
**Meaning:** The Unicode Consortium's database of locale data such as date and number formats, plural rules, currency symbols, and language and territory names. ICU, the JavaScript Intl API and most platforms build their locale formatting on it.
**Usage:** "The new month abbreviation came from a CLDR update, not from our translations."
**Related:** Intl API (ECMAScript internationalisation), ICU MessageFormat, Locale, Pluralisation
**Plain:** A big shared library of facts about how each country and language writes dates, numbers, money and plurals, used by most software.
**Simple:** Like a world style guide saying Germans write 1.234,5 and Americans 1,234.5, which every computer looks up.

### currency formatting (locale money display)
**Meaning:** Displaying monetary amounts by locale and currency conventions: symbol position, separators, spacing and the currency's number of minor-unit digits. It is done with locale-aware formatters such as Intl.NumberFormat with style 'currency', never by string concatenation.
**Usage:** "Use the currency formatter; hardcoding '$' + amount broke the yen prices with decimals."
**Related:** Intl API (ECMAScript internationalisation), Currency / minor units (amount in cents), Locale
**Plain:** Showing prices the right way for each country and currency, such as where the currency symbol goes and whether there are cents.
**Simple:** Ten euros is written 10,00 € in Germany but €10.00 in Ireland, though it is the same amount.

### EN 301 549
**Meaning:** The European standard for accessible information and communication technology, including websites, apps, documents and hardware. Version 4.1.1 from September 2026 moves to WCAG 2.2, but version 3.2.1 with WCAG 2.1 AA stays the legal reference until the EU cites the new one in its Official Journal.
**Usage:** "Map the report to EN 301 549 version 3.2.1, and note what the WCAG 2.2 criteria in version 4 would add."
**Related:** European Accessibility Act (EAA), WCAG (Web Content Accessibility Guidelines), Section 508
**Plain:** The European rulebook for making websites, apps and devices usable by people with disabilities. Most of its web rules come from the main international guidelines.
**Simple:** Like the official European spec for wheelchair-friendly doors, applied to websites, apps and ticket machines.

### collation (locale-aware sorting)
**Meaning:** Ordering strings according to a language's rules instead of raw code point values, handling accents, case and letters such as German ä or Swedish å. In JavaScript it is done with Intl.Collator or localeCompare; databases set it per column.
**Usage:** "Use a collator for the name list; plain sort puts 'Zoë' before 'adam'."
**Related:** Intl API (ECMAScript internationalisation), Unicode (code point), Locale
**Plain:** Sorting words in the order people of a given language expect, rather than by the computer's internal number for each letter.
**Simple:** In a Swedish phone book Å comes after Z, while a German one files Ä next to A.

### translation management system (TMS)
**Meaning:** A platform that stores an app's translatable strings, syncs them with the codebase, and coordinates translators, machine translation, review and translation memory. It turns localization from emailing files into a continuous pipeline.
**Usage:** "New keys sync to the TMS on merge, and translations come back as a pull request."
**Related:** Internationalisation (i18n), gettext (.po / .mo files), Localisation (l10n)
**Plain:** An online tool where all the text of an app is kept so translators can work on it, and the finished translations flow back into the app.
**Simple:** Like a shared workshop where translators pick up sentences, translate them and drop them back on the assembly line.

### focus not obscured (WCAG 2.4.11)
**Meaning:** A WCAG 2.2 level AA criterion: an element that receives keyboard focus must not be completely hidden by other content the page puts on top, such as sticky headers or cookie banners.
**Usage:** "Tab down the list, the sticky footer covers the link, that fails focus not obscured."
**Related:** sticky header, focus indicator, keyboard navigation, success criterion
**Plain:** A rule that the item you have reached with the keyboard must stay at least partly visible.
**Simple:** A presenter's pointer is no use when someone stands in front of the spot.

### accessible authentication (WCAG 3.3.8)
**Meaning:** A WCAG 2.2 level AA criterion: signing in must not depend on a memory or puzzle test unless there is an alternative or help. Allowing password managers and pasting is the simplest way to meet it.
**Usage:** "Blocking paste in the password field breaks accessible authentication."
**Related:** passkey, CAPTCHA, magic link, cognitive accessibility
**Plain:** A rule that logging in must not require remembering or solving things without help.
**Simple:** A door that also opens with a key, not only with a riddle.

### div as button (clickable div)
**Meaning:** A plain div given a click handler so it acts like a button. It can't be reached with the Tab key, ignores Enter and Space, and screen readers don't announce it as a control. A real button element brings all of that for free.
**Usage:** "Swap that clickable div for a button, keyboard users can't open the menu at all."
**Related:** semantic HTML, keyboard accessibility, ARIA role, tabindex
**Plain:** Something on a page looks like a button and works with a mouse, but the browser doesn't know it is one. People using a keyboard or a screen reader get stuck.
**Simple:** A door painted on a wall with a hidden switch. Those who see it can press the right spot, but nobody feeling for a handle finds one.

### NVDA, JAWS and VoiceOver
**Meaning:** The screen readers web teams most often test with. NVDA is a free, open-source reader for Windows, JAWS is a commercial one for Windows, and VoiceOver is built into macOS and iOS. Each can announce the same page a little differently, especially with custom widgets.
**Usage:** "The dropdown reads fine in NVDA, but VoiceOver on iPhone skips the options."
**Related:** screen reader, accessibility testing, ARIA, accessibility tree
**Plain:** These are programs that read a website aloud for people who can't see the screen. Developers try their pages with them to check that everything can be understood and used.
**Simple:** Like three different people reading your recipe out loud. Mostly they sound the same, but a messy part gets read differently by each.

### screen magnifier (browser zoom)
**Meaning:** Tools that enlarge page content for people with low vision. Browser zoom scales the whole layout, which then has to reflow, while a screen magnifier shows only a small part of the screen at a time, so related messages and controls should sit close together.
**Usage:** "At 400% zoom the sidebar covers the form, so stack the columns below that width."
**Related:** reflow, responsive design, text spacing, WCAG
**Plain:** People who see poorly make things on screen bigger. A website should still fit and work when everything on it is much larger than usual.
**Simple:** Reading a newspaper through a magnifying glass: you see a few words at once, so a note printed far away is easily missed.

### captions and transcripts
**Meaning:** Text versions of audio on a site. Captions appear on the video in time with the sound and include speakers and important noises, while a transcript is the full text on the page. In HTML, captions are usually added to a video with a track element.
**Usage:** "Upload a caption file with the product video and put the transcript under the player."
**Related:** WebVTT, audio description, track element, video element
**Plain:** Captions are the words shown on a video as people speak. A transcript is all of it written out, so you can read it instead of listening.
**Simple:** Watching a video on a train with the sound off: the words at the bottom still let you follow it.

### audio description
**Meaning:** Extra narration on web video that says what is only shown, such as on-screen text, actions or a chart, for viewers who can't see it. Sites provide it as a second audio track or a described version of the video, or avoid the need by saying everything in the main script.
**Usage:** "The demo only says click here, so we need audio description or a new voice-over."
**Related:** captions and transcripts, WCAG, video element, screen reader
**Plain:** A voice tells you what is happening in the picture when the normal sound doesn't. It helps blind people follow a video.
**Simple:** A friend next to you on the sofa quietly saying "she opens the letter" while nobody on screen is talking.

### accessible table headers (scope, caption)
**Meaning:** HTML that tells assistive technology how a data table is organized: th cells for headers, the scope attribute to say whether a header belongs to a column or a row, and a caption element to name the table. Screen readers can then announce the matching headers with each cell.
**Usage:** "Those bold cells are plain td, make them th with scope so the prices make sense when read aloud."
**Related:** semantic HTML, screen reader, th element, data table
**Plain:** A table on a web page is marked up so a screen reader can say which column and row each number belongs to.
**Simple:** Someone reading a train timetable to you over the phone says "Berlin, departure, 9:15" and not just "9:15".

### decorative image (empty alt)
**Meaning:** A picture that adds no information, such as a background flourish. It gets an empty alt attribute (alt="") so screen readers skip it. Leaving the attribute out is different: the reader may then read the file name aloud.
**Usage:** "That wavy divider is decoration, give it an empty alt instead of describing it."
**Related:** alt text, screen reader, CSS background image, accessibility tree
**Plain:** Some pictures are only there to look nice. The page marks them so that the program reading aloud says nothing about them.
**Simple:** When describing a gift over the phone, you mention what's inside and leave out the pattern on the wrapping paper.

### forced colors mode (Windows High Contrast)
**Meaning:** A browser state in which the user's chosen system colors replace a site's colors, most commonly through Windows contrast themes. Backgrounds and shadows can vanish, so borders, focus outlines and icons need checking. The forced-colors media query lets CSS adjust for it.
**Usage:** "In forced colors mode our focus ring disappears because it was only a box shadow."
**Related:** prefers-contrast, focus indicator, system colors, media query
**Plain:** Some people set their computer to use only a few strongly different colors. Websites then show those colors, and buttons and outlines still need to be visible.
**Simple:** Like photocopying a colorful flyer in black and white: anything marked only by a soft color or shading can disappear.

### prefers-contrast
**Meaning:** A CSS media feature that reports whether the user has asked their system for more or less contrast. A site can respond with darker text, stronger borders or solid backgrounds.
**Usage:** "Under prefers-contrast more, drop the translucent header and use a solid color."
**Related:** media query, forced colors mode, color contrast ratio, prefers-reduced-motion
**Plain:** A website can notice that you've asked your device for clearer colors, and then show sharper text and edges.
**Simple:** A waiter who hears you find the menu hard to read and hands you the large, black-on-white version.

### route announcement (page change in SPAs)
**Meaning:** Telling assistive technology that a single-page app has switched views. Since no full page load happens, a screen reader may say nothing, so apps update the document title, move focus to the new heading or write the page name into a live region.
**Usage:** "After navigation, focus the h1, otherwise screen reader users don't know the page changed."
**Related:** single-page application, ARIA live region, focus management, client-side routing
**Plain:** In many web apps the screen changes without loading a new page. The app has to say so, or a blind user may think nothing happened.
**Simple:** A silent elevator changes floors without telling a blind passenger. A voice saying "third floor" solves it.

### autoplaying content (pause control)
**Meaning:** Video, carousels, tickers or animations that start on their own. Accessibility guidelines require a way to pause, stop or hide moving content that lasts more than a few seconds, and to stop or silence sound. Browsers also block most autoplay with sound.
**Usage:** "Add a pause button to the hero carousel and don't start it if reduced motion is set."
**Related:** prefers-reduced-motion, WCAG, carousel, autoplay policy
**Plain:** Things on a page that move or make noise by themselves need an off button, because they can distract people or drown out a screen reader.
**Simple:** A shop display that talks nonstop is hard to think next to. A visible mute button lets you finish your own thought.

### translation key
**Meaning:** An identifier such as checkout.payButton used in code in place of visible text. At runtime the translation library looks it up in the file for the current language, so the code stays the same while each language supplies its own wording.
**Usage:** "Don't reuse the key for the verb and the noun, German needs two different words."
**Related:** message catalog, internationalization, i18next, fallback language
**Plain:** Instead of writing a sentence directly into the program, developers write a short name for it. Each language has its own list saying what that name should say.
**Simple:** Numbers on a menu: you order number 12, and the English and Japanese menus each describe that dish in their own words.

### hard-coded text (untranslated string)
**Meaning:** Visible words written straight into a component or template instead of coming from the translation files. They stay in the original language after the user switches, and often hide in error messages, placeholders, alt texts and emails.
**Usage:** "The German page still says Submit, someone hard-coded it in the form component."
**Related:** translation key, pseudo-localization, internationalization, missing translation
**Plain:** Some words are fixed inside the program, so changing the language doesn't change them. You end up with a page in two languages.
**Simple:** A sign with a removable card for each language, except one word painted directly on the board.

### language switcher
**Meaning:** A control that lets visitors choose the site's language, usually in the header or footer. Good ones name each language in that language, such as Deutsch, keep you on the same page and remember the choice.
**Usage:** "The language switcher throws you back to the homepage, keep the current path."
**Related:** locale in URL, internationalization, hreflang, Accept-Language header
**Plain:** It's the menu where you pick which language a website speaks to you.
**Simple:** The language button on a ticket machine: it should say "Français", so a French speaker recognizes it without reading anything else.

### locale in URL (/en/, /de/)
**Meaning:** Putting the language or region in the address, as a path segment, subdomain or domain, so every translation has its own URL. Links can be shared in the right language, search engines can index each version and caches keep them apart.
**Usage:** "Move the language from a cookie into the path, Google only sees the English pages."
**Related:** hreflang, language switcher, routing, search engine optimization
**Plain:** The web address itself shows which language the page is in. That way a link you send opens in the same language for the other person.
**Simple:** Two shelves in a shop, one labeled English and one German: you can point a friend to the exact shelf.

### i18next (react-intl)
**Meaning:** Popular JavaScript libraries for translating web apps. i18next works with many frameworks and plugins, while react-intl, part of FormatJS, serves React and uses ICU message syntax. Both look up messages, fill in variables, handle plurals and format locale-specific values.
**Usage:** "We load the i18next namespaces per route so visitors don't download every language."
**Related:** translation key, ICU message format, pluralization, Intl API
**Plain:** These are ready-made code packages that help a website show its text in several languages, including correct forms for one item and many items.
**Simple:** Like a form letter with blanks: pick the language version, and the name and number are filled into the right places.

### machine translation in the browser
**Meaning:** The browser's built-in or add-on page translation, which rewrites text nodes on the visitor's device. It can break apps that expect the DOM to stay as rendered, and can mangle brand names or code. The translate="no" attribute excludes parts.
**Usage:** "The React crash only happens with auto-translate on, it wraps our text in extra elements."
**Related:** DOM, translate attribute, lang attribute, localization
**Plain:** The browser can translate a website by itself. This sometimes produces odd wording and can even stop parts of the page from working.
**Simple:** Someone pasting translated labels over your control panel: mostly helpful, until a label covers a button or renames a part wrongly.

### locale date and number formats
**Meaning:** The same value is written differently by region, such as 1,234.50 versus 1.234,50, or month before day. Web apps store a neutral value and format it for display, typically with the browser's Intl API, instead of building strings by hand.
**Usage:** "Send ISO dates from the API and let Intl.DateTimeFormat handle the display."
**Related:** Intl API, ISO 8601, locale, currency formatting
**Plain:** Countries write dates, decimals and prices differently. A website should show them the way the visitor is used to, so nothing gets misread.
**Simple:** 03/04 means March 4th to one reader and April 3rd to another, which matters when it's your flight date.

### user time zone
**Meaning:** The zone a visitor lives in, used to show times correctly. The browser reports it through the Intl API, while the server usually stores moments in UTC and needs the zone name, such as Europe/Berlin, for emails and scheduled actions.
**Usage:** "Save the zone name in the profile, an offset goes wrong when daylight saving time changes."
**Related:** UTC, daylight saving time, Intl API, IANA time zone database
**Plain:** People around the world have different clock times. A website keeps one shared time and converts it to each visitor's local clock when showing it.
**Simple:** A video call set for one moment: it's afternoon in your calendar and breakfast time in your colleague's.

### missing translation
**Meaning:** A text with no entry for the selected language, so the page shows the raw key, an empty space or the fallback language. Teams catch it with build checks that compare language files, runtime warnings and a defined fallback.
**Usage:** "The French checkout shows cart.total.label, add the key or fail the build next time."
**Related:** translation key, fallback language, message catalog, localization
**Plain:** A sentence hasn't been translated yet, so you see a strange code name or another language in the middle of the page.
**Simple:** A multilingual museum sign where one exhibit only has the English card, or just the catalog number.
