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

### autoencoder
**Meaning:** A neural network trained to reconstruct its input after compressing it through a narrow bottleneck, so the encoder learns a compact latent representation. Used for compression, denoising, anomaly detection and as a basis for VAEs.
**Usage:** "Flag transactions the autoencoder reconstructs badly; those are our anomalies."
**Related:** VAE (variational autoencoder), Latent space, Dimensionality reduction (PCA)
**Plain:** An AI model that learns to squeeze data into a short summary and then rebuild the original from that summary.
**Simple:** Like describing a face in ten words so well that a sketch artist can redraw it from your description.

### autoregressive model
**Meaning:** A model that generates a sequence one element at a time, each step conditioned on all previously generated elements, factorizing the joint probability as a product of conditionals. GPT-style LLMs are autoregressive over tokens.
**Usage:** "It's autoregressive, so latency grows with output length; streaming hides some of it."
**Related:** Next-token prediction (causal language modeling), causal mask (causal attention), KV cache
**Plain:** A model that builds its output piece by piece, each new piece chosen based on everything it has produced so far.
**Simple:** Like writing a story one word at a time, always rereading what you've written to choose the next word.

### Bayes' theorem (Bayesian inference)
**Meaning:** The rule P(A|B) = P(B|A)P(A)/P(B), used to update a prior belief into a posterior after seeing evidence. Bayesian inference applies it to model parameters, giving distributions with uncertainty instead of single estimates.
**Usage:** "With a 1% base rate, Bayes says most of those positive flags are still false alarms."
**Related:** probability distribution, Naive Bayes, maximum likelihood estimation (MLE), Bayesian optimization
**Plain:** A rule for updating how likely you think something is when new evidence arrives, starting from what you believed before.
**Simple:** Like thinking rain is unlikely, then seeing dark clouds and raising your guess, without forgetting it rarely rains here.

### BERT (bidirectional encoder representations from transformers)
**Meaning:** An encoder-only transformer pretrained with masked language modeling, reading context on both sides of each token. BERT-style models remain common for classification, named entity recognition and embeddings.
**Usage:** "A fine-tuned BERT classifier is cheaper and just as accurate as calling an LLM for this."
**Related:** Masked language modeling (MLM), Transformer, encoder-only / decoder-only model
**Plain:** An influential AI language model that understands text by reading words on both sides of each word at once. It is good at sorting and tagging text.
**Simple:** Like filling in a blank in a sentence by reading both what comes before and what comes after it.

### categorical encoding (label encoding, target encoding)
**Meaning:** Converting categorical features into numbers a model can use: one-hot encoding creates a column per category, label encoding assigns integers, and target encoding replaces categories with outcome statistics, which needs care to avoid leakage.
**Usage:** "Target-encode the zip code with out-of-fold means, or the model will just memorize the labels."
**Related:** one-hot encoding, Feature, feature vector
**Plain:** Turning word-like categories, such as colors or cities, into numbers that a prediction model can work with.
**Simple:** Like giving each city on a delivery list a number code, so a sorting machine can handle them.

### causal mask (causal attention)
**Meaning:** An attention mask that blocks each position from attending to later positions, so a token's representation depends only on earlier tokens. It lets decoder-only models train on all positions in parallel while staying autoregressive.
**Usage:** "The model was cheating during training because we forgot the causal mask."
**Related:** Attention mask, autoregressive model, Self-attention
**Plain:** A rule inside a language model that stops each word from peeking at words that come after it, so it learns to predict only from the past.
**Simple:** Like covering the rest of a page with a card while reading, so you can't see the ending in advance.

### computational graph
**Meaning:** A directed graph whose nodes are operations and whose edges carry tensors, representing a model's computation. Frameworks use it for automatic differentiation by backpropagation and for compilation and optimization.
**Usage:** "Detach that tensor, or the whole history stays in the computational graph and leaks memory."
**Related:** Backpropagation (backprop), torch.compile (graph compilation), JAX
**Plain:** A map of every math step a model performs and how results flow from one to the next, which lets software work backward to learn.
**Simple:** Like a recipe flowchart showing which ingredients feed each step, so you can trace why a cake came out salty.

### cross-attention
**Meaning:** Attention in which queries come from one sequence and keys and values from another, letting one stream read from another, such as a decoder attending to encoder outputs or an image generator attending to text embeddings.
**Usage:** "The text prompt conditions the U-Net through cross-attention layers."
**Related:** Self-attention, encoder-decoder (seq2seq), multi-head attention
**Plain:** A step inside an AI model where one kind of information, like a picture being drawn, looks things up in another, like the text prompt.
**Simple:** Like a translator glancing back at the original sentence while writing each word of the translation.

### curse of dimensionality
**Meaning:** The set of problems that appear as the number of features grows: data becomes sparse, the volume to cover explodes, and distances between points become nearly equal, weakening distance-based methods and requiring far more data.
**Usage:** "k-NN on 2,000 raw features fails because of the curse of dimensionality; reduce dimensions first."
**Related:** Dimensionality reduction (PCA), k-nearest neighbors (k-NN), feature vector
**Plain:** As you describe things with more and more measurements, the data gets spread so thin that finding patterns or similar items becomes very hard.
**Simple:** Like friends easily meeting on a single street, but almost never bumping into each other in a huge multistory city.

### embedding layer (embedding table)
**Meaning:** A trainable matrix with one row per vocabulary item that maps integer token or category IDs to dense vectors by row lookup. It is the first layer of language models and is often tied to the output layer.
**Usage:** "Adding new tokens means resizing the embedding layer and training those rows."
**Related:** Embedding (vector), Tokenizer, Embedding dimension
**Plain:** The first part of a language model that turns each word's ID number into a list of numbers capturing its meaning.
**Simple:** Like a codebook where looking up word number 512 gives you its full description card.

### encoder-only / decoder-only model
**Meaning:** The two main single-stack transformer designs: encoder-only models such as BERT attend bidirectionally and suit classification and embeddings, while decoder-only models such as GPT use causal attention and generate text. Encoder-decoder models combine both.
**Usage:** "For reranking use an encoder-only model; for generation it has to be decoder-only."
**Related:** Transformer, encoder-decoder (seq2seq), BERT (bidirectional encoder representations from transformers), causal mask (causal attention)
**Plain:** Two main kinds of language model: one reads whole texts to understand or sort them, the other writes new text word by word.
**Simple:** Like the difference between a careful reader grading essays and a writer composing a new essay.

### exploration vs exploitation
**Meaning:** The tradeoff in reinforcement learning, bandits and recommendation between trying uncertain actions to learn more and choosing the action currently believed best to collect reward. Strategies include epsilon-greedy, UCB and Thompson sampling.
**Usage:** "Keep 5% exploration in the ranker or it will never learn whether new items are good."
**Related:** multi-armed bandit (contextual bandit), Reinforcement learning (RL)
**Plain:** The choice between trying something new to learn about it and sticking with what you already know works well.
**Simple:** Like choosing between your favorite restaurant and a new one that might be better or worse.

### feature vector
**Meaning:** A fixed-length array of numbers describing one example, with one entry per feature, that a model takes as input. Raw data is turned into feature vectors by feature engineering or learned encoders.
**Usage:** "Each session becomes a 128-dimensional feature vector before it hits the classifier."
**Related:** Feature, Embedding (vector), categorical encoding (label encoding, target encoding)
**Plain:** A list of numbers that describes one item, such as a house's size, age and rooms, in a form a model can read.
**Simple:** Like a form card for a house: 3 bedrooms, 120 square meters, built 1990, all as numbers.

### GPT (generative pre-trained transformer)
**Meaning:** A family of decoder-only transformer models pretrained on large text corpora with next-token prediction and then fine-tuned to follow instructions. The term is also used loosely for any such LLM.
**Usage:** "Under the hood it's a GPT-style decoder; the chat behavior comes from fine-tuning."
**Related:** large language model (LLM), Next-token prediction (causal language modeling), encoder-only / decoder-only model
**Plain:** A kind of AI language model that learns by reading huge amounts of text and predicting the next word, then is trained to follow instructions.
**Simple:** Like someone who has read a huge library and can continue any sentence you start in a natural way.

