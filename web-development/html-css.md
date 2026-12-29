# HTML & CSS

Terms for HTML structure, CSS styling and page layout.

### block and inline elements
**Meaning:** The two basic flow behaviours in HTML layout: block elements (div, p, h1) start on a new line and take the full available width, while inline elements (span, a, strong) sit within a line of text and only take the width of their content.
**Usage:** "The link ignores your width because it's inline; set it to inline-block."
**Related:** display property (CSS display), CSS box model, HTML element (HTML tag)
**Plain:** Some parts of a web page stack on their own lines like paragraphs, while others sit inside a line of text like a bold word.
**Simple:** Paragraphs in a book start on new lines; a highlighted word just sits inside the sentence.

### CSS box model
**Meaning:** The model in which every rendered element is a rectangle made of content, padding, border and margin. The box-sizing property decides whether width includes padding and border (border-box) or only content (content-box).
**Usage:** "Set box-sizing: border-box globally so padding stops blowing up the card widths."
**Related:** block and inline elements, margin collapse, display property (CSS display)
**Plain:** Every item on a web page is treated as a box with layers: the content, space around it, a border line, and space outside the border.
**Simple:** A framed photo: the picture, the white mat around it, the frame, and the gap to the next frame on the wall.

### responsive breakpoint (CSS breakpoint)
**Meaning:** A viewport width at which a responsive layout changes, implemented with a media or container query, for example switching from one column to three at 768px.
**Usage:** "Add a breakpoint at 1024px so the sidebar moves beside the content on tablets."
**Related:** media query (@media), responsive web design (RWD), browser viewport (layout viewport, visual viewport)
**Plain:** A screen width where a web page changes its layout, for example from one column on phones to several columns on larger screens.
**Simple:** Like a folding table that you open up once enough guests arrive.

### CSS cascade
**Meaning:** The algorithm a browser uses to decide which value applies when several CSS rules set the same property, comparing origin and importance, cascade layers, specificity and finally source order.
**Usage:** "It's not a bug, the cascade picks the later rule because both selectors have the same specificity."
**Related:** CSS specificity, CSS selector, inheritance, cascade layers
**Plain:** The set of rules a browser follows to decide which style wins when several style instructions apply to the same part of a page.
**Simple:** When parents, teacher and coach give different instructions, there's an agreed order for whose rule counts.

### CSS (Cascading Style Sheets)
**Meaning:** The stylesheet language that controls how HTML documents are presented: layout, colours, fonts, spacing and animation. Rules pair selectors with property declarations and are combined by the cascade.
**Usage:** "Keep the styling in CSS, not inline style attributes, so the theme can override it."
**Related:** HTML (HyperText Markup Language), CSS selector, CSS cascade, CSSOM (CSS Object Model)
**Plain:** The language used to decide how a web page looks: colours, fonts, sizes and where things are placed. Cascading Style Sheets work alongside the page's content.
**Simple:** If a web page is a house, the content is the walls and furniture and CSS is the paint and layout.

### CSS animation (@keyframes rule)
**Meaning:** Animation defined in CSS by naming a @keyframes sequence of property values and applying it with the animation property, which sets duration, timing, iteration and direction. It runs without JavaScript and can loop.
**Usage:** "Use a CSS animation for the spinner; it doesn't need a JS timer."
**Related:** CSS transition, prefers-reduced-motion, compositing
**Plain:** A way to make parts of a web page move or change over time by listing the steps of the motion in the page's style rules.
**Simple:** Like a flip book: you draw key poses and the pages flick through them in order.

### CSS custom properties (CSS variables)
**Meaning:** Author-defined properties whose names start with -- (such as --brand-color), set on an element and read with var(). They inherit down the tree and can change at runtime, which makes them ideal for theming.
**Usage:** "Dark mode just swaps the custom properties on the root element."
**Related:** CSS (Cascading Style Sheets), CSS cascade, design tokens, theming
**Plain:** Named values you set once in a page's styles and reuse everywhere, so changing one value updates every place that uses it.
**Simple:** Like naming a paint colour 'house blue' and having every room update when you change what 'house blue' means.

### CSS Grid (grid layout)
**Meaning:** A two-dimensional CSS layout system that places children into rows and columns defined on the container with grid-template-columns and grid-template-rows. It handles both axes at once, unlike flexbox's one-dimensional flow.
**Usage:** "Use CSS Grid for the page shell and flexbox inside the cards."
**Related:** flexbox, responsive web design (RWD), CSS box model
**Plain:** A way to lay out a web page in rows and columns at the same time, so items line up neatly both across and down.
**Simple:** Like arranging photos on a wall using a chalk grid of rows and columns.

### CSS transition
**Meaning:** A CSS feature that animates a property smoothly from its old value to a new one when it changes, for example on hover, using transition-property, duration, timing function and delay.
**Usage:** "Add a 150ms transition on background-color so the hover doesn't flicker."
**Related:** CSS animation (@keyframes rule), pseudo-class (:hover, :focus), easing function
**Plain:** A setting that makes a change on a web page happen gradually, like a colour fading, instead of jumping instantly.
**Simple:** A dimmer switch that fades the light up rather than snapping it on.

