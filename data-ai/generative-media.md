# Generative Media

### Diffusion model
**Meaning:** A generative model that learns to reverse a noising process, turning pure noise into an image or signal step by step. It is the dominant architecture for image and video generation.
**Usage:** "The diffusion model starts from static and denoises it into the picture."
**Related:** Latent diffusion, Denoising, Sampling

### Latent space
**Meaning:** A compressed representation where generation happens, rather than in raw pixel space. Working in latent space makes diffusion far cheaper.
**Usage:** "Generate in latent space at 64x64, then decode to the final 1024 image."
**Related:** Latent diffusion, VAE, Autoencoder

### Latent diffusion (LDM)
**Meaning:** Diffusion performed in a learned latent space rather than pixel space, conditioned on text or other signals. It is the design behind Stable Diffusion-class models.
**Usage:** "Latent diffusion is why a decent GPU can paint a 1024 image in seconds."
**Related:** Diffusion model, Latent space, U-Net

### VAE (variational autoencoder)
**Meaning:** A model that encodes input into a probability distribution over latents and decodes samples back, giving a smooth, sampleable latent space. It is the compressor in latent diffusion pipelines.
**Usage:** "The VAE decode is the bottleneck: swap in a tiled decoder for big images."
**Related:** Latent space, Autoencoder, Latent diffusion

### U-Net
**Meaning:** The convolutional network that predicts noise at each diffusion step, with a contracting path down and an expanding path up. It is the standard denoiser in older diffusion models.
**Usage:** "The U-Net conditions on the text embedding at every resolution."
**Related:** Diffusion model, DiT, Denoising

### DiT (diffusion transformer)
**Meaning:** A diffusion model whose denoiser is a transformer operating on latent patches, in place of a U-Net. It scales predictably and now dominates large text-to-video and text-to-image models.
**Usage:** "The DiT backbone is why the video model trains so cleanly at scale."
**Related:** Transformer, U-Net, Diffusion model

### Denoising (noise prediction)
**Meaning:** The model's prediction, at each step, of the noise to remove from a noisy latent to get closer to clean data. Sampling is repeated denoising from pure noise.
**Usage:** "Lower guidance makes the denoising follow the prompt less literally."
**Related:** Diffusion model, Scheduler, Sampling steps

### Forward process (noising)
**Meaning:** The training-time process that gradually adds Gaussian noise to a clean image until it is pure noise. The model learns to invert it.
**Usage:** "The forward process defines the noise schedule the sampler later reverses."
**Related:** Reverse process, Noise schedule, Denoising

### Reverse process (sampling)
**Meaning:** The generation-time process that starts from noise and iteratively denoises to a sample. Steps, scheduler and guidance control its quality and cost.
**Usage:** "Most samplers spend the reverse process budget on the first ten steps."
**Related:** Sampling steps, Scheduler, Guidance scale

### Noise schedule (beta schedule)
**Meaning:** The sequence defining how much noise is added at each timestep during training. Its shape shapes what the model learns at each noise level.
**Usage:** "A cosine noise schedule spends more steps near the clean end."
**Related:** Forward process, Scheduler, Beta schedule

### Sampling steps (inference steps, NFE)
**Meaning:** The number of denoising iterations used to produce one sample. More steps usually help up to a point, then plateau while cost keeps rising.
**Usage:** "20 sampling steps is plenty with this scheduler; 50 just burns time."
**Related:** Scheduler, Guidance scale, Latency

### Scheduler (sampler)
**Meaning:** The algorithm deciding how to step through noise levels during sampling, such as DDIM, Euler or DPM-Solver. It determines quality at a given step count.
**Usage:** "Switch the scheduler to DPM++ and 20 steps looks like 50."
**Related:** Sampling steps, Noise schedule, Denoising

### CFG (classifier-free guidance)
**Meaning:** A sampling technique that pushes the sample away from the unconditional prediction toward the conditional one, scaled by guidance weight. It trades diversity for prompt adherence.
**Usage:** "CFG at 7 sticks to the prompt; at 2 it wanders artistically."
**Related:** Guidance scale, Sampling steps, Prompt adherence

### Guidance scale
**Meaning:** The strength of classifier-free guidance during sampling. Higher values follow the prompt harder but can oversaturate and artifact.
**Usage:** "Drop the guidance scale to 5: at 9 the skin looks plastic."
**Related:** CFG, Sampling steps, Scheduler

