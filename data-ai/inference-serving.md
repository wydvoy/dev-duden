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
**Meaning:** Hugging Face's serving toolkit for language models, with continuous batching, streaming and quantization. It has been in maintenance mode since late 2025, and Hugging Face recommends engines such as vLLM or SGLang instead.
**Usage:** "Don't build anything new on TGI, move this endpoint to vLLM."
**Related:** vLLM, SGLang, Serving, Streaming
**Plain:** An older Hugging Face toolkit for running language models in real products. It only gets small fixes now, and its makers recommend other tools.
**Simple:** A ready-made kitchen that still works, but whose maker now sends new customers to another brand.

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

### batch inference (offline inference)
**Meaning:** Running a model over a large dataset as a scheduled or one-off job instead of per request, optimizing for throughput and cost rather than latency. Results are written to storage for later use.
**Usage:** "Scoring all 40 million users is a nightly batch inference job, not an API call per user."
**Related:** real-time inference (online prediction), Batch processing, Batch API (asynchronous batch requests)
**Plain:** Running a prediction model over a big pile of data all at once, for example overnight, instead of answering requests one at a time.
**Simple:** Like printing all the holiday cards in one big run overnight instead of printing each card when someone asks.

### beam search
**Meaning:** A decoding algorithm that keeps the k highest-scoring partial sequences at each step and expands each, returning the best complete sequence. It beats greedy decoding for translation-style tasks but tends toward bland text in open-ended generation.
**Usage:** "Use beam size 4 for the translation model; sampling makes the output too loose."
**Related:** Greedy decoding, Sampling, Softmax temperature
**Plain:** A way for a text-writing AI to keep several of the most promising sentence drafts at each step and pick the best complete one at the end.
**Simple:** Like a hiker exploring the four most promising trails at every fork, then choosing the route that reached the summit best.

### on-device inference (edge inference, on-device ML)
**Meaning:** Running a model directly on a phone, laptop, browser or embedded device instead of a server, usually after quantization or compression. It cuts latency and cost, works offline and keeps data local, within tight memory and power limits.
**Usage:** "Keyword spotting runs on-device; only the full request goes to the cloud model."
**Related:** Quantization, model compression, on-device runtimes (LiteRT, Core ML)
**Plain:** Running an AI model on your own phone or gadget instead of sending data to a remote server, which is faster and more private.
**Simple:** Like a pocket dictionary you can use anywhere, instead of phoning a library every time you need a word.

### grouped-query attention (GQA, MQA)
**Meaning:** An attention variant where several query heads share one key-value head; multi-query attention (MQA) is the extreme of a single shared head. It shrinks the KV cache and memory bandwidth during decoding with little quality loss.
**Usage:** "With 64 query heads sharing 8 KV heads, GQA cuts the KV cache to an eighth, so we can double the batch."
**Related:** multi-head attention, KV cache, PagedAttention
**Plain:** A way to make language models use less memory when writing text, by letting several parts of the model share the same stored notes.
**Simple:** Like eight students sharing one set of reference notes instead of each copying their own full set.

### inference cost (cost per token)
**Meaning:** The compute or price of running a model, usually quoted per million input and output tokens, with output tokens costing more. It drives choices like model size, prompt caching, batching and how much reasoning to allow.
**Usage:** "Long system prompts dominate our inference cost; turn on prompt caching."
**Related:** Tokenizer, KV cache, Batch API (asynchronous batch requests), test-time compute (inference-time scaling)
**Plain:** How much it costs to get answers from an AI model, usually charged by the amount of text sent in and generated.
**Simple:** Like a taxi meter that charges for every word you say and, at a higher rate, every word the driver says back.

### logprobs (token log probabilities)
**Meaning:** The log of the probability a model assigned to each generated token, and optionally to top alternative tokens, returned by an inference API. Used for confidence estimates, classification scoring, calibration and debugging.
**Usage:** "Use the logprobs of 'yes' versus 'no' as the classifier score instead of parsing the text."
**Related:** Logits, Softmax, Calibration (model calibration), Perplexity
**Plain:** Numbers showing how confident a language model was about each word it chose, and which other words it nearly picked.
**Simple:** Like a quiz contestant saying "I'm 90% sure it's Paris, maybe 5% Lyon" instead of just answering.

### model compression
**Meaning:** Techniques that make a trained model smaller and faster with limited accuracy loss, mainly quantization, pruning, distillation and low-rank factorization. Used to cut serving cost or fit on-device limits.
**Usage:** "After compression the model fits in 4 GB and runs on the phone with almost the same accuracy."
**Related:** Quantization, pruning (weight pruning, sparsity), Distillation, on-device inference (edge inference, on-device ML)
**Plain:** Shrinking an AI model so it needs less memory and runs faster, while keeping its answers almost as good.
**Simple:** Like packing a suitcase smarter: rolling clothes and dropping extras so it fits in carry-on, with nothing important left behind.

### safetensors (safe weights file format)
**Meaning:** A file format for storing model weights as raw tensors plus a small JSON header, which can be loaded quickly via memory mapping and cannot execute code on load, unlike pickle-based PyTorch checkpoints. It is now the default on model hubs.
**Usage:** "Only accept safetensors from outside; a pickled .bin can run arbitrary code when you load it."
**Related:** weights and biases (model weights), Checkpoint, Hugging Face (Transformers, Hugging Face Hub)
**Plain:** A safe, fast file type for saving the learned numbers that make up an AI model, which cannot hide harmful programs.
**Simple:** Like a sealed box of plain numbers instead of a parcel that might contain a hidden device that switches on when opened.

### Ollama / llama.cpp (local LLM runtimes)
**Meaning:** Tools for running open-weight language models on a local machine: llama.cpp is a C/C++ inference engine for quantized GGUF models on CPU and GPU, and Ollama wraps such engines with model downloads and a local HTTP API.
**Usage:** "For offline dev, point the client at Ollama on localhost and pull a quantized 8B model."
**Related:** Quantization, Inference engine (serving framework), on-device inference (edge inference, on-device ML)
**Plain:** Free programs that let you download an AI chat model and run it on your own computer, with no internet service needed.
**Simple:** Like keeping a cookbook at home instead of calling a restaurant each time you want a recipe.

