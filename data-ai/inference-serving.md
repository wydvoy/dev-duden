# Inference and Serving

### Inference
**Meaning:** Running a trained model to produce outputs for new inputs, without updating weights. It is what users experience: latency, cost and quality all come from here.
**Usage:** "Training took a week; inference is what we pay for every day."
**Related:** Serving, Throughput, Latency
**Plain:** Using an already-trained AI model to produce answers for new inputs, without changing what it has learned. Users feel this part directly: its speed, cost and quality.
**Simple:** A chef who already learned the recipe cooks your order. Learning took months; cooking each plate is what diners wait for.

### Serving
**Meaning:** The infrastructure and process that keeps a model loaded and answers requests over an API. It handles batching, scheduling, scaling and failure recovery.
**Usage:** "We serve the small model on CPU and the large one on A100s behind a queue."
**Related:** Inference, vLLM, Autoscaling
**Plain:** The setup that keeps an AI model loaded and ready, answering requests that arrive over the internet. It groups requests, decides their order, adds capacity when busy and recovers from failures.
**Simple:** A restaurant kitchen stays open with the stove hot, takes orders as they come, adds cooks at rush hour and keeps going if one burner fails.

### Quantization
**Meaning:** Reducing the numeric precision of model weights or activations, for example to 8-bit or 4-bit, to shrink memory and speed inference. A small accuracy loss usually buys large cost and latency gains.
**Usage:** "4-bit quantization halved the GPU count for the same throughput."
**Related:** GPTQ, AWQ, GGUF
**Plain:** Storing an AI model's numbers with fewer digits, for example 8 or 4 bits instead of 16, so it takes less memory and runs faster. Answers usually get slightly worse.
**Simple:** Rounding prices to the nearest euro makes the receipt shorter and faster to add up, with totals only a little off.

### INT8 quantization
**Meaning:** Storing weights in 8-bit integers with per-channel scales, often applied to linear layers. It gives a solid speedup with almost no quality loss on most models.
**Usage:** "INT8 weights plus fp16 activations kept the model at 99% of its fp16 score."
**Related:** Quantization, INT4 quantization, Calibration
**Plain:** Storing a model's learned numbers as whole numbers in 8 bits (a small range of values), each group with its own scaling factor. It noticeably speeds things up with almost no drop in quality.
**Simple:** Measuring each room with its own ruler marked in whole centimeters, instead of fine millimeters. The floor plan barely changes but is quicker to draw.

### INT4 quantization (W4A16)
**Meaning:** Compressing weights to 4-bit integers while keeping activations in 16-bit. It is the common setup for running large models on a single consumer or workstation GPU.
**Usage:** "A W4A16 build of the 70B fits on two 24 GB cards."
**Related:** Quantization, GPTQ, GGUF
**Plain:** Squeezing a model's stored numbers into 4 bits while keeping its in-progress calculations at 16 bits. This is the common way to fit a large model on one home or workstation graphics card.
**Simple:** Packing a huge wardrobe into vacuum bags so it fits in one suitcase, then unpacking each outfit fully when you wear it.

### GPTQ
**Meaning:** A post-training weight quantization method that uses a second-order error correction from calibration data to quantize each layer. Typically produces 4-bit models optimized for GPU inference.
**Usage:** "Use the GPTQ checkpoint with the matching vLLM flag for 4-bit inference."
**Related:** AWQ, Quantization, Calibration
**Plain:** A method that shrinks a trained model's numbers, usually to 4 bits, one layer at a time, using sample text to correct the errors the rounding causes. The result is built to run fast on graphics cards.
**Simple:** Rounding each line of a budget, then adjusting the next lines so the totals still match a sample month's real spending.

### AWQ (activation-aware weight quantization)
**Meaning:** A 4-bit weight quantization method that protects the small fraction of weights most sensitive to activation magnitude. It tends to preserve quality better than naive quantization on small models.
**Usage:** "AWQ at 4-bit kept more of the math ability than the GPTQ build."
**Related:** GPTQ, Quantization, Calibration
**Plain:** A way to shrink a model's numbers to 4 bits while protecting the few numbers that matter most, judged by how strongly they react to real inputs. It usually keeps quality better than plain rounding.
**Simple:** Packing for a trip, you squash most clothes into small bags but keep your one formal suit carefully folded.