### Negative prompt
**Meaning:** Text describing what to avoid in the image, sampled as the unconditional branch in CFG. It suppresses common failure modes like watermarks and extra limbs.
**Usage:** "Add 'blurry, watermark, deformed hands' to the negative prompt."
**Related:** CFG, Prompt, Guidance scale

### Seed
**Meaning:** The integer that initializes the random noise, making a generation reproducible. Same seed, prompt and settings give the same image.
**Usage:** "Keep the seed so the client can regenerate the exact variant."
**Related:** Sampling steps, Prompt, Reproducibility

### Text-to-image (T2I)
**Meaning:** Generating an image from a natural-language description. It is the interface most users meet diffusion through.
**Usage:** "Text-to-image replaced the stock-photo search for the marketing mockups."
**Related:** Prompt, Diffusion model, Image-to-image

### Image-to-image (img2img)
**Meaning:** Generating a new image conditioned on a reference image, usually by noising it partially and denoising with a prompt. The noise level controls how much of the original survives.
**Usage:** "Run img2img at 0.4 strength to restyle the photo without moving the subject."
**Related:** Denoising strength, Inpainting, Style transfer

### Denoising strength
**Meaning:** How much noise is applied to an input image before denoising in img2img. Low keeps the composition, high redraws it.
**Usage:** "Denoising strength 0.75 was too much: the building changed shape."
**Related:** Image-to-image, Noise schedule, Scheduler

### Inpainting
**Meaning:** Filling a masked region of an image with generated content that blends with the surroundings. The mask defines exactly what may change.
**Usage:** "Inpaint the billboard region so the placeholder sign disappears."
**Related:** Mask, Outpainting, Image editing

### Outpainting
**Meaning:** Extending an image beyond its borders by generating content for the new area. It is inpainting applied to canvas expansion.
**Usage:** "Outpaint two more panels so the hero image fits the wide banner."
**Related:** Inpainting, Canvas expansion, Latent diffusion

### Mask (selection mask)
**Meaning:** A binary map marking which pixels inpainting may alter and which are frozen. Feathered edges hide the seam.
**Usage:** "Feather the mask by 8 pixels or you will see the rectangle."
**Related:** Inpainting, Feathering, Alpha channel

### ControlNet
**Meaning:** An auxiliary network that conditions diffusion on a spatial map, such as depth, edges or pose, alongside the prompt. It gives precise layout control text cannot.
**Usage:** "Drive the pose with a ControlNet skeleton map and the hands finally land right."
**Related:** Conditioning, Depth map, Pose estimation

### Conditioning (conditioning signal)
**Meaning:** Any extra input steering generation beyond the prompt: a depth map, a reference image, a class label. Stronger conditioning narrows what the model may invent.
**Usage:** "The depth conditioning kept the room layout while the style changed."
**Related:** ControlNet, Image-to-image, Prompt

### Depth map
**Meaning:** A per-pixel estimate of distance from the camera, used as a structural condition for generation. It preserves perspective while allowing content changes.
**Usage:** "Extract a depth map from the photo and regenerate it in a new style."
**Related:** ControlNet, Conditioning, Monocular depth

### Canny edge map
**Meaning:** An edge-detection image used as a ControlNet condition to preserve line structure. It locks composition while freeing color and texture.
**Usage:** "Canny edges from the sketch kept the drawing's lines under the new render."
**Related:** ControlNet, Edge detection, Conditioning

### Pose estimation (keypoint detection)
**Meaning:** Detecting body joint positions in an image, used to condition character generation. It enables consistent characters across scenes.
**Usage:** "Condition on the pose joints and the dancer stays on-model."
**Related:** ControlNet, OpenPose, Conditioning

### OpenPose
**Meaning:** A pose-estimation format of detected body keypoints used widely as a ControlNet input. Its skeleton representation is the de facto standard.
**Usage:** "Feed the OpenPose skeleton from the reference photo into ControlNet."
**Related:** Pose estimation, ControlNet, Skeleton

### LoRA for images (style LoRA)
**Meaning:** A small fine-tuned adapter that teaches a diffusion model a style, character or object. It is trained on a handful of images and applied at a chosen strength.
**Usage:** "Train a LoRA on twelve product photos so every render matches the catalog."
**Related:** LoRA, Fine-tuning, Adapter strength

### LoRA strength (adapter weight)
**Meaning:** The multiplier applied to a LoRA's effect during generation, usually between 0 and 1.5. Too high burns the style into every pixel.
**Usage:** "LoRA at 0.8 was subtle; at 1.4 the face melted."
**Related:** LoRA for images, Guidance scale, Sampling

