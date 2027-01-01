# Internet and web basics

How the internet and the web work, in basic terms.

### internet
**Meaning:** The worldwide network of separate computer networks that exchange data using the IP family of protocols. The web, email, video calls and many other services run on top of it.
**Usage:** "The app has to work when the internet connection drops for a few seconds."
**Related:** World Wide Web, IP address, TCP/IP model, internet service provider (ISP)
**Plain:** The huge system of connected networks that lets computers all over the world send data to each other.
**Simple:** Like a road system joining every town. Web pages, emails and calls are the different vehicles driving on it.

### World Wide Web (web)
**Meaning:** The system of pages, apps and resources identified by URLs, fetched over HTTP and linked to one another. It is one service on the internet, not the internet itself.
**Usage:** "It's a web app, so there's nothing to install, you just open the link."
**Related:** internet, web browser, HTTP, HTML
**Plain:** All the sites and online apps you reach with a browser. It uses the internet to get to you.
**Simple:** If the internet is the road network, the web is all the shops you can visit along those roads.

### web browser
**Meaning:** A program that requests web resources, turns HTML, CSS and JavaScript into a usable page and runs it in a restricted sandbox. Developers also use its built-in tools to debug and measure sites.
**Usage:** "It renders fine in one browser but the menu is broken in another, test both."
**Related:** rendering engine, developer tools, JavaScript, HTTP
**Plain:** The app you use to visit websites. It fetches the files and draws them as pages you can click.
**Simple:** You type an address, and the browser goes to fetch the page's parts and assembles them on your screen.

### website vs web app
**Meaning:** A website mainly presents content for people to read, while a web app lets them do things, such as editing documents or managing orders, often with accounts and stored data. The line is blurry and many products are both.
**Usage:** "The marketing website can be static, but the dashboard is a real web app."
**Related:** static site, single-page application, frontend, backend
**Plain:** One is mostly for reading, the other is a program you use inside your browser.
**Simple:** A printed menu in a window is like a website. Ordering, paying and changing your order online is a web app.

### server
**Meaning:** A program, or the machine running it, that waits for requests from clients and answers them, for example with a web page, a file or a database result. One computer can run many servers, and your own laptop can be one during development.
**Usage:** "Start the server locally and point the app at it before you test."
**Related:** client, request and response, port, web server
**Plain:** A computer or program whose job is to answer requests from other computers, often all day and night.
**Simple:** When you open a weather app, a distant machine receives the question and sends back today's forecast.

### client
**Meaning:** The program or device that starts the conversation by asking a server for something, such as a browser, a mobile app or a script calling an API. A server can itself be the client of another service.
**Usage:** "Never trust what the client sends, check it again on the server."
**Related:** server, request and response, API, client-side
**Plain:** The side that asks. Your browser or phone app is usually the client, and a distant computer answers it.
**Simple:** You at a ticket counter asking for a seat. The person behind the counter who hands it over is the server.

### frontend (front end, client side)
**Meaning:** The part of an application that users see and interact with, running in a browser or on their device. It handles layout, input and feedback and gets data from the backend through APIs.
**Usage:** "The frontend already hides the button, but the backend still has to block the action."
**Related:** backend, user interface, HTML, API
**Plain:** Everything on screen that you can look at and click. It's the visible half of an app.
**Simple:** The dashboard and steering wheel of a car, which you touch, as opposed to the engine under the hood.

### backend (back end, server side)
**Meaning:** The part of an application that runs on servers, where it stores data, enforces rules and permissions and answers requests from the frontend. Users don't see it directly.
**Usage:** "The price calculation belongs in the backend, otherwise anyone can change it in the browser."
**Related:** frontend, database, API, server
**Plain:** The hidden part of an app that keeps the information and does the important work.
**Simple:** You tap "transfer money" on your phone. The bank's computers check your balance and move it.

### full stack
**Meaning:** Work that covers both the frontend and the backend, usually including the database and some deployment. A full-stack developer can build a feature end to end, though rarely with equal depth in every layer.
**Usage:** "We need someone full stack, the ticket touches the form, the API and the table."
**Related:** frontend, backend, tech stack, database
**Plain:** Being able to build both what users see and the machinery behind it.
**Simple:** Someone who can design a shop window and also set up the stockroom and the till behind it.

### HTTP (Hypertext Transfer Protocol)
**Meaning:** The request and response protocol browsers, apps and APIs use to exchange data on the web. A client sends a method, a path, headers and perhaps a body, and the server replies with a status code, headers and content.
**Usage:** "Log the HTTP request so we can see what the app actually sends."
**Related:** HTTPS, HTTP methods, HTTP status code, HTTP header
**Plain:** The agreed way a browser asks a website for things and the website answers.
**Simple:** A standard order slip: what you want, some notes, and the reply comes back with "done" or "not found" plus the goods.

