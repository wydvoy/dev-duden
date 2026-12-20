# ML Fundamentals

### Supervised learning
**Meaning:** Training a model on input-output pairs that carry labels, so it learns a mapping from features to the target. The supervision comes from the given answers, not from the model's own structure.
**Usage:** "This task is fully supervised (one label per row) so we can just fine-tune a classifier instead of messing with self-supervision."
**Related:** Unsupervised learning, Self-supervised learning, Label
**Plain:** A model learns from examples that each come with the correct answer attached. By comparing its guesses with those answers, it learns to predict the answer for new inputs.
**Simple:** A child studies flashcards with animal pictures on the front and names on the back, then names new animals.

### Unsupervised learning
**Meaning:** Learning structure from unlabeled data, typically by clustering, density estimation or dimensionality reduction. There is no ground-truth answer to compare against.
**Usage:** "No labels exist for these customers, so we ran k-means and looked at the clusters by hand."
**Related:** Clustering, Dimensionality reduction, Self-supervised learning
**Plain:** A model looks for patterns in data that has no correct answers attached, such as grouping similar items together. There is no answer key to check against.
**Simple:** You sort a pile of mixed buttons into groups by color and size, with nobody telling you the right groups.

### Self-supervised learning
**Meaning:** A training setup where the supervision signal is derived from the data itself, such as predicting a masked token or the next token. It needs no human labels and is the basis of modern pretraining.
**Usage:** "We pretrain self-supervised on the whole corpus, then fine-tune a small labeled set for the downstream task."
**Related:** Pretraining, Masked language modeling, Next-token prediction
**Plain:** The model learns by solving puzzles within the data, like guessing missing words. It uses the data itself to check answers, not human labels.
**Simple:** The model reads a sentence with a missing word, guesses it, and checks its guess against the full sentence.

### Semi-supervised learning
**Meaning:** Combining a small labeled set with a larger unlabeled set during training, often via pseudo-labels or consistency regularization. Useful when labeling is expensive but raw data is plentiful.
**Usage:** "Semi-supervised gave us most of the gain: 5k labels plus 200k unlabeled rows."
**Related:** Pseudo-labeling, Supervised learning, Data augmentation
**Plain:** A model learns from a small set of examples with correct answers plus a much larger set without answers, often by guessing answers for the unlabeled ones. Useful when labeling is costly but raw data is plentiful.
**Simple:** A teacher marks ten practice tests, and the student uses those to check and learn from a hundred unmarked ones.

### Reinforcement learning (RL)
**Meaning:** Training an agent by rewarding actions it takes in an environment, letting it learn a policy that maximizes cumulative reward. Feedback is delayed and comes as reward, not as a target output.
**Usage:** "The reward model scores rollouts, and RL pushes the policy toward the high-reward ones."
**Related:** Policy, Reward model, RLHF
**Plain:** A learner tries actions and receives rewards or penalties, gradually learning which choices earn the most reward overall. Feedback often arrives later and is a score, not the correct answer.
**Simple:** A dog tries different tricks; only sitting earns a treat, so it starts sitting whenever asked.

### Label (target, ground truth)
**Meaning:** The correct answer attached to a training example, whether a class name, a score or a span. The model is trained and scored against it.
**Usage:** "Double-check the labels: a handful of mislabeled rows will pull the decision boundary."
**Related:** Annotation, Supervised learning, Label noise
**Plain:** The correct answer attached to a training example, such as a category name or a score. The model learns from it and is graded against it.
**Simple:** A photo of a cat with a sticky note on it that says "cat".

### Label noise
**Meaning:** Errors or inconsistencies in the training labels that mislead the model. It shows up as a floor on achievable accuracy and as unpredictable errors on hard examples.
**Usage:** "Our ceiling is about 91% because of label noise in the legacy batches."
**Related:** Label, Data quality, Overfitting
**Plain:** Some of the answers attached to training examples are wrong or inconsistent, which misleads the model. This puts a ceiling on how accurate it can become.
**Simple:** Some flashcards have the wrong name on the back, so the student confidently learns that a dog is a cat.

### Feature
**Meaning:** An individual input variable or derived quantity fed to a model: age, a token count, a rolling average. Features are the representation of the data the model sees.
**Usage:** "Add a feature for account age in days and see whether the AUC moves."
**Related:** Feature engineering, Feature store, Embedding
**Plain:** One piece of input information a model looks at, such as a person's age or a word count. Features are how the data is described to the model.
**Simple:** To guess a fruit, you note its color, size and weight. Each of those notes is one clue.

### Feature engineering
**Meaning:** Creating, transforming or selecting input features to make the task easier for a model to learn. It encodes domain knowledge that the model cannot easily derive on its own.
**Usage:** "A log transform on income and a ratio feature did more than swapping the model."
**Related:** Feature, Feature selection, Normalization
**Plain:** People create, reshape or pick the input information a model gets so the pattern is easier to learn. This builds in human knowledge the model wouldn't easily figure out alone.
**Simple:** To predict ice cream sales, you hand over "is it a weekend?" instead of just the raw date.

### Feature selection
**Meaning:** Choosing a subset of features that carry the most predictive signal, to reduce noise, cost and collinearity. Common methods are filter scores, recursive elimination and embedded importance.
**Usage:** "We drop anything with near-zero permutation importance and keep the top 20 features."
**Related:** Feature engineering, Dimensionality reduction, Regularization
**Plain:** Choosing only the input information that best helps predictions and dropping the rest. This cuts noise, cost and overlapping clues.
**Simple:** Packing for a trip, you keep the clothes you'll actually wear and leave the rest at home.

### Feature store
**Meaning:** A shared system that computes, stores and serves features consistently for training and online inference. It prevents train/serve skew and lets teams reuse the same definitions.
**Usage:** "Put the rolling 7-day spend in the feature store so the batch job and the API read the same value."
**Related:** Feature, Training/serving skew, Data lineage
**Plain:** A shared place that calculates, saves and serves input information for models, both during training and live use. Everyone gets the same values, so the model sees identical data in both.
**Simple:** A family recipe box: everyone cooks from the same cards, so the cake tastes the same at every house.

### Batch (batch size)
**Meaning:** The number of examples processed in one forward/backward pass before the optimizer updates the weights. Larger batches give stabler gradients but cost more memory per step.
**Usage:** "We kept the effective batch size at 256 by using gradient accumulation across 8 GPUs."
**Related:** Mini-batch, Gradient accumulation, Learning rate
**Plain:** The number of examples a model looks at before adjusting itself once. Bigger groups give steadier adjustments but need more memory per step.
**Simple:** A teacher grades a stack of twenty essays before changing how they teach, instead of changing after each essay.

### Mini-batch
**Meaning:** A small, randomly sampled subset of the training set used for one optimization step. It trades an exact gradient for a cheaper, noisier estimate.
**Usage:** "Shuffle the training set first, then slice it into mini-batches of 64."
**Related:** Batch, Stochastic gradient descent, Epoch
**Plain:** A small, randomly picked group of training examples used for one learning step. It gives a rougher but much cheaper sense of which way to adjust than using all the data.
**Simple:** A chef tastes a few spoonfuls from different parts of the pot, rather than the whole pot, before adding salt.

### Epoch
**Meaning:** One complete pass over the training dataset. Training loops usually run many epochs, checking validation loss after each.
**Usage:** "Validation loss starts climbing after the fifth epoch, so early stopping fires around there."
**Related:** Mini-batch, Early stopping, Iteration
**Plain:** One full pass through all the training examples. Training usually runs many passes and checks performance on separate test data after each one.
**Simple:** Reading every flashcard in the deck once, from first to last, then shuffling to go again.

### Iteration (step)
**Meaning:** A single optimizer update (forward pass, loss, backward pass, weight update) on one batch. Models are usually budgeted in steps rather than epochs.
**Usage:** "We trained for 10k steps with a cosine schedule."
**Related:** Epoch, Batch, Learning rate schedule
**Plain:** A single round where a model makes guesses on one group of examples, measures its mistakes and adjusts itself once. Training length is often counted in these rounds.
**Simple:** One swing at the driving range: hit, see where the ball went, adjust your grip.

### Loss function (objective, cost function)
**Meaning:** A scalar function measuring how wrong the model's output is, which the optimizer minimizes. The choice of loss defines what the model actually optimizes, not necessarily what you care about.
**Usage:** "The business metric is F1, but the loss is cross-entropy: that mismatch is why the threshold needs tuning."
**Related:** Cross-entropy loss, MSE, Gradient descent
**Plain:** A formula that gives one number for how wrong a model's answers are, which training tries to shrink. The model gets better at that number, which may not be exactly what you care about.
**Simple:** A game scores darts by distance from the bullseye. Players learn to aim for that score, even if style is what you wanted.

