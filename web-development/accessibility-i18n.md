# Accessibility and Internationalisation

WCAG, ARIA, assistive technology, keyboard and focus patterns, and localisation vocabulary.

### Accessibility (a11y)
**Meaning:** Making interfaces usable by people with disabilities (visual, auditory, motor, cognitive) through semantics, keyboard support, contrast, and assistive-tech compatibility. `a11y` is the shorthand.
**Usage:** "a11y is a release gate now, axe runs in CI on every PR."
**Related:** WCAG, ARIA, screen reader

### WCAG (Web Content Accessibility Guidelines)
**Meaning:** The W3C standard defining levels A, AA, AAA and principles (perceivable, operable, understandable, robust) for web accessibility. AA is the common legal and procurement bar.
**Usage:** "The contract requires WCAG 2.2 AA, audit against it before launch."
**Related:** WCAG level, conformance, POUR principles

### WCAG level A / AA / AAA
**Meaning:** Conformance tiers: A is the floor (keyboard operable, labels), AA widens it (contrast 4.5:1, resize), AAA is the enhanced tier rarely required wholesale. Conformance means meeting a level and all below it.
**Usage:** "We ship AA, AAA contrast and reading level stay out of scope."
**Related:** WCAG, conformance

### Conformance (accessibility conformance)
**Meaning:** Satisfying every success criterion of a WCAG level across full pages and processes, not spot pages. Partial conformance claims are a known legal trap.
**Usage:** "A conformance claim covers the whole checkout flow, not the homepage."
**Related:** WCAG, accessibility statement

### Accessibility statement (VPAT/ACR)
**Meaning:** The public declaration of a product's WCAG conformance, known gaps, and feedback route; enterprise buyers ask for the VPAT/ACR form. It is a dated snapshot, not a guarantee.
**Usage:** "Procurement wants the ACR, schedule the audit before the renewal."
**Related:** conformance, WCAG, procurement

### ARIA (Accessible Rich Internet Applications)
**Meaning:** The W3C attributes (`role`, `aria-label`, `aria-expanded`, `aria-live`) that expose custom-widget semantics to assistive tech. Native HTML semantics beat ARIA where they exist.
**Usage:** "No ARIA is better than bad ARIA, use a real button first."
**Related:** ARIA role, accessibility tree, native semantics

### ARIA role
**Meaning:** An explicit widget or structure role (`button`, `tab`, `dialog`, `listbox`) overriding an element's implicit semantics in the accessibility tree. Wrong roles mislead screen readers worse than none.
**Usage:** "That div with `role=button` still needs keyboard handling and focus."
**Related:** ARIA, implicit role, widget pattern

### Implicit role
**Meaning:** The accessibility role an element carries natively: `<button>` is a button, `<nav>` a navigation landmark. Prefer elements whose implicit role suffices.
**Usage:** "`<button>` already is a button, the role attribute adds nothing."
**Related:** ARIA role, semantic HTML

### Accessibility tree
**Meaning:** The browser-computed tree of roles, names, and states exposed to assistive technologies, derived from the DOM and ARIA. It is what screen readers actually navigate.
**Usage:** "Inspect the accessibility tree in devtools, sighted testing misses it."
**Related:** DOM, ARIA, computed name

### Accessible name
**Meaning:** The label assistive tech announces for a control, computed from its text content, `aria-label`, `aria-labelledby`, or `<label>`. Unnamed controls are unusable by screen-region navigation.
**Usage:** "The icon button has no accessible name, screen readers just say 'button'."
**Related:** accessible description, aria-label, label element

### Accessible description
**Meaning:** The longer explanation announced after the name, from `aria-describedby`, `title`, or similar. It carries instructions and error hints.
**Usage:** "Put the format hint in the accessible description, not only in placeholder text."
**Related:** accessible name, aria-describedby

### Screen reader
**Meaning:** Assistive software (JAWS, NVDA, VoiceOver, TalkBack) speaking or brailling the accessibility tree. Testing in one does not generalise perfectly to others.
**Usage:** "Test the flow in NVDA and VoiceOver, their verbosity differs."
**Related:** accessibility tree, assistive technology, browse mode

### Assistive technology (AT)
**Meaning:** The umbrella for screen readers, magnifiers, switch controls, voice control, and alternative keyboards. Compatibility is tested per pairing, not assumed.
**Usage:** "Full AT testing needs the matrix, screen reader alone is not coverage."
**Related:** screen reader, voice control, switch access

