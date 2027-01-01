# React

React hooks, components and related terms.

### React hook (hooks)
**Meaning:** A function whose name starts with use that lets a function component keep state, run effects, read context and reuse such logic. Custom hooks combine built-in ones.
**Usage:** "Pull that fetching logic into a hook so both pages can use it."
**Related:** useState, useEffect, rules of hooks, custom hook
**Plain:** A hook is a ready-made add-on that gives a piece of a web page abilities, such as remembering something.
**Simple:** Clip-on attachments for a basic tool: one adds memory, another adds a timer.

### useState
**Meaning:** The React hook that stores a value in a component and returns it with a setter. Calling the setter with a new value schedules a re-render, and the new value appears in that next render.
**Usage:** "The log shows the old value because useState doesn't update the variable until the next render."
**Related:** setState (functional update), useReducer, rerender, state batching (automatic batching)
**Plain:** It lets part of a page remember something, such as whether a menu is open, and redraws when that changes.
**Simple:** A scoreboard: when you change the number through the official button, the display gets redrawn.

### useEffect
**Meaning:** The React hook that runs code after a component has rendered, to sync with something outside React such as a subscription, timer or browser API. It runs again when its dependencies change and can return a cleanup.
**Usage:** "You don't need useEffect to compute the total, do it during render."
**Related:** dependency array, cleanup function (effect cleanup), useLayoutEffect, derived state
**Plain:** Extra work done after the screen part appears, such as connecting to a chat.
**Simple:** After hanging a new picture, you plug in its little lamp, and unplug it before taking it down.

### useRef
**Meaning:** The React hook that returns an object whose current property keeps a value between renders. Changing it doesn't re-render. It is used for DOM elements, timer IDs and other values the screen doesn't depend on.
**Usage:** "Keep the interval ID in a ref, it doesn't belong in state."
**Related:** ref (element reference), useState, forwardRef (ref forwarding)
**Plain:** A place to jot something down that the component remembers, without redrawing the screen.
**Simple:** A note in your pocket: you can rewrite it any time and nobody around you notices.

### useReducer
**Meaning:** A React hook that manages state through a reducer function: you dispatch an action describing what happened, and the reducer returns the next state. It suits state with several related fields and transitions.
**Usage:** "The form has loading, error and data flags fighting each other, move it to useReducer."
**Related:** reducer, store, action and dispatch, useState, Redux (Redux Toolkit)
**Plain:** Instead of changing values directly, you report what happened and one rulebook decides the new state.
**Simple:** A vending machine: you only press buttons, and its internal rules decide what changes.

### useContext
**Meaning:** The React hook that reads the value of the nearest matching context provider above a component, such as theme or current user. Components reading it re-render when that value changes.
**Usage:** "Memoize the context value, or every consumer rerenders on each parent render."
**Related:** context provider, prop drilling, global state (app state store)
**Plain:** It lets a deeply nested part of a page pick up shared information without everyone in between passing it along.
**Simple:** Listening to the building's announcement speaker instead of having the message whispered floor by floor.

### useLayoutEffect
**Meaning:** A React hook like useEffect that runs after the DOM is updated but before the browser paints. It is used to measure elements and adjust them without flicker, and it blocks painting while it runs.
**Usage:** "The tooltip jumps for one frame, measure it in useLayoutEffect."
**Related:** useEffect, getBoundingClientRect, paint
**Plain:** It lets the code make a last adjustment before you see the screen update.
**Simple:** Straightening a picture frame before the curtain opens, not after the audience has seen it crooked.

### useId
**Meaning:** A React hook that generates a unique ID string that matches between server and client rendering. It is meant for linking labels and ARIA attributes, not for list keys.
**Usage:** "Use useId for the label and input, two copies of this form clash otherwise."
**Related:** hydration, ARIA attributes, server-side rendering
**Plain:** It gives a page element its own name tag so a label can point at exactly that one.
**Simple:** Matching numbered tags on a coat and its ticket, identical whether printed at the front desk or the back.

### useSyncExternalStore
**Meaning:** A React hook for reading data that lives outside React, such as a custom store or browser online status. You provide subscribe and snapshot functions, and React keeps all components showing a consistent value.
**Usage:** "State libraries use useSyncExternalStore underneath so concurrent rendering doesn't tear."
**Related:** global state (app state store), concurrent rendering (React concurrent mode), subscription
**Plain:** A safe way for parts of a page to follow information kept somewhere else and update when it changes.
**Simple:** Several screens in a station reading the same departure board feed, so none shows an older time than the others.

### use (React use API)
**Meaning:** A React API that reads the value of a promise or context during render. With a pending promise the component suspends until it resolves. Unlike hooks, it may be called inside conditions and loops.
**Usage:** "Pass the promise from the server component and read it with use under a Suspense boundary."
**Related:** Suspense, useContext, React Server Components, error boundary
**Plain:** It lets a piece of the page ask for a value and wait, with a placeholder shown until the value arrives.
**Simple:** Opening a ticket for your food: the table shows "on the way" until the dish lands.

### useOptimistic
**Meaning:** A React hook that shows a temporary, expected state while an action is still running, then falls back to the real state when it finishes. It suits likes, comments and similar quick updates.
**Usage:** "Show the comment right away with useOptimistic and let it disappear if the save fails."
**Related:** optimistic update, useActionState and useFormStatus, Server Actions
**Plain:** The page shows your change immediately, before the server has confirmed it.
**Simple:** A barista writes your name on the cup and sets it down before the coffee is made, assuming it will work out.