### Mean squared error (MSE)
**Meaning:** The average of squared differences between predictions and targets, used as the standard loss for regression. Squaring penalizes large errors heavily.
**Usage:** "We started with MSE but switched to MAE because outliers were dominating."
**Related:** Loss function, Regression, Huber loss
**Plain:** A score for number predictions: take each gap between prediction and true value, square it, and average them. Squaring makes big misses count far more than small ones.
**Simple:** Guessing ages at a party, being off by one year costs one point, but off by ten costs a hundred.

### Cross-entropy loss (log loss)
**Meaning:** The negative log-likelihood of the true class under the model's predicted distribution, used for classification. It punishes confident wrong predictions hard.
**Usage:** "Cross-entropy plateaus around 0.42 while the accuracy keeps creeping up."
**Related:** Softmax, Classification, KL divergence
**Plain:** A score for sorting things into categories that measures how much chance a model gave to the correct answer. Being very sure and wrong is punished especially hard.
**Simple:** A weather app that said "zero chance of rain" gets blamed far more when it pours than one that said maybe.

### KL divergence
**Meaning:** A measure of how one probability distribution differs from another, always non-negative and zero when they match. It appears in variational inference, distillation and RLHF penalties.
**Usage:** "Add a KL term against the reference policy so the fine-tune does not drift too far."
**Related:** Cross-entropy loss, Distillation, RLHF
**Plain:** A number measuring how different one set of probabilities is from another. It is never negative and is zero only when the two match exactly.
**Simple:** Two dice: one fair, one loaded toward sixes. The more lopsided the loaded one, the bigger the difference score.

### Gradient
**Meaning:** The vector of partial derivatives of the loss with respect to model parameters, pointing in the direction of steepest increase. Optimization moves opposite to it.
**Usage:** "Gradient norms spike to 40 in the first steps, then settle around 1."
**Related:** Backpropagation, Gradient descent, Gradient clipping
**Plain:** For each setting inside a model, the gradient tells which direction and how strongly changing it would increase the error. Training moves the settings the opposite way to reduce error.
**Simple:** Standing on a hillside blindfolded, you feel which way the ground slopes up most steeply, then step the other way.

### Gradient descent (SGD)
**Meaning:** An iterative update rule that moves parameters a small step against the gradient to reduce the loss. Stochastic variants estimate the gradient from a mini-batch.
**Usage:** "We use AdamW rather than plain SGD because it converges faster on this text model."
**Related:** Gradient, Learning rate, Optimizer
**Plain:** A model repeatedly nudges its settings a small step in the direction that reduces its error. The common variant estimates that direction from a small random group of examples instead of all the data.
**Simple:** Walking down a foggy hill, you take small steps wherever the ground slopes down until you reach the bottom.

### Backpropagation (backprop)
**Meaning:** The algorithm that computes gradients by applying the chain rule backward through the computation graph. It makes training deep networks tractable.
**Usage:** "The gradient is not flowing: I bet a detach or a no_grad slipped into the loss path."
**Related:** Gradient, Computation graph, Automatic differentiation
**Plain:** After a model makes an error, the error is traced backward through each layer to work out how much every setting contributed to it. This is what makes training large networks practical.
**Simple:** A burnt cake: you trace back from oven to timer to recipe step to find which mistake mattered most.

### Learning rate
**Meaning:** The step size the optimizer applies along the gradient direction. Too high diverges or oscillates, too low crawls.
**Usage:** "At 1e-3 it diverged by step 200; 1e-5 finally trained cleanly."
**Related:** Learning rate schedule, Optimizer, Warmup
**Plain:** How big a step the model takes each time it adjusts its settings. Too big and it overshoots and bounces around; too small and learning is very slow.
**Simple:** Tuning a radio: turn the dial too far and you skip past the station; turn too little and it takes forever.

### Learning rate schedule
**Meaning:** A rule that changes the learning rate over training, usually a warmup followed by decay. It improves stability early on and convergence late.
**Usage:** "We use linear warmup over 5% of steps, then cosine decay to 10% of the peak."
**Related:** Learning rate, Warmup, Cosine decay
**Plain:** A plan that changes the size of a model's learning steps during training, usually growing at first and then shrinking. This keeps early training stable and helps it settle well at the end.
**Simple:** A runner starts a race slowly, builds up speed, then eases off near the finish.

### Warmup
**Meaning:** The early phase of training where the learning rate ramps up from near-zero. It avoids large, destabilizing updates before the model has adapted.
**Usage:** "Without warmup, the loss goes to NaN in the first hundred steps."
**Related:** Learning rate schedule, Learning rate, Gradient clipping
**Plain:** At the very start of training, the size of learning steps begins near zero and gradually increases. This avoids big, wild changes before the model has settled in.
**Simple:** A runner jogs slowly for the first few minutes before speeding up, so they don't pull a muscle.

### Weight decay
**Meaning:** A penalty that shrinks parameter magnitudes toward zero each step, used for regularization. In AdamW it is applied separately from the gradient update.
**Usage:** "Bump weight decay to 0.1 on the encoder and rerun the sweep."
**Related:** Regularization, L2 regularization, Optimizer
**Plain:** At every training step, a model's internal settings are shrunk slightly toward zero. This keeps them from growing too large and helps the model avoid memorizing its training data.
**Simple:** Each night, every plant in a garden gets trimmed a little, so no single one grows wild and takes over.

### Optimizer
**Meaning:** The algorithm that turns gradients into parameter updates, tracking moments or adaptivity such as AdamW, SGD with momentum or Lion. It affects convergence speed and final quality.
**Usage:** "Swap the optimizer and you must retune the learning rate: they are not interchangeable."
**Related:** Learning rate, Gradient descent, Weight decay
**Plain:** The method that decides how to change a model's settings based on its errors, often remembering past changes to adjust smarter. Different methods affect how fast and how well a model learns.
**Simple:** Two hikers descend the same mountain; one remembers which paths worked before and reaches the valley sooner.

### Backbone (base model)
**Meaning:** The main pretrained model body whose learned representations are reused or adapted for downstream tasks. Heads and adapters are attached on top of it.
**Usage:** "Freeze the backbone and train only the classification head first."
**Related:** Fine-tuning, Foundation model, Head
**Plain:** The main, already-trained body of an AI model whose learned knowledge is reused for new tasks. Small extra parts are attached on top to handle each specific job.
**Simple:** A plain pizza base: each customer adds their own toppings, but everyone uses the same base.

### Foundation model
**Meaning:** A large model pretrained on broad data that can be adapted to many tasks through prompting or fine-tuning. Its training cost is amortized across many applications.
**Usage:** "We build on a foundation model rather than training from scratch: nobody can afford that."
**Related:** Pretraining, Backbone, Fine-tuning
**Plain:** A large AI model trained on a wide range of data that can be adapted to many tasks by instructing it or training it further. Its huge training cost is shared across many uses.
**Simple:** A well-read friend can help write letters, plan trips or explain recipes with just a quick explanation of what you need.

### Overfitting
**Meaning:** When a model fits the training set so closely that it fails to generalize to new data; training loss keeps falling while validation loss rises. It is the classic symptom of too much capacity or too little data.
**Usage:** "Train accuracy is 99.6% and validation 84%: textbook overfitting."
**Related:** Underfitting, Regularization, Early stopping
**Plain:** A model learns its training examples so closely, quirks included, that it does poorly on new data. Its score on training data keeps improving while its score on fresh data gets worse.
**Simple:** A student memorizes last year's answers word for word, then fails when the teacher changes the questions.

### Underfitting
**Meaning:** When a model is too simple or too regularized to capture the pattern in the data, leaving both training and validation error high. More capacity or more training usually fixes it.
**Usage:** "Both losses are stuck near 0.7: we are underfitting, not overfitting."
**Related:** Overfitting, Bias-variance tradeoff, Capacity
**Plain:** A model is too simple or too restricted to capture the real pattern, so it does badly on both training data and new data. Giving it more capacity or more training usually helps.
**Simple:** Trying to draw a curvy river using only one straight ruler line: it misses most of the bends.

### Bias-variance tradeoff
**Meaning:** The tension between error from overly simple models (bias) and error from sensitivity to the training sample (variance). Model complexity shifts the balance.
**Usage:** "Adding capacity moved us from the high-bias corner into variance territory."
**Related:** Overfitting, Underfitting, Regularization
**Plain:** Very simple models miss the real pattern (bias), while very complex ones overreact to whichever examples they happened to see (variance). Changing how complex a model is shifts errors from one kind to the other.
**Simple:** One tailor makes every shirt the same size; another fits it so tightly to one day's posture that it pinches tomorrow.

