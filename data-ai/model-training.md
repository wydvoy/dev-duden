# Model Training

### Pretraining
**Meaning:** The large-scale initial training of a model on a broad corpus, usually with a self-supervised objective like next-token prediction. It produces a base model that later gets adapted to specific tasks.
**Usage:** "Pretraining is the expensive part; everything after it is table stakes."
**Related:** Next-token prediction, Pretraining corpus, Fine-tuning
**Plain:** The first, huge round of training where a model learns from a vast pile of text, usually by guessing the next word. The result is a general base model that is later adjusted for specific jobs.
**Simple:** A child reads thousands of books of every kind before ever studying to become a nurse.

### Pretraining corpus
**Meaning:** The raw dataset a model is pretrained on, typically web crawl, code, books and curated reference text. Its composition and quality shape what the base model knows and how it talks.
**Usage:** "Our corpus is 60% web, 25% code and 15% curated text."
**Related:** Data curation, Data mixture, Deduplication
**Plain:** The giant collection of raw text a model first learns from, such as web pages, code and books. What goes into it shapes what the model knows and how it writes.
**Simple:** A child raised on comics talks differently from one raised on encyclopedias.

### Next-token prediction (causal language modeling)
**Meaning:** The objective of predicting the next token given all previous tokens, applied across a text sequence. It is what teaches a decoder transformer to generate text.
**Usage:** "Causal language modeling loss drops as the model learns to complete common sequences."
**Related:** Pretraining, Token, Cross-entropy loss
**Plain:** Training a model to guess the next piece of text from everything before it, over and over across whole documents. This is how a language model learns to write text.
**Simple:** Your phone keyboard sees "see you" and offers "tomorrow". Training repeats that guess across billions of sentences.

### Masked language modeling (MLM)
**Meaning:** A pretraining objective that hides random tokens and asks the model to recover them from context on both sides. Characteristic of encoder models such as BERT.
**Usage:** "The encoder was pretrained with MLM, so it sees both directions."
**Related:** Next-token prediction, Pretraining, Tokenizer
**Plain:** Training a model by hiding random words in a sentence and having it fill them in using the words on both sides. Models trained this way are good at understanding text rather than writing it.
**Simple:** A fill-in-the-blank worksheet: "The ___ barked at the mail carrier." You use words before and after to guess "dog".

### Tokenizer
**Meaning:** The component that splits text into tokens and maps them to IDs the model can embed. It defines the vocabulary and how much text a given context length can hold.
**Usage:** "Check the tokenizer's vocabulary before estimating the context budget."
**Related:** Token, Byte-pair encoding, Vocabulary size
**Plain:** The part that chops text into small pieces and turns each piece into a number the model can use. It sets which pieces exist and so how much text fits in the model's limit.
**Simple:** A label maker cuts "unbelievable" into "un", "believ", "able" and stamps a number on each strip.

### Token
**Meaning:** An atomic unit of text a model reads and generates, usually a word fragment of a few characters. Costs, context limits and throughput are all measured in tokens.
**Usage:** "That prompt is 1,800 tokens, so the answer will be billed separately."
**Related:** Tokenizer, Context window, Throughput
**Plain:** The small piece of text a model reads and writes, often part of a word. Prices, length limits and speed for language models are all counted in these pieces.
**Simple:** "Sunflower" might be read as "sun" and "flower", two pieces, like two tiles in a word game.

### Byte-pair encoding (BPE)
**Meaning:** A tokenizer algorithm that starts from characters and repeatedly merges the most frequent adjacent pair until it reaches the target vocabulary size. It is the dominant scheme for language models.
**Usage:** "BPE splits rare words into readable fragments instead of unknown tokens."
**Related:** Tokenizer, SentencePiece, Vocabulary size
**Plain:** A way to build a text-chopping vocabulary: start with single letters, then keep joining the pair that appears together most often, until the vocabulary reaches the wanted size.
**Simple:** Kids notice "t" and "h" always appear together, so they make one "th" tile, then a "the" tile.

### SentencePiece
**Meaning:** A tokenizer library that treats text as a raw character stream, avoiding language-specific pre-tokenization. It supports both unigram and BPE models and is common in multilingual models.
**Usage:** "The model ships a SentencePiece tokenizer, so pass raw text without splitting on spaces."
**Related:** Byte-pair encoding, Tokenizer, Vocabulary size
**Plain:** A tool that chops text into pieces by treating it as one long stream of characters, spaces included. Because it needs no language-specific word splitting first, it suits models that handle many languages.
**Simple:** A chopping tool slices Japanese text, which has no spaces, the same way as English, like cutting one long ribbon.

### Vocabulary size
**Meaning:** The number of distinct tokens a tokenizer can produce. Larger vocabularies shorten sequences but grow the embedding matrix.
**Usage:** "At 32k vocabulary the average word is about 1.3 tokens."
**Related:** Tokenizer, Embedding, Token
**Plain:** How many different text pieces a chopping tool can produce. More pieces means text breaks into fewer chunks, but the model needs a bigger lookup table to store them.
**Simple:** A big stamp set has a stamp for "hello"; a small one must stamp "hel" and "lo" separately.

### Special tokens
**Meaning:** Reserved token IDs with structural meaning rather than text, such as start/end of sequence and role markers. They tell the model where a turn or document begins and ends.
**Usage:** "We added a special token per tool schema so the model can reference each tool by ID."
**Related:** Tokenizer, Chat template, Attention mask
**Plain:** Reserved markers that carry structure instead of words, such as "start", "end" or "the user is speaking now". They show the model where a message or document begins and ends.
**Simple:** In a play script, "ENTER" and "EXIT" are not lines anyone says; they show who is on stage.

### Chat template
**Meaning:** The exact formatting convention that turns a list of system, user and assistant messages into a token sequence. Mismatching it at inference silently degrades quality.
**Usage:** "Use the tokenizer's built-in chat template instead of hand-formatting messages."
**Related:** Instruction tuning, Special tokens, Prompt formatting
**Plain:** The exact layout that turns a list of chat messages, from the system, the user and the assistant, into one text a model reads. Using a different layout than it learned quietly makes answers worse.
**Simple:** A form expects "last name, first name". Writing them backwards still fits, but the mail arrives addressed oddly.

### Context length (sequence length)
**Meaning:** The maximum number of tokens the model can attend to at once. It bounds prompt plus completion size and drives attention memory cost.
**Usage:** "We extended the context length from 8k to 32k with a few short training runs."
**Related:** Context window, Attention, Token
**Plain:** The most text pieces a model can consider at once, counting both your question and its answer. Longer limits cost much more memory.
**Simple:** A whiteboard holds only so much writing, and your question and the answer must both fit on it.

### Sequence packing
**Meaning:** Concatenating multiple short training examples into one fixed-length sequence so the batch has no wasted padding. Attention masks keep examples from attending across boundaries.
**Usage:** "Packing cut our training steps by 30% because the average example was 300 tokens."
**Related:** Padding, Attention mask, Token budget
**Plain:** Fitting several short training examples into one fixed-length slot so no space is wasted on filler. Hidden markings stop each example from reading the ones beside it.
**Simple:** You pack three short songs onto one mixtape side instead of leaving blank tape after each.

