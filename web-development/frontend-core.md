# Frontend Core

Browser fundamentals: the DOM and BOM, the render tree, the event loop, workers, shadow DOM and web components.

### DOM (Document Object Model)
**Meaning:** The in-memory tree of node objects the browser builds from an HTML document, which scripts read and mutate. Changes to it feed the style and layout pipeline that produces what is painted.
**Usage:** "Re-rendering the whole table on each keystroke is thrashing the DOM."
**Related:** render tree, DOM node, virtual DOM
**Plain:** When a browser reads a web page, it builds a tree of objects in memory, one for each part. Scripts read and change this tree, and changes flow on to how the page looks on screen.
**Simple:** A family tree drawn on a whiteboard: erase a cousin's name and the printed poster updates to match.

### DOM node
**Meaning:** One entry in the DOM tree: an element, text node, comment, or document. Nodes form a parent/child/sibling tree and share the common Node interface.
**Usage:** "Remove the node instead of hiding it, the list stays in the a11y tree otherwise."
**Related:** DOM, element, DocumentFragment
**Plain:** A node is one item in the browser's page tree: a tag, a piece of text, a comment, or the whole document. Each node has a parent, children and siblings, and all share common basic actions.
**Simple:** In a book outline, the chapter heading, each sentence and a margin note are all separate entries arranged under one another.

### Element
**Meaning:** A specific kind of DOM node representing a tag, with attributes, classes, and querying methods like `querySelector`. Elements are nodes, but not every node is an element.
**Usage:** "`children` gives you elements, `childNodes` gives you text nodes too."
**Related:** DOM node, NodeList, querySelector
**Plain:** An element is the kind of page-tree item that stands for a tag, like a button or paragraph. It has attributes and can search inside itself, but some items, like plain text, aren't elements.
**Simple:** In a house, rooms are things you can label and enter; the paint on a wall is part of the house but not a room.

### NodeList
**Meaning:** The array-like collection returned by DOM queries; some are live (update as the document changes) and others are static snapshots. It has `forEach` but not full array methods.
**Usage:** "Spread the NodeList into an array before you map over it."
**Related:** HTMLCollection, element, DOM node
**Plain:** A NodeList is a list of page items returned when a script searches the page. Some update as the page changes, others are frozen copies, and it lacks many normal list tools.
**Simple:** A printed class roster lets you read each name in turn, but you can't sort or filter it until you copy it into a spreadsheet.

### HTMLCollection
**Meaning:** A live, ordered collection of elements returned by legacy APIs such as `getElementsByClassName` and `children`. It updates automatically when the DOM mutates.
**Usage:** "Iterating a live HTMLCollection while removing items skips entries."
**Related:** NodeList, element
**Plain:** An HTMLCollection is a list of page tags returned by older search methods. It is always live: when tags are added or removed on the page, the list changes immediately.
**Simple:** You count kids on a slide while they keep climbing off; as one leaves, everyone shifts, and you skip someone.

### BOM (Browser Object Model)
**Meaning:** The browser APIs outside the document tree: `window`, `navigator`, `location`, `history`, `screen`, and timers. It is not standardised by the DOM spec, though most of it is implemented consistently.
**Usage:** "`navigator.userAgent` comes from the BOM, not the DOM."
**Related:** DOM, global object, history API
**Plain:** The BOM is the set of browser tools that sit outside the page content itself: the window, the address, back-and-forward history, screen details and timers. No single standard defines it, though browsers mostly agree.
**Simple:** The page is the book; the browser's back button, address bar and kitchen timer beside it are the reading desk.

### Global object
**Meaning:** In browsers, `window` is the global scope: every global variable, timer, and constructor hangs off it, and it also serves as `self` and `globalThis`.
**Usage:** "In a module scope `this` is undefined, so use `globalThis`, not `window`."
**Related:** BOM, module scope, globalThis
**Plain:** In a browser, the window object holds everything shared across the page's scripts: every shared variable, timer and built-in tool hangs off it. It is also reachable by the names self and globalThis.
**Simple:** A house's front hallway where everyone leaves keys, coats and the shared calendar, and it has three nicknames.

### Web Components
**Meaning:** The set of platform standards for reusable custom elements: custom elements, shadow DOM, and HTML templates. They work in browsers with no framework runtime.
**Usage:** "The date picker is a web component so both apps can drop it in."
**Related:** custom element, shadow DOM, HTML template
**Plain:** Web Components are built-in browser features for making your own reusable page pieces, with their own tag, private insides and ready-made markup. They work without loading any extra library.
**Simple:** You design a custom date-picker sticker once, then stick it on any page in any notebook, and it works the same everywhere.

### Custom element
**Meaning:** A user-defined element whose tag name contains a dash and is registered with `customElements.define`. The registry upgrades existing markup and constructs instances with defined behaviour.
**Usage:** "Register the upgrade only after the definition class is loaded, or FOUC wins."
**Related:** Web Components, lifecycle callback, shadow root
**Plain:** A custom element is a tag you invent, whose name must include a dash, and register with the browser. The browser then gives every copy of that tag your defined behavior, even ones already on the page.
**Simple:** You teach a new word, "snack-box", to the whole class; afterward every snack-box anyone mentions opens with treats inside.

### Lifecycle callback
**Meaning:** The reactions a custom element defines: `connectedCallback`, `disconnectedCallback`, `adoptedCallback`, and `attributeChangedCallback`. They run at specific points in the element's life in the document.
**Usage:** "Start the observer in `connectedCallback` and tear it down in `disconnectedCallback`."
**Related:** custom element, MutationObserver, shadow root
**Plain:** A custom element can define functions the browser calls at set moments: when the element is added to the page, removed, moved to another document, or has an attribute change.
**Simple:** A shop sign lights up when hung in the window, switches off when taken down, and changes text when you swap its letters.