### ONNX (Open Neural Network Exchange)
**Meaning:** An open format for representing trained models as a graph of standard operators, so a model exported from one framework, such as PyTorch, can run in other runtimes like ONNX Runtime or TensorRT.
**Usage:** "Export the model to ONNX and serve it with ONNX Runtime; we don't need PyTorch in the container."
**Related:** PyTorch, TensorRT (TensorRT-LLM), Inference engine (serving framework)
**Plain:** A common file format for AI models, so a model built with one tool can run in many other programs.
**Simple:** Like saving a document as PDF so anyone can open it, whatever program wrote it.

### pruning (weight pruning, sparsity)
**Meaning:** Removing weights, neurons, attention heads or whole layers that contribute little, producing a smaller or sparse model, usually followed by fine-tuning to recover accuracy. Structured pruning removes whole units for real speedups on standard hardware.
**Usage:** "Unstructured 50% sparsity looked great on paper but didn't speed anything up; try structured pruning."
**Related:** model compression, Quantization, Distillation
**Plain:** Cutting away the parts of an AI model that do little work, making it smaller and sometimes faster.
**Simple:** Like trimming dead branches from a tree so it stays healthy but takes up less space.

### real-time inference (online prediction)
**Meaning:** Serving model predictions per request with low latency, typically behind an API that must meet a latency budget under variable load. Contrasts with batch inference over stored data.
**Usage:** "Fraud scoring has to be real-time inference under 50 ms, inside the checkout call."
**Related:** batch inference (offline inference), Serving, Inference engine (serving framework)
**Plain:** Getting an answer from an AI model instantly, the moment a request comes in, such as checking a payment while someone waits.
**Simple:** Like a barista making each coffee as it's ordered, rather than brewing a big batch in the morning.

### test-time compute (inference-time scaling)
**Meaning:** Improving answers by spending more computation at inference rather than in training, for example longer reasoning chains, multiple samples with voting, or search with a verifier. Reasoning models are trained to use it.
**Usage:** "For the hard math set, more test-time compute helps more than a bigger model."
**Related:** Reasoning model, Chain-of-thought (CoT), inference cost (cost per token)
**Plain:** Letting an AI model think longer or try several times before answering, which often gives better answers at a higher cost.
**Simple:** Like giving a student extra time to work through a problem and double-check, rather than making them study more beforehand.

### TPU (tensor processing unit)
**Meaning:** Google's custom accelerator chip for machine learning, built around large matrix-multiply units and high-bandwidth memory, linked in pods for large training jobs. It is used through Google Cloud and programmed mainly via JAX or TensorFlow with the XLA compiler.
**Usage:** "We trained on a TPU pod slice with JAX; the PyTorch path wasn't worth porting."
**Related:** GPU (graphics processing unit), JAX, CUDA
**Plain:** A computer chip made by Google specifically to run the heavy math behind AI, often faster than general chips for that job.
**Simple:** Like a kitchen machine built only to slice bread: it can't do much else, but slices far faster than a knife.

### CUDA graphs
**Meaning:** A CUDA feature that records a sequence of GPU kernel launches and memory operations once, then replays the whole graph with one launch, removing per-kernel CPU launch overhead. It matters most for small-batch LLM decoding.
**Usage:** "Decode was CPU-bound on launches; enabling CUDA graphs bumped tokens per second by 30%."
**Related:** CUDA, kernel launch (GPU kernel), torch.compile (graph compilation)
**Plain:** A way to record a series of instructions for a graphics chip once and replay them all at once, saving the time spent issuing each one.
**Simple:** Like recording a playlist once instead of picking each song by hand every time.

### Batch API (asynchronous batch requests)
**Meaning:** A model provider API that accepts a file of many requests, processes them asynchronously within a time window such as 24 hours, and charges less than real-time calls. Suited to evals, embeddings and offline labeling.
**Usage:** "Run the eval through the Batch API; it's half price and we don't need answers until tomorrow."
**Related:** batch inference (offline inference), inference cost (cost per token), Rate limiting
**Plain:** A way to send a big pile of AI requests at once and collect the answers later, in exchange for a lower price.
**Simple:** Like dropping off film to be developed by tomorrow, which costs less than the one-hour service.

### LLM gateway (model proxy)
**Meaning:** A proxy between applications and model providers that offers one API across models and handles keys, routing, fallbacks, rate limits, caching, cost tracking and logging centrally.
**Usage:** "All services call the LLM gateway, so we can switch providers or fail over without code changes."
**Related:** API gateway, Rate limiting, Observability (tracing), inference cost (cost per token)
**Plain:** A single middle point that all of a company's apps go through to reach different AI services, so access, costs and switching are managed in one place.
**Simple:** Like a hotel concierge who books any taxi company for you, tracks the bills, and calls another if one doesn't show.

### on-device runtimes (LiteRT, Core ML)
**Meaning:** Inference runtimes for converted models on mobile and edge hardware: LiteRT, formerly TensorFlow Lite, on Android and embedded devices, and Core ML on Apple platforms. They use device NPUs and GPUs and support quantized models.
**Usage:** "Convert the model to Core ML so it runs on the Neural Engine instead of draining the CPU."
**Related:** on-device inference (edge inference, on-device ML), ONNX (Open Neural Network Exchange), Quantization
**Plain:** The software built into phones and gadgets that runs AI models locally, using the device's special chips efficiently.
**Simple:** Like a phone's built-in music player, made to play songs smoothly without draining the battery.

### sliding window attention (local attention)
**Meaning:** An attention pattern where each token attends only to a fixed number of preceding tokens rather than the whole sequence, making compute linear in length and capping the KV cache at the window size. Often interleaved with full-attention layers.
**Usage:** "Half the layers use 4k sliding window attention, which keeps the KV cache small on long contexts."
**Related:** Self-attention, KV cache, causal mask (causal attention)
**Plain:** A shortcut that lets a language model look back only at the most recent stretch of text, rather than all of it, to save memory and time.
**Simple:** Like reading a long book while only keeping the last few pages in mind at once.

