# Analytics and business intelligence

Dashboards, metrics and reporting terms.

### business intelligence (BI)
**Meaning:** The practice and tools for turning company data into reports, dashboards and analyses that support decisions. It usually draws on a data warehouse with agreed definitions, and answers what happened and where, more than predicting what comes next.
**Usage:** "That report belongs in the BI tool, not in a spreadsheet someone emails around."
**Related:** data warehouse, dashboard, semantic layer, self-service analytics
**Plain:** Using a company's own records to show how things are going, so people can decide what to do.
**Simple:** A bakery checks which breads sold out on Saturdays before deciding how many to bake.

### dashboard
**Meaning:** A page of charts and key numbers that answers recurring questions from regularly refreshed data. A good one serves a defined audience and decision, states how fresh the data is and shows comparisons such as targets or earlier periods.
**Usage:** "The dashboard still shows yesterday's revenue, did the refresh fail?"
**Related:** business intelligence (BI), KPI (key performance indicator), drill-down, data freshness
**Plain:** One screen that shows the most important numbers as charts, updated regularly.
**Simple:** A car's instrument panel: speed and fuel at a glance, without opening the hood.

### KPI (key performance indicator)
**Meaning:** One of the few measures a team or company uses to judge progress toward its goals, usually with a target, owner and review rhythm. People optimize what is judged, so pair it with checks against gaming.
**Usage:** "Support's KPI is resolution time, which is why tickets get closed too early."
**Related:** metric, north star metric, OKR, Goodhart's law
**Plain:** An important number that shows whether a team is doing well. KPI means key performance indicator.
**Simple:** A runner training for a race watches their time per mile, not how many socks they own.

### metric
**Meaning:** A defined calculation over data tracked through time, such as weekly active customers, with rules for filters, time zone and grain. Two teams using the same name with different rules is a common source of conflicting reports.
**Usage:** "Finance and product count 'active customer' differently, so agree on the metric first."
**Related:** metric definition (metric tree), KPI (key performance indicator), dimension vs measure, semantic layer
**Plain:** A number you calculate the same way again and again to follow how something changes.
**Simple:** Weighing yourself each Monday morning on the same scale: change the rules and the numbers stop being comparable.

### north star metric
**Meaning:** A single measure chosen to reflect the value a product delivers to users and to guide priorities, such as completed bookings for a booking service. It is supported by input metrics teams can influence and by guardrail metrics.
**Usage:** "Signups aren't our north star, weekly completed orders are."
**Related:** KPI (key performance indicator), input metric, guardrail metric, vanity metric
**Plain:** The one number a company agrees best shows that customers are getting real value.
**Simple:** A lending library might follow books actually borrowed, not how many are on the shelves.

### vanity metric
**Meaning:** A number that looks impressive but guides no decision, such as total signups ever, which can only rise. Useful alternatives tie to behavior and comparisons, like the share of new users still active after a month.
**Usage:** "Total downloads is a vanity metric, show me who's still using it."
**Related:** north star metric, retention (user retention), conversion rate, cohort analysis
**Plain:** A figure that sounds good but doesn't tell you what to do.
**Simple:** Counting everyone who ever walked into a shop says little if nobody buys or comes back.

### dimension vs measure
**Meaning:** In analytics, a dimension is a descriptive attribute you group or filter by, such as country or product, and a measure is a number you aggregate, such as revenue or quantity. Warehouse models and BI tools treat them differently.
**Usage:** "Order ID is a dimension here, stop summing it."
**Related:** fact table, dimension table, aggregation, star schema
**Plain:** One kind of column says what group something belongs to, the other is the amount you add up.
**Simple:** In "sales per city", city is how you sort the piles and sales is what you count in each.

### drill-down
**Meaning:** Moving from a summary number into finer detail along a hierarchy, such as from yearly sales to months, then to single orders. It helps locate what drives a change, provided the underlying data keeps that level of detail.
**Usage:** "Drill down from the total and you'll see the drop is all in one region."
**Related:** slice and dice, dashboard, granularity, hierarchy
**Plain:** Clicking a total to see the smaller parts that make it up.
**Simple:** Zooming into a map from country to city to street to find where the traffic jam is.

### slice and dice
**Meaning:** Looking at the same measures through different filters and groupings, for example revenue by region, then by product for one quarter. It comes from multidimensional analysis and is what pivot tables and BI explorers are made for.
**Usage:** "Give them the clean table and they can slice and dice it however they like."
**Related:** drill-down, pivot table, OLAP cube, dimension vs measure
**Plain:** Rearranging and filtering the same figures to look at them from different angles.
**Simple:** Sorting one pile of receipts by shop, then by month, to see where the money went.

### ad hoc query
**Meaning:** A one-off query written to answer a specific question right now, outside the prepared reports. It is quick but often skips testing and agreed definitions, so results that get reused should move into a maintained model.
**Usage:** "I ran an ad hoc query for the sales lead, don't treat that number as official."
**Related:** SQL, self-service analytics, data model, metric definition (metric tree)
**Plain:** A quick question asked of the data once, when no ready report answers it. Ad hoc means made for this occasion.
**Simple:** Rummaging through the photo box to answer "when did we last visit the coast?"

### self-service analytics
**Meaning:** Letting business users explore data and build reports themselves with governed datasets and friendly tools, without waiting for an analyst. It needs documented, trustworthy models, or people produce confident but conflicting numbers.
**Usage:** "Self-service only works once the core tables have clear column descriptions."
**Related:** business intelligence (BI), semantic layer, data catalog, data governance
**Plain:** People who aren't data experts can look up answers in company data on their own.
**Simple:** A salad bar: the kitchen prepares clean ingredients and guests assemble their own plate.

