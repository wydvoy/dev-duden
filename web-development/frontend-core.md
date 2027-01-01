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

### browser compatibility (Can I use)
**Meaning:** Whether a web platform feature works in the browsers a product supports. Teams check support tables like Can I use or MDN, define targets with browserslist, and use feature detection, polyfills or progressive enhancement for gaps.
**Usage:** "Can I use shows that API at 89 percent, so ship it behind feature detection."
**Related:** Polyfill, feature detection (capability detection), Progressive enhancement
**Plain:** Whether a website feature works in the different web browsers people use. Developers check online tables before relying on new features.
**Simple:** Like checking that a new plug fits the sockets in every country you travel to.

### browser engine (rendering engine, Blink, Gecko, WebKit)
**Meaning:** The core of a browser that parses HTML and CSS, runs layout and paints pages, usually paired with a JavaScript engine. Blink powers Chromium-based browsers, Gecko powers Firefox and WebKit powers Safari, and their differences drive cross-browser bugs.
**Usage:** "It renders fine in Blink but WebKit still lacks that CSS feature, so add a fallback."
**Related:** DOM, CSSOM, browserslist, Event loop
**Plain:** A browser engine is the part of a web browser that turns web page code into what you see on screen. A few engines power almost all browsers, and they behave slightly differently.
**Simple:** Different car brands often share the same few engine makers; the body differs, but what makes it move comes from one of a handful of suppliers.

### controlled component (controlled input)
**Meaning:** A form input whose current value comes from component state and is changed only through an event handler that updates that state. The state is the single source of truth, which makes validation and formatting on each keystroke straightforward.
**Usage:** "Make the email field a controlled component so we can trim spaces as the user types."
**Related:** uncontrolled component, props, component state, form validation
**Plain:** A controlled input is a form box whose content is held and managed by the app's code, not by the box itself. Every keystroke goes through the app first, which decides what shows.
**Simple:** A typist who writes only what you dictate: the page shows exactly what you said, so you can correct anything before it lands.

### data attributes (data-* attributes, dataset)
**Meaning:** Custom HTML attributes whose names start with data-, used to attach extra values to elements without non-standard markup. Scripts read them through the element's dataset property and CSS can select or display them.
**Usage:** "Put the product ID in a data attribute on the button so the click handler can read it."
**Related:** Element, CSS selector, querySelector, DOM
**Plain:** Data attributes let developers tuck small extra notes onto parts of a web page. The page doesn't show them, but the page's scripts can read them later.
**Simple:** A sticky label on the back of a framed photo saying when it was taken; visitors don't see it, but you can check it anytime.

### template directive (v-if, ngFor)
**Meaning:** A special attribute in a framework template that attaches behavior to an element, such as conditional rendering, looping or binding. Vue directives start with v- and Angular uses structural and attribute directives like *ngFor or ngClass.
**Usage:** "Swap the v-if for v-show, the panel toggles constantly and remounting is slow."
**Related:** Vue (Vue.js), Angular, Virtual DOM, Component
**Plain:** A directive is a special instruction added to a piece of a web page template. It tells the framework to show, hide, repeat or change that piece automatically.
**Simple:** A note on a recipe step saying 'repeat for each guest' or 'skip if vegetarian', changing what you do without rewriting the step.

### File API (FileReader, Blob, File)
**Meaning:** Browser APIs for working with binary data and files the user has selected. Blob represents immutable raw data, File extends it with a name and type, and FileReader or the newer blob.text() and blob.arrayBuffer() methods read the contents in the page.
**Usage:** "Read the CSV with the File API and preview it before we upload anything."
**Related:** object URL, drag and drop, IndexedDB, Web worker
**Plain:** The File API lets a web page read files you pick from your computer, like a photo or spreadsheet, without sending them anywhere first.
**Simple:** Handing a document to a clerk at the counter so they can glance through it before deciding whether to file it.

### infinite scroll (endless scrolling)
**Meaning:** A UI pattern that loads and appends the next page of items automatically as the user nears the end of a list, typically triggered by an IntersectionObserver on a sentinel element. It trades easy browsing for harder footers, deep links and accessibility.
**Usage:** "Infinite scroll needs list virtualization or the feed gets sluggish after a few hundred posts."
**Related:** Pagination, IntersectionObserver, virtual scrolling, lazy loading
**Plain:** Infinite scroll means a list keeps adding more items as you scroll down, instead of making you click to the next page.
**Simple:** A conveyor belt sushi bar that keeps sending plates as long as you stay seated, with no menu pages to flip.

### lifting state up
**Meaning:** Moving state that several components need into their closest common parent and passing it down as props with callbacks to change it. It keeps sibling components in sync from one source of truth.
**Usage:** "Both filters need the same date range, so lift the state up into the page component."
**Related:** props, component state, prop drilling, Hooks (React / RN)
**Plain:** When two parts of a screen need to share the same information, you store it in the part that contains both, and pass it down to each.
**Simple:** Two kids fighting over a shared toy: a parent holds it and decides who plays with it, so there is one toy and no confusion.

### offline support (offline-first, offline mode)
**Meaning:** Designing a web app to keep working without a network by caching assets and data locally, usually with a service worker and IndexedDB, and syncing changes when connectivity returns. Offline-first treats the local copy as primary.
**Usage:** "Drafts need offline support, so queue edits in IndexedDB and sync when we're back online."
**Related:** Service worker, IndexedDB, PWA (progressive web app), Cache Storage
**Plain:** Offline support means a website or app keeps working when the internet drops. It saves what it needs on your device and catches up once you're connected again.
**Simple:** Writing letters on a plane without Wi-Fi and having them send automatically when you land.

### pointer events (PointerEvent)
**Meaning:** A unified browser event model that covers mouse, touch and pen input through one set of events like pointerdown, pointermove and pointerup. Each event carries a pointer ID, type, pressure and contact size, so one handler supports all input devices.
**Usage:** "Switch the drawing canvas to pointer events and we get stylus pressure for free."
**Related:** touch events, drag and drop, Touch target, Event delegation
**Plain:** Pointer events let a web page react to a mouse, a finger or a stylus in the same way. Developers write one piece of code instead of one per device.
**Simple:** One doorbell that works whether you press it with a finger, an elbow or an umbrella tip.

### prop drilling
**Meaning:** Passing data through several layers of components that don't use it, only so a deeply nested child can receive it. It makes components verbose and coupled, and is usually solved with context, composition or a state store.
**Usage:** "We're prop drilling the user object through five levels, let's put it in context."
**Related:** props, lifting state up, Redux (Mobile), Component
**Plain:** Prop drilling is handing a piece of information down through many layers of screen parts that don't need it, just so the bottom one gets it.
**Simple:** Passing a note along a row of ten people in a cinema when only the person at the end wants it.

