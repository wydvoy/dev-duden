# Data analysis and statistics

Cleaning, describing and testing scientific data.

### missing data (NaN handling)
**Meaning:** Values absent from a dataset, often marked NaN in numeric arrays. A single NaN makes an ordinary sum or mean NaN, while functions that skip it change the sample, so decide and record how gaps are treated.
**Usage:** "The mean is NaN because one sensor dropped out, use nanmean and report how many were missing."
**Related:** NaN / Inf propagation, data cleaning, _FillValue / missing value concepts, outlier
**Plain:** Some entries are blank, and you have to decide what to do about them before calculating.
**Simple:** Averaging test scores when two pupils were ill: counting them as zero would give a wrong picture.

### data cleaning
**Meaning:** Fixing or flagging problems in raw data before analysis, such as wrong formats, mixed units, duplicates and impossible values. Script the steps so the raw files stay untouched and the changes can be repeated.
**Usage:** "Half the project was data cleaning, three labs used three date formats."
**Related:** missing data (NaN handling), outlier, quality control, raw vs processed data
**Plain:** Tidying up messy information so that the results you get from it can be trusted.
**Simple:** Washing and sorting vegetables, and throwing out the rotten ones, before cooking.

### normalization (data scaling)
**Meaning:** Rescaling values so they can be compared, for example to the range 0 to 1, to zero mean and unit variance, or relative to total sample size. The chosen scheme can change conclusions.
**Usage:** "Normalize each spectrum to its area before you overlay them."
**Related:** mean, median and standard deviation, data cleaning, dimensionless groups, principal component analysis (PCA)
**Plain:** Putting numbers on a common scale so a fair comparison is possible.
**Simple:** Comparing two exams with different maximum scores by turning both into shares of full marks.

### binning
**Meaning:** Grouping continuous values into intervals and counting or averaging within each. It reduces noise and data size, but the bin width and edges can hide or invent features.
**Usage:** "Try wider bins, that double peak might just be the binning."
**Related:** histogram, kernel density estimation (KDE), downsampling / decimation, moving average (rolling mean)
**Plain:** Sorting many values into groups by range, such as ages into decades.
**Simple:** Sorting coins into a few jars by size tells you less per coin but shows the overall mix.

### histogram
**Meaning:** A plot of how often values fall into each of a series of intervals, showing the shape of a distribution: center, spread, skew, multiple peaks and outliers.
**Usage:** "Plot a histogram of the residuals before assuming they're normal."
**Related:** binning, probability distribution, box plot, kernel density estimation (KDE)
**Plain:** A bar chart showing which values are common and which are rare.
**Simple:** Stack a block in a column for each person's shoe size and the popular sizes tower above the rest.

### mean, median and standard deviation
**Meaning:** The mean is the arithmetic average, the median the middle value of the sorted data, and the standard deviation the typical spread around the mean. Outliers pull the mean much more than the median.
**Usage:** "The run times are skewed, report the median next to the mean."
**Related:** variance, percentile and quantile, outlier, normal distribution (Gaussian)
**Plain:** Three short summaries of a set of numbers: the average, the middle one and how scattered they are.
**Simple:** One very rich newcomer raises a village's average income a lot, while the middle household barely changes.

### confidence interval
**Meaning:** A range computed from data by a procedure that, over many repetitions, captures the true value at a stated rate such as 95 in 100. A narrow interval means a more precise estimate.
**Usage:** "The confidence interval includes zero, so we can't claim the treatment does anything."
**Related:** uncertainty, Monte Carlo error (standard error), p-value (statistical significance), sample size
**Plain:** A range that likely contains the real value, worked out from a limited number of measurements.
**Simple:** A ring toss player with a good wide ring catches the peg most throws, without knowing which ones missed.

### p-value (statistical significance)
**Meaning:** The probability, assuming there is no real effect, of getting data at least as extreme as observed. A small value counts against that assumption, but it is not the chance the hypothesis is true or how large the effect is.
**Usage:** "The p-value is tiny, but the effect is so small it doesn't matter in practice."
**Related:** hypothesis test (t-test), p-hacking, confidence interval, sample size
**Plain:** A number showing how surprising your result would be if only chance were at work.
**Simple:** Nine heads in ten tosses makes you doubt the coin, because a fair one rarely does that.

