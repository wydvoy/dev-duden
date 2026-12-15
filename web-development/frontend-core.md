# Frontend Core

Browser fundamentals: the DOM and BOM, the render tree, the event loop, workers, shadow DOM and web components.

### DOM (Document Object Model)
**Meaning:** The in-memory tree of node objects the browser builds from an HTML document, which scripts read and mutate. Changes to it feed the style and layout pipeline that produces what is painted.
**Usage:** "Re-rendering the whole table on each keystroke is thrashing the DOM."
**Related:** render tree, DOM node, virtual DOM

### DOM node
**Meaning:** One entry in the DOM tree: an element, text node, comment, or document. Nodes form a parent/child/sibling tree and share the common Node interface.
**Usage:** "Remove the node instead of hiding it, the list stays in the a11y tree otherwise."
**Related:** DOM, element, DocumentFragment

### Element
**Meaning:** A specific kind of DOM node representing a tag, with attributes, classes, and querying methods like `querySelector`. Elements are nodes, but not every node is an element.
**Usage:** "`children` gives you elements, `childNodes` gives you text nodes too."
**Related:** DOM node, NodeList, querySelector

### NodeList
**Meaning:** The array-like collection returned by DOM queries; some are live (update as the document changes) and others are static snapshots. It has `forEach` but not full array methods.
**Usage:** "Spread the NodeList into an array before you map over it."
**Related:** HTMLCollection, element, DOM node

### HTMLCollection
**Meaning:** A live, ordered collection of elements returned by legacy APIs such as `getElementsByClassName` and `children`. It updates automatically when the DOM mutates.
**Usage:** "Iterating a live HTMLCollection while removing items skips entries."
**Related:** NodeList, element

### BOM (Browser Object Model)
**Meaning:** The browser APIs outside the document tree: `window`, `navigator`, `location`, `history`, `screen`, and timers. It is not standardised by the DOM spec, though most of it is implemented consistently.
**Usage:** "`navigator.userAgent` comes from the BOM, not the DOM."
**Related:** DOM, global object, history API

### Global object
**Meaning:** In browsers, `window` is the global scope: every global variable, timer, and constructor hangs off it, and it also serves as `self` and `globalThis`.
**Usage:** "In a module scope `this` is undefined, so use `globalThis`, not `window`."
**Related:** BOM, module scope, globalThis

### Web Components
**Meaning:** The set of platform standards for reusable custom elements: custom elements, shadow DOM, and HTML templates. They work in browsers with no framework runtime.
**Usage:** "The date picker is a web component so both apps can drop it in."
**Related:** custom element, shadow DOM, HTML template

### Custom element
**Meaning:** A user-defined element whose tag name contains a dash and is registered with `customElements.define`. The registry upgrades existing markup and constructs instances with defined behaviour.
**Usage:** "Register the upgrade only after the definition class is loaded, or FOUC wins."
**Related:** Web Components, lifecycle callback, shadow root

### Lifecycle callback
**Meaning:** The reactions a custom element defines: `connectedCallback`, `disconnectedCallback`, `adoptedCallback`, and `attributeChangedCallback`. They run at specific points in the element's life in the document.
**Usage:** "Start the observer in `connectedCallback` and tear it down in `disconnectedCallback`."
**Related:** custom element, MutationObserver, shadow root

### Shadow DOM
**Meaning:** An encapsulated subtree attached to an element whose styles and IDs are scoped away from the surrounding document. It gives components an internal DOM that outside selectors cannot reach.
**Usage:** "The widget's CSS leaks nowhere because it lives inside the Shadow DOM."
**Related:** shadow root, light DOM, slot

### Shadow root
**Meaning:** The root node of a shadow DOM tree, created with `attachShadow` and reached through `element.shadowRoot`. It defines what the component renders internally.
**Usage:** "Pass `mode: 'open'` if your tests need to inspect the shadow root."
**Related:** shadow DOM, closed shadow root, slot

### Closed shadow root
**Meaning:** A shadow root attached with `mode: 'closed'`, leaving `element.shadowRoot` null so outside code cannot reach the internals directly. It is encapsulation by convention, not a security boundary.
**Usage:** "A closed shadow root stops casual inspection, not a determined script."
**Related:** shadow root, shadow DOM