### GGUF
**Meaning:** A file format for quantized models designed for CPU and mixed CPU/GPU inference, produced by the llama.cpp toolchain. It packs weights and metadata in one file with several quantization levels.
**Usage:** "Ship the Q4_K_M GGUF for laptops and the fp16 weights for the server."
**Related:** Quantization, llama.cpp, Tensor parallelism
**Plain:** A file format for shrunk AI models, made by the llama.cpp tools, meant to run on ordinary processors, alone or with a graphics card. One file holds the model and its details, available at several shrink levels.
**Simple:** A game offered as one download file in small, medium or large versions, so it runs on an old laptop or a gaming PC.

### Calibration data (quantization)
**Meaning:** A small sample of representative text used to choose quantization parameters and scales. A calibration set that does not match the deployment domain degrades accuracy.
**Usage:** "Calibrate on domain text, not wiki text, if the production traffic is code."
**Related:** GPTQ, AWQ, Quantization
**Plain:** A small sample of typical text used to decide how to shrink a model's numbers. If the sample doesn't resemble what the model will really handle, accuracy suffers.
**Simple:** Tuning a guitar by ear in a quiet room, then playing a loud outdoor concert where it suddenly sounds off.

### Quantization accuracy loss
**Meaning:** The degradation a quantized model suffers relative to its full-precision version. It shows up first on reasoning, long context and rare tokens.
**Usage:** "Measure the loss on a real eval: perplexity barely moves but reasoning drops."
**Related:** Quantization, Perplexity, Evaluation
**Plain:** How much worse a shrunk model performs than its full-size original. The drop usually appears first in step-by-step reasoning, very long inputs and rare words.
**Simple:** A compressed photo still looks fine at a glance, but zoom in on the tiny print in the background and it's unreadable.

### KV cache
**Meaning:** The stored key and value tensors for previously processed tokens, so generation does not recompute the whole context each step. It makes autoregressive decoding fast but grows with context length and batch size.
**Usage:** "The KV cache is eating 20 GB at 8k context with batch 16."
**Related:** Attention, PagedAttention, Context window
**Plain:** While a language model writes, it saves its working notes for all the words processed so far, so it doesn't redo them for each new word. This speeds writing but uses more memory as text grows.
**Simple:** Reading a long novel, you keep notes on each chapter so you don't reread from page one to continue, but the notebook keeps getting thicker.

### KV cache quantization
**Meaning:** Storing the KV cache in lower precision, commonly fp8 or int8, to reduce its memory footprint. It enables longer contexts and larger batches at a small quality cost.
**Usage:** "FP8 KV cache let us double the batch size on the same GPU."
**Related:** KV cache, Quantization, Memory footprint
**Plain:** Storing a language model's saved working notes with fewer digits, often 8 bits, so they take less memory. This fits longer texts or more users at once, with a small drop in quality.
**Simple:** Writing your chapter notes in shorthand fills fewer pages, so the notebook fits more books, though a detail occasionally gets lost.

### PagedAttention
**Meaning:** A memory-management scheme that stores the KV cache in fixed-size blocks and maps them via page tables, avoiding fragmentation from variable-length sequences. It is the core idea behind vLLM's throughput gains.
**Usage:** "PagedAttention lets the server hold many sequences without pre-allocating max context per request."
**Related:** KV cache, Continuous batching, vLLM
**Plain:** A language model server stores its short-term memory of each conversation in small, equal-sized blocks and keeps a lookup table of where they are. This avoids wasted gaps when conversations have very different lengths.
**Simple:** A coat check hands out numbered hooks one at a time, so a single long coat rack fits many guests without reserving a whole row each.

### Prefill
**Meaning:** The phase of inference that processes the whole prompt in parallel and fills the KV cache before the first output token. It is compute-bound and determines time to first token.
**Usage:** "Long prompts make prefill dominate: that is why TTFT is high."
**Related:** Decode phase, TTFT, KV cache
**Plain:** The first step when a language model answers: it reads the whole prompt at once and saves its notes about it before writing anything. Longer prompts make this step, and the wait for the first word, longer.
**Simple:** Before answering a long letter, you read the whole thing once and jot notes. Only then do you write your first word back.

