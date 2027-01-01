# Statistics and math

Statistics, probability and math behind data and machine learning.

### mean (average)
**Meaning:** The sum of values divided by their count, the most common summary of a numeric column. A few extreme values can pull it far from the typical case, so it is often read together with the median.
**Usage:** "The mean order value is skewed by a few bulk buyers, report the median too."
**Related:** median, outlier, weighted average, variance
**Plain:** Add up all the numbers and divide by how many there are. That gives the average.
**Simple:** Nine people earn a modest wage and one is a millionaire. The average says everyone is doing great.

### median
**Meaning:** The middle value of sorted data, or the midpoint of the two middle ones. Extreme values barely move it, which makes it a better picture of the typical case for skewed data such as incomes or latencies.
**Usage:** "Fill the missing incomes with the median, the mean is distorted by the top end."
**Related:** mean, percentile, quartile and IQR, outlier
**Plain:** Line all numbers up from smallest to largest and take the one in the middle.
**Simple:** Five children stand by height. The third one's height is the median, even if the tallest is a giant.

### mode (statistics)
**Meaning:** The value that occurs most often. It works for categories, where a mean makes no sense, and is used to fill missing entries. Data can have several modes, and several peaks often hint at mixed groups.
**Usage:** "Impute the missing browser field with the mode."
**Related:** mean, median, imputation, value_counts
**Plain:** It is the most common answer in a set of data.
**Simple:** A shoe shop notes which size sells most often. That size is the mode.

### variance
**Meaning:** The average squared distance of values from their mean, measuring spread. Its square root is the standard deviation. In machine learning it also describes how much a model changes with different training data.
**Usage:** "That feature has almost zero variance, drop it."
**Related:** standard deviation, mean, bias-variance tradeoff, covariance
**Plain:** Variance says how widely numbers are scattered around their average.
**Simple:** Two archers average the bull's-eye. One's arrows cluster tightly, the other's land all over the target.

### covariance
**Meaning:** A measure of whether two variables tend to move together (positive) or in opposite directions (negative). Its size depends on the units, which is why it is scaled into correlation. A covariance matrix is the input to PCA.
**Usage:** "Standardize first, otherwise the covariance is dominated by the salary column."
**Related:** correlation coefficient, variance, covariance matrix, principal component analysis
**Plain:** It shows whether two things usually rise and fall together or move against each other.
**Simple:** Hot days sell more ice cream and less soup: ice cream moves with temperature, soup against it.

### correlation coefficient (Pearson correlation)
**Meaning:** A number from -1 to 1 showing the strength and direction of a linear relationship between two variables. Zero means no linear link, not no link at all, and a strong value does not show that one causes the other.
**Usage:** "Those two features have a correlation of 0.98, keep only one."
**Related:** Spearman correlation, covariance, correlation matrix, causation
**Plain:** It scores how closely two things follow a straight-line pattern together, from perfectly opposite to perfectly in step.
**Simple:** Taller people tend to weigh more, so the score is positive. It isn't 1, because plenty of people break the pattern.

### Spearman correlation (rank correlation)
**Meaning:** The Pearson correlation computed on the ranks of the values instead of the values themselves. It detects consistently rising or falling relationships even when curved, and it is less sensitive to outliers.
**Usage:** "Use Spearman here, the relationship rises steadily but is far from a straight line."
**Related:** correlation coefficient, outlier, monotonic relationship, ranking
**Plain:** It checks whether the order of one thing matches the order of another, without caring about exact amounts.
**Simple:** If the fastest runner also trained most, the second fastest second most, and so on, the score is perfect.

### correlation matrix
**Meaning:** A square table of correlation coefficients between every pair of numeric variables, usually shown as a heatmap during exploration. It helps spot redundant features and suspiciously strong links to the target that may signal leakage.
**Usage:** "The correlation matrix shows one column almost equal to the target, check for leakage."
**Related:** correlation coefficient, heatmap, multicollinearity, feature selection
**Plain:** It is a grid showing how strongly each column of data moves together with every other one.
**Simple:** A distance chart between cities, except each box says how closely two measurements go together.

### percentile (quantile)
**Meaning:** A value below which a given share of observations falls. The 95th percentile, p95, is the point 95 percent of values don't exceed. Quantiles express the same idea with fractions from 0 to 1.
**Usage:** "Average latency looks fine, but p95 doubled after the model update."
**Related:** median, quartile and IQR, latency, histogram
**Plain:** It tells you what share of all values lie below a certain point.
**Simple:** A child at the 90th percentile for height is taller than about 90 of 100 children of the same age.

### quartile and IQR (interquartile range)
**Meaning:** Quartiles are the cut points that divide sorted data into four equal parts. The IQR is the distance between the first and third, covering the middle half, and points far beyond it are often flagged as outliers.
**Usage:** "Flag anything more than 1.5 IQR outside the quartiles and look at those rows."
**Related:** median, percentile, box plot, outlier
**Plain:** The data is cut into four equal groups. The IQR, interquartile range, is how wide the middle two groups are.
**Simple:** Line up a class by height, ignore the shortest and tallest quarters, and measure the spread of those left.

### outlier
**Meaning:** A value far from the rest of the data. It can be an error, such as a unit mix-up, or a real rare event, so it should be investigated before deciding to remove, cap, transform or keep it for training.
**Usage:** "That age of 900 is an outlier from bad input, but the huge order is real."
**Related:** anomaly detection, quartile and IQR, data cleaning, winsorization
**Plain:** An outlier is a number that sits far away from all the others. It may be a mistake or something genuinely unusual.
**Simple:** A class of children and one giraffe in the height list.

### skewness
**Meaning:** A measure of how lopsided a distribution is. Positive skew means a long tail toward large values, negative toward small ones. Strong skew can hurt some models, and transforms such as the logarithm often reduce it.
**Usage:** "Income is heavily right-skewed, so log it before the linear model."
**Related:** log transform, kurtosis, median, histogram
**Plain:** Skewness says whether data stretches out further on one side than the other.
**Simple:** Most commutes take 20 to 30 minutes, a few take two hours. The chart has a long tail to the right.

### kurtosis
**Meaning:** A measure of how heavy a distribution's tails are compared with a normal distribution. High kurtosis means extreme values occur more often than a bell curve would suggest, which matters for risk estimates and outlier handling.
**Usage:** "The returns have high kurtosis, so don't assume normal errors."
**Related:** skewness, normal distribution, outlier, variance
**Plain:** It shows how likely very extreme values are, compared with an ordinary bell-shaped spread.
**Simple:** Two places share a typical rainfall, but one gets sudden huge downpours far more often.