### Push API (web push)
**Meaning:** A browser API that lets a service worker receive messages from a server through the browser vendor's push service, even when the site isn't open. Combined with the Notifications API it delivers web push notifications, and it requires user permission and a subscription.
**Usage:** "Send the reminder through the Push API so it arrives even if the tab is closed."
**Related:** Service worker, Notifications API, push notifications (remote notifications), PWA (progressive web app)
**Plain:** The Push API lets a website send you messages even when you don't have it open, as long as you agreed to receive them.
**Simple:** Signing up for a shop's text alerts: they can reach you about a restock without you visiting the shop.

### querySelector (querySelectorAll)
**Meaning:** DOM methods that return the first element, or a static NodeList of all elements, matching a CSS selector within a document or element. They replaced most uses of older lookups like getElementById and getElementsByClassName.
**Usage:** "Scope the querySelector to the modal, otherwise it grabs the first button on the page."
**Related:** CSS selector, NodeList, Element, DOM
**Plain:** querySelector is a command scripts use to find parts of a web page by describing them, for example 'the first red button inside the menu'.
**Simple:** Asking a librarian for 'the first blue book on the top shelf of the history section' instead of giving its exact catalog number.

### reactivity (reactive state)
**Meaning:** A model where the framework tracks which data each piece of UI or computed value depends on and automatically updates them when that data changes. It is implemented with proxies, signals or observables, as in Vue, Svelte and Solid.
**Usage:** "Mutating the array in place broke reactivity, the view never updated."
**Related:** observable, Virtual DOM, component state, Vue (Vue.js)
**Plain:** Reactivity means the screen updates itself when the information behind it changes, without anyone telling it to redraw.
**Simple:** A spreadsheet total that changes the moment you edit any of the numbers it adds up.

### reducer (state reducer)
**Meaning:** A pure function that takes the current state and an action and returns the next state without mutating the input. Reducers centralize update logic and power useReducer and Redux-style stores, which makes state changes predictable and testable.
**Usage:** "Move the cart logic into a reducer, those six setState calls keep drifting out of sync."
**Related:** Redux (Mobile), Hooks (React / RN), component state, State machine (FSM)
**Plain:** A reducer is a small rule that says how information should change: given what it looks like now and what just happened, it returns the new version.
**Simple:** A bank statement rule: old balance plus this deposit gives the new balance, and the old record is never scribbled over.

### React Suspense (Suspense boundary)
**Meaning:** A React component that shows fallback content while something inside it is still loading, such as lazily loaded code or data from a supporting framework. It lets loading states be declared at boundaries and enables streaming server rendering.
**Usage:** "Wrap the chart in Suspense so the rest of the dashboard renders while it loads."
**Related:** React, lazy loading, Code splitting, Hydration
**Plain:** Suspense lets a web page show a placeholder, like a spinner, for a part that's still loading, while the rest of the page appears normally.
**Simple:** A restaurant bringing bread while your main course cooks, so you're not left staring at an empty table.

### URL fragment (hash, fragment identifier)
**Meaning:** The part of a URL after the # sign, which identifies a location or state inside the page. Browsers never send it to the server; they use it to scroll to an element ID, and single-page apps once used it for routing.
**Usage:** "The fragment never reaches the server, so the backend can't see #section-3."
**Related:** URL (Uniform Resource Locator), client-side routing, percent-encoding (URL encoding)
**Plain:** A URL fragment is the bit after the # in a web address. It points to a spot within the page and stays in your browser rather than being sent to the website.
**Simple:** A page number scribbled on a sticky note in a book: it tells you where to open, but the library never needs to know.

### web app manifest (manifest.json, manifest.webmanifest)
**Meaning:** A JSON file linked from a page that describes a web app's name, icons, start URL, theme colors and display mode. Browsers use it to make the site installable and to present it like a native app as a PWA.
**Usage:** "The install prompt isn't showing because the manifest is missing a 512-pixel icon."
**Related:** PWA (progressive web app), Service worker, offline support
**Plain:** A web app manifest is a small settings file that tells your phone or computer how to install a website like an app: its name, icon and colors.
**Simple:** The label and photo on a packet of seeds, telling the store how to display it and the gardener what to expect.

### BroadcastChannel API
**Meaning:** A browser API that lets same-origin tabs, windows, iframes and workers send messages to each other by joining a named channel. It is commonly used to sync logout, theme or cache state across open tabs.
**Usage:** "Post a logout on the BroadcastChannel so every open tab clears the session."
**Related:** Web worker (dedicated worker), Service worker, localStorage
**Plain:** BroadcastChannel lets several open tabs of the same website talk to each other, so a change in one can update the others.
**Simple:** An office intercom: announce once and everyone in the same building hears it, but people in other buildings don't.

### Clipboard API (navigator.clipboard)
**Meaning:** The asynchronous browser API for reading and writing the system clipboard, with methods like writeText and read. It requires a secure context and typically user activation or permission, and replaced the older document.execCommand('copy').
**Usage:** "Use navigator.clipboard.writeText for the copy button and drop the execCommand hack."
**Related:** clipboard, clipboard privacy (sensitive content), Permissions-Policy (Feature-Policy)
**Plain:** The Clipboard API lets a website copy text or images to your clipboard, or paste from it, usually only after you click something or give permission.
**Simple:** A 'copy link' button that puts the address on your clipboard so you can paste it into a message.

### HTML Drag and Drop API (HTML5 DnD)
**Meaning:** The native browser API for dragging elements and files using draggable attributes and events like dragstart, dragover and drop, with data passed through a DataTransfer object. It handles dropping files from the desktop but is awkward on touch devices.
**Usage:** "File drops work through the native DnD API, but we use pointer events for reordering cards on mobile."
**Related:** drag and drop (drag-drop), File API, pointer events
**Plain:** This is the browser's built-in way to let you drag things on a web page and drop them somewhere else, including dragging files in from your computer.
**Simple:** Dragging a photo from your desktop onto an email to attach it.

### Geolocation API
**Meaning:** A browser API that returns the device's location through navigator.geolocation, using GPS, Wi-Fi or IP data depending on the device. It requires a secure context and explicit user permission, and accuracy varies widely.
**Usage:** "Fall back to postcode search if the user denies the Geolocation API prompt."
**Related:** Permissions, privacy, Mobile web
**Plain:** The Geolocation API lets a website ask where you are. Your browser asks for your permission first, then shares your approximate location.
**Simple:** A taxi app asking 'Use my current location?' before it fills in your pickup address.

