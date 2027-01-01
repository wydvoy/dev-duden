# Applied machine learning

Everyday uses of machine learning and the terms around them.

### spam filter
**Meaning:** A classifier that separates unwanted messages from wanted ones using signals such as words, links and sender behavior. A classic text classification task, where wrongly blocking real mail costs more than letting some spam through, so the decision threshold is set carefully.
**Usage:** "Raise the spam filter's threshold, it's catching real invoices."
**Related:** naive Bayes, false positive, precision and recall
**Plain:** A spam filter looks at each message and decides whether it's junk.
**Simple:** After seeing many "you won a prize" emails marked as junk, it learns to suspect the next one.

### fraud detection
**Meaning:** Using rules and models to flag suspicious transactions or accounts. Fraud is rare, so accuracy is misleading and teams look at precision, recall and money saved. Labels arrive late and fraudsters adapt, which requires monitoring and retraining.
**Usage:** "The fraud model scores each payment, and anything high goes to manual review."
**Related:** class imbalance, anomaly detection, precision and recall
**Plain:** A system watches for payments or accounts that look like cheating and flags them for a closer look.
**Simple:** A card used at home in the morning and on another continent an hour later gets blocked and checked.

### churn prediction
**Meaning:** Estimating which customers are likely to cancel or stop using a product within a set time, from signals such as declining activity or support complaints. It is useful only if the business can act on the scores, for example with outreach.
**Usage:** "The churn model flags accounts whose logins dropped, so customer success can call them first."
**Related:** churn, uplift modeling, survival analysis
**Plain:** It guesses which customers are about to leave, so the company can try to keep them.
**Simple:** A gym notices a member who came three times a week now hasn't shown up in a month.

### credit scoring
**Meaning:** Predicting how likely a borrower is to repay, from financial history and application data. It is heavily regulated in many places: lenders may have to explain decisions, avoid discrimination and document models, so interpretable methods such as logistic regression remain common.
**Usage:** "Compliance needs reason codes, so the credit scoring model has to be explainable."
**Related:** logistic regression, explainability, algorithmic bias
**Plain:** A model rates how likely someone is to pay back a loan. Laws limit what it may use and require fairness.
**Simple:** A lender weighs past missed payments and current debts into one number, then must be able to say why you were refused.

### customer segmentation
**Meaning:** Grouping customers with similar behavior or value, using rules or clustering on features such as purchase frequency and spend. Teams use the groups to tailor offers and analysis, and check that each segment is stable and something they can act on.
**Usage:** "K-means gave us five customer segments, but marketing can only really act on three."
**Related:** clustering, k-means, RFM analysis, segmentation
**Plain:** Customers are sorted into groups that shop or behave alike, so each group can be treated fittingly.
**Simple:** A shop notices weekly regulars, holiday-only buyers and bargain hunters, and sends each a different newsletter.

### customer lifetime value prediction (CLV, LTV)
**Meaning:** Estimating the total revenue or profit a customer is expected to bring over their relationship with a business, from purchase history and retention patterns. It guides how much to spend on acquiring and keeping customers, and carries large uncertainty for new ones.
**Usage:** "Predicted LTV is lower than acquisition cost for that channel, so cut the spend."
**Related:** churn prediction, survival analysis, customer acquisition cost
**Plain:** It estimates how much money a customer will bring in over all the time they stay.
**Simple:** A coffee shop figures a daily regular who stays for years is worth far more than one free welcome cup.

### demand forecasting
**Meaning:** Predicting future sales or usage from history plus factors such as season, price, promotions and holidays, so stock, staff and capacity can be planned. Forecasts should come with ranges, and past stockouts hide demand because nothing could be sold.
**Usage:** "The demand forecast missed the promotion, so add the campaign calendar as a feature."
**Related:** time series, seasonality, forecast horizon
**Plain:** It estimates how much of something people will want, so there's neither too much nor too little.
**Simple:** A bakery bakes extra before a holiday weekend because sales jumped at that time in past years.

### predictive maintenance
**Meaning:** Using sensor readings such as vibration, temperature or current to predict when equipment is likely to fail, so it can be serviced before breaking. Real failures are rare, so teams often model anomalies or remaining useful life.
**Usage:** "The vibration trend on pump four triggered a predictive maintenance ticket."
**Related:** anomaly detection, time series, survival analysis
**Plain:** Machines are watched through sensors, and a model warns that a part is wearing out before it breaks.
**Simple:** A washing machine that starts shaking more each week gets its bearing replaced before it fails mid-load.

### lead scoring
**Meaning:** Ranking sales prospects by how likely they are to become customers, using rules or a model trained on past outcomes and signals such as company size or website activity. Sales teams work the highest scores first.
**Usage:** "The lead scoring model learned from deals that closed, so it can't judge markets we never sold into."
**Related:** classification, propensity model, conversion rate
**Plain:** Possible customers get a score showing who is most likely to buy, so salespeople know whom to contact first.
**Simple:** Someone who viewed the pricing page twice and asked for a demo ranks above someone who only opened one email.

### click-through rate prediction (CTR prediction)
**Meaning:** Estimating the probability that a user clicks a specific ad or item in a given context. It powers ad auctions and feed ranking, so well-calibrated probabilities matter, and clicks alone can reward clickbait.
**Usage:** "Our CTR prediction is overconfident, calibrate it before it feeds the auction."
**Related:** ranking model, calibration, logistic regression
**Plain:** A model guesses how likely you are to click something, and the app uses that to choose what to show.
**Simple:** A news app has noticed you tap sports stories in the morning, so it puts one at the top at breakfast.

### collaborative filtering
**Meaning:** A recommendation method that uses patterns of ratings, clicks or purchases across many users: people who behaved alike, or items chosen by the same people, predict what someone may like. It needs no item descriptions but struggles with new users and items.
**Usage:** "Collaborative filtering works well for regulars, but a new product gets no recommendations at all."
**Related:** content-based filtering, matrix factorization, cold-start problem, user-item matrix
**Plain:** It suggests things because people with tastes like yours enjoyed them.
**Simple:** A friend who liked the same five films as you loved a sixth, so you'll probably enjoy it too.

### content-based filtering
**Meaning:** Recommending items whose attributes or embeddings resemble those a user already liked, such as the same genre, author or topic. It can handle brand-new items with good descriptions, but tends to suggest more of the same.
**Usage:** "For new articles use content-based filtering until they've collected enough clicks."
**Related:** collaborative filtering, embedding, cold-start problem
**Plain:** It suggests things that are similar to what you already liked.
**Simple:** You enjoyed a crime novel set in Norway, so it offers another mystery with a cold northern setting.

### cold-start problem (recommender cold start)
**Meaning:** Weak recommendations for new users or new items because there is no interaction history to learn from. Common remedies are popular defaults, onboarding questions, item descriptions and deliberately showing new items to gather feedback.
**Usage:** "Ask new users to pick a few topics, that takes the edge off the cold-start problem."
**Related:** collaborative filtering, content-based filtering, popularity bias
**Plain:** A recommendation system knows little about a newcomer or a new product, so its first suggestions are guesses.
**Simple:** A new neighbor asks where to eat, but you don't know their taste yet, so you name the popular place.

### implicit feedback
**Meaning:** Signals of preference inferred from behavior, such as clicks, watch time, purchases or skips, rather than stated ratings. It is plentiful but noisy: no click may mean the item was never seen, and a click doesn't guarantee satisfaction.
**Usage:** "We train on implicit feedback, so treat very short views as negative."
**Related:** collaborative filtering, user-item matrix, ranking model
**Plain:** The system learns what you like from what you do, without you rating anything.
**Simple:** A friend notices you replay one song all week and skip another, and knows your taste without asking.

