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

### startup
**Meaning:** A young company searching for a repeatable, scalable business around a new product, usually under high uncertainty and with limited cash. The word describes the search for fast growth, not merely being new or small.
**Usage:** "We're a startup, so learn whether anyone pays before you build the admin panel."
**Related:** venture capital, product-market fit, runway and burn rate, MVP
**Plain:** A young company trying out a new idea that could grow quickly.
**Simple:** A ship that sails while the crew is still drawing the map.

### venture capital (VC)
**Meaning:** Money that funds invest in young companies in exchange for shares, expecting that a few large successes pay for many losses. Taking it sets an expectation of fast growth and an eventual exit.
**Usage:** "A tool with a two million ceiling isn't a fit for venture capital, and that's fine."
**Related:** angel investor, funding round, exit, bootstrapping
**Plain:** Investment in young, risky companies in return for part ownership.
**Simple:** Buying twenty lottery tickets that you also coach, hoping one wins big.

### angel investor (business angel)
**Meaning:** A private person who invests their own money in a very early company, often adding advice and contacts. Sums are smaller than from funds, and decisions are usually quicker.
**Usage:** "Our first 50 thousand came from an angel investor who used to run a clinic."
**Related:** venture capital, funding round, SAFE, startup
**Plain:** A private person who puts their own money into a brand-new company.
**Simple:** An aunt who pays for your first food stall and knows the market manager.

### funding round (pre-seed, seed, Series A)
**Meaning:** One stage of raising money by selling shares, named by maturity: pre-seed and seed for finding the product, Series A for scaling something that works, then B, C and so on. Each round normally dilutes existing owners.
**Usage:** "Don't hire a sales team before the Series A, the funding round is what pays for it."
**Related:** venture capital, equity dilution, valuation
**Plain:** One of the steps in which a growing company collects money from investors.
**Simple:** Base camps on a mountain: each one stocks you up for the next stretch.

### valuation (pre-money, post-money)
**Meaning:** The price put on a whole company, for example when investors buy a share of it. Pre-money excludes the new investment and post-money includes it, which changes how much the founders give up.
**Usage:** "Two million at eight million pre-money means a ten million post-money valuation, so they get 20%."
**Related:** funding round, equity dilution, cap table, exit
**Plain:** What a company is agreed to be worth as a whole.
**Simple:** Working out the price of a whole cake from what someone pays for one slice.

### equity dilution (share dilution)
**Meaning:** The shrinking of existing owners' percentages when a company issues new shares. The stake gets smaller in percent but can grow in value if the company becomes worth more.
**Usage:** "After the option pool and this round, dilution takes you from 50 to about 36 percent."
**Related:** cap table, funding round, valuation, equity vesting
**Plain:** Owning a smaller part of a company because new shares were created.
**Simple:** Cutting a pizza into more slices so new guests get some, hoping the pizza got bigger too.

### cap table (capitalization table)
**Meaning:** A table listing who owns how much of a company, including founders, investors, employees and options. Mistakes and unclear promises in it can delay a funding round or a sale.
**Usage:** "Fix the cap table before the investor call, the old freelancer was promised one percent."
**Related:** equity dilution, equity vesting, funding round, technical due diligence
**Plain:** The list of who owns which share of a company.
**Simple:** A guest list that says how much of the cake each person gets.

### equity vesting (cliff, stock options)
**Meaning:** Earning company shares or options step by step over time rather than all at once. A common pattern is four years with a one-year cliff, meaning nothing is earned if you leave in the first year.
**Usage:** "They left after ten months, before the cliff, so none of their options vested."
**Related:** cap table, equity dilution, startup, technical co-founder
**Plain:** Getting your company shares bit by bit the longer you stay.
**Simple:** A loyalty card that gives no free coffee until the tenth stamp, then one a month.

