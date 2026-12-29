# Software business

Terms from building and selling software as a business: SaaS, B2B, AI products, pricing, growth and enterprise sales.

### AI B2B SaaS (AI SaaS, B2B AI software)
**Meaning:** Subscription software sold to other companies that uses AI models to do part of the customer's work, such as answering support tickets or reading contracts. On top of normal SaaS duties, it has to control model costs, measure answer quality and explain how customer data is used.
**Usage:** "We're building an AI B2B SaaS that drafts insurance claims, so every draft needs a source and an approval step."
**Related:** B2B SaaS, AI wrapper, vertical SaaS, inference cost
**Plain:** Online software that companies pay for regularly, in which AI does some of the work.
**Simple:** A clever office assistant hired by the month, who works for many firms at once.

### B2B SaaS (business-to-business software as a service)
**Meaning:** Software hosted by its maker and sold by subscription to companies instead of private people. Buyers usually expect team accounts, roles, invoices, single sign-on, security papers and support.
**Usage:** "It's B2B SaaS, so build organisations and roles before the second customer asks."
**Related:** SaaS, B2B, multi-tenancy, enterprise readiness
**Plain:** Online software that businesses rent instead of buying and installing it.
**Simple:** An office renting a coffee machine that includes repairs, rather than buying one.

### SaaS (software as a service)
**Meaning:** Software that runs on the provider's servers and is used over the internet, normally for a recurring fee. The provider handles hosting, updates and backups, and all customers use the current version.
**Usage:** "Sell it as SaaS, nobody wants to install and patch an on-premises server for this."
**Related:** B2B SaaS, IaaS / PaaS / SaaS, multi-tenancy, recurring billing
**Plain:** Software you use online and pay for regularly. The maker keeps it running and up to date.
**Simple:** Streaming films instead of buying the discs.

### B2B (business-to-business)
**Meaning:** Selling to companies rather than private customers. Purchases are larger and slower, several people have a say, and contracts, invoices and security checks matter more than an impulse.
**Usage:** "This is B2B, the person using the tool isn't the one paying for it."
**Related:** B2C, B2B SaaS, sales cycle, procurement
**Plain:** One company selling to another company.
**Simple:** A bakery that sells bread to restaurants instead of passers-by.

### B2C (business-to-consumer)
**Meaning:** Selling directly to private people, usually with many small purchases, quick decisions, card payments and little personal support.
**Usage:** "For B2C the sign-up has to take ten seconds, nobody books a demo for a to-do app."
**Related:** B2B, B2B2C, free trial, conversion rate
**Plain:** A company selling to ordinary people.
**Simple:** A corner shop selling ice cream to whoever walks in.

### B2B2C (business-to-business-to-consumer)
**Meaning:** A model in which a company reaches private users through another company, such as a payment form inside other people's shops. Both the partner and the end user have to be served.
**Usage:** "We're B2B2C: the clinic pays, but patients are the ones who get stuck in the form."
**Related:** B2B, B2C, white label, embedded software
**Plain:** Selling to people through another company that sits in between.
**Simple:** A toy inside a cereal box: the cereal maker buys it, the child plays with it.

### vertical SaaS (industry-specific software)
**Meaning:** Subscription software built for one industry, such as dentists or haulage firms, with that field's workflows, rules and integrations. The market is smaller, but the product fits better and is harder to replace.
**Usage:** "Go vertical SaaS for vets, a general booking tool has a hundred competitors."
**Related:** horizontal SaaS, B2B SaaS, AI B2B SaaS, moat
**Plain:** Online software made for one kind of business only.
**Simple:** A knife made for sushi chefs instead of one for every kitchen.

### horizontal SaaS (cross-industry software)
**Meaning:** Subscription software for a task found in nearly every company, such as chat, accounting or email, whatever the industry.
**Usage:** "Horizontal SaaS means we compete with the big suites from day one."
**Related:** vertical SaaS, B2B SaaS, product-market fit, integrations
**Plain:** Online software that almost any company could use.
**Simple:** A stapler: every office has one, whatever it does.

