# Deep learning in practice

Terms met while writing and training neural networks.

### state_dict (PyTorch state dict)
**Meaning:** A Python dictionary in PyTorch that maps names to tensors: a model's learned parameters and persistent buffers. Optimizers have one too. Saving the state dict and loading it into a freshly built model is the usual way to store and restore weights.
**Usage:** "Loading failed with missing keys because the state dict still has the module prefix from the parallel wrapper."
**Related:** checkpoint, nn.Module, safetensors, model weights
**Plain:** A saved list of all the numbers a model has learned, each under a name. PyTorch is a popular tool for building AI models.
**Simple:** Like saving a mixing desk's knob positions by label. Put them on an identical desk and it sounds the same again.

### nn.Module
**Meaning:** The PyTorch base class for layers and models. You create submodules and parameters in the constructor and define the computation in forward, and the class then tracks parameters, moves them between devices and switches between training and evaluation modes.
**Usage:** "Wrap that block in its own nn.Module so the weights get registered and show up in the optimizer."
**Related:** forward pass, state_dict, autograd, parameter
**Plain:** The standard building block for putting together an AI model in PyTorch, a popular programming library. Blocks can contain other blocks.
**Simple:** Like a toy brick: small bricks make a wall, walls make a house, and the house still counts as one piece.

### forward pass
**Meaning:** Running input data through a network, layer by layer, to produce an output. During training, the framework also records the operations and keeps intermediate values so gradients can be computed afterwards.
**Usage:** "The forward pass fits in memory, it's the saved activations that blow up when we call backward."
**Related:** backward pass, activations, inference, training loop
**Plain:** The model takes an input, such as a photo, and works through its steps to give an answer.
**Simple:** Dough goes through mixing, shaping and baking, one station after another, and a loaf comes out at the end.

### backward pass
**Meaning:** The part of training that computes the gradient of the loss for each parameter by applying the chain rule from the output back to the input. In PyTorch it is triggered by calling backward on the loss.
**Usage:** "Each backward pass adds to the gradients, so clear them before the next batch."
**Related:** backpropagation, gradient, autograd, forward pass
**Plain:** After a wrong answer, the model works backwards to find out how much each of its settings contributed to the mistake.
**Simple:** A cake tastes too sweet, so you trace back through the steps to see which ingredient to change and by how much.

### training loop
**Meaning:** The repeated cycle that trains a model: take a batch, run the forward pass, compute the loss, run the backward pass, update the weights with the optimizer and clear the gradients. It also usually handles validation, logging and checkpoints.
**Usage:** "Add the learning rate scheduler step inside the training loop, right after the optimizer step."
**Related:** optimizer, epoch, batch, loss function
**Plain:** The steps a program repeats over and over while a model learns: guess, measure the mistake, adjust, and again.
**Simple:** Throwing darts: throw, see how far off you were, adjust your aim, throw again.

### zero_grad
**Meaning:** The PyTorch call that clears stored gradients, usually on the optimizer, before or after each update. Gradients add up across backward calls by default, so forgetting it mixes old batches into new steps. Skipping it on purpose gives gradient accumulation.
**Usage:** "The loss jumps all over the place because you never call zero_grad in the loop."
**Related:** gradient accumulation, optimizer, backward pass, training loop
**Plain:** A command that wipes the notes about the last mistake before the model studies the next examples.
**Simple:** Press the reset button on a kitchen scale before weighing the next ingredient, or the weights pile up.

### no_grad and inference mode
**Meaning:** PyTorch context managers, torch.no_grad and torch.inference_mode, that turn off gradient tracking. This saves memory and time during validation and serving. Inference mode is stricter and faster, but its tensors cannot later be used in autograd.
**Usage:** "Wrap the validation loop in inference mode, right now it runs out of memory halfway through."
**Related:** autograd, train mode vs eval mode, inference, computation graph
**Plain:** A switch that tells the program it is only using the model, not teaching it, so it skips the bookkeeping needed for learning.
**Simple:** When you just cook a known recipe, you don't take notes for improving it, and you work faster.

### detach (stop-gradient)
**Meaning:** Taking a tensor out of the computation graph so no gradient flows back through it. In PyTorch, detach returns a tensor sharing the same data without gradient history, which is used for targets, logging and deliberately frozen paths.
**Usage:** "Detach the teacher's output, otherwise the distillation loss updates the teacher too."
**Related:** computation graph, autograd, backward pass, knowledge distillation
**Plain:** Telling the program to treat some numbers as fixed, so learning does not reach back past them.
**Simple:** You copy a total from an old report into a new one. Corrections to the new report don't go back and change the old one.

### train mode vs eval mode (model.eval)
**Meaning:** A flag on PyTorch modules, set with model.train or model.eval, that changes how some layers behave. In eval mode dropout is off and batch normalization uses its stored statistics. It does not turn off gradient tracking.
**Usage:** "The same image gives a different score every time, did someone forget model.eval?"
**Related:** dropout, batch normalization, no_grad and inference mode, validation
**Plain:** A switch between practice and real use. In practice the model adds some randomness to learn better, and in real use it must not.
**Simple:** An athlete trains with ankle weights but takes them off for the race.

### data loader (DataLoader, num_workers)
**Meaning:** The component, torch.utils.data.DataLoader in PyTorch, that draws examples from a dataset, shuffles them and groups them into batches. With num_workers above zero, separate processes prepare batches in parallel so the GPU does not wait.
**Usage:** "GPU usage keeps dropping to zero, try more data loader workers."
**Related:** dataset class, collate function, batch size, GPU utilization
**Plain:** The part of a training program that fetches examples and hands them to the model in groups, quickly enough to keep it busy.
**Simple:** Helpers chop ingredients ahead of time, so the chef never stands at the stove waiting.

### collate function
**Meaning:** A function that the data loader calls to merge a list of single examples into one batch, passed as collate_fn in PyTorch. Custom versions handle uneven sizes, for example padding token sequences and building attention masks.
**Usage:** "The default collate can't stack sentences of different lengths, write one that pads them."
**Related:** data loader, padding, attention mask, batch dimension
**Plain:** A small step that packs individual examples into one neat bundle, filling gaps so they all have the same size.
**Simple:** Packing books of different heights into one box, you add filler to the short ones so the lid sits flat.

### dataset class (map-style, iterable-style)
**Meaning:** The object that tells a data loader where examples come from. A map-style dataset returns the item at a given index and usually knows its length. An iterable-style dataset yields items one after another, which suits streams and huge files.
**Usage:** "Make it an iterable dataset, we can't index into a stream of compressed shards."
**Related:** data loader, collate function, shuffling, streaming
**Plain:** Code that describes how to get each training example, either by its number or as the next one in line.
**Simple:** A jukebox lets you pick song number twelve. A radio just plays whatever comes next.

### pinned memory (page-locked memory)
**Meaning:** Host RAM that the operating system will not swap out or move, so the GPU can copy from it directly. Setting pin_memory in a PyTorch data loader can speed up batch transfers and allows them to overlap with computation.
**Usage:** "Turn on pin_memory and move batches with non_blocking, the copies were eating into each step."
**Related:** data loader, device placement, direct memory access, host memory
**Plain:** A reserved spot in the computer's main memory that stays put, so data can be sent to the graphics chip faster.
**Simple:** A fixed loading bay lets the truck load directly, without first fetching the parcels from wherever they were moved.

### device placement (to cuda)
**Meaning:** Deciding where tensors and model weights live, such as the CPU or a particular GPU, and moving them with calls like to("cuda"). For a module the move changes it in place, while for a tensor it returns a new one that you must keep.
**Usage:** "You moved the model to the GPU but the labels are still on the CPU."
**Related:** CUDA, tensor, expected all tensors to be on the same device, GPU memory
**Plain:** Choosing whether the numbers sit with the main processor or with the graphics chip, which does the heavy math.
**Simple:** Ingredients must be on the same counter as the mixer. Anything left in the other room can't go in the bowl.