### GRU (gated recurrent unit)
**Meaning:** A recurrent neural network cell with update and reset gates that control how much past hidden state to keep, addressing vanishing gradients like an LSTM but with fewer parameters and no separate cell state.
**Usage:** "A small GRU was plenty for the sensor sequences and trains faster than the LSTM."
**Related:** recurrent neural network (RNN), LSTM (long short-term memory), hidden state (hidden size, d_model)
**Plain:** A building block for AI models that read sequences, like text or sensor data, deciding at each step what to remember and what to forget.
**Simple:** Like a note-taker in a long meeting deciding which old notes to keep and which to cross out.

### hidden layer
**Meaning:** Any layer of a neural network between the input and output layers, whose activations are internal learned representations. The number and width of hidden layers set the model's depth and capacity.
**Usage:** "Add a second hidden layer before you go wider; the model is underfitting."
**Related:** multilayer perceptron (MLP, feedforward network), Neuron (unit), Activation function (ReLU, GELU)
**Plain:** A middle stage inside an AI model, between where data goes in and where the answer comes out, where the model works things out.
**Simple:** Like the kitchen of a restaurant: diners see orders go in and dishes come out, but not the steps in between.

### hidden state (hidden size, d_model)
**Meaning:** The internal vector a network keeps for each position or time step; in RNNs it carries memory across steps, in transformers it is each token's representation passing through layers. Its length is the hidden size, d_model.
**Usage:** "The probe reads the hidden state at layer 20 of the final token."
**Related:** hidden layer, recurrent neural network (RNN), Embedding dimension
**Plain:** The model's private working notes for each word or step, a list of numbers it updates as it processes the input.
**Simple:** Like a scratchpad a reader updates after every sentence, summarizing what the story means so far.

### validation set (dev set, hold-out set)
**Meaning:** Data held out from training and used to tune hyperparameters, select checkpoints and decide early stopping. It is separate from the test set, which is used only for the final unbiased estimate.
**Usage:** "Pick the checkpoint on the validation set; don't touch the test set until the report."
**Related:** Test set (evaluation set), Cross-validation (k-fold CV), Overfitting
**Plain:** A portion of example data kept aside during training to check how well the model does on things it hasn't learned from, while still adjusting it.
**Simple:** Like practice exams a student uses to decide how to study, kept separate from the real final exam.

### hypothesis testing (p-value)
**Meaning:** A statistical procedure that asks whether observed data are unlikely under a null hypothesis of no effect. The p-value is the probability of a result at least this extreme if the null were true; small values suggest a real effect.
**Usage:** "The lift looks good but p is 0.2; we need more traffic before calling it."
**Related:** statistical significance, confidence interval, A/B test (online experiment)
**Plain:** A method for checking whether a result could easily have happened by chance. The p-value says how often results this extreme would appear if nothing real were going on.
**Simple:** Like flipping a coin 10 times and getting 9 heads, then asking how often a fair coin would do that.

### image segmentation (semantic, instance)
**Meaning:** Labeling an image at pixel level: semantic segmentation assigns a class to every pixel, instance segmentation separates individual objects of the same class, and panoptic segmentation combines both.
**Usage:** "Bounding boxes aren't enough for the robot; we need instance segmentation masks for each part."
**Related:** object detection (bounding box detection), U-Net, Segment Anything (SAM), intersection over union (IoU, Jaccard index)
**Plain:** Having a computer color every pixel of a photo by what it belongs to, such as road, car or person, sometimes telling each car apart.
**Simple:** Like a coloring book where every part of a street photo is filled in: cars red, road gray, people blue.

### intersection over union (IoU, Jaccard index)
**Meaning:** A measure of overlap between a predicted and a true box or mask: the area of their intersection divided by the area of their union, from 0 to 1. Detection metrics count a prediction as correct above a threshold such as 0.5.
**Usage:** "The boxes are in the right place but loose; IoU is only 0.6."
**Related:** mean average precision (mAP), non-maximum suppression (NMS), object detection (bounding box detection)
**Plain:** A score from 0 to 1 for how much a guessed area overlaps the true area of an object in an image.
**Simple:** Like laying two paper cutouts on top of each other and measuring how much they overlap compared with their combined area.

### JAX
**Meaning:** A Python library offering a NumPy-like API with composable function transformations: automatic differentiation (grad), just-in-time compilation with XLA (jit), automatic vectorization (vmap) and parallelism. Widely used for large-scale research on TPUs and GPUs.
**Usage:** "Write the loss in JAX, vmap it over the batch and jit the whole step."
**Related:** NumPy (ndarray), PyTorch, TPU (tensor processing unit), computational graph
**Plain:** A popular programming toolkit for the math behind AI, which can automatically work out how to improve models and run them fast on special chips.
**Simple:** Like a calculator that not only computes a formula but also tells you which knob to turn to improve the answer.

### knowledge cutoff (training cutoff)
**Meaning:** The date after which a model's training data contains little or no information, so it lacks knowledge of later events unless given it through retrieval, tools or the prompt.
**Usage:** "The model doesn't know about that library release; it's past the knowledge cutoff, so pass the docs in context."
**Related:** Pretraining corpus, Retrieval-augmented generation (RAG), large language model (LLM)
**Plain:** The date when an AI model's learning material ends. It doesn't know about events after that unless someone tells it.
**Simple:** Like someone back from a year at a remote research station who hasn't heard the latest news.

### local minimum
**Meaning:** A point where the loss is lower than all nearby points but not the lowest overall; a saddle point has zero gradient but curves down in some directions. In large networks saddle points and flat regions slow training more than bad local minima.
**Usage:** "Loss plateaued for 2k steps; probably a saddle point or flat region, not a bad local minimum."
**Related:** Gradient descent (SGD), momentum (optimizer momentum), Learning rate
**Plain:** A spot where a model's error is lower than anything nearby, but not the lowest possible, so training can get stuck there.
**Simple:** Like a hiker in fog who reaches the bottom of a small dip and thinks it's the valley floor.

### Markov decision process (MDP)
**Meaning:** The formal model of a reinforcement learning problem: states, actions, transition probabilities, rewards and a discount factor, where the next state depends only on the current state and action. Policies are optimized to maximize expected return.
**Usage:** "Frame the inventory problem as an MDP: stock level is the state, the order size is the action."
**Related:** Reinforcement learning (RL), reward function (reward), policy gradient (REINFORCE, actor-critic), Q-learning (DQN)
**Plain:** A way of describing a decision problem as situations, choices, rewards and chances of what happens next, where only the current situation matters.
**Simple:** Like a board game where your next move depends only on the current board, not how you got there.

### maximum likelihood estimation (MLE)
**Meaning:** Choosing model parameters that make the observed data most probable under the model, usually by minimizing negative log-likelihood. Cross-entropy training of classifiers and language models is maximum likelihood estimation.
**Usage:** "Training with cross-entropy is just MLE on next tokens."
**Related:** Cross-entropy loss (log loss), probability distribution, Bayes' theorem (Bayesian inference)
**Plain:** Picking the settings for a model that make the data you actually saw look as likely as possible.
**Simple:** Like guessing a coin's bias as 70% heads after seeing 7 heads in 10 flips, since that fits best.

### mean absolute error (MAE)
**Meaning:** A regression metric equal to the average of absolute differences between predictions and true values, in the target's units. It is less sensitive to outliers than mean squared error.
**Usage:** "MAE is 2.1 days on delivery time, so most estimates are off by about two days."
**Related:** Mean squared error (MSE), R-squared (coefficient of determination), Regression
**Plain:** The average amount by which predictions miss the real values, ignoring whether they were too high or too low.
**Simple:** Like averaging how many minutes late or early each bus was, regardless of which.

### momentum (optimizer momentum)
**Meaning:** An optimization technique that adds a fraction of the previous update to the current gradient step, building velocity in consistent directions and damping oscillation. It speeds up gradient descent and is part of Adam.
**Usage:** "SGD with 0.9 momentum converged; plain SGD just bounced across the valley."
**Related:** Gradient descent (SGD), Adam optimizer (Adam, AdamW), Learning rate
**Plain:** A trick for training models where each step keeps some of the previous step's direction, so learning moves faster and smoother.
**Simple:** Like a ball rolling downhill that keeps its speed over small bumps instead of stopping at each one.