### TensorRT (TensorRT-LLM)
**Meaning:** NVIDIA's SDK for optimizing trained models for inference on NVIDIA GPUs through layer fusion, precision reduction and kernel auto-tuning, producing a deployable engine. TensorRT-LLM adds LLM-specific serving features.
**Usage:** "The TensorRT engine halved latency, but you must rebuild it for each GPU type."
**Related:** ONNX (Open Neural Network Exchange), kernel fusion (operator fusion), Quantization
**Plain:** A toolkit for making AI models run as fast as possible on NVIDIA graphics chips by tuning them for that hardware.
**Simple:** Like a mechanic tuning a car for one specific racetrack, making it faster there but needing a retune for another.

### torch.compile (graph compilation)
**Meaning:** A PyTorch function that captures model code into a graph and compiles it, fusing operations into optimized kernels, often via Triton, to speed up training and inference with little code change. Graph breaks and recompiles limit the gains.
**Usage:** "Wrapping the model in torch.compile gave 1.4x, once we removed the graph break in the loss."
**Related:** PyTorch, kernel fusion (operator fusion), Triton (GPU kernel language), computational graph
**Plain:** A one-line setting in a popular AI toolkit that rewrites a model's steps into faster combined steps for the computer's chips.
**Simple:** Like planning all your errands into one efficient route instead of driving home between each stop.

### Triton (GPU kernel language)
**Meaning:** An open-source Python-based language and compiler for writing GPU kernels at the tile level, handling memory coalescing and scheduling automatically. Not to be confused with NVIDIA's Triton Inference Server, a separate model-serving system.
**Usage:** "I wrote the fused softmax in Triton instead of raw CUDA; it took an afternoon."
**Related:** CUDA, Kernel (CUDA kernel), torch.compile (graph compilation)
**Plain:** A programming tool for writing fast code for graphics chips using a language close to Python, without the hardest low-level details.
**Simple:** Like a power tool that lets a hobbyist build furniture that once needed a master carpenter's hand tools.

### SGLang
**Meaning:** An open-source serving engine for language and multimodal models, known for RadixAttention, which automatically reuses cached prefixes across requests, and for fast structured output. It is a common alternative to vLLM.
**Usage:** "Our agents share long prefixes, so SGLang gave us a much better cache hit rate."
**Related:** vLLM, prefix caching, structured output, inference engine
**Plain:** Software for running AI models for many users at once, which avoids repeating work it already did.
**Simple:** A tour guide who tells the shared intro once and then answers each visitor separately.

### MLX
**Meaning:** Apple's open-source array and machine learning framework for Apple silicon, where CPU and GPU share one memory. It is widely used to run and fine-tune language models locally on Macs.
**Usage:** "Grab the MLX build of the model, it runs faster on the MacBook than the generic one."
**Related:** on-device inference, GGUF, unified memory, quantization
**Plain:** Software from Apple for running AI models well on Mac computers.
**Simple:** A recipe rewritten for the exact oven you have at home.

### min-p sampling
**Meaning:** A sampling rule that drops every token whose probability is below a set fraction of the most likely token's probability. The cutoff adapts: strict when the model is sure, loose when many options are plausible.
**Usage:** "Use min-p at 0.05 for the story generator, top-p lets too much junk through at that temperature."
**Related:** top-p sampling, top-k sampling, softmax temperature, sampling
**Plain:** The AI ignores words that are far less likely than its best guess.
**Simple:** Inviting only runners who finished close to the winner, however many that turns out to be.

### post-training quantization (PTQ)
**Meaning:** Reducing the numeric precision of a model after training, with no further training and at most a small calibration dataset. It is quick and cheap, but accuracy can suffer at very low bit widths.
**Usage:** "Try post-training quantization to 4 bits first and only train again if the evals drop."
**Related:** quantization, quantization-aware training, calibration data, GPTQ
**Plain:** Shrinking a finished AI model by storing its numbers less precisely.
**Simple:** Saving a finished photo as a smaller file, without taking the picture again.

### quantization-aware training (QAT)
**Meaning:** Training or fine-tuning a model while simulating low-precision arithmetic, so it learns to cope with rounding errors. It usually keeps more quality at low bit widths than quantizing afterwards but needs a training run.
**Usage:** "The 4-bit version only holds up because the vendor did quantization-aware training."
**Related:** post-training quantization, quantization, fine-tuning, INT4 quantization
**Plain:** The AI model practises with rough numbers during training, so it still works well when shrunk.
**Simple:** Rehearsing on the small stage you will actually perform on.

### KV cache offloading
**Meaning:** Moving cached attention keys and values from GPU memory to CPU memory, disk or a shared store and loading them back when a conversation continues. It avoids recomputing long prompts, as long as the transfer is faster than a new prefill.
**Usage:** "With KV cache offloading a user who returns after ten minutes doesn't pay for the full prefill again."
**Related:** KV cache, prefix caching, VRAM, prefill
**Plain:** Parking the AI's notes about a conversation in cheaper storage and fetching them when it goes on.
**Simple:** Moving a half-finished puzzle onto a tray instead of taking it apart.

### multi-token prediction (MTP)
**Meaning:** Training a model with extra heads that predict several upcoming tokens instead of one. At inference those predictions can act as drafts for speculative decoding, which speeds up generation without a separate draft model.
**Usage:** "Enable the MTP heads for speculative decoding, they ship with the checkpoint."
**Related:** speculative decoding, draft model, next-token prediction, latency
**Plain:** The AI guesses several words ahead at once, which can make it faster.
**Simple:** Reading music a few bars ahead instead of one note at a time.

### OpenAI-compatible API
**Meaning:** An endpoint that accepts the same request and response format as OpenAI's API, so existing clients work after changing the base URL, key and model name. Compatibility is often partial, especially for tools, caching and reasoning options.
**Usage:** "vLLM exposes an OpenAI-compatible API, so just point the base URL at our server."
**Related:** LLM API, LLM gateway, vLLM, adapter pattern
**Plain:** Many AI services understand the same request format, so programs can switch between them easily.
**Simple:** Third-party coffee capsules that fit the same machine, more or less.