### higher-order component (HOC)
**Meaning:** A function that takes a component and returns a new component wrapping it with extra props or behavior, such as data loading or authorization. It was a common React reuse pattern and has largely been replaced by hooks.
**Usage:** "That withAuth HOC can become a useAuth hook and drop a layer of wrappers."
**Related:** render props, Hooks (React / RN), Component, React
**Plain:** A higher-order component is a helper that takes a piece of a screen and returns an upgraded version with extra abilities added around it.
**Simple:** Putting a phone into a case that adds a battery: same phone, now with an extra feature wrapped around it.

### Notifications API (web notifications)
**Meaning:** A browser API for showing system-level notifications from a web page or service worker, with a title, body, icon and actions. The user must grant permission, and paired with the Push API it can notify even when the site is closed.
**Usage:** "Only ask for notification permission after the user enables reminders, not on page load."
**Related:** Push API, Service worker, Permissions
**Plain:** The Notifications API lets a website pop up messages in your device's notification area, after you agree to allow them.
**Simple:** Your calendar website showing 'Meeting in 5 minutes' in the corner of your screen while you're in another app.

### object URL (blob URL, createObjectURL)
**Meaning:** A temporary blob: URL created with URL.createObjectURL that points at an in-memory Blob or File, so it can be used as an image source or download link. It stays valid until revoked with revokeObjectURL or the page unloads.
**Usage:** "Revoke the object URL after the preview loads or we leak every image the user picked."
**Related:** File API, URL (Uniform Resource Locator), memory leak
**Plain:** An object URL is a temporary web address that points to a file held in the browser's memory, so a page can show or download it without uploading it.
**Simple:** A coat check ticket: it points to your coat for the evening and is useless once you hand it back.

### render props
**Meaning:** A React pattern where a component receives a function prop and calls it to decide what to render, passing in its internal state. It shares behavior like mouse tracking or data fetching between components; hooks replaced most uses.
**Usage:** "The table takes a render prop for each row so callers control the cell layout."
**Related:** higher-order component, Hooks (React / RN), props, React
**Plain:** Render props is a way for one screen part to share its information with another by asking, 'tell me how you'd like this shown, and I'll fill in the details.'
**Simple:** A photo booth that takes the pictures but lets you choose the frame design for the prints.

### touch events (touchstart, touchmove, touchend)
**Meaning:** The older browser event family for touchscreens, reporting lists of touch points through touchstart, touchmove, touchend and touchcancel. Pointer events now cover touch, mouse and pen together, but touch events still matter for multi-touch gestures and legacy code.
**Usage:** "Mark the touchmove listener passive so scrolling doesn't stutter."
**Related:** pointer events, Touch target, Main thread
**Plain:** Touch events are the signals a web page receives when fingers touch, move on or leave a touchscreen.
**Simple:** A piano that notes exactly when each finger presses, slides and lifts off the keys.

### uncontrolled component (uncontrolled input)
**Meaning:** A form input that keeps its own value in the DOM, with the code reading it only when needed through a ref or form submission. It needs less code and fewer re-renders than a controlled component but offers less control during typing.
**Usage:** "The file input has to be an uncontrolled component, React can't set its value."
**Related:** controlled component, DOM, form validation
**Plain:** An uncontrolled input is a form box that keeps track of its own content. The app only looks at what's typed when it needs it, like when you press submit.
**Simple:** Filling out a paper form yourself and handing it in at the end, rather than having a clerk check each line as you write.

### user-agent sniffing (UA sniffing, browser sniffing)
**Meaning:** Detecting a browser, device or OS by parsing the User-Agent header string and branching behavior on it. It is fragile because UA strings are spoofed, frozen and inconsistent; feature detection or User-Agent Client Hints are preferred.
**Usage:** "Don't UA-sniff for Safari, just feature-detect the API and fall back."
**Related:** Header: User-Agent, progressive enhancement, browserslist
**Plain:** User-agent sniffing means a website guesses your browser or device from the name tag your browser sends. It's unreliable because that tag is often vague or faked.
**Simple:** A shop guessing your age from your clothes instead of asking for ID; usually close, often wrong.

### View Transitions API
**Meaning:** A browser API that animates between two DOM states, or between pages in a multi-page app, by snapshotting the old and new views and cross-fading or morphing them with CSS. It enables app-like transitions with little script.
**Usage:** "Use the View Transitions API so the thumbnail morphs into the hero image on navigation."
**Related:** CSS animation (@keyframes rule), CSS transition, Web Animations API
**Plain:** The View Transitions API lets a website animate smoothly from one screen to the next, like a picture growing into a full page, instead of jumping abruptly.
**Simple:** A slideshow that fades and slides between photos instead of snapping straight from one to the next.

### Web Animations API (WAAPI)
**Meaning:** A browser API that creates and controls keyframe animations from JavaScript with element.animate(), using the same engine as CSS animations. It allows pausing, reversing, seeking and awaiting animations, which CSS alone can't easily do.
**Usage:** "Use WAAPI for the drawer so we can reverse it mid-animation when the user taps again."
**Related:** CSS animation (@keyframes rule), CSS transition, requestAnimationFrame
**Plain:** The Web Animations API lets a page's code create and control animations directly, including pausing, rewinding or speeding them up.
**Simple:** A video remote for page movements: play, pause, rewind or skip ahead instead of letting it just run once.

### Web Audio API (AudioContext)
**Meaning:** A browser API for generating, processing and analyzing audio through a graph of nodes such as sources, gains, filters and analysers inside an AudioContext. It is used for games, music apps and visualizers, and must be resumed after a user gesture.
**Usage:** "The Web Audio context stays suspended until the first click, so start playback from the button handler."
**Related:** DSP (Digital Signal Processing), audio bank (sound bank), WebRTC (Web Real-Time Communication)
**Plain:** The Web Audio API lets a web page make, mix and change sound, such as adding echo or drawing a sound wave, right in the browser.
**Simple:** A mixing desk inside the browser: plug in sounds, turn knobs for volume and effects, and send the result to the speakers.

### debouncing and throttling (debounce, throttle)
**Meaning:** Two ways to limit how often a handler runs. Debouncing waits until events have stopped for a set time, while throttling runs at most once per interval during a steady stream of events.
**Usage:** "Debounce the search box by 300 milliseconds and throttle the scroll handler."
**Related:** event listener, requestAnimationFrame, INP, polling
**Plain:** Two ways to stop a program reacting to every tiny event: wait for a pause, or react only every so often.
**Simple:** A lift door that waits until people stop walking in, versus a bus that leaves every ten minutes.