### expected all tensors to be on the same device
**Meaning:** A PyTorch runtime error raised when one operation mixes tensors from different places, such as a model on the GPU and inputs on the CPU. The fix is to move them to one device, often including tensors created inside forward.
**Usage:** "Got the same device error again, the mask is created on the CPU inside forward."
**Related:** device placement, CUDA, tensor, register_buffer
**Plain:** An error message saying some numbers are on the graphics chip and others are not, so they cannot be combined.
**Simple:** You can't add the coins in your home jar to the ones in your pocket until they are in one place.

### shape mismatch
**Meaning:** An error where the dimensions of tensors do not fit an operation, such as a linear layer expecting 512 features but receiving 768. It usually comes from a wrong flatten, a swapped axis or a checkpoint built for another configuration.
**Usage:** "Print the shapes before the head, there's a mismatch between the pooled output and the classifier."
**Related:** tensor, reshape and view, broadcasting, model summary
**Plain:** The blocks of numbers have sizes that don't fit together, so the computer stops with an error.
**Simple:** A square peg for a round hole: the next step was built for a different size than what arrives.

### broadcasting
**Meaning:** The rule that lets array operations combine different shapes by virtually repeating size-one or missing dimensions. It saves code and memory, but in training code it can silently turn an intended elementwise loss into a full matrix of pairs.
**Usage:** "The loss trains to garbage because predictions and targets broadcast into a batch by batch matrix."
**Related:** tensor, shape mismatch, squeeze and unsqueeze, vectorization
**Plain:** When two blocks of numbers differ in size, the program automatically repeats the smaller one to make them fit. This can hide mistakes.
**Simple:** One price tag of "plus 2 euros" applied to every item on a shelf without writing it on each one.

### NaN loss
**Meaning:** The training loss becoming "not a number", after which the weights are often ruined too. Common causes are a too high learning rate, overflow in half precision, log of zero, division by zero or bad values in the input data.
**Usage:** "We hit NaN loss after a few hundred steps, lower the learning rate and check for empty samples."
**Related:** gradient clipping, loss scaling, mixed precision, exploding gradients
**Plain:** The score that measures the model's mistakes turns into nonsense, usually because some calculation went out of bounds. NaN means "not a number".
**Simple:** A calculator shows "error" after dividing by zero, and every sum you build on it is useless too.

### squeeze and unsqueeze
**Meaning:** Tensor operations that remove or add dimensions of size one without changing the values. They are used to match the shapes layers expect, for example adding a batch dimension to a single image. Squeeze without an axis can remove more than intended.
**Usage:** "Unsqueeze the image first, the model wants a batch dimension even for one sample."
**Related:** batch dimension, reshape and view, broadcasting, tensor
**Plain:** Adding or removing an extra layer of wrapping around numbers so a program accepts them. The numbers stay the same.
**Simple:** Putting a single egg in an egg carton because the machine only takes cartons.

### reshape and view
**Meaning:** PyTorch operations that give a tensor a new shape with the same number of elements in the same order. View never copies and fails if the memory layout does not allow it, while reshape copies when it has to.
**Usage:** "View throws an error after the transpose, use reshape or make it contiguous first."
**Related:** permute, tensor, contiguous memory, flatten
**Plain:** Arranging the same numbers into a differently shaped grid without changing them.
**Simple:** Twelve chocolates can sit in three rows of four or two rows of six. Same chocolates, same order, different box.

### permute (axis reordering)
**Meaning:** Reordering the dimensions of a tensor, such as turning height, width, channels into channels, height, width. Unlike reshape, it changes which index means what, and usually returns a non-contiguous view of the same memory.
**Usage:** "Permute the image to channels first before the convolution, reshape would scramble the pixels."
**Related:** reshape and view, channels first vs channels last, transpose, tensor
**Plain:** Swapping which direction of a block of numbers counts as rows, columns or layers.
**Simple:** Turning a table sideways so rows become columns. Every value keeps its meaning, you just read it in another order.

### einsum (Einstein summation)
**Meaning:** A compact notation, offered as einsum in NumPy and PyTorch, that names each axis with a letter to describe products and sums. Repeated letters are multiplied together, and letters left out of the output are summed over.
**Usage:** "Write the attention scores as one einsum, it's clearer than three transposes."
**Related:** einops, matrix multiplication, tensor, permute
**Plain:** A short code for saying which lists of numbers to multiply and add up, using letters as labels.
**Simple:** Like a recipe line saying "for every guest and every dish, multiply portions by price, then total per guest".

### batch dimension
**Meaning:** The axis of a tensor that indexes the separate examples processed together, conventionally the first one. Most layers expect it even for a single input, and mixing it up with the sequence or channel axis gives errors or wrong results.
**Usage:** "The output has one dimension too few because the batch dimension got squeezed away."
**Related:** batch size, squeeze and unsqueeze, tensor, collate function
**Plain:** The position in a block of numbers that says which example you are looking at when many are handled at once.
**Simple:** In a muffin tray, the batch dimension says which muffin. Each cup holds one complete example.

### channels first vs channels last (NCHW, NHWC)
**Meaning:** Two memory orders for image batches: batch, channels, height, width (NCHW), PyTorch's default shape, or batch, height, width, channels (NHWC), TensorFlow's usual default. Using the wrong one breaks layers, and the layout also affects speed on some hardware.
**Usage:** "The exported model expects channels last, so the preprocessing has to transpose the frames."
**Related:** permute, convolution, tensor, memory format
**Plain:** Two ways to order the numbers of pictures: all the red values together first, or the red, green and blue of each dot side by side.
**Simple:** Sort socks by color and then by person, or by person and then by color. Same socks, but you must know which system is used.

### binary cross-entropy (BCE)
**Meaning:** The loss for yes-or-no predictions, which penalizes confident wrong probabilities heavily. For multilabel tasks it is applied to each label independently. Libraries offer a version that takes raw logits and is numerically more stable than applying sigmoid first.
**Usage:** "Switch to BCE with logits and drop the sigmoid from the model's last layer."
**Related:** sigmoid, logits, cross-entropy loss, multilabel classification
**Plain:** A way to score a model's yes-or-no guesses. Being very sure and wrong costs far more than being unsure.
**Simple:** A forecaster who says "certainly no rain" and gets everyone soaked loses more trust than one who said "maybe".

### focal loss
**Meaning:** A variant of cross-entropy that down-weights examples the model already classifies well, so training concentrates on hard ones. It was introduced for object detection, where easy background regions vastly outnumber objects.
**Usage:** "Background boxes swamp the loss, let's try focal loss on the classification head."
**Related:** class imbalance, cross-entropy loss, object detection, class weights
**Plain:** A scoring rule that makes a learning model spend less effort on easy cases and more on the ones it still gets wrong.
**Simple:** A student with flashcards sets aside the words already known and drills the difficult ones.

### Huber loss (smooth L1)
**Meaning:** A regression loss that is quadratic for small errors and linear for large ones, with a threshold between the two. It gives smooth gradients near zero while letting outliers pull the model less than squared error does. Smooth L1 is a closely related form.
**Usage:** "A few broken sensor readings dominate the MSE, switch to Huber loss."
**Related:** mean squared error, mean absolute error, outlier, regression
**Plain:** A way to measure a model's number guesses that doesn't overreact to a few wildly wrong values.
**Simple:** A fine that grows sharply for small speeding at first, but then only steadily, so one extreme case doesn't dominate everything.

### triplet loss
**Meaning:** A loss trained on triples of an anchor, a similar positive and a different negative. It pushes the anchor's embedding closer to the positive than to the negative by at least a margin, so distance comes to reflect similarity.
**Usage:** "With random negatives the triplet loss flattens out quickly, we need hard negative mining."
**Related:** embedding, contrastive learning, Siamese network, hard negative mining
**Plain:** The model learns by being shown an item, a match and a non-match, and moving the match closer than the non-match.
**Simple:** Arranging photos on a table so two pictures of the same dog lie closer together than either is to a cat.

