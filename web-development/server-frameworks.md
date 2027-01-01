# Server frameworks

Frameworks and platforms for building and hosting web backends.

### web framework (server-side framework)
**Meaning:** A library and set of conventions that handle the repeated parts of web apps, such as routing, request parsing, templates, validation and security defaults. Your code fills in the handlers, and the framework calls them.
**Usage:** "Pick one web framework with built-in auth instead of assembling ten packages."
**Related:** HTTP middleware, URL routing, MVC, ORM
**Plain:** A ready-made base for building websites, so common parts need not be written again.
**Simple:** A furnished kitchen: you still cook, but the stove and sink are already there.

### HTTP middleware (request middleware)
**Meaning:** A function that sits between the incoming request and the route handler and can inspect, change or stop either request or response. Logging, authentication and compression are typical uses, and the order of registration matters.
**Usage:** "The auth middleware has to run before the rate limiter if limits are per user."
**Related:** route handler, Express, web framework, API gateway
**Plain:** A step every web request passes through before it reaches the code that answers it.
**Simple:** Airport checks: ticket, then security, then passport, and each can stop you.

### Django
**Meaning:** A Python web framework with batteries included: ORM, migrations, admin site, forms, authentication and templates. It suits data-heavy applications that benefit from strong conventions.
**Usage:** "Use Django, the client needs an admin area by Friday."
**Related:** Flask, FastAPI, MVC, ORM migrations
**Plain:** A complete toolkit for building websites in the Python language.
**Simple:** A flat rented with furniture, dishes and curtains included.

### Flask
**Meaning:** A small Python web framework that provides routing, requests and templates and leaves databases, forms and authentication to extensions. It is quick to start, but larger apps must set their own structure.
**Usage:** "A Flask app with two routes is plenty for this webhook."
**Related:** Django, FastAPI, WSGI / ASGI, HTTP middleware
**Plain:** A light toolkit for small websites and services in Python.
**Simple:** A camping stove: boils water in minutes, but it isn't a full kitchen.

### FastAPI
**Meaning:** A Python framework for APIs that uses type hints to validate input, serialize output and generate OpenAPI documentation automatically. It runs on ASGI and supports async handlers, which blocking calls can still stall.
**Usage:** "Declare the request model in FastAPI and you get validation and docs for free."
**Related:** OpenAPI, WSGI / ASGI, Flask, runtime schema validation
**Plain:** A Python toolkit for building services that other programs talk to, with checks and manuals generated for you.
**Simple:** A form that rejects wrong entries and prints its own instructions.

### Ruby on Rails (Rails)
**Meaning:** A full-stack Ruby web framework built around MVC, the Active Record ORM and convention over configuration. It made generators, migrations and rapid scaffolding popular and remains a common choice for small product teams.
**Usage:** "Rails gives us auth, jobs and mail with one team of three."
**Related:** convention over configuration, MVC, Django, Laravel
**Plain:** A toolkit for building complete web apps quickly in the Ruby language.
**Simple:** A train on tracks: fast and easy as long as you go where the rails go.

### Laravel
**Meaning:** A full-stack PHP web framework with routing, the Eloquent ORM, queues, authentication and Blade templates. It is a widely used modern way to build PHP applications.
**Usage:** "Put the PDF export on a Laravel queue so the page returns at once."
**Related:** Ruby on Rails, Django, async job, template engine
**Plain:** A toolkit for building complete web apps in the PHP language.
**Simple:** A tool belt where hammer, tape and screws already have their loops.

### Spring Boot
**Meaning:** A Java framework that packages the Spring ecosystem with auto-configuration, starter dependencies and an embedded web server. It is common in enterprise backends; the convenience can make it hard to see where a behavior comes from.
**Usage:** "Spring Boot picked up the database driver from the classpath and configured the pool itself."
**Related:** dependency injection container, inversion of control, ASP.NET Core, application server
**Plain:** A toolkit for building company-grade server programs in Java with little setup.
**Simple:** A coffee machine that sets itself up once it sees which capsule you put in.

