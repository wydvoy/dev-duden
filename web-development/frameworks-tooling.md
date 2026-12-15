# Frameworks and Tooling

Rendering strategies, hydration, bundlers, module systems, and package management.

### SPA (Single-Page Application)
**Meaning:** An application that loads one HTML document and swaps views in JavaScript, so navigation never reloads the page. The server still needs a fallback route that serves the shell for every path.
**Usage:** "The dashboard is an SPA, so analytics misses transitions unless we push virtual page views."
**Related:** client-side routing, SSR, hash routing

### MPA (Multi-Page Application)
**Meaning:** A traditional site where each navigation requests a new server-rendered document. Every route is a full document load, with the browser's own history and caching.
**Usage:** "For the docs site an MPA is fine, every page is a fresh request."
**Related:** SSR, SPA, full page load

### SSR (Server-Side Rendering)
**Meaning:** Rendering HTML on the server per request, then shipping it so the first paint does not wait for JavaScript. The page is still hydrated on the client for interactivity.
**Usage:** "SSR gives us indexable HTML and a fast first contentful paint."
**Related:** hydration, streaming SSR, SSG, TTFB

### SSG (Static Site Generation)
**Meaning:** Pre-rendering pages to static HTML files at build time and serving them from a CDN. Data is as fresh as the last build.
**Usage:** "The blog is an SSG, content only changes when the build runs."
**Related:** ISR, SSR, CDN

### ISR (Incremental Static Regeneration)
**Meaning:** Serving a statically generated page while regenerating it in the background after a set interval or on demand. It keeps most of SSG's speed with per-page freshness.
**Usage:** "Set the product page to ISR with a 60-second window so prices catch up."
**Related:** SSG, on-demand revalidation, stale-while-revalidate

### On-demand revalidation
**Meaning:** Triggering regeneration of a static or cached page immediately after a content change, usually through a webhook endpoint. It removes the wait for the next timed window.
**Usage:** "The CMS calls the revalidate endpoint after publish."
**Related:** ISR, webhook, cache invalidation

### Prerendering
**Meaning:** Generating the HTML of a route ahead of the first request, either at build time or by a crawler-like service. Unlike SSR it never runs per request.
**Usage:** "Prerender the marketing routes and keep the app shell dynamic."
**Related:** SSG, SSR, static HTML

### Streaming SSR
**Meaning:** Sending the HTML response in pieces so the shell paints while slower parts are still resolving on the server. Awaiting placeholders get replaced by the rest of the markup as it arrives.
**Usage:** "Streaming SSR lets the header paint before the recommendation query returns."
**Related:** SSR, Suspense, TTFB

### Hydration
**Meaning:** Attaching client-side JavaScript and event handlers to server-rendered HTML, so static markup becomes interactive. The client must produce the same tree the server did.
**Usage:** "Hydration blocks the main thread for 200 ms on the product page."
**Related:** SSR, hydration mismatch, selective hydration

### Hydration mismatch
**Meaning:** A difference between the server-rendered markup and what the client would render, which frameworks resolve by discarding and re-rendering the subtree. Using the current time, locale, or storage during render causes it.
**Usage:** "We get a hydration mismatch when the timestamp renders in the server's timezone."
**Related:** hydration, SSR, suppressHydrationWarning

### Selective hydration
**Meaning:** Hydrating parts of the page as they become relevant, rather than the whole tree at once, often triggered by click or viewport. It keeps interaction responsive while other parts remain static.
**Usage:** "Selective hydration means a click on the filter hydrates just that section."
**Related:** hydration, partial hydration, islands architecture

### Partial hydration
**Meaning:** Shipping interaction only to the components that need it, leaving the rest of the server-rendered markup as plain HTML. It cuts the JavaScript payload of content-heavy pages.
**Usage:** "Partial hydration took the bundle from 400 KB to 60 KB."
**Related:** islands architecture, hydration, code splitting

### Islands architecture
**Meaning:** A page of static HTML with isolated interactive islands hydrated independently, and no shared runtime for the rest. Astro and similar frameworks popularised the term.
**Usage:** "Each carousel is its own island, the article body ships zero JS."
**Related:** partial hydration, MPA, SSR