### Checkpoint (image model checkpoint)
**Meaning:** A full fine-tuned diffusion model file, often merged with a VAE and text encoders. In community slang, 'the checkpoint' is the base model itself.
**Usage:** "Load the animagine checkpoint: it is already merged and ready."
**Related:** Base model, VAE, Model merging

### Text encoder (CLIP text encoder)
**Meaning:** The network that turns the prompt into embeddings the denoiser conditions on. Its vocabulary and language coverage limit what details the model can express.
**Usage:** "The text encoder truncates at 77 tokens, so long prompts lose their tail."
**Related:** Tokenizer, Embedding, Prompt

### CLIP
**Meaning:** A contrastive model that embeds images and text into a shared space, originally for zero-shot classification. It underpins prompt conditioning and image scoring.
**Usage:** "Score prompt-image alignment with CLIP before showing candidates."
**Related:** Text encoder, Embedding, CLIP score

### CLIP score
**Meaning:** The cosine similarity between a generated image's CLIP embedding and its prompt's embedding. It is a cheap proxy for prompt adherence.
**Usage:** "Filter ten candidates by CLIP score and show the user the best three."
**Related:** CLIP, Best-of-N, Prompt adherence

### Prompt adherence (prompt fidelity)
**Meaning:** How faithfully a generated image or video matches the prompt's content. High adherence and high aesthetics frequently pull against each other.
**Usage:** "Prompt adherence is up but composition got worse: tune the sampler."
**Related:** CFG, CLIP score, Guidance scale

### Sampler (alternative term)
**Meaning:** In community usage, the combination of scheduler and step count configuring generation. People say 'the sampler' when they mean the whole sampling recipe.
**Usage:** "The sampler that worked was Euler ancestral at 28 steps."
**Related:** Scheduler, Sampling steps, CFG

### Euler ancestral sampler
**Meaning:** A stochastic sampler that adds noise between steps, giving more variety per seed. Popular for its painterly results at moderate step counts.
**Usage:** "Euler ancestral gives looser, more varied images than the deterministic solvers."
**Related:** Scheduler, Sampling steps, Seed

### DDIM sampler
**Meaning:** A deterministic, fast sampler that can use far fewer steps than the original DDPM process. It trades some diversity for speed and consistency.
**Usage:** "DDIM at 25 steps reproduced the seed exactly across runs."
**Related:** Scheduler, Sampling steps, Seed

### DPM-Solver (DPM++)
**Meaning:** A family of high-order ODE solvers for diffusion sampling that reach good quality in few steps. It is the default fast option in many frontends.
**Usage:** "DPM++ 2M Karras gets clean results in 18 steps."
**Related:** Scheduler, Sampling steps, ODE solver

### Upscaling (super-resolution)
**Meaning:** Increasing an image's resolution with a dedicated model that hallucinates plausible detail. It is not the same as resizing: new detail is invented.
**Usage:** "Upscale 2x after generation or the print at A3 falls apart."
**Related:** Super-resolution, Latent space, Tiling

### Tiling (tiled decoding)
**Meaning:** Processing a large image in overlapping tiles to fit memory or avoid seams. Used for giant upscales and high-resolution VAE decoding.
**Usage:** "Enable tiled VAE decode or a 4k image OOMs the GPU."
**Related:** Upscaling, VAE, Memory footprint

### Seam (tile seam)
**Meaning:** A visible boundary where tiles or inpainted regions fail to blend. Feathering and overlap exist to hide them.
**Usage:** "The seam runs straight through the sky: increase the tile overlap."
**Related:** Tiling, Mask, Inpainting

### Face restoration (face fix)
**Meaning:** A specialized model pass that repairs faces in generated images, which diffusion renders poorly at small sizes. CodeFormer and GFPGAN are typical tools.
**Usage:** "Run face restoration on the crowd scene or nobody is recognizable."
**Related:** Upscaling, Image-to-image, Artifact

### Artifact (generation artifact)
**Meaning:** A visible defect produced by the model, such as extra fingers, warped text or merged objects. Artifacts are densest where the model is uncertain.
**Usage:** "The artifact on the hand is why we regenerate at higher resolution."
**Related:** Face restoration, Prompt adherence, Quality

### Style transfer
**Meaning:** Applying the visual style of one image or style description to the content of another. It is the classic use of img2img and LoRAs.
**Usage:** "Style transfer turned the sketch into a watercolor with the same composition."
**Related:** Image-to-image, LoRA for images, Conditioning

