# Generative Media

### Diffusion model
**Meaning:** A generative model that learns to reverse a noising process, turning pure noise into an image or signal step by step. It is the dominant architecture for image and video generation.
**Usage:** "The diffusion model starts from static and denoises it into the picture."
**Related:** Latent diffusion, Denoising, Sampling
**Plain:** An AI model that learns to remove noise step by step, so it can start from random static and gradually turn it into an image, video or sound. Most image and video generators work this way.
**Simple:** A blurry, snowy TV screen slowly clears, frame by frame, until a sharp picture of a cat appears.

### Latent space
**Meaning:** A compressed representation where generation happens, rather than in raw pixel space. Working in latent space makes diffusion far cheaper.
**Usage:** "Generate in latent space at 64x64, then decode to the final 1024 image."
**Related:** Latent diffusion, VAE, Autoencoder
**Plain:** A squeezed-down version of an image where the model does its work instead of handling every pixel. Working there makes image generation much cheaper.
**Simple:** An architect sketches a house as a small floor plan first, then a builder turns that plan into the full-size building.

### Latent diffusion (LDM)
**Meaning:** Diffusion performed in a learned latent space rather than pixel space, conditioned on text or other signals. It is the design behind Stable Diffusion-class models.
**Usage:** "Latent diffusion is why a decent GPU can paint a 1024 image in seconds."
**Related:** Diffusion model, Latent space, U-Net
**Plain:** The step-by-step noise removal of image generation, done on a compressed version of the image instead of every pixel, and steered by text or other inputs. Many popular image generators use this design.
**Simple:** A painter works out a scene on a postcard-sized sketch following your description, then a helper blows it up into a full poster.

### VAE (variational autoencoder)
**Meaning:** A model that encodes input into a probability distribution over latents and decodes samples back, giving a smooth, sampleable latent space. It is the compressor in latent diffusion pipelines.
**Usage:** "The VAE decode is the bottleneck: swap in a tiled decoder for big images."
**Related:** Latent space, Autoencoder, Latent diffusion
**Plain:** A model with two halves: one squeezes an image into a compact description, the other rebuilds an image from it. Its compact descriptions vary smoothly, so new ones can be picked and turned into images.
**Simple:** You fold a big map into a pocket-sized card, then unfold it later and get the full map back, nearly unchanged.

### U-Net
**Meaning:** The convolutional network that predicts noise at each diffusion step, with a contracting path down and an expanding path up. It is the standard denoiser in older diffusion models.
**Usage:** "The U-Net conditions on the text embedding at every resolution."
**Related:** Diffusion model, DiT, Denoising
**Plain:** The network older image generators use to guess the noise to remove at each step. It shrinks the image down to see the big picture, then expands it back up to restore detail.
**Simple:** Squint at a messy photo to see the overall shapes, then lean in close to fix each spot while keeping those shapes.

### DiT (diffusion transformer)
**Meaning:** A diffusion model whose denoiser is a transformer operating on latent patches, in place of a U-Net. It scales predictably and now dominates large text-to-video and text-to-image models.
**Usage:** "The DiT backbone is why the video model trains so cleanly at scale."
**Related:** Transformer, U-Net, Diffusion model
**Plain:** An image or video generator whose noise-removing part is a transformer (the design behind language models) working on small patches of the compressed image, instead of a U-Net. It improves predictably as it grows.
**Simple:** A big jigsaw is cleaned up by a team where every piece checks every other piece before deciding how to fix itself.

### Denoising (noise prediction)
**Meaning:** The model's prediction, at each step, of the noise to remove from a noisy latent to get closer to clean data. Sampling is repeated denoising from pure noise.
**Usage:** "Lower guidance makes the denoising follow the prompt less literally."
**Related:** Diffusion model, Scheduler, Sampling steps
**Plain:** At each step, the model guesses which noise to remove from a noisy image to bring it closer to a clean one. Generating an image means repeating this many times, starting from pure noise.
**Simple:** Someone wipes a fogged-up window a little at a time, each wipe revealing more of the garden behind it.

### Forward process (noising)
**Meaning:** The training-time process that gradually adds Gaussian noise to a clean image until it is pure noise. The model learns to invert it.
**Usage:** "The forward process defines the noise schedule the sampler later reverses."
**Related:** Reverse process, Noise schedule, Denoising
**Plain:** During training, random noise is added to a clean image a bit at a time until only static remains. The model learns to undo these steps.
**Simple:** Drop ink into clear water, a little more each second, until the whole glass is murky and the original water is gone.

### Reverse process (sampling)
**Meaning:** The generation-time process that starts from noise and iteratively denoises to a sample. Steps, scheduler and guidance control its quality and cost.
**Usage:** "Most samplers spend the reverse process budget on the first ten steps."
**Related:** Sampling steps, Scheduler, Guidance scale
**Plain:** When making an image, the model starts from static and removes noise again and again until a picture appears. The number of steps and the settings used decide quality and cost.
**Simple:** A sculptor starts with a rough block and chips away in passes. More careful passes give a finer statue but take longer.

### Noise schedule (beta schedule)
**Meaning:** The sequence defining how much noise is added at each timestep during training. Its shape shapes what the model learns at each noise level.
**Usage:** "A cosine noise schedule spends more steps near the clean end."
**Related:** Forward process, Scheduler, Beta schedule
**Plain:** A plan that sets how much noise gets added at each training step. Its shape decides how much the model practices on slightly noisy versus very noisy images.
**Simple:** A teacher smudges practice photos a little more each round. Students then practise on lightly smudged and heavily smudged photos in whatever mix the teacher chose.

### Sampling steps (inference steps, NFE)
**Meaning:** The number of denoising iterations used to produce one sample. More steps usually help up to a point, then plateau while cost keeps rising.
**Usage:** "20 sampling steps is plenty with this scheduler; 50 just burns time."
**Related:** Scheduler, Guidance scale, Latency
**Plain:** How many rounds of noise removal the model runs to make one image. More rounds usually help at first, then quality stops improving while the time and cost keep growing.
**Simple:** Polishing a shoe: the first few rubs make it shine, but after a while extra rubbing just tires your arm.

### Scheduler (sampler)
**Meaning:** The algorithm deciding how to step through noise levels during sampling, such as DDIM, Euler or DPM-Solver. It determines quality at a given step count.
**Usage:** "Switch the scheduler to DPM++ and 20 steps looks like 50."
**Related:** Sampling steps, Noise schedule, Denoising
**Plain:** The method that decides how the model moves from heavy noise to a clean image during generation, such as how big each step is. A better method gives better images with the same number of steps.
**Simple:** Two hikers take the same number of steps down a hill. One picks smarter footholds and reaches the bottom cleaner and closer to the path.