### Browse mode / virtual cursor
**Meaning:** The screen-reader mode reading the page as linear text you navigate by headings and links, versus focus mode interacting with controls. Mode confusion breaks form support.
**Usage:** "In browse mode arrows read text, press Space to enter focus on the field."
**Related:** screen reader, focus mode, heading navigation

### Heading navigation (headings outline)
**Meaning:** Jumping through a page by its `h1`-`h6` structure, the primary screen-reader skim technique. Skipped levels and styled divs wreck the outline.
**Usage:** "One `h1`, then descend without skipping, the headings outline is the table of contents."
**Related:** landmark, semantic HTML, screen reader

### Landmark
**Meaning:** A region role (`header`, `nav`, `main`, `aside`, `footer` and their ARIA equivalents) letting AT users jump between page sections. Each landmark type should appear once, labelled if repeated.
**Usage:** "Two navs need labels or the landmark list is ambiguous."
**Related:** heading navigation, ARIA role, main element

### Keyboard navigation
**Meaning:** Operating the entire interface with keyboard alone: Tab order, arrow keys in composite widgets, visible focus, and shortcuts. It is a WCAG A requirement, not an enhancement.
**Usage:** "Keyboard navigation dead-ends at the modal, focus never gets trapped or freed."
**Related:** focus management, tab order, roving tabindex

### Tab order (tabindex)
**Meaning:** The sequence Tab visits focusable elements, in document order by default, scrambled by positive `tabindex` values. Positive values are almost always a bug.
**Usage:** "Remove the positive `tabindex`, the tab order now follows reading order."
**Related:** focus management, tabindex, keyboard navigation

### tabindex (tab index management)
**Meaning:** The attribute controlling focusability: `0` adds to tab order, `-1` allows programmatic focus only, positives reorder (avoid). Composite widgets use roving tabindex.
**Usage:** "`tabindex=-1` on the panel so the dialog can focus it programmatically."
**Related:** tab order, roving tabindex, focus management

### Roving tabindex
**Meaning:** The composite-widget pattern storing one tab stop in a widget and moving it with arrow keys, as in tabs, toolbars, and listboxes. Only the active item is in the tab order.
**Usage:** "Tabs use roving tabindex, arrows move within, Tab leaves the widget."
**Related:** tabindex, keyboard navigation, APG pattern

### Focus management
**Meaning:** Deliberately moving, trapping, and restoring focus: into dialogs on open, back to the trigger on close, to error summaries on failed submit. It is where SPA routing commonly breaks a11y.
**Usage:** "Focus management on route change: move focus to the new `h1`."
**Related:** focus trap, focus visible, SPA routing

### Focus trap (modal focus trap)
**Meaning:** Keeping Tab cycling inside an open modal so focus cannot wander to the inert page behind. Closing must restore focus to the opener.
**Usage:** "The focus trap missed the Shift-Tab escape hatch, fix both directions."
**Related:** focus management, dialog, inert

### Inert (inert attribute)
**Meaning:** The attribute making a subtree unfocusable, unclickable, and removed from the accessibility tree while a modal is open. It is the platform's modal-background switch.
**Usage:** "Mark the background `inert` while the dialog is open."
**Related:** focus trap, dialog, accessibility tree

### Focus visible (`:focus-visible`)
**Meaning:** The pseudo-class styling the focus ring only for keyboard modality, not mouse clicks. Browsers approximate keyboard use; author styles should not fight it.
**Usage:** "Style `:focus-visible` with a real outline, `outline: none` is a WCAG fail."
**Related:** focus indicator, keyboard navigation

### Focus indicator (visible focus)
**Meaning:** The visible outline showing the current focus position, required by WCAG 2.4.7 (AA). Thin, clipped, or transparent indicators fail low-vision users.
**Usage:** "The custom button removed the outline, the focus indicator vanished."
**Related:** :focus-visible, WCAG, contrast

### Skip link (skip to content)
**Meaning:** A visually-hidden-until-focused link jumping keyboard users past repeated navigation to the main content. It is the classic bypass-block pattern.
**Usage:** "The skip link is the first focusable element, it must stay first."
**Related:** landmark, keyboard navigation, bypass blocks

### Bypass blocks
**Meaning:** The requirement to let users skip repeated blocks (menus, headers) present on many pages. Landmarks, skip links, and heading structure are the mechanisms.
**Usage:** "Bypass blocks failed because the nav rebuild reset focus to the top."
**Related:** skip link, landmark, WCAG