### CSS units (px, em, rem, %)
**Meaning:** The length units used in CSS: px is a fixed reference pixel, em is relative to the element's font size, rem to the root font size, % to the parent, and vw/vh to the viewport. Relative units scale with user settings and screen size.
**Usage:** "Use rem for font sizes so the layout respects the user's browser zoom setting."
**Related:** responsive web design (RWD), browser viewport (layout viewport, visual viewport), CSS box model
**Plain:** The measuring units used to set sizes on a web page. Some are fixed, while others grow or shrink with the text size or screen size.
**Simple:** Measuring in centimetres versus 'half the table's width': one never changes, the other follows the table.

### display property (CSS display)
**Meaning:** The CSS property that sets an element's box type and how its children are laid out, such as block, inline, inline-block, flex, grid or none. display: none removes the element from layout and the accessibility tree.
**Usage:** "Switch the list to display: grid and drop all the float hacks."
**Related:** block and inline elements, CSS Grid (grid layout), flexbox, visibility
**Plain:** A style setting that controls how a part of a web page is laid out, or hides it entirely.
**Simple:** Like telling a piece of furniture to stand alone, sit in a row, or go into storage.

### form validation (constraint validation)
**Meaning:** Checking form input before submission, either with built-in HTML constraints (required, type, pattern, min, max) and the Constraint Validation API, or with script. It improves feedback but never replaces server-side validation.
**Usage:** "Client-side form validation is for UX; the API still validates every field."
**Related:** HTML form (`<form>`), input validation, HTML attribute
**Plain:** Checking that what someone typed into a web form makes sense, like a real email address, before sending it, and showing a message if not.
**Simple:** A post office clerk checking the envelope has a postcode before accepting it.

### HTML (HyperText Markup Language)
**Meaning:** The markup language that describes the structure and content of web pages using nested elements such as headings, paragraphs, links and forms. Browsers parse it into the DOM, which CSS styles and JavaScript manipulates.
**Usage:** "Render the article as plain HTML first, then add the JavaScript on top."
**Related:** DOM (Document Object Model), CSS (Cascading Style Sheets), semantic HTML, HTML element (HTML tag)
**Plain:** The basic language of web pages. HyperText Markup Language marks up text to say what each part is, like a heading, a paragraph, a picture or a link.
**Simple:** Like labels on a recipe card saying which line is the title, the ingredients and the steps.

### HTML attribute
**Meaning:** A name/value pair written in an element's opening tag that configures it, for example href on a link, src and alt on an image, or class and id. Some attributes are boolean, present or absent.
**Usage:** "Add the loading=\"lazy\" attribute to the images below the fold."
**Related:** HTML element (HTML tag), alt text (alt attribute), ARIA attributes (selected, expanded, pressed, live)
**Plain:** Extra settings written inside a web page tag that give more details, like which address a link goes to or which file a picture shows.
**Simple:** Like the size and colour written on a clothing tag: same shirt, extra details about it.

### HTML element (HTML tag)
**Meaning:** A building block of an HTML document, written as an opening tag, content and closing tag such as <p>...</p>, or as a void tag like <img>. Each element has a meaning and default behaviour and becomes a node in the DOM.
**Usage:** "Wrap the nav links in a nav element instead of another div."
**Related:** HTML (HyperText Markup Language), HTML attribute, Element, semantic HTML
**Plain:** One piece of a web page, marked with tags in angle brackets that show where it starts and ends, like a paragraph or a button.
**Simple:** Like putting a sentence between quotation marks to show where it begins and ends.

### HTML form (`<form>`)
**Meaning:** The element that groups input controls and submits their values to a URL with GET or POST when the user submits it. Forms work without JavaScript and provide built-in validation, keyboard submission and accessibility.
**Usage:** "Use a real form element so Enter submits and password managers detect the fields."
**Related:** form validation (constraint validation), Payload, HTML element (HTML tag)
**Plain:** The part of a web page where you type or choose information, like a sign-up box, and press a button to send it.
**Simple:** Like a paper application form you fill in and hand over at the counter.

### hyperlink (link, anchor element)
**Meaning:** A reference from one document to another resource, written in HTML as an <a> element whose href holds the target URL. Clicking navigates to it; attributes like target and rel control where it opens and how it relates.
**Usage:** "Use a real link with an href, not a div with a click handler, so it works with middle-click and screen readers."
**Related:** URL (Uniform Resource Locator), HTML attribute, Client-side routing
**Plain:** Clickable text or a picture on a web page that takes you to another page or file.
**Simple:** Like a cross-reference in a book that says 'see page 42', except clicking takes you straight there.

