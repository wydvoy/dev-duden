# ML Fundamentals

### Supervised learning
**Meaning:** Training a model on input-output pairs that carry labels, so it learns a mapping from features to the target. The supervision comes from the given answers, not from the model's own structure.
**Usage:** "This task is fully supervised (one label per row) so we can just fine-tune a classifier instead of messing with self-supervision."
**Related:** Unsupervised learning, Self-supervised learning, Label

### Unsupervised learning
**Meaning:** Learning structure from unlabeled data, typically by clustering, density estimation or dimensionality reduction. There is no ground-truth answer to compare against.
**Usage:** "No labels exist for these customers, so we ran k-means and looked at the clusters by hand."
**Related:** Clustering, Dimensionality reduction, Self-supervised learning

### Self-supervised learning
**Meaning:** A training setup where the supervision signal is derived from the data itself, such as predicting a masked token or the next token. It needs no human labels and is the basis of modern pretraining.
**Usage:** "We pretrain self-supervised on the whole corpus, then fine-tune a small labeled set for the downstream task."
**Related:** Pretraining, Masked language modeling, Next-token prediction

### Semi-supervised learning
**Meaning:** Combining a small labeled set with a larger unlabeled set during training, often via pseudo-labels or consistency regularization. Useful when labeling is expensive but raw data is plentiful.
**Usage:** "Semi-supervised gave us most of the gain: 5k labels plus 200k unlabeled rows."
**Related:** Pseudo-labeling, Supervised learning, Data augmentation

### Reinforcement learning (RL)
**Meaning:** Training an agent by rewarding actions it takes in an environment, letting it learn a policy that maximizes cumulative reward. Feedback is delayed and comes as reward, not as a target output.
**Usage:** "The reward model scores rollouts, and RL pushes the policy toward the high-reward ones."
**Related:** Policy, Reward model, RLHF

### Label (target, ground truth)
**Meaning:** The correct answer attached to a training example, whether a class name, a score or a span. The model is trained and scored against it.
**Usage:** "Double-check the labels: a handful of mislabeled rows will pull the decision boundary."
**Related:** Annotation, Supervised learning, Label noise

### Label noise
**Meaning:** Errors or inconsistencies in the training labels that mislead the model. It shows up as a floor on achievable accuracy and as unpredictable errors on hard examples.
**Usage:** "Our ceiling is about 91% because of label noise in the legacy batches."
**Related:** Label, Data quality, Overfitting

### Feature
**Meaning:** An individual input variable or derived quantity fed to a model: age, a token count, a rolling average. Features are the representation of the data the model sees.
**Usage:** "Add a feature for account age in days and see whether the AUC moves."
**Related:** Feature engineering, Feature store, Embedding

### Feature engineering
**Meaning:** Creating, transforming or selecting input features to make the task easier for a model to learn. It encodes domain knowledge that the model cannot easily derive on its own.
**Usage:** "A log transform on income and a ratio feature did more than swapping the model."
**Related:** Feature, Feature selection, Normalization

### Feature selection
**Meaning:** Choosing a subset of features that carry the most predictive signal, to reduce noise, cost and collinearity. Common methods are filter scores, recursive elimination and embedded importance.
**Usage:** "We drop anything with near-zero permutation importance and keep the top 20 features."
**Related:** Feature engineering, Dimensionality reduction, Regularization

### Feature store
**Meaning:** A shared system that computes, stores and serves features consistently for training and online inference. It prevents train/serve skew and lets teams reuse the same definitions.
**Usage:** "Put the rolling 7-day spend in the feature store so the batch job and the API read the same value."
**Related:** Feature, Training/serving skew, Data lineage

### Batch (batch size)
**Meaning:** The number of examples processed in one forward/backward pass before the optimizer updates the weights. Larger batches give stabler gradients but cost more memory per step.
**Usage:** "We kept the effective batch size at 256 by using gradient accumulation across 8 GPUs."
**Related:** Mini-batch, Gradient accumulation, Learning rate

### Mini-batch
**Meaning:** A small, randomly sampled subset of the training set used for one optimization step. It trades an exact gradient for a cheaper, noisier estimate.
**Usage:** "Shuffle the training set first, then slice it into mini-batches of 64."
**Related:** Batch, Stochastic gradient descent, Epoch