### correlation vs causation
**Meaning:** Correlation means two quantities tend to change together. Causation means changing one actually changes the other, and showing that needs controlled experiments or careful causal methods, since a third factor or chance can explain a correlation.
**Usage:** "The two curves track each other, but that's correlation, temperature drives both."
**Related:** statistics, hypothesis test (t-test), exploratory data analysis (EDA), R-squared
**Plain:** Two things happening together doesn't mean one makes the other happen.
**Simple:** Ice cream sales and sunburns rise together because of sunshine, not because ice cream burns skin.

### Bayesian inference
**Meaning:** A way of estimating unknowns by combining a prior belief with the likelihood of the observed data to get a posterior distribution. The result expresses remaining uncertainty, and complex models are usually sampled numerically.
**Usage:** "With so few measurements, use Bayesian inference and include what we already know about the rate."
**Related:** prior and posterior, likelihood, Stan and PyMC, MCMC convergence diagnostics (R-hat, effective sample size)
**Plain:** You start with what you believed, look at new evidence and update how sure you are.
**Simple:** You think rain is unlikely, then see people with wet umbrellas and change your mind.

### Monte Carlo error (standard error)
**Meaning:** The random uncertainty of an estimate built from a finite number of samples. The standard error of a mean of independent samples shrinks with the square root of their count, so halving it needs four times as many.
**Usage:** "The difference is within the Monte Carlo error, run more samples before concluding anything."
**Related:** Monte Carlo integration, sample size, confidence interval, random number generator (PRNG)
**Plain:** The wobble in an answer that comes from using only a limited number of random trials.
**Simple:** Tasting a few spoonfuls of unevenly stirred soup gives a shaky verdict that firms up slowly with more spoonfuls.

### statistics
**Meaning:** The methods for summarizing data, estimating unknown quantities and judging how much uncertainty remains. In computational science it applies to experimental measurements and to the output of random or repeated simulations.
**Usage:** "One run proves nothing here, collect statistics over at least thirty seeds."
**Related:** probability distribution, sample size, uncertainty, hypothesis test (t-test)
**Plain:** The toolkit for drawing sensible conclusions from numbers that vary.
**Simple:** A doctor judges a medicine by how many patients improve, not by one lucky story.

### probability distribution
**Meaning:** A description of how likely each possible value of a random quantity is, given as probabilities for discrete values or a density for continuous ones. Simulations sample from it to represent variability.
**Usage:** "Don't feed in a single load value, sample it from the measured distribution."
**Related:** normal distribution (Gaussian), uniform distribution, Poisson distribution, histogram
**Plain:** A picture of which outcomes are likely and which are rare.
**Simple:** With two dice, a total of seven turns up far more often than a total of two.

### normal distribution (Gaussian)
**Meaning:** The symmetric bell-shaped distribution set by a mean and standard deviation. It often fits measurement errors and averages of many independent effects, but data with heavy tails or skew can break methods that assume it.
**Usage:** "The noise looks Gaussian, so a least-squares fit is reasonable."
**Related:** probability distribution, mean, median and standard deviation, maximum likelihood estimation (MLE), Poisson distribution
**Plain:** The bell curve: most values sit near the middle and extreme ones are rare.
**Simple:** Most adults are near average height, with very short and very tall people becoming ever rarer.

### uniform distribution
**Meaning:** A distribution where all values in a range, or all outcomes in a set, are equally likely. Random number generators produce it as the base from which samples of other distributions are built.
**Usage:** "Draw from a uniform distribution and transform it to get the exponential waiting times."
**Related:** random number generator (PRNG), probability distribution, Monte Carlo integration, normal distribution (Gaussian)
**Plain:** Every possible value has the same chance.
**Simple:** A fair spinner stops on any part of the circle equally often.

### Poisson distribution
**Meaning:** The distribution of how many independent events occur in a fixed interval when they happen at a constant average rate, such as detector hits or radioactive decays. Its variance equals its mean.
**Usage:** "With counts that low, use Poisson statistics, not Gaussian error bars."
**Related:** probability distribution, Monte Carlo error (standard error), noise (measurement noise), variance
**Plain:** It tells you how likely it is to see 0, 1, 2 or more random events in a set time.
**Simple:** Counting how many raindrops hit one paving stone each second in steady drizzle.

### variance
**Meaning:** The average squared distance of values from their mean, and the square of the standard deviation. Estimates from a sample usually divide by n minus 1, and NumPy's var divides by n unless told otherwise.
**Usage:** "Set ddof to 1, otherwise the variance from these five samples comes out too small."
**Related:** mean, median and standard deviation, covariance matrix, uncertainty, principal component analysis (PCA)
**Plain:** A number for how spread out values are around their average.
**Simple:** Darts scattered all over the board have high variance, a tight cluster has low, wherever it sits.