### Native semantics first (first rule of ARIA)
**Meaning:** The guidance to use built-in HTML elements and their implicit roles before reaching for ARIA. A `<button>` already works with keyboard, focus, and AT.
**Usage:** "First rule of ARIA: if a button element exists, use it."
**Related:** ARIA, implicit role, semantic HTML

### ARIA attributes (selected, expanded, pressed, live)
**Meaning:** State and property attributes: `aria-expanded`, `aria-pressed`, `aria-selected`, `aria-checked`, `aria-disabled`, `aria-live`, `aria-hidden`. Each must mirror the visual state it describes.
**Usage:** "`aria-expanded` is stale after the toggle, the screen reader announces the old state."
**Related:** ARIA role, live region, state reflection

### Live region (`aria-live`)
**Meaning:** A page region assistive tech announces when its content changes without moving focus, in `polite` or `assertive` urgency. Toasts and async results belong here.
**Usage:** "Put the saved confirmation in a polite live region, assertive interrupts typing."
**Related:** ARIA attributes, toast, async feedback

### Assertive / polite announcement
**Meaning:** `aria-live=assertive` interrupts current speech for urgent alerts; `polite` queues after. Default to polite; assertive is for errors and safety.
**Usage:** "Assertive on every toast shouted over the form, switch to polite."
**Related:** live region, announcement

### Alertdialog / alert role
**Meaning:** The ARIA roles for interruptive messages (`alert`) and modal confirmations (`alertdialog`) that must grab attention and often focus. Overuse trains users to ignore them.
**Usage:** "Reserve `role=alert` for failures, successes go to the polite region."
**Related:** live region, dialog, focus management

### Dialog pattern (modal dialog)
**Meaning:** The APG pattern for modal windows: labelled dialog, focus trap or inert background, Esc to close, focus restore. Native `<dialog>` implements most of it.
**Usage:** "Use the native dialog element, the hand-rolled focus trap keeps leaking."
**Related:** focus trap, inert, APG pattern

### APG (ARIA Authoring Practices Guide)
**Meaning:** WAI-ARIA's pattern library for widgets (tabs, menus, comboboxes, sliders) with keyboard contracts per widget. 'Follow the APG' is the complete keyboard spec.
**Usage:** "The combobox keyboard contract is in the APG, implement aria-expanded arrows."
**Related:** ARIA role, keyboard navigation, widget pattern

### Widget pattern (composite widget)
**Meaning:** A multi-part control (tablist, menubar, listbox) with internal keyboard behaviour and one external tab stop. Its parts follow specific roles and key maps.
**Usage:** "The widget pattern is why arrows move inside the tablist."
**Related:** APG, roving tabindex, ARIA role

### Disclosure (disclosure widget)
**Meaning:** A button controlling a section's visibility with `aria-expanded` and `aria-controls`, as in FAQs and navs. It is not a link and must not navigate.
**Usage:** "That FAQ toggle is a disclosure, it needs `aria-expanded`, not a hash link."
**Related:** ARIA attributes, button, APG pattern

### Combobox pattern
**Meaning:** The APG pattern for text-input-with-suggestions: input, listbox popup, arrow navigation, `aria-activedescendant`. Autocomplete failures here strand keyboard and SR users.
**Usage:** "The combobox ignores `aria-activedescendant`, SR users never hear options."
**Related:** APG, listbox, autocomplete

### Label element (`<label>`)
**Meaning:** The native form label associated by `for`/id or wrapping, giving the control its accessible name and a larger click target. Placeholder text is not a label.
**Usage:** "Placeholder is not a label, associate a `<label>` with the input."
**Related:** accessible name, form accessibility

### Fieldset / legend
**Meaning:** Grouping related controls (radio sets, checkbox groups) with `<fieldset>` and a `<legend>` caption AT announces as context. Group names belong to the group, not repeated per item.
**Usage:** "Wrap the radios in a fieldset, the group question was otherwise unspoken."
**Related:** label element, form accessibility, grouping

### Error identification (accessible errors)
**Meaning:** Describing form errors in text tied to fields (`aria-describedby`, `aria-invalid`), summarised with focus moved to them, not colour alone. WCAG 3.3.1/3.3.3 territory.
**Usage:** "Errors are red-only today, add text and link the summary to each field."
**Related:** aria-invalid, aria-describedby, focus management

### aria-invalid / aria-describedby (error wiring)
**Meaning:** The attributes marking a field invalid and pointing at its error/hint ids so AT announces them with the control. Both must update when validity changes.
**Usage:** "Set `aria-invalid=true` and describeby the error id on failed submit."
**Related:** error identification, accessible name