### Epoch
**Meaning:** One complete pass over the training dataset. Training loops usually run many epochs, checking validation loss after each.
**Usage:** "Validation loss starts climbing after the fifth epoch, so early stopping fires around there."
**Related:** Mini-batch, Early stopping, Iteration

### Iteration (step)
**Meaning:** A single optimizer update (forward pass, loss, backward pass, weight update) on one batch. Models are usually budgeted in steps rather than epochs.
**Usage:** "We trained for 10k steps with a cosine schedule."
**Related:** Epoch, Batch, Learning rate schedule

### Loss function (objective, cost function)
**Meaning:** A scalar function measuring how wrong the model's output is, which the optimizer minimizes. The choice of loss defines what the model actually optimizes, not necessarily what you care about.
**Usage:** "The business metric is F1, but the loss is cross-entropy: that mismatch is why the threshold needs tuning."
**Related:** Cross-entropy loss, MSE, Gradient descent

### Mean squared error (MSE)
**Meaning:** The average of squared differences between predictions and targets, used as the standard loss for regression. Squaring penalizes large errors heavily.
**Usage:** "We started with MSE but switched to MAE because outliers were dominating."
**Related:** Loss function, Regression, Huber loss

### Cross-entropy loss (log loss)
**Meaning:** The negative log-likelihood of the true class under the model's predicted distribution, used for classification. It punishes confident wrong predictions hard.
**Usage:** "Cross-entropy plateaus around 0.42 while the accuracy keeps creeping up."
**Related:** Softmax, Classification, KL divergence

### KL divergence
**Meaning:** A measure of how one probability distribution differs from another, always non-negative and zero when they match. It appears in variational inference, distillation and RLHF penalties.
**Usage:** "Add a KL term against the reference policy so the fine-tune does not drift too far."
**Related:** Cross-entropy loss, Distillation, RLHF

### Gradient
**Meaning:** The vector of partial derivatives of the loss with respect to model parameters, pointing in the direction of steepest increase. Optimization moves opposite to it.
**Usage:** "Gradient norms spike to 40 in the first steps, then settle around 1."
**Related:** Backpropagation, Gradient descent, Gradient clipping

### Gradient descent (SGD)
**Meaning:** An iterative update rule that moves parameters a small step against the gradient to reduce the loss. Stochastic variants estimate the gradient from a mini-batch.
**Usage:** "We use AdamW rather than plain SGD because it converges faster on this text model."
**Related:** Gradient, Learning rate, Optimizer

### Backpropagation (backprop)
**Meaning:** The algorithm that computes gradients by applying the chain rule backward through the computation graph. It makes training deep networks tractable.
**Usage:** "The gradient is not flowing: I bet a detach or a no_grad slipped into the loss path."
**Related:** Gradient, Computation graph, Automatic differentiation

### Learning rate
**Meaning:** The step size the optimizer applies along the gradient direction. Too high diverges or oscillates, too low crawls.
**Usage:** "At 1e-3 it diverged by step 200; 1e-5 finally trained cleanly."
**Related:** Learning rate schedule, Optimizer, Warmup

### Learning rate schedule
**Meaning:** A rule that changes the learning rate over training, usually a warmup followed by decay. It improves stability early on and convergence late.
**Usage:** "We use linear warmup over 5% of steps, then cosine decay to 10% of the peak."
**Related:** Learning rate, Warmup, Cosine decay

### Warmup
**Meaning:** The early phase of training where the learning rate ramps up from near-zero. It avoids large, destabilizing updates before the model has adapted.
**Usage:** "Without warmup, the loss goes to NaN in the first hundred steps."
**Related:** Learning rate schedule, Learning rate, Gradient clipping

### Weight decay
**Meaning:** A penalty that shrinks parameter magnitudes toward zero each step, used for regularization. In AdamW it is applied separately from the gradient update.
**Usage:** "Bump weight decay to 0.1 on the encoder and rerun the sweep."
**Related:** Regularization, L2 regularization, Optimizer

