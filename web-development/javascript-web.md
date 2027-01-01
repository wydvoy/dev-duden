# JavaScript on the web

JavaScript as it is used in the browser.

### JavaScript (JS)
**Meaning:** The programming language built into browsers that makes pages interactive, and which also runs on servers through Node.js, Deno and Bun. It is dynamically typed and handles many tasks through an event loop with asynchronous code.
**Usage:** "The page should still show the article if the JavaScript fails to load."
**Related:** TypeScript (TS), ECMAScript (ES6, ES2015), DOM, Node.js
**Plain:** JavaScript is the language that makes websites react when you click, type or scroll.
**Simple:** HTML builds the house, CSS paints it, and JavaScript makes the doorbell and lights work.

### ECMAScript (ES6, ES2015)
**Meaning:** The standard that defines the JavaScript language, maintained by the TC39 committee with an edition each year. ES2015, also called ES6, was a large update that brought classes, modules, arrow functions, let, const and promises.
**Usage:** "That syntax is newer than our build target, transpile it down from the current ECMAScript."
**Related:** JavaScript (JS), TC39, transpiler, polyfill
**Plain:** The official rulebook for JavaScript. Names with years say which edition added a feature.
**Simple:** Yearly editions of a grammar book for the same language, with one edition that added a lot at once.

### TypeScript (TS)
**Meaning:** A language from Microsoft that adds static types to JavaScript. A checker finds type errors before the code runs, then the types are removed to produce plain JavaScript, so data from outside still needs runtime validation.
**Usage:** "TypeScript says it's a User, but the API can send anything, so validate it."
**Related:** JavaScript (JS), type checking, tsconfig.json, transpiler
**Plain:** TypeScript is JavaScript with labels saying what kind of data goes where, so many mistakes are caught early.
**Simple:** Labeled sockets that stop you plugging the wrong cable in, checked before the power is switched on.

### script tag (inline and external script)
**Meaning:** The HTML element that runs JavaScript, written inline between the tags or loaded from a file with src. A classic external script blocks parsing unless marked defer or async, and a strict Content Security Policy can block inline code.
**Usage:** "Add defer to that script tag so it doesn't hold up the page."
**Related:** defer attribute, async attribute, module script (type=module), Content Security Policy (CSP)
**Plain:** The place in a web page's code where its JavaScript is written or fetched from.
**Simple:** A recipe either writes a step right there or says "see the card in the drawer".

### module script (type=module)
**Meaning:** A script loaded with type="module", which can use import and export. It runs in strict mode with its own scope, is deferred by default, runs once per URL and is fetched with CORS rules.
**Usage:** "Opening the file from disk fails because module scripts need to come from a server."
**Related:** ES modules, script tag (inline and external script), import map, bundler
**Plain:** A newer way to load JavaScript in which files can borrow pieces from each other without stepping on each other.
**Simple:** Toolboxes with their own compartments, where you ask another box for just the wrench you need.

### strict mode (use strict)
**Meaning:** A stricter variant of JavaScript, switched on with "use strict", that turns some silent mistakes into errors, such as assigning to an undeclared variable. Modules and class bodies are strict automatically.
**Usage:** "The old script creates a global by accident, strict mode would have thrown an error."
**Related:** JavaScript (JS), ES modules, linter, global scope
**Plain:** A setting that makes JavaScript complain about sloppy code instead of quietly carrying on.
**Simple:** A driving instructor who points out every rolled stop sign instead of letting it slide.

### document object
**Meaning:** The JavaScript object that represents the loaded page and is the entry point to the DOM. Code uses it to find, create and change elements, read cookies and listen for page events.
**Usage:** "Query it from document once and keep the reference instead of searching on every click."
**Related:** DOM, global object, querySelector, createElement and append
**Plain:** The document object is how code gets hold of what is on the web page, such as text, buttons and pictures, and changes it.
**Simple:** Like the editable master file of a poster: change a line there and the poster on the wall changes with it.

### var, let and const
**Meaning:** The three keywords for declaring variables in JavaScript. let and const are limited to the surrounding block, and const can't be reassigned. var, the old form, is visible in the whole function and can be redeclared.
**Usage:** "Use const by default and let only when the value really changes, no new var in this codebase."
**Related:** JavaScript scope (block scope, function scope), variable hoisting (JavaScript hoisting), linter
**Plain:** These are three ways to give a value a name in a web page's code. They differ in where the name works and whether it can point to something else later.
**Simple:** const is a name engraved on a door, let is a name card you can swap, and var is an old card that also shows up in neighboring rooms.

### JavaScript scope (block scope, function scope)
**Meaning:** The region of code where a variable can be used. let and const live inside the nearest pair of braces, var lives in the whole function, and top-level names in classic scripts are shared across the page.
**Usage:** "The total is declared inside the if block, so it's out of scope when you try to return it."
**Related:** closure, var, let and const, ES modules
**Plain:** Scope decides which parts of the code can see a name. A name created inside a small section usually cannot be used outside it.
**Simple:** A note on the fridge is visible to the whole household, a note in your coat pocket only to you while you wear the coat.

### variable hoisting (JavaScript hoisting)
**Meaning:** JavaScript registers declarations for a scope before running its code. Function declarations can be called early, var variables read as undefined before their line, and let, const and class throw an error if used too soon.
**Usage:** "It logs undefined instead of crashing because var is hoisted, switch to const and you'll see the mistake."
**Related:** var, let and const, temporal dead zone, function declaration
**Plain:** The browser reads which names exist before it runs the code line by line. Some names can be used early, others cause an error.
**Simple:** A guest list is printed before the party: the name is already known, but the person may not have arrived yet.