### iframe (inline frame)
**Meaning:** An HTML element that embeds another, independent web document inside the current page, with its own DOM and browsing context. The sandbox and allow attributes and the embedded site's framing headers restrict what it can do.
**Usage:** "Load the payment form in a sandboxed iframe so card data never touches our page."
**Related:** clickjacking, Content Security Policy (CSP), same-origin policy, postMessage
**Plain:** A window inside a web page that shows a different web page, like an embedded video or map.
**Simple:** A picture-in-picture on a TV, showing another channel inside the main screen.

### media query (@media)
**Meaning:** A CSS conditional that applies rules only when the device or viewport matches conditions such as width, orientation, colour scheme or reduced-motion preference.
**Usage:** "Add a prefers-color-scheme media query so the site follows the system dark mode."
**Related:** responsive breakpoint (CSS breakpoint), responsive web design (RWD), container query
**Plain:** A style rule that only applies under certain conditions, such as a narrow phone screen or when the user has chosen dark mode.
**Simple:** Like a rule saying 'if it's raining, take an umbrella': the advice only applies in certain conditions.

### CSS positioning (static, relative, absolute, fixed, sticky)
**Meaning:** The position property and its schemes: static (normal flow), relative (offset from its normal spot), absolute (placed relative to the nearest positioned ancestor), fixed (relative to the viewport) and sticky (scrolls until it hits an offset, then sticks).
**Usage:** "Make the table header sticky so it stays visible while scrolling the rows."
**Related:** z-index (stacking order), CSS box model, browser viewport (layout viewport, visual viewport)
**Plain:** Style settings that decide where an item sits on a web page: in the normal flow, nudged a bit, pinned to a spot, or stuck to the screen while scrolling.
**Simple:** A sticky note can sit in the pile, be nudged aside, be pinned to the corner, or stay on your screen.

### pseudo-class (:hover, :focus)
**Meaning:** A CSS selector keyword starting with a colon that matches elements by state or position rather than markup, such as :hover, :focus-visible, :checked, :nth-child() or :has().
**Usage:** "Style :focus-visible instead of removing outlines, keyboard users need to see focus."
**Related:** CSS selector, pseudo-element (::before, ::after), CSS specificity
**Plain:** A style rule that applies to part of a page only in a certain situation, like when the mouse is over it or it is selected.
**Simple:** A shop sign that lights up only when someone walks past.

### pseudo-element (::before, ::after)
**Meaning:** A CSS selector starting with two colons that styles a specific part of an element or inserts generated content, such as ::before, ::after, ::placeholder, ::first-line or ::marker.
**Usage:** "Draw the arrow with an ::after pseudo-element instead of an extra span."
**Related:** pseudo-class (:hover, :focus), CSS selector, generated content
**Plain:** A style rule that targets a piece of an item, like its first line, or adds decoration before or after it without changing the page content.
**Simple:** Like adding a bow to a present without opening the box.

### responsive web design (RWD)
**Meaning:** Building pages whose layout adapts to the viewport using fluid grids, flexible images, relative units and media or container queries, so one codebase works on phones, tablets and desktops.
**Usage:** "The new pricing page isn't responsive, the table overflows on phones."
**Related:** media query (@media), responsive breakpoint (CSS breakpoint), Responsive images (`srcset`/`sizes`), mobile-first
**Plain:** Designing a website so it rearranges itself to look good and work well on any screen, from small phones to large monitors.
**Simple:** Like water taking the shape of whatever glass you pour it into.

### CSS selector
**Meaning:** The pattern before a CSS rule's braces that chooses which elements the rule applies to, built from type, class, ID, attribute, pseudo-class and combinator parts. The same syntax drives querySelector in JavaScript.
**Usage:** "The selector is too specific, target the class instead of chaining four parent elements."
**Related:** CSS specificity, pseudo-class (:hover, :focus), CSS cascade
**Plain:** The part of a style rule that says which items on the page the rule should apply to, such as all buttons or one named box.
**Simple:** Like addressing a note 'to everyone in red shirts' or 'to seat 12'.

### semantic HTML
**Meaning:** Using HTML elements for their meaning (header, nav, main, article, button, label) rather than generic divs and spans. It gives browsers, assistive technology and search engines structure and behaviour for free.
**Usage:** "Swap the clickable div for a button element; semantic HTML gets you keyboard support for free."
**Related:** HTML element (HTML tag), Native semantics first (first rule of ARIA), accessibility, SEO (search engine optimization)
**Plain:** Building web pages with tags that describe what each part is, like 'navigation' or 'article', so tools like screen readers understand the page.
**Simple:** Labelling moving boxes 'kitchen' and 'books' instead of just 'box', so helpers know where each goes.

### CSS specificity
**Meaning:** The weight a browser computes for a selector, counted as IDs, then classes, attributes and pseudo-classes, then element types, to decide which of several matching rules wins. Inline styles and !important override it.
**Usage:** "The override didn't apply because the old rule uses an ID, its specificity is higher."
**Related:** CSS cascade, CSS selector, cascade layers
**Plain:** A scoring system browsers use to decide which style rule wins when several apply to the same item: more precise rules beat more general ones.
**Simple:** A note addressed to you by name beats one addressed to 'everyone in the office'.