### user-item matrix
**Meaning:** A table with users as rows and items as columns, each filled cell recording a rating or interaction. Almost all cells are empty, so it is stored sparsely, and recommenders try to estimate which missing entries a user would like.
**Usage:** "The user-item matrix is over 99 percent empty, don't load it as a dense array."
**Related:** collaborative filtering, matrix factorization, sparse matrix
**Plain:** A huge grid that notes who watched, bought or rated what, with most boxes left blank.
**Simple:** A class sheet where each student ticks the few books they've read out of a whole library list.

### candidate generation (retrieval stage)
**Meaning:** The first step of a large recommender or search system, which quickly picks a few hundred or thousand promising items out of millions, often with embedding search and simple rules. A slower ranking model then orders only those.
**Usage:** "If a good item never makes it through candidate generation, the ranker can't save it."
**Related:** ranking model, two-tower model, approximate nearest neighbor search
**Plain:** A fast first pass collects a short list of possible suggestions from a huge catalog.
**Simple:** Before choosing a movie night film, you pull ten from the shelf, then compare only those.

### ranking model
**Meaning:** A model that scores a set of candidate items for a particular user or query and sorts them by predicted value, such as chance of a click or purchase. It can use many detailed features because it only scores a short list.
**Usage:** "The ranking model optimizes clicks, maybe we should add watch time to the target."
**Related:** candidate generation, learning to rank, click-through rate prediction
**Plain:** It puts the possible suggestions in order, best guess first.
**Simple:** From ten shortlisted restaurants, it puts the one you're most likely to enjoy tonight at the top.

### two-tower model
**Meaning:** A neural network with two separate encoders, one for users or queries and one for items, whose output vectors are compared by similarity. Item vectors can be computed ahead and indexed, which makes it well suited to fast retrieval.
**Usage:** "Precompute the item tower's embeddings nightly and only run the user tower at request time."
**Related:** candidate generation, embedding, contrastive learning
**Plain:** One part of the model summarizes you, another summarizes each item, and the closest matches are suggested.
**Simple:** Like a matchmaker who writes a profile card for every person and every job separately, then pairs cards that look alike.

### popularity bias
**Meaning:** A recommender's tendency to keep showing already popular items, which then collect more interactions and look even better, while niche items stay unseen. Teams counter it by reweighting training data, reserving exposure for new items or measuring catalog coverage.
**Usage:** "Catalog coverage is tiny, the model has a bad case of popularity bias."
**Related:** feedback loop, filter bubble, diversity and serendipity
**Plain:** Things that are already popular get suggested more, which makes them even more popular.
**Simple:** A busy stall draws a queue, the queue draws more people, and the good stall next door goes unnoticed.

### filter bubble
**Meaning:** The narrowing of what a user sees when recommendations keep following past behavior, so other topics and viewpoints rarely appear. How strong the effect is varies by system and user. Designers can add exploration and diversity to limit it.
**Usage:** "Mix a few unfamiliar topics into the feed so we don't trap people in a filter bubble."
**Related:** popularity bias, personalization, diversity and serendipity
**Plain:** An app keeps showing you more of what you already like or believe, until you rarely see anything else.
**Simple:** Watch two cooking videos and soon your whole feed is cooking, as if nothing else existed.

### diversity and serendipity
**Meaning:** Recommendation goals beyond accuracy. Diversity means a list covers different kinds of items, and serendipity means offering something unexpected that the user still enjoys. Both may cost some short-term clicks and are often added by re-ranking.
**Usage:** "The top ten are all the same artist, re-rank for diversity."
**Related:** filter bubble, popularity bias, ranking model
**Plain:** Good suggestions are varied and sometimes surprise you with something you didn't know you'd like.
**Simple:** A music mix with your favorites plus one jazz track you'd never pick but end up saving.

### association rule mining (market basket analysis, Apriori)
**Meaning:** Finding items that often occur together in transactions and expressing them as rules such as "bread implies butter", rated by support, confidence and lift. Apriori is a classic algorithm that skips combinations containing rare items.
**Usage:** "Check the lift, confidence looks high only because everyone buys bags anyway."
**Related:** collaborative filtering, frequent itemset, correlation
**Plain:** It looks through shopping receipts to find things people tend to buy together.
**Simple:** Receipts show that people who buy pasta often grab tomato sauce, so the shop shelves them side by side.

### personalization
**Meaning:** Adapting content, ranking, offers or timing to each user based on data about their behavior, context or stated preferences. Teams measure it against a non-personalized baseline and must respect consent and privacy rules.
**Usage:** "Before building personalization, check whether it beats just showing the bestsellers."
**Related:** ranking model, collaborative filtering, cold-start problem
**Plain:** The app changes what it shows depending on who you are and what you've done before.
**Simple:** Your barista starts making your usual when you walk in, while the next customer gets asked.

### dynamic pricing model
**Meaning:** A model that changes prices as demand, supply, time or inventory change, usually by estimating how sales respond to price. Businesses set limits and monitor it, since price discrimination and coordinated pricing can raise legal and trust problems.
**Usage:** "The dynamic pricing model needs a floor, or it discounts below cost on slow days."
**Related:** demand forecasting, price elasticity, multi-armed bandit
**Plain:** Prices move up and down automatically depending on how many people want something right now.
**Simple:** A ride costs more when it rains and everyone wants a car, then drops once the rush is over.

### trend, seasonality and noise
**Meaning:** The usual parts of a time series: trend is the long-term direction, seasonality is a pattern repeating at a fixed period such as weekly or yearly, and noise is the leftover random variation. Decomposing a series helps choose and check forecasts.
**Usage:** "After removing weekly seasonality, the trend is clearly flat."
**Related:** time series decomposition, demand forecasting, Prophet
**Plain:** Numbers over time usually mix a slow overall direction, a repeating rhythm and random wiggles.
**Simple:** Beach visitors grow over the years, peak every summer, and still vary randomly from one day to the next.

### Prophet
**Meaning:** An open-source forecasting library for Python and R, originally from Meta, that models a time series as trend plus seasonal patterns plus holiday effects. It works with little tuning on business data, but should still be compared with simple baselines.
**Usage:** "Fit Prophet with our holiday list and compare it against last year's same week."
**Related:** trend, seasonality and noise, demand forecasting, ARIMA
**Plain:** Prophet is a free tool that predicts future numbers from past ones, taking weekends and holidays into account.
**Simple:** Give it two years of daily shop sales and your holidays, and it sketches a likely line for next month.

### lag feature
**Meaning:** A model input taken from an earlier time step of a series, such as sales one day or seven days ago. It lets ordinary regression or boosted trees forecast, but only lags already known at prediction time may be used.
**Usage:** "You can't use yesterday as a lag feature if you forecast two weeks ahead."
**Related:** rolling window feature, data leakage, forecast horizon
**Plain:** A past value is handed to the model as a clue about what comes next.
**Simple:** To guess today's customer count, look at the count from the same weekday last week.

### rolling window feature
**Meaning:** A statistic computed over a recent stretch of a series, such as the average sales of the past seven days, used as a model input. The window must end before the moment being predicted, or future information leaks into training.
**Usage:** "Shift by one before the rolling mean, otherwise today's sales are inside their own feature."
**Related:** lag feature, moving average, data leakage
**Plain:** It summarizes the latest stretch of history, like last week's average, as a clue for the model.
**Simple:** Instead of judging from one odd day, you look at how much you slept on average over the past week.

### walk-forward validation (time series cross-validation)
**Meaning:** Evaluating a forecasting model by training on data up to a point, predicting the following period, then moving that point forward and repeating. It mimics real use and avoids the leakage that random train and test splits cause in time series.
**Usage:** "Don't shuffle the rows, use walk-forward validation across the last six months."
**Related:** cross-validation, backtesting, data leakage
**Plain:** The model is only tested on time periods that come after what it learned from, just like real forecasting.
**Simple:** Predict April knowing up to March, then May knowing up to April, and see how often you were close.