### Shadow DOM
**Meaning:** An encapsulated subtree attached to an element whose styles and IDs are scoped away from the surrounding document. It gives components an internal DOM that outside selectors cannot reach.
**Usage:** "The widget's CSS leaks nowhere because it lives inside the Shadow DOM."
**Related:** shadow root, light DOM, slot
**Plain:** Shadow DOM attaches a hidden, private section of page content to an element. Styles and names inside stay separate from the rest of the page, so outside styling rules can't reach in.
**Simple:** A snow globe: paint the room blue and the tiny house inside the glass stays exactly the color it was.

### Shadow root
**Meaning:** The root node of a shadow DOM tree, created with `attachShadow` and reached through `element.shadowRoot`. It defines what the component renders internally.
**Usage:** "Pass `mode: 'open'` if your tests need to inspect the shadow root."
**Related:** shadow DOM, closed shadow root, slot
**Plain:** The shadow root is the top of an element's private inner content. Code creates it on the element, and through it the component builds what it shows inside.
**Simple:** A dollhouse's front panel opens to reveal the furnished rooms; that opening is where everything inside starts.

### Closed shadow root
**Meaning:** A shadow root attached with `mode: 'closed'`, leaving `element.shadowRoot` null so outside code cannot reach the internals directly. It is encapsulation by convention, not a security boundary.
**Usage:** "A closed shadow root stops casual inspection, not a determined script."
**Related:** shadow root, shadow DOM
**Plain:** A closed shadow root hides an element's private inner content from outside code, which gets nothing when it asks for it. This discourages poking around but is not real security.
**Simple:** A diary with a clasp but no lock: it keeps casual readers out, yet anyone determined can still pry it open.

### Light DOM
**Meaning:** The regular document tree that lives outside a shadow subtree, and the host's own children that get projected into slots. Styles from the outer page apply to it.
**Usage:** "We keep the marketing copy in the light DOM so the page's styles still reach it."
**Related:** shadow DOM, slot, host element
**Plain:** Light DOM is the normal page content outside any private component section, including the items you place inside a component to be shown in its openings. The page's own styles still apply to it.
**Simple:** You put your own photos into a store-bought frame; the frame is theirs, but the photos still look like yours.

### Slot (slotted content)
**Meaning:** A placeholder inside a shadow tree that projects the host's light-DOM children into the component. Named slots match by the `slot` attribute.
**Usage:** "Put the icon in the `icon` slot, the label goes in the default slot."
**Related:** light DOM, shadow DOM, host element
**Plain:** A slot is a marked opening inside a component's private content where items you put inside the component appear. Named slots match items labeled with the same name.
**Simple:** An egg carton with labeled cups: the brown egg goes in the cup marked "brown", and everything else fills the plain ones.

### Host element
**Meaning:** The ordinary element a shadow root is attached to: it stays in the outer document while the shadow tree renders its internals. Outer CSS can style the host, through `:host` from inside too.
**Usage:** "Style the host with `:host` and avoid reaching in from the page."
**Related:** shadow root, light DOM, slot
**Plain:** The host is the normal page element that a component's private inner content is attached to. It stays part of the outer page, and styles can target it from outside or from inside the component.
**Simple:** A TV sits on your living-room shelf like any furniture, while the show plays inside it; you can still dust the TV.

### Declarative Shadow DOM
**Meaning:** A `<template shadowrootmode="open">` inside an element that the parser turns into a shadow root without JavaScript. It lets server-rendered components arrive with their shadow DOM already in the HTML.
**Usage:** "Declarative shadow DOM lets the server ship the component's markup fully formed."
**Related:** shadow DOM, server-side rendering, HTML template
**Plain:** The page's HTML itself can contain a component's private inner content, marked in a special template tag. The browser turns it into that private section while reading the page, with no script needed.
**Simple:** Furniture delivered already assembled, instead of a flat box you must build with tools after it arrives.

### HTML template (`<template>`)
**Meaning:** An inert piece of markup parsed as a document fragment and not rendered until cloned into the live tree. It is the standard holder for the reusable markup of a component.
**Usage:** "Clone the template content once per row instead of building markup with innerHTML."
**Related:** DocumentFragment, Web Components, custom element
**Plain:** A template tag holds a chunk of page markup that the browser reads but doesn't show or run. Scripts copy it into the page whenever they need a new piece built from it.
**Simple:** A cookie cutter in the drawer: it makes nothing by itself, but you press it into dough for each new cookie.

### DocumentFragment
**Meaning:** A lightweight node container that is not part of the document. Append children to it and insert the whole fragment once, so the live DOM is touched a single time.
**Usage:** "Batch the 200 rows into a fragment and append it once."
**Related:** DOM node, layout thrashing, reflow
**Plain:** A DocumentFragment holds elements without adding them to the web page. You add all elements to it first, then insert the whole fragment at once to update the page with one action.
**Simple:** You build a list of 200 items in a box, then move the whole box to the page at once instead of adding each item one by one.

### Render tree
**Meaning:** The browser's combined tree of visible DOM elements and their computed styles, which feeds layout and paint. `display: none` subtrees are absent from it, `visibility: hidden` nodes are present.
**Usage:** "Hidden rows are still in the render tree when you use `visibility`, not `display`."
**Related:** CSSOM, reflow, paint
**Plain:** The browser combines the visible page parts with their final styles into one tree, used to work out positions and draw. Parts set to not display are left out; invisible-but-still-taking-space parts stay in.
**Simple:** Planning a stage: an actor sent home gets no spot, but one wearing an invisibility cloak still keeps a marked place.