### useActionState and useFormStatus
**Meaning:** React hooks for form actions. useActionState keeps the result returned by an action plus a pending flag. useFormStatus, used in a child of a form, reports whether that form is currently submitting.
**Usage:** "Disable the button with useFormStatus and show the server error from useActionState."
**Related:** Server Actions, submit event, useOptimistic
**Plain:** They let a page know whether a form is still being sent and what the server answered.
**Simple:** A light on a mailbox that says "sending", and a reply slot that holds the latest answer.

### useDeferredValue
**Meaning:** A React hook that returns a lagging copy of a value. Urgent updates such as typing render first, and the slow part that reads the deferred value catches up when React has time.
**Usage:** "Feed the deferred query into the big results list so the input stays responsive."
**Related:** concurrent rendering (React concurrent mode), React.memo, debounce
**Plain:** It lets typing stay quick while a heavy part of the page updates a moment later.
**Simple:** A live translator who lets you keep talking and catches up during your pauses.

### dependency array
**Meaning:** The list passed to hooks such as useEffect or useMemo that names the values they use. React compares each entry with the previous render and reruns only if one changed.
**Usage:** "That object is recreated every render, so the dependency array never matches."
**Related:** useEffect, exhaustive-deps (hook lint rule), memoization
**Plain:** A watch list: the extra work is repeated only when something on the list changes.
**Simple:** A plant sitter who comes again only if something on your list changed, such as the plants or the address.

### exhaustive-deps (hook lint rule)
**Meaning:** A lint rule from the React hooks ESLint plugin that warns when a value used inside an effect or memo hook is missing from its dependency array. Silencing it often leaves stale values behind.
**Usage:** "Don't disable exhaustive-deps, move the function inside the effect instead."
**Related:** dependency array, stale closure, linter, rules of hooks
**Plain:** An automatic checker that points out when the watch list for repeated work is incomplete.
**Simple:** A proofreader noticing your shopping list misses an ingredient that the recipe clearly uses.

### rules of hooks
**Meaning:** React's rules that hooks are called only at the top level of components or custom hooks, never inside conditions, loops or ordinary functions. React relies on the same call order on every render.
**Usage:** "The early return sits above your useState, that breaks the rules of hooks."
**Related:** React hook (hooks), exhaustive-deps (hook lint rule), custom hook
**Plain:** Hooks must be used in the same order every time, or React mixes up which memory belongs to what.
**Simple:** Numbered lockers assigned by arrival order: if one person sometimes skips, everyone after gets the wrong locker.

### cleanup function (effect cleanup)
**Meaning:** The function an effect returns to undo what it set up, such as closing a connection or clearing a timer. React runs it before the effect runs again and when the component is removed.
**Usage:** "Return a cleanup that removes the resize listener, otherwise they stack up."
**Related:** useEffect, memory leak (detached DOM nodes), StrictMode double render, AbortController
**Plain:** The tidy-up step that switches off whatever was started, before it starts again or the piece disappears.
**Simple:** Turning off the stove before leaving the kitchen or before putting on a different pot.

### infinite render loop (Too many re-renders)
**Meaning:** A component that keeps updating state in a way that triggers another render, which updates state again. Common causes are calling a setter during render or an effect whose dependency it changes itself.
**Usage:** "You wrote onClick={setOpen(true)}, that runs during render and loops."
**Related:** useState, useEffect, dependency array
**Plain:** The page keeps redrawing itself because each redraw causes the next one, until React stops it with an error.
**Simple:** A microphone pointed at its own speaker: each sound creates the next one.

### Each child in a list should have a unique key
**Meaning:** React's warning that items rendered from a list lack stable identifying keys. React uses keys to match items between renders, so missing or index-based keys can attach state to the wrong row after reordering.
**Usage:** "Use the product ID as the key, not the array index."
**Related:** list rendering (rendering arrays), reconciliation, virtual DOM
**Plain:** React asks you to give every item in a list its own fixed label so it can tell them apart.
**Simple:** Pupils identified by seat number get each other's grades when they swap seats. Names prevent that.

### setState (functional update)
**Meaning:** Changing React state through its setter, or this.setState in classes. Passing a function such as previous => previous + 1 computes from the latest pending value instead of the value captured by the current render.
**Usage:** "Use the functional form, two quick clicks only count once right now."
**Related:** useState, state batching (automatic batching), stale closure
**Plain:** The way to tell React to change a remembered value. You can also say "take whatever it is now and add one".
**Simple:** Telling two helpers "add one to the jar's total" works, telling both "write down six" does not.

### state batching (automatic batching)
**Meaning:** React grouping several state updates made close together into one re-render, including in event handlers, promises and timeouts in current versions.
**Usage:** "Three setters, one rerender, React batches them for you."
**Related:** setState (functional update), rerender, useState
**Plain:** Several changes are collected and the screen is redrawn once instead of after each one.
**Simple:** A waiter takes the whole table's order before walking to the kitchen.

### derived state
**Meaning:** A value that can be computed from existing props or state, such as a filtered list or a total. Calculating it during render avoids storing a second copy that can fall out of sync.
**Usage:** "fullName is derived state, just compute it instead of syncing it in an effect."
**Related:** useState, computed property, memoization, useEffect
**Plain:** Something you can work out from what you already know, so there is no need to save it separately.
**Simple:** You don't write your age in a notebook and update it, you work it out from your birth date.