### forecast horizon
**Meaning:** How far into the future a forecast reaches, such as the next hour or the next twelve months. Error usually grows with distance, and the horizon decides which inputs are available and how the model should be tested.
**Usage:** "Purchasing needs a six-week forecast horizon because that's our supplier lead time."
**Related:** demand forecasting, lag feature, walk-forward validation
**Plain:** It's how far ahead you try to predict.
**Simple:** Tomorrow's weather forecast is usually good, while one for three weeks from now is little better than a guess.

### MAPE and sMAPE (mean absolute percentage error)
**Meaning:** Forecast error measures expressed as percentages. MAPE averages absolute error divided by the actual value, so it explodes or is undefined near zero. sMAPE divides by a mix of actual and forecast, which helps somewhat but has its own distortions.
**Usage:** "MAPE goes wild on products that sell zero some days, report a weighted error instead."
**Related:** mean absolute error, demand forecasting, forecast horizon
**Plain:** They say how far off predictions are on average, as a percentage of the real numbers.
**Simple:** Guessing 110 when the truth is 100 is 10 percent off. Guessing 11 when the truth is 1 is 1000 percent off.

### quantile regression (prediction interval)
**Meaning:** Training a model to predict chosen quantiles of the target instead of only its average, for example the 10th and 90th percentiles to form a prediction interval. Teams check coverage, meaning how often real values land inside the interval.
**Usage:** "Stock to the 90th percentile from the quantile regression, not to the mean forecast."
**Related:** regression, pinball loss, demand forecasting
**Plain:** Instead of one guess, the model gives a likely low and high value, showing how unsure it is.
**Simple:** A delivery app says your food arrives in 25 to 40 minutes rather than promising exactly 30.

### time series foundation model (TimesFM, Chronos)
**Meaning:** A model pretrained on large collections of time series that can forecast a new series from its recent history without being trained on it. TimesFM from Google and Chronos from Amazon are examples. Compare it with simple and classic baselines on your data.
**Usage:** "Try a time series foundation model zero-shot first, then see if it beats our seasonal baseline."
**Related:** foundation model, zero-shot, demand forecasting, walk-forward validation
**Plain:** A ready-trained AI that has seen many number sequences and can guess how a new one will continue.
**Simple:** Someone who has studied thousands of sales charts can sketch where yours is heading without having seen your shop before.

### survival analysis
**Meaning:** Methods for modeling the time until an event such as cancellation, failure or repayment, correctly handling censored cases where it hasn't happened yet. Typical tools are Kaplan-Meier curves and the Cox proportional hazards model.
**Usage:** "Don't drop customers who haven't churned, survival analysis treats them as censored."
**Related:** censored data, churn prediction, predictive maintenance
**Plain:** It studies how long it takes until something happens, even when for some cases it hasn't happened yet.
**Simple:** Tracking light bulbs, you learn something from those still glowing too: they've lasted at least this long.

### change point detection
**Meaning:** Finding the moments where a time series' behavior shifts, such as a jump in level, a new trend or higher variance. Analysts use it to spot effects of releases or faults and to decide which history is still relevant.
**Usage:** "Change point detection puts the shift on the day we switched tracking libraries."
**Related:** anomaly detection, time series, root cause analysis
**Plain:** It finds the point in time where the numbers started behaving differently.
**Simple:** Looking at your electricity use, you can see the week the new heater arrived, because everything after it sits higher.

### Kalman filter
**Meaning:** An algorithm that estimates a hidden state over time by predicting it with a model and correcting the prediction with each noisy measurement, weighting each by its uncertainty. The basic form assumes linear behavior and Gaussian noise.
**Usage:** "Run a Kalman filter over the sensor series to smooth the noise without a long moving-average delay."
**Related:** state space model, moving average, hidden Markov model
**Plain:** It blends what you expected with what you just measured to get a better estimate than either alone.
**Simple:** On a foggy walk you guess your position from your pace, then adjust whenever you glimpse a landmark.

### hidden Markov model (HMM)
**Meaning:** A probabilistic model of a sequence produced by unobserved states that change according to fixed transition probabilities, each emitting visible data. It was central to speech recognition and tagging before neural networks and is still used where states are meaningful.
**Usage:** "An HMM with three hidden states separates idle, browsing and buying from the click stream."
**Related:** Viterbi algorithm, Markov chain, part-of-speech tagging
**Plain:** It guesses a hidden situation that changes over time from clues you can see.
**Simple:** You can't see the weather from a windowless office, but colleagues arriving with umbrellas let you infer it.

### Gaussian mixture model (GMM)
**Meaning:** A model that describes data as a combination of several bell-shaped distributions, giving each point a probability of belonging to each one. Unlike k-means it allows overlapping and elongated clusters, and is usually fitted with the expectation-maximization algorithm.
**Usage:** "Use a GMM so borderline customers get probabilities instead of a hard cluster label."
**Related:** k-means, expectation-maximization, clustering
**Plain:** It sorts data into overlapping groups and says how likely each item is to belong to each.
**Simple:** A height measurement might be 70 percent likely from the adults and 30 percent from the teenagers in a mixed crowd.

### Gaussian process
**Meaning:** A model that defines probabilities over whole functions, using a kernel to say how similar nearby inputs should behave, and gives predictions with uncertainty. It works well on small datasets and drives Bayesian optimization, but standard versions scale poorly with many rows.
**Usage:** "Each training run is expensive, so a Gaussian process picks the next hyperparameters to try."
**Related:** Bayesian optimization, kernel, hyperparameter tuning
**Plain:** It predicts values and also says how sure it is, with less certainty far from known examples.
**Simple:** Having tasted a cake baked for 30 and 40 minutes, you're fairly sure about 35 and much less about 90.

### elbow method
**Meaning:** A rough way to choose the number of clusters: plot within-cluster error against the cluster count and pick the bend where adding more gives little improvement. Often the bend is unclear, so it is combined with other measures and business judgment.
**Usage:** "The elbow method suggests four clusters, though the curve is pretty smooth."
**Related:** k-means, silhouette score, clustering
**Plain:** You try different numbers of groups and stop where extra groups barely help anymore.
**Simple:** Sorting laundry into two or three piles helps a lot. A tenth pile for one sock adds almost nothing.

### silhouette score
**Meaning:** A measure from -1 to 1 of how well each point fits its own cluster compared with the nearest other cluster. A higher average means tighter, better separated groups. It favors compact round shapes and gets slow on large data.
**Usage:** "The silhouette score is near zero, so these segments mostly overlap."
**Related:** elbow method, k-means, clustering
**Plain:** It rates how cleanly data was split into groups: higher means the groups are clearly apart.
**Simple:** At a party, people standing close to their own group and far from others make a high score.

### spectral clustering
**Meaning:** A clustering method that builds a graph of similarities between points, uses eigenvectors of its Laplacian matrix to get new coordinates, then clusters those, often with k-means. It finds curved or ring-shaped groups but struggles with very large datasets.
**Usage:** "K-means splits the two rings wrongly, spectral clustering gets them right."
**Related:** k-means, eigenvector, similarity graph
**Plain:** It groups items by following who is connected to whom, so oddly shaped groups stay together.
**Simple:** Two chains of people holding hands in intertwined circles are told apart by who is holding whom, not who stands nearest.

### one-class SVM (novelty detection)
**Meaning:** A support vector machine trained only on normal examples that learns a boundary around them and flags points outside as unusual. It suits cases with few or no labeled failures, and is sensitive to scaling and parameter choice.
**Usage:** "We have no fraud labels for the new product, so try a one-class SVM on normal transactions."
**Related:** anomaly detection, support vector machine, isolation forest
**Plain:** It learns only what normal looks like and raises a flag when something doesn't fit.
**Simple:** A dog that knows every family member's footsteps barks at a stranger's, though it never met a burglar.

### topic modeling (LDA, latent Dirichlet allocation)
**Meaning:** Unsupervised discovery of themes in a document collection. Latent Dirichlet allocation treats each document as a mix of topics and each topic as a distribution over words. People must choose the topic count and interpret the resulting word lists.
**Usage:** "LDA found a topic full of refund and delay words in the support tickets."
**Related:** BERTopic, clustering, bag of words
**Plain:** It reads many texts and finds groups of words that show what they're mostly about, without being told the subjects.
**Simple:** Sorting a pile of articles, you notice some keep saying goal and match while others say oven and flour.