### Decode phase (generation)
**Meaning:** The autoregressive loop that produces output tokens one at a time, each needing a full pass over past state. It is memory-bandwidth bound and much slower per token than prefill.
**Usage:** "In decode, the GPU is mostly waiting on memory, not computing."
**Related:** Prefill, Throughput, TPOT
**Plain:** After reading the prompt, a language model writes its answer one small piece of text at a time, looking back over everything so far for each piece. Each step is slow because it mostly waits on fetching memory.
**Simple:** A storyteller adds one word at a time, rereading the whole story before choosing each next word.

### Continuous batching
**Meaning:** A serving scheduler that adds new requests into a running batch and evicts finished ones at every decode step, instead of waiting for the slowest sequence. It dramatically improves GPU utilization.
**Usage:** "With continuous batching we handle 4x the concurrent users on the same GPU."
**Related:** Batching, PagedAttention, Throughput
**Plain:** A server running a language model adds new requests to the group it is working on and removes finished ones after every step, instead of waiting for the slowest request. The graphics chip stays busier.
**Simple:** A ski lift lets each rider off at the top and seats a new rider right away, instead of waiting until every chair is empty.

### Static batching
**Meaning:** Grouping requests into a fixed batch and generating until all finish. It wastes compute when sequences have different lengths.
**Usage:** "Static batching idled the GPU while one long request kept generating."
**Related:** Continuous batching, Batching, Latency
**Plain:** A server groups requests together and keeps generating until every one of them is finished. When one answer is much longer, the other slots sit idle doing nothing.
**Simple:** A minibus waits at the far end until its last passenger gets off. Early riders' seats sit empty and nobody new boards.

### Speculative decoding
**Meaning:** Using a small draft model to propose several tokens which the large model verifies in a single forward pass. It produces the same distribution as the large model but faster when the draft is accurate.
**Usage:** "Speculative decoding got us 2x tokens per second with no quality change."
**Related:** Draft model, Throughput, Decode phase
**Plain:** A small, fast language model guesses the next few words, and a large model checks them all in one go, keeping those it agrees with. The result matches the large model, only faster.
**Simple:** An assistant drafts the next few lines of a letter; the boss reads them together, keeps the right ones, and rewrites from the first mistake.

### Draft model
**Meaning:** The cheap model used in speculative decoding to generate candidate tokens for the target model to verify. Its acceptance rate determines the speedup.
**Usage:** "A 1B draft model matched the 70B's token distribution well enough for a 60% acceptance rate."
**Related:** Speculative decoding, Distillation, Model cascading
**Plain:** The small, cheap language model in speculative decoding that guesses upcoming words for a larger model to check. The more of its guesses get accepted, the bigger the speedup.
**Simple:** A junior chef preps dishes for the head chef to approve; the more plates pass inspection, the faster dinner service runs.

### TTFT (time to first token)
**Meaning:** The latency from request arrival to the first streamed output token. It is dominated by queueing, prefill and prompt length, and is what users feel as "responsiveness".
**Usage:** "P99 TTFT is 800 ms with a 4k prompt, which is over our budget."
**Related:** TPOT, Prefill, Latency
**Plain:** How long a person waits from sending a request until the first piece of the answer shows up. Waiting in line, reading the prompt and prompt length all add to it; it is what feels like responsiveness.
**Simple:** You ask a question in a chat app and count the seconds until the first word appears on screen.

### TPOT (time per output token)
**Meaning:** The average time between successive output tokens once generation starts, inverse of per-stream speed. It determines how fast the answer appears to be typed.
**Usage:** "TPOT is 35 ms on this model, so a 400-token answer takes 14 seconds."
**Related:** TTFT, Decode phase, Throughput
**Plain:** The average gap between each new piece of text once an answer has started appearing. A smaller gap means the answer seems to type itself out faster.
**Simple:** Watching a reply appear in a chat app, you notice how quickly each new word follows the last one.

### Latency
**Meaning:** The wall-clock time a request takes from submission to completion. It is a distribution, so always quote percentiles rather than means.
**Usage:** "Look at p50 and p95 latency, not the average, because tail latency is what users notice."
**Related:** TTFT, TPOT, Throughput
**Plain:** The real time a request takes from being sent to being finished. Because times vary from request to request, people report the typical and slowest cases rather than a single average.
**Simple:** Most of your messages send instantly, but now and then one takes several seconds. Those slow ones are what annoy you.