### ASP.NET Core
**Meaning:** Microsoft's cross-platform, open source web framework for .NET, used for APIs, server-rendered pages and real-time apps. It has built-in dependency injection and a middleware pipeline.
**Usage:** "Build the service with ASP.NET Core and run it in a Linux container."
**Related:** Spring Boot, HTTP middleware, dependency injection container, web framework
**Plain:** Microsoft's toolkit for building websites and online services.
**Simple:** A modular office system: the same rails hold a desk, a shelf or a lamp.

### NestJS (Nest)
**Meaning:** A TypeScript framework for Node.js servers with modules, controllers, decorators and dependency injection, running on Express or Fastify. The structure helps larger teams but feels heavy for small services.
**Usage:** "NestJS makes sense with twelve developers, for two endpoints it doesn't."
**Related:** Express, Fastify, dependency injection container, Node.js
**Plain:** A structured toolkit for building server programs in TypeScript.
**Simple:** A filing system with labelled drawers: great for an office, too much for three letters.

### Fastify
**Meaning:** A Node.js web framework focused on low overhead, with a plugin system and JSON Schema based validation and serialization. It is a common alternative to Express.
**Usage:** "Fastify already validates the body from the schema, remove the manual checks."
**Related:** Express, NestJS, JSON schema, Hono
**Plain:** A quick, light toolkit for building servers in JavaScript.
**Simple:** A courier who weighs and stamps parcels while walking.

### Hono
**Meaning:** A small web framework for JavaScript and TypeScript built on web-standard Request and Response objects. The same app can run on Node.js, Bun, Deno and edge platforms.
**Usage:** "Write the API in Hono so we can move it from Node to the edge later."
**Related:** Express, edge function, Deno / Bun, tRPC
**Plain:** A tiny server toolkit that works in many different hosting places.
**Simple:** A travel plug that fits sockets in every country.

### frontend cloud (Vercel, Netlify)
**Meaning:** A hosting platform that builds a web project from its Git repository and serves it through a CDN with serverless or edge functions and a preview for every pull request. It saves operations work, while usage-based pricing and platform features need watching.
**Usage:** "The frontend cloud is fine for now, but set a spending limit before the launch."
**Related:** preview deployment, edge function, CDN, vendor lock-in
**Plain:** A service that takes your website's code and puts it online for you after every change.
**Simple:** A print shop that reprints your brochure each time you edit the text.

### preview deployment (deploy preview)
**Meaning:** A temporary, fully working copy of a site or app created for a branch or pull request at its own URL. Reviewers see the change running before merge; it must not point at production data by accident.
**Usage:** "Check the preview deployment on your phone before you approve."
**Related:** frontend cloud, staging environment, pull request, feature branch
**Plain:** A private trial version of a website that shows a change before everyone gets it.
**Simple:** Trying on the altered jacket before the tailor makes the final cut.

### Supabase
**Meaning:** An open source backend platform built around PostgreSQL that adds authentication, file storage, realtime updates and generated APIs. Since browsers can query the database API directly, row-level security policies must be set on exposed tables.
**Usage:** "Turn on row-level security in Supabase before the public key ships in the frontend."
**Related:** BaaS, row-level security, Firebase, PostgreSQL
**Plain:** A ready-made back end for apps with a database, logins and file storage.
**Simple:** A serviced office: desks, reception and post are there, you just bring your team.

### WordPress
**Meaning:** An open source content management system written in PHP, extended with themes and plugins and used by a large share of websites. Outdated plugins are its most common security problem.
**Usage:** "It's a WordPress site, so check the plugin list before the theme."
**Related:** CMS, headless CMS, no-code and low-code, web framework
**Plain:** Popular free software for running a website or blog without programming.
**Simple:** A house you can keep extending with ready-made rooms from hundreds of builders.

### Symfony
**Meaning:** A PHP web framework built from reusable components for routing, forms, console commands and more. Its components are also used inside other projects, including Laravel.
**Usage:** "Add a Symfony console command for the nightly import."
**Related:** Composer (Packagist), dependency injection, Twig, Doctrine
**Plain:** A large toolkit for building websites in the PHP language, made of parts you can also use separately.
**Simple:** A construction kit whose pieces are so standard that other kits borrow them.

### Koa
**Meaning:** A minimal Node.js web framework from the team behind Express. Its middleware uses async functions that can run code both before and after the rest of the chain, and routing comes from add-ons.
**Usage:** "In Koa, await next() and then log the response time."
**Related:** Express, Node.js, middleware
**Plain:** A very small base for building web servers with JavaScript, where you add the pieces you want.
**Simple:** A bare workbench: sturdy and simple, and you bring your own tools.