### Generalization gap
**Meaning:** The difference between training performance and held-out performance. It quantifies how much the model memorized rather than learned.
**Usage:** "The generalization gap is 12 points, which tells me the dataset is too small for this backbone."
**Related:** Overfitting, Validation set, Distribution shift
**Plain:** The difference between how well a model does on its training data and how well it does on data it has never seen. A big gap means it memorized rather than learned.
**Simple:** A student scores perfectly on practice questions they've seen, but much lower on the real exam.

### Regularization
**Meaning:** Any technique that constrains the model to reduce overfitting, such as weight penalties, dropout or augmentation. It deliberately trades training fit for better held-out performance.
**Usage:** "Add regularization before you add data: we want to know if the model can generalize at all."
**Related:** Weight decay, Dropout, Early stopping
**Plain:** Any technique that holds a model back from fitting its training data too closely, such as shrinking its settings or randomly hiding parts. It accepts a slightly worse training score for better results on new data.
**Simple:** A coach makes a player practice with their weaker foot, so they can't rely on one trick during real matches.

### L1 regularization (Lasso)
**Meaning:** A penalty proportional to the absolute value of weights that pushes some weights exactly to zero, giving sparse solutions. Used for feature selection and interpretable linear models.
**Usage:** "L1 zeroed out most of the features, leaving a handful of interpretable ones."
**Related:** L2 regularization, Regularization, Feature selection
**Plain:** A training penalty that grows with the size of each model setting, pushing some settings to exactly zero. The model ends up using only a few inputs, which makes it easier to understand.
**Simple:** Packing a small suitcase forces you to leave whole items behind entirely, so only the essentials come along.

### L2 regularization (Ridge)
**Meaning:** A penalty proportional to the squared magnitude of weights that shrinks parameters smoothly toward zero. It stabilizes training rather than selecting features.
**Usage:** "L2 is the safe default when collinearity between features makes the coefficients unstable."
**Related:** L1 regularization, Weight decay, Regularization
**Plain:** A training penalty that grows with the square of each model setting, shrinking all settings smoothly toward zero without removing any. It steadies training rather than choosing inputs.
**Simple:** Turning down every instrument's volume a little on a mixing board, so no single one drowns out the band.

### Dropout
**Meaning:** Randomly zeroing a fraction of activations during training so the network cannot rely on any single unit. At inference dropout is disabled and activations are scaled.
**Usage:** "Dropout 0.1 on the classifier head fixed the overfit without slowing convergence."
**Related:** Regularization, Overfitting, Data augmentation
**Plain:** During training, a random share of a network's internal signals is switched off each step, so it cannot lean on any single part. When the model is used for real, everything is switched back on.
**Simple:** A soccer coach benches random players each practice, so the team learns to win without relying on one star.

### Early stopping
**Meaning:** Halting training when a monitored metric stops improving on validation data, keeping the best checkpoint. It is a cheap, effective regularizer.
**Usage:** "Early stopping fired at step 3,200; the saved checkpoint is the best one, not the last."
**Related:** Overfitting, Checkpoint, Regularization
**Plain:** Training is stopped once the model stops improving on separate check data, and the best saved version is kept. It is a simple, cheap way to avoid memorizing.
**Simple:** Baking cookies, you check them every minute and pull them out the moment they stop getting better, before they burn.

### Data augmentation
**Meaning:** Generating additional training examples by applying label-preserving transformations, such as crops, flips or paraphrases. It effectively enlarges the dataset and reduces overfitting.
**Usage:** "Random crop plus color jitter bought us two points on the small dataset."
**Related:** Regularization, Synthetic data, Overfitting
**Plain:** New training examples are made by changing existing ones in ways that keep the correct answer, like flipping a photo or rewording a sentence. This gives the model more variety to learn from.
**Simple:** A photo of a cat, flipped and zoomed in, is still a cat, so you now have three cat photos.

### Hyperparameter
**Meaning:** A setting that controls training but is not learned from data, such as learning rate, batch size or dropout rate. You choose it before training and tune it experimentally.
**Usage:** "The learning rate is the hyperparameter that matters most, by a wide margin."
**Related:** Hyperparameter tuning, Grid search, Model configuration
**Plain:** A setting chosen by people before training, such as step size or how many examples to look at at once. The model does not learn it; people adjust it by trying different values.
**Simple:** The oven temperature and baking time you pick before the cake goes in, not anything the cake decides.

### Hyperparameter tuning (sweep)
**Meaning:** Searching over hyperparameter configurations to find the one that performs best on validation data. Methods range from grid and random search to Bayesian optimization.
**Usage:** "Run a sweep over learning rate and weight decay, and log every trial."
**Related:** Hyperparameter, Grid search, Bayesian optimization
**Plain:** Trying many combinations of training settings and keeping the one that scores best on check data. Approaches range from trying everything to smarter guessing.
**Simple:** Baking several small batches of cookies at different temperatures and times, then keeping whichever recipe tastes best.

### Grid search
**Meaning:** Evaluating every combination of a fixed set of hyperparameter values. It is exhaustive and simple but scales poorly with the number of dimensions.
**Usage:** "Three learning rates times four batch sizes is only twelve grid search runs."
**Related:** Random search, Hyperparameter tuning, Bayesian optimization
**Plain:** Every combination from a fixed list of values for each training setting is tried. It is simple and thorough, but the number of tries explodes as you add more settings.
**Simple:** Trying every shirt with every pair of pants and every pair of shoes in your closet to find the best outfit.

### Random search
**Meaning:** Sampling hyperparameter configurations from distributions rather than enumerating them. It typically finds good settings faster than grid search in high dimensions.
**Usage:** "Use random search with 40 trials: grid search wastes runs on unimportant dimensions."
**Related:** Grid search, Hyperparameter tuning, Bayesian optimization
**Plain:** Training settings are picked at random from chosen ranges instead of trying every combination. With many settings, this often finds good values sooner than trying them all in order.
**Simple:** Instead of tasting every flavor in order, you sample random scoops and quickly find one you love.

### Bayesian optimization
**Meaning:** A sequential tuning strategy that models the objective as a probabilistic function and picks the most promising next configuration. It suits expensive evaluations.
**Usage:** "With a 6-hour training budget per trial, Bayesian optimization pays for itself."
**Related:** Hyperparameter tuning, Random search, Expectation
**Plain:** After each try, a tuning method updates its best guess of which training settings will work and picks the most promising next one. It suits cases where each try is slow or costly.
**Simple:** Playing hot-and-cold: after each guess, you use the hints so far to choose your next, smartest place to look.

### Cross-validation (k-fold CV)
**Meaning:** Splitting the labeled data into k folds, training k times with a different held-out fold each time, and averaging the scores. It gives a more reliable estimate than a single split.
**Usage:** "Use 5-fold CV on the dev set before trusting that half-point gain."
**Related:** Train/validation/test split, Validation set, Stratified split
**Plain:** The labeled data is split into several equal parts. The model is trained several times, each time holding out a different part for testing, and the scores are averaged for a more reliable result.
**Simple:** Five friends each take a turn as judge while the others practice, then you average all five judges' scores.

### Train/validation/test split
**Meaning:** Partitioning the data into a portion used to fit parameters, one to tune choices, and one to report final performance. The test set should only be touched at the end.
**Usage:** "Keep 80/10/10, and do not look at the test set until the configuration is frozen."
**Related:** Cross-validation, Data leakage, Generalization gap
**Plain:** Data is divided into three parts: one to train the model, one to compare and adjust choices, and one saved to report the final score. The last part should only be used once, at the end.
**Simple:** Homework to learn, a practice quiz to check progress, and a final exam opened only on exam day.

### Stratified split
**Meaning:** Splitting data so each subset preserves the class distribution of the whole. Essential when classes are imbalanced or subsets are small.
**Usage:** "Stratify on the label or the minority class will disappear from the validation split."
**Related:** Train/validation/test split, Class imbalance, Cross-validation
**Plain:** Data is divided so each part keeps the same mix of categories as the whole set. This matters when some categories are rare or the parts are small.
**Simple:** Splitting a bag of mostly red and a few green candies so each friend gets the same red-to-green mix.

### Data leakage
**Meaning:** Information from the test or future data sneaking into training features or preprocessing, producing scores that collapse in production. The classic causes are fitting scalers on all data or using post-hoc features.
**Usage:** "We had 0.98 AUC in evaluation: of course, the target leaked through a timestamp."
**Related:** Train/validation/test split, Feature, Distribution shift
**Plain:** Information from test data or from the future slips into what the model learns from, making its scores look great until it meets real data. Then performance collapses.
**Simple:** A student accidentally sees the exam answers while studying, aces the test, then fails the real course.