### Throughput (tokens per second)
**Meaning:** The total number of tokens the system generates per unit time across all requests. Throughput and per-request latency usually trade off through batch size.
**Usage:** "We push throughput to 8k tokens/s at the cost of higher p95 latency."
**Related:** Latency, Continuous batching, Batch
**Plain:** How much text a system produces per second across all requests combined. Handling more requests together usually raises this total but makes each single request a bit slower.
**Simple:** A bakery counts all loaves baked per hour. Bigger oven loads make more bread overall, but each customer waits longer for theirs.

### Memory-bandwidth bound
**Meaning:** A workload limited by how fast weights can be read from memory rather than by arithmetic, which describes single-stream LLM decoding. The fix is bigger batches or smaller weights.
**Usage:** "Decoding is memory-bandwidth bound, so quantization helps more than more FLOPs."
**Related:** Decode phase, Quantization, Roofline
**Plain:** A job slowed by how fast data can be read from memory, not by the math. A language model writing one answer works like this; handling more requests together or shrinking the model helps.
**Simple:** A fast cook keeps waiting while one slow helper fetches ingredients from the pantry one by one.

### Roofline model
**Meaning:** A performance model that shows whether a kernel is limited by compute or by memory bandwidth, using arithmetic intensity. It guides optimization decisions.
**Usage:** "By roofline, prefill is compute bound and decode is memory bound."
**Related:** Memory-bandwidth bound, Throughput, Latency
**Plain:** A chart showing whether code is held back by calculating speed or by memory reading speed, based on how much math it does per piece of data. It guides where to speed things up.
**Simple:** A chart shows a factory's slowdown is the delivery trucks, not the workers, so buying more machines won't help.

### Tensor parallelism (TP)
**Meaning:** Splitting individual layers' weight matrices across devices so each GPU computes a slice of every layer. Requires fast interconnect because activations are exchanged every layer.
**Usage:** "TP=8 keeps a 70B model in memory but needs NVLink between the cards."
**Related:** Pipeline parallelism, Data parallelism, Model parallelism
**Plain:** Each layer of an AI model is split so several graphics chips each compute one slice of every layer. The chips must swap results after every layer, so they need very fast connections between them.
**Simple:** Four friends each solve one quarter of every crossword clue, then shout their parts across the table before starting the next clue.

### Pipeline parallelism (PP)
**Meaning:** Placing different layers on different devices so a batch flows through the stack in stages. It needs enough micro-batches to keep all stages busy.
**Usage:** "PP=2 across nodes works fine if you size the micro-batch to hide bubbles."
**Related:** Tensor parallelism, Data parallelism, Model parallelism
**Plain:** Different layers of an AI model are placed on different chips, and work flows from one chip to the next like stages. Work must be cut into enough small pieces so no stage sits idle.
**Simple:** A sandwich line: one person adds bread, the next adds filling, the next wraps it, each working on a different sandwich at once.

### Data parallelism (DP)
**Meaning:** Replicating the full model on multiple devices, each processing different requests or batches. It scales throughput without splitting the model.
**Usage:** "Use plain data parallelism for serving; the model fits on one card."
**Related:** Tensor parallelism, Pipeline parallelism, Batch
**Plain:** A full copy of the AI model runs on each of several devices, and each copy handles different requests. This serves more requests without splitting the model itself.
**Simple:** A coffee shop opens three identical counters, each with the full menu, so three lines move at once.

### Expert parallelism (MoE)
**Meaning:** Distributing the experts of a mixture-of-experts model across devices so each handles a subset of routed tokens. It scales capacity without scaling per-token compute.
**Usage:** "With expert parallelism, only two experts fire per token, so it reads as a small dense model."
**Related:** Mixture of experts, Tensor parallelism, Routing
**Plain:** Some AI models contain many smaller specialist parts (experts) and send each piece of text to only a few. Spreading the experts across devices lets the model grow without each piece needing more work.
**Simple:** A hospital has many specialists in different rooms; each patient visits only the two doctors they need.

### Model parallelism
**Meaning:** Any strategy that splits a single model across multiple devices, including tensor and pipeline parallelism. Needed when weights do not fit on one GPU.
**Usage:** "We hit the memory wall, so we had to move to model parallelism."
**Related:** Tensor parallelism, Pipeline parallelism, Memory footprint
**Plain:** Any way of splitting one AI model across several devices, such as by slicing layers or placing different layers on different chips. It is needed when the model is too big for one chip's memory.
**Simple:** A huge jigsaw won't fit on one table, so you spread its sections across three tables pushed side by side.