### AdonisJS
**Meaning:** A TypeScript-first Node.js framework with routing, an ORM, authentication, validation and a command line tool included, in a structured style similar to Laravel.
**Usage:** "We picked AdonisJS so we don't have to glue ten packages together."
**Related:** Node.js, Laravel, ORM, convention over configuration
**Plain:** A complete toolkit for building the server side of a website, with the common parts already included.
**Simple:** A meal kit with all ingredients and a plan, instead of shopping for each item.

### Gin and Echo (Go web frameworks)
**Meaning:** Two lightweight Go frameworks adding fast routing, parameter binding, middleware and error handling conveniences on top of the language's HTTP support, mostly used for APIs.
**Usage:** "Group the admin routes in Gin and attach the auth middleware once."
**Related:** net/http, middleware, REST API
**Plain:** Two popular toolkits that make it easier to write web servers in the Go language.
**Simple:** Two brands of label-reading mail sorters that send each request to the right desk quickly.

### Actix Web and Axum (Rust web frameworks)
**Meaning:** Two Rust frameworks for asynchronous web servers. Actix Web has its own mature ecosystem, while Axum comes from the Tokio project and reuses Tower middleware.
**Usage:** "In Axum, if the extractor types don't match, the handler won't even compile."
**Related:** Tokio, async/await, middleware
**Plain:** Two popular toolkits for building web servers in the Rust language.
**Simple:** Two well-built engines for the same kind of vehicle, each with its own spare parts.

### Phoenix (LiveView)
**Meaning:** An Elixir web framework. With LiveView, the server keeps page state and pushes changes over a persistent connection, giving interactive interfaces with little custom JavaScript.
**Usage:** "The live dashboard is just a LiveView, no separate frontend app."
**Related:** Elixir, WebSocket, server-side rendering, Hotwire (Turbo, Stimulus)
**Plain:** A website toolkit where the server keeps the page up to date while you watch.
**Simple:** A scoreboard run from the control room: you press a button, and only the changed numbers are sent back.

### Blazor
**Meaning:** A .NET framework for building web interfaces with C# and Razor components. Code can run on the server with UI updates sent over a connection, or in the browser through WebAssembly.
**Usage:** "Blazor Server was quick to ship, but every click needs the connection."
**Related:** .NET, WebAssembly, Razor, server-side rendering
**Plain:** Lets developers who use the C# language build interactive websites without writing them mainly in JavaScript.
**Simple:** Cooking a familiar cuisine in a new kitchen without learning a new one first.

### Quarkus and Micronaut
**Meaning:** Two Java frameworks for services that start quickly and use little memory, by doing dependency wiring largely at build time. Both support native executables with GraalVM.
**Usage:** "Cold starts hurt on serverless, that's why this service is on Quarkus."
**Related:** Spring Boot, GraalVM, dependency injection, cold start
**Plain:** Two toolkits that help Java server programs start fast and stay small.
**Simple:** Packing your bag the night before, so in the morning you just grab it and go.

### Sinatra
**Meaning:** A minimal Ruby web framework where you define routes directly with an HTTP verb and path. It suits small services and APIs that don't need all of Rails.
**Usage:** "The webhook receiver is twenty lines of Sinatra."
**Related:** Ruby on Rails, Rack, routing, microservice
**Plain:** A tiny toolkit for making simple web servers in the Ruby language.
**Simple:** A lemonade stand instead of a whole restaurant: a counter, a sign and you're open.

### Django ORM
**Meaning:** Django's built-in layer that maps Python model classes to database tables and builds queries from method calls. It is lazy until results are needed, and careless loops over relations cause many extra queries.
**Usage:** "Add select_related there, the Django ORM is firing one query per row."
**Related:** ORM, N+1 query problem, database migration, Django admin
**Plain:** A Django feature that lets developers work with stored data using Python instead of writing database commands.
**Simple:** An interpreter who turns your plain request into the warehouse's ordering language.