### Navigation API (window.navigation)
**Meaning:** A browser API for single-page routing that fires one navigate event for links, form submissions, back and forward and scripted navigation. An app can intercept it, unlike the older History API, which needs link click handlers.
**Usage:** "Move the router to the Navigation API and delete the global click listener."
**Related:** History API, client-side routing, View Transitions API, SPA
**Plain:** A browser feature that tells a web app about every move between pages in one place.
**Simple:** One receptionist who sees every visitor, instead of a guard at each door.

### contenteditable (editable region)
**Meaning:** An HTML attribute that lets users edit an element's content directly in the page. It is the base of many rich text editors, but browsers differ in the markup they produce, so editors usually keep their own document model.
**Usage:** "Don't store raw contenteditable HTML, let the editor library normalise it first."
**Related:** rich text editor, HTML attribute, HTML sanitisation, DOM manipulation
**Plain:** A switch that lets people type straight into a part of a web page.
**Simple:** Handing out a printed page with a pencil and saying "write on it".

### Page Visibility API (visibilitychange)
**Meaning:** A browser API that reports whether a tab is visible or hidden and fires an event when that changes. Apps use it to pause polling or video and to save state, since the change to hidden is often the last reliable event.
**Usage:** "Stop polling on visibilitychange, background tabs are half our traffic."
**Related:** sendBeacon, bfcache, polling, requestAnimationFrame
**Plain:** A way for a page to know whether you are looking at it or have switched to another tab.
**Simple:** A street performer who takes a break when the audience walks away.

### sendBeacon (Beacon API, navigator.sendBeacon)
**Meaning:** A browser method that queues a small POST request to be sent in the background, even as the page is being left. It suits analytics, but the script cannot read the response.
**Usage:** "Send the metrics with sendBeacon when the page becomes hidden, not on unload."
**Related:** Page Visibility API, RUM, fetch
**Plain:** A way for a page to post a last small message while you are leaving it.
**Simple:** Dropping a postcard in the box on the way to the airport.

### File System Access API (showOpenFilePicker)
**Meaning:** A browser API that lets a web app, after the user picks a file or folder, read it and save changes back to the same place. Support for the pickers is limited to some browsers, so apps need a download fallback.
**Usage:** "Use the File System Access API where available, otherwise fall back to a download."
**Related:** OPFS, File API, PWA, browser compatibility
**Plain:** A way for a website to open a file from your computer and save it back, once you allow it.
**Simple:** Lending a colleague one folder from your cabinet, not the key to the office.

### OPFS (Origin Private File System)
**Meaning:** A storage area private to a site's origin, with fast file access from web workers and no permission prompt. It is not visible as normal files to the user and commonly backs in-browser databases such as SQLite compiled to WebAssembly.
**Usage:** "Put the SQLite file in OPFS and run the queries in a worker."
**Related:** IndexedDB, File System Access API, Web worker, WebAssembly
**Plain:** A hidden storage space a website can use on your device for its own files.
**Simple:** A staff locker at work: yours to use, but not on show in the lobby.

### Web Locks API (navigator.locks)
**Meaning:** A browser API that lets tabs and workers of the same origin request a named lock and run code while holding it. It prevents several tabs from doing the same work, such as refreshing a token at once.
**Usage:** "Wrap the token refresh in a web lock so only one tab does it."
**Related:** mutex, SharedWorker, BroadcastChannel API, token refresh
**Plain:** A way for several open tabs of a site to take turns.
**Simple:** The key to a petrol station toilet: only one person can hold it.

### Web Share API (navigator.share)
**Meaning:** A browser API that opens the operating system's share sheet for a link, text or files. It needs a user action such as a click, and support varies by platform.
**Usage:** "Show the native share button when navigator.share exists, otherwise copy the link."
**Related:** Clipboard API, PWA, browser compatibility
**Plain:** A way for a website to open your device's normal share menu.
**Simple:** Handing a letter to the hotel desk and letting them choose the courier.

### React Context (context provider)
**Meaning:** A React feature that passes a value from a provider to any component below it without threading props through each level. Every consumer re-renders when the value changes, so fast-changing state is often better kept elsewhere.
**Usage:** "Put the theme in React Context, but keep the cursor position out of it."
**Related:** prop drilling, global state, Zustand, unnecessary re-render
**Plain:** A way to share information with many parts of a page without handing it down step by step.
**Simple:** A notice board everyone in the building can read, instead of whispering from floor to floor.

### custom hook (React custom hook)
**Meaning:** A JavaScript function, named with the prefix use, that calls other React hooks to package reusable stateful logic. Each component that calls it gets its own independent state.
**Usage:** "Move the resize logic into a custom hook called useElementSize."
**Related:** Hooks, side effect, higher-order component, component state
**Plain:** A reusable bundle of behaviour that several parts of a page can use.
**Simple:** A recipe card: everyone cooks from the same card but has their own pot.

### stale closure (stale state in callbacks)
**Meaning:** A bug where a function keeps using variables captured when it was created, although newer values exist. In React it often comes from a timer or effect with a missing dependency.
**Usage:** "The counter sticks at one because the interval has a stale closure over count."
**Related:** lambda capture, custom hook, side effect
**Plain:** A mistake where code keeps working with old information it remembered earlier.
**Simple:** Shopping from last week's list while the new one hangs on the fridge.

### useMemo and useCallback (React memoization)
**Meaning:** React hooks that cache a computed value or a function between renders until a dependency changes. They help with expensive work or memoized children, but add noise when used everywhere.
**Usage:** "Drop that useMemo, adding two numbers is cheaper than comparing the dependencies."
**Related:** memoization, unnecessary re-render, React Compiler, custom hook
**Plain:** A way to keep a result and reuse it as long as nothing it depends on has changed.
**Simple:** Keeping yesterday's sum on a sticky note until one of the numbers changes.

### React portal (createPortal)
**Meaning:** A React feature that renders a component's output into a different DOM node while keeping it in the same place in the React tree. Modals use it to escape clipping parents, and events still bubble to the React parent.
**Usage:** "Render the dropdown through a portal, the table's overflow is cutting it off."
**Related:** dialog element, stacking context, CSS overflow, event bubbling
**Plain:** A way to show part of a page somewhere else while it still belongs to its original section.
**Simple:** A presenter on a big screen outside the hall who still answers to the event inside.

### React transition (startTransition, useTransition)
**Meaning:** A React mechanism that marks a state update as non-urgent, so rendering it can be interrupted by typing or clicking. The old view stays on screen, with a pending flag, until the new one is ready.
**Usage:** "Wrap the filter update in startTransition so typing stays responsive."
**Related:** React Suspense, INP, optimistic UI, View Transitions API
**Plain:** A way to tell a page that some updates can wait while it answers you first.
**Simple:** A cashier who serves the customer at the till before restocking shelves.