### Disaggregated prefill and decode
**Meaning:** Running the prefill and decode phases on separate pools of machines so each can be sized and scaled for its own bottleneck. It improves utilization for mixed workloads with long prompts.
**Usage:** "Long-document summarization pushed us to split prefill and decode pools."
**Related:** Prefill, Decode phase, Serving
**Plain:** The step that reads the prompt and the step that writes the answer run on separate groups of machines. Each group can be sized for its own bottleneck, which helps when many prompts are long.
**Simple:** A restaurant has one team that reads and preps orders and another that cooks, each team grown separately as needed.

### vLLM
**Meaning:** An open-source high-throughput LLM serving engine built around PagedAttention and continuous batching. It exposes an OpenAI-compatible API and supports most popular quantizations.
**Usage:** "Spin up vLLM with the model path and point the client at its OpenAI-compatible endpoint."
**Related:** PagedAttention, Continuous batching, TGI
**Plain:** vLLM quickly sends responses from a large language model. It uses a special memory system (PagedAttention) and combines requests to improve speed.
**Simple:** A chatbot answers questions quickly. It groups many requests together, like a busy restaurant serving many tables at once.

### TGI (Text Generation Inference)
**Meaning:** Hugging Face's production LLM serving toolkit with continuous batching, streaming and quantization support. It is a common alternative to vLLM.
**Usage:** "The TGI server is already handling the chat traffic behind the gateway."
**Related:** vLLM, Serving, Streaming
**Plain:** A toolkit from Hugging Face for running language models in real products. It handles many requests together, sends answers word by word, and can shrink models to save memory; vLLM is a common alternative.
**Simple:** A ready-made restaurant kitchen you rent: ovens, order screen and delivery window are already set up, so you just bring recipes.

### Inference engine (serving framework)
**Meaning:** The software that loads weights, schedules requests and executes kernels: vLLM, TGI, TensorRT-LLM, llama.cpp. The choice materially changes latency and cost.
**Usage:** "Pick the engine before tuning the model; they differ by 2x on tokens per second."
**Related:** Serving, vLLM, Kernel
**Plain:** The software that loads an AI model, lines up incoming requests and runs the calculations on the hardware. Examples include vLLM, TGI and llama.cpp; the choice can noticeably change speed and cost.
**Simple:** Two game consoles play the same game, but one loads levels much faster because of how it runs things.

### Kernel (CUDA kernel)
**Meaning:** A low-level GPU function, such as attention or a matrix multiply, fused for speed. Modern serving stacks swap in specialized kernels like FlashAttention.
**Usage:** "Fused kernels made the attention step 3x faster at long context."
**Related:** FlashAttention, Inference engine, Roofline
**Plain:** A small, low-level function that runs on a graphics chip to do one heavy calculation, like multiplying big tables of numbers. Serving software swaps in specially tuned versions to go faster.
**Simple:** A kitchen buys a special gadget that peels and slices apples in one motion instead of doing each step by hand.

### FlashAttention
**Meaning:** A memory-efficient exact attention implementation that avoids materializing the full attention matrix by tiling and recomputing. It reduces memory use and speeds up long-context training and inference.
**Usage:** "FlashAttention is on by default in the trainer and it is why 32k context fits."
**Related:** Attention, Kernel, Context window
**Plain:** A way to run the attention step of AI models in small tiles instead of building one huge table in memory. Results are identical, but it uses less memory and runs faster on long text.
**Simple:** Instead of spreading a giant map across the floor, you study it one folded section at a time and reach the same route.

### Prefix caching (prompt caching)
**Meaning:** Reusing the computed KV cache for a shared prompt prefix across requests so it is only prefilled once. It cuts TTFT and cost when many requests share a long system prompt or document.
**Usage:** "Prefix caching cut our TTFT in half because all users share the same 3k-token system prompt."
**Related:** KV cache, Prefill, TTFT
**Plain:** When many requests start with the same long text, the server reuses the work it already did reading that shared beginning. It only reads it once, so answers start sooner and cost less.
**Simple:** Every student gets the same long instructions page. The teacher explains it once to the class, then answers each student's own question.