### long-tail distribution (power law)
**Meaning:** A shape where a few items account for much of the volume and very many items are rare. A power law is one specific form of it. Averages mislead, and models often perform poorly on the rare classes.
**Usage:** "Most searches are for a few products, but the long tail is where our recommender fails."
**Related:** class imbalance, skewness, Zipf's law, log transform
**Plain:** A few things are very popular, and a huge number of other things each happen only rarely.
**Simple:** A few songs get millions of plays, while countless others get a handful each.

### log transform
**Meaning:** Replacing values with their logarithm to compress large ranges and reduce right skew in features or targets such as prices and counts. Zeros need log1p or similar, negative values don't work, and predictions must be converted back.
**Usage:** "Train on log1p of the sales count and apply expm1 to the predictions."
**Related:** skewness, feature engineering, feature scaling, long-tail distribution
**Plain:** A math step that squeezes very large numbers closer to the small ones, so that a few giants don't dominate.
**Simple:** Counting zeros instead of amounts: 10, 1,000 and 100,000 become 1, 3 and 5.

### confidence interval
**Meaning:** A range around an estimate, such as a model's accuracy, showing its uncertainty due to sampling. A 95 percent interval comes from a procedure that captures the true value in about 95 percent of repeated samples.
**Usage:** "The new model is one point better, but the confidence intervals overlap a lot."
**Related:** standard error, margin of error, bootstrapping, statistical significance
**Plain:** Instead of one number, you give a range that likely contains the truth, because you only measured part of everything.
**Simple:** A weather forecast saying 18 to 22 degrees is more honest than exactly 20.

### statistical significance
**Meaning:** A result is called significant when data this extreme would be unlikely if there were no real effect, judged against a threshold chosen in advance. It says nothing about how large or useful the effect is.
**Usage:** "The lift is significant, but it's tiny and not worth the extra serving cost."
**Related:** p-value, effect size, hypothesis test, confidence interval
**Plain:** It means a difference is hard to explain by luck alone. It doesn't mean the difference is big or important.
**Simple:** A coin landing heads 70 times in 100 is suspicious. Three heads in five tosses is ordinary luck.

### effect size
**Meaning:** How big a difference or relationship is, such as a change in conversion rate or a standardized measure like Cohen's d. Significance depends on sample size as well, so effect size is what tells whether a result matters.
**Usage:** "Report the effect size, a significant 0.01 percent gain won't impress anyone."
**Related:** statistical significance, statistical power, minimum detectable effect, confidence interval
**Plain:** It answers how much difference something makes, not just whether there is one.
**Simple:** Two diets both work for certain, but one loses you 100 grams and the other 5 kilos.

### statistical power
**Meaning:** The probability that a test detects an effect of a given size if it really exists. It rises with sample size and effect size and falls with noise, and it is planned before an experiment, often at 80 percent or higher.
**Usage:** "With this traffic the test has low power, no result won't mean no effect."
**Related:** sample size, minimum detectable effect, Type I and Type II error, effect size
**Plain:** It is the chance that your experiment will notice a real difference instead of missing it.
**Simple:** A weak torch may miss a coin in a dark room. A brighter one will very likely find it.

### sample size
**Meaning:** The number of observations used for an estimate or experiment. Larger samples reduce random error, but not bias. The size needed for an A/B test follows from the baseline, the smallest effect of interest and the desired power.
**Usage:** "Calculate the sample size before launching, not after seeing the numbers."
**Related:** statistical power, minimum detectable effect, standard error, random sampling
**Plain:** It is how many cases you looked at. Too few, and the result may just be chance.
**Simple:** Two friends liking a film says little. Two thousand viewers liking it says much more.

### minimum detectable effect (MDE)
**Meaning:** The smallest true change an experiment is designed to detect with a chosen power and significance level. Smaller effects need far more users, so the MDE is set from what would be worth acting on.
**Usage:** "With two weeks of traffic our MDE is a 3 percent lift, anything smaller we won't see."
**Related:** statistical power, sample size, effect size, A/B test
**Plain:** It is the smallest difference your test is able to notice reliably.
**Simple:** A bathroom scale shows if you gain a kilo, but not the weight of one grape.

### Type I and Type II error (alpha and beta)
**Meaning:** A Type I error reports an effect that isn't there, with its rate limited by alpha. A Type II error misses a real effect, with probability beta, and power equals one minus beta.
**Usage:** "Lowering alpha cuts false wins but raises the Type II error unless we add traffic."
**Related:** statistical power, statistical significance, false positive, false negative
**Plain:** One mistake is a false alarm. The other is missing something real.
**Simple:** A smoke detector that shrieks at toast makes the first error. One that sleeps through a fire makes the second.

### t-test
**Meaning:** A hypothesis test for whether two means differ more than random variation would explain, relative to their spread and sample sizes. Welch's version doesn't assume equal variances, and paired data needs a paired test.
**Usage:** "Run a Welch t-test on revenue per user between the two groups."
**Related:** p-value, ANOVA, non-parametric test, confidence interval
**Plain:** It checks whether the averages of two groups are really different or just differ by chance.
**Simple:** One class scores slightly higher than another. The test asks whether that gap is bigger than ordinary ups and downs.

### chi-squared test (chi-square)
**Meaning:** A test comparing observed category counts with the counts expected under a hypothesis, such as two variables being independent or a traffic split being even. It needs counts, not percentages, and reasonably large expected values.
**Usage:** "A chi-squared test on the group sizes says the 50/50 split is broken."
**Related:** contingency table, sample ratio mismatch, p-value, independence
**Plain:** It checks whether the number of cases in each category is surprisingly different from what you expected.
**Simple:** Roll a die 600 times expecting about 100 of each face. Getting 200 sixes is a warning sign.

### ANOVA (analysis of variance)
**Meaning:** A test of whether the means of three or more groups differ, by comparing variation between groups with variation within them. A significant result says at least one differs, and follow-up tests show which.
**Usage:** "ANOVA says the layouts differ, now run pairwise comparisons to see which one."
**Related:** t-test, variance, post-hoc test, multiple comparisons problem
**Plain:** ANOVA, analysis of variance, checks in one go whether several group averages are truly different.
**Simple:** Comparing plants under three fertilizers: are the differences between the three bigger than between plants given the same one?

### non-parametric test (Mann-Whitney U)
**Meaning:** A test that doesn't assume a particular distribution shape, often working on ranks. Mann-Whitney U compares two independent groups by whether values in one tend to be larger, which is not the same as comparing means.
**Usage:** "Session length is very skewed, so I used Mann-Whitney U."
**Related:** t-test, Spearman correlation, skewness, p-value
**Plain:** These tests compare groups by the order of values, without assuming the data looks like a bell curve.
**Simple:** To compare two running clubs, line everyone up by finishing time and see which club tends to be nearer the front.