### Contrast ratio (WCAG text contrast)
**Meaning:** The luminance ratio between text and background: 4.5:1 for normal text at AA, 3:1 for large text and UI components. Placeholder and disabled-text grey routinely fails.
**Usage:** "That grey is 2.8:1, bump the text colour to pass the contrast ratio."
**Related:** WCAG AA, colour alone, non-text contrast

### Colour alone (use of colour)
**Meaning:** Conveying meaning by colour only (red errors, green success) which fails colour-blind and low-vision users. Pair colour with icons or text (WCAG 1.4.1).
**Usage:** "Colour alone fails: add the icon and the words to the status."
**Related:** contrast ratio, error identification

### Reduced motion (`prefers-reduced-motion`)
**Meaning:** The media query and OS setting signalling vestibular sensitivity, disabling non-essential animation, parallax, and autoplay movement. Honouring it is WCAG 2.3.3-adjacent practice.
**Usage:** "Gate the parallax behind `prefers-reduced-motion: no-preference`."
**Related:** animation, vestibular disorders, media query

### Target size (pointer targets)
**Meaning:** The minimum clickable area: 24×24 CSS px at WCAG 2.2 AA (44 px recommended AAA/platform guidance). Dense icon rows are the usual failure.
**Usage:** "Those 16 px icons fail target size, pad the hit area."
**Related:** WCAG 2.2, motor accessibility, touch targets

### Touch target
**Meaning:** The effective tappable region, including padding, independent of the visible glyph. Small glyphs with big padding pass; big glyphs mislead the audit.
**Usage:** "The glyph is 16 px but the touch target is 44 with padding, we're fine."
**Related:** target size, motor accessibility

### Resize text / reflow (400% zoom)
**Meaning:** Content surviving 200% text resize and 320 CSS px-wide reflow without two-dimensional scrolling. Fixed-height cards and `100vh` layouts break here.
**Usage:** "At 400% zoom the card clips, reflow needs min-heights and wrapping."
**Related:** WCAG, responsive design, zoom

### Internationalisation (i18n)
**Meaning:** Designing software so it can be localised: externalised strings, locale-aware dates/numbers/plurals, no hardcoded copy or concatenation. It is engineering, not translation.
**Usage:** "i18n first: pull every string into a message catalogue before translation."
**Related:** localisation, locale, message format

### Localisation (l10n)
**Meaning:** Adapting a product to a locale: translation, formats, imagery,ce direction. l10n consumes i18n; it cannot rescue hardcoded strings.
**Usage:** "l10n vendor ships de/fr/ja from the same string catalogue."
**Related:** i18n, translation, locale

### Locale
**Meaning:** The xx-YY/Unicode tag (e.g. `de-DE`, `pt-BR`) selecting language, region, and format conventions. A bare language is not a locale for numbers and dates.
**Usage:** "Format amounts with the user's locale, not the server's default."
**Related:** i18n, Intl API, language tag

### Language tag (BCP 47)
**Meaning:** The standard identifier `lang`/`xml:lang` uses, e.g. `en-GB` or `zh-Hant`. Setting it on `<html>` and on inline language switches lets AT pronounce correctly.
**Usage:** "Set `lang` on the html element, and on the Welsh quote inside the English page."
**Related:** locale, screen reader, html lang

### `lang` attribute
**Meaning:** Declaring the natural language of content for browsers, translators, and screen readers. Missing or wrong values make AT mispronounce whole pages.
**Usage:** "The missing `lang` made the French names read as English gibberish."
**Related:** language tag, screen reader

### Intl API (ECMAScript internationalisation)
**Meaning:** The platform APIs (`Intl.NumberFormat`, `DateTimeFormat`, `PluralRules`, `ListFormat`) formatting per locale correctly. Hand-rolled formats break on the second locale.
**Usage:** "Use `Intl.DateTimeFormat`, our manual formatter reversed Arabic dates."
**Related:** locale, i18n, pluralisation