### closure
**Meaning:** A function together with the variables from the place where it was created, which it can still use later. In web code it lets event handlers and callbacks keep data without global variables.
**Usage:** "The click handler closes over the old count, that's why it always shows zero."
**Related:** JavaScript scope (block scope, function scope), callback, stale closure, event listener
**Plain:** A closure is a piece of code that remembers the values around it from when it was made, even if it runs much later.
**Simple:** Like a child who moves away but keeps the key to the family shed and can still open it years later.

### arrow function
**Meaning:** A short JavaScript function syntax written with =>. It has no this or arguments of its own, uses those of the surrounding code, and can't be called with new.
**Usage:** "Make that handler an arrow function so this still points to the class instance."
**Related:** this keyword (this binding), callback, closure
**Plain:** An arrow function is a compact way to write a small piece of reusable code, often used for "do this when that happens".
**Simple:** Like a sticky note with a short instruction instead of a full form with headline and signature.

### this keyword (this binding)
**Meaning:** A special value inside a function that refers to the object it runs on. For regular functions it is decided by how the function is called, not where it was written. Arrow functions take it from the surrounding code.
**Usage:** "You passed the method as a callback, so this is no longer your object. Bind it or wrap it in an arrow."
**Related:** arrow function, bind, prototype (prototype chain), event listener
**Plain:** The word this in code means "the thing I am working on right now". Which thing that is can change depending on who calls the code.
**Simple:** "My desk" means a different desk depending on which colleague says it.

### prototype (prototype chain)
**Meaning:** In JavaScript, the object that another object falls back to when a property isn't found on it. Lookups follow this chain upward, and it is how classes, arrays and strings share methods.
**Usage:** "map isn't on your array itself, it comes from Array.prototype further up the chain."
**Related:** class syntax, this keyword (this binding), inheritance, prototype pollution
**Plain:** A prototype is a backup object. If something is missing on one object, JavaScript looks for it on the backup, then on the backup's backup.
**Simple:** You can't find a recipe in your own notebook, so you check your parent's, then your grandparent's.

### truthy and falsy
**Meaning:** How JavaScript treats any value in a condition. false, 0, -0, 0n, the empty string, null, undefined and NaN count as false. Nearly everything else, including empty arrays and empty objects, counts as true.
**Usage:** "The discount of 0 gets skipped because 0 is falsy, check for undefined instead."
**Related:** type coercion, nullish coalescing (??), == and === (loose and strict equality)
**Plain:** When code asks "if this value", some values like zero or empty text count as no, and almost everything else counts as yes.
**Simple:** A doorman who turns away anyone holding nothing, but lets in someone carrying an empty box because a box is still something.

### == and === (loose and strict equality)
**Meaning:** JavaScript's two equality checks. === is true only if type and value match. == first converts the values to a common type, which gives surprising results such as 0 == "" being true.
**Usage:** "Always use ===, the input value is a string and loose equality is hiding that."
**Related:** type coercion, truthy and falsy, linter
**Plain:** One comparison asks "are these exactly the same kind of thing with the same value", the other also accepts things that only look alike after conversion.
**Simple:** A strict cashier takes only a real ten-euro note, a relaxed one also accepts a slip of paper with "10" written on it.

### type coercion
**Meaning:** JavaScript converting a value from one type to another on its own, for example turning a number into text when adding it to a string. Form fields and URL parameters arrive as text, which makes this a common source of bugs.
**Usage:** "The total says 105 instead of 15, the input value got coerced into string concatenation."
**Related:** == and === (loose and strict equality), truthy and falsy, NaN
**Plain:** The language quietly changes one kind of value into another, such as treating a number as text, and the result may not be what you meant.
**Simple:** You hand a clerk "10" and "5" on paper, and instead of adding them the clerk tapes them together into "105".

### null and undefined
**Meaning:** JavaScript's two values for "nothing". undefined means a value was never set or a property doesn't exist. null is usually assigned on purpose to say that something is empty, for example by an API.
**Usage:** "The API sends null for no avatar, undefined means we didn't request the field at all."
**Related:** optional chaining (?.), nullish coalescing (??), truthy and falsy
**Plain:** Both mean there is no value. One usually says nobody filled it in, the other says someone deliberately left it empty.
**Simple:** On a form, a skipped line is undefined, a line with a deliberate stroke through it is null.

### NaN
**Meaning:** The number value meaning "Not a Number", produced by failed math such as parsing text that isn't a number. It spreads through later calculations and is not equal to itself, so check it with Number.isNaN.
**Usage:** "The cart total shows NaN because one price field is an empty object, not a number."
**Related:** type coercion, Number.isNaN, parseInt
**Plain:** NaN is what a web page shows when it tried to calculate with something that wasn't a number.
**Simple:** Asking a calculator for "apple times three" gives an error, and every sum that uses that answer is broken too.

### optional chaining (?.)
**Meaning:** An operator that reads a property or calls a method only if the value before it isn't null or undefined. Otherwise the whole expression becomes undefined instead of throwing an error.
**Usage:** "Write user?.address?.city, the address is missing for guests."
**Related:** nullish coalescing (??), null and undefined, Cannot read properties of undefined
**Plain:** It lets code look for a detail inside another detail and simply get nothing if a step is missing, without crashing.
**Simple:** You ring a friend's flat, and if nobody lives there you just walk on instead of breaking down the door.

### nullish coalescing (??)
**Meaning:** An operator that returns the right-hand value only when the left one is null or undefined. Unlike ||, it keeps valid values such as 0, false or an empty string.
**Usage:** "Use ?? for the default page size, with || a saved zero gets replaced."
**Related:** optional chaining (?.), null and undefined, truthy and falsy
**Plain:** It means "use this value, and if there is none at all, use the backup one".
**Simple:** You serve the drink a guest asked for, even if it's plain water, and pick one yourself only when they said nothing.