### multi-armed bandit (contextual bandit)
**Meaning:** A sequential decision problem where an agent repeatedly picks one of several options with unknown payoffs and learns from rewards, balancing exploration and exploitation. Contextual bandits use features of each request; used for ad, ranking and experiment allocation.
**Usage:** "Use a bandit instead of a fixed A/B split so traffic shifts to the winning headline early."
**Related:** exploration vs exploitation, A/B test (online experiment), Reinforcement learning (RL)
**Plain:** A method for repeatedly choosing between options with unknown payoffs, learning as you go and steering toward the best one.
**Simple:** Like trying several slot machines and gradually playing more on the one that seems to pay out most.

### n-gram
**Meaning:** A contiguous sequence of n items, usually words, characters or tokens, from text: bigrams for n=2, trigrams for n=3. N-gram counts power classic language models, text features, metrics like BLEU and deduplication.
**Usage:** "Dedup the corpus with 13-gram overlap against the benchmark to catch contamination."
**Related:** BLEU / ROUGE (n-gram overlap metrics), Tokenizer, language model (LM)
**Plain:** A short run of words or letters taken in order from text, such as two-word or three-word chunks.
**Simple:** Like "New York City": three words in a row counted together as one three-word piece.

### Naive Bayes
**Meaning:** A probabilistic classifier that applies Bayes' theorem while assuming features are independent given the class. Despite that simplification it trains fast and works well as a text-classification baseline, such as spam filtering.
**Usage:** "Start with a Naive Bayes baseline on the tickets before anyone fine-tunes a transformer."
**Related:** Bayes' theorem (Bayesian inference), Classification, Baseline
**Plain:** A simple, fast way for a computer to sort items into categories by adding up how strongly each clue points to each category.
**Simple:** Like a spam filter noting that "free", "winner" and "prize" each make an email more likely to be junk.

### named entity recognition (NER)
**Meaning:** An NLP task that finds spans of text naming entities and labels their types, such as person, organization, location, date or product. Used for information extraction, redaction and search indexing.
**Usage:** "Run NER over the tickets first so we can redact names and account numbers."
**Related:** natural language processing (NLP), BERT (bidirectional encoder representations from transformers), Tokenizer
**Plain:** Having a computer pick out names of people, companies, places and dates in text and label what each one is.
**Simple:** Like highlighting a news story with a yellow pen for people, green for places and blue for companies.

### non-maximum suppression (NMS)
**Meaning:** A post-processing step in object detection that keeps the highest-scoring box and drops other boxes overlapping it above an IoU threshold, repeating until none remain, so each object gets one detection.
**Usage:** "We get three boxes per car; lower the NMS IoU threshold."
**Related:** object detection (bounding box detection), intersection over union (IoU, Jaccard index), mean average precision (mAP)
**Plain:** A cleanup step that removes duplicate boxes drawn around the same object in an image, keeping only the most confident one.
**Simple:** Like several people circling the same face in a photo, and keeping only the circle from whoever is surest.

### normal distribution (Gaussian distribution)
**Meaning:** The symmetric bell-shaped probability distribution set by its mean and standard deviation, with about 68% of values within one standard deviation. Sums of many independent effects tend toward it, which is why many methods assume it.
**Usage:** "Initialize the weights from a normal distribution with standard deviation 0.02."
**Related:** probability distribution, confidence interval, hypothesis testing (p-value)
**Plain:** A common pattern where most values cluster around the average and fewer appear the further you go from it, forming a bell-shaped curve.
**Simple:** Like adult heights: most people are near average, and very short or very tall people are rare.

### policy gradient (REINFORCE, actor-critic)
**Meaning:** Reinforcement learning methods that directly adjust a policy's parameters in the direction that increases expected reward, estimated from sampled episodes. REINFORCE uses raw returns; actor-critic methods add a learned value function to reduce variance. PPO is a popular variant.
**Usage:** "We switched from REINFORCE to an actor-critic setup because the gradients were too noisy."
**Related:** Reinforcement learning (RL), Q-learning (DQN), Markov decision process (MDP), RLHF (reinforcement learning from human feedback)
**Plain:** A way of teaching a learning system by making the choices that led to good results more likely next time.
**Simple:** Like a basketball player shooting more often from spots where they scored, while a coach helps judge which shots were good.

### pooling (max pooling, average pooling)
**Meaning:** A downsampling operation that summarizes small windows of a feature map by their maximum or average, reducing spatial size and adding some translation invariance. Global pooling collapses a whole map or sequence into one vector.
**Usage:** "Mean-pool the token vectors to get one sentence embedding."
**Related:** convolutional neural network (CNN, ConvNet), convolutional layer (convolution, kernel, stride), Embedding (vector)
**Plain:** Shrinking a grid of numbers by replacing each small patch with its biggest value or its average, keeping the gist with less detail.
**Simple:** Like shrinking a photo by turning each 2x2 block of pixels into one pixel of the strongest color.

### precision-recall curve (PR-AUC)
**Meaning:** A plot of precision against recall across classification thresholds; the area under it, PR-AUC or average precision, summarizes performance. It is more informative than ROC-AUC when the positive class is rare.
**Usage:** "With 0.1% fraud, ROC-AUC looks great; check the PR curve before you celebrate."
**Related:** Precision, Recall (sensitivity), ROC-AUC, mean average precision (mAP)
**Plain:** A chart showing the tradeoff between being accurate when you flag something and catching all the cases, as you change how strict the system is.
**Simple:** Like a fishing net: finer mesh catches more fish but also more junk, coarser mesh misses fish but brings less junk.

### probability distribution
**Meaning:** A function giving the probability of each possible outcome of a random variable, as a mass function for discrete values or a density for continuous ones. Classifiers and language models output distributions over classes or tokens.
**Usage:** "The model's output is a probability distribution over the vocabulary; sampling picks from it."
**Related:** Softmax, normal distribution (Gaussian distribution), Sampling
**Plain:** A description of all the possible results of something uncertain and how likely each one is.
**Simple:** Like a weather forecast listing 60% sun, 30% cloud and 10% rain for tomorrow.

### Q-learning (DQN)
**Meaning:** A value-based reinforcement learning algorithm that learns Q-values, the expected return of taking an action in a state, from the Bellman update, and acts greedily on them. DQN approximates Q with a neural network using replay buffers and target networks.
**Usage:** "The DQN learned the game but needed a replay buffer and a frozen target network to stay stable."
**Related:** Reinforcement learning (RL), Markov decision process (MDP), policy gradient (REINFORCE, actor-critic)
**Plain:** A way for a learning system to score how good each possible action is in each situation, then pick the highest-scoring one.
**Simple:** Like keeping a notebook rating each move in each game position, updating ratings after every game you play.

### R-squared (coefficient of determination)
**Meaning:** A regression metric for the share of variance in the target that the model explains: 1 is a perfect fit, 0 matches always predicting the mean, and negative values are worse than that.
**Usage:** "R-squared is 0.85 on validation, but check the residuals for the high-price homes."
**Related:** linear regression, mean absolute error (MAE), Mean squared error (MSE)
**Plain:** A score showing how much of the ups and downs in real values a prediction model accounts for, where 1 means a perfect match.
**Simple:** Like a weather model that explains 85% of why temperatures change day to day, with the rest left unexplained.

### RMSE (root mean squared error)
**Meaning:** The square root of the mean squared error between predictions and true values. It is expressed in the same units as the target and penalizes large errors more heavily than mean absolute error.
**Usage:** "RMSE dropped from 14 to 9 dollars, so the price model is off by about nine dollars on a typical prediction."
**Related:** Mean squared error (MSE), Loss function, Regression
**Plain:** A score for how far a model's number guesses are from the real numbers, in the same units as the answer. Big misses count extra.
**Simple:** A weather model with an RMSE of 2 degrees is usually about two degrees off, and badly wrong days count extra.

### selection bias (sampling bias)
**Meaning:** A distortion that occurs when the data collected is not representative of the population the model or analysis will be applied to. Models trained on such data learn patterns that fail on the people or cases left out.
**Usage:** "Our training set only has users who finished onboarding, so there is selection bias against everyone who churned early."
**Related:** Distribution shift, Class imbalance, Bias evaluation
**Plain:** The data was gathered in a way that leaves some groups out or overcounts others. Conclusions drawn from it then do not hold for everyone.
**Simple:** Asking only gym members how often people exercise will make the whole town look much fitter than it is.