### sample size
**Meaning:** The number of independent measurements, subjects or runs behind a result. Larger samples narrow the uncertainty, but repeated or correlated readings add less information than their count suggests.
**Usage:** "Ten readings from one mouse don't give you a sample size of ten."
**Related:** confidence interval, Monte Carlo error (standard error), p-value (statistical significance), MCMC convergence diagnostics (R-hat, effective sample size)
**Plain:** How many separate observations you based your conclusion on.
**Simple:** Asking three friends about a film tells you less than asking three hundred strangers.

### percentile and quantile
**Meaning:** A quantile is the value below which a given fraction of the data lies, and a percentile is the same expressed out of 100. The 50th percentile is the median.
**Usage:** "Report the 95th percentile of the wave height, the average hides the dangerous ones."
**Related:** mean, median and standard deviation, box plot, probability distribution, confidence interval
**Plain:** It tells you where a value ranks: at the 90th percentile, nine out of ten are below it.
**Simple:** Children lined up by height: the one three quarters along is taller than most of the row.

### box plot
**Meaning:** A compact chart showing the median, the quartiles as a box, whiskers for the range of typical values and separate points for outliers. It compares many groups side by side but hides multiple peaks.
**Usage:** "A box plot per solver setting shows which one has the wild run times."
**Related:** percentile and quantile, histogram, outlier, kernel density estimation (KDE)
**Plain:** A small drawing that sums up a set of numbers: the middle, the bulk and the oddballs.
**Simple:** A class report showing where the middle half of scores fell, plus the few unusually high or low ones.

### hypothesis test (t-test)
**Meaning:** A procedure for judging whether data are compatible with a baseline assumption, often that there is no difference. A t-test compares means while accounting for spread and sample size, and assumes roughly normal data.
**Usage:** "Run a t-test on the two catalyst batches before claiming one is better."
**Related:** p-value (statistical significance), confidence interval, chi-squared test (goodness of fit), sample size
**Plain:** A formal check of whether a difference is big enough that chance alone is an unlikely explanation.
**Simple:** One friend wins a few more card games than another, and you ask whether that is skill or luck.

### chi-squared test (goodness of fit)
**Meaning:** A test comparing observed counts or measurements with model predictions by summing squared differences scaled by the expected variance. A value far above the degrees of freedom suggests a poor model or underestimated errors.
**Usage:** "The reduced chi-squared is eight, so either the model or the error bars are wrong."
**Related:** hypothesis test (t-test), R-squared, error bar, maximum likelihood estimation (MLE)
**Plain:** A check of how well a theory's predictions match what was actually counted or measured.
**Simple:** Roll a die many times and see whether the tallies stray too far from equal shares.

### R-squared
**Meaning:** The fraction of the variation in the data that a fitted model explains, often between 0 and 1. A high value does not show the model is right, and residual plots can reveal systematic misfit.
**Usage:** "R-squared is high, but the residuals curve, so a straight line is the wrong model."
**Related:** curve fitting, root mean square error (RMSE), least-squares problem, correlation vs causation
**Plain:** A score for how much of the ups and downs in data your formula accounts for.
**Simple:** If house size accounts for most of the price differences in a street, the score is high.

### root mean square error (RMSE)
**Meaning:** The square root of the average squared difference between predicted and observed values, in the same units as the data. Squaring makes large misses count more than small ones.
**Usage:** "The RMSE against the sensor data is 1.2 kelvin, down from 3."
**Related:** error (numerical error), R-squared, root mean square deviation (RMSD), outlier
**Plain:** A single number for how far predictions typically miss the real values.
**Simple:** Score a weather forecaster by their daily misses, with big blunders counting extra.

### maximum likelihood estimation (MLE)
**Meaning:** Choosing the parameter values under which the observed data would be most probable according to the model, usually by numerically maximizing the log-likelihood. With Gaussian errors of equal size it matches least squares.
**Usage:** "Fit the decay constant by maximum likelihood, the bins are too sparse for least squares."
**Related:** likelihood, Bayesian inference, curve fitting, numerical optimization
**Plain:** Picking the explanation that makes what you actually saw the least surprising.
**Simple:** A coin lands heads 7 times in 10, so you estimate that it favors heads 7 times in 10.

