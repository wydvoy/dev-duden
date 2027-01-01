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

### head and body
**Meaning:** The two main parts of an HTML document. The head holds information about the page, such as title, character set, metadata and stylesheet links. The body holds the content that is actually displayed.
**Usage:** "The meta description goes in the head, you've put it in the body."
**Related:** meta tag, title element, HTML, DOM
**Plain:** One part of a web page's code describes the page, and the other is what you see on screen.
**Simple:** A parcel: the label on the outside says what it is, and the contents are inside the box.

### div and span
**Meaning:** Generic HTML containers without any meaning of their own. A div is a block that starts on a new line by default, and a span sits inside a line of text. Use a semantic element such as button or nav when one fits.
**Usage:** "That clickable div should be a button, keyboard users can't reach it."
**Related:** semantic HTML, block element, inline element, id and class attributes
**Plain:** They are plain boxes for grouping things on a page so they can be styled. One holds whole sections, the other a few words.
**Simple:** A div is a storage box for a pile of things; a span is a highlighter over a few words.

### heading tags (h1 to h6)
**Meaning:** Elements for titles at six levels that give a page its outline. Screen reader users jump between them and search engines read them, so pick the level by structure, not by text size, and avoid skipping levels.
**Usage:** "Don't use an h4 just because it looks smaller, style the h2 instead."
**Related:** semantic HTML, accessibility, screen reader, SEO
**Plain:** These mark titles and subtitles on a page, from the most important (h1) to the least (h6).
**Simple:** A book's title, chapter names and section names, which let you find your place without reading everything.

### id and class attributes
**Meaning:** Attributes used to target elements from CSS and JavaScript. An id must be unique within the page and can be linked to with a hash in the URL, while a class can be shared by many elements and an element can have several.
**Usage:** "Two inputs have the same id, so the label only focuses the first one."
**Related:** CSS selector, querySelector, specificity, anchor link
**Plain:** These are name tags for parts of a page. An id names one single thing, a class names a group.
**Simple:** A student number belongs to one pupil; "member of the choir" fits many of them.

### img tag
**Meaning:** The HTML element that shows an image from the address in its src attribute. The alt text describes it for screen readers or when loading fails, and setting width and height lets the browser reserve space and avoid layout shift.
**Usage:** "Add width and height to the img tag so the text doesn't jump when the photo arrives."
**Related:** alt text, lazy loading, srcset, layout shift
**Plain:** This is the instruction that puts a picture on a web page. It should include a short description for people who can't see it.
**Simple:** A picture frame on the wall with a caption card, so people know what hangs there even before it arrives.

### video and audio tags
**Meaning:** HTML elements that play media natively, with optional built-in controls and several source formats to choose from. Browsers usually block autoplay with sound, and captions are added with the track element.
**Usage:** "The video tag needs muted and playsinline or it won't autoplay on phones."
**Related:** autoplay, codec, captions, HTML5
**Plain:** These let a web page play films and sound directly, with no extra program needed.
**Simple:** A TV and a radio built into the page itself, with their own play and volume buttons.

### picture element
**Meaning:** An HTML wrapper around several source elements and one img, from which the browser picks by media query or supported format. It is used to crop differently for small screens or to offer AVIF or WebP with a fallback.
**Usage:** "Use picture so phones get the tall crop and old browsers still get a JPEG."
**Related:** responsive images, srcset, WebP, media query
**Plain:** You give the browser several versions of a picture, and it chooses the one that suits your screen.
**Simple:** A shop offering the same shirt in several sizes and letting you take the one that fits.

### source order (DOM order)
**Meaning:** The sequence in which elements appear in the HTML. Screen readers and the Tab key generally follow it, even if CSS moves things visually, so the code order should match the reading order.
**Usage:** "Tabbing jumps all over because the source order doesn't match what we show with flex order."
**Related:** DOM, tabindex, order property, accessibility
**Plain:** The order things are written in the code is the order many users hear and move through them.
**Simple:** A recipe read aloud goes in written order, even if the pictures on the page are arranged differently.

### nested elements (parent, child, sibling)
**Meaning:** HTML elements placed inside one another, forming a tree. The outer element is the parent, those directly inside are its children, and elements sharing a parent are siblings. CSS selectors and DOM methods rely on these relations.
**Usage:** "The click handler is on the parent, so clicks on any child reach it."
**Related:** DOM tree, child, descendant and sibling combinators, event delegation, HTML
**Plain:** Parts of a page sit inside other parts. Family words describe who is inside whom.
**Simple:** A box inside a box: the outer one is the parent, and two small boxes side by side in it are siblings.

### HTML table
**Meaning:** The table element with rows and cells for data that has both rows and columns. Header cells (th) and a caption help screen readers explain each value. Tables should not be used to arrange a page's layout.
**Usage:** "This is tabular data, use a real table with th cells instead of stacked divs."
**Related:** semantic HTML, accessibility, CSS grid, data grid
**Plain:** A table shows information in rows and columns, like a spreadsheet, on a web page.
**Simple:** A train timetable: stations down the side, departure times across, each box meaning something because of both.

### ordered and unordered lists (ul, ol)
**Meaning:** HTML lists for related items: ol for sequences where order matters, numbered by default, and ul for items without order, bulleted by default. Both contain li elements, and screen readers announce how many there are.
**Usage:** "The nav links should be a ul, then screen readers know there are five of them."
**Related:** li element, semantic HTML, ::marker and counters, nav element
**Plain:** These make numbered lists and bullet point lists on a web page.
**Simple:** Cooking steps need numbers because order matters; a shopping list is fine with dots.

### button element
**Meaning:** The native clickable control, which works with mouse, touch and keyboard without extra code. Inside a form its default type is submit, so buttons meant for other actions need type="button".
**Usage:** "The page reloads when you open the menu because that button is missing type button."
**Related:** form, button and link, accessibility, click event
**Plain:** It is the real button of the web. Inside a form, pressing it sends the form unless told otherwise.
**Simple:** A doorbell that is wired to the front desk by default: if you want it to do something else, you have to say so.

### button and link
**Meaning:** A link (a with href) goes somewhere and can be opened in a new tab or copied. A button performs an action on the page, such as saving or opening a dialog. Styling may make them look alike, but the element should match the behavior.
**Usage:** "This goes to another page, so make it a link styled as a button, not a button with an onclick."
**Related:** button element, anchor element, semantic HTML, client-side routing
**Plain:** Links take you to another place. Buttons do something right where you are.
**Simple:** A road sign leads you somewhere; a light switch changes something in the room you're in.

### placeholder attribute
**Meaning:** A short gray hint shown inside an empty input or textarea that disappears once the user types. It is not a substitute for a label, and its light color is often hard to read.
**Usage:** "Keep a visible label and use the placeholder only for a format example."
**Related:** label element, form, accessibility, ::placeholder and ::selection
**Plain:** The faint example words inside an empty box, which vanish when you start typing.
**Simple:** Pencil lettering on a form that says "e.g. 12 May", gone as soon as you write over it.