### CSSOM (CSS Object Model)
**Meaning:** The tree of parsed stylesheets and rules the browser builds alongside the DOM; style resolution merges it with the DOM into computed styles. Scripts can read and modify it through `document.styleSheets`.
**Usage:** "Blocking on the CSSOM is why a stylesheet in the head delays first paint."
**Related:** render tree, critical rendering path, style recalculation
**Plain:** The browser turns stylesheets into a tree of style rules, built alongside the page tree. It merges the two to decide each part's final style, and scripts can read and change these rules.
**Simple:** The house plan lists rooms; a separate decorating sheet lists colors. Combining both tells the painters exactly what each room gets.

### Style recalculation
**Meaning:** The step that matches selectors and cascades rules to produce each element's computed style after a DOM or class change. Selector complexity and tree size drive its cost.
**Usage:** "Toggling one class on the root forces a style recalculation across the whole tree."
**Related:** reflow, CSSOM, selector matching
**Plain:** After the page or its labels change, the browser re-checks which style rules match each part and works out each part's final style. More complicated rules and bigger pages make this slower.
**Simple:** You change the school's dress-code rule, and every student's outfit must be re-checked against the new list.

### Reflow (layout)
**Meaning:** Recomputing the geometry of elements: positions and sizes tied to the viewport and to content. A single geometry read after a write forces a synchronous reflow.
**Usage:** "Setting `width` in the loop is what triggers a reflow on each iteration."
**Related:** repaint, layout thrashing, forced synchronous layout
**Plain:** Reflow is the browser recalculating where every page part sits and how big it is. Reading a part's size right after changing the page forces this to happen immediately.
**Simple:** Make one photo bigger in a printed album layout and every other photo on the page has to shift and be re-measured.

### Repaint
**Meaning:** Re-rasterising pixels for elements whose appearance changed but whose geometry did not, for example a background colour or text content change. It is cheaper than reflow but not free.
**Usage:** "Colour-only changes repaint without reflow."
**Related:** reflow, paint, compositing layer
**Plain:** Repaint redraws the pixels of page parts whose look changed but whose size and position didn't, like a new background color. It's cheaper than recalculating layout, but still costs work.
**Simple:** Repainting a door red: the door stays the same size and spot, but someone still has to grab a brush.

### Paint (painting step)
**Meaning:** The browser's step that fills in pixels for the layers in the render tree. Elements are painted into a grid of tiles and handed to the compositor.
**Usage:** "The large blurred shadow makes paint the expensive stage, not layout."
**Related:** repaint, compositing layer, tile
**Plain:** Painting is the browser step that fills in actual pixels for each layer of the page. It draws them in small square tiles and passes them on to be combined into the final screen.
**Simple:** A mosaic artist colors each small square tile, then hands the finished tiles over to be assembled on the wall.

### Compositing layer
**Meaning:** A separately painted surface the compositor can move or fade without repainting the page, promoted by `transform`, `opacity`, `will-change`, or `filter`. Too many layers cost memory and painting work.
**Usage:** "Animate `transform` on a composited layer so the work stays off the main thread."
**Related:** paint, tile, will-change, main thread
**Plain:** Some page parts get their own separately drawn layer, which can be moved or faded without redrawing the rest. Certain style settings create these, but too many waste memory and drawing work.
**Simple:** A cartoon character on its own clear sheet slides across the painted background without anyone redrawing the background.

### Stacking context
**Meaning:** An element that establishes a local z-order whose descendants cannot be interleaved with outside elements. Created by positioning plus z-index, `opacity` below 1, `transform`, and similar properties.
**Usage:** "The tooltip is trapped under the sticky header because of a new stacking context."
**Related:** z-index, compositing layer, paint
**Plain:** Some page parts start their own local front-to-back order. Everything inside stays grouped together and can't slide in between outside parts, whatever its own layering number is.
**Simple:** A sticker sealed inside a clear folder can't appear above a paper lying on top of that folder, however you rearrange the inside.

### Layout thrashing (forced reflow)
**Meaning:** Repeatedly writing styles and reading geometry in an interleaved loop, so the browser re-lays out on every read. Batching reads then writes removes the extra passes.
**Usage:** "You have layout thrashing in this scroll handler, read `offsetTop` once before the writes."
**Related:** forced synchronous layout, reflow, DocumentFragment
**Plain:** Code that alternates between changing styles and reading sizes in a loop makes the browser redo layout on every read. Doing all the reads first, then all the changes, avoids the repeat work.
**Simple:** You measure a shelf, move one book, re-measure, move another, re-measure, instead of measuring once and moving every book after.

### Forced synchronous layout
**Meaning:** A layout run triggered by a script while reading a geometry property like `offsetHeight` after changing the DOM. It happens at that exact point in the frame.
**Usage:** "`getBoundingClientRect()` right after `appendChild` is a forced synchronous layout."
**Related:** layout thrashing, reflow, style recalculation
**Plain:** When a script changes the page and then immediately asks for an element's size or position, the browser must stop and recalculate layout right there to answer correctly.
**Simple:** You rearrange the furniture, then instantly ask how wide the gap is, so someone must re-measure the room right now.