### SAFE (simple agreement for future equity)
**Meaning:** A short contract, first used by a US startup accelerator, in which an investor pays now and receives shares in a later priced round, often with a valuation cap or discount. It is not a loan, so it has no interest or repayment date.
**Usage:** "Raise on a SAFE now and leave the pricing to the seed round."
**Related:** funding round, valuation, angel investor, equity dilution
**Plain:** A simple deal: money today in exchange for company shares later.
**Simple:** Paying a baker now for a slice of a cake that hasn't been cut yet.

### startup accelerator (seed accelerator)
**Meaning:** A fixed-length program that gives young companies mentoring, contacts and often a little money, usually for shares, ending with a pitch to investors. An incubator is looser and tends to support earlier ideas for longer.
**Usage:** "The accelerator takes seven percent, so ask past founders if the network was worth it."
**Related:** pitch deck, startup, venture capital, equity dilution
**Plain:** A short, intense training program for new companies.
**Simple:** A summer sports camp that ends with a match in front of the scouts.

### pitch deck (investor deck)
**Meaning:** A short slide presentation that explains a company's problem, solution, market, traction, team and funding need to investors. Its job is to earn a conversation, not to answer every question.
**Usage:** "Put the paying customers on slide three of the pitch deck, not at the end."
**Related:** venture capital, TAM, SAM and SOM, value proposition, startup accelerator
**Plain:** A set of slides used to interest investors in a company.
**Simple:** A film trailer: enough to make you buy a ticket, not the whole plot.

### TAM, SAM and SOM (market size)
**Meaning:** Three nested market estimates: total addressable market, the part your product and sales can serve, and the share you can realistically win. Counting up from customers and prices convinces more than taking one percent of a huge number.
**Usage:** "TAM is every dentist, SAM is the 4,000 using this software, SOM is maybe 200 in two years."
**Related:** pitch deck, ideal customer profile, go-to-market, startup
**Plain:** Three sizes of a market: everyone, those you could serve and those you'll probably win.
**Simple:** All fish in the sea, those in your bay, and those your net can hold.

### business pivot (startup pivot)
**Meaning:** A deliberate change of a company's direction, such as its customer, problem or pricing, based on what was learned so far. It keeps part of what works, unlike starting over.
**Usage:** "Users ignore the planner but love the export, so pivot to the export."
**Related:** product-market fit, lean startup, customer discovery, startup
**Plain:** Changing what a company does because the first plan did not work well enough.
**Simple:** A basketball player turning on one foot: the direction changes, the foot stays.

### business exit (acquisition, IPO)
**Meaning:** The event in which founders and investors turn their shares into money, usually by selling the company or listing it on a stock exchange. Investors plan for it from the start.
**Usage:** "An exit to a bigger tool vendor is likelier than an IPO at this size."
**Related:** venture capital, valuation, acqui-hire, technical due diligence
**Plain:** The moment owners of a company sell it, or sell shares to the public.
**Simple:** Selling the house you spent years renovating.

### acqui-hire (talent acquisition deal)
**Meaning:** Buying a small company mainly for its team, not its product, which is often shut down afterwards. Customers should check how to export their data when the news breaks.
**Usage:** "It was an acqui-hire, the app closes in sixty days."
**Related:** business exit, vendor lock-in, end of life, startup
**Plain:** Buying a company mostly to get the people who work there.
**Simple:** Buying a restaurant because you want its chef, then closing the restaurant.

### technical due diligence (tech DD)
**Meaning:** A review of a company's code, architecture, security, licenses and team before an investment or purchase. Unclear ownership of code, forgotten copyleft components and one-person knowledge are typical findings.
**Usage:** "For technical due diligence we need a list of all open source licenses and who wrote what."
**Related:** business exit, tech debt, copyleft, bus factor
**Plain:** An expert check of a company's technology before someone buys or funds it.
**Simple:** Having a mechanic look under the bonnet before you buy a used car.