### data analyst
**Meaning:** A person who answers business questions with SQL queries, spreadsheets, statistics and visualizations, and explains what the results mean for a decision. The work includes clarifying the question and checking data quality as much as charting.
**Usage:** "Ask the analyst why churn jumped before we redesign anything."
**Related:** data scientist, analytics engineer, business intelligence (BI), SQL
**Plain:** Someone who digs through a company's data and explains what it shows.
**Simple:** Like a detective for numbers: sales fell, so they gather clues and report the likely reason.

### data scientist
**Meaning:** A person who uses statistics, experiments and machine learning to answer open questions and build predictive models, such as which customers may leave. The role's scope varies widely between companies and overlaps with analyst and ML engineer.
**Usage:** "Get a data scientist to design the test so the result actually means something."
**Related:** machine learning engineer (ML engineer), data analyst, A/B test, predictive model
**Plain:** Someone who uses math and programming to find patterns in data and make predictions.
**Simple:** A doctor who studies many patients' records to estimate who is likely to get ill.

### data engineer
**Meaning:** A person who builds and operates the pipelines and storage that collect, move and prepare data reliably. Their concerns are ingestion, scheduling, schemas, quality checks, cost and access, so that analysts and models get correct data on time.
**Usage:** "The numbers are stale because an ingestion job failed, ping the data engineers."
**Related:** data pipeline, ETL, data warehouse, orchestration
**Plain:** Someone who builds the plumbing that brings data from many places to where people can use it.
**Simple:** The crew that lays and repairs water pipes, so that clean water comes out when others turn the tap.

### analytics engineer
**Meaning:** A person who turns raw warehouse data into clean, documented, tested tables and metric definitions, using software practices such as version control and code review, often with SQL tools like dbt. The role sits between data engineer and analyst.
**Usage:** "The analytics engineer added a test so duplicate orders fail the build."
**Related:** dbt, data modeling, data analyst, data engineer
**Plain:** Someone who tidies and organizes a company's data so others can trust and use it easily.
**Simple:** The person who arranges a warehouse's goods on labeled shelves so pickers find the right item.

### machine learning engineer (ML engineer)
**Meaning:** A person who turns models into reliable software: training pipelines, feature processing, deployment, serving, monitoring and retraining. The focus is on making a model work in production, not only on improving its score in a notebook.
**Usage:** "It works in the notebook, now an ML engineer has to make it serve thousands of requests."
**Related:** MLOps, model serving, data scientist, model drift
**Plain:** Someone who takes an AI model and makes it run dependably inside real products.
**Simple:** A chef invents the dish, and this person sets up the kitchen that serves it hundreds of times a night.

### AI engineer
**Meaning:** A developer who builds applications on existing foundation models, working with prompts, retrieval, tool calling, agents and evaluation. Training models from scratch is usually not part of the job, unlike classic machine learning roles.
**Usage:** "The AI engineer set up evals before touching the prompt again."
**Related:** foundation model, retrieval-augmented generation, evals, machine learning engineer (ML engineer)
**Plain:** A programmer who makes products using ready-made AI.
**Simple:** An electrician doesn't build power stations, but wires the electricity into a house so it does useful things.

### prompt engineer
**Meaning:** A person, or a role within a job, focused on writing, structuring and testing model instructions and context against evaluation cases. In many teams it is a skill of developers and domain experts more than a separate position.
**Usage:** "We don't have a prompt engineer, whoever owns the feature maintains its prompt and evals."
**Related:** prompt engineering, context engineering, evals, system prompt
**Plain:** Someone whose work is writing instructions that get good results from AI, and checking that they do.
**Simple:** Like writing a recipe, trying it on several cooks and rewording the step everyone gets wrong.

### single source of truth
**Meaning:** The one agreed place or definition from which a number or record is taken, so reports match. In analytics this is usually a governed warehouse table or semantic layer that dashboards reuse instead of recalculating their own version.
**Usage:** "Revenue comes from the finance model only, that's our single source of truth."
**Related:** semantic layer, metric definition (metric tree), data governance, master data
**Plain:** Everyone looks up a figure in the same place, so they don't argue with different versions.
**Simple:** One shared family calendar on the fridge instead of four private ones that disagree.

### metric definition (metric tree)
**Meaning:** A metric definition is the written rule for calculating a number: source, filters, time grain and owner. A metric tree breaks a top metric into the drivers that produce it, such as revenue into customers times average spend.
**Usage:** "Walk down the metric tree and we'll see whether traffic or order size moved."
**Related:** metric, semantic layer, north star metric, single source of truth
**Plain:** The exact recipe for a number, and a diagram of the smaller numbers that feed into it.
**Simple:** Shop takings equal visitors, times the share who buy, times what each spends, so you can see which part slipped.

### double counting (join fan-out)
**Meaning:** Inflated totals caused by joining tables where one row matches several, so values are repeated before being summed, for example an order total copied onto each item line. Aggregate to the right grain before joining and compare totals with the source.
**Usage:** "Revenue tripled after the join, that's fan-out from the payments table."
**Related:** join, grain, aggregation, data quality check
**Plain:** The same amount gets added more than once because of how two tables were combined.
**Simple:** A family of four each reports the household's one rent payment, and you add it up four times.

### cohort analysis
**Meaning:** Grouping users by a shared starting point, usually signup month, and following each group over time. It separates changes in newer users' behavior from the effect of overall growth, which averages across everyone can hide.
**Usage:** "Cohorts since the new onboarding keep better, even though the overall average looks flat."
**Related:** retention (user retention), churn rate, funnel analysis (conversion funnel), segmentation
**Plain:** Following people who started at the same time to see how each group behaves later.
**Simple:** Comparing this year's school intake with last year's at the same age, instead of averaging the whole school.