### destructuring
**Meaning:** Syntax that unpacks values from arrays or properties from objects into separate variables in one statement. It is everywhere in component props, API responses and hook results, and can set default values.
**Usage:** "Destructure id and title in the parameter list so we stop writing props everywhere."
**Related:** spread and rest syntax (...), props, ES modules
**Plain:** A short way to take the parts you need out of a bundle of data and give each its own name.
**Simple:** Unpacking a lunch box and putting the sandwich and the apple on the table as two separate things.

### spread and rest syntax (...)
**Meaning:** Three dots that either expand an array or object into its parts, for example to copy and extend it, or collect remaining items into one array or object, for example in function parameters.
**Usage:** "Spread the old settings first and then the new ones, so the new values win."
**Related:** destructuring, immutability (immutable update), shallow copy and deep copy (structuredClone)
**Plain:** The three dots either pour everything out of a container or sweep the leftovers into one.
**Simple:** Tipping a bag of marbles into a new bag and adding two more, or scooping all the remaining marbles into one jar.

### template literal (backtick string)
**Meaning:** A JavaScript string written between backticks. It can span several lines and insert values or expressions with ${...}. It does not escape HTML, so user input placed into markup this way stays unsafe.
**Usage:** "Build the URL with a template literal instead of five plus signs."
**Related:** string concatenation, tagged template, XSS
**Plain:** A way to write text with gaps that the code fills in, such as a name inside a greeting.
**Simple:** A form letter reading "Dear ___" where the blank is filled with each customer's name.

### array methods (map, filter, reduce)
**Meaning:** Built-in functions for processing lists without hand-written loops. map transforms every item, filter keeps the ones that pass a test, and reduce combines them into one result. None of them changes the original array.
**Usage:** "Filter out the sold-out products, then map the rest to cards."
**Related:** arrow function, immutability (immutable update), list rendering (rendering arrays)
**Plain:** Ready-made tools that work through a list for you: change each entry, pick some of them, or add them all up.
**Simple:** With a pile of receipts you can convert each to euros, keep only the travel ones, or total them.

### shallow copy and deep copy (structuredClone)
**Meaning:** A shallow copy duplicates only the top level, so nested objects are still shared with the original. A deep copy duplicates everything inside. structuredClone is the built-in way, though it can't copy functions or DOM elements.
**Usage:** "Spreading only made a shallow copy, editing the copied address changed the original too."
**Related:** spread and rest syntax (...), immutability (immutable update), reference
**Plain:** A surface copy still points to the same inner parts as the original. A full copy makes its own version of everything.
**Simple:** Copying a folder of shortcuts still opens the same files. Copying the files themselves lets you edit them without touching the originals.

### immutability (immutable update)
**Meaning:** Updating data by creating a new object or array with the change instead of editing the existing one. React and similar libraries compare references, so a mutated object can look unchanged and the screen won't update.
**Usage:** "Don't push into the state array, return a new one or React won't rerender."
**Related:** spread and rest syntax (...), setState (functional update), shallow copy and deep copy (structuredClone)
**Plain:** Instead of scribbling on the old data, the code writes a new version. That way the page can easily notice something changed.
**Simple:** An office notices a new sheet in the tray, but not a single word quietly changed on a sheet it has already filed.

### JSON.parse and JSON.stringify
**Meaning:** Built-in JavaScript functions that convert between JSON text and objects. Web code uses them for request bodies and browser storage. Dates come back as strings and undefined properties are dropped.
**Usage:** "localStorage only holds strings, so stringify on save and parse on load."
**Related:** JSON, localStorage, Unexpected token < in JSON
**Plain:** One function turns data into plain text so it can be saved or sent, the other turns that text back into data.
**Simple:** Flattening a cardboard box into a sheet for shipping and folding it up again on arrival.

### Unexpected token < in JSON
**Meaning:** An error when code tries to parse an HTML page as JSON, because HTML starts with <. Typical causes are a wrong API URL, a 404 or 500 error page, or a redirect to a login page.
**Usage:** "Open the network tab, that endpoint is returning our 404 page, not JSON."
**Related:** JSON.parse and JSON.stringify, response.ok (fetch status check), Content-Type header
**Plain:** The app expected a neat package of data but got a web page instead, often an error page, and could not read it.
**Simple:** You order a spare part by mail and open the box to find a leaflet saying the shop has moved.

### Cannot read properties of undefined
**Meaning:** A TypeError thrown when code accesses a property on a value that is undefined. On web pages this often happens because data hasn't loaded yet, a response has a different shape, or a lookup found nothing.
**Usage:** "It crashes on first render because the user is still undefined, add a loading check."
**Related:** optional chaining (?.), null and undefined, stack trace
**Plain:** The code tried to get a detail from something that isn't there, and stopped.
**Simple:** Trying to open the drawer of a cupboard that has not been delivered yet.

### is not defined (ReferenceError)
**Meaning:** A ReferenceError saying code used a name that doesn't exist in any reachable scope. Common reasons are a typo, a missing import, a variable declared inside another block, or a browser-only global used on the server.
**Usage:** "formatPrice is not defined, you forgot to import it after moving the file."
**Related:** JavaScript scope (block scope, function scope), ES modules, window is not defined
**Plain:** The code mentions a name that it has never heard of at that spot.
**Simple:** Asking for "Sam" in an office where nobody by that name works on this floor.