### BERTopic
**Meaning:** A Python library for topic modeling that embeds documents, reduces the vectors' dimensions, clusters them and describes each cluster with characteristic words using a class-based TF-IDF. Each step can be swapped, and unclear documents may be left as outliers.
**Usage:** "BERTopic handles the short chat messages much better than LDA did."
**Related:** topic modeling, sentence embedding, HDBSCAN, UMAP
**Plain:** A tool that groups texts by meaning and then labels each group with its most telling words.
**Simple:** Reviews saying "battery dies fast" and "doesn't last a day" land in one group, though they share no words.

### part-of-speech tagging (POS tagging)
**Meaning:** Labeling each word in a sentence with its grammatical role, such as noun, verb or adjective, based on the word and its context. It is a building block in classic text pipelines for parsing, lemmatizing and information extraction.
**Usage:** "POS tagging lets us keep only nouns and adjectives before extracting keywords."
**Related:** dependency parsing, lemmatization, tokenization
**Plain:** The computer marks each word as a naming word, doing word, describing word and so on.
**Simple:** In "I book a flight", book is an action. In "I read a book", it's a thing. The tagger tells them apart.

### dependency parsing
**Meaning:** Analyzing a sentence as a tree of grammatical links between words, for example which noun is the subject or object of a verb. It helps extract who did what to whom in information extraction and rule-based text processing.
**Usage:** "Use the dependency parse to grab the object of cancel, not just the nearest noun."
**Related:** part-of-speech tagging, relation extraction, spaCy
**Plain:** It works out how the words in a sentence connect, such as who is doing the action.
**Simple:** In "the dog chased the cat", it draws arrows showing the dog did the chasing and the cat was chased.

### coreference resolution
**Meaning:** Finding which expressions in a text refer to the same person or thing, such as "the company", "it" and a firm's name. Without it, facts extracted from later sentences can't be attached to the right entity.
**Usage:** "Run coreference resolution first, or half the mentions are just 'it'."
**Related:** named entity recognition, relation extraction, entity linking
**Plain:** The computer works out what words like "she", "it" or "the firm" point back to.
**Simple:** In "Lena dropped the cup because it was hot", it learns that "it" means the cup, not Lena.

### relation extraction
**Meaning:** Identifying stated connections between entities in text, such as a person working for an organization or a drug treating a condition, and turning them into structured records. It is used to fill knowledge graphs and databases from documents.
**Usage:** "Relation extraction gives us supplier and product pairs from the contracts."
**Related:** named entity recognition, knowledge graph, coreference resolution
**Plain:** It reads text and notes how the people, places or things in it are linked.
**Simple:** From "Paris is the capital of France" it records: Paris, capital of, France.

### text normalization
**Meaning:** Bringing text into a consistent form before processing, such as unifying Unicode characters, case, whitespace, punctuation, numbers and common spelling variants. Over-normalizing can destroy signals like capitalized names, and modern tokenizers often need less of it.
**Usage:** "Apply the same text normalization at inference as in training, or matches will silently fail."
**Related:** tokenization, stemming, data cleaning
**Plain:** Text is tidied so that different ways of writing the same thing look the same to the computer.
**Simple:** "COLOR", "Color " and "color" are turned into one form so they're counted together.

### text summarization (extractive, abstractive)
**Meaning:** Producing a shorter version of a text. Extractive methods pick existing sentences, while abstractive ones write new sentences, as language models do. Abstractive summaries read better but can state things the source never said, so faithfulness needs checking.
**Usage:** "For legal documents stick to extractive summarization, no rewording."
**Related:** hallucination, large language model, ROUGE
**Plain:** A long text is made short, either by copying its key sentences or by rewriting it in new words.
**Simple:** Highlighting the main lines of a letter is one way. Telling a friend the gist in your own words is the other.

### question answering (QA)
**Meaning:** The task of returning an answer to a natural language question. Extractive QA marks the answer span in a given text, while generative QA writes it, from retrieved documents or from what the model learned, where errors are harder to spot.
**Usage:** "The QA system should cite the passage it answered from."
**Related:** retrieval-augmented generation, reading comprehension, hallucination
**Plain:** A computer answers a question asked in everyday words, using a text or its own learned knowledge.
**Simple:** Ask "when does the shop close?" and it finds the opening hours in the leaflet and tells you the time.

### intent classification (intent detection)
**Meaning:** Assigning a user's message to the goal behind it, such as cancel order or reset password, so a chatbot or router can respond. It needs an option for unknown or multiple intents instead of forcing every message into a class.
**Usage:** "The intent classifier sends 'where's my parcel' to order tracking."
**Related:** slot filling, text classification, chatbot
**Plain:** The system figures out what someone wants from the way they ask.
**Simple:** A receptionist hears "my tooth hurts" or "can I move Tuesday?" and knows which desk to send you to.

### slot filling
**Meaning:** Extracting the specific details a task needs from a conversation, such as date, city or number of people, and asking for any that are missing. It usually follows intent classification, and language models often do it by returning structured output.
**Usage:** "The booking bot still has an empty date slot, so it should ask for it."
**Related:** intent classification, named entity recognition, structured output
**Plain:** The system collects the facts it needs to complete your request, like filling in a form by chatting.
**Simple:** You say "a table tomorrow", and it asks "for how many?" because that blank is still empty.

### language detection (language identification)
**Meaning:** Determining which natural language a text is written in, usually with a small classifier over character patterns. Pipelines use it to filter corpora or route text to the right model. Very short or mixed-language text is often misjudged.
**Usage:** "Run language detection first and send German tickets to the German model."
**Related:** text classification, text normalization, corpus
**Plain:** The computer recognizes whether a text is in English, Spanish or another language.
**Simple:** Seeing a few words full of "sch" and "ü", you guess German before understanding any of it.

### keyword extraction
**Meaning:** Pulling the words or phrases that best characterize a document, using statistics such as TF-IDF, graph methods such as TextRank or embedding similarity. It helps with tagging, search and quick overviews of large collections.
**Usage:** "Keyword extraction tags each article automatically, though we filter out the company name."
**Related:** TF-IDF, TextRank, topic modeling
**Plain:** It picks the few words that tell you what a text is about.
**Simple:** From a recipe page it pulls "sourdough", "starter" and "proofing", not "the" or "and".

### spaCy
**Meaning:** An open-source Python library for natural language processing built for production use. It chains components for tokenization, tagging, parsing and entity recognition into a pipeline, ships pretrained models for many languages and can be extended with custom or transformer components.
**Usage:** "Load the spaCy pipeline once and disable the parser, we only need entities."
**Related:** NLTK, named entity recognition, tokenization
**Plain:** spaCy is a free toolkit that helps programs break down and understand written text.
**Simple:** Feed it a news sentence and it hands back the words, their grammar roles and which ones are names of places or people.

### NLTK
**Meaning:** The Natural Language Toolkit, a long-standing Python library with tokenizers, stemmers, taggers and sample corpora. It is popular for learning and experiments, while production pipelines more often use spaCy or transformer-based libraries.
**Usage:** "The tutorial uses NLTK for stopwords and stemming."
**Related:** spaCy, stemming, corpus
**Plain:** NLTK, short for Natural Language Toolkit, is a free Python toolbox for learning how computers handle text.
**Simple:** Like a student chemistry set for language: many small tools to try out and see how each step works.

### regular expressions for text extraction (regex vs model)
**Meaning:** Using pattern rules to pull out fixed-format strings such as dates, order numbers or email addresses. For predictable formats they are cheaper, faster and easier to test than a model, which is better for free wording and context.
**Usage:** "The invoice numbers always look the same, use a regex and skip the model."
**Related:** regular expression, named entity recognition, rule-based system
**Plain:** A regular expression, or regex, is a written pattern the computer searches for, such as "three letters then five digits".
**Simple:** Finding every phone number by its shape needs only a pattern. Working out whether a customer is annoyed needs something smarter.