### sentiment analysis (opinion mining)
**Meaning:** An NLP task that classifies text by the emotion or attitude it expresses, usually positive, negative or neutral, sometimes per aspect or on a score scale. It is used on reviews, support tickets and social posts.
**Usage:** "Run sentiment analysis on the app store reviews and flag anything negative that mentions login."
**Related:** Text classification, Natural language processing (NLP), Fine-tuning
**Plain:** Software reads a piece of writing and decides whether it sounds happy, unhappy or neutral. Companies use it to sort reviews and complaints.
**Simple:** A program reads a thousand restaurant reviews and sorts them into thumbs up and thumbs down piles.

### shape (tensor shape)
**Meaning:** The tuple of dimension sizes of a tensor, such as (batch, sequence, hidden). Operations require compatible shapes, so shape mismatches and silent broadcasting are among the most common bugs in deep learning code.
**Usage:** "It crashed on the matmul: the input shape is (32, 512) but the layer expects 768 features."
**Related:** tensor (multidimensional array), Broadcasting, Embedding dimension
**Plain:** The size of a block of numbers along each of its directions, like rows and columns. Steps only fit together when these sizes line up.
**Simple:** A tray of eggs that is 6 by 5 has shape (6, 5). A lid made for a 6 by 4 tray will not fit.

### standard deviation (SD, σ)
**Meaning:** A measure of how spread out values are around their mean, equal to the square root of the variance. It is in the data's own units and underlies z-scores, error bars and feature scaling.
**Usage:** "Latency has a mean of 80 ms but a standard deviation of 60, so the average hides a lot of slow requests."
**Related:** Standardization, Outlier, Covariance
**Plain:** A number that says how much values usually differ from their average. A small number means they are close together, a large one means widely scattered.
**Simple:** Two classes average 70 on a test. In one everyone scored 68 to 72; in the other scores ranged from 30 to 100.

### standardization (z-score scaling)
**Meaning:** Rescaling each feature by subtracting its mean and dividing by its standard deviation, giving zero mean and unit variance. Statistics must be computed on the training set only and reused at inference to avoid leakage.
**Usage:** "Fit the scaler on train only, then apply the same standardization to validation and prod inputs."
**Related:** Normalization, Feature engineering, Data leakage
**Plain:** Converting numbers so each column is centered on zero and measured in a common unit of spread. This stops big-number columns from dominating small ones.
**Simple:** Comparing a height in centimeters with a salary in dollars is easier once both say how unusual a value is.

### support vector machine (SVM)
**Meaning:** A supervised model that finds the decision boundary with the largest margin between classes, defined by the nearest training points (support vectors). With a kernel it can learn non-linear boundaries.
**Usage:** "For a few thousand rows of tabular data an SVM with an RBF kernel is still a solid baseline."
**Related:** Kernel trick, Logistic regression, Classification
**Plain:** A classic method that separates two groups of examples by drawing the widest possible gap between them. New items are labeled by which side they fall on.
**Simple:** Laying a ruler between red and blue marbles on a table, positioned so it stays as far from both colors as possible.

### t-SNE / UMAP
**Meaning:** Non-linear dimensionality reduction techniques that project high-dimensional data, such as embeddings, into 2D or 3D while preserving local neighborhoods. They are used for visualization; distances between far-apart clusters are not reliable.
**Usage:** "Plot the embeddings with UMAP, and do not read anything into how far apart the clusters are."
**Related:** Dimensionality reduction (PCA), Embedding (vector), Clustering (k-means)
**Plain:** Methods that squash data with very many measurements into a flat picture, keeping similar items near each other. They help people see groups in the data.
**Simple:** Turning a huge library catalog into a map where books on similar topics sit close together as islands.

### TensorFlow (Keras)
**Meaning:** An open-source machine learning framework for building, training and deploying neural networks, with Keras as its high-level model-building API. It is known for production tooling such as TensorFlow Serving and TensorFlow Lite (now LiteRT).
**Usage:** "The legacy model is a Keras SavedModel, so we serve it with TensorFlow Serving instead of porting it to PyTorch."
**Related:** PyTorch, Neural network, Model serving
**Plain:** A free toolkit for creating and running AI models. Keras is its simpler layer that lets you build a model from ready-made pieces.
**Simple:** Like a kitchen with both pro equipment and a simple recipe card system, so beginners and chefs can cook there.

### text classification
**Meaning:** Assigning one or more predefined labels to a piece of text, such as topic, intent, language or spam. It is done with classic models over word features, fine-tuned encoders or prompted LLMs.
**Usage:** "Intent routing is just text classification over the first message, so a small fine-tuned encoder is enough."
**Related:** Sentiment analysis, Fine-tuning, Bag of words
**Plain:** Software reads a text and puts it into one of several categories, such as spam or not spam, or which department should handle it.
**Simple:** A mailroom worker who reads each letter and drops it into the bills, ads or personal tray.

### time series forecasting
**Meaning:** Predicting future values of a sequence ordered in time, such as demand or traffic, from its past values and related signals. Models must handle trend and seasonality, and validation must split by time to avoid leakage.
**Usage:** "Do not shuffle before the split; the forecasting backtest has to train on the past and test on later weeks."
**Related:** ARIMA, Seasonality, Data leakage
**Plain:** Using past numbers recorded over time to predict what comes next, like next week's sales. It accounts for trends and repeating patterns.
**Simple:** Looking at how busy a cafe was every Monday this year to guess how many staff next Monday needs.

### vision transformer (ViT)
**Meaning:** A transformer architecture for images that splits an image into fixed-size patches, embeds each patch as a token and processes them with self-attention. It is the backbone of most modern image encoders.
**Usage:** "Swap the CNN backbone for a ViT pretrained on the larger dataset and fine-tune at 224 pixels."
**Related:** Transformer, convolutional neural network (CNN, ConvNet), CLIP
**Plain:** An image model that cuts a picture into small squares and treats them like words in a sentence, letting every square compare itself with every other.
**Simple:** Cutting a photo into a grid of tiles and having each tile look at all the others to work out the scene.

### vision-language model (VLM)
**Meaning:** A model that takes images and text as input and produces text, typically by feeding a vision encoder's outputs into a language model. It handles captioning, visual question answering, OCR-like reading and screenshot understanding.
**Usage:** "The VLM can read the chart in the screenshot, so we do not need a separate OCR step."
**Related:** Vision transformer (ViT), CLIP, Multimodal RAG
**Plain:** An AI model that can look at pictures and talk about them, answering questions about what an image or screenshot shows.
**Simple:** You send a photo of your fridge and ask what you can cook, and it lists dishes from what it sees.

### word embedding (word2vec, GloVe)
**Meaning:** A dense vector for each word, learned so that words used in similar contexts get similar vectors. Classic methods give one static vector per word, unlike contextual embeddings from transformers.
**Usage:** "word2vec features are fine for the baseline, but they cannot tell bank the river from bank the lender."
**Related:** Embedding (vector), Cosine similarity, Bag of words
**Plain:** Each word gets a list of numbers learned from how it is used, so words with related meanings end up with similar numbers.
**Simple:** On a map of words, cat sits near dog and kitten, while invoice sits far away next to receipt.

### YOLO (You Only Look Once)
**Meaning:** A family of single-stage object detection models that predict bounding boxes and classes in one forward pass over the image. They trade a little accuracy for real-time speed and are widely used on video and edge devices.
**Usage:** "A small YOLO model runs at 60 fps on the edge box, which is enough for counting people at the door."
**Related:** Object detection, convolutional neural network (CNN, ConvNet), Computer vision (CV)
**Plain:** A fast kind of image model that looks at a picture once and draws boxes around the objects it finds, labeling each one.
**Simple:** A security camera that instantly draws a box around every car and person in each frame as they pass.

### ARIMA (autoregressive integrated moving average)
**Meaning:** A classical statistical model for time series that predicts values from past values (autoregressive), past forecast errors (moving average) and differencing to remove trend (integrated). SARIMA adds seasonal terms.
**Usage:** "Before training a neural forecaster, check whether a plain ARIMA already beats it on the backtest."
**Related:** Time series forecasting, Seasonality, Regression
**Plain:** A traditional formula for predicting the next value in a series using recent values and recent mistakes, after removing the overall trend.
**Simple:** Guessing tomorrow's temperature from the last few days and how wrong yesterday's guess was.

