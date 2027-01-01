# SEO

Terms for search engine optimization and how pages get found.

### meta tag
**Meaning:** An HTML <meta> element in the document head that supplies page metadata, such as character set, viewport settings, description, robots directives or social sharing previews.
**Usage:** "Add a meta description so search results don't show the cookie banner text."
**Related:** SEO (search engine optimization), viewport meta tag, Open Graph
**Plain:** Hidden information at the top of a web page that tells browsers and search engines things about the page, like its description.
**Simple:** Like the label on a jar listing contents and best-before date, not part of the food itself.

### SEO (search engine optimization)
**Meaning:** The practice of making pages easy for search engines to crawl, index and rank, through relevant content, semantic markup, metadata, fast load times, good links and structured data.
**Usage:** "Render the product pages on the server, client-only rendering is hurting SEO."
**Related:** meta tag, semantic HTML, sitemap, structured data
**Plain:** Making a website easier for search engines to find and understand, so it shows up higher when people search. SEO stands for search engine optimization.
**Simple:** Like putting a clear sign and good directions on a shop so more people find it.

### canonical URL (rel=canonical)
**Meaning:** A link element, `<link rel="canonical">`, or HTTP header naming the preferred URL among pages with the same or very similar content. Search engines use it to consolidate ranking signals and avoid duplicate indexing.
**Usage:** "Set the canonical on the filtered product pages back to the main category URL."
**Related:** SEO (search engine optimization), duplicate content, sitemap, hreflang
**Plain:** A note on a web page telling search engines which address is the main one when several addresses show the same content.
**Simple:** Like marking one copy of a document as the "original" so the others are treated as photocopies.

### cookie consent (cookie banner)
**Meaning:** A prompt asking visitors to accept or reject non-essential cookies and similar tracking, required in the EU under the ePrivacy Directive and GDPR. Tags must not load until consent is given, and the choice must be stored and changeable.
**Usage:** "The analytics script fires before the cookie banner is answered, which breaks consent rules."
**Related:** cookie, GDPR, consent management platform, tracking
**Plain:** The pop-up on websites asking whether you allow cookies, the small files used to track or remember you, as privacy laws require.
**Simple:** Like a shop asking before putting you on its mailing list, rather than adding you automatically.

### crawlability and indexability
**Meaning:** Crawlability is whether search engine bots can discover and fetch a page through links, sitemaps and robots rules; indexability is whether a fetched page is allowed and suitable to be stored in the search index, for example not blocked by noindex.
**Usage:** "The new pages aren't crawlable because they're only reachable through a JavaScript click handler."
**Related:** robots.txt, sitemap, SEO (search engine optimization), canonical URL
**Plain:** Whether search engines can find and read a website's pages, and whether they are allowed to list those pages in search results.
**Simple:** Like a book a library can reach on the shelf, and also is allowed to put in its catalogue.

### Open Graph (og: meta tags)
**Meaning:** A protocol of meta tags such as og:title, og:description and og:image that control how a page appears when its link is shared on social networks and chat apps.
**Usage:** "The link preview shows the wrong image because og:image points to a relative URL."
**Related:** meta tag, SEO (search engine optimization), link preview, structured data
**Plain:** Hidden labels in a web page that decide the title, picture and text shown when someone shares the link on social media.
**Simple:** Like the cover and blurb on a book that people see before opening it.

### robots.txt (robots exclusion)
**Meaning:** A text file at a site's root that tells crawlers which paths they may or may not fetch, using User-agent and Disallow rules. It is advisory, controls crawling rather than indexing, and must not be used to hide sensitive pages.
**Usage:** "Staging got indexed because robots.txt was missing; also add auth, robots.txt isn't security."
**Related:** crawlability, sitemap, SEO (search engine optimization), web crawler
**Plain:** A small file on a website that tells search engine robots which parts they should not visit.
**Simple:** Like a "Staff only" sign on a door: polite visitors obey it, but it doesn't lock anything.

### sitemap (sitemap.xml)
**Meaning:** An XML file listing a site's URLs, optionally with last-modified dates, that helps search engines discover and recrawl pages. Large sites split it into several sitemaps referenced by a sitemap index.
**Usage:** "Regenerate the sitemap on publish and reference it from robots.txt."
**Related:** robots.txt, crawlability, SEO (search engine optimization), canonical URL
**Plain:** A file that lists all the pages of a website so search engines can find them easily.
**Simple:** Like a table of contents handed to a library so it knows every chapter in the book.