### technical co-founder
**Meaning:** A founder who builds the product and owns technical decisions, holding a real share of the company rather than a salary alone. Early on this person codes, hires, handles support and says no to features.
**Usage:** "You're not looking for a freelancer, you're looking for a technical co-founder, so offer equity."
**Related:** startup, equity vesting, bus factor, MVP
**Plain:** The partner in a new company who is responsible for building the technology.
**Simple:** In a two-person restaurant, the one who cooks while the other fills the tables.

### indie hacker (solo founder)
**Meaning:** A person who builds and runs small internet products independently, usually alone, without investors and aiming for profit rather than maximum growth. Marketing often takes as much time as the code.
**Usage:** "As an indie hacker you want fifty customers at 29 a month, not a million free users."
**Related:** bootstrapping, micro-SaaS, build in public, ramen profitable
**Plain:** Someone who makes and sells their own small software products without investors.
**Simple:** A one-person food truck: cook, cashier and driver in one.

### build in public
**Meaning:** Sharing the making of a product openly, including progress, revenue and mistakes, to gain feedback and an audience. It costs time, and attention from other builders is not the same as demand from customers.
**Usage:** "Build in public if you like, but your buyers are dentists, not other developers."
**Related:** indie hacker, customer discovery, landing page and waitlist, developer relations
**Plain:** Making a product while openly telling everyone how it is going.
**Simple:** A restaurant with a glass kitchen: guests watch you cook and burn things.

### ramen profitable
**Meaning:** Earning just enough for the founders to cover basic living costs. It removes the pressure of running out of money, though salaries, taxes and hiring are still far from covered.
**Usage:** "At 4,000 a month we're ramen profitable, so we can say no to that investor."
**Related:** bootstrapping, runway and burn rate, indie hacker, MRR and ARR
**Plain:** Making just enough money from a company to live very simply.
**Simple:** A raft that finally floats: no comfort yet, but nobody is bailing water.

### vendor lock-in
**Meaning:** A situation in which leaving a supplier is so costly or difficult that you stay even when better options exist. Proprietary data formats, unique APIs, contracts and staff habits all add to it.
**Usage:** "Avoid vendor lock-in by keeping a nightly export in a plain format."
**Related:** switching costs, build vs buy, open core, frontend cloud
**Plain:** Being stuck with a supplier because changing would cost too much.
**Simple:** A printer that only takes its maker's cartridges.

### switching costs
**Meaning:** Everything a customer must spend to move to another product: money, data migration, retraining, broken integrations and risk. They protect the current supplier and explain why a slightly better product is often not enough.
**Usage:** "Offer to import their old data for free, the switching costs are what's stopping them."
**Related:** vendor lock-in, moat, customer churn, sales cycle
**Plain:** The money, time and trouble it takes to change to something else.
**Simple:** Changing banks: the new one is nicer, but every payment has to be moved.

### network effect
**Meaning:** The effect that a product becomes more valuable to each user as more people use it. It can make a leader hard to catch, but at the start it works in reverse because an empty network is worth little.
**Usage:** "Chat apps have a network effect, your invoicing tool doesn't."
**Related:** moat, two-sided marketplace, cold start problem, switching costs
**Plain:** Something gets more useful the more people use it.
**Simple:** A telephone: useless if you own the only one.

### two-sided marketplace (platform business)
**Meaning:** A product that connects two groups who need each other, such as drivers and riders, and usually earns a fee per deal. The hard part is the start, when neither group comes without the other.
**Usage:** "Launch the two-sided marketplace in one city, or both sides will find it empty."
**Related:** network effect, marketplace / platform payments, cold start problem, go-to-market
**Plain:** A service that brings two groups together, such as buyers and sellers.
**Simple:** A flea market: no sellers without visitors, and no visitors without sellers.

### cold start problem (chicken-and-egg problem)
**Meaning:** The difficulty of launching something that only becomes useful once it has users, content or data. Common ways out are one narrow niche, supplying one side yourself or being useful to a single user first.
**Usage:** "Solve the cold start problem by filling the first hundred listings yourself."
**Related:** network effect, two-sided marketplace, landing page and waitlist, go-to-market
**Plain:** Something needs users to be useful, but needs to be useful to get users.
**Simple:** A party nobody enters because nobody is dancing yet.