### AutoML (automated machine learning)
**Meaning:** Tools that automate model selection, feature preprocessing and hyperparameter tuning by searching over candidate pipelines against a validation metric. They give strong baselines quickly but can hide leakage and cost a lot of compute.
**Usage:** "Let AutoML run overnight on the churn data so we know what a decent baseline looks like."
**Related:** Hyperparameter tuning, Cross-validation, Model selection
**Plain:** Software that tries many different AI model setups automatically and picks the one that scores best, so people do not tune each by hand.
**Simple:** Like a robot chef that tries hundreds of recipe tweaks overnight and serves you the best-tasting version.

### bag of words (BoW)
**Meaning:** A text representation that counts how often each vocabulary word appears in a document, ignoring word order. It is simple and fast, and feeds classic classifiers and keyword search.
**Usage:** "A bag of words with logistic regression got 90 percent, so the transformer has to beat that to be worth it."
**Related:** TF-IDF, Text classification, Stop words
**Plain:** Describing a text only by which words it contains and how often, without caring about their order.
**Simple:** Tipping a sentence's words into a bag and counting them: dog bites man and man bites dog look the same.

### few-shot learning (FSL)
**Meaning:** Training or adapting a model to perform a new task from only a handful of labeled examples, often by meta-learning across many small tasks so it learns how to learn. Distinct from few-shot prompting, which uses examples in the prompt without training.
**Usage:** "We only have five labeled photos per new product, so this has to be a few-shot learning setup."
**Related:** Few-shot prompting, Transfer learning, Fine-tuning
**Plain:** Teaching a model a new task from just a few examples, usually because it has already practiced picking up new tasks quickly.
**Simple:** Someone who has learned many card games can play a new one after watching just two rounds.

### hierarchical clustering (agglomerative clustering)
**Meaning:** Clustering that builds a tree of nested groups, usually by repeatedly merging the two closest clusters. The tree (dendrogram) can be cut at any level, so the number of clusters need not be fixed upfront.
**Usage:** "Run hierarchical clustering on the error messages and cut the dendrogram where the groups still make sense."
**Related:** Clustering (k-means), Unsupervised learning, Euclidean distance
**Plain:** Grouping items step by step by repeatedly joining the most similar ones, producing a family tree of groups you can split at any level.
**Simple:** Sorting photos by pairing near-identical shots, then grouping pairs into events, then events into trips.

### kernel trick
**Meaning:** A technique that lets algorithms which only need dot products, such as SVMs, work in a high-dimensional feature space by computing a kernel function on the original inputs instead. This yields non-linear models without building the features explicitly.
**Usage:** "The data is not linearly separable, but the kernel trick with an RBF kernel handles it without new features."
**Related:** Support vector machine (SVM), Dot product (inner product), Feature engineering
**Plain:** A shortcut that lets a simple method draw curved dividing lines by measuring similarity in a clever way, without computing a huge set of extra features.
**Simple:** Dots on a sheet can't be split by a straight line, but lifting the sheet into a bowl lets a flat cut separate them.

### loss landscape
**Meaning:** The surface formed by the loss function over a model's parameter space. Its shape, such as sharp versus flat minima, saddle points and plateaus, affects how easily optimizers train the model and how well it generalizes.
**Usage:** "Warmup helps here because the loss landscape is very sharp in the first few hundred steps."
**Related:** Loss function, Gradient descent, Optimizer
**Plain:** A way of picturing a model's error as hills and valleys. Training is walking downhill to find a low point.
**Simple:** A hiker in fog trying to reach the lowest valley, feeling only the slope under their feet.

### machine translation (MT)
**Meaning:** Automatically translating text from one language to another, today mostly with neural sequence-to-sequence or large language models. Quality is measured with metrics such as BLEU or COMET plus human review.
**Usage:** "Route support tickets through machine translation first, then let agents answer in their own language."
**Related:** Transformer, Natural language processing (NLP), Evaluation (eval)
**Plain:** Software that translates text between languages automatically.
**Simple:** Typing a Spanish menu into a phone app and getting it back in English in a second.

### matrix factorization (latent factor model)
**Meaning:** A recommendation technique that decomposes the sparse user-item interaction matrix into two low-rank matrices of user and item embeddings. The dot product of a user and item vector predicts the missing rating or affinity.
**Usage:** "Matrix factorization on the click data is our baseline recommender; the transformer has to beat it."
**Related:** Collaborative filtering, Embedding (vector), Dot product (inner product)
**Plain:** A way to recommend items by learning a few hidden taste scores for each user and each item from what people already liked.
**Simple:** The system learns you like sci-fi and humor, notices a film scores high on both, and suggests it.

### receptive field
**Meaning:** The region of the input, such as a patch of pixels, that can influence a particular unit or feature in a neural network. It grows with depth, stride and dilation in CNNs and determines how much context a feature sees.
**Usage:** "The receptive field is too small to see the whole defect, so add a layer or use dilated convolutions."
**Related:** convolutional layer (convolution, kernel, stride), convolutional neural network (CNN, ConvNet), Vision transformer (ViT)
**Plain:** The part of an image that a given piece of the network can actually see. Deeper layers see larger areas.
**Simple:** Looking through a paper tube at a painting: a wider tube shows more of it and gives more context.

### representation learning
**Meaning:** Learning useful features or embeddings from raw data automatically, rather than designing them by hand. Good representations make downstream tasks easier and are the goal of most pretraining.
**Usage:** "The pretrained encoder already did the representation learning, so a linear probe on top is enough."
**Related:** Self-supervised learning, Embedding (vector), Pretraining
**Plain:** Letting a model figure out for itself which features of the data matter, instead of people listing them by hand.
**Simple:** Instead of being told look for whiskers and ears, a child sees many animals and works out what tells them apart.

### specificity (true negative rate, TNR)
**Meaning:** The share of actual negatives a classifier correctly labels negative: TN / (TN + FP). It complements recall (sensitivity) and is key where false alarms are costly.
**Usage:** "Recall is great, but specificity is only 0.7, so 30 percent of healthy accounts get flagged as fraud."
**Related:** Recall (sensitivity), Precision, False positive
**Plain:** Of all the cases that really are negative, how many the model correctly says are negative. High specificity means few false alarms.
**Simple:** A smoke alarm with high specificity rarely goes off when you are only making toast.

### stemming / lemmatization
**Meaning:** Text normalization that reduces words to a base form so variants match: stemming chops suffixes with rules (running to run, studies to studi), while lemmatization uses vocabulary and grammar to return the dictionary form (better to good).
**Usage:** "Enable stemming in the search analyzer so a query for invoices also matches invoice."
**Related:** Tokenization, Stop words, Full-text search
**Plain:** Trimming words down to a common root so different forms of a word count as the same word.
**Simple:** Treating run, runs, running and ran as the same word when searching a recipe book.

### tanh (hyperbolic tangent)
**Meaning:** An activation function that squashes inputs into the range -1 to 1 and is zero-centered, unlike sigmoid. It is common for RNN hidden states and LSTM cell updates but saturates for large inputs, which can cause vanishing gradients.
**Usage:** "Use tanh on the output so the predicted steering value stays between -1 and 1."
**Related:** Activation function (ReLU, GELU), sigmoid (logistic function), Vanishing gradient
**Plain:** A math function used inside neural networks that turns any number into one between minus one and one, flattening out at the extremes.
**Simple:** A volume knob that responds smoothly in the middle but stops changing once you turn it far either way.

### unembedding (LM head)
**Meaning:** The final layer of a language model that projects each hidden state onto the vocabulary, producing one logit per token. It is often weight-tied to the input embedding matrix.
**Usage:** "The LM head is tied to the embeddings, so resizing the vocab changes both."
**Related:** Logits, Embedding (vector), Softmax
**Plain:** The last step of a text model that turns its internal numbers into a score for every possible next word.
**Simple:** After thinking, the model gives each word in the dictionary a score for how well it fits next.

### small language model (SLM)
**Meaning:** A language model with comparatively few parameters, often up to a few billion, that runs on a phone, laptop or single GPU. It is cheap and fast and can match larger models on narrow tasks after fine-tuning, but knows less and reasons less reliably.
**Usage:** "Routing tickets doesn't need a frontier model, a fine-tuned small language model does it for a fraction of the cost."
**Related:** large language model, on-device inference, distillation, model routing
**Plain:** A smaller AI model that is cheaper and can run on your own device.
**Simple:** A pocket knife: not a full workshop, but always with you and enough for most jobs.