### Progressive enhancement
**Meaning:** Building a working baseline in HTML and adding behaviour on top when the browser supports it. The page still functions if scripts fail to load.
**Usage:** "The form posts normally, then the script upgrades it to fetch."
**Related:** SSR, hydration, no-JS baseline

### RSC (React Server Components)
**Meaning:** Components rendered only on the server whose output streams into the client tree without shipping their code. They can read data directly but use no state or browser APIs.
**Usage:** "Move the markdown renderer into a server component so it stays out of the bundle."
**Related:** SSR, client component, streaming SSR

### Client component
**Meaning:** A component that ships to the browser and can hold state or attach handlers. In the React model it is marked explicitly, because everything else is server-only.
**Usage:** "The counter needs a client component boundary, the rest stays on the server."
**Related:** RSC, hydration, bundle size

### Virtual DOM
**Meaning:** An in-memory representation of the UI that a framework diffs against the previous one to compute minimal DOM updates. It trades a little runtime cost for declarative rendering.
**Usage:** "You cannot read a virtual DOM node's size, you have to wait for the commit."
**Related:** reconciliation, key prop, render

### Reconciliation
**Meaning:** The diffing step that matches the new tree against the previous one to decide which DOM nodes to reuse, move, or replace. Keys guide matching across list items.
**Usage:** "Reconciliation reuses the input because you kept the same key, so the cursor stays."
**Related:** virtual DOM, key prop, render

### Key prop
**Meaning:** The stable identity a framework uses to match a rendered item between renders. Index keys break reordering and stateful inputs.
**Usage:** "Using the array index as a key resets the input value on every delete."
**Related:** reconciliation, list rendering, state

### Rendering (render)
**Meaning:** The framework phase that produces the description of the UI from state and props, before any DOM change happens. It must be pure, without side effects or mutations.
**Usage:** "Do not fire the request inside render, you get one per state update."
**Related:** side effect, hydration, virtual DOM

### Side effect (effect hook)
**Meaning:** Work that runs after a render commits: data fetching, subscriptions, timers, DOM measurement. Dependencies decide when the effect re-runs.
**Usage:** "Put the interval in an effect and clear it in the returned cleanup."
**Related:** render, dependency array, subscription

### SFC (Single-File Component)
**Meaning:** A file that groups a component's template, script, and scoped styles in one place, as in Vue or Svelte components. It is compiled by the bundler into a module.
**Usage:** "Keep the styles in the SFC's scoped block so they cannot leak."
**Related:** component, bundler, scoped CSS

### JSX
**Meaning:** The HTML-like syntax that compiles to create-element calls inside JavaScript, and the file extension `.jsx`/`.tsx`. It is not a template language or a string.
**Usage:** "JSX expressions are JavaScript, so a ternary replaces most conditionals."
**Related:** rendering, transpiler, component

### Client-side routing
**Meaning:** Managing view changes in the browser with the History API or hash, without a document request. The server must return the app shell for those paths.
**Usage:** "Client-side routing is why the rewrite rule returns `index.html` for every path."
**Related:** SPA, History API, deep link

### Hash routing
**Meaning:** Routing that stores the path in the URL fragment, so the browser never sends it to the server and no rewrite rule is needed. It is a fallback when server rewrites are impossible.
**Usage:** "The old admin panel still uses hash routing, `/admin#/users`."
**Related:** client-side routing, SPA, deep link

### Metaframework
**Meaning:** A framework built on top of a UI library that adds routing, data loading, rendering strategies, and build output. Next, Nuxt, Remix, SvelteKit, and Astro are examples.
**Usage:** "We picked the metaframework mostly for its routing and image pipeline."
**Related:** SSR, hydration, bundler

### Bundler
**Meaning:** The build tool that walks the module graph from entry points, transforms each module, and emits chunk files plus an HTML shell. It also handles assets and CSS.
**Usage:** "The bundler emits a hashed name per chunk so the CDN can cache forever."
**Related:** module graph, code splitting, content hash