### Distribution shift
**Meaning:** The incoming data distribution differs from the one the model was trained on, so performance degrades in deployment. It can affect labels, inputs or both.
**Usage:** "After the holiday campaign, the input distribution shifted and predictions went stale."
**Related:** Concept drift, Covariate shift, Generalization gap
**Plain:** The data a model receives after launch differs from the data it was trained on, so it performs worse. The inputs, the answers, or both can change.
**Simple:** A dog trained to fetch on grass gets confused when you first throw the ball on a sandy beach.

### Covariate shift
**Meaning:** A distribution shift where the input features change but the relationship between features and labels stays the same. Reweighting or retraining on recent data helps.
**Usage:** "This is covariate shift, not concept drift: the mapping is fine, the inputs moved."
**Related:** Distribution shift, Concept drift, Domain adaptation
**Plain:** The inputs a model sees change, but the link between inputs and correct answers stays the same. Giving more weight to recent data, or retraining on it, helps.
**Simple:** A shop's scanner learned with daytime photos, then sees nighttime photos; the products are the same, only the lighting changed.

### Concept drift
**Meaning:** A distribution shift where the relationship between inputs and the target changes over time. The model must be retrained or adapted to keep up.
**Usage:** "User behavior changed, so the label mapping drifted: we retrain weekly now."
**Related:** Distribution shift, Covariate shift, Retraining
**Plain:** Over time, the link between inputs and the correct answer itself changes. The model must be retrained or adjusted to keep up.
**Simple:** A song called "cool" by teens last year now gets eye-rolls, so your playlist guesses go wrong.

### Generalization (out-of-distribution)
**Meaning:** The ability to perform well on data drawn from a different distribution than the training set. OOD evaluation is the honest test of whether a model learned a robust rule.
**Usage:** "In-distribution accuracy is 95%, but OOD drops to 61% on the other hospital's data."
**Related:** Distribution shift, Domain adaptation, Generalization gap
**Plain:** A model's ability to do well on data that differs from what it was trained on. Testing on such data is the honest check of whether it learned a real rule.
**Simple:** Someone who learned to drive in a small car can also handle a rental van on unfamiliar roads.

### Class imbalance
**Meaning:** A dataset where classes appear with very unequal frequency, biasing models toward the majority class. It requires resampling, class weights or threshold tuning.
**Usage:** "Fraud is 0.4% of rows, so accuracy is meaningless: track recall at a fixed precision."
**Related:** Oversampling, Precision, Recall
**Plain:** Some categories in the data are far more common than others, so a model tends to favor the common ones. It needs fixes like rebalancing examples or adjusting decisions.
**Simple:** A smoke alarm trained mostly on normal days learns to just always say "no fire".

### Oversampling (SMOTE)
**Meaning:** Increasing minority-class examples by duplication or synthetic interpolation, such as SMOTE, to balance the training data. Must be applied only inside the training fold.
**Usage:** "Apply SMOTE after the split, otherwise duplicates leak into validation."
**Related:** Class imbalance, Data augmentation, Data leakage
**Plain:** Rare categories get extra training examples, either by copying them or by blending existing ones into new ones. This must be done only on the training portion, never the test data.
**Simple:** A coin collection has only two gold coins, so you add copies until the gold pile matches the silver one.

### Precision
**Meaning:** The share of positive predictions that are actually correct. High precision means few false alarms.
**Usage:** "We care about precision here because every false positive costs a manual review."
**Related:** Recall, F1 score, Confusion matrix
**Plain:** Out of all the times a model says "yes", the share that were actually right. High precision means few false alarms.
**Simple:** A spam filter moves ten emails to spam, and nine really are spam; only one real email was wrongly moved.

### Recall (sensitivity)
**Meaning:** The share of actual positives the model found. High recall means few missed cases.
**Usage:** "Tune the threshold down to lift recall to 0.95, then check what happens to precision."
**Related:** Precision, F1 score, Confusion matrix
**Plain:** Out of all the real "yes" cases, the share the model actually caught. High recall means few missed cases.
**Simple:** Of twenty spam emails you received, the filter caught eighteen and let two slip into your inbox.

### F1 score
**Meaning:** The harmonic mean of precision and recall, a single balanced score for classification. It ignores true negatives and weights both error types equally.
**Usage:** "Report F1 per class, not a single macro number, or the rare class disappears."
**Related:** Precision, Recall, Macro average
**Plain:** One number that balances two checks on a sorting model: how often its "yes" answers are right, and how many real yeses it finds. Correct "no" answers don't count toward it.
**Simple:** A spam filter catches most spam but also flags friends' emails. Its F1 score drops for both mistakes, not just one.

### Confusion matrix
**Meaning:** A table of predicted versus actual labels that breaks down every error type. It shows where errors concentrate instead of hiding them behind one score.
**Usage:** "The confusion matrix shows most errors mix up the two most similar classes."
**Related:** Precision, Recall, Classification
**Plain:** A table that compares what a model guessed with the true answers, one row per real answer. It shows exactly which answers get mixed up with which, instead of one overall score.
**Simple:** A photo app's table shows it called 30 wolves "husky" but never confused cats with dogs.

### ROC-AUC
**Meaning:** The probability that the model ranks a random positive above a random negative, averaged over all thresholds. It measures ranking quality independent of any specific cutoff.
**Usage:** "AUC is 0.94, but the operating point we ship sits at a much worse precision."
**Related:** PR-AUC, Precision, Classification
**Plain:** A score for how well a model ranks things: the chance it scores a random real case above a random non-case. It judges the ordering, not any single cutoff you choose later.
**Simple:** Shuffle one real fraud payment with one normal payment. A good model rates the fraud as more suspicious almost every time.

### Regression
**Meaning:** Predicting a continuous value like a price, a duration or a temperature. The loss is usually squared error or absolute error rather than cross-entropy.
**Usage:** "It is a regression task, so do not report accuracy: report MAE."
**Related:** Classification, Mean squared error, Loss function
**Plain:** A model predicts a number on a smooth scale, like a price or a temperature. Its mistakes are measured by how far off the number is, not by right or wrong.
**Simple:** A weather app guesses tomorrow will be 21 degrees. It turns out 23, so the guess was two degrees off.

### Classification
**Meaning:** Predicting a discrete label, either between two classes or among many. Outputs are class probabilities from a softmax or sigmoid.
**Usage:** "Binary classification first, then multiclass once the labels are clean."
**Related:** Regression, Cross-entropy loss, Confusion matrix
**Plain:** A model picks a label from a fixed set, either one of two or one of many. It gives a likelihood for each label, and the most likely one is usually chosen.
**Simple:** A photo app looks at a picture and rates it very likely a cat, less likely a dog, barely a rabbit. It labels it "cat".

### Clustering (k-means)
**Meaning:** Grouping unlabeled examples by similarity so that points in a group are closer to each other than to other groups. k-means is the classic centroid-based algorithm.
**Usage:** "Cluster the embeddings into 40 topics, then name each cluster by hand."
**Related:** Unsupervised learning, Silhouette score, Dimensionality reduction
**Plain:** Grouping unlabeled items so that items in the same group are more alike than items in other groups. k-means picks a set number of group centers and keeps moving them to the middle of their items.
**Simple:** You dump a box of mixed buttons on a table and slide them into piles by color and size, with no labels given.

### Dimensionality reduction (PCA)
**Meaning:** Projecting high-dimensional data onto fewer dimensions while preserving as much structure as possible. It helps visualization, denoising and compute.
**Usage:** "Drop from 768 to 50 dimensions with PCA before the classifier."
**Related:** Feature selection, Unsupervised learning, Embedding
**Plain:** Describing data that has many measurements with far fewer numbers, while keeping as much of its overall shape as possible. This makes data easier to chart, less noisy and quicker to process.
**Simple:** A 3D statue's shadow on a wall is flat, yet you can still tell it is a horse.

### Normalization
**Meaning:** Scaling input values to a common range or distribution, such as min-max scaling or z-scoring. It helps optimization converge and is fitted on training data only.
**Usage:** "Normalize on the training set statistics and reuse them at inference."
**Related:** Standardization, Feature engineering, Data leakage
**Plain:** Rescaling input numbers so they sit in a similar range, which helps a model learn smoothly. The scaling is worked out from the training data only and then reused on new data.
**Simple:** House sizes in the thousands and room counts under ten are both squeezed to between 0 and 1 before comparing them.

### Batch normalization
**Meaning:** Normalizing layer activations across a batch during training to stabilize and speed up optimization. It behaves differently at inference, using running statistics.
**Usage:** "Batch norm makes the network train, but it is awkward with small batch sizes."
**Related:** Layer normalization, Normalization, Regularization
**Plain:** During training, the numbers passing between layers are rescaled using the current group of examples, which steadies and speeds learning. Afterward, saved running averages are used instead of the current group.
**Simple:** A teacher grades each class on a curve while the term runs, then uses the averages from the whole term for the final exam.

