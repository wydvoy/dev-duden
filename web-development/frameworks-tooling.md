# Frameworks and Tooling

Rendering strategies, hydration, bundlers, module systems, and package management.

### SPA (Single-Page Application)
**Meaning:** An application that loads one HTML document and swaps views in JavaScript, so navigation never reloads the page. The server still needs a fallback route that serves the shell for every path.
**Usage:** "The dashboard is an SPA, so analytics misses transitions unless we push virtual page views."
**Related:** client-side routing, SSR, hash routing
**Plain:** A website that loads one page once, then swaps what you see using scripts, so moving between sections never reloads the page. The server must still return that one page for every address.
**Simple:** In a music app, you tap from albums to playlists and the screen changes smoothly, never going blank to reload.

### MPA (Multi-Page Application)
**Meaning:** A traditional site where each navigation requests a new server-rendered document. Every route is a full document load, with the browser's own history and caching.
**Usage:** "For the docs site an MPA is fine, every page is a fresh request."
**Related:** SSR, SPA, full page load
**Plain:** A traditional website where every click asks the server for a whole new page, built by the server. The browser's own Back button and storage work normally.
**Simple:** Each tap on a news site loads a whole new article page, with a brief blank flash.

### SSR (Server-Side Rendering)
**Meaning:** Rendering HTML on the server per request, then shipping it so the first paint does not wait for JavaScript. The page is still hydrated on the client for interactivity.
**Usage:** "SSR gives us indexable HTML and a fast first contentful paint."
**Related:** hydration, streaming SSR, SSG, TTFB
**Plain:** The server builds the finished page for each visit and sends it, so content shows before the browser's scripts run. The scripts then attach afterwards to make buttons work.
**Simple:** A restaurant brings your plate fully cooked; a waiter then arrives to add the sauce you can pour.

### SSG (Static Site Generation)
**Meaning:** Pre-rendering pages to static HTML files at build time and serving them from a CDN. Data is as fresh as the last build.
**Usage:** "The blog is an SSG, content only changes when the build runs."
**Related:** ISR, SSR, CDN
**Plain:** Building every page into ready-made files once, when the site is built, then serving those files. Content only changes when the site is built again.
**Simple:** A printed brochure shows the same thing until the company prints a new batch.

### ISR (Incremental Static Regeneration)
**Meaning:** Serving a statically generated page while regenerating it in the background after a set interval or on demand. It keeps most of SSG's speed with per-page freshness.
**Usage:** "Set the product page to ISR with a 60-second window so prices catch up."
**Related:** SSG, on-demand revalidation, stale-while-revalidate
**Plain:** Serving a ready-made page while quietly rebuilding it in the background after a set time or on request, so each page can stay fairly current without rebuilding the whole site.
**Simple:** The shop window shows yesterday's display while staff swap in today's items behind it, one shelf at a time.

### On-demand revalidation
**Meaning:** Triggering regeneration of a static or cached page immediately after a content change, usually through a webhook endpoint. It removes the wait for the next timed window.
**Usage:** "The CMS calls the revalidate endpoint after publish."
**Related:** ISR, webhook, cache invalidation
**Plain:** Telling a site to rebuild a stored page right after the content changes, usually through a special link that another service calls, instead of waiting for the next scheduled refresh.
**Simple:** As soon as the chef changes the menu, she rings a bell and the waiters reprint the menus.

### Prerendering
**Meaning:** Generating the HTML of a route ahead of the first request, either at build time or by a crawler-like service. Unlike SSR it never runs per request.
**Usage:** "Prerender the marketing routes and keep the app shell dynamic."
**Related:** SSG, SSR, static HTML
**Plain:** Making a page's finished content before anyone asks for it, either when the site is built or by a separate service. Unlike building on each visit, it never runs per request.
**Simple:** You make sandwiches the night before the picnic, instead of making each one when someone gets hungry.

### Streaming SSR
**Meaning:** Sending the HTML response in pieces so the shell paints while slower parts are still resolving on the server. Awaiting placeholders get replaced by the rest of the markup as it arrives.
**Usage:** "Streaming SSR lets the header paint before the recommendation query returns."
**Related:** SSR, Suspense, TTFB
**Plain:** The server sends a page in pieces, so the outline appears while slower parts are still being prepared. Placeholders get filled in as the remaining pieces arrive.
**Simple:** A dinner where the bread arrives first and the main course follows when it is ready, instead of waiting for everything.

### Hydration
**Meaning:** Attaching client-side JavaScript and event handlers to server-rendered HTML, so static markup becomes interactive. The client must produce the same tree the server did.
**Usage:** "Hydration blocks the main thread for 200 ms on the product page."
**Related:** SSR, hydration mismatch, selective hydration
**Plain:** Connecting the browser's scripts to a page the server already built, so its buttons and forms start working. The browser must produce exactly the same page the server did.
**Simple:** A photo of a remote has dead buttons. Someone fits real buttons behind each printed one, so pressing finally works.

### Hydration mismatch
**Meaning:** A difference between the server-rendered markup and what the client would render, which frameworks resolve by discarding and re-rendering the subtree. Using the current time, locale, or storage during render causes it.
**Usage:** "We get a hydration mismatch when the timestamp renders in the server's timezone."
**Related:** hydration, SSR, suppressHydrationWarning
**Plain:** The page the server sent differs from what the browser would build, so the framework throws that part away and rebuilds it. Using the current time or local settings while building causes this.
**Simple:** The server writes "3 pm" on a card, the visitor's phone says "9 pm", and the card gets torn up and rewritten.

### Selective hydration
**Meaning:** Hydrating parts of the page as they become relevant, rather than the whole tree at once, often triggered by click or viewport. It keeps interaction responsive while other parts remain static.
**Usage:** "Selective hydration means a click on the filter hydrates just that section."
**Related:** hydration, partial hydration, islands architecture
**Plain:** Making parts of a server-built page interactive one at a time as they become needed, often when clicked or scrolled into view, rather than all at once.
**Simple:** In a big house, lights switch on only in the rooms you walk into, not the whole building at once.

### Partial hydration
**Meaning:** Shipping interaction only to the components that need it, leaving the rest of the server-rendered markup as plain HTML. It cuts the JavaScript payload of content-heavy pages.
**Usage:** "Partial hydration took the bundle from 400 KB to 60 KB."
**Related:** islands architecture, hydration, code splitting
**Plain:** Sending interactive code only for the parts of a page that need it, leaving the rest as plain, unchanging content. Pages with lots of text download much less code.
**Simple:** A magazine has one fold-out puzzle you can play; every other page is just printed text.

### Islands architecture
**Meaning:** A page of static HTML with isolated interactive islands hydrated independently, and no shared runtime for the rest. Astro and similar frameworks popularised the term.
**Usage:** "Each carousel is its own island, the article body ships zero JS."
**Related:** partial hydration, MPA, SSR
**Plain:** A page that is mostly plain content with small separate interactive pieces, each switched on on its own, with no shared code running for the rest.
**Simple:** A printed map with a few spinning wheels glued on. Each wheel turns on its own; the paper stays flat.

### Progressive enhancement
**Meaning:** Building a working baseline in HTML and adding behaviour on top when the browser supports it. The page still functions if scripts fail to load.
**Usage:** "The form posts normally, then the script upgrades it to fetch."
**Related:** SSR, hydration, no-JS baseline
**Plain:** Building a page that works with basic features first, then adding extra behaviour when the browser supports it. If the scripts fail to load, the page still works.
**Simple:** A door has a normal handle. An automatic opener was added, but if it breaks you just pull the handle.

### RSC (React Server Components)
**Meaning:** Components rendered only on the server whose output streams into the client tree without shipping their code. They can read data directly but use no state or browser APIs.
**Usage:** "Move the markdown renderer into a server component so it stays out of the bundle."
**Related:** SSR, client component, streaming SSR
**Plain:** Pieces of a page that run only on the server and send their result to the browser without sending their code. They can read data directly but cannot react to clicks.
**Simple:** The kitchen sends out a finished salad; the recipe and knives stay in the kitchen.