### Module graph
**Meaning:** The dependency relationships the bundler derives from every import statement, starting at the entry. It decides what lands in which chunk.
**Usage:** "The module graph includes the whole icon library because one index re-exports it."
**Related:** bundler, tree shaking, entry point

### Entry point
**Meaning:** The file or files a bundler starts from, listed in its config or the HTML script tag. Everything reachable from the entries is included in the output.
**Usage:** "There are two entry points now, the app and the worker."
**Related:** module graph, bundler, code splitting

### Dev server
**Meaning:** The local server a build tool runs during development: it serves modules on demand, watches files, and pushes updates to the browser. Its output is not the production build.
**Usage:** "The dev server compiles on request, so the first load is much slower than production."
**Related:** bundler, HMR, source map

### HMR (Hot Module Replacement)
**Meaning:** Replacing a changed module in the running app and re-executing its boundary, without a full reload. Framework state survives when a boundary accepts the update.
**Usage:** "HMR keeps the form's input while you edit the stylesheet."
**Related:** dev server, full reload, module boundary

### Tree shaking
**Meaning:** Removing module exports no reachable code imports, based on static analysis of ES modules. It fails when a library has side effects or is consumed through CommonJS.
**Usage:** "Import the function from its path, importing from the index defeats tree shaking."
**Related:** dead code elimination, sideEffects, ES modules

### sideEffects flag
**Meaning:** The `sideEffects` field in package.json that tells bundlers which files are safe to drop when unused. `false` marks the whole package as pure.
**Usage:** "The package declared `sideEffects: false` but its polyfill import got dropped."
**Related:** tree shaking, package.json, bundler

### Code splitting
**Meaning:** Dividing the output into multiple chunks that load on demand or by route instead of one large bundle. The first chunk only carries what the first screen needs.
**Usage:** "Code splitting the editor kept 300 KB off the initial load."
**Related:** dynamic import, chunk, lazy route

### Dynamic import
**Meaning:** The `import()` expression that loads a module on demand and returns a promise, creating a split point. Bundlers turn it into a separate chunk.
**Usage:** "`import('./chart')` only runs when the tab is opened."
**Related:** code splitting, lazy loading, chunk

### Chunk
**Meaning:** One output file of a bundle, named either by content hash or vendor grouping. Chunks can be shared across entries and are requested on demand.
**Usage:** "The vendor chunk has not changed, so it stays cached across deploys."
**Related:** code splitting, content hash, manifest

### Vendor chunk
**Meaning:** A chunk grouping third-party dependencies so app edits do not invalidate the dependency cache. It is a caching trade-off, not a rule.
**Usage:** "Split the vendor chunk so a copy tweak does not re-download React."
**Related:** chunk, content hash, cache busting

### Magic comment
**Meaning:** The comment inside a dynamic import that names the chunk or its loading mode, for example `webpackChunkName` or `webpackPrefetch`. Bundlers read it at build time.
**Usage:** "Add the `webpackChunkName` magic comment so the bundle name is readable."
**Related:** dynamic import, chunk, bundler

### Content hash
**Meaning:** The fingerprint in an output filename derived from the file's content, which makes immutable caching safe. Changing the file changes the name.
**Usage:** "The CSS filename carries a content hash, so run `Cache-Control: immutable`."
**Related:** cache busting, chunk, ETag

### Minification
**Meaning:** Shrinking emitted files by removing whitespace, shortening identifiers, and folding constants. It is best done with a dedicated minifier or the bundler's built-in one.
**Usage:** "Minification and gzip together cut the payload to a fifth."
**Related:** compression, dead code elimination, bundler

### Transpilation
**Meaning:** Rewriting modern syntax and non-standard extensions into code the target browsers can run, via a compiler such as Babel or TypeScript. It runs per file inside the bundler.
**Usage:** "The framework's JSX is transpiled before the module graph is resolved."
**Related:** polyfill, browserslist, bundler