### is not a function (TypeError)
**Meaning:** A TypeError thrown when code tries to call a value that isn't a function. Typical causes are mixing up default and named imports, a misspelled method, or using an array method on an object.
**Usage:** "data.map is not a function, the API wraps the list in an object now."
**Related:** ES modules, TypeError, stack trace
**Plain:** The code tried to use something as an action, but it is just a piece of data or nothing at all.
**Simple:** Pressing a painted-on light switch and expecting the lamp to turn on.

### Maximum call stack size exceeded
**Meaning:** A RangeError thrown when function calls nest too deeply, almost always through endless recursion. On web pages typical causes are functions calling each other in a circle or an event handler that triggers its own event.
**Usage:** "The change handler sets the value, which fires change again, until the stack blows up."
**Related:** recursion, call stack, stack trace, infinite render loop (Too many re-renders)
**Plain:** A piece of code kept calling itself without ever finishing until the browser gave up.
**Simple:** Stacking a new plate on the pile every time you look at the pile, until it topples.

### Failed to fetch (NetworkError)
**Meaning:** The TypeError that fetch raises when the browser gets no response it may hand to the script. Causes include being offline, a CORS rejection, a DNS or certificate problem, or a blocker extension. Browsers word it differently.
**Usage:** "Failed to fetch with a 200 in the server logs usually means the CORS header is missing."
**Related:** CORS, response.ok (fetch status check), network tab
**Plain:** The page tried to ask a server for something and got no usable answer, so it can't even tell what the server said.
**Simple:** You phone a shop and the call never connects, or someone between you refuses to pass on the answer.

### stack trace
**Meaning:** The list of function calls that led to an error, with file names and line numbers, shown in the browser console or server logs. In production web code it needs source maps to point at the original files.
**Usage:** "Paste the stack trace, the top frame in our own code is where I'd look first."
**Related:** source map, Maximum call stack size exceeded, debugger statement (breakpoint)
**Plain:** A trail showing which steps the program went through just before something went wrong.
**Simple:** Like retracing a lost parcel through each depot it passed, ending at the one where it vanished.

### try...catch (JavaScript error handling)
**Meaning:** A statement that runs code and, if it throws, jumps to a catch block instead of stopping. It catches errors from awaited promises, but not from callbacks or promises that run later without await.
**Usage:** "The try block doesn't catch it because you forgot to await the call."
**Related:** async/await, window.onerror (global error handler), error boundary
**Plain:** It lets the code attempt something risky and have a plan ready if it fails, so the rest of the page keeps working.
**Simple:** A safety net under a trapeze: it only helps while the net is still stretched out when you fall.

### window.onerror (global error handler)
**Meaning:** A browser hook that receives errors no other code caught, with the message, source file and line. Error tracking tools use it. Failed promises need the separate unhandledrejection event.
**Usage:** "Hook window.onerror and unhandledrejection so production crashes end up in our logs."
**Related:** try...catch (JavaScript error handling), error tracking, stack trace
**Plain:** A last safety point that notices mistakes on a web page that nothing else handled, so they can be reported.
**Simple:** The lost property office of a station: whatever nobody else picked up lands there.

### event object (event.target, currentTarget)
**Meaning:** The object passed to an event listener with details about what happened. target is the element where the event started, currentTarget is the element whose listener is running now.
**Usage:** "Clicking the icon makes event.target the svg, use currentTarget to get the button."
**Related:** event listener, event delegation, event bubbling
**Plain:** When something happens on a page, such as a click, the code gets a small report saying what happened and where.
**Simple:** A doorbell report saying the back button was pressed, even though the alarm is wired to the whole front door.

### once and signal listener options
**Meaning:** Options for addEventListener that remove a listener automatically. once removes it after the first call, and signal removes it when the linked AbortController is aborted, which can clean up many listeners at once.
**Usage:** "Pass the same signal to all four listeners and abort it when the dialog closes."
**Related:** AbortController, event listener, cleanup function (effect cleanup), memory leak (detached DOM nodes)
**Plain:** Settings that tell the page to stop listening by itself, either after one time or when you give a single stop command.
**Simple:** A ticket valid for one ride, and a master switch that turns off every hallway light together.

### keyboard event (keydown, KeyboardEvent.key)
**Meaning:** Events such as keydown and keyup fired when keys are pressed and released. The key property gives the character or key name, and modifier flags show whether Ctrl, Shift or Meta are held.
**Usage:** "Listen for keydown and check key === 'Escape' to close the modal."
**Related:** event object (event.target, currentTarget), keyboard navigation, IME composition
**Plain:** The page is told which key you pressed, so it can react, for example by closing a window or opening search.
**Simple:** A piano that knows which key went down and whether your foot was on the pedal.

### input and change events
**Meaning:** Two form events. input fires on every edit, such as each typed letter. change fires once the value is committed, for text fields typically when focus leaves. React's onChange behaves like input.
**Usage:** "Search on input with a debounce, save the setting on change."
**Related:** debounce, submit event, controlled input
**Plain:** One signal says "the text is being changed right now", the other says "the person has finished changing it".
**Simple:** Watching a friend write a message letter by letter versus only reading it once they hand it over.

### submit event
**Meaning:** The event fired on a form when the user sends it with a submit button or the Enter key. Apps call preventDefault to send the data with script instead of reloading. Calling form.submit() skips the event.
**Usage:** "Handle submit on the form, not click on the button, so Enter works too."
**Related:** FormData, preventDefault, form validation
**Plain:** The moment a form is sent off. The page can step in here to check it or send it in its own way.
**Simple:** The instant you hand a form over the counter, when the clerk can still glance at it before filing it.

