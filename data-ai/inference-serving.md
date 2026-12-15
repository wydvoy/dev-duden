# Inference and Serving

### Inference
**Meaning:** Running a trained model to produce outputs for new inputs, without updating weights. It is what users experience: latency, cost and quality all come from here.
**Usage:** "Training took a week; inference is what we pay for every day."
**Related:** Serving, Throughput, Latency

### Serving
**Meaning:** The infrastructure and process that keeps a model loaded and answers requests over an API. It handles batching, scheduling, scaling and failure recovery.
**Usage:** "We serve the small model on CPU and the large one on A100s behind a queue."
**Related:** Inference, vLLM, Autoscaling

### Quantization
**Meaning:** Reducing the numeric precision of model weights or activations, for example to 8-bit or 4-bit, to shrink memory and speed inference. A small accuracy loss usually buys large cost and latency gains.
**Usage:** "4-bit quantization halved the GPU count for the same throughput."
**Related:** GPTQ, AWQ, GGUF

### INT8 quantization
**Meaning:** Storing weights in 8-bit integers with per-channel scales, often applied to linear layers. It gives a solid speedup with almost no quality loss on most models.
**Usage:** "INT8 weights plus fp16 activations kept the model at 99% of its fp16 score."
**Related:** Quantization, INT4 quantization, Calibration

### INT4 quantization (W4A16)
**Meaning:** Compressing weights to 4-bit integers while keeping activations in 16-bit. It is the common setup for running large models on a single consumer or workstation GPU.
**Usage:** "A W4A16 build of the 70B fits on two 24 GB cards."
**Related:** Quantization, GPTQ, GGUF

### GPTQ
**Meaning:** A post-training weight quantization method that uses a second-order error correction from calibration data to quantize each layer. Typically produces 4-bit models optimized for GPU inference.
**Usage:** "Use the GPTQ checkpoint with the matching vLLM flag for 4-bit inference."
**Related:** AWQ, Quantization, Calibration

### AWQ (activation-aware weight quantization)
**Meaning:** A 4-bit weight quantization method that protects the small fraction of weights most sensitive to activation magnitude. It tends to preserve quality better than naive quantization on small models.
**Usage:** "AWQ at 4-bit kept more of the math ability than the GPTQ build."
**Related:** GPTQ, Quantization, Calibration

### GGUF
**Meaning:** A file format for quantized models designed for CPU and mixed CPU/GPU inference, produced by the llama.cpp toolchain. It packs weights and metadata in one file with several quantization levels.
**Usage:** "Ship the Q4_K_M GGUF for laptops and the fp16 weights for the server."
**Related:** Quantization, llama.cpp, Tensor parallelism

### Calibration data (quantization)
**Meaning:** A small sample of representative text used to choose quantization parameters and scales. A calibration set that does not match the deployment domain degrades accuracy.
**Usage:** "Calibrate on domain text, not wiki text, if the production traffic is code."
**Related:** GPTQ, AWQ, Quantization

### Quantization accuracy loss
**Meaning:** The degradation a quantized model suffers relative to its full-precision version. It shows up first on reasoning, long context and rare tokens.
**Usage:** "Measure the loss on a real eval: perplexity barely moves but reasoning drops."
**Related:** Quantization, Perplexity, Evaluation

### KV cache
**Meaning:** The stored key and value tensors for previously processed tokens, so generation does not recompute the whole context each step. It makes autoregressive decoding fast but grows with context length and batch size.
**Usage:** "The KV cache is eating 20 GB at 8k context with batch 16."
**Related:** Attention, PagedAttention, Context window

### KV cache quantization
**Meaning:** Storing the KV cache in lower precision, commonly fp8 or int8, to reduce its memory footprint. It enables longer contexts and larger batches at a small quality cost.
**Usage:** "FP8 KV cache let us double the batch size on the same GPU."
**Related:** KV cache, Quantization, Memory footprint

### PagedAttention
**Meaning:** A memory-management scheme that stores the KV cache in fixed-size blocks and maps them via page tables, avoiding fragmentation from variable-length sequences. It is the core idea behind vLLM's throughput gains.
**Usage:** "PagedAttention lets the server hold many sequences without pre-allocating max context per request."
**Related:** KV cache, Continuous batching, vLLM

### Prefill
**Meaning:** The phase of inference that processes the whole prompt in parallel and fills the KV cache before the first output token. It is compute-bound and determines time to first token.
**Usage:** "Long prompts make prefill dominate: that is why TTFT is high."
**Related:** Decode phase, TTFT, KV cache