### CFG (classifier-free guidance)
**Meaning:** A sampling technique that pushes the sample away from the unconditional prediction toward the conditional one, scaled by guidance weight. It trades diversity for prompt adherence.
**Usage:** "CFG at 7 sticks to the prompt; at 2 it wanders artistically."
**Related:** Guidance scale, Sampling steps, Prompt adherence
**Plain:** While generating, the model compares what it would make with your prompt against what it would make without it, then pushes the image further toward the prompt version. Stronger pushing follows the prompt more but varies less.
**Simple:** You ask a friend to draw a red boat. Each time they drift toward any old boat, you nudge them back toward red boat.

### Guidance scale
**Meaning:** The strength of classifier-free guidance during sampling. Higher values follow the prompt harder but can oversaturate and artifact.
**Usage:** "Drop the guidance scale to 5: at 9 the skin looks plastic."
**Related:** CFG, Sampling steps, Scheduler
**Plain:** A setting for how hard the generator is pushed to follow your prompt. Higher values stick to the prompt more closely but can make colors too intense and add visible flaws.
**Simple:** Turn a photo filter's strength dial up a little and the sunset glows; crank it all the way and faces look like plastic.

### Negative prompt
**Meaning:** Text describing what to avoid in the image, sampled as the unconditional branch in CFG. It suppresses common failure modes like watermarks and extra limbs.
**Usage:** "Add 'blurry, watermark, deformed hands' to the negative prompt."
**Related:** CFG, Prompt, Guidance scale
**Plain:** Text listing what you do not want in a generated image. The generator steers away from it, which helps avoid common flaws like watermarks or extra arms.
**Simple:** Ordering a pizza, you add a note: no olives, no burnt crust. The cook keeps those things off your pie.

### Text-to-image (T2I)
**Meaning:** Generating an image from a natural-language description. It is the interface most users meet diffusion through.
**Usage:** "Text-to-image replaced the stock-photo search for the marketing mockups."
**Related:** Prompt, Diffusion model, Image-to-image
**Plain:** An AI model creates a picture from a written description in everyday language. This is how most people first use image generators.
**Simple:** You type a sentence about a cat wearing a raincoat on a rainy street, and a matching picture appears.

### Image-to-image (img2img)
**Meaning:** Generating a new image conditioned on a reference image, usually by noising it partially and denoising with a prompt. The noise level controls how much of the original survives.
**Usage:** "Run img2img at 0.4 strength to restyle the photo without moving the subject."
**Related:** Denoising strength, Inpainting, Style transfer
**Plain:** A model makes a new image based on one you supply: it partly scrambles your picture with noise, then rebuilds it following a prompt. Less scrambling keeps more of the original.
**Simple:** You hand an artist a holiday photo and say make it look like a comic. They trace over it, keeping the people where they stand.

### Denoising strength
**Meaning:** How much noise is applied to an input image before denoising in img2img. Low keeps the composition, high redraws it.
**Usage:** "Denoising strength 0.75 was too much: the building changed shape."
**Related:** Image-to-image, Noise schedule, Scheduler
**Plain:** In image-to-image, a setting for how much noise is added to your picture before rebuilding it. Low keeps the layout; high lets the model redraw it.
**Simple:** Lightly sand an old painting and repaint, and the scene stays. Sand it almost blank, and the new painting barely resembles it.

### Inpainting
**Meaning:** Filling a masked region of an image with generated content that blends with the surroundings. The mask defines exactly what may change.
**Usage:** "Inpaint the billboard region so the placeholder sign disappears."
**Related:** Mask, Outpainting, Image editing
**Plain:** Generating new content for a marked area of an image so it blends with what surrounds it. The marked area (the mask) decides exactly what may change.
**Simple:** You circle a stranger in your beach photo, and the picture refills that spot with sand and waves that match the rest.

### Outpainting
**Meaning:** Extending an image beyond its borders by generating content for the new area. It is inpainting applied to canvas expansion.
**Usage:** "Outpaint two more panels so the hero image fits the wide banner."
**Related:** Inpainting, Canvas expansion, Latent diffusion
**Plain:** Making an image bigger by generating new content beyond its original edges, so the scene continues naturally. It is the same fill-in technique, applied to the added empty space.
**Simple:** A square photo of a lighthouse gets wider: the sea, rocks and sky keep going on both sides as if the camera saw more.

### Mask (selection mask)
**Meaning:** A binary map marking which pixels inpainting may alter and which are frozen. Feathered edges hide the seam.
**Usage:** "Feather the mask by 8 pixels or you will see the rectangle."
**Related:** Inpainting, Feathering, Alpha channel
**Plain:** A black-and-white map that marks which pixels the generator may change and which must stay as they are. Softening its edges hides the border between old and new.
**Simple:** Before painting a wall, you cover the window frames with tape. Only the uncovered wall gets new color.

### ControlNet
**Meaning:** An auxiliary network that conditions diffusion on a spatial map, such as depth, edges or pose, alongside the prompt. It gives precise layout control text cannot.
**Usage:** "Drive the pose with a ControlNet skeleton map and the hands finally land right."
**Related:** Conditioning, Depth map, Pose estimation
**Plain:** An add-on network that guides image generation with a layout picture, such as a depth map, outlines or a body pose, alongside the text prompt. It controls placement in ways words alone cannot.
**Simple:** You give an artist a stick-figure sketch along with your description. The finished drawing keeps every arm and leg exactly where your stick figure had them.

### Conditioning (conditioning signal)
**Meaning:** Any extra input steering generation beyond the prompt: a depth map, a reference image, a class label. Stronger conditioning narrows what the model may invent.
**Usage:** "The depth conditioning kept the room layout while the style changed."
**Related:** ControlNet, Image-to-image, Prompt
**Plain:** Any extra input that steers image generation besides the text prompt, such as a reference picture or a map of distances. The more it guides, the less the model makes up on its own.
**Simple:** A cake decorator gets your words plus a photo of the cake you want. The more photos you add, the less they improvise.

### Depth map
**Meaning:** A per-pixel estimate of distance from the camera, used as a structural condition for generation. It preserves perspective while allowing content changes.
**Usage:** "Extract a depth map from the photo and regenerate it in a new style."
**Related:** ControlNet, Conditioning, Monocular depth
**Plain:** An image where each pixel shows how far that spot is from the camera. Image generators use it to keep the scene's shape and perspective while changing what things look like.
**Simple:** A gray picture of your living room, closer things lighter, lets the app repaint it as a jungle with the sofa still in place.