### HTTPS encryption (HTTP over TLS)
**Meaning:** HTTP sent through TLS (Transport Layer Security), which encrypts the traffic, detects tampering and uses a certificate to check that you reached the server for that domain. It doesn't prove that the site itself is honest.
**Usage:** "Login pages must use HTTPS, otherwise the password crosses the network readable."
**Related:** TLS, certificate, HTTP, man-in-the-middle attack
**Plain:** A protected version of web traffic. Others on the network can't read or change it, and your browser checks who it's talking to.
**Simple:** A sealed envelope instead of a postcard, delivered only after the recipient shows an ID for that address.

### HTTP request and response
**Meaning:** One exchange on the web: the client sends a request naming a method and address, with headers and an optional body, and the server answers with a status code, headers and often content.
**Usage:** "Open the network tab and look at the request and the response for the failing call."
**Related:** HTTP, HTTP status code, HTTP header, request body
**Plain:** The question your browser sends to a website and the answer it gets back.
**Simple:** You ask a shop assistant "do you have size 42?" and get back a yes with the shoes, or a no.

### HTTP methods (GET, POST, PUT, DELETE)
**Meaning:** Verbs that state what a request intends: GET reads, POST submits or creates, PUT replaces and DELETE removes. GET shouldn't change anything, and repeating a PUT or DELETE should leave the same result as doing it once.
**Usage:** "Don't delete records with a GET link, a crawler will happily click every one."
**Related:** REST API, idempotency, CRUD, PATCH request
**Plain:** A word at the start of a web request saying whether you want to fetch, send, replace or remove something.
**Simple:** At a coat check you can ask to see your coat, hand one in, swap it or take it away for good.

### HTTP status code (200, 404, 500)
**Meaning:** A three-digit number in every HTTP response that says how the request went. Codes starting with 2 mean success, 3 redirection, 4 a problem with the request and 5 a failure on the server.
**Usage:** "It returns 200 with an error message inside, send a proper 400 instead."
**Related:** HTTP, HTTP request and response, redirect, error code
**Plain:** A short number a website sends back. 200 means fine, 404 means not found and 500 means the server broke.
**Simple:** A delivery note stamped "delivered", "moved elsewhere", "no such address" or "our van broke down".

### HTTP header
**Meaning:** A name and value pair sent with a request or response that carries information about it, such as the content type, login token or caching rules. It travels alongside the body, not inside it.
**Usage:** "Send the token in the Authorization header, not in the URL."
**Related:** request body, cookie, Content-Type header, caching
**Plain:** Extra notes attached to a web message that explain what it is and how to treat it.
**Simple:** The writing on the outside of a package: who sent it, what's inside and "keep cool".

### request body (payload)
**Meaning:** The data carried inside a request, such as the JSON for a new order or an uploaded file. It follows the headers and is commonly used with POST, PUT and PATCH.
**Usage:** "The body is missing the email field, that's why validation rejects it."
**Related:** HTTP header, JSON, HTTP methods, input validation
**Plain:** The actual content you send to a server, as opposed to the address and the notes about it.
**Simple:** The letter inside the envelope. The address and stamp only get it there.

### URL (web address, link)
**Meaning:** A Uniform Resource Locator, the address of a resource, made of a scheme such as https, a host name and usually a path, sometimes with a port, query string and fragment.
**Usage:** "Paste the full URL from the address bar, including everything after the question mark."
**Related:** domain name, query string, URI, slug
**Plain:** The address you type or click to reach a web page or file.
**Simple:** Like a postal address: the domain is the building, and the path leads you to the floor and the room.

### URI and URN (resource identifier)
**Meaning:** A URI (Uniform Resource Identifier) is any string that identifies a resource. A URL is a URI that also says where and how to get it, while a URN names something persistently without saying where it is, such as an ISBN written as urn:isbn.
**Usage:** "The field accepts any URI, so app links work there too, not only web URLs."
**Related:** URL, namespace, deep link, identifier
**Plain:** A general name for a text label that points out one particular thing. Web addresses are the most familiar kind.
**Simple:** A book's ISBN says which book it is. A shelf number says where to fetch it.

### query string (query parameters)
**Meaning:** The part of a URL after the question mark, holding name=value pairs joined by ampersands, such as ?page=2&sort=price. It often ends up in logs and browser history, so secrets don't belong there.
**Usage:** "Add the filter as a query parameter so people can share the link."
**Related:** URL, URL encoding, HTTP methods, routing
**Plain:** Extra choices tacked onto the end of a web address, such as a search word or page number.
**Simple:** Asking for a catalog "page 2, sorted by price" right in the address you request.

### domain name
**Meaning:** A readable name such as example.com that stands for a site or service and is looked up through DNS. You register it for a period through a registrar and have to renew it.
**Usage:** "The domain expired over the weekend, that's why the site and the email are both down."
**Related:** DNS, subdomain, registrar, top-level domain (TLD)
**Plain:** The name of a website, which is easier to remember than the numbers computers use.
**Simple:** A contact's name in your phone. You tap the name and the phone finds the number.