### Decode phase (generation)
**Meaning:** The autoregressive loop that produces output tokens one at a time, each needing a full pass over past state. It is memory-bandwidth bound and much slower per token than prefill.
**Usage:** "In decode, the GPU is mostly waiting on memory, not computing."
**Related:** Prefill, Throughput, TPOT

### Continuous batching
**Meaning:** A serving scheduler that adds new requests into a running batch and evicts finished ones at every decode step, instead of waiting for the slowest sequence. It dramatically improves GPU utilization.
**Usage:** "With continuous batching we handle 4x the concurrent users on the same GPU."
**Related:** Batching, PagedAttention, Throughput

### Static batching
**Meaning:** Grouping requests into a fixed batch and generating until all finish. It wastes compute when sequences have different lengths.
**Usage:** "Static batching idled the GPU while one long request kept generating."
**Related:** Continuous batching, Batching, Latency

### Speculative decoding
**Meaning:** Using a small draft model to propose several tokens which the large model verifies in a single forward pass. It produces the same distribution as the large model but faster when the draft is accurate.
**Usage:** "Speculative decoding got us 2x tokens per second with no quality change."
**Related:** Draft model, Throughput, Decode phase

### Draft model
**Meaning:** The cheap model used in speculative decoding to generate candidate tokens for the target model to verify. Its acceptance rate determines the speedup.
**Usage:** "A 1B draft model matched the 70B's token distribution well enough for a 60% acceptance rate."
**Related:** Speculative decoding, Distillation, Model cascading

### TTFT (time to first token)
**Meaning:** The latency from request arrival to the first streamed output token. It is dominated by queueing, prefill and prompt length, and is what users feel as "responsiveness".
**Usage:** "P99 TTFT is 800 ms with a 4k prompt, which is over our budget."
**Related:** TPOT, Prefill, Latency

### TPOT (time per output token)
**Meaning:** The average time between successive output tokens once generation starts, inverse of per-stream speed. It determines how fast the answer appears to be typed.
**Usage:** "TPOT is 35 ms on this model, so a 400-token answer takes 14 seconds."
**Related:** TTFT, Decode phase, Throughput

### Latency
**Meaning:** The wall-clock time a request takes from submission to completion. It is a distribution, so always quote percentiles rather than means.
**Usage:** "Look at p50 and p95 latency, not the average, because tail latency is what users notice."
**Related:** TTFT, TPOT, Throughput

### Throughput (tokens per second)
**Meaning:** The total number of tokens the system generates per unit time across all requests. Throughput and per-request latency usually trade off through batch size.
**Usage:** "We push throughput to 8k tokens/s at the cost of higher p95 latency."
**Related:** Latency, Continuous batching, Batch

### Memory-bandwidth bound
**Meaning:** A workload limited by how fast weights can be read from memory rather than by arithmetic, which describes single-stream LLM decoding. The fix is bigger batches or smaller weights.
**Usage:** "Decoding is memory-bandwidth bound, so quantization helps more than more FLOPs."
**Related:** Decode phase, Quantization, Roofline

### Roofline model
**Meaning:** A performance model that shows whether a kernel is limited by compute or by memory bandwidth, using arithmetic intensity. It guides optimization decisions.
**Usage:** "By roofline, prefill is compute bound and decode is memory bound."
**Related:** Memory-bandwidth bound, Throughput, Latency

### Tensor parallelism (TP)
**Meaning:** Splitting individual layers' weight matrices across devices so each GPU computes a slice of every layer. Requires fast interconnect because activations are exchanged every layer.
**Usage:** "TP=8 keeps a 70B model in memory but needs NVLink between the cards."
**Related:** Pipeline parallelism, Data parallelism, Model parallelism

### Pipeline parallelism (PP)
**Meaning:** Placing different layers on different devices so a batch flows through the stack in stages. It needs enough micro-batches to keep all stages busy.
**Usage:** "PP=2 across nodes works fine if you size the micro-batch to hide bubbles."
**Related:** Tensor parallelism, Data parallelism, Model parallelism

### Data parallelism (DP)
**Meaning:** Replicating the full model on multiple devices, each processing different requests or batches. It scales throughput without splitting the model.
**Usage:** "Use plain data parallelism for serving; the model fits on one card."
**Related:** Tensor parallelism, Pipeline parallelism, Batch

