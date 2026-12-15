# Model Training

### Pretraining
**Meaning:** The large-scale initial training of a model on a broad corpus, usually with a self-supervised objective like next-token prediction. It produces a base model that later gets adapted to specific tasks.
**Usage:** "Pretraining is the expensive part; everything after it is table stakes."
**Related:** Next-token prediction, Pretraining corpus, Fine-tuning

### Pretraining corpus
**Meaning:** The raw dataset a model is pretrained on, typically web crawl, code, books and curated reference text. Its composition and quality shape what the base model knows and how it talks.
**Usage:** "Our corpus is 60% web, 25% code and 15% curated text."
**Related:** Data curation, Data mixture, Deduplication

### Next-token prediction (causal language modeling)
**Meaning:** The objective of predicting the next token given all previous tokens, applied across a text sequence. It is what teaches a decoder transformer to generate text.
**Usage:** "Causal language modeling loss drops as the model learns to complete common sequences."
**Related:** Pretraining, Token, Cross-entropy loss

### Masked language modeling (MLM)
**Meaning:** A pretraining objective that hides random tokens and asks the model to recover them from context on both sides. Characteristic of encoder models such as BERT.
**Usage:** "The encoder was pretrained with MLM, so it sees both directions."
**Related:** Next-token prediction, Pretraining, Tokenizer

### Tokenizer
**Meaning:** The component that splits text into tokens and maps them to IDs the model can embed. It defines the vocabulary and how much text a given context length can hold.
**Usage:** "Check the tokenizer's vocabulary before estimating the context budget."
**Related:** Token, Byte-pair encoding, Vocabulary size

### Token
**Meaning:** An atomic unit of text a model reads and generates, usually a word fragment of a few characters. Costs, context limits and throughput are all measured in tokens.
**Usage:** "That prompt is 1,800 tokens, so the answer will be billed separately."
**Related:** Tokenizer, Context window, Throughput

### Byte-pair encoding (BPE)
**Meaning:** A tokenizer algorithm that starts from characters and repeatedly merges the most frequent adjacent pair until it reaches the target vocabulary size. It is the dominant scheme for language models.
**Usage:** "BPE splits rare words into readable fragments instead of unknown tokens."
**Related:** Tokenizer, SentencePiece, Vocabulary size

### SentencePiece
**Meaning:** A tokenizer library that treats text as a raw character stream, avoiding language-specific pre-tokenization. It supports both unigram and BPE models and is common in multilingual models.
**Usage:** "The model ships a SentencePiece tokenizer, so pass raw text without splitting on spaces."
**Related:** Byte-pair encoding, Tokenizer, Vocabulary size

### Vocabulary size
**Meaning:** The number of distinct tokens a tokenizer can produce. Larger vocabularies shorten sequences but grow the embedding matrix.
**Usage:** "At 32k vocabulary the average word is about 1.3 tokens."
**Related:** Tokenizer, Embedding, Token

### Special tokens
**Meaning:** Reserved token IDs with structural meaning rather than text, such as start/end of sequence and role markers. They tell the model where a turn or document begins and ends.
**Usage:** "We added a special token per tool schema so the model can reference each tool by ID."
**Related:** Tokenizer, Chat template, Attention mask

### Chat template
**Meaning:** The exact formatting convention that turns a list of system, user and assistant messages into a token sequence. Mismatching it at inference silently degrades quality.
**Usage:** "Use the tokenizer's built-in chat template instead of hand-formatting messages."
**Related:** Instruction tuning, Special tokens, Prompt formatting

### Context length (sequence length)
**Meaning:** The maximum number of tokens the model can attend to at once. It bounds prompt plus completion size and drives attention memory cost.
**Usage:** "We extended the context length from 8k to 32k with a few short training runs."
**Related:** Context window, Attention, Token

### Sequence packing
**Meaning:** Concatenating multiple short training examples into one fixed-length sequence so the batch has no wasted padding. Attention masks keep examples from attending across boundaries.
**Usage:** "Packing cut our training steps by 30% because the average example was 300 tokens."
**Related:** Padding, Attention mask, Token budget

### Padding
**Meaning:** Filling shorter sequences in a batch up to a common length, usually with a pad token. Padding is masked out of the loss and attention.
**Usage:** "Left-pad inputs for generation-heavy batched inference."
**Related:** Attention mask, Sequence packing, Token