### SVG (Scalable Vector Graphics)
**Meaning:** An XML-based vector image format describing shapes, paths and text, which stays sharp at any size. SVG can be inlined in HTML, styled with CSS and scripted, making it common for icons and charts.
**Usage:** "Export the logo as SVG so it stays crisp on high-density screens."
**Related:** HTML (HyperText Markup Language), Canvas API (`<canvas>`), icon font
**Plain:** A picture format that stores drawings as shapes and lines instead of dots, so it stays sharp no matter how big you make it. Scalable Vector Graphics are widely used for icons and logos.
**Simple:** A drawing made from instructions like 'circle here, line there' stays perfect when enlarged, unlike a zoomed photo.

### browser viewport (layout viewport, visual viewport)
**Meaning:** The area of the browser window where the page is rendered. The layout viewport is what CSS lays out against; the visual viewport is the part actually visible, which shrinks with pinch-zoom or an on-screen keyboard.
**Usage:** "The modal is cut off because 100vh ignores the mobile address bar; use dvh units."
**Related:** viewport meta tag, CSS units (px, em, rem, %), responsive web design (RWD)
**Plain:** The part of the browser window where the web page is shown. What you can actually see can be smaller, for example when you zoom in or the keyboard pops up.
**Simple:** Like looking at a big map through a window frame: you only see the part inside the frame.

### viewport meta tag
**Meaning:** The <meta name="viewport"> tag in a page's head that tells mobile browsers to set the layout width to the device width (width=device-width, initial-scale=1) instead of emulating a wide desktop screen.
**Usage:** "The site looks tiny on phones because it's missing the viewport meta tag."
**Related:** browser viewport (layout viewport, visual viewport), meta tag, responsive web design (RWD)
**Plain:** A small line in a web page that tells phones to show the page at their real screen width, instead of shrinking a desktop-sized page.
**Simple:** Like telling a tailor your actual size instead of letting them guess a standard large.

### z-index (stacking order)
**Meaning:** A CSS property that sets the stacking order of positioned elements along the screen's depth axis; higher values appear in front. It only compares elements within the same stacking context.
**Usage:** "z-index: 9999 won't help, the dropdown is inside a parent that creates its own stacking context."
**Related:** CSS positioning (static, relative, absolute, fixed, sticky), stacking context
**Plain:** A style setting that decides which items appear on top when they overlap on a web page.
**Simple:** Like stacking papers on a desk: a higher number means the sheet is placed further up the pile.

### container query (@container)
**Meaning:** A CSS feature that applies styles based on the size or style of an ancestor declared as a query container, instead of the viewport. It lets reusable components adapt to the space they are placed in.
**Usage:** "Use a container query on the card so it switches to a row layout when the sidebar is wide enough."
**Related:** media query (@media), responsive web design (RWD), CSS Grid (grid layout), component
**Plain:** A way to make a part of a web page change its look based on the size of the box it sits in, not the whole screen.
**Simple:** Like a sofa that folds into a chair when placed in a small room and opens fully in a big one.

### CSS reset (normalize.css)
**Meaning:** A stylesheet loaded first to remove or even out browsers' default styles. A hard reset zeros margins, padding and font sizes; normalize.css instead keeps useful defaults and fixes inconsistencies between browsers.
**Usage:** "Pull in a modern CSS reset so headings don't get different margins in every browser."
**Related:** user agent stylesheet, CSS cascade, cross-browser testing, CSS box model
**Plain:** A starter set of style rules that wipes out or evens out each browser's built-in styling so a page looks the same everywhere.
**Simple:** Like priming a wall before painting so old colours don't show through differently in each room.

### CSS transform (translate, rotate, scale)
**Meaning:** The CSS transform property moves, rotates, scales or skews an element visually in 2D or 3D without changing the space it occupies in layout. Transforms are GPU-friendly, so they are preferred for smooth animations.
**Usage:** "Animate transform instead of top and left so the browser doesn't recalculate layout every frame."
**Related:** CSS transition, CSS animation (@keyframes rule), compositing, reflow
**Plain:** A styling instruction that slides, turns, enlarges or tilts an item on a web page without pushing other items around.
**Simple:** Like moving a sticker on a window: the sticker shifts, but the window frame stays put.

### dialog element (`<dialog>`)
**Meaning:** A native HTML element for modal and non-modal dialogs. Calling showModal() opens it in the top layer with a ::backdrop, makes the rest of the page inert and handles Escape to close, giving accessible focus behavior without custom scripts.
**Usage:** "Replace the hand-rolled modal with a dialog element; focus trapping and Escape come for free."
**Related:** Dialog pattern (modal dialog), Popover API, focus trap, top layer
**Plain:** A built-in web page building block for pop-up boxes, such as confirmation windows, that handles keyboard and screen-reader behaviour automatically.
**Simple:** Like a ready-made pop-up card in a greeting card kit, instead of cutting and gluing your own.