### Django admin
**Meaning:** An automatically generated web interface for viewing and editing the records of registered Django models, with login and permissions. It is meant for trusted staff, not as the public interface.
**Usage:** "Register the model in Django admin so support can fix addresses themselves."
**Related:** Django ORM, CRUD, permissions, back office
**Plain:** A ready-made staff area where trusted people can look at and change the website's data.
**Simple:** The staff-only back room that comes already built with the shop, with shelves for every record.

### Django REST Framework (DRF)
**Meaning:** A toolkit for building web APIs with Django, providing serializers, viewsets, routers, authentication, permissions and a browsable API.
**Usage:** "Write a DRF serializer and the validation comes with it."
**Related:** REST API, serialization, Django ORM, pagination
**Plain:** An add-on that helps a Django website offer its data to other programs in an organized way.
**Simple:** A service hatch added to a shop, with rules for who may order what and how it is wrapped.

### Pydantic (request models)
**Meaning:** A Python library that validates and converts data according to type hints. In frameworks such as FastAPI, request models built with it check incoming bodies and return detailed errors for invalid input.
**Usage:** "Declare a Pydantic model for the body and drop the manual if checks."
**Related:** FastAPI, input validation, type hints, serialization
**Plain:** A checker that makes sure data sent to a Python server has the right fields and kinds of values.
**Simple:** A ticket barrier that reads every ticket, accepts a readable one and explains why another was refused.

### Uvicorn and Gunicorn
**Meaning:** Servers that run Python web applications. Uvicorn is an ASGI server for asynchronous frameworks, and Gunicorn is a process manager and server mainly for WSGI apps that runs several workers.
**Usage:** "Don't use the framework's dev server in production, run it under Gunicorn or Uvicorn."
**Related:** ASGI, WSGI, reverse proxy, worker process
**Plain:** The programs that actually receive web visits and hand them to a Python application.
**Simple:** The front-of-house staff who take orders at the door and pass them to the cooks.

### Eloquent
**Meaning:** Laravel's ORM, where each model class represents a table and objects represent rows, with relationships and query methods. Loading relations inside loops causes extra queries unless they are eager loaded.
**Usage:** "Eager load the comments in Eloquent, that page runs two hundred queries."
**Related:** ORM, Laravel, Active Record (Rails model), N+1 query problem
**Plain:** The part of Laravel that lets developers handle stored data as ordinary objects in their code.
**Simple:** Index cards that stay linked to a filing cabinet: edit a card, save it, and the cabinet updates.

### Artisan (Laravel command line)
**Meaning:** Laravel's command line tool for generating files, running database migrations, clearing caches, working queues and running your own commands.
**Usage:** "Run php artisan migrate after pulling, there's a new table."
**Related:** Laravel, database migration, command-line interface, Composer (Packagist)
**Plain:** A helper you control by typed commands to do routine chores in a Laravel project.
**Simple:** A workshop assistant who fetches blank parts, tidies up and runs errands when you call out the task.

### Composer (Packagist)
**Meaning:** PHP's dependency manager. It installs the libraries listed in composer.json, records exact versions in composer.lock and sets up autoloading. Packagist is its main public package repository.
**Usage:** "Commit composer.lock and run composer install on the server, not update."
**Related:** dependency, lock file, autoloading, Symfony
**Plain:** A tool that fetches the ready-made code a PHP website depends on, from a big public collection.
**Simple:** A shopping service that buys everything on your list from the central market and keeps the receipt.

### Active Record (Rails model)
**Meaning:** The Rails ORM and the pattern behind it: a model class maps to a table and each object to a row, carrying both data and methods to query and save it, plus validations and associations.
**Usage:** "Put the uniqueness constraint in the database too, the Active Record validation can race."
**Related:** ORM, Ruby on Rails, database migration, Eloquent
**Plain:** In Rails, each stored record appears as an object that knows how to save itself.
**Simple:** A form that can file itself: fill it in, tell it to save and it goes into the right drawer.

### Hotwire (Turbo, Stimulus)
**Meaning:** An approach, popular with Rails, where the server sends HTML instead of JSON. Turbo swaps or streams page parts without full reloads, and Stimulus adds small JavaScript behavior to that HTML.
**Usage:** "Wrap the edit form in a Turbo Frame, no custom JavaScript needed."
**Related:** htmx, Phoenix (LiveView), server-side rendering, progressive enhancement
**Plain:** A way to make websites feel quick by sending ready-made page pieces that slot into place.
**Simple:** Replacing one ready-framed picture on the wall instead of shipping paint and asking the visitor to paint it.

