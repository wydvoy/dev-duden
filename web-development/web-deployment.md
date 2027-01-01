# Web hosting and deployment

Domains, hosting and putting sites online.

### hosting (web hosting)
**Meaning:** A service that provides the computers, storage and network that keep a website reachable around the clock. Options range from simple file hosting to platforms that build and run your app and servers you manage yourself.
**Usage:** "Where is the client's hosting? I need the login to upload the new version."
**Related:** domain name, shared hosting, static hosting, VPS
**Plain:** Hosting means renting a place on a computer that is always online, so other people can open your website.
**Simple:** If your website is a shop, hosting is the rented space where the shop stands.

### shared hosting
**Meaning:** A cheap hosting plan where many websites share one server and its CPU, memory and software setup. The provider maintains it, but you get limited control, and a busy neighbor can slow your site down.
**Usage:** "We can't run a long-lived Node process on this shared hosting plan, we need something else."
**Related:** hosting, VPS, cPanel, PHP
**Plain:** Many websites live together on one computer to keep the price low.
**Simple:** Like sharing an apartment: rent is cheap, but when a roommate takes a long shower your water turns cold.

### static hosting (GitHub Pages)
**Meaning:** Hosting that delivers ready-made HTML, CSS, JavaScript and images without running your own server code. GitHub Pages does this from a repository. Anything dynamic must happen in the browser or through outside APIs.
**Usage:** "The docs are just built HTML, put them on GitHub Pages."
**Related:** static site generator, CDN, build step, serverless function
**Plain:** The host only hands out finished files, the same for everyone. It doesn't calculate anything for each visitor.
**Simple:** A rack of printed leaflets: anyone can take one, but nobody writes a personal one for you on the spot.

### domain name
**Meaning:** The readable address of a website, such as example.com. You register it for a period and renew it, and its DNS records point it to your host. Owning the name and hosting the site are separate things.
**Usage:** "We bought the domain name, now point it at the hosting provider."
**Related:** DNS, domain registrar, subdomain, top-level domain
**Plain:** It is the name people type to visit a website. You rent it, usually year by year.
**Simple:** A contact name in your phone: you tap the name, and the phone knows which number to dial.

### domain registrar
**Meaning:** A company accredited or authorized to register domain names for customers. There you buy and renew a domain, set its nameservers or DNS records and start a transfer. It doesn't have to be the company that hosts the website.
**Usage:** "Turn on auto-renew at the registrar so the domain doesn't expire."
**Related:** domain name, nameserver, DNS, domain transfer
**Plain:** This is the shop where you buy a website name and pay to keep it.
**Simple:** Like the office where you register a license plate: it records that the number is yours, but it doesn't drive the car.

### DNS settings for a website
**Meaning:** The records that connect a domain to its services, such as A or AAAA records pointing to a server's IP address, CNAME records pointing to another name and MX records for email. Changes can take a while to show because answers are cached.
**Usage:** "Add the CNAME for www in the DNS settings, but leave the MX records alone or email stops."
**Related:** A record, CNAME, TTL, nameserver
**Plain:** DNS (Domain Name System) settings tell the internet which computer belongs to your website name.
**Simple:** Like updating your forwarding address after a move. For a while, some senders still use the old one.

### subdomain
**Meaning:** A name in front of the main domain, such as blog.example.com or staging.example.com. It gets its own DNS record and can point to a different app or host, and browsers treat it as a separate origin.
**Usage:** "Put the app on a subdomain and keep the marketing site on the root domain."
**Related:** domain name, CNAME, wildcard certificate, origin
**Plain:** It is an extra section of your web address placed before the main name, often used for a separate part of a site.
**Simple:** One street address with several labeled doorbells, such as shop and office, each leading somewhere else.

### www and non-www
**Meaning:** The address with and without www are two different hostnames that both need DNS records and a certificate. Pick one as the main version and permanently redirect the other, so search engines and cookies don't treat them as two sites.
**Usage:** "Logins get lost when people switch between www and non-www, add a 301 to one of them."
**Related:** redirect, canonical URL, cookie, DNS
**Plain:** The same website can be typed with or without "www" in front. Both should work and lead to one single version.
**Simple:** A building with two entrances, where a sign at one sends everyone round to the reception at the other.