### DOCTYPE (standards mode, quirks mode)
**Meaning:** The `<!DOCTYPE html>` declaration at the top of an HTML document tells the browser to render it in standards mode. Without it, browsers fall back to quirks mode, which emulates old, nonstandard layout behaviour.
**Usage:** "The table widths were weird because the template lost its DOCTYPE and the page fell into quirks mode."
**Related:** HTML (HyperText Markup Language), CSS box model, user agent stylesheet, rendering engine
**Plain:** A short line at the start of a web page telling the browser to follow modern rules; leaving it out makes the browser behave in old-fashioned ways.
**Simple:** Like writing "metric" at the top of a recipe so the cook doesn't guess you meant old cups and ounces.

### favicon (site icon)
**Meaning:** A small icon linked from a page's head, shown in browser tabs, bookmarks, history and home-screen shortcuts. Modern sites provide several sizes and formats such as ICO, PNG, SVG and an apple-touch-icon.
**Usage:** "Add an SVG favicon with a dark-mode variant so the tab icon doesn't vanish on dark themes."
**Related:** web app manifest, meta tag, HTML (HyperText Markup Language), PWA
**Plain:** The tiny picture that appears next to a website's name in browser tabs and bookmarks.
**Simple:** Like the small logo sticker on a folder tab that helps you spot the right folder fast.

### HTML entity (character reference)
**Meaning:** A code in HTML that represents a character, written as a named reference such as `&amp;` or `&lt;`, or a numeric one such as `&#169;`. It is used for reserved characters and is part of escaping untrusted output.
**Usage:** "Encode the user's name as HTML entities before inserting it, or a stray < will break the markup."
**Related:** output encoding, XSS, HTML (HyperText Markup Language), Unicode
**Plain:** A short code in a web page that stands for a special character, like a less-than sign, so the browser shows it instead of treating it as code.
**Simple:** Like writing "quote" in a telegram instead of a quotation mark, so the operator doesn't misread it.

### HTML input types (`<input type>`)
**Meaning:** Values of the input element's type attribute, such as text, email, number, date, checkbox, radio, range and file. They select built-in controls, mobile keyboards and validation, reducing custom JavaScript.
**Usage:** "Use type=email and type=tel so phones show the right keyboard."
**Related:** HTML form (`<form>`), form validation (constraint validation), HTML attribute, accessibility
**Plain:** Settings that tell a web form box what kind of answer it expects, like an email, a number or a date, so the browser helps the user enter it.
**Simple:** Like a form with a calendar for dates and tick boxes for yes or no, instead of blank lines everywhere.

### margin collapsing (collapsing margins)
**Meaning:** A CSS rule where vertical margins of adjacent block elements, or of a parent and its first or last child, combine into a single margin equal to the larger one instead of adding up. Flex and grid items do not collapse.
**Usage:** "The gap is 24px, not 40px, because the paragraph margins collapse."
**Related:** CSS box model, block formatting context (BFC), display property (CSS display), CSS Grid (grid layout)
**Plain:** A web page styling rule where the empty space above and below stacked items merges into one gap instead of adding together.
**Simple:** Like two people each asking for a metre of space in a queue; they stand one metre apart, not two.

### mobile-first design
**Meaning:** A design and CSS approach that starts with the layout for small screens and adds enhancements for larger ones using min-width media queries. It keeps the baseline light and prioritizes essential content.
**Usage:** "Write the base styles mobile-first, then add min-width breakpoints for tablet and desktop."
**Related:** responsive web design (RWD), media query (@media), responsive breakpoint (CSS breakpoint), progressive enhancement
**Plain:** Designing a website for phones first, then adding extras for bigger screens like tablets and computers.
**Simple:** Like packing a backpack with essentials first, then adding extras only if you take the bigger suitcase.

### CSS overflow (hidden, auto, scroll)
**Meaning:** The overflow property controls what happens when content is larger than its box: visible lets it spill out, hidden or clip cuts it off, and auto or scroll add scrollbars. Values other than visible and clip also create a new block formatting context.
**Usage:** "The dropdown is clipped because its parent has overflow: hidden."
**Related:** CSS box model, block formatting context (BFC), scroll snap, CSS positioning (static, relative, absolute, fixed, sticky)
**Plain:** A style setting that decides what happens when content is too big for its box: spill out, get cut off, or become scrollable.
**Simple:** Like a too-full drawer: let things stick out, trim them off, or add a sliding extension.

### viewport units (vw, vh, dvh)
**Meaning:** CSS length units relative to the viewport: 1vw is 1% of its width and 1vh 1% of its height. Newer dynamic (dvh), small (svh) and large (lvh) units handle mobile browser toolbars that resize the viewport.
**Usage:** "Use 100dvh for the full-screen hero; 100vh jumps when the mobile address bar hides."
**Related:** CSS units (px, em, rem, %), browser viewport (layout viewport, visual viewport), clamp(), responsive web design (RWD)
**Plain:** Measurements for web page sizes based on a percentage of the visible screen area, so items scale with the window.
**Simple:** Like saying "half the window wide" instead of "30 centimetres" when hanging a curtain.