### prior and posterior
**Meaning:** The prior is the probability distribution assigned to unknowns before seeing the data. The posterior is the updated distribution after combining it with the likelihood, and with little data the prior has more influence.
**Usage:** "The posterior barely moved from the prior, so the data tells us almost nothing about that parameter."
**Related:** Bayesian inference, likelihood, uncertainty, Stan and PyMC
**Plain:** What you believed before looking at the evidence, and what you believe after.
**Simple:** Before tasting you guess a new cafe is average, and after three great coffees you rate it higher.

### likelihood
**Meaning:** The probability, or probability density, of the observed data viewed as a function of the model parameters. It ranks parameter values by how well they explain the data but is not itself their probability.
**Usage:** "The likelihood is flat in that direction, so the data can't pin the value down."
**Related:** maximum likelihood estimation (MLE), Bayesian inference, prior and posterior, probability distribution
**Plain:** How well a particular explanation accounts for what you observed.
**Simple:** Muddy paw prints are very expected if the dog came in and not if only the goldfish was home.

### burn-in (MCMC warm-up)
**Meaning:** The early part of a Markov chain Monte Carlo run that is discarded because it still depends on the starting point. Many samplers also use this warm-up phase to tune their step settings.
**Usage:** "Throw away the warm-up draws before you summarize the posterior."
**Related:** MCMC convergence diagnostics (R-hat, effective sample size), Stan and PyMC, Bayesian inference, initial guess
**Plain:** The first results of a random sampling run are ignored while it finds its footing.
**Simple:** The first pancake comes out odd while the pan heats, so you don't judge the batter by it.

### MCMC convergence diagnostics (R-hat, effective sample size)
**Meaning:** Checks on whether Markov chain Monte Carlo samples can be trusted. R-hat compares variation between and within chains and should be close to 1, and effective sample size estimates how many independent draws the correlated samples are worth.
**Usage:** "R-hat is 1.3 for two parameters, the chains haven't mixed."
**Related:** burn-in (MCMC warm-up), Stan and PyMC, Bayesian inference, Monte Carlo error (standard error)
**Plain:** Tests that show whether a random sampling method explored properly or got stuck.
**Simple:** Send several hikers from different spots to map a park and see if their maps agree.

### Stan and PyMC
**Meaning:** Open-source tools for probabilistic modeling. You specify priors and likelihood, and they sample the posterior, commonly with the No-U-Turn Sampler. Stan has its own modeling language, and PyMC is written in Python.
**Usage:** "Write the hierarchical model in PyMC and check the diagnostics before reading the results."
**Related:** Bayesian inference, prior and posterior, MCMC convergence diagnostics (R-hat, effective sample size), automatic differentiation
**Plain:** Programs that let you describe an uncertain model and have the computer work out what the data supports.
**Simple:** You write down the rules of the mystery, and the tool weighs all the suspects against the clues.

### cross-validation
**Meaning:** Estimating how well a fitted model predicts new data by repeatedly fitting on part of the data and testing on the held-out rest. Related points, such as neighbors in time, must stay together to avoid optimistic scores.
**Usage:** "The high-order polynomial looks great until cross-validation shows it predicts nonsense."
**Related:** curve fitting, root mean square error (RMSE), exploratory data analysis (EDA), statsmodels and scikit-learn
**Plain:** Testing a model on examples it was not allowed to learn from.
**Simple:** A pupil practices with some past exam questions and is checked on ones kept hidden.

### time series analysis
**Meaning:** Studying measurements ordered in time to find trends, cycles, noise and dependence between successive values, or to forecast. Ordinary methods that assume independent samples can mislead here.
**Usage:** "Do a proper time series analysis, neighboring temperature readings aren't independent."
**Related:** detrending, moving average (rolling mean), power spectral density, peak detection (find_peaks)
**Plain:** Looking at how something changes over time to spot patterns.
**Simple:** A diary of daily river height reveals the spring floods that no single reading could.

### moving average (rolling mean)
**Meaning:** Replacing each value with the mean of a window of neighboring values to smooth noise. Wider windows smooth more but flatten peaks, and a window using only past values lags behind the signal.
**Usage:** "Apply a rolling mean over 50 samples so the drift becomes visible."
**Related:** time series analysis, Savitzky-Golay filter, noise (measurement noise), convolution
**Plain:** Smoothing jumpy data by averaging each point with the ones around it.
**Simple:** Judging your sleep by the last week's average instead of one bad night.