### URL slug
**Meaning:** The human-readable part of a URL that identifies a page, usually derived from its title in lowercase with hyphens, such as /blog/how-to-use-git. Good slugs are short, stable and descriptive.
**Usage:** "Generate the slug from the title but don't change it on edit, or old links will 404."
**Related:** URL, permalink, SEO (search engine optimization), routing
**Plain:** The readable words at the end of a web address that describe the page, like the title of an article.
**Simple:** Like a clear label on a folder, "tax-2024", instead of a random number.

### structured data (schema.org, JSON-LD)
**Meaning:** Machine-readable markup that describes a page's content, such as products, articles, events or FAQs, using the schema.org vocabulary, usually embedded as JSON-LD. Search engines use it for rich results.
**Usage:** "Add Product structured data in JSON-LD so the price and rating show in search results."
**Related:** SEO (search engine optimization), JSON, Open Graph, rich results
**Plain:** Extra labels in a web page that tell search engines exactly what the content is, like a recipe or a product price.
**Simple:** Like filling out a form with labelled boxes instead of writing a free-text letter.

### hreflang (alternate language annotation)
**Meaning:** An annotation, in link elements, HTTP headers or sitemaps, that tells search engines which language or regional versions of a page exist, so users get the right version in search results. Each version must reference all others, including itself.
**Usage:** "The German page ranks in the UK because the hreflang tags aren't reciprocal."
**Related:** internationalization (i18n), canonical URL, SEO (search engine optimization), sitemap
**Plain:** A note in a web page telling search engines which other language versions of that page exist, so people see the one in their language.
**Simple:** Like a museum sign saying "this guide also comes in French, Spanish and German".

### UTM parameters (utm_source, utm_campaign)
**Meaning:** Query string parameters such as utm_source, utm_medium and utm_campaign added to links so analytics tools can attribute visits to a specific source, channel and campaign.
**Usage:** "Tag the newsletter links with UTM parameters so we can see how much traffic the email drove."
**Related:** query string, web analytics, attribution, URL
**Plain:** Extra tags at the end of a link that tell a website's statistics tool where a visitor came from, like a certain email or advert.
**Simple:** Like a coupon code printed in one magazine, so the shop knows which magazine sent the customer.

### SERP (search engine results page)
**Meaning:** The page a search engine shows for a query, with ads, organic links, rich results, maps and AI answers. Features that answer the question directly can reduce clicks even when the ranking stays the same.
**Usage:** "We're still first, but the SERP now shows an AI answer above us."
**Related:** SEO, rich results, AI Overviews, featured snippet
**Plain:** The page of results you see after searching.
**Simple:** A shop shelf at eye level: being on it matters, but so does what stands in front.

### rich results (rich snippets)
**Meaning:** Search results with extra elements such as ratings, prices, images or event dates, drawn from a page's structured data. Valid markup makes a page eligible but guarantees nothing, and search engines retire result types.
**Usage:** "Add product markup so prices can show up as rich results."
**Related:** structured data, SERP, SEO, featured snippet
**Plain:** Search results that show extras such as stars, prices or pictures.
**Simple:** A menu entry with a photo and a price next to plain lines of text.

### featured snippet (position zero)
**Meaning:** A passage a search engine extracts from a page and shows prominently as the answer to a query. Clear headings followed by a direct answer can help, but the choice is up to the search engine.
**Usage:** "Answer the question in the first two sentences if you want the featured snippet."
**Related:** SERP, AI Overviews, rich results, semantic HTML
**Plain:** A short answer from a website shown at the top of the search page.
**Simple:** A librarian reading one paragraph aloud instead of handing you the book.

### AI Overviews (AI search summaries)
**Meaning:** AI-generated summaries shown at the top of some Google searches, with links to sources. Sites can be cited yet get fewer visits, so impressions and clicks drift apart.
**Usage:** "Impressions are up and clicks are down since AI Overviews appeared for our guides."
**Related:** SERP, generative engine optimization, featured snippet, RAG
**Plain:** Answers written by AI at the top of the search results.
**Simple:** A friend who read five reviews and tells you the gist, so you skip them.