### multiple comparisons problem (Bonferroni correction)
**Meaning:** Testing many hypotheses raises the chance that some look significant by luck. The Bonferroni correction divides the significance threshold by the number of tests, which is simple but conservative, and false discovery rate methods are a common alternative.
**Usage:** "We checked twenty segments, so correct for multiple comparisons before celebrating one."
**Related:** p-hacking, false discovery rate, statistical significance, Type I and Type II error
**Plain:** If you check enough things, something will look special by pure chance, so each finding needs a stricter bar.
**Simple:** Flip many coins ten times each and one may land heads nine times. That coin isn't magic.

### p-hacking (data dredging)
**Meaning:** Trying different metrics, subgroups, exclusions or stopping points until a result looks significant, and reporting only that one. It produces false findings, and is limited by fixing the analysis plan in advance and reporting everything tried.
**Usage:** "Picking the segment after seeing the data is p-hacking, rerun it as a new test."
**Related:** multiple comparisons problem, peeking, preregistration, statistical significance
**Plain:** It means searching through data until something looks like a discovery, then presenting it as if that was the plan.
**Simple:** Shooting arrows at a wall first and painting the target around the best one afterwards.

### peeking (optional stopping)
**Meaning:** Repeatedly checking a running A/B test and stopping as soon as it crosses the significance threshold. With standard tests this inflates false positives a lot, so use a fixed sample size or a sequential method.
**Usage:** "It looked significant on day two because we were peeking, wait for the planned sample."
**Related:** sequential testing, sample size, Type I and Type II error, A/B test
**Plain:** If you keep looking and stop at the first good moment, luck can easily look like success.
**Simple:** Ending a football match the moment your team is ahead makes your team look far better than it is.

### sequential testing (always-valid inference)
**Meaning:** Experiment methods designed for looking at results while data arrives, with adjusted thresholds or intervals that keep the false positive rate controlled. Tests can stop early, at some cost in power or average sample size.
**Usage:** "Our platform uses sequential testing, so checking the dashboard daily is fine."
**Related:** peeking, A/B test, confidence interval, statistical power
**Plain:** These are statistics built so you may check an experiment early and often without fooling yourself.
**Simple:** A referee with rules for ending a match early only when the lead is truly overwhelming.

### population and sample
**Meaning:** The population is the whole group you want conclusions about, the sample is the part you actually measured. Estimates generalize only as far as the sample represents the population, which matters when training data differs from real users.
**Usage:** "Our sample is only iOS users, so don't claim it for the whole population."
**Related:** random sampling, sampling bias, standard error, data drift
**Plain:** The population is everyone you care about. The sample is the few you actually looked at.
**Simple:** Tasting one spoonful to judge the whole pot of soup, which works only if the soup is well stirred.

### random sampling
**Meaning:** Selecting records by chance so that, in simple random sampling, each has the same probability of being picked. It avoids selection bias and supports uncertainty estimates, unlike taking the first or the most convenient rows.
**Usage:** "Don't take the first 10,000 rows, draw a random sample."
**Related:** population and sample, stratified sampling, random seed, sampling bias
**Plain:** You pick items by pure chance, so no particular kind is favored.
**Simple:** Drawing names from a well-shaken hat instead of choosing the people sitting nearest.

### stratified sampling
**Meaning:** Dividing the population into groups such as class or country and sampling within each, often in proportion to its size. It keeps small groups represented and can reduce the variance of estimates.
**Usage:** "Stratify the split by label so the rare fraud cases land in both sets."
**Related:** random sampling, class imbalance, train_test_split, cross-validation
**Plain:** You first sort people or items into groups and then pick from every group, so none gets left out.
**Simple:** Choosing a school panel with pupils from every year, not just drawing names and hoping.

### reservoir sampling
**Meaning:** An algorithm that keeps a uniform random sample of k items from a stream whose length isn't known in advance, in one pass and with memory for only k items. Each new item replaces a stored one with decreasing probability.
**Usage:** "Use reservoir sampling to keep 10,000 random events from the endless log."
**Related:** random sampling, streaming data, data pipeline, algorithm
**Plain:** It picks a fair random handful from a flow of items, even when nobody knows how many will come.
**Simple:** A jar with room for ten raffle tickets while tickets keep arriving: newcomers get in by chance, pushing an old one out.

### bootstrapping (bootstrap resampling)
**Meaning:** Estimating uncertainty by repeatedly drawing samples with replacement from your data, each the same size as the original, and recomputing the statistic. The spread of the results gives standard errors or confidence intervals for almost any metric.
**Usage:** "Bootstrap the test set to get an interval around that F1 score."
**Related:** confidence interval, standard error, random sampling, bagging
**Plain:** You reuse your own data many times, shuffled and with repeats, to see how much your result could vary.
**Simple:** Drawing marbles from a bag, putting each back, again and again, to see how much the share of red ones jumps around.

### Monte Carlo simulation
**Meaning:** Estimating a quantity by running many trials with randomly drawn inputs and summarizing the outcomes. Data teams use it for risk, forecasting and power analysis, and accuracy improves slowly as the number of runs grows.
**Usage:** "Run a Monte Carlo over the demand forecast to see how often we run out of stock."
**Related:** MCMC, random variable, law of large numbers, simulation
**Plain:** The computer tries many random what-if cases and counts how things turn out.
**Simple:** Instead of calculating the odds of a board game, you play it thousands of times and count wins.

### MCMC (Markov chain Monte Carlo)
**Meaning:** Algorithms that draw samples from a probability distribution that is hard to compute directly, by building a Markov chain that settles into it. It is central to Bayesian inference, and convergence has to be checked with diagnostics.
**Usage:** "The MCMC chains haven't mixed, don't trust the posterior yet."
**Related:** prior and posterior, stochastic process, Monte Carlo simulation, Bayesian inference
**Plain:** A method that explores possibilities step by step, spending more time where they are more likely, to map out uncertainty.
**Simple:** A walker who lingers in busy parts of town. Noting where they are over time reveals where the crowds are.

### prior and posterior
**Meaning:** In Bayesian statistics, the prior is the probability distribution you assume for an unknown before seeing the data, and the posterior is the updated one after combining it with the likelihood of that data.
**Usage:** "With so little data the prior dominates the posterior, check how sensitive it is."
**Related:** Bayes' theorem, likelihood, MCMC, Bayesian inference
**Plain:** The prior is what you believed beforehand. The posterior is what you believe after looking at the evidence.
**Simple:** You think rain is unlikely today, then see dark clouds. Your updated guess is the posterior.

### likelihood
**Meaning:** The probability, or density, of the observed data viewed as a function of the model's parameters. Fitting often means maximizing it, and common loss functions such as cross-entropy are negative log-likelihoods.
**Usage:** "Minimizing log loss is just maximizing the likelihood of the labels."
**Related:** maximum likelihood estimation, prior and posterior, cross-entropy, loss function
**Plain:** It measures how well a particular explanation accounts for what was actually observed.
**Simple:** A coin shows 9 heads in 10. A coin biased toward heads explains that far better than a fair one.