### model router service (OpenRouter, LiteLLM)
**Meaning:** A hosted service or library that gives access to many model providers through one API, with shared billing or keys, fallbacks and usage tracking. Provider-specific features and data terms can differ behind the same model name.
**Usage:** "Go through OpenRouter for the comparison, then we don't need five provider accounts."
**Related:** LLM gateway, model routing, OpenAI-compatible API, fallback model
**Plain:** One access point for AI models from many different companies.
**Simple:** A travel site that books any airline, though baggage rules still depend on who flies you.

### fallback model
**Meaning:** A second model that takes over when the first is overloaded, rate limited or fails. Prompts and output parsing must be tested with both, because a silent switch can change quality and format.
**Usage:** "If the primary returns overloaded twice, go to the fallback model and log it."
**Related:** model routing, LLM gateway, retries, graceful degradation
**Plain:** A backup AI that steps in when the main one is not available.
**Simple:** The understudy who knows the lines but plays the part a little differently.

### model alias and snapshot (pinned model version)
**Meaning:** An alias is a model name that a provider can point to newer versions, while a dated or fixed snapshot always means the same version. Pinning a snapshot avoids surprise behaviour changes but requires planned upgrades.
**Usage:** "Pin the snapshot in production and let only staging follow the alias."
**Related:** model versioning, model deprecation, prompt regression
**Plain:** You can ask for the newest version of an AI, or for one exact version that never changes.
**Simple:** Ordering the soup of the day versus ordering the tomato soup.

### model deprecation (model retirement)
**Meaning:** A provider's announcement that a hosted model will be shut down on a given date, after which requests to it fail. Teams need to move to a successor and rerun their evals, since prompts may behave differently.
**Usage:** "The model is retired in March, so schedule the eval run against its successor now."
**Related:** model alias and snapshot, prompt regression, deprecation, eval suite
**Plain:** An AI model gets an end date, after which it can no longer be used.
**Simple:** Your usual bus line is discontinued: the new one goes the same way but stops elsewhere.

### tokens per minute limit (TPM, RPM, usage tier)
**Meaning:** A provider's cap on how many tokens and requests an account may use per minute, often rising with its usage tier. Long prompts can hit the token limit well before the request limit, resulting in 429 errors.
**Usage:** "We're at 5 percent of the request limit but over on tokens per minute, shorten the context."
**Related:** rate limiting, exponential backoff, Batch API
**Plain:** The AI service limits how much text you can send each minute.
**Simple:** A lift with a weight limit: three people with pianos fill it faster than ten without.

### latency budget (p95 latency)
**Meaning:** The total response time a feature may take, divided among steps such as retrieval, reranking, model generation and post-processing. It is often stated as p95, the time within which 95 percent of requests finish.
**Usage:** "Retrieval eats half the latency budget, so the model has to start streaming within a second."
**Related:** time to first token (TTFT), throughput, streaming
**Plain:** The maximum waiting time you allow, split among all the steps. P95 means 95 out of 100 requests are at least that fast.
**Simple:** You have 30 minutes to get to school: 5 to dress, 10 to eat, 15 to travel. If breakfast runs long, something else must shrink.

### inter-token latency (ITL)
**Meaning:** The time between one generated token and the next while a response streams. It determines how fast text appears after the first token and rises when a server handles too many requests or long prompts interrupt generation.
**Usage:** "TTFT is fine, but inter-token latency spikes whenever someone pastes a huge document."
**Related:** time to first token (TTFT), chunked prefill, continuous batching, goodput
**Plain:** The pause between one bit of the answer and the next. Short, even pauses make the text flow smoothly.
**Simple:** Watching someone type a reply: you notice when they stall between words, even if they started quickly.

### goodput
**Meaning:** The rate of requests or tokens that a model server delivers while still meeting its latency targets. A server can have high raw throughput and low goodput if most responses arrive too slowly to be useful.
**Usage:** "Bigger batches raised tokens per second but goodput went down."
**Related:** throughput, latency budget (p95 latency), continuous batching
**Plain:** How much useful work gets done, counting only the answers that arrived quickly enough.
**Simple:** A pizza shop bakes 100 pizzas, but only the 70 delivered while still hot count.

### concurrency (concurrent requests)
**Meaning:** The number of generations a model server is processing at the same time. Raising it improves GPU use up to a point, after which KV cache memory runs short and each user sees slower tokens.
**Usage:** "Cap concurrency at 32, beyond that the cache fills up and everyone slows down."
**Related:** continuous batching, KV cache eviction (preemption), request queue, goodput
**Plain:** How many questions the AI is answering at once. More at once is efficient, until they start slowing each other down.
**Simple:** A chess player facing ten opponents moves from board to board. At a hundred boards, everyone waits a very long time.

### request queue
**Meaning:** The waiting line for requests that a model server can't start yet because its batch slots or memory are full. Its length and waiting time are a main signal for adding replicas.
**Usage:** "The queue keeps growing after lunch, scale up another replica."
**Related:** concurrency (concurrent requests), autoscaling, throttling, timeout
**Plain:** Requests that arrive while the AI is busy wait in line until there is room.
**Simple:** Callers on hold: they are answered in turn as soon as someone becomes free.

### load balancing for LLMs (cache-aware routing)
**Meaning:** Distributing requests across model replicas using signals such as queue length, cache usage and which replica already holds the prompt's prefix. Sending a request to the replica with the cached prefix skips repeated work.
**Usage:** "Plain round robin ruins our cache hits, switch to prefix-aware routing."
**Related:** prompt caching, KV cache, request queue, cache hit rate (prompt cache)
**Plain:** Deciding which copy of the AI gets each request, preferring one that has already read the start of it.
**Simple:** You send a returning customer to the clerk who still has their file open, unless that clerk is swamped.

### model endpoint
**Meaning:** A network address where applications send inputs and get model predictions back, usually over HTTP or gRPC. It hides which hardware, replicas and sometimes which model version answer the call.
**Usage:** "Point the staging app at the new endpoint and compare the answers."
**Related:** inference server, API key, autoscaling, regional endpoint
**Plain:** The web address a program uses to ask an AI model for an answer.
**Simple:** Like a phone number for the model: you call it, say what you need and get a reply, without knowing who sits where.