### autocomplete attribute (autofill)
**Meaning:** An HTML attribute that tells browsers and password managers what a field expects, such as email, street-address, current-password or one-time-code, so they can fill in the right saved data.
**Usage:** "Add autocomplete new-password so the browser offers to generate one."
**Related:** form, password manager, inputmode attribute, Credential Management API
**Plain:** It labels a form box so your browser knows what to fill in for you, such as your address.
**Simple:** Labeled drawers let a helper put the right thing in each one without asking.

### inputmode attribute
**Meaning:** A hint that tells touch devices which on-screen keyboard to show for a field, such as numeric, decimal, email or tel. It changes only the keyboard, not the validation or the input type.
**Usage:** "Use inputmode numeric for the code field, type number adds spinner arrows we don't want."
**Related:** input type, virtual keyboard, autocomplete attribute (autofill), form validation
**Plain:** On a phone it decides whether you get a number pad or a letter keyboard when you tap a box.
**Simple:** A counter clerk handing you a number pad for your PIN instead of a full typewriter.

### required and pattern attributes
**Meaning:** Built-in form checks. required blocks submission while a field is empty, and pattern demands that a non-empty value match a regular expression. The browser shows a message, but the server must check again because these are easy to bypass.
**Usage:** "Just put required and a pattern on the postcode field before we add any validation library."
**Related:** constraint validation, form validation, regular expression, input type
**Plain:** The browser can refuse to send a form if a box is empty or filled in the wrong shape.
**Simple:** A form slot that won't accept the sheet until the date box has something that looks like a date.

### textarea
**Meaning:** The form element for multi-line plain text, such as comments or messages. Users can often resize it, its current text is read through the value property, and CSS controls its size and resizing.
**Usage:** "Swap the input for a textarea, people are writing whole paragraphs in that field."
**Related:** input element, form, placeholder attribute, maxlength
**Plain:** It is the bigger typing box on a website where you can write several lines.
**Simple:** The difference between the name line on a form and the large comments box at the bottom.

### hidden input
**Meaning:** A form field of type hidden that isn't shown but is sent with the form, for example a record ID or CSRF token. Users can see and edit it in developer tools, so the server must not trust it.
**Usage:** "Don't put the price in a hidden input, anyone can change it before submitting."
**Related:** form, CSRF token, server-side validation, DevTools
**Plain:** Some form values travel along without being shown. A curious person can still change them.
**Simple:** A note tucked inside an envelope: not visible outside, but the sender can rewrite it before sealing.

### hidden attribute
**Meaning:** A global HTML attribute that marks an element as not currently relevant, so browsers don't show it and screen readers skip it. A CSS display rule on the element can override it by accident.
**Usage:** "The panel shows even with hidden set, our display flex rule is overriding it."
**Related:** opacity, visibility and display none, global attributes (title, hidden, draggable), accessibility, inert
**Plain:** Adding this to part of a page makes it disappear, both from view and from reading aloud tools.
**Simple:** Putting a sign in a drawer: nobody sees it until you take it out again.

### target _blank
**Meaning:** A link or form setting, target="_blank", that opens the result in a new tab. Modern browsers cut the new page's access to the opener by default, and rel="noopener" states this explicitly for older ones.
**Usage:** "Only use target _blank for the help link, so people don't lose their half-filled form."
**Related:** anchor element, rel noopener, tab and window (browsing context), button and link
**Plain:** It makes a link open in a new tab, so the page you were on stays open.
**Simple:** Opening a second magazine beside the first instead of putting the first one away.

### global attributes (title, hidden, draggable)
**Meaning:** Attributes that can be put on any HTML element, such as class, id, lang, title, hidden, tabindex and draggable. title shows a tooltip that touch and keyboard users often never see, so it shouldn't carry essential information.
**Usage:** "lang is a global attribute, so you can mark just that one French quote."
**Related:** hidden attribute, id and class attributes, tabindex, Drag and Drop API
**Plain:** Some settings work on every part of a web page, such as giving it a name or hiding it.
**Simple:** Like a sticky label: it can go on a jar, a box or a folder alike.

### HTML comment
**Meaning:** Text between <!-- and --> that the browser doesn't display. It is still sent to every visitor, so it must not contain passwords, internal addresses or private notes.
**Usage:** "Someone left a test login in an HTML comment, remove it and change the password."
**Related:** view source and inspect element, minification, information disclosure, HTML
**Plain:** A note inside a page's code that you don't see on screen, but anyone can read by looking at the code.
**Simple:** Writing on the back of a postcard: not on the picture side, but whoever holds it can turn it over.

### HTML validator (W3C validator)
**Meaning:** A tool that checks markup against the HTML standard and reports problems such as unclosed elements, duplicate IDs or elements in forbidden places. The W3C offers a free online one. Browsers often hide these errors by repairing them.
**Usage:** "Run the page through the validator, I bet there's a stray closing div."
**Related:** parsing (HTML parser), linter, HTML, accessibility audit
**Plain:** It reads a web page's code and lists the places where the rules of the language were broken.
**Simple:** A spelling checker for page code, catching mistakes your reader might have silently guessed around.

### view source and inspect element
**Meaning:** View source shows the HTML as the server sent it. Inspect element in developer tools shows the live DOM after parsing and JavaScript changes, with applied styles. Comparing them shows whether content was rendered on the server or added in the browser.
**Usage:** "View source is nearly empty, everything you see in the inspector is added by JavaScript."
**Related:** DevTools, DOM, client-side rendering, server-side rendering (SSR)
**Plain:** One shows the page's original code, the other shows the page as it is right now, after changes.
**Simple:** The original building plan versus walking through the house after the owners have moved walls.

### character encoding (meta charset UTF-8)
**Meaning:** The rule for turning a page's bytes into characters. Web pages should declare UTF-8 early in the head with meta charset="utf-8" and in the Content-Type header, and save files in that encoding.
**Usage:** "Add meta charset UTF-8 as the first thing in the head, the umlauts are broken."
**Related:** UTF-8, mojibake (broken characters), Content-Type header (MIME type), Unicode
**Plain:** Computers store letters as numbers. The page has to say which number system it used, so letters show correctly.
**Simple:** A secret code sheet: the reader needs the same sheet as the writer to get the right letters.

### mojibake (broken characters)
**Meaning:** Garbled text that appears when bytes are decoded with the wrong character encoding, such as Ã© instead of é. On websites it usually comes from a mismatch between files, database, headers and the declared charset.
**Usage:** "The product names are mojibake since the import, something read UTF-8 as Latin-1."
**Related:** character encoding (meta charset UTF-8), UTF-8, Content-Type header (MIME type), database collation
**Plain:** Strange symbols in place of normal letters, because the text was read with the wrong letter system.
**Simple:** Reading a message with the wrong decoder ring: the marks are all there, but they spell nonsense.