### retention (user retention)
**Meaning:** The share of a group of users who come back or stay active after a given time, such as seven or thirty days after signup. Results depend heavily on what counts as active and whether the day is measured exactly or as a window.
**Usage:** "Day-30 retention is flat, so the new signups aren't sticking."
**Related:** churn rate, cohort analysis, DAU and MAU (daily active users, monthly active users), engagement
**Plain:** How many people keep using something after they first try it.
**Simple:** Of the people who joined a gym in January, how many still turn up in March.

### churn rate
**Meaning:** The share of customers, or of recurring revenue, lost during a period, usually relative to the amount at its start. Definitions differ on cancellations, pauses and inactivity, so state which one you report.
**Usage:** "Monthly churn went up after the price change, split it by plan."
**Related:** retention (user retention), cohort analysis, ARPU (average revenue per user), customer lifetime value
**Plain:** How many customers stop paying or leave in a given time.
**Simple:** A bucket with a hole: it tells you how much water drains out each month while you keep pouring.

### funnel analysis (conversion funnel)
**Meaning:** Measuring how many users get through each step of a sequence, such as visit, sign up, add payment, purchase, to find where most drop out. Results depend on the time window and whether steps must happen in order.
**Usage:** "The funnel shows most people quit at the address form."
**Related:** conversion rate, event tracking (product analytics), drop-off, A/B test
**Plain:** Counting how many people make it through each stage and where they give up.
**Simple:** A hundred people get in line, sixty reach the counter and twenty buy: look where they left.

### conversion rate
**Meaning:** The share of visitors or users who complete a wanted action, such as buying or signing up. The denominator matters: per visit and per person give different numbers, and small samples swing widely by chance.
**Usage:** "Is that conversion rate per session or per unique user?"
**Related:** funnel analysis (conversion funnel), A/B test, sessionization, statistical significance
**Plain:** Out of everyone who came, how many did what you hoped.
**Simple:** If 100 people taste a sample and 8 buy the jar, the rate is 8 in 100.

### DAU and MAU (daily active users, monthly active users)
**Meaning:** Counts of distinct users active on a day (DAU) and within a month, often the last 30 days (MAU). The definition of active and how people are identified across devices change the numbers considerably.
**Usage:** "DAU jumped because a background sync now fires an event, that's not real usage."
**Related:** stickiness (DAU/MAU ratio), retention (user retention), event tracking (product analytics), unique users
**Plain:** How many different people use a product each day and each month.
**Simple:** A café counts faces, not cups: someone who orders three coffees today is one visitor.

### stickiness (DAU/MAU ratio)
**Meaning:** Daily active users divided by monthly active users, usually averaged over days, showing how often monthly users return. It suits products meant for daily use and misleads for ones people naturally need only now and then.
**Usage:** "Stickiness is low, but it's a tax tool, nobody should be using it daily."
**Related:** DAU and MAU (daily active users, monthly active users), retention (user retention), engagement, north star metric
**Plain:** How regularly the people who use something each month actually come back day to day.
**Simple:** If a newsstand has 100 monthly customers and 50 appear on a typical day, half show up daily.

### sessionization
**Meaning:** Grouping a user's raw events into visits, typically starting a new session after a set period of inactivity, such as 30 minutes. It is done in queries or streaming jobs, and the chosen gap changes session counts and durations.
**Usage:** "Sessionize the clickstream with a 30-minute gap before computing time on site."
**Related:** clickstream, window function, event tracking (product analytics), session window
**Plain:** Cutting a long list of someone's clicks into separate visits, based on pauses.
**Simple:** Your walk log counts a new outing after you've stopped for a long while, not after each traffic light.

### event tracking (product analytics)
**Meaning:** Recording user actions as named events with properties and timestamps, such as a checkout started with a cart value, to analyze how a product is used. Collect only what is needed, respect consent and avoid personal data in properties.
**Usage:** "Fire an event when the export finishes, not when the button is clicked."
**Related:** tracking plan, clickstream, funnel analysis (conversion funnel), user consent
**Plain:** The app notes what people do in it, so the team can see which features get used.
**Simple:** A museum tallying which rooms visitors enter, to learn what draws them.

### tracking plan
**Meaning:** A shared document or schema listing which events and properties to record, what each means, when it fires and who owns it. It keeps names consistent across platforms and lets tools reject events that don't match.
**Usage:** "Add the new event to the tracking plan first, or we'll get three spellings of it."
**Related:** event tracking (product analytics), data contract, schema validation, naming convention
**Plain:** An agreed list of which user actions to record and what to call them.
**Simple:** Before a bird count, everyone agrees on the species names and what counts as a sighting.

### clickstream
**Meaning:** The time-ordered record of a user's page views, clicks and other interactions in a site or app. It is high-volume and noisy, with bots and duplicates to filter, and feeds sessionization, funnels and recommendation models.
**Usage:** "Filter bot traffic out of the clickstream before training on it."
**Related:** sessionization, event tracking (product analytics), bot filtering, streaming data
**Plain:** The trail of everything someone clicked and viewed, in order.
**Simple:** Footprints in fresh snow showing which way a visitor wandered around the garden.

### attribution model (multi-touch attribution)
**Meaning:** Rules or a statistical model that divide credit for a conversion among the marketing contacts before it, for example all to the last click or shared across several. It is limited by missing tracking and shows correlation, not proof of cause.
**Usage:** "Last-click gives search all the credit, try a multi-touch model and an incrementality test."
**Related:** conversion rate, incrementality testing, marketing mix modeling, event tracking (product analytics)
**Plain:** Deciding which ad or message should get the credit when someone finally buys.
**Simple:** Several teammates passed the ball before the goal: do you praise only the scorer or share it?