### Light DOM
**Meaning:** The regular document tree that lives outside a shadow subtree, and the host's own children that get projected into slots. Styles from the outer page apply to it.
**Usage:** "We keep the marketing copy in the light DOM so the page's styles still reach it."
**Related:** shadow DOM, slot, host element

### Slot (slotted content)
**Meaning:** A placeholder inside a shadow tree that projects the host's light-DOM children into the component. Named slots match by the `slot` attribute.
**Usage:** "Put the icon in the `icon` slot, the label goes in the default slot."
**Related:** light DOM, shadow DOM, host element

### Host element
**Meaning:** The ordinary element a shadow root is attached to: it stays in the outer document while the shadow tree renders its internals. Outer CSS can style the host, through `:host` from inside too.
**Usage:** "Style the host with `:host` and avoid reaching in from the page."
**Related:** shadow root, light DOM, slot

### Declarative Shadow DOM
**Meaning:** A `<template shadowrootmode="open">` inside an element that the parser turns into a shadow root without JavaScript. It lets server-rendered components arrive with their shadow DOM already in the HTML.
**Usage:** "Declarative shadow DOM lets the server ship the component's markup fully formed."
**Related:** shadow DOM, server-side rendering, HTML template

### HTML template (`<template>`)
**Meaning:** An inert piece of markup parsed as a document fragment and not rendered until cloned into the live tree. It is the standard holder for the reusable markup of a component.
**Usage:** "Clone the template content once per row instead of building markup with innerHTML."
**Related:** DocumentFragment, Web Components, custom element

### DocumentFragment
**Meaning:** A lightweight node container that is not part of the document. Append children to it and insert the whole fragment once, so the live DOM is touched a single time.
**Usage:** "Batch the 200 rows into a fragment and append it once."
**Related:** DOM node, layout thrashing, reflow

### Render tree
**Meaning:** The browser's combined tree of visible DOM elements and their computed styles, which feeds layout and paint. `display: none` subtrees are absent from it, `visibility: hidden` nodes are present.
**Usage:** "Hidden rows are still in the render tree when you use `visibility`, not `display`."
**Related:** CSSOM, reflow, paint

### CSSOM (CSS Object Model)
**Meaning:** The tree of parsed stylesheets and rules the browser builds alongside the DOM; style resolution merges it with the DOM into computed styles. Scripts can read and modify it through `document.styleSheets`.
**Usage:** "Blocking on the CSSOM is why a stylesheet in the head delays first paint."
**Related:** render tree, critical rendering path, style recalculation

### Style recalculation
**Meaning:** The step that matches selectors and cascades rules to produce each element's computed style after a DOM or class change. Selector complexity and tree size drive its cost.
**Usage:** "Toggling one class on the root forces a style recalculation across the whole tree."
**Related:** reflow, CSSOM, selector matching

### Reflow (layout)
**Meaning:** Recomputing the geometry of elements: positions and sizes tied to the viewport and to content. A single geometry read after a write forces a synchronous reflow.
**Usage:** "Setting `width` in the loop is what triggers a reflow on each iteration."
**Related:** repaint, layout thrashing, forced synchronous layout

### Repaint
**Meaning:** Re-rasterising pixels for elements whose appearance changed but whose geometry did not, for example a background colour or text content change. It is cheaper than reflow but not free.
**Usage:** "Colour-only changes repaint without reflow."
**Related:** reflow, paint, compositing layer

### Paint (painting step)
**Meaning:** The browser's step that fills in pixels for the layers in the render tree. Elements are painted into a grid of tiles and handed to the compositor.
**Usage:** "The large blurred shadow makes paint the expensive stage, not layout."
**Related:** repaint, compositing layer, tile

### Compositing layer
**Meaning:** A separately painted surface the compositor can move or fade without repainting the page, promoted by `transform`, `opacity`, `will-change`, or `filter`. Too many layers cost memory and painting work.
**Usage:** "Animate `transform` on a composited layer so the work stays off the main thread."
**Related:** paint, tile, will-change, main thread

### Stacking context
**Meaning:** An element that establishes a local z-order whose descendants cannot be interleaved with outside elements. Created by positioning plus z-index, `opacity` below 1, `transform`, and similar properties.
**Usage:** "The tooltip is trapped under the sticky header because of a new stacking context."
**Related:** z-index, compositing layer, paint