### Dice loss
**Meaning:** A segmentation loss based on the Dice coefficient, which measures how much the predicted mask and the true mask overlap. Because it scores overlap rather than counting every pixel equally, it helps when the target region is tiny. It is often combined with cross-entropy.
**Usage:** "The tumor is a handful of pixels, so plain cross-entropy predicts all background. Add Dice loss."
**Related:** image segmentation, class imbalance, IoU, cross-entropy loss
**Plain:** A score for how well the area a model colors in matches the area it should have colored in.
**Simple:** Lay your traced shape over the original. The more they cover each other, the better, however big the blank paper around them is.

### auxiliary loss
**Meaning:** An extra loss term added to the main objective to guide training, such as a classifier attached to an intermediate layer or a side task. It is usually given a smaller weight and often dropped at inference.
**Usage:** "We added an auxiliary loss on the middle block, and the early layers started learning much sooner."
**Related:** multi-task learning, loss weighting, deep supervision, regularization
**Plain:** A second, smaller goal given to a model during learning to help it reach the main one.
**Simple:** A piano student practices scales alongside the concert piece. Scales aren't the performance, but they help it.

### loss weighting (class weights)
**Meaning:** Multiplying parts of the loss by factors so some classes, samples or objectives count more. Class weights often raise the weight of rare classes, and in multi-task models the weights balance terms that have different scales.
**Usage:** "Fraud is a tiny share of rows, so give that class a higher weight and watch precision."
**Related:** class imbalance, focal loss, auxiliary loss, resampling
**Plain:** Telling a learning model that some mistakes matter more than others.
**Simple:** On an exam, a question worth ten points gets more of your attention than one worth a single point.

### RMSprop and Adagrad
**Meaning:** Optimizers that adapt the step size for each parameter from past squared gradients. Adagrad keeps a growing sum, so its steps keep shrinking, while RMSprop uses a decaying average to avoid that. Both ideas led to Adam.
**Usage:** "The old reinforcement learning code still uses RMSprop, keep it until we've reproduced the results."
**Related:** Adam, SGD, momentum, learning rate
**Plain:** Two methods for adjusting a model while it learns, which give every setting its own step size.
**Simple:** Tuning many knobs, you turn the jumpy ones gently and the sluggish ones harder.

### LBFGS (second-order optimizer)
**Meaning:** A quasi-Newton optimizer that approximates curvature from recent gradient history instead of building the full Hessian matrix. It works well for small, smooth, full-batch problems and poorly with noisy mini-batches. PyTorch requires a closure that recomputes the loss.
**Usage:** "For this small physics-informed fit, LBFGS gets much closer than Adam did."
**Related:** Hessian, quasi-Newton method, Adam, full-batch gradient descent
**Plain:** A training method that looks at how the slope itself changes to take smarter steps. It suits small problems.
**Simple:** A hiker who notices how the ground curves can stride straight toward the valley floor instead of only feeling the slope underfoot.

### cosine annealing (cosine decay)
**Meaning:** A learning rate schedule that lowers the rate from its peak to a small value along half a cosine curve: slowly at first, faster in the middle and gently at the end. It is often preceded by warmup and sometimes restarted periodically.
**Usage:** "Use warmup followed by cosine decay over the whole run."
**Related:** learning rate schedule, warmup, one-cycle policy, learning rate
**Plain:** The size of the learning steps shrinks smoothly during training, following the shape of a wave's downhill side.
**Simple:** A car easing toward a stop sign: it barely slows at first, then brakes, then creeps the last meters.

### learning rate finder
**Meaning:** A short trial run that increases the learning rate step by step and plots the loss against it. A good starting value is usually picked where the loss falls steeply, before it turns unstable. fastai popularized it.
**Usage:** "Run the learning rate finder before you guess another value."
**Related:** learning rate, one-cycle policy, fastai, hyperparameter tuning
**Plain:** A quick experiment to find a sensible step size before starting the real training.
**Simple:** Turning up the volume slowly until it starts to distort, then setting it a bit below that.

### one-cycle policy
**Meaning:** A schedule in which the learning rate climbs from a low value to a high peak and then falls far below the start, once over the whole run, usually with momentum moving the opposite way. It can train models in fewer epochs.
**Usage:** "With one-cycle we reach the same accuracy in noticeably fewer epochs."
**Related:** learning rate schedule, warmup, cosine annealing, learning rate finder
**Plain:** During training, the learning steps start small, grow large and then shrink to very small.
**Simple:** A run with a warm-up jog, a fast middle stretch and a long, slow cool-down.

### Xavier and He initialization (Glorot, Kaiming)
**Meaning:** Rules for drawing starting weights with a variance based on a layer's number of inputs and outputs, so signals neither vanish nor explode through many layers. Xavier suits tanh-like activations, and He is designed for ReLU.
**Usage:** "The deep ReLU net won't train with that init, use He initialization."
**Related:** vanishing gradients, ReLU, weight initialization, activation function
**Plain:** Sensible ways to pick a model's random starting numbers so learning can get going. They are named after researchers.
**Simple:** Setting every microphone in a long chain to a moderate level, so the sound neither fades away nor screeches by the end.

### dead ReLU (dying ReLU)
**Meaning:** A ReLU unit whose input is negative for practically all data, so it outputs zero, receives no gradient and stops learning. Large learning rates or a strong negative bias can cause it, and Leaky ReLU or careful initialization helps.
**Usage:** "Half the units in that layer are dead ReLUs, lower the learning rate or try a leaky version."
**Related:** ReLU, Leaky ReLU, vanishing gradients, weight initialization
**Plain:** A small part of the model gets stuck saying "nothing" to every input, so it never improves again.
**Simple:** A light switch jammed in the off position: it never lights up, so nobody gets a reason to adjust it.

### Leaky ReLU (ELU, SiLU)
**Meaning:** Activation functions that keep a signal and gradient for negative inputs instead of cutting them to zero. Leaky ReLU uses a small slope, ELU a smooth exponential curve, and SiLU, also called swish, multiplies the input by its sigmoid.
**Usage:** "Swap ReLU for SiLU in the blocks and compare the validation curves."
**Related:** ReLU, dead ReLU, GELU, activation function
**Plain:** Variations of a simple on-off rule inside models that let a little through even for negative values, so nothing gets completely stuck.
**Simple:** A door that never closes completely: even when shut, a crack lets a little light through.

### group normalization (GroupNorm, InstanceNorm)
**Meaning:** Normalization computed within each example over groups of channels, so it does not depend on batch size and behaves the same in training and inference. InstanceNorm is the case where every channel is its own group, common in style transfer.
**Usage:** "With two images per GPU, batch norm statistics are useless, so use GroupNorm."
**Related:** batch normalization, layer normalization, batch size, style transfer
**Plain:** A way of keeping a model's internal numbers in a steady range using only the example at hand, not its neighbors.
**Simple:** Grading each student's answers against their own sheet instead of the class average, which works even with one student.

### pre-norm vs post-norm
**Meaning:** Where layer normalization sits in a transformer block. Pre-norm normalizes the input of each sublayer and leaves the residual path untouched, which trains more stably in deep models. Post-norm normalizes after adding the residual, as in the original transformer.
**Usage:** "The post-norm version diverges without a long warmup, so we switched to pre-norm."
**Related:** layer normalization, residual connection, transformer block, warmup
**Plain:** Two choices for where a model tidies up its numbers inside each building block. One of them makes training big models steadier.
**Simple:** Wash vegetables before each cooking step, or rinse the finished mix afterwards. The order changes how well things go.

### bottleneck layer
**Meaning:** A layer much narrower than its neighbors. In autoencoders it forces a compressed representation, and in networks such as ResNet a 1x1 convolution shrinks the channels before an expensive convolution and another restores them.
**Usage:** "Make the bottleneck smaller, the autoencoder is just copying the input through."
**Related:** autoencoder, latent space, 1x1 convolution, ResNet
**Plain:** A deliberately narrow spot in a model where information has to be squeezed, keeping what matters and saving work.
**Simple:** Having to sum up a whole film in one sentence makes you keep only the main point.