### conditional probability
**Meaning:** The probability of an event given that another is known to have happened, written P(A given B). Classifiers often estimate the probability of a class given the features. Swapping the two sides is a common mistake.
**Usage:** "The chance of fraud given an alert is not the chance of an alert given fraud."
**Related:** Bayes' theorem, joint and marginal probability, base rate, precision
**Plain:** It is the chance of something once you already know something else.
**Simple:** The chance of a wet street is higher once you know it rained. A wet street alone doesn't prove rain.

### joint and marginal probability
**Meaning:** A joint probability is the chance that two or more events or values occur together. A marginal probability is the chance of one on its own, obtained by summing or integrating the joint over the others.
**Usage:** "Sum the joint table across devices to get the marginal click rate."
**Related:** conditional probability, independence, contingency table, random variable
**Plain:** Joint means two things happening together. Marginal means one thing, regardless of the other.
**Simple:** A table of hair color by eye color: one box is joint, a row total in the margin is marginal.

### independence (statistical independence, i.i.d.)
**Meaning:** Two events are independent when knowing one doesn't change the probability of the other. Many methods assume samples are i.i.d., independent and identically distributed, which repeated rows per user or time series often violate.
**Usage:** "These rows aren't i.i.d., the same patient appears twenty times, so split by patient."
**Related:** random sampling, conditional probability, data leakage, stationarity
**Plain:** Independent things don't influence each other. Many calculations assume each example is separate and drawn the same way.
**Simple:** One coin flip tells you nothing about the next. Today's weather does tell you something about tomorrow's.

### expected value (expectation)
**Meaning:** The probability-weighted average of all possible outcomes of a random quantity. Training minimizes an estimate of the expected loss, and decisions can be compared by expected cost or return.
**Usage:** "Set the threshold by expected cost, a missed fraud is far worse than a false alarm."
**Related:** random variable, mean, loss function, variance
**Plain:** It is what you would get on average if the same uncertain situation happened many times.
**Simple:** A ticket wins 100 euros once in 200 tries. On average it is worth 50 cents.

### random variable
**Meaning:** A quantity whose value depends on a chance outcome, described by a probability distribution. It can be discrete, like a count of clicks, or continuous, like a response time. Models treat data and noise as random variables.
**Usage:** "Treat daily signups as a random variable and model its distribution, not one number."
**Related:** probability distribution, expected value, variance, probability density function
**Plain:** It is a number you can't know in advance, although you can say how likely its values are.
**Simple:** The result of a dice roll before you throw: unknown, but you know each face is equally likely.

### binomial and Bernoulli distribution
**Meaning:** A Bernoulli variable is a single yes-or-no trial with success probability p. The binomial distribution counts successes in n independent such trials with the same p, the usual model for clicks and conversions.
**Usage:** "Each visitor converts or not, so the daily count is roughly binomial."
**Related:** conversion rate, independence, Poisson distribution, probability distribution
**Plain:** One describes a single yes or no. The other describes how many yeses you get from many tries.
**Simple:** One coin toss is Bernoulli. The number of heads in 20 tosses is binomial.

### Poisson distribution
**Meaning:** A model for the number of events in a fixed interval when they occur independently at a constant average rate. Its mean equals its variance, so real data that varies more, known as overdispersion, needs another model.
**Usage:** "Support tickets per hour look Poisson, except during outages."
**Related:** exponential distribution, binomial and Bernoulli distribution, variance, count data
**Plain:** It describes how many times something happens in a set period when events arrive at random but at a steady average.
**Simple:** A bakery averages 4 customers per ten minutes. Some stretches bring 1, others 7.

### uniform distribution
**Meaning:** A distribution where every value in a range, or every item in a set, is equally likely. It is used for random selection, some weight initialization schemes and sampling settings in random search.
**Usage:** "Sample the dropout rate uniformly, but the learning rate on a log scale."
**Related:** random search, probability distribution, random sampling, weight initialization
**Plain:** Every possible value has the same chance, with none preferred.
**Simple:** A fair die: each of the six faces comes up equally often in the long run.

### exponential distribution
**Meaning:** A model for the waiting time between events that occur independently at a constant rate. It is memoryless: the time already waited doesn't change how long you should still expect to wait.
**Usage:** "Request gaps look exponential, so a Poisson arrival model is reasonable."
**Related:** Poisson distribution, random variable, survival analysis, probability distribution
**Plain:** It describes how long you wait for the next random event. Short waits are common and long ones rare.
**Simple:** Waiting for the next shooting star: having watched ten minutes already doesn't make one more due.

### probability density function (PDF, CDF)
**Meaning:** For a continuous variable, the density curve (PDF) shows where values are concentrated, and the area under it over a range is a probability. The cumulative distribution function (CDF) gives the probability of being at or below a value.
**Usage:** "Read the CDF at 200 ms to see what share of requests are fast enough."
**Related:** random variable, histogram, percentile, probability distribution
**Plain:** One curve shows which values are common. The other shows the running total of the chance up to each point.
**Simple:** Rain per hour through a day is the density. The water collected in the bucket so far is the cumulative curve.

### law of large numbers
**Meaning:** The theorem that the average of many independent samples from the same distribution approaches its expected value as the sample grows, provided that value exists. It doesn't say short runs balance out.
**Usage:** "The conversion rate jumps around on day one, it'll settle as traffic accumulates."
**Related:** expected value, central limit theorem, sample size, Monte Carlo simulation
**Plain:** The more often you repeat something random, the closer the average gets to its true value.
**Simple:** Ten coin tosses may give 8 heads. Ten thousand tosses will land close to half.

### central limit theorem (CLT)
**Meaning:** The result that the mean of many independent samples with finite variance is approximately normally distributed, whatever the original shape. It justifies many tests and intervals, though heavily skewed data needs larger samples.
**Usage:** "Revenue per user is skewed, but with this much data the CLT makes the mean well behaved."
**Related:** normal distribution, standard error, law of large numbers, confidence interval
**Plain:** Averages of many random values tend to form a bell-shaped curve, even if the values themselves don't.
**Simple:** One die roll is flat across 1 to 6. The average of 30 rolls clusters around 3.5 like a hill.

### standard error
**Meaning:** The standard deviation of an estimate across repeated samples, showing how much it would wobble. For a mean it is the standard deviation divided by the square root of the sample size.
**Usage:** "The standard error across folds is bigger than the gap between the two models."
**Related:** standard deviation, confidence interval, sample size, bootstrapping
**Plain:** It says how much your result would likely change if you collected the data again.
**Simple:** Weigh a few apples from a crate, then a few others. How much those averages differ is what it describes.