### nameserver
**Meaning:** A server that holds and answers the DNS records for a domain. The registrar stores which nameservers are responsible, so changing them moves control of all records to another provider. Copy existing records before switching.
**Usage:** "We switched nameservers and forgot the MX records, so email is down."
**Related:** DNS, domain registrar, DNS record, propagation
**Plain:** A nameserver is the computer that tells others where your website and email can be found.
**Simple:** The information desk that knows which room everyone sits in. Replace the desk, and the new one needs the full room list.

### SSL certificate for a website (Let's Encrypt)
**Meaning:** A file proving control of a domain that lets browsers set up an encrypted HTTPS connection. Let's Encrypt issues them free and automatically, and they must be renewed regularly. The technology today is TLS, although people still say SSL.
**Usage:** "The certificate expired over the weekend because the renewal job wasn't running."
**Related:** HTTPS, TLS, certificate authority, auto-renewal
**Plain:** It is what lets a website use a secure, encrypted connection, shown by HTTPS in the address.
**Simple:** An ID card for your website that every visitor's browser checks and that has to be renewed.

### deployment (deploying a website)
**Meaning:** Getting a new version of a site or web app onto the servers that visitors use: building it, uploading the result or an image, running database migrations and switching traffic. It is often automated so that pushing to a branch triggers it.
**Usage:** "The fix is merged, the deployment takes a few minutes and then it's live."
**Related:** build step, CI/CD, rollback, production
**Plain:** Deploying means putting the latest version of a website online so that visitors get it.
**Simple:** A shop swaps its window display: the new one was prepared in the back, and now passers-by can see it.

### going live (launch)
**Meaning:** Making a website publicly available for the first time or after a relaunch. Teams check domain, HTTPS, redirects, forms, emails, analytics, backups, legal pages and search engine settings, and stay ready to fix problems right after.
**Usage:** "Before we go live, remove the noindex tag, or search engines will leave out the whole site."
**Related:** deployment, DNS, noindex, checklist
**Plain:** Going live is the moment a website opens to the public.
**Simple:** A café's opening day: lights on, cash register tested, door unlocked and everyone watching for the first problem.

### staging site
**Meaning:** A copy of the website set up as much like production as possible, used to test changes before release. It uses test data and payment test modes, and is usually password protected and hidden from search engines.
**Usage:** "Put it on staging first so the client can click through the new checkout."
**Related:** production site, preview deployment, test data, environment variables
**Plain:** It is a private practice version of a website where changes are tried out before the public sees them.
**Simple:** A dress rehearsal with costumes and lights but no audience.

### production site
**Meaning:** The live version of a website that real visitors use, with real data and real payments. Changes reach it through a controlled release, and it gets monitoring and backups. Developers call it prod.
**Usage:** "Never try the delete script on the production site first, use staging."
**Related:** staging site, deployment, monitoring, backup
**Plain:** This is the real website that the public uses, not a test copy.
**Simple:** The actual performance in front of a paying audience, where everyone sees the mistakes.

### build failed on deploy
**Meaning:** The hosting platform couldn't turn your code into a runnable site, so the new version was not published. Typical causes are a missing dependency, a type error, a different runtime version or a missing variable. The build log names the first real error.
**Usage:** "Deploy failed again, scroll up in the build log, the last line only says exit code 1."
**Related:** build log, dependencies, Node.js version, CI/CD
**Plain:** The host tried to assemble the website from the code and couldn't. A written record says what went wrong.
**Simple:** A flat-pack shelf that can't be assembled because a part is missing. The old shelf stays standing meanwhile.

### it works locally but not in production
**Meaning:** A bug that appears only on the live site because something differs from your machine: environment variables, runtime versions, file name casing, database contents, HTTPS and cookie settings or the production build itself. Compare those and read the server logs.
**Usage:** "It works locally but not in production, and it turns out the file is Logo.png while the import says logo.png."
**Related:** environment variables, case sensitivity, production build, logs
**Plain:** The website behaves on the developer's computer but breaks once it is online, because the two setups differ.
**Simple:** A cake recipe that works in your oven and burns in a friend's, because theirs runs hotter.

### environment variables on a host
**Meaning:** Settings and secrets such as database URLs and API keys, entered in the hosting dashboard instead of the code. Changes usually need a redeploy or restart, and values that a frontend build embeds are visible to every visitor.
**Usage:** "You added the API key to your local .env, but did you also set it on the host?"
**Related:** .env file, secrets, build time, configuration
**Plain:** These are settings, including passwords, that you type into the hosting service so they don't have to be written into the program.
**Simple:** The alarm code is told to staff at each branch, not printed in the company handbook.