### IntersectionObserver
**Meaning:** An asynchronous API that reports when an element crosses a threshold of visibility in a viewport or ancestor. The standard way to detect on-screen elements for lazy loading without scroll listeners.
**Usage:** "Lazy-load the images with an IntersectionObserver instead of a scroll handler."
**Related:** lazy loading, PerformanceObserver, ResizeObserver
**Plain:** A browser tool that tells your code when an element scrolls into or out of view past a set amount. It's the standard way to load images only when needed, without watching every scroll.
**Simple:** A doorbell camera alerts you only when someone steps onto the porch, instead of you staring out the window all day.

### ResizeObserver
**Meaning:** An API that reports size changes of elements, independent of viewport width. It fires in the rendering phase before paint, so avoid mutating layout inside it.
**Usage:** "Switching over from `window.onresize` to a ResizeObserver on the container fixes the detached layout."
**Related:** IntersectionObserver, MutationObserver, layout thrashing
**Plain:** A browser tool that tells your code when an element's size changes, whatever the window size. It reports just before drawing, so changing layout inside it can cause trouble.
**Simple:** A tailor gets a note whenever a child grows, even if the house hasn't changed size at all.

### MutationObserver
**Meaning:** An async observer that batches DOM mutations (child list, attributes, text, subtree) into one callback per frame. It observes, it does not interrupt the mutation.
**Usage:** "Log the attribute changes with a MutationObserver to see who is rewriting the class."
**Related:** ResizeObserver, microtask checkpoint, shadow root
**Plain:** A browser tool that collects changes to the page, like added items or changed labels, and reports them together in one later callback. It only watches; it can't block the change.
**Simple:** A security camera records who moved the chairs, then shows you the clips later; it never stops anyone moving them.

### PerformanceObserver
**Meaning:** The entry point for performance entries: long tasks, resource timing, layout shifts, largest contentful paint, element timing. Callbacks arrive asynchronously after the entries are recorded.
**Usage:** "We record LCP with a PerformanceObserver and send it to analytics on page hide."
**Related:** Core Web Vitals, resource timing, long task
**Plain:** A browser tool that reports speed measurements as they are recorded, like slow tasks, file loading times, sudden content jumps and when the biggest item appeared. Reports arrive a little after each measurement.
**Simple:** A fitness watch quietly logs each sprint and slow stretch, then sends the summary to your phone shortly afterward.

### Event loop
**Meaning:** The browser's scheduling loop: it drains one task queue, then all microtasks, then may paint, and repeats. Network, timer, and user-input callbacks are queued as tasks.
**Usage:** "A long synchronous function starves the event loop and blocks every click."
**Related:** task queue, microtask queue, microtask checkpoint
**Plain:** The browser repeatedly takes one waiting job, then runs all small follow-up jobs, then may redraw the screen, and starts again. Clicks, timers and network replies all wait their turn as jobs.
**Simple:** A cashier serves one customer, handles their quick extras, glances up to refresh the menu board, then calls the next customer.

### Task queue (macrotask)
**Meaning:** One of the queues the event loop pulls from for timers, network completions, and input events. Only one task runs at a time and each runs to completion.
**Usage:** "The two tasks run in order because the first `setTimeout` was queued earlier."
**Related:** event loop, microtask queue, setTimeout
**Plain:** A waiting line of jobs, like finished timers, network replies and clicks, that the browser's scheduling loop pulls from. Only one job runs at a time, and each finishes completely before the next starts.
**Simple:** At a bakery counter, each ticket is served fully, one by one, in the order people took a number.

### Microtask queue
**Meaning:** The queue of promise reactions, `queueMicrotask`, and mutation observers, drained to empty after each task and after each callback. It runs before the browser can paint or process new input.
**Usage:** "Everything in the microtask queue finishes before the repaint, so the spinner never appears."
**Related:** event loop, microtask checkpoint, Promise
**Plain:** A line of small follow-up jobs, such as reactions to finished promises (values that arrive later). After each main job, the browser runs this line until empty, before redrawing or handling new clicks.
**Simple:** After each customer, the cashier finishes every quick extra, like bagging and receipts, before even looking at the next person.

### Microtask checkpoint
**Meaning:** The point where the engine drains the microtask queue: after each task, after each callback, and when the call stack empties. Infinite microtask chains starve rendering.
**Usage:** "A self-scheduling microtask loop locks up the microtask checkpoint and freezes rendering."
**Related:** microtask queue, event loop, starvation
**Plain:** The moment when the browser runs every waiting small follow-up job: after each main job, after each callback, and when no code is running. If follow-ups keep adding more, the screen never redraws.
**Simple:** A cashier finishing extras before the next customer, but each extra spawns another, so the line never moves again.

### Call stack
**Meaning:** The stack of currently executing function frames on the main thread. Deep recursion overflows it, and anything running blocks the loop.
**Usage:** "The stack trace points at the recursive render, the stack is 10k frames deep."
**Related:** event loop, main thread, RangeError
**Plain:** The call stack tracks which functions are running right now, each piled on the one that called it. Too many nested calls overflow it, and while anything runs, nothing else can happen.
**Simple:** Stacking plates as each chore starts a smaller chore; you can only wash the top plate, and pile too high and they topple.

### Starvation
**Meaning:** A state where queued work never gets to run because another queue keeps being fed, for example microtasks that never drain. Rendering and input lag or stop entirely.
**Usage:** "The chain of promises starves the renderer, nothing paints until it finishes."
**Related:** microtask checkpoint, event loop, long task
**Plain:** Waiting work never gets a turn because another line of jobs keeps getting refilled first. In a browser, screen updates and clicks lag or stop completely.
**Simple:** At a buffet, one guest keeps refilling their plate at the front, so everyone behind them never gets any food.