### Reference image (style reference)
**Meaning:** An image supplied to guide the look or subject of a generation, via img2img, adapter or attention tricks. The reference defines what 'similar' means to the model.
**Usage:** "Pass the mood board as a style reference and the palette locks in."
**Related:** Image-to-image, Conditioning, IP-Adapter

### IP-Adapter
**Meaning:** An adapter that conditions diffusion on a reference image's embedding, without fine-tuning. It gives image-prompt control on top of a text prompt.
**Usage:** "IP-Adapter kept the product's colors while changing only the backdrop."
**Related:** Reference image, ControlNet, Adapter

### AnimateDiff
**Meaning:** A technique that adds temporal motion modules to an image diffusion model to produce short animated clips. It animates a still model with minimal training.
**Usage:** "AnimateDiff turned the single hero still into a 4-second loop."
**Related:** Video generation, Temporal consistency, Motion module

### Text-to-video (T2V)
**Meaning:** Generating video directly from a text prompt. It extends diffusion or autoregressive models into the time axis, with consistency as the hard part.
**Usage:** "Text-to-video still struggles with hands over time."
**Related:** Video generation, Temporal consistency, Diffusion transformer

### Image-to-video (I2V)
**Meaning:** Animating a still image into a video with a prompt describing the motion. Starting from a real frame anchors identity and composition.
**Usage:** "Image-to-video keeps the product shot identical and only moves the water."
**Related:** Text-to-video, Animation, Motion prompt

### Temporal consistency (flicker)
**Meaning:** Whether objects, lighting and identity stay stable across video frames. Flicker is the most visible failure of video models.
**Usage:** "Temporal consistency breaks at lap 3: the runner's jacket changes color."
**Related:** Text-to-video, Motion module, Video generation

### Motion module
**Meaning:** The temporal layers added to a diffusion model so frames attend to each other over time. They are what make it a video model instead of repeated images.
**Usage:** "Swap the motion module and the camera moves become smoother."
**Related:** AnimateDiff, Temporal consistency, Video generation

### Keyframe (first/last frame conditioning)
**Meaning:** Supplying start and end frames so a video model interpolates the motion between them. It gives directors precise endpoints.
**Usage:** "Condition on first and last keyframes and the transition lands exactly."
**Related:** Image-to-video, Conditioning, Interpolation

### Frame interpolation
**Meaning:** Generating intermediate frames between existing ones to raise frame rate or smooth motion. It is a post-process separate from generation.
**Usage:** "Interpolate to 60 fps: the generated 12 fps looks choppy."
**Related:** Temporal consistency, Video generation, Optical flow

### Optical flow
**Meaning:** Per-pixel motion vectors between frames, used for interpolation, warping and motion control. Flow errors cause the classic melting artifacts.
**Usage:** "Use the optical flow to warp the previous frame into the next."
**Related:** Frame interpolation, Motion estimation, Temporal consistency

### Rollout (video rollout / extension)
**Meaning:** Extending a generated clip by feeding its last frame back in as the next starting image. Errors compound with each extension.
**Usage:** "Each rollout drifted more: after five extensions the scene was unrelated."
**Related:** Image-to-video, Temporal consistency, autoregressive video

### Autoregressive video model
**Meaning:** A video model that generates frames or tokens sequentially, each conditioned on the past, like a language model over pixels. It can extend indefinitely but drifts.
**Usage:** "An autoregressive video model can roll forever, and eventually invents a new room."
**Related:** Rollout, Text-to-video, Next-token prediction

### Text-to-speech (TTS)
**Meaning:** Synthesizing spoken audio from text with a learned voice model. Modern neural TTS is fluent enough that prosody and speaker identity are the differentiators.
**Usage:** "Neural TTS now handles the podcast voiceover without sounding robotic."
**Related:** Voice cloning, Vocoder, Prosody

### Voice cloning (voice conversion, zero-shot TTS)
**Meaning:** Synthesizing speech in a target speaker's voice from a short reference sample. It raises consent and impersonation concerns that gate deployment.
**Usage:** "Voice cloning needs the speaker's consent recorded before we enable it."
**Related:** TTS, Speaker embedding, Consent

### Vocoder
**Meaning:** The component that turns a spectrogram or acoustic features into a waveform. Its quality sets the ceiling on speech naturalness.
**Usage:** "The vocoder is where the metallic edge comes from: upgrade it."
**Related:** TTS, Mel spectrogram, Waveform