### Pluralisation
**Meaning:** Locale-specific plural categories (one/other, Arabic's six forms) handled by ICU message formats, not `if (n > 1) "s"`. English rules exported globally produce wrong grammar.
**Usage:** "Pluralisation via ICU, the naive suffix broke Russian and Arabic."
**Related:** ICU MessageFormat, i18n, locale

### ICU MessageFormat
**Meaning:** The message syntax for localised strings with plurals, selects, and typed placeholders (`{count, plural, ...}`). It is what message catalogues compile to in most frameworks.
**Usage:** "Write the sentence as one ICU message, concatenating parts scrambles word order."
**Related:** pluralisation, i18n, string catalogue

### String concatenation (i18n anti-pattern)
**Meaning:** Building sentences from translated fragments in code, which breaks word order, gender, and plural rules in other languages. Whole sentences belong in the catalogue.
**Usage:** "String concatenation killed the German word order, catalogue full sentences."
**Related:** ICU MessageFormat, i18n

### RTL (right-to-left) / bidi
**Meaning:** Layout and text direction for Arabic, Hebrew, Persian and others, driven by `dir=rtl`, logical CSS properties, and the bidi algorithm. Mirroring must be intentional, not automatic everywhere.
**Usage:** "Switch to logical properties so `dir=rtl` flips layout without mirrored icons breaking."
**Related:** logical properties, locale, i18n

### Logical properties (CSS)
**Meaning:** Direction-aware CSS (`margin-inline-start`, `inset-inline-end`, `text-align: start`) replacing physical left/right so RTL layouts follow `dir`. Physical properties need manual mirroring.
**Usage:** "Logical properties made the RTL stylesheet free."
**Related:** RTL, CSS, i18n

### Pseudolocalisation
**Meaning:** A fake-locale build that accents, expands, and brackets strings to expose hardcoded text, truncation, and concatenation before real translations arrive. Expansion teaches layout the worst case.
**Usage:** "Pseudolocalisation found six hardcoded strings and three overflowing buttons."
**Related:** i18n, localisation QA, string catalogue

### String catalogue / message bundle
**Meaning:** The keyed store of localised strings per locale (JSON, ICU, `.po`), loaded by the app. Keys name meaning, not English text.
**Usage:** "Key strings by meaning like `checkout.payCta`, not by their English words."
**Related:** i18n, ICU MessageFormat, extraction

### Extraction (string extraction)
**Meaning:** The build step collecting marked strings from source into the catalogue for translators. Unmarked strings never reach translation.
**Usage:** "Run extraction in CI so a new hardcoded string fails the build."
**Related:** string catalogue, i18n

### Pseudo-locale expansion (layout stress)
**Meaning:** The critical use of pseudolocalisation: 30-40% longer strings reveal truncation in buttons, nav, and tables early. German is the classic stress test.
**Usage:** "German expansion is our layout stress test, if it fits, French will."
**Related:** pseudolocalisation, responsive design

### Voice control (voice access)
**Meaning:** Operating the UI by spoken commands ("click Save"), which needs visible labels to match accessible names ("label in name", WCAG 2.5.3). Hidden icon labels defeat it.
**Usage:** "Voice control needs the visible text inside the accessible name."
**Related:** accessible name, WCAG, speech input

### Label in name (WCAG 2.5.3)
**Meaning:** The rule that a control's visible label must appear in its accessible name, so voice-control users saying the label activate it. Icon-only buttons need the words somewhere visible or in the name verbatim.
**Usage:** "Label-in-name failed: the visible 'Save draft' isn't in the aria-label."
**Related:** voice control, accessible name

### Switch access / scanning
**Meaning:** Single- or two-switch operation where the UI auto-highlights items and the user selects, used with severe motor disabilities. Predictable focus order is the whole game.
**Usage:** "Switch access scanning follows visual order, our DOM order must match."
**Related:** assistive technology, keyboard navigation, focus order

### Cognitive accessibility
**Meaning:** Designing for memory, attention, and comprehension differences: plain language, consistent patterns, error forgiveness, no time-pressured traps. WCAG covers pieces, not the whole.
**Usage:** "Cognitive accessibility: one action per screen, undo everywhere, plain words."
**Related:** WCAG, plain language, error identification

### Plain language
**Meaning:** Clear, short, everyday wording of instructions and errors, recommended across accessibility and localisation. Jargon defeats both screen-reader and translated users.
**Usage:** "Rewrite the error in plain language, then translate it."
**Related:** cognitive accessibility, localisation

### Accessibility audit (manual + automated)
**Meaning:** Evaluating against WCAG with automated scans (axe, Lighthouse) plus manual keyboard, zoom, and screen-reader testing. Automation finds roughly a third of issues; the rest needs hands.
**Usage:** "The automated audit passed, manual NVDA testing found the dialog bug."
**Related:** axe, WCAG, conformance

### axe (accessibility checker)
**Meaning:** The dominant automated a11y rule engine embeddable in CI and devtools. Green axe is necessary, never sufficient.
**Usage:** "axe in CI catches the missing labels, the SR pass catches the rest."
**Related:** accessibility audit, Lighthouse, CI