### DOMContentLoaded and load events
**Meaning:** Two page milestones. DOMContentLoaded fires when the HTML is parsed and deferred and module scripts have run. load fires on window later, when images, stylesheets and other resources have also arrived.
**Usage:** "Don't wait for load to wire up the menu, one slow image would delay it."
**Related:** defer attribute, document object, Largest Contentful Paint
**Plain:** One signal means the page's structure is ready, the other means all its pictures and other files have arrived too.
**Simple:** First the shelves are built and you can walk the aisles, later every product has been stocked on them.

### beforeunload (unsaved changes warning)
**Meaning:** An event fired before the page is closed, reloaded or left. Cancelling it makes the browser ask the user to confirm. The message text is fixed by the browser, and mobile browsers may not fire it reliably.
**Usage:** "Only attach beforeunload while the form is dirty, then remove it after saving."
**Related:** autosave, event listener, page visibility
**Plain:** It is what triggers the "are you sure you want to leave, changes may be lost" question.
**Simple:** A friend stopping you at the door to ask whether you really want to leave your half-written letter behind.

### error event on images (onerror fallback)
**Meaning:** The event an img element fires when its file can't be loaded or decoded. Pages use it to swap in a default picture or hide the element, taking care that a failing fallback doesn't loop.
**Usage:** "Set a default avatar in onerror and clear the handler first so it can't loop."
**Related:** event listener, lazy loading, alt text
**Plain:** If a picture on a page is broken, the code notices and shows a replacement instead of an empty box.
**Simple:** A frame that slips in a spare photo when the intended one never arrives.

### textContent and innerText
**Meaning:** Element properties for reading and setting plain text. Markup assigned to them is shown as characters, not executed. textContent returns all text including hidden parts, innerText follows what is actually rendered and is slower.
**Usage:** "Put the username in with textContent, never innerHTML."
**Related:** innerHTML, XSS, DOM
**Plain:** These let code put words on a page that stay just words, even if someone typed something that looks like code.
**Simple:** Reading a note aloud word for word instead of carrying out whatever it says.

### classList
**Meaning:** A property of an element for working with its CSS classes one by one, with methods such as add, remove, toggle and contains. It avoids rewriting the whole className string.
**Usage:** "Just toggle the open class with classList and let CSS do the animation."
**Related:** CSS class, DOM, textContent and innerText
**Plain:** A handy list of the style labels on a page element, so code can stick one on or peel one off.
**Simple:** Adding or removing name tags on a suitcase without disturbing the other tags.

### getBoundingClientRect
**Meaning:** A DOM method returning an element's size and position relative to the viewport, including padding, border and transforms. It is used for tooltips and drag logic, and calling it repeatedly between style changes forces costly layout work.
**Usage:** "Position the tooltip from the button's getBoundingClientRect and add the scroll offset."
**Related:** viewport, getComputedStyle, layout thrashing, Intersection Observer
**Plain:** It tells the code where something currently sits on the screen and how big it is.
**Simple:** Measuring where a picture hangs, counted from the edges of the window you're looking through, not from the house.

### scrollIntoView
**Meaning:** A method that scrolls the page or a scrollable container until an element is visible. Options control alignment and smooth scrolling, and the CSS scroll-margin property keeps it clear of fixed headers.
**Usage:** "Call scrollIntoView on the first invalid field so the user sees the error."
**Related:** scroll-margin, smooth scrolling, getBoundingClientRect
**Plain:** It moves the page for you so that a particular spot comes onto the screen.
**Simple:** A helper who flips a recipe book open to exactly the step you need.

### matchMedia
**Meaning:** A browser method that tests a CSS media query from JavaScript and can notify you when the result changes, for example for screen width, dark mode or reduced motion preference.
**Usage:** "Use matchMedia for prefers-reduced-motion and skip the intro animation."
**Related:** media query, dark mode, responsive design
**Plain:** It lets a website's code ask things like "is this a narrow screen" or "does this person prefer dark colors".
**Simple:** A lamp sensor that notices when the room turns dark and tells you the moment it changes.

### getComputedStyle
**Meaning:** A method returning the CSS values the browser actually applies to an element after stylesheets, inheritance and inline styles are combined. The result is read-only and can force the browser to recalculate styles.
**Usage:** "element.style is empty here, read the color with getComputedStyle."
**Related:** CSS cascade, specificity, CSS custom properties
**Plain:** It asks the browser how something really looks right now, after all the style rules have had their say.
**Simple:** Several people chose paint for a wall, and this looks at the wall to see which color actually won.

### createElement and append
**Meaning:** DOM methods for building page content in code. document.createElement makes a new element, and append inserts elements or text into a parent, where they appear once that parent is on the page.
**Usage:** "Create the list items with createElement and append them all in one go."
**Related:** DOM, document object, DocumentFragment, textContent and innerText
**Plain:** One makes a new piece of a web page, such as a button, and the other puts it into place.
**Simple:** Making a new building block and then snapping it onto the model.

### cloneNode
**Meaning:** A DOM method that copies an element. With true it includes all descendants, otherwise only the element itself and its attributes. Listeners added with addEventListener are not copied, and duplicated IDs need fixing.
**Usage:** "Clone the row from the template with cloneNode(true) and fill in the cells."
**Related:** template element, createElement and append, DOM
**Plain:** It duplicates a part of a web page, either just the outer piece or everything inside it too.
**Simple:** Photocopying a blank form: you get the layout, but not the people who were watching the original.

### DOMParser
**Meaning:** A browser object that turns an HTML or XML string into a separate document you can query. Scripts in it don't run, but parsing is not sanitizing, so inserting its nodes into the page can still be unsafe.
**Usage:** "Parse the feed with DOMParser and pull out the titles with querySelectorAll."
**Related:** innerHTML, XML, HTML sanitizer
**Plain:** It reads a lump of web page text and arranges it into parts that code can search, without showing it.
**Simple:** Laying out the pieces of a flat-pack delivery on the floor to find the one screw you need, without building anything.