### rollback (redeploy previous version)
**Meaning:** Returning a website to its last working release, often by activating or redeploying an earlier build. It restores code quickly but not data, so database migrations should stay compatible with the previous version.
**Usage:** "Checkout is broken, roll back to the previous deploy and we'll debug afterwards."
**Related:** deployment, atomic deploy, database migration, release
**Plain:** If a new version of a website causes trouble, you switch back to the one that worked.
**Simple:** The new menu confuses every guest, so you hand out the old menus again. Meals already eaten stay eaten.

### atomic deploy
**Meaning:** A deployment where the new version is prepared completely on the side and then switched on in one step. Visitors get either the old files or the new ones, never a half-uploaded mix, and switching back is just as quick.
**Usage:** "With atomic deploys nobody sees new HTML pointing at CSS that hasn't uploaded yet."
**Related:** deployment, rollback, immutable build, blue-green deployment
**Plain:** The whole new website appears at once instead of file by file.
**Simple:** Stagehands build the next set behind the curtain, then the curtain opens on the finished scene.

### SPA fallback (rewrite to index.html)
**Meaning:** A host rule that serves index.html for paths that match no file, so a single-page app can handle the route in the browser. Without it, reloading or sharing a deep link returns a 404.
**Usage:** "The settings page 404s on refresh, we forgot the SPA fallback on the host."
**Related:** single-page application, client-side routing, rewrite rule, 404
**Plain:** An SPA (single-page application) is really one page that changes its content. This rule makes sure that page loads for any of its addresses.
**Simple:** Every visitor to a building goes through the same front desk, which then sends them to the room they asked for.

### redirect rule (_redirects file)
**Meaning:** A host setting that answers a request for one address with an HTTP redirect to another, so old links keep working. Some static hosts, such as Netlify, read these rules from a _redirects file.
**Usage:** "Add a 301 from /old-blog to /articles in the _redirects file."
**Related:** 301 redirect, rewrite rule, status code, site migration
**Plain:** It automatically sends visitors from an old address to the new one.
**Simple:** A note on the old shop door says "We moved two streets down", and you walk there.

### rewrite rule
**Meaning:** A server or host rule that fetches different content for a requested URL without changing what the browser's address bar shows. It is used for clean URLs, app fallbacks and passing paths to another backend.
**Usage:** "Rewrite /api to the backend service so the frontend can call it on the same domain."
**Related:** redirect rule, reverse proxy, SPA fallback, clean URL
**Plain:** The visitor sees one address, while the server quietly gets the content from somewhere else.
**Simple:** You order cake from the café's menu, and it actually comes from the bakery next door without you leaving your table.

### reverse proxy in front of a web app
**Meaning:** A server such as Nginx, Caddy or Traefik that receives public requests and forwards them to the app behind it. It commonly handles HTTPS, compression, static files and load balancing, and passes the visitor's address in headers.
**Usage:** "The app sees every visitor as 127.0.0.1, configure it to trust the forwarded headers from the proxy."
**Related:** Nginx, TLS termination, load balancer, X-Forwarded-For
**Plain:** It is a go-between that takes visitors' requests and hands them to the actual website program.
**Simple:** A receptionist takes every call and connects it to the right colleague, who never gives out a direct number.

### edge deployment (deploy to the edge)
**Meaning:** Running parts of a web app in many locations close to visitors instead of one central server, usually as small functions on a CDN network. It cuts network delay, but runtimes are limited and a faraway database can cancel the gain.
**Usage:** "Do the redirect and country check at the edge, but keep the heavy queries next to the database."
**Related:** CDN, edge function, latency, region selection
**Plain:** Copies of your website's code run in many places around the world, so each visitor is answered from nearby.
**Simple:** A branch on every corner is quick to reach, unless it has to phone head office for every single cup.

### region selection
**Meaning:** Choosing the data center location where a web app and its database run. Keep both in the same region so queries stay fast, and near most users. Legal rules about where personal data is stored can also decide it.
**Usage:** "The page takes seconds because the app is in the US and the database is in Frankfurt."
**Related:** latency, data residency, edge deployment, CDN
**Plain:** You pick where in the world the computers running your website stand.
**Simple:** A kitchen with its pantry across the ocean would wait forever for every ingredient.