### buyer persona (customer persona)
**Meaning:** A short profile of a typical buyer: role, goals, worries, budget and what triggers a purchase. It describes a person, while an ideal customer profile describes the type of company; both should come from real interviews.
**Usage:** "The buyer persona is the head of finance, so lead with audit trails, not dark mode."
**Related:** ideal customer profile, user persona, customer discovery, value proposition
**Plain:** A description of the typical person who decides to buy your product.
**Simple:** A tailor's dummy built from the measurements of your real customers.

### value proposition
**Meaning:** A clear statement of who a product helps, what result it brings and why it beats the alternatives, including doing nothing. If visitors cannot repeat it after a few seconds, the page is not working yet.
**Usage:** "Our value proposition is invoices paid nine days sooner, not AI-powered finance."
**Related:** positioning, buyer persona, landing page and waitlist, call to action
**Plain:** A plain promise of what customers get and why it is worth it.
**Simple:** "Pizza at your door in thirty minutes" says more than "quality food solutions".

### positioning (product positioning)
**Meaning:** Choosing which category, customer and comparison a product is seen in, so its strengths are obvious. The same tool can look overpriced in one category and cheap in another.
**Usage:** "Change the positioning from project tool to audit tool and the price stops being a problem."
**Related:** value proposition, ideal customer profile, moat, go-to-market
**Plain:** Deciding how people should see a product and what they compare it with.
**Simple:** The same bread sells as a snack at the station and as dinner at the bakery.

### sales funnel (conversion funnel)
**Meaning:** A model of the steps from first contact to purchase, with people dropping out at each stage. Measuring every step shows where work pays off, because more traffic does not fix a broken checkout.
**Usage:** "The funnel leaks at email confirmation, not at the price page."
**Related:** conversion rate, sales lead, free trial, cart abandonment
**Plain:** The steps people take on the way to buying, with fewer left at each step.
**Simple:** A sieve with several layers: look at which one holds back the most.

### sales lead (qualified lead)
**Meaning:** A person or company that may become a customer because they showed interest or match the target profile. Teams qualify leads by need, budget and timing so that sales does not chase everyone who downloaded a PDF.
**Usage:** "That's a lead, not a customer, they haven't even told us the problem."
**Related:** sales funnel, CRM, ideal customer profile, cold outreach
**Plain:** Someone who might buy from you.
**Simple:** A nibble on the fishing line, not yet a fish in the boat.

### cold outreach (cold email)
**Meaning:** Contacting potential customers who do not know you, by email, phone or message. Short, specific messages to well-chosen people work best, and privacy and anti-spam rules limit what is allowed, differently in each country.
**Usage:** "Send cold outreach to twenty clinics by hand before you automate anything."
**Related:** sales lead, ideal customer profile, customer discovery, CRM
**Plain:** Writing to or calling possible customers who have never heard of you.
**Simple:** Knocking on a stranger's door: have a good reason ready before it opens.

### upsell and cross-sell
**Meaning:** Selling existing customers a bigger plan, the upsell, or an additional product, the cross-sell. It is usually cheaper than winning new customers and is what pushes net revenue retention above 100 percent.
**Usage:** "The upsell appears when they hit the member limit, not on day one."
**Related:** net revenue retention, per-seat pricing, pricing plan, customer churn
**Plain:** Getting a customer to buy the larger version or something extra.
**Simple:** "Large coffee? A biscuit with that?"

### value-based pricing
**Meaning:** Setting a price by what the result is worth to the customer rather than by cost or competitors. It requires knowing how much time or money the product really saves.
**Usage:** "It saves them a full-time clerk, so use value-based pricing instead of ten a month."
**Related:** outcome-based pricing, per-seat pricing, value proposition, gross margin
**Plain:** Asking a price that matches what the customer gains from it.
**Simple:** A locksmith at midnight charges for getting you in, not for two minutes of work.