### Spring MVC annotations (@RestController)
**Meaning:** Java annotations in Spring that declare web handlers. @RestController marks a class whose return values become the response body, and annotations such as @GetMapping or @PathVariable map requests to methods and parameters.
**Usage:** "It returns the view name as text because the class is a RestController."
**Related:** Spring Boot, routing, REST API, dependency injection
**Plain:** Labels added to Java code that tell the system which code should answer which web request.
**Simple:** Name plates on office desks saying which kind of visitor each one serves.

### Thymeleaf
**Meaning:** A server-side Java template engine, often used with Spring, whose th: attributes sit in ordinary HTML. Templates can still be opened in a browser as static pages for design work.
**Usage:** "Use th:text for the username, th:utext would render it as raw HTML."
**Related:** Spring MVC annotations (@RestController), template engine, XSS
**Plain:** A way for Java websites to fill real data into page designs before sending them.
**Simple:** A mock-up poster with sample text that gets swapped for the real text at printing time.

### convention over configuration
**Meaning:** A framework design principle where sensible defaults based on names and folder locations replace explicit setup, so you configure only what differs. Rails is a well-known example.
**Usage:** "Name the controller properly and it wires itself up, convention over configuration."
**Related:** Active Record (Rails model), file-based routing, boilerplate
**Plain:** If you follow the usual naming and places, things work without extra settings.
**Simple:** In a kitchen where cups always go in the left cupboard, a guest finds one without asking.

### dependency injection (service container)
**Meaning:** A server framework builds the objects a class needs, such as a database client or mailer, and passes them in, often through its constructor. A service container holds the recipes and decides whether each request gets a fresh instance or shares one.
**Usage:** "Register the payment service in the container, then the controller just asks for it and tests can swap in a fake."
**Related:** inversion of control, controller, service provider, mock
**Plain:** A part of the website's server code doesn't create its own helpers. The framework hands them over ready to use, so they are easy to swap.
**Simple:** A dentist doesn't buy tools before each patient. The assistant lays them out, and swapping the brand of drill changes nothing about the job.

### middleware pipeline order
**Meaning:** The sequence in which a server runs the steps around each request, such as logging, authentication and body parsing. A step only sees what earlier steps added, and one that answers early stops the later ones from running.
**Usage:** "The user is always undefined because the permission check is registered before the auth middleware."
**Related:** middleware, authentication, request lifecycle, error-handling middleware
**Plain:** A request passes through several checks one after another. Their order matters, because each one relies on what happened before it.
**Simple:** At an airport you show your ticket before security and board after it. Swap the steps and the checks stop making sense.

### request lifecycle
**Meaning:** All the steps a server takes from receiving an HTTP request to sending the response, such as routing, middleware, validation, the handler and database calls. Frameworks offer hooks at certain points to add your own code.
**Usage:** "Open the transaction early in the request lifecycle and commit it only after the handler succeeds."
**Related:** routing, middleware, route handler, hook
**Plain:** This is the whole path of one visit to the server, from the moment it arrives until the answer goes back.
**Simple:** A parcel at a sorting center gets scanned, sorted, loaded and delivered. Each station does one job on the same parcel.

### error-handling middleware
**Meaning:** A central step that catches errors thrown while handling a request and turns them into a consistent response with a suitable status code. It logs details on the server and hides stack traces from visitors. In Express it takes four arguments and is registered last.
**Usage:** "Don't try/catch in every route, let the error middleware map the not-found error to a 404."
**Related:** middleware, status code, stack trace, logging
**Plain:** One place in the server deals with everything that goes wrong and sends the visitor a polite, uniform answer.
**Simple:** A single safety net under all the acrobats: whoever falls lands in the same one.

### Firebase (Firestore, Firebase Auth)
**Meaning:** Google's hosted backend for apps, used by web apps to get a database (Firestore), sign-in (Firebase Auth), file storage and hosting without running their own server. The browser talks to it directly, so security rules must decide who may read and write.
**Usage:** "Check the Firestore security rules before launch, right now any signed-in user can read every order."
**Related:** backend as a service, security rules, authentication, Supabase
**Plain:** Firebase is a ready-made back end from Google that stores a website's data and handles logins, so a small team doesn't have to build a server.
**Simple:** Instead of building your own storage room, you rent a guarded locker. You still decide who gets a key.