### detrending
**Meaning:** Removing a slow drift or background from data, for example a fitted line or baseline, so that faster fluctuations can be analyzed. Too flexible a fit can remove part of the signal you care about.
**Usage:** "Detrend the signal before the FFT, the sensor drift swamps the low frequencies."
**Related:** time series analysis, moving average (rolling mean), curve fitting, Fourier transform
**Plain:** Subtracting the slow overall rise or fall so the smaller wiggles stand out.
**Simple:** To compare how people bounce on an escalator, you first ignore that they are all going up.

### kernel density estimation (KDE)
**Meaning:** A smooth estimate of a probability distribution made by placing a small curve, the kernel, on each sample and adding them up. The bandwidth controls smoothness and matters more than the kernel's shape.
**Usage:** "The KDE shows two modes, but shrink or widen the bandwidth and see if they survive."
**Related:** histogram, probability distribution, binning, normal distribution (Gaussian)
**Plain:** A smooth curve showing where values are crowded, without the steps of a bar chart.
**Simple:** Each visitor leaves a little mound of sand where they stood, and the piles merge into hills.

### clustering (k-means)
**Meaning:** Grouping data points by similarity without predefined labels. K-means assigns each point to the nearest of k centers and moves the centers until stable, so results depend on k, scaling and the starting centers.
**Usage:** "Cluster the simulation outputs with k-means and look at one example from each group."
**Related:** principal component analysis (PCA), normalization (data scaling), single-cell analysis, statsmodels and scikit-learn
**Plain:** Having the computer sort items into groups of similar ones on its own.
**Simple:** Tipping out a button box and pushing alike buttons into a chosen number of piles.

### peak detection (find_peaks)
**Meaning:** Locating local maxima in a signal, such as lines in a spectrum. SciPy's find_peaks can filter by height, distance, prominence and width so that noise bumps are not counted.
**Usage:** "Set a minimum prominence in find_peaks or you'll pick up every bit of noise."
**Related:** noise (measurement noise), signal-to-noise ratio (SNR), SciPy, Savitzky-Golay filter
**Plain:** Finding the spikes in a graph that are real and worth counting.
**Simple:** Naming the mountains in a skyline while ignoring every small rock.

### image analysis (scikit-image, ImageJ)
**Meaning:** Extracting measurements from scientific images, such as counting cells or sizing particles, through steps like filtering, thresholding and segmentation. scikit-image is a Python library, and ImageJ is an interactive program with plugins.
**Usage:** "Count the colonies with scikit-image so every plate is measured the same way."
**Related:** boolean masking, data cleaning, peak detection (find_peaks), Python
**Plain:** Having the computer measure things in pictures, such as how many dots there are and how big.
**Simple:** Counting birds in a photo by marking every dark blob of the right size.

### exploratory data analysis (EDA)
**Meaning:** A first, open look at data with summaries and plots to learn its structure, spot errors and form questions. Patterns found this way need to be confirmed on new data or with planned tests.
**Usage:** "Do some EDA first, one of these columns is clearly stuck at a constant."
**Related:** histogram, box plot, data cleaning, p-hacking
**Plain:** Getting to know your data before drawing conclusions from it.
**Simple:** Walking around a used car and kicking the tires before deciding what to test properly.

### p-hacking
**Meaning:** Trying many analyses, subsets or stopping points and reporting the one that gives a significant p-value. It produces false findings and is countered by planning analyses in advance, reporting all of them and correcting for multiple tests.
**Usage:** "Dropping subjects until it turns significant is p-hacking, report the full analysis."
**Related:** p-value (statistical significance), exploratory data analysis (EDA), replicability, open science
**Plain:** Fiddling with the analysis until the numbers seem to prove something.
**Simple:** Shooting arrows at a barn wall and then painting the target around the best one.

### statsmodels and scikit-learn
**Meaning:** Two Python libraries. statsmodels focuses on statistical models with detailed inference output such as confidence intervals and tests, while scikit-learn focuses on machine learning for prediction, clustering and dimension reduction.
**Usage:** "Use statsmodels for the coefficient uncertainties and scikit-learn for the cross-validation."
**Related:** Python, SciPy, cross-validation, clustering (k-means)
**Plain:** Two free toolboxes: one explains relationships in data, the other learns to make predictions from it.
**Simple:** One tool is an auditor who explains every figure, the other a forecaster judged on being right.