### FormData
**Meaning:** A browser object that collects a form's field names and values, including files. Passed as a fetch body it is sent as multipart/form-data, and you shouldn't set the Content-Type header yourself.
**Usage:** "Send the upload as FormData and remove your manual Content-Type, the boundary is missing."
**Related:** multipart/form-data, submit event, Headers, Request and Response objects
**Plain:** A ready-made envelope that gathers everything typed and attached in a form so it can be sent.
**Simple:** A clerk putting your filled form and your photo into one labeled folder.

### URLSearchParams
**Meaning:** A built-in object for reading and building query strings, the part of a URL after the question mark. It handles encoding of special characters and repeated keys.
**Usage:** "Keep the filters in URLSearchParams so a shared link shows the same results."
**Related:** query string, URL encoding, History API
**Plain:** A tool for the extra settings at the end of a web address, such as the search words or page number.
**Simple:** The list of special wishes written at the end of an order, which you can read or add to line by line.

### Headers, Request and Response objects
**Meaning:** The Fetch API's objects for an HTTP request, its reply and their headers. The same types work in service workers and many server and edge runtimes. A body can be read only once.
**Usage:** "The route handler gets a standard Request and returns a Response, no framework types needed."
**Related:** fetch, service worker, edge runtime, response.ok (fetch status check)
**Plain:** Standard containers for a question sent over the web, the answer that comes back, and the labels attached to both.
**Simple:** An outgoing letter, its reply and the markings on both envelopes. Once you tear a letter open, you can't open it again.

### response.ok (fetch status check)
**Meaning:** A Response property that is true for status codes 200 to 299. fetch only rejects when no usable response arrives, so a 404 or 500 counts as success unless you check it.
**Usage:** "Throw if response.ok is false, right now the 500 page goes straight into the parser."
**Related:** HTTP status codes, Failed to fetch (NetworkError), Unexpected token < in JSON
**Plain:** Getting an answer from a server doesn't mean it worked. The code has to check whether the answer says "done" or "error".
**Simple:** A parcel arriving at your door is not enough, you open it to see it isn't a note saying "out of stock".

### iterator and generator
**Meaning:** An iterator hands out values one at a time through a next method, which is what for...of uses. A generator, written with function*, is an easy way to make one that pauses at each yield.
**Usage:** "Use an async generator to walk the paginated API page by page."
**Related:** for...of loop, async iteration, pagination, lazy evaluation
**Plain:** A way to produce items only when someone asks for the next one, instead of preparing the whole list first.
**Simple:** A ticket dispenser: it gives one number each time you pull, and waits in between.

### Map and Set
**Meaning:** Built-in collections. A Map stores values under keys of any type and keeps insertion order. A Set holds each value only once. Neither turns into JSON directly.
**Usage:** "Keep the selected IDs in a Set, then toggling is just has, add and delete."
**Related:** array methods (map, filter, reduce), WeakMap and WeakRef, JSON.parse and JSON.stringify
**Plain:** One is a lookup table that pairs things with other things, the other is a collection that never contains doubles.
**Simple:** A Map is a coat check pairing each ticket with a coat, a Set is a guest list where nobody is written twice.

### WeakMap and WeakRef
**Meaning:** Ways to point at objects without keeping them in memory. A WeakMap entry vanishes once its key object is no longer used elsewhere. A WeakRef may return nothing after garbage collection.
**Usage:** "Cache the measurements in a WeakMap keyed by element, so removed nodes don't pile up."
**Related:** garbage collection in the browser, memory leak (detached DOM nodes), Map and Set
**Plain:** A note about something that doesn't stop it from being thrown away once nobody else needs it.
**Simple:** A sticky note on a library book disappears with the book and is no reason to keep the book.

### Proxy object
**Meaning:** A JavaScript object that wraps another and intercepts operations such as reading, writing and deleting properties. Reactivity systems such as Vue's use it to notice which data is used and changed.
**Usage:** "That logs as a Proxy because it's reactive state, unwrap it if you need the raw object."
**Related:** reactivity, Vue Composition API (ref, reactive), getter and setter
**Plain:** A stand-in that sits in front of some data and is told every time someone looks at it or changes it.
**Simple:** An assistant who handles every request for the boss's files and notes down who read or changed what.

### regular expression (JavaScript regex)
**Meaning:** A pattern for finding, checking or replacing text, written between slashes or built with RegExp. Web code uses it for input checks and URL matching. Badly written patterns can freeze the page on certain inputs.
**Usage:** "That regex for the slug rejects numbers, add 0-9 to the character class."
**Related:** form validation, catastrophic backtracking, string replace
**Plain:** A compact recipe describing what a piece of text should look like, so code can search or check it.
**Simple:** A stencil you slide along a sentence until the shape fits, for example "three digits, a dash, two digits".

### Date object (Temporal API)
**Meaning:** Date is JavaScript's old type for a moment in time, with zero-based months, mutable values and weak time zone support. Temporal is its modern replacement with separate types for dates, times and time zones.
**Usage:** "The birthday shifts by a day because new Date treats that string as UTC."
**Related:** UTC, time zone, ISO 8601, date-fns and Day.js
**Plain:** The tools a website's code uses for dates and times. The old one is easy to get wrong, the newer one is clearer.
**Simple:** An old clock that shows only your time and UTC, versus a set of clocks and calendars each labeled with its place.