### back-translation
**Meaning:** Creating extra training data by translating text into another language and back, giving reworded sentences with the same meaning. In machine translation it also means translating single-language text to make synthetic sentence pairs. Errors can change labels.
**Usage:** "Back-translation through French doubled our rare-class examples, but spot-check a sample."
**Related:** data augmentation, synthetic data, machine translation
**Plain:** A sentence is translated away and back again to get a new way of saying the same thing.
**Simple:** "I'm very tired" might return as "I am really exhausted", giving the model a second example for free.

### sentence transformers (SBERT)
**Meaning:** A Python library and family of models, introduced as Sentence-BERT, that turn sentences or passages into embeddings whose distances reflect meaning. They are used for semantic search, clustering and duplicate detection, and can be fine-tuned on your pairs.
**Usage:** "Encode the FAQ with a sentence transformer and match questions by cosine similarity."
**Related:** embedding, cosine similarity, semantic search, BERT
**Plain:** These models turn a sentence into a list of numbers, so sentences with similar meaning get similar numbers.
**Simple:** "How do I get my money back?" and "refund process" end up close together, though they share no words.

### natural language inference (NLI, entailment)
**Meaning:** Deciding whether a hypothesis is supported by, contradicts or is unrelated to a given premise. NLI models are used to check whether summaries or answers are backed by their sources and for zero-shot text classification.
**Usage:** "Run an NLI check to see whether the retrieved passage actually entails the answer."
**Related:** zero-shot classification, hallucination, text classification
**Plain:** The computer judges whether one statement follows from another, clashes with it, or neither.
**Simple:** Given "the shop is closed on Sundays", the claim "you can buy bread there on Sunday" is a contradiction.

### face recognition
**Meaning:** Matching a face in an image to a known identity, typically by comparing face embeddings, either to verify one claimed person or to search many. Biometric data is legally sensitive, many places restrict its use, and error rates can differ between groups.
**Usage:** "Face recognition needs a legal review and consent flow before we even prototype it."
**Related:** face detection, embedding, biometric data, algorithmic bias
**Plain:** A computer works out who a person is from their face. Laws often limit it because faces are very personal data.
**Simple:** A phone compares the face looking at it with the one saved by its owner and unlocks only on a match.

### face detection
**Meaning:** Locating faces in images or video, usually as bounding boxes and sometimes with landmarks such as eyes and nose. It doesn't identify anyone, and is used for autofocus, blurring faces for privacy and as the first step before recognition.
**Usage:** "Run face detection and blur every box before the footage goes into the training set."
**Related:** face recognition, object detection, bounding box
**Plain:** The computer finds where faces are in a picture, without knowing whose they are.
**Simple:** A camera draws a little square around each face at a party so it focuses on people, not the wall.

### multi-object tracking (object tracking)
**Meaning:** Following several detected objects across video frames and keeping a consistent ID for each, usually by combining motion prediction with appearance matching. Occlusions and crossing paths cause identity switches, which are a key error to measure.
**Usage:** "The tracker swaps IDs whenever two people cross, so the visitor count is too high."
**Related:** object detection, Kalman filter, ByteTrack
**Plain:** The computer keeps track of which moving thing is which from one video picture to the next.
**Simple:** Watching a shell game, you try to keep your eye on each cup as they move around.

### Mask R-CNN
**Meaning:** A neural network that extends the Faster R-CNN detector with a branch predicting a pixel mask for every detected object, alongside its box and class. It is a common baseline for instance segmentation.
**Usage:** "We need the exact outline of each part, so switch from boxes to Mask R-CNN."
**Related:** Faster R-CNN, instance segmentation, object detection
**Plain:** A model that finds each object in a picture and traces its exact shape, not just a box around it.
**Simple:** In a photo of three dogs, it colors in each dog separately, ears and tail included.

### panoptic segmentation
**Meaning:** Labeling every pixel of an image with a class while also separating individual countable objects, so each car gets its own ID and road or sky is one region. It unifies semantic and instance segmentation.
**Usage:** "For the street scenes we want panoptic segmentation: every pedestrian separate, sidewalk as one area."
**Related:** semantic segmentation, instance segmentation, Mask R-CNN
**Plain:** Every dot of a picture gets labeled, and separate things like people are counted one by one.
**Simple:** Coloring a park picture completely: grass all one green, but each duck in its own color.

### Faster R-CNN (two-stage detector)
**Meaning:** An object detector that works in two stages: a region proposal network suggests likely object areas on shared image features, then a second head classifies each and refines its box. It is accurate but usually slower than single-stage detectors.
**Usage:** "Faster R-CNN finds the tiny defects better, but it can't keep up with the camera."
**Related:** Mask R-CNN, YOLO, region proposal, anchor box
**Plain:** A model that first marks spots that might contain something, then looks closely to name each one.
**Simple:** A proofreader first circles suspicious words quickly, then goes back and decides what is wrong with each circle.

### DETR (detection transformer)
**Meaning:** An object detector that uses a transformer to output a fixed set of predictions directly, matched one-to-one to true objects during training. It needs no anchor boxes or non-maximum suppression, though the original version trained slowly.
**Usage:** "With a DETR variant there's no NMS threshold to tune."
**Related:** transformer, anchor box, non-maximum suppression, object detection
**Plain:** A detector that names all objects in one go, without preset box shapes or a cleanup of duplicate boxes.
**Simple:** Instead of thousands of guesses that must be thinned out, a fixed team of scouts each reports one object or "nothing".

### anchor box
**Meaning:** A predefined box of a certain size and aspect ratio placed across an image, which a detector classifies and adjusts to fit objects. Anchors that don't match your objects' shapes hurt results. Many newer detectors work without them.
**Usage:** "Our objects are long and thin, so the default anchor boxes barely overlap them."
**Related:** bounding box, intersection over union, object detection
**Plain:** Starting rectangles of common shapes that the model nudges until they fit the things it finds.
**Simple:** A tailor starts from standard sizes and adjusts the one closest to your shape.

### bounding box format (xyxy, xywh, COCO format)
**Meaning:** The convention for writing box coordinates: xyxy gives two corners, while xywh gives a position plus width and height, with the position being a corner or center depending on the tool. COCO uses top-left x, y, width and height in pixels.
**Usage:** "The boxes are all shifted because the loader read xywh as xyxy."
**Related:** COCO dataset, bounding box, data labeling
**Plain:** Different tools describe a rectangle on a picture with different sets of numbers, and mixing them up puts boxes in the wrong place.
**Simple:** "From this corner to that corner" and "from this corner, 5 wide and 3 tall" need different reading.

### COCO dataset
**Meaning:** Common Objects in Context, a widely used image dataset with labels for object detection, segmentation, keypoints and captions across everyday scenes. Many detectors are pretrained on it and compared with its average precision metric.
**Usage:** "The model's pretrained on COCO, so it knows 'person' and 'car' but not our parts."
**Related:** ImageNet, object detection, mean average precision
**Plain:** A large public collection of everyday photos where the objects have been marked by people, used to train and test vision models.
**Simple:** A giant picture book where someone has outlined every cup, bike and dog and written what each is.

### ImageNet
**Meaning:** A very large image dataset organized by categories, best known for its 1000-class classification benchmark. Success of deep networks on that benchmark in 2012 set off the deep learning boom, and ImageNet-pretrained weights are still a common starting point.
**Usage:** "Start from ImageNet weights and fine-tune on our photos."
**Related:** transfer learning, convolutional neural network, COCO dataset
**Plain:** A huge set of labeled pictures that computers learned from, and a famous contest for telling what's in a photo.
**Simple:** Millions of flashcards with a picture on one side and its name on the other.