### depthwise separable convolution
**Meaning:** A convolution split into two steps: a depthwise filter applied to each channel separately, then a 1x1 convolution that mixes the channels. It needs far fewer parameters and multiplications than a standard convolution and is central to MobileNet.
**Usage:** "Replace the big convolutions with depthwise separable ones so it runs on the phone."
**Related:** convolution, 1x1 convolution, EfficientNet and MobileNet, FLOPs
**Plain:** A cheaper way for an image model to look for patterns, by doing the job in two small steps instead of one big one.
**Simple:** Season each vegetable in its own pan first, then toss them all together. Two simple steps replace one complicated one.

### dilated convolution (atrous convolution)
**Meaning:** A convolution whose filter samples inputs with gaps between them, set by the dilation rate. It widens the receptive field without adding parameters or lowering resolution, which is useful in segmentation and audio models.
**Usage:** "Use dilation in the later layers so each pixel sees more context without downsampling."
**Related:** convolution, receptive field, image segmentation, stride
**Plain:** A pattern detector that looks at spread-out points, so it takes in a wider area with the same effort.
**Simple:** Spreading your fingers wider on a piano covers a bigger range with the same five fingers.

### transposed convolution (deconvolution)
**Meaning:** A learnable layer that increases spatial size, used in decoders and image generators. It applies the connectivity of a convolution in reverse, but is not its mathematical inverse, and uneven overlap can leave checkerboard artifacts.
**Usage:** "Those grid patterns come from the transposed convolution, try resize followed by a normal convolution."
**Related:** upsampling, convolution, autoencoder, U-Net
**Plain:** A step that turns a small grid into a bigger one, with the model learning how to fill it in.
**Simple:** Each dot in a small sketch stamps a little patch onto a bigger canvas, and the patches overlap to form the picture.

### 1x1 convolution (pointwise convolution)
**Meaning:** A convolution with a single-pixel filter that computes weighted combinations of the channels at each position. It changes the number of channels and mixes their information without looking at neighboring pixels.
**Usage:** "Add a 1x1 convolution to bring the channels down before the expensive layer."
**Related:** convolution, bottleneck layer, depthwise separable convolution, feature map
**Plain:** A step that blends the different kinds of information about one spot in a picture, ignoring the spots around it.
**Simple:** Mixing paints at one point on a palette into new colors, without touching the paint next to it.

### feature map (activation map)
**Meaning:** The two-dimensional output of one filter in a convolutional layer, showing how strongly its pattern appears at each position. A layer with many filters produces a stack of maps, and later layers tend to respond to more complex shapes.
**Usage:** "Plot a few feature maps from the first block and see whether any filter is just dead."
**Related:** convolution, filter, receptive field, channels
**Plain:** A grid that shows where in a picture the model noticed a certain pattern, such as an edge.
**Simple:** A tracing of a photo where only the vertical lines light up. Another tracing shows only the horizontal ones.

### global average pooling
**Meaning:** Reducing each feature map to a single number by averaging all its positions, usually just before the classifier. It replaces large fully connected layers, adds no parameters and lets the network accept different image sizes.
**Usage:** "Use global average pooling before the head, then the input resolution stops mattering."
**Related:** pooling, feature map, classification head, fully connected layer
**Plain:** Boiling each grid of findings down to one average number before the model makes its decision.
**Simple:** Instead of keeping every temperature reading across a room, you keep one average per sensor type.

### ResNet (residual network)
**Meaning:** A family of convolutional networks whose blocks add their input to their output through skip connections. This made very deep networks trainable, and pretrained ResNets remain a common baseline and backbone for vision tasks.
**Usage:** "Start with a pretrained ResNet as the baseline before trying anything fancier."
**Related:** skip connection, convolutional neural network, backbone, transfer learning
**Plain:** A well-known design for image models with shortcuts that pass information straight past some steps, so very deep models can still learn.
**Simple:** Editing a text by noting only changes to the draft, instead of rewriting the whole page at every round.

### EfficientNet and MobileNet
**Meaning:** Two families of compact convolutional networks. MobileNet relies on depthwise separable convolutions to run on phones and embedded devices, and EfficientNet scales depth, width and input resolution together to trade accuracy against compute.
**Usage:** "On the camera we can only afford a MobileNet, the bigger EfficientNet misses the frame rate."
**Related:** depthwise separable convolution, edge inference, quantization, ResNet
**Plain:** Small, economical image recognition models made to work well without a powerful computer.
**Simple:** A compact car instead of a truck: it carries less, but it fits in tight spaces and uses little fuel.

### VGG and AlexNet
**Meaning:** Two early deep convolutional networks. AlexNet's 2012 ImageNet win started the deep learning boom, and VGG showed that stacking many small 3x3 filters works well. Both are large by today's standards and mostly appear in courses and older code.
**Usage:** "That perceptual loss still uses VGG features, even though nobody classifies with it anymore."
**Related:** ImageNet, convolutional neural network, perceptual loss, ResNet
**Plain:** Two older image recognition models that proved deep learning worked, and are still used for teaching.
**Simple:** Like vintage cars: newer ones are far better, but these show clearly how the engine works.

### DenseNet and Inception
**Meaning:** Two classic convolutional designs. DenseNet connects each layer in a block to all later ones by concatenating feature maps, and Inception runs filters of several sizes in parallel and joins their outputs.
**Usage:** "The old medical imaging model is a DenseNet, and its memory use during training is painful."
**Related:** ResNet, skip connection, 1x1 convolution, convolutional neural network
**Plain:** Two older designs for image models. One passes every step's findings forward to later steps, the other looks at several detail sizes at once.
**Simple:** One is a team where everyone sees all earlier notes. The other is a team looking through different magnifying glasses side by side.

### Siamese network
**Meaning:** Two or more branches with identical, shared weights that encode different inputs, whose outputs are then compared. It is used for verification tasks such as checking whether two faces or signatures match, including classes not seen in training.
**Usage:** "A Siamese network lets us add a new product photo without retraining a classifier."
**Related:** weight sharing, triplet loss, contrastive learning, embedding
**Plain:** One model looks at two things in exactly the same way and then judges how alike they are.
**Simple:** The same appraiser examines two signatures with the same method and says whether one person wrote both.

### weight sharing (tied weights)
**Meaning:** Using the same parameters in several places, so they are learned jointly and stored once. Convolutions share filters across positions, and many language models tie the input embedding to the output layer.
**Usage:** "The checkpoint looks like it's missing the output head, but it's just tied to the embeddings."
**Related:** convolution, embedding layer, Siamese network, parameter count
**Plain:** One set of learned numbers is reused for several jobs instead of keeping separate copies.
**Simple:** One rubber stamp used on every page, rather than carving a new stamp for each.

### hypernetwork
**Meaning:** A neural network whose output is the weights, or weight adjustments, of another network, often conditioned on a task or input. This lets one model produce specialized behavior without storing a full separate set of weights.
**Usage:** "The hypernetwork takes the task embedding and spits out the weights for the small policy."
**Related:** meta-learning, conditioning, LoRA, parameter
**Plain:** A model that builds or adjusts another model's settings to fit the job at hand.
**Simple:** A tailor who, instead of keeping one suit per customer, sews one to fit whoever walks in.

### mixture density network
**Meaning:** A network that predicts the parameters of a mixture of distributions, typically Gaussian weights, means and variances, instead of one value. It suits problems where one input has several plausible outputs.
**Usage:** "Plain regression averages turning left and right into going straight, so we used a mixture density network."
**Related:** Gaussian mixture model, negative log-likelihood, regression, uncertainty estimation
**Plain:** A model that can answer "probably this or that" with odds for each, instead of giving one in-between guess.
**Simple:** Asked when a bus comes, you say "around 8:00 or around 8:20", not 8:10, when no bus ever runs then.