### subdomain
**Meaning:** A name placed in front of a domain, such as docs in docs.example.com, that can point to a different server or app. The domain owner creates it in DNS without registering anything new.
**Usage:** "Put the staging site on its own subdomain."
**Related:** domain name, DNS record, wildcard certificate, staging environment
**Plain:** An extra section of a web address in front of the main name, often used for a separate part of a site.
**Simple:** One company building with separate entrances marked "shop", "help" and "careers".

### DNS (Domain Name System)
**Meaning:** The distributed system that translates names such as example.com into IP addresses and stores other records, for example where mail should go. Answers are cached, so a change can take a while to be seen everywhere.
**Usage:** "We moved the server, but some users still see the old one until DNS caches expire."
**Related:** domain name, IP address, DNS record, time to live (TTL)
**Plain:** The internet's directory that turns website names into the numbers computers use to find each other.
**Simple:** You know a friend's name, and your contacts list supplies the number when you call.

### IP address (IPv4, IPv6)
**Meaning:** A number that identifies a network interface so data can be routed to it. IPv4 addresses have 32 bits, written like 192.168.0.1, and IPv6 addresses have 128 bits, introduced mainly because IPv4 addresses ran short.
**Usage:** "Allow the office IP address, but remember it may change."
**Related:** DNS, port, subnet, network address translation (NAT)
**Plain:** IP means Internet Protocol. The address is a number that tells the network where to send data for your device.
**Simple:** A house number for a computer, so the mail carrier of the network knows where to drop things.

### port (port number)
**Meaning:** A number from 0 to 65535 that, together with an IP address, picks out which program on a machine should receive network data. Common services have usual numbers, such as 443 for HTTPS.
**Usage:** "Port 3000 is already in use, start the dev server on 3001."
**Related:** IP address, socket, firewall, localhost
**Plain:** A numbered door on a computer. Each network program listens at its own door.
**Simple:** The IP address gets you to the apartment block, and the port number tells you which flat to ring.

### localhost (127.0.0.1)
**Meaning:** The name a computer uses for itself on the network, normally resolving to 127.0.0.1 or ::1 in IPv6. Developers run servers there to test before anyone else can reach them.
**Usage:** "It works on localhost, but the phone can't open it because localhost means the phone itself there."
**Related:** IP address, port, development server, loopback interface
**Plain:** "This computer here." Opening localhost shows a program running on your own machine, not on the internet.
**Simple:** Leaving a note addressed to yourself that never goes out of the house.

### LAN and WAN
**Meaning:** A LAN (local area network) connects devices in one place, such as a home or office. A WAN (wide area network) spans long distances and links such networks, with the internet as the largest example.
**Usage:** "The printer is only reachable on the LAN, not from outside."
**Related:** router, network, VPN, subnet
**Plain:** One is the small network in your building, the other is the big one connecting places far apart.
**Simple:** Talking across the living room versus phoning someone in another country.

### network
**Meaning:** Two or more devices connected by cable or radio so they can exchange data under shared protocols. Programs must expect it to be slow, to lose data or to fail completely.
**Usage:** "The request timed out, so check whether it's our code or the network."
**Related:** protocol, router, latency, internet
**Plain:** Computers and other devices linked together so they can send information to one another.
**Simple:** Your phone, laptop and TV at home sharing files and one internet connection.

### protocol
**Meaning:** An agreed set of rules for how two sides communicate, covering message format, order and what to do on errors. HTTP, TCP and Bluetooth are examples.
**Usage:** "Both ends have to speak the same protocol version or the handshake fails."
**Related:** HTTP, TCP, handshake, open standard
**Plain:** The agreed rules that let two devices or programs understand each other.
**Simple:** On a walkie-talkie you say "over" when you finish, so both people know whose turn it is.

### TCP (Transmission Control Protocol)
**Meaning:** A connection-based protocol that delivers a stream of bytes completely and in order, resending what gets lost and slowing down when the network is congested. Web traffic, email and database connections commonly use it.
**Usage:** "TCP keeps the bytes in order, but it doesn't keep your message boundaries, so add a length prefix."
**Related:** UDP, IP address, port, handshake
**Plain:** A way of sending data that makes sure everything arrives and in the right order.
**Simple:** Sending a book page by page with numbered pages, and resending any page the reader says is missing.

### UDP (User Datagram Protocol)
**Meaning:** A protocol that sends independent packets without setting up a connection or guaranteeing arrival or order. Its low overhead suits live voice, games and DNS lookups, where late data is often worthless.
**Usage:** "Send the position updates over UDP, a lost one is replaced by the next anyway."
**Related:** TCP, packet, latency, datagram
**Plain:** A quick way to send data that doesn't check whether it got there.
**Simple:** Shouting the score across a field. If one shout is missed, the next one matters more than repeating it.