### diffusion language model (dLLM, text diffusion)
**Meaning:** A language model that starts from masked or noisy text and refines many positions in parallel over several steps, instead of writing one token after another. It can be very fast, but is less established than autoregressive models.
**Usage:** "The diffusion language model fills in the whole function at once instead of token by token."
**Related:** diffusion model, autoregressive model, masked language modeling, latency
**Plain:** An AI that drafts the whole text at once and then sharpens it, not writing word by word.
**Simple:** A sketch that gets clearer everywhere at once, compared with a typewriter going line by line.

### Mamba (state space language model, SSM)
**Meaning:** A type of sequence model that carries a fixed-size state from token to token, so compute grows linearly with length instead of quadratically as in full attention. Often combined with attention layers in hybrid models, because pure versions recall exact details less well.
**Usage:** "The hybrid uses Mamba blocks for most layers and attention in every eighth one."
**Related:** transformer, recurrent neural network, sliding window attention, hidden state
**Plain:** A type of AI that keeps a short running summary as it reads, which makes long texts cheaper.
**Simple:** Following a series by remembering the plot so far, not rewatching every episode.

### multi-head latent attention (MLA)
**Meaning:** An attention variant that stores keys and values in a compressed latent form, which shrinks the KV cache substantially. It became known through the DeepSeek models as an alternative to grouped-query attention.
**Usage:** "MLA keeps the KV cache small enough to serve long contexts on the same GPUs."
**Related:** KV cache, grouped-query attention, multi-head attention, VRAM
**Plain:** The AI stores its notes about the text in a compressed form to save memory.
**Simple:** Shorthand notes take a quarter of the page and still say the same.

### graph neural network (GNN)
**Meaning:** A neural network for data made of nodes and connections. Each node repeatedly combines information from its neighbours. Used for molecules, fraud rings, recommendations and road networks; too many layers make all nodes look alike.
**Usage:** "The fraud model is a GNN because the links between accounts matter more than any single account."
**Related:** neural network, vertex, embedding, message passing
**Plain:** An AI that learns from how things are connected to each other.
**Simple:** You can guess a lot about someone from the friends they spend time with.

### ablation study (ablation)
**Meaning:** An experiment that removes or changes one part of a system at a time and measures how the result changes, to show which parts actually matter.
**Usage:** "Run an ablation, I suspect the reranker does all the work and the query rewriting does nothing."
**Related:** baseline model, evaluation, feature importance, experiment tracking
**Plain:** Taking out one part at a time to see which ones really help.
**Simple:** Leaving one spice out of the soup each day to find out which one matters.

### baseline model (naive baseline)
**Meaning:** A simple reference solution, such as always predicting the most common class or a linear model, that a more complex model has to beat. Without it, a good-looking score says little.
**Usage:** "95 percent sounds nice, but the baseline that always says no gets 94."
**Related:** accuracy, class imbalance, ablation study, logistic regression
**Plain:** A simple first solution that shows whether the fancy one is really better.
**Simple:** Before praising the new shortcut, time the normal route.

### correlation vs causation (confounding)
**Meaning:** Two quantities can move together without one causing the other, for example because a third factor, a confounder, drives both. Predictive models only need correlation; deciding on an intervention needs evidence of cause, ideally from an experiment.
**Usage:** "Users with the app installed churn less, but that's correlation, not causation, so test it."
**Related:** causal inference, A/B test, spurious correlation, selection bias
**Plain:** Two things happening together does not mean one causes the other.
**Simple:** Ice cream sales and sunburn rise together, but the cause of both is the sun.

### causal inference
**Meaning:** Methods for estimating what effect an action has, as opposed to what merely goes along with it. Randomised experiments are the cleanest way; with observational data, techniques such as matching or difference-in-differences rely on assumptions that must be argued.
**Usage:** "We can't randomise prices, so use causal inference on the regional rollout."
**Related:** correlation vs causation, A/B test, regression
**Plain:** Working out whether something really caused a change.
**Simple:** Did the medicine help, or would the cold have gone away anyway?

### isolation forest
**Meaning:** An unsupervised anomaly detection method that splits data at random with many trees. Unusual points are separated after few splits, so a short average path marks an outlier. The expected share of anomalies must be set or a threshold chosen.
**Usage:** "Start with an isolation forest on the payment features before building anything supervised."
**Related:** anomaly detection, random forest, unsupervised learning, outlier
**Plain:** It finds odd data points because they are easy to separate from the rest.
**Simple:** In twenty questions, the person in a diving suit is guessed almost immediately.

### DBSCAN (density-based clustering)
**Meaning:** A clustering algorithm that groups points in dense regions and marks isolated ones as noise. It finds irregular shapes and needs no number of clusters, but its distance setting is hard to choose when densities differ.
**Usage:** "K-means keeps cutting the river-shaped cluster in half, try DBSCAN."
**Related:** clustering, hierarchical clustering, k-nearest neighbors, unsupervised learning
**Plain:** A way of finding groups by looking for places where many points sit close together.
**Simple:** From a plane at night, towns are where the lights crowd together, and lone farms belong to none.

### RMSNorm and SwiGLU (common LLM layer choices)
**Meaning:** Two components found in many current language models. RMSNorm is a layer normalization without mean subtraction, which makes it cheaper; SwiGLU is a gated activation for the feedforward layers that tends to improve quality.
**Usage:** "It's a standard decoder: RMSNorm before each block, SwiGLU in the feedforward part, RoPE for positions."
**Related:** layer normalization, activation function, transformer, RoPE
**Plain:** Two standard building blocks inside many modern language AIs.
**Simple:** Many car makers buy the same proven gearbox, and few drivers ever hear its name.

### model
**Meaning:** A function learned from data, made of an architecture plus its trained parameters, that turns an input into a prediction or generated output.
**Usage:** "Which model is in production, last month's or the one we retrained?"
**Related:** training, learnable parameter vs hyperparameter, prediction, model artifact
**Plain:** The part of an AI system that learned from examples and now produces answers or guesses.
**Simple:** A friend who has seen thousands of houses sell and can guess a price when you describe yours.

### training
**Meaning:** Adjusting a model's parameters on data so that a loss function, which measures its errors, goes down. For neural networks this happens in many small steps using gradients.
**Usage:** "Training finished overnight, now we need to check it on the held-out set."
**Related:** loss function, gradient descent, backpropagation, convergence
**Plain:** The process of teaching a model by showing it examples and correcting it again and again.
**Simple:** Practicing basketball throws: after each miss you adjust your aim a little until more go in.

### algorithm vs model
**Meaning:** The algorithm is the learning procedure, such as gradient boosting or gradient descent on a network. The model is what that procedure produces from a particular dataset and what you later use for predictions.
**Usage:** "Same algorithm, different data, so it's a different model."
**Related:** model, training, model artifact, inductive bias
**Plain:** The algorithm is the method of learning. The model is what has been learned.
**Simple:** A method for learning songs versus the songs you now know: two people using the same method can know very different songs.

### layer
**Meaning:** A building block of a neural network that transforms its input and passes the result on, for example a linear layer, convolution or attention layer. Stacking layers lets the network build more complex patterns.
**Usage:** "Freeze the early layers and only train the last two."
**Related:** neural network, activation (activation tensor, intermediate output), model head (classification head), activation function
**Plain:** One step in a chain of calculations inside an AI. Information passes through many of them.
**Simple:** Stations on an assembly line: each one changes the product a bit before handing it to the next.

### perceptron
**Meaning:** The simplest artificial neuron: it multiplies inputs by weights, adds a bias and outputs one of two classes depending on a threshold. A single one can only separate data with a straight line or plane.
**Usage:** "A lone perceptron can't learn XOR, you need a hidden layer."
**Related:** neural network, bias term (intercept), activation function
**Plain:** The tiniest building block of early AI: it adds up weighted clues and answers yes or no.
**Simple:** Deciding on a picnic by scoring sun, temperature and free time, and going only if the total is high enough.

### bias term (intercept)
**Meaning:** A learned constant added to the weighted sum of inputs, which lets a model shift its output up or down even when all inputs are zero. It is unrelated to unfairness in data.
**Usage:** "Keep the bias term in the linear model, or the line is forced through zero."
**Related:** weights, linear regression, perceptron
**Plain:** A fixed starting amount the model adds before counting anything else.
**Simple:** A taxi meter starts at a base fee, and only then adds money for each kilometer.

