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