### Attention mask
**Meaning:** A binary mask telling the model which positions are real tokens and which are padding or otherwise hidden. Incorrect masks are a common cause of silent quality bugs.
**Usage:** "Make sure the attention mask excludes padding, or the model attends to zeros."
**Related:** Padding, Attention, Causal mask

### Fine-tuning
**Meaning:** Continuing to train a pretrained model on a narrower dataset so it adapts to a task, style or domain. It usually takes far fewer data and compute than pretraining.
**Usage:** "Fine-tune on our support tickets for three epochs at a low learning rate."
**Related:** Pretraining, Full fine-tuning, LoRA

### Full fine-tuning
**Meaning:** Updating every parameter of the model during adaptation, as opposed to only a subset or adapters. It is more powerful but needs the memory to hold optimizer states for all weights.
**Usage:** "Full fine-tuning a 70B model needs multi-node training; LoRA fits on one node."
**Related:** Fine-tuning, LoRA, PEFT

### Frozen layers
**Meaning:** Parameters held at their pretrained values during training, so gradients do not update them. Freezing the lower blocks is a cheap way to keep training memory low.
**Usage:** "Freeze the first 24 layers and train the top 8 plus the head."
**Related:** Fine-tuning, LoRA, Backpropagation

### LoRA (low-rank adaptation)
**Meaning:** A fine-tuning method that freezes the base weights and learns small low-rank matrices added to them. It cuts trainable parameters by orders of magnitude and produces tiny adapter files.
**Usage:** "Ship each customer as a separate LoRA on the same base model."
**Related:** QLoRA, PEFT, Adapter

### LoRA rank (r)
**Meaning:** The inner dimension of LoRA's low-rank matrices, controlling adapter capacity. Typical values are 4 to 64; higher rank learns more but uses more memory.
**Usage:** "Rank 16 was enough for style; rank 64 helped on a new domain."
**Related:** LoRA, LoRA alpha, Hyperparameter

### LoRA alpha (scaling)
**Meaning:** A scaling constant multiplying the LoRA update, usually set as a multiple of the rank. The effective learning strength is alpha divided by rank.
**Usage:** "We set alpha to twice the rank, which kept the same effective scaling across sizes."
**Related:** LoRA, LoRA rank, Learning rate

### QLoRA
**Meaning:** LoRA applied on top of a quantized base model, typically 4-bit NormalFloat weights, so large models can be fine-tuned on a single GPU. Only the adapters are trained in higher precision.
**Usage:** "QLoRA let us tune the 70B on one 48 GB card."
**Related:** LoRA, Quantization, Memory footprint

### PEFT (parameter-efficient fine-tuning)
**Meaning:** The family of methods that train a small fraction of parameters (adapters, LoRA, prefix tuning) and leave the rest fixed. They make fine-tuning cheap to store and to serve.
**Usage:** "With PEFT we can keep 200 customer adapters on one disk."
**Related:** LoRA, Adapter, Fine-tuning

### Adapter
**Meaning:** A small set of added layers, trained while the base model stays frozen, that adapts the model's behavior. Adapters are portable and can be attached or switched at inference.
**Usage:** "Attach the legal adapter only for the legal use case and keep the base shared."
**Related:** LoRA, PEFT, Adapter merging

### Adapter merging (LoRA merge)
**Meaning:** Folding trained adapter weights back into the base weights so inference needs no extra computation. Merging is exact but makes per-request adapter switching impossible unless you reload.
**Usage:** "Merge the LoRA into the base for production, or keep it separate to hot-swap."
**Related:** LoRA, Adapter, Model merging

### Prompt tuning (soft prompts)
**Meaning:** Learning a small set of continuous embedding vectors, prepended to the input, instead of changing model weights. It is extremely compact but usually less accurate than LoRA.
**Usage:** "Prompt tuning needs one vector per task but lags LoRA on quality."
**Related:** Prefix tuning, PEFT, LoRA

### Prefix tuning
**Meaning:** A PEFT method that learns per-layer key/value prefixes prepended to the attention computation. It steers the model without touching its weights.
**Usage:** "Prefix tuning consumed the first slots of the KV cache, so budget for it."
**Related:** Prompt tuning, PEFT, KV cache

### Catastrophic forgetting
**Meaning:** The tendency of a model to lose previously learned abilities when trained hard on a narrow new dataset. It is the main risk of aggressive fine-tuning.
**Usage:** "After the narrow fine-tune the model forgot how to follow general instructions."
**Related:** Continual pretraining, Fine-tuning, Model merging