### learnable parameter vs hyperparameter
**Meaning:** Learnable parameters, such as weights and biases, are set by training. Hyperparameters, such as learning rate, number of layers or tree depth, are chosen before or around training, often by comparing validation results.
**Usage:** "The weights are learned, but the learning rate is a hyperparameter you have to tune."
**Related:** weights, learning rate, hyperparameter tuning, validation set
**Plain:** Some settings the model works out by itself, and others a person must choose before it starts learning.
**Simple:** When baking, you set the oven temperature and time. How the dough rises happens by itself.

### inductive bias
**Meaning:** The assumptions a learning method makes that lead it to prefer some solutions over others. A convolutional network, for example, assumes nearby pixels are related and patterns can appear anywhere.
**Usage:** "With this little data, a model with a stronger inductive bias will beat a transformer."
**Related:** generalization, no free lunch theorem, convolutional neural network (CNN), overfitting
**Plain:** The expectations built into a learning system before it sees any data, which guide what it learns.
**Simple:** Someone hunting for lost keys checks tables and pockets first, because of a built-in guess about where keys end up.

### model head (classification head)
**Meaning:** The small output part of a network that turns shared features into the answer for one task, such as class scores. A pretrained backbone can be given a new head and trained for a different task.
**Usage:** "Swap the head for one with five classes and keep the backbone frozen."
**Related:** transfer learning, layer, feature extraction, logits
**Plain:** The last piece of a model that turns what it understood into the specific kind of answer you need.
**Simple:** One drill with interchangeable tips: the motor stays the same, and you attach the end suited to the job.

### prediction
**Meaning:** The output a model gives for one input, such as a number, class probabilities or a next token. Turning it into a decision may need a further rule, such as a threshold.
**Usage:** "The prediction is 0.7, whether we block the payment depends on the threshold."
**Related:** inference, decision threshold, model, probability calibration
**Plain:** The model's answer or guess for one particular case.
**Simple:** A forecast of a 70 percent chance of rain. Whether you take an umbrella is a separate choice.

### false positive (false alarm)
**Meaning:** A case where a classifier says yes but the true answer is no, such as a good email marked as spam. More false positives lower precision.
**Usage:** "Raise the threshold, the fraud model's false positives are blocking real customers."
**Related:** false negative (miss), precision, decision threshold, confusion matrix
**Plain:** The system raises an alarm when nothing is actually wrong.
**Simple:** A smoke detector going off because you made toast.

### false negative (miss)
**Meaning:** A case where a classifier says no but the true answer is yes, such as a tumor the model fails to flag. More false negatives lower recall.
**Usage:** "For screening, a false negative costs far more than an extra check."
**Related:** false positive (false alarm), recall, decision threshold, confusion matrix
**Plain:** The system fails to notice something that really is there.
**Simple:** A smoke detector that stays silent while something is burning.

### binary classification
**Meaning:** Predicting which of two classes an input belongs to, such as fraud or not fraud. Models usually output a score or probability for one class, and a threshold turns it into the decision.
**Usage:** "Churn is a binary classification problem, but only 3 percent of rows are positive."
**Related:** logistic regression, decision threshold, ROC curve, class imbalance
**Plain:** Sorting things into one of two boxes, such as yes or no.
**Simple:** A mail filter deciding for each message: spam or not spam.

### multiclass vs multilabel classification
**Meaning:** In multiclass problems each input gets exactly one of three or more classes. In multilabel problems it can get several or none, so each label is usually scored independently, often with a sigmoid instead of a softmax.
**Usage:** "A ticket can be both billing and bug, so this is multilabel, not multiclass."
**Related:** binary classification, softmax, sigmoid function, confusion matrix
**Plain:** Either you must pick one category out of many, or you may stick on several tags at once.
**Simple:** A fruit is an apple or a banana or a pear. A movie can be funny, romantic and scary all at once.

### ordinal encoding
**Meaning:** Replacing categories that have a natural order, such as small, medium and large, with integers that keep that order. Using it for unordered categories can suggest a ranking that doesn't exist.
**Usage:** "Use ordinal encoding for education level, but not for country."
**Related:** categorical feature, one-hot encoding, numerical feature (continuous feature)
**Plain:** Turning ranked words into numbers, so that bigger numbers mean higher ranks.
**Simple:** T-shirt sizes become 1 for small, 2 for medium and 3 for large.

### categorical feature
**Meaning:** An input column whose values are names or groups, such as country or payment method, not measured amounts. Most models need it encoded as numbers, though some tree libraries handle categories directly.
**Usage:** "ZIP code looks numeric but it's a categorical feature."
**Related:** one-hot encoding, ordinal encoding, target encoding, numerical feature (continuous feature)
**Plain:** Information that puts things into groups by name, such as color or city.
**Simple:** "Red", "blue" or "green" for a car: you can't average them, you can only group by them.

### numerical feature (continuous feature)
**Meaning:** An input column holding quantities on a number scale, such as age, price or temperature, where differences are meaningful. Many models train better when such columns are scaled and extreme values checked.
**Usage:** "Log-transform the income column, that numerical feature is heavily skewed."
**Related:** categorical feature, normalization, standardization, outlier
**Plain:** Information that is a real amount you can measure and compare.
**Simple:** Your height in centimeters: 180 is more than 170, by exactly 10.

### feature extraction
**Meaning:** Turning raw data into informative inputs for a model, such as word counts from text or edges from images. With deep learning it also means using a pretrained network's internal outputs as features.
**Usage:** "Use the frozen encoder for feature extraction and train a small classifier on top."
**Related:** feature engineering, embedding, model head (classification head), transfer learning
**Plain:** Pulling the useful facts out of raw material so a model can work with them.
**Simple:** From a whole recipe you note only the cooking time, number of ingredients and whether it needs an oven.

### feature interaction (feature cross)
**Meaning:** An effect that depends on two or more inputs together. A feature cross makes it explicit by combining them, such as day of week with hour, which helps simpler models that can't find the combination themselves.
**Usage:** "Add a day-by-hour cross, Friday evening behaves unlike either Fridays or evenings."
**Related:** feature engineering, polynomial features, linear regression, gradient boosting
**Plain:** Sometimes two facts only matter in combination, so you give the model the combination as its own clue.
**Simple:** Rain alone and a bike trip alone are fine. Rain during a bike trip is what makes you wet.

### polynomial features
**Meaning:** New inputs made from powers and products of existing ones, such as x squared or x times y. They let a linear model fit curves and interactions, but their number grows fast and high degrees overfit easily.
**Usage:** "A degree two polynomial feature set fits the curve without going to a neural net."
**Related:** linear regression, feature interaction (feature cross), overfitting, regularization
**Plain:** Extra columns made by multiplying numbers together, so a simple straight-line method can follow curves.
**Simple:** A thrown ball follows an arc, so you also give the model time multiplied by time.

### multicollinearity
**Meaning:** Two or more inputs carrying nearly the same information. In linear models it makes individual coefficients unstable and hard to interpret, even if predictions stay fine.
**Usage:** "Height in inches and in centimeters are both in there, no wonder the coefficients flip sign."
**Related:** linear regression, correlation, variance inflation factor, regularization
**Plain:** Several clues say almost the same thing, so the model can't tell which one deserves the credit.
**Simple:** Two singers always sing in unison, so you can't tell who is making the song louder.

### stochasticity (training randomness)
**Meaning:** Randomness in how a model is trained, from weight initialization, data shuffling, dropout and random sampling. Much of it is deliberate and helps learning. Repeated runs can differ, so seeds are fixed and results are compared across several runs.
**Usage:** "One run isn't proof, train it with three seeds and compare the spread."
**Related:** random seed, reproducibility, dropout, LLM nondeterminism (different answers at temperature zero)
**Plain:** Luck plays a part in training, so doing the same thing twice may give slightly different results.
**Simple:** Shuffle a deck and deal again: same cards and same rules, but a different game.

### convergence
**Meaning:** The stage of training where the loss and metrics stop improving meaningfully and further updates change little. It doesn't guarantee a good model, only that this setup has settled.
**Usage:** "Validation loss converged around epoch 12, the rest was wasted GPU time."
**Related:** loss function, early stopping, learning rate, overfitting
**Plain:** The point where more practice no longer makes the model noticeably better.
**Simple:** A runner's lap times drop quickly at first, then level off at about the same number each week.