### Client component
**Meaning:** A component that ships to the browser and can hold state or attach handlers. In the React model it is marked explicitly, because everything else is server-only.
**Usage:** "The counter needs a client component boundary, the rest stays on the server."
**Related:** RSC, hydration, bundle size
**Plain:** A piece of a page whose code is sent to the browser, so it can remember things and react to clicks. In React it is marked on purpose, since everything else stays on the server.
**Simple:** Most of a museum sign is printed, but one button on it lights up when you press it.

### Virtual DOM
**Meaning:** An in-memory representation of the UI that a framework diffs against the previous one to compute minimal DOM updates. It trades a little runtime cost for declarative rendering.
**Usage:** "You cannot read a virtual DOM node's size, you have to wait for the commit."
**Related:** reconciliation, key prop, render
**Plain:** A copy of the page's layout kept in memory. The framework compares the new copy with the old one and changes only what differs on the real page.
**Simple:** Before rearranging furniture, you sketch both layouts, compare them, and only move the chairs that changed.

### Reconciliation
**Meaning:** The diffing step that matches the new tree against the previous one to decide which DOM nodes to reuse, move, or replace. Keys guide matching across list items.
**Usage:** "Reconciliation reuses the input because you kept the same key, so the cursor stays."
**Related:** virtual DOM, key prop, render
**Plain:** The step where a framework compares the new page layout with the previous one to decide which pieces to keep, move or replace. Identifying labels help it match items in lists.
**Simple:** Re-sorting a class photo, the teacher checks name tags to move each student rather than replacing everyone.

### Key prop
**Meaning:** The stable identity a framework uses to match a rendered item between renders. Index keys break reordering and stateful inputs.
**Usage:** "Using the array index as a key resets the input value on every delete."
**Related:** reconciliation, list rendering, state
**Plain:** A steady identifying label given to each item in a list, so the framework can tell which item is which between updates. Using list position instead breaks when items move.
**Simple:** Students line up with name tags. When two swap places, the teacher follows the tags; going by position would hand each their neighbour's bag.

### Rendering (render)
**Meaning:** The framework phase that produces the description of the UI from state and props, before any DOM change happens. It must be pure, without side effects or mutations.
**Usage:** "Do not fire the request inside render, you get one per state update."
**Related:** side effect, hydration, virtual DOM
**Plain:** The step where a framework works out what the screen should look like from the current data, before changing anything on the page. It must only calculate, never change anything else.
**Simple:** Drawing a plan of a room before moving furniture; making the plan does not move a single chair.

### Side effect (effect hook)
**Meaning:** Work that runs after a render commits: data fetching, subscriptions, timers, DOM measurement. Dependencies decide when the effect re-runs.
**Usage:** "Put the interval in an effect and clear it in the returned cleanup."
**Related:** render, dependency array, subscription
**Plain:** Work that runs after the page has been updated, such as fetching data, starting timers or listening for events. A list of watched values decides when it runs again.
**Simple:** After you hang a new picture, you set a reminder to dust it. If the picture changes, you reset the reminder.

### SFC (Single-File Component)
**Meaning:** A file that groups a component's template, script, and scoped styles in one place, as in Vue or Svelte components. It is compiled by the bundler into a module.
**Usage:** "Keep the styles in the SFC's scoped block so they cannot leak."
**Related:** component, bundler, scoped CSS
**Plain:** One file that holds a page piece's layout, code and styling together, as in Vue or Svelte. A build tool turns it into code the browser can run.
**Simple:** A recipe card holds the ingredients, the steps and the plating photo all on one card.

### JSX
**Meaning:** The HTML-like syntax that compiles to create-element calls inside JavaScript, and the file extension `.jsx`/`.tsx`. It is not a template language or a string.
**Usage:** "JSX expressions are JavaScript, so a ternary replaces most conditionals."
**Related:** rendering, transpiler, component
**Plain:** A way of writing HTML-like tags directly inside JavaScript code, which gets turned into ordinary function calls. It is code, not text or a fill-in template.
**Simple:** You write "<Button>" in your code like a sticker, and it becomes a real instruction to draw a button.

### Client-side routing
**Meaning:** Managing view changes in the browser with the History API or hash, without a document request. The server must return the app shell for those paths.
**Usage:** "Client-side routing is why the rewrite rule returns `index.html` for every path."
**Related:** SPA, History API, deep link
**Plain:** Changing what the page shows by updating the address in the browser, without asking the server for a new page. The server must still return the app for those addresses.
**Simple:** In a web app you tap Settings; the screen swaps and the address changes, but no new page is fetched from the server.

### Hash routing
**Meaning:** Routing that stores the path in the URL fragment, so the browser never sends it to the server and no rewrite rule is needed. It is a fallback when server rewrites are impossible.
**Usage:** "The old admin panel still uses hash routing, `/admin#/users`."
**Related:** client-side routing, SPA, deep link
**Plain:** Keeping the page location after a # sign in the address, a part the browser never sends to the server, so no server settings are needed. It is a backup when those settings are impossible.
**Simple:** A sticky tab inside a book marks your chapter; the library never sees it, but you flip straight there.

### Metaframework
**Meaning:** A framework built on top of a UI library that adds routing, data loading, rendering strategies, and build output. Next, Nuxt, Remix, SvelteKit, and Astro are examples.
**Usage:** "We picked the metaframework mostly for its routing and image pipeline."
**Related:** SSR, hydration, bundler
**Plain:** A framework built on top of a screen-building library that adds page addresses, data loading, ways to build pages, and the finished files. Next, Nuxt and SvelteKit are examples.
**Simple:** Instead of buying wood and nails separately, you buy a kit house with rooms, doors and plumbing already planned.

### Bundler
**Meaning:** The build tool that walks the module graph from entry points, transforms each module, and emits chunk files plus an HTML shell. It also handles assets and CSS.
**Usage:** "The bundler emits a hashed name per chunk so the CDN can cache forever."
**Related:** module graph, code splitting, content hash
**Plain:** A build tool that starts from the main files, follows every file they use, transforms each one, and combines them into a few output files plus a starting page. It also handles images and styles.
**Simple:** Packing for a trip, you follow your checklist, gather everything each item needs, and pack it all into a few bags.

### Module graph
**Meaning:** The dependency relationships the bundler derives from every import statement, starting at the entry. It decides what lands in which chunk.
**Usage:** "The module graph includes the whole icon library because one index re-exports it."
**Related:** bundler, tree shaking, entry point
**Plain:** The map of which files use which other files, worked out from every import line, starting at the main file. It decides which output file each piece ends up in.
**Simple:** A family tree drawn from one grandparent, showing every child and grandchild connected below.

### Entry point
**Meaning:** The file or files a bundler starts from, listed in its config or the HTML script tag. Everything reachable from the entries is included in the output.
**Usage:** "There are two entry points now, the app and the worker."
**Related:** module graph, bundler, code splitting
**Plain:** The file or files a build tool starts reading from. Everything those files use, directly or indirectly, ends up in the finished output.
**Simple:** Starting a treasure hunt from the first clue; every clue you can reach from there is part of the game.

### Dev server
**Meaning:** The local server a build tool runs during development: it serves modules on demand, watches files, and pushes updates to the browser. Its output is not the production build.
**Usage:** "The dev server compiles on request, so the first load is much slower than production."
**Related:** bundler, HMR, source map
**Plain:** A local server a build tool runs while you develop. It prepares files when asked, watches for edits and updates the browser, but what it serves differs from the final release.
**Simple:** While practising a song, you hear each change instantly as you play. The final recording is made a different way later.

### HMR (Hot Module Replacement)
**Meaning:** Replacing a changed module in the running app and re-executing its boundary, without a full reload. Framework state survives when a boundary accepts the update.
**Usage:** "HMR keeps the form's input while you edit the stylesheet."
**Related:** dev server, full reload, module boundary
**Plain:** Swapping in a changed piece of code inside the running app without reloading the whole page. If that piece allows it, what you typed or opened stays put.
**Simple:** You change a car's tyre while it is still idling, and the radio keeps playing your song.

