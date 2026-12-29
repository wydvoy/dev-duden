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
