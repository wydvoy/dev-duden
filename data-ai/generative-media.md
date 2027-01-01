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

### video generation (AI video)
**Meaning:** Producing video clips with generative models from a text prompt, a starting image, reference material or existing footage. Keeping objects, faces and motion consistent across frames is the hard part, and longer clips cost much more compute.
**Usage:** "Generate the still first and animate it, that's easier to control than pure text to video."
**Related:** image-to-video, diffusion model, temporal consistency, prompt
**Plain:** AI that makes short videos from a written description or a picture.
**Simple:** Describe "a paper boat drifting down a rainy street" and get a moving clip of it without a camera.

### prompt weighting (attention weighting)
**Meaning:** Raising or lowering the influence of particular words in an image generation prompt, often written like (red scarf:1.3) in Stable Diffusion interfaces. The syntax depends on the tool, and extreme weights distort the image.
**Usage:** "The hat keeps disappearing, bump its weight a little."
**Related:** negative prompt, classifier-free guidance, text encoder, AUTOMATIC1111
**Plain:** Telling an image maker which words in your description matter more.
**Simple:** Like underlining "no nuts" on an order so the cook doesn't overlook it.

### aspect ratio (image aspect ratio)
**Meaning:** The proportion of width to height requested from an image or video generator, such as 1:1 or 16:9. Many models work best near the shapes they were trained on, and unusual ratios can cause repeated subjects or odd framing.
**Usage:** "At that very wide ratio we get two heads, generate closer to square and outpaint."
**Related:** resolution, outpainting, aspect ratio bucketing, latent space
**Plain:** The shape of a picture, such as square, wide like a film screen or tall like a phone.
**Simple:** A panorama and a passport photo show very different things, even of the same person.

### CFG rescale (oversaturation fix)
**Meaning:** A correction that rescales the guided prediction in a diffusion model so high classifier-free guidance doesn't inflate its variance. It reduces overexposed, oversaturated results, and is mainly used with models trained with v-prediction and zero terminal SNR.
**Usage:** "At high guidance this v-prediction checkpoint gives blown-out highlights and neon colors, add CFG rescale."
**Related:** classifier-free guidance, burnt image, diffusion model, v-prediction
**Plain:** A setting that tames colors that become too strong when the AI is pushed hard to follow your description.
**Simple:** Turning the volume up for clarity, then adding a limiter so the speakers don't distort.

### burnt image (overcooked image)
**Meaning:** A generated image with crushed contrast, neon colors and crunchy artifacts, typically from too high guidance, an adapter applied too strongly or a model overtrained during fine-tuning.
**Usage:** "These look burnt, lower the guidance scale or the LoRA strength."
**Related:** classifier-free guidance, CFG rescale, LoRA, overfitting
**Plain:** An AI picture that looks harsh and overdone, with colors that are far too strong.
**Simple:** Like a photo with every filter slider pushed to the maximum.

### extra fingers (anatomy errors)
**Meaning:** Typical defects in generated pictures of people, such as wrong finger counts, fused limbs or mismatched eyes. Small, complex body parts are hard for models, and inpainting, detail passes, pose guidance and newer models reduce the problem.
**Usage:** "Great composition, but count the fingers before it goes on the landing page."
**Related:** inpainting, ADetailer, ControlNet, artifacts
**Plain:** Mistakes where AI draws hands or bodies wrongly, such as a hand with six fingers.
**Simple:** An artist who has seen many hands but never counted them sketches one with an extra finger.

### hires fix (two-pass generation)
**Meaning:** Generating an image at the model's comfortable resolution, upscaling it, then running a second denoising pass at low to moderate strength to add detail. It avoids the duplicated subjects that direct high-resolution generation can produce.
**Usage:** "Turn on hires fix with low denoising so the face doesn't change."
**Related:** upscaling, denoising strength, image-to-image, resolution
**Plain:** The picture is first made small, then enlarged and touched up with more detail.
**Simple:** A painter sketches the whole scene small, copies it onto a big canvas and then paints the fine parts.

### ADetailer (face detailer)
**Meaning:** An extension for Stable Diffusion web UIs that detects faces, hands or people in a generated image, then inpaints each region at higher effective resolution and pastes it back. Other tools offer similar detailer nodes.
**Usage:** "Faces in the crowd shots are mush, run them through ADetailer."
**Related:** inpainting, object detection, AUTOMATIC1111, hires fix
**Plain:** An add-on that finds faces or hands in an AI picture and redraws them more carefully.
**Simple:** Like a retoucher who zooms in on each face, fixes it and zooms out again.