### Tree shaking
**Meaning:** Removing module exports no reachable code imports, based on static analysis of ES modules. It fails when a library has side effects or is consumed through CommonJS.
**Usage:** "Import the function from its path, importing from the index defeats tree shaking."
**Related:** dead code elimination, sideEffects, ES modules
**Plain:** Removing code that nothing actually uses, found by reading which pieces are imported. It fails when a library does extra work on loading or uses the older module format.
**Simple:** Shaking a tree so dead leaves drop off, keeping only the leaves still attached to branches.

### sideEffects flag
**Meaning:** The `sideEffects` field in package.json that tells bundlers which files are safe to drop when unused. `false` marks the whole package as pure.
**Usage:** "The package declared `sideEffects: false` but its polyfill import got dropped."
**Related:** tree shaking, package.json, bundler
**Plain:** A setting in a package's description file that tells build tools which files can be safely dropped if unused. Setting it to false says no file does extra work when loaded.
**Simple:** A note on a toolbox says unused tools can stay home. One quiet tool was secretly needed, so the repair job fails.

### Code splitting
**Meaning:** Dividing the output into multiple chunks that load on demand or by route instead of one large bundle. The first chunk only carries what the first screen needs.
**Usage:** "Code splitting the editor kept 300 KB off the initial load."
**Related:** dynamic import, chunk, lazy route
**Plain:** Splitting the finished code into several smaller files that load only when needed, such as per page, instead of one big file. The first file holds only what the first screen needs.
**Simple:** A long book sold as separate volumes; you only carry the first volume until you need the next.

### Dynamic import
**Meaning:** The `import()` expression that loads a module on demand and returns a promise, creating a split point. Bundlers turn it into a separate chunk.
**Usage:** "`import('./chart')` only runs when the tab is opened."
**Related:** code splitting, lazy loading, chunk
**Plain:** A way to load a piece of code only when it is needed, which hands the code back once it arrives. Build tools turn each one into a separate file.
**Simple:** The charts in a game only load when you tap the Stats tab.

### Chunk
**Meaning:** One output file of a bundle, named either by content hash or vendor grouping. Chunks can be shared across entries and are requested on demand.
**Usage:** "The vendor chunk has not changed, so it stays cached across deploys."
**Related:** code splitting, content hash, manifest
**Plain:** One output file from a build, named from its contents or from a group of outside libraries. Chunks can be shared and are loaded when needed.
**Simple:** A jigsaw puzzle shipped in several bags; you open each bag only when you reach that section.

### Vendor chunk
**Meaning:** A chunk grouping third-party dependencies so app edits do not invalidate the dependency cache. It is a caching trade-off, not a rule.
**Usage:** "Split the vendor chunk so a copy tweak does not re-download React."
**Related:** chunk, content hash, cache busting
**Plain:** A separate output file holding outside libraries, so changes to your own code do not force visitors to download those libraries again. It is a trade-off, not a rule.
**Simple:** You keep pantry staples on a separate shelf, so restocking fresh vegetables does not mean rebuying the flour.

### Magic comment
**Meaning:** The comment inside a dynamic import that names the chunk or its loading mode, for example `webpackChunkName` or `webpackPrefetch`. Bundlers read it at build time.
**Usage:** "Add the `webpackChunkName` magic comment so the bundle name is readable."
**Related:** dynamic import, chunk, bundler
**Plain:** A special note inside a load-on-demand line that tells the build tool what to name that output file or how to load it. The tool reads it while building.
**Simple:** A sticky note on a moving box saying "kitchen, open first" that the movers read while packing.

### Content hash
**Meaning:** The fingerprint in an output filename derived from the file's content, which makes immutable caching safe. Changing the file changes the name.
**Usage:** "The CSS filename carries a content hash, so run `Cache-Control: immutable`."
**Related:** cache busting, chunk, ETag
**Plain:** A fingerprint of a file's content added to its file name, so changing the file changes its name. That makes it safe to keep old copies stored indefinitely.
**Simple:** A photo named after its exact pixels; edit one pixel and it gets a new name.

### Transpilation
**Meaning:** Rewriting modern syntax and non-standard extensions into code the target browsers can run, via a compiler such as Babel or TypeScript. It runs per file inside the bundler.
**Usage:** "The framework's JSX is transpiled before the module graph is resolved."
**Related:** polyfill, browserslist, bundler
**Plain:** Rewriting newer or non-standard code into a form the target browsers can run, using a tool such as Babel or TypeScript. It happens file by file during the build.
**Simple:** Translating a letter written in slang into plain English so your grandparents can read it.

### Polyfill
**Meaning:** A script or bundled module implementing a missing platform API for older browsers. It costs bytes, so modern-browser builds often omit it.
**Usage:** "That API needs a polyfill in the legacy bundle only."
**Related:** transpilation, browserslist, feature detection
**Plain:** Extra code that adds a missing browser feature for older browsers. It makes downloads bigger, so builds for modern browsers often leave it out.
**Simple:** A clip-on adapter lets an old plug fit a new socket; new plugs do not need it.

### browserslist
**Meaning:** The config that declares which browsers you support, driving Babel, autoprefixer, and browserslist-aware tools. It is the single source of truth for the target matrix.
**Usage:** "Add Safari 15 to the browserslist and the build starts prefixing again."
**Related:** transpilation, polyfill, caniuse
**Plain:** A settings list that declares which browsers your project supports. Many build tools read it to decide how much to rewrite or add, so it is the one place to set this.
**Simple:** A party invite listing which ages are welcome, so the caterer knows to bring both kids' and adults' food.

### Source map
**Meaning:** A generated file, or an inline comment, that maps built code positions back to the original sources. It makes debugging production possible and is often uploaded privately instead of shipped.
**Usage:** "We upload source maps to the error tracker and keep them off the public bundle."
**Related:** transpilation, minification, stack trace
**Plain:** A file, or a note in the code, that links positions in the finished code back to the original source files. It makes errors traceable and is often kept private.
**Simple:** A translated book with page numbers pointing to the original pages, so you can check what the author really wrote.

### Plugin
**Meaning:** A bundler extension that hooks into the build lifecycle to transform, resolve, or emit things. Vite and Rollup use the plugin model; webpack also has loaders.
**Usage:** "A plugin compresses the images and the build gets 30 seconds slower."
**Related:** loader, bundler, dev server
**Plain:** An add-on that hooks into the steps of a build to change, find or produce files. Vite and Rollup use plugins; webpack also has per-file transformers called loaders.
**Simple:** An extra attachment on a kitchen mixer that also grates cheese during the same prep.

### Loader (webpack)
**Meaning:** The per-file transformer in webpack: it takes one module's source and returns the transformed output. Plugins hook the build, loaders touch individual files.
**Usage:** "Add the style loader so CSS imports resolve to style injection."
**Related:** plugin, bundler, transpilation
**Plain:** In webpack, a transformer that takes one file's content and returns a changed version. Plugins hook into the whole build, while loaders work on individual files.
**Simple:** A worker on a conveyor belt who paints each toy that passes, one at a time.

### Module federation
**Meaning:** A runtime module-sharing model where separately built apps expose and consume modules from one another. It lets a shell compose remote app chunks at runtime.
**Usage:** "The admin shell loads the billing app through module federation."
**Related:** micro-frontend, bundler, remote entry
**Plain:** A way for separately built apps to share code with each other while running, so one main app can load pieces from other apps on the fly.
**Simple:** A music app plays songs stored by other services, pulling each track in when you press play.

### Micro-frontend
**Meaning:** Splitting a frontend into independently deployed pieces composed in a shell, by route, iframe, or module federation. The cost is duplicated dependencies and coordination.
**Usage:** "Two teams ship separate micro-frontends behind one navigation."
**Related:** module federation, SPA, iframe
**Plain:** Splitting a website's front end into pieces that different teams build and release separately, joined together in one outer frame. The cost is repeated code and extra coordination.
**Simple:** A food hall where each stall runs its own kitchen, but all share one entrance and set of signs.

### ES modules (ESM)
**Meaning:** The standard `import`/`export` module format, statically analysable and shared by browsers and Node. It is the input format bundlers tree-shake.
**Usage:** "The package ships ESM only, so consumers must support that."
**Related:** CommonJS, tree shaking, module resolution
**Plain:** The standard way JavaScript files share code with import and export lines, readable without running the code. Browsers and Node both use it, and build tools trim unused code from it.
**Simple:** Each recipe card lists exactly which ingredients it borrows from other cards, so you can see it at a glance.