### Layout thrashing (forced reflow)
**Meaning:** Repeatedly writing styles and reading geometry in an interleaved loop, so the browser re-lays out on every read. Batching reads then writes removes the extra passes.
**Usage:** "You have layout thrashing in this scroll handler, read `offsetTop` once before the writes."
**Related:** forced synchronous layout, reflow, DocumentFragment

### Forced synchronous layout
**Meaning:** A layout run triggered by a script while reading a geometry property like `offsetHeight` after changing the DOM. It happens at that exact point in the frame.
**Usage:** "`getBoundingClientRect()` right after `appendChild` is a forced synchronous layout."
**Related:** layout thrashing, reflow, style recalculation

### IntersectionObserver
**Meaning:** An asynchronous API that reports when an element crosses a threshold of visibility in a viewport or ancestor. The standard way to detect on-screen elements for lazy loading without scroll listeners.
**Usage:** "Lazy-load the images with an IntersectionObserver instead of a scroll handler."
**Related:** lazy loading, PerformanceObserver, ResizeObserver

### ResizeObserver
**Meaning:** An API that reports size changes of elements, independent of viewport width. It fires in the rendering phase before paint, so avoid mutating layout inside it.
**Usage:** "Switching over from `window.onresize` to a ResizeObserver on the container fixes the detached layout."
**Related:** IntersectionObserver, MutationObserver, layout thrashing

### MutationObserver
**Meaning:** An async observer that batches DOM mutations (child list, attributes, text, subtree) into one callback per frame. It observes, it does not interrupt the mutation.
**Usage:** "Log the attribute changes with a MutationObserver to see who is rewriting the class."
**Related:** ResizeObserver, microtask checkpoint, shadow root

### PerformanceObserver
**Meaning:** The entry point for performance entries: long tasks, resource timing, layout shifts, largest contentful paint, element timing. Callbacks arrive asynchronously after the entries are recorded.
**Usage:** "We record LCP with a PerformanceObserver and send it to analytics on page hide."
**Related:** Core Web Vitals, resource timing, long task

### Event loop
**Meaning:** The browser's scheduling loop: it drains one task queue, then all microtasks, then may paint, and repeats. Network, timer, and user-input callbacks are queued as tasks.
**Usage:** "A long synchronous function starves the event loop and blocks every click."
**Related:** task queue, microtask queue, microtask checkpoint

### Task queue (macrotask)
**Meaning:** One of the queues the event loop pulls from for timers, network completions, and input events. Only one task runs at a time and each runs to completion.
**Usage:** "The two tasks run in order because the first `setTimeout` was queued earlier."
**Related:** event loop, microtask queue, setTimeout

### Microtask queue
**Meaning:** The queue of promise reactions, `queueMicrotask`, and mutation observers, drained to empty after each task and after each callback. It runs before the browser can paint or process new input.
**Usage:** "Everything in the microtask queue finishes before the repaint, so the spinner never appears."
**Related:** event loop, microtask checkpoint, Promise

### Microtask checkpoint
**Meaning:** The point where the engine drains the microtask queue: after each task, after each callback, and when the call stack empties. Infinite microtask chains starve rendering.
**Usage:** "A self-scheduling microtask loop locks up the microtask checkpoint and freezes rendering."
**Related:** microtask queue, event loop, starvation

### Call stack
**Meaning:** The stack of currently executing function frames on the main thread. Deep recursion overflows it, and anything running blocks the loop.
**Usage:** "The stack trace points at the recursive render, the stack is 10k frames deep."
**Related:** event loop, main thread, RangeError

### Starvation
**Meaning:** A state where queued work never gets to run because another queue keeps being fed, for example microtasks that never drain. Rendering and input lag or stop entirely.
**Usage:** "The chain of promises starves the renderer, nothing paints until it finishes."
**Related:** microtask checkpoint, event loop, long task

### Main thread
**Meaning:** The single thread that runs JavaScript, style, layout, paint for the page. Long JavaScript blocks all of it; workers exist to get work off it.
**Usage:** "Move the diffing to the worker, it is taking 300 ms on the main thread."
**Related:** web worker, long task, event loop

### Long task
**Meaning:** Any main-thread task over 50 ms, measured by the Long Tasks API and a contributor to poor INP. Splitting it yields to the browser between pieces.
**Usage:** "The hydration pass shows up as a 480 ms long task."
**Related:** main thread, INP, scheduler.yield