### margin of error
**Meaning:** Half the width of a confidence interval, usually quoted as plus or minus around a survey result. It covers random sampling error only, not bias from who answered or how questions were asked.
**Usage:** "The gap is two points with a margin of error of three, so we can't call it."
**Related:** confidence interval, standard error, sample size, sampling bias
**Plain:** It is the plus or minus that shows how far off a measured figure might be by chance.
**Simple:** A poll says 40 percent, plus or minus 3, so the truth is plausibly between 37 and 43.

### regression to the mean
**Meaning:** The tendency of an extreme measurement to be followed by one closer to average, because part of the extreme was luck. It can make an intervention on the worst or best cases look effective when it did nothing.
**Usage:** "We picked the worst stores, some recovery is just regression to the mean."
**Related:** control group and treatment group, mean, variance, counterfactual
**Plain:** After an unusually good or bad result, the next one tends to be more ordinary, even if nothing changed.
**Simple:** After a player's best game ever, the next game is usually weaker, with or without a pep talk.

### Simpson's paradox
**Meaning:** A trend that appears in every subgroup can vanish or reverse when the groups are combined, because group sizes and a confounding variable differ. Analysts check relevant segments before trusting an aggregate.
**Usage:** "Conversion rose on mobile and desktop but fell overall, classic Simpson's paradox from the traffic mix."
**Related:** confounding variable, segmentation, causal inference, weighted average
**Plain:** The overall numbers can tell the opposite story of what happens inside every group.
**Simple:** A hospital can do better with both mild and severe cases yet look worse overall because it gets far more severe ones.

### survivorship bias
**Meaning:** Drawing conclusions only from cases that made it into the data, such as current customers or funds that still exist, while the failed ones are missing. Results then look better and causes get misread.
**Usage:** "The churn model only saw active accounts, that's survivorship bias."
**Related:** sampling bias, selection bias, population and sample, churn
**Plain:** If you only study the winners, you miss what happened to everyone who dropped out.
**Simple:** Asking only marathon finishers whether the training plan works ignores all who quit with sore knees.

### counterfactual
**Meaning:** What would have happened to the same user or system without a change. It can never be observed directly, so causal methods estimate it from control groups or comparable data.
**Usage:** "Sales rose, but what's the counterfactual, would December have lifted them anyway?"
**Related:** causal inference, control group and treatment group, difference-in-differences, randomized controlled trial
**Plain:** It is the what-if story: what would have happened if you had done nothing.
**Simple:** You took a pill and the headache went. The question is whether it would have gone without the pill.

### difference-in-differences (DiD)
**Meaning:** A causal method that compares the before-and-after change in a group that got a change with the change in a group that didn't. It assumes both would have moved in parallel otherwise.
**Usage:** "We can't randomize by user, so compare the launch region with a similar one using DiD."
**Related:** counterfactual, control group and treatment group, causal inference, parallel trends
**Plain:** You see how much one group changed, subtract how much a similar untouched group changed, and credit the rest to your action.
**Simple:** Your plant grew 10 cm with fertilizer and the neighbor's grew 6 without. The fertilizer likely added about 4.

### propensity score matching
**Meaning:** A method for observational data that estimates each unit's probability of receiving a treatment from its features and pairs treated with untreated units of similar probability. It only adjusts for factors that were measured.
**Usage:** "Match adopters to non-adopters on propensity score before comparing retention."
**Related:** causal inference, confounding variable, counterfactual, randomized controlled trial
**Plain:** To judge an effect without an experiment, you compare people who were similarly likely to get it, some who did and some who didn't.
**Simple:** Comparing two similar gym-minded people, one who joined and one who didn't, rather than athletes with couch lovers.

### uplift modeling
**Meaning:** Predicting how much an action, such as a discount, changes each person's behavior compared with doing nothing. It targets those who can be persuaded rather than those who would buy anyway, and usually needs randomized data to train.
**Usage:** "Use uplift modeling so we stop sending coupons to people who'd pay full price."
**Related:** causal inference, control group and treatment group, counterfactual, propensity score matching
**Plain:** It guesses for whom an offer actually makes a difference.
**Simple:** Handing umbrellas to people who would otherwise get wet, not to those already carrying one.

### randomized controlled trial (RCT)
**Meaning:** An experiment where chance decides who gets the change and who doesn't, so the groups differ only randomly in everything else. It gives the strongest causal evidence, and online A/B tests are a form of it.
**Usage:** "An RCT will settle it, the observational data is full of confounders."
**Related:** A/B test, control group and treatment group, causal inference, random sampling
**Plain:** People are split into groups by lottery, one gets the new thing, and the results are compared.
**Simple:** Flip a coin for each patient to decide who gets the new medicine, so nobody picks the healthiest for it.

### control group and treatment group
**Meaning:** In an experiment, the treatment group receives the change and the control group keeps the current experience under the same conditions. The difference between them estimates the effect, provided assignment was random.
**Usage:** "Keep 10 percent in the control group so we can measure the long-term effect."
**Related:** A/B test, randomized controlled trial, counterfactual, holdout group
**Plain:** One group gets something new and another doesn't, so you can see what difference it made.
**Simple:** Water one pot with plant food and another with plain water, side by side on the same windowsill.

### novelty effect
**Meaning:** A temporary change in behavior because something is new, such as extra clicks on a redesigned button, which fades with familiarity. Experiments run long enough, or analyzed by user tenure, help separate it from a lasting effect.
**Usage:** "The lift shrank every week, looks like a novelty effect."
**Related:** A/B test, primacy effect, control group and treatment group, retention
**Plain:** People try new things out of curiosity, so early numbers can look better than they will stay.
**Simple:** A new café is packed the first week. The real question is how busy it is three months later.

### sample ratio mismatch (SRM)
**Meaning:** When the observed sizes of experiment groups differ from the planned split by more than chance allows. It points to broken assignment, logging or filtering, so the results shouldn't be trusted until the cause is found.
**Usage:** "We planned 50/50 and got 52/48 on a million users, that's SRM, stop reading the metrics."
**Related:** A/B test, chi-squared test, logging, control group and treatment group
**Plain:** The groups in a test should have the sizes you planned. If they clearly don't, something is broken.
**Simple:** A fair coin gave 520,000 heads and 480,000 tails. Before anything else, check the coin.

### CUPED (variance reduction)
**Meaning:** Controlled-experiment Using Pre-Experiment Data, a technique that adjusts each user's metric using their behavior from before the test. It removes predictable noise, so effects can be detected with less traffic, without biasing the estimate when assignment is random.
**Usage:** "Apply CUPED with last month's spend and the intervals get much tighter."
**Related:** A/B test, variance, statistical power, covariance
**Plain:** Knowing how people behaved before the test helps separate the effect of your change from differences that were already there.
**Simple:** To judge a running shoe, compare each runner with their own earlier times, not only with each other.