### CommonJS (CJS)
**Meaning:** The `require`/`module.exports` format Node used before ESM. It is dynamic and synchronous, so tree shaking and top-level await do not work on it.
**Usage:** "The library is CJS, so the ESM wrapper imports the default export."
**Related:** ES modules, dual package, require
**Plain:** The older format Node used for sharing code, with require and module.exports. It is decided while running, so build tools cannot trim unused code from it.
**Simple:** A cook who shouts for ingredients mid-cooking, so nobody knows the full shopping list in advance.

### Dual package
**Meaning:** Shipping both ESM and CJS builds in one package, exposed through conditional `exports`. The risk is the dual-package hazard when both copies get loaded.
**Usage:** "The `exports` map serves CJS to require and ESM to import."
**Related:** ES modules, CommonJS, exports map
**Plain:** One package that contains both the newer and older module formats and picks one depending on how it is loaded. Loading both copies at once can cause problems.
**Simple:** A manual printed in two languages; trouble starts if two people follow different versions at once.

### Import map
**Meaning:** A JSON map in the HTML that resolves bare specifiers to URLs, letting browsers use bare imports without a bundler. It is a small no-build alternative to package resolution.
**Usage:** "The import map aliases `@app/` to the source folder in dev."
**Related:** ES modules, bundler, specifier
**Plain:** A small list in a web page that tells the browser which web address to use for each short package name, so imports work without a build tool.
**Simple:** A phone's contact list: you tap "Mum" and it knows which number to call.

### Package manager
**Meaning:** The tool that installs dependencies from a registry and records the resolution: npm, yarn, pnpm, bun. Each has its own lockfile format and resolution strategy.
**Usage:** "Switch to the repo's package manager, the two lockfile formats disagree."
**Related:** lockfile, semver, registry
**Plain:** A tool that downloads the outside code your project needs from an online store and records exactly which versions it chose. Examples include npm, yarn, pnpm and bun.
**Simple:** A shopping app that orders every ingredient on your recipe list and saves the receipt with exact brands.

### Lockfile
**Meaning:** The resolved dependency tree with exact versions, integrity hashes and sources, committed to the repo. A build must fail rather than silently re-resolve when it is absent in CI.
**Usage:** "CI installs from the lockfile and fails on a mismatch."
**Related:** package manager, integrity hash, reproducible build
**Plain:** A saved file listing the exact versions, fingerprints and sources of every dependency, kept with the project. Builds use it so everyone gets the same versions.
**Simple:** A recipe that names the exact brand and batch of every ingredient, so every cook makes the same cake.

### Semver (Semantic Versioning)
**Meaning:** The `major.minor.patch` version contract, where a major bump allows breaking changes. `^1.2.3` accepts minor updates, `~1.2.3` only patches.
**Usage:** "The caret still allows a minor release, and that is where the regression came from."
**Related:** lockfile, dependency range, breaking change
**Plain:** A version-number scheme of major.minor.patch, where raising the first number may break things. Version ranges like ^1.2.3 allow newer minor versions, while ~1.2.3 allows only small fixes.
**Simple:** An app goes from 2.4 to 2.5 with new features; at 3.0, your old saved files might not open.

### Peer dependency
**Meaning:** A dependency the package expects its consumer to provide, typically a framework, to avoid duplicate copies. Package managers warn or auto-install when it is missing or mismatched.
**Usage:** "The plugin declares React as a peer dependency so the hooks come from one copy."
**Related:** package manager, dedupe, version conflict
**Plain:** A package that expects your project to supply something it relies on, usually a framework, so only one copy exists. Package tools warn or install it when missing or mismatched.
**Simple:** A games controller that works with your console but does not come with one; you bring your own.

### Dependency resolution
**Meaning:** The step that picks one version per package and decides where it sits in the install tree. Conflicts nest a second copy rather than failing.
**Usage:** "Resolution gave us two copies of the utility library."
**Related:** dedupe, peer dependency, lockfile
**Plain:** When you install packages, the package manager picks one version of each and decides where it goes. If two parts need different versions, it keeps a second copy instead of stopping with an error.
**Simple:** Two games need different editions of the same rulebook, so the shelf ends up holding both copies side by side.

### Hoisting (node_modules)
**Meaning:** Flattening dependencies into the top-level `node_modules` so shared packages are found once, as npm and yarn's classic layout do. pnpm uses a content-addressed store with links instead.
**Usage:** "With hoisting the app can import a package it never declared."
**Related:** phantom dependency, pnpm, module resolution
**Plain:** Some package managers move shared add-on code into one top-level folder so each piece is stored and found once. Other tools instead keep one central store and point to it with links.
**Simple:** Instead of each classroom keeping its own dictionary, the school puts one on the hallway shelf that every class grabs.

### Phantom dependency
**Meaning:** An import that works only because hoisting put an undeclared package at the top level. It breaks the moment the tree changes.
**Usage:** "That import is a phantom dependency, declare it or remove it."
**Related:** hoisting, module resolution, strict mode
**Plain:** Your code uses an add-on it never listed, and it only works because another add-on happened to bring it along. When the installed set changes, that code suddenly breaks.
**Simple:** You borrow your roommate's blender every morning. They move out, take it along, and your smoothie routine stops.

### Registry
**Meaning:** The package index the manager downloads from, public or private (scoped packages often come from a private registry). `.npmrc` decides which registry a scope uses.
**Usage:** "The `@corp` scope points at the private registry."
**Related:** package manager, scoped package, `.npmrc`
**Plain:** A registry is the online catalog a package manager downloads add-on code from. It can be public or private, and a settings file decides which catalog each group of packages comes from.
**Simple:** Your phone gets most apps from the public store, but your company's own apps come from a separate private store.