### requestAnimationFrame
**Meaning:** Schedules a callback just before the next paint, so animations stay in step with the display refresh. It runs once per frame and pauses in background tabs.
**Usage:** "Use `requestAnimationFrame` for the scroll animation, not `setInterval`."
**Related:** event loop, compositing layer, repaint

### requestIdleCallback
**Meaning:** Schedules work for idle periods after the frame is committed, with a deadline for how long it may take. It may not run at all when the page is busy.
**Usage:** "Send the telemetry with `requestIdleCallback` so it never competes with input."
**Related:** requestAnimationFrame, main thread, INP

### Event bubbling
**Meaning:** The phase where a DOM event travels from the target up through its ancestors, letting one ancestor handle events from many descendants. Most events bubble, `focus`, `blur`, and `mouseenter` do not.
**Usage:** "The row handler catches the click because the event bubbles up from the button."
**Related:** event capturing, event delegation, stopPropagation

### Event capturing
**Meaning:** The first phase of event dispatch, from the root down to the target. A listener runs in the capture phase when created with `{capture: true}`.
**Usage:** "Bind the scroll guard in the capture phase so nothing cancels it first."
**Related:** event bubbling, event delegation, addEventListener

### Event delegation
**Meaning:** Attaching one listener to an ancestor and dispatching by inspecting `event.target` instead of binding per child. It survives re-rendered children and saves memory.
**Usage:** "Delegate the list's delete buttons to the list container."
**Related:** event bubbling, event capturing, listener

### stopPropagation
**Meaning:** Stops an event from continuing to the remaining ancestors in the current phase, so outer listeners never run. It does not stop sibling listeners on the same element.
**Usage:** "`stopPropagation` there means the row click never fires from the button."
**Related:** event bubbling, stopImmediatePropagation, preventDefault

### preventDefault
**Meaning:** Cancels the browser's own default action for an event, for example the form submit or anchor navigation. It works only when the listener is non-passive and the event is cancelable.
**Usage:** "Call `preventDefault` in the submit handler and do the request yourself."
**Related:** passive event listener, stopPropagation, form

### Passive event listener
**Meaning:** A listener declared with `{passive: true}` that the browser treats as never calling `preventDefault`, so it can scroll immediately instead of waiting for the script. Required for smooth touch and wheel scrolling.
**Usage:** "Add the wheel listener as passive or scrolling stalls on mobile."
**Related:** preventDefault, event bubbling, compositor

### CustomEvent
**Meaning:** A script-created event carrying arbitrary `detail` data, dispatched with `dispatchEvent`. It is the way components announce things up the tree.
**Usage:** "Emit a `date-selected` CustomEvent and let the parent listen for it."
**Related:** event bubbling, dispatchEvent, custom element

### Service worker
**Meaning:** A background script registered for an origin and scope that can intercept network requests, serve from the Cache Storage, and receive push events. It has no DOM and runs only while handling an event.
**Usage:** "The service worker serves the app shell from cache when the connection drops."
**Related:** Cache Storage, workbox, PWA, scope

### Web worker (dedicated worker)
**Meaning:** A separate thread executing a script, communicating with the page by message passing or shared memory. It has no DOM and its own global scope.
**Usage:** "Move the hashing into a web worker so the form stays responsive."
**Related:** main thread, SharedWorker, structured clone, transferable

### SharedWorker
**Meaning:** A worker shared by several documents of the same origin through a shared port, used for state that must exist once per origin. Browser support is limited, which keeps it rare.
**Usage:** "A SharedWorker gives every tab the same connection, one socket per origin."
**Related:** web worker, BroadcastChannel, MessagePort

### Worklet
**Meaning:** A very small, constrained script running on a dedicated thread inside the rendering pipeline, such as an audio worklet, paint worklet, or animation worklet.
**Usage:** "The ripple effect is a paint worklet so it runs without touching the main thread."
**Related:** web worker, main thread, compositor layer

### postMessage
**Meaning:** The cross-context message API between windows, iframes, and workers, delivering a clone of the payload. The receiving side must verify the sender's origin.
**Usage:** "The embedded iframe sends its height over `postMessage` with an origin check."
**Related:** structured clone, transferable, cross-origin