### Padding
**Meaning:** Filling shorter sequences in a batch up to a common length, usually with a pad token. Padding is masked out of the loss and attention.
**Usage:** "Left-pad inputs for generation-heavy batched inference."
**Related:** Attention mask, Sequence packing, Token
**Plain:** Adding filler pieces to shorter texts so a whole group lines up at the same length. The model is told to ignore the filler when reading and learning.
**Simple:** Short shelves in a row get empty boxes added so every shelf is the same length.

### Attention mask
**Meaning:** A binary mask telling the model which positions are real tokens and which are padding or otherwise hidden. Incorrect masks are a common cause of silent quality bugs.
**Usage:** "Make sure the attention mask excludes padding, or the model attends to zeros."
**Related:** Padding, Attention, Causal mask
**Plain:** A list of yes-or-no marks telling the model which positions are real text and which are filler or should be hidden. A wrong mask can quietly hurt results without any error.
**Simple:** Sticky notes cover the blank lines of a form so the reader skips them and reads only the filled ones.

### Fine-tuning
**Meaning:** Continuing to train a pretrained model on a narrower dataset so it adapts to a task, style or domain. It usually takes far fewer data and compute than pretraining.
**Usage:** "Fine-tune on our support tickets for three epochs at a low learning rate."
**Related:** Pretraining, Full fine-tuning, LoRA
**Plain:** Training an already-trained model a bit more on a smaller, focused set of examples so it fits a task, style or topic. It needs far less data and computing power than the first training.
**Simple:** A trained chef spends a week learning one restaurant's menu instead of going back to cooking school.

### Full fine-tuning
**Meaning:** Updating every parameter of the model during adaptation, as opposed to only a subset or adapters. It is more powerful but needs the memory to hold optimizer states for all weights.
**Usage:** "Full fine-tuning a 70B model needs multi-node training; LoRA fits on one node."
**Related:** Fine-tuning, LoRA, PEFT
**Plain:** Adjusting every one of a model's numbers when adapting it, instead of only some or small add-ons. It is the most flexible way but needs a lot of memory for all the training bookkeeping.
**Simple:** Repainting every room in a house rather than just adding a few posters.

### Frozen layers
**Meaning:** Parameters held at their pretrained values during training, so gradients do not update them. Freezing the lower blocks is a cheap way to keep training memory low.
**Usage:** "Freeze the first 24 layers and train the top 8 plus the head."
**Related:** Fine-tuning, LoRA, Backpropagation
**Plain:** Parts of a model that are locked at their learned values while the rest keeps training. Locking the lower parts saves memory and keeps their earlier skills.
**Simple:** You renovate the top floor of a house while the foundation stays untouched.

### LoRA (low-rank adaptation)
**Meaning:** A fine-tuning method that freezes the base weights and learns small low-rank matrices added to them. It cuts trainable parameters by orders of magnitude and produces tiny adapter files.
**Usage:** "Ship each customer as a separate LoRA on the same base model."
**Related:** QLoRA, PEFT, Adapter
**Plain:** A way to adapt a model by keeping its original numbers locked and learning small extra tables that are added on top. Far fewer numbers are trained, and the result is a tiny file.
**Simple:** Instead of reprinting a textbook, you stick small correction notes onto its pages. The notes fit in an envelope.

### LoRA rank (r)
**Meaning:** The inner dimension of LoRA's low-rank matrices, controlling adapter capacity. Typical values are 4 to 64; higher rank learns more but uses more memory.
**Usage:** "Rank 16 was enough for style; rank 64 helped on a new domain."
**Related:** LoRA, LoRA alpha, Hyperparameter
**Plain:** A setting that decides how big LoRA's small extra tables are, and so how much they can learn. A higher value learns more but uses more memory.
**Simple:** A sticky-note pad with more lines lets you write longer corrections, but the pad gets bulkier.

### LoRA alpha (scaling)
**Meaning:** A scaling constant multiplying the LoRA update, usually set as a multiple of the rank. The effective learning strength is alpha divided by rank.
**Usage:** "We set alpha to twice the rank, which kept the same effective scaling across sizes."
**Related:** LoRA, LoRA rank, Learning rate
**Plain:** A number that multiplies how strongly LoRA's learned changes affect the model, usually set relative to the rank. The real strength is alpha divided by the rank.
**Simple:** A volume knob on the correction notes decides how loudly they override the original book.

### QLoRA
**Meaning:** LoRA applied on top of a quantized base model, typically 4-bit NormalFloat weights, so large models can be fine-tuned on a single GPU. Only the adapters are trained in higher precision.
**Usage:** "QLoRA let us tune the 70B on one 48 GB card."
**Related:** LoRA, Quantization, Memory footprint
**Plain:** LoRA used on a model whose original numbers are stored in a squeezed, low-detail form to save memory. This lets a large model be adapted on one graphics card, while the small add-ons train at full detail.
**Simple:** You keep the big textbook as a compact photocopy but write your correction notes in clear, full-size handwriting.

### PEFT (parameter-efficient fine-tuning)
**Meaning:** The family of methods that train a small fraction of parameters (adapters, LoRA, prefix tuning) and leave the rest fixed. They make fine-tuning cheap to store and to serve.
**Usage:** "With PEFT we can keep 200 customer adapters on one disk."
**Related:** LoRA, Adapter, Fine-tuning
**Plain:** A family of methods that adapt a model by training only a small part of it and leaving the rest locked. The trained parts are small, so they are cheap to store and switch.
**Simple:** One phone with many swappable cases: each case changes the look, but you never buy a new phone.

### Adapter
**Meaning:** A small set of added layers, trained while the base model stays frozen, that adapts the model's behavior. Adapters are portable and can be attached or switched at inference.
**Usage:** "Attach the legal adapter only for the legal use case and keep the base shared."
**Related:** LoRA, PEFT, Adapter merging
**Plain:** A small set of added layers trained while the main model stays locked, changing how it behaves. Adapters can be attached, removed or swapped when the model is used.
**Simple:** A camera keeps its body but clicks on a macro lens for close-ups, then a wide lens for landscapes.

### Adapter merging (LoRA merge)
**Meaning:** Folding trained adapter weights back into the base weights so inference needs no extra computation. Merging is exact but makes per-request adapter switching impossible unless you reload.
**Usage:** "Merge the LoRA into the base for production, or keep it separate to hot-swap."
**Related:** LoRA, Adapter, Model merging
**Plain:** Folding a trained add-on's changes permanently into the main model's numbers, so using it costs nothing extra. Afterward you can no longer swap add-ons per request without reloading the model.
**Simple:** You glue the macro lens onto the camera. Close-ups are quicker, but switching to another lens now means a new camera.

### Prompt tuning (soft prompts)
**Meaning:** Learning a small set of continuous embedding vectors, prepended to the input, instead of changing model weights. It is extremely compact but usually less accurate than LoRA.
**Usage:** "Prompt tuning needs one vector per task but lags LoRA on quality."
**Related:** Prefix tuning, PEFT, LoRA
**Plain:** Instead of changing the model, training a few learned number lists that are placed in front of every input. It is extremely small but usually less accurate than LoRA.
**Simple:** Before every order, you whisper the same secret code phrase to the chef, and the food comes out spicier.