### state colocation
**Meaning:** Keeping a piece of state in or near the component that uses it, and moving it up only when others need it. This limits re-renders and makes components easier to change.
**Usage:** "Move the hover flag into the card, the whole grid rerenders for it."
**Related:** lifting state up, global state (app state store), rerender
**Plain:** Store information right where it is needed instead of in one central place for the whole page.
**Simple:** Keep the salt next to the stove, not in a cabinet at the other end of the house.

### global state (app state store)
**Meaning:** Data that many distant parts of a web app read or change, such as the signed-in user, cart or theme, kept in context or a state library instead of being passed through props.
**Usage:** "The cart count belongs in global state, the dialog's open flag doesn't."
**Related:** Redux (Redux Toolkit), useContext, prop drilling, state colocation
**Plain:** Information the whole app can see, such as who is logged in.
**Simple:** A shared family calendar on the wall instead of each person keeping their own copy.

### Redux (Redux Toolkit)
**Meaning:** A state library that keeps app data in a central store, changed only by dispatching actions that reducers handle. Redux Toolkit is the recommended way to write it, with much less boilerplate.
**Usage:** "Add a slice to Redux Toolkit for the filters, no hand-written action types."
**Related:** store, action and dispatch, selector (state selector), reducer
**Plain:** A library that holds an app's shared information in one place and changes it only through recorded requests.
**Simple:** A bank ledger: nobody edits the balance directly, every change is an entry the bookkeeper applies.

### store, action and dispatch
**Meaning:** The parts of a one-way state library. The store holds the state, an action is an object describing what happened, and dispatch sends it to reducers that produce the new state.
**Usage:** "Dispatch itemRemoved and let the reducer update the store."
**Related:** Redux (Redux Toolkit), reducer, one-way data flow, useReducer
**Plain:** One place keeps the data, you send it a message saying what happened, and it updates itself by fixed rules.
**Simple:** You drop an order slip into the box, and only the warehouse keeper changes the shelves.

### selector (state selector)
**Meaning:** A function that picks or computes one slice of a store's state for a component. The component updates only when the selected result changes, and derived results can be memoized.
**Usage:** "Select just the item count, subscribing to the whole cart rerenders the header constantly."
**Related:** Redux (Redux Toolkit), derived state, memoization, rerender
**Plain:** A small question asked of the shared data, such as "how many items are in the cart".
**Simple:** Checking only your own row on a big timetable, and reacting only if that row changes.

### MobX and Jotai (React state libraries)
**Meaning:** Two alternatives to Redux. MobX makes objects observable and re-renders components that read changed properties. Jotai builds state from small independent units called atoms that components subscribe to.
**Usage:** "With Jotai each filter is its own atom, so only the matching control rerenders."
**Related:** Redux (Redux Toolkit), observable, global state (app state store)
**Plain:** Two toolkits for sharing changing information across a web app with less ceremony.
**Simple:** MobX watches a shared whiteboard and tells whoever read that line, Jotai hands out many separate sticky notes.

### Pinia (Vuex)
**Meaning:** The official state management library for Vue, where each store has state, getters and actions with good TypeScript support. It is the successor to Vuex, which changed state through mutations and is unlikely to get new features.
**Usage:** "New stores go into Pinia, we'll move the old Vuex module later."
**Related:** Vue Composition API (ref, reactive), global state (app state store), computed property
**Plain:** The usual way a Vue website keeps information that many parts of it share.
**Simple:** A central pantry with labeled shelves that every room in the house can use.

### TanStack Query (React Query)
**Meaning:** A library for server data in web apps. It fetches, caches by key, shares results between components, retries failures and refreshes stale data, with loading and error states included.
**Usage:** "Delete that fetch in useEffect and use useQuery, we get caching for free."
**Related:** query key, query invalidation (refetch), useSWR (SWR library for React), stale-while-revalidate
**Plain:** A helper that fetches information from a server, remembers it and keeps it fresh.
**Simple:** An assistant who keeps a copy of yesterday's price list handy and quietly checks for a newer one.

### useSWR (SWR library for React)
**Meaning:** The main hook of SWR, a React data fetching library named after stale-while-revalidate. It returns cached data at once, fetches a fresh copy in the background and updates the component.
**Usage:** "useSWR with the user URL as key, and every component shares one request."
**Related:** TanStack Query (React Query), stale-while-revalidate, query key
**Plain:** It shows the last known information right away while checking for newer information.
**Simple:** Glancing at the weather you saw this morning while the new forecast loads.

### query key
**Meaning:** The value, often an array such as ['todos', userId], under which a data fetching library caches a result. Same keys share data, and every input that changes the result belongs in the key.
**Usage:** "The page number is missing from the query key, so page two shows page one's data."
**Related:** TanStack Query (React Query), query invalidation (refetch), cache key
**Plain:** The label under which fetched information is filed so it can be found again.
**Simple:** The title on a folder: two requests with the same title get the same folder.

### query invalidation (refetch)
**Meaning:** Marking cached server data as outdated, typically after a change, so that active queries fetch it again. Without it the screen can keep showing the old list after a successful save.
**Usage:** "Invalidate the todos query in onSuccess, otherwise the new item doesn't appear."
**Related:** TanStack Query (React Query), query key, mutation, cache invalidation
**Plain:** Telling the app "what you remember is old, go and ask again".
**Simple:** Crossing out the printed menu after the chef changes the dishes, so the waiter fetches the new one.