### deprecated HTML tags (font, center, marquee)
**Meaning:** Old elements such as font, center and marquee that the standard marks as obsolete. Browsers still display many of them for old pages, but styling and movement belong in CSS.
**Usage:** "The email template generator still outputs font tags, don't copy that into the site."
**Related:** semantic HTML, CSS, legacy code, HTML validator (W3C validator)
**Plain:** Outdated pieces of web page code that may still work but shouldn't be used anymore.
**Simple:** An old road that is still drivable, though everyone has been told to use the new one.

### HTML5
**Meaning:** The name for the generation of HTML that added semantic elements, native video and audio, canvas and new form inputs, often used loosely for related browser APIs too. HTML is now maintained as a Living Standard without version numbers.
**Usage:** "It's all HTML5 video now, no browser plugin needed."
**Related:** semantic HTML, canvas, video and audio tags, WHATWG and W3C
**Plain:** The modern form of the language web pages are written in. It can play media and draw graphics by itself.
**Simple:** Like a phone that gained a camera and music player, so you stopped carrying separate gadgets.

### external stylesheet (link rel=stylesheet)
**Meaning:** A separate CSS file loaded with a link element in the head. Many pages can share it and the browser can cache it, but it delays first rendering until it has downloaded.
**Usage:** "Move those styles into the external stylesheet so the next page loads them from cache."
**Related:** CSS, render-blocking resource, browser cache, critical CSS
**Plain:** The look of a site is kept in its own file that all pages point to. Change it once and every page changes.
**Simple:** One dress code pinned up for the whole company instead of writing it into each person's contract.

### inline style (style attribute)
**Meaning:** CSS written directly on one element in its style attribute. It beats normal stylesheet rules, can't use pseudo-classes or media queries and is hard to maintain, though it suits values calculated at runtime.
**Usage:** "The inline style wins over your class, that's why the color won't change."
**Related:** specificity, CSS declaration (property and value), !important, external stylesheet (link rel=stylesheet)
**Plain:** A style instruction stuck to a single item on the page instead of kept in the shared style file.
**Simple:** A sticky note on one chair saying "red", overriding the rule that all chairs are blue.

### !important
**Meaning:** A flag on a CSS declaration that lets it beat normal declarations regardless of selector specificity. Overriding it needs another !important with equal or higher priority, so overuse makes stylesheets hard to change.
**Usage:** "Please don't fix it with !important, find out which selector is winning."
**Related:** specificity, cascade, cascade layers, specificity war
**Plain:** It tells the browser that this style instruction must win. Use it too much and nothing can be changed cleanly.
**Simple:** Shouting in a meeting works once; when everyone shouts, nobody is heard.

### CSS inheritance (inherit, initial, unset)
**Meaning:** Some properties, such as color and font, pass from an element to its children, while others, such as margin and border, don't. inherit forces passing on, initial sets the property's default, and unset picks whichever applies naturally.
**Usage:** "Buttons don't pick up our font by default, set font inherit on them."
**Related:** cascade, computed value, :root, CSS declaration (property and value)
**Plain:** Parts inside other parts often copy settings such as text color from the outer one.
**Simple:** Children often take the family surname without being told, but not their parents' shoe size.

### CSS declaration (property and value)
**Meaning:** A single style instruction made of a property and a value, such as color: red. Declarations sit in a rule's braces separated by semicolons, and the browser silently ignores any it can't understand.
**Usage:** "That declaration is crossed out in DevTools, so either it's invalid or something overrides it."
**Related:** CSS rule, CSS selector, cascade, DevTools
**Plain:** One line of styling that says what to change and what to change it to.
**Simple:** An order slip line: "paint color: green".

### margin and padding
**Meaning:** Padding is space inside an element's border, around its content, and takes the element's background. Margin is transparent space outside the border that separates it from neighbors. Vertical margins between blocks can collapse into one.
**Usage:** "Make the button's click area bigger with padding, margin won't help there."
**Related:** box model, border-radius, box-sizing (border-box), margin collapse
**Plain:** One is the breathing room inside a box, the other is the distance between that box and the next.
**Simple:** In a framed photo, the white mat inside the frame is padding; the wall between two frames is margin.

### box-sizing (border-box)
**Meaning:** A CSS property that decides what width and height include. With the default content-box, padding and border are added on top. With border-box they are included, so sizes are easier to predict.
**Usage:** "The input sticks out of the card because it isn't border-box."
**Related:** box model, margin and padding, CSS border and outline, CSS reset
**Plain:** It decides whether a box's stated size includes its inner space and edge or only its contents.
**Simple:** A suitcase size limit that counts the handles and wheels, instead of only the packing space.

### CSS border and outline
**Meaning:** A border is part of the box and takes up space, affecting layout. An outline is drawn outside the border without taking space. Outlines are the usual focus indicator and shouldn't be removed without a visible replacement.
**Usage:** "Use an outline on hover, a border makes everything shift by two pixels."
**Related:** box model, :focus-visible, box-shadow (drop shadow), border-radius
**Plain:** Both draw a line around something. One makes the box bigger, the other is just drawn over the surroundings.
**Simple:** A wooden picture frame takes wall space; a chalk ring drawn around it moves nothing.

### border-radius
**Meaning:** The CSS property that rounds an element's corners. Each corner can have its own value, and 50% turns a square element into a circle. It also rounds the background and shadow.
**Usage:** "Set border-radius to 50% and the avatar is a circle."
**Related:** box model, CSS border and outline, box-shadow (drop shadow), design token
**Plain:** It softens the sharp corners of boxes, buttons and pictures on a page.
**Simple:** Trimming the corners of a card with scissors: a little for soft edges, a lot for a round badge.

### box-shadow (drop shadow)
**Meaning:** A CSS property that draws one or more shadows around an element's box, set by offset, blur, spread and color. It is used to suggest depth, and inset puts the shadow inside.
**Usage:** "Add a subtle box-shadow so the card looks lifted off the background."
**Related:** CSS filter and backdrop-filter, border-radius, elevation, CSS border and outline
**Plain:** It adds a shadow around a box so it seems to float above the page.
**Simple:** A sheet of paper held just above a table casts a soft shadow, and the higher it is, the softer it looks.

### CSS gradient (linear-gradient)
**Meaning:** An image that CSS generates as a smooth transition between colors, along a line (linear), outward from a point (radial) or around it (conic). It is used wherever a background image is allowed and needs no download.
**Usage:** "That hero background is just a linear-gradient, no need to export a PNG."
**Related:** CSS background (background-size: cover), color stop, hex color and RGB (HSL), mask
**Plain:** The browser paints one color fading into another on its own, without a picture file.
**Simple:** The evening sky, orange at the bottom slowly turning into blue at the top.

### CSS background (background-size: cover)
**Meaning:** The properties that paint a color, gradient or image behind an element's content. background-size: cover scales the image to fill the whole box, cropping the excess, while contain shows all of it and may leave gaps.
**Usage:** "Use cover with background-position center so faces aren't cut off on narrow screens."
**Related:** object-fit, CSS gradient (linear-gradient), aspect ratio, responsive design
**Plain:** What sits behind the text of a box, such as a color or photo. "Cover" stretches the photo until no gap is left.
**Simple:** Wallpaper big enough to cover the wall, with the spare edges trimmed off.