### regional prompting
**Meaning:** Assigning different prompts to different parts of an image using masks, boxes or columns, so attributes don't bleed between subjects. It is available through extensions and custom nodes in local tools.
**Usage:** "Use regional prompting so the blue jacket stays on the left person."
**Related:** inpainting, attention mask, attribute bleeding, ComfyUI
**Plain:** Giving separate instructions for different areas of one picture.
**Simple:** Telling a painter "castle on the left, forest on the right" by pointing at each half of the canvas.

### LyCORIS (LoHa, LoKr)
**Meaning:** A project and family of adapter methods for fine-tuning image models beyond plain LoRA. LoHa uses Hadamard products and LoKr Kronecker products to represent weight changes compactly, and tool support for them varies.
**Usage:** "The LoKr file is tiny, but check that our inference tool can load it."
**Related:** LoRA, adapter, fine-tuning, checkpoint
**Plain:** Other kinds of small add-on files that teach an image model a new style or subject.
**Simple:** Like different ways of zipping the same changes: one may pack smaller, but your program must be able to open it.

### AUTOMATIC1111 (Stable Diffusion web UI, Forge)
**Meaning:** A popular open-source browser interface for running Stable Diffusion locally, known by its author's username, with many extensions. Forge is a fork focused on better memory use and speed. Newer model families often get support elsewhere first.
**Usage:** "The old workflow lives in A1111, but we're rebuilding it in ComfyUI."
**Related:** Stable Diffusion, ComfyUI, checkpoint, LoRA
**Plain:** A free program with a web page interface for making AI pictures on your own computer.
**Simple:** A control panel with sliders and buttons for an image model that would otherwise need code.

### Civitai
**Meaning:** A community website where people share image and video models, LoRAs and other adapters with example outputs and prompts. Check each item's license and origin before use, and expect changing content rules.
**Usage:** "I found a style LoRA on Civitai, but its license rules out our commercial project."
**Related:** LoRA, checkpoint, safetensors, model license
**Plain:** A website where people share add-ons and models for making AI pictures.
**Simple:** Like a recipe sharing site: anyone can upload, so you read the notes and ratings before trying one.

### Midjourney
**Meaning:** A commercial, hosted image generation service known for a polished default look. People use it through its website or Discord, steering results with prompts, reference images and parameters, and it also offers short video generation.
**Usage:** "We mocked up the mood board in Midjourney before briefing the illustrator."
**Related:** text-to-image, prompt, style reference, diffusion model
**Plain:** A paid online service that creates artistic pictures from written descriptions.
**Simple:** Type "a lighthouse in a teacup, oil painting" and get several finished pictures to choose from.

### DALL-E and GPT Image
**Meaning:** OpenAI's image generation models. DALL-E was the earlier series and has been retired. The GPT Image models succeeded it, with stronger instruction following, editing from input images and better text rendering.
**Usage:** "That script fails because it still calls DALL-E, switch it to a GPT Image model."
**Related:** text-to-image, image editing, multimodal model, model deprecation
**Plain:** AI picture makers from OpenAI, the company behind ChatGPT. GPT Image is the newer one that replaced DALL-E.
**Simple:** Ask for a birthday card with a name written on it, then say "make the balloons green", and it edits the picture.

### Imagen and Nano Banana (Google image models)
**Meaning:** Google's image models. Imagen is the earlier text-to-image family, which Google has shut down in its APIs, and Nano Banana is the nickname of the Gemini image models that generate and edit pictures through conversation.
**Usage:** "The Imagen calls stopped working, move them to a Gemini image model. The request format is different."
**Related:** Gemini, text-to-image, image editing, model deprecation
**Plain:** Google's AI picture tools. The newer one, nicknamed Nano Banana, lets you change a picture just by saying what you want.
**Simple:** Upload a photo, say "put this sofa in a bright room", and get the edited picture back.