### floating-point rounding (0.1 + 0.2)
**Meaning:** JavaScript numbers are binary floating point, so many decimal fractions are stored only approximately and 0.1 + 0.2 gives 0.30000000000000004. Shops usually calculate money in whole cents or with a decimal library.
**Usage:** "Store prices as integer cents and format them only when you display them."
**Related:** BigInt and MAX_SAFE_INTEGER, minor units, Intl.NumberFormat
**Plain:** Computers store most decimal numbers slightly inexactly, so sums can be off by a tiny amount. That matters for prices.
**Simple:** Like writing one third as 0.333: add it three times and you get 0.999, not 1.

### BigInt and MAX_SAFE_INTEGER
**Meaning:** Number.MAX_SAFE_INTEGER, 9007199254740991, is the largest whole number that normal JavaScript numbers handle reliably. BigInt, written with a trailing n, stores larger integers exactly but can't be mixed with numbers or serialized to JSON directly.
**Usage:** "Send those database IDs as strings, they're past MAX_SAFE_INTEGER and get rounded in the browser."
**Related:** floating-point rounding (0.1 + 0.2), JSON.parse and JSON.stringify, 64-bit integer
**Plain:** Ordinary numbers in web code lose exactness when they get huge. A special number type keeps every digit.
**Simple:** A car odometer with too few wheels can't show the last digits of a huge distance, a longer one can.

### JavaScript engine (V8, SpiderMonkey, JavaScriptCore)
**Meaning:** The part of a browser or server runtime that parses and runs JavaScript. V8 powers Chrome and Node.js, SpiderMonkey powers Firefox, and JavaScriptCore powers Safari. Feature support and speed can differ between them.
**Usage:** "It only breaks in Safari, probably a JavaScriptCore difference in date parsing."
**Related:** browser engine, Node.js, JIT compilation
**Plain:** The program inside a browser that actually carries out a website's code. Different browsers use different ones.
**Simple:** Different car makes use different motors: all drive on the same road, but some features arrive earlier in one.

### memory leak (detached DOM nodes)
**Meaning:** Memory a page no longer needs but can't free because something still refers to it, such as removed elements held in an array, forgotten listeners or running timers. Long-lived single-page apps slow down from it.
**Usage:** "The heap snapshot shows thousands of detached nodes, we never unsubscribe when the view closes."
**Related:** garbage collection in the browser, heap snapshot, cleanup function (effect cleanup)
**Plain:** The web page keeps holding on to things it no longer shows, so the tab uses more and more memory over time.
**Simple:** You take old posters off the wall but keep every one rolled up under the desk until there's no legroom.

### garbage collection in the browser
**Meaning:** The JavaScript engine's automatic freeing of objects that code can no longer reach. You don't release memory by hand, but creating many short-lived objects can cause pauses that show up as stutter.
**Usage:** "The animation hitches every few seconds, we're allocating new objects every frame and triggering garbage collection."
**Related:** memory leak (detached DOM nodes), WeakMap and WeakRef, jank
**Plain:** The browser cleans up data nobody uses anymore. Sometimes the cleanup briefly interrupts the page.
**Simple:** A waiter clearing empty plates: you don't have to, but a big pile means they block your view for a moment.

### debugger statement (breakpoint)
**Meaning:** The keyword debugger pauses execution at that line when developer tools are open, like a breakpoint set in the Sources panel. While paused you can inspect variables and step through the code.
**Usage:** "Drop a debugger in the handler and check what the payload looks like, just don't commit it."
**Related:** browser DevTools, source map, console methods (console.table, console.time), linter
**Plain:** A stop sign placed in the code so a developer can freeze the program and look at the values at that moment.
**Simple:** Pausing a film on one frame to study who is standing where.

### userscript (Tampermonkey)
**Meaning:** A small script of your own that a browser extension such as Tampermonkey runs on chosen websites, to change their look or add features. It can act on your logged-in pages, so only install scripts you trust.
**Usage:** "I wrote a userscript that hides the banner on our staging site."
**Related:** browser extension, bookmarklet, content script
**Plain:** A personal add-on that changes how some websites behave in your own browser only.
**Simple:** Putting your own sticky notes and covers on an appliance at home without changing the one in the shop.

### bookmarklet
**Meaning:** A browser bookmark whose address is JavaScript starting with javascript:, so clicking it runs code on the current page. Some sites' Content Security Policy can block parts of it.
**Usage:** "Make a bookmarklet that fills the test form, it saves a minute on every run."
**Related:** userscript (Tampermonkey), Content Security Policy, browser DevTools
**Plain:** A bookmark that does something to the page you are on instead of opening another page.
**Simple:** A speed dial button that, instead of calling someone, performs one small trick on whatever is in front of you.

### console methods (console.table, console.time)
**Meaning:** Extra functions of the console besides console.log. console.table shows data as a table, console.time and timeEnd measure durations, and console.group, warn, error and trace organize output.
**Usage:** "console.table the users array, it's much easier to spot the missing email."
**Related:** browser DevTools, debugger statement (breakpoint), structured logging
**Plain:** Built-in helpers that let developers print information in tidier ways and time how long something takes.
**Simple:** Besides a notepad, you also get graph paper for tables and a stopwatch.

### union type and type narrowing
**Meaning:** In TypeScript, a union type allows one of several types, such as string or number. Narrowing is when a check such as typeof or a tag field lets the compiler know which one applies in that branch.
**Usage:** "Give the response a status field so TypeScript can narrow the union and know data exists."
**Related:** discriminated union, any and unknown, type guard
**Plain:** A value may be one of a few kinds. After the code checks which kind it is, it can safely treat it that way.
**Simple:** A parcel holds a book or a mug. You shake it, hear it's the mug, and only then handle it with care.