### Main thread
**Meaning:** The single thread that runs JavaScript, style, layout, paint for the page. Long JavaScript blocks all of it; workers exist to get work off it.
**Usage:** "Move the diffing to the worker, it is taking 300 ms on the main thread."
**Related:** web worker, long task, event loop
**Plain:** The page's single worker that runs its scripts and also works out styles, positions and drawing. Long-running code blocks everything else, so heavy jobs get moved to separate background workers.
**Simple:** One cook handles every order and also plates and serves; while they chop for ten minutes, nobody else gets food.

### requestAnimationFrame
**Meaning:** Schedules a callback just before the next paint, so animations stay in step with the display refresh. It runs once per frame and pauses in background tabs.
**Usage:** "Use `requestAnimationFrame` for the scroll animation, not `setInterval`."
**Related:** event loop, compositing layer, repaint
**Plain:** A way to ask the browser to run your code right before it next draws the screen, once per frame. This keeps animations in step with the display, and it pauses when the tab is hidden.
**Simple:** A flipbook artist draws the next page exactly as each page flips, and stops drawing when nobody is flipping.

### requestIdleCallback
**Meaning:** Schedules work for idle periods after the frame is committed, with a deadline for how long it may take. It may not run at all when the page is busy.
**Usage:** "Send the telemetry with `requestIdleCallback` so it never competes with input."
**Related:** requestAnimationFrame, main thread, INP
**Plain:** A way to ask the browser to run low-priority code when it has spare time after drawing, with a time limit. If the page stays busy, the code may never run.
**Simple:** You promise to fold laundry only when there's a quiet moment; on a hectic day, it may stay unfolded.

### Event bubbling
**Meaning:** The phase where a DOM event travels from the target up through its ancestors, letting one ancestor handle events from many descendants. Most events bubble, `focus`, `blur`, and `mouseenter` do not.
**Usage:** "The row handler catches the click because the event bubbles up from the button."
**Related:** event capturing, event delegation, stopPropagation
**Plain:** When something happens on a page item, like a click, the browser passes the event up through each containing item. So one outer item can handle events from many inner ones, though some events don't travel up.
**Simple:** You whisper a question to your teacher, who passes it to the principal, who passes it to the district office.

### Event capturing
**Meaning:** The first phase of event dispatch, from the root down to the target. A listener runs in the capture phase when created with `{capture: true}`.
**Usage:** "Bind the scroll guard in the capture phase so nothing cancels it first."
**Related:** event bubbling, event delegation, addEventListener
**Plain:** The first stage of handling an event, where the browser passes it from the top of the page down toward the item that was clicked. Listeners must opt in to run during this downward pass.
**Simple:** A letter travels from country to city to street before reaching your door, and the city mailroom can read it first.

### Event delegation
**Meaning:** Attaching one listener to an ancestor and dispatching by inspecting `event.target` instead of binding per child. It survives re-rendered children and saves memory.
**Usage:** "Delegate the list's delete buttons to the list container."
**Related:** event bubbling, event capturing, listener
**Plain:** Instead of attaching a listener to every child item, you attach one to their shared container and check which child the event came from. It keeps working when children are replaced.
**Simple:** One receptionist answers all calls for the office and routes each by the extension dialed, instead of everyone having their own phone.

### stopPropagation
**Meaning:** Stops an event from continuing to the remaining ancestors in the current phase, so outer listeners never run. It does not stop sibling listeners on the same element.
**Usage:** "`stopPropagation` there means the row click never fires from the button."
**Related:** event bubbling, stopImmediatePropagation, preventDefault
**Plain:** Stops an event from moving further up or down through the containing items, so their listeners never run. Other listeners on the same item still run.
**Simple:** You tell a coworker "don't pass this complaint to the manager"; your teammates at the same desk still hear it.

### preventDefault
**Meaning:** Cancels the browser's own default action for an event, for example the form submit or anchor navigation. It works only when the listener is non-passive and the event is cancelable.
**Usage:** "Call `preventDefault` in the submit handler and do the request yourself."
**Related:** passive event listener, stopPropagation, form
**Plain:** Cancels what the browser would normally do for an event, like submitting a form or following a link. It only works if the listener allows cancelling and the event can be cancelled.
**Simple:** You tap Submit on a sign-up form, but a helper cancels the usual sending so you can fix a typo first.

### Passive event listener
**Meaning:** A listener declared with `{passive: true}` that the browser treats as never calling `preventDefault`, so it can scroll immediately instead of waiting for the script. Required for smooth touch and wheel scrolling.
**Usage:** "Add the wheel listener as passive or scrolling stalls on mobile."
**Related:** preventDefault, event bubbling, compositor
**Plain:** A listener that promises never to cancel the browser's normal action. The browser can then scroll immediately instead of waiting to see if your code objects, keeping touch and wheel scrolling smooth.
**Simple:** A bus driver who knows no passenger will yell "stop" can pull away immediately instead of waiting at every corner.

### CustomEvent
**Meaning:** A script-created event carrying arbitrary `detail` data, dispatched with `dispatchEvent`. It is the way components announce things up the tree.
**Usage:** "Emit a `date-selected` CustomEvent and let the parent listen for it."
**Related:** event bubbling, dispatchEvent, custom element
**Plain:** An event you create yourself in code, carrying any extra data you choose, and send out from an item. It's how page pieces announce things to the items containing them.
**Simple:** A kid at a sleepover shouts "pizza's here, pepperoni!" and the parents downstairs hear both the news and the topping.