### Adobe Firefly
**Meaning:** Adobe's generative AI models and app for images, video and audio, also built into tools such as Photoshop for features like Generative Fill. Adobe markets its own models as trained on licensed and public domain content.
**Usage:** "Use Generative Fill to extend the background, the banner needs to be wider."
**Related:** inpainting, outpainting, text-to-image, Photoshop
**Plain:** AI features from Adobe that create or change pictures inside its design programs.
**Simple:** Circle an unwanted trash can in a photo and the program fills the spot with matching pavement.

### Ideogram
**Meaning:** A commercial image generator known for rendering readable text inside images, which makes it popular for posters, logos and layouts. It is used through a web app or an API.
**Usage:** "Try Ideogram for the poster draft, the headline has to be spelled right."
**Related:** text-to-image, text rendering, prompt, DALL-E and GPT Image
**Plain:** An online AI picture maker that is good at putting correctly written words into images.
**Simple:** Ask for a café sign saying "Open Late" and the letters actually spell it.

### Sora
**Meaning:** OpenAI's family of text-to-video models, which drew wide attention for realistic, coherent clips. A later version added sound and came with its own app. OpenAI discontinued both the Sora app and the API in 2026.
**Usage:** "Our clip pipeline used the Sora API, so we had to move to another video model."
**Related:** video generation, diffusion transformer, Veo, model deprecation
**Plain:** OpenAI's AI that made videos from written descriptions. The company has since shut the service down.
**Simple:** You typed "a dog surfing at sunset" and got a short film of it.

### Veo
**Meaning:** Google's family of video generation models, which create clips from text or images. Since Veo 3 they can also generate synchronized sound, including dialogue and effects. In the Gemini app, Google has moved to the newer Gemini Omni models for video.
**Usage:** "Put the line of dialogue in the prompt, Veo generates the voice with the picture."
**Related:** video generation, image-to-video, Gemini, lip sync
**Plain:** Google's AI that makes short videos, with sound, from a description or a picture.
**Simple:** Ask for a blacksmith at work and you see the sparks and hear the hammer.

### Runway
**Meaning:** A company and web platform offering its own video generation models and AI editing tools, aimed at creators and production teams. Users generate from text or images, and can transform existing footage.
**Usage:** "We did the background replacement in Runway instead of reshooting."
**Related:** video generation, image-to-video, video-to-video, visual effects
**Plain:** An online service for making and editing videos with AI.
**Simple:** An editing studio in the browser where you can ask for a sunny scene to become a snowy one.

### Kling
**Meaning:** A video generation model family and service from the Chinese company Kuaishou, offering text-to-video and image-to-video with controls such as start and end frames and motion guidance.
**Usage:** "Give Kling the first and last frame and let it animate the transition."
**Related:** video generation, image-to-video, keyframe, motion control
**Plain:** A popular AI service that turns descriptions or pictures into short videos.
**Simple:** Show it a closed flower and an open one, and it fills in the blooming.

### Wan and HunyuanVideo (open video models)
**Meaning:** Video generation model families from Alibaba (Wan) and Tencent (HunyuanVideo) with openly released weights for some versions, so they can run locally or be fine-tuned. Licenses differ, not every version is downloadable, and they need a capable GPU.
**Usage:** "We run Wan in ComfyUI on our own card, so no footage leaves the building."
**Related:** open-weight model, video generation, ComfyUI, LoRA
**Plain:** AI video makers that you can download in some versions and run on your own powerful computer.
**Simple:** Like owning the camera instead of booking a studio: more setup, but you control everything.

### Suno and Udio
**Meaning:** Commercial AI music services that generate songs with vocals and lyrics from text prompts. Record labels have sued both, and some labels have since settled and signed licensing deals. These deals can restrict downloads and usage rights, so check the current terms.
**Usage:** "We used Suno for the placeholder track, but check the license before it ships in the game."
**Related:** music generation, text-to-speech, model license, copyright
**Plain:** Online services that make complete songs, singing included, from a short description.
**Simple:** Type "cheerful folk song about a lost sock" and hear it sung a moment later.

### ElevenLabs
**Meaning:** A company offering AI voice services through a web app and API: text-to-speech, voice cloning, dubbing, speech-to-text, sound and music generation and conversational voice agents. Cloning a voice requires the speaker's consent.
**Usage:** "Stream the ElevenLabs audio as it arrives so the agent starts talking sooner."
**Related:** text-to-speech, voice cloning, latency, voice agent
**Plain:** An online service that reads text aloud in very natural artificial voices and can copy a voice with permission.
**Simple:** Paste in a script and get a narrator reading it, without booking a recording studio.