### TCP/IP model (OSI layers)
**Meaning:** A way to describe networking as layers that each rely on the one below: link, internet, transport and application in the TCP/IP model. The OSI (Open Systems Interconnection) model uses seven, and people still say "layer 4" or "layer 7" after it.
**Usage:** "It's a layer 7 load balancer, so it can route by URL path."
**Related:** TCP, IP address, protocol, load balancer
**Plain:** A map that splits networking into levels, from the cable or radio at the bottom to the apps at the top.
**Simple:** Sending a gift: you wrap it, box it, address it and hand it to a truck, and each step ignores the others' details.

### packet
**Meaning:** A small unit of data sent over a network, made of a header with addressing information and a payload. Large messages are split into many packets that can be lost, delayed or reordered on the way.
**Usage:** "We're seeing packet loss on the Wi-Fi, that explains the stutter."
**Related:** TCP, UDP, latency, datagram
**Plain:** Data travels in small chunks, each labeled with where it's going, and is put back together at the other end.
**Simple:** Moving a big puzzle by mailing it in many small numbered envelopes.

### socket
**Meaning:** The object a program opens to send and receive data over a network, usually tied to an address and port. A server listens on one socket and gets a new one for each accepted TCP connection.
**Usage:** "The socket is never closed, so connections pile up until the server stops accepting new ones."
**Related:** port, TCP, WebSocket, file descriptor
**Plain:** A program's plug into the network, through which data goes in and comes out.
**Simple:** A phone handset: pick it up, connect to a number, talk and listen, then hang up.

### router
**Meaning:** A device that forwards packets between networks by choosing the next hop from their destination address. A home router usually also provides Wi-Fi, hands out local addresses and translates them to one public address.
**Usage:** "Restart the router, the laptop sees the Wi-Fi but gets no internet."
**Related:** IP address, LAN and WAN, network address translation (NAT), firewall
**Plain:** The box that connects your home network to the internet and sends data where it should go.
**Simple:** A sorting point that looks at each parcel's address and passes it along the next stretch of road.

### firewall
**Meaning:** Software or hardware that allows or blocks network traffic according to rules about addresses, ports and protocols. A common default is to refuse incoming connections unless a rule permits them.
**Usage:** "The service is running, but the firewall doesn't allow port 5432 from your machine."
**Related:** port, IP address, network rule, VPN
**Plain:** A gatekeeper for network connections that only lets through what the rules allow.
**Simple:** A building receptionist with a visitor list who turns away anyone not on it.

### proxy
**Meaning:** A server that makes requests on behalf of a client, so the destination talks to the proxy instead. Companies use proxies to filter, log or cache outgoing traffic, and developers use them to inspect requests.
**Usage:** "The package install fails in the office because it doesn't know about the proxy."
**Related:** reverse proxy, firewall, caching, HTTPS
**Plain:** A go-between that passes your requests to websites and brings back the answers.
**Simple:** An assistant who phones the shop for you, so the shop only ever hears the assistant's voice.

### reverse proxy
**Meaning:** A server placed in front of applications that receives incoming requests and passes them to the right one. It often handles TLS, load balancing, caching and rate limits so the apps don't have to.
**Usage:** "The reverse proxy sends /api to the backend and everything else to the static files."
**Related:** proxy, load balancer, web server, TLS termination
**Plain:** A front door for one or more programs on servers. Visitors talk to it, and it hands each request to the right place.
**Simple:** A company switchboard that answers every call and connects you to the right department.

### VPN (virtual private network)
**Meaning:** An encrypted tunnel over a public network that makes a device behave as if it were inside another network. It is used to reach internal company systems and to hide traffic from the local network, though the VPN operator can still see where it goes.
**Usage:** "Connect to the VPN first, the staging database isn't reachable from outside."
**Related:** encryption, firewall, tunneling, LAN and WAN
**Plain:** A protected connection that lets you use a private network from somewhere else.
**Simple:** A private tunnel from your kitchen table into the office, so internal systems treat you as if you sat there.

### bandwidth
**Meaning:** The maximum amount of data a connection or channel can move per unit of time, often given in megabits per second. It is different from latency, which is how long one trip takes.
**Usage:** "We have plenty of bandwidth, the page is slow because it makes fifty round trips."
**Related:** latency, throughput, bitrate, compression
**Plain:** How much data can flow through a connection each second.
**Simple:** A wider pipe carries more water per minute, but it doesn't make the first drop arrive sooner from far away.

### download vs upload
**Meaning:** Downloading moves data from a remote system to yours, and uploading moves it from yours to a remote one. Many home connections are much slower at uploading than downloading.
**Usage:** "The download is fine, but uploading the build takes an hour on my home line."
**Related:** client, server, bandwidth, file transfer
**Plain:** Download means getting something onto your device. Upload means sending something from your device somewhere else.
**Simple:** Borrowing photos from a shared album is downloading. Adding your own holiday pictures to it is uploading.