### Layer normalization
**Meaning:** Normalizing activations across the feature dimension within each example, independent of batch size. It is the standard in transformers.
**Usage:** "Pre-norm layer normalization is what keeps deep transformer stacks trainable."
**Related:** Batch normalization, Normalization, Transformer
**Plain:** Rescaling the numbers inside a model using only the values from one example at a time. It works the same no matter how many examples are processed together, and transformers rely on it.
**Simple:** Each singer's microphone volume is adjusted to their own voice, no matter how many others are singing that night.

### Activation function (ReLU, GELU)
**Meaning:** A non-linear function applied to a neuron's output so the network can model curved relationships. Common choices are ReLU, GELU, SiLU and softmax for outputs.
**Usage:** "Swap ReLU for GELU and the model converges a little faster."
**Related:** Softmax, Neuron, Layer normalization
**Plain:** A small bending rule applied to each unit's output in a neural network. Without it the network could only draw straight-line relationships; with it, the network can follow curves.
**Simple:** A rule says: if the number is below zero, make it zero. Stacking many such kinks lets straight pieces trace a curve.

### Softmax
**Meaning:** A function that turns a vector of scores into a probability distribution summing to one. It is the standard output layer for classification and attention weights.
**Usage:** "Apply softmax over the logits and take argmax for the predicted class."
**Related:** Logits, Cross-entropy loss, Temperature
**Plain:** A function that turns a list of raw scores into chances that are all positive and add up to one. Higher scores get bigger shares.
**Simple:** Three game teams score 5, 3 and 1 points. Their points become win chances that add up to a whole, with the top team getting most.

### Vanishing gradients
**Meaning:** The problem where gradients shrink as they travel backward through many layers, so early layers barely learn. Sigmoid activations and deep plain networks are prone to it.
**Usage:** "The bottom layers barely moved (classic vanishing gradients) so we switched to residual connections."
**Related:** Exploding gradients, Backpropagation, Gradient clipping
**Plain:** While a deep network learns, the correction signal sent back from the output shrinks at each layer. By the time it reaches the first layers it is so tiny they barely learn.
**Simple:** A whispered message passes down a line of twenty people. The last few hear almost nothing and stand still.

### Exploding gradients
**Meaning:** Gradients growing exponentially during backpropagation, producing huge updates and unstable or NaN loss. Gradient clipping is the usual remedy.
**Usage:** "Loss jumped to NaN after two steps; clip the gradients to norm 1."
**Related:** Vanishing gradients, Gradient clipping, Learning rate
**Plain:** While a network learns, its correction signals grow bigger and bigger as they pass back through the layers, causing huge adjustments that wreck training. Capping their size usually fixes it.
**Simple:** A microphone near a speaker squeals louder and louder until the sound is just noise.

### Gradient clipping
**Meaning:** Rescaling gradients when their norm exceeds a threshold, preventing oversized updates. It makes training robust to occasional loss spikes.
**Usage:** "Clip the global norm to 1.0: standard for transformer pretraining."
**Related:** Gradient, Exploding gradients, Learning rate
**Plain:** When the overall size of a training correction passes a set limit, it is scaled down to that limit before being applied. This stops one bad step from wrecking the model.
**Simple:** A car's speed limiter lets you press the pedal hard, but the car never goes past the set speed.

### Weight initialization
**Meaning:** Setting the starting values of parameters, usually randomly from a distribution scaled to layer width. Good initialization keeps activations and gradients well-scaled early in training.
**Usage:** "Xavier init on a network with GELU activations caused the loss to stall."
**Related:** Activation function, Vanishing gradients, Training stability
**Plain:** Choosing a model's starting numbers before training, usually at random and sized to fit each layer's width. Good starting values keep the signals moving through the network from growing too large or too small.
**Simple:** Before tuning a guitar, you set every string roughly in range, not fully slack and not about to snap.

### Capacity
**Meaning:** The amount of information a model can represent, driven by parameter count, depth and width. Capacity must match the complexity of the data.
**Usage:** "A tiny MLP lacks the capacity to model this interaction, hence the underfit."
**Related:** Overfitting, Underfitting, Bias-variance tradeoff
**Plain:** How much a model is able to learn and hold, set mainly by how many adjustable numbers and layers it has. It should fit how complicated the data is: too little misses patterns.
**Simple:** A tiny notebook can't hold a whole city map, but a big atlas can.

### Attention
**Meaning:** A mechanism that lets a model weigh every position in a sequence when producing each output, using query-key-value scoring. It is the core building block of transformers.
**Usage:** "Attention over 32k tokens is the reason memory grows quadratically here."
**Related:** Transformer, Self-attention, Context window
**Plain:** A way for a model to decide, for each part it produces, how much to look at every other part of the input. Each part is scored against the others, and the best matches count most.
**Simple:** Reading "she dropped the glass and it broke", you glance back at "glass" to know what "it" means.

### Self-attention
**Meaning:** Attention computed within a single sequence, letting each token attend to all others. Masked self-attention prevents a token from seeing future positions.
**Usage:** "The causal mask is wrong: a token is attending to the future."
**Related:** Attention, Transformer, Causal mask
**Plain:** Attention where every word in one piece of text weighs every other word in that same text. A masked version blocks each word from looking at the words that come after it.
**Simple:** In a word-guessing game, you may look back at earlier words, but the rest of the sentence is covered with a card.

### Transformer
**Meaning:** An architecture built from stacked self-attention and feed-forward layers, the standard design for modern language, vision and audio models. Its sequence processing is parallelizable, unlike an RNN.
**Usage:** "Everything we serve today is a transformer, so the tooling is all transformer-shaped."
**Related:** Attention, Layer normalization, Context window
**Plain:** A model design made of repeated layers where each word weighs all other words, followed by small processing steps. It handles all words at once instead of one by one, and powers most modern language models.
**Simple:** Instead of reading a page word by word, a whole team reads every word at once and compares notes.

### Embedding (vector)
**Meaning:** A dense numeric representation of an item, such as a token, sentence or product, such that similar items have similar vectors. It is what retrieval and semantic search operate on.
**Usage:** "Normalize the embeddings before computing cosine similarity."
**Related:** Vector database, Semantic search, Dimensionality reduction
**Plain:** A list of numbers that stands for an item, such as a word or a product, so that similar items get similar lists. Search tools compare these lists to find related things.
**Simple:** On a map, "puppy" sits right next to "dog" while "car" is far across town.

### Neuron (unit)
**Meaning:** A single weighted-sum-plus-activation computation inside a layer. A layer is many neurons applied in parallel.
**Usage:** "That hidden layer has 4,096 neurons, each with its own weight vector."
**Related:** Activation function, Layer, Parameter count
**Plain:** One small calculation inside a network layer: multiply each input by its own weight, add them up, then apply a bending rule. A layer runs many of these side by side.
**Simple:** A judge scores a dish by taste, look and smell, counts taste most, adds it up and gives a verdict.

### Parameter count
**Meaning:** The total number of learnable weights in a model, often quoted in billions for large language models. It drives memory footprint, training cost and inference latency.
**Usage:** "A 7B model at fp16 needs roughly 14 GB just to hold the weights."
**Related:** Capacity, Quantization, Memory footprint
**Plain:** The total number of adjustable numbers a model learns, often billions for large language models. More of them means more memory needed, higher training cost and slower answers.
**Simple:** A bigger game download needs more storage and takes longer to load, just as a bigger model does.

### Logits
**Meaning:** The raw, unnormalized scores a model outputs before softmax. Temperature and top-p sampling are applied to logits before choosing a token.
**Usage:** "Mask the logits for tokens you forbid before sampling."
**Related:** Softmax, Temperature, Sampling
**Plain:** The raw scores a model gives each possible answer before they are turned into chances. Settings that change how the next word is picked work on these raw scores.
**Simple:** A quiz show's judges give raw points before anyone converts them into percentages for the scoreboard.

### Softmax temperature
**Meaning:** A scalar that divides logits before softmax, making the distribution sharper (low) or flatter (high). It controls how conservative or creative sampling is.
**Usage:** "Raise the temperature to 0.9 for brainstorming and keep it at 0.2 for extraction."
**Related:** Softmax, Sampling, Top-p sampling
**Plain:** A number the raw scores are divided by before they become chances. Low values make the top choice dominate for safe answers; high values spread chances out for more varied answers.
**Simple:** At low setting, a story app always picks "the cat sat". Turn it up and you might get "the cat danced".