### Optimizer
**Meaning:** The algorithm that turns gradients into parameter updates, tracking moments or adaptivity such as AdamW, SGD with momentum or Lion. It affects convergence speed and final quality.
**Usage:** "Swap the optimizer and you must retune the learning rate: they are not interchangeable."
**Related:** Learning rate, Gradient descent, Weight decay

### Backbone (base model)
**Meaning:** The main pretrained model body whose learned representations are reused or adapted for downstream tasks. Heads and adapters are attached on top of it.
**Usage:** "Freeze the backbone and train only the classification head first."
**Related:** Fine-tuning, Foundation model, Head

### Foundation model
**Meaning:** A large model pretrained on broad data that can be adapted to many tasks through prompting or fine-tuning. Its training cost is amortized across many applications.
**Usage:** "We build on a foundation model rather than training from scratch: nobody can afford that."
**Related:** Pretraining, Backbone, Fine-tuning

### Overfitting
**Meaning:** When a model fits the training set so closely that it fails to generalize to new data; training loss keeps falling while validation loss rises. It is the classic symptom of too much capacity or too little data.
**Usage:** "Train accuracy is 99.6% and validation 84%: textbook overfitting."
**Related:** Underfitting, Regularization, Early stopping

### Underfitting
**Meaning:** When a model is too simple or too regularized to capture the pattern in the data, leaving both training and validation error high. More capacity or more training usually fixes it.
**Usage:** "Both losses are stuck near 0.7: we are underfitting, not overfitting."
**Related:** Overfitting, Bias-variance tradeoff, Capacity

### Bias-variance tradeoff
**Meaning:** The tension between error from overly simple models (bias) and error from sensitivity to the training sample (variance). Model complexity shifts the balance.
**Usage:** "Adding capacity moved us from the high-bias corner into variance territory."
**Related:** Overfitting, Underfitting, Regularization

### Generalization gap
**Meaning:** The difference between training performance and held-out performance. It quantifies how much the model memorized rather than learned.
**Usage:** "The generalization gap is 12 points, which tells me the dataset is too small for this backbone."
**Related:** Overfitting, Validation set, Distribution shift

### Regularization
**Meaning:** Any technique that constrains the model to reduce overfitting, such as weight penalties, dropout or augmentation. It deliberately trades training fit for better held-out performance.
**Usage:** "Add regularization before you add data: we want to know if the model can generalize at all."
**Related:** Weight decay, Dropout, Early stopping

### L1 regularization (Lasso)
**Meaning:** A penalty proportional to the absolute value of weights that pushes some weights exactly to zero, giving sparse solutions. Used for feature selection and interpretable linear models.
**Usage:** "L1 zeroed out most of the features, leaving a handful of interpretable ones."
**Related:** L2 regularization, Regularization, Feature selection

### L2 regularization (Ridge)
**Meaning:** A penalty proportional to the squared magnitude of weights that shrinks parameters smoothly toward zero. It stabilizes training rather than selecting features.
**Usage:** "L2 is the safe default when collinearity between features makes the coefficients unstable."
**Related:** L1 regularization, Weight decay, Regularization

### Dropout
**Meaning:** Randomly zeroing a fraction of activations during training so the network cannot rely on any single unit. At inference dropout is disabled and activations are scaled.
**Usage:** "Dropout 0.1 on the classifier head fixed the overfit without slowing convergence."
**Related:** Regularization, Overfitting, Data augmentation

### Early stopping
**Meaning:** Halting training when a monitored metric stops improving on validation data, keeping the best checkpoint. It is a cheap, effective regularizer.
**Usage:** "Early stopping fired at step 3,200; the saved checkpoint is the best one, not the last."
**Related:** Overfitting, Checkpoint, Regularization

### Data augmentation
**Meaning:** Generating additional training examples by applying label-preserving transformations, such as crops, flips or paraphrases. It effectively enlarges the dataset and reduces overfitting.
**Usage:** "Random crop plus color jitter bought us two points on the small dataset."
**Related:** Regularization, Synthetic data, Overfitting

### Hyperparameter
**Meaning:** A setting that controls training but is not learned from data, such as learning rate, batch size or dropout rate. You choose it before training and tune it experimentally.
**Usage:** "The learning rate is the hyperparameter that matters most, by a wide margin."
**Related:** Hyperparameter tuning, Grid search, Model configuration