### Service worker
**Meaning:** A background script registered for an origin and scope that can intercept network requests, serve from the Cache Storage, and receive push events. It has no DOM and runs only while handling an event.
**Usage:** "The service worker serves the app shell from cache when the connection drops."
**Related:** Cache Storage, workbox, PWA, scope
**Plain:** A background script tied to a website that can catch the site's network requests, answer them from saved copies, and receive push notifications. It has no page access and runs only when something happens.
**Simple:** A doorman intercepts your deliveries; when the post office is closed, he hands you a copy from the storage room instead.

### Web worker (dedicated worker)
**Meaning:** A separate thread executing a script, communicating with the page by message passing or shared memory. It has no DOM and its own global scope.
**Usage:** "Move the hashing into a web worker so the form stays responsive."
**Related:** main thread, SharedWorker, structured clone, transferable
**Plain:** A separate background worker that runs a script alongside the page and talks to it by sending messages. It can't touch the page content and has its own separate set of variables.
**Simple:** You hire a helper to sort receipts in the back room while you keep greeting customers; you pass notes through the door.

### SharedWorker
**Meaning:** A worker shared by several documents of the same origin through a shared port, used for state that must exist once per origin. Browser support is limited, which keeps it rare.
**Usage:** "A SharedWorker gives every tab the same connection, one socket per origin."
**Related:** web worker, BroadcastChannel, MessagePort
**Plain:** A background worker shared by several open pages or tabs from the same website, used for things that should exist only once per site. Limited browser support makes it uncommon.
**Simple:** Three roommates share one landline in the hallway instead of each buying a separate phone line.

### Worklet
**Meaning:** A very small, constrained script running on a dedicated thread inside the rendering pipeline, such as an audio worklet, paint worklet, or animation worklet.
**Usage:** "The ripple effect is a paint worklet so it runs without touching the main thread."
**Related:** web worker, main thread, compositor layer
**Plain:** A worklet is a tiny, restricted script that runs on its own thread inside the browser's drawing or sound process, such as for custom audio, painting or animation.
**Simple:** A specialist who only paints stripes on cars stands right on the assembly line, doing that one small job.

### postMessage
**Meaning:** The cross-context message API between windows, iframes, and workers, delivering a clone of the payload. The receiving side must verify the sender's origin.
**Usage:** "The embedded iframe sends its height over `postMessage` with an origin check."
**Related:** structured clone, transferable, cross-origin
**Plain:** A way for windows, embedded frames and background workers to send each other messages. The receiver gets a copy of the data and should check which website it came from.
**Simple:** Passing a photocopied note between neighboring classrooms; the teacher checks whose handwriting it is before acting on it.

### Structured clone
**Meaning:** The copy algorithm used by `postMessage` and `structuredClone`: dates, maps, sets, typed arrays copy fine, functions and DOM nodes throw. A transfer list moves buffers instead of copying.
**Usage:** "The object with a function in it throws in `postMessage`, that is a structured clone failure."
**Related:** postMessage, transferable, serialization
**Plain:** The copying method the browser uses when sending data between windows or workers. It copies dates, lists and lookup tables, fails on functions and page items, and can move some data instead of copying.
**Simple:** A moving company happily packs your books and photos, but refuses to pack your pet goldfish or the house's windows.

### Transferable (transferred object)
**Meaning:** An object, typically an `ArrayBuffer`, peeled off the sender and handled to the receiver in a transfer list, so ownership changes rather than bytes copying.
**Usage:** "Transfer the buffer to the worker so you do not pay the copy."
**Related:** structured clone, ArrayBuffer, web worker
**Plain:** Some data, usually a block of raw bytes, can be handed over to another worker instead of copied. The sender loses access and the receiver now owns it.
**Simple:** Handing someone your house keys instead of cutting a copy: now they can open the door and you can't.

### IndexedDB
**Meaning:** The in-browser transactional object database, with indexes, cursors, and versioned schemas. It stores structured data and blobs far beyond the size of storage keys.
**Usage:** "The offline draft is held in IndexedDB because localStorage would exceed its quota."
**Related:** Cache Storage, localStorage, quota
**Plain:** A database built into the browser that stores structured data and files, with lookup indexes, step-by-step reading and versioned layouts. Changes happen in all-or-nothing batches, and it holds far more than simple storage.
**Simple:** A filing cabinet in your browser with labeled drawers and an index card system, big enough to keep entire photo albums offline.

### localStorage
**Meaning:** A synchronous, origin-scoped key-value store of strings persisting until cleared. It is shared by all tabs and reads block the main thread when the data is large.
**Usage:** "Do not use localStorage for the auth token, an XSS payload reads it straight."
**Related:** sessionStorage, IndexedDB, storage quota
**Plain:** A simple browser store of text values under names, kept per website until cleared. All tabs of the site share it, and reading lots of data pauses the page.
**Simple:** A sticky note on the fridge everyone in the house can read, which stays until someone peels it off.

### sessionStorage
**Meaning:** The same key-value store as localStorage but scoped to a single tab and cleared when it closes. Reloads keep the data, duplicated tabs get a copy.
**Usage:** "The multi-step checkout state belongs in sessionStorage, not the shared store."
**Related:** localStorage, tab lifecycle, IndexedDB
**Plain:** A simple browser store of text values under names, kept separately for each tab and erased when that tab closes. Reloading keeps the data, and duplicating a tab gives the new tab a copy.
**Simple:** A notepad tied to one table at a café: refill your coffee and it stays, leave and it's thrown away.