### reactive signals (fine-grained reactivity)
**Meaning:** Reactive values that record which computations read them, so a change updates only those dependents instead of re-rendering a whole component tree. Solid, Preact, Angular and Svelte runes use this model.
**Usage:** "With signals, only the price text updates when the quantity changes."
**Related:** reactivity, Virtual DOM, SolidJS, unnecessary re-render
**Plain:** Values that know who uses them and tell exactly those parts when they change.
**Simple:** A newsletter sent to subscribers only, rather than knocking on every door.

### Zustand (React state store)
**Meaning:** A small state management library for React that keeps state in a store outside the component tree and exposes it through a hook with selectors. It needs far less setup than classic Redux and no provider.
**Usage:** "Use Zustand for the editor state and leave server data in the query cache."
**Related:** Redux, React Context, global state, TanStack Query
**Plain:** A small tool for keeping a web app's shared information in one place.
**Simple:** A shared fridge in a flat: anyone can take what they need or put something back.

### server state vs client state
**Meaning:** A distinction between data owned by a backend, of which the browser holds a possibly outdated copy, and data that lives only in the interface, such as an open menu. Server state needs caching, refetching and invalidation; client state does not.
**Usage:** "Half our Redux store is server state, move it to a query library."
**Related:** TanStack Query, stale-while-revalidate, component state, optimistic UI
**Plain:** The difference between information borrowed from a server and information that only exists on your screen.
**Simple:** The library's book on your desk versus the bookmark you put in it.

### rich text editor (WYSIWYG editor)
**Meaning:** A text field that lets users format content visually with headings, lists, links and images. Production editors keep a structured document model, and saved HTML must still be sanitized before display.
**Usage:** "Store the rich text editor content as JSON and render HTML from it."
**Related:** contenteditable, HTML sanitisation, CMS, CRDT
**Plain:** A writing box on a website with buttons for bold, lists and pictures.
**Simple:** Writing in a word processor instead of on a typewriter.

### WebMCP (page tools for AI agents)
**Meaning:** A proposed browser API with which a page can expose its functions as described tools that AI agents call directly, instead of guessing from the visual interface. It is still experimental, so sites need to work without it.
**Usage:** "Expose the booking search through WebMCP so an agent doesn't have to click through the calendar."
**Related:** MCP, tool calling, browser compatibility, accessibility tree
**Plain:** A proposed way for websites to tell AI assistants what they can do and how to ask for it.
**Simple:** A restaurant handing a delivery service an order form instead of making it read the menu through the window.

### browser extension (add-on, Manifest V3)
**Meaning:** A small program installed into the browser that can change pages, add buttons or react to browser events within the permissions it declares. Current Chrome extensions use Manifest V3, which replaces persistent background pages with service workers and bans remotely hosted code.
**Usage:** "Our browser extension only needs access to the active tab, don't request all sites."
**Related:** content script, service worker, web app manifest, least privilege
**Plain:** A small extra you install in your browser to give it new abilities.
**Simple:** A clip-on lamp for a book: the book stays the same, you just read it better.

### content script (extension content script)
**Meaning:** A browser extension script that runs inside web pages and can read and change their DOM. It lives in an isolated JavaScript world and passes messages to the extension's other parts for privileged work.
**Usage:** "The content script finds the price, then messages the service worker to do the lookup."
**Related:** browser extension, DOM manipulation, postMessage, service worker
**Plain:** The part of a browser add-on that works directly on the page you are viewing.
**Simple:** An interpreter sitting at the table with you, phoning the office when something needs approval.

### browser
**Meaning:** The program that requests web pages, turns HTML, CSS and JavaScript into what you see, and keeps each site isolated from the others. For web developers it is the runtime to build and test for, and its developer tools are the main debugging aid.
**Usage:** "It works on your machine, but which browser and version is the customer on?"
**Related:** rendering engine, JavaScript engine, DevTools, web page
**Plain:** A browser is the app you use to visit websites, such as Chrome, Firefox or Safari.
**Simple:** Like a TV set for websites: the content is sent from far away, and the set turns it into a picture.

### website and web app
**Meaning:** A website is a collection of pages mainly for reading, such as a blog or company site. A web app is mainly for doing things, such as editing documents or booking, and keeps more state and logic. The line between them is fluid.
**Usage:** "This is a web app, not a website, so people stay logged in and expect nothing to get lost."
**Related:** web page, single-page application (SPA), progressive web app (PWA), frontend
**Plain:** A website mostly tells you things. A web app lets you get work done in the browser.
**Simple:** A printed brochure compared with a ticket machine: one you read, the other you operate.

### web page
**Meaning:** A single document shown by a browser at one URL, usually built from HTML with its stylesheets, scripts and images. In single-page applications one HTML document can present many views that feel like separate pages.
**Usage:** "The pricing page is a plain web page, there's no need to load the whole app for it."
**Related:** URL, HTML, website and web app, single-page application (SPA)
**Plain:** A web page is one screen's worth of a website, reached at its own address. It can be longer than your screen.
**Simple:** One leaf in a magazine, where the magazine is the website and the page number is the address.

### state (application state)
**Meaning:** The data that decides what a web page currently shows, such as the logged-in user, cart items, an open menu or form input. Frontend frameworks redraw the interface when it changes, and part of it may live on the server or in the URL.
**Usage:** "The badge shows three items and the cart shows two, we're keeping that state in two places."
**Related:** state management, re-render, props, URL state (state in query parameters)
**Plain:** State is what the app remembers right now, such as what you typed or which tab is open. The screen is drawn from it.
**Simple:** A scoreboard: change the numbers in the record, and what everyone sees changes with it.

### client-side and server-side
**Meaning:** Client-side code runs in the user's browser and can react instantly, but the user can read and change it. Server-side code runs on your servers, where secrets, permission checks and database access belong.
**Usage:** "Validate it client-side for quick feedback, but check it again server-side or anyone can skip it."
**Related:** frontend, backend, input validation, server-side rendering (SSR)
**Plain:** Some code of a website runs on your own device, and some on the company's computer far away. Only the second kind can be trusted with secrets.
**Simple:** Filling in a form at home versus the clerk checking it at the office. You can scribble anything at home.