### talking head (lip sync, AI avatar)
**Meaning:** Generated or edited video of a face or presenter whose mouth and expressions match an audio track, driven from a photo, a clip or a digital avatar. Used for training videos and localization, with consent and disclosure concerns about deepfakes.
**Usage:** "The avatar's lips lag behind the audio, re-run the lip sync step."
**Related:** text-to-speech, deepfake, AI dubbing, video generation
**Plain:** A video of a face that appears to speak the given words, made or altered by AI. Lip sync means the mouth matches the sound.
**Simple:** A still portrait is made to read your announcement, with its mouth moving in time.

### AI dubbing
**Meaning:** Automatically translating the speech in audio or video into another language and voicing it, often keeping the original speaker's voice and timing. A pipeline typically does transcription, translation and speech synthesis, sometimes with lip sync, and benefits from human review.
**Usage:** "AI dubbing got the tutorial into Spanish quickly, but a native speaker should check the product terms."
**Related:** speech-to-text, machine translation, voice cloning, talking head
**Plain:** AI replaces the spoken words in a video with another language, trying to sound like the same person.
**Simple:** Your cooking video now speaks Japanese, still in a voice like yours and at the same moments.

### motion transfer (motion control)
**Meaning:** Generating a video in which a chosen character performs the movements from a separate driving clip. The model reads pose or motion from the clip and applies it to the character from a reference image, while trying to keep that character's looks.
**Usage:** "Film yourself doing the wave, then use motion transfer to put it on the mascot."
**Related:** video-to-video, reference image, pose estimation, ControlNet
**Plain:** You record a movement once and an AI makes a different character do exactly that movement.
**Simple:** A puppet copying your arm movements: you wave, and the cartoon fox in the picture waves the same way.

### camera control (camera motion prompt)
**Meaning:** Telling a video model how the viewpoint should move, such as a pan, zoom, orbit or slow push-in. This is done with words in the prompt or, in some tools, with preset moves or an explicit camera path.
**Usage:** "Add a slow dolly in to the prompt, otherwise the camera just drifts around."
**Related:** storyboard (shot list prompting), multi-shot generation, text-to-video
**Plain:** You tell the video AI how the imaginary camera should move, for example closer to a face or around an object.
**Simple:** Like directing a camera operator: "walk slowly toward the door" gives a different shot than "circle around the car".

### storyboard (shot list prompting)
**Meaning:** A plan that breaks a generated video into numbered shots, each with its own framing, action and length, often with a key image per shot. The plan is used as prompts or start frames so the pieces fit together.
**Usage:** "Write the storyboard first, then we generate each shot from its own keyframe."
**Related:** multi-shot generation, camera control (camera motion prompt), image-to-video
**Plain:** Before making the video, you write down or sketch what each scene should show, in order.
**Simple:** A comic strip drawn before filming: panel one shows the door, panel two the hand on the handle, panel three the dark room.

### multi-shot generation
**Meaning:** Producing a video with several cuts or scenes in one generation, where characters, setting and style should stay the same from shot to shot. Models differ widely in how well they hold that consistency.
**Usage:** "Use multi-shot generation for the teaser so the hero doesn't change face between cuts."
**Related:** storyboard (shot list prompting), character consistency, text-to-video
**Plain:** The AI makes one video with several different camera shots, and the same person should still look the same in all of them.
**Simple:** One request gives a short scene: a wide view of a street, then a close-up of the same woman in the same red coat.

### video-to-video
**Meaning:** Using a model to change existing footage, for example restyling it, replacing an object or changing the weather, while keeping the original timing and motion to some degree.
**Usage:** "Run the phone clip through video-to-video and turn it into a clay animation."
**Related:** image-to-image, motion transfer (motion control), temporal consistency
**Plain:** You give the AI a video and ask it to change how it looks, while what happens in it stays roughly the same.
**Simple:** Your dog running in the garden becomes a cartoon dog running in a cartoon garden, with the same jumps at the same moments.