### energy-based model (EBM)
**Meaning:** A model that assigns a scalar energy to a configuration, with low values for plausible data. It need not compute normalized probabilities, and training typically lowers the energy of real samples while raising it for contrasting ones.
**Usage:** "Sampling from the energy-based model is slow because we have to run many refinement steps."
**Related:** contrastive learning, restricted Boltzmann machine, MCMC, generative model
**Plain:** A model that gives each example a score of how wrong it looks. Realistic things score low.
**Simple:** A landscape where real examples sit in valleys and nonsense sits on hills. A rolling ball ends up somewhere believable.

### normalizing flow
**Meaning:** A generative model that turns a simple distribution into a complex one through a chain of invertible transformations with tractable Jacobians. This gives exact likelihoods and allows both sampling and mapping data back to noise.
**Usage:** "We picked a normalizing flow because we need exact likelihoods to flag odd samples."
**Related:** generative model, latent space, variational autoencoder, flow matching
**Plain:** A model that reshapes random noise into realistic data through steps that can all be undone, so it can also tell how likely an example is.
**Simple:** Folding a flat sheet into a shape by moves you can reverse exactly, ending up with the flat sheet again.

### spiking neural network (neuromorphic computing)
**Meaning:** A network whose units communicate with discrete pulses over time, firing only when their internal state crosses a threshold. Neuromorphic chips run such event-driven computation with low power, though training is harder than for standard networks.
**Usage:** "The spiking version barely draws power on the neuromorphic board, but its accuracy still lags."
**Related:** neuromorphic chip, event camera, surrogate gradient, edge inference
**Plain:** A model that works a bit more like brain cells, sending short signals only when something happens. This can save a lot of energy.
**Simple:** A motion-sensor lamp uses power only when someone passes, unlike a light that burns all night.

### restricted Boltzmann machine (RBM)
**Meaning:** A two-layer generative model with visible and hidden units connected to each other but not within a layer, usually trained with contrastive divergence. Stacked RBMs were used to pretrain deep networks before better methods made that unnecessary.
**Usage:** "You'll only meet RBMs in the history chapter, nobody pretrains with them now."
**Related:** energy-based model, deep belief network, pretraining, generative model
**Plain:** An early kind of model that learns hidden patterns in data and played a part in the rise of deep learning.
**Simple:** Two rows of people where each talks only to the other row, until they agree on what hidden traits explain what they see.

### neural architecture search (NAS)
**Meaning:** Automatically searching over network designs, such as layer types, widths and connections, using methods like reinforcement learning, evolution or gradient-based search. The search can be expensive, and targets may include latency as well as accuracy.
**Usage:** "That backbone came out of a NAS run that optimized for phone latency."
**Related:** AutoML, hyperparameter tuning, EfficientNet, search space
**Plain:** Letting a computer try many model designs and keep the best one, instead of a person designing it by hand.
**Simple:** Trying thousands of furniture arrangements automatically to find the one that leaves the most room to walk.

### lottery ticket hypothesis
**Meaning:** The proposal that a large randomly initialized network contains a small subnetwork which, trained from the same starting weights, can match the full network's accuracy. It is mainly studied through pruning experiments.
**Usage:** "Lottery ticket style pruning found a much smaller net, but we had to train the big one first to find it."
**Related:** model pruning, sparsity, weight initialization, overparameterization
**Plain:** The idea that hidden inside a big model is a much smaller one that could have done the job on its own.
**Simple:** Buy many lottery tickets and one wins. A big network has so many parts that some happen to start out lucky.

### double descent
**Meaning:** An observed pattern where test error first falls, rises as a model gets just large enough to fit the training data exactly, then falls again as it grows further. It can appear with model size, training time or data amount.
**Usage:** "Don't stop scaling at that bump, it could be double descent and the bigger model may do better."
**Related:** overfitting, bias-variance tradeoff, overparameterization, regularization
**Plain:** Making a model bigger can make it worse for a while and then better again, which older theory did not expect.
**Simple:** You relearn your golf swing: at first lessons help, then the new technique makes you worse for a while, and with more practice you beat your old best.

### stochastic depth (layer drop)
**Meaning:** A regularization method for residual networks that randomly skips whole blocks during training, letting the input pass through the skip connection. At inference all blocks are used, with outputs scaled as needed. It is often called DropPath.
**Usage:** "Raise the stochastic depth rate, the large vision transformer is overfitting."
**Related:** dropout, residual connection, regularization, ResNet
**Plain:** During practice, random steps of the model are skipped so it doesn't depend too much on any single one.
**Simple:** A team practices with a random player sitting out, so everyone learns to cope. On match day all of them play.

### mixup and CutMix
**Meaning:** Data augmentations that combine two training images and their labels. Mixup blends pixel values and labels by a random ratio, while CutMix pastes a patch from one image into another and weights the labels by area.
**Usage:** "Adding mixup made the training loss look worse, but validation accuracy went up."
**Related:** data augmentation, label smoothing, regularization, overfitting
**Plain:** Making new practice pictures by blending two or pasting a piece of one into another, and telling the model it is partly both.
**Simple:** A picture that is part cat, with a dog's face patched in, is labeled mostly cat and a little dog.

### random crop and flip (image augmentation)
**Meaning:** Basic augmentations that cut a random region from an image and mirror it with some probability each time it is loaded, so the model rarely sees identical inputs. Flips must respect the task, since mirrored text or left and right labels change meaning.
**Usage:** "Turn off horizontal flips, they're turning left turn signs into right turn signs."
**Related:** data augmentation, overfitting, RandAugment, test-time augmentation
**Plain:** Showing a model slightly shifted or mirrored versions of the same picture, so it learns the subject and not the exact photo.
**Simple:** You recognize your mug whether it is off to one side or only partly in view. The model practices exactly that.

### RandAugment
**Meaning:** An automatic augmentation policy that applies a few randomly chosen image operations, such as rotation or color changes, at a shared strength. It has just two main settings, the number of operations and their magnitude, which avoids a costly policy search.
**Usage:** "Use RandAugment and tune the magnitude instead of hand-picking ten transforms."
**Related:** data augmentation, mixup and CutMix, hyperparameter, regularization
**Plain:** A ready recipe that randomly alters training pictures in different ways, with only two dials to set.
**Simple:** For each photo, draw a couple of filter cards from a deck and apply them at a chosen strength.

### test-time augmentation (TTA)
**Meaning:** Running a trained model on several altered copies of one input, such as flips and crops, and averaging or voting on the predictions. It can improve accuracy and stability at the cost of proportionally more inference compute.
**Usage:** "TTA gave a small bump on the leaderboard, but it's too slow for production."
**Related:** data augmentation, model ensemble, inference, latency
**Plain:** Asking the model about several versions of the same picture and combining its answers.
**Simple:** Looking at a blurry sign from a few angles before deciding what it says.

### stochastic weight averaging (SWA)
**Meaning:** Averaging the weights collected at several points late in training, usually while the learning rate stays fairly high, into one final model. It often generalizes better at little extra cost, though batch norm statistics need recomputing.
**Usage:** "Turn on SWA for the last stretch, and remember to update the batch norm stats afterwards."
**Related:** model averaging, exponential moving average, generalization, learning rate schedule
**Plain:** Instead of keeping only the last version of a model, you average several late versions into a steadier one.
**Simple:** Asking your own guess on several different days and taking the average beats trusting the last one.

### linear probing (linear probe)
**Meaning:** Training only a linear layer on top of a frozen pretrained model. It is a cheap way to adapt the model to a task and to measure what information its representations already contain.
**Usage:** "Run a linear probe first, if that's already good we don't need to fine-tune."
**Related:** transfer learning, fine-tuning, embedding, freezing and unfreezing
**Plain:** Keeping an already trained model unchanged and teaching only a tiny new final step for your own task.
**Simple:** An expert's judgment stays as it is, and you only learn how to read their notes to answer your question.