### CRM (customer relationship management)
**Meaning:** Software, and the practice around it, for keeping contacts, conversations, deals and follow-ups with customers in one place. It is only as good as what people enter, so integrations that fill it automatically matter.
**Usage:** "Push every demo request into the CRM with its source."
**Related:** sales lead, sales funnel, sales cycle, ERP
**Plain:** A shared notebook that tracks a company's contacts and deals with customers.
**Simple:** A shopkeeper who remembers every regular's name, last order and complaint.

### ERP (enterprise resource planning)
**Meaning:** Large business software that runs core processes such as accounting, purchasing, stock, production and staff on shared data. Integrations with it are often slow and full of custom fields, so plan them as projects.
**Usage:** "The customer's ERP exports orders once a night, so real time isn't possible."
**Related:** CRM, B2B SaaS, sales cycle, inventory management
**Plain:** One big system that runs a company's money, stock and orders.
**Simple:** One stock book shared by the kitchen, the buyer and the cashier, instead of three that never agree.

### RFP (request for proposal)
**Meaning:** A document in which an organization describes what it needs and asks suppliers for offers, often with long requirement lists and a fixed scoring scheme. Answering takes effort, and one may be written with a favorite supplier in mind.
**Usage:** "We'll skip this RFP, the requirements read like a competitor's feature list."
**Related:** sales cycle, security questionnaire, statement of work, B2B
**Plain:** A formal invitation to suppliers to send an offer.
**Simple:** Asking five builders for quotes with the same drawing in hand.

### statement of work (SOW)
**Meaning:** A document that fixes scope, deliverables, schedule, price and acceptance for a specific project, often under a general master services agreement. What is not written down becomes an argument later.
**Usage:** "Data migration isn't in the statement of work, so quote it separately."
**Related:** RFP, acceptance criteria, scope creep, non-disclosure agreement
**Plain:** A written agreement on exactly what will be delivered, when and for how much.
**Simple:** The builder's list saying three doors and two windows, so nobody argues about a fourth.

### build vs buy
**Meaning:** The decision whether to develop something yourself or use an existing product. Building costs years of maintenance, not only the first version, so it pays mainly where the part sets you apart.
**Usage:** "Build vs buy for login is easy: buy it, nobody picks us for our password reset."
**Related:** total cost of ownership, vendor lock-in, not invented here, opportunity cost
**Plain:** Deciding whether to make something yourself or pay for a ready-made one.
**Simple:** Baking your own bread for the restaurant, but not milling the flour.

### total cost of ownership (TCO)
**Meaning:** All costs of a system over its life, including setup, hosting, staff time, training, upgrades and leaving it again, not only the purchase price. It often reverses which option looks cheap.
**Usage:** "Self-hosting is free until you add on-call, so compare the total cost of ownership."
**Related:** build vs buy, tech debt, vendor lock-in, unit economics / cost per request
**Plain:** What something really costs over all the years you use it.
**Simple:** A cheap printer that eats expensive ink.

### open core
**Meaning:** A business model in which the main product is open source while extra features, often for companies, are sold under a commercial license. Tension arises over which features belong in the free part.
**Usage:** "Single sign-on is in the paid tier, typical open core."
**Related:** open source software, source-available license, dual licensing, enterprise readiness
**Plain:** Giving away the basic software and selling the extras.
**Simple:** A free museum where the special exhibition costs money.

### source-available license (Business Source License, fair source)
**Meaning:** A license that lets people read and often modify the code but restricts some uses, such as offering it as a competing service. It does not meet the Open Source Definition, although it is often mistaken for open source.
**Usage:** "It's source-available, not open source, so legal must check whether we may host it."
**Related:** open core, software license, copyleft, vendor lock-in
**Plain:** You may look at the code, but you may not do everything with it.
**Simple:** A cookbook you may cook from at home but not open a restaurant with.