### parsing (HTML parser)
**Meaning:** The browser reading HTML text and building the DOM tree from it, piece by piece as it arrives. The HTML parser repairs many mistakes by fixed rules, and an ordinary script tag without defer or async pauses it.
**Usage:** "The parser closes your p tag as soon as it sees the div, that's why the layout looks odd."
**Related:** DOM, render-blocking resource, defer attribute, HTML validator (W3C validator)
**Plain:** The browser reads the page's code from top to bottom and builds an internal family tree of everything on the page.
**Simple:** Like assembling furniture while reading the instructions line by line, and guessing sensibly when a line is garbled.

### rendering pipeline (style, layout, paint, composite)
**Meaning:** The browser's steps from code to pixels: calculate styles, compute sizes and positions, paint the drawing instructions into pixels and composite the layers. Changing transform or opacity can often skip layout and paint, which makes animations smoother.
**Usage:** "Animate transform instead of left, so the browser doesn't redo layout on every frame."
**Related:** reflow, repaint, compositing layer, DOM
**Plain:** To show a page, the browser first works out the looks, then where things go, then draws them and stacks the drawings.
**Simple:** Planning a poster: choose colors, measure where each item goes, paint, then lay the transparent sheets on top of each other.

### tab and window (browsing context)
**Meaning:** Each tab or window holds its own browsing context with a separate document, JavaScript variables and history. Pages of the same origin still share cookies and localStorage, while sessionStorage stays with one tab.
**Usage:** "Logging out in one tab doesn't update the other, we need to tell it through a BroadcastChannel."
**Related:** sessionStorage, BroadcastChannel, same-origin policy, iframe
**Plain:** Two tabs with the same site are like two separate copies running side by side. They share some saved things, such as your login, but not what is on screen.
**Simple:** Two notepads from the same office: each has its own scribbles, but both use the same filing cabinet.

### top layer
**Meaning:** A browser layer drawn above the whole page, used by modal dialogs, popovers and fullscreen elements. Elements in it aren't clipped by parent overflow and aren't affected by z-index values in the rest of the page.
**Usage:** "Use the native dialog, it goes into the top layer and you can stop raising the z-index."
**Related:** dialog element, popover attribute, z-index, stacking context
**Plain:** It is a special level above everything else on a page, where pop-ups can sit without being hidden behind other things.
**Simple:** A pane of glass laid over a desk: whatever you put on the glass stays above all the papers underneath.

### incognito mode (private browsing)
**Meaning:** A browser mode with a temporary profile whose cookies, storage and history are discarded when it is closed. Developers use it to test as a new, logged-out visitor, usually without extensions. It doesn't hide traffic from the network or the website.
**Usage:** "Open it in incognito to see whether the bug comes from an old cookie."
**Related:** cookie, localStorage, browser cache, hard refresh (empty cache and reload)
**Plain:** A private window forgets what you did once you close it. Websites and your internet provider can still see your visit.
**Simple:** Writing on a whiteboard that gets wiped when you leave. People who watched you still saw it.

### hard refresh (empty cache and reload)
**Meaning:** Reloading a page while skipping or clearing cached files, so the browser fetches fresh copies. It is the usual check when a deployed change doesn't appear, though a CDN can still serve old content and a service worker may show its old copy again on the next normal load.
**Usage:** "Do a hard refresh, your browser is still holding last week's stylesheet."
**Related:** browser cache, cache busting, service worker, CDN
**Plain:** The browser keeps copies of files to load faster. A hard refresh makes it fetch them again.
**Simple:** Instead of eating the leftovers in the fridge, you cook the dish fresh.

### service worker lifecycle (install, activate, skipWaiting)
**Meaning:** The stages a service worker passes through. A new version installs, then waits until no pages use the old one before activating. Calling skipWaiting() ends the wait, and clients.claim() lets it control pages that are already open.
**Usage:** "Users still see the old version because the new worker is stuck in waiting until every tab is closed."
**Related:** service worker, Cache API, progressive web app (PWA), Workbox
**Plain:** A website can install a helper script that works offline. A new helper normally waits until the old one is no longer in use before taking over.
**Simple:** A new shift worker stands by until the previous one finishes, unless told to take over right now.

### Workbox
**Meaning:** A set of JavaScript libraries from Google for building service workers. It provides ready caching strategies, such as cache first or network first, precaching of build files and helpers for routing requests and retrying failed ones.
**Usage:** "Let Workbox precache the build output, writing the cache cleanup by hand is asking for trouble."
**Related:** service worker, caching strategy, progressive web app (PWA), background sync
**Plain:** Workbox is a toolkit that makes it easier for websites to keep working without an internet connection.
**Simple:** A ready-made emergency kit: you don't have to decide from scratch what to store for a power cut.

### background sync
**Meaning:** A browser feature where a service worker is woken after connectivity returns, to send data that couldn't be sent earlier, even if the page has been closed. Support is limited to some browsers, so apps also need a fallback.
**Usage:** "Queue the comment in IndexedDB and register a background sync, so it goes out once the train leaves the tunnel."
**Related:** service worker, IndexedDB, offline first, retry
**Plain:** If you press send while offline, the site remembers it and sends it later when the connection is back.
**Simple:** A letter left in your outbox that gets mailed automatically the next time the mail carrier passes.

### add to home screen (beforeinstallprompt)
**Meaning:** Installing a web app so it gets its own icon and window. Chromium-based browsers can fire the beforeinstallprompt event, which lets the site offer its own install button. On iPhone and iPad users add it through the browser's menu instead.
**Usage:** "Catch beforeinstallprompt and show the install button only after the user has finished their first order."
**Related:** progressive web app (PWA), web app manifest, service worker, standalone display mode
**Plain:** You can put some websites on your phone's start screen so they open like normal apps.
**Simple:** Pinning a favorite shop's card to your wall so you reach it in one tap instead of searching.

### storage quota (QuotaExceededError)
**Meaning:** The limit a browser puts on how much data one origin may store. Writing past it throws QuotaExceededError. Web Storage allows only a few megabytes, while IndexedDB and the Cache API usually allow far more, depending on browser and disk space.
**Usage:** "Catch the QuotaExceededError around that write, people with full phones are losing their drafts."
**Related:** localStorage, IndexedDB, Cache API, storage eviction (persistent storage)
**Plain:** A website only gets a certain amount of space on your device. When it is full, saving more fails.
**Simple:** A gym locker: it holds a bag or two, and trying to stuff in a bicycle simply doesn't work.

### storage eviction (persistent storage)
**Meaning:** The browser deleting a site's stored data on its own, typically when disk space runs low or, in some browsers, after long inactivity. A site can ask with navigator.storage.persist() to be kept, but data that matters should also live on the server.
**Usage:** "Don't treat IndexedDB as the only copy, the browser can evict it without asking."
**Related:** storage quota (QuotaExceededError), IndexedDB, Cache API, offline first
**Plain:** Data a website saves on your device can vanish if space runs short. Sites can ask to be spared.
**Simple:** A shared office fridge that gets cleared out when it's too full, unless your box has a keep label.