### opacity, visibility and display none
**Meaning:** Three ways to hide. opacity: 0 makes an element see-through but it keeps its space and stays clickable and readable by screen readers. visibility: hidden keeps space but disables interaction. display: none removes it from layout and accessibility.
**Usage:** "The menu is invisible but still catches clicks, you only set opacity to zero."
**Related:** hidden attribute, pointer-events: none, accessibility tree, CSS transition
**Plain:** You can make something see-through, make it invisible while its gap remains, or take it away completely.
**Simple:** A glass vase you can bump into, an empty reserved seat, and a chair carried out of the room.

### justify-content and align-items
**Meaning:** Flexbox and grid alignment properties. In flexbox, justify-content distributes items along the main axis and align-items positions them across it, so changing flex-direction swaps which is horizontal. In grid, justify-content positions the tracks and align-items aligns items vertically.
**Usage:** "It's a column layout, so align-items centers horizontally here, not justify-content."
**Related:** flexbox, CSS grid, flex-direction, centering a div
**Plain:** Two settings that say where things sit inside a row or column: spread along it, and lined up across it.
**Simple:** Books on a shelf: one setting spaces them left to right, the other decides whether they stand at top or bottom.

### flex-grow, flex-shrink and flex-basis
**Meaning:** The three parts of the flex shorthand. flex-basis is an item's starting size, flex-grow sets its share of leftover space and flex-shrink how much it gives up when space is short.
**Usage:** "Give the sidebar flex 0 0 240px so it never grows or shrinks."
**Related:** flexbox, flex-wrap, min-width: auto (flex item overflow), gap (row-gap, column-gap)
**Plain:** These say how big an item starts, and how it stretches or squeezes when the row has more or less room.
**Simple:** Friends on a bench: each takes their usual spot, then spreads out or squeezes in by different amounts.

### flex-wrap
**Meaning:** A flexbox property that controls whether items must stay on one line or may move to new lines when they don't fit. The default is nowrap, which makes items shrink or overflow.
**Usage:** "Add flex-wrap so the tags go onto a second line on phones."
**Related:** flexbox, gap (row-gap, column-gap), flex-grow, flex-shrink and flex-basis, horizontal scroll bug (overflow-x)
**Plain:** It lets things in a row continue on the next line when the screen is too narrow.
**Simple:** Words in a paragraph drop to the next line instead of running off the paper.

### gap (row-gap, column-gap)
**Meaning:** A CSS property that sets space between items in flex, grid and multi-column layouts, without adding space at the outer edges. It replaces many margin workarounds.
**Usage:** "Remove the margin hacks on the last child and just set gap on the container."
**Related:** flexbox, CSS grid, margin and padding, multi-column layout (columns)
**Plain:** One setting for the space between neighboring items, with none added around the outside.
**Simple:** The grout between tiles: it separates them from each other but doesn't add a border around the floor.

### grid-template-columns (fr unit)
**Meaning:** The property that defines a grid's columns and their widths. The fr unit shares out the space left after fixed and content-sized columns, so 1fr 2fr gives the second column twice the share.
**Usage:** "Use 240px 1fr and the main area takes whatever the sidebar leaves."
**Related:** CSS grid, minmax() and auto-fit, grid-template-areas, gap (row-gap, column-gap)
**Plain:** You say how many columns a layout has and how wide each is. "fr" means a fraction of the leftover room.
**Simple:** Cutting a cake after one fixed slice is taken: the rest is split into shares, and some get two.

### minmax() and auto-fit
**Meaning:** CSS grid tools used together, as in repeat(auto-fit, minmax(250px, 1fr)). The browser fits as many columns of at least that width as it can and stretches them to fill the row, often with no media queries.
**Usage:** "One line of repeat auto-fit minmax and the card grid works from phone to desktop."
**Related:** CSS grid, grid-template-columns (fr unit), media query, responsive design
**Plain:** The page works out by itself how many columns fit on your screen, each not too narrow.
**Simple:** Seating guests at tables that need a minimum width: a bigger hall simply gets more tables per row.

### grid-template-areas
**Meaning:** A grid property that names regions with strings that draw the layout, such as header, sidebar and main. Items are placed with grid-area, and a media query can redraw the whole arrangement.
**Usage:** "With grid-template-areas you can see the mobile layout just by reading the CSS."
**Related:** CSS grid, grid-template-columns (fr unit), media query, source order (DOM order)
**Plain:** You give parts of the page names and draw in the code where each one goes.
**Simple:** A floor plan with rooms labeled, where moving the kitchen means rewriting its label in another square.

### order property
**Meaning:** A CSS property that changes the visual position of flex or grid items without changing the HTML. Keyboard and screen reader order still follow the code, so rearranging this way can confuse users.
**Usage:** "Don't use order to move the button up, change the markup so tabbing makes sense."
**Related:** flexbox, source order (DOM order), accessibility, CSS grid
**Plain:** It shows items in a different order on screen than they are written in the code.
**Simple:** Rearranging photos on a wall while the numbered guide still reads them in the old sequence.

### centering a div
**Meaning:** Placing a box in the middle of its parent, long a running joke among web developers. Today a parent with display: grid and place-items: center, or flexbox with both axes centered, does it. Horizontal only needs margin: auto and a width.
**Usage:** "Centering a div is two lines with grid, no more absolute positioning tricks."
**Related:** flexbox, CSS grid, justify-content and align-items, margin and padding
**Plain:** Putting something exactly in the middle of the screen, which used to be surprisingly fiddly on web pages.
**Simple:** Hanging a picture in the exact middle of a wall, once done with rulers and now with one magnetic hook.

### position: sticky not working
**Meaning:** A sticky element stays put only if it has an offset such as top, its nearest scrolling ancestor is the one actually scrolling, and its parent is tall enough. An ancestor with overflow hidden or auto often breaks it.
**Usage:** "Your sticky header doesn't stick because a wrapper has overflow hidden."
**Related:** position sticky, overflow, containing block, scroll-margin-top
**Plain:** A bar that should stay at the top while scrolling just scrolls away, usually because of a setting on a box around it.
**Simple:** A magnet meant to hold at the top of a fridge can't if it is stuck inside a drawer.

### horizontal scroll bug (overflow-x)
**Meaning:** A page that slides sideways, usually on phones, because some element is wider than the viewport, such as a fixed width, a long unbroken word, a large image or negative margins. Find the culprit rather than only hiding overflow.
**Usage:** "There's a horizontal scroll on mobile, I think the code block is pushing the page wide."
**Related:** overflow, responsive design, viewport, min-width: auto (flex item overflow)
**Plain:** The page wobbles left and right on your phone because something on it is too wide for the screen.
**Simple:** One oversized book sticking out of a shelf means the cupboard door won't close.