### serverless cold start
**Meaning:** The extra delay when a serverless function gets a request and no instance is ready, so the platform must start one and load your code. Small bundles, little startup work and keeping instances warm reduce it.
**Usage:** "The first request after a quiet night takes two seconds, that's a cold start."
**Related:** serverless function, latency, bundle size, warm instance
**Plain:** A program that sleeps when unused needs a moment to wake up for the first visitor.
**Simple:** An old car on a winter morning takes a while to start. Once running, it responds right away.

### always-on server and serverless
**Meaning:** An always-on server is a process that runs continuously and suits WebSockets, background jobs and in-memory state. Serverless code runs only when events arrive, scales automatically and is billed by use, but has time limits and keeps no reliable state.
**Usage:** "The chat needs open connections, so that part goes on an always-on server, not serverless."
**Related:** serverless function, cold start, WebSocket, autoscaling
**Plain:** One kind of hosting keeps your program running all the time. The other starts it only when someone needs it.
**Simple:** Owning a car that waits in your driveway versus calling a taxi each time you need a ride.

### sleeping app (free plan spin-down)
**Meaning:** Some free or cheap hosting plans stop an app after a period without traffic and start it again on the next request. That visitor waits noticeably, and timers or background jobs don't run while it sleeps.
**Usage:** "The demo isn't broken, the free instance spun down and needs a moment to wake up."
**Related:** cold start, uptime check, always-on server, hosting plan
**Plain:** The host switches your unused website off to save resources, and the next visitor has to wait while it starts again.
**Simple:** A shop that turns off the lights when empty and needs a minute to reopen when someone knocks.

### FTP upload (SFTP deployment)
**Meaning:** Publishing a site by copying files to the server with a file transfer program. It is simple and still common on classic hosts, but easy to get wrong and hard to undo. Prefer SFTP, which encrypts the transfer, over plain FTP.
**Usage:** "Just upload the changed template over SFTP, and keep a copy of the old file."
**Related:** SFTP, shared hosting, deployment, SSH
**Plain:** FTP (File Transfer Protocol) is a way of copying website files to the host by hand. SFTP is the protected version.
**Simple:** Carrying new pages to the display and swapping them in one by one while customers watch.

### cPanel (Plesk)
**Meaning:** Web-based control panels offered by many classic hosting providers. Through them you manage domains, files, databases, email accounts, certificates and scheduled jobs without using a command line. cPanel and Plesk are separate commercial products.
**Usage:** "Create the database and its user in cPanel, then put the credentials into the site config."
**Related:** shared hosting, control panel, database, cron job
**Plain:** These are websites where you manage your hosting account by clicking buttons.
**Simple:** Like a car's dashboard: you see and operate the important things without opening the hood.

### Dockerizing a web app
**Meaning:** Writing a Dockerfile that packs a web app with its runtime and dependencies into a container image, so it runs the same on a laptop and a server. Configuration comes in through environment variables, and lasting data lives outside the container.
**Usage:** "Let's dockerize the app so the new hire doesn't have to install the right Node version by hand."
**Related:** Dockerfile, container image, multi-stage build, volume
**Plain:** The website program is packed together with everything it needs, so it runs the same way on any suitable computer.
**Simple:** Moving a fish together with its tank and water instead of hoping the new house has the right kind.

### Cloudflare (proxy and DNS)
**Meaning:** A service often placed in front of websites. It can host the domain's DNS and, with proxying on, routes visitors through its network, adding caching, HTTPS, firewall rules and protection against traffic floods. The origin server stays behind it.
**Usage:** "Still seeing the old stylesheet? Purge the Cloudflare cache."
**Related:** CDN, DNS, reverse proxy, DDoS protection
**Plain:** Cloudflare is a company whose service stands between visitors and your website to make it faster and safer.
**Simple:** A doorman with a stack of your most requested flyers who hands them out and keeps troublemakers from your desk.

### feature flag in a web app
**Meaning:** A switch read at runtime that turns a feature on or off without a new deploy, for everyone, chosen users or a share of visitors. Decide it on the server for anything sensitive, and remove old flags.
**Usage:** "Ship the new search behind a flag and enable it for the team first."
**Related:** gradual rollout, A/B test, kill switch, configuration
**Plain:** A new function can be included in the website but switched on only for some people.
**Simple:** A new museum room that is already built but opened only to members until everyone is happy with it.