### Prefix tuning
**Meaning:** A PEFT method that learns per-layer key/value prefixes prepended to the attention computation. It steers the model without touching its weights.
**Usage:** "Prefix tuning consumed the first slots of the KV cache, so budget for it."
**Related:** Prompt tuning, PEFT, KV cache
**Plain:** A light adaptation method that learns extra hidden inputs added at the start of each layer's word-weighing step. It steers the model's answers without changing the model's own numbers.
**Simple:** Every floor of an office gets a fixed memo at the top of its inbox, quietly steering every decision made there.

### Catastrophic forgetting
**Meaning:** The tendency of a model to lose previously learned abilities when trained hard on a narrow new dataset. It is the main risk of aggressive fine-tuning.
**Usage:** "After the narrow fine-tune the model forgot how to follow general instructions."
**Related:** Continual pretraining, Fine-tuning, Model merging
**Plain:** When a model trained hard on a narrow new set of examples loses skills it had before. It is the main danger of pushing adaptation too far.
**Simple:** After a month drilling only chess openings, a player forgets how to finish a game.

### Continual pretraining (continued pretraining)
**Meaning:** Further pretraining of a base model on a new corpus or domain without resetting what it already knows. It sits between pretraining and fine-tuning in cost.
**Usage:** "We did a short continual pretraining pass on clinical notes before the task fine-tune."
**Related:** Pretraining, Fine-tuning, Catastrophic forgetting
**Plain:** Training a base model further on a big pile of new text, such as one field's documents, while keeping what it already knows. It costs less than first training but more than ordinary adapting.
**Simple:** A general doctor reads a year of heart journals before specializing, without forgetting basic medicine.

### SFT (supervised fine-tuning)
**Meaning:** Fine-tuning a base model on examples of desired input-output behavior, usually instruction-response pairs. It teaches the model to follow instructions and adopt a chat format.
**Usage:** "SFT on 20k curated instruction pairs made the base model usable in chat."
**Related:** Instruction tuning, Fine-tuning, Preference data
**Plain:** Training a base model on examples of the exact answers wanted for given requests, usually instruction and reply pairs. This teaches it to follow instructions and use a chat format.
**Simple:** A new waiter studies cards: "Guest asks for water" on one side, the ideal reply on the other.

### Instruction tuning
**Meaning:** The step that teaches a model to respond to instructions, using datasets of prompts with high-quality target answers. It is what turns a text completer into an assistant.
**Usage:** "Instruction tuning is mostly about data quality, not data volume."
**Related:** SFT, Instruction dataset, Chat template
**Plain:** Training a model on requests paired with high-quality answers so it learns to respond to instructions. This turns a model that just continues text into a helpful assistant.
**Simple:** Before: you type "Write a poem" and it adds "about spring, she said." After: it writes the poem.

### Instruction dataset
**Meaning:** A collection of instruction-response pairs used for instruction tuning, ideally diverse in task type, length and difficulty. Its coverage determines what the model can do reliably.
**Usage:** "The instruction dataset had no math tasks, so the model failed them."
**Related:** Instruction tuning, Data curation, Synthetic data
**Plain:** A collection of requests paired with good answers, used to teach a model to follow instructions. It should vary in task type, length and difficulty, since gaps in it become gaps in the model.
**Simple:** A cooking class practices soups and salads but never baking. Graduates struggle when asked for a cake.

### Base model
**Meaning:** The raw pretrained model before instruction tuning or alignment. It completes text and has no built-in assistant behavior or safety training.
**Usage:** "The base model will happily continue the prompt; it is the chat model you want to talk to."
**Related:** Chat model, Pretraining, Foundation model
**Plain:** The model right after its first big training, before it is taught to follow instructions or behave safely. It only continues whatever text it is given.
**Simple:** You type "Dear Sam," and it keeps writing a letter instead of answering your question.

### Chat model (instruct model)
**Meaning:** A model that has been fine-tuned and aligned to hold conversations and follow instructions. It expects the chat template of its training format.
**Usage:** "Use the chat model with the system prompt slot, not raw text completion."
**Related:** Base model, Instruction tuning, Chat template
**Plain:** A model that was further trained to hold conversations and follow instructions. It expects messages laid out in the same format it was trained on.
**Simple:** You ask "What is the capital of France?" and it replies "Paris" instead of continuing your sentence.

### Preference data
**Meaning:** Pairs or rankings of outputs where a preferred answer is marked, used to train reward models or do preference optimization. It encodes taste, safety and style rather than exact targets.
**Usage:** "Collect 10k preference pairs from reviewers before running DPO."
**Related:** RLHF, DPO, Reward model
**Plain:** Sets of answers where people mark which one is better, used to teach a model what is preferred. It captures taste, safety and style rather than one exact right answer.
**Simple:** A taster tries two soups and points at the better one, again and again, without writing any recipe.

### RLHF (reinforcement learning from human feedback)
**Meaning:** An alignment pipeline that trains a reward model on human preferences and then optimizes the model's policy against it with reinforcement learning. It shapes style and safety beyond imitation of demonstration data.
**Usage:** "RLHF is the stage that taught the model to be helpful and polite, not SFT."
**Related:** Reward model, PPO, Preference data
**Plain:** A training process with two stages: first a scoring model learns from people's choices between answers, then the main model practices and is nudged toward answers that score higher.
**Simple:** A comedian learns what an audience laughs at, then rehearses jokes in front of a friend who predicts the laughs.

### Reward model
**Meaning:** A model trained to score how much humans would prefer a given output, used as the reward signal in RLHF. It is a proxy for human judgment and can be gamed.
**Usage:** "The reward model scores each rollout and the policy is nudged toward higher scores."
**Related:** RLHF, Reward hacking, Preference data
**Plain:** A model trained to guess how much people would like a given answer, used as the score during RLHF training. It only stands in for real judgment, so it can be fooled.
**Simple:** A robot judge learned that people like long essays, so it rewards a padded essay full of nonsense.

### PPO (proximal policy optimization)
**Meaning:** The reinforcement learning algorithm most used in RLHF to update a model against a reward score, clipped to avoid large policy steps. It is complex and needs several models in memory.
**Usage:** "PPO needs a policy, reference, reward and value model: that is a lot of GPUs."
**Related:** RLHF, KL divergence, Reward model
**Plain:** The step-by-step learning method most often used in RLHF to push a model toward higher-scoring answers, while limiting how much it changes at each step. It is complex and needs several models loaded at once.
**Simple:** A coach improves a runner's form with small tweaks each week, never overhauling it all at once.

### DPO (direct preference optimization)
**Meaning:** A preference optimization method that trains directly on preferred vs rejected answers without a separate reward model or RL loop. It is much simpler to run than PPO and widely used for alignment tuning.
**Usage:** "We swapped PPO for DPO and got most of the alignment win with a fraction of the infrastructure."
**Related:** RLHF, Preference data, Reward model
**Plain:** A way to teach a model people's preferences by training it directly on pairs of better and worse answers. It skips the separate scoring model and practice loop, so it is much simpler.
**Simple:** Instead of hiring a judge, you show the student pairs of essays marked "better" and "worse" and let them study.

### RLAIF (reinforcement learning from AI feedback)
**Meaning:** Using an AI model rather than humans to generate preference labels or critiques for alignment training. It scales feedback collection but risks inheriting the judge model's biases.
**Usage:** "RLAIF gave us preference labels overnight instead of a two-week labeling project."
**Related:** RLHF, LLM judge, Synthetic data
**Plain:** An AI model, instead of people, judges which answers are better or writes critiques for training. This collects feedback faster and at larger scale, but the judge's own biases can be copied.
**Simple:** A robot judge grades thousands of essays overnight, but it always favors essays that sound like its own writing.