### Expert parallelism (MoE)
**Meaning:** Distributing the experts of a mixture-of-experts model across devices so each handles a subset of routed tokens. It scales capacity without scaling per-token compute.
**Usage:** "With expert parallelism, only two experts fire per token, so it reads as a small dense model."
**Related:** Mixture of experts, Tensor parallelism, Routing

### Model parallelism
**Meaning:** Any strategy that splits a single model across multiple devices, including tensor and pipeline parallelism. Needed when weights do not fit on one GPU.
**Usage:** "We hit the memory wall, so we had to move to model parallelism."
**Related:** Tensor parallelism, Pipeline parallelism, Memory footprint

### Disaggregated prefill and decode
**Meaning:** Running the prefill and decode phases on separate pools of machines so each can be sized and scaled for its own bottleneck. It improves utilization for mixed workloads with long prompts.
**Usage:** "Long-document summarization pushed us to split prefill and decode pools."
**Related:** Prefill, Decode phase, Serving

### vLLM
**Meaning:** An open-source high-throughput LLM serving engine built around PagedAttention and continuous batching. It exposes an OpenAI-compatible API and supports most popular quantizations.
**Usage:** "Spin up vLLM with the model path and point the client at its OpenAI-compatible endpoint."
**Related:** PagedAttention, Continuous batching, TGI

### TGI (Text Generation Inference)
**Meaning:** Hugging Face's production LLM serving toolkit with continuous batching, streaming and quantization support. It is a common alternative to vLLM.
**Usage:** "The TGI server is already handling the chat traffic behind the gateway."
**Related:** vLLM, Serving, Streaming

### Inference engine (serving framework)
**Meaning:** The software that loads weights, schedules requests and executes kernels: vLLM, TGI, TensorRT-LLM, llama.cpp. The choice materially changes latency and cost.
**Usage:** "Pick the engine before tuning the model; they differ by 2x on tokens per second."
**Related:** Serving, vLLM, Kernel

### Kernel (CUDA kernel)
**Meaning:** A low-level GPU function, such as attention or a matrix multiply, fused for speed. Modern serving stacks swap in specialized kernels like FlashAttention.
**Usage:** "Fused kernels made the attention step 3x faster at long context."
**Related:** FlashAttention, Inference engine, Roofline

### FlashAttention
**Meaning:** A memory-efficient exact attention implementation that avoids materializing the full attention matrix by tiling and recomputing. It reduces memory use and speeds up long-context training and inference.
**Usage:** "FlashAttention is on by default in the trainer and it is why 32k context fits."
**Related:** Attention, Kernel, Context window

### Prefix caching (prompt caching)
**Meaning:** Reusing the computed KV cache for a shared prompt prefix across requests so it is only prefilled once. It cuts TTFT and cost when many requests share a long system prompt or document.
**Usage:** "Prefix caching cut our TTFT in half because all users share the same 3k-token system prompt."
**Related:** KV cache, Prefill, TTFT

### Prompt caching
**Meaning:** Storing and reusing the processed form of repeated prompt content, either on the serving stack or via a provider-level cache. Billed tokens and latency both drop on cache hits.
**Usage:** "Our prompts hit the prompt cache 80% of the time, which lowered cost noticeably."
**Related:** Prefix caching, Semantic caching, TTFT

### Greedy decoding
**Meaning:** Choosing the highest-probability token at every step. It is deterministic and repeatable but can be repetitive and bland.
**Usage:** "Use greedy decoding for extraction tasks where determinism matters."
**Related:** Sampling, Temperature, Beam search

### Sampling
**Meaning:** Randomly drawing the next token from the model's probability distribution, controlled by temperature and truncation settings. It produces varied outputs instead of one deterministic path.
**Usage:** "Switch to sampling for creative copy and greedy for JSON output."
**Related:** Temperature, Top-p sampling, Top-k sampling

### Top-p sampling (nucleus sampling)
**Meaning:** Restricting sampling to the smallest set of tokens whose cumulative probability exceeds p, usually 0.9 to 0.95. It cuts long tail nonsense while preserving diversity.
**Usage:** "Set temperature 0.7 and top-p 0.95 for chat."
**Related:** Top-k sampling, Temperature, Sampling

### Top-k sampling
**Meaning:** Sampling only from the k highest-probability tokens at each step. A simple way to limit diversity in the tail.
**Usage:** "Top-k 50 with temperature 0.8 gave a good balance."
**Related:** Top-p sampling, Temperature, Sampling