### KServe and Ray Serve
**Meaning:** Two open-source systems for serving models at scale. KServe runs on Kubernetes and defines model services as cluster resources, while Ray Serve is a Python library on Ray for composing models and business logic into one service.
**Usage:** "We use Ray Serve to chain the reranker and the LLM behind one endpoint."
**Related:** Kubernetes, model endpoint, autoscaling, vLLM
**Plain:** Software that helps a team run AI models for many users and add more copies when traffic grows.
**Simple:** Like a staffing manager for models: when more customers arrive, more copies are put to work, and when it's quiet, fewer.

### NVIDIA Triton Inference Server (Dynamo)
**Meaning:** NVIDIA's open-source server for hosting models from several frameworks with batching and versioning, now also called Dynamo-Triton. NVIDIA Dynamo is a related framework for distributing large language model inference across many GPUs.
**Usage:** "The vision models stay on Triton, and the LLM traffic moves to Dynamo."
**Related:** TensorRT, vLLM, model endpoint, dynamic batching
**Plain:** NVIDIA software that keeps AI models running and answering requests on graphics chips.
**Simple:** One front desk for many specialists: requests for images or text arrive there and are passed to the right model.

### llama-server (local OpenAI-style server)
**Meaning:** The HTTP server included with llama.cpp. It loads a GGUF model and offers an OpenAI-compatible API and a simple web chat, so existing client code can talk to a model on your own machine.
**Usage:** "Start llama-server with the GGUF and change the base URL in your client."
**Related:** llama.cpp, GGUF, Ollama, model endpoint
**Plain:** A program that runs an AI model on your own computer and lets other apps send it questions.
**Simple:** Your laptop acts like a small private version of an online AI service, and your app just changes the address it calls.

### Modelfile
**Meaning:** A text file that tells Ollama how to build a custom model: the base model or GGUF file, the system prompt, the chat template and parameters such as temperature or context length.
**Usage:** "Put the system prompt in the Modelfile so everyone on the team gets the same behavior."
**Related:** Ollama, GGUF, system prompt, chat template
**Plain:** A short recipe file that says which model to use and how it should behave.
**Simple:** Like a saved coffee order: base drink, extra shot, no sugar. Anyone can make the same cup from it.

### quantization level names (Q4_K_M, Q8_0)
**Meaning:** Labels on GGUF files that describe how weights are compressed. Q and a number give the rough bits per weight, K marks the k-quant method, and S, M or L mark smaller to larger mixes. Q8_0 is an older, simple eight-bit format.
**Usage:** "Grab the Q4_K_M, it fits in 8 GB and the quality loss is small."
**Related:** GGUF, quantization, bits per weight, llama.cpp
**Plain:** Codes in the file name that tell you how strongly a model was shrunk. Higher numbers mean bigger files and better quality.
**Simple:** Like photo quality settings on a camera: a smaller file saves space but loses some fine detail.

### bits per weight
**Meaning:** The average number of bits used to store each parameter of a quantized model, including extra scaling data. Multiplying it by the parameter count and dividing by eight gives the approximate weight size in bytes.
**Usage:** "At about 5 bits per weight, the 30B model takes under 20 GB before the KV cache."
**Related:** quantization, quantization level names (Q4_K_M, Q8_0), VRAM
**Plain:** How much storage each of the model's numbers takes on average. Fewer bits means a smaller model.
**Simple:** Writing prices rounded to whole dollars takes less room than writing every cent, and a long list shrinks a lot.

### NF4 and bitsandbytes
**Meaning:** NF4 is a four-bit format whose levels are spaced to suit normally distributed weights, introduced with QLoRA. bitsandbytes is a library that provides it and other low-bit loading and optimizers for PyTorch.
**Usage:** "Load the base model in NF4 with bitsandbytes and train the LoRA on one card."
**Related:** QLoRA, quantization, LoRA, VRAM
**Plain:** A compact way of storing a model's numbers, and a tool that applies it, so big models fit on smaller graphics cards.
**Simple:** A ruler with marks packed closely where most measurements fall and spread out at the rare extremes.

### FP8
**Meaning:** Eight-bit floating-point formats, mainly E4M3 and E5M2, that trade precision or range for memory and speed. Recent accelerators compute with them natively, both for inference and, with scaling, in training.
**Usage:** "Serve the FP8 weights, throughput goes up and the evals barely move."
**Related:** quantization, mixed precision training, BF16, tensor cores
**Plain:** A very short way of writing decimal numbers that newer AI chips can calculate with quickly.
**Simple:** Keeping only a couple of leading digits of each number: less exact, but much faster to write and add.

### EXL2 and EXL3 (ExLlama)
**Meaning:** Quantized model formats of the ExLlama projects, which target fast inference on consumer NVIDIA GPUs. EXL2 belongs to ExLlamaV2 and EXL3 to ExLlamaV3, and both allow fractional average bit rates to fit a given amount of VRAM.
**Usage:** "There's an EXL3 quant at 4 bits per weight that fits your card with room for context."
**Related:** quantization, bits per weight, GGUF, GPTQ
**Plain:** File formats that shrink AI models so they run quickly on home graphics cards.
**Simple:** Packing a suitcase to exactly the airline's limit: you pick the compression so the model just fits your card.

### SmoothQuant
**Meaning:** A post-training quantization method that moves part of the difficulty from activation outliers into the weights through a per-channel rescaling that leaves results mathematically equivalent before rounding. Both can then be stored in eight bits with less accuracy loss.
**Usage:** "Naive INT8 broke the model, SmoothQuant got it back close to baseline."
**Related:** quantization, activation (activation tensor, intermediate output), calibration
**Plain:** A trick that evens out a few unusually large numbers so a model can be compressed without losing much quality.
**Simple:** Two people carry bags and one is far too heavy. Moving some weight into the other bag lets both manage, and the total stays the same.

### dynamic vs static quantization
**Meaning:** Two ways to set the scale for quantized activations. Dynamic quantization measures value ranges while the model runs, and static quantization fixes them beforehand from a calibration dataset, which is faster but depends on representative data.
**Usage:** "Static is quicker, but redo calibration with real customer inputs first."
**Related:** quantization, calibration, activation (activation tensor, intermediate output), ONNX Runtime
**Plain:** To shrink numbers you need to know how big they can get. You either check during use or decide in advance from examples.
**Simple:** Adjusting a scale before each weighing, or setting it once after weighing a few typical parcels.