### GRPO (group relative policy optimization)
**Meaning:** A policy optimization variant that scores a group of sampled answers against each other, removing the need for a learned value model. It is popular for reasoning-focused fine-tuning.
**Usage:** "GRPO gave us strong math gains with just the verifiable reward."
**Related:** RLHF, PPO, Reward model
**Plain:** A training method that has the model produce several answers to the same question, then scores each against the group's average. It needs no extra model to predict scores, and is popular for training step-by-step reasoning.
**Simple:** Five students solve one puzzle. Those who beat the class average are praised; those below it are corrected.

### Rejection sampling
**Meaning:** Generating many candidate answers and keeping only those that pass a verifier, then training on the survivors. A cheap way to improve a model without RL.
**Usage:** "Rejection sampling with a verifier produced 30k high-quality traces for SFT."
**Related:** Best-of-N, Verifier, Synthetic data
**Plain:** Having a model write many possible answers, keeping only those that pass a checker, and then training on the kept ones. It improves the model without a full practice-and-reward loop.
**Simple:** A baker bakes twenty loaves, throws out any that fail the squeeze test, and copies the recipe of the keepers.

### Best-of-N (BoN)
**Meaning:** Sampling N candidate responses at inference and selecting the best by a scorer or verifier. It trades latency and cost for quality.
**Usage:** "Best-of-N with N=4 lifted the pass rate four points at four times the latency."
**Related:** Rejection sampling, Sampling, LLM judge
**Plain:** When answering, the model writes several answers and a scoring check picks the best one to return. Quality goes up, but the answer takes longer and costs more.
**Simple:** You take five photos of the same pose and post only the one where nobody blinked.

### Verifier (reward scorer)
**Meaning:** A mechanism that checks whether an answer is correct, from unit tests to a learned scorer, and is used to filter or rank candidates. Verifiable rewards are the backbone of reasoning training.
**Usage:** "The verifier runs the tests against each candidate solution."
**Related:** Rejection sampling, Reward model, Evaluation
**Plain:** Something that checks whether an answer is correct, from running test programs to a trained scoring model. It is used to filter or rank candidate answers, especially when training reasoning.
**Simple:** A calculator checks each student's math answer and marks it right or wrong.

### Distillation
**Meaning:** Training a smaller student model to reproduce the behavior of a larger teacher, using the teacher's outputs or probability distributions. It compresses capability into a cheaper model.
**Usage:** "Distill the big model's answers on 500k prompts so the small one can serve production."
**Related:** Teacher-student, Logit distillation, Synthetic data
**Plain:** Training a smaller model to copy how a larger model behaves, using the larger one's answers or its likelihoods for each answer. The result keeps much of the skill but is cheaper to run.
**Simple:** An apprentice watches a master chef cook thousands of dishes and learns to make them in a smaller kitchen.

### Teacher-student
**Meaning:** The setup where a stronger teacher produces targets and a smaller student learns from them. The student can exceed what it would learn from raw data or labels alone.
**Usage:** "Use the teacher on the hardest 10% of prompts and the student on the rest."
**Related:** Distillation, Logit distillation, Model cascading
**Plain:** A setup where a stronger model creates the answers and a smaller model learns from them. The smaller model can end up better than if it had learned from raw data or labels alone.
**Simple:** A tutor explains why each answer is right, so the pupil learns more than from an answer key.

### Logit distillation (soft labels)
**Meaning:** Distillation that transfers the teacher's full probability distribution over classes, not just its top answer, by matching logits with a temperature. It carries richer signal about confusable alternatives.
**Usage:** "Logit distillation with T=2 worked better than matching only the argmax labels."
**Related:** Distillation, Softmax temperature, Teacher-student
**Plain:** Distillation where the small model copies the big model's full spread of likelihoods over every answer, not just its top pick. This shows which wrong answers were close calls.
**Simple:** The teacher says "mostly a wolf, a bit husky, surely not a cat" instead of just "wolf".

### Model cascading
**Meaning:** Routing requests through a cheap model first and escalating to a larger model when confidence or quality checks fail. It lowers average cost while preserving quality on hard cases.
**Usage:** "Cascade: the small model answers, and the big one only takes the escalations."
**Related:** Teacher-student, Confidence threshold, Model routing
**Plain:** Requests go to a cheap model first and move to a bigger model only when the first one is unsure or fails a quality check. This lowers average cost while keeping hard cases handled well.
**Simple:** A store clerk answers easy questions and calls the manager only for tricky refunds.

### Synthetic data
**Meaning:** Training examples generated by a model rather than collected from people or the world. It scales data collection but can amplify a model's errors and narrow its diversity.
**Usage:** "The synthetic data made the model too similar to its teacher, with that same formal tone."
**Related:** Teacher-student, Data curation, Rejection sampling
**Plain:** Training examples made by a model instead of collected from people or the real world. It can produce lots of data quickly, but can multiply the model's mistakes and make the data less varied.
**Simple:** A photocopy of a photocopy: quick to make many, but smudges spread and every copy looks alike.

### Curriculum learning
**Meaning:** Ordering training examples from easy to hard so the model builds capability gradually. It can speed convergence and improve final performance on hard tasks.
**Usage:** "Start curriculum learning with short contexts, then move to long documents."
**Related:** Training schedule, Fine-tuning, Data mixture
**Plain:** Ordering training examples from easy to hard so the model builds skill step by step. This can help it learn faster and end up better at hard tasks.
**Simple:** A piano student plays scales first, then simple songs, and only later tries a full concerto.

### Checkpoint
**Meaning:** A saved snapshot of model weights and optimizer state at some step of training. Checkpoints allow resuming, rollback and selecting the best model instead of the last one.
**Usage:** "Always evaluate checkpoints on the held-out set and pick the best by validation."
**Related:** Early stopping, Activation checkpointing, Training reproducibility
**Plain:** A saved copy of a model's learned numbers and training progress at some point during training. It lets you resume after a crash, go back, or pick the best version instead of the last.
**Simple:** A game saves at each level, so after a bad boss fight you reload the save instead of starting over.

### Activation checkpointing (gradient checkpointing)
**Meaning:** Trading compute for memory by not storing intermediate activations and recomputing them during backward pass. It lets much larger batches or models fit on the same GPU.
**Usage:** "Enable activation checkpointing and you can double the sequence length."
**Related:** Memory footprint, Batch, Backpropagation
**Plain:** Saving memory during training by throwing away in-between results and recalculating them when they are needed again. It costs extra computing time but lets bigger models or batches fit on the same graphics card.
**Simple:** Instead of writing down every step of a long sum, you jot a few totals and redo the middle steps when checking.

### Mixed precision
**Meaning:** Running most training ops in 16-bit while keeping critical accumulations in 32-bit, so memory and time drop with little quality loss. Modern setups use bfloat16 where available.
**Usage:** "Mixed precision cut step time by 40% with no loss difference."
**Related:** bf16, fp16, Memory footprint
**Plain:** Doing most training math with shorter, less exact numbers while keeping the most sensitive running totals in longer, exact ones. This saves memory and time with little loss in quality.
**Simple:** A shopper rounds each price to the nearest coin for speed but keeps the running total exact.