### ping
**Meaning:** A command that sends a small network message, usually ICMP echo, and reports whether a reply came back and how long the round trip took. Some hosts block it, so silence doesn't always mean a machine is down.
**Usage:** "I can ping the server, so the network is fine and the service itself is probably down."
**Related:** latency, firewall, traceroute, health check
**Plain:** A quick "are you there?" to another computer that also times the answer.
**Simple:** Calling "hello?" into the next room and noticing how quickly someone answers, if anyone does.

### web hosting
**Meaning:** A service that provides the servers, storage and connectivity to keep a website or app reachable online. It ranges from shared plans and static file hosts to virtual servers and managed platforms.
**Usage:** "The site is only static files, so the cheapest hosting tier is enough."
**Related:** domain name, web server, virtual private server (VPS), deployment
**Plain:** Renting space on always-on computers so other people can visit your site.
**Simple:** You rent a stall in a market hall. The hall provides the space, power and open doors, and you bring the goods.

### web server (nginx, Apache)
**Meaning:** A program that listens for HTTP requests and answers them, by serving files or passing requests to an application. nginx and the Apache HTTP Server are widely used examples.
**Usage:** "The web server returns 502 because the app behind it isn't running."
**Related:** reverse proxy, HTTP, static files, port
**Plain:** The software that hands out web pages when browsers ask for them.
**Simple:** A clerk at a counter who takes each request and fetches the page from the shelf or asks a colleague to prepare it.

### CDN (content delivery network)
**Meaning:** A network of servers in many locations that keeps copies of files and serves each visitor from a nearby one. It lowers latency and takes load off the origin server, but cached copies must be updated or expired.
**Usage:** "We deployed the fix, but the CDN still serves the old file, so purge the cache."
**Related:** caching, origin server, latency, cache invalidation
**Plain:** Copies of a website's files are kept around the world so people load them from somewhere close.
**Simple:** A drink is stocked in shops in every town, so nobody drives to the factory to buy a bottle.

### HTML (HyperText Markup Language)
**Meaning:** The markup language that describes the content and structure of web pages with elements such as headings, paragraphs, links and forms. It is not a programming language, and CSS and JavaScript add looks and behavior.
**Usage:** "The HTML is there, it's just hidden by a style rule."
**Related:** CSS, JavaScript, DOM, semantic markup
**Plain:** The text format that tells a browser what is on a page: this is a title, this is a picture, this is a link.
**Simple:** The frame and rooms of a house, before any paint or electricity.

### CSS (Cascading Style Sheets)
**Meaning:** The language that sets how web pages look, including colors, fonts, spacing and layout. Rules select elements, and when several apply, their origin, specificity and order decide which wins.
**Usage:** "Your CSS rule is being overridden by a more specific selector."
**Related:** HTML, selector, specificity, responsive design
**Plain:** The instructions that make a web page look the way it does.
**Simple:** The paint, furniture arrangement and lighting of a house whose walls already stand.

### JavaScript (JS)
**Meaning:** A programming language that every major browser runs to make pages interactive, and that also runs on servers with runtimes such as Node.js. Despite the name, it is a different language from Java.
**Usage:** "The form check is done in JavaScript, but the server checks it again."
**Related:** TypeScript, DOM, Node.js, HTML
**Plain:** The language that makes websites react when you click, type or scroll.
**Simple:** The wiring in a house: press a switch and something happens.

### DOM (Document Object Model)
**Meaning:** The browser's in-memory tree of the objects that make up a page, which scripts can read and change. Changing the tree changes what is shown, without editing the original HTML file.
**Usage:** "The element isn't in the DOM yet when your script runs."
**Related:** HTML, JavaScript, event listener, rendering
**Plain:** The browser's live model of a page, which code can adjust while you look at it.
**Simple:** A family tree of the page: the body holds a list, the list holds items. Add a branch and the screen updates.

### cookie
**Meaning:** A small piece of data a site asks the browser to store and send back with later requests, used for logins, preferences and tracking. Flags such as HttpOnly, Secure and SameSite limit how it can be misused.
**Usage:** "The session cookie expires too early, so people keep getting logged out."
**Related:** session, local storage, HTTP header, consent banner
**Plain:** A small note a website leaves in your browser so it recognizes you next time.
**Simple:** A stamp on your hand at an event that shows you already paid when you come back in.

### browser cache (clear cache)
**Meaning:** The browser's local store of previously downloaded files, reused to make pages load faster. Stale copies can make a fixed bug seem unfixed, which is why sites use cache headers and versioned file names.
**Usage:** "Do a hard reload, your browser cache still has yesterday's script."
**Related:** caching, CDN, cache busting, HTTP header
**Plain:** Your browser saves parts of websites so it doesn't have to fetch them again. Clearing it forces a fresh copy.
**Simple:** Keeping a printed timetable saves a trip to the station, until the times change and yours is wrong.