### micro-SaaS (solo SaaS)
**Meaning:** A small subscription product run by one person or a tiny team, solving one narrow problem with low costs and usually no investors.
**Usage:** "Keep it a micro-SaaS: one feature, one price, no sales calls."
**Related:** indie hacker, SaaS, bootstrapping, niche
**Plain:** A very small online software business, often run by one person.
**Simple:** A food truck with one dish on the menu.

### AI wrapper (LLM wrapper, GPT wrapper)
**Meaning:** A product that adds an interface, prompts and workflow around someone else's AI model. The word is often used as criticism, because the core can be copied, so data, integrations and a deep fit to the work have to add value.
**Usage:** "If the next model release kills it, it was an AI wrapper and not a product."
**Related:** AI B2B SaaS, moat, vendor lock-in, inference cost
**Plain:** An app built around an AI model that another company made.
**Simple:** A lemonade stand selling someone else's lemonade in nicer cups.

### AI-native product (AI-first)
**Meaning:** A product designed around what models can do from the start, instead of an existing product with an AI feature added. Its flow includes checking, correcting and handing over uncertain cases.
**Usage:** "An AI-native helpdesk starts with a drafted answer, not with an empty text box."
**Related:** AI B2B SaaS, human-in-the-loop, AI copilot, AI wrapper
**Plain:** A product that wouldn't exist without AI, because everything is built around it.
**Simple:** A house planned around its fireplace, not one with a heater added later.

### AI copilot (assistant feature)
**Meaning:** An AI feature that suggests or drafts work inside a tool while the person stays in charge and approves the result, unlike an agent that carries out steps on its own.
**Usage:** "Ship it as a copilot first and only automate the steps people accept without edits."
**Related:** AI agent, human-in-the-loop, AI-native product, autocomplete
**Plain:** An AI helper that makes suggestions while you make the decisions.
**Simple:** A passenger reading the map while you steer.

### outcome-based pricing (pay per result)
**Meaning:** Charging for a finished result, such as a resolved ticket, instead of for users or usage. Both sides need an exact definition of a result and a way to settle disputes.
**Usage:** "With outcome-based pricing, who decides that the ticket was really resolved?"
**Related:** usage-based billing, per-seat pricing, pricing plan, inference cost
**Plain:** You pay only when the job has been done.
**Simple:** Paying the locksmith only if the door opens.

### per-seat pricing (seat-based pricing, per-user pricing)
**Meaning:** Charging a fixed amount for every user with access. It is easy to understand and plan, but it encourages shared logins and fits badly when software replaces the work of users.
**Usage:** "Per-seat pricing punishes them for inviting the whole team, so make viewers free."
**Related:** pricing plan, usage-based billing, outcome-based pricing, seat management
**Plain:** The price depends on how many people use the software.
**Simple:** Bus tickets: one for each passenger.

### seat management (licence seats, member limits)
**Meaning:** The product logic for inviting, removing and counting paid users, including what happens when the limit is reached or someone leaves in the middle of a billing period.
**Usage:** "Removing a member has to free the seat at once, but the refund comes as a credit at renewal."
**Related:** per-seat pricing, proration, multi-tenancy, SCIM
**Plain:** Keeping track of who holds a paid place in the software.
**Simple:** Handing out a limited number of locker keys and collecting them again.

### freemium (free tier)
**Meaning:** Offering a useful version free without a time limit and charging for more capacity or features. The free part must attract people without covering everything they need, and its running costs have to be affordable.
**Usage:** "With model costs per request, an unlimited free tier will bankrupt us; cap it."
**Related:** free trial, pricing plan, usage limits, conversion rate
**Plain:** The basic version is free for ever, and you pay for extras.
**Simple:** Free bread at the restaurant, but the meal costs money.

### MRR and ARR (monthly and annual recurring revenue)
**Meaning:** The predictable subscription income per month or per year, leaving out one-off fees. Yearly contracts are divided by twelve for MRR, and ARR is normally twelve times MRR.
**Usage:** "Don't count the setup fee in MRR, it only comes once."
**Related:** recurring billing, net revenue retention, churn, billing period
**Plain:** How much money subscriptions bring in every month or year.
**Simple:** A paper round: you know what you'll earn next month as well.