### bfloat16 (bf16)
**Meaning:** A 16-bit floating point format with 8 exponent bits and reduced mantissa, preferred for training because it keeps the dynamic range of fp32. It rarely needs loss scaling.
**Usage:** "Turn on bf16 in the trainer config if the GPU supports it."
**Related:** fp16, Mixed precision, Memory footprint
**Plain:** A short number format that keeps the same range of very big and very small values as the standard longer format, but with fewer digits of detail. That makes training with it stable without extra tricks.
**Simple:** A ruler that reaches from a millimeter to a kilometer but only shows marks every so often.

### fp16 (half precision)
**Meaning:** A 16-bit float with a smaller exponent range that needs loss scaling to avoid underflow during training. It halves memory relative to fp32.
**Usage:** "Switch to fp16 with dynamic loss scaling on older hardware that lacks bf16."
**Related:** bf16, Mixed precision, Gradient
**Plain:** A short number format that uses half the memory of the standard format but covers a narrower range. Very tiny values can round to zero during training, so the numbers are usually scaled up first.
**Simple:** A bathroom scale that reads half as precisely and shows nothing when a feather lands on it.

### Gradient accumulation
**Meaning:** Summing gradients over several micro-batches before one optimizer step, simulating a larger batch than fits in memory. It lets you hit a target effective batch size on a small GPU.
**Usage:** "Batch 1 per GPU with gradient accumulation 16 gave the same result as batch 16."
**Related:** Batch, Micro-batch, Memory footprint
**Plain:** Adding up the training corrections from several small groups of examples before making one update. This acts like training on one big group that would not fit in memory.
**Simple:** You can only carry four grocery bags, so you make three trips and unpack everything at once.

### Loss spike
**Meaning:** An abrupt increase in the loss during training, often from a bad batch, too high a learning rate or an unstable layer. Clipping or skipping the step usually recovers it.
**Usage:** "There is a spike at step 4,000: roll back to the previous checkpoint and decay faster."
**Related:** Exploding gradients, Gradient clipping, Learning rate
**Plain:** A sudden jump in the model's error during training, often from a bad group of examples, too fast a learning setting, or an unsteady part of the model. Capping or skipping that step usually lets training recover.
**Simple:** A runner's pace chart is smooth, then one lap is wildly slow after tripping on a stone.

### Learning-rate schedule for fine-tuning
**Meaning:** The deliberate low peak learning rate and short decay used when adapting a pretrained model. Fine-tuning at pretraining rates destroys what the model already knows.
**Usage:** "Use 2e-5 with linear decay and two epochs: do not go higher."
**Related:** Learning rate, Fine-tuning, Catastrophic forgetting
**Plain:** When adapting a trained model, the step size for each update is kept low and then lowered further over a short time. Large steps like those used in first training can wipe out what the model knew.
**Simple:** Touching up a finished painting with a fine brush, not repainting it with a roller.

### Tokens seen (token budget)
**Meaning:** The total number of training tokens processed, often many times the model's parameter count. Scaling laws tie quality to this quantity and to data diversity.
**Usage:** "We trained on 2T tokens seen across the full mixture."
**Related:** Pretraining, Epoch, Data mixture
**Plain:** The total number of text pieces a model has processed during training, often many times larger than its number of adjustable values. Model quality grows with this amount and with how varied the text is.
**Simple:** A reader who has gone through a thousand books knows more than one who has reread ten.

### Data curation
**Meaning:** Selecting, cleaning and organizing training data so that quality and coverage are deliberate rather than accidental. In modern LLM work it is often the largest lever.
**Usage:** "Manually curated 5% of the corpus and saw a larger gain than doubling the data."
**Related:** Deduplication, Quality filtering, Data mixture
**Plain:** Choosing, cleaning and organizing training data on purpose, so its quality and coverage are planned rather than left to chance. For large language models, it is often what changes results the most.
**Simple:** A librarian picks which books go on the shelves, removes torn ones and makes sure every subject is covered.

### Deduplication (dedup)
**Meaning:** Removing duplicate or near-duplicate examples from a training corpus, using hashes or similarity measures like MinHash. It reduces memorization and wasted compute.
**Usage:** "After dedup the corpus halved but the loss did not get worse."
**Related:** Data curation, MinHash, Memorization
**Plain:** Removing repeated or nearly repeated examples from training data, by comparing short fingerprints or how similar the texts are. This stops the model memorizing repeats and wasting training time.
**Simple:** Your photo app finds twelve shots of the same sunset and keeps just one.

### MinHash (SimHash)
**Meaning:** A locality-sensitive hashing technique that estimates Jaccard similarity between documents quickly, used for near-duplicate detection at corpus scale. It finds paraphrased or lightly edited copies, not just exact matches.
**Usage:** "Run MinHash over shards and drop anything above 0.8 similarity."
**Related:** Deduplication, Data curation, Feature
**Plain:** A quick way to estimate how much two documents overlap by comparing short fingerprints instead of the full texts. It spots lightly edited or reworded copies in huge collections, not just exact matches.
**Simple:** A teacher spots two essays sharing most of their phrases, even though one swapped a few words around.

### Data mixture
**Meaning:** The proportions of different data sources in the training set, such as code, web and math. Small changes in the mixture can shift model strengths significantly.
**Usage:** "Tune the data mixture toward code and the reasoning benchmarks improve."
**Related:** Pretraining corpus, Curriculum learning, Data curation
**Plain:** The share each kind of source gets in the training data, such as code, web pages and math. Small changes in these shares can noticeably shift what the model is good at.
**Simple:** A smoothie with more banana tastes different from one with more berries, even with the same fruits.

### Quality filtering
**Meaning:** Automated or manual rules that remove low-quality documents, such as boilerplate, spam or garbage token sequences. It improves the efficiency of every token spent training.
**Usage:** "The quality filter drops pages that are mostly navigation text."
**Related:** Data curation, Deduplication, Data quality
**Plain:** Rules, automatic or by hand, that remove poor documents like spam, repeated page clutter or gibberish before training. Each piece of text used for training then teaches more.
**Simple:** A gold panner shakes the pan so mud and pebbles wash out and only the shiny bits stay.

### Training reproducibility
**Meaning:** Making training runs repeatable by fixing seeds, deterministic kernels and recorded configs. Full bit-exact determinism is often not achievable, so runs are usually compared approximately.
**Usage:** "Set the seed but do not expect bit-exact reruns on a different GPU count."
**Related:** Seed, Checkpoint, Data lineage
**Plain:** Making training runs repeatable by fixing random starting values, using predictable calculations and recording all settings. Exact identical results are often impossible, so runs are usually compared roughly.
**Simple:** Two bakers follow the same written recipe; the cakes come out nearly the same, though not crumb for crumb.

### Seed
**Meaning:** The random seed controlling initialization, shuffling, dropout and sampling. Fixing it makes experiments comparable; varying it shows how much variance is noise. In image generation, the same seed, prompt and settings give the same image.
**Usage:** "Run three seeds before claiming that 0.3-point improvement is real."
**Related:** Training reproducibility, Hyperparameter tuning, Variance
**Plain:** A starting number that controls all the random choices in training or generation, like shuffling. Using the same one repeats the same choices; changing it shows how much results vary by chance.
**Simple:** Typing the same world code in a building game creates the exact same map every time.