### developer tools (DevTools, F12)
**Meaning:** Panels built into browsers for inspecting HTML and styles, reading console messages, watching network requests, stepping through JavaScript and measuring performance. Many desktop browsers open them with F12 or a similar shortcut.
**Usage:** "Open DevTools and check the console for red errors."
**Related:** web browser, DOM, debugger, network tab
**Plain:** A hidden workbench in your browser that shows what a web page is made of and what goes wrong.
**Simple:** Lifting the hood of a car to see which part is making the noise.

### responsive design
**Meaning:** Building a page so its layout adapts to the available width and device, using flexible grids, images that scale and CSS media or container queries, instead of keeping separate sites for phones and desktops.
**Usage:** "The table isn't responsive, it runs off the side on a phone."
**Related:** CSS, media query, viewport, mobile-first design
**Plain:** A website that rearranges itself to fit a phone, tablet or big screen.
**Simple:** Three columns side by side on a laptop stack into one long column on your phone.

### web accessibility (a11y)
**Meaning:** Making websites usable by people with disabilities, for example with keyboard control, text alternatives for images, enough contrast and markup that screen readers understand. The WCAG guidelines describe what to check.
**Usage:** "The dialog traps keyboard users, that's an accessibility bug we have to fix."
**Related:** screen reader, semantic markup, WCAG, ARIA
**Plain:** Building sites that work for people who can't see, hear or use a mouse well. The short form a11y counts 11 letters between a and y.
**Simple:** A ramp beside the stairs: needed by some visitors and handy for many others.

### SEO (search engine optimization)
**Meaning:** Improving a site so search engines can crawl, understand and rank its pages, through useful content, clear titles, fast loading, good links and readable structure. No technique guarantees a position.
**Usage:** "For SEO each page needs its own title and a readable URL."
**Related:** web crawler, sitemap, meta description, semantic markup
**Plain:** Making a website easier to find when people search for something.
**Simple:** A shop with a clear sign and a well-labeled window gets found more easily than one with no name on the door.

### web crawler (bot, spider)
**Meaning:** A program that visits web pages automatically by following links, for purposes such as search indexing, monitoring or archiving. Well-behaved crawlers respect robots.txt and limit how fast they request pages.
**Usage:** "Half of last night's traffic was a crawler hitting every filter combination."
**Related:** robots.txt, SEO, web scraping, rate limiting
**Plain:** An automatic visitor that reads websites page by page, for example so a search engine knows what is there.
**Simple:** Someone walking every street of a town and noting each shop so others can later look them up.

### web scraping
**Meaning:** Using a program to extract data from web pages built for people. It breaks when the page layout changes, and terms of service, copyright and privacy law may restrict it, so prefer an official API if there is one.
**Usage:** "Our scraper broke because they renamed a class on the price element."
**Related:** web crawler, HTML parsing, API, rate limiting
**Plain:** Having a program copy information off web pages instead of doing it by hand.
**Simple:** A robot that reads shop pages and types every price into a spreadsheet.

### robots.txt
**Meaning:** A text file at the root of a site that tells crawlers which paths they should not fetch. It is a request that polite bots follow, not access control, so it must not be used to hide private pages.
**Usage:** "Block the internal search results in robots.txt so crawlers stop wasting time on them."
**Related:** web crawler, SEO, sitemap, access control
**Plain:** A small public file that asks automatic visitors to skip certain parts of a website.
**Simple:** A "please don't enter" sign on an unlocked door. Polite visitors obey it, others walk right in.

### REST API (RESTful)
**Meaning:** A web interface organized around resources with their own URLs, such as /orders/42, which clients read and change with HTTP methods and status codes. Each request carries what the server needs, so no conversation state is required.
**Usage:** "Don't add /deleteUser, in a REST API that's a DELETE on the user."
**Related:** HTTP methods, endpoint, JSON, GraphQL
**Plain:** A common, predictable way for programs to ask a server for information or to change it. API means application programming interface.
**Simple:** Every item has its own address, and a few standard actions (look, add, change, remove) work on all of them.

### GraphQL
**Meaning:** A query language and runtime for APIs where a typed schema describes the data and the client asks for exactly the fields it needs, often through a single endpoint. This avoids over-fetching but makes caching and query cost harder to manage.
**Usage:** "With GraphQL the mobile app requests only the name and avatar, not the whole profile."
**Related:** REST API, schema, query, resolver
**Plain:** A way for an app to ask a server for precisely the pieces of information it wants.
**Simple:** Filling in a shopping list with only the items you need instead of taking a ready-packed box.

### gRPC (remote procedure call)
**Meaning:** A framework for calling functions on another service as if they were local, with messages and methods usually defined in Protocol Buffers and sent over HTTP/2. It generates typed code and supports streaming, and is common between backend services.
**Usage:** "The services talk gRPC internally, and the public API stays REST."
**Related:** remote procedure call (RPC), Protocol Buffers, HTTP/2, microservices
**Plain:** A fast, strictly defined way for one program to ask another to do a task over the network.
**Simple:** Two offices share a printed form for every kind of request, so nothing is misread and both work quickly.