### generative engine optimization (GEO, AEO)
**Meaning:** Work aimed at having content found, quoted and linked by AI search and chat assistants. Much of it overlaps with normal SEO: crawlable pages, clear answers, original facts and consistent information.
**Usage:** "Before buying a GEO tool, check whether our robots.txt blocks the assistants."
**Related:** SEO, AI Overviews, AI crawler, llms.txt
**Plain:** Making a website more likely to be used and named in AI answers.
**Simple:** Being the expert reporters call because your quotes are short and clear.

### llms.txt
**Meaning:** A proposed convention: a Markdown file at the site root that gives language models a short overview and links to clean versions of key pages. It is mostly used for documentation; Google Search says it ignores the file, so it does not affect rankings there.
**Usage:** "Generate llms.txt from the docs index so coding assistants find the right page."
**Related:** robots.txt, generative engine optimization, sitemap, Markdown
**Plain:** A file that tells AI tools what a website offers and where to read it.
**Simple:** A one-page site plan left at the gate for delivery drivers.

### AI crawler (AI bot)
**Meaning:** An automated client that collects pages for training AI models, for an AI search index or to answer one user's request. Operators use different user agents for these purposes, and robots.txt is a request, not a barrier.
**Usage:** "Block the training AI crawler but let the search one through."
**Related:** robots.txt, web scraping, bot detection, generative engine optimization
**Plain:** A program that visits websites to gather text for AI systems.
**Simple:** A visitor photocopying shelves of books for a library you'll never see.

### backlink (inbound link)
**Meaning:** A link from another website to yours. Search engines treat links from relevant, trusted sites as a sign of value, and bought or exchanged link schemes can lead to penalties.
**Usage:** "One backlink from the framework's docs did more than fifty directory entries."
**Related:** SEO, nofollow, E-E-A-T, SERP
**Plain:** A link on someone else's website that leads to yours.
**Simple:** A respected chef telling guests to try your restaurant.

### nofollow (rel=nofollow, sponsored, ugc)
**Meaning:** A link attribute telling search engines not to count the link as an endorsement. The related values sponsored and ugc mark paid links and user-written ones; Google treats all three as hints.
**Usage:** "Add rel=ugc nofollow to links in comments, spammers lose interest."
**Related:** backlink, SEO, rel="noopener" / rel="noreferrer", robots.txt
**Plain:** A note on a link that says "I am not recommending this".
**Simple:** Mentioning a restaurant in a story while adding that you never ate there.

### noindex (robots meta tag)
**Meaning:** A directive in a meta tag or the X-Robots-Tag header that keeps a page out of search results. The crawler must be able to fetch the page to see it, so also blocking it in robots.txt defeats the purpose.
**Usage:** "Staging got indexed, add noindex and remove the robots.txt block."
**Related:** robots.txt, crawlability and indexability, meta tag, canonical URL
**Plain:** An instruction telling search engines not to list a page.
**Simple:** An unlisted phone number: the line works, but it isn't in the directory.

### crawl budget
**Meaning:** The number of URLs a search engine is willing and able to fetch from a site in a period. It matters mainly for very large sites, where endless filter combinations can use it up before important pages are seen.
**Usage:** "Faceted filters burn our crawl budget, block the combinations nobody searches for."
**Related:** crawlability and indexability, robots.txt, sitemap, canonical URL
**Plain:** How much of a website a search engine will read in a given time.
**Simple:** A museum visitor with one hour: too many side rooms and they miss the masterpiece.

### E-E-A-T (experience, expertise, authoritativeness, trustworthiness)
**Meaning:** Criteria from Google's guidelines for human quality raters that describe what makes content credible. It is not a single ranking score, but it guides what the ranking systems try to reward.
**Usage:** "Name the author and show the test data, health pages are judged hard on E-E-A-T."
**Related:** SEO, backlink, generative engine optimization, structured data
**Plain:** A checklist for whether a page comes from someone who knows the subject and can be trusted.
**Simple:** Choosing a mountain guide by climbs done, training, reputation and honesty.

### Google Search Console (GSC)
**Meaning:** Google's free tool that shows site owners which queries bring impressions and clicks, which pages are indexed and what errors exist. It reports search performance, not what visitors do on the site.
**Usage:** "Search Console says crawled, currently not indexed for half the glossary."
**Related:** sitemap, crawlability and indexability, SERP, Core Web Vitals
**Plain:** A free tool that shows how your website appears in Google Search.
**Simple:** A shop owner's report on who looked at the window, not on who bought.