### latent interpolation (latent walk)
**Meaning:** Moving in small steps between two points in a model's latent space, such as two noise seeds or two prompt embeddings, and generating an image at each step. The result is a gradual blend, useful for animations and for inspecting what the model has learned.
**Usage:** "Interpolate between the two seeds and we get a smooth morph for the intro."
**Related:** latent space, seed, embedding, VAE (variational autoencoder)
**Plain:** The AI makes a series of in-between pictures that slowly turn one picture into another. Latent space is the model's internal map of possible images.
**Simple:** Like a dimmer between two lamps: turn it slowly and one picture fades into a related one, with new in-between shapes.

### feathering (mask blur)
**Meaning:** Softening the edge of an inpainting or compositing mask so that changed pixels mix gradually with the original ones. Without it, edited areas often show a visible seam.
**Usage:** "Bump the mask blur a bit, you can see a hard line around the new sky."
**Related:** inpainting, mask, outpainting, background removal (matting)
**Plain:** Making the border of an edited area soft, so you can't tell where the change starts.
**Simple:** Blending a dab of paint with your finger, so the fresh color fades into the old one with no sharp edge.

### alpha channel (transparent output)
**Meaning:** A fourth value per pixel that stores how opaque it is. Many image models only output red, green and blue, so transparent assets need a model built for it or a separate background removal step.
**Usage:** "The generator gave us a white box around the icon, there's no alpha channel."
**Related:** background removal (matting), PNG, mask
**Plain:** Extra information in an image that says which parts are see-through. Many AI image tools can't create it directly.
**Simple:** A sticker with a clear backing versus a photo on white paper: only the sticker lets the surface behind show through.

### background removal (matting)
**Meaning:** Separating a subject from its background with a model that predicts, for every pixel, whether it belongs to the subject. Matting estimates partial transparency too, which matters for hair, fur, smoke and glass.
**Usage:** "Run background removal on the product shots before we place them on the new template."
**Related:** alpha channel (transparent output), image segmentation, mask
**Plain:** Cutting the person or object out of a picture so you can put it somewhere else. Matting also handles half see-through edges like hair.
**Simple:** Cutting a figure out of a magazine with scissors, except the software can also keep the single loose hairs.

### Gaussian splatting (3DGS)
**Meaning:** A way of representing a 3D scene as many soft, colored, semi-transparent ellipsoids optimized from photos or video frames. It renders new viewpoints quickly and is used to capture real places and objects.
**Usage:** "Walk around the statue with your phone and we'll train a splat from the frames."
**Related:** NeRF (neural radiance field), photogrammetry, 3D generation
**Plain:** Software builds a 3D view of a real place from many photos, using lots of tiny soft colored blobs. You can then look around it from new angles.
**Simple:** A scene painted with millions of fuzzy dots floating in space, which together look like your living room from any side.

### waveform
**Meaning:** Audio stored as a long series of amplitude values, one per sample, showing how air pressure changes over time. Speech and music models either work on it directly or first convert it into spectrograms or tokens.
**Usage:** "Plot the waveform, I think the recording is clipping at the loud parts."
**Related:** sample rate (audio sample rate), spectrogram, neural audio codec (audio tokens, EnCodec)
**Plain:** The raw shape of a sound over time: how strong the signal is at each tiny moment.
**Simple:** The wiggly line in a voice memo app, tall where you shout and nearly flat where you pause.

### spectrogram
**Meaning:** A two-dimensional view of audio showing how strong each frequency is at each moment. Many speech and sound models take a variant of it, such as the mel spectrogram, as input or predict it as output.
**Usage:** "The model expects log-mel spectrograms, not raw audio."
**Related:** waveform, sample rate (audio sample rate), speech-to-text (ASR)
**Plain:** A picture of sound that shows which high and low pitches are present as time passes.
**Simple:** Like sheet music drawn by a machine: left to right is time, bottom to top is pitch, and brighter spots are louder.

### sample rate (audio sample rate)
**Meaning:** The number of audio measurements taken per second, given in hertz. A speech or audio model is trained for a certain rate, so input at another rate must be resampled first or quality and transcripts suffer.
**Usage:** "The phone audio is 8 kHz and the model wants 16, resample it before transcription."
**Related:** waveform, spectrogram, voice activity detection (VAD)
**Plain:** How many times per second a recording measures the sound. The AI needs the same number it learned with.
**Simple:** A flipbook drawn at ten pages per second looks wrong if you flip it at twenty: everything runs twice as fast.