### MNIST
**Meaning:** A classic dataset of small grayscale images of handwritten digits, with 60,000 training and 10,000 test examples. It is a standard first exercise and quick sanity check, but too easy to show that a method works on real problems.
**Usage:** "Make sure the training loop learns MNIST before pointing it at real data."
**Related:** CIFAR-10, image classification, sanity check
**Plain:** A collection of handwritten numbers from 0 to 9 that beginners use to teach a computer to read digits.
**Simple:** It's the "hello world" of image AI: show a scribbled 7 and the model should answer seven.

### CIFAR-10
**Meaning:** A dataset of 60,000 tiny 32 by 32 color images in ten classes such as airplane, cat and truck, split into 50,000 for training and 10,000 for testing. It is used for quick classification experiments.
**Usage:** "Compare the two optimizers on CIFAR-10 first, each run only takes minutes."
**Related:** MNIST, ImageNet, image classification
**Plain:** A small set of little pictures in ten groups, used to try out ideas for image recognition quickly.
**Simple:** Thumbnail-sized photos of frogs, ships and horses, small enough for a laptop to practice on.

### Iris and Titanic datasets
**Meaning:** Two small tables used in introductory machine learning: Iris classifies flowers into three species from four measurements, and Titanic predicts passenger survival from attributes such as class, sex and age, with missing values to handle.
**Usage:** "New hires practice on Titanic before touching customer data."
**Related:** tabular data, classification, MNIST
**Plain:** Two small practice tables everyone learns with: one about types of iris flowers, one about who survived the Titanic.
**Simple:** Like practice pieces for a beginner pianist: short, well known and easy to compare with others' attempts.

### OpenCV
**Meaning:** An open-source computer vision library with Python and C++ interfaces for reading, transforming and analyzing images and video. In ML projects it handles resizing, cropping, filtering and drawing results around the model. It loads color images in BGR order by default.
**Usage:** "OpenCV gives you BGR, convert to RGB before feeding the model."
**Related:** image resizing and normalization, edge detection, image thresholding
**Plain:** OpenCV is a free toolbox that lets programs open, change and examine pictures and video.
**Simple:** It's the photo workshop beside the AI: cut, shrink and brighten the picture before the model looks at it.

### edge detection
**Meaning:** Finding places where image brightness changes sharply, using filters such as Sobel or the multi-step Canny method. It supports classic measurements and document cropping, and neural networks often learn similar filters in their first layers.
**Usage:** "Run Canny edge detection to find the page border before OCR."
**Related:** convolution, OpenCV, image thresholding
**Plain:** The computer traces the outlines in a picture, where light suddenly turns dark or the other way around.
**Simple:** Like tracing a photo onto thin paper, keeping only the lines around each shape.

### image thresholding (binarization)
**Meaning:** Turning a grayscale image into black and white by comparing each pixel with a cutoff, set by hand, chosen automatically with Otsu's method or adapted locally. It isolates text or parts before further processing, and uneven lighting can break a single cutoff.
**Usage:** "Use adaptive thresholding, the shadow on the scan ruins a global cutoff."
**Related:** OpenCV, edge detection, optical character recognition
**Plain:** Every dot in a picture becomes either black or white, which makes shapes and letters stand out.
**Simple:** Photocopying a faded receipt on high contrast so the text turns solid black on white.

### image resizing and normalization (preprocessing)
**Meaning:** Bringing images to the input size a model expects and scaling pixel values, for example to 0 to 1 or by per-channel mean and standard deviation. Training and inference must match, and stretching instead of padding can distort objects.
**Usage:** "Accuracy tanked in production because preprocessing skipped the normalization."
**Related:** data augmentation, OpenCV, training-serving skew
**Plain:** Pictures are made the same size and their color numbers adjusted before the model sees them.
**Simple:** Like trimming all photos to fit the same frame before putting them in an album.

### open-vocabulary detection (Grounding DINO)
**Meaning:** Detecting objects named in a free text prompt instead of a fixed list of trained classes, by linking image regions with language. Grounding DINO is a well-known model. It is handy for prototyping and auto-labeling, with results depending on the wording.
**Usage:** "Prompt Grounding DINO with 'dented can' to pre-label the images, then review them."
**Related:** object detection, vision-language model, auto-labeling, zero-shot
**Plain:** You type what you're looking for in words, and the model draws boxes around it, even if it wasn't specifically trained on that item.
**Simple:** Ask a helper to "find the red umbrella" in a crowd photo, and they can, without special umbrella lessons.

### visual question answering (VQA)
**Meaning:** Answering a natural language question about an image, such as counting items or reading a sign. Today it is mostly done by vision-language models, which can still miscount or describe things that aren't there.
**Usage:** "Use VQA to ask each product photo whether the label is visible."
**Related:** vision-language model, question answering, hallucination
**Plain:** You show the computer a picture, ask a question about it, and it answers in words.
**Simple:** Send a photo of your fridge and ask "is there any milk?" and get yes or no back.

### document classification
**Meaning:** Assigning whole files to types such as invoice, contract or resume, using their text, page layout or both. It is usually the first step of document processing, routing each file to the right extraction logic or team.
**Usage:** "Classify the upload first, then only run invoice extraction on invoices."
**Related:** text classification, form extraction, optical character recognition
**Plain:** The computer looks at a document and decides what kind it is.
**Simple:** Like sorting incoming mail into bills, letters and ads before dealing with each pile.

### form extraction (key-value extraction)
**Meaning:** Pulling named fields such as invoice number, date and total out of forms and scanned documents as key-value pairs, using OCR with layout-aware or vision-language models. Validation rules, such as line items adding up to the total, catch errors.
**Usage:** "The form extraction got the total wrong, route low-confidence fields to a human."
**Related:** optical character recognition, document classification, named entity recognition
**Plain:** The computer reads a form and picks out each piece of information with its label.
**Simple:** From a photo of a receipt it notes "shop", "date" and "amount paid" into a spreadsheet for you.

### handwriting recognition (HTR)
**Meaning:** Converting images of handwritten text into characters. It is harder than printed OCR because writing styles vary and letters connect, so models usually read whole lines in context, and unusual names or poor scans still need human checks.
**Usage:** "Printed fields are fine, but HTR on the handwritten notes needs manual review."
**Related:** optical character recognition, vision-language model, sequence model
**Plain:** HTR, short for handwritten text recognition, turns someone's handwriting in a picture into typed text.
**Simple:** Like reading a friend's scrawled note, you use the words around a messy one to guess what it says.

### monocular depth estimation (Depth Anything)
**Meaning:** Predicting how far each pixel is from the camera using a single image. Models such as Depth Anything learn visual cues from large datasets. Many outputs are only relative depth, and true distances need a metric model or calibration.
**Usage:** "Depth Anything gives us relative depth for the background blur, not measurements in meters."
**Related:** computer vision, stereo vision, segmentation
**Plain:** From just one photo, the model estimates which things are near and which are far.
**Simple:** Looking at a picture with one eye, you still know the small car is farther away than the big one.

### action recognition
**Meaning:** Classifying what is happening in a video clip, such as walking, falling or picking something up. Models use motion across frames as well as single images, and long videos also need detection of when each action starts and ends.
**Usage:** "The action recognition model confuses sitting down with falling."
**Related:** video classification, multi-object tracking, human activity recognition
**Plain:** The computer watches a short video and says what someone is doing.
**Simple:** One photo of a person mid-air doesn't tell jumping from falling. Seeing the moments before and after does.

### medical imaging model
**Meaning:** A model that analyzes scans or slides such as X-rays, CT or pathology images to flag or outline findings for clinicians. It needs validation on patients and equipment like those it will face, regulatory approval for clinical use and ongoing monitoring.
**Usage:** "The medical imaging model did well at one hospital, now validate it on a second site's scanners."
**Related:** segmentation, external validation, distribution shift
**Plain:** Software that helps doctors by pointing out possible problems in scans. It must be carefully tested on real patients before use.
**Simple:** A second pair of eyes that circles a suspicious shadow on a lung X-ray for the radiologist to judge.