### CPU offloading (layer offload)
**Meaning:** Keeping some of a model's layers or data in system RAM and running them on the CPU when they don't fit in VRAM. It makes larger models usable but much slower, depending on how much leaves the GPU.
**Usage:** "Only 25 layers fit on the GPU, the rest run on the CPU, so expect it to crawl."
**Related:** VRAM, llama.cpp, quantization, unified memory
**Plain:** When the graphics card is too small, part of the model is moved to the computer's ordinary memory and processor. It still works, just slower.
**Simple:** Your desk is full, so some folders stay in the cellar. You can still use them, but each trip down takes time.

### unified memory
**Meaning:** A design where CPU and GPU share one pool of physical memory, as on Apple silicon and some other chips. The GPU can use much of that pool, so a laptop can load models too big for a typical graphics card.
**Usage:** "With 64 GB of unified memory, the 30B quant runs on my laptop."
**Related:** VRAM, CPU offloading (layer offload), quantization
**Plain:** The processor and the graphics chip share the same memory, so more of it is available for AI models.
**Simple:** One big shared table instead of two small ones: a large map fits, and both people can read it without copying.

### out of memory during inference
**Meaning:** A failure when GPU memory can't hold the weights plus the KV cache and temporary tensors, often after long contexts or many simultaneous requests. Fixes include lower concurrency, shorter context limits, quantization or more GPUs.
**Usage:** "We got an OOM at peak time because one user sent a giant document."
**Related:** KV cache, concurrency (concurrent requests), context window, VRAM
**Plain:** The graphics card runs out of room while answering, so a request fails or the whole program stops.
**Simple:** A desk covered with everyone's papers: one more thick binder arrives and there is nowhere to put it.

### KV cache eviction (preemption)
**Meaning:** When a server runs short of cache memory, it removes a running request's key-value cache, either swapping it to system memory or discarding it, and resumes or recomputes it later. It avoids crashes but adds delay.
**Usage:** "Frequent preemptions in the logs mean we're admitting too many long requests."
**Related:** KV cache, concurrency (concurrent requests), continuous batching, request queue
**Plain:** When space runs out, the AI pauses one request, throws away or moves its notes, and catches up on it later.
**Simple:** A student with a small desk puts one half-done exercise aside and later has to reread it before continuing.

### chunked prefill
**Meaning:** Processing a long prompt in smaller pieces and mixing those pieces with other requests' token generation in the same batches. This keeps one large prompt from stalling everyone else's streaming output.
**Usage:** "Turn on chunked prefill, the stutter comes from those long uploads."
**Related:** inter-token latency (ITL), continuous batching, prefill
**Plain:** The AI reads a very long request bit by bit, so other people's answers keep flowing meanwhile.
**Simple:** A cashier scans a huge cart in batches and serves a few quick customers in between.

### cache hit rate (prompt cache)
**Meaning:** The share of input tokens that were reused from a prompt cache instead of processed again. A higher rate lowers cost and time to first token, and it depends on keeping the start of prompts identical.
**Usage:** "Moving the timestamp below the instructions took our cache hit rate from near zero to most of the prompt."
**Related:** prompt caching, load balancing for LLMs (cache-aware routing), time to first token (TTFT)
**Plain:** How much of your request the AI had already read before and could reuse.
**Simple:** If every letter you send starts with the same two pages, the reader only has to study them once, as long as not a word changes.

### n-gram speculation (prompt lookup decoding)
**Meaning:** A form of speculative decoding that proposes the next tokens by finding the recent text earlier in the prompt or output and copying what followed. The model verifies them in one pass. It helps when answers repeat input, as in code editing.
**Usage:** "For rewriting files, prompt lookup gives a nice speedup without a draft model."
**Related:** speculative decoding, Medusa and EAGLE, throughput
**Plain:** The AI guesses the next words by copying from text it has already seen, then quickly checks whether the guess is right.
**Simple:** While retyping a document with small fixes, you paste the next sentence from the original and only check it.

### Medusa and EAGLE
**Meaning:** Speculative decoding methods that add a small trained predictor on top of the model instead of using a separate draft model. Medusa uses extra heads that each guess a later token, and EAGLE predicts ahead from the model's internal features.
**Usage:** "There's an EAGLE head for this model, try it before training a draft model."
**Related:** speculative decoding, n-gram speculation (prompt lookup decoding), model head (classification head)
**Plain:** Two add-ons that let an AI guess several words ahead and then check them at once, which makes answers arrive faster.
**Simple:** An assistant drafts the next few words, and the boss approves them at a glance instead of writing each one.

### typical sampling (locally typical sampling)
**Meaning:** A decoding method that keeps the tokens whose surprise is closest to the average surprise the model expects at that step, then samples from them. It can drop a very predictable token as well as very unlikely ones, unlike top-p.
**Usage:** "Try typical sampling for the stories, top-p keeps giving us the same flat phrases."
**Related:** temperature, top-p (nucleus) sampling, min-p sampling, repetition penalty
**Plain:** A rule for how the AI picks its next word: it skips words that are far too odd and sometimes also ones that are too obvious.
**Simple:** Telling a story to friends, you avoid both the detail everyone already guessed and the one that makes no sense.

### LLM nondeterminism (different answers at temperature zero)
**Meaning:** Even when always picking the most likely token, a served model can return different text for the same prompt. Floating-point addition depends on order, and batch composition and hardware can change that order enough to flip a close choice.
**Usage:** "Don't assert on the exact string, temperature zero still varies on that API."
**Related:** temperature, seed, evals, continuous batching
**Plain:** Asking an AI the same question twice can give slightly different answers, even with randomness turned down, because of tiny rounding differences.
**Simple:** Two nearly tied runners: a tiny gust decides who wins, and the rest of the race story follows from that.

### token healing
**Meaning:** A technique for prompts that end in the middle of a natural token. The last partial token is removed and generation is constrained to start with that text, so the model can pick the token boundary it learned.
**Usage:** "Completions break after a trailing space, token healing fixes that."
**Related:** tokenizer, token, constrained decoding
**Plain:** The AI reads words in fixed pieces. If your text stops halfway through a piece, this steps back and lets the AI finish it properly.
**Simple:** Your sentence stops at "unbeliev", so you erase that fragment and let the writer write the whole word starting that way.