### RFM analysis (recency, frequency, monetary)
**Meaning:** A simple customer segmentation that scores each one by how recently they bought, how often and how much they spent. The combined scores pick out groups such as loyal regulars or lapsing big spenders, without any machine learning.
**Usage:** "Run RFM and send the win-back offer to high spenders who haven't ordered in months."
**Related:** segmentation, churn rate, customer lifetime value, quantile
**Plain:** Ranking customers by their last purchase, how often they buy and how much they pay.
**Simple:** A florist notes who came in lately, who comes weekly and who spends most, then decides whom to thank.

### ARPU (average revenue per user)
**Meaning:** Revenue in a period divided by the number of users in it. The result depends on whether users means all, active or only paying ones (then often called ARPPU), and an average can hide a few very large customers.
**Usage:** "ARPU rose, but only because many free users left."
**Related:** churn rate, DAU and MAU (daily active users, monthly active users), customer lifetime value, median
**Plain:** How much money the product makes per user on average. ARPU means average revenue per user.
**Simple:** Ten people at a fair spend 50 dollars in total, so that's 5 each, even if one spent nearly all of it.

### year-over-year (YoY, MoM)
**Meaning:** A comparison of a metric with the same period one year earlier, which cancels out repeating seasonal swings. Month-over-month (MoM) compares with the previous month, reacting faster but mixing real change with season and month length.
**Usage:** "Signups dropped from December to January, but year-over-year they're up, so it's just the usual holiday dip."
**Related:** seasonality, CAGR, leading vs lagging indicator
**Plain:** Year-over-year means comparing now with the same time last year. Month-over-month compares with last month.
**Simple:** An ice cream stand compares this July with last July, not with this January, when hardly anyone buys ice cream anyway.

### CAGR (compound annual growth rate)
**Meaning:** The constant yearly growth rate that would take a value from its starting point to its end point over several years, computed as (end / start) to the power of 1 / years, minus 1. It hides any ups and downs in between.
**Usage:** "Don't average the yearly percentages, report the CAGR from the first year to the last."
**Related:** year-over-year, log scale axis, trend
**Plain:** CAGR, short for compound annual growth rate, is the steady yearly growth that would get you from the starting number to the final one, even if the real path was bumpy.
**Simple:** You drove a bumpy route at changing speeds. CAGR is the one cruise control speed that gets you there in the same time.

### Pareto principle (80/20 rule)
**Meaning:** The observation that a small share of causes often produces most of an effect, such as a few customers bringing most revenue or a few columns causing most quality errors. Analysts use it to decide what to examine first, and check the actual split instead of assuming 80/20.
**Usage:** "Run a Pareto on the error types, I bet three of them cause nearly all the failed loads."
**Related:** bar chart, segmentation, root cause analysis
**Plain:** A few things often cause most of the result. Finding those few shows where effort pays off most.
**Simple:** In a wardrobe full of clothes, you wear the same handful of favorites most days.

### descriptive, predictive and prescriptive analytics
**Meaning:** Three levels of analysis: descriptive summarizes what happened, predictive estimates what is likely to happen next, and prescriptive recommends what to do about it. Each level builds on the data and trust of the one before and usually costs more to do well.
**Usage:** "We're still shaky on descriptive, so let's fix the dashboards before anyone promises prescriptive recommendations."
**Related:** dashboard, demand forecasting, root cause analysis
**Plain:** These are three questions about data: what happened, what will probably happen, and what should we do.
**Simple:** A weather report says it rained yesterday, the forecast says rain tomorrow, and the advice says take an umbrella.

### root cause analysis (metric drop investigation)
**Meaning:** Working out why a metric changed by checking the data is correct first, then splitting the number by dimensions such as country, device or funnel step until the change concentrates somewhere. That place is matched against releases, campaigns, outages or tracking changes.
**Usage:** "Orders fell overnight, and breaking it down shows it's only the Android app, right after the new release."
**Related:** drill-down, segmentation, funnel analysis, data downtime
**Plain:** When an important number suddenly changes, you cut it into smaller pieces until you find where the problem sits and why.
**Simple:** The water bill jumps, so you check room by room until you find the toilet that keeps running.

### data storytelling
**Meaning:** Presenting an analysis as a clear argument: the question, the key finding, the evidence in a few well-chosen charts and the action it suggests. Analysts use it so busy readers reach the conclusion without digging through every table.
**Usage:** "Lead with the recommendation and one chart, the other twenty can go in the appendix."
**Related:** data visualization, dashboard, data literacy
**Plain:** Data storytelling means explaining what the numbers say and why it matters, in an order people can follow.
**Simple:** A doctor doesn't hand you raw lab values. They say your iron is low, show the one number, and tell you what to eat.

### data visualization
**Meaning:** Turning data into charts and other graphics so that patterns, comparisons and outliers can be seen. Analysts pick the chart type by the question asked and encode values mainly by position and length, which people judge more accurately than area or color.
**Usage:** "The table hides it, but one quick visualization shows the spike every Monday morning."
**Related:** bar chart, line chart, dashboard, data storytelling
**Plain:** Data visualization means drawing numbers as pictures, such as bars or lines, so you can spot what matters quickly.
**Simple:** A fever chart by the hospital bed shows at a glance that the temperature is falling, without reading each measurement.

### bar chart
**Meaning:** A chart that compares values across categories with bars whose length shows the amount. The value axis should start at zero, and sorting the bars by value makes ranking easy to read. Horizontal bars work well for long category names.
**Usage:** "Swap that pie for a sorted bar chart so we can actually see which region is second."
**Related:** stacked bar chart, histogram, pie chart
**Plain:** A bar chart shows amounts as bars next to each other. The longer the bar, the bigger the number.
**Simple:** Line up stacks of coins for each friend's savings, and the tallest stack is instantly obvious.