### dual licensing (commercial plus open source license)
**Meaning:** Offering the same code under two licenses, typically a strong copyleft one for free and a paid one for companies that cannot accept its terms. The seller needs the rights to all contributions, often through a CLA.
**Usage:** "We can't ship under the GPL, so take the commercial half of their dual licensing."
**Related:** copyleft, software license, open core, CLA
**Plain:** Offering the same software under a free set of rules or a paid one.
**Simple:** Sharing a photo free with credit, or for a fee without it.

### enshittification (platform decay)
**Meaning:** A term for platforms that first serve users well, then favor business customers at users' expense, and finally squeeze both for their own profit.
**Usage:** "More ads, worse search and a paid API, that's enshittification by the book."
**Related:** vendor lock-in, dark patterns in games, switching costs, network effect
**Plain:** A service getting worse step by step once people depend on it.
**Simple:** A free bar that waters down the drinks once every other bar has closed.

### forward deployed engineer (FDE)
**Meaning:** An engineer who works closely with a customer to integrate and adapt a product in their environment, then feeds what they learn back into it. The risk is turning into a custom software shop.
**Usage:** "Send a forward deployed engineer for the first month and turn what they script into features."
**Related:** design partner, enterprise readiness, AI-native product, sales cycle
**Plain:** An engineer who works at the customer's side to make the product fit.
**Simple:** A tailor who comes to your house rather than posting you a suit.

### developer relations (DevRel, developer advocacy)
**Meaning:** Work that connects a company with developers who use its product through docs, samples, talks, support and community, and carries their feedback inside. Its effect is real but hard to tie to single sales.
**Usage:** "DevRel found that everyone fails at step two of the quickstart."
**Related:** SDK, API documentation, product-led growth, build in public
**Plain:** People who help outside programmers use a company's tools and listen to them.
**Simple:** A park ranger who shows visitors the trails and reports the broken bridges.

### shadow IT (shadow AI)
**Meaning:** Software, accounts or devices that staff use without the IT department knowing or approving. It usually points to a real need, but company data ends up where nobody secures it, backs it up or can delete it.
**Usage:** "Half the sales team pastes contracts into a private chatbot, that's shadow IT."
**Related:** security questionnaire, SSO, vendor lock-in, least privilege
**Plain:** Tools people use at work without telling the IT department.
**Simple:** Employees bringing their own kettle because the kitchen is too far, until a fuse blows.

### terms of service (ToS, EULA)
**Meaning:** The contract between a provider and its users about permitted use, payment, liability and ending the account. An end-user license agreement does the same for installed software. Copied templates often contradict what the product really does.
**Usage:** "The terms of service forbid scraping, so ask for API access."
**Related:** software license, privacy policy, SLA, statement of work
**Plain:** The rules you accept when you use a service or program.
**Simple:** The house rules at the swimming pool that you accept by walking in.

### lean startup (build-measure-learn)
**Meaning:** A method for building companies: turn assumptions into small experiments, measure real behavior and decide whether to continue or change course. It is about learning cheaply, not about shipping poor quality.
**Usage:** "The lean startup way is to test the price first, since that's our riskiest guess."
**Related:** MVP, business pivot, fake door test, customer discovery
**Plain:** Building a business in small tests so mistakes stay cheap.
**Simple:** Tasting the soup after every pinch of salt instead of at the table.

### fake door test (painted door test)
**Meaning:** An experiment that shows a button or page for a feature that does not exist yet and counts how many people try it. Say honestly right afterwards that it is not available, or trust suffers.
**Usage:** "Run a fake door test for the calendar sync before we spend six weeks on it."
**Related:** landing page and waitlist, lean startup, A/B test, call to action
**Plain:** Offering something that isn't built yet to see whether people want it.
**Simple:** A menu listing a new dish as "coming soon" to see how many ask for it.
