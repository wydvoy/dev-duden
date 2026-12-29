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