### web font (@font-face)
**Meaning:** A font file, usually WOFF2, downloaded by the browser and declared with the CSS @font-face rule. Loading strategy, font-display and subsetting affect performance and flashes of invisible or unstyled text.
**Usage:** "Self-host the web font as WOFF2 with font-display: swap so text shows immediately."
**Related:** FOIT / FOUT, web performance, CSS (Cascading Style Sheets), preload
**Plain:** A typeface that a website sends to your browser so text looks the same for everyone, even if the font isn't installed.
**Simple:** Like a restaurant bringing its own plates to a catering event so the dishes look exactly as planned.

### :has() selector (parent selector)
**Meaning:** A CSS relational pseudo-class that matches an element if it contains, or is followed by, elements matching the given selector, such as form:has(:invalid). It allows styling a parent or earlier sibling based on its content, previously possible only with JavaScript.
**Usage:** "Use .card:has(img) to give cards with images a different layout, no extra class needed."
**Related:** CSS selector, pseudo-class (:hover, :focus), CSS specificity, container query
**Plain:** A style rule that picks an item on a web page based on what is inside it, like styling a box only if it holds a picture.
**Simple:** Like a rule saying "put a red sticker on any box that contains glass", checked by looking inside.

### block formatting context (BFC)
**Meaning:** A CSS layout region where block boxes are laid out independently of the outside: it contains its floats and its margins do not collapse with children. Created by display: flow-root, overflow other than visible, flex or grid items, and others.
**Usage:** "Give the wrapper display: flow-root to start a new BFC so it wraps the floated image."
**Related:** margin collapsing, float, CSS overflow, display property (CSS display)
**Plain:** A self-contained area of a web page where the layout inside does not leak out or get affected by things around it.
**Simple:** Like a fenced garden plot: what grows inside stays inside and the neighbours' plants don't creep in.

### cascade layers (@layer)
**Meaning:** A CSS feature that groups rules into named layers with an explicit priority order, so layer order decides conflicts before specificity does. It helps manage resets, frameworks and component styles without specificity battles.
**Usage:** "Put the framework in a lower @layer so our overrides win without !important."
**Related:** CSS cascade, CSS specificity, CSS reset, CSS nesting
**Plain:** A way of sorting a website's style rules into ranked groups, so you control which group wins when rules disagree.
**Simple:** Like stacking transparent sheets in a set order; the top sheet's drawings always show over the ones below.

### clamp() (fluid typography)
**Meaning:** A CSS function, clamp(min, preferred, max), that returns the preferred value but never below the minimum or above the maximum. Combined with viewport units it creates sizes that scale smoothly between limits, often for font sizes.
**Usage:** "Set font-size: clamp(1rem, 2.5vw, 2rem) so the heading grows with the screen but never gets silly."
**Related:** viewport units, CSS units (px, em, rem, %), responsive web design (RWD), media query (@media)
**Plain:** A style setting that lets a size, such as text size, grow or shrink with the screen but stay within a smallest and largest limit.
**Simple:** Like a thermostat set to follow the weather but never go below 18 or above 24 degrees.

### CSS nesting
**Meaning:** Native CSS syntax for writing rules inside other rules, using & to refer to the parent selector, much like preprocessors such as Sass. It is supported in modern browsers without a build step.
**Usage:** "With native CSS nesting we can drop Sass for this project."
**Related:** CSS selector, Sass, CSS specificity, cascade layers
**Plain:** Writing style rules inside other style rules so related styling is grouped together, like an outline.
**Simple:** Like writing a shopping list with sub-items: "Fruit: apples, pears" instead of repeating "fruit" each line.

### details and summary (disclosure element)
**Meaning:** The HTML `<details>` element creates a native collapsible section whose visible label is its `<summary>`; clicking it toggles the open attribute. It is keyboard-accessible without JavaScript and is used for FAQs and accordions.
**Usage:** "Build the FAQ with details and summary; it's accessible and works with JavaScript off."
**Related:** semantic HTML, accordion, dialog element, accessibility
**Plain:** A built-in web page piece that shows a heading you can click to reveal or hide more text underneath.
**Simple:** Like a folded note with a title on the outside; unfold it to read the rest.

### CSS float
**Meaning:** The float property moves an element to the left or right of its container so inline content such as text wraps around it. Once the main tool for page layouts, it is now mostly used for wrapping text around images.
**Usage:** "We only use float for images in articles now; the layout itself is grid."
**Related:** block formatting context (BFC), clearfix, CSS Grid (grid layout), flexbox
**Plain:** A style setting that pushes an item, like a picture, to one side so text flows around it.
**Simple:** Like a photo in a magazine placed on the left with the article text wrapping around its edge.

### Popover API (popover attribute)
**Meaning:** A web platform feature where adding the popover attribute to an element turns it into a popover shown in the top layer, toggled by popovertarget buttons or JavaScript, with built-in light dismiss and focus handling.
**Usage:** "Use the Popover API for the menu; it renders above everything and closes on outside click."
**Related:** dialog element, top layer, tooltip, CSS anchor positioning
**Plain:** A built-in way to make small pop-up boxes, like menus, that appear on top of the page and close when you click elsewhere.
**Simple:** Like a sticky note you lift up to read and that falls back when you look away.