### soft 404
**Meaning:** A page that tells visitors nothing was found but returns a success status such as 200. Search engines may keep crawling it and treat it as an error; returning a real 404 or 410 fixes it.
**Usage:** "Deleted products redirect to the homepage and count as soft 404s."
**Related:** status code, crawl budget, SPA, crawlability and indexability
**Plain:** A "not found" page that tells computers everything is fine.
**Simple:** A shop with empty shelves and an "open" sign on the door.

### search engine crawler (Googlebot)
**Meaning:** A program that fetches web pages and follows links so a search engine can index them. Googlebot is Google's. Sites guide crawlers with robots.txt, sitemaps and status codes, and anyone can fake the user agent.
**Usage:** "Check the logs, Googlebot is spending its visits on endless filter URLs."
**Related:** indexing (Google index), robots.txt, sitemap, crawl budget
**Plain:** An automatic visitor that reads websites so that search engines know what is on them.
**Simple:** A librarian's helper walking through every room, noting titles and which doors lead further.

### indexing (Google index)
**Meaning:** The step where a search engine analyzes a crawled page and stores it so it can be shown in results. Being crawled doesn't guarantee it, and noindex or a duplicate elsewhere keeps a page out.
**Usage:** "The page is crawled but not indexed, check for noindex and the canonical."
**Related:** search engine crawler (Googlebot), canonical URL, noindex, Google Search Console
**Plain:** A search engine adds your page to its giant catalog. Only pages in the catalog can show up in searches.
**Simple:** A book must be entered in the library catalog before anyone can find it by searching.

### organic traffic
**Meaning:** Visitors who arrive by clicking unpaid search results, as opposed to ads, direct visits, social media or links from other sites. Analytics tools report it as its own channel.
**Usage:** "Organic traffic dropped after the redesign, did we change the URLs?"
**Related:** click-through rate (CTR), technical SEO, paid search, referrer
**Plain:** People who found your website through a normal search, without you paying for an ad.
**Simple:** Customers who walk into a shop because a friend-like guide pointed there, not because of a bought billboard.

### keyword (search intent)
**Meaning:** A word or phrase people type into a search engine. Search intent is what they want from it, such as learning, finding a particular site or buying, and a page ranks better when it answers that.
**Usage:** "The keyword gets traffic, but the intent is a how-to and we're showing a sales page."
**Related:** organic traffic, title tag, Semrush and Ahrefs, long-tail keyword
**Plain:** The words someone searches with, and what they are actually hoping to get.
**Simple:** "Pizza oven" might mean "how do they work" or "where can I buy one", and the shop should know which.

### title tag
**Meaning:** The HTML title element in a page's head, shown in the browser tab and often as the headline of a search result. Each page should have a unique, descriptive one, though search engines may rewrite it.
**Usage:** "Every product page has the same title tag, include the product name."
**Related:** meta description, heading structure, link preview (Twitter Card)
**Plain:** The name of a web page, which you see on the browser tab and in search results.
**Simple:** The label on the spine of a book, the first thing you read on the shelf.

### meta description
**Meaning:** A meta tag summarizing a page. Search engines may show it under the title in results, or pick other text from the page. It mainly affects whether people click, not ranking.
**Usage:** "Write a meta description for the pricing page, Google is quoting the cookie banner."
**Related:** title tag, click-through rate (CTR), snippet
**Plain:** A short description of a page that may appear below its link in search results.
**Simple:** The blurb on a book's back cover that helps you decide whether to pick it up.

### duplicate content
**Meaning:** The same or nearly the same content reachable at several URLs, for example through tracking parameters or www variants. Search engines pick one version, so canonical tags or redirects should say which.
**Usage:** "The sort parameter creates duplicate content, add a canonical to the base URL."
**Related:** canonical URL, 301 redirect for SEO (link equity), indexing (Google index)
**Plain:** The same page showing up under more than one address, which confuses search engines about which to list.
**Simple:** One shop with three different addresses on flyers, so the directory doesn't know which to print.

### 301 redirect for SEO (link equity)
**Meaning:** A permanent redirect from an old URL to its new one. It passes visitors and the ranking value earned through links, known as link equity, to the new address. A 308 is also permanent.
**Usage:** "Map every old URL with a 301 before the migration, not all to the homepage."
**Related:** HTTP status codes, broken link (dead link, link rot), site migration, redirect chain
**Plain:** A forwarding note saying a page has moved for good, so visitors and search engines follow it.
**Simple:** A mail forwarding order after moving house: letters and old contacts still reach you.

