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