### neural audio codec (audio tokens, EnCodec)
**Meaning:** A neural network that compresses audio into a sequence of discrete codes and rebuilds sound from them. Generative speech and music models can then predict these codes the way a language model predicts text tokens. EnCodec is a well-known example.
**Usage:** "The TTS model generates codec tokens, and the decoder turns them back into a waveform."
**Related:** waveform, token, text-to-speech (TTS), autoencoder
**Plain:** A tool that turns sound into a short list of numbers and back again, so an AI can write sound the way it writes text.
**Simple:** Building blocks for sound: a recording becomes a row of numbered pieces, and snapping them together again replays it almost unchanged.

### SSML (Speech Synthesis Markup Language)
**Meaning:** An XML-based markup language for telling a speech synthesizer how to read text, with tags for pauses, emphasis, speed and pronunciation. Support for individual tags differs between voice providers.
**Usage:** "Add a break tag after the order number so the voice doesn't rush on."
**Related:** text-to-speech (TTS), grapheme-to-phoneme (G2P, phonemes), voice agent
**Plain:** Little instructions written into the text that tell a computer voice where to pause or how to say a word.
**Simple:** Like stage directions in a script: the actor reads the line and also sees "pause here" and "say this slowly".

### grapheme-to-phoneme (G2P, phonemes)
**Meaning:** Converting written letters into phonemes, the sound units of a language, before or inside speech synthesis. It decides how names, abbreviations and words with several readings are pronounced.
**Usage:** "The voice mangles our product name, so add a phoneme override for G2P."
**Related:** text-to-speech (TTS), SSML (Speech Synthesis Markup Language), pronunciation dictionary
**Plain:** The step where a computer works out how a written word should sound.
**Simple:** "Read" sounds different in "I will read" and "I have read". This step picks the right sound before the voice speaks.

### mean opinion score (MOS)
**Meaning:** The average of ratings, usually from 1 to 5, that human listeners give to audio samples for quality or naturalness. Scores from separate tests are hard to compare because listeners and instructions differ.
**Usage:** "The new voice scores higher MOS than the old one in the same listening test."
**Related:** text-to-speech (TTS), human evaluation, A/B testing
**Plain:** People listen to samples and give grades, and the grades are averaged into one number.
**Simple:** Ten listeners rate a computer voice from 1 to 5, like star reviews, and the average is its score.

### voice activity detection (VAD)
**Meaning:** Deciding which parts of an audio stream contain speech and which are silence or noise. It is used to cut audio before transcription and, in voice assistants, to notice when the user starts or stops talking.
**Usage:** "Tune the VAD, the bot cuts people off whenever they pause to think."
**Related:** speech-to-text (ASR), wake word (keyword spotting), turn detection
**Plain:** Software that notices whether someone is talking right now or whether it's just silence or background noise.
**Simple:** An automatic light that reacts to movement, but for voices: it switches on when you speak and off when you stop.

### wake word (keyword spotting)
**Meaning:** A short phrase that a small, always listening model detects on the device to start a voice assistant. Only after detection is the following audio processed by the larger speech system.
**Usage:** "The wake word model fires on TV dialog, so we need more negative samples."
**Related:** voice activity detection (VAD), on-device inference, speech-to-text (ASR)
**Plain:** The special phrase that tells a voice assistant to start listening to your request.
**Simple:** Like a dog that ignores all the chatter in a room but looks up as soon as it hears its name.

### forced alignment (word timestamps)
**Meaning:** Matching a known transcript to its audio to find when each word or sound starts and ends. It is used for subtitles, karaoke highlighting and for preparing speech training data.
**Usage:** "Run forced alignment on the script and the voiceover so the captions land on the right words."
**Related:** speech-to-text (ASR), speaker diarization, subtitles
**Plain:** The computer already has the words and the recording, and works out at which second each word is said.
**Simple:** Following a song's lyrics sheet with your finger and noting the time when each word is sung.

### source separation (stem splitting, Demucs)
**Meaning:** Splitting a mixed recording into its parts, such as vocals, drums, bass and other instruments, using a trained model. Demucs is a widely used open model for this.
**Usage:** "Separate the stems first, the transcription gets confused by the music behind the speaker."
**Related:** spectrogram, waveform, speech enhancement
**Plain:** Software takes a finished song or recording and pulls the singing and the instruments apart again.
**Simple:** Like getting the flour, eggs and sugar back out of a cake, which software can roughly do with a song.