### min-width: auto (flex item overflow)
**Meaning:** Flex items default to min-width: auto, so they won't shrink below their content's minimum width. Long text or wide code can then push the layout out. Setting min-width: 0 on the item allows shrinking.
**Usage:** "Add min-width 0 to the flex child, then the ellipsis will finally work."
**Related:** flexbox, flex-grow, flex-shrink and flex-basis, text-overflow ellipsis, horizontal scroll bug (overflow-x)
**Plain:** A box in a row refuses to get narrower than what is in it, so it sticks out until you allow it to shrink.
**Simple:** A passenger with a wide suitcase on their lap won't squeeze in until told to set it down.

### inline-block
**Meaning:** A display value where an element sits in a line of text like a word but still accepts width, height, and vertical margin and padding as a block does.
**Usage:** "Make the badge inline-block so the padding doesn't overlap the line above."
**Related:** display property, inline element, block element, vertical-align
**Plain:** A box that can sit next to words in a sentence and still have its own size.
**Simple:** A sticker placed in a line of handwriting: it flows with the words but keeps its own shape.

### width and height: auto, max-width
**Meaning:** auto lets the browser work out a size from the content and surroundings. max-width caps how large something may grow, and max-width: 100% with height: auto keeps images inside their container without distortion.
**Usage:** "Don't set a fixed width, use max-width so it can shrink on small screens."
**Related:** responsive design, box model, aspect ratio, min-content, max-content and fit-content
**Plain:** Instead of exact sizes, you let things size themselves and only set an upper limit.
**Simple:** An elastic waistband with a maximum stretch fits more people than a belt with one hole.

### min-content, max-content and fit-content
**Meaning:** CSS sizing keywords based on content. min-content is the narrowest width without overflow, usually the longest word. max-content is the width with no line breaks. fit-content uses the available space but stays between those two.
**Usage:** "Set width fit-content so the highlight only wraps the text, not the whole row."
**Related:** intrinsic sizing, CSS grid, width and height: auto, max-width, text wrapping (overflow-wrap, text-wrap: balance)
**Plain:** The box takes its size from the words inside: as narrow as possible, as wide as one line, or something sensible in between.
**Simple:** A gift box cut to the longest item, to everything laid end to end, or to what the shelf allows.

### calc()
**Meaning:** A CSS function that computes a value from a mix of units, such as calc(100% - 4rem). It works with custom properties, and plus and minus signs need spaces around them.
**Usage:** "The calc is ignored because you're missing the spaces around the minus."
**Related:** CSS custom property, CSS units, clamp(), viewport units
**Plain:** It lets the style sheet do sums, such as "the full width minus a little", which the browser works out live.
**Simple:** Telling a carpenter "make the shelf as wide as the room, minus ten centimeters", whatever the room is.

### 100vh problem on mobile
**Meaning:** On mobile browsers 100vh usually means the viewport with toolbars retracted, so a full-height section can be taller than what is visible and hide its bottom. The dvh, svh and lvh units describe the changing, smallest and largest viewport.
**Usage:** "The send button is hidden behind the toolbar, switch from 100vh to 100dvh."
**Related:** viewport units, iOS Safari quirks, viewport, responsive design
**Plain:** A screen meant to fill the phone exactly is a bit too tall, because the browser's own bars take up room.
**Simple:** Measuring a curtain for a window and forgetting the radiator that covers the bottom of it.

### font-family (font stack)
**Meaning:** The CSS property listing fonts in order of preference. The browser uses the first one available that has the needed character, and the list should end with a generic family such as sans-serif or monospace.
**Usage:** "Add a fallback to the font stack, otherwise we get Times while the webfont loads."
**Related:** web font, system fonts (system-ui), fallback font, font-display
**Plain:** A list of typefaces to try, so that if the first is missing the page still looks reasonable.
**Simple:** Ordering a drink: "cola, otherwise lemonade, otherwise anything fizzy".

### system fonts (system-ui)
**Meaning:** Using fonts already installed on the device, often through the system-ui generic family. Pages load faster with nothing to download and feel native, but look slightly different across operating systems.
**Usage:** "Drop the custom font and use system-ui, we save two requests and no text flashes."
**Related:** font-family (font stack), web font, font loading, performance budget
**Plain:** The website borrows the typeface your phone or computer already uses.
**Simple:** Cooking with what's already in your cupboard instead of waiting for a delivery.

### Google Fonts
**Meaning:** A free collection of open-licensed fonts from Google that can be loaded from Google's servers or downloaded and hosted yourself. Self-hosting avoids sending visitors' IP addresses to a third party, which matters for privacy law.
**Usage:** "Self-host the Google Fonts, the privacy review flagged the external requests."
**Related:** web font, self-hosting, GDPR, font-family (font stack)
**Plain:** A free library of typefaces for websites. Many sites keep their own copy so visitors' data isn't passed to Google.
**Simple:** Borrowing a free pattern book: you can visit the shop each time or keep a copy at home.

### font-weight and font-style
**Meaning:** font-weight sets boldness, as keywords or numbers such as 400 for normal and 700 for bold. font-style switches between normal, italic and oblique. If the font file lacks a variant, the browser may fake it, which often looks poor.
**Usage:** "That bold looks smeared because we never loaded the 700 weight."
**Related:** web font, variable font, font-family (font stack), typography
**Plain:** These make text thicker or slanted.
**Simple:** Choosing a thick marker or a thin pen, and writing upright or leaning.

### line-height
**Meaning:** The CSS property that sets the height of each line of text. A unitless value such as 1.5 scales with each element's font size and is usually the safest choice for readability.
**Usage:** "Use a unitless line-height, the fixed pixel value makes the big headings overlap."
**Related:** typography, font-family (font stack), vertical rhythm, accessibility
**Plain:** It controls how much room there is between lines of text.
**Simple:** Ruled paper with wide or narrow lines: wider lines are easier to read but fit less on the page.

### letter-spacing and text-transform
**Meaning:** letter-spacing adds or removes space between characters, and text-transform changes capitalization, such as uppercase, without altering the underlying text. A little extra spacing helps all-caps labels stay readable.
**Usage:** "Keep the text normal in the HTML and use text-transform for the uppercase labels."
**Related:** typography, font-weight and font-style, line-height, localization
**Plain:** One spreads letters apart, the other shows words in capitals without retyping them.
**Simple:** A stencil that prints your note in big capitals while your original stays as you wrote it.

### text wrapping (overflow-wrap, text-wrap: balance)
**Meaning:** Controls for how text breaks into lines. overflow-wrap lets a very long word or URL break instead of overflowing, and text-wrap: balance evens out line lengths in short blocks such as headings.
**Usage:** "Put text-wrap balance on the headlines so we don't get one lonely word on line two."
**Related:** white-space property, horizontal scroll bug (overflow-x), hyphenation, typography
**Plain:** These decide where a line of text is cut, so long words don't poke out and titles look even.
**Simple:** Splitting a banner's words into two similar lines instead of one full line and one leftover word.