### gradient checking
**Meaning:** Testing a hand-written backward pass by comparing its gradients with estimates from tiny changes to each parameter. A clear mismatch points to a bug. It is slow, so it is done on small inputs with high precision.
**Usage:** "The custom layer doesn't learn, run a gradient check in float64."
**Related:** backpropagation, automatic differentiation, gradient descent
**Plain:** Double-checking the math the model learns from by nudging numbers slightly and watching what really happens.
**Simple:** You calculated that turning the tap a bit adds a cup per minute. You turn it a bit and measure.

### no free lunch theorem
**Meaning:** A result stating that, averaged over all possible problems, no learning or optimization algorithm outperforms any other. A method does well only because its assumptions fit the problems it faces.
**Usage:** "No free lunch, so we benchmark a few model types on our own data."
**Related:** inductive bias, generalization, baseline model
**Plain:** No single method is best for everything. What works well in one case may work badly in another.
**Simple:** A hammer is great for nails and poor for screws, so no tool wins every job.

### universal approximation theorem
**Meaning:** The result that a neural network with at least one hidden layer, a suitable activation and enough units can approximate any continuous function on a bounded region as closely as wanted. It doesn't say training will find those weights.
**Usage:** "In theory the network can fit it, but the theorem says nothing about our data or optimizer."
**Related:** neural network, activation function, generalization
**Plain:** In principle, a big enough network can imitate almost any smooth relationship. Actually teaching it that is another matter.
**Simple:** With enough tiny bricks you can build any curved shape closely, but that doesn't tell you where each brick goes.

### Occam's razor (parsimony)
**Meaning:** The preference for the simplest model that explains the data adequately. In practice it means choosing fewer features or parameters when performance is about the same, which is easier to maintain and often generalizes better.
**Usage:** "Logistic regression is within a point of the ensemble, ship the simple one."
**Related:** overfitting, regularization, baseline model, bias-variance tradeoff
**Plain:** If two explanations work equally well, pick the simpler one.
**Simple:** The lamp is dark: check the bulb before suspecting a problem at the power station.

### parametric vs non-parametric model
**Meaning:** A parametric model has a fixed number of parameters chosen in advance, as in linear regression. A non-parametric model's complexity can grow with the data, as in k-nearest neighbors, which keeps the training examples.
**Usage:** "kNN is non-parametric, so memory and latency grow as we add rows."
**Related:** linear regression, k-nearest neighbors, lazy learner vs eager learner
**Plain:** Some models boil the data down to a set number of values. Others keep growing as they see more data.
**Simple:** Summing up your commute as "about 20 minutes" versus keeping a diary of every trip and looking up similar days.

### generative vs discriminative model
**Meaning:** A generative model learns how the data itself is distributed, possibly per class, and can produce new samples. A discriminative model learns only how to tell outputs apart given the input.
**Usage:** "We only need to sort the tickets, a discriminative classifier is cheaper."
**Related:** naive Bayes, logistic regression, diffusion model, large language model (LLM)
**Plain:** One kind learns what things look like and can make new ones. The other only learns to tell them apart.
**Simple:** An artist who can draw cats and dogs versus someone who can only point and say which is which.

### online learning (incremental learning)
**Meaning:** Updating a model one example or small batch at a time as data arrives, instead of retraining on everything. It adapts quickly to change but is exposed to bad or manipulated incoming data.
**Usage:** "The ad click model learns online, so put monitoring on the update stream."
**Related:** concept drift, retraining (retraining schedule), stochastic gradient descent, data poisoning
**Plain:** The model keeps learning little by little as new information comes in.
**Simple:** A shopkeeper who adjusts tomorrow's order a little after each day's sales.

### lazy learner vs eager learner
**Meaning:** A lazy learner mostly stores the training data and does its work when asked to predict, like k-nearest neighbors. An eager learner builds its model during training, so prediction is usually fast.
**Usage:** "A lazy learner trains instantly, but we pay for it on every request."
**Related:** k-nearest neighbors, parametric vs non-parametric model, decision tree
**Plain:** One kind waits until you ask before doing the hard work. The other does it in advance.
**Simple:** Searching your notes during the test versus studying beforehand and answering from memory.

### zero-shot learning
**Meaning:** Recognizing or handling classes that had no labeled examples in training, by using side information such as text descriptions or shared embeddings. CLIP-style models classify new categories from their names.
**Usage:** "Try zero-shot with the category names before labeling thousands of images."
**Related:** few-shot learning, embedding, CLIP, transfer learning
**Plain:** The model deals with something it was never directly shown, by using what it knows about related things.
**Simple:** You've never seen a zebra, but you've heard it's a striped horse, so you recognize one at the zoo.

### multi-task learning
**Meaning:** Training one model on several related tasks together, usually with shared layers and a separate head per task. Shared signal can improve each task, but conflicting tasks can pull the weights apart.
**Usage:** "Predict click and purchase in one multi-task model with two heads."
**Related:** transfer learning, model head (classification head), loss function
**Plain:** One model learns several related jobs at the same time, and what it learns for one can help the others.
**Simple:** Learning to cook soups and sauces together: the skill of seasoning carries over between them.

### meta-learning (learning to learn)
**Meaning:** Training across many tasks so that a model can adapt to a new task from very few examples or updates. The aim is to learn a good starting point or learning strategy, not one task's answers.
**Usage:** "We have five examples per new product, so a meta-learning setup might help."
**Related:** few-shot learning, transfer learning, multi-task learning
**Plain:** Practicing on many different tasks so that picking up the next one becomes quick.
**Simple:** Someone who has learned several board games figures out a new one after a single round.

### symbolic AI (expert system, GOFAI)
**Meaning:** AI built from explicit symbols, rules and logic written or curated by people, as in expert systems. Its reasoning can be traced, but it copes poorly with messy input and cases nobody wrote a rule for. GOFAI means good old-fashioned AI.
**Usage:** "The old eligibility engine is basically symbolic AI, every decision maps to a rule."
**Related:** rule-based system, knowledge graph, machine learning
**Plain:** Older-style AI where people write down the rules instead of letting the computer learn from examples.
**Simple:** A troubleshooting chart: if the printer is off, plug it in; if the light blinks, check the paper.

### AGI (artificial general intelligence)
**Meaning:** A hypothetical AI that can do most intellectual tasks about as well as people or better, and learn new ones. Definitions differ widely, so claims about it depend on which test is meant.
**Usage:** "Skip the AGI debate, tell me whether it can read our invoices."
**Related:** narrow AI, large language model (LLM), benchmark
**Plain:** An imagined AI that is broadly as capable as a person at almost any thinking task. People disagree on what would count.
**Simple:** A helper that could do your taxes, learn your job and plan a trip, instead of being good at only one of these.

### narrow AI
**Meaning:** A system built for a specific task or a limited range of tasks, such as spam filtering, route planning or detecting defects. It does not carry its skill over to unrelated problems.
**Usage:** "This is narrow AI, it spots cracked bottles and nothing else."
**Related:** AGI (artificial general intelligence), machine learning, model
**Plain:** An AI that is good at one particular job only.
**Simple:** A chess computer can beat a champion but cannot make you a sandwich or even play checkers.

### AI winter
**Meaning:** A period when enthusiasm and funding for AI dropped sharply after promises went unmet, with notable slumps in the 1970s and in the late 1980s and 1990s.
**Usage:** "People who lived through an AI winter are careful with big promises."
**Related:** symbolic AI (expert system, GOFAI), perceptron, neural network
**Plain:** A time when people lost faith in AI and stopped putting money into it.
**Simple:** A fashionable new gadget disappoints, shops stop stocking it, and only a few fans keep tinkering until it returns.

### black box model
**Meaning:** A model whose individual decisions can't be understood by reading its parameters, such as a large neural network or a big ensemble. Explanation tools give approximations of its behavior.
**Usage:** "Compliance won't accept a black box model for credit decisions without explanations."
**Related:** explainability (XAI), SHAP, interpretability, decision tree
**Plain:** A system where you see what goes in and what comes out, but not clearly why.
**Simple:** A judge at a contest who announces scores but can't tell you how they were reached.