### Hyperparameter tuning (sweep)
**Meaning:** Searching over hyperparameter configurations to find the one that performs best on validation data. Methods range from grid and random search to Bayesian optimization.
**Usage:** "Run a sweep over learning rate and weight decay, and log every trial."
**Related:** Hyperparameter, Grid search, Bayesian optimization

### Grid search
**Meaning:** Evaluating every combination of a fixed set of hyperparameter values. It is exhaustive and simple but scales poorly with the number of dimensions.
**Usage:** "Three learning rates times four batch sizes is only twelve grid search runs."
**Related:** Random search, Hyperparameter tuning, Bayesian optimization

### Random search
**Meaning:** Sampling hyperparameter configurations from distributions rather than enumerating them. It typically finds good settings faster than grid search in high dimensions.
**Usage:** "Use random search with 40 trials: grid search wastes runs on unimportant dimensions."
**Related:** Grid search, Hyperparameter tuning, Bayesian optimization

### Bayesian optimization
**Meaning:** A sequential tuning strategy that models the objective as a probabilistic function and picks the most promising next configuration. It suits expensive evaluations.
**Usage:** "With a 6-hour training budget per trial, Bayesian optimization pays for itself."
**Related:** Hyperparameter tuning, Random search, Expectation

### Cross-validation (k-fold CV)
**Meaning:** Splitting the labeled data into k folds, training k times with a different held-out fold each time, and averaging the scores. It gives a more reliable estimate than a single split.
**Usage:** "Use 5-fold CV on the dev set before trusting that half-point gain."
**Related:** Train/validation/test split, Validation set, Stratified split

### Train/validation/test split
**Meaning:** Partitioning the data into a portion used to fit parameters, one to tune choices, and one to report final performance. The test set should only be touched at the end.
**Usage:** "Keep 80/10/10, and do not look at the test set until the configuration is frozen."
**Related:** Cross-validation, Data leakage, Generalization gap

### Stratified split
**Meaning:** Splitting data so each subset preserves the class distribution of the whole. Essential when classes are imbalanced or subsets are small.
**Usage:** "Stratify on the label or the minority class will disappear from the validation split."
**Related:** Train/validation/test split, Class imbalance, Cross-validation

### Data leakage
**Meaning:** Information from the test or future data sneaking into training features or preprocessing, producing scores that collapse in production. The classic causes are fitting scalers on all data or using post-hoc features.
**Usage:** "We had 0.98 AUC in evaluation: of course, the target leaked through a timestamp."
**Related:** Train/validation/test split, Feature, Distribution shift

### Distribution shift
**Meaning:** The incoming data distribution differs from the one the model was trained on, so performance degrades in deployment. It can affect labels, inputs or both.
**Usage:** "After the holiday campaign, the input distribution shifted and predictions went stale."
**Related:** Concept drift, Covariate shift, Generalization gap

### Covariate shift
**Meaning:** A distribution shift where the input features change but the relationship between features and labels stays the same. Reweighting or retraining on recent data helps.
**Usage:** "This is covariate shift, not concept drift: the mapping is fine, the inputs moved."
**Related:** Distribution shift, Concept drift, Domain adaptation

### Concept drift
**Meaning:** A distribution shift where the relationship between inputs and the target changes over time. The model must be retrained or adapted to keep up.
**Usage:** "User behavior changed, so the label mapping drifted: we retrain weekly now."
**Related:** Distribution shift, Covariate shift, Retraining

### Generalization (out-of-distribution)
**Meaning:** The ability to perform well on data drawn from a different distribution than the training set. OOD evaluation is the honest test of whether a model learned a robust rule.
**Usage:** "In-distribution accuracy is 95%, but OOD drops to 61% on the other hospital's data."
**Related:** Distribution shift, Domain adaptation, Generalization gap

### Class imbalance
**Meaning:** A dataset where classes appear with very unequal frequency, biasing models toward the majority class. It requires resampling, class weights or threshold tuning.
**Usage:** "Fraud is 0.4% of rows, so accuracy is meaningless: track recall at a fixed precision."
**Related:** Oversampling, Precision, Recall