### Prompt caching
**Meaning:** Storing and reusing the processed form of repeated prompt content, either on the serving stack or via a provider-level cache. Billed tokens and latency both drop on cache hits.
**Usage:** "Our prompts hit the prompt cache 80% of the time, which lowered cost noticeably."
**Related:** Prefix caching, Semantic caching, TTFT
**Plain:** A service saves the processed version of prompt text it sees repeatedly and reuses it on later requests. When the saved copy is used, the request is cheaper and faster.
**Simple:** A barista remembers your usual order, so when you say "the usual" your drink is ready sooner.

### Greedy decoding
**Meaning:** Choosing the highest-probability token at every step. It is deterministic and repeatable but can be repetitive and bland.
**Usage:** "Use greedy decoding for extraction tasks where determinism matters."
**Related:** Sampling, Temperature, Beam search
**Plain:** A language model always picks the single most likely next word at each step. The same prompt gives the same answer every time, but the writing can be repetitive and dull.
**Simple:** At every fork in a choose-your-own-adventure book, you always pick the first option, so the story never changes.

### Sampling
**Meaning:** Randomly drawing the next token from the model's probability distribution, controlled by temperature and truncation settings. It produces varied outputs instead of one deterministic path.
**Usage:** "Switch to sampling for creative copy and greedy for JSON output."
**Related:** Temperature, Top-p sampling, Top-k sampling
**Plain:** Instead of always taking the most likely next word, a language model picks one at random, weighted by how likely each is. Settings control how adventurous the picks are, so answers vary between runs.
**Simple:** You draw from a bag holding many red marbles and a few blue ones. Usually red, sometimes blue.

### Top-p sampling (nucleus sampling)
**Meaning:** Restricting sampling to the smallest set of tokens whose cumulative probability exceeds p, usually 0.9 to 0.95. It cuts long tail nonsense while preserving diversity.
**Usage:** "Set temperature 0.7 and top-p 0.95 for chat."
**Related:** Top-k sampling, Temperature, Sampling
**Plain:** A language model picks its next word only from the smallest group of likely words whose chances add up to a set amount, like 90 percent. Very unlikely words are dropped, but variety remains.
**Simple:** Choosing a pizza topping, you ignore the strange choices nobody orders and pick randomly among the popular ones.

### Top-k sampling
**Meaning:** Sampling only from the k highest-probability tokens at each step. A simple way to limit diversity in the tail.
**Usage:** "Top-k 50 with temperature 0.8 gave a good balance."
**Related:** Top-p sampling, Temperature, Sampling
**Plain:** At each step, a language model chooses its next word at random from only a fixed number of the most likely words. Everything below that cutoff is ignored.
**Simple:** A music app shuffles only your ten most-played songs, never the rest of your library.

### Repetition penalty
**Meaning:** A penalty applied to tokens already generated to discourage loops and verbatim repetition. Too strong and the text becomes awkward and evasive.
**Usage:** "The model loops without a repeat penalty of 1.1."
**Related:** Sampling, Temperature, Decode phase
**Plain:** A language model makes words it has already written less likely to be chosen again, to stop loops and copying itself. If set too strong, the writing turns awkward and avoids obvious words.
**Simple:** A friend who keeps saying "awesome" gets a gentle nudge each time, so they start using other words.

### Stop sequence (stop token)
**Meaning:** A string or token that ends generation when produced. It prevents the model from running past the end of an answer.
**Usage:** "Pass a stop sequence on the newline after the JSON block."
**Related:** Generation, Sampling, Streaming
**Plain:** A chosen piece of text that ends the answer as soon as a language model writes it. This keeps the model from rambling past the end of what was asked.
**Simple:** A walkie-talkie user says "over", and the other person knows the message has ended.

### Structured output (constrained decoding)
**Meaning:** Forcing the output to follow a schema, such as JSON or a grammar, by masking logits or validating the result. It makes model output machine-parseable.
**Usage:** "Use constrained decoding for the extraction endpoint so the JSON always parses."
**Related:** Logits, Guardrails, Function calling
**Plain:** A language model's output is forced to follow a fixed layout, such as JSON (a common data format), either by blocking words that don't fit or by checking the result. Other programs can then read it reliably.
**Simple:** A paper form with boxes for name, date and phone means every answer lands in the right place.