### optimistic update
**Meaning:** Updating the interface as if a request had already succeeded, before the server answers, and rolling back if it fails. It makes likes, toggles and edits feel instant.
**Usage:** "Do the checkbox optimistically, but restore the old value if the PATCH errors."
**Related:** useOptimistic, rollback, TanStack Query (React Query)
**Plain:** The app shows your change right away and quietly undoes it if the server says no.
**Simple:** Crossing a task off the list as you hand it to a colleague, and writing it back if they return it.

### one-way data flow
**Meaning:** A design where data passes down from parents to children as props, and changes travel up as events or callbacks to the owner of the state. It makes it clear where a value comes from.
**Usage:** "Don't mutate the prop, call onChange and let the parent own the value."
**Related:** props, lifting state up, two-way binding (v-model), store, action and dispatch
**Plain:** Information goes from the outer parts to the inner ones, and inner parts only ask for changes.
**Simple:** Water flows downhill from the tank, and someone downstairs who wants more has to ring upstairs.

### two-way binding (v-model)
**Meaning:** A link where a form field and a variable update each other automatically. Vue writes it as v-model, which is shorthand for passing a value down and listening for an update event.
**Usage:** "v-model on the input, no need to write a change handler."
**Related:** one-way data flow, controlled input, input and change events, reactivity
**Plain:** What you type changes the stored value, and changing the stored value changes what's in the box.
**Simple:** Two connected thermostats: turn either dial and the other moves with it.

### component lifecycle (mount, update, unmount)
**Meaning:** The phases of a UI component: it is mounted when first added to the page, updated when its data changes and unmounted when removed. Frameworks offer hooks to set up and clean up at these points.
**Usage:** "The socket opens on mount but never closes on unmount."
**Related:** useEffect, cleanup function (effect cleanup), rerender
**Plain:** The life of one piece of a page: it appears, changes as needed and eventually goes away.
**Simple:** A pop-up market stall is set up, restocked through the day and packed away in the evening.

### functional and class components
**Meaning:** Two ways to write React components. Function components are plain functions using hooks and are the recommended style. Class components extend React.Component with lifecycle methods and appear in older code.
**Usage:** "Leave the class component alone until we touch it, then rewrite it as a function."
**Related:** React hook (hooks), component lifecycle (mount, update, unmount), error boundary
**Plain:** A newer, shorter way and an older, longer way to build the pieces of a React page.
**Simple:** A modern one-page recipe card and an older recipe booklet with chapters: both make the same dish.

### children prop (component composition)
**Meaning:** The React prop holding whatever is placed between a component's opening and closing tags. It lets layouts, cards and dialogs wrap any content, and often replaces passing many configuration props.
**Usage:** "Make Modal accept children instead of adding another bodyText prop."
**Related:** props, component slot (Vue slot, Svelte snippet), prop drilling
**Plain:** A frame component that you can fill with any content you like.
**Simple:** A picture frame doesn't care what photo you slide into it.

### React fragment (<>...</>)
**Meaning:** A wrapper that groups several elements without adding a node to the DOM, so a component can return siblings. The long form, Fragment, is needed when the group needs a key.
**Usage:** "Use a fragment there, the extra div breaks the grid."
**Related:** JSX, DOM, Each child in a list should have a unique key
**Plain:** A way to keep several page pieces together without putting an extra box around them on the page.
**Simple:** Carrying three books by hand as one stack, without putting them in a bag.

### conditional rendering
**Meaning:** Showing different elements depending on state or props, using if, the ternary operator or && in JSX. With &&, a left value of 0 is rendered as the text 0.
**Usage:** "That stray zero is from count && the badge, compare with count > 0."
**Related:** JSX, truthy and falsy, fallback UI (loading state)
**Plain:** The page shows something only when a certain condition is true, such as a welcome message after login.
**Simple:** A shop sign that displays "Open" during business hours and "Closed" otherwise.

### list rendering (rendering arrays)
**Meaning:** Producing one element per data item, in React usually with map and in Vue with v-for. Each item needs a stable key, and very long lists may need virtualization or pagination.
**Usage:** "Map the orders to rows and key them by order ID."
**Related:** Each child in a list should have a unique key, array methods (map, filter, reduce), list virtualization
**Plain:** Turning a list of data into a repeated set of items on screen, such as one card per product.
**Simple:** A label printer producing one name badge for every name on the sign-up sheet.

### error boundary
**Meaning:** A React component that catches errors thrown while rendering the components below it and shows a fallback instead of blanking the app. It doesn't catch errors in event handlers or ordinary asynchronous callbacks.
**Usage:** "Wrap the chart in an error boundary so bad data doesn't take down the dashboard."
**Related:** fallback UI (loading state), try...catch (JavaScript error handling), Suspense
**Plain:** A protective wrapper: if one part of the page breaks, only that part is replaced by a message.
**Simple:** A fuse for one room: a fault there doesn't black out the whole house.

### fallback UI (loading state)
**Meaning:** What a page shows while data or code isn't ready or after something failed, such as a spinner, skeleton or error message. In React, Suspense and error boundaries take a fallback.
**Usage:** "Give the fallback the same height as the content so the page doesn't jump."
**Related:** Suspense, skeleton screen, error boundary, layout shift
**Plain:** The stand-in you see while the real content is still loading or could not be shown.
**Simple:** An empty plate setting on the table that tells you where dinner will go.