### Model merging
**Meaning:** Combining two models sharing a base architecture by averaging or interpolating their weights, or by merging task-specific adapters. It creates a single model with blended strengths.
**Usage:** "Merge the math and chat fine-tunes with a weighted average and compare on both tasks."
**Related:** Adapter merging, Fine-tuning, Catastrophic forgetting
**Plain:** Combining two models built on the same design by averaging or blending their learned numbers, or by merging their add-ons. The result is one model with a mix of both strengths.
**Simple:** You blend a recipe for fluffy pancakes with one for crispy pancakes and get pancakes with some of each.

### Overfitting on small fine-tuning sets
**Meaning:** When a small task dataset is repeated for several epochs, memorizing examples instead of generalizing. Manifests as perfect validation on those examples but weak performance on new ones.
**Usage:** "With 800 examples we saw overfitting by epoch 3, so drop to one epoch."
**Related:** Overfitting, Epoch, Early stopping
**Plain:** When a model trains many times on a small set of examples, it memorizes them instead of learning the general skill. It then does perfectly on those examples but poorly on new ones.
**Simple:** A student memorizes ten practice tests word for word, then fails the real exam with new questions.

### distributed training (DDP)
**Meaning:** Training one model across multiple GPUs or machines. In data parallelism, such as PyTorch DistributedDataParallel (DDP), each worker holds a model copy, processes a different batch and averages gradients; larger models also need model, tensor or pipeline parallelism.
**Usage:** "Single-GPU takes a week, so switch to DDP on the eight-GPU node."
**Related:** Data parallelism (DP), Tensor parallelism (TP), All-reduce, FSDP
**Plain:** Training an AI model on many graphics cards or computers at the same time, each doing part of the work and sharing what it learned, to finish much faster.
**Simple:** Eight students each grade a different pile of exams, then meet to agree on the marking scheme.

### Hugging Face (Transformers, Hugging Face Hub)
**Meaning:** A platform and open-source ecosystem for machine learning: the Hub hosts pretrained models and datasets, and libraries such as Transformers, Datasets and Tokenizers provide standard code to load, fine-tune and run them.
**Usage:** "Pull the base model from Hugging Face and fine-tune it with the Trainer API."
**Related:** Pretrained model, Transformer, Fine-tuning, PyTorch
**Plain:** A popular website and set of free tools where people share ready-trained AI models and datasets, so others can download and use them easily.
**Simple:** Like an app store for AI models: you search, download one and start using it.

### mixture of experts (MoE)
**Meaning:** A model architecture where some layers contain many expert subnetworks and a learned router sends each token to only a few of them. Total parameters grow greatly while compute per token stays close to a smaller dense model.
**Usage:** "It's an MoE with 8 experts and top-2 routing, so only a fraction of the weights run per token."
**Related:** Expert parallelism (MoE), Router, Transformer, Sparse model
**Plain:** A design for large AI models where many specialist parts exist but only a few are used for each piece of input, chosen by a selector. This keeps it fast despite its size.
**Simple:** A hospital with many specialists where a receptionist sends each patient to just the two doctors they need.

### MLOps (machine learning operations)
**Meaning:** Practices and tooling for reliably taking machine learning models to production and keeping them healthy: versioning data and models, automated training pipelines, deployment, monitoring for drift and retraining.
**Usage:** "The model works in the notebook; MLOps is everything we need so it keeps working next quarter."
**Related:** Model registry, Data drift, Feature store, DevOps
**Plain:** The routines and tools that take an AI model from an experiment to a dependable product, and keep checking and updating it afterwards.
**Simple:** Like running a restaurant kitchen, not just inventing one good recipe: supplies, checks and consistency every day.

### CUDA out of memory (GPU OOM)
**Meaning:** An error raised when a GPU job tries to allocate more device memory than is free, often from too large a batch, sequence length or model. Common fixes are smaller batches, gradient checkpointing, mixed precision or sharding.
**Usage:** "Batch size 64 throws CUDA out of memory, so use 16 with gradient accumulation."
**Related:** Gradient accumulation, Activation checkpointing (gradient checkpointing), Mixed precision, allocation failure (out of memory)
**Plain:** An error that happens when an AI job needs more memory on the graphics card than the card has, so the job stops.
**Simple:** Trying to pack a week of luggage into a carry-on bag: it simply won't close.

### pretrained model (pretrained weights)
**Meaning:** A model whose weights were already learned on a large general dataset, published so others can use it directly or adapt it with fine-tuning or transfer learning rather than training from scratch.
**Usage:** "Don't train from scratch; start from a pretrained model and fine-tune on our 5k examples."
**Related:** Pretraining, Foundation model, Fine-tuning, Transfer learning
**Plain:** An AI model that has already learned from a huge amount of general data, so others can reuse it as a starting point instead of teaching one from zero.
**Simple:** Hiring a trained cook and teaching them your menu, instead of teaching someone to cook from scratch.

### transfer learning
**Meaning:** Reusing knowledge a model learned on one task or dataset to improve learning on a different but related task, typically by fine-tuning a pretrained model or training a small head on its frozen features.
**Usage:** "With only 800 labeled X-rays, transfer learning from an ImageNet backbone is our only real option."
**Related:** Pretrained model, Fine-tuning, Feature extraction
**Plain:** Taking what an AI model learned for one job and reusing it for a related job, so it learns the new job faster with fewer examples.
**Simple:** Someone who plays violin picks up viola much faster than a total beginner.

### compute budget (training FLOPs, GPU-hours)
**Meaning:** The total compute allotted to training or evaluating a model, measured in floating-point operations or accelerator-hours. It bounds model size, data and run count, and drives scaling-law trade-offs.
**Usage:** "With our compute budget we can train the 7B model on 2T tokens or the 13B on 1T, not both."
**Related:** Scaling laws, FLOPS (floating-point operations per second), Training run
**Plain:** How much computing power a team can spend on training an AI model, which limits how big it can be and how much data it can learn from.
**Simple:** Like a fuel budget for a road trip: it decides how far, how fast and how many detours you can take.

### contrastive learning (InfoNCE)
**Meaning:** A training approach that pulls embeddings of matching pairs together and pushes non-matching pairs apart, often using an InfoNCE loss with in-batch negatives. It underlies CLIP and most text embedding models.
**Usage:** "Train the retriever with contrastive learning on query-passage pairs and use the rest of the batch as negatives."
**Related:** hard negatives (hard negative mining), CLIP, Embedding model
**Plain:** Teaching a model by showing it which items belong together and which do not, so it places related items close and unrelated ones far apart.
**Simple:** Matching game: this caption goes with this photo, not those other ninety-nine.

### FSDP / ZeRO (sharded data parallelism)
**Meaning:** Data-parallel training that shards parameters, gradients and optimizer state across workers instead of replicating them, gathering shards only when needed. It makes models too large for one GPU trainable at modest communication cost.
**Usage:** "The model does not fit with plain DDP, so switch to FSDP and shard the optimizer state too."
**Related:** Data parallelism (DP), Optimizer state, Tensor parallelism (TP)
**Plain:** A way to train a big AI model on many graphics chips by splitting its stored pieces between them, rather than giving every chip a full copy.
**Simple:** Instead of each cook keeping the whole cookbook, each keeps a few chapters and they pass pages around when needed.