### layer-wise learning rate decay
**Meaning:** A fine-tuning setup where layers closer to the input get smaller learning rates than layers near the output, typically by multiplying by a factor per layer. It preserves general features learned in pretraining while adapting the top.
**Usage:** "Fine-tune the vision transformer with layer-wise decay, otherwise the early blocks drift."
**Related:** fine-tuning, parameter group, freezing and unfreezing, transfer learning
**Plain:** When retraining a model, its basic early parts are changed only gently and its later parts more.
**Simple:** Renovating a house, you barely touch the foundation, adjust the walls a bit and redo the decoration freely.

### freezing and unfreezing (gradual unfreezing)
**Meaning:** Freezing stops parameters from being updated, and unfreezing releases them again. In gradual unfreezing you first train the new head, then open pretrained layers from the top down, usually with lower learning rates.
**Usage:** "Unfreeze the last two blocks after the head has settled, and lower the rate."
**Related:** transfer learning, linear probing, layer-wise learning rate decay, fine-tuning
**Plain:** Locking parts of an already trained model so they stay as they are, then unlocking them step by step.
**Simple:** A new employee first learns their own desk, and only later is allowed to change how the whole office works.

### overfit one batch (sanity check)
**Meaning:** A debugging test that trains on one tiny batch repeatedly until the loss is near zero. A model that cannot memorize a few examples almost certainly has a bug in the data, labels, loss or optimizer setup.
**Usage:** "Before you start the long run, check that it can overfit one batch."
**Related:** training loop, debugging, overfitting, loss curve
**Plain:** A quick check that the model can at least learn a handful of examples by heart. If not, something is broken.
**Simple:** Before a long road trip, drive around the block to make sure the car moves at all.

### PyTorch Lightning
**Meaning:** An open-source framework that organizes PyTorch code into a LightningModule and a Trainer, which handles the training loop, devices, mixed precision, distributed training, logging and checkpoints. You still write the model and the step logic.
**Usage:** "Moving to Lightning got rid of our hand-written multi-GPU code."
**Related:** training loop, distributed training, checkpoint, nn.Module
**Plain:** A helper library that takes care of the repetitive parts of training a model, so you write mainly what is special about yours.
**Simple:** A dishwasher for the chores: you still cook the meal, but someone else handles the routine cleanup.

### fastai
**Meaning:** A high-level deep learning library on top of PyTorch, with a free practical course of the same name. It offers good defaults for vision, text and tabular tasks, including transfer learning and a learning rate finder, in a few lines of code.
**Usage:** "I prototyped the image classifier in fastai before lunch, then rewrote it in plain PyTorch."
**Related:** PyTorch, transfer learning, learning rate finder, one-cycle policy
**Plain:** A library and course that let people build working AI models quickly, learning by doing.
**Simple:** Like a cooking kit with ingredients prepared, so you get a good dinner first and learn the details afterwards.

### timm (PyTorch Image Models)
**Meaning:** An open-source library with a large collection of image model architectures and pretrained weights for PyTorch, plus training utilities and augmentations. A model is created by name, optionally with a new output size for your classes.
**Usage:** "Just pull a pretrained backbone from timm and swap in our number of classes."
**Related:** transfer learning, backbone, ResNet, Hugging Face Hub
**Plain:** A big shelf of ready-made image recognition models that programmers can pick from and adapt.
**Simple:** Like choosing a ready-built engine from a catalog instead of machining one yourself.

### einops
**Meaning:** A Python library for tensor rearranging, reducing and repeating with named patterns such as "b c h w -> b (h w) c". It works with several frameworks, checks dimensions and makes shape code readable.
**Usage:** "Replace that chain of view and permute with one einops rearrange."
**Related:** einsum, permute, reshape and view, tensor
**Plain:** A tool that lets programmers describe how to reshape blocks of numbers using readable labels.
**Simple:** Instead of "turn, then fold, then flip", you write what you start with and what you want to end with.

### TorchScript
**Meaning:** An older way to turn PyTorch models into a serialized graph, by tracing or scripting, that can run without Python, for example from C++. PyTorch has deprecated it in favor of torch.export, but it still appears in existing deployments.
**Usage:** "The C++ service still loads a TorchScript file, moving it to torch.export is on the backlog."
**Related:** torch.export, ONNX, graph mode, model serving
**Plain:** An older way of packaging an AI model so it can run in programs not written in Python, a popular programming language.
**Simple:** Saving a document as a file that opens without the program that made it.

### torch.export (ExportedProgram)
**Meaning:** A PyTorch function that traces a model ahead of time into an ExportedProgram: a full graph of tensor operations with the weights and input shape constraints. Compilers and deployment runtimes consume it, and code it cannot capture raises errors.
**Usage:** "torch.export fails on that branch because it depends on a tensor value, use torch.cond there."
**Related:** TorchScript, torch.compile, ONNX, computation graph
**Plain:** A step that writes down every calculation a model does, so other software can run it efficiently without the original code.
**Simple:** Turning a chef's improvising into a fixed written recipe that another kitchen can follow exactly.

### eager mode vs graph mode
**Meaning:** Eager mode runs each tensor operation as the Python code reaches it, which is easy to debug. Graph mode first captures the operations as a graph that a compiler can optimize, as with torch.compile or tf.function, and is often faster.
**Usage:** "Debug it in eager mode first, then turn on compile."
**Related:** torch.compile, computation graph, XLA, autograd
**Plain:** The computer either does each calculation immediately, or first reads the whole plan and then carries it out more cleverly.
**Simple:** Running errands one by one as you think of them, or writing the list first and planning the shortest route.

### TensorBoard
**Meaning:** A web dashboard, originally from TensorFlow and also usable from PyTorch, that reads log files written during training and shows loss and metric curves, images, histograms and model graphs. Runs can be overlaid to compare them.
**Usage:** "Log the validation loss to TensorBoard so we can see where it starts overfitting."
**Related:** experiment tracking, loss curve, Weights & Biases, MLflow
**Plain:** A web page with charts that shows how a model's learning is going.
**Simple:** Like a fitness app graph: you watch the numbers over time and spot when progress stops.

### Weights & Biases (wandb)
**Meaning:** A commercial experiment tracking platform, used through the wandb Python library, that records metrics, settings, system usage and files for each run and shows them in a shared web dashboard. It also offers hyperparameter sweeps.
**Usage:** "Send me the wandb link for the run with the lower learning rate."
**Related:** experiment tracking, MLflow, hyperparameter sweep, TensorBoard
**Plain:** An online logbook where a team records its model training runs and compares them in charts.
**Simple:** A shared lab notebook that writes itself while the experiment runs.

### MLflow
**Meaning:** An open-source platform for managing the machine learning lifecycle. It logs parameters, metrics and artifacts of runs, packages models in a standard format and keeps a model registry with versions. It can be self-hosted or used as a managed service.
**Usage:** "Register the best run in MLflow and let the deployment pull that version."
**Related:** experiment tracking, model registry, Weights & Biases, artifact
**Plain:** A free tool that keeps track of model training attempts and which finished model is which.
**Simple:** A labeled shelf of every batch you brewed, with its recipe, and a tag on the one that goes to the shop.

### experiment tracking
**Meaning:** Recording, for every training run, the code version, data version, settings, metrics and output files, so results can be compared and reproduced. Without it, a team soon cannot tell which setup produced the model in production.
**Usage:** "Nobody knows which run made this checkpoint, we need experiment tracking."
**Related:** MLflow, Weights & Biases, reproducibility, model registry
**Plain:** Keeping a careful record of each attempt at training a model and how well it did.
**Simple:** A baker who notes oven temperature and flour for every loaf can bake the best one again.

### run configuration (config file, Hydra)
**Meaning:** The settings that define a training run, such as model size, data paths and learning rate, kept in a file instead of hard-coded. Hydra is an open-source Python framework that composes such configs and overrides them from the command line.
**Usage:** "Don't edit the script to change the batch size, override it in the Hydra config."
**Related:** experiment tracking, hyperparameter, reproducibility, YAML
**Plain:** A file listing all the choices for one training attempt, so it can be repeated or changed in one place.
**Simple:** A coffee machine's saved profile: strength, size and temperature stored together, so the same cup comes out next time.