### line chart
**Meaning:** A chart that connects data points in order, usually over time, so trends, seasonality and sudden changes stand out. It suits continuous sequences rather than unrelated categories, and gaps in the data should show as gaps instead of being silently bridged.
**Usage:** "Put daily active users on a line chart and mark the release dates."
**Related:** sparkline, trend, dual-axis chart
**Plain:** A line chart shows how a number goes up and down over time.
**Simple:** Marking a child's height on a wall each birthday and connecting the marks shows how fast they grow.

### scatter plot
**Meaning:** A chart that draws one dot per row, placed by two numeric columns, to reveal correlation, clusters and outliers. In exploratory analysis and model debugging it often shows curved patterns that a single correlation number would miss. A pattern alone doesn't prove cause.
**Usage:** "Scatter predicted against actual price, the model is clearly way off on the expensive houses."
**Related:** correlation, outlier, heatmap
**Plain:** A scatter plot puts a dot for every item based on two measurements, so you can see whether they move together.
**Simple:** Plot each person's height against shoe size. The dots climb together, because taller people tend to have bigger feet.

### histogram
**Meaning:** A chart that splits one numeric column into ranges called bins and draws a bar for how many rows fall in each. Analysts use it to see skew, gaps, multiple peaks and suspicious values. The bin width can change the apparent shape a lot.
**Usage:** "Plot a histogram of order values before you quote an average, it's very skewed."
**Related:** box plot, violin plot, outlier, bar chart
**Plain:** A histogram shows how often values fall into each range, such as how many people are in each age group.
**Simple:** Sort exam papers into piles for each score range. The height of each pile shows where most students landed.

### box plot
**Meaning:** A compact summary of a distribution: a box from the first to the third quartile, a line at the median, whiskers showing the typical range and separate dots for outliers. Placing several side by side compares groups quickly, but it hides multiple peaks.
**Usage:** "The box plot per warehouse shows one of them has a much wider delivery time spread."
**Related:** median, outlier, violin plot, histogram
**Plain:** A box plot shows where the middle half of the values lie, the middle value itself, and any unusual ones.
**Simple:** For runners' finishing times, the box holds the middle half of the pack, and lone dots mark the unusually fast or slow.

### heatmap
**Meaning:** A grid where each cell is colored by its value, used for correlation matrices, activity by weekday and hour, or retention cohorts. It shows patterns across two dimensions at once. The color scale needs care, because small differences in shade are hard to read.
**Usage:** "The heatmap of logins by hour and weekday shows the traffic peak on Monday mornings."
**Related:** correlation matrix, cohort analysis, choropleth map
**Plain:** A heatmap is a table painted by value, so high and low spots stand out by color.
**Simple:** A calendar where busier days are shaded darker shows your crowded weeks without reading a single number.

### violin plot (density plot)
**Meaning:** A chart showing a smoothed estimate of a distribution's shape, mirrored on both sides for each group, often with the median marked. Unlike a box plot it reveals two or more peaks. The smoothing can suggest values where no data exists.
**Usage:** "The violin plot shows two humps in session length, so we probably have two kinds of users."
**Related:** box plot, histogram, kernel density estimation
**Plain:** A violin plot draws a shape that is wide where many values are and narrow where there are few.
**Simple:** Seen from above, a crowd on a street bulges where people gather, like outside two popular shops, and thins in between.

### stacked bar chart
**Meaning:** A bar chart where each bar is divided into segments for subcategories, showing both the total and its parts. Only the bottom segment and the totals are easy to compare, so a 100% version or separate small charts often work better for shares.
**Usage:** "Use a stacked bar for revenue by plan per month, but don't expect anyone to compare the middle segments."
**Related:** bar chart, pie chart, small multiples
**Plain:** A stacked bar chart splits each bar into colored pieces, showing the total and what it's made of.
**Simple:** Stacks of coins for each month, with different coin colors for rent, food and fun.

### pie chart
**Meaning:** A circle cut into slices whose angles show each category's share of a total. It works for a few parts that add up to the whole, but people compare angles poorly, so a sorted bar chart is usually clearer for similar values or many categories.
**Usage:** "Nine slices is too many for a pie chart, make it bars."
**Related:** bar chart, stacked bar chart, donut chart
**Plain:** A pie chart is a circle divided like a cake, where a bigger slice means a bigger share.
**Simple:** Cut a pizza by how many slices each person ate. It's easy to see who had half, but hard to compare two similar slices.

### choropleth map
**Meaning:** A map that shades regions such as countries or districts by a value. Counts should usually be converted to rates, for example per capita, because otherwise the map mostly shows where people live, and large empty areas dominate the eye.
**Usage:** "The choropleth map of raw orders just shows population, divide by residents first."
**Related:** heatmap, data visualization, geospatial data
**Plain:** A choropleth map colors each area darker or lighter depending on a number for that area.
**Simple:** A country map where regions with more bakeries per thousand people are shaded darker brown.

### Sankey diagram
**Meaning:** A flow diagram in which the width of each band is proportional to the amount moving between stages or categories. It is used for user journeys, budgets or energy flows. With many small paths it quickly becomes tangled, so minor ones are often grouped.
**Usage:** "The Sankey diagram shows most users leave between the signup form and email confirmation."
**Related:** funnel analysis, data visualization, user journey
**Plain:** A Sankey diagram shows how things split and move from one step to the next, with thicker streams meaning more.
**Simple:** Picture a river splitting into branches, where each branch's width shows how much water goes that way.