### internal linking
**Meaning:** Links between pages of the same site. They help visitors and crawlers find content and signal which pages matter and what they are about.
**Usage:** "Link the new guide from the docs index, right now nothing points to it."
**Related:** anchor text, orphan page, sitemap, breadcrumbs
**Plain:** Links from one page of your website to another page of the same website.
**Simple:** Signs inside a museum guiding you from room to room.

### anchor text
**Meaning:** The clickable text of a link. Search engines and screen reader users rely on it to understand the target, so "pricing plans" is more useful than "click here".
**Usage:** "Change the 'read more' anchor text to name the article."
**Related:** internal linking, backlink, accessibility
**Plain:** The words you click on in a link.
**Simple:** A door sign reading "Toilets" helps far more than one reading "Through here".

### broken link (dead link, link rot)
**Meaning:** A link whose target no longer exists or fails to load, often returning 404. Link rot is the gradual decay of links over time. It annoys visitors and wastes crawler visits.
**Usage:** "Run a link checker in the pipeline so dead links don't ship."
**Related:** 404 page, 301 redirect for SEO (link equity), HTTP status codes
**Plain:** A link that leads nowhere because the page was moved or removed.
**Simple:** A signpost pointing to a bakery that closed long ago.

### JavaScript SEO
**Meaning:** Making sure content built by JavaScript can be crawled and indexed: real links with href, server-rendered or pre-rendered content, correct status codes and titles per page. Some crawlers run scripts late or not at all.
**Usage:** "The links are click handlers on divs, that's a JavaScript SEO problem."
**Related:** server-side rendering, search engine crawler (Googlebot), static site generation, dynamic rendering
**Plain:** Making sure search engines can read a website that builds itself in the browser.
**Simple:** A menu printed on the wall is readable at once, one you must assemble from cards may be skipped.

### dynamic rendering
**Meaning:** Serving crawlers a pre-rendered HTML version while users get the JavaScript version of the same content. Google calls it a workaround and recommends server-side rendering, static generation or hydration instead.
**Usage:** "Dynamic rendering was our stopgap, let's replace it with proper SSR."
**Related:** JavaScript SEO, server-side rendering, prerendering, user agent
**Plain:** Handing search robots a finished copy of a page, while people get the normal interactive one.
**Simple:** Giving an inspector a printed booklet while other visitors use the touchscreen with the same information.

### mobile-first indexing
**Meaning:** Google's practice of using the mobile version of a site for indexing and ranking. Content, links and structured data missing on phones may therefore be missed.
**Usage:** "We hide the spec table on mobile, and with mobile-first indexing that hurts."
**Related:** responsive design, search engine crawler (Googlebot), viewport
**Plain:** Google mainly looks at how your website appears on a phone when deciding what to list.
**Simple:** A judge who only ever tastes the takeaway version of your dish, so that one must be complete.

### technical SEO
**Meaning:** The engineering side of search optimization: crawlability, indexing, site structure, redirects, canonical tags, structured data, mobile usability and page speed, as opposed to writing content or getting links.
**Usage:** "The content is fine, this is technical SEO, half the pages are blocked by robots.txt."
**Related:** robots.txt, sitemap, Core Web Vitals, structured data
**Plain:** Fixing how a website is built so search engines can read and understand it well.
**Simple:** Making sure a shop has an unlocked door, clear aisles and readable signs before advertising what it sells.

### domain authority
**Meaning:** A score from SEO tool vendors estimating how strongly a domain might rank, mostly based on its backlinks. Search engines like Google don't use these scores.
**Usage:** "Don't chase the domain authority number, look at which pages actually get clicks."
**Related:** backlink, Semrush and Ahrefs, organic traffic
**Plain:** A rating made by outside companies that guesses how much weight a website carries in search.
**Simple:** A tipster's rating of a football team: maybe informative, but it has no effect on the match.

### black hat SEO
**Meaning:** Tactics that break search engine rules to gain ranking, such as keyword stuffing, hidden text, link schemes or cloaking. Detection can bring lower rankings or removal from results.
**Usage:** "That agency buys link networks, that's black hat SEO and a penalty risk."
**Related:** cloaking, keyword stuffing, backlink, manual action
**Plain:** Cheating to appear higher in search results, which can get a website punished.
**Simple:** Filling a restaurant's review wall with fake notes: it may work briefly, then the place loses all trust.