### echo cancellation
**Meaning:** Removing the assistant's own played audio from the microphone signal, so a voice agent doesn't transcribe itself or think the user is interrupting. It compares what was sent to the speaker with what the microphone picks up.
**Usage:** "Without echo cancellation the bot hears its own answer and starts replying to itself."
**Related:** voice activity detection (VAD), voice agent, barge-in
**Plain:** The system takes its own voice out of what the microphone hears, so it only reacts to you.
**Simple:** You know what you just shouted into a canyon, so you can ignore it coming back and listen for your friend's answer.

### FID (Fréchet inception distance)
**Meaning:** A score for image generators that compares the statistics of features from many real and many generated images, taken from a pretrained vision network. Lower is better. It depends on sample size and preprocessing, so compare only runs set up the same way.
**Usage:** "FID dropped after the longer run, but check the samples by eye too."
**Related:** LPIPS (perceptual similarity), CLIP score, diffusion model
**Plain:** A number showing how much a large batch of AI pictures resembles a large batch of real ones. Smaller means closer.
**Simple:** Comparing two big photo piles by their overall mix of colors, shapes and subjects, not picture by picture.

### LPIPS (perceptual similarity)
**Meaning:** Learned Perceptual Image Patch Similarity, a distance between two images computed from the features of a neural network and calibrated on human judgments. Lower values mean the images look more alike to people.
**Usage:** "LPIPS is a better check for the upscaler than pixel error, which rewards blur."
**Related:** FID (Fréchet inception distance), PSNR, SSIM
**Plain:** A measure of how different two pictures look to a person, not just how many dots differ.
**Simple:** Shifting a photo by one pixel changes many dots but looks the same to you, and this measure mostly agrees with you.

### training captions (image tagging)
**Meaning:** The text paired with each image in a dataset for training or fine-tuning an image model, written as sentences or tag lists, by hand or with a captioning model. What the captions mention shapes what can later be controlled by prompts.
**Usage:** "Caption the background in every shot, or the LoRA will think the beige wall is part of the character."
**Related:** LoRA, fine-tuning, CLIP, regularization images (class images)
**Plain:** Short descriptions attached to training pictures so the AI learns which words go with which things it sees.
**Simple:** Labeling photos in an album: "red bike, in front of a brick wall" teaches that the bike and the wall are separate things.

### regularization images (class images)
**Meaning:** Extra images of the general class, such as many different dogs, trained alongside the few photos of one specific subject. They reduce the chance that the model forgets what the class looks like and turns every dog into yours.
**Usage:** "Add class images, right now every man in the output has the client's face."
**Related:** DreamBooth, overfitting, training captions (image tagging), LoRA
**Plain:** Extra ordinary examples that remind the AI the special thing you taught it is only one of many.
**Simple:** After teaching a child what your cat looks like, you keep showing other cats so they don't think all cats are orange.

### dataset bucketing (aspect ratio bucketing)
**Meaning:** Grouping training images of similar shape into buckets with a fixed resolution each, so every batch has one size. This avoids cropping everything to a square and cutting off heads or text.
**Usage:** "Enable bucketing, half our photos are portrait and they're getting chopped."
**Related:** batch size, data preprocessing, training captions (image tagging)
**Plain:** Sorting pictures into groups by shape, such as tall, wide or square, and training on one group at a time.
**Simple:** Packing boxes by size: tall books go in one box and wide ones in another, so nothing has to be cut to fit.

### v-prediction (epsilon prediction)
**Meaning:** Choices of what a diffusion model is trained to output. Epsilon prediction guesses the added noise, while v-prediction guesses a blend of noise and clean image that behaves better at very noisy steps. The sampler must be set to match the model.
**Usage:** "The images come out gray and washed out because this is a v-prediction model sampled as epsilon."
**Related:** diffusion model, noise schedule, sampler (scheduler), flow matching
**Plain:** Two ways an image AI can be taught to clean up noise. Using the wrong setting for a model gives broken pictures.
**Simple:** Restoring a dusty painting: you can learn to describe the dust, or describe a mix of dust and painting. The cleaner must know which.