### Dexie.js (IndexedDB wrapper)
**Meaning:** A JavaScript library that wraps the browser's IndexedDB database in a simpler, promise-based API. It adds readable queries, bulk operations, transactions and schema versioning for upgrades.
**Usage:** "With Dexie the offline todo list is a few lines, raw IndexedDB needed a page of event handlers."
**Related:** IndexedDB, Promise, offline first, schema migration
**Plain:** Browsers have a built-in database that is awkward to use. Dexie makes saving and finding data in it much easier.
**Simple:** A friendly receptionist in front of a confusing archive: you ask plainly and they fetch the folder.

### URL state (state in query parameters)
**Meaning:** Keeping view settings such as filters, search text, sorting or page number in the address's query string. The view then survives a reload, works with the back button and can be shared as a link.
**Usage:** "Put the filters in the URL, so support can send a colleague exactly what they're looking at."
**Related:** query string (query parameters), History API, state (application state), deep link
**Plain:** The web address itself notes what you have selected. Send the link to a friend and they see the same view.
**Simple:** A shared map link that already contains the zoom and the pin, not just the map.

### form state (dirty, touched)
**Meaning:** Bookkeeping that form libraries keep per field. Dirty means the value differs from its starting value, touched means the user has focused and left the field. It controls when to show errors and whether to warn about unsaved changes.
**Usage:** "Only show the email error once the field is touched, not while the page is still empty."
**Related:** form validation, focus and blur events, controlled component, state (application state)
**Plain:** The app notes which boxes in a form you have visited and which you changed, so it doesn't scold you too early.
**Simple:** A teacher who only marks the questions you have actually attempted, not the whole blank sheet.

### double submit
**Meaning:** The same form or request being sent twice, usually because the user clicks again while waiting. It can create duplicate orders or payments. Disabling the button helps, but the server should also detect repeats, for example with an idempotency key.
**Usage:** "We charged two customers twice yesterday, classic double submit on the pay button."
**Related:** idempotency key, POST request, debounce, 303 See Other (POST/Redirect/GET)
**Plain:** Someone clicks send twice and the website does the thing twice, such as ordering two of something.
**Simple:** Pressing the order button again because nothing seemed to happen, and two identical parcels arrive.

### empty, loading and error states
**Meaning:** The three views a data display needs besides the successful one: nothing to show yet, data still on its way, and the request failed. Each should tell the user what is happening and what they can do next.
**Usage:** "The table looks great with demo data, but where are the empty, loading and error states?"
**Related:** skeleton screen, spinner, error boundary, conditional rendering
**Plain:** A screen must also make sense when there is nothing yet, when it is still fetching and when something went wrong.
**Simple:** A shop needs signs for "coming soon", "restocking now" and "delivery failed", not only full shelves.

### scroll restoration
**Meaning:** Putting the user back at the same scroll position after going back or forward. Browsers do this for normal page loads, but single-page applications often have to handle it themselves, especially when content loads late.
**Usage:** "Going back from a product drops you at the top of the list, scroll restoration is broken."
**Related:** History API, client-side routing, infinite scroll, single-page application (SPA)
**Plain:** When you go back to a long list, you should land where you left off, not at the top.
**Simple:** A bookmark that puts you on the same line of the same page when you reopen the book.

### focus and blur events
**Meaning:** Events fired when an element gains (focus) or loses (blur) keyboard input. They don't bubble, so for delegation you use focusin and focusout. Common uses are validating a field on leaving it and closing menus.
**Usage:** "The dropdown closes on blur before the click on the option registers."
**Related:** event bubbling, tabindex, focus management, form state (dirty, touched)
**Plain:** The page is told when you step into a box to type and when you leave it again.
**Simple:** A desk lamp that switches on when you sit down and off when you get up.

### Selection and Range API
**Meaning:** Browser interfaces for reading and changing what text is marked. Selection is what the user has highlighted or where the caret is, and a Range is a span between two points in the DOM that code can create, measure or edit.
**Usage:** "Use the Range's bounding rectangle to place the little toolbar above the selected text."
**Related:** DOM, contenteditable, Clipboard API, rich text editor
**Plain:** These let a website know which text you highlighted and do something with it, such as offer a share button.
**Simple:** Like two paper clips marking where a passage starts and ends, so someone else can find and copy it.

### execCommand
**Meaning:** The old document.execCommand method for editing actions such as bold, insert link or copy in editable content. It is deprecated and behaves differently across browsers, although some editors still rely on it. Copying should use the Clipboard API now.
**Usage:** "The bold button still calls execCommand, we should move to a proper editor library."
**Related:** contenteditable, Clipboard API, Selection and Range API, deprecation
**Plain:** An outdated way of telling the browser to format or copy text. It still works in places but shouldn't be used in new code.
**Simple:** An old fax machine in the office: it often still sends, but nobody should plan new work around it.

### navigator object (navigator.onLine)
**Meaning:** A built-in browser object with information about the browser and device, such as language and access to features like the clipboard. navigator.onLine reliably reports only being offline: true means a network exists, not that the internet or your server is reachable.
**Usage:** "Don't trust navigator.onLine on hotel Wi-Fi, ping the API to know whether we're really connected."
**Related:** User-Agent header, feature detection, offline first, Clipboard API
**Plain:** The page can ask the browser about itself, for instance which language you prefer or whether you seem to be offline.
**Simple:** A phone showing full signal bars while the website still won't load: connected to something, not necessarily to what you need.

### Permissions API
**Meaning:** A browser interface that tells a page whether a capability such as camera, microphone, location or notifications is granted, denied or still needs asking. It only reports the state; the prompt appears when the feature itself is requested.
**Usage:** "Query the permission first, and if it's denied show instructions instead of a button that does nothing."
**Related:** getUserMedia, Geolocation API, notifications, secure context
**Plain:** The website can check whether you have already allowed or blocked things like the camera.
**Simple:** Checking the guest list to see whether you're already allowed in before walking up to knock.

### Credential Management API
**Meaning:** A browser interface that lets a site store and retrieve login credentials through the browser and sign users in with less typing. It is also the entry point for passkeys through WebAuthn, and support for its password features varies between browsers.
**Usage:** "We call the Credential Management API for passkeys, the browser shows the account picker itself."
**Related:** passkey, WebAuthn, autocomplete attribute (autofill), password manager
**Plain:** The website can ask your browser to remember how you log in and offer it next time.
**Simple:** A key cabinet kept by a doorman who hands you the right key for this door.