### version skew (old client, new server)
**Meaning:** After a deploy, tabs opened earlier still run the old JavaScript while the server already has the new version. API changes or removed files can then break them. Keep APIs backward compatible, keep old assets for a while or prompt a reload.
**Usage:** "The errors are from tabs left open since yesterday, it's version skew with the renamed field."
**Related:** ChunkLoadError, backward compatibility, cache busting, deployment
**Plain:** Some visitors still have yesterday's version of the site open while the server has moved on, and the two misunderstand each other.
**Simple:** A customer orders from last week's printed menu, and the kitchen no longer knows the dish.

### ChunkLoadError
**Meaning:** A JavaScript error, known from webpack builds, when a lazily loaded piece of the app can't be fetched. It often happens after a deploy removed the old hashed files an open tab still expects. Keep old assets or reload the page.
**Usage:** "We get a spike of ChunkLoadError after every release, let's catch it and reload once."
**Related:** code splitting, lazy loading, version skew, content hash
**Plain:** The website tries to fetch another part of itself and that part is no longer there.
**Simple:** You go back for volume two of a story, but the shelf now only holds a new edition.

### error tracking (Sentry for web apps)
**Meaning:** A tool that collects errors from visitors' browsers and from the server, groups identical ones and shows stack traces, browser and release. Source maps make minified code readable. Filter out personal data before sending. Sentry is a common choice.
**Usage:** "Sentry shows the crash only on iOS Safari, and the source map points to the date formatting."
**Related:** source map, stack trace, monitoring, release
**Plain:** It automatically reports crashes that happen to visitors, so developers hear about them without waiting for complaints.
**Simple:** A smoke detector in every room that says where the smoke is, instead of waiting for a neighbor to call.

### uptime check for a website
**Meaning:** An outside service that requests your site or a health endpoint at regular intervals and alerts you when it fails or responds too slowly. Checking from several places avoids false alarms caused by one network.
**Usage:** "Add an uptime check on the health endpoint so we know before the customer does."
**Related:** health check, monitoring, alerting, status page
**Plain:** A service keeps knocking on your website's door and warns you if nobody answers.
**Simple:** A friend who calls every few minutes and raises the alarm when you stop picking up.

### web analytics (Google Analytics, Plausible)
**Meaning:** Collecting and summarizing how visitors use a site: page views, sources, devices and actions. Google Analytics is feature rich, Plausible is a lightweight, privacy focused alternative. Depending on the setup and law, consent is needed first.
**Usage:** "Analytics says most visitors arrive on mobile, so check the landing page on a phone first."
**Related:** event tracking, page view, cookie consent, conversion rate
**Plain:** It counts who visits a website, where they come from and what they look at.
**Simple:** A shop counting how many people enter, which aisle they walk down and how many buy something.

### event tracking (analytics events)
**Meaning:** Sending a named record to an analytics tool when something happens, such as a signup click or a finished checkout, with a few properties. It shows where users drop off. Agree on names and never send passwords or other sensitive data.
**Usage:** "Fire a checkout_started event so we can see how many people never reach payment."
**Related:** web analytics, conversion funnel, data layer, consent
**Plain:** The website notes down particular actions, like pressing a button, to learn what people actually do.
**Simple:** A fitness app logging each finished exercise, so you can see where your routine usually stops.

### tracking pixel
**Meaning:** A tiny, often invisible image or script in a page or email that makes the browser or mail app contact a server, which records the visit. Ad and analytics services use it. Ad blockers and mail privacy features can stop or distort it.
**Usage:** "Marketing wants the ad network's pixel on the thank-you page, but only after consent."
**Related:** web analytics, cookie consent, ad blocker, third-party script
**Plain:** It is a hidden item on a page or in an email that tells a company you looked at it.
**Simple:** A hidden bell on a letter that rings at the sender's house when you open it.

### tag manager (Google Tag Manager)
**Meaning:** A tool that loads tracking and marketing scripts through one snippet, configured in a web interface, so they can be changed without a deploy. It also lets others add code to your site, so limit access and watch performance.
**Usage:** "Someone added three scripts through the tag manager and the page got noticeably slower."
**Related:** third-party script, data layer, web analytics, consent
**Plain:** It is a control panel for adding measuring and advertising tools to a website without asking a developer each time.
**Simple:** A power strip: new devices plug in without calling the electrician, including ones nobody should have plugged in.