### click-through rate (CTR)
**Meaning:** The share of impressions that lead to a click, for example how often people who see your search result or ad actually open it.
**Usage:** "We rank third but the CTR is tiny, try a clearer title."
**Related:** meta description, title tag, conversion rate, Google Search Console
**Plain:** Out of everyone who saw your link, the portion who clicked it.
**Simple:** If a hundred people pass your shop window and five step in, that's five out of a hundred.

### bounce rate
**Meaning:** The share of visits that end without meaningful engagement, classically after viewing one page. Definitions differ between analytics tools, and a high value isn't bad if the page answered the question.
**Usage:** "Bounce rate is high on the docs, but people probably found the answer and left."
**Related:** conversion rate, web analytics, dwell time
**Plain:** The portion of visitors who leave a website almost right away without doing anything else.
**Simple:** People who open a shop door, take one look and leave.

### conversion rate
**Meaning:** The share of visitors or sessions that complete a chosen goal, such as buying, signing up or downloading. Web teams measure it per page or funnel step and test changes against it.
**Usage:** "The one-page checkout lifted conversion rate in the A/B test."
**Related:** A/B testing, conversion funnel, click-through rate (CTR), guest checkout
**Plain:** Out of all visitors, the portion who do what the website hopes they will do.
**Simple:** Of fifty people who try a free sample, ten buy the cheese.

### link preview (Twitter Card)
**Meaning:** The title, image and text shown when a URL is shared in a chat or social network. Sites control it with Open Graph meta tags and, for X, formerly Twitter, card tags.
**Usage:** "The preview shows the old image, the platform cached it."
**Related:** OG image generation, Open Graph, title tag, meta description
**Plain:** The little box with a picture and headline that appears when you paste a link into a message.
**Simple:** The window display of your page, shown before anyone opens the door.

### OG image generation
**Meaning:** Creating the share picture for each page automatically, typically by rendering a template with its title into an image at build time or on request, and referencing it in the og:image tag.
**Usage:** "Generate the OG images from the post title so nobody has to design them."
**Related:** link preview (Twitter Card), Open Graph, headless browser, caching
**Plain:** The website draws its own preview picture for each page that gets shared.
**Simple:** A badge printer that puts each guest's name onto the same design.

### local SEO (Google Business Profile)
**Meaning:** Optimizing to appear for searches in a geographic area, including map results. It involves a Google Business Profile, consistent name, address and phone number, reviews and local structured data.
**Usage:** "The opening hours on the site don't match the Business Profile, fix that for local SEO."
**Related:** structured data, organic traffic, keyword (search intent)
**Plain:** Helping a business show up when people nearby search for what it offers.
**Simple:** Making sure the town map lists your café with the right door and hours.

### Semrush and Ahrefs
**Meaning:** Commercial SEO platforms that estimate keyword search volume, track rankings, analyze backlinks and audit sites. Their traffic and authority figures are estimates from their own data.
**Usage:** "Pull the keyword gaps from Ahrefs and see what competitors rank for."
**Related:** keyword (search intent), backlink, domain authority, technical SEO
**Plain:** Paid tools that help you research what people search for and how websites compare.
**Simple:** A market researcher who counts foot traffic from outside: useful estimates, not the shop's own till records.

### IndexNow
**Meaning:** An open protocol for telling participating search engines, such as Bing, that URLs were added, changed or removed, so they can crawl them sooner. A key file on the site proves ownership.
**Usage:** "Ping IndexNow from the publish hook when a page changes."
**Related:** sitemap, search engine crawler (Googlebot), webhook, indexing (Google index)
**Plain:** A way for a website to notify some search engines that something changed, instead of waiting for them to notice.
**Simple:** Ringing the directory to say your hours changed, rather than hoping someone walks past and sees.

### orphan page
**Meaning:** A page that no other page on the site links to. Visitors and crawlers can only reach it through a direct URL, sitemap or outside link, so it often gets little traffic.
**Usage:** "The old campaign page is an orphan, link it or remove it."
**Related:** internal linking, sitemap, technical SEO
**Plain:** A page on a website that you can't get to by clicking around the site.
**Simple:** A room with no door from the hallway: it exists, but nobody wanders in.