### Cache Storage
**Meaning:** The origin-scoped store of keyed Response objects used by service workers and the Cache API. It stores whole HTTP responses, which is what makes offline shells possible.
**Usage:** "Put the versioned asset bundle into Cache Storage during install."
**Related:** service worker, offline-first, ETag
**Plain:** A per-website browser store that saves complete web responses under names, used by service workers. Because whole responses are saved, a site can show its basic screens offline.
**Simple:** Saving whole newspaper pages in a scrapbook so you can reread them on a plane without any signal.

### History API
**Meaning:** `pushState`, `replaceState`, and `popstate`, which let a single-page app change the URL without a page load. The server still has to serve that path on a refresh.
**Usage:** "pushState the new filter, and make sure the rewrite rule serves it on reload."
**Related:** SPA, hash routing, deep link
**Plain:** Browser tools that let a single-page app change the address bar and back-button history without loading a new page. The server must still handle that address if someone reloads.
**Simple:** A board game app moves you to "Round 3" in the address bar; refresh, and the server must know what "Round 3" shows.

### fetch
**Meaning:** The promise-based HTTP API on `window` and worker scopes. It resolves for error statuses too, so callers must check `response.ok`.
**Usage:** "`fetch` did not throw, it returned a 404, check `response.ok`."
**Related:** AbortController, XHR, error handling
**Plain:** The browser's built-in way to request data over the web, giving a promise (a value that arrives later). It succeeds even when the server replies with an error, so you must check the reply's status.
**Simple:** A courier always returns from the store, so you must open the bag to see if it holds groceries or a "sold out" note.

### AbortController
**Meaning:** The standard way to cancel an in-flight fetch or stream through an `AbortSignal`. The aborted request rejects with an `AbortError`.
**Usage:** "Abort the previous search request when the user types again."
**Related:** fetch, AbortSignal, race condition
**Plain:** The standard way to cancel a web request or data stream that is still in progress, by sending it a cancel signal. The cancelled request then ends with a specific cancellation error.
**Simple:** You call the pizza place to cancel your first order once you decide on a different topping.

### XMLHttpRequest (XHR)
**Meaning:** The older callback-and-event HTTP API that fetch replaced, still in use for upload progress events. It supports progress, fetch does not.
**Usage:** "We kept XHR just for the upload progress bar."
**Related:** fetch, progress event, HTTP
**Plain:** The older browser way to make web requests, using events and callbacks, mostly replaced by fetch. It is still used because it reports upload progress, which fetch doesn't.
**Simple:** An old film camera kept around only because it shows how many shots are left, something the new one can't do.

### Event
**Meaning:** The object carrying the type, target, and phase information for anything the page listens to. It is dispatched to listeners from capture to target to bubbling.
**Usage:** "Read `event.currentTarget`, the handler is on the container, not the target."
**Related:** event bubbling, CustomEvent, addEventListener
**Plain:** An event is the object the browser hands to listeners when something happens, carrying its type, which item it hit, and which stage of travel it's in. It travels down to the item, then back up.
**Simple:** A delivery slip saying "package, apartment 4B, now in the lobby" as it moves through the building.

### Origin
**Meaning:** The scheme, host, and port triple that defines a security and storage boundary. Scripts from one origin cannot read another origin's DOM or storage.
**Usage:** "localhost:3000 and localhost:8080 are different origins, so localStorage is not shared."
**Related:** same-origin policy, CORS, cookie scope
**Plain:** An origin is the combination of protocol, website address and port number. It marks a boundary: scripts from one origin can't read another origin's page content or stored data.
**Simple:** Two shops in the same mall with different unit numbers keep separate locked storerooms, even though they share the hallway.

### Content Security Policy (basics)
**Meaning:** A response header or `http-equiv` meta tag that whitelists where scripts, styles, images, and frames may load from. Inline handlers and `eval` need explicit allowance.
**Usage:** "The meta CSP blocks the inline `onclick` the template attribute generates."
**Related:** CSP directive, nonce, mixed content
**Plain:** A setting the server sends with a page that lists which places scripts, styles, images and frames may load from. Inline scripts and running text as code are blocked unless explicitly allowed.
**Simple:** A venue guest list: only performers on the list get in, and walk-ins on the night aren't allowed unless named.

### Shadow DOM slotchange event
**Meaning:** An event fired on a slot when its assigned nodes change, letting the component react to newly projected content. It does not bubble.
**Usage:** "Refocus the first slotted input in the slotchange handler."
**Related:** slot, custom element, event bubbling
**Plain:** A signal fired on a component's slot (an opening that shows outside content) when the items placed in it change. The component can react, and the signal doesn't travel up to containing items.
**Simple:** A picture frame chimes when you swap the photo, so the frame can adjust its lighting.

### Will-change
**Meaning:** A CSS hint that an element is about to animate on a property, so the browser promotes it to its own layer early. Overusing it wastes memory on layers that never change.
**Usage:** "Keep `will-change` off until the animation starts, then remove it."
**Related:** compositing layer, stacking context, paint
**Plain:** A style hint telling the browser an element is about to animate a certain property, so it prepares a separate layer early. Using it too much wastes memory on layers that never change.
**Simple:** A stagehand wheels a prop onto its own cart before the scene; leave every prop on carts, and the backstage overflows.

### AJAX (Asynchronous JavaScript and XML)
**Meaning:** The technique of exchanging data with a server in the background from JavaScript, originally via XMLHttpRequest and now usually fetch with JSON, and updating part of the page without a full reload.
**Usage:** "The comment form posts via AJAX so the page doesn't jump back to the top."
**Related:** fetch API, XMLHttpRequest, JSON, single-page application (SPA)
**Plain:** A way for a web page to fetch or send information in the background and update just one part of the page without reloading everything.
**Simple:** Like a waiter refilling your glass without making you leave and re-enter the restaurant.