### Polyfill
**Meaning:** A script or bundled module implementing a missing platform API for older browsers. It costs bytes, so modern-browser builds often omit it.
**Usage:** "That API needs a polyfill in the legacy bundle only."
**Related:** transpilation, browserslist, feature detection

### browserslist
**Meaning:** The config that declares which browsers you support, driving Babel, autoprefixer, and browserslist-aware tools. It is the single source of truth for the target matrix.
**Usage:** "Add Safari 15 to the browserslist and the build starts prefixing again."
**Related:** transpilation, polyfill, caniuse

### Source map
**Meaning:** A generated file, or an inline comment, that maps built code positions back to the original sources. It makes debugging production possible and is often uploaded privately instead of shipped.
**Usage:** "We upload source maps to the error tracker and keep them off the public bundle."
**Related:** transpilation, minification, stack trace

### Plugin
**Meaning:** A bundler extension that hooks into the build lifecycle to transform, resolve, or emit things. Vite and Rollup use the plugin model; webpack also has loaders.
**Usage:** "A plugin compresses the images and the build gets 30 seconds slower."
**Related:** loader, bundler, dev server

### Loader (webpack)
**Meaning:** The per-file transformer in webpack: it takes one module's source and returns the transformed output. Plugins hook the build, loaders touch individual files.
**Usage:** "Add the style loader so CSS imports resolve to style injection."
**Related:** plugin, bundler, transpilation

### Module federation
**Meaning:** A runtime module-sharing model where separately built apps expose and consume modules from one another. It lets a shell compose remote app chunks at runtime.
**Usage:** "The admin shell loads the billing app through module federation."
**Related:** micro-frontend, bundler, remote entry

### Micro-frontend
**Meaning:** Splitting a frontend into independently deployed pieces composed in a shell, by route, iframe, or module federation. The cost is duplicated dependencies and coordination.
**Usage:** "Two teams ship separate micro-frontends behind one navigation."
**Related:** module federation, SPA, iframe

### ES modules (ESM)
**Meaning:** The standard `import`/`export` module format, statically analysable and shared by browsers and Node. It is the input format bundlers tree-shake.
**Usage:** "The package ships ESM only, so consumers must support that."
**Related:** CommonJS, tree shaking, module resolution

### CommonJS (CJS)
**Meaning:** The `require`/`module.exports` format Node used before ESM. It is dynamic and synchronous, so tree shaking and top-level await do not work on it.
**Usage:** "The library is CJS, so the ESM wrapper imports the default export."
**Related:** ES modules, dual package, require

### Dual package
**Meaning:** Shipping both ESM and CJS builds in one package, exposed through conditional `exports`. The risk is the dual-package hazard when both copies get loaded.
**Usage:** "The `exports` map serves CJS to require and ESM to import."
**Related:** ES modules, CommonJS, exports map

### Import map
**Meaning:** A JSON map in the HTML that resolves bare specifiers to URLs, letting browsers use bare imports without a bundler. It is a small no-build alternative to package resolution.
**Usage:** "The import map aliases `@app/` to the source folder in dev."
**Related:** ES modules, bundler, specifier

### Package manager
**Meaning:** The tool that installs dependencies from a registry and records the resolution: npm, yarn, pnpm, bun. Each has its own lockfile format and resolution strategy.
**Usage:** "Switch to the repo's package manager, the two lockfile formats disagree."
**Related:** lockfile, semver, registry

### Lockfile
**Meaning:** The resolved dependency tree with exact versions, integrity hashes and sources, committed to the repo. A build must fail rather than silently re-resolve when it is absent in CI.
**Usage:** "CI installs from the lockfile and fails on a mismatch."
**Related:** package manager, integrity hash, reproducible build

### Semver (Semantic Versioning)
**Meaning:** The `major.minor.patch` version contract, where a major bump allows breaking changes. `^1.2.3` accepts minor updates, `~1.2.3` only patches.
**Usage:** "The caret still allows a minor release, and that is where the regression came from."
**Related:** lockfile, dependency range, breaking change