### Canny edge map
**Meaning:** An edge-detection image used as a ControlNet condition to preserve line structure. It locks composition while freeing color and texture.
**Usage:** "Canny edges from the sketch kept the drawing's lines under the new render."
**Related:** ControlNet, Edge detection, Conditioning
**Plain:** An outline-only image made by detecting edges in a picture, used to guide generation. It keeps the lines and layout fixed while colors and textures can change.
**Simple:** A coloring-book page holds the lines of a drawing. Anyone can fill it in with new colors, but the shapes stay put.

### Pose estimation (keypoint detection)
**Meaning:** Detecting body joint positions in an image, used to condition character generation. It enables consistent characters across scenes.
**Usage:** "Condition on the pose joints and the dancer stays on-model."
**Related:** ControlNet, OpenPose, Conditioning
**Plain:** Finding where a person's joints, such as shoulders, elbows and knees, are in an image. Those points can guide image generation so a character holds the same pose across scenes.
**Simple:** A photo of a dancer is turned into a stick figure with dots at each joint, then an artist draws a knight in that exact stance.

### OpenPose
**Meaning:** A pose-estimation format of detected body keypoints used widely as a ControlNet input. Its skeleton representation is the de facto standard.
**Usage:** "Feed the OpenPose skeleton from the reference photo into ControlNet."
**Related:** Pose estimation, ControlNet, Skeleton
**Plain:** A widely used format that records a person's detected body points as a simple skeleton. It is the usual pose input for guiding image generation with ControlNet.
**Simple:** A dancer's photo becomes a colorful stick figure, and any drawing tool that reads it can copy the same stance.

### LoRA for images (style LoRA)
**Meaning:** A small fine-tuned adapter that teaches a diffusion model a style, character or object. It is trained on a handful of images and applied at a chosen strength.
**Usage:** "Train a LoRA on twelve product photos so every render matches the catalog."
**Related:** LoRA, Fine-tuning, Adapter strength
**Plain:** A small add-on trained on a handful of images that teaches an image generator a particular style, character or object. You attach it when generating and choose how strongly it applies.
**Simple:** Show an artist a dozen photos of your dog, and from then on they can draw that exact dog in any scene you ask for.

### LoRA strength (adapter weight)
**Meaning:** The multiplier applied to a LoRA's effect during generation, usually between 0 and 1.5. Too high burns the style into every pixel.
**Usage:** "LoRA at 0.8 was subtle; at 1.4 the face melted."
**Related:** LoRA for images, Guidance scale, Sampling
**Plain:** A number that sets how strongly a style add-on affects generated images, usually from 0 to about 1.5. Set too high, the style overwhelms every part of the picture.
**Simple:** A spoon of chili flakes livens up the soup. Dump in the whole jar and every bite tastes only of chili.

### Checkpoint (image model checkpoint)
**Meaning:** A full fine-tuned diffusion model file, often merged with a VAE and text encoders. In community slang, 'the checkpoint' is the base model itself.
**Usage:** "Load the animagine checkpoint: it is already merged and ready."
**Related:** Base model, VAE, Model merging
**Plain:** A complete saved image-generation model file, often bundled with the parts that compress images and read prompts. In community talk, the checkpoint simply means the main model being used.
**Simple:** Swapping a game cartridge: pop in a different one and the same console plays a whole different game.

### Text encoder (CLIP text encoder)
**Meaning:** The network that turns the prompt into embeddings the denoiser conditions on. Its vocabulary and language coverage limit what details the model can express.
**Usage:** "The text encoder truncates at 77 tokens, so long prompts lose their tail."
**Related:** Tokenizer, Embedding, Prompt
**Plain:** The network that turns your written prompt into numbers the image generator follows. The words and languages it understands limit which details the generator can show.
**Simple:** A waiter writes your order in kitchen shorthand. If the shorthand has no symbol for a dish, the cook never hears about it.

### CLIP
**Meaning:** A contrastive model that embeds images and text into a shared space, originally for zero-shot classification. It underpins prompt conditioning and image scoring.
**Usage:** "Score prompt-image alignment with CLIP before showing candidates."
**Related:** Text encoder, Embedding, CLIP score
**Plain:** A model that turns both pictures and text into numbers placed in the same space, so a matching image and caption land close together. Image generators use it to follow prompts and rate results.
**Simple:** Mix photos and captions in a pile, and a sorter pairs each beach photo with the caption saying beach, without being taught beaches.

### CLIP score
**Meaning:** The cosine similarity between a generated image's CLIP embedding and its prompt's embedding. It is a cheap proxy for prompt adherence.
**Usage:** "Filter ten candidates by CLIP score and show the user the best three."
**Related:** CLIP, Best-of-N, Prompt adherence
**Plain:** A number showing how closely a generated image matches its prompt, measured by how near CLIP places the two. It is a quick, cheap stand-in for judging whether the prompt was followed.
**Simple:** Ten drawings of a dog on a skateboard are each given a match score, and the three highest are shown first.

### Prompt adherence (prompt fidelity)
**Meaning:** How faithfully a generated image or video matches the prompt's content. High adherence and high aesthetics frequently pull against each other.
**Usage:** "Prompt adherence is up but composition got worse: tune the sampler."
**Related:** CFG, CLIP score, Guidance scale
**Plain:** How closely a generated image or video matches what the prompt asked for. Making it match exactly and making it beautiful often work against each other.
**Simple:** You ask for a purple elephant in a teacup. One picture shows exactly that but looks awkward; another looks lovely but the elephant is gray.

### Sampler (alternative term)
**Meaning:** In community usage, the combination of scheduler and step count configuring generation. People say 'the sampler' when they mean the whole sampling recipe.
**Usage:** "The sampler that worked was Euler ancestral at 28 steps."
**Related:** Scheduler, Sampling steps, CFG
**Plain:** In everyday community talk, the sampler means the whole recipe for generating an image: the stepping method plus how many steps to run.
**Simple:** A baker's 'recipe' means the oven setting and baking time together, not just one of them.

### Euler ancestral sampler
**Meaning:** A stochastic sampler that adds noise between steps, giving more variety per seed. Popular for its painterly results at moderate step counts.
**Usage:** "Euler ancestral gives looser, more varied images than the deterministic solvers."
**Related:** Scheduler, Sampling steps, Seed
**Plain:** A method of stepping from noise to an image that adds fresh random noise between steps. The same starting point can give more varied, painterly results.
**Simple:** Two painters start from the same sketch, but each splashes a little random paint between strokes, so their finished pictures differ.