### flow shift (timestep shift)
**Meaning:** A setting in flow-matching image and video models that redistributes sampling steps along the noise schedule. Raising it spends more steps at high noise, where layout and composition form, which often helps at higher resolutions.
**Usage:** "Raise the shift a little for the larger renders, the compositions are falling apart."
**Related:** flow matching, sampler (scheduler), noise schedule
**Plain:** A dial that decides whether the AI spends more of its effort on the rough layout or on fine detail.
**Simple:** With a fixed hour to draw, you choose to spend more on the sketch and less on the final touches.

### MMDiT (multimodal diffusion transformer)
**Meaning:** A diffusion transformer design in which text tokens and image patch tokens each have their own weights but attend to one another jointly. Information flows both ways, which helps the image follow the prompt. Several recent image models are built on it.
**Usage:** "This checkpoint is an MMDiT, so the old U-Net adapters won't load."
**Related:** diffusion transformer (DiT), cross-attention, U-Net, flow matching
**Plain:** A kind of image AI that looks at your words and the picture being made together, so each can influence the other.
**Simple:** A writer and a painter at one table who keep glancing at each other's work, instead of passing one note and never talking again.

### autoregressive image generation
**Meaning:** Creating an image as a sequence of tokens predicted one after another, or group by group, much as a language model writes text. The tokens are then decoded into pixels. It is an alternative to diffusion, and some systems combine both.
**Usage:** "The autoregressive model handles text inside images well, but it's slower per picture."
**Related:** diffusion model, tokenizer, transformer, multimodal model
**Plain:** The AI builds a picture piece by piece, each new piece based on the ones before, the way it writes a sentence.
**Simple:** Laying a mosaic tile by tile from one corner, choosing each tile after looking at those already placed.

### prompt enhancer (prompt upsampling)
**Meaning:** A step where a language model rewrites a short user prompt into a longer, more detailed one before it reaches the image or video model. It often improves results but can add things the user never asked for.
**Usage:** "Turn off the prompt enhancer when the client wants exactly what they typed."
**Related:** text-to-image, system prompt, training captions (image tagging)
**Plain:** An AI that fills out your short request with more detail before the picture is made.
**Simple:** You say "a cat", and the helper passes on "a fluffy gray cat on a windowsill in morning light".

### AI-generated content label
**Meaning:** A visible notice, and often also embedded metadata or a watermark, saying that media was made or substantially changed by AI. Platforms and some laws require it in certain cases.
**Usage:** "The upload form needs a checkbox that adds the AI label to synthetic clips."
**Related:** watermarking, content credentials (C2PA), deepfake
**Plain:** A note on a picture, video or audio that tells you a computer made it.
**Simple:** Like "dramatization" on a TV reenactment: viewers know it isn't a recording of the real event.

### AI content detector
**Meaning:** A classifier that estimates whether text, images, audio or video were generated by a model. It produces both false alarms and misses, especially after editing or with newer generators, so its score alone is weak evidence.
**Usage:** "Don't reject the submission just because the detector says 80, have a person review it."
**Related:** watermarking, false positive (false alarm), content credentials (C2PA)
**Plain:** A tool that guesses whether something was made by AI. It is often wrong.
**Simple:** A weather forecast, not a lie detector: "probably AI" can still be a person's own work.

### style mimicry protection (Glaze, Nightshade)
**Meaning:** Small, carefully chosen pixel changes that artists add to images to mislead models trained on them. Glaze aims to hide an artist's style and Nightshade to distort learned concepts. Their protection is limited and can be weakened by preprocessing or newer methods.
**Usage:** "Some portfolio images are cloaked, so don't be surprised if the style LoRA learns them badly."
**Related:** data poisoning, adversarial example, training data
**Plain:** Tiny changes to artwork that people barely notice but that confuse AI trying to copy the artist. They don't give full protection.
**Simple:** Like a banknote pattern that looks normal to you but comes out wrong when a copier tries to reproduce it.

### likeness rights (voice and face consent)
**Meaning:** A person's control over commercial and other use of their face, voice and identity. Cloning or generating someone realistically can require their permission, and the rules differ by country and state.
**Usage:** "Get signed consent for the voice clone and record what it may be used for."
**Related:** voice cloning, deepfake, AI-generated content label
**Plain:** Your face and voice belong to you, so others usually need your permission before an AI copies them.
**Simple:** Using a recording of your neighbor's voice to sell car insurance, without asking, could get you into legal trouble.