### CSS scroll snap
**Meaning:** CSS properties such as scroll-snap-type and scroll-snap-align that make a scroll container settle on defined positions, for example aligning each slide of a carousel, without JavaScript.
**Usage:** "Add scroll snap to the carousel so each swipe lands exactly on a card."
**Related:** CSS overflow, carousel, touch scrolling, CSS (Cascading Style Sheets)
**Plain:** A styling feature that makes scrolling stop neatly at set points, so each picture or section lines up perfectly.
**Simple:** Like a drawer that clicks into place at each position instead of stopping anywhere.

### user agent stylesheet (browser default styles)
**Meaning:** The built-in stylesheet a browser applies to HTML before any author styles, giving defaults such as heading sizes, list bullets and body margins. Author CSS overrides it, and CSS resets neutralize it.
**Usage:** "That 8px margin on body comes from the user agent stylesheet, not our CSS."
**Related:** CSS reset, CSS cascade, CSS specificity, browser
**Plain:** The basic look a browser gives every web page on its own, like big headings and bulleted lists, before the site adds its own styling.
**Simple:** Like the default settings on a new phone before you choose your own wallpaper and ringtone.

### vendor prefix (-webkit-, -moz-)
**Meaning:** A browser-specific prefix on CSS properties or JavaScript APIs, such as -webkit- or -moz-, once used to ship experimental features. Browsers now prefer feature flags, and tools like Autoprefixer add any still-needed prefixes.
**Usage:** "Autoprefixer adds the -webkit- version for the older Safari we still support."
**Related:** Autoprefixer, browser compatibility, cross-browser testing, PostCSS
**Plain:** A short label put in front of a style setting so it only works in one browser's version of a feature, used while features were experimental.
**Simple:** Like a brand-specific adapter plug you needed before everyone agreed on one standard socket.

### void element (self-closing tag)
**Meaning:** An HTML element that cannot have content or a closing tag, such as img, br, input, meta and link. In HTML a trailing slash like `<br />` is allowed but ignored.
**Usage:** "input is a void element, so don't write a closing input tag."
**Related:** HTML element (HTML tag), HTML attribute, HTML (HyperText Markup Language), semantic HTML
**Plain:** A web page building block that stands alone and holds nothing inside it, such as a line break or an image.
**Simple:** Like a road sign: one post that says everything, with nothing between a start and an end.

### flexbox (CSS flexible box layout, display: flex)
**Meaning:** A CSS layout mode that arranges children along one axis, row or column, and distributes free space with properties such as justify-content, align-items, gap and flex-grow. It suits one-dimensional layouts; CSS Grid handles rows and columns together.
**Usage:** "Make the toolbar a flexbox with gap and push the logout button right with margin-left auto."
**Related:** CSS Grid, display property, CSS box model, subgrid
**Plain:** A way to line up items on a web page in one row or column and share out the leftover space between them.
**Simple:** People on a park bench who shuffle along so the spare space between them is shared evenly.

### CSS anchor positioning (anchor-name, position-anchor)
**Meaning:** CSS that places a positioned element relative to another element, the anchor, and can try fallback positions when it would overflow the viewport. It replaces much of the JavaScript once needed for tooltips, menus and popovers.
**Usage:** "Drop the positioning library, anchor positioning flips the menu above the button when there is no room below."
**Related:** Popover API, CSS positioning, tooltip, dialog element
**Plain:** A way to pin one thing on a page, such as a menu, to another, such as its button.
**Simple:** A price tag tied to a vase: move the vase and the tag comes along.

### scroll-driven animation (scroll timeline, view timeline)
**Meaning:** A CSS or Web Animations effect whose progress follows scroll position instead of time, through animation-timeline with scroll() or view(). It can run without scroll event handlers, which keeps the main thread free.
**Usage:** "Use a scroll-driven animation for the reading progress bar instead of listening to scroll events."
**Related:** CSS animation, Web Animations API, IntersectionObserver, reduced motion
**Plain:** Movement on a page that advances as you scroll and stops when you stop.
**Simple:** A flip book: the picture only moves while your thumb turns the pages.

### subgrid (CSS subgrid)
**Meaning:** A CSS Grid value that lets a nested grid adopt the row or column tracks of its parent grid. Contents of separate cards can then align with each other without fixed heights.
**Usage:** "Use subgrid so the card titles, text and buttons line up across the whole row."
**Related:** CSS Grid, flexbox, container query
**Plain:** A way for boxes inside boxes on a page to follow the same lines as the outer layout.
**Simple:** Several forms printed on the same ruled paper, so every signature line sits at the same height.