### Confidence threshold
**Meaning:** The predicted-probability cutoff above which the model commits to a label or takes an action. Tuning it trades precision against recall without retraining.
**Usage:** "Below 0.8 confidence we route the ticket to a human instead of auto-labeling it."
**Related:** Precision, Recall, Abstention
**Plain:** The certainty level a model must reach before it acts on a label. Raising it means fewer but surer calls; lowering it catches more cases with more mistakes, all without retraining.
**Simple:** A help desk app auto-sorts a ticket only when it is very sure. Otherwise the ticket goes to a person.

### accuracy (classification accuracy)
**Meaning:** The fraction of predictions a model gets right out of all predictions. It is misleading on imbalanced data, where always predicting the majority class can score highly, so precision, recall or F1 are often used instead.
**Usage:** "99% accuracy means nothing when only 1% of transactions are fraud."
**Related:** precision and recall, F1 score, confusion matrix
**Plain:** Accuracy is the share of answers a model gets right. It can look good even when the model misses the rare cases that matter.
**Simple:** A weather forecaster who always says 'no snow' is right most days but useless before a blizzard.

### Adam optimizer (Adam, AdamW)
**Meaning:** A gradient-based optimizer that adapts each parameter's step size using running averages of the gradient and its square. AdamW decouples weight decay from that update and is the default for training most deep networks.
**Usage:** "Switch to AdamW with a warmup schedule; plain SGD is diverging."
**Related:** gradient descent, learning rate, Weight decay
**Plain:** Adam is a popular method for adjusting a neural network while it learns, automatically taking bigger or smaller steps for each setting.
**Simple:** Like a hiker who slows down on steep, bumpy ground and strides faster on smooth paths.

### artificial intelligence (AI)
**Meaning:** The broad field of building systems that perform tasks associated with human intelligence, such as perception, language, reasoning and decision-making. Today it is dominated by machine learning, especially deep learning.
**Usage:** "Not every feature needs AI; a few rules handle most of these cases."
**Related:** machine learning, deep learning, large language model (LLM)
**Plain:** Artificial intelligence means computer systems that do tasks normally needing human thinking, such as understanding language or recognizing pictures.
**Simple:** Like a phone that recognizes your face, or a map app suggesting a faster route around traffic.

### autograd (automatic differentiation engine)
**Meaning:** The part of a deep learning framework that records operations on tensors and computes gradients automatically by reverse-mode differentiation. It lets developers write only the forward pass while backpropagation is derived for them.
**Usage:** "Wrap the eval loop in no_grad so autograd doesn't build a graph and eat memory."
**Related:** backpropagation, gradient descent, tensor
**Plain:** Autograd is the part of AI software that automatically works out how to adjust a model to reduce its errors, so people do not have to do the math by hand.
**Simple:** Like a recipe app that tells you how each ingredient change would affect the taste.

### classifier (classification model)
**Meaning:** A model that assigns inputs to one of a fixed set of discrete classes, often outputting a probability per class. Spam filters and image labelers are typical classifiers.
**Usage:** "The classifier routes tickets into five queues; anything under 0.6 confidence goes to a person."
**Related:** logistic regression, accuracy (classification accuracy), Safety classifier
**Plain:** A classifier is a model that sorts things into categories, such as spam or not spam.
**Simple:** Like a mail sorter putting each letter into the right pigeonhole.

### computer vision (CV)
**Meaning:** The field of AI that extracts information from images and video, including classification, object detection, segmentation and tracking. Modern systems mostly use convolutional networks and vision transformers.
**Usage:** "The computer vision model flags damaged parcels from the conveyor camera."
**Related:** image classification, convolutional neural network (CNN), object detection
**Plain:** Computer vision is AI that lets computers understand pictures and video, such as recognizing faces or spotting objects.
**Simple:** Like a phone camera that recognizes a dog in a photo and tags it.

### convolutional layer (convolution, kernel, stride)
**Meaning:** A neural network layer that slides small learned filters (kernels) across the input, computing weighted sums at each position. Stride sets the step size, and weight sharing makes it efficient at detecting local patterns anywhere.
**Usage:** "Use stride 2 in the first conv layer to halve the resolution early."
**Related:** convolutional neural network (CNN), pooling layer, receptive field
**Plain:** A convolutional layer scans an image with small pattern detectors, like edges or textures, checking every spot for that pattern.
**Simple:** Like moving a magnifying glass over a page, looking for one particular shape everywhere.

### convolutional neural network (CNN, ConvNet)
**Meaning:** A neural network built mainly from convolutional layers, often with pooling, that learns spatial features hierarchically from edges to whole objects. It was the standard architecture for image tasks and remains common.
**Usage:** "A small CNN is enough for these defect images; we don't need a vision transformer."
**Related:** convolutional layer, computer vision, image classification
**Plain:** A CNN is a kind of AI model built for pictures. It first spots simple shapes, then combines them into whole objects.
**Simple:** Like recognizing a face by first noticing lines, then eyes and a nose, then the whole person.

### training data (training dataset)
**Meaning:** The collection of examples, often labeled, that a model learns from, kept separate from validation and test sets used to tune and evaluate it. Its quality, size and coverage largely bound model quality.
**Usage:** "The model fails on night photos because the training data had almost none."
**Related:** train/validation/test split, Golden set (gold dataset), data cleaning
**Plain:** Training data is the set of examples an AI model learns from. If the examples are poor or one-sided, the model will be too.
**Simple:** Like the practice exercises a student studies; skip a topic and they will struggle on it.

### decision tree
**Meaning:** A model that predicts by asking a sequence of threshold questions about features, branching at each node until a leaf gives the answer. It is easy to interpret but overfits alone, so it is often used in ensembles.
**Usage:** "A shallow decision tree explains the churn drivers better than the neural net."
**Related:** random forest, gradient boosting, ensemble learning
**Plain:** A decision tree makes predictions by asking a series of yes-or-no questions about the data, like a flowchart.
**Simple:** Like a guessing game: 'Does it have fur? Does it bark?' until you reach the answer.

### deep learning
**Meaning:** Machine learning with neural networks of many layers that learn their own feature representations from raw data. It drives modern speech, vision and language systems and needs large datasets and GPUs.
**Usage:** "For tabular data, boosted trees still beat deep learning most of the time."
**Related:** neural network, machine learning, GPU (graphics processing unit)
**Plain:** Deep learning is a type of AI that uses large networks of layered calculations to learn patterns straight from examples like images or text.
**Simple:** Like learning to read: letters first, then words, then sentences, each layer building on the one before.

### encoder-decoder (seq2seq)
**Meaning:** An architecture where an encoder turns an input sequence into internal representations and a decoder generates an output sequence from them, typically attending to the encoder states. Used for translation, summarization and speech recognition.
**Usage:** "For translation we use an encoder-decoder; for chat a decoder-only model is enough."
**Related:** transformer, attention, language model
**Plain:** An encoder-decoder model first reads and understands the whole input, then writes a new output from that understanding, such as a translation.
**Simple:** Like an interpreter who listens to a whole sentence before saying it in another language.

### ensemble learning (bagging, boosting, stacking)
**Meaning:** Combining several models so their errors partly cancel: bagging averages models trained on resampled data, boosting trains models sequentially on previous errors, and stacking learns how to combine their outputs.
**Usage:** "An ensemble of three seeds gave a steadier score than any single run."
**Related:** gradient boosting, random forest, decision tree
**Plain:** Ensemble learning combines several models' answers to get a better result than any single one.
**Simple:** Like asking several doctors for opinions and going with the majority view.

### exploratory data analysis (EDA)
**Meaning:** The initial inspection of a dataset with summary statistics and plots to understand distributions, relationships, missing values and anomalies before modeling. It guides cleaning, feature choices and hypotheses.
**Usage:** "EDA showed the target leaks through the timestamp column."
**Related:** data cleaning, Jupyter notebook, pandas
**Plain:** Exploratory data analysis means looking over a new set of data with charts and simple counts to understand it before doing anything serious.
**Simple:** Like walking through a house before buying it, opening cupboards and checking for damp.

### fully connected layer (dense layer, linear layer)
**Meaning:** A neural network layer in which every input connects to every output through a learned weight matrix plus bias, usually followed by a nonlinearity. It is the basic building block of MLPs and transformer feed-forward blocks.
**Usage:** "Replace the last dense layer to get ten outputs instead of a thousand."
**Related:** neural network, activation function, multilayer perceptron (MLP)
**Plain:** A fully connected layer is a step in an AI model where every input affects every output, each with its own adjustable weight.
**Simple:** Like a mixing desk where every microphone feeds every speaker, each with its own volume knob.