### vectors in math (coordinate vector)
**Meaning:** An ordered list of numbers that represents a point or a direction in a space. In data work a row of features or an embedding is a vector, and distance and dot product measure how vectors relate.
**Usage:** "Each user is a vector of 300 numbers, so similarity is just a dot product."
**Related:** matrix, scalar, norm, embedding
**Plain:** A vector is a list of numbers in a fixed order that describes one thing.
**Simple:** Describing a flat as rooms, size, rent: 3, 70, 900. Swap the order and it means something else.

### matrix
**Meaning:** A rectangular grid of numbers with rows and columns. Datasets are often stored as samples by features, and neural network layers hold their weights in matrices that are multiplied with the inputs.
**Usage:** "The feature matrix is a million rows by forty columns."
**Related:** vectors in math, matrix multiplication, tensor, transpose
**Plain:** A matrix is a table of numbers that can be calculated with as a whole.
**Simple:** A class grade sheet: one row per pupil, one column per subject.

### scalar
**Meaning:** A single number, as opposed to a vector, matrix or larger tensor. In training, the loss is a scalar, which is what backpropagation starts from, and so are settings such as the learning rate.
**Usage:** "Call mean on the losses, backward needs a scalar."
**Related:** vectors in math, matrix, tensor, loss function
**Plain:** A scalar is just one plain number.
**Simple:** The temperature on a thermometer is one number. A week of temperatures is a list of them.

### matrix multiplication (matmul)
**Meaning:** Combining two matrices by taking dot products of the rows of the first with the columns of the second, so the inner dimensions must match. It makes up most of the computation in neural networks and runs well on GPUs.
**Usage:** "Shape error in matmul: you have 64 by 128 times 64 by 10."
**Related:** matrix, dot product, GPU, broadcasting
**Plain:** A fixed rule for multiplying two number tables into a new one. AI models do enormous amounts of it.
**Simple:** Multiply a table of each person's fruit basket by a table of fruit prices to get what each person pays.

### transpose
**Meaning:** Flipping a matrix so rows become columns, or more generally reordering the axes of a tensor. It is used to make shapes fit for multiplication, and in NumPy it usually creates a view without moving data.
**Usage:** "Transpose the weights, the dimensions are the wrong way round."
**Related:** matrix, axis, matrix multiplication, stride and memory layout
**Plain:** Transposing turns a table on its side, so that what was across now goes down.
**Simple:** A timetable with days across and hours down becomes one with hours across and days down.

### identity matrix
**Meaning:** A square matrix with ones on the diagonal and zeros elsewhere, which leaves any compatible matrix or vector unchanged when multiplied. It appears in regularized regression, some weight initialization and as a reference point in linear algebra.
**Usage:** "Ridge regression adds a scaled identity matrix so the inverse stays stable."
**Related:** matrix, matrix multiplication, ridge regression, inverse matrix
**Plain:** It is the number table that works like multiplying by one: nothing changes.
**Simple:** Multiplying 7 by 1 gives 7. The identity matrix does the same for whole tables of numbers.

### matrix rank
**Meaning:** The number of linearly independent rows or columns of a matrix, meaning how many distinct directions it really contains. A low-rank matrix can be stored as the product of two thin ones, the idea behind LoRA and matrix factorization.
**Usage:** "The update is low rank, so LoRA only needs two small matrices."
**Related:** LoRA, singular value decomposition, matrix, dimensionality reduction
**Plain:** Rank tells how much genuinely different information a number table holds, ignoring rows that only repeat others in a new mix.
**Simple:** A price list where every column is just the first one doubled or tripled really holds one column of information.

### eigenvalue and eigenvector
**Meaning:** An eigenvector is a nonzero vector that a square matrix only scales, and the eigenvalue is that scale factor. In PCA, eigenvectors of the covariance matrix give the main directions of variation and eigenvalues their size.
**Usage:** "The first eigenvalue explains most of the variance, so two components are enough."
**Related:** principal component analysis, covariance, matrix, singular value decomposition
**Plain:** These are special directions that a transformation only stretches or shrinks, and the amount of stretch.
**Simple:** Pull a rubber sheet sideways: a line drawn along the pull gets longer but keeps pointing the same way.

### singular value decomposition (SVD)
**Meaning:** Factoring a matrix into two sets of orthogonal directions and a list of singular values that show the strength of each. Keeping only the largest gives the best low-rank approximation, used in PCA, compression and recommendations.
**Usage:** "Truncated SVD on the ratings matrix gives us 50 latent factors."
**Related:** principal component analysis, matrix rank, orthogonality, recommender system
**Plain:** It breaks a big number table into layers ordered by importance, so you can keep only the ones that matter.
**Simple:** A photo rebuilt from broad shapes first and fine detail later: stop early and it is still recognizable.

### orthogonality
**Meaning:** Vectors are orthogonal when their dot product is zero, meaning they are at right angles and one has no component along the other. PCA components are orthogonal, and orthogonal initialization helps keep signals stable in networks.
**Usage:** "The components are orthogonal, so the new features aren't linearly correlated."
**Related:** dot product, principal component analysis, singular value decomposition, cosine similarity
**Plain:** Two directions at right angles don't overlap: moving along one doesn't move you along the other.
**Simple:** On a map, walking due north gets you no further east.

### norm (vector norm, L1 norm, L2 norm)
**Meaning:** A measure of a vector's size. The L1 norm adds absolute values and the L2 norm is the straight-line length. Norms appear in regularization penalties, gradient clipping and vector normalization.
**Usage:** "Clip the gradients by their L2 norm to stop the loss from exploding."
**Related:** regularization, gradient clipping, vectors in math, distance metric
**Plain:** A norm measures how long or large a list of numbers is when seen as an arrow.
**Simple:** Walking 3 blocks east and 4 north is 7 blocks on foot, but 5 in a straight line.

### distance metric
**Meaning:** A function that scores how far apart two points are, such as Euclidean, Manhattan or cosine distance. The choice and the feature scaling decide which items count as neighbors, and some popular scores are not metrics in the strict mathematical sense.
**Usage:** "k-means got weird because the distance metric is dominated by the unscaled column."
**Related:** cosine similarity, Manhattan distance, feature scaling, k-nearest neighbors
**Plain:** It is the rule for measuring how different two things are.
**Simple:** Two homes can be close as the crow flies yet far by road. Which measure you use changes who is your neighbor.

### Manhattan distance
**Meaning:** The sum of the absolute differences between two points along each axis, also called L1 distance. Compared with straight-line distance, it lets single large differences weigh less.
**Usage:** "Try Manhattan distance in the k-NN, the features have some large spikes."
**Related:** distance metric, norm, Hamming distance, k-nearest neighbors
**Plain:** You add up how far apart two things are in each direction separately.
**Simple:** In a city of square blocks you walk 2 streets over and 3 up: 5 blocks, not the diagonal.