### white-space property
**Meaning:** A CSS property that controls whether spaces and line breaks in the source are kept or collapsed and whether text may wrap. nowrap keeps text on one line, and pre-wrap keeps formatting but still wraps.
**Usage:** "The user's line breaks disappear, set white-space pre-wrap on the comment."
**Related:** text wrapping (overflow-wrap, text-wrap: balance), pre element, text-overflow ellipsis, HTML
**Plain:** Web pages normally squash extra spaces and new lines together. This setting can keep them.
**Simple:** A typist who either copies your spacing exactly or neatly closes up all the extra gaps.

### hex color and RGB (HSL)
**Meaning:** Ways to write colors in CSS. Hex such as #ff8800 and rgb() give red, green and blue amounts, while hsl() gives hue, saturation and lightness, which is easier to adjust by hand. All can include transparency.
**Usage:** "Keep the hue and just lower the lightness in HSL for the hover color."
**Related:** design token, oklch(), alpha channel, currentColor
**Plain:** Different ways of writing down an exact color, either as a mix of red, green and blue or as shade, strength and brightness.
**Simple:** Giving a paint recipe by its three pigments, or saying "orange, vivid, medium bright".

### currentColor
**Meaning:** A CSS keyword that stands for the element's computed text color. It is used for borders, shadows and SVG fills so icons and decorations follow the text color automatically.
**Usage:** "Set the icon's fill to currentColor and it turns white on the dark button by itself."
**Related:** SVG, CSS inheritance (inherit, initial, unset), CSS custom property, design token
**Plain:** It means "use whatever color the text here has", so little icons always match.
**Simple:** A chameleon icon that takes on the color of the words beside it.

### CSS filter and backdrop-filter
**Meaning:** filter applies effects such as blur, brightness or grayscale to an element itself. backdrop-filter applies them to what is visible behind it, which needs a partly transparent background and gives a frosted-glass look.
**Usage:** "Use backdrop-filter blur on the header so content shows softly through it."
**Related:** mix-blend-mode, opacity, visibility and display none, box-shadow (drop shadow), compositing layer
**Plain:** These add photo-style effects, either on an item or on whatever lies behind it.
**Simple:** Smudging a photo versus looking through a steamed-up shower door.

### mix-blend-mode
**Meaning:** A CSS property that sets how an element's colors combine with what lies beneath it, with modes such as multiply, screen or difference, similar to layer modes in image editors.
**Usage:** "With mix-blend-mode difference the cursor stays visible on both light and dark areas."
**Related:** CSS filter and backdrop-filter, stacking context, alpha channel, isolation
**Plain:** It decides how colors mix when one thing lies on top of another, instead of simply covering it.
**Simple:** Two sheets of colored film overlapped on a window make a third color.

### clip-path and mask
**Meaning:** CSS properties that show only part of an element. clip-path cuts to a hard-edged shape, such as a circle or polygon, and mask uses an image or gradient so parts can fade out smoothly.
**Usage:** "Use a gradient mask to fade out the end of the scrolling list."
**Related:** SVG, CSS gradient (linear-gradient), border-radius, overflow
**Plain:** You can cut a picture or box into a shape or let it fade away at the edges.
**Simple:** A cookie cutter gives a sharp shape; a torch beam shows things that fade into the dark.

### pointer-events: none
**Meaning:** A CSS value that makes an element ignore mouse and touch, so events pass to whatever is beneath. It doesn't block keyboard focus, so it is not a way to disable a control.
**Usage:** "Put pointer-events none on the overlay, it's swallowing all the clicks."
**Related:** opacity, visibility and display none, z-index, disabled attribute, inert
**Plain:** Clicks and taps go straight through the item as if it weren't there.
**Simple:** A projected image on a table: you see it, but your hand touches the wood underneath.

### cursor property
**Meaning:** The CSS property that sets the mouse pointer's shape over an element, such as pointer, text, grab or not-allowed. It signals what can be done but doesn't make anything clickable by itself.
**Usage:** "The card is clickable but shows no hand, add cursor pointer."
**Related:** hover, affordance, hover media query (any-hover, pointer: coarse), button element
**Plain:** It changes the look of the mouse arrow, for example to a hand over things you can click.
**Simple:** Your glove turning into a pointing finger near a doorbell, hinting that you can press it.

### user-select
**Meaning:** A CSS property that controls whether text can be highlighted. none helps on drag handles and buttons, and all selects a whole block in one click. It doesn't protect content from being copied.
**Usage:** "Add user-select none to the slider, dragging keeps highlighting the labels."
**Related:** Selection and Range API, Drag and Drop API, Clipboard API, ::placeholder and ::selection
**Plain:** It decides whether you can mark text with your mouse or finger.
**Simple:** Text printed under glass can't be highlighted with a marker, though you can still copy it by hand.

### :nth-child()
**Meaning:** A CSS pseudo-class that matches elements by their position among siblings, counted from one. It accepts numbers, odd, even or formulas such as 3n+1.
**Usage:** "Stripe the table rows with nth-child even instead of adding classes."
**Related:** pseudo-class, :not(), CSS selector, nested elements (parent, child, sibling)
**Plain:** It picks items by their place in line, such as every second row, so they can be styled.
**Simple:** A coach saying "every third player, step forward".

### :not()
**Meaning:** A CSS pseudo-class that matches elements that don't match the selectors inside it, as in li:not(.active). Its specificity comes from the most specific selector in its argument.
**Usage:** "Use not last-child to add the divider everywhere except after the final item."
**Related:** pseudo-class, :nth-child(), specificity, CSS selector
**Plain:** It styles everything except the things you name.
**Simple:** "Everyone gets a hat except those already wearing one."

### :focus-within
**Meaning:** A CSS pseudo-class that matches an element when it or anything inside it has focus. It is used to highlight a whole form group or keep a dropdown open while keyboard users move through it.
**Usage:** "Use focus-within so the menu stays open while you tab through its links."
**Related:** :focus-visible, focus and blur events, pseudo-class, accessibility
**Plain:** A whole section can light up while you are typing or moving somewhere inside it.
**Simple:** A house porch light that stays on as long as someone is in any room.

### :root
**Meaning:** A CSS pseudo-class matching the top element of the document, which in HTML is the html element, but with higher specificity than the html selector. It is the usual place to declare page-wide custom properties.
**Usage:** "Define the color variables on root so every component can read them."
**Related:** CSS custom property, CSS inheritance (inherit, initial, unset), specificity, design token
**Plain:** It points at the outermost part of a page, a handy spot for settings that everything should share.
**Simple:** Rules posted at the building's main entrance apply to every room inside.

### child, descendant and sibling combinators
**Meaning:** Symbols that join CSS selectors by relation. A space matches any descendant, > only direct children, + the next sibling and ~ all later siblings that match.
**Usage:** "Use the child combinator, the space also hits the links in the nested submenu."
**Related:** CSS selector, nested elements (parent, child, sibling), specificity, :nth-child()
**Plain:** Small symbols that let a style say "only the things directly inside" or "the one right after".
**Simple:** "All my relatives", "only my own kids" and "the person right behind me in line" pick different people.