### ad blocker
**Meaning:** A browser extension or built-in feature that blocks requests and hides page elements matching filter lists. Web developers notice it when analytics, consent banners or elements with ad-like names fail to load, so pages must work without them.
**Usage:** "The share buttons are missing only for me, my ad blocker hides that class name."
**Related:** tracking pixel, content blocker, filter list, web analytics
**Plain:** It is a tool that stops advertisements and tracking from loading while you browse.
**Simple:** A helper who throws out your junk mail, and now and then a real letter that looks like it.

### privacy policy and legal notice
**Meaning:** Pages telling visitors how their data is handled and who runs the site. A privacy policy is required where personal data is processed, and some countries, such as Germany, also require a legal notice (Impressum). Link them from every page.
**Usage:** "We can't launch without the privacy policy, and it has to mention the new analytics tool."
**Related:** GDPR, cookie consent, footer, terms of service
**Plain:** These pages say who is behind a website and what it does with your information.
**Simple:** The sign at a shop entrance naming the owner and warning that cameras are recording.

### GDPR for websites
**Meaning:** The EU's General Data Protection Regulation applied to a website: have a legal basis for processing visitors' personal data, collect only what's needed, inform them and honor requests to access or delete it. It also covers many non-EU sites serving people in the EU.
**Usage:** "Under GDPR we need a way to delete a user's account and data when they ask."
**Related:** personal data, consent, privacy policy, data processing agreement
**Plain:** GDPR is a European law that protects people's information. Websites must say what they collect and why, and let people see or remove it.
**Simple:** A gym may keep your details for your membership, but must show them on request and not pass them around as it likes.

### website backup
**Meaning:** A separate copy of everything needed to rebuild a site: database, uploaded files and configuration, with code usually in version control. Keep copies away from the main server, automate them and test that restoring works.
**Usage:** "The host takes nightly backups, but has anyone ever tried restoring one?"
**Related:** database dump, restore, version control, rollback
**Plain:** It is a spare copy of the website, so it can be brought back if something is lost or broken.
**Simple:** Keeping a spare house key at a friend's place, and checking once that it still fits.

### site migration
**Meaning:** Moving a website to a new host, domain, CMS or URL structure. It involves copying data and files, lowering the DNS TTL, setting redirects for changed addresses, testing and watching errors and search traffic afterwards.
**Usage:** "Map every old URL to a new one before the migration, or we'll lose our search rankings."
**Related:** 301 redirect, DNS, website backup, downtime
**Plain:** The website moves to a new home or system, and visitors should still find everything.
**Simple:** A shop relocating: pack the stock, move it and put a sign on the old door pointing to the new one.

### local HTTPS (mkcert)
**Meaning:** Running your development site over HTTPS on your own machine. mkcert creates a local certificate authority, adds it to your system's trust store and issues certificates for localhost. Use it for development only and never share that authority's private key.
**Usage:** "Secure cookies behave differently on plain HTTP, so set up mkcert for the dev server."
**Related:** HTTPS, certificate authority, secure context, dev server
**Plain:** It gives the website on your own computer a secure connection your browser accepts, just for testing.
**Simple:** A badge you print yourself that only your own front door recognizes.

### sharing localhost (ngrok)
**Meaning:** Using a tunnel service such as ngrok to give a local development server a temporary public address, for showing work or receiving webhooks. Anyone with the address may reach it, so don't expose sensitive data and close it afterwards.
**Usage:** "Start a tunnel with ngrok so the payment provider can send test webhooks to my laptop."
**Related:** tunnel, webhook, localhost, dev server
**Plain:** It lets other people open a website that is still running only on your computer.
**Simple:** Opening a temporary window from your kitchen to the street so a friend can peek at the cake you're still decorating.

### bandwidth bill (egress overage)
**Meaning:** Extra charges when a site sends out more data than the hosting plan includes. Large images and videos, bots or a suddenly popular post can cause it. Caching, a CDN, compression and spending alerts help.
**Usage:** "That unoptimized hero video blew through our bandwidth, check the bill."
**Related:** egress, CDN, caching, page weight
**Plain:** Hosts often charge more when visitors download more than your plan covers. Egress means data leaving the host.
**Simple:** A phone plan with limited data: one month of heavy video and the extra shows up on the bill.