### Peer dependency
**Meaning:** A dependency the package expects its consumer to provide, typically a framework, to avoid duplicate copies. Package managers warn or auto-install when it is missing or mismatched.
**Usage:** "The plugin declares React as a peer dependency so the hooks come from one copy."
**Related:** package manager, dedupe, version conflict

### Dependency resolution
**Meaning:** The step that picks one version per package and decides where it sits in the install tree. Conflicts nest a second copy rather than failing.
**Usage:** "Resolution gave us two copies of the utility library."
**Related:** dedupe, peer dependency, lockfile

### Hoisting (node_modules)
**Meaning:** Flattening dependencies into the top-level `node_modules` so shared packages are found once, as npm and yarn's classic layout do. pnpm uses a content-addressed store with links instead.
**Usage:** "With hoisting the app can import a package it never declared."
**Related:** phantom dependency, pnpm, module resolution

### Phantom dependency
**Meaning:** An import that works only because hoisting put an undeclared package at the top level. It breaks the moment the tree changes.
**Usage:** "That import is a phantom dependency, declare it or remove it."
**Related:** hoisting, module resolution, strict mode

### Registry
**Meaning:** The package index the manager downloads from, public or private (scoped packages often come from a private registry). `.npmrc` decides which registry a scope uses.
**Usage:** "The `@corp` scope points at the private registry."
**Related:** package manager, scoped package, `.npmrc`

### Integrity hash
**Meaning:** The checksum in the lockfile that verifies the downloaded tarball matches what was resolved. It is the supply-chain guard against a swapped package.
**Usage:** "The integrity hash mismatch killed the install before anything executed."
**Related:** lockfile, supply chain, subresource integrity

### Postinstall script
**Meaning:** A lifecycle hook a package runs during install, a common supply-chain and build-reproducibility footgun. Many teams disable or allowlist it.
**Usage:** "The postinstall script needs the native toolchain and breaks the container build."
**Related:** package manager, supply chain, install lifecycle

### Build cache
**Meaning:** Stored outputs keyed by inputs so an unchanged build step is skipped, as in monorepo task runners. It also hashes environment variables and dependency outputs.
**Usage:** "The build cache hit turned a four-minute pipeline into 20 seconds."
**Related:** monorepo, CI, incremental build

### Monorepo
**Meaning:** Several packages or apps kept in one repository with shared tooling and a task runner for dependency-aware builds. It makes cross-package refactors atomic.
**Usage:** "The monorepo builds only the packages affected by the change."
**Related:** workspaces, build cache, workspace protocol

### Workspaces
**Meaning:** The package-manager feature that links local packages into one install, so cross-package imports resolve to the source tree and a shared lockfile is used.
**Usage:** "The shared UI kit is a workspace package, imported by path."
**Related:** monorepo, lockfile, dependency resolution

### Linter
**Meaning:** A static analysis tool that flags suspicious code and enforces rules from a config, with autofix for many findings. ESLint and Biome are common in this ecosystem.
**Usage:** "The lint rule catches the missing dependency in the effect array."
**Related:** formatter, static analysis, CI

### Formatter
**Meaning:** The tool that rewrites files to a fixed style so style is never debated. It is run automatically, on save or in pre-commit hooks.
**Usage:** "Never hand-format, the formatter overwrites the whole file."
**Related:** linter, pre-commit hook, code style

### Type checker
**Meaning:** The tool that verifies types across the program, catching mismatched props, nullability, and missing fields. It runs separately from the bundler and typically does not emit.
**Usage:** "Run the type checker in CI, the build tool alone strips types without checking them."
**Related:** TypeScript, transpilation, CI

### Build output
**Meaning:** The directory of emitted static files the bundler produces: HTML, chunked JavaScript, CSS, and copied assets. It is what gets deployed to a static host or server.
**Usage:** "Deploy only the build output directory, never the source tree."
**Related:** bundler, CDN, deployment

### Asset manifest
**Meaning:** The JSON map from logical asset paths to hashed output names, read by a server to emit correct script and link tags. It is how hashed assets stay referenced.
**Usage:** "The server reads the manifest to pick the right chunk for the route."
**Related:** content hash, chunk, build output