### attribute selector
**Meaning:** A CSS selector that matches elements by an attribute or its value, such as input[type="email"]. Operators can match the start, end or part of a value.
**Usage:** "Style external links with an attribute selector on hrefs starting with https."
**Related:** CSS selector, data attributes, specificity, querySelector
**Plain:** It picks page items by the details written on them, such as their type or link address.
**Simple:** Sorting mail by what's written on the envelope, for instance every letter from one town.

### cubic-bezier() (easing function)
**Meaning:** A CSS function defining the speed curve of a transition or animation with two control points. Keywords such as ease-in and ease-out are presets, and y values beyond 0 to 1 give an overshoot.
**Usage:** "Give the drawer a cubic-bezier with a slight overshoot so it feels springy."
**Related:** CSS transition, CSS animation, linear() easing, animation-fill-mode
**Plain:** It sets how a movement speeds up and slows down, so it feels natural instead of mechanical.
**Simple:** A car pulling away gently and braking softly, compared with a lift that jerks.

### animation-fill-mode
**Meaning:** A CSS property deciding which styles apply outside an animation's active time. forwards keeps the final keyframe afterwards, backwards applies the first one during the delay, and both does both.
**Usage:** "The toast snaps back after fading out, set animation-fill-mode to forwards."
**Related:** CSS animation, keyframes, animation-delay, cubic-bezier() (easing function)
**Plain:** It decides how something looks before an animation starts and after it ends.
**Simple:** A dancer who either holds the final pose or drops back to standing when the music stops.

### transition on height auto (interpolate-size)
**Meaning:** CSS traditionally can't animate a height to or from auto. The interpolate-size: allow-keywords setting enables it in supporting browsers, and elsewhere developers animate grid rows or measure the height with JavaScript.
**Usage:** "The accordion snaps open because you can't transition to height auto without interpolate-size."
**Related:** CSS transition, grid-template-columns (fr unit), calc(), progressive enhancement
**Plain:** Smoothly opening a box to "as tall as it needs to be" was long impossible with styling alone.
**Simple:** A blind that can roll smoothly to marked heights but used to jump when told "just fit the window".

### @supports (feature query)
**Meaning:** A CSS rule that applies its styles only if the browser understands a given property and value or selector. It allows newer features with a fallback for older browsers.
**Usage:** "Wrap the new layout in an at-supports block and keep the flex version as the default."
**Related:** feature detection, progressive enhancement, media query, graceful degradation
**Plain:** The style sheet asks the browser whether it knows a trick before using it.
**Simple:** "If your oven has a steam setting, use it; otherwise put a bowl of water inside."

### @import in CSS
**Meaning:** A CSS rule that pulls another stylesheet into the current one. Used in the browser without bundling, the imported file is only discovered after the first one loads, which delays rendering.
**Usage:** "Replace that at-import with a link tag, it's adding a whole round trip."
**Related:** external stylesheet (link rel=stylesheet), render-blocking resource, bundler, cascade layers
**Plain:** One style file asks for another, so the browser has to fetch them one after the other.
**Simple:** Opening a letter only to find it says "now go and collect the second letter".

### print stylesheet (@media print)
**Meaning:** CSS that applies when a page is printed or saved as PDF, typically inside @media print. It hides navigation, adjusts colors and widths, and controls page breaks.
**Usage:** "The invoice prints with the sidebar on it, we need a print stylesheet."
**Related:** media query, page break, PDF export, responsive design
**Plain:** Special styling so a web page looks tidy on paper.
**Simple:** Taking off your name badge and coat before the official photo: only what matters on paper stays.

### hover media query (any-hover, pointer: coarse)
**Meaning:** Media features describing input devices. hover and pointer refer to the primary one, any-hover and any-pointer to any attached one. pointer: coarse usually means touch, where targets should be larger.
**Usage:** "Only show the hover preview under a hover media query, touch users get it stuck open."
**Related:** media query, hover, touch events, responsive design
**Plain:** The page can ask whether you're using a mouse or a finger and adjust.
**Simple:** A shop handing small buttons to people with tweezers and big ones to people wearing mittens.

### accent-color and color-scheme
**Meaning:** accent-color tints native checkboxes, radio buttons, range sliders and progress bars. color-scheme tells the browser whether the page supports light, dark or both, so built-in controls, scrollbars and default backgrounds match.
**Usage:** "Set color-scheme dark, the scrollbar is still glaring white."
**Related:** light-dark() function, prefers-color-scheme, appearance: none, dark mode
**Plain:** Two quick settings that color the browser's own checkboxes and sliders and make them fit dark mode.
**Simple:** Telling the decorator your room is dark-themed, so the light switches come in dark too.

### appearance: none
**Meaning:** A CSS declaration that removes a form control's native platform styling so it can be designed from scratch. You then have to restore visible states such as focus and checked yourself.
**Usage:** "After appearance none the checkbox is invisible until you style the checked state."
**Related:** form, accent-color and color-scheme, CSS reset, :focus-visible
**Plain:** It strips the standard look off a checkbox or menu so designers can draw their own.
**Simple:** Taking the factory cover off a seat: now you can reupholster it, but until then it's bare.

### ::placeholder and ::selection
**Meaning:** CSS pseudo-elements for two special pieces of text: ::placeholder styles the hint inside empty fields, and ::selection styles text the user has highlighted. Keep enough contrast in both.
**Usage:** "Use the selection pseudo-element to highlight text in our brand color."
**Related:** pseudo-element, placeholder attribute, Selection and Range API, color contrast
**Plain:** These let a site choose the colors of the faint hint in a box and of the text you mark.
**Simple:** Picking your own highlighter color and your own shade of pencil for the hints.

### ::marker and counters
**Meaning:** ::marker styles a list item's bullet or number. CSS counters are variables controlled with counter-reset and counter-increment and shown through content, which allows automatic numbering of headings or steps.
**Usage:** "Use a CSS counter to number the figures, so nothing breaks when we insert one."
**Related:** ordered and unordered lists (ul, ol), pseudo-element, content property, counter()
**Plain:** These style list bullets and let the page number things on its own.
**Simple:** A ticket dispenser that hands out the next number each time, and you can choose how the ticket looks.

### scrollbar styling (scrollbar-width, scrollbar-gutter)
**Meaning:** CSS for scroll bars. scrollbar-width and scrollbar-color change thickness and color, and scrollbar-gutter: stable reserves the space so content doesn't jump when a bar appears. Support and appearance vary by platform.
**Usage:** "Add scrollbar-gutter stable, the layout shifts every time the list gets long."
**Related:** overflow, layout shift, overscroll-behavior (scroll chaining), WebKit
**Plain:** You can change how the scroll bar looks and keep a spot reserved for it.
**Simple:** Keeping a parking space free so nobody has to shuffle when the car arrives.