### anomaly detection on images (visual inspection)
**Meaning:** Finding defects such as scratches or missing parts in product photos, often by learning only what good items look like and scoring how far new images differ. Stable lighting and camera position matter as much as the model.
**Usage:** "We only have a handful of defect photos, so train anomaly detection on good parts."
**Related:** anomaly detection, computer vision, one-class SVM
**Plain:** A camera checks products and points out the ones that don't look like they should.
**Simple:** After seeing thousands of perfect cookies, you'd spot a broken one without ever being taught what broken looks like.

### reinforcement learning agent
**Meaning:** The learner and decision maker in reinforcement learning: it observes the environment, picks actions according to its policy and updates that policy to collect more reward over time. It can exploit flaws in a badly designed reward.
**Usage:** "The agent found a loop that scores points forever without finishing the level."
**Related:** reinforcement learning, policy, reward function
**Plain:** A program that learns by trying things and getting points for good outcomes.
**Simple:** A puppy tries sitting, jumping and barking, and does more of whatever earns a treat.

### state, action and reward (environment step)
**Meaning:** The parts of one interaction in reinforcement learning: the agent sees a state or observation, chooses an action, and the environment returns a reward and the next state. One such cycle is a step, and a sequence until the end is an episode.
**Usage:** "Log state, action and reward for every step so we can replay the failures."
**Related:** reinforcement learning agent, Markov decision process, Gymnasium
**Plain:** The agent looks at the situation, does something, then gets a score and sees what happens next.
**Simple:** In a board game: you see the board, make a move, win or lose points, and face a new board.

### value function (Q-value, V-function)
**Meaning:** An estimate of the total future reward, usually discounted, expected from a state (V) or from taking an action in a state (Q) while following a policy. Many algorithms learn it to judge and improve their choices.
**Usage:** "The Q-values keep blowing up, check the target network and the reward scale."
**Related:** Q-learning, policy, discount factor
**Plain:** A guess of how good a situation or move is in the long run, not just right now.
**Simple:** A chess player senses that a position is promising, even though no piece has been captured yet.

### discount factor (gamma)
**Meaning:** A number between 0 and 1 that shrinks the weight of rewards the further in the future they arrive. Values near 1 make an agent far-sighted but can make learning less stable, while low values make it short-sighted.
**Usage:** "With gamma at 0.9 the agent barely cares about the bonus at the end of the level."
**Related:** value function, reward function, reinforcement learning
**Plain:** It sets how much the agent cares about later rewards compared with immediate ones.
**Simple:** Would you rather have one cookie now or two next week? Gamma says how much waiting lowers the appeal.

### experience replay (replay buffer)
**Meaning:** Storing past transitions in a buffer and training on random samples from it instead of only the latest experience. It reuses data and breaks the correlation between consecutive steps. It fits off-policy methods such as DQN.
**Usage:** "Make the replay buffer bigger so the agent doesn't forget the early rooms."
**Related:** DQN, on-policy vs off-policy, Q-learning
**Plain:** The agent keeps a memory of what happened and practices on random bits of it again.
**Simple:** Like a player rewatching mixed clips of old matches instead of learning only from the last minute.

### on-policy vs off-policy
**Meaning:** On-policy methods such as PPO learn from data produced by the policy currently being improved. Off-policy methods such as Q-learning can also learn from older or other behavior, which saves data through replay but can be less stable.
**Usage:** "PPO is on-policy, so we can't just feed it last month's logs."
**Related:** experience replay, PPO, Q-learning, offline reinforcement learning
**Plain:** One kind of learner studies only its own current behavior, the other can also learn from past or other players.
**Simple:** Improving your cooking only from dishes you just made, versus also learning from old attempts and watching others.

### model-based reinforcement learning
**Meaning:** Reinforcement learning where the agent uses or learns a model of how the environment responds to actions, then plans with it or trains on simulated experience. It can need far fewer real interactions, but model errors mislead the policy.
**Usage:** "Real trials are slow and costly, so try model-based RL and train mostly in the learned model."
**Related:** world model, Monte Carlo tree search, sample efficiency
**Plain:** The agent first learns how its world works, then practices in its head before acting.
**Simple:** Before moving the sofa, you picture whether it fits through the door instead of trying every angle.

### offline reinforcement learning
**Meaning:** Learning a decision policy purely from a fixed log of past interactions, without trying new actions. The main risk is overrating actions the data barely covers, so methods stay cautious, and evaluating the result before deployment is hard.
**Usage:** "We can't experiment on live patients, so it has to be offline reinforcement learning on the records."
**Related:** off-policy evaluation, imitation learning, distribution shift
**Plain:** The system learns what to do only from recordings of past decisions, without experimenting itself.
**Simple:** Learning to drive better by studying thousands of recorded trips, never touching the wheel while you learn.

### imitation learning (behavior cloning)
**Meaning:** Training a policy to copy expert demonstrations. Behavior cloning treats this as supervised learning from observation to action, which is simple but drifts when small mistakes lead to situations the experts never showed.
**Usage:** "Behavior cloning works until it gets slightly off course, then it has no idea how to recover."
**Related:** inverse reinforcement learning, supervised learning, distribution shift
**Plain:** The system learns a task by watching someone who is good at it and copying what they do.
**Simple:** A child learns to tie shoes by mimicking a parent, but is stuck when the lace knots in a new way.

### inverse reinforcement learning
**Meaning:** Inferring the reward function that would explain observed expert behavior, instead of being given one. The recovered goals can then train a policy. Many different rewards can explain the same behavior, so extra assumptions are needed.
**Usage:** "Use inverse RL to learn what drivers actually care about from their routes."
**Related:** imitation learning, reward function, alignment
**Plain:** The system watches what someone does and works out what they must be aiming for.
**Simple:** Seeing a colleague always take the longer path through the park, you infer they value greenery over speed.

### self-play
**Meaning:** Training an agent by having it compete against current or earlier copies of itself, so the opponent's difficulty grows with its skill. Keeping a pool of old versions helps avoid cycling or learning only to beat one style.
**Usage:** "Add past checkpoints to the self-play pool so it stops forgetting how to counter rushes."
**Related:** AlphaGo and AlphaZero, reinforcement learning agent, Monte Carlo tree search
**Plain:** An AI gets better by playing against itself over and over.
**Simple:** Two evenly matched twins practice tennis daily, and as one improves the other has to keep up.

### sparse reward (reward shaping)
**Meaning:** A setting where the agent gets feedback only rarely, such as only on winning, making it hard to learn which actions helped. Reward shaping adds intermediate signals to guide it, and careless ones can be exploited.
**Usage:** "The reward is too sparse, give a small bonus for getting closer to the goal."
**Related:** reward function, reward hacking, exploration
**Plain:** The learner rarely hears whether it's doing well, so extra hints are added along the way.
**Simple:** A treasure hunt with only a prize at the end is hard. Calling "warmer" or "colder" helps a lot.

### epsilon-greedy
**Meaning:** A simple exploration rule: with probability epsilon pick a random action, otherwise pick the one currently estimated best. Epsilon is often reduced over time. It is easy to implement but explores clearly bad options as readily as promising ones.
**Usage:** "Start epsilon at 1 and decay it, so early episodes are mostly exploration."
**Related:** exploration vs exploitation, multi-armed bandit, Thompson sampling
**Plain:** Usually do what has worked best so far, but now and then try something random.
**Simple:** You order your favorite dish most visits, and once in a while pick blindly in case there's something better.

### Thompson sampling (upper confidence bound)
**Meaning:** Two bandit strategies for balancing exploration and exploitation. Thompson sampling draws a plausible value for each option from its uncertainty and picks the highest draw. Upper confidence bound picks the option with the highest optimistic estimate.
**Usage:** "Use Thompson sampling for the headlines, so weak ones stop getting traffic quickly."
**Related:** multi-armed bandit, epsilon-greedy, A/B test
**Plain:** Smart ways to choose between options: give uncertain ones a fair chance, and favor the winners as evidence grows.
**Simple:** A new food stall with two good visits deserves another try more than one you've found average fifty times.