### webhook endpoint (HTTP callback)
**Meaning:** A URL in your application that another service calls when an event happens, such as a completed payment. It should verify the sender's signature, answer quickly and cope with the same event arriving more than once.
**Usage:** "The payment provider retries our webhook endpoint because we take too long to answer."
**Related:** webhook, signature verification, idempotency, API
**Plain:** An address you give another service so it can tell you when something happens, instead of you asking again and again.
**Simple:** You leave your number with a repair shop so they call when the bike is ready.

### WebSocket
**Meaning:** A protocol that keeps one connection open between client and server so both can send messages at any time. It starts as an HTTP request and suits chat, live dashboards and collaborative editing.
**Usage:** "Push the new messages over a WebSocket instead of polling every two seconds."
**Related:** HTTP, polling, server-sent events, socket
**Plain:** A line that stays open so a website can send you news the moment it happens.
**Simple:** A phone call left open where either side can speak, rather than sending a new letter for every question.

### API endpoint
**Meaning:** One specific address and method in an API that performs one operation, such as GET /users/{id}. It defines what input it accepts, what it returns and who may call it.
**Usage:** "There's no endpoint for bulk delete yet, so we'd have to call it once per item."
**Related:** REST API, URL, HTTP methods, API documentation
**Plain:** A particular address where a program can ask a server to do one thing.
**Simple:** One window in an office marked "new passports". Another window handles something else.

### API documentation (API reference)
**Meaning:** The description of how to use an API: its endpoints or functions, parameters, responses, errors, authentication and examples. An accurate reference lets others use it without reading the source code.
**Usage:** "The API documentation says the field is optional, but the server rejects requests without it."
**Related:** API endpoint, OpenAPI, code example, README
**Plain:** The manual that tells programmers what they can ask a system to do and what they get back.
**Simple:** The instruction booklet for a remote control, listing what each button does.

### OpenAPI (Swagger)
**Meaning:** A standard, machine-readable format, written in YAML or JSON, for describing HTTP APIs. Tools generate documentation, client code and tests from it. Swagger was its earlier name and is still used for a set of related tools.
**Usage:** "Update the OpenAPI file and regenerate the client instead of editing it by hand."
**Related:** API documentation, REST API, schema, code generation
**Plain:** A structured file that lists everything a web service offers, so both people and tools can read it.
**Simple:** A building plan drawn in standard symbols, so any builder or program can work from it.

### API versioning (v1, v2)
**Meaning:** Offering changes to an API under a new version, for example in the URL or a header, so existing callers keep working while new ones use the new behavior. Old versions are later deprecated with notice.
**Usage:** "Renaming that field breaks the old app, so it has to go into v2."
**Related:** breaking change, backward compatibility, deprecation warning, semantic versioning
**Plain:** Keeping the old way working while a new way is introduced, so other people's programs don't suddenly stop.
**Simple:** A new edition of a form comes out, but the office still accepts the old one for a while.

### pagination
**Meaning:** Returning a long list in smaller pieces, using page numbers, offsets or a cursor that marks where to continue. It keeps responses fast, and cursors avoid skipped or repeated items when data changes between requests.
**Usage:** "You only got 100 results because the API uses pagination, follow the next cursor."
**Related:** cursor, REST API, limit and offset, infinite scrolling
**Plain:** Splitting many results into pages so they don't all arrive at once.
**Simple:** Search results show ten at a time, with a button for the next ten.

### CORS error (cross-origin)
**Meaning:** A browser message that a page may not read a response from another origin (a different scheme, host or port) because the server didn't allow it with the right CORS headers. The fix is on the server, not in the page's code.
**Usage:** "It works in curl but not in the browser, so it's CORS."
**Related:** same-origin policy, preflight request, HTTP header, web browser
**Plain:** CORS means Cross-Origin Resource Sharing. The browser protects you by not handing one site's data to another site without permission.
**Simple:** A school releases a child only to people on the parents' list, even if someone else asks politely.

### redirect (301, 302)
**Meaning:** A response telling the client to go to another address, given in the Location header. 301 means the move is permanent and may be cached, while 302 means it is temporary.
**Usage:** "Add a 301 from the old URL so links and search results keep working."
**Related:** HTTP status code, URL, slug, SEO
**Plain:** A website sending you on to a different address automatically.
**Simple:** A note on a shop door: "We've moved to number 12", or just "use the side entrance today".

### deep link
**Meaning:** A link that opens a specific page, item or screen instead of a home page or start screen. In apps it needs the app to register the address and handle the case where it isn't installed.
**Usage:** "The deep link in the email should open that exact order, not the app's front screen."
**Related:** URL, routing, universal links, URI
**Plain:** A link that takes you straight to the thing you want inside a site or app.
**Simple:** Directions to a particular shelf in a store rather than only to the front door.