### Payment Request API
**Meaning:** A browser interface that opens a native payment sheet with saved cards or wallets and returns the chosen details to the page. The payment itself is still processed by your payment provider, and support differs between browsers.
**Usage:** "With the Payment Request API people pay from their wallet without filling in our checkout form."
**Related:** checkout, payment provider, digital wallet, secure context
**Plain:** The browser itself shows a pay window using cards it already knows, so you type less when buying.
**Simple:** Tapping your phone at the till instead of counting out coins: the shop still gets paid through the usual channels.

### EventTarget and EventEmitter
**Meaning:** Two ways to send and receive your own events. EventTarget is the browser standard behind addEventListener and dispatchEvent, and EventEmitter is the Node.js class with on and emit. Code can announce something without knowing who listens.
**Usage:** "Make the store extend EventTarget and let the widgets subscribe to a change event."
**Related:** event listener, custom event, publish-subscribe, callback
**Plain:** One part of a program can shout that something happened, and any other part that signed up gets told.
**Simple:** A school bell: it rings without knowing who is listening, and each class reacts in its own way.

### feature detection
**Meaning:** Checking whether the browser actually offers an ability before using it, such as testing for a property in JavaScript or using @supports in CSS. It is more reliable than guessing from the browser's name.
**Usage:** "Do feature detection for the share API and hide the button if it isn't there."
**Related:** polyfill, progressive enhancement, @supports (feature query), User-Agent header
**Plain:** The website asks the browser "can you do this?" before trying it.
**Simple:** Flipping the light switch to see if there's power, instead of judging by how old the house looks.

### graceful degradation
**Meaning:** Building a site for modern browsers while making sure that older or limited ones, or failed scripts, still get a usable simpler version. Progressive enhancement approaches the same goal from the opposite side, starting simple and adding extras.
**Usage:** "If the map script fails, degrade gracefully and show the address as text."
**Related:** progressive enhancement, fallback, feature detection, polyfill
**Plain:** When something fancy can't work on a device, the page still does its job in a plainer way.
**Simple:** A broken escalator still works as stairs.

### Interop project
**Meaning:** A yearly joint effort by browser makers and other organizations to pick web features that behave differently and improve them together. Progress is measured with shared automated tests and published on a public dashboard.
**Usage:** "That grid bug was a focus area in Interop, so it behaves the same everywhere now."
**Related:** web platform tests, CSS Baseline status, WHATWG and W3C, cross-browser testing
**Plain:** The companies that make browsers agree each year on differences to fix, so websites work the same in all of them.
**Simple:** Rival plug makers sitting down together so that every charger fits every socket.

### WHATWG and W3C
**Meaning:** Two groups that write web standards. The WHATWG, led by browser vendors, maintains the HTML and DOM Living Standards, which are updated continuously. The W3C publishes many other specifications, including CSS and accessibility guidelines.
**Usage:** "Check the WHATWG HTML spec if you want to know what the parser really does."
**Related:** web standard, living standard, MDN Web Docs, ECMAScript (ES6, ES2015)
**Plain:** These organizations write the rulebooks for how the web should work, so browsers can agree. W3C stands for World Wide Web Consortium.
**Simple:** Like the committees that set the rules of a sport, so a match works the same in every stadium.

### MDN Web Docs
**Meaning:** A free reference for HTML, CSS, JavaScript and browser APIs, run by Mozilla with community contributions. Pages include examples and browser compatibility tables, which makes it a common first stop for web developers.
**Usage:** "Check the compatibility table on MDN before you use that selector."
**Related:** browser compatibility, CSS Baseline status, web standard, documentation
**Plain:** MDN is a large online handbook that explains how to build web pages and which browsers support what.
**Simple:** The dictionary on the web developer's desk: you look something up rather than guess how it's spelled.

### evergreen browser
**Meaning:** A browser that updates itself automatically, so users mostly run a recent version without doing anything. It lets developers adopt new features sooner, although some devices and managed company machines still lag behind.
**Usage:** "We only support evergreen browsers, so we can drop most of those polyfills."
**Related:** polyfill, browserslist, CSS Baseline status, Internet Explorer support
**Plain:** These browsers keep themselves up to date in the background, like many phone apps do.
**Simple:** A subscription that always delivers the latest edition, so nobody is reading last year's copy.

### Internet Explorer support
**Meaning:** The extra work once needed to make sites run in Microsoft's old Internet Explorer browser, with polyfills, transpiled JavaScript and CSS workarounds. Microsoft has retired it, so most projects dropped support, apart from some legacy company systems.
**Usage:** "We can delete that whole polyfill bundle, Internet Explorer support ended long ago for us."
**Related:** legacy code, polyfill, transpiler, evergreen browser
**Plain:** An old browser that didn't understand many newer things, so developers had to write special code just for it.
**Simple:** Keeping a cassette player around because one relative still sends tapes.

### WebView (in-app browser)
**Meaning:** A browser view embedded in another app, such as when a link opens inside a social or messaging app. Your site runs there with possibly separate cookies, missing features or blocked popups and logins, so it needs testing of its own.
**Usage:** "Google sign-in fails in the app's WebView, tell users to open the page in their real browser."
**Related:** Chromium, iOS Safari quirks, deep link, User-Agent header
**Plain:** Some apps show websites inside themselves instead of in your usual browser. Things can behave differently there.
**Simple:** A shop inside a shopping mall that has to follow the mall's rules, unlike its store on the street.

### iOS Safari quirks
**Meaning:** Behavior particular to Safari and its WebKit engine on iPhone and iPad that often needs separate handling: toolbars changing the viewport height, autoplay limits, zooming on inputs with small text and differences in scrolling. Other iOS browsers usually share the engine.
**Usage:** "It's fine on desktop, but the fixed footer jumps when the keyboard opens, one of those iOS Safari quirks."
**Related:** WebKit, 100vh problem on mobile, viewport, cross-browser testing
**Plain:** The iPhone's browser does a few things its own way, so web pages have to be checked on a real iPhone.
**Simple:** One door in the house that sticks a little: it works, but you have to know how to push it.

### Chromium
**Meaning:** The open-source browser project that Chrome, Edge, Opera, Brave and others are built on, including the Blink rendering engine and the V8 JavaScript engine. A site that works in one of them usually works in the rest, but Firefox and Safari need separate testing.
**Usage:** "We only tested in Chromium, so run the checkout in Firefox and Safari before release."
**Related:** Blink, V8, WebKit, cross-browser testing
**Plain:** Chromium is the shared free foundation under many popular browsers.
**Simple:** Several car brands using the same engine under different bodywork.
