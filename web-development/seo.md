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