### net revenue retention (NRR, net dollar retention)
**Meaning:** How much recurring revenue remains after a year from the customers you already had, including upgrades, downgrades and cancellations. Above 100 percent, existing customers grow faster than others leave.
**Usage:** "NRR is 108 percent, so we'd grow even without a single new customer."
**Related:** MRR and ARR, churn, expansion revenue, cohort analysis
**Plain:** Whether your old customers together pay more or less than a year ago.
**Simple:** A garden in which the plants you already have grow faster than others wither.

### customer churn (logo churn, revenue churn)
**Meaning:** The share of paying customers, or of their revenue, lost in a period. Losing many small accounts and losing one big one look very different in the two numbers.
**Usage:** "Logo churn is tiny, but the one customer who left was a fifth of revenue."
**Related:** involuntary churn, net revenue retention, retention metrics, dunning
**Plain:** How many paying customers leave in a certain time.
**Simple:** A bucket with a hole: you must know how fast it leaks.

### product-market fit (PMF)
**Meaning:** The point at which a product meets a real need so well that people keep using it, pay for it and recommend it. It shows in lasting use, not in sign-ups after a launch.
**Usage:** "Four in ten are still active after three months, that's the first sign of product-market fit."
**Related:** MVP, ideal customer profile, customer churn, customer discovery
**Plain:** Enough people really want what you have built.
**Simple:** A song that people start humming without being asked.

### ideal customer profile (ICP)
**Meaning:** A description of the kind of company that gains the most from a product and is likely to buy and stay, by industry, size, problem and tools in use.
**Usage:** "Our ICP is 20 to 200 person agencies, so stop building features for banks."
**Related:** product-market fit, B2B, buyer persona, vertical SaaS
**Plain:** The type of customer your product suits best.
**Simple:** A shoe made for wide feet, sold to people with wide feet.

### customer discovery (problem interviews)
**Meaning:** Talking to possible customers before building, to learn how they work and what the problem costs them today. Questions about past behaviour are more reliable than asking whether they would buy.
**Usage:** "Ask when they last had the problem, not if they like our idea."
**Related:** ideal customer profile, MVP, product-market fit, user research
**Plain:** Finding out what people need before you build it.
**Simple:** Asking guests what they can't eat before you cook.

### go-to-market (GTM strategy)
**Meaning:** The plan for how a product reaches and wins its customers: who they are, what it promises, at which price, and through which channels.
**Usage:** "The product works; what we don't have is a go-to-market, nobody knows how the first ten will hear about it."
**Related:** product-led growth, sales-led growth, ideal customer profile, launch
**Plain:** The plan for getting a product to the people who should buy it.
**Simple:** Deciding where to put the lemonade stand and what the sign says.

### product-led growth (PLG, self-serve)
**Meaning:** Letting the product sell itself: people sign up, get value and upgrade without speaking to anyone. It needs quick setup, clear limits and payment inside the product.
**Usage:** "Product-led growth fails if step two is 'ask your admin for an API key'."
**Related:** sales-led growth, freemium, time to value, onboarding
**Plain:** People try the product by themselves and decide to pay.
**Simple:** A perfume tester on the shelf.

### sales-led growth (enterprise sales)
**Meaning:** Winning customers through salespeople, demos and negotiated contracts. It suits expensive or complicated products and brings longer waits, special requests and yearly deals.
**Usage:** "At 50,000 a year it's sales-led growth, so replace the buy button with 'talk to us'."
**Related:** product-led growth, sales cycle, procurement, proof of concept
**Plain:** People from the company talk to customers and convince them to buy.
**Simple:** Buying a house: someone shows you round and you discuss the price.

### time to value (TTV, aha moment)
**Meaning:** How long it takes a new user to reach the first result that shows why the product is worth it. Shortening it with sample data, templates and fewer steps is often the strongest improvement to onboarding.
**Usage:** "Time to value is two days because they have to import data first, so ship a sample workspace."
**Related:** onboarding, product-led growth, activation rate, free trial
**Plain:** How long until a new user thinks "this is useful".
**Simple:** A toy with the batteries already inside.

### enterprise readiness (enterprise features)
**Meaning:** The features and papers large companies demand before they buy: single sign-on, user provisioning, roles, audit logs, data location, uptime promises and security reports.
**Usage:** "We lose every big deal on enterprise readiness: no SSO, no audit log, no SOC 2."
**Related:** SSO, SCIM, audit log, SOC 2
**Plain:** Everything that big companies want to see before they trust your software.
**Simple:** The certificates on the wall that a school checks before ordering its lunches.