### Grammar-constrained decoding
**Meaning:** A decoding strategy that only allows tokens consistent with a formal grammar, such as a context-free grammar or a JSON schema. It guarantees syntactically valid output without post-processing.
**Usage:** "Grammar-constrained decoding guarantees the response matches our schema."
**Related:** Structured output, Logits, Sampling
**Plain:** While a language model writes, only words that fit a strict set of formatting rules are allowed at each step. The output is always correctly formatted, with no clean-up needed afterward.
**Simple:** A crossword grid only accepts letters that fit the squares, so every filled-in word has the right length.

### Logit bias
**Meaning:** An adjustment added to specific tokens' logits before sampling to make them more or less likely. It can ban certain tokens or push the model toward a phrase.
**Usage:** "Apply a logit bias to block the words we must never output."
**Related:** Logits, Sampling, Guardrails
**Plain:** Before a language model picks its next word, specific words get their scores nudged up or down. This can make them more or less likely, or block them entirely.
**Simple:** A game show host quietly removes one card from the deck so a contestant can never draw it.

### Streaming
**Meaning:** Sending the generated output incrementally as tokens arrive instead of waiting for the full response. It improves perceived latency without changing total generation time.
**Usage:** "Users see the first line in under a second thanks to streaming."
**Related:** TTFT, Serving, Latency
**Plain:** Text is sent to the user piece by piece as it is produced, instead of all at once at the end. The answer feels faster, though the total time to finish stays the same.
**Simple:** A chat reply appears word by word as it is being written, so you start reading right away.

### Autoscaling
**Meaning:** Scaling the number of serving replicas up or down based on load or queue depth. GPU capacity is expensive, so the tradeoff is headroom versus cost.
**Usage:** "Autoscale on queue depth rather than CPU, because GPU load does not drive CPU."
**Related:** Serving, Cold start, Rate limiting
**Plain:** The number of running copies of a service grows when demand rises and shrinks when it falls. Keeping spare copies costs money, so there is a balance between ready capacity and cost.
**Simple:** A supermarket opens extra checkout lanes when lines get long and closes them when the store is quiet.

### Cold start
**Meaning:** The delay when a new instance must load model weights and initialize before serving. It makes fast scale-up hard for large models and pushes designs toward warm pools.
**Usage:** "A 70B cold start is two minutes, so we keep two replicas warm at night."
**Related:** Warm pool, Autoscaling, Serving
**Plain:** A new copy of a service must first load the AI model and get ready before it can answer anyone. For big models this takes a while, so teams often keep some copies already loaded.
**Simple:** A fresh game console must install updates before you can play, while a console already on lets you start right away.

### Warm pool
**Meaning:** A set of idle-but-loaded instances kept ready to absorb traffic spikes. It trades idle cost for instant capacity.
**Usage:** "We keep a warm pool of one replica so scaling never triggers a cold start."
**Related:** Cold start, Autoscaling, Throughput
**Plain:** A few spare copies of a service are kept loaded and waiting with nothing to do. They cost money while idle but can take on a sudden rush instantly.
**Simple:** A taxi company keeps two cars parked with drivers inside, ready to leave the moment a call comes in.

### Rate limiting
**Meaning:** Enforcing a maximum number of requests or tokens per user per time window to protect the service. Often paired with per-user token quotas.
**Usage:** "Rate limit by tokens per minute, not requests, because prompts vary widely."
**Related:** Throttling, Autoscaling, Serving
**Plain:** A service caps how many requests or how much text each user can send within a set time, to protect itself from overload. It is often combined with per-user allowances.
**Simple:** An arcade machine lets each player start only three games per hour; the fourth coin is handed back.

### Batching window
**Meaning:** The short time a server waits to collect requests into a batch before running them. A larger window means better throughput but worse latency.
**Usage:** "A 10 ms batching window smoothed GPU utilization without hurting latency."
**Related:** Continuous batching, Latency, Throughput
**Plain:** The short pause a server takes to gather incoming requests before handling them together. A longer pause groups more requests, which is more efficient, but each one waits longer.
**Simple:** An elevator holds its doors a few extra seconds so more people can get on before it goes up.