### derivative (partial derivative)
**Meaning:** The rate at which a function changes as its input changes. A partial derivative does this for one variable while the others stay fixed, and together they form the gradient that training uses to adjust weights.
**Usage:** "The partial derivative for that weight is zero, so it never updates."
**Related:** gradient, chain rule, gradient descent, backpropagation
**Plain:** A derivative says how much a result changes when you nudge one input a little.
**Simple:** Turn one knob on a shower slightly and notice how much the water temperature shifts.

### chain rule
**Meaning:** The calculus rule that the derivative of nested functions is the product of the derivatives of each step, summed over paths. Backpropagation applies it layer by layer to get the gradient of the loss for every weight.
**Usage:** "Autograd just applies the chain rule through every operation in the graph."
**Related:** backpropagation, derivative, gradient, automatic differentiation
**Plain:** When one thing affects another through several steps, you multiply the effect of each step to get the total effect.
**Simple:** One pedal turn makes three wheel turns, each moving 2 meters, so one pedal turn moves you 6 meters.

### Jacobian and Hessian
**Meaning:** The Jacobian holds all first derivatives of a function with several inputs and outputs. The Hessian holds the second derivatives of a scalar function, describing curvature. Both are usually too large to build in full for neural networks.
**Usage:** "We never form the Hessian, the optimizer only approximates its diagonal."
**Related:** derivative, gradient, automatic differentiation, second-order optimization
**Plain:** One table shows how each output reacts to each input. The other shows how the steepness itself changes.
**Simple:** On a hill, first derivatives say how steep it is. Second derivatives say whether the slope is getting steeper or flatter.

### convex optimization
**Meaning:** Minimizing a convex function over a convex set, where every local minimum is also a global one and reliable solvers exist. Linear and logistic regression losses are convex, deep network training is not.
**Usage:** "Logistic regression is convex, so the starting point doesn't change the optimum."
**Related:** global minimum, gradient descent, logistic regression, saddle point
**Plain:** Problems shaped like a single bowl: going downhill can't leave you stuck in a lesser dip.
**Simple:** A marble in a smooth bowl ends at the lowest point wherever you drop it.

### saddle point
**Meaning:** A point where the gradient is zero but the surface curves up in some directions and down in others, so it is neither a minimum nor a maximum. In high-dimensional training it can slow progress on a plateau.
**Usage:** "The loss stalled then dropped again, probably crawled past a saddle point."
**Related:** gradient descent, momentum, global minimum, vanishing gradient
**Plain:** A flat spot that is low in one direction and high in another, where downhill learning can linger.
**Simple:** A mountain pass: peaks rise to the left and right, while the path falls away ahead and behind.

### global minimum
**Meaning:** The lowest value of the loss over all possible parameters, as opposed to a local minimum that is only lowest nearby. In deep learning it is rarely known or needed, since good validation performance matters more.
**Usage:** "We don't need the global minimum, we need weights that generalize."
**Related:** convex optimization, gradient descent, saddle point, overfitting
**Plain:** It is the very best point overall, not just the best in the neighborhood.
**Simple:** The deepest valley on Earth, compared with the lowest spot in your own garden.

### argmax
**Meaning:** The operation that returns the position or input where a value is largest, not the value itself. Classifiers apply it to class scores to pick a prediction, and greedy decoding uses it to pick the next token.
**Usage:** "Take the argmax over the class axis to get predicted labels."
**Related:** softmax, logit, greedy decoding, classification
**Plain:** It tells you which option has the highest score.
**Simple:** Not how many votes the winner got, but who the winner is.

### entropy (Shannon entropy)
**Meaning:** The average uncertainty of a probability distribution, highest when outcomes are equally likely and zero when one is certain. Decision trees use it to choose splits, and it underlies cross-entropy loss.
**Usage:** "The node's entropy is near zero, it's almost all one class."
**Related:** information gain, cross-entropy, mutual information, perplexity
**Plain:** Entropy measures how unpredictable something is.
**Simple:** A fair coin keeps you guessing. A coin that nearly always lands heads holds little surprise.

### information gain (Gini impurity)
**Meaning:** Information gain is how much a split reduces entropy in a decision tree. Gini impurity is a closely related measure of how mixed a node is, and many libraries use it to choose splits by the largest decrease.
**Usage:** "The ID column shows huge information gain, which just means it memorizes rows."
**Related:** decision tree, entropy, random forest, feature importance
**Plain:** These scores show how well a yes-or-no question sorts mixed examples into cleaner groups.
**Simple:** Sorting mixed fruit: asking is it yellow splits bananas from apples far better than asking is it small.

### mutual information
**Meaning:** A measure of how much knowing one variable reduces uncertainty about another. It is zero for independent variables and, unlike correlation, also captures non-linear relationships. It is used in feature selection.
**Usage:** "Correlation is near zero but mutual information is high, the link is not linear."
**Related:** entropy, correlation coefficient, feature selection, independence
**Plain:** It tells how much one thing reveals about another.
**Simple:** Knowing the month tells you a lot about whether it might snow, and nothing about a coin toss.

### Mahalanobis distance
**Meaning:** A distance from a point to a distribution, or between points, that accounts for each feature's spread and the correlations between features using the covariance matrix. It is used to detect multivariate outliers.
**Usage:** "Each value looks normal alone, but the Mahalanobis distance flags the combination."
**Related:** covariance, distance metric, outlier, anomaly detection
**Plain:** It measures how unusual something is, taking into account how its features normally vary together.
**Simple:** A height of 190 cm is normal and a weight of 45 kg is normal, but both in one person stands out.

### Hamming distance
**Meaning:** The number of positions at which two equal-length strings or bit vectors differ. It is used to compare hashes and binary embeddings very quickly with bit operations.
**Usage:** "With binary embeddings we do a fast Hamming distance pass, then rescore the top hits."
**Related:** distance metric, quantization, Manhattan distance, MinHash
**Plain:** Count the places where two codes of the same length don't match.
**Simple:** The words cat and cot differ in one letter, so their distance is 1.

### stochastic process (Markov chain)
**Meaning:** A collection of random variables indexed by time or steps. In a Markov chain the next state depends only on the current one, not the earlier history. Such models appear in sequence modeling, MCMC and reinforcement learning.
**Usage:** "Model the page flow as a Markov chain and look at where users drop off."
**Related:** MCMC, random variable, Markov decision process, time series
**Plain:** Something that unfolds step by step with chance involved. In a Markov chain only the present decides the odds of what comes next.
**Simple:** A board game: your next square depends on where you stand now and the dice, not how you got there.

### stationarity
**Meaning:** The property of a time series whose statistical behavior, such as mean, variance and autocorrelation, doesn't change over time. Methods such as ARIMA rely on it, and differencing or transforms are used to get closer.
**Usage:** "The series has a clear trend, difference it to make it stationary."
**Related:** time series, autocorrelation, seasonality, concept drift
**Plain:** A stationary series behaves the same way early and late: no lasting upward or downward drift and similar ups and downs.
**Simple:** Daily wobbles around a steady room temperature are stationary. A child's growing height is not.