### sparkline
**Meaning:** A very small line chart without axes or labels, placed beside a number or inside a table cell to show its recent direction. It gives context such as rising, falling or spiky, but isn't meant for reading exact values.
**Usage:** "Add a sparkline next to each KPI so people see whether it's trending down."
**Related:** line chart, scorecard, dashboard
**Plain:** A sparkline is a tiny squiggly line next to a number that shows how it has been changing.
**Simple:** Next to today's temperature, a thumbnail squiggle shows it has been climbing all week.

### log scale axis
**Meaning:** An axis where equal distances represent equal ratios, such as 10, 100 and 1000 evenly spaced. It makes data spanning several orders of magnitude readable and turns constant percentage growth into a straight line. Zero and negative values can't be shown.
**Usage:** "Put latency on a log scale, otherwise the slow tail squashes everything else flat."
**Related:** CAGR, histogram, truncated axis
**Plain:** On a log scale, each step means multiply by something, often ten, instead of adding the same amount.
**Simple:** On a ruler marked 1, 10, 100, 1000, an ant and a skyscraper both fit on the same page.

### truncated axis (misleading chart)
**Meaning:** A value axis that starts above zero, which zooms in on differences and can make small changes look huge. It is especially misleading for bar charts, where length stands for the value. Line charts may reasonably zoom if the axis is clearly labeled.
**Usage:** "Start the bars at zero, that truncated axis makes a tiny difference look like we tripled sales."
**Related:** bar chart, data visualization, data literacy
**Plain:** If a chart's scale doesn't start at zero, small differences can look much bigger than they are.
**Simple:** Photograph two nearly equal towers but crop out everything below the top floor, and one seems twice as tall.

### dual-axis chart
**Meaning:** A chart with two different value axes, usually left and right, that overlays two series with different units. Because the author picks both scales, lines can be made to cross or move together, so two separate charts or indexed values are often safer.
**Usage:** "That dual-axis chart makes it look like ad spend drives signups, just stack two charts instead."
**Related:** line chart, correlation, truncated axis
**Plain:** A dual-axis chart shows two things with their own scales in one picture, which can easily suggest a link that isn't there.
**Simple:** One ruler in centimeters and one in inches, slid around until two unrelated marks happen to line up.

### Tableau
**Meaning:** A commercial business intelligence tool for building interactive charts and dashboards by dragging fields onto a view. It connects to databases and files, and workbooks can be published to a shared server or cloud service for others to filter and explore.
**Usage:** "I'll publish the workbook to Tableau Cloud so sales can filter it themselves."
**Related:** Power BI, dashboard, Data Studio
**Plain:** Tableau is a program for turning data into interactive charts without writing much code.
**Simple:** Drag "region" onto one side and "sales" onto the other, and a chart appears that colleagues can click to filter.

### Power BI
**Meaning:** Microsoft's business intelligence platform for modeling data and building interactive reports, with Power BI Desktop for authoring and an online service for sharing. Calculations use DAX and data preparation uses Power Query. It is widely used in companies already on Microsoft tools.
**Usage:** "Finance already lives in Excel and Teams, so Power BI is the easy choice for reporting."
**Related:** DAX, Power Query, Tableau
**Plain:** Power BI is Microsoft's tool for turning company data into charts and dashboards people can share.
**Simple:** Think of a spreadsheet's charts grown up: they pull fresh numbers from many sources and the whole team sees the same page.

### DAX (Data Analysis Expressions)
**Meaning:** The formula language of Power BI, Analysis Services and Excel's Power Pivot, used to define measures and calculated columns over a data model. Results depend on filter context, meaning the filters and groupings active where a measure is shown.
**Usage:** "Write it as a DAX measure with CALCULATE, so it respects the slicers on the page."
**Related:** Power BI, measure, Power Query
**Plain:** DAX, short for Data Analysis Expressions, is how you write calculations in Power BI, a bit like Excel formulas but for whole tables.
**Simple:** One "total sales" formula shows the right number for each country or month, depending on which part of the report you're looking at.

### Power Query (M language)
**Meaning:** The data import and cleaning tool built into Excel and Power BI. Each step, such as filtering rows or splitting a column, is recorded in the M formula language and replayed on every refresh.
**Usage:** "Do the cleanup in Power Query so it repeats itself when next month's file arrives."
**Related:** Power BI, DAX, data cleaning
**Plain:** Power Query gets data into Excel or Power BI and tidies it up, remembering every step so it can do it again.
**Simple:** Like recording how you sort your receipts once, then having the same steps applied to every new pile.

### Looker and LookML
**Meaning:** Looker is Google Cloud's business intelligence platform, and LookML is its code-based language for defining dimensions, measures and table joins once. Looker generates SQL from these definitions, so everyone's reports share the same metric logic, which lives in version control.
**Usage:** "Don't redefine revenue in the dashboard, add it to the LookML model."
**Related:** semantic layer, Data Studio, metric
**Plain:** Looker is a reporting tool where a team writes down in code what each number means, so all reports agree.
**Simple:** A shared recipe book: everyone who asks for "active customers" gets it cooked the same way.

### Data Studio (Looker Studio)
**Meaning:** Google's web tool for building and sharing dashboards, with a free version and connectors to Google Analytics, BigQuery, spreadsheets and other sources. It was called Looker Studio for several years before returning to its original name, and is separate from Looker, Google's enterprise BI platform.
**Usage:** "The client wants a free dashboard, so I'll hook the spreadsheet up in Data Studio."
**Related:** Looker, Google Analytics, dashboard
**Plain:** Data Studio, for some years named Looker Studio, is Google's tool for making charts and reports from your data in a web browser.
**Simple:** Connect your website's visitor numbers and get a shareable page of charts that updates itself.