### gradient boosting (GBDT, XGBoost, LightGBM)
**Meaning:** An ensemble method that adds decision trees one at a time, each fitted to the residual errors of the current model. Libraries such as XGBoost, LightGBM and CatBoost make it the strongest default for tabular data.
**Usage:** "LightGBM beat the neural net on tabular churn data and trains in seconds."
**Related:** decision tree, ensemble learning, random forest
**Plain:** Gradient boosting builds many small decision-making models one after another, each fixing the mistakes of the ones before.
**Simple:** Like a team of editors, each fixing the errors the previous editor missed.

### image classification
**Meaning:** The computer vision task of assigning one or more labels to a whole image, such as 'cat' or 'defective'. It differs from detection and segmentation, which also locate objects.
**Usage:** "Image classification only says there's a crack, not where; we need detection for that."
**Related:** computer vision, convolutional neural network (CNN), classifier
**Plain:** Image classification means a computer looks at a whole picture and says what it shows, such as cat or dog.
**Simple:** Like sorting holiday photos into folders labeled beach, mountains and city.

### Jupyter notebook (notebook)
**Meaning:** An interactive document of code cells, outputs, charts and text, run cell by cell against a live kernel, widely used for data exploration and teaching. Hidden state from out-of-order execution is a common pitfall.
**Usage:** "Restart the kernel and run all before sharing the notebook."
**Related:** notebook provenance (Jupyter notebook reproducibility problems), pandas, exploratory data analysis (EDA)
**Plain:** A Jupyter notebook is a document mixing code, results, charts and notes, where you run code a piece at a time and see results right away.
**Simple:** Like a lab notebook where each experiment's result appears right under the instructions.

### k-nearest neighbors (k-NN)
**Meaning:** A simple method that predicts for a new point by finding the k closest training examples under a distance metric and taking their majority label or average value. It needs no training but is slow on large data without indexing.
**Usage:** "As a baseline, k-NN on the embeddings already gets 85%."
**Related:** classifier, embedding, approximate nearest neighbor (ANN)
**Plain:** k-nearest neighbors guesses an answer for something new by looking at the most similar past examples and going with their answers.
**Simple:** Guessing a house price by checking what the five most similar houses nearby sold for.

### language model (LM)
**Meaning:** A model that assigns probabilities to sequences of tokens, usually by predicting the next token given previous ones. Sampling from it generates text, and modern versions are neural networks, mostly transformers.
**Usage:** "A small language model is enough to autocomplete log queries."
**Related:** large language model (LLM), Next-token prediction (causal language modeling), token
**Plain:** A language model predicts which words are likely to come next in a piece of text. Doing this repeatedly lets it write.
**Simple:** Like a phone keyboard guessing your next word, but far better.

### large language model (LLM)
**Meaning:** A very large neural language model, typically a transformer with billions of parameters, pretrained on huge text corpora to predict tokens and then tuned to follow instructions. It handles many language tasks from a prompt alone.
**Usage:** "The LLM drafts the release notes; we just review them."
**Related:** language model, transformer, prompt, fine-tuning
**Plain:** A large language model is an AI trained on huge amounts of text that can write, answer questions and summarize in everyday language.
**Simple:** Like an assistant who read a giant library and can draft almost any text you describe.

### linear regression
**Meaning:** A model that predicts a continuous value as a weighted sum of input features plus an intercept, usually fitted by minimizing squared error. It is fast, interpretable and a standard baseline.
**Usage:** "Start with linear regression; if it's within 5% of the boosted model, ship the simple one."
**Related:** logistic regression, least squares, regression
**Plain:** Linear regression draws the best straight-line relationship between inputs and a number you want to predict.
**Simple:** Like estimating a taxi fare: a fixed start fee plus a set price per mile.

### logistic regression
**Meaning:** A linear classifier that applies the sigmoid function to a weighted sum of features to output a class probability, trained with cross-entropy loss. It is a fast, interpretable baseline for binary classification.
**Usage:** "Logistic regression gives calibrated probabilities and the coefficients explain themselves."
**Related:** linear regression, classifier, sigmoid, cross-entropy
**Plain:** Logistic regression predicts the chance of a yes-or-no outcome, like whether an email is spam, by weighing several factors.
**Simple:** Like a doctor adding up risk factors to estimate the odds a patient has a cold.

### LSTM (long short-term memory)
**Meaning:** A recurrent neural network cell with input, forget and output gates that control a separate cell state, letting gradients flow across many time steps. It eased the vanishing-gradient problem of plain RNNs and dominated sequence modeling before transformers.
**Usage:** "The old forecasting model is a two-layer LSTM; we're benchmarking a small transformer against it."
**Related:** Recurrent neural network (RNN), Vanishing gradients, Transformer, GRU
**Plain:** A kind of neural network for sequences, like text or sensor readings, that can remember important information over long stretches. Built-in gates decide what to keep, forget or pass on.
**Simple:** Like a note-taker who decides at each sentence what to write down, what to cross out and what to read back.

### machine learning (ML)
**Meaning:** A field of computing where models learn patterns from example data, adjusting parameters to minimize error, instead of following hand-written rules. The trained model then makes predictions or decisions on new data.
**Usage:** "Rules won't scale for fraud this varied, so let's try machine learning on last year's labeled transactions."
**Related:** Supervised learning, Training, Model, Neural network
**Plain:** Teaching computers to find patterns from many examples instead of giving them exact step-by-step rules. Afterwards they use those patterns to make guesses about new things.
**Simple:** Instead of writing rules for spotting spam, you show the computer thousands of spam and normal emails and it learns the difference.

### missing value imputation (imputation)
**Meaning:** Replacing missing entries in a dataset with estimated values, such as the mean, median, most frequent value, or a model-based prediction, so algorithms that cannot handle gaps can train. Poor imputation can bias results or leak information.
**Usage:** "Impute the missing ages with the training-set median, not the full dataset, or we leak test data."
**Related:** Feature engineering, Data cleaning, Data leakage
**Plain:** Filling in blanks in a data table with sensible guesses, like an average, so the data can still be used for learning.
**Simple:** A survey has some blank ages, so you fill each blank with the typical age of the other people.

### multi-head attention
**Meaning:** A transformer layer that runs several attention operations in parallel, each with its own learned query, key and value projections, then concatenates and projects their outputs. Different heads can capture different relationships between tokens.
**Usage:** "Each layer has 32 heads of multi-head attention, so the head dimension is 128."
**Related:** Attention, Query, key, value (QKV), Transformer, Self-attention
**Plain:** A part of modern language models where several small attention units look at the same text at once, each focusing on different connections between words, and their findings are combined.
**Simple:** Several editors read the same sentence, one checking grammar, one names, one tone, then pool their notes.

### multilayer perceptron (MLP, feedforward network)
**Meaning:** A neural network made of stacked fully connected layers with nonlinear activation functions between them, where data flows one way from input to output. MLPs are also the feedforward blocks inside every transformer layer.
**Usage:** "Start with a simple MLP on the tabular features before reaching for anything fancier."
**Related:** Neural network, Activation function (ReLU, GELU), Fully connected layer
**Plain:** The simplest kind of neural network: several layers of number-crunching units, each connected to all units in the next layer, passing information forward from input to answer.
**Simple:** Like an assembly line where each station refines the product a bit more before passing it on.

### multimodal model
**Meaning:** A model that takes in or produces more than one kind of data, such as text, images, audio or video, typically by mapping each modality into a shared embedding space a single network can reason over.
**Usage:** "Switch to the multimodal model so users can paste a screenshot of the error."
**Related:** Embedding (vector), Vision-language model, Large language model (LLM)
**Plain:** An AI model that can work with several kinds of input or output, such as text, pictures and sound, instead of just one.
**Simple:** You show it a photo of your fridge and ask in words what you can cook, and it answers.

### natural language processing (NLP)
**Meaning:** The field of computing that analyzes, understands and generates human language, covering tasks like classification, translation, summarization and question answering. Modern NLP is dominated by pretrained transformer language models.
**Usage:** "It's a classic NLP task: extract the company names and dates from the contracts."
**Related:** Large language model (LLM), Tokenization, Machine learning (ML)
**Plain:** The area of computing that helps computers read, understand and write human language, like translating text or answering questions.
**Simple:** Your phone understanding "remind me to call mum at six" and setting the reminder.

### neural network (artificial neural network)
**Meaning:** A model built from layers of simple units, each computing a weighted sum of its inputs followed by a nonlinear activation. Its weights are learned by gradient descent with backpropagation, letting it approximate complex functions.
**Usage:** "A gradient-boosted tree beat the neural network on this small tabular dataset."
**Related:** Backpropagation, Gradient descent (SGD), Deep learning, Multilayer perceptron (MLP)
**Plain:** A computer model loosely inspired by the brain, made of many small connected units. It learns by slowly adjusting the strength of the connections until its answers improve.
**Simple:** Like tuning thousands of tiny volume knobs, a little at a time, until the output sounds right.