### autocorrelation (ACF)
**Meaning:** The correlation of a time series with a delayed copy of itself. The autocorrelation function (ACF) plots it for many lags, revealing seasonality and memory, and leftover autocorrelation in residuals shows a model missed structure.
**Usage:** "The ACF spikes every seven lags, so add a weekly seasonal term."
**Related:** stationarity, time series, correlation coefficient, seasonality
**Plain:** It checks whether values are related to earlier values of the same thing.
**Simple:** Shop visits this Saturday look much like last Saturday's, so the pattern repeats every seven days.

### odds and log-odds (logit, odds ratio)
**Meaning:** Odds are a probability divided by its complement, and log-odds, the logit, are their logarithm. Logistic regression is linear in log-odds, and the exponential of a coefficient is an odds ratio.
**Usage:** "A coefficient of 0.7 roughly doubles the odds, not the probability."
**Related:** logistic regression, sigmoid function, logit, conditional probability
**Plain:** Odds compare the chance that something happens with the chance that it doesn't.
**Simple:** An 80 percent chance means odds of 4 to 1: four wins expected for every loss.

### numerical stability (log-sum-exp)
**Meaning:** Writing calculations so that rounding, overflow and underflow don't ruin the result with limited-precision numbers. The log-sum-exp trick factors out the largest term, which keeps softmax and probability math from producing infinities or NaN.
**Usage:** "The loss went NaN, use the built-in log softmax instead of log of softmax."
**Related:** floating-point, NaN, softmax, mixed precision
**Plain:** Computers round numbers, so some formulas break with very large or tiny values unless rearranged carefully.
**Simple:** A calculator that can't show a huge number, so you divide everything by the biggest value first and multiply it back at the end.

### residual (prediction residual)
**Meaning:** The actual value minus the model's prediction for one example. Plotting residuals against predictions, time or features reveals patterns the model missed, such as curvature, changing spread or a weak segment.
**Usage:** "The residuals fan out for expensive houses, try predicting the log price."
**Related:** linear regression, mean squared error, log transform, autocorrelation
**Plain:** It is how far off a prediction was for one case.
**Simple:** You guess 30 minutes for a drive and it takes 38. The leftover 8 minutes is the residual.

### degrees of freedom
**Meaning:** The number of values that can still vary freely after estimating or constraining others. It sets the shape of distributions such as t and chi-squared, and is why sample variance divides by n minus 1.
**Usage:** "With eight points and six parameters there are hardly any degrees of freedom left."
**Related:** t-test, chi-squared test, variance, overfitting
**Plain:** It counts how many numbers are still free to be anything once some totals or averages are fixed.
**Simple:** Three numbers must average 10. Choose any two, and the third is already decided.

### interpolation
**Meaning:** Estimating missing values between known data points, for example by linear or spline methods in a time series. It invents plausible values, so long gaps need care, and using future points can leak information into forecasts.
**Usage:** "Interpolate the short sensor gaps, but leave the six-hour outage as missing."
**Related:** imputation, resampling, extrapolation, time series
**Plain:** Filling a gap by making a sensible guess from the values on both sides of it.
**Simple:** It was 10 degrees at noon and 14 at 2 pm, so you guess 12 for 1 pm.

### extrapolation
**Meaning:** Predicting for inputs outside the range the model saw during fitting, such as later dates or larger sizes. Errors can grow quickly, and tree-based models can't continue a trend beyond their training targets.
**Usage:** "The forest flatlines on next year's growth, it can't extrapolate the trend."
**Related:** interpolation, forecasting, distribution shift, random forest
**Plain:** Guessing beyond what you have ever observed, which is much riskier than filling a gap.
**Simple:** A child grew 6 cm a year. Carrying that on to age 40 predicts a giant.

### moving average (rolling mean)
**Meaning:** The average over the most recent window of points, recalculated as the window slides. It smooths noise in metrics but lags behind changes, and a centered window uses future values, which is unsafe for forecasting features.
**Usage:** "Plot the 7-day rolling mean so the weekend dips stop hiding the trend."
**Related:** exponential moving average, resampling, time series, seasonality
**Plain:** Each point shows the average of the last few values, which calms down jumpy numbers.
**Simple:** Judging your sleep by the average of the past week rather than by one bad night.

### exponential moving average (EMA, exponential smoothing)
**Meaning:** A running average that weights recent values more, with older ones fading geometrically. It smooths training curves and forecasts, and an EMA of model weights often gives a steadier model for evaluation.
**Usage:** "Evaluate the EMA weights, they usually beat the last checkpoint."
**Related:** moving average, optimizer momentum, forecasting, weighted average
**Plain:** An average that pays most attention to what happened lately and slowly forgets the past.
**Simple:** Your opinion of a café: last week's visit counts more than one from a year ago.

### weighted average
**Meaning:** A mean where each value counts according to a weight, such as request volume or sample size, divided by the total weight. Averaging group rates without weights can give tiny groups far too much influence.
**Usage:** "Weight the per-region accuracy by traffic, or the smallest market skews the total."
**Related:** mean, harmonic mean, Simpson's paradox, class weighting
**Plain:** An average in which some values count more than others.
**Simple:** A final grade where the exam counts twice as much as the homework.

### harmonic mean
**Meaning:** The count of values divided by the sum of their reciprocals, suited to averaging rates. It is pulled toward the smallest value, which is why the F1 score uses it to combine precision and recall.
**Usage:** "F1 is the harmonic mean, so a terrible recall can't hide behind great precision."
**Related:** F1 score, precision, recall, mean
**Plain:** A special average that stays low if any one of the values is low.
**Simple:** Drive one way at 30 and back at 60 km per hour: your average speed is 40, not 45.

### base rate (base rate fallacy)
**Meaning:** How common the thing you detect is to begin with. Ignoring it is the base rate fallacy: with a rare class, even an accurate classifier can produce mostly false alarms, and accuracy alone looks deceptively good.
**Usage:** "At a 0.1 percent base rate, most of our alerts will be false even with a good model."
**Related:** class imbalance, precision, conditional probability, false positive
**Plain:** It is how often something happens at all. If it is very rare, many warnings about it will be wrong.
**Simple:** A test wrong 1 time in 100 checks 10,000 people where 10 are ill: about 100 healthy people get flagged.

### binning (bucketing, discretization)
**Meaning:** Turning a continuous variable into a limited set of ranges, by equal width, equal counts or domain limits. It can simplify reports and capture non-linear effects for simple models, but throws away detail within each bin.
**Usage:** "Bin age into a few groups for the report, but keep the raw value for the model."
**Related:** histogram, feature engineering, quantile, category dtype
**Plain:** Exact numbers are sorted into groups, such as age ranges.
**Simple:** Sorting eggs into small, medium and large instead of noting every weight.