### Metabase
**Meaning:** An open-source business intelligence tool that lets people ask questions of a database through a point-and-click query builder or SQL, then save them to dashboards. Teams often choose it for quick self-service reporting with little setup.
**Usage:** "Point Metabase at a read replica and let support build their own questions."
**Related:** Apache Superset, dashboard, self-service analytics
**Plain:** Metabase is a free-to-use tool that lets people look things up in a company database without knowing how to program.
**Simple:** Pick "orders", click "count by month", and a chart appears, no code needed.

### Apache Superset
**Meaning:** An open-source data exploration and dashboard platform from the Apache Software Foundation that queries SQL databases and warehouses directly. It offers a SQL editor, many chart types and role-based access, and teams usually host it themselves.
**Usage:** "We run Superset on top of the warehouse, so there's no extra copy of the data."
**Related:** Metabase, dashboard, data warehouse
**Plain:** Superset is a free program for making dashboards from data stored in databases.
**Simple:** A window onto your database: you ask a question, and the answer comes back as a chart your team can open.

### Grafana
**Meaning:** An open-source tool for dashboards and alerts over time-based data from sources such as Prometheus or SQL databases. Data teams use it to watch pipeline health, for example run durations, row counts, data freshness and consumer lag.
**Usage:** "Add a Grafana panel for Kafka consumer lag with an alert when it keeps climbing."
**Related:** alerting, consumer lag, dashboard
**Plain:** Grafana draws live charts of how systems are doing over time and can warn you when something looks wrong.
**Simple:** Like a car's dashboard for data pipelines: gauges show speed and fuel, and a warning light comes on when trouble starts.

### Google Analytics (GA4)
**Meaning:** Google's web and app analytics service. The GA4 version records user activity as events with parameters, reports on traffic sources, engagement and conversions, and can export raw events to BigQuery for analysis with SQL.
**Usage:** "The standard reports are sampled for this, so query the GA4 export in BigQuery."
**Related:** event, funnel analysis, Data Studio, Amplitude and Mixpanel
**Plain:** Google Analytics counts what visitors do on a website or app, such as where they came from and what they clicked.
**Simple:** A shop's door counter that also notes which street people came from and which shelves they stopped at.

### Amplitude and Mixpanel (PostHog)
**Meaning:** Product analytics tools that collect events from apps and websites and let teams build funnels, retention curves and user segments without writing SQL. PostHog is an alternative with an open-source base that also bundles features such as session replay and feature flags.
**Usage:** "Send the event to Mixpanel and build the onboarding funnel there."
**Related:** event, funnel analysis, retention, Google Analytics
**Plain:** These tools show how people actually use a product, such as where they get stuck or whether they come back.
**Simple:** They can show that many people open the sign-up screen but give up at the step asking for a phone number.

### live connection vs extract (import mode, DirectQuery)
**Meaning:** Two ways a report gets data: a live connection or DirectQuery sends queries to the source each time, while an extract or import stores a copy inside the BI tool. Live data is fresher, but a stored copy is usually faster and spares the source.
**Usage:** "DirectQuery is hammering the warehouse, switch to import mode and refresh every hour."
**Related:** scheduled refresh, Power BI, Tableau
**Plain:** A report can either ask the database every time you open it, or work from a saved copy that is updated now and then.
**Simple:** Checking the live departure board at the station, versus reading the timetable you printed this morning.

### scheduled refresh
**Meaning:** A setting that makes a BI tool reload a report's imported data or extract at fixed times. Analysts watch for failed refreshes, caused by expired passwords or schema changes, because the dashboard then keeps showing old numbers without looking broken.
**Usage:** "The scheduled refresh has been failing since Friday, that's why the numbers haven't moved."
**Related:** live connection vs extract, data downtime, alerting
**Plain:** The report updates its data automatically at set times, such as every morning.
**Simple:** Like a newspaper delivered at six each day. If delivery fails, yesterday's paper is still on the table looking normal.

### embedded analytics
**Meaning:** Charts and dashboards shown inside another application, such as a usage report within a software product's account page, instead of in a separate BI tool. It requires row-level security so each customer sees only their own data.
**Usage:** "We'll embed the dashboard in the admin panel and filter it by tenant ID."
**Related:** row-level security, dashboard, multi-tenancy
**Plain:** The charts appear right inside the app you're already using, not in a separate reporting program.
**Simple:** Your banking app shows a chart of your spending on the same screen as your balance.

### conversational analytics (chat with your data)
**Meaning:** Asking questions about data in plain language and having a language model turn them into queries, results and charts. It works far better with documented tables and defined metrics, and the generated query should be checkable because a confident answer can be wrong.
**Usage:** "Let managers chat with the data, but only through the semantic layer so revenue means one thing."
**Related:** text-to-SQL, semantic layer, large language model
**Plain:** You type a question about your numbers as you'd ask a colleague, and an AI looks them up and answers.
**Simple:** Type "which product sold best last month?" and get a chart, without anyone writing database code for you.

### scorecard (big number tile)
**Meaning:** A dashboard element showing one headline metric as a large number, usually with its change against a previous period or target. Without that comparison readers can't tell whether the value is good, and the time period should be stated.
**Usage:** "Put revenue, orders and churn as scorecards across the top with the change from last month."
**Related:** KPI, sparkline, dashboard
**Plain:** A scorecard is one big number on a screen that tells you at a glance how something is going.
**Simple:** A sports scoreboard shows the score large, and you know instantly who's ahead without reading the match report.