### browser DevTools (developer tools)
**Meaning:** The inspection and debugging tools built into browsers for viewing the DOM and styles, stepping through JavaScript, examining network requests, profiling performance and inspecting storage.
**Usage:** "Open DevTools, check the Network tab, the API is returning a 401."
**Related:** browser console (console.log), DOM (Document Object Model), DevTools (embedded), source map
**Plain:** A set of tools built into web browsers that lets developers look inside a page, see what it loads, and find and fix problems.
**Simple:** Like lifting a car's bonnet with gauges attached, so a mechanic can see what's happening.

### Canvas API (`<canvas>`)
**Meaning:** An HTML element and JavaScript API for immediate-mode 2D drawing of pixels, shapes, text and images onto a bitmap; WebGL and WebGPU use the same element for 3D. Drawn content has no DOM, so it needs separate accessibility handling.
**Usage:** "Render the 10,000-point chart on a canvas, SVG gets slow at that size."
**Related:** SVG (Scalable Vector Graphics), WebGL, requestAnimationFrame
**Plain:** A blank drawing area on a web page that code can paint pictures, charts or games onto, pixel by pixel.
**Simple:** Like a whiteboard the page draws on with markers; once drawn, the marks are just ink, not separate objects.

### UI component
**Meaning:** A reusable, self-contained piece of a user interface, such as a button, form field or card, that bundles its markup, styling and behaviour and is configured through inputs. Apps are built by composing components into trees.
**Usage:** "Make the date picker a shared UI component instead of copying it into each page."
**Related:** props (component properties), component state (UI state), design system, React
**Plain:** A ready-made building block of an app's screen, like a button or menu, that can be reused in many places.
**Simple:** Like a standard window design a builder can put into any house.

### browser console (console.log)
**Meaning:** The DevTools panel that shows messages logged by scripts with console.log, warn and error, along with browser errors and warnings, and lets developers run JavaScript against the live page.
**Usage:** "Check the console, there's an uncaught TypeError when the page loads."
**Related:** browser DevTools (developer tools), logging, source map
**Plain:** A panel in the browser's developer tools where web pages print messages and errors, and where developers can type commands to test things.
**Simple:** Like a car's dashboard warning lights plus a notepad where the mechanic can try things.

### DOM manipulation
**Meaning:** Changing a page at runtime from JavaScript by creating, updating, moving or removing DOM nodes and their attributes, styles and content. Frequent, unbatched changes can trigger costly layout and repaint.
**Usage:** "Batch the DOM manipulation in a fragment; appending 500 rows one by one forces layout each time."
**Related:** DOM (Document Object Model), DOM node, layout thrashing, virtual DOM
**Plain:** Using code to change a web page after it has loaded, like adding a new item to a list or hiding a message.
**Simple:** Like rearranging furniture in a room while guests are already inside.

### event listener (addEventListener)
**Meaning:** A function registered on a DOM target with addEventListener to run when a given event, such as click, input or keydown, fires on it or bubbles to it. Listeners must be removed when no longer needed to avoid leaks.
**Usage:** "Attach one event listener to the list and use delegation instead of one per row."
**Related:** event bubbling, event delegation, Passive event listener, callback (callback)
**Plain:** A bit of code that waits for something to happen on a web page, like a click or a key press, and then reacts.
**Simple:** Like a doorbell: nothing happens until someone presses it, then it rings.

### props (component properties)
**Meaning:** The inputs a parent passes to a child UI component, such as data values and callback functions. Props are read-only in the child; changing them from the parent re-renders the child with new values.
**Usage:** "Pass the user as a prop instead of reading it from global state inside the avatar."
**Related:** UI component, component state (UI state), prop drilling, React
**Plain:** Settings handed from one part of an app's screen to a smaller part inside it, telling it what to show.
**Simple:** Like a parent giving a child a shopping list: the child uses it but doesn't rewrite it.

### PWA (progressive web app)
**Meaning:** A web app that uses a web app manifest, a service worker and HTTPS so it can be installed to the home screen, work offline or on poor networks, and use some device features like push notifications.
**Usage:** "Make the field app a PWA so technicians can open it offline."
**Related:** service worker, web app manifest, offline-first
**Plain:** A website that can be installed like an app on a phone or computer and keeps working even with a weak or missing internet connection.
**Simple:** Like a takeaway menu you can keep in your drawer, not one you only see at the restaurant.

### component state (UI state)
**Meaning:** Data owned and updated by a UI component, such as whether a menu is open or what is typed in a field. Updating state causes the framework to re-render the component and its children.
**Usage:** "Keep the open/closed flag in component state; nothing else needs it."
**Related:** props (component properties), UI component, state management, Hooks (React / RN)
**Plain:** Information a part of the screen remembers about itself, like whether a menu is open. When it changes, that part redraws.
**Simple:** Like a light switch remembering whether it's on or off, and the room changing when you flip it.

### URL (Uniform Resource Locator)
**Meaning:** The address of a web resource, made of a scheme, host, optional port, path, query string and fragment, as in https://example.com/docs?q=css#top. It tells the client which protocol to use and where to find the resource.
**Usage:** "Put the filter state in the URL so people can share the search."
**Related:** percent-encoding (URL encoding), path parameter (route parameter), query string, DNS
**Plain:** A web address, like the one in a browser's address bar, that says exactly where something is on the internet.
**Simple:** Like a full postal address: country, city, street and flat number, each narrowing it down.