### scroll-behavior: smooth
**Meaning:** A CSS declaration that makes jumps to anchors and scripted scrolls glide instead of snapping. It is usually switched off for users who prefer reduced motion.
**Usage:** "Put smooth scroll-behavior inside a reduced-motion check."
**Related:** anchor link, prefers-reduced-motion, scroll-margin-top, scrollIntoView
**Plain:** Clicking a link to another spot on the page slides you there instead of jumping.
**Simple:** Riding an escalator to the next floor rather than being teleported, so you see where you went.

### scroll-margin-top
**Meaning:** A CSS property adding space above an element when the browser scrolls to it, for example through an anchor link. It keeps headings from hiding under a fixed or sticky header.
**Usage:** "Give the headings a scroll-margin-top equal to the header height."
**Related:** anchor link, position sticky, scroll-behavior: smooth, scroll-padding
**Plain:** When you jump to a heading, it stops a bit lower so the top bar doesn't cover it.
**Simple:** Parking a little short of the garage door so it can still swing open.

### overscroll-behavior (scroll chaining)
**Meaning:** A CSS property controlling what happens when scrolling reaches the end of a box. By default it carries on to the page behind, called scroll chaining. contain or none stops that, and can also affect pull-to-refresh.
**Usage:** "Set overscroll-behavior contain on the chat panel so the page doesn't scroll behind it."
**Related:** overflow, scroll lock, modal dialog, scrollbar styling (scrollbar-width, scrollbar-gutter)
**Plain:** It stops the whole page from moving when you reach the bottom of a small scrolling box.
**Simple:** A door stopper that keeps one swinging door from banging into the next.

### writing-mode
**Meaning:** A CSS property that sets whether lines run horizontally or vertically and in which direction they stack. It supports scripts such as traditional Japanese and is also used for vertical labels.
**Usage:** "Use writing-mode vertical-rl for the side tab label instead of rotating it."
**Related:** logical properties, localization, text direction, CSS transform
**Plain:** It can make text run from top to bottom instead of left to right.
**Simple:** The title printed down the spine of a book.

### multi-column layout (columns)
**Meaning:** CSS that flows one piece of content into several columns, using properties such as column-count and column-width. The browser balances the text and can keep items from splitting.
**Usage:** "The footer link list just needs columns 3, no grid required."
**Related:** CSS grid, gap (row-gap, column-gap), break-inside, typography
**Plain:** Long text is split into side by side columns, as in a newspaper.
**Simple:** Pouring one long list into three pockets, filling the first before moving to the next.

### CSS-only triangle
**Meaning:** A classic trick that makes a triangle from an element with zero size and thick borders, where all but one border are transparent. Today clip-path or SVG is usually clearer.
**Usage:** "That tooltip arrow is the old border triangle, clip-path would be easier to read."
**Related:** CSS border and outline, clip-path and mask, SVG, pseudo-element
**Plain:** A way of drawing a small arrow shape using only styling, without any picture.
**Simple:** A picture frame with no picture, where the four mitered sides are triangles and you paint just one.

### specificity war
**Meaning:** A stylesheet problem where developers keep writing stronger selectors or !important to override earlier rules, until changes become risky. Flat class selectors, cascade layers and scoped styles help prevent it.
**Usage:** "We're in a specificity war with the old theme, let's put it in a lower cascade layer."
**Related:** specificity, !important, cascade layers, BEM
**Plain:** Style rules keep trying to outshout each other, and the code gets messy.
**Simple:** Neighbors raising their fences one after another until nobody can see anything.

### magic number in CSS
**Meaning:** A hard-coded value that makes something look right for no stated reason, such as top: 37px. It tends to break when fonts, content or screen sizes change.
**Usage:** "Where does that 37px come from? It's a magic number that breaks at larger text sizes."
**Related:** design token, CSS custom property, calc(), arbitrary value (Tailwind w-[...])
**Plain:** A mysterious number someone typed until it looked right, which nobody can explain later.
**Simple:** A folded beer mat under a wobbly table leg: it works until the table moves.

### CSS Baseline status
**Meaning:** A label from the WebDX community group showing whether a web platform feature works across the main browsers. Newly available means all of them support it, and widely available means they have done so for a good while.
**Usage:** "Container queries are Baseline, so we can use them without a polyfill."
**Related:** MDN Web Docs, evergreen browser, Interop project, browserslist
**Plain:** A simple badge telling developers whether a feature is safe to use in all major browsers.
**Simple:** A sticker on a charger saying it fits every common phone.

### light-dark() function
**Meaning:** A CSS function taking two colors and returning the first in a light color scheme and the second in a dark one. It needs color-scheme to be set so the browser knows which applies.
**Usage:** "With light-dark we declare each color once and drop the duplicated media query block."
**Related:** accent-color and color-scheme, prefers-color-scheme, dark mode, CSS custom property
**Plain:** You give one color for day and one for night, and the page picks the right one.
**Simple:** A reversible jacket: one item, with the side shown depending on the occasion.

### CSS if() and custom functions
**Meaning:** Newer CSS features: if() picks a value based on a condition inside a declaration, and @function defines reusable calculations with parameters. Browser support is still uneven, so check it before relying on them.
**Usage:** "Custom functions would clean up this spacing math, but keep a fallback for now."
**Related:** CSS custom property, @supports (feature query), calc(), CSS preprocessor
**Plain:** Style sheets are gaining ways to make small decisions and reuse sums, a bit like programming.
**Simple:** A recipe card that says "if it's summer, use mint" and has its own rule for scaling portions.

### container query units (cqw, cqi)
**Meaning:** CSS length units relative to the size of the nearest query container instead of the viewport. cqw is 1% of its width and cqi 1% of its inline size, so components scale with the space they are given.
**Usage:** "Size the card title in cqi so it shrinks when the card sits in the sidebar."
**Related:** container query, viewport units, clamp(), responsive design
**Plain:** Sizes that follow the box something sits in, not the whole screen.
**Simple:** A picture that is always half as wide as its frame, whichever wall the frame hangs on.

### SVG viewBox
**Meaning:** An SVG attribute with four numbers, min-x, min-y, width and height, that define the internal coordinate area shown in the element. The browser scales that area to the rendered size, which lets the graphic resize sharply.
**Usage:** "The icon won't scale because the SVG has a width and height but no viewBox."
**Related:** SVG, preserveAspectRatio, vector graphics, inline SVG and SVG sprite
**Plain:** It says which part of the drawing's own grid to show, so the picture can be made any size.
**Simple:** A camera frame on a drawing: whatever is inside gets enlarged to fill your print, however big.

### inline SVG and SVG sprite
**Meaning:** Inline SVG puts vector markup directly in the HTML, where CSS and JavaScript can reach it. A sprite gathers many icons as symbols in one SVG, and each is shown with a use element.
**Usage:** "Put the icons in a sprite and reference them with use, instead of pasting the same paths everywhere."
**Related:** SVG, SVG viewBox, currentColor, icon font
**Plain:** A drawing can be written straight into the page, or many small icons kept in one file and reused.
**Simple:** A sheet of rubber stamps: make each icon once and stamp it wherever needed.