### Oversampling (SMOTE)
**Meaning:** Increasing minority-class examples by duplication or synthetic interpolation, such as SMOTE, to balance the training data. Must be applied only inside the training fold.
**Usage:** "Apply SMOTE after the split, otherwise duplicates leak into validation."
**Related:** Class imbalance, Data augmentation, Data leakage

### Precision
**Meaning:** The share of positive predictions that are actually correct. High precision means few false alarms.
**Usage:** "We care about precision here because every false positive costs a manual review."
**Related:** Recall, F1 score, Confusion matrix

### Recall (sensitivity)
**Meaning:** The share of actual positives the model found. High recall means few missed cases.
**Usage:** "Tune the threshold down to lift recall to 0.95, then check what happens to precision."
**Related:** Precision, F1 score, Confusion matrix

### F1 score
**Meaning:** The harmonic mean of precision and recall, a single balanced score for classification. It ignores true negatives and weights both error types equally.
**Usage:** "Report F1 per class, not a single macro number, or the rare class disappears."
**Related:** Precision, Recall, Macro average

### Confusion matrix
**Meaning:** A table of predicted versus actual labels that breaks down every error type. It shows where errors concentrate instead of hiding them behind one score.
**Usage:** "The confusion matrix shows most errors mix up the two most similar classes."
**Related:** Precision, Recall, Classification

### ROC-AUC
**Meaning:** The probability that the model ranks a random positive above a random negative, averaged over all thresholds. It measures ranking quality independent of any specific cutoff.
**Usage:** "AUC is 0.94, but the operating point we ship sits at a much worse precision."
**Related:** PR-AUC, Precision, Classification

### Regression
**Meaning:** Predicting a continuous value like a price, a duration or a temperature. The loss is usually squared error or absolute error rather than cross-entropy.
**Usage:** "It is a regression task, so do not report accuracy: report MAE."
**Related:** Classification, Mean squared error, Loss function

### Classification
**Meaning:** Predicting a discrete label, either between two classes or among many. Outputs are class probabilities from a softmax or sigmoid.
**Usage:** "Binary classification first, then multiclass once the labels are clean."
**Related:** Regression, Cross-entropy loss, Confusion matrix

### Clustering (k-means)
**Meaning:** Grouping unlabeled examples by similarity so that points in a group are closer to each other than to other groups. k-means is the classic centroid-based algorithm.
**Usage:** "Cluster the embeddings into 40 topics, then name each cluster by hand."
**Related:** Unsupervised learning, Silhouette score, Dimensionality reduction

### Dimensionality reduction (PCA)
**Meaning:** Projecting high-dimensional data onto fewer dimensions while preserving as much structure as possible. It helps visualization, denoising and compute.
**Usage:** "Drop from 768 to 50 dimensions with PCA before the classifier."
**Related:** Feature selection, Unsupervised learning, Embedding

### Normalization
**Meaning:** Scaling input values to a common range or distribution, such as min-max scaling or z-scoring. It helps optimization converge and is fitted on training data only.
**Usage:** "Normalize on the training set statistics and reuse them at inference."
**Related:** Standardization, Feature engineering, Data leakage

### Batch normalization
**Meaning:** Normalizing layer activations across a batch during training to stabilize and speed up optimization. It behaves differently at inference, using running statistics.
**Usage:** "Batch norm makes the network train, but it is awkward with small batch sizes."
**Related:** Layer normalization, Normalization, Regularization

### Layer normalization
**Meaning:** Normalizing activations across the feature dimension within each example, independent of batch size. It is the standard in transformers.
**Usage:** "Pre-norm layer normalization is what keeps deep transformer stacks trainable."
**Related:** Batch normalization, Normalization, Transformer

### Activation function (ReLU, GELU)
**Meaning:** A non-linear function applied to a neuron's output so the network can model curved relationships. Common choices are ReLU, GELU, SiLU and softmax for outputs.
**Usage:** "Swap ReLU for GELU and the model converges a little faster."
**Related:** Softmax, Neuron, Layer normalization

### Softmax
**Meaning:** A function that turns a vector of scores into a probability distribution summing to one. It is the standard output layer for classification and attention weights.
**Usage:** "Apply softmax over the logits and take argmax for the predicted class."
**Related:** Logits, Cross-entropy loss, Temperature