### any and unknown
**Meaning:** Two TypeScript types for values whose type isn't known. any switches type checking off for that value. unknown also accepts anything, but you must check or convert it before using it.
**Usage:** "Type the API result as unknown and validate it, any lets the bad data spread everywhere."
**Related:** union type and type narrowing, type assertion (as, non-null !), Zod (schema validation library)
**Plain:** One says "trust me, don't check this", the other says "nobody knows what this is yet, look before you touch it".
**Simple:** An unlabeled bottle: any means drinking it straight away, unknown means finding out what's inside first.

### interface and type alias
**Meaning:** Two ways to name a shape in TypeScript. An interface describes objects and can be declared again to add fields. A type alias can name any type, including unions, and can't be reopened.
**Usage:** "We use interface for object props and type for unions, pick one and stay consistent."
**Related:** union type and type narrowing, generics (TypeScript generics), structural typing
**Plain:** Both give a name to a description of what some data must contain, so the code can be checked against it.
**Simple:** Two kinds of templates for a form: one you can later add lines to, the other is fixed once printed.

### generics (TypeScript generics)
**Meaning:** Types with placeholders, filled in where they are used, so one function or component works with many types and keeps them linked. A typical case is a fetch helper that returns whatever shape the caller names.
**Usage:** "Make the Table component generic so the column keys are checked against the row type."
**Related:** interface and type alias, type inference, union type and type narrowing
**Plain:** A way to write code once for many kinds of data while still remembering which kind you put in.
**Simple:** A box labeled "box of ___": fill in apples and you know apples will come out.

### TypeScript strict mode
**Meaning:** The strict setting in tsconfig that turns on a group of tighter checks, including that null and undefined must be handled and that values can't silently be typed any.
**Usage:** "Turning on strict surfaced two hundred places where user could be undefined."
**Related:** tsconfig, any and unknown, type checking
**Plain:** A setting that makes the code checker much pickier, so more mistakes are caught before users see them.
**Simple:** A proofreader asked to flag every doubtful sentence, not only the obvious typos.

### type assertion (as, non-null !)
**Meaning:** TypeScript syntax that tells the compiler to treat a value as a given type, or with ! as not null. Nothing is checked at runtime, so a wrong assertion fails later.
**Usage:** "Don't cast it as User, that hides the fact that the field can be missing."
**Related:** union type and type narrowing, any and unknown, type guard
**Plain:** The developer tells the checker "I know what this is". If that is wrong, nothing stops the mistake.
**Simple:** Writing "fragile, glass" on a box without looking inside: everyone believes the label, right or not.

### JSDoc types
**Meaning:** Type information written in special comments in plain JavaScript. Editors use it for hints, and TypeScript can check it without converting the files.
**Usage:** "Add JSDoc types to the config file, then we get autocomplete without renaming it to .ts."
**Related:** TypeScript strict mode, type checking, autocomplete
**Plain:** Notes beside the code saying what kind of values it expects, which the editor can understand and check.
**Simple:** Labels on kitchen drawers: the drawers work the same, but you're warned before putting forks with the spoons.

### currying and partial application
**Meaning:** Currying turns a function with several arguments into a chain of functions taking one each. Partial application fixes some arguments and returns a function for the rest, for example a preconfigured event handler.
**Usage:** "handleChange takes the field name and returns the actual handler, simple partial application."
**Related:** closure, higher-order function, arrow function
**Plain:** You give a function part of what it needs now and get back a smaller function waiting for the rest.
**Simple:** A coffee order preset to "large, oat milk", so later you only say which drink.

### lodash (utility library)
**Meaning:** A JavaScript library of helper functions for arrays, objects and strings, plus timing helpers such as debounce. Importing only the functions you need keeps the bundle small, and many uses now have built-in equivalents.
**Usage:** "Import debounce from lodash-es, not the whole library."
**Related:** tree shaking, debounce, array methods (map, filter, reduce)
**Plain:** A popular box of ready-made little tools that save developers from writing common chores themselves.
**Simple:** A drawer of kitchen gadgets: handy, but you only take out the peeler you need.

### date-fns and Day.js
**Meaning:** Two small JavaScript libraries for parsing, formatting and calculating dates. date-fns offers separate functions that work on native Date objects, while Day.js wraps dates in its own small object with plugins.
**Usage:** "Use date-fns for the 'three days ago' label instead of doing the math yourself."
**Related:** Date object (Temporal API), Intl.DateTimeFormat, tree shaking
**Plain:** Add-ons that make working with dates easier, such as showing them nicely or counting days between them.
**Simple:** A desk calendar with tools that tell you right away what date is ten working days from today.

### RxJS (observable)
**Meaning:** A library for handling values that arrive over time as observables, with operators to filter, combine, delay and cancel them. It is common in Angular apps.
**Usage:** "Pipe the search input through debounceTime and switchMap so old requests are dropped."
**Related:** observable, Angular signals, debounce, subscription
**Plain:** A toolkit for dealing with a flow of events, such as typing or live data, as one stream you can shape.
**Simple:** A system of pipes with filters and valves: drops flow in as they happen and only the ones you want come out.

### JavaScript CDN (jsDelivr, unpkg, cdnjs)
**Meaning:** Public servers that deliver open source JavaScript and CSS files by URL. They are quick for prototypes, but your page then depends on a third party. Pin an exact version and use Subresource Integrity.
**Usage:** "Pin the version in that jsDelivr link and add an integrity hash, or self-host it."
**Related:** CDN, Subresource Integrity, supply chain attack
**Plain:** Your website borrows code straight from a shared server on the internet. That is handy, but you rely on that server staying honest and online.
**Simple:** Using the neighbor's ladder every time: convenient until it is gone or someone swaps it for a damaged one.