### leading vs lagging indicator
**Meaning:** A leading indicator is an early signal that tends to move before the outcome, such as trial activations, while a lagging indicator records the result afterwards, such as quarterly revenue. Leading ones allow earlier action, but their link to the outcome needs checking.
**Usage:** "Churn is lagging, so track weekly active seats as the leading indicator."
**Related:** KPI, churn, north star metric
**Plain:** Some numbers warn you early about what's coming, others only tell you what already happened.
**Simple:** Dark clouds are an early sign of rain. Puddles show that it already rained.

### data literacy
**Meaning:** The ability of people, not just analysts, to read charts and metrics, ask where numbers come from and recognize traps such as small samples or confusing correlation with cause. Data teams build it through training, documentation and clear reporting.
**Usage:** "Half the debate was about what the percentage means, we need some data literacy sessions."
**Related:** data storytelling, data-driven decision, data dictionary
**Plain:** Data literacy means being comfortable reading numbers and charts and knowing when to doubt them.
**Simple:** Hearing "sales doubled" and asking "from what?", because going from one to two is also doubling.

### data-driven decision
**Meaning:** A choice based mainly on measured evidence, such as experiment results or usage data, rather than intuition or rank. It works when the question and success metric are agreed before looking, otherwise data gets picked to support what someone already wanted.
**Usage:** "Let's make it a data-driven decision: run the test and agree now what result would stop the launch."
**Related:** HiPPO, A/B test, data literacy
**Plain:** A data-driven decision means looking at facts and measurements before choosing, not just going with a hunch.
**Simple:** A café tries a new opening hour for a month and counts customers before deciding whether to keep it.

### data dictionary (column documentation)
**Meaning:** Documentation listing tables and columns with their meaning, data type, units, allowed values and often an owner. Analysts rely on it to pick the right field, for example to know whether an amount includes tax. It goes stale unless updated with schema changes.
**Usage:** "Check the data dictionary, there are three columns called status and they mean different things."
**Related:** data catalog, schema, metadata
**Plain:** A data dictionary is a list that explains what every column of data means.
**Simple:** Like the legend on a map, it tells you what each symbol stands for so you don't guess wrong.

### winsorizing (capping extreme values)
**Meaning:** Replacing values beyond chosen percentiles with the value at that percentile, so a few extremes don't dominate averages or experiment results. Unlike trimming, rows are kept. The cutoff should be set in advance and reported, since real large values can matter.
**Usage:** "Winsorize revenue per user at the 99th percentile before comparing the test groups."
**Related:** outlier, median, A/B test
**Plain:** Very extreme numbers are pulled back to a sensible limit so they don't distort the overall picture.
**Simple:** If one customer spends a fortune, count it as the agreed maximum so they don't make the average customer look rich.

### segmentation
**Meaning:** Splitting users, orders or results into groups that behave differently, by attributes such as country, plan or activity, and analyzing each separately. It can reveal that an overall average hides opposite trends. Very small segments produce noisy numbers.
**Usage:** "Segment the conversion rate by device before deciding the redesign failed."
**Related:** cohort analysis, Simpson's paradox, customer segmentation
**Plain:** Segmentation means dividing people or data into groups to see how each one behaves.
**Simple:** A gym looks at students and retirees separately and finds one group comes mornings and the other evenings.

### data product manager
**Meaning:** A product manager responsible for what a data team builds, such as datasets, dashboards or models, and for whom. They gather needs, set priorities, define quality expectations and check whether the output is actually used.
**Usage:** "Ask the data product manager whether that churn dataset is on the roadmap before you build it."
**Related:** data product, data engineer, stakeholder
**Plain:** This person decides what the data team should make, based on what colleagues or customers really need.
**Simple:** Before anyone builds a report, they ask who will open it and what decision it will help with.

### spreadsheet sprawl (shadow spreadsheet)
**Meaning:** Important figures and logic spread across many personal spreadsheets outside any managed system, with copies that drift apart. Nobody knows which version is right, and formulas go unreviewed. Data teams counter it with shared, trusted datasets and defined metrics.
**Usage:** "Three departments have three different customer counts, classic spreadsheet sprawl."
**Related:** single source of truth, data governance, metric
**Plain:** Key numbers end up in lots of separate files that don't agree with each other.
**Simple:** Every family member keeps their own copy of the holiday budget, and each copy shows a different total.

### HiPPO (highest paid person's opinion)
**Meaning:** A joking name for a decision made on the view of the most senior person in the room instead of evidence. Analysts invoke it to argue for agreeing on metrics and running tests before opinions harden.
**Usage:** "We tested both layouts, so this one doesn't get decided by HiPPO."
**Related:** data-driven decision, A/B test, data literacy
**Plain:** HiPPO, short for highest paid person's opinion, is when the boss's hunch wins over what the numbers show.
**Simple:** The team measured which logo customers prefer, but the director likes the other one, so the other one ships.

### holdout group (holdback)
**Meaning:** A random set of users deliberately kept without one or several changes for a long period, then compared with everyone else. It measures the lasting combined effect of releases, which short experiments can overstate or miss.
**Usage:** "Keep a small holdout for the quarter so we know what all these notification changes add up to."
**Related:** A/B test, control group, incrementality
**Plain:** A few users don't get the new changes for a while, so you can see what difference the changes really make.
**Simple:** To learn whether a new fertilizer helps over a whole season, leave one patch of the garden without it.

### feature flag experiment (experimentation platform)
**Meaning:** A test where a feature flag assigns users to variants at random and an experimentation platform records exposures, compares metrics and reports the statistical uncertainty. It lets teams measure a change's effect and switch it off without a new release.
**Usage:** "Put the new checkout behind a flag and run it as an experiment on a small share of users."
**Related:** A/B test, feature flag, holdout group
**Plain:** A switch turns a new feature on for some users and not others, and a tool compares how each group behaves.
**Simple:** Half the visitors see a green button and half a blue one, and the tool counts which group buys more.