### Structured clone
**Meaning:** The copy algorithm used by `postMessage` and `structuredClone`: dates, maps, sets, typed arrays copy fine, functions and DOM nodes throw. A transfer list moves buffers instead of copying.
**Usage:** "The object with a function in it throws in `postMessage`, that is a structured clone failure."
**Related:** postMessage, transferable, serialization

### Transferable (transferred object)
**Meaning:** An object, typically an `ArrayBuffer`, peeled off the sender and handled to the receiver in a transfer list, so ownership changes rather than bytes copying.
**Usage:** "Transfer the buffer to the worker so you do not pay the copy."
**Related:** structured clone, ArrayBuffer, web worker

### IndexedDB
**Meaning:** The in-browser transactional object database, with indexes, cursors, and versioned schemas. It stores structured data and blobs far beyond the size of storage keys.
**Usage:** "The offline draft is held in IndexedDB because localStorage would exceed its quota."
**Related:** Cache Storage, localStorage, quota

### localStorage
**Meaning:** A synchronous, origin-scoped key-value store of strings persisting until cleared. It is shared by all tabs and reads block the main thread when the data is large.
**Usage:** "Do not use localStorage for the auth token, an XSS payload reads it straight."
**Related:** sessionStorage, IndexedDB, storage quota

### sessionStorage
**Meaning:** The same key-value store as localStorage but scoped to a single tab and cleared when it closes. Reloads keep the data, duplicated tabs get a copy.
**Usage:** "The multi-step checkout state belongs in sessionStorage, not the shared store."
**Related:** localStorage, tab lifecycle, IndexedDB

### Cache Storage
**Meaning:** The origin-scoped store of keyed Response objects used by service workers and the Cache API. It stores whole HTTP responses, which is what makes offline shells possible.
**Usage:** "Put the versioned asset bundle into Cache Storage during install."
**Related:** service worker, offline-first, ETag

### History API
**Meaning:** `pushState`, `replaceState`, and `popstate`, which let a single-page app change the URL without a page load. The server still has to serve that path on a refresh.
**Usage:** "pushState the new filter, and make sure the rewrite rule serves it on reload."
**Related:** SPA, hash routing, deep link

### fetch
**Meaning:** The promise-based HTTP API on `window` and worker scopes. It resolves for error statuses too, so callers must check `response.ok`.
**Usage:** "`fetch` did not throw, it returned a 404, check `response.ok`."
**Related:** AbortController, XHR, error handling

### AbortController
**Meaning:** The standard way to cancel an in-flight fetch or stream through an `AbortSignal`. The aborted request rejects with an `AbortError`.
**Usage:** "Abort the previous search request when the user types again."
**Related:** fetch, AbortSignal, race condition

### XMLHttpRequest (XHR)
**Meaning:** The older callback-and-event HTTP API that fetch replaced, still in use for upload progress events. It supports progress, fetch does not.
**Usage:** "We kept XHR just for the upload progress bar."
**Related:** fetch, progress event, HTTP

### Event
**Meaning:** The object carrying the type, target, and phase information for anything the page listens to. It is dispatched to listeners from capture to target to bubbling.
**Usage:** "Read `event.currentTarget`, the handler is on the container, not the target."
**Related:** event bubbling, CustomEvent, addEventListener

### Origin
**Meaning:** The scheme, host, and port triple that defines a security and storage boundary. Scripts from one origin cannot read another origin's DOM or storage.
**Usage:** "localhost:3000 and localhost:8080 are different origins, so cookies are not shared."
**Related:** same-origin policy, CORS, cookie scope

### Content Security Policy (basics)
**Meaning:** A response header or `http-equiv` meta tag that whitelists where scripts, styles, images, and frames may load from. Inline handlers and `eval` need explicit allowance.
**Usage:** "The meta CSP blocks the inline `onclick` the template attribute generates."
**Related:** CSP directive, nonce, mixed content

### Shadow DOM slotchange event
**Meaning:** An event fired on a slot when its assigned nodes change, letting the component react to newly projected content. It does not bubble.
**Usage:** "Refocus the first slotted input in the slotchange handler."
**Related:** slot, custom element, event bubbling

### Will-change
**Meaning:** A CSS hint that an element is about to animate on a property, so the browser promotes it to its own layer early. Overusing it wastes memory on layers that never change.
**Usage:** "Keep `will-change` off until the animation starts, then remove it."
**Related:** compositing layer, stacking context, paint