### DDIM sampler
**Meaning:** A deterministic, fast sampler that can use far fewer steps than the original DDPM process. It trades some diversity for speed and consistency.
**Usage:** "DDIM at 25 steps reproduced the seed exactly across runs."
**Related:** Scheduler, Sampling steps, Seed
**Plain:** A predictable method of turning noise into an image that needs far fewer steps than the original approach. The same starting point always gives the same image, trading some variety for speed.
**Simple:** Follow the same shortcut map twice from the same spot and you always arrive at the same house, faster than the long route.

### DPM-Solver (DPM++)
**Meaning:** A family of high-order ODE solvers for diffusion sampling that reach good quality in few steps. It is the default fast option in many frontends.
**Usage:** "DPM++ 2M Karras gets clean results in 18 steps."
**Related:** Scheduler, Sampling steps, ODE solver
**Plain:** A family of math-heavy methods for stepping from noise to an image that predict the path accurately, so good results come in few steps. Many image apps use it as their fast default.
**Simple:** A skilled hiker reads the slope ahead and takes long, confident strides, reaching the bottom in a few steps instead of many tiny ones.

### Upscaling (super-resolution)
**Meaning:** Increasing an image's resolution with a dedicated model that hallucinates plausible detail. It is not the same as resizing: new detail is invented.
**Usage:** "Upscale 2x after generation or the print at A3 falls apart."
**Related:** Super-resolution, Latent space, Tiling
**Plain:** A model makes an image larger and fills in believable new detail as it goes. Unlike simple resizing, the added detail is invented, not recovered.
**Simple:** A tiny blurry photo of a brick wall is enlarged, and crisp brick edges appear, drawn in as the picture grows.

### Tiling (tiled decoding)
**Meaning:** Processing a large image in overlapping tiles to fit memory or avoid seams. Used for giant upscales and high-resolution VAE decoding.
**Usage:** "Enable tiled VAE decode or a 4k image OOMs the GPU."
**Related:** Upscaling, VAE, Memory footprint
**Plain:** Handling a big image in smaller overlapping squares one at a time so it fits in memory and the edges blend. Used for very large enlargements and final image rendering.
**Simple:** Mowing a huge lawn in overlapping strips, so no patch is missed and no stripe lines show.

### Seam (tile seam)
**Meaning:** A visible boundary where tiles or inpainted regions fail to blend. Feathering and overlap exist to hide them.
**Usage:** "The seam runs straight through the sky: increase the tile overlap."
**Related:** Tiling, Mask, Inpainting
**Plain:** A visible line where separately generated pieces of an image, or a filled-in area, fail to blend with their surroundings. Soft edges and overlapping pieces are used to hide it.
**Simple:** A wall is papered in strips, and one strip's pattern doesn't line up, leaving an obvious line down the middle.

### Face restoration (face fix)
**Meaning:** A specialized model pass that repairs faces in generated images, which diffusion renders poorly at small sizes. CodeFormer and GFPGAN are typical tools.
**Usage:** "Run face restoration on the crowd scene or nobody is recognizable."
**Related:** Upscaling, Image-to-image, Artifact
**Plain:** An extra pass with a specialized model that repairs faces in generated images. Image generators often draw small faces poorly, so this pass cleans them up.
**Simple:** In a crowd picture, every tiny face looks smudged. A touch-up artist goes face by face, fixing eyes and mouths.

### Artifact (generation artifact)
**Meaning:** A visible defect produced by the model, such as extra fingers, warped text or merged objects. Artifacts are densest where the model is uncertain.
**Usage:** "The artifact on the hand is why we regenerate at higher resolution."
**Related:** Face restoration, Prompt adherence, Quality
**Plain:** A visible mistake an image generator makes, such as extra fingers, scrambled lettering or objects melting into each other. These mistakes cluster where the model is least sure.
**Simple:** A generated party photo looks great until you spot a guest with six fingers holding a cup fused to the table.

### Style transfer
**Meaning:** Applying the visual style of one image or style description to the content of another. It is the classic use of img2img and LoRAs.
**Usage:** "Style transfer turned the sketch into a watercolor with the same composition."
**Related:** Image-to-image, LoRA for images, Conditioning
**Plain:** Taking the look of one image or style description and applying it to the content of another. The subject and layout stay; the colors, brushwork and mood change.
**Simple:** A pencil sketch of your street turns into a watercolor painting, every house and tree still in the same spot.

### Reference image (style reference)
**Meaning:** An image supplied to guide the look or subject of a generation, via img2img, adapter or attention tricks. The reference defines what 'similar' means to the model.
**Usage:** "Pass the mood board as a style reference and the palette locks in."
**Related:** Image-to-image, Conditioning, IP-Adapter
**Plain:** A picture you give the generator to guide the look or subject of what it makes. The reference shows the model what similar should mean.
**Simple:** You hand a hairdresser a photo and say make it like this. The cut follows the picture, not a vague description.

### IP-Adapter
**Meaning:** An adapter that conditions diffusion on a reference image's embedding, without fine-tuning. It gives image-prompt control on top of a text prompt.
**Usage:** "IP-Adapter kept the product's colors while changing only the backdrop."
**Related:** Reference image, ControlNet, Adapter
**Plain:** An add-on that lets an image generator take a picture as part of the prompt, alongside the text, without retraining the model. The result borrows the reference picture's look.
**Simple:** You show a decorator a photo of your favorite mug and say a kitchen in this style. The kitchen comes back in those exact colors.

### AnimateDiff
**Meaning:** A technique that adds temporal motion modules to an image diffusion model to produce short animated clips. It animates a still model with minimal training.
**Usage:** "AnimateDiff turned the single hero still into a 4-second loop."
**Related:** Video generation, Temporal consistency, Motion module
**Plain:** A technique that adds motion-handling parts to an existing image generator so it can make short animated clips, with little extra training.
**Simple:** A still drawing of a campfire gets a small add-on, and suddenly the flames flicker and the smoke drifts in a short loop.

### Text-to-video (T2V)
**Meaning:** Generating video directly from a text prompt. It extends diffusion or autoregressive models into the time axis, with consistency as the hard part.
**Usage:** "Text-to-video still struggles with hands over time."
**Related:** Video generation, Temporal consistency, Diffusion transformer
**Plain:** An AI model creates a video directly from a written description. Making each frame is the easy part; keeping things consistent from frame to frame is hard.
**Simple:** You type a dog chasing a ball on a beach, and a short clip plays, though the dog's collar keeps changing color.