### Mel spectrogram
**Meaning:** A perceptual frequency representation of audio used as the intermediate between text and waveform. Most TTS and voice models pass through it.
**Usage:** "Predict the mel spectrogram, then let the vocoder render it."
**Related:** Vocoder, Audio embedding, TTS

### Speaker embedding (voice embedding)
**Meaning:** A vector summarizing a voice's timbre and identity, extracted from reference audio. It is what voice cloning conditions on.
**Usage:** "Average the speaker embeddings from the samples for a stabler clone."
**Related:** Voice cloning, Embedding, TTS

### Prosody
**Meaning:** The rhythm, stress and intonation pattern of speech. Flat prosody is the classic 'robot voice' complaint in TTS.
**Usage:** "Fix the prosody at sentence boundaries: every clause ends like a question."
**Related:** TTS, Vocoder, Speech synthesis

### Speech-to-text (STT, ASR)
**Meaning:** Transcribing spoken audio into text, the reverse of TTS. Word error rate is its standard metric.
**Usage:** "STT accuracy decides whether voice input is usable for dictation."
**Related:** Automatic speech recognition, Word error rate, TTS

### Word error rate (WER)
**Meaning:** The edit distance between a transcript and the reference, normalized by reference length. Lower is better; single digits are production-usable.
**Usage:** "WER is 6% on clean audio and 18% on calls with accents."
**Related:** Speech-to-text, Evaluation, Transcription

### Audio generation (text-to-audio)
**Meaning:** Generating sound effects, music or ambience from a text prompt. It extends diffusion to the time-frequency domain.
**Usage:** "Text-to-audio replaced the stock sound library for the prototype."
**Related:** Diffusion model, TTS, Spectrogram

### Music generation
**Meaning:** Generating musical audio from prompts or conditioning signals. Structure over minutes is the hard part, not local timbre.
**Usage:** "Music generation nails a 30-second loop but loses the chorus."
**Related:** Audio generation, Long-form generation, Conditioning

### Flux / SDXL-class checkpoint (base image model generations)
**Meaning:** Successive generations of open text-to-image architectures: SDXL improved scale and prompt handling, Flux moved to diffusion transformers with better typography. Generation names signal architecture, not just size.
**Usage:** "Moving to the Flux-class checkpoint fixed the mangled text in posters."
**Related:** DiT, Diffusion model, Text encoder

### Typographic failure (text rendering)
**Meaning:** Garbled or misspelled words rendered inside generated images, a long-standing diffusion weakness. Better text encoders and DiT attention largely fixed it.
**Usage:** "Posters still show typographic failure on the brand name."
**Related:** Text encoder, Prompt adherence, Artifact

### Consistency (character consistency)
**Meaning:** Keeping the same character, product or style recognizable across many generated images or frames. It is the core problem LoRAs and references solve.
**Usage:** "Character consistency across 40 panels is why we trained a LoRA."
**Related:** LoRA for images, Reference image, IP-Adapter

### Generation pipeline (media pipeline)
**Meaning:** The end-to-end chain (prompt, sampler, upscaler, face fix, export) that turns a request into a deliverable asset. Each stage is independently tunable.
**Usage:** "The generation pipeline queues jobs, upscales winners and exports WebP."
**Related:** Job queue, Batch generation, Serving

### Batch generation (grid generation)
**Meaning:** Producing many candidates from one prompt in a grid to pick from. Selection, not generation, is usually the bottleneck.
**Usage:** "Generate a 3x3 batch grid and let the art director pick."
**Related:** Best-of-N, CLIP score, Seed

### Human preference for media (aesthetic score)
**Meaning:** Learned scorers that predict how much humans would like an image, trained on preference data. They rank candidates without a human in the loop.
**Usage:** "Rank by the aesthetic score and only surface the top decile."
**Related:** CLIP score, Best-of-N, Reward model

### Watermarking (AI content watermark)
**Meaning:** Embedding a robust, often imperceptible mark in generated media to identify its origin. It is a provenance and policy requirement for many deployments.
**Usage:** "Watermark every export so downstream misuse is traceable."
**Related:** Provenance, Content credentials, Policy

### Content credentials (C2PA)
**Meaning:** Cryptographically signed provenance metadata attached to media describing its origin and edits. It is the emerging standard for content authenticity.
**Usage:** "Sign exports with content credentials so newsrooms can verify them."
**Related:** Watermarking, Provenance, Metadata