### detokenization (incremental detokenization)
**Meaning:** Turning generated token IDs back into text. While streaming, a server must hold back pieces that don't yet form complete characters, such as part of an emoji, and check for stop strings spanning several tokens.
**Usage:** "The broken symbols in the stream are a detokenization bug with multibyte characters."
**Related:** tokenizer, token ID, streaming, end-of-sequence token (EOS)
**Plain:** The AI produces numbers, and this step turns them back into letters you can read.
**Simple:** Decoding a secret message as it arrives: some symbols only make sense once the next one has come in.

### GPU passthrough to containers (NVIDIA Container Toolkit)
**Meaning:** Making a host's GPUs usable inside containers. With the NVIDIA Container Toolkit, the runtime adds the device files and driver libraries, while the CUDA libraries the application needs come from the image.
**Usage:** "The container can't see the card, install the container toolkit and run it with the gpus flag."
**Related:** Docker, CUDA, driver, Kubernetes
**Plain:** Letting a packaged app, called a container, use the computer's graphics card.
**Simple:** The container is a sealed room, and this adds a hatch so the program inside can reach the powerful machine next door.

### multi-instance GPU (MIG)
**Meaning:** An NVIDIA feature on certain data center GPUs that splits one card into separate instances, each with its own share of compute and memory. Workloads on different instances are isolated from each other.
**Usage:** "Give each small model its own MIG slice so one can't starve the others."
**Related:** GPU sharing (time slicing), VRAM, Kubernetes, model endpoint
**Plain:** One big graphics chip is divided into several smaller ones that work independently.
**Simple:** Splitting a large office into rooms with walls, so each team has its own space and can't disturb the next.

### GPU sharing (time slicing)
**Meaning:** Letting several processes or containers use one GPU by taking turns. It is easy to set up and raises utilization, but gives no memory isolation and one busy workload can slow the others.
**Usage:** "Time slicing is fine for dev notebooks, not for the production model."
**Related:** multi-instance GPU (MIG), GPU passthrough to containers (NVIDIA Container Toolkit), VRAM
**Plain:** Several programs share one graphics card by using it one after another very quickly.
**Simple:** Children taking turns on one game console: everyone gets to play, but all their saved games share the same storage.

### scale to zero
**Meaning:** Shutting down all model replicas when no requests arrive, so idle GPUs cost nothing. The next request must wait while a machine starts and the weights load, which can take from seconds to minutes.
**Usage:** "Scale the internal tool to zero at night, but keep one replica for the public API."
**Related:** cold start, autoscaling, serverless inference (serverless GPU), warmup request
**Plain:** When nobody is using the model, it is switched off to save money. The first person afterwards has to wait.
**Simple:** Turning off the oven between orders saves energy, but the next pizza waits until it heats up again.

### serverless inference (serverless GPU)
**Meaning:** Running models where the provider manages the servers and scaling, and you pay by tokens, requests or compute time used. It suits irregular traffic, with possible cold starts for your own models and less control over hardware.
**Usage:** "Use serverless for the prototype and move to dedicated GPUs if traffic gets steady."
**Related:** scale to zero, model endpoint, provisioned throughput (reserved capacity), cold start
**Plain:** Someone else runs the machines for the AI model, and you pay only for what you use.
**Simple:** Taking a taxi instead of owning a car: you pay per ride and never think about parking or repairs.

### provisioned throughput (reserved capacity)
**Meaning:** Model capacity bought in advance from a provider for a period, giving a set amount of throughput with more predictable performance. You pay for it whether or not it is used.
**Usage:** "We hit rate limits every Monday, price out provisioned throughput."
**Related:** priority tier (service tier), throttling, serverless inference (serverless GPU)
**Plain:** Paying ahead so a certain amount of AI capacity is always kept for you.
**Simple:** Renting a parking spot for the month: it's there every morning, and you pay even on days you stay home.

### priority tier (service tier)
**Meaning:** An option some model providers offer to choose how a request is scheduled. Higher tiers cost more for faster or more dependable processing, and cheaper tiers accept slower or less certain completion.
**Usage:** "Send user chat on the priority tier and the nightly summaries on the cheap one."
**Related:** provisioned throughput (reserved capacity), batch API, latency budget (p95 latency)
**Plain:** You can pay more to have your requests handled sooner, or pay less and wait.
**Simple:** Express versus standard shipping: the same parcel, but one jumps the queue for a higher price.

### regional endpoint
**Meaning:** A model API address whose requests are processed in a chosen geographic region. It is used for data residency requirements or lower network delay, and model choice and price can differ by region.
**Usage:** "Use the EU endpoint for this customer, their contract says data stays in Europe."
**Related:** model endpoint, data residency, sovereign cloud (digital sovereignty)
**Plain:** A version of an AI service that handles your data in a particular part of the world.
**Simple:** Posting your letter at a branch in your own country because the contents aren't allowed to travel abroad.

### WebGPU inference (in-browser models, Transformers.js)
**Meaning:** Running a model on the user's device inside the web browser, using WebGPU to reach the graphics chip. Libraries such as Transformers.js handle loading and execution. Data stays local, but the weights must be downloaded first.
**Usage:** "Run the embedding model in the browser with Transformers.js, so the text never leaves the laptop."
**Related:** ONNX Runtime, quantization, on-device inference
**Plain:** An AI model that runs inside your web page on your own computer instead of on a company's server.
**Simple:** Like a calculator built into the page: it downloads once and then works using your device's own power.

### OpenVINO
**Meaning:** Intel's open-source toolkit for converting, compressing and running models efficiently on Intel CPUs, integrated and discrete GPUs and NPUs.
**Usage:** "Export the detector to OpenVINO and see if the CPU boxes can keep up."
**Related:** ONNX Runtime, TensorRT, quantization
**Plain:** A free Intel tool that makes AI models run faster on Intel chips.
**Simple:** Like tuning a recipe for your particular oven: the dish is the same, but it bakes faster.