### React.lazy
**Meaning:** A React function that loads a component's code only when it is first rendered, using a dynamic import. The bundler splits it into a separate file, and a Suspense boundary shows a fallback meanwhile.
**Usage:** "Lazy load the editor, most visitors never open it."
**Related:** code splitting, Suspense, dynamic import, fallback UI (loading state)
**Plain:** A part of the website is downloaded only when someone actually needs it, so the first page loads faster.
**Simple:** You fetch the ladder from the shed only when a bulb needs changing.

### React.memo
**Meaning:** A wrapper that lets React skip re-rendering a component when its props are the same as last time, compared shallowly. New objects or functions passed on each render defeat it.
**Usage:** "memo won't help while you pass an inline object as a prop."
**Related:** useMemo, useCallback, rerender, React DevTools
**Plain:** If a piece of the page gets exactly the same information again, React can reuse it instead of redrawing it.
**Simple:** A clerk who sees an identical order form and hands over yesterday's copy instead of typing it again.

### forwardRef (ref forwarding)
**Meaning:** A React function that lets a component pass a ref from its parent to an element inside, for example to focus an input. Newer React versions accept ref as a normal prop, making it mostly unnecessary.
**Usage:** "The form library can't focus your custom input until you forward the ref."
**Related:** ref (element reference), useRef, props
**Plain:** It lets the outer part of a page reach one specific element hidden inside a reusable piece.
**Simple:** An extension handle that lets you press a switch located inside a cabinet.

### ref (element reference)
**Meaning:** In React, a handle that points directly to a DOM element or class instance, set through the ref attribute. It is used for focus, scrolling, measuring and third-party widgets that need the real node.
**Usage:** "Put a ref on the input and focus it when the dialog opens."
**Related:** useRef, forwardRef (ref forwarding), DOM
**Plain:** A direct pointer to one thing on the page, so code can act on it, for example by putting the cursor there.
**Simple:** A leash on one particular dog in the park, so you can reach exactly that one.

### synthetic event
**Meaning:** The event object React passes to handlers, a wrapper around the browser's native event with a consistent interface. The original is available as nativeEvent.
**Usage:** "stopPropagation on the synthetic event won't stop that listener you added straight on document."
**Related:** event object (event.target, currentTarget), event delegation, event bubbling
**Plain:** React hands your code its own tidy version of a click or key press that behaves the same in all browsers.
**Simple:** A translator who passes on every visitor's message in the same standard form.

### dangerouslySetInnerHTML
**Meaning:** The React prop that inserts a raw HTML string into an element, bypassing React's escaping. With untrusted content this allows cross-site scripting, so sanitize it first. The awkward name is a deliberate warning.
**Usage:** "Run the markdown output through a sanitizer before it goes into dangerouslySetInnerHTML."
**Related:** XSS, HTML sanitizer, innerHTML, Content Security Policy
**Plain:** A way to drop ready-made web page code into a page. If a stranger wrote it, that can be dangerous.
**Simple:** Letting a visitor pin anything to your notice board, including instructions people will follow without question.

### StrictMode double render
**Meaning:** In development, React's StrictMode calls components and some functions twice and mounts effects, cleans them up and mounts them again, to expose impure code and missing cleanup. Production builds don't do this.
**Usage:** "The request fires twice only in dev, that's StrictMode showing we have no cleanup."
**Related:** cleanup function (effect cleanup), useEffect, pure function
**Plain:** While developing, React deliberately runs some things twice to catch mistakes early.
**Simple:** A fire drill: you go through it an extra time on purpose to see whether anything goes wrong.

### React Fiber
**Meaning:** React's internal rendering engine, which represents the component tree as units of work. It can split rendering, pause, resume and prioritize updates before committing changes to the DOM.
**Usage:** "Thanks to Fiber the render phase can be interrupted, the commit can't."
**Related:** reconciliation, concurrent rendering (React concurrent mode), virtual DOM
**Plain:** The engine inside React that breaks screen updates into small steps so urgent ones can go first.
**Simple:** Washing dishes one plate at a time, so you can stop between plates to answer the door.

### concurrent rendering (React concurrent mode)
**Meaning:** React's ability to prepare a new screen in the background, pause it for urgent input and discard outdated work. It is used through features such as transitions, Suspense and deferred values.
**Usage:** "Wrap the tab switch in a transition so concurrent rendering keeps clicks responsive."
**Related:** React Fiber, useDeferredValue, Suspense, useTransition
**Plain:** React can work on a big update without freezing the page, and drop it if something newer comes in.
**Simple:** A painter working on a new sign stops to serve a customer, and starts over if the wording changed.

### React DevTools
**Meaning:** A browser extension for inspecting React apps. It shows the component tree with props, state and hooks, and its profiler records which components rendered and how long they took.
**Usage:** "Record a profile in React DevTools and see why the sidebar rerenders."
**Related:** browser DevTools, rerender, React.memo, profiler
**Plain:** An add-on that lets developers look inside a React website and see what is slow or wrong.
**Simple:** A glass case on a clock so you can watch which gears turn and how often.

### use client directive (use server)
**Meaning:** "use client" at the top of a file marks the boundary where components and their imports are sent to the browser. "use server" marks functions that run on the server but can be called from client code.
**Usage:** "Put use client on the dropdown only, not on the whole page."
**Related:** React Server Components, Server Actions, hydration, bundle size
**Plain:** Short labels in the code that say which parts run in the visitor's browser and which on the website's computer.
**Simple:** Stickers on a moving box: "goes upstairs" or "stays in the basement, call down to use it".