### security questionnaire (vendor security review)
**Meaning:** A long list of questions a customer's security team sends before buying, about encryption, access, backups, suppliers and incidents. Ready answers and a public trust page save weeks.
**Usage:** "Keep the answers from the last security questionnaire, the next one asks the same 200 things."
**Related:** third-party risk, SOC 2, data processing agreement, enterprise readiness
**Plain:** A test about safety that a company must pass before a big customer buys.
**Simple:** The form a babysitter fills in before looking after the children.

### sales cycle (procurement process)
**Meaning:** The time and steps from first contact to a signed contract, including demo, trial, security and legal review and budget approval. In large companies it often takes months.
**Usage:** "Their procurement needs a purchase order and legal review, so plan a six-month sales cycle."
**Related:** sales-led growth, security questionnaire, B2B, proof of concept
**Plain:** Everything that happens between "hello" and "signed".
**Simple:** Getting permission for a school trip: many signatures before the bus leaves.

### design partner (early customer partner)
**Meaning:** An early customer who helps shape a product through regular feedback, often for a lower price. The risk is building something that only that one company needs.
**Usage:** "Take three design partners, with only one we'd be building their internal tool."
**Related:** customer discovery, ideal customer profile, MVP, closed beta and open beta
**Plain:** A first customer who helps you decide what the product should be.
**Simple:** A friend who tries each version of your cake recipe.

### white label (rebranded software)
**Meaning:** Software that partners sell or use under their own name, with their logo, colours and domain, while the maker stays in the background.
**Usage:** "White label needs custom domains and email senders per tenant, not only a logo upload."
**Related:** B2B2C, multi-tenancy, theming, reseller
**Plain:** Software made by one company and sold under another one's name.
**Simple:** Supermarket cola that is filled in a famous factory.

### moat (competitive advantage)
**Meaning:** What keeps competitors from simply copying a product and taking its customers, such as own data, deep integrations, network effects, trust or high switching costs.
**Usage:** "A nicer prompt isn't a moat, ten years of labelled repair data is."
**Related:** AI wrapper, network effect, vendor lock-in, vertical SaaS
**Plain:** What makes it hard for others to copy your business.
**Simple:** The water around a castle.

### bootstrapping (self-funded startup)
**Meaning:** Building a company from own savings and customer income instead of investors' money. Growth is slower, but the founders keep control and have to earn early.
**Usage:** "We're bootstrapping, so the first paid plan ships before the redesign."
**Related:** venture capital, micro-SaaS, runway, indie hacker
**Plain:** Starting a company without money from investors.
**Simple:** Growing a market stall with the money from yesterday's sales.

### runway and burn rate
**Meaning:** Burn rate is how much money a company loses each month, and runway is how many months the cash will last at that rate.
**Usage:** "We burn 40,000 a month with 320,000 in the bank, that's eight months of runway."
**Related:** bootstrapping, venture capital, MRR and ARR, unit economics
**Plain:** How fast the money is being used up, and how long it will last.
**Simple:** Fuel in the tank, and how far it will take you.

### gross margin (AI margin)
**Meaning:** The share of revenue left after the direct costs of delivering the product, such as hosting, support and model calls. AI products often have lower margins than classic software because every use costs money.
**Usage:** "One heavy user costs us 90 a month on a 50 plan, so the gross margin there is negative."
**Related:** inference cost, unit economics, usage-based billing, pricing plan
**Plain:** What is left of the price after paying for what it takes to deliver the product.
**Simple:** Selling lemonade for one euro when the lemons cost thirty cents.

### landing page and waitlist (demand test)
**Meaning:** A simple page that explains an offer and collects email addresses before the product exists. Sign-ups show curiosity, while payments or booked calls are much stronger proof.
**Usage:** "Put up a landing page with a waitlist this week and see if anyone leaves an address."
**Related:** MVP, customer discovery, conversion rate, product-market fit
**Plain:** One web page that tests if people are interested before you build anything.
**Simple:** A sign saying "bakery opening soon" with a list for free samples.