### Row Level Security in Supabase (RLS)
**Meaning:** Postgres policies that decide which rows each user may read or change. Supabase lets the browser query the database through its API, so RLS must be enabled on exposed tables, or anyone with the public key may reach all their data.
**Usage:** "The anon key is in the JavaScript anyway, so turn on RLS and add a policy that only returns the user's own rows."
**Related:** Supabase, policy, Postgres, authorization
**Plain:** These are rules inside the database saying which entries each person may see. They protect data even though the website asks the database directly.
**Simple:** In a shared filing cabinet, every drawer opens only for its owner, no matter who walks up to it.

### Payload, Directus and Ghost (self-hosted CMS)
**Meaning:** Content management systems you can run on your own server. Payload and Directus give developers an admin panel and APIs for custom frontends, Ghost focuses on publishing and newsletters. You control the data, and you also handle updates and backups.
**Usage:** "The editors want their own login, so let's run Directus next to the database and fetch content through its API."
**Related:** headless CMS, admin panel, self-hosting, WordPress
**Plain:** These are programs for writing and managing website content that you install yourself. CMS means content management system.
**Simple:** Like growing your own herbs instead of buying them: everything is yours, and the watering is your job too.

### WordPress plugin and theme
**Meaning:** The two main ways to extend a WordPress site. A theme controls layout and appearance, a plugin adds functions such as forms, caching or a shop. Both run PHP on your server, so outdated or untrustworthy ones are a common way sites get hacked.
**Usage:** "Put that custom post type in a plugin, not in the theme, or it disappears when the client switches designs."
**Related:** WordPress, child theme, hook, PHP
**Plain:** A theme is how a WordPress site looks. A plugin is an add-on that teaches it something new.
**Simple:** On a phone, the wallpaper and style are like the theme, and the apps you install are like plugins.

### WooCommerce
**Meaning:** A free, open source plugin that turns a WordPress site into an online shop with products, cart, checkout and orders. Payment methods, shipping and other features come from extensions, and the shop owner is responsible for hosting and updates.
**Usage:** "The checkout broke after the update, disable the other plugins one by one to find what conflicts with WooCommerce."
**Related:** WordPress, plugin, checkout, payment gateway
**Plain:** WooCommerce is an add-on that lets a WordPress website sell things.
**Simple:** Your blog about homemade candles gets shelves with prices, a basket and a cash register on the same website.

### Shopify (Liquid themes)
**Meaning:** A hosted shop platform that runs the servers, checkout and payments for merchants. Developers customize the storefront with themes written in Liquid, a template language that mixes HTML with tags for products and collections, or build separate frontends against its APIs.
**Usage:** "The sale badge is just an if statement in the Liquid product template, no app needed."
**Related:** template language, storefront, checkout, headless commerce
**Plain:** Shopify is a paid service for running an online shop. You design the look, and the company runs the technical side.
**Simple:** Like renting a stall in a managed market hall: you fill the shelves, the hall handles power, security and the building.

### Drupal and Joomla
**Meaning:** Two long-established open source content management systems written in PHP. Drupal is often chosen for large sites with complex content types and permissions, Joomla for small to mid-sized sites. Developers still meet both when maintaining or migrating sites.
**Usage:** "The old intranet runs on Drupal, so plan a few days just to export the content and user roles."
**Related:** CMS, WordPress, PHP, site migration
**Plain:** These are two older programs for building and editing websites. Many organizations still run their sites on them.
**Simple:** Older but solid office buildings: people still work in them every day, and someone has to maintain them.

### Elementor (page builder)
**Meaning:** A popular WordPress plugin for building pages visually by dragging widgets such as headings, images and buttons. Editors can change layouts without code, at the cost of extra CSS and JavaScript and content that is tied to the builder.
**Usage:** "The page is slow partly because of all the nested Elementor containers, let's flatten the layout."
**Related:** WordPress, drag and drop, theme, page weight
**Plain:** Elementor lets you design web pages by moving blocks around with the mouse instead of writing code.
**Simple:** Like arranging stickers in a scrapbook: you place a picture here and a title there and see the result at once.