### Optuna (Ray Tune)
**Meaning:** Python libraries for hyperparameter search. They launch trials with different settings, choose new values with strategies such as Bayesian-style sampling and stop poor runs early. Ray Tune spreads trials across a cluster and can use Optuna's search.
**Usage:** "Let Optuna search learning rate and weight decay overnight, with pruning on."
**Related:** hyperparameter tuning, Hyperband, Bayesian optimization, experiment tracking
**Plain:** Tools that automatically try many training settings to find the ones that work best.
**Simple:** Baking many small test cookies with different sugar amounts and times, then keeping the recipe that tasted best.

### Hyperband (ASHA, trial pruning)
**Meaning:** Methods that give many hyperparameter trials a small budget, then keep only the best and give them more. Hyperband tries several such halving schedules, and ASHA does it asynchronously so workers never wait for each other.
**Usage:** "With ASHA most trials die after one epoch, so we can afford to try far more settings."
**Related:** successive halving, Optuna, hyperparameter tuning, early stopping
**Plain:** Start many experiments briefly, stop the weak ones early and spend the computing time on the promising ones.
**Simple:** A talent contest with rounds: everyone gets a short turn, only the best come back for longer ones.

### GPU utilization
**Meaning:** How busy the GPU is during a job. The figure reported by nvidia-smi is the share of time some kernel was running, not how much of the chip was used. Low or spiky values often mean the GPU waits on data loading.
**Usage:** "Utilization keeps dropping between steps, the data loader is the bottleneck."
**Related:** nvidia-smi, data loader, profiling, batch size
**Plain:** How much of the time the expensive graphics chip is actually working instead of waiting.
**Simple:** A fast oven that stands empty because nobody prepares the trays quickly enough.

### nvidia-smi
**Meaning:** A command-line tool that ships with the NVIDIA driver and shows each GPU's memory use, utilization, temperature, power draw and the processes using it. Developers check it to find a free GPU or a forgotten process still holding memory.
**Usage:** "Run nvidia-smi, I think an old notebook kernel is still sitting on the memory."
**Related:** GPU utilization, CUDA, GPU memory, driver version
**Plain:** A command that shows what the graphics chips in a computer are doing right now.
**Simple:** Like a task manager, but only for the graphics cards.

### CUDA version mismatch
**Meaning:** A setup problem where the GPU driver, CUDA runtime, framework build and compiled extensions don't fit together, leading to errors or silent fallback to CPU. The CUDA version nvidia-smi shows is the highest the driver supports, not what your framework uses.
**Usage:** "The extension was built against a different CUDA than PyTorch, so it fails to compile."
**Related:** CUDA, driver version, container image, nvidia-smi
**Plain:** The software pieces needed to use the graphics chip are of versions that don't work with each other.
**Simple:** A new game disc that won't play because the console's system software is too old.

### CUDA
**Meaning:** NVIDIA's platform and programming model for general computing on its GPUs, including compilers, runtime and libraries. Most deep learning frameworks use it for training and inference, so ML developers mainly meet it as device names, versions and memory errors.
**Usage:** "Is CUDA available in that container, or is the whole thing running on CPU?"
**Related:** cuDNN, ROCm, GPU, device placement
**Plain:** The NVIDIA software that lets programs use a graphics chip for heavy calculations, including teaching AI models.
**Simple:** It is the hotline between your program and thousands of small workers inside the graphics card.

### ROCm
**Meaning:** AMD's open-source software stack for GPU computing, with the HIP programming interface as its counterpart to CUDA. PyTorch has ROCm builds that still use the "cuda" device name, though support varies by GPU model and library.
**Usage:** "The ROCm build runs our model fine, but one custom CUDA kernel has to be ported to HIP."
**Related:** CUDA, HIP, GPU, PyTorch
**Plain:** AMD's software for using its graphics chips to train and run AI models, an alternative to NVIDIA's.
**Simple:** A second brand of charger: it does the same job for different devices, though not every accessory fits yet.

### cuDNN
**Meaning:** NVIDIA's library of highly tuned GPU routines for neural network operations such as convolutions and attention. Frameworks call it underneath, so you rarely use it directly, but its algorithm choices affect speed and reproducibility.
**Usage:** "Enable cuDNN benchmark mode if your input sizes never change."
**Related:** CUDA, convolution, deterministic mode, GPU
**Plain:** A collection of very fast ready-made calculations for AI models on NVIDIA graphics chips.
**Simple:** Like a professional's set of power tools that the framework picks up for you whenever a standard job comes along.

### Apple MPS backend (Metal Performance Shaders)
**Meaning:** The PyTorch backend that runs tensor operations on the GPU of Macs through Apple's Metal framework, selected with the device name "mps". It is handy for local development, though some operations may be missing or behave differently from CUDA.
**Usage:** "It runs on mps on my laptop, but one op falls back to CPU."
**Related:** device placement, CUDA, Metal, PyTorch
**Plain:** A way for AI programs to use the graphics chip inside a Mac computer.
**Simple:** Your laptop's own graphics chip pitches in, fine for practice before moving to bigger machines.

### Google Colab
**Meaning:** A hosted Jupyter notebook service from Google with free and paid access to GPUs and other accelerators. Popular for learning and quick experiments, but sessions are time-limited and local files vanish when the runtime is recycled.
**Usage:** "The Colab disconnected overnight, save checkpoints to Drive next time."
**Related:** Jupyter notebook, GPU, Kaggle, checkpoint
**Plain:** A website where you can write and run code in your browser on Google's computers, including powerful graphics chips.
**Simple:** Like using a library computer: no setup needed, but save your work elsewhere before you leave.

### Kaggle
**Meaning:** A Google-owned platform with public datasets, hosted notebooks with GPU quotas, pretrained models and machine learning competitions with leaderboards. People use it to practice and to learn from others' published solutions.
**Usage:** "That trick comes from a winning Kaggle solution, check that it isn't just fitting the leaderboard."
**Related:** leaderboard, Google Colab, dataset, cross-validation
**Plain:** A website where people practice data and AI skills, share data and compete to build the best model.
**Simple:** A sports league for model builders, with practice grounds included.

### deterministic mode (deterministic algorithms)
**Meaning:** Settings that make a framework use repeatable implementations, such as torch.use_deterministic_algorithms, together with fixed random seeds. Runs can then match on the same hardware and software, often at lower speed, and some operations raise errors.
**Usage:** "Turn on deterministic mode while we chase this, otherwise every run fails differently."
**Related:** random seed, reproducibility, cuDNN, floating point
**Plain:** A setting that makes the computer do the same calculation the same way every time, even if that is slower.
**Simple:** Always shuffling a deck in exactly the same way, so each game can be replayed card for card.

### memory fragmentation (GPU memory fragmentation)
**Meaning:** Free GPU memory split into scattered blocks, so a large allocation fails even though enough memory is free in total. It shows up with varying batch shapes in long runs or serving, and padding to fixed sizes or allocator settings can help.
**Usage:** "We're out of memory with plenty reserved but unallocated, that smells like fragmentation."
**Related:** out of memory error, caching allocator, batch size, KV cache
**Plain:** The graphics chip has free space, but only in small scattered gaps, so a big item does not fit.
**Simple:** A parking lot with several half-spaces free still has no room for a bus.

### out-of-core training
**Meaning:** Training on data too large to fit in RAM by reading it in chunks from disk or a stream and updating the model as you go. It needs an algorithm that learns incrementally, such as gradient descent or external-memory boosting.
**Usage:** "The table is bigger than the machine's RAM, so we train out-of-core in chunks."
**Related:** mini-batch gradient descent, data loader, online learning, data streaming
**Plain:** Teaching a model from more data than the computer can hold at once, one piece at a time.
**Simple:** You can read a thousand-page book one page at a time without laying all pages on your desk.