### Guardrails
**Meaning:** Checks around the model's input and output that block unsafe, off-topic or malformed content. They are policy enforcement, not model behavior.
**Usage:** "Input guardrails strip PII and output guardrails block disallowed topics."
**Related:** Safety classifier, Content filter, Prompt injection
**Plain:** Checks placed before and after an AI model that block unsafe, off-topic or badly formed messages. They enforce rules from the outside rather than changing how the model itself behaves.
**Simple:** Bowling lane bumpers keep the ball from dropping into the gutter, no matter how the player throws.

### Content filter (moderation)
**Meaning:** A classifier or policy layer that screens text for unsafe content on the way in or out. It is usually separate from the generation model.
**Usage:** "The content filter rejected 1% of outputs and flagged them for review."
**Related:** Guardrails, Safety classifier, Refusal behavior
**Plain:** A separate checker screens text going into or coming out of an AI model and flags or blocks unsafe content. It is usually not part of the model that writes the answers.
**Simple:** A school's mail room checks letters before they reach students and sets aside anything that breaks the rules.

### Model routing
**Meaning:** Choosing which model serves a request based on difficulty, cost, or category. It lets the system use a cheap model most of the time and escalate on hard cases.
**Usage:** "Route simple queries to the 7B and escalations to the 70B."
**Related:** Model cascading, Confidence threshold, Serving
**Plain:** A system decides which AI model handles each request based on how hard, costly or what kind of request it is. Easy requests go to a cheap model, and hard ones go to a stronger one.
**Simple:** At a help desk, a receptionist answers simple questions and sends tricky ones to a specialist upstairs.

### Multi-LoRA serving
**Meaning:** Serving many LoRA adapters on a single base model, switching per request. It cuts memory cost when many customers or tasks need different fine-tunes.
**Usage:** "With multi-LoRA serving, 50 tenants share one base model in GPU memory."
**Related:** LoRA, Serving, Adapter
**Plain:** One shared AI model stays loaded while many small add-on adjustments (each tuned for a different customer or task) are swapped in per request. This saves memory compared with loading a full model for each.
**Simple:** One camera body with many snap-on lenses: you swap lenses for each shot instead of buying a new camera.

### Aborting generation
**Meaning:** Stopping an in-flight generation early when the client disconnects or a budget is exceeded. Implementing it prevents wasted GPU capacity.
**Usage:** "Cancel the request when the client hangs up; otherwise a timed-out request still burns tokens."
**Related:** Streaming, Throughput, Serving
**Plain:** A server stops writing an answer partway through when the user disconnects or a limit is reached. This avoids wasting hardware time on an answer nobody will read.
**Simple:** A cook stops making a pizza the moment the customer cancels the order, instead of baking it anyway.

### GPU (graphics processing unit)
**Meaning:** A processor with thousands of simple cores that run many operations in parallel, originally for graphics and now the main hardware for training and running neural networks because of its high throughput on matrix math.
**Usage:** "Training fits on one GPU, but serving needs four to hit the latency target."
**Related:** VRAM (GPU memory), CUDA, tensor core
**Plain:** A GPU is a computer chip that does many small calculations at once. It was built for graphics and now powers most AI.
**Simple:** One chef cooks one dish expertly; a GPU is a hundred cooks each making a simple part at once.

### max tokens (max output tokens)
**Meaning:** A request parameter capping how many tokens a language model may generate in its response. Output stops when the cap is reached, which can cut answers off mid-sentence, and it bounds cost and latency.
**Usage:** "The JSON was truncated because max tokens was too low; check the stop reason."
**Related:** token, context window, stop sequence
**Plain:** Max tokens sets the longest answer an AI model is allowed to write. If it hits the limit, the answer is cut off.
**Simple:** Like a word limit on an essay: you stop when you reach it, finished or not.

### VRAM (video RAM, GPU memory)
**Meaning:** The dedicated high-bandwidth memory on a GPU that holds model weights, activations, KV cache and textures. Its size usually sets the largest model or batch that fits on one device.
**Usage:** "The 70B model doesn't fit in VRAM at 16-bit, so we quantize it."
**Related:** GPU (graphics processing unit), GPU memory budget (VRAM budget), quantization
**Plain:** VRAM is the graphics chip's own fast memory. The bigger it is, the larger the AI models and games it can handle.
**Simple:** Like the size of a workbench: bigger projects need more space to lay out.