### window is not defined
**Meaning:** An error from code that touches window during server-side rendering or a build, where no browser exists. Move such code into an effect or event handler, or load the component only in the browser.
**Usage:** "That chart library reads window on import, load it client-side only."
**Related:** server-side rendering, global object, useEffect, hydration
**Plain:** The code tried to use something only a browser has, while it was running on a server.
**Simple:** Looking for the dashboard of a car while the car is still a set of parts at the factory.

### App Router and Pages Router
**Meaning:** The two routing systems in Next.js. The App Router, based on the app folder, uses Server Components and nested layouts. The older Pages Router maps files in the pages folder to routes with its own data functions.
**Usage:** "That example uses getServerSideProps, it's Pages Router and won't work in our app folder."
**Related:** file-based routing, React Server Components, nested layout (shared layout, root layout)
**Plain:** A newer and an older way Next.js websites organize their pages.
**Simple:** Two filing systems in one office: both find documents, but the rules for where to put them differ.

### nested layout (shared layout, root layout)
**Meaning:** A component that wraps all pages in a section, such as header and sidebar, and stays mounted while you navigate between them. Layouts can be nested, and the root layout wraps the whole app.
**Usage:** "Put the sidebar in the dashboard layout so it keeps its scroll position."
**Related:** file-based routing, App Router and Pages Router, children prop (component composition)
**Plain:** The frame around a website, like menu and header, that stays put while the middle changes.
**Simple:** A photo frame stays on the shelf while you swap the pictures inside.

### file-based routing
**Meaning:** A framework convention where the folders and file names in a project define the URL paths, so adding a file creates a page without writing a route table.
**Usage:** "Just add about/page.tsx, file-based routing picks it up."
**Related:** dynamic route (slug parameter), App Router and Pages Router, convention over configuration
**Plain:** The way files are arranged in the project decides the web addresses of the pages.
**Simple:** A building where the room number follows from floor and door, so no separate directory is needed.

### dynamic route (slug parameter)
**Meaning:** A route with a variable segment, such as /blog/[slug], where one page component serves many URLs and reads the value to load the matching content.
**Usage:** "Validate the slug and return a 404 if there's no matching post."
**Related:** file-based routing, slug, catch-all route, static site generation
**Plain:** One page design that shows different content depending on the last part of the web address.
**Simple:** One certificate template that prints whatever name you put in the blank.

### catch-all route
**Meaning:** A route that matches any number of remaining path segments, written for example as [...slug]. It serves deep documentation trees or a custom not-found page, and more specific routes take priority.
**Usage:** "The docs use a catch-all route, so any depth of folders just works."
**Related:** dynamic route (slug parameter), file-based routing, 404 page
**Plain:** A page that answers for every address under a section that nothing else claimed.
**Simple:** The front desk that receives any visitor who doesn't have a named office to go to.

### route guard (protected route)
**Meaning:** A check that redirects or blocks users who lack login or permission before showing a page. A guard in the browser is only a convenience, so the server must also enforce access on the data.
**Usage:** "The route guard hides the admin page, but the API still has to check the role."
**Related:** authentication, authorization, Next.js middleware (proxy file), redirect
**Plain:** A doorman for certain pages: if you aren't logged in, you are sent to the login screen.
**Simple:** A "staff only" door is polite, but the safe behind it still needs its own lock.

### route loader (route data loader)
**Meaning:** A function tied to a route that fetches its data before the page renders, as in React Router. The router runs it on navigation and hands the result to the component.
**Usage:** "Fetch in the route loader, then nested routes don't load one after another."
**Related:** React Router, request waterfall, fallback UI (loading state), server-side rendering
**Plain:** The information a page needs is collected while you are on the way there.
**Simple:** A waiter sets the table for your reservation before you sit down.

### Next.js middleware (proxy file)
**Meaning:** Code in Next.js that runs before a request reaches a page or route, used for redirects, rewrites, headers and quick login checks. Newer versions call the file proxy instead of middleware.
**Usage:** "Redirect the locale in proxy.ts, and keep the real permission check next to the data."
**Related:** HTTP middleware, rewrite, redirect, route guard (protected route)
**Plain:** A checkpoint that looks at each visit before the page is served and can send it elsewhere.
**Simple:** A receptionist who points visitors to the right floor before they reach any office.

### React Hook Form and Formik
**Meaning:** Two React libraries that manage form values, validation, errors and submission. React Hook Form relies mostly on uncontrolled inputs to limit re-renders, while Formik keeps values in React state.
**Usage:** "Register the fields with React Hook Form and plug the Zod schema into the resolver."
**Related:** Zod (schema validation library), controlled input, submit event, form validation
**Plain:** Helpers that keep track of what people type into forms and what is wrong with it.
**Simple:** A clerk who collects every field, circles the mistakes and only then sends the form on.

### Zod (schema validation library)
**Meaning:** A TypeScript-first library where you describe data shapes as schemas, check unknown values at runtime and derive static types from the same definition. It is common for API inputs, forms and environment variables.
**Usage:** "Parse the request body with Zod and return the issues as a 400."
**Related:** input validation, any and unknown, type inference, React Hook Form and Formik
**Plain:** A checker that makes sure incoming information really has the expected form before the program uses it.
**Simple:** A sorting tray with shaped holes: only pieces that fit get through.

### React Native for Web
**Meaning:** A library that renders React Native components and APIs such as View and Text in the browser using the DOM, so mobile and web apps can share interface code.
**Usage:** "The button is shared through React Native for Web, but navigation still differs."
**Related:** React Native, cross-platform development, DOM
**Plain:** It lets much of a phone app's screen code also run as a website.
**Simple:** One song arrangement that can be played on both piano and keyboard, with a few adjustments.