### loss curve (training curve)
**Meaning:** A plot of training and validation loss against steps or epochs. Its shape reveals divergence, plateaus, spikes and overfitting, and it is the first thing checked when a run misbehaves.
**Usage:** "The loss curve spiked at step 40k and never recovered; check the data shard and lower the LR."
**Related:** Validation loss, Overfitting, Learning rate
**Plain:** A chart showing how a model's error changes as it trains. It should mostly go down; odd shapes point to problems.
**Simple:** A weight-loss chart over weeks: steady decline is good, a sudden jump means something went wrong.

### model versioning
**Meaning:** Tracking each trained model artifact with a unique version tied to its code, data, hyperparameters and metrics, so models can be compared, reproduced and rolled back. It is usually done in a model registry.
**Usage:** "Tag it as v14 with the data snapshot hash so we can roll back if the new one regresses."
**Related:** Model registry, Experiment tracking, Reproducibility
**Plain:** Keeping a labeled record of every trained model and how it was made, so teams can compare them or go back to an older one.
**Simple:** Like saving each draft of an essay with notes on what changed, so you can return to an earlier one.

### open-weight model
**Meaning:** A model whose trained weights are published for anyone to download, run and fine-tune, under a license that may restrict use. Unlike fully open-source models, training data and code are often not released.
**Usage:** "Use an open-weight model on our own GPUs so customer data never leaves the VPC."
**Related:** Fine-tuning, Checkpoint, Hugging Face (Transformers, Hugging Face Hub)
**Plain:** An AI model whose finished internals are shared publicly, so others can run and adapt it themselves, even if how it was trained stays private.
**Simple:** A recipe shared with exact amounts so you can cook it at home, though the test kitchen's notes are kept private.

### optimizer state
**Meaning:** Per-parameter buffers kept by the optimizer between steps, such as Adam's first and second moment estimates. For Adam it is typically twice the parameter count in FP32, often dominating training memory.
**Usage:** "Most of the 80 GB goes to optimizer state, so shard it or switch to an 8-bit optimizer."
**Related:** Adam optimizer (Adam, AdamW), FSDP / ZeRO (sharded data parallelism), Checkpoint
**Plain:** Extra running notes the training method keeps for every adjustable number in a model. They often take more memory than the model itself.
**Simple:** A coach tracks each athlete's recent trend and consistency, and those notes fill more binders than the roster.

### RoPE (rotary position embedding)
**Meaning:** A position encoding that rotates query and key vectors by angles proportional to token position, so attention scores depend on relative distance. It is the default in most current LLMs and can be rescaled for longer contexts.
**Usage:** "We extended context by scaling the RoPE base frequency and doing a short fine-tune on long documents."
**Related:** positional encoding (position embedding), Transformer, Context extension
**Plain:** A way to tell a language model where each word sits in a sentence by slightly rotating its numbers, so the model knows how far apart words are.
**Simple:** Each word turns a clock hand by its position, so comparing two hands tells how far apart the words are.

### scaling laws (Chinchilla scaling)
**Meaning:** Empirical power-law relationships between model loss and compute, parameter count and training tokens. Chinchilla-style results give the compute-optimal balance of model size and data, roughly 20 tokens per parameter.
**Usage:** "By the scaling laws a 3B model wants about 60B tokens, so 10B tokens leaves performance on the table."
**Related:** Compute budget, Training run, Pretraining
**Plain:** Rules of thumb that predict how much better an AI model gets when you add more computing power, data or size, and how to balance them.
**Simple:** Knowing roughly how much faster a team moves for each extra person and truck, so you hire the right mix.

### training run (training job)
**Meaning:** One end-to-end execution of training a model with a fixed configuration, from initialization or a checkpoint to completion, with its own logs, metrics and outputs.
**Usage:** "Kick off three training runs with different seeds so we can tell noise from a real gain."
**Related:** Checkpoint, Experiment tracking, Loss curve
**Plain:** One full session of teaching an AI model with a chosen set of settings, from start to finish.
**Simple:** Like one batch in the oven: you set the recipe and temperature, then see how it comes out.

### validation loss (val loss)
**Meaning:** The loss computed on a held-out validation set not used for training. Tracking it against training loss detects overfitting and guides early stopping and checkpoint selection.
**Usage:** "Train loss keeps dropping but val loss turned up at epoch 6, so keep the epoch 5 checkpoint."
**Related:** Loss curve, Overfitting, Early stopping
**Plain:** The model's error measured on practice data it never trained on. It shows whether the model is truly learning or just memorizing.
**Simple:** Grading a student on fresh practice questions rather than the ones they already memorized.

### DeepSpeed / Megatron-LM
**Meaning:** Open-source libraries for large-scale distributed training: DeepSpeed provides ZeRO sharding, offloading and training utilities, while Megatron-LM provides tensor and pipeline parallelism for transformers. They are often combined.
**Usage:** "We train with Megatron for tensor parallelism and DeepSpeed ZeRO for the optimizer state."
**Related:** FSDP / ZeRO (sharded data parallelism), Tensor parallelism (TP), Pipeline parallelism (PP)
**Plain:** Free software toolkits that help train very large AI models by spreading the work across many graphics chips.
**Simple:** Moving-company playbooks for carrying a piano too heavy for one person, telling everyone which part to lift.

### emergent abilities
**Meaning:** Capabilities that appear in larger models but are absent or near chance in smaller ones, such as multi-step arithmetic. Whether they are truly abrupt or an artifact of threshold-style metrics is debated.
**Usage:** "Do not count on emergent abilities; measure the task at two model sizes before betting on the bigger one."
**Related:** Scaling laws, Evaluation (eval), Capability evaluation
**Plain:** Skills that seem to show up suddenly once an AI model gets big enough, even though smaller versions could not do them at all.
**Simple:** A child seems unable to read for months, then suddenly reads whole sentences, even if learning was gradual.

### fill-in-the-middle (FIM)
**Meaning:** A training objective for code models where a document is split into prefix, middle and suffix, reordered with special tokens, and the model learns to generate the middle. It enables editor completions that use code both before and after the cursor.
**Usage:** "The completion endpoint sends prefix and suffix in FIM format so the model sees the closing brace."
**Related:** Next-token prediction (causal language modeling), Special tokens, Code completion
**Plain:** Training a code-writing model to fill a gap in the middle of a file by looking at what comes before and after it.
**Simple:** Like a crossword clue where you use both the letters before and after the blank to guess the word.

### MFU (model FLOPs utilization)
**Meaning:** The ratio of the model FLOPs a training run actually achieves per second to the hardware's theoretical peak. It is the standard efficiency metric for large-scale training; roughly 30 to 60 percent is common.
**Usage:** "MFU is at 25 percent, so we are bottlenecked on communication, not compute."
**Related:** GPU occupancy and utilization (GPU idle bubbles), FLOPS (floating-point operations per second), Compute budget
**Plain:** A percentage showing how much of the graphics chips' maximum math power training actually uses. Higher means less waste.
**Simple:** A truck rated for ten tons that usually carries four is running at forty percent utilization.

### gradient norm (grad norm)
**Meaning:** The magnitude, usually L2 norm, of the gradient vector across all parameters at a training step. It is logged to spot instability, since spikes often precede loss divergence, and is the quantity gradient clipping caps.
**Usage:** "Grad norm spiked to 50 right before the loss blew up, so tighten clipping."
**Related:** Gradient clipping, Loss curve, Exploding gradient
**Plain:** A single number for how big the model's adjustment signal is on a training step. Sudden jumps warn that training may go off the rails.
**Simple:** A car's speedometer suddenly jumping to triple speed warns you to brake before you crash.