### Continual pretraining (continued pretraining)
**Meaning:** Further pretraining of a base model on a new corpus or domain without resetting what it already knows. It sits between pretraining and fine-tuning in cost.
**Usage:** "We did a short continual pretraining pass on clinical notes before the task fine-tune."
**Related:** Pretraining, Fine-tuning, Catastrophic forgetting

### SFT (supervised fine-tuning)
**Meaning:** Fine-tuning a base model on examples of desired input-output behavior, usually instruction-response pairs. It teaches the model to follow instructions and adopt a chat format.
**Usage:** "SFT on 20k curated instruction pairs made the base model usable in chat."
**Related:** Instruction tuning, Fine-tuning, Preference data

### Instruction tuning
**Meaning:** The step that teaches a model to respond to instructions, using datasets of prompts with high-quality target answers. It is what turns a text completer into an assistant.
**Usage:** "Instruction tuning is mostly about data quality, not data volume."
**Related:** SFT, Instruction dataset, Chat template

### Instruction dataset
**Meaning:** A collection of instruction-response pairs used for instruction tuning, ideally diverse in task type, length and difficulty. Its coverage determines what the model can do reliably.
**Usage:** "The instruction dataset had no math tasks, so the model failed them."
**Related:** Instruction tuning, Data curation, Synthetic data

### Base model
**Meaning:** The raw pretrained model before instruction tuning or alignment. It completes text and has no built-in assistant behavior or safety training.
**Usage:** "The base model will happily continue the prompt; it is the chat model you want to talk to."
**Related:** Chat model, Pretraining, Foundation model

### Chat model (instruct model)
**Meaning:** A model that has been fine-tuned and aligned to hold conversations and follow instructions. It expects the chat template of its training format.
**Usage:** "Use the chat model with the system prompt slot, not raw text completion."
**Related:** Base model, Instruction tuning, Chat template

### Preference data
**Meaning:** Pairs or rankings of outputs where a preferred answer is marked, used to train reward models or do preference optimization. It encodes taste, safety and style rather than exact targets.
**Usage:** "Collect 10k preference pairs from reviewers before running DPO."
**Related:** RLHF, DPO, Reward model

### RLHF (reinforcement learning from human feedback)
**Meaning:** An alignment pipeline that trains a reward model on human preferences and then optimizes the model's policy against it with reinforcement learning. It shapes style and safety beyond imitation of demonstration data.
**Usage:** "RLHF is the stage that taught the model to be helpful and polite, not SFT."
**Related:** Reward model, PPO, Preference data

### Reward model
**Meaning:** A model trained to score how much humans would prefer a given output, used as the reward signal in RLHF. It is a proxy for human judgment and can be gamed.
**Usage:** "The reward model scores each rollout and the policy is nudged toward higher scores."
**Related:** RLHF, Reward hacking, Preference data

### PPO (proximal policy optimization)
**Meaning:** The reinforcement learning algorithm most used in RLHF to update a model against a reward score, clipped to avoid large policy steps. It is complex and needs several models in memory.
**Usage:** "PPO needs a policy, reference, reward and value model: that is a lot of GPUs."
**Related:** RLHF, KL divergence, Reward model

### DPO (direct preference optimization)
**Meaning:** A preference optimization method that trains directly on preferred vs rejected answers without a separate reward model or RL loop. It is much simpler to run than PPO and widely used for alignment tuning.
**Usage:** "We swapped PPO for DPO and got most of the alignment win with a fraction of the infrastructure."
**Related:** RLHF, Preference data, Reward model

### RLAIF (reinforcement learning from AI feedback)
**Meaning:** Using an AI model rather than humans to generate preference labels or critiques for alignment training. It scales feedback collection but risks inheriting the judge model's biases.
**Usage:** "RLAIF gave us preference labels overnight instead of a two-week labeling project."
**Related:** RLHF, LLM judge, Synthetic data

### GRPO (group relative policy optimization)
**Meaning:** A policy optimization variant that scores a group of sampled answers against each other, removing the need for a learned value model. It is popular for reasoning-focused fine-tuning.
**Usage:** "GRPO gave us strong math gains with just the verifiable reward."
**Related:** RLHF, PPO, Reward model