### Vue Composition API (ref, reactive)
**Meaning:** Vue's function-based style where state is created with ref or reactive, often inside script setup, and related logic is grouped into reusable composables. In script, a ref's value is accessed through .value.
**Usage:** "You forgot .value on the ref, that's why the count never changes."
**Related:** Vue Options API, composable, computed property, Proxy object
**Plain:** A way of building Vue pages where you collect everything about one feature in one place.
**Simple:** Packing a toolbox per job, such as all painting things together, instead of sorting by type of tool.

### Vue Options API
**Meaning:** Vue's object-based style where a component is described with sections such as data, methods, computed and watch. It remains supported and is common in older and smaller projects.
**Usage:** "This component is still Options API, keep it consistent instead of mixing styles."
**Related:** Vue Composition API (ref, reactive), computed property, watcher (watch, watchEffect)
**Plain:** A way of writing Vue pages by filling in fixed sections, one for data and one for actions.
**Simple:** A form with labeled boxes: values go in one box, actions in another.

### computed property
**Meaning:** A value derived from reactive data, as with computed in Vue. It is cached and recalculated only when something it reads changes, and it should have no side effects.
**Usage:** "Make the filtered list computed so it isn't rebuilt on every render."
**Related:** derived state, watcher (watch, watchEffect), reactivity, memoization
**Plain:** A value that works itself out from other values and updates when they change.
**Simple:** A spreadsheet cell with a sum: change a number above and the total follows.

### watcher (watch, watchEffect)
**Meaning:** In Vue, code that runs when reactive data changes, for side effects such as saving or fetching. watch names its sources and gives old and new values, watchEffect tracks whatever it reads.
**Usage:** "Use a watcher to refetch when the route ID changes."
**Related:** computed property, side effect, Vue Composition API (ref, reactive), useEffect
**Plain:** A lookout that does something whenever a certain value changes.
**Simple:** A smoke detector does nothing until the air changes, then it acts.

### Vue directive (custom directive)
**Meaning:** A reusable v- attribute you define yourself in Vue to run low-level DOM code on an element, such as focusing it or detecting outside clicks. It has hooks such as mounted and unmounted. Use components or composables for other logic.
**Usage:** "Write a v-focus directive instead of repeating that ref code everywhere."
**Related:** template directive, DOM, component lifecycle (mount, update, unmount)
**Plain:** A homemade instruction that developers can stick on any page element to give it an extra behavior.
**Simple:** A self-made "closes by itself" spring you can fit to any door in the house.

### component slot (Vue slot, Svelte snippet)
**Meaning:** A placeholder in a component that the parent fills with its own markup. Vue uses slot, including named and scoped slots, and current Svelte uses snippets rendered with the render tag.
**Usage:** "Add a named slot for the card footer instead of five footer props."
**Related:** children prop (component composition), props, web components
**Plain:** A gap left in a reusable page piece where you can put your own content.
**Simple:** A greeting card with a blank panel for your own message.

### provide and inject
**Meaning:** A Vue feature where an ancestor provides a value and any descendant injects it, without passing it through each level. It suits themes, form contexts and component libraries.
**Usage:** "The tabs provide the active ID and each panel injects it."
**Related:** prop drilling, useContext, Pinia (Vuex), component slot (Vue slot, Svelte snippet)
**Plain:** An outer part of the page offers information, and any part inside can pick it up directly.
**Simple:** A water tank on the roof that any apartment below can tap, without neighbors passing buckets.

### Svelte runes ($state, $derived)
**Meaning:** Special markers in Svelte that tell the compiler about reactivity. $state declares changing values, $derived computes values from them and $effect runs side effects.
**Usage:** "Replace the reactive label with $derived, it's clearer with runes."
**Related:** reactivity, computed property, signals, compiler
**Plain:** Small keywords that tell Svelte which values can change, so the screen updates along with them.
**Simple:** Flags stuck on certain spreadsheet cells saying "watch this one" or "calculate this from those".

### Angular module (NgModule, standalone component)
**Meaning:** NgModule is Angular's older way to group components, directives and providers. Standalone components declare their own imports without a module and are the default approach in current Angular.
**Usage:** "Generate it standalone and import just the directives it needs."
**Related:** lazy loading, Angular service and dependency injection, tree shaking
**Plain:** Two ways Angular keeps track of which building blocks belong together: in a shared group, or each block listing its own needs.
**Simple:** A shared class supply list versus each pupil carrying their own list.

### Angular service and dependency injection
**Meaning:** A service is a class holding shared logic or state, such as API calls. Angular's injector creates it and hands it to components that ask for it, which also lets tests swap in fakes.
**Usage:** "Move the HTTP calls into a service and inject it, the component does too much."
**Related:** dependency injection, singleton, Angular module (NgModule, standalone component), mock
**Plain:** Shared helpers that the framework delivers to whichever part of the page asks for them.
**Simple:** A hotel guest calls for towels and they are brought up, no need to own a laundry.

### change detection (Angular, Zone.js)
**Meaning:** How Angular works out which views to update after something happens. Traditionally Zone.js notices clicks, timers and requests and triggers a check. Signals and zoneless setups make updates more targeted.
**Usage:** "The value changed outside Angular's zone, so change detection never ran."
**Related:** Angular signals, OnPush strategy, rerender, dirty checking
**Plain:** The way the framework notices something happened and refreshes what you see.
**Simple:** A guard who walks the rooms after every noise to see what moved.