### Image-to-video (I2V)
**Meaning:** Animating a still image into a video with a prompt describing the motion. Starting from a real frame anchors identity and composition.
**Usage:** "Image-to-video keeps the product shot identical and only moves the water."
**Related:** Text-to-video, Animation, Motion prompt
**Plain:** An AI model animates a still picture into a video, following a prompt that describes the motion. Starting from the real picture keeps the subject and layout the same.
**Simple:** A still photo of a lake comes alive: ripples spread and clouds drift, while the boat and trees stay exactly as photographed.

### Temporal consistency (flicker)
**Meaning:** Whether objects, lighting and identity stay stable across video frames. Flicker is the most visible failure of video models.
**Usage:** "Temporal consistency breaks at lap 3: the runner's jacket changes color."
**Related:** Text-to-video, Motion module, Video generation
**Plain:** Whether objects, lighting and people stay the same from one video frame to the next. When they don't, the video flickers, which is the most noticeable flaw of video generators.
**Simple:** In a generated clip, a runner's red jacket turns blue for a moment, then back to red.

### Motion module
**Meaning:** The temporal layers added to a diffusion model so frames attend to each other over time. They are what make it a video model instead of repeated images.
**Usage:** "Swap the motion module and the camera moves become smoother."
**Related:** AnimateDiff, Temporal consistency, Video generation
**Plain:** Extra layers added to an image generator that let each frame take the other frames into account. They turn it into a video maker instead of one that draws unrelated pictures.
**Simple:** Flipbook artists who peek at the previous page draw a smooth bouncing ball; artists who never look draw a ball that jumps around.

### Keyframe (first/last frame conditioning)
**Meaning:** Supplying start and end frames so a video model interpolates the motion between them. It gives directors precise endpoints.
**Usage:** "Condition on first and last keyframes and the transition lands exactly."
**Related:** Image-to-video, Conditioning, Interpolation
**Plain:** You give a video generator the first and last frames, and it fills in the motion between them. This lets you fix exactly where a shot begins and ends.
**Simple:** You show a photo of a closed flower and one of it fully open, and the clip shows it blooming between the two.

### Frame interpolation
**Meaning:** Generating intermediate frames between existing ones to raise frame rate or smooth motion. It is a post-process separate from generation.
**Usage:** "Interpolate to 60 fps: the generated 12 fps looks choppy."
**Related:** Temporal consistency, Video generation, Optical flow
**Plain:** Creating in-between frames from the existing ones to make motion smoother or play at a higher frame rate. It is a separate step done after the video is generated.
**Simple:** A choppy flipbook gets extra pages drawn between each pair, so the bouncing ball now glides smoothly.

### Optical flow
**Meaning:** Per-pixel motion vectors between frames, used for interpolation, warping and motion control. Flow errors cause the classic melting artifacts.
**Usage:** "Use the optical flow to warp the previous frame into the next."
**Related:** Frame interpolation, Motion estimation, Temporal consistency
**Plain:** A map of how each pixel moves from one video frame to the next. It is used to create in-between frames and guide motion; mistakes in it cause melting-looking images.
**Simple:** Arrows drawn on a video frame show each leaf drifting left and each car moving right, ready to predict the next frame.

### Rollout (video rollout / extension)
**Meaning:** Extending a generated clip by feeding its last frame back in as the next starting image. Errors compound with each extension.
**Usage:** "Each rollout drifted more: after five extensions the scene was unrelated."
**Related:** Image-to-video, Temporal consistency, autoregressive video
**Plain:** Making a generated clip longer by using its last frame as the start of the next clip. Small errors add up with each extension, so the scene drifts.
**Simple:** Telephone game with video: each new clip starts from the last frame of the previous one, and after several rounds the kitchen has become a garden.

### Autoregressive video model
**Meaning:** A video model that generates frames or tokens sequentially, each conditioned on the past, like a language model over pixels. It can extend indefinitely but drifts.
**Usage:** "An autoregressive video model can roll forever, and eventually invents a new room."
**Related:** Rollout, Text-to-video, Next-token prediction
**Plain:** A video model that creates frames one after another, each based on what came before, much as a language model writes word by word. It can keep going indefinitely but slowly drifts.
**Simple:** A storyteller adds one sentence at a time, based on the last. The story never has to end, but eventually wanders far from the start.

### Text-to-speech (TTS)
**Meaning:** Synthesizing spoken audio from text with a learned voice model. Modern neural TTS is fluent enough that prosody and speaker identity are the differentiators.
**Usage:** "Neural TTS now handles the podcast voiceover without sounding robotic."
**Related:** Voice cloning, Vocoder, Prosody
**Plain:** Turning written text into spoken audio using a trained voice model. Modern voices sound fluent, so what sets them apart is natural rhythm and how recognizable the voice is.
**Simple:** Your map app reads out turn left in two hundred meters in a smooth, friendly voice.

### Voice cloning (voice conversion, zero-shot TTS)
**Meaning:** Synthesizing speech in a target speaker's voice from a short reference sample. It raises consent and impersonation concerns that gate deployment.
**Usage:** "Voice cloning needs the speaker's consent recorded before we enable it."
**Related:** TTS, Speaker embedding, Consent
**Plain:** Generating speech that sounds like a specific person, using a short recording of them. Because it can be used to imitate someone, consent and misuse concerns limit where it is allowed.
**Simple:** After hearing a few seconds of your grandmother's voice, an app reads a bedtime story that sounds like her, but only with her permission.

### Vocoder
**Meaning:** The component that turns a spectrogram or acoustic features into a waveform. Its quality sets the ceiling on speech naturalness.
**Usage:** "The vocoder is where the metallic edge comes from: upgrade it."
**Related:** TTS, Mel spectrogram, Waveform
**Plain:** The part of a speech system that turns a description of sounds over time into actual audio you can hear. How good it is limits how natural the voice can sound.
**Simple:** A music box reads the bumps on its spinning drum and turns them into tune; a cheap box makes even a lovely tune sound tinny.

### Mel spectrogram
**Meaning:** A perceptual frequency representation of audio used as the intermediate between text and waveform. Most TTS and voice models pass through it.
**Usage:** "Predict the mel spectrogram, then let the vocoder render it."
**Related:** Vocoder, Audio embedding, TTS
**Plain:** A picture of sound showing which pitches are loud at each moment, spaced the way human hearing notices differences. Most speech models build this first, then turn it into audio.
**Simple:** Sheet music for a voice: a chart of which tones sound when, which a player then turns into real sound.