### Vanishing gradients
**Meaning:** The problem where gradients shrink as they travel backward through many layers, so early layers barely learn. Sigmoid activations and deep plain networks are prone to it.
**Usage:** "The bottom layers barely moved (classic vanishing gradients) so we switched to residual connections."
**Related:** Exploding gradients, Backpropagation, Gradient clipping

### Exploding gradients
**Meaning:** Gradients growing exponentially during backpropagation, producing huge updates and unstable or NaN loss. Gradient clipping is the usual remedy.
**Usage:** "Loss jumped to NaN after two steps; clip the gradients to norm 1."
**Related:** Vanishing gradients, Gradient clipping, Learning rate

### Gradient clipping
**Meaning:** Rescaling gradients when their norm exceeds a threshold, preventing oversized updates. It makes training robust to occasional loss spikes.
**Usage:** "Clip the global norm to 1.0: standard for transformer pretraining."
**Related:** Gradient, Exploding gradients, Learning rate

### Weight initialization
**Meaning:** Setting the starting values of parameters, usually randomly from a distribution scaled to layer width. Good initialization keeps activations and gradients well-scaled early in training.
**Usage:** "Xavier init on a network with GELU activations caused the loss to stall."
**Related:** Activation function, Vanishing gradients, Training stability

### Capacity
**Meaning:** The amount of information a model can represent, driven by parameter count, depth and width. Capacity must match the complexity of the data.
**Usage:** "A tiny MLP lacks the capacity to model this interaction, hence the underfit."
**Related:** Overfitting, Underfitting, Bias-variance tradeoff

### Attention
**Meaning:** A mechanism that lets a model weigh every position in a sequence when producing each output, using query-key-value scoring. It is the core building block of transformers.
**Usage:** "Attention over 32k tokens is the reason memory grows quadratically here."
**Related:** Transformer, Self-attention, Context window

### Self-attention
**Meaning:** Attention computed within a single sequence, letting each token attend to all others. Masked self-attention prevents a token from seeing future positions.
**Usage:** "The causal mask is wrong: a token is attending to the future."
**Related:** Attention, Transformer, Causal mask

### Transformer
**Meaning:** An architecture built from stacked self-attention and feed-forward layers, the standard design for modern language, vision and audio models. Its sequence processing is parallelizable, unlike an RNN.
**Usage:** "Everything we serve today is a transformer, so the tooling is all transformer-shaped."
**Related:** Attention, Layer normalization, Context window

### Embedding (vector)
**Meaning:** A dense numeric representation of an item, such as a token, sentence or product, such that similar items have similar vectors. It is what retrieval and semantic search operate on.
**Usage:** "Normalize the embeddings before computing cosine similarity."
**Related:** Vector database, Semantic search, Dimensionality reduction

### Neuron (unit)
**Meaning:** A single weighted-sum-plus-activation computation inside a layer. A layer is many neurons applied in parallel.
**Usage:** "That hidden layer has 4,096 neurons, each with its own weight vector."
**Related:** Activation function, Layer, Parameter count

### Parameter count
**Meaning:** The total number of learnable weights in a model, often quoted in billions for large language models. It drives memory footprint, training cost and inference latency.
**Usage:** "A 7B model at fp16 needs roughly 14 GB just to hold the weights."
**Related:** Capacity, Quantization, Memory footprint

### Logits
**Meaning:** The raw, unnormalized scores a model outputs before softmax. Temperature and top-p sampling are applied to logits before choosing a token.
**Usage:** "Mask the logits for tokens you forbid before sampling."
**Related:** Softmax, Temperature, Sampling

### Softmax temperature
**Meaning:** A scalar that divides logits before softmax, making the distribution sharper (low) or flatter (high). It controls how conservative or creative sampling is.
**Usage:** "Raise the temperature to 0.9 for brainstorming and keep it at 0.2 for extraction."
**Related:** Softmax, Sampling, Top-p sampling

### Confidence threshold
**Meaning:** The predicted-probability cutoff above which the model commits to a label or takes an action. Tuning it trades precision against recall without retraining.
**Usage:** "Below 0.8 confidence we route the ticket to a human instead of auto-labeling it."
**Related:** Precision, Recall, Abstention