### Angular signals
**Meaning:** Reactive values in Angular, created with signal and computed, that track who reads them. When one changes, Angular can update just the affected views and derived values.
**Usage:** "Make the selected item a signal and the total a computed, no manual subscriptions."
**Related:** change detection (Angular, Zone.js), RxJS (observable), computed property
**Plain:** Values that tell the parts using them when they change.
**Simple:** A newsletter: only subscribers hear about the change, not the whole street.

### Preact
**Meaning:** A small JavaScript library with a React-like component and hooks API. A compatibility layer lets many React packages work with it, and it is chosen when download size matters.
**Usage:** "The embeddable widget uses Preact to stay tiny."
**Related:** virtual DOM, bundle size, React hook (hooks)
**Plain:** A lightweight alternative to React that makes websites download less code.
**Simple:** A folding bike that rides much like a full-size one but is easier to carry.

### Lit
**Meaning:** A small library for building web components with reactive properties and HTML templates written in JavaScript. The resulting custom elements work in plain pages or alongside other frameworks.
**Usage:** "Build the design system in Lit so every team can use it, whatever their framework."
**Related:** web components, custom elements, Shadow DOM, template literal (backtick string)
**Plain:** A tool for making your own reusable page elements that work almost anywhere.
**Simple:** A standard light bulb fitting: make the bulb once and it screws into many different lamps.

### Alpine.js
**Meaning:** A small JavaScript library that adds interactive behavior through attributes such as x-data and x-on in your HTML, often on server-rendered pages that don't need a full frontend framework.
**Usage:** "For one dropdown just use Alpine, we don't need a build step."
**Related:** htmx, progressive enhancement, server-side rendering
**Plain:** A light tool for adding small touches like menus that open, written right into the page.
**Simple:** Adding a few battery lights to a room instead of rewiring the house.

### Ember.js
**Meaning:** A long-standing JavaScript framework for ambitious single-page apps with strong conventions, a built-in router and a command line tool. It is seen mostly in established codebases.
**Usage:** "In Ember the route file loads the model, follow the folder conventions."
**Related:** single-page application, convention over configuration, Angular module (NgModule, standalone component)
**Plain:** A complete, opinionated toolkit for building web apps where much is decided for you.
**Simple:** A furnished apartment: you live by its layout, but everything is already in place.

### Gatsby
**Meaning:** A React-based site generator that pulls content from files, content systems or APIs through a GraphQL data layer and builds pages ahead of time. It is found in many existing blogs and marketing sites.
**Usage:** "The marketing site is on Gatsby, so content changes need a rebuild."
**Related:** static site generation, GraphQL, headless CMS
**Plain:** A tool that turns content and React pieces into finished web pages before anyone visits.
**Simple:** Printing all the brochures in advance instead of writing each one when a visitor asks.

### Framer Motion (Motion)
**Meaning:** An animation library, now named Motion, best known for animating React components declaratively, including layout changes, gestures and elements leaving the page. It also has versions for Vue and plain JavaScript.
**Usage:** "Wrap the list in AnimatePresence so removed items can fade out."
**Related:** CSS transitions, GSAP, prefers-reduced-motion
**Plain:** A toolkit for smooth movement on a website, such as cards sliding in or fading away.
**Simple:** A stagehand who moves the scenery gently: you say where it should end up, not each step.

### GSAP
**Meaning:** A JavaScript animation library for sequencing precise animations of elements, SVG and canvas values on timelines, with plugins such as ScrollTrigger for effects tied to scrolling.
**Usage:** "Put the hero animation on a GSAP timeline and drive it with ScrollTrigger."
**Related:** Framer Motion (Motion), SVG, requestAnimationFrame, prefers-reduced-motion
**Plain:** A popular tool for choreographing detailed animations on web pages, including ones that react as you scroll.
**Simple:** A conductor telling each instrument exactly when to come in.

### Three.js (React Three Fiber)
**Meaning:** A JavaScript library for 3D graphics in the browser, handling scenes, cameras, lights and models on top of WebGL or WebGPU. React Three Fiber lets you build such scenes as React components.
**Usage:** "Load the product model in Three.js and dispose the geometry when the viewer closes."
**Related:** WebGL, WebGPU, canvas, glTF
**Plain:** A toolkit for showing 3D objects on a website that you can turn and look at.
**Simple:** A tiny film set inside the page: you place objects, lights and a camera.

### D3.js
**Meaning:** A JavaScript library that binds data to elements, usually SVG, and provides scales, axes, shapes and layouts for building custom visualizations. It gives fine control and requires more work than chart libraries.
**Usage:** "Use D3 only for the scales and path math, and let React render the SVG."
**Related:** SVG, Chart.js and Recharts, data visualization
**Plain:** A toolkit for drawing your own charts and graphics from data on a web page.
**Simple:** A box of rulers, compasses and pens rather than a ready-printed chart.

### Chart.js and Recharts
**Meaning:** Libraries with ready-made charts such as bar, line and pie. Chart.js draws on a canvas and works with any framework. Recharts is built for React and renders SVG from components.
**Usage:** "A line chart in Recharts is ten minutes of work, don't hand-roll it."
**Related:** D3.js, canvas, SVG, data visualization
**Plain:** Toolkits that turn your numbers into standard charts on a website with little effort.
**Simple:** A chart maker with preset molds: pour in numbers and out comes a bar chart.