### Monte Carlo tree search (MCTS)
**Meaning:** A planning method that builds a search tree by repeatedly choosing a promising branch, expanding it, estimating its outcome with a random playout or a learned value network, and passing the result back up. It focuses effort where it matters.
**Usage:** "The policy network narrows the moves and MCTS looks ahead through them."
**Related:** AlphaGo and AlphaZero, self-play, upper confidence bound
**Plain:** To pick a move, the computer tries out many possible futures and favors the paths that tend to end well.
**Simple:** Before a chess move, you imagine how several games might continue and spend most thought on the promising ones.

### Gymnasium (OpenAI Gym)
**Meaning:** A Python library defining the standard interface for reinforcement learning environments, with reset and step methods plus a set of example tasks. It is the maintained successor to OpenAI Gym, now run by the Farama Foundation.
**Usage:** "Wrap our simulator in the Gymnasium interface and any RL library can train on it."
**Related:** Stable-Baselines3, state, action and reward, reinforcement learning agent
**Plain:** A common plug shape for practice worlds, so learning programs can connect to any of them.
**Simple:** Like a standard game controller port: build the game once, and any player can plug in.

### Stable-Baselines3
**Meaning:** A Python library of tested reinforcement learning algorithms in PyTorch, such as PPO, DQN and SAC, with a consistent training interface for Gymnasium environments. Teams use it as a reliable baseline before writing custom methods.
**Usage:** "Try PPO from Stable-Baselines3 before writing your own training loop."
**Related:** Gymnasium, PPO, PyTorch
**Plain:** A free set of ready-made learning methods for training agents by trial and error.
**Simple:** Like a cake mix: the tricky recipe is already done, you add your own ingredients, here your own game or task.

### world model
**Meaning:** A learned model that predicts how an environment changes, often including what will be observed next, given the current state and an action. Agents can plan or train inside it. The term also covers generative models that simulate interactive video scenes.
**Usage:** "The policy looks great inside the world model but fails for real, the predictions drift."
**Related:** model-based reinforcement learning, generative model, simulation
**Plain:** An AI's inner picture of how the world reacts when something is done.
**Simple:** You know a glass pushed off the table will fall and break, so you don't need to try it.

### embodied AI (vision-language-action model, VLA)
**Meaning:** AI that acts in the physical or a simulated world through a body such as a robot. A vision-language-action model takes camera images and an instruction and outputs motor commands, building on pretrained vision-language models.
**Usage:** "We fine-tune the VLA on our own demonstrations so it can handle the new gripper."
**Related:** vision-language model, imitation learning, world model
**Plain:** AI that doesn't just chat but sees through cameras and moves things, such as a robot arm following spoken instructions.
**Simple:** Tell a robot "put the apple in the bowl" and it looks, finds both and moves its arm to do it.

### AlphaFold
**Meaning:** A deep learning system from Google DeepMind that predicts a protein's 3D structure from its amino acid sequence, and in later versions its interactions with other molecules. It is a landmark of AI in science, and its predictions come with confidence scores and may still need checking by experiment.
**Usage:** "Check AlphaFold's confidence scores before trusting that loop region."
**Related:** deep learning, transformer, protein structure prediction
**Plain:** An AI that predicts the shape a protein folds into, which helps scientists study diseases and design medicines.
**Simple:** Like looking at a string of beads and predicting exactly how it will crumple into a knot.

### AlphaGo and AlphaZero
**Meaning:** DeepMind game-playing systems combining neural networks with Monte Carlo tree search. AlphaGo learned partly from human games and beat top Go players, while AlphaZero learned Go, chess and shogi from the rules through self-play alone.
**Usage:** "Their setup is basically AlphaZero: self-play feeding a network that guides the search."
**Related:** self-play, Monte Carlo tree search, reinforcement learning
**Plain:** Famous AI programs that became extremely strong at board games. The later one taught itself just by playing.
**Simple:** Given only the rules of chess, it played itself millions of times and discovered strong strategies on its own.

### human activity recognition
**Meaning:** Classifying what a person is doing, such as walking, cycling or falling, from wearable or phone sensor signals like accelerometer and gyroscope readings. Data is cut into time windows, and models should be tested on people not seen in training.
**Usage:** "Split by person, not by window, or the activity recognition score is way too optimistic."
**Related:** time series, action recognition, data leakage
**Plain:** A device guesses what you're doing from how it moves.
**Simple:** A smartwatch notices the rhythm of your arm swing and starts counting it as a run.

### tabular data
**Meaning:** Data arranged in rows and columns, such as database tables and spreadsheets, with mixed numeric and categorical features. Gradient boosted trees are a strong default here and often match or beat neural networks on it with less tuning.
**Usage:** "It's tabular data, start with gradient boosting before anyone suggests a neural net."
**Related:** gradient boosting, feature engineering, CatBoost
**Plain:** Information laid out like a spreadsheet, with one row per thing and one column per detail.
**Simple:** A list of apartments with columns for size, rooms, district and rent.

### CatBoost
**Meaning:** An open-source gradient boosting library from Yandex that handles categorical features directly, using ordered target statistics to limit leakage. It builds symmetric trees and often performs well with default settings on tabular data.
**Usage:** "Pass the category columns to CatBoost as they are, no one-hot encoding needed."
**Related:** gradient boosting, XGBoost, LightGBM, categorical feature
**Plain:** A free tool for making predictions from tables that copes well with text categories like city or color.
**Simple:** Many small yes-or-no rule trees, each fixing the previous ones' mistakes, and it understands "Berlin" without you turning it into numbers.

### voting classifier
**Meaning:** An ensemble that combines several classifiers, either by majority vote on their labels (hard voting) or by averaging their predicted probabilities (soft voting). It helps most when the models are decent and make different mistakes.
**Usage:** "A soft voting classifier over the three models gave a small but steady gain."
**Related:** ensemble learning, stacking, random forest
**Plain:** Several models each give an answer and the group decides together.
**Simple:** Three friends guess which film you'll like, and you go with what two of them say.

### AdaBoost
**Meaning:** An early boosting method that trains weak learners, often one-split trees, in sequence, increasing the weight of examples the previous ones got wrong and combining them by weighted vote. It can be sensitive to noisy labels and outliers.
**Usage:** "AdaBoost keeps chasing those mislabeled rows, clean them first."
**Related:** boosting, decision tree, gradient boosting
**Plain:** A team of very simple models is built one after another, each paying more attention to earlier mistakes.
**Simple:** Studying with flashcards, you repeat the ones you missed more often than the ones you already know.

### out-of-bag score
**Meaning:** A validation estimate for bagged ensembles such as random forests: each row is scored only by trees whose random sample didn't include it. It gives a check without a separate holdout, but misleads with grouped or time-ordered data.
**Usage:** "The out-of-bag score is close to cross-validation, so I'll use it for quick tuning."
**Related:** random forest, bagging, cross-validation
**Plain:** Each part of the forest is tested on data it never saw, giving a free check of quality.
**Simple:** Students each study a random selection of practice questions, then get quizzed on the ones they skipped.

### tree depth and pruning (max_depth)
**Meaning:** Limits that keep decision trees from memorizing training data: max_depth caps the number of splits from root to leaf, and pruning removes branches that add little. Too shallow underfits, too deep overfits, so values are tuned on validation data.
**Usage:** "Training accuracy is perfect and test is bad, lower max_depth."
**Related:** decision tree, overfitting, hyperparameter tuning
**Plain:** A limit on how many questions a decision tree may ask, so it learns general patterns instead of memorizing examples.
**Simple:** In twenty questions, asking far too many lets you describe one exact person, which is useless for recognizing anyone else.