### Repetition penalty
**Meaning:** A penalty applied to tokens already generated to discourage loops and verbatim repetition. Too strong and the text becomes awkward and evasive.
**Usage:** "The model loops without a repeat penalty of 1.1."
**Related:** Sampling, Temperature, Decode phase

### Stop sequence (stop token)
**Meaning:** A string or token that ends generation when produced. It prevents the model from running past the end of an answer.
**Usage:** "Pass a stop sequence on the newline after the JSON block."
**Related:** Generation, Sampling, Streaming

### Structured output (constrained decoding)
**Meaning:** Forcing the output to follow a schema, such as JSON or a grammar, by masking logits or validating the result. It makes model output machine-parseable.
**Usage:** "Use constrained decoding for the extraction endpoint so the JSON always parses."
**Related:** Logits, Guardrails, Function calling

### Grammar-constrained decoding
**Meaning:** A decoding strategy that only allows tokens consistent with a formal grammar, such as a context-free grammar or a JSON schema. It guarantees syntactically valid output without post-processing.
**Usage:** "Grammar-constrained decoding guarantees the response matches our schema."
**Related:** Structured output, Logits, Sampling

### Logit bias
**Meaning:** An adjustment added to specific tokens' logits before sampling to make them more or less likely. It can ban certain tokens or push the model toward a phrase.
**Usage:** "Apply a logit bias to block the words we must never output."
**Related:** Logits, Sampling, Guardrails

### Streaming
**Meaning:** Sending the generated output incrementally as tokens arrive instead of waiting for the full response. It improves perceived latency without changing total generation time.
**Usage:** "Users see the first line in under a second thanks to streaming."
**Related:** TTFT, Serving, Latency

### Autoscaling
**Meaning:** Scaling the number of serving replicas up or down based on load or queue depth. GPU capacity is expensive, so the tradeoff is headroom versus cost.
**Usage:** "Autoscale on queue depth rather than CPU, because GPU load does not drive CPU."
**Related:** Serving, Cold start, Rate limiting

### Cold start
**Meaning:** The delay when a new instance must load model weights and initialize before serving. It makes fast scale-up hard for large models and pushes designs toward warm pools.
**Usage:** "A 70B cold start is two minutes, so we keep two replicas warm at night."
**Related:** Warm pool, Autoscaling, Serving

### Warm pool
**Meaning:** A set of idle-but-loaded instances kept ready to absorb traffic spikes. It trades idle cost for instant capacity.
**Usage:** "We keep a warm pool of one replica so scaling never triggers a cold start."
**Related:** Cold start, Autoscaling, Throughput

### Rate limiting
**Meaning:** Enforcing a maximum number of requests or tokens per user per time window to protect the service. Often paired with per-user token quotas.
**Usage:** "Rate limit by tokens per minute, not requests, because prompts vary widely."
**Related:** Throttling, Autoscaling, Serving

### Batching window
**Meaning:** The short time a server waits to collect requests into a batch before running them. A larger window means better throughput but worse latency.
**Usage:** "A 10 ms batching window smoothed GPU utilization without hurting latency."
**Related:** Continuous batching, Latency, Throughput

### Guardrails
**Meaning:** Checks around the model's input and output that block unsafe, off-topic or malformed content. They are policy enforcement, not model behavior.
**Usage:** "Input guardrails strip PII and output guardrails block disallowed topics."
**Related:** Safety classifier, Content filter, Prompt injection

### Content filter (moderation)
**Meaning:** A classifier or policy layer that screens text for unsafe content on the way in or out. It is usually separate from the generation model.
**Usage:** "The content filter rejected 1% of outputs and flagged them for review."
**Related:** Guardrails, Safety classifier, Refusal behavior

### Model routing
**Meaning:** Choosing which model serves a request based on difficulty, cost, or category. It lets the system use a cheap model most of the time and escalate on hard cases.
**Usage:** "Route simple queries to the 7B and escalations to the 70B."
**Related:** Model cascading, Confidence threshold, Serving

### Multi-LoRA serving
**Meaning:** Serving many LoRA adapters on a single base model, switching per request. It cuts memory cost when many customers or tasks need different fine-tunes.
**Usage:** "With multi-LoRA serving, 50 tenants share one base model in GPU memory."
**Related:** LoRA, Serving, Adapter

### Aborting generation
**Meaning:** Stopping an in-flight generation early when the client disconnects or a budget is exceeded. Implementing it prevents wasted GPU capacity.
**Usage:** "Cancel the request when the client hangs up; otherwise a timed-out request still burns tokens."
**Related:** Streaming, Throughput, Serving