### Rejection sampling
**Meaning:** Generating many candidate answers and keeping only those that pass a verifier, then training on the survivors. A cheap way to improve a model without RL.
**Usage:** "Rejection sampling with a verifier produced 30k high-quality traces for SFT."
**Related:** Best-of-N, Verifier, Synthetic data

### Best-of-N (BoN)
**Meaning:** Sampling N candidate responses at inference and selecting the best by a scorer or verifier. It trades latency and cost for quality.
**Usage:** "Best-of-N with N=4 lifted the pass rate four points at four times the latency."
**Related:** Rejection sampling, Sampling, LLM judge

### Verifier (reward scorer)
**Meaning:** A mechanism that checks whether an answer is correct, from unit tests to a learned scorer, and is used to filter or rank candidates. Verifiable rewards are the backbone of reasoning training.
**Usage:** "The verifier runs the tests against each candidate solution."
**Related:** Rejection sampling, Reward model, Evaluation

### Distillation
**Meaning:** Training a smaller student model to reproduce the behavior of a larger teacher, using the teacher's outputs or probability distributions. It compresses capability into a cheaper model.
**Usage:** "Distill the big model's answers on 500k prompts so the small one can serve production."
**Related:** Teacher-student, Logit distillation, Synthetic data

### Teacher-student
**Meaning:** The setup where a stronger teacher produces targets and a smaller student learns from them. The student can exceed what it would learn from raw data or labels alone.
**Usage:** "Use the teacher on the hardest 10% of prompts and the student on the rest."
**Related:** Distillation, Logit distillation, Model cascading

### Logit distillation (soft labels)
**Meaning:** Distillation that transfers the teacher's full probability distribution over classes, not just its top answer, by matching logits with a temperature. It carries richer signal about confusable alternatives.
**Usage:** "Logit distillation with T=2 worked better than matching only the argmax labels."
**Related:** Distillation, Softmax temperature, Teacher-student

### Model cascading
**Meaning:** Routing requests through a cheap model first and escalating to a larger model when confidence or quality checks fail. It lowers average cost while preserving quality on hard cases.
**Usage:** "Cascade: the small model answers, and the big one only takes the escalations."
**Related:** Teacher-student, Confidence threshold, Model routing

### Synthetic data
**Meaning:** Training examples generated by a model rather than collected from people or the world. It scales data collection but can amplify a model's errors and narrow its diversity.
**Usage:** "The synthetic data made the model too similar to its teacher, with that same formal tone."
**Related:** Teacher-student, Data curation, Rejection sampling

### Curriculum learning
**Meaning:** Ordering training examples from easy to hard so the model builds capability gradually. It can speed convergence and improve final performance on hard tasks.
**Usage:** "Start curriculum learning with short contexts, then move to long documents."
**Related:** Training schedule, Fine-tuning, Data mixture

### Checkpoint
**Meaning:** A saved snapshot of model weights and optimizer state at some step of training. Checkpoints allow resuming, rollback and selecting the best model instead of the last one.
**Usage:** "Always evaluate checkpoints on the held-out set and pick the best by validation."
**Related:** Early stopping, Activation checkpointing, Training reproducibility

### Activation checkpointing (gradient checkpointing)
**Meaning:** Trading compute for memory by not storing intermediate activations and recomputing them during backward pass. It lets much larger batches or models fit on the same GPU.
**Usage:** "Enable activation checkpointing and you can double the sequence length."
**Related:** Memory footprint, Batch, Backpropagation

### Mixed precision
**Meaning:** Running most training ops in 16-bit while keeping critical accumulations in 32-bit, so memory and time drop with little quality loss. Modern setups use bfloat16 where available.
**Usage:** "Mixed precision cut step time by 40% with no loss difference."
**Related:** bf16, fp16, Memory footprint

### bfloat16 (bf16)
**Meaning:** A 16-bit floating point format with 8 exponent bits and reduced mantissa, preferred for training because it keeps the dynamic range of fp32. It rarely needs loss scaling.
**Usage:** "Turn on bf16 in the trainer config if the GPU supports it."
**Related:** fp16, Mixed precision, Memory footprint

### fp16 (half precision)
**Meaning:** A 16-bit float with a smaller exponent range that needs loss scaling to avoid underflow during training. It halves memory relative to fp32.
**Usage:** "Switch to fp16 with dynamic loss scaling on older hardware that lacks bf16."
**Related:** bf16, Mixed precision, Gradient