### email protocols (SMTP, IMAP)
**Meaning:** SMTP (Simple Mail Transfer Protocol) sends mail and passes it between servers. IMAP (Internet Message Access Protocol) lets a mail program read messages kept on the server, and the older POP3 typically downloads them.
**Usage:** "The app sends through SMTP, but replies are read from the inbox over IMAP."
**Related:** protocol, mail server, DNS record, TLS
**Plain:** The agreed rules for sending email and for reading it from your mailbox.
**Simple:** One service carries letters between post boxes, and another lets you open your box and look through it.

### RSS feed
**Meaning:** An XML file that lists a site's newest posts with titles, links and dates, which feed readers check regularly. It lets people follow updates without an account or a ranking algorithm.
**Usage:** "Subscribe to the release notes RSS feed so we notice new versions."
**Related:** XML, feed reader, Atom feed, polling
**Plain:** A list of a website's latest articles that a program can watch for you. RSS is often expanded as Really Simple Syndication.
**Simple:** A noticeboard your reader app checks for you, so new posts come to one place.

### CMS (content management system)
**Meaning:** Software that lets people create, edit and publish site content through an interface without writing code. It may render the pages itself or, as a headless CMS, only provide the content through an API.
**Usage:** "Marketing can change that text themselves in the CMS, no deploy needed."
**Related:** headless CMS, template, database, static site
**Plain:** A tool for writing and updating website pages, a bit like using a text editor.
**Simple:** A shop's changeable sign with slide-in letters: staff update the message without calling a sign maker.

### static site vs dynamic site
**Meaning:** A static site serves files prepared in advance, so every visitor gets the same ones and hosting is cheap and fast. A dynamic site builds responses when requested, for example from a database, to show current or personal content.
**Usage:** "The docs can be a static site, only the account area needs to be dynamic."
**Related:** static site generator, server-side rendering, caching, web hosting
**Plain:** Pages are either made ahead of time or put together fresh when you ask.
**Simple:** A printed leaflet is the same for everyone. A receipt is written just for your purchase.

### single-page application (SPA)
**Meaning:** A web app that loads one page and then uses JavaScript to fetch data and redraw parts of it, changing the address without full reloads. It feels fluid but needs care with first load time, routing and search visibility.
**Usage:** "It's a single-page application, so the server must return index.html for every route."
**Related:** routing, JavaScript, client-side rendering, REST API
**Plain:** A website that behaves like an app: parts change as you click, without the whole page loading again.
**Simple:** A stage where the scenery changes between acts while the audience stays in the same theater.

### progressive web app (PWA)
**Meaning:** A website built with features such as a manifest and a service worker so it can be installed, open in its own window and keep working with a poor connection. Support for some features varies between browsers and systems.
**Usage:** "A PWA gets us a home screen icon without shipping through an app store."
**Related:** service worker, web app manifest, offline-first, responsive design
**Plain:** A website you can add to your phone or computer so it looks and acts much like an app.
**Simple:** A news site you put on your home screen that still shows saved articles on a train with no signal.

### cross-browser compatibility
**Meaning:** A site or app working correctly across different browsers, versions and devices, whose rendering engines support features differently. Teams decide which ones to support, check feature support and test on real ones.
**Usage:** "The date picker fails cross-browser, it only works in the one you developed with."
**Related:** web browser, rendering engine, polyfill, progressive enhancement
**Plain:** Your website should work no matter which browser a visitor uses.
**Simple:** A recipe that turns out well in any oven, not only in the one you tested it with.

### open standard (RFC document, W3C)
**Meaning:** A publicly documented specification that anyone may implement, so products from different makers work together. Internet protocols are published by the IETF as RFC (Request for Comments) documents, and many web standards come from the W3C.
**Usage:** "Don't guess the header format, the RFC spells it out."
**Related:** protocol, specification, interoperability, HTTP
**Plain:** Public rules for how technology should work, so that things from different companies fit together.
**Simple:** Standard paper sizes let any printer handle a sheet from any maker.

### offline-first
**Meaning:** Designing an app to work from data stored on the device and to treat the network as optional, syncing changes when a connection returns. The hard part is resolving conflicting edits.
**Usage:** "Field workers lose signal all day, so the app has to be offline-first."
**Related:** local storage, synchronization, conflict resolution, progressive web app
**Plain:** The app works without internet and catches up with the server later.
**Simple:** You write in a paper notebook out in the woods and copy it into the shared file once you're home.

### streaming
**Meaning:** Processing or delivering data piece by piece as it arrives instead of waiting for all of it. It lets video start playing early and lets programs handle files larger than memory.
**Usage:** "Stream the export to the client, building the whole file in memory will crash it."
**Related:** buffering, chunk, bandwidth, latency
**Plain:** Using something while the rest of it is still on its way.
**Simple:** Drinking from a tap while the water runs, instead of waiting for a full tank.