### ONNX Runtime
**Meaning:** A cross-platform engine from Microsoft that runs models in the ONNX format, with execution providers that hand work to CPUs, GPUs and other accelerators. It lets a model trained in one framework run elsewhere.
**Usage:** "We train in PyTorch, export to ONNX and serve with ONNX Runtime in the C# app."
**Related:** ONNX, OpenVINO, TensorRT, quantization
**Plain:** Software that runs AI models saved in a common format on many kinds of computers and phones.
**Simple:** A media player for models: save in the common format once, and it plays on many different devices.

### XLA
**Meaning:** Accelerated Linear Algebra, an open-source compiler that turns the math of TensorFlow, JAX and PyTorch programs into optimized code for CPUs, GPUs and TPUs. It compiles for specific tensor shapes, so changing shapes can trigger recompilation.
**Usage:** "Pad the batches to fixed sizes, otherwise XLA recompiles on every request."
**Related:** JAX, TPU, operator fusion (kernel fusion), warmup request
**Plain:** A tool that translates AI calculations into fast instructions for a particular chip.
**Simple:** Instead of reading a recipe line by line, you rewrite it once into an efficient plan for your kitchen.

### operator fusion (kernel fusion)
**Meaning:** Combining several model operations, such as a multiplication, addition and activation function, into one GPU kernel. Intermediate results then don't have to be written to and read back from memory, which saves time.
**Usage:** "The compiled model is faster mostly because of fusion in the attention block."
**Related:** XLA, TensorRT, activation (activation tensor, intermediate output), kernel
**Plain:** Doing several calculation steps in one go, so less time is spent moving numbers back and forth.
**Simple:** Washing, peeling and chopping a carrot while you hold it, instead of putting it back in the fridge after each step.

### warmup request
**Meaning:** A dummy call sent after a model starts so that weights are loaded, kernels compiled and memory allocated before real traffic arrives. Without it, the first users see unusually slow responses.
**Usage:** "Add a warmup request to the startup script and don't mark the pod ready until it returns."
**Related:** cold start, XLA, scale to zero, model endpoint
**Plain:** A practice question sent to the model right after it starts, so the first real user doesn't wait extra long.
**Simple:** Running the tap until the water is warm before someone gets into the shower.

### post-processing
**Meaning:** The code that turns raw model output into something an application can use, such as parsing JSON, removing overlapping detection boxes, applying thresholds or filtering unsafe text.
**Usage:** "The model is fine, our post-processing drops boxes with a threshold that's too high."
**Related:** non-maximum suppression, decision threshold, structured output, guardrails
**Plain:** The cleanup done on the AI's raw answer before people or programs use it.
**Simple:** After a photo is taken, you crop it and straighten it before putting it in a frame.

### graceful degradation
**Meaning:** Designing an AI feature so that when the model is slow, unavailable or returns unusable output, the application still does something useful, such as using a smaller model, a cached answer, keyword search or a clear message.
**Usage:** "If the recommender times out, show the best sellers instead of an empty row."
**Related:** timeout, fallback model, exponential backoff, guardrails
**Plain:** When the smart part breaks, the app falls back to something simpler instead of failing completely.
**Simple:** When an escalator stops, you can still walk up it like ordinary stairs.

### timeout
**Meaning:** The longest an application waits for a model call before giving up. Generation time grows with output length and reasoning, so limits are often set separately for the first token, gaps in the stream and the whole request.
**Usage:** "The 30 second timeout kills our long reports, stream them and time out on silence instead."
**Related:** streaming, time to first token (TTFT), long-running generation (background mode), exponential backoff
**Plain:** A time limit: if the AI hasn't answered by then, the app stops waiting.
**Simple:** You hang up if nobody answers after many rings, but not while the other person is still talking.

### exponential backoff
**Meaning:** Retrying a failed model call after waits that grow each time, usually with some randomness added. It is used for rate limit and overload errors so that many clients don't hit the service again at once.
**Usage:** "Wrap the embedding job in backoff with jitter, we keep getting 429s."
**Related:** throttling, rate limit, timeout, request queue
**Plain:** If the service says it's too busy, you try again after a short wait, then a longer one, then longer still.
**Simple:** Redialing a busy number after one minute, then two, then four, instead of calling nonstop.

### throttling
**Meaning:** Deliberately slowing or rejecting requests when a caller exceeds limits on requests or tokens, or when model capacity is tight. Providers commonly signal it with HTTP status 429.
**Usage:** "The batch job is getting throttled, lower the parallelism or ask for a higher limit."
**Related:** rate limit, exponential backoff, request queue, priority tier (service tier)
**Plain:** The service holds you back when you ask for too much at once, so others still get their turn.
**Simple:** A ticket counter that serves each person only a few tickets at a time during a rush.

### load testing (LLM benchmark tool)
**Meaning:** Sending simulated traffic to a model server to measure time to first token, token speed, throughput and errors at different concurrency levels. Realistic prompt and answer lengths matter, since they change results strongly.
**Usage:** "Load test with our real prompt lengths, the short synthetic ones make it look great."
**Related:** time to first token (TTFT), concurrency (concurrent requests), goodput, inter-token latency (ITL)
**Plain:** Pretending many people are using the AI at once to see how slow it gets before real users do.
**Simple:** Before opening a new bridge, you drive heavy trucks over it and watch how it holds.

### activation (activation tensor, intermediate output)
**Meaning:** The values a layer produces for a particular input and passes on during a model run. Their memory grows with batch size and input size, and they are stored during training for the backward pass.
**Usage:** "The weights fit, but the activations blow up memory at batch size 16."
**Related:** layer, activation function, gradient checkpointing, out of memory during inference
**Plain:** The in-between results a model calculates on the way from your question to its answer.
**Simple:** The scratch work in a long sum: not the formula and not the final answer, but the numbers written down along the way.

### long-running generation (background mode)
**Meaning:** Model tasks that take minutes, such as deep research or video generation, handled asynchronously. The request returns a job ID at once, and the client polls or receives a webhook when the result is ready.
**Usage:** "Run the report in background mode, the browser connection won't survive that long."
**Related:** timeout, webhook, batch API, streaming
**Plain:** For slow jobs, the AI gives you a ticket number right away and you collect the result later.
**Simple:** Dropping off a suit at the cleaners: you get a slip and come back instead of waiting at the counter.