### object detection (bounding box detection)
**Meaning:** A computer vision task that finds each object in an image and outputs its class label plus a bounding box, usually with a confidence score. Common model families include YOLO, DETR and Faster R-CNN.
**Usage:** "Object detection misses small parts at this resolution, so we tile the image first."
**Related:** Image classification, Computer vision, Convolutional neural network (CNN)
**Plain:** Software that looks at a picture, finds the things in it, says what each one is and draws a box around it.
**Simple:** A camera app drawing a box around every face and labeling each one "person".

### one-hot encoding
**Meaning:** Representing a categorical value as a binary vector with one position per category, set to 1 for the matching category and 0 elsewhere. It lets models use categories without implying any order between them.
**Usage:** "One-hot the country column; treating country codes as integers makes no sense."
**Related:** Feature engineering, Categorical feature, Embedding (vector)
**Plain:** Turning a category, like a color, into a row of on/off switches with exactly one switch on, so a computer can use it as numbers.
**Simple:** For red, green, blue: red becomes on-off-off, green off-on-off, blue off-off-on.

### policy (reinforcement learning policy)
**Meaning:** In reinforcement learning, the agent's strategy: a function, often a neural network, that maps an observed state to an action or a probability distribution over actions. Training aims to find a policy that maximizes expected cumulative reward.
**Usage:** "The policy learned to exploit a physics glitch instead of actually walking."
**Related:** Reinforcement learning (RL), Reward function, Agent, Value function
**Plain:** The rulebook a learning agent follows to decide what to do in each situation. Training gradually improves it so the agent earns more rewards.
**Simple:** A chess player's habit of what move to make in each board position, sharpened by every game won or lost.

### positional encoding (position embedding)
**Meaning:** Information added to token embeddings so a transformer, whose attention ignores order, knows where each token sits in the sequence. Variants include fixed sinusoidal encodings, learned position embeddings and rotary embeddings (RoPE).
**Usage:** "Context extension mostly comes down to rescaling the rotary positional encoding."
**Related:** Transformer, Attention, Embedding (vector), RoPE
**Plain:** Extra information given to a language model so it knows the order of the words, since its main mechanism would otherwise treat the text like a jumbled bag of words.
**Simple:** Numbering the pages of a loose stack so anyone can tell which comes first.

### PyTorch
**Meaning:** An open-source deep learning framework for Python built around tensors with GPU acceleration, automatic differentiation and eager execution. It is the most widely used framework for machine learning research and many production models.
**Usage:** "The reference implementation is in PyTorch, so we'll fine-tune there and export afterward."
**Related:** Tensor, Autograd, Neural network, Hugging Face
**Plain:** A free software toolkit, used from the Python programming language, for building and training neural networks quickly on graphics cards.
**Simple:** Like a well-equipped workshop where most AI researchers build and test their models.

### query, key, value (QKV)
**Meaning:** The three learned projections of each token used in attention: a query is compared with every key to produce attention weights, which then mix the corresponding values into the output. Self-attention derives all three from the same sequence.
**Usage:** "We fuse the Q, K and V projections into one matmul to save a kernel launch."
**Related:** Attention, Multi-head attention, KV cache, Transformer
**Plain:** In language models, every word produces three summaries: what it is looking for, what it offers, and the information it carries. Matching the first two decides which information gets combined.
**Simple:** Like a library: your question is the query, book titles are keys, and the books' contents are the values you read.

### random forest
**Meaning:** An ensemble of decision trees, each trained on a bootstrap sample of the data with a random subset of features considered at each split. Predictions are averaged or voted, reducing overfitting compared with a single tree.
**Usage:** "A random forest gives us a solid baseline and feature importances in five minutes."
**Related:** Decision tree, Ensemble, Gradient boosting, Bagging
**Plain:** A prediction method that builds many slightly different decision trees from random parts of the data and lets them vote on the answer.
**Simple:** Asking a hundred people who each saw only part of the evidence, then going with the majority answer.

### recommender system (recommendation engine)
**Meaning:** A system that predicts which items a user will want, using collaborative filtering on past user-item interactions, content features of the items, or both. Modern systems often use learned embeddings with retrieval and ranking stages.
**Usage:** "The recommender keeps suggesting the same bestsellers; we need some diversity in the ranking stage."
**Related:** Collaborative filtering, Embedding (vector), Ranking, Cold start
**Plain:** Software that suggests products, videos or songs you are likely to enjoy, based on what you and similar people liked before.
**Simple:** A streaming site saying "people who watched this also watched" and showing you a list.

### recurrent neural network (RNN)
**Meaning:** A neural network that processes a sequence one step at a time while carrying a hidden state forward, so each output depends on previous inputs. Plain RNNs suffer from vanishing gradients, which LSTM and GRU cells address.
**Usage:** "An RNN can't parallelize over the sequence, which is why training it on long text is so slow."
**Related:** LSTM (long short-term memory), Transformer, Vanishing gradients
**Plain:** A neural network that reads data in order, one piece at a time, keeping a running memory of what it has seen so far.
**Simple:** Reading a story word by word while keeping a mental summary of the plot so far.

### residual connection (skip connection)
**Meaning:** A shortcut that adds a layer's input directly to its output, so the layer only has to learn a correction. It keeps gradients flowing through very deep networks and is a core part of ResNets and transformers.
**Usage:** "Without the residual connections the 48-layer model wouldn't train at all."
**Related:** Neural network, Vanishing gradients, Layer normalization, Transformer
**Plain:** A shortcut in a neural network that passes information past a layer and adds it back afterward, so very deep networks can still learn well.
**Simple:** Editing a draft with tracked changes: you keep the original text and just add corrections on top.

### reward function (reward)
**Meaning:** In reinforcement learning, the function that returns a scalar score after each action or episode, telling the agent how good the outcome was. The agent learns to maximize cumulative reward, so a badly designed reward invites reward hacking.
**Usage:** "The reward only counts distance, so the robot learned to fall forward instead of walk."
**Related:** Reinforcement learning (RL), Policy, Reward hacking, Reward model
**Plain:** The score a learning program gets after doing something, telling it whether that was good or bad. It learns to collect as many points as possible.
**Simple:** Giving a dog a treat each time it sits, so it learns to sit more often.

### scikit-learn (sklearn)
**Meaning:** An open-source Python library for classical machine learning, offering a consistent fit and predict interface for classification, regression, clustering, preprocessing, pipelines and model evaluation. It is the standard tool for non-deep-learning ML.
**Usage:** "Wrap the scaler and the model in a scikit-learn Pipeline so cross-validation stays leak-free."
**Related:** Machine learning (ML), Random forest, Cross-validation, PyTorch
**Plain:** A free toolkit for the Python programming language with ready-made methods for common prediction and data-sorting tasks.
**Simple:** Like a well-stocked kitchen of standard tools: you pick a recipe and it works the same way every time.

### sigmoid (logistic function)
**Meaning:** The S-shaped function 1/(1+e^-x) that squashes any real number into the range 0 to 1. It turns scores into probabilities for binary classification and appears in gates, but saturates and causes vanishing gradients in deep networks.
**Usage:** "Put a sigmoid on the final logit and train with binary cross-entropy."
**Related:** Activation function (ReLU, GELU), Logistic regression, Softmax, Vanishing gradients
**Plain:** A math formula that turns any number into a value between 0 and 1, often used to express how likely something is.
**Simple:** Like a dimmer that smoothly goes from fully off to fully on, never beyond either end.

### tensor (multidimensional array)
**Meaning:** In machine learning frameworks, a multidimensional array of numbers with a shape, data type and device, such as a GPU. Tensors hold inputs, weights and activations, and frameworks track operations on them for automatic differentiation.
**Usage:** "The tensor is 32 by 512 by 768: batch, sequence, hidden."
**Related:** PyTorch, Shape mismatch, Autograd, GPU
**Plain:** A grid of numbers that can have many dimensions, like a list, a table or a stack of tables. AI software stores all its data and learned values this way.
**Simple:** A single number, a row of numbers, a spreadsheet, a stack of spreadsheets: each is a tensor with more dimensions.

### weights and biases (model weights)
**Meaning:** The learned numeric parameters of a model: weights scale the inputs to each unit and biases shift the result. Training adjusts them to reduce loss, and the saved set of values is what people mean by the model's weights.
**Usage:** "The weights are 14 GB in fp16, so they won't fit on that GPU without quantization."
**Related:** Neural network, Checkpoint, Gradient descent (SGD), Parameter count
**Plain:** The numbers inside an AI model that it adjusts while learning. Together they store everything the model has learned.
**Simple:** Like the settings on a sound mixer, tweaked during practice until the band sounds right, then saved.