### Speaker embedding (voice embedding)
**Meaning:** A vector summarizing a voice's timbre and identity, extracted from reference audio. It is what voice cloning conditions on.
**Usage:** "Average the speaker embeddings from the samples for a stabler clone."
**Related:** Voice cloning, Embedding, TTS
**Plain:** A list of numbers that captures what makes a voice sound like that person, taken from recordings of them. Voice cloning uses it to match the voice.
**Simple:** A voice ID card listing deep, slightly raspy, warm, which any narrator can follow to sound like that same person.

### Prosody
**Meaning:** The rhythm, stress and intonation pattern of speech. Flat prosody is the classic 'robot voice' complaint in TTS.
**Usage:** "Fix the prosody at sentence boundaries: every clause ends like a question."
**Related:** TTS, Vocoder, Speech synthesis
**Plain:** The rhythm, stress and rise and fall of pitch in speech. When it is flat, generated speech sounds like a robot.
**Simple:** A voice reads are you coming home in a flat drone, and you can't tell whether it's a question or a statement.

### Speech-to-text (STT, ASR)
**Meaning:** Transcribing spoken audio into text, the reverse of TTS. Word error rate is its standard metric.
**Usage:** "STT accuracy decides whether voice input is usable for dictation."
**Related:** Automatic speech recognition, Word error rate, TTS
**Plain:** Turning spoken audio into written text, the opposite of text-to-speech. It is usually judged by how many words it gets wrong.
**Simple:** You say remind me to buy milk into your phone, and the words appear on screen as a note.

### Word error rate (WER)
**Meaning:** The edit distance between a transcript and the reference, normalized by reference length. Lower is better; single digits are production-usable.
**Usage:** "WER is 6% on clean audio and 18% on calls with accents."
**Related:** Speech-to-text, Evaluation, Transcription
**Plain:** How many words a transcript gets wrong (added, missing or swapped) compared with the correct text, divided by the correct text's length. Lower is better.
**Simple:** Out of every hundred words you dictate, count how many the phone typed wrong. Fewer mistakes, better transcription.

### Audio generation (text-to-audio)
**Meaning:** Generating sound effects, music or ambience from a text prompt. It extends diffusion to the time-frequency domain.
**Usage:** "Text-to-audio replaced the stock sound library for the prototype."
**Related:** Diffusion model, TTS, Spectrogram
**Plain:** An AI model creates sound effects, music or background ambience from a written description. It applies the same step-by-step noise removal used for images to sound.
**Simple:** You type thunderstorm over a quiet forest, and you hear rain pattering and distant rumbles.

### Music generation
**Meaning:** Generating musical audio from prompts or conditioning signals. Structure over minutes is the hard part, not local timbre.
**Usage:** "Music generation nails a 30-second loop but loses the chorus."
**Related:** Audio generation, Long-form generation, Conditioning
**Plain:** An AI model creates music from a prompt or other guiding input. Making a short passage sound good is easier than keeping a song's structure together over minutes.
**Simple:** An app writes a catchy thirty-second tune, but in the longer version the chorus never comes back.

### Flux / SDXL-class checkpoint (base image model generations)
**Meaning:** Successive generations of open text-to-image architectures: SDXL improved scale and prompt handling, Flux moved to diffusion transformers with better typography. Generation names signal architecture, not just size.
**Usage:** "Moving to the Flux-class checkpoint fixed the mangled text in posters."
**Related:** DiT, Diffusion model, Text encoder
**Plain:** Names for successive generations of openly released image generators: SDXL handled bigger images and prompts better, and Flux switched to a newer design that draws lettering better. The name signals the design, not just size.
**Simple:** Like phone models: the newer generation isn't just bigger; it is built differently, so the sign on your poster finally spells the words right.

### Typographic failure (text rendering)
**Meaning:** Garbled or misspelled words rendered inside generated images, a long-standing diffusion weakness. Better text encoders and DiT attention largely fixed it.
**Usage:** "Posters still show typographic failure on the brand name."
**Related:** Text encoder, Prompt adherence, Artifact
**Plain:** Image generators drawing words inside pictures as garbled or misspelled letters. This was a long-standing weakness; newer designs with better text understanding have largely fixed it.
**Simple:** You ask for a café sign reading Fresh Bread, and the picture shows Frsh Breaad in wobbly letters.

### Consistency (character consistency)
**Meaning:** Keeping the same character, product or style recognizable across many generated images or frames. It is the core problem LoRAs and references solve.
**Usage:** "Character consistency across 40 panels is why we trained a LoRA."
**Related:** LoRA for images, Reference image, IP-Adapter
**Plain:** Keeping the same character, product or style recognizable across many generated images or video frames. Style add-ons and reference pictures exist mostly to solve this.
**Simple:** A comic's hero has the same red scarf and freckles on every page, instead of looking like a new person each panel.

### Generation pipeline (media pipeline)
**Meaning:** The end-to-end chain (prompt, sampler, upscaler, face fix, export) that turns a request into a deliverable asset. Each stage is independently tunable.
**Usage:** "The generation pipeline queues jobs, upscales winners and exports WebP."
**Related:** Job queue, Batch generation, Serving
**Plain:** The full chain of steps that turns a request into a finished image or video: prompt, generation, enlarging, face fixes and export. Each step can be adjusted on its own.
**Simple:** A car factory line: frame, paint, seats, inspection. You can change the paint station without touching the others.

### Batch generation (grid generation)
**Meaning:** Producing many candidates from one prompt in a grid to pick from. Selection, not generation, is usually the bottleneck.
**Usage:** "Generate a 3x3 batch grid and let the art director pick."
**Related:** Best-of-N, CLIP score, Seed
**Plain:** Making many versions from one prompt at once, shown in a grid to choose from. Picking the best one usually takes longer than making them.
**Simple:** A photo booth prints nine shots at once, and everyone spends ages deciding which one to keep.

### Human preference for media (aesthetic score)
**Meaning:** Learned scorers that predict how much humans would like an image, trained on preference data. They rank candidates without a human in the loop.
**Usage:** "Rank by the aesthetic score and only surface the top decile."
**Related:** CLIP score, Best-of-N, Reward model
**Plain:** Scoring models trained on people's past choices that predict how much someone would like an image. They rank many images automatically, without a person reviewing each one.
**Simple:** A sorting machine has learned which apples shoppers pick, and moves the most appealing ones to the front of the display.

### Watermarking (AI content watermark)
**Meaning:** Embedding a robust, often imperceptible mark in generated media to identify its origin. It is a provenance and policy requirement for many deployments.
**Usage:** "Watermark every export so downstream misuse is traceable."
**Related:** Provenance, Content credentials, Policy
**Plain:** Hiding a hard-to-remove, often invisible mark inside generated images, audio or video so their origin can be identified. Many deployments require it as part of their rules.
**Simple:** A banknote carries a faint hidden pattern you only see against the light, showing where it came from.