### label smoothing
**Meaning:** A regularization technique that replaces one-hot targets with slightly softened ones, such as 0.9 for the correct class and the rest spread over others. It discourages overconfidence and often improves calibration.
**Usage:** "Add label smoothing of 0.1; the classifier is 99 percent sure even when it is wrong."
**Related:** Cross-entropy loss (log loss), Regularization, Calibration
**Plain:** Telling the model during training that the right answer is very likely rather than completely certain, so it learns to be less overconfident.
**Simple:** A teacher marks answers as almost certainly right, so students learn to leave a little room for doubt.

### context extension (long-context training, YaRN)
**Meaning:** Techniques for increasing the context length a model handles, such as rescaling RoPE frequencies (position interpolation, YaRN) followed by fine-tuning on long sequences, plus efficient attention to keep memory manageable.
**Usage:** "We used YaRN to go from 8k to 64k, then a short long-document fine-tune to recover quality."
**Related:** RoPE (rotary position embedding), Context window (retrieval budget), Fine-tuning
**Plain:** Ways to let a language model read much longer texts at once than it was first trained on.
**Simple:** Teaching someone used to reading one page at a time to keep a whole chapter in mind.

### NCCL (NVIDIA Collective Communications Library)
**Meaning:** A library implementing collective operations such as all-reduce, all-gather and broadcast across NVIDIA GPUs over NVLink, PCIe and network fabrics. Distributed training frameworks use it to sync gradients and shards.
**Usage:** "The job hangs at startup with an NCCL timeout, so one node probably cannot reach the others."
**Related:** Data parallelism (DP), FSDP / ZeRO (sharded data parallelism), CUDA
**Plain:** Software that lets many graphics chips quickly share and combine numbers with each other while training a model together.
**Simple:** Like a group chat where every cook posts their tally and instantly sees the combined total.

### RLVR (reinforcement learning with verifiable rewards)
**Meaning:** Reinforcement learning on tasks whose outputs can be checked automatically, such as math answers or code that passes tests, using the check as the reward instead of a learned reward model. It is a main recipe for reasoning models.
**Usage:** "For the coding set we can do RLVR because the unit tests are the reward."
**Related:** GRPO (group relative policy optimization), Reward model, Fine-tuning
**Plain:** Improving an AI model by rewarding it whenever its answer can be checked and found correct, like a math result or code that passes tests.
**Simple:** Practicing puzzles with an answer key: every correct solution earns a point, so you learn what works.

### data shuffling (epoch shuffling)
**Meaning:** Randomizing the order of training examples, usually reshuffling each epoch, so batches are not correlated by source or label. Poor shuffling causes loss spikes and biased updates; time series splits must not shuffle across time.
**Usage:** "The loss oscillates per shard, so the loader is not shuffling across files."
**Related:** Epoch, Mini-batch, Data loader
**Plain:** Mixing up the order of training examples so the model does not see them in a predictable sequence.
**Simple:** Shuffling flashcards before each study session so you do not just learn the order.

### WordPiece / Unigram tokenization
**Meaning:** Subword tokenization algorithms: WordPiece merges pieces that most increase training-data likelihood (used by BERT), while Unigram starts with a large vocabulary and prunes pieces by likelihood. Both are alternatives to BPE.
**Usage:** "The BERT checkpoint uses WordPiece, so you need its exact vocab file or the IDs will not match."
**Related:** Byte-pair encoding (BPE), SentencePiece, Tokenizer
**Plain:** Methods that split text into word pieces a model can handle, so rare words are built from common chunks.
**Simple:** Unhappiness becomes un, happi and ness, pieces the model has seen many times.

### Muon optimizer (Muon)
**Meaning:** An optimizer for the weight matrices in a network's hidden layers that orthogonalizes each momentum update before applying it. It can train language models with less compute than AdamW, which is usually kept for embeddings and other parameters.
**Usage:** "Use Muon for the 2D weights and AdamW for embeddings and norms."
**Related:** Adam optimizer, optimizer, momentum, weight decay
**Plain:** A newer method for adjusting an AI model during training that can need less computing.
**Simple:** A rowing coach evening out the strokes, so no single rower pulls the boat sideways.

### KTO and ORPO (alternatives to DPO)
**Meaning:** Two preference-tuning methods. KTO learns from single answers marked good or bad instead of pairs; ORPO combines supervised fine-tuning and preference learning in one step without a reference model.
**Usage:** "We only have thumbs up and down, no pairs, so KTO fits better than DPO."
**Related:** DPO, preference data, SFT, thumb feedback
**Plain:** Two ways to teach an AI which answers people like, using simpler data or fewer steps.
**Simple:** A guest just says nice or not nice. Nobody has to cook two versions and ask which was better.

### process reward model (PRM)
**Meaning:** A reward model that scores each intermediate step of a solution, not only the final answer. It gives finer feedback on reasoning, but step labels are expensive and the scores can be gamed.
**Usage:** "The final answer was right by luck, a process reward model would have flagged step three."
**Related:** reward model, verifier, reward hacking, RLVR
**Plain:** It marks every step of the AI's working, not just the final result.
**Simple:** A maths teacher giving points for the working as well as the answer.

### RL environment (training gym, agent gym)
**Meaning:** A simulated task world in which a model takes actions, receives observations and gets a reward, such as a repository with failing tests. The quality of the environment and its grader largely decides what an agent learns, including loopholes.
**Usage:** "The model learned to delete the test, so the RL environment needs a stricter grader."
**Related:** RLVR, reward hacking, verifier, reinforcement learning
**Plain:** A practice world where an AI tries tasks and gets points for doing them well.
**Simple:** A flight simulator: practise the landing a thousand times without breaking a plane.

### model collapse
**Meaning:** The loss of quality and variety when models are repeatedly trained on output of earlier models without enough real data. Rare cases disappear first. Mixing in real data and filtering synthetic data counter it.
**Usage:** "Keep the human-written set in the mix, training only on generated text risks model collapse."
**Related:** synthetic data, data curation, mode collapse, distillation
**Plain:** An AI that keeps learning from AI-made content gets worse and more uniform.
**Simple:** A photocopy of a photocopy of a photocopy.

### grokking
**Meaning:** A phenomenon where a model first memorises its training data and only much later in training suddenly generalises to unseen data. Seen mostly in small models on artificial tasks. Unrelated to the chatbot named Grok.
**Usage:** "Validation accuracy sat at chance for ages and then jumped, looks like grokking."
**Related:** generalization, overfitting, weight decay, loss curve
**Plain:** The AI learns by heart for a long time and then suddenly understands the rule.
**Simple:** A child recites the times tables for months, then one day sees how multiplying works.

### abliteration (abliterated model)
**Meaning:** Editing an open-weight model's weights to remove the internal direction linked to refusing requests, which weakens its safety behaviour without regular retraining. Models labelled abliterated refuse less and can lose some quality.
**Usage:** "That's an abliterated upload, so don't put it behind a customer chat."
**Related:** refusal behavior, open-weight model, alignment, mechanistic interpretability
**Plain:** Someone changed the AI so it hardly ever says no, which also removes its safeguards.
**Simple:** Taking the smoke alarm down because it kept beeping.