### Integrity hash
**Meaning:** The checksum in the lockfile that verifies the downloaded tarball matches what was resolved. It is the supply-chain guard against a swapped package.
**Usage:** "The integrity hash mismatch killed the install before anything executed."
**Related:** lockfile, supply chain, subresource integrity
**Plain:** The lock file stores a fingerprint (a short code computed from the file's contents) for each downloaded package. If the download doesn't match it, the install stops, which guards against a swapped package.
**Simple:** A parcel arrives with a seal number that doesn't match the receipt, so you refuse it before opening the box.

### Postinstall script
**Meaning:** A lifecycle hook a package runs during install, a common supply-chain and build-reproducibility footgun. Many teams disable or allowlist it.
**Usage:** "The postinstall script needs the native toolchain and breaks the container build."
**Related:** package manager, supply chain, install lifecycle
**Plain:** A package can run its own commands automatically while it is being installed. This can surprise you, break builds on other machines, or run unwanted code, so many teams turn it off or only allow approved ones.
**Simple:** You buy a lamp, and plugging it in also makes it start rearranging your furniture without asking.

### Build cache
**Meaning:** Stored outputs keyed by inputs so an unchanged build step is skipped, as in monorepo task runners. It also hashes environment variables and dependency outputs.
**Usage:** "The build cache hit turned a four-minute pipeline into 20 seconds."
**Related:** monorepo, CI, incremental build
**Plain:** A build tool saves the results of each step, labeled by exactly what went in. If the inputs, settings and other ingredients haven't changed, it reuses the saved result instead of redoing the step.
**Simple:** You baked yesterday's cookies with the same recipe and ingredients, so you just take them from the freezer instead.

### Monorepo
**Meaning:** Several packages or apps kept in one repository with shared tooling and a task runner for dependency-aware builds. It makes cross-package refactors atomic.
**Usage:** "The monorepo builds only the packages affected by the change."
**Related:** workspaces, build cache, workspace protocol
**Plain:** Several apps or packages live together in one code repository, sharing the same tools. A change that touches many of them can land all at once, and a task runner rebuilds only what depends on it.
**Simple:** A family keeps everyone's recipes in one binder, so fixing a shared sauce updates every dish that uses it.

### Workspaces
**Meaning:** The package-manager feature that links local packages into one install, so cross-package imports resolve to the source tree and a shared lockfile is used.
**Usage:** "The shared UI kit is a workspace package, imported by path."
**Related:** monorepo, lockfile, dependency resolution
**Plain:** A package manager feature that connects several local packages into one install. When one package uses another, it reads the local source files directly, and they all share one lock file.
**Simple:** Roommates share one fridge and one shopping list, and each grabs the others' leftovers straight from the shelf.

### Linter
**Meaning:** A static analysis tool that flags suspicious code and enforces rules from a config, with autofix for many findings. ESLint and Biome are common in this ecosystem.
**Usage:** "The lint rule catches the missing dependency in the effect array."
**Related:** formatter, static analysis, CI
**Plain:** A tool that reads your code without running it, flags suspicious patterns, and enforces rules you set in a settings file. It can automatically fix many of the problems it finds.
**Simple:** A spell checker underlines a sentence where you wrote "their" instead of "there" and offers a one-click fix.

### Formatter
**Meaning:** The tool that rewrites files to a fixed style so style is never debated. It is run automatically, on save or in pre-commit hooks.
**Usage:** "Never hand-format, the formatter overwrites the whole file."
**Related:** linter, pre-commit hook, code style
**Plain:** A tool that rewrites your code files into one fixed style, such as spacing and line breaks. It runs automatically, for example when you save, so nobody argues about style.
**Simple:** Whatever messy way you type a recipe, the app instantly lines up every step neatly when you hit save.

### Type checker
**Meaning:** The tool that verifies types across the program, catching mismatched props, nullability, and missing fields. It runs separately from the bundler and typically does not emit.
**Usage:** "Run the type checker in CI, the build tool alone strips types without checking them."
**Related:** TypeScript, transpilation, CI
**Plain:** A tool that checks the whole program to make sure each value is the expected kind, catching missing fields or empty values. It runs apart from the build step and usually produces no output files.
**Simple:** Before a party, someone checks every seat card matches a real guest, so nobody is seated at a chair labeled "blank".

### Build output
**Meaning:** The directory of emitted static files the bundler produces: HTML, chunked JavaScript, CSS, and copied assets. It is what gets deployed to a static host or server.
**Usage:** "Deploy only the build output directory, never the source tree."
**Related:** bundler, CDN, deployment
**Plain:** When you build a website, a tool prepares a folder of files ready to publish. It can include pages, scripts, styles and images.
**Simple:** You upload the finished folder to a web server. Visitors can now open the page, see its pictures and use its buttons.

### Asset manifest
**Meaning:** The JSON map from logical asset paths to hashed output names, read by a server to emit correct script and link tags. It is how hashed assets stay referenced.
**Usage:** "The server reads the manifest to pick the right chunk for the route."
**Related:** content hash, chunk, build output
**Plain:** A build produces files with scrambled names that change with each version. The manifest is a lookup list from each file's normal name to its current scrambled name, so the server links the right file.
**Simple:** A coat check hands you ticket 47 for your blue jacket, and staff look up the ticket to find it.

### Angular
**Meaning:** An open-source TypeScript framework from Google for building web applications, with components, dependency injection, a router, forms and an official CLI included. Recent versions add standalone components and signals for reactivity.
**Usage:** "The admin portal is Angular; the public site is a different stack."
**Related:** React, Vue (Vue.js), TypeScript, dependency injection
**Plain:** A complete toolkit for building interactive websites, made by Google, that includes most of the pieces a team needs out of the box.
**Simple:** Like buying a fully equipped kitchen rather than picking each appliance separately.

### CMS (content management system)
**Meaning:** Software that lets non-developers create, edit and publish website content through an admin interface, storing it separately from presentation. Traditional examples are WordPress and Drupal; headless CMSs deliver content via an API.
**Usage:** "Marketing edits the landing pages in the CMS, no deploy needed."
**Related:** headless CMS, static site generator, template engine (server-side templating)
**Plain:** A tool that lets people write and update website pages through an easy editor, without needing to code. CMS stands for content management system.
**Simple:** Like a word processor for your website: type, click publish, and the page is live.

### CSS preprocessor (Sass, SCSS, Less)
**Meaning:** A language that compiles to plain CSS and adds features such as variables, nesting, mixins, functions and partials. Sass (with SCSS syntax) and Less are the common ones; native CSS now covers some of these features.
**Usage:** "We still compile SCSS, but new tokens are CSS custom properties."
**Related:** CSS (Cascading Style Sheets), CSS custom properties (CSS variables), PostCSS, build step
**Plain:** A tool that lets developers write styles in a richer, shorter form, which is then turned into regular style code that browsers understand.
**Simple:** Like writing in shorthand and having it typed up properly afterwards.

### frontend and backend
**Meaning:** The split between the code that runs on the user's device and renders the interface (frontend) and the server-side code that handles business logic, data storage and integrations (backend). They usually talk over HTTP APIs.
**Usage:** "The bug is in the backend; the frontend shows exactly what the API returns."
**Related:** full-stack development (full-stack developer), BFF (Backend for Frontend), API
**Plain:** The front end is the part of an app you see and click. The back end is the hidden part on servers that stores data and does the work.
**Simple:** In a restaurant, the dining room is the front end and the kitchen is the back end.

### full-stack development (full-stack developer)
**Meaning:** Working across both the frontend and backend of an application, from UI to APIs and databases, often including deployment. A full-stack developer can deliver a feature end to end.
**Usage:** "It's a small feature, one full-stack dev can take it from schema to button."
**Related:** frontend and backend, DevOps, API
**Plain:** Building both the visible part of an app and the hidden server part that powers it, instead of specialising in only one.
**Simple:** Like a builder who can do the plumbing, wiring and paintwork of a house.

### Node.js
**Meaning:** An open-source JavaScript runtime built on the V8 engine that runs JavaScript outside the browser, with an event loop and non-blocking I/O suited to network servers and tooling. Most frontend build tools run on it.
**Usage:** "The API is a Node.js service; CPU-heavy work moves to a worker thread."
**Related:** npm (npm CLI, Node package manager), event loop, V8, package.json
**Plain:** A program that lets JavaScript, the language of web pages, run on servers and computers, not just in the browser.
**Simple:** Like taking a language spoken only in one town and letting people use it everywhere.

### npm (npm CLI, Node package manager)
**Meaning:** The default package manager for Node.js, a command-line tool that installs dependencies from the npm registry, records them in package.json and package-lock.json, and runs project scripts.
**Usage:** "Run npm ci in the pipeline so it installs exactly what's in the lockfile."
**Related:** package.json, npm Registry (JS Packages), lockfile, Yarn / pnpm (JS Package Managers)
**Plain:** A tool that downloads and installs ready-made code packages for JavaScript projects and keeps track of which ones a project uses.
**Simple:** Like an app store for code: ask for a package by name and it gets installed.

### package.json
**Meaning:** The manifest file at the root of a JavaScript or Node.js project that declares its name, version, dependencies, devDependencies, scripts and module settings. Package managers read it to install and run the project.
**Usage:** "Add a test script to package.json so CI can just run npm test."
**Related:** npm (npm CLI, Node package manager), lockfile, semantic versioning, npm scripts (package scripts)
**Plain:** A file in a JavaScript project that lists its name, the outside code it needs, and shortcut commands for common tasks.
**Simple:** Like the ingredients list and instructions taped to a recipe box.

### React
**Meaning:** An open-source JavaScript library, originally created at Facebook (now Meta), for building user interfaces from components that describe UI as a function of props and state. It reconciles changes to update only the parts of the page that differ.
**Usage:** "The dashboard is a React app; each widget is its own component."
**Related:** UI component, props (component properties), component state (UI state), Hooks (React / RN)
**Plain:** A popular tool for building interactive web pages out of reusable pieces, which update automatically when the information behind them changes.
**Simple:** Like building with Lego: make small bricks once and snap them together into bigger screens.

### utility-first CSS (Tailwind CSS)
**Meaning:** A styling approach that composes designs from many small single-purpose classes applied directly in markup, such as flex, p-4 or text-sm, instead of writing custom CSS per component. Tailwind CSS is the best-known framework.
**Usage:** "With utility-first CSS we rarely write a new stylesheet, just combine classes."
**Related:** CSS (Cascading Style Sheets), design tokens, CSS preprocessor (Sass, SCSS, Less)
**Plain:** A way of styling web pages by adding many tiny ready-made style labels to each item, each doing one small thing like adding space or colour.
**Simple:** Like dressing by picking individual pieces, hat, scarf, boots, rather than buying one fixed outfit.

### Vue (Vue.js)
**Meaning:** An open-source, progressive JavaScript framework for building user interfaces with reactive components, often written as single-file components with template, script and style. It can be added to a page incrementally or power a full app.
**Usage:** "We sprinkled Vue onto the legacy page instead of rewriting it."
**Related:** React, Angular, UI component, reactivity
**Plain:** A tool for building interactive web pages from reusable pieces that update themselves when data changes, and that can be added to a site gradually.
**Simple:** Like adding smart bulbs room by room instead of rewiring the whole house at once.

### Babel
**Meaning:** A JavaScript compiler that transforms modern syntax, JSX and TypeScript into code for target environments through a plugin and preset system, such as @babel/preset-env driven by browserslist. Faster native tools now often replace it for plain transpilation.
**Usage:** "We only kept Babel for that one decorator plugin; everything else runs through SWC."
**Related:** Transpilation, Polyfill, esbuild / SWC (native-speed build tools)
**Plain:** A tool that rewrites new-style JavaScript code into an older style that more web browsers understand.
**Simple:** Like translating modern slang into plain language so older relatives understand the letter.

### BEM (Block Element Modifier)
**Meaning:** A CSS class naming convention of the form block__element--modifier, such as card__title--large. Flat, descriptive class names avoid specificity battles and make the relationship between styles and markup obvious.
**Usage:** "Name it nav__item--active per BEM instead of nesting selectors three levels deep."
**Related:** CSS specificity, CSS Modules, utility-first CSS (Tailwind CSS)
**Plain:** A naming habit for web page styles where each name says what part it belongs to and what variation it is.
**Simple:** Like labeling drawers 'kitchen, cutlery, spoons' so anyone can tell where something lives.

### component library (UI kit)
**Meaning:** A packaged collection of reusable, styled UI components such as buttons, dialogs and tables, often with built-in accessibility and theming. It can be an open-source library or a team's own implementation of its design system.
**Usage:** "Use the dialog from the component library; it already handles focus trapping."
**Related:** design system, Storybook, design tokens
**Plain:** A ready-made set of building blocks for screens, such as buttons and menus, that developers reuse so every page looks and behaves the same.
**Simple:** Like a box of standard Lego pieces instead of carving each brick yourself.

### CSS framework (Bootstrap)
**Meaning:** A prebuilt stylesheet, sometimes with small scripts, offering a grid, typography and ready components through class names. Bootstrap popularized the approach; it speeds up building at the cost of generic look and unused CSS.
**Usage:** "The admin panel is plain Bootstrap; no need for custom design there."
**Related:** utility-first CSS (Tailwind CSS), component library (UI kit), CSS preprocessor (Sass, SCSS, Less)
**Plain:** A ready-made set of styles that gives a website a decent layout and look quickly, by adding standard names to page elements.
**Simple:** Like buying a furnished show flat instead of choosing every chair yourself.

### CSS Modules
**Meaning:** CSS files whose class names are scoped locally by the build tool, which rewrites them to unique generated names and exports a mapping to JavaScript. Styles can no longer leak between components by name collision.
**Usage:** "Both components have a .title class, but CSS Modules keeps them separate."
**Related:** CSS-in-JS, BEM (Block Element Modifier), Bundler
**Plain:** A way of writing page styles so each one only affects the part of the website it belongs to, by giving every style a unique hidden name.
**Simple:** Like two classrooms both having a student named Sam, with the school register calling them Sam-A and Sam-B.

### CSS-in-JS
**Meaning:** Writing component styles in JavaScript or TypeScript, either generated at runtime (styled-components, Emotion) or extracted at build time (vanilla-extract, Linaria). Runtime libraries enable dynamic styles but add cost and complicate server components.
**Usage:** "We're moving off runtime CSS-in-JS because it blocks React Server Components."
**Related:** CSS Modules, utility-first CSS (Tailwind CSS), RSC (React Server Components)
**Plain:** A way of writing a website's looks inside the same code that builds its parts, instead of in separate style files.
**Simple:** Like writing a recipe's plating instructions right next to each cooking step instead of on a separate card.

### design system
**Meaning:** A shared set of design principles, design tokens, reusable components, patterns and usage guidelines, maintained as a product, that keeps interfaces consistent across teams and platforms. The code side is usually a component library.
**Usage:** "Don't build a custom date picker; propose it to the design system team."
**Related:** component library (UI kit), design tokens, Storybook
**Plain:** An agreed set of rules and reusable building blocks that a company uses so all its apps and websites look and feel the same.
**Simple:** Like a brand rulebook plus a parts catalog, so every shop in a chain looks alike.

### ESLint
**Meaning:** The standard pluggable linter for JavaScript and TypeScript, which parses code and applies configurable rules, many with autofix. Since version 9 it uses the flat config file eslint.config.js; plugins cover React, accessibility and imports.
**Usage:** "Enable the exhaustive-deps rule in ESLint; it would have caught that stale closure."
**Related:** Linter, Prettier, TypeScript (TS)
**Plain:** A tool that reads JavaScript code and points out likely mistakes and style problems, and can fix many automatically.
**Simple:** Like a spellchecker for code that also flags sentences likely to confuse readers.

### Express (Express.js)
**Meaning:** A minimal, unopinionated web framework for Node.js providing routing and a middleware chain over the HTTP server. Its simplicity made it the default Node backend framework and many others build on its patterns.
**Usage:** "Add the auth check as Express middleware before the /admin routes."
**Related:** middleware, Node.js, REST API
**Plain:** A small, popular toolkit for building web servers in JavaScript, handling which code runs for each web address.
**Simple:** Like a basic switchboard that routes each incoming call to the right desk, nothing fancier.

### headless CMS
**Meaning:** A content management system that stores and edits content but has no presentation layer, delivering content through REST or GraphQL APIs to any frontend, app or device. Editors keep a UI; developers choose the rendering stack.
**Usage:** "Marketing edits pages in the headless CMS and the Next.js site rebuilds on publish."
**Related:** CMS (content management system), Jamstack, SSG (Static Site Generation)
**Plain:** A tool where staff write and manage website content, which is then sent to any website or app to display in its own way.
**Simple:** Like a newsroom that writes stories once and sends them to the paper, the app and TV.

### jQuery
**Meaning:** A JavaScript library from 2006 that simplified DOM selection, manipulation, events and AJAX behind one $ API and smoothed over browser differences. Modern browser APIs cover most of it, but it remains in many legacy sites.
**Usage:** "The checkout still uses jQuery for the modal; rewrite it when we touch that page."
**Related:** DOM (Document Object Model), AJAX (Asynchronous JavaScript and XML), Polyfill
**Plain:** An older, very widespread tool that made it easier to change web pages with JavaScript, when browsers behaved very differently.
**Simple:** Like a universal remote from the days when every TV brand needed different buttons.

### Next.js
**Meaning:** A React framework providing file-based routing, server-side rendering, static generation, React Server Components, server actions and API routes in one toolchain. Its App Router builds on Server Components and streaming.
**Usage:** "Move the data fetching into a Server Component in the Next.js App Router."
**Related:** React, SSR (Server-Side Rendering), SSG (Static Site Generation), RSC (React Server Components)
**Plain:** A popular toolkit for building websites with React that handles pages, loading data on the server and speed for you.
**Simple:** Like a kit house: walls, wiring and plumbing included, you choose the rooms and decor.

### node_modules
**Meaning:** The directory where npm, Yarn or pnpm install a JavaScript project's dependencies, resolved by Node.js by walking up parent directories. It is generated from the lockfile, never committed, and notoriously large.
**Usage:** "Delete node_modules and reinstall from the lockfile; something's half-upgraded."
**Related:** npm (npm CLI, Node package manager), lockfile, Hoisting (node_modules)
**Plain:** The folder where a JavaScript project keeps all the add-on code it downloaded. It can be rebuilt at any time and gets very big.
**Simple:** Like a pantry restocked from a shopping list: throw it out and you can always rebuy everything.

### PostCSS / Autoprefixer
**Meaning:** PostCSS is a tool that parses CSS into a tree and runs JavaScript plugins over it; Autoprefixer is its best-known plugin, adding vendor prefixes based on browserslist targets and Can I use data. Tailwind and many build tools run on PostCSS.
**Usage:** "Autoprefixer adds the -webkit- prefix for older Safari; don't write it by hand."
**Related:** browser compatibility (Can I use), CSS preprocessor (Sass, SCSS, Less), Bundler
**Plain:** A tool that automatically adjusts a website's style code, for example adding extra versions so older browsers understand newer styles.
**Simple:** Like an assistant who adds translations under every sign so tourists from older countries understand them too.

### Prettier
**Meaning:** An opinionated code formatter for JavaScript, TypeScript, CSS, HTML, JSON, Markdown and more that reprints code from its syntax tree in one consistent style, with very few options. It ends style debates in code review.
**Usage:** "Run Prettier on save; the review shouldn't be about semicolons."
**Related:** Formatter, ESLint, Pre-commit
**Plain:** A tool that automatically tidies code into one standard layout, so everyone's code looks the same.
**Simple:** Like a typesetter who reformats every submitted letter in the same font and spacing.

### Svelte (SvelteKit)
**Meaning:** A UI framework that compiles components at build time into efficient JavaScript that updates the DOM directly, without a virtual DOM. Svelte 5 uses runes for explicit reactivity; SvelteKit is its full-stack application framework.
**Usage:** "The widget bundle is tiny because Svelte compiles away the framework."
**Related:** React, Virtual DOM, Signals (fine-grained reactivity)
**Plain:** A tool for building interactive websites that does most of its work before the site ships, so pages stay small and fast.
**Simple:** Like a cook who preps everything in advance so plating at the table is instant.

### tsconfig.json
**Meaning:** The configuration file for a TypeScript project, setting compiler options such as strict mode, target, module resolution and paths, and which files are included. Project references and extends let monorepos share and split configurations.
**Usage:** "Turn on strict in tsconfig.json for the new package from day one."
**Related:** TypeScript (TS), type definitions (.d.ts, DefinitelyTyped), Monorepo
**Plain:** The settings file that tells TypeScript, a typed version of JavaScript, how strictly to check the code and how to build it.
**Simple:** Like the house rules sheet a referee reads before a match.

### type definitions (.d.ts, DefinitelyTyped)
**Meaning:** TypeScript declaration files (.d.ts) that describe the types of JavaScript code without implementation. Libraries ship their own or the community provides them through DefinitelyTyped, installed as @types/<package>.
**Usage:** "The library has no bundled types, so install its package from DefinitelyTyped."
**Related:** TypeScript (TS), tsconfig.json, npm (npm CLI, Node package manager)
**Plain:** Files that describe what kind of data a piece of JavaScript code expects and returns, so a code editor can catch mistakes.
**Simple:** Like a label on an appliance saying which plug and voltage it needs, without opening it up.

### Vite
**Meaning:** A frontend build tool that serves source files as native ES modules during development for near-instant startup and hot module replacement, and bundles for production. It is the default tooling for Vue, Svelte and many React setups.
**Usage:** "Vite's dev server starts in under a second, even on the big repo."
**Related:** Bundler, HMR (Hot Module Replacement), webpack, esbuild / SWC (native-speed build tools)
**Plain:** A tool that runs a website on a developer's computer with almost instant updates while coding, then packages it efficiently for release.
**Simple:** Like a kitchen that serves dishes as they're cooked during tasting, then packs meals neatly for delivery.

### webpack
**Meaning:** A highly configurable JavaScript module bundler that builds a dependency graph from entry points and emits bundles, using loaders to transform files and plugins to customize output. It long dominated frontend builds and still powers many large apps.
**Usage:** "The webpack config has eleven loaders; migrating to Vite will take a sprint."
**Related:** Bundler, Loader (webpack), code splitting, Vite
**Plain:** A widely used tool that gathers all the code files of a website and packs them into a few efficient files for browsers.
**Simple:** Like a warehouse packer collecting items from every shelf into a few well-packed boxes.

### Axios
**Meaning:** A promise-based HTTP client library for browsers and Node.js offering automatic JSON handling, interceptors, timeouts and request cancellation. The built-in fetch API now covers much of the same ground.
**Usage:** "The Axios interceptor refreshes the token on a 401 and retries the request."
**Related:** Fetch API, Promise, HTTP client
**Plain:** A popular add-on for JavaScript that makes it easy for a program to send requests to web services and get answers back.
**Simple:** Like a courier service that handles the envelopes and tracking, so you just say what to send.

### Deno / Bun (JavaScript runtimes)
**Meaning:** Alternative JavaScript and TypeScript runtimes to Node.js. Deno, built on V8 and Rust, emphasizes permissions and web-standard APIs. Bun, built on JavaScriptCore and rewritten from Zig to Rust in version 1.4, emphasizes speed and bundles a package manager, bundler and test runner. Both run most npm packages.
**Usage:** "The scripts run under Bun now; installs went from forty seconds to four."
**Related:** Node.js, npm (npm CLI, Node package manager), TypeScript (TS)
**Plain:** Newer programs for running JavaScript outside the browser, alternatives to the long-standard one called Node.js, aiming to be safer or faster.
**Simple:** Like new engine models that still run on the same fuel as the old one.

### design tokens
**Meaning:** Named, platform-agnostic values for design decisions such as colors, spacing, typography and radii (color.text.primary), stored as data and transformed into CSS variables, iOS and Android resources. A change to a token propagates everywhere.
**Usage:** "Dark mode is just a second token set; components only reference semantic tokens."
**Related:** design system, CSS custom properties (CSS variables), component library (UI kit)
**Plain:** Named settings for a product's look, like 'main brand color', kept in one place so every app and website uses exactly the same values.
**Simple:** Like naming a paint 'company blue' in the catalog, so changing the catalog repaints every store.

### esbuild / SWC (native-speed build tools)
**Meaning:** JavaScript and TypeScript compilers written in Go (esbuild) and Rust (SWC) that transpile, minify and, for esbuild, bundle code tens of times faster than JavaScript-based tools. SWC powers Next.js compilation; esbuild underpins many CLIs, test runners and earlier Vite versions.
**Usage:** "Swapping ts-loader for SWC cut the build from four minutes to forty seconds."
**Related:** Babel, Transpilation, Bundler, Vite
**Plain:** Very fast tools, written in quicker programming languages, that convert and package website code in seconds instead of minutes.
**Simple:** Like replacing a hand-cranked printing press with an electric one: same pages, far faster.

### htmx (hypermedia-driven UI)
**Meaning:** A small JavaScript library that adds attributes like hx-get and hx-swap to HTML so any element can issue requests and swap in HTML fragments returned by the server. Interactivity comes from server-rendered HTML instead of a client-side framework.
**Usage:** "The search box is three htmx attributes and a partial template, no React needed."
**Related:** AJAX (Asynchronous JavaScript and XML), SSR (Server-Side Rendering), Progressive enhancement
**Plain:** A small tool that lets web pages update parts of themselves by asking the server for ready-made pieces of page, without heavy JavaScript.
**Simple:** Like replacing one paragraph in a printed brochure with a sticker instead of reprinting the brochure.

### Jamstack
**Meaning:** A web architecture of prebuilt static frontends served from a CDN, with dynamic features added through JavaScript and APIs (the JAM). The term has faded as frameworks blend static and server rendering, but the pattern remains.
**Usage:** "The docs site is classic Jamstack: built on merge, served from the CDN, search via an API."
**Related:** SSG (Static Site Generation), headless CMS, static asset hosting (object storage plus CDN)
**Plain:** A way of building websites where pages are made in advance and served from fast worldwide servers, with live features added by calling online services.
**Simple:** Like a pre-printed menu handed out instantly, with a phone number for daily specials.

### npx
**Meaning:** A command bundled with npm that runs an executable from a package, using the local project install or temporarily downloading it, without a global install. It is common for one-off commands and project scaffolding.
**Usage:** "Just run npx prettier --check . in CI; no global install needed."
**Related:** npm (npm CLI, Node package manager), scaffolding (project generator), node_modules
**Plain:** A command that runs a JavaScript tool once without permanently installing it on the computer.
**Simple:** Like borrowing a ladder from the hardware store for an hour instead of buying one.

### resumability (Qwik)
**Meaning:** An approach, introduced by the Qwik framework, where the server serializes application and listener state into the HTML so the client resumes where the server stopped, loading component code only on interaction, instead of re-executing components to hydrate.
**Usage:** "With resumability, nothing runs on load; the click handler downloads when you click."
**Related:** Hydration, Partial hydration, SSR (Server-Side Rendering)
**Plain:** A way for a web page to pick up exactly where the server left off, loading interactive code only when a visitor actually clicks something.
**Simple:** Like a paused video game that continues from the save point instead of replaying the level.

### scaffolding (project generator)
**Meaning:** Generating a new project or component skeleton with a CLI, such as npm create vite or create-next-app, which writes files, configuration and dependencies from a template. It encodes conventions so new projects start consistent.
**Usage:** "Scaffold the service with the internal template so CI and linting come preconfigured."
**Related:** npx, boilerplate, template repository
**Plain:** Using a tool that automatically creates the starting files and folders for a new software project, so you don't set everything up by hand.
**Simple:** Like buying a cake mix with the tin and instructions included, ready to customize.

### server actions (server functions)
**Meaning:** Functions marked to run on the server that client components or forms can call directly, with the framework generating the network endpoint and serialization, as in React's 'use server'. They must still validate input and check authorization like any endpoint.
**Usage:** "The form posts straight to a server action, but it still needs the permission check."
**Related:** RSC (React Server Components), Next.js, Progressive enhancement
**Plain:** A way for a website's button or form to run code on the server directly, without developers writing a separate web address for it.
**Simple:** Like a doorbell wired straight to the kitchen instead of going through the front desk.

### Storybook
**Meaning:** A tool for developing, viewing and documenting UI components in isolation, where each story renders a component in a specific state. It doubles as a living component catalog and a base for visual and interaction tests.
**Usage:** "Add a story for the empty and error states so design can review them."
**Related:** component library (UI kit), design system, visual regression testing (visual diff testing)
**Plain:** A workshop app where developers build and show each piece of a website's interface on its own, in every state, outside the real site.
**Simple:** Like a showroom displaying each furniture piece separately, in every color, before it goes into homes.

### CSR (client-side rendering)
**Meaning:** Building the page's HTML in the browser with JavaScript after a mostly empty document has loaded. It suits logged-in apps, but the first content appears later and crawlers that skip JavaScript see little.
**Usage:** "CSR is fine for the dashboard, the marketing pages should be static."
**Related:** SSR, SPA, SSG, hydration
**Plain:** Building the page on your device instead of sending it ready-made.
**Simple:** Flat-pack furniture: the box arrives fast, but you can't sit until it's assembled.

### PPR (partial prerendering)
**Meaning:** A rendering approach that serves a prebuilt static shell at once and streams the dynamic parts of the same page as they become ready. In Next.js it is part of the Cache Components model.
**Usage:** "With PPR the product page is instant and only the stock level streams in."
**Related:** Streaming SSR, SSG, React Suspense, Next.js
**Plain:** Showing the fixed parts of a page immediately and filling in the personal parts a moment later.
**Simple:** A printed form where only your name and seat number are stamped in at the counter.

### React Compiler
**Meaning:** A build-time tool that analyzes React components and inserts memoization automatically, so most manual useMemo, useCallback and memo calls become unnecessary. It relies on components following the Rules of React.
**Usage:** "Turn on the React Compiler and fix the lint errors, it skips components that break the rules."
**Related:** useMemo and useCallback, unnecessary re-render, Babel, React
**Plain:** A tool that makes React apps skip needless work without the programmer marking where.
**Simple:** A dishwasher that notices which plates are still clean and leaves them out.

### Astro
**Meaning:** A web framework for content-heavy sites that renders to HTML and ships no client JavaScript by default. Interactive parts are islands, which can use React, Vue, Svelte or other UI libraries.
**Usage:** "Rebuild the docs in Astro, only the search box needs JavaScript."
**Related:** Islands architecture, SSG, Partial hydration, metaframework
**Plain:** A tool for building fast, mostly text-based websites.
**Simple:** A printed magazine with one small touchscreen glued in where it matters.

### Nuxt
**Meaning:** A Vue metaframework with file-based routing, server rendering, static generation and server API routes. It plays the role for Vue that Next.js plays for React.
**Usage:** "Use Nuxt if you want Vue with server rendering out of the box."
**Related:** Vue, Next.js, SSR, metaframework
**Plain:** A toolkit for building complete websites with Vue.
**Simple:** If Vue is the engine, Nuxt is the whole car around it.

### React Router (Remix)
**Meaning:** A routing library for React that can also act as a full framework with data loaders, form actions and server rendering. Remix merged its framework features into React Router version 7.
**Usage:** "Load the order in the React Router loader so the page renders with data."
**Related:** client-side routing, Next.js, SSR, metaframework
**Plain:** A tool that decides which screen of a React app belongs to which web address.
**Simple:** A switchboard operator who connects each number to the right desk.

### SolidJS (Solid)
**Meaning:** A JavaScript UI library with JSX syntax and signals. Components run once, and later changes update the exact DOM nodes that depend on them, without a virtual DOM.
**Usage:** "In Solid, don't destructure props, you lose the reactivity."
**Related:** reactive signals, JSX, Virtual DOM, React
**Plain:** A tool for building fast web interfaces that change only what needs changing.
**Simple:** Replacing one light bulb instead of rewiring the room.

### Rollup
**Meaning:** A JavaScript module bundler built around ES modules and known for clean output and tree shaking. It is popular for publishing libraries, and its plugin interface shaped those of Vite and Rolldown.
**Usage:** "Bundle the library with Rollup and keep React as an external dependency."
**Related:** bundler, tree shaking, Rolldown, peer dependency
**Plain:** A tool that packs many code files into a few tidy ones.
**Simple:** A careful packer who leaves out everything you won't wear on the trip.

### shadcn/ui
**Meaning:** A collection of React components whose source is copied into your project by a command-line tool instead of installed as a dependency. You own and restyle the code, and you also carry later updates yourself.
**Usage:** "Add the shadcn/ui dialog and change it right in our components folder."
**Related:** headless UI components, utility-first CSS, component library, design system
**Plain:** Ready-made interface parts that you copy into your project and then own.
**Simple:** A bakery that gives you the recipe instead of selling you the cake.

### headless UI components (unstyled components)
**Meaning:** Components that provide behavior, keyboard support and accessibility for things like menus and dialogs, but no visual styling. Libraries such as Radix and React Aria let teams keep their own look.
**Usage:** "Use a headless combobox, the keyboard handling alone would take us a week."
**Related:** shadcn/ui, component library, combobox pattern, headless CMS
**Plain:** Interface parts that work correctly but leave the looks to you.
**Simple:** A dress form with moving joints: you choose the fabric.

### runtime schema validation (boundary validation)
**Meaning:** Checking at run time that data matches a declared shape, usually at boundaries such as requests, forms and environment variables. Libraries such as Zod also derive the TypeScript type, which on its own disappears at run time.
**Usage:** "Parse the API response with a Zod schema, a type assertion checks nothing."
**Related:** JSON schema, input validation, type checker, DTO
**Plain:** Checking that incoming information has the right form before the program uses it.
**Simple:** A bouncer with a checklist at the door, not just a sign listing the rules.

### barrel file (index re-export file)
**Meaning:** A module, often index.ts, that only re-exports other modules so callers can import from one path. Large ones can slow down dev servers and tests and make tree shaking harder.
**Usage:** "Importing one icon through the barrel file loads all two thousand."
**Related:** ES modules, tree shaking, bundle size, module graph
**Plain:** A file that just collects and passes on the contents of many other files.
**Simple:** Asking for one key and being handed the caretaker's whole key ring.