### Content credentials (C2PA)
**Meaning:** Cryptographically signed provenance metadata attached to media describing its origin and edits. It is the emerging standard for content authenticity.
**Usage:** "Sign exports with content credentials so newsrooms can verify them."
**Related:** Watermarking, Provenance, Metadata
**Plain:** Digitally signed information attached to a photo or video recording where it came from and how it was edited. It is becoming the standard way to check that media is authentic.
**Simple:** A painting comes with a sealed certificate listing the artist and every restorer who touched it, so a buyer can trust its history.

### GAN (generative adversarial network)
**Meaning:** A generative model trained as a game between a generator that produces fake samples and a discriminator that tries to tell them from real data. GANs make sharp images but can train unstably and collapse to limited variety.
**Usage:** "The GAN's faces look great, but mode collapse means they all look alike."
**Related:** diffusion model, generative AI, mode collapse
**Plain:** A GAN is an AI method where one model makes fake examples and another tries to spot them. Both improve until the fakes look real.
**Simple:** A forger and a detective each getting better, until the forgeries fool the detective.

### generative AI (GenAI)
**Meaning:** AI models that produce new content such as text, images, audio, video or code, learned from large datasets. Common families are large language models and diffusion models.
**Usage:** "The GenAI feature drafts the summary, and a person approves it."
**Related:** large language model (LLM), diffusion model, GAN
**Plain:** Generative AI is AI that creates new things, such as text, pictures or music, after learning from many examples.
**Simple:** Like an artist who studied thousands of paintings and can now paint new ones in any style asked.

### deepfake
**Meaning:** Synthetic audio, image or video that realistically depicts a real person saying or doing something they did not, produced with generative models such as face swapping and voice cloning. Countermeasures include detection models, provenance metadata and watermarking.
**Usage:** "Finance now calls back on a known number, because the CFO voice request was a deepfake."
**Related:** Voice cloning (voice conversion, zero-shot TTS), Watermarking (AI content watermark), Content moderation (moderation API)
**Plain:** Fake video, photos or audio made by AI that convincingly show a real person doing or saying something they never did.
**Simple:** Like a perfect impersonator in a video call, copying a boss's face and voice to ask for an urgent payment.

### flow matching (rectified flow)
**Meaning:** A generative training method that learns a velocity field moving samples from noise to data along simple paths, often straight lines in rectified flow; images are generated by integrating that field. It underlies several recent image and video models.
**Usage:** "With rectified flow the paths are nearly straight, so we sample in far fewer steps than our old diffusion model."
**Related:** Diffusion model, Latent diffusion (LDM), DiT (diffusion transformer)
**Plain:** A way of training image-making AI by teaching it, step by step, which direction to nudge random noise so it turns into a realistic picture.
**Simple:** Like teaching a sculptor the straightest path from a rough block of clay to a finished statue.

### mode collapse
**Meaning:** A failure of generative models, classically GANs, where the generator produces only a few kinds of outputs and ignores much of the data's variety. The term is also used for fine-tuned LLMs giving repetitive, low-diversity answers.
**Usage:** "The GAN hit mode collapse: every generated face has the same pose."
**Related:** GAN (generative adversarial network), Diffusion model, Reward hacking
**Plain:** When an AI that should create varied results keeps making nearly the same thing over and over.
**Simple:** Like a bakery asked for assorted cakes that only ever sends chocolate cupcakes, because those always passed inspection.

### Stable Diffusion
**Meaning:** A family of openly released latent diffusion models for text-to-image generation, runnable on consumer GPUs and extended by a large ecosystem of fine-tunes, LoRAs and ControlNets. Its name is often used loosely for local image generation.
**Usage:** "We run Stable Diffusion locally with a product LoRA to keep the catalog art on-brand."
**Related:** Latent diffusion (LDM), Text-to-image (T2I), LoRA (low-rank adaptation), ControlNet
**Plain:** A widely used, openly available AI model that creates images from a text description and can run on an ordinary gaming computer.
**Simple:** Like typing "a red bicycle on a beach at sunset" and getting a fresh picture of exactly that.

### image captioning
**Meaning:** Generating a natural-language description of an image, typically with a vision encoder feeding a language decoder or a vision-language model. Used for accessibility alt text, search indexing and producing training captions for image generators.
**Usage:** "We recaptioned the training images with a VLM because the scraped alt text was junk."
**Related:** multimodal model, CLIP, Text-to-image (T2I)
**Plain:** Having a computer look at a picture and write a sentence describing what is in it.
**Simple:** Like a friend describing a photo over the phone: "A dog catching a frisbee in a park."

### image-to-3D / text-to-3D (3D generation)
**Meaning:** Generating 3D assets such as meshes, textures or Gaussian splats from a text prompt or one or more images, using models trained on 3D data or by distilling 2D image models. Output usually needs retopology and cleanup for production.
**Usage:** "The image-to-3D props are fine for background clutter but the topology is too messy for hero assets."
**Related:** Gaussian splatting (3D Gaussian splatting, 3DGS), NeRF (neural radiance field), Text-to-image (T2I)
**Plain:** Using AI to create a 3D object, such as a chair you can rotate, from a written description or a photo.
**Simple:** Like describing a teapot and getting a 3D model you can spin around and drop into a game.

### NeRF (neural radiance field)
**Meaning:** A neural network that represents a 3D scene by mapping a position and viewing direction to color and density, trained from posed photos and rendered by volume ray marching. It produces photorealistic novel views but renders slower than Gaussian splatting.
**Usage:** "Capture the room from a few dozen angles and train a NeRF for the fly-through."
**Related:** Gaussian splatting (3D Gaussian splatting, 3DGS), image-to-3D / text-to-3D (3D generation)
**Plain:** A way for AI to learn a 3D scene from many ordinary photos, so you can then view it from angles nobody photographed.
**Simple:** Like walking around a statue taking photos, then being able to see it from any spot, even ones you skipped.

### real-time voice model (speech-to-speech)
**Meaning:** A model that takes spoken audio and replies in speech with low latency, either natively end to end or via a fast speech-to-text, LLM and text-to-speech pipeline. Key concerns are response latency, interruption handling and turn detection.
**Usage:** "End-to-end speech-to-speech cut our voice bot's response time from two seconds to half a second."
**Related:** Speech-to-text (STT, ASR), Text-to-speech (TTS), audio level / voice activity detection (VAD)
**Plain:** An AI you can talk to out loud that answers out loud almost instantly, like a phone conversation.
**Simple:** Like chatting with a helpful person on the phone who replies right away and stops when you interrupt.