### spot instance training (preemptible GPUs)
**Meaning:** Training on discounted cloud capacity that the provider can reclaim at short notice. Jobs must checkpoint often, including optimizer state and data position, and resume automatically on a new machine.
**Usage:** "We train on spot GPUs, so the job saves a checkpoint regularly and picks up where it left off."
**Related:** checkpoint, fault tolerance, elastic training, cloud cost
**Plain:** Renting cheap computers that can be taken back at any moment, and saving progress often so nothing important is lost.
**Simple:** A cheap standby seat: you save money but may be bumped, so you keep your bag packed.

### fp32 (single precision, full precision)
**Meaning:** The 32-bit floating point format that has long been the default for neural network weights and math. It is accurate and stable, but uses twice the memory of 16-bit formats, so training often mixes the two.
**Usage:** "Keep the loss computation in fp32, it gets unstable in half precision."
**Related:** fp16, bf16, mixed precision, quantization
**Plain:** A standard way of storing numbers with quite fine detail, using more space than the shorter formats.
**Simple:** Measuring to the millimeter instead of the centimeter: more exact, but more digits to write down.

### loss scaling (gradient scaler)
**Meaning:** Multiplying the loss by a large factor before the backward pass so small gradients don't round to zero in fp16, then dividing it out before the weight update. PyTorch's GradScaler adjusts the factor and skips steps that overflow.
**Usage:** "Unscale the gradients before clipping, or the scaler makes the threshold meaningless."
**Related:** mixed precision, fp16, gradient clipping, underflow
**Plain:** Temporarily enlarging tiny numbers so a short number format can still hold them, then shrinking them back.
**Simple:** Weighing a hundred feathers together and dividing, because one feather alone doesn't move the scale.

### parameter group
**Meaning:** A subset of model weights given to an optimizer with its own settings, such as a separate learning rate or weight decay. A common use is turning off weight decay for biases and normalization layers.
**Usage:** "Put the new head in its own parameter group with a higher learning rate."
**Related:** optimizer, weight decay, layer-wise learning rate decay, fine-tuning
**Plain:** A way to split a model's settings into bunches that are each adjusted by their own rules during learning.
**Simple:** In a garden, cacti and ferns are watered on different schedules, even though one gardener does it.

### hook (forward hook)
**Meaning:** A function you register on a PyTorch module that is called when the layer runs, receiving its inputs and output, which it may record or replace. Used for debugging, feature extraction and interpretability. Backward hooks do the same for gradients.
**Usage:** "Register a forward hook on that block and log the activation statistics."
**Related:** nn.Module, activations, interpretability, activation patching
**Plain:** A small add-on that lets you peek at, or change, what happens inside one step of a model while it runs.
**Simple:** A tap fitted into a water pipe lets you take a sample from the middle without taking the system apart.

### model summary (torchinfo)
**Meaning:** A printed table of a model's layers with their output shapes and parameter counts. In PyTorch, printing a module shows only its structure, while the torchinfo package runs a dummy input to report shapes, parameters and estimated memory.
**Usage:** "Run the summary, almost all the parameters are in that one linear layer."
**Related:** parameter count, nn.Module, shape mismatch, FLOPs
**Plain:** A one-page overview of what a model is made of and how big each part is.
**Simple:** Like a parts list for furniture: every piece, its size and how many there are.

### gradient flow
**Meaning:** How well the error signal travels backward through a network to all its layers during training. Gradients that shrink or blow up leave early layers barely learning or unstable, and residual connections, normalization and good initialization help.
**Usage:** "Gradient flow dies in the first layers, check the norms per layer."
**Related:** vanishing gradients, exploding gradients, residual connection, backward pass
**Plain:** Whether the lesson from a mistake actually reaches every part of the model, including the first ones.
**Simple:** A message whispered down a long line fades before reaching the end, unless there are shortcuts.

### CLS token
**Meaning:** A special token added to the input of some transformers, such as BERT and Vision Transformers, whose final hidden state serves as a summary of the whole input. A classification head is usually attached to it.
**Usage:** "Take the CLS token's output for classification, or try mean pooling over all tokens."
**Related:** transformer, pooling, classification head, embedding
**Plain:** An extra blank slot added to the input that gathers an overall impression, which is then used to make a decision.
**Simple:** A note taker in a meeting listens to everyone and hands over one summary at the end.

### patch embedding (image patches)
**Meaning:** Splitting an image into fixed-size squares and projecting each one to a vector, so a transformer can treat them as tokens. It is often implemented as a convolution whose stride equals the patch size.
**Usage:** "Smaller patches give more tokens, so the attention cost goes up fast."
**Related:** Vision Transformer, token, positional encoding, convolution
**Plain:** A picture is cut into small tiles, and each tile is turned into a list of numbers the model can read, like words in a sentence.
**Simple:** Cutting a photo into jigsaw squares and reading them in order, one after another.

### token mixing vs channel mixing
**Meaning:** Two jobs inside models like transformers and MLP-Mixer. Token mixing, such as attention, exchanges information between positions, while channel mixing, usually a feed-forward layer, transforms the features within each position separately.
**Usage:** "Only the token mixing is different, they swapped attention for a convolution and kept the feed-forward."
**Related:** attention, feed-forward network, transformer block, MLP-Mixer
**Plain:** One step lets the words or image tiles share information with each other. The other lets each one think over what it has.
**Simple:** In a study group, first everyone discusses together, then each person works through their own notes.

### attention map (attention weights visualization)
**Meaning:** A heatmap of attention weights showing how much each token draws from the others in a given head and layer. Useful for debugging masks and spotting patterns, but it is not a reliable explanation of why the model decided something.
**Usage:** "The attention map shows weight on padding tokens, so the mask is broken."
**Related:** attention, attention mask, interpretability, attention head
**Plain:** A colored grid showing which words or image parts a model looked at when handling each one.
**Simple:** Tracking where a reader's eyes jump shows what they looked at, not necessarily why they reached their conclusion.

### sinusoidal encoding vs learned positions
**Meaning:** Two ways to tell a transformer where each token sits. Sinusoidal encoding adds fixed sine and cosine patterns of different frequencies, while learned positions are trained vectors, one per position, which cannot go beyond the trained length without extension.
**Usage:** "The model has learned position embeddings, so we can't just feed it longer inputs."
**Related:** positional encoding, RoPE, transformer, context length
**Plain:** A model needs to be told the order of words. This can be done with a fixed mathematical pattern or with labels it learns itself.
**Simple:** Numbering seats by a formula that works for any hall, or learning a name card for each seat in one room.

### ALiBi
**Meaning:** Attention with Linear Biases, a position method that adds no position embeddings. Instead it subtracts a penalty from attention scores that grows with the distance between tokens, with a different slope per head, which helps handle longer inputs.
**Usage:** "This checkpoint uses ALiBi, so there's no position table to resize."
**Related:** RoPE, positional encoding, attention, context length
**Plain:** A trick that makes a model pay less attention to words the farther away they are, which also tells it about their order.
**Simple:** In a crowded room you hear nearby voices clearly and distant ones fade, so you can tell who is close.

### linear attention
**Meaning:** Attention variants, often using kernel feature maps or recurrent formulations, whose compute grows linearly with sequence length instead of quadratically. They avoid building the full token-by-token matrix, usually trading away some ability to recall exact details.
**Usage:** "Linear attention handles the long audio cheaply, but it's weaker at exact lookup."
**Related:** attention, sparse attention, state space model, context length
**Plain:** A thriftier way for a model to connect words, where doubling the text roughly doubles the work rather than multiplying it by four.
**Simple:** Keeping running notes while reading instead of comparing every sentence with every other one.

### sparse attention
**Meaning:** Attention computed only for selected pairs of tokens, such as a local window, fixed strides or a few global tokens, instead of all pairs. It saves memory and compute on long inputs, while stacked layers still let information travel far.
**Usage:** "We use windowed sparse attention with a few global tokens for the long documents."
**Related:** attention, sliding window attention, linear attention, context length
**Plain:** Instead of comparing every word with every other word, the model only checks certain ones, which saves a lot of work.
**Simple:** At a big party you chat with neighbors and a couple of hosts, and news still gets around.