### :is() and :where() (selector list pseudo-classes)
**Meaning:** CSS pseudo-classes that match an element if any selector in their list matches, which shortens repetitive rules. They differ in specificity: :is() takes that of its most specific argument, :where() always counts as zero.
**Usage:** "Write the library defaults with :where() so any app class can override them."
**Related:** CSS specificity, pseudo-class, :has() selector, CSS selector
**Plain:** Shorthand for giving several kinds of page elements the same styling rule.
**Simple:** One sign saying "dogs, cats and rabbits on a lead" instead of three separate signs.

### @scope rule (scoped styles)
**Meaning:** A CSS at-rule that limits selectors to a part of the document, from a root element down to an optional lower boundary. It reduces style leaks without naming conventions or a build step.
**Usage:** "Use @scope with the slot as the lower limit so card styles stop before the embedded content."
**Related:** cascade layers, CSS Modules, BEM, Shadow DOM
**Plain:** A rule that makes styling apply only inside one section of a page.
**Simple:** House rules that apply from the front door to the garden gate, and nowhere else.

### @property (registered custom property)
**Meaning:** A CSS at-rule that registers a custom property with a type, an initial value and an inheritance setting. Because the browser then knows the type, it can animate the value and reject invalid ones.
**Usage:** "The gradient angle won't animate until you register it with @property as an angle."
**Related:** CSS custom properties, CSS animation, CSS transition
**Plain:** A way to tell the browser what kind of value a named style setting holds, such as a color or an angle.
**Simple:** Labelling a jar "sugar, grams" so nobody pours in milk.

### @starting-style (entry transition)
**Meaning:** A CSS at-rule that defines the values an element transitions from when it first appears, for example when display changes from none. Without it, a newly shown element jumps straight to its final style.
**Usage:** "Add @starting-style with opacity 0 so the dialog fades in when it opens."
**Related:** CSS transition, dialog element, Popover API, display property
**Plain:** A setting that says how something should look just before it appears, so it can appear smoothly.
**Simple:** A dancer who first takes a pose offstage and then glides into view.

### OKLCH color (oklch())
**Meaning:** A CSS color notation that describes a color by perceived lightness, chroma and hue. Equal lightness steps look roughly equal across hues, which makes palettes and theme variants more predictable than with HSL.
**Usage:** "Define the palette in oklch() so all the 600 shades have the same visual weight."
**Related:** design tokens, contrast ratio, CSS custom properties, color-mix()
**Plain:** A way of writing colors by how light, how vivid and which tint they look to the eye.
**Simple:** Paint cards sorted by how bright they look to you, not by which pigments were mixed.

### color-mix() (CSS color mixing)
**Meaning:** A CSS function that blends two colors in a chosen color space, such as 20% white into the brand color. It can derive hover, border and tint colors from one variable without a preprocessor.
**Usage:** "Generate the hover color with color-mix() from the brand variable instead of hardcoding it."
**Related:** OKLCH color, CSS custom properties, CSS preprocessor, design tokens
**Plain:** A way to make a new color on a web page by blending two others.
**Simple:** Stirring a spoon of cream into coffee to get exactly the brown you want.

### prefers-color-scheme (dark mode media query)
**Meaning:** A CSS media feature that reports whether the user has asked for a light or dark appearance. Together with the color-scheme property, which also themes scrollbars and form controls, it lets a site follow the system setting.
**Usage:** "Default to prefers-color-scheme, then let the toggle override it and store the choice."
**Related:** media query, CSS custom properties, design tokens
**Plain:** How a website finds out whether you prefer light or dark screens.
**Simple:** A waiter who already knows if you take still or sparkling water.

### CSS aspect-ratio (aspect-ratio property)
**Meaning:** A CSS property that keeps a preferred width-to-height ratio for a box, such as 16 / 9. Reserving the space before media arrives helps prevent layout shift.
**Usage:** "Set aspect-ratio on the video wrapper so the text below doesn't jump."
**Related:** CLS, responsive images, object-fit, CSS box model
**Plain:** A setting that keeps a box on a page in the same shape at any size.
**Simple:** A picture frame that grows and shrinks but always stays the same shape.

### object-fit (cover, contain)
**Meaning:** A CSS property that controls how an image or video fills its box when their proportions differ. The value cover crops to fill the box, contain shows everything and may leave empty bands.
**Usage:** "Avatars look squashed, add object-fit: cover."
**Related:** aspect-ratio, responsive images, CSS overflow
**Plain:** A setting that decides whether a picture is cropped or shrunk to fit its frame.
**Simple:** Putting a wide photo in a square frame: trim the sides, or leave blank strips.

### text truncation (text-overflow: ellipsis, line clamp)
**Meaning:** Cutting text that does not fit and showing an ellipsis, with text-overflow for one line or line-clamp for several. Hidden text needs another way to be read, and flex children often need min-width: 0 before it works.
**Usage:** "Clamp the description to two lines and show the full text on the detail page."
**Related:** CSS overflow, flexbox, tooltip, responsive web design
**Plain:** Shortening long text on a page with three dots at the end.
**Simple:** A newspaper teaser that stops mid-story and sends you to page five.