### Segment Anything (SAM)
**Meaning:** A promptable image segmentation foundation model that outputs object masks from point, box or mask prompts, generalizing to objects it was not trained on. Later versions extend it to video tracking.
**Usage:** "Click once on the car and SAM gives us the mask; no custom segmentation model needed."
**Related:** image segmentation (semantic, instance), Foundation model, object detection (bounding box detection)
**Plain:** An AI tool that cuts out any object in a picture when you click on it, even things it was never specifically taught about.
**Simple:** Like a magic scissors tool: tap the dog in a photo and it neatly outlines just the dog.

### speaker diarization
**Meaning:** Splitting an audio recording into segments by speaker to answer "who spoke when", usually by detecting speech, embedding each segment's voice and clustering the embeddings. It is combined with speech-to-text for labeled transcripts.
**Usage:** "Without diarization the meeting transcript is one wall of text; we need speaker turns."
**Related:** Speech-to-text (STT, ASR), Speaker embedding (voice embedding), Clustering (k-means)
**Plain:** Working out who is talking at each moment in a recording, so a transcript can be labeled by speaker.
**Simple:** Like a meeting note-taker marking "Anna:" and "Ben:" before each line of what was said.

### VQ-VAE (vector-quantized variational autoencoder)
**Meaning:** An autoencoder whose encoder outputs are snapped to the nearest entry in a learned codebook, turning images or audio into sequences of discrete tokens. Those tokens can then be modeled by transformers, as in neural audio codecs and some image generators.
**Usage:** "The audio goes through a VQ-VAE tokenizer, so the language model just predicts codebook indices."
**Related:** VAE (variational autoencoder), Tokenizer, autoencoder
**Plain:** A model that turns a picture or sound into a short list of code numbers from a fixed codebook, and can rebuild the original from that list.
**Simple:** Like painting by numbers: the picture is stored as a grid of numbers, each meaning one of a fixed set of colors.

### ComfyUI
**Meaning:** An open-source, node-based interface for building image, video and audio generation workflows by connecting models, prompts and processing steps. Workflows can be saved, shared and called through an API; third-party nodes run code and need trust.
**Usage:** "Send me the ComfyUI workflow JSON so I get the same upscaling chain."
**Related:** generation pipeline, Stable Diffusion, ControlNet, LoRA for images
**Plain:** A program where you build an image-making process by linking boxes together.
**Simple:** A model railway: you lay the track, and every picture runs the same route.

### DreamBooth and textual inversion (subject personalization)
**Meaning:** Two ways to teach an image model a specific subject from a few pictures. DreamBooth fine-tunes the model's weights; textual inversion only learns a new embedding for a word, which gives a much smaller file but less fidelity.
**Usage:** "Textual inversion didn't capture the mascot's face, so train a DreamBooth LoRA."
**Related:** LoRA for images, trigger word, fine-tuning, consistency
**Plain:** Teaching an image AI what one particular thing looks like from a few photos.
**Simple:** Showing a portrait painter five photos of your dog before asking for a picture.

### trigger word (activation token)
**Meaning:** A word used in the captions while training an image LoRA, which must appear in the prompt to call up the learned subject or style. An unusual word avoids mixing with concepts the model already knows.
**Usage:** "The style isn't kicking in because you left out the trigger word."
**Related:** LoRA for images, prompt, LoRA strength
**Plain:** A special word that makes the image AI use what it was taught.
**Simple:** A dog trained on a certain command does not react to a similar one.

### few-step distillation (LCM, Turbo and Lightning models)
**Meaning:** Training a diffusion model to reach in one to a few steps what normally takes dozens. Generation becomes nearly instant, often with less variety or fine detail and with guidance settings that differ from the original model.
**Usage:** "Use the Turbo version for live preview and the full model for the final render."
**Related:** sampling steps, distillation, diffusion model, CFG
**Plain:** A version of an image AI trained to finish in a few quick steps.
**Simple:** A practised caricaturist who needs five strokes where others need fifty.

### instruction-based image editing (natural language image editing)
**Meaning:** Changing an existing image with a plain text instruction, such as making it evening, while the rest should stay the same, without drawing a mask. Repeated edits can slowly alter faces and fine detail.
**Usage:** "Use the editing model to swap the background, a new generation would change the product."
**Related:** image-to-image, inpainting, consistency, reference image
**Plain:** You tell the AI what to change in a picture, and it changes only that.
**Simple:** Telling a hairdresser just the fringe, please.

### turn detection (endpointing)
**Meaning:** Deciding in a voice conversation whether the speaker has finished or is only pausing. Simple systems wait for a fixed silence; semantic ones also consider the words. Too eager cuts people off, too slow feels sluggish.
**Usage:** "Users get cut off while reading their customer number, make turn detection more patient."
**Related:** real-time voice model, barge-in, latency
**Plain:** The voice assistant works out whether you are done talking or just thinking.
**Simple:** A good listener knows that and then... means there is more to come.

### barge-in (interruption handling)
**Meaning:** Letting a caller interrupt a voice agent while it is speaking. Playback has to stop at once, and the conversation history should contain only what the user actually heard.
**Usage:** "Without barge-in people have to sit through the whole menu."
**Related:** turn detection, real-time voice model, echo cancellation, latency
**Plain:** You can interrupt the talking computer and it stops to listen.
**Simple:** A polite salesperson falls silent the moment you raise your hand.

### Whisper (speech recognition model)
**Meaning:** A family of open-weight speech recognition models from OpenAI that transcribes many languages and can translate speech into English. It is a common starting point for local transcription, but may invent text during silence or noise.
**Usage:** "Cut the silent parts before Whisper, otherwise it makes up sentences."
**Related:** speech-to-text, word error rate, speaker diarization, turn detection
**Plain:** A freely available AI that turns speech into written text.
**Simple:** A stenographer who scribbles something even when nobody is talking.

### SynthID
**Meaning:** Google DeepMind's technology for embedding an invisible watermark in AI-generated images, audio, video and text, which a matching detector can find later. Other companies, including OpenAI, have adopted it too. It only marks content from systems that use it, so a missing mark proves nothing.
**Usage:** "The detector found SynthID, so the picture came from a tool that uses it."
**Related:** watermarking, content credentials, deepfake, AI-generated content disclosure
**Plain:** An invisible mark that shows a picture or sound was made with certain AI tools.
**Simple:** The hidden thread in a banknote: you do not see it, but the machine does.