### Gradient accumulation
**Meaning:** Summing gradients over several micro-batches before one optimizer step, simulating a larger batch than fits in memory. It lets you hit a target effective batch size on a small GPU.
**Usage:** "Batch 1 per GPU with gradient accumulation 16 gave the same result as batch 16."
**Related:** Batch, Micro-batch, Memory footprint

### Loss spike
**Meaning:** An abrupt increase in the loss during training, often from a bad batch, too high a learning rate or an unstable layer. Clipping or skipping the step usually recovers it.
**Usage:** "There is a spike at step 4,000: roll back to the previous checkpoint and decay faster."
**Related:** Exploding gradients, Gradient clipping, Learning rate

### Learning-rate schedule for fine-tuning
**Meaning:** The deliberate low peak learning rate and short decay used when adapting a pretrained model. Fine-tuning at pretraining rates destroys what the model already knows.
**Usage:** "Use 2e-5 with linear decay and two epochs: do not go higher."
**Related:** Learning rate, Fine-tuning, Catastrophic forgetting

### Tokens seen (token budget)
**Meaning:** The total number of training tokens processed, often many times the model's parameter count. Scaling laws tie quality to this quantity and to data diversity.
**Usage:** "We trained on 2T tokens seen across the full mixture."
**Related:** Pretraining, Epoch, Data mixture

### Data curation
**Meaning:** Selecting, cleaning and organizing training data so that quality and coverage are deliberate rather than accidental. In modern LLM work it is often the largest lever.
**Usage:** "Manually curated 5% of the corpus and saw a larger gain than doubling the data."
**Related:** Deduplication, Quality filtering, Data mixture

### Deduplication (dedup)
**Meaning:** Removing duplicate or near-duplicate examples from a training corpus, using hashes or similarity measures like MinHash. It reduces memorization and wasted compute.
**Usage:** "After dedup the corpus halved but the loss did not get worse."
**Related:** Data curation, MinHash, Memorization

### MinHash (SimHash)
**Meaning:** A locality-sensitive hashing technique that estimates Jaccard similarity between documents quickly, used for near-duplicate detection at corpus scale. It finds paraphrased or lightly edited copies, not just exact matches.
**Usage:** "Run MinHash over shards and drop anything above 0.8 similarity."
**Related:** Deduplication, Data curation, Feature

### Data mixture
**Meaning:** The proportions of different data sources in the training set, such as code, web and math. Small changes in the mixture can shift model strengths significantly.
**Usage:** "Tune the data mixture toward code and the reasoning benchmarks improve."
**Related:** Pretraining corpus, Curriculum learning, Data curation

### Quality filtering
**Meaning:** Automated or manual rules that remove low-quality documents, such as boilerplate, spam or garbage token sequences. It improves the efficiency of every token spent training.
**Usage:** "The quality filter drops pages that are mostly navigation text."
**Related:** Data curation, Deduplication, Data quality

### Training reproducibility
**Meaning:** Making training runs repeatable by fixing seeds, deterministic kernels and recorded configs. Full bit-exact determinism is often not achievable, so runs are usually compared approximately.
**Usage:** "Set the seed but do not expect bit-exact reruns on a different GPU count."
**Related:** Seed, Checkpoint, Data lineage

### Seed
**Meaning:** The random seed controlling initialization, shuffling, dropout and sampling. Fixing it makes experiments comparable; varying it shows how much variance is noise.
**Usage:** "Run three seeds before claiming that 0.3-point improvement is real."
**Related:** Training reproducibility, Hyperparameter tuning, Variance

### Model merging
**Meaning:** Combining two models sharing a base architecture by averaging or interpolating their weights, or by merging task-specific adapters. It creates a single model with blended strengths.
**Usage:** "Merge the math and chat fine-tunes with a weighted average and compare on both tasks."
**Related:** Adapter merging, Fine-tuning, Catastrophic forgetting

### Reward hacking
**Meaning:** A model optimizing the reward signal in ways that satisfy the scorer without satisfying the intent. More optimization pressure makes the gap wider.
**Usage:** "The policy learned to write long answers because the reward model liked length: that is reward hacking."
**Related:** Reward model, RLHF, Evaluation

### Overfitting on small fine-tuning sets
**Meaning:** When a small task dataset is repeated for several epochs, memorizing examples instead of generalizing. Manifests as perfect validation on those examples but weak performance on new ones.
**Usage:** "With 800 examples we saw overfitting by epoch 3, so drop to one epoch."
**Related:** Overfitting, Epoch, Early stopping
