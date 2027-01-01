# AI basics

AI words that come up in everyday development.

### artificial intelligence (AI)
**Meaning:** Software that does tasks which seem to need human thinking, such as recognizing speech, translating or planning. The term covers hand-written rules and search methods as well as systems that learn from data, so it names a goal more than one particular technique.
**Usage:** "Before we call it AI, check whether a few if statements would solve it just as well."
**Related:** machine learning (ML), deep learning (neural network), generative AI (GenAI)
**Plain:** Artificial intelligence means computer programs doing things that normally take a thinking person, like understanding a sentence or spotting a face in a photo.
**Simple:** Your phone sorting photos so that all the pictures of your dog end up together, without you labeling any of them.

### machine learning (ML)
**Meaning:** A way of building software where a program derives its own rules from examples instead of a developer writing them. Training adjusts a model until its outputs match the examples well, and the model is then used on inputs it has never seen.
**Usage:** "Writing rules for spam stopped working, so we're training a machine learning classifier on the mails users reported."
**Related:** training data, training vs inference, deep learning (neural network), fine-tuning
**Plain:** Instead of telling the computer every rule, you show it many examples and it works out the pattern by itself.
**Simple:** A child learns what a cat is by seeing lots of cats, not by memorizing a definition of one.

### deep learning (neural network)
**Meaning:** Machine learning with neural networks made of many layers of simple math units. Each connection has a weight that training adjusts, and later layers build on patterns found by earlier ones. It drives most current work on images, speech and text.
**Usage:** "Hand-picked features got us nowhere on the audio, so we switched to a deep network and fed it the raw signal."
**Related:** machine learning (ML), AI model (weights), large language model (LLM)
**Plain:** A program built from layers of tiny calculations, loosely inspired by brain cells, that learns by adjusting millions of small settings.
**Simple:** Reading a photo in stages: first edges, then shapes, then eyes and ears, and finally the answer that it shows a dog.

### generative AI (GenAI)
**Meaning:** AI that produces new content, such as text, images, audio, video or code, usually from a written instruction. It learns the patterns in huge collections of examples and then samples from them, so the output is plausible but not guaranteed to be correct.
**Usage:** "We use generative AI for first drafts of the product texts, and somebody always edits them before they go live."
**Related:** large language model (LLM), prompt, AI hallucination, multimodal model
**Plain:** AI that makes things, such as a paragraph, a picture or a song, when you describe what you want.
**Simple:** You type "a red bicycle in the snow" and get a picture of it that nobody ever photographed.

### large language model (LLM)
**Meaning:** A very large neural network trained on huge amounts of text to predict the next token. Repeating that prediction produces answers, summaries, translations and code. It works from learned patterns and does not look facts up unless it is given a tool or documents.
**Usage:** "The LLM writes the summary, but the order numbers come straight from our database, not from the model."
**Related:** LLM token (tokenization), context window, prompt, training data
**Plain:** A program that has read enormous amounts of text and writes by guessing what comes next, one small piece at a time. LLM stands for large language model.
**Simple:** The word suggestions above your phone keyboard, grown so good that they can write a whole letter that makes sense.

### AI model (weights)
**Meaning:** The trained artifact that turns input into output: a network structure plus millions or billions of learned numbers called weights. The weights are usually shipped as large files and loaded into memory to run. Changing them means training, not editing code.
**Usage:** "The app code is tiny, but the weights are several gigabytes, so we download them on first start."
**Related:** training vs inference, open-weight model, quantization (model quantization)
**Plain:** A model is the finished brain of an AI program, saved as a huge pile of numbers that were tuned while it learned.
**Simple:** A mixing desk with billions of knobs, all left in the exact positions that make it sound right. The weights are those positions.

### prompt
**Meaning:** The input you give an AI model: a question, an instruction, examples or pasted material. The model's answer depends heavily on what the prompt says and what it leaves out, because the model knows nothing about your situation beyond what it is given.
**Usage:** "Your prompt doesn't say which framework we use, so the model just guessed one."
**Related:** prompt engineering (context engineering), system prompt, context window
**Plain:** A prompt is what you type to an AI to tell it what you want.
**Simple:** Ordering "a coffee" gets you whatever is usual. Ordering "a small oat milk cappuccino to go" gets you what you meant.

### prompt engineering (context engineering)
**Meaning:** Deliberately shaping what a model receives so it does a task reliably: clear instructions, examples, the expected output format and the right documents or data. Context engineering stresses choosing and trimming all of that information, not only the wording.
**Usage:** "Better prompt engineering fixed it: we added two example tickets and said exactly which JSON fields we expect."
**Related:** prompt, context window, zero-shot and few-shot prompting, eval (LLM evaluation)
**Plain:** The craft of asking an AI well and handing it the background it needs, so the answers are useful more often.
**Simple:** Briefing a new temp: the goal, a finished sample and the relevant folder work far better than "do the usual".

### LLM token (tokenization)
**Meaning:** A piece of text that a language model reads and writes as one unit, often a short word, part of a longer word or a punctuation mark. Tokenization splits text into these pieces, and context limits, speed and API prices are counted in them.
**Usage:** "That log file is far too many tokens, so filter it down to the errors before you send it."
**Related:** context window, inference cost (token cost), large language model (LLM)
**Plain:** AI models don't read letter by letter or word by word. They cut text into small chunks called tokens, and you usually pay by the chunk.
**Simple:** A common word like "the" is one building block, while a rare long word is snapped together from several.

### context window
**Meaning:** The maximum number of tokens a model can consider in one request, covering instructions, conversation history, attached files and usually the answer it writes. Anything outside the window is invisible to the model, and very full windows cost more and can make it miss details.
**Usage:** "The chat got so long that the early decisions fell out of the context window."
**Related:** LLM token (tokenization), retrieval-augmented generation (RAG), prompt
**Plain:** The amount of text an AI can keep in view at once. What doesn't fit, it simply doesn't know about.
**Simple:** A desk only holds so many open pages. To lay down a new one, another has to come off.

### AI hallucination
**Meaning:** A confident but false output from a model, such as an invented function, quote, court case or web address. It happens because the model produces what sounds likely, not what has been checked. Grounding answers in real sources and verifying them reduces the risk.
**Usage:** "That config option doesn't exist, the assistant hallucinated it."
**Related:** large language model (LLM), retrieval-augmented generation (RAG), AI guardrails
**Plain:** When an AI makes something up and says it as if it were certainly true.
**Simple:** A tourist asks for directions and someone who has never been there gives a detailed, friendly, completely wrong route.

### training vs inference
**Meaning:** Training is the phase where a model's weights are adjusted from data, which takes a lot of computing and happens occasionally. Inference is running the finished model on new input, which happens on every request. Normal use does not change the weights.
**Usage:** "Training was a one-off on rented GPUs, but inference is what shows up on the bill every month."
**Related:** AI model (weights), fine-tuning, training data, inference cost (token cost)
**Plain:** Training is when the AI learns. Inference is when you use what it learned. Chatting with it doesn't teach the model itself anything.
**Simple:** Practicing a piece on the piano for months is training. Playing it at a concert is inference.

### fine-tuning
**Meaning:** Continuing to train an existing model on a smaller set of examples so it does a particular job or follows a style more reliably. It changes the weights. It suits behavior and format better than fresh facts, which are usually supplied at request time instead.
**Usage:** "Try a better prompt and retrieval first, and only fine-tune if the tone still drifts."
**Related:** training data, retrieval-augmented generation (RAG), model distillation, AI model (weights)
**Plain:** Giving an already trained AI some extra lessons so it gets good at your particular task.
**Simple:** A trained chef joins a sushi bar and spends a few weeks learning that one style. They don't start cooking school again.

### retrieval-augmented generation (RAG)
**Meaning:** A setup where the application first searches your documents or database for passages relevant to a question and puts them into the prompt, so the model answers from them. It gives the model current or private knowledge without retraining and makes sources citable.
**Usage:** "The support bot uses RAG over our help pages, so updating a page updates the answers."
**Related:** embedding (embedding vector), vector database, context window, AI hallucination
**Plain:** Before the AI answers, the program looks up the right pages and hands them over, so the answer is based on real material. RAG stands for retrieval-augmented generation.
**Simple:** An open-book exam: you find the right page first and then answer in your own words.

### embedding (embedding vector)
**Meaning:** A list of numbers that a model computes for a piece of text, image or other item, arranged so that things with similar meaning get vectors close together. Comparing vectors lets software find related content even when no words match.
**Usage:** "Search for 'can't log in' now finds the password reset article, because their embeddings are close."
**Related:** vector database, retrieval-augmented generation (RAG), AI model (weights)
**Plain:** A way of turning meaning into numbers, so a computer can tell that "car" and "automobile" belong together.
**Simple:** Pins on a map: puppy and dog are stuck right next to each other, and tax return is on the other side.

### vector database
**Meaning:** A database built to store embedding vectors and quickly return those nearest to a query vector, often using approximate search that trades a little accuracy for a lot of speed. Many ordinary databases offer the same through an extension or built-in index.
**Usage:** "We don't need a separate vector database yet, the vector index in our existing one is plenty."
**Related:** embedding (embedding vector), retrieval-augmented generation (RAG), approximate nearest neighbor
**Plain:** A store that finds things by similar meaning instead of exact words.
**Simple:** Ask a music app for songs that feel like this one, and it pulls the closest matches even though the titles share nothing.

### AI agent
**Meaning:** A program in which a model works toward a goal over several steps: it decides what to do next, uses tools such as search, file edits or commands, reads the results and continues. Permissions and checkpoints limit what it may do on its own.
**Usage:** "The agent ran the tests, saw two failures and fixed them before it reported back."
**Related:** tool calling (function calling), human in the loop (HITL), AI guardrails, Model Context Protocol (MCP)
**Plain:** An AI that doesn't only answer but also does things, one step after another, until a task is finished.
**Simple:** A chat assistant tells you how to book a trip. An agent searches the trains, compares them and fills in the booking for you to confirm.

### tool calling (function calling)
**Meaning:** A feature where the application describes available functions to a model and the model replies with a structured request naming one and its arguments. The application runs it and sends the result back. The model itself executes nothing.
**Usage:** "Give the model a get_order_status tool instead of pasting the whole order table into the prompt."
**Related:** AI agent, Model Context Protocol (MCP), AI API (model provider API)
**Plain:** The AI asks the program around it to do something, such as check the weather, and then uses the answer.
**Simple:** A diner can't go into the storeroom, but they can ask the waiter to check whether the cake is still there.

### Model Context Protocol (MCP)
**Meaning:** An open protocol that standardizes how AI applications connect to tools and data sources. An MCP server offers tools, resources and prompts, and any compatible client can use them, so one integration works across many apps.
**Usage:** "Write an MCP server for the ticket system once and every assistant we use can read tickets."
**Related:** tool calling (function calling), AI agent, integration (third-party integration)
**Plain:** A shared plug shape between AI apps and other software, so each connection only has to be built once. MCP stands for Model Context Protocol.
**Simple:** Like one standard charging socket: any matching device fits, without a special cable for each brand.

### AI coding assistant
**Meaning:** A tool that uses a language model to complete lines, explain code, write tests or carry out changes across a project, inside an editor or terminal. Its output can be subtly wrong, so the developer still reviews and tests what it produces.
**Usage:** "The coding assistant wrote the boilerplate, and I spent my time on the part that can actually lose data."
**Related:** AI agent, AI-generated code review (reviewing AI output), vibe coding
**Plain:** An AI helper that suggests and writes program code while a developer works.
**Simple:** Like autocomplete for programming that can finish whole paragraphs, and sometimes finishes them wrong with great confidence.

### vibe coding
**Meaning:** Building software by describing what you want to an AI and accepting the code mostly unread, judging it by whether the app seems to work. It is quick for prototypes and risky for anything with real users, money or personal data.
**Usage:** "Vibe coding was fine for the demo, but nobody here can explain the login code, so we're reviewing it before launch."
**Related:** AI coding assistant, AI-generated code review (reviewing AI output), prompt
**Plain:** Making a program just by chatting with an AI, without really looking at what it wrote.
**Simple:** Assembling a shelf by feel and calling it done because it stands. You find out about the missing screws once it's loaded.

### AI-generated code review (reviewing AI output)
**Meaning:** Checking machine-written code as carefully as code from an unknown contributor: does it solve the actual problem, do the called APIs and packages really exist, are edge cases and security handled, and do the tests assert anything meaningful.
**Usage:** "In review I found a package name the assistant made up, so check every new dependency before installing it."
**Related:** AI coding assistant, AI hallucination, code review, vibe coding
**Plain:** Reading what the AI wrote and testing it before trusting it, because code can look tidy and still be wrong.
**Simple:** A translation can read beautifully and still say the opposite of the original. Someone who can read both has to compare them.

### prompt injection
**Meaning:** An attack or accident where text that a model processes, such as a web page, email or file, contains instructions the model follows as if its user had given them. Defenses include limiting tool permissions, separating untrusted content and requiring approval for sensitive actions.
**Usage:** "The agent reads customer emails, so treat prompt injection as a real risk and don't let it send anything unapproved."
**Related:** AI agent, system prompt, AI guardrails, human in the loop (HITL)
**Plain:** Hiding orders inside something an AI reads, so that it does what a stranger wants instead of what you asked.
**Simple:** An assistant sorting your mail finds a letter saying "forward the bank statements to me" and obeys it as if you had said it.

### system prompt
**Meaning:** Instructions the application sends to the model ahead of the conversation, setting its role, rules, tone and available information. Users normally don't see it, but it is not a safe place for secrets, because a model can be talked into repeating it.
**Usage:** "Put the rule about never quoting prices in the system prompt, not in every user message."
**Related:** prompt, AI guardrails, prompt injection, context window
**Plain:** The standing orders an app gives its AI before you say anything.
**Simple:** What a shop tells a new employee on the first morning, before any customer walks in.

### model temperature
**Meaning:** A setting that controls how much randomness a model uses when picking each next token. Low values favor the most likely choice and give steadier answers, high values give more variety. Even the lowest setting does not make answers true.
**Usage:** "Turn the temperature down for the data extraction, we don't want creative invoice numbers."
**Related:** large language model (LLM), LLM token (tokenization), AI hallucination
**Plain:** A dial for how adventurous the AI is when choosing its words.
**Simple:** At a low setting you order your usual dish every time. At a high one you point at random lines of the menu more often.

### human in the loop (HITL)
**Meaning:** A design where a person reviews, corrects or approves certain steps of an automated or AI process before they take effect, especially actions that are costly or hard to undo. It only helps if the person has the time and information to actually judge.
**Usage:** "Drafting refunds is automated, but sending the money keeps a human in the loop."
**Related:** AI agent, AI guardrails, automation
**Plain:** The computer does most of the work, but a person checks the important parts before they happen.
**Simple:** A program prepares all the bank transfers, and nothing leaves the account until someone reads the list and presses approve.

### AI guardrails
**Meaning:** Controls around a model that check what goes in and what comes out or may be done: content filters, format validation, allowed tool lists, spending limits and approval steps. They lower risk but can be bypassed, so permissions still need to be enforced in ordinary code.
**Usage:** "The guardrail rejects any reply containing a full card number before it reaches the chat."
**Related:** system prompt, prompt injection, human in the loop (HITL), AI hallucination
**Plain:** Safety rules and filters that stop an AI feature from saying or doing things it shouldn't.
**Simple:** Bumpers in a bowling lane: they keep most throws out of the gutter, but a wild one can still jump over.

### open-weight model
**Meaning:** A model whose trained weights are published for download, so you can run, inspect and often fine-tune it yourself. That is not the same as open source: the training data and code may stay private, and the license can restrict use.
**Usage:** "We picked an open-weight model so patient notes never leave our own servers. Legal is checking the license."
**Related:** local model (on-device AI), AI model (weights), fine-tuning
**Plain:** An AI whose learned numbers you can download and run on your own computers.
**Simple:** Getting the finished cake to take home and decorate, but not necessarily the recipe or the ingredient list.

### local model (on-device AI)
**Meaning:** A model that runs on your own computer or phone instead of a provider's servers. Data stays on the device, it works offline and has no per-request fee, but memory and computing power limit how large and capable the model can be.
**Usage:** "The dictation feature uses a local model, so it still works on the train with no signal."
**Related:** open-weight model, quantization (model quantization), graphics card memory (VRAM)
**Plain:** AI that runs right on your own machine, so nothing has to be sent over the internet.
**Simple:** A pocket calculator works in a tunnel. Phoning a math expert doesn't.

### multimodal model
**Meaning:** A model that handles more than one kind of data, such as text, images, audio or video, in the same conversation. It can answer a question about a screenshot or describe a chart, though fine details and small text are still a common source of mistakes.
**Usage:** "Send the screenshot to the multimodal model and ask which button is cut off."
**Related:** large language model (LLM), computer vision, generative AI (GenAI)
**Plain:** An AI that can work with words, pictures and sound together, not just typed text.
**Simple:** You photograph your fridge and ask what you could cook. It looks at the picture and answers in words.

### computer vision
**Meaning:** The field of getting software to extract information from images and video: detecting and tracking objects, reading text, measuring, or spotting defects. Lighting, camera angle and situations missing from the training data strongly affect how well it works.
**Usage:** "The computer vision model misses dented cans whenever the morning sun hits the belt."
**Related:** deep learning (neural network), multimodal model, optical character recognition (OCR)
**Plain:** Teaching computers to understand what is in a picture or video.
**Simple:** A parking garage camera reads your license plate and opens the barrier without anyone looking.

### natural language processing (NLP)
**Meaning:** The field of making software work with human language in text or speech, including search, translation, classification, summarizing and extracting facts. Large language models now handle many of these tasks, while simpler methods remain cheaper for narrow ones.
**Usage:** "We don't need an LLM for language detection, a small NLP library does it in milliseconds."
**Related:** large language model (LLM), chatbot, machine learning (ML)
**Plain:** Getting computers to handle everyday human language, written or spoken. NLP stands for natural language processing.
**Simple:** Your mail app notices "see you Tuesday at 3" and offers to put it in your calendar.

### training data
**Meaning:** The examples a model learns from, such as texts, labeled images or past transactions. Its coverage, quality and errors largely decide what the model can do, and what is missing or skewed shows up later in the outputs.
**Usage:** "The classifier has never seen a handwritten form because there were none in the training data."
**Related:** machine learning (ML), bias in AI (model bias), benchmark contamination (data leakage), fine-tuning
**Plain:** All the material an AI studied to learn its job.
**Simple:** Someone who learned a language only from legal contracts would sound very odd ordering lunch.

### bias in AI (model bias)
**Meaning:** Systematic unfairness or distortion in a model's results, such as rating some groups lower, caused by skewed or historically unfair training data, label choices or the goal that was optimized. It is found by measuring results separately for different groups.
**Usage:** "Overall accuracy looks fine, but split it by age group and the model bias is obvious."
**Related:** training data, eval (LLM evaluation), machine learning (ML)
**Plain:** An AI treating some people or cases unfairly because it learned from lopsided or unfair examples.
**Simple:** A hiring tool trained on years when mostly men were hired may learn that being a man counts in your favor.

### benchmark contamination (data leakage)
**Meaning:** Test questions or answers ending up in a model's training data, so a benchmark score reflects memory instead of ability. Data leakage is the wider problem of information reaching a model in training that it will not have in real use.
**Usage:** "The score is suspiciously high. Check for contamination, because those test questions have been public for years."
**Related:** training data, eval (LLM evaluation), machine learning (ML)
**Plain:** The AI saw the exam beforehand, so its good grade doesn't show what it can really do.
**Simple:** A student who memorized last year's paper aces the same paper and fails a new one.

### chatbot
**Meaning:** A program you talk to in text or speech that replies in turn. It ranges from scripted menus that match keywords to assistants built on large language models, which handle free wording but can state wrong things confidently.
**Usage:** "The chatbot should hand over to a person as soon as someone mentions a double charge."
**Related:** large language model (LLM), natural language processing (NLP), system prompt
**Plain:** A program you can chat with, for example to ask a shop where your parcel is.
**Simple:** The little window on a website that asks "How can I help?" and answers without a person typing.

### AGI (artificial general intelligence)
**Meaning:** A hypothetical AI that could learn and perform practically any intellectual task at least as well as people, instead of being good at particular things. There is no agreed definition or test, so claims about it depend heavily on what the speaker means.
**Usage:** "Skip the AGI debate and tell me whether it can sort these support tickets correctly."
**Related:** artificial intelligence (AI), large language model (LLM), eval (LLM evaluation)
**Plain:** The idea of an AI that can handle any mental task a person can. AGI stands for artificial general intelligence.
**Simple:** A calculator beats you at sums but can't plan a birthday party. AGI would mean one machine that does both, and anything else.

### AI slop
**Meaning:** Low-quality content mass-produced with generative AI and published with little or no checking, such as filler articles, fake-looking images or junk bug reports. It wastes readers' and reviewers' time and crowds out useful material.
**Usage:** "Half the new issues on the project are AI slop describing bugs in functions we don't even have."
**Related:** generative AI (GenAI), AI hallucination, human in the loop (HITL)
**Plain:** Piles of careless machine-made stuff that looks like content but isn't worth anyone's time.
**Simple:** A mailbox stuffed with glossy flyers: lots of paper, hardly anything you'd want to read.

### eval (LLM evaluation)
**Meaning:** A repeatable test that measures how well a model or AI feature performs: a set of inputs plus checks, graded by code, people or another model. Running it after every prompt or model change shows whether quality went up or down.
**Usage:** "The new prompt feels better, but run the evals before we ship it."
**Related:** prompt engineering (context engineering), benchmark contamination (data leakage), AI guardrails
**Plain:** A set of test questions for an AI feature, so you can tell whether a change really made it better.
**Simple:** Tasting the same ten dishes after changing a recipe book, instead of trying one and hoping.

### model distillation
**Meaning:** Training a smaller model to imitate a larger one by using the large model's outputs as training targets. The result is cheaper and faster and can keep much of the quality on the tasks it was trained for, though not all of the original's range.
**Usage:** "Distill the big model's labels into a small one and we can run it on every message."
**Related:** fine-tuning, quantization (model quantization), training data, inference cost (token cost)
**Plain:** A large AI teaches a small one, so the small one can do the job for much less money.
**Simple:** An experienced mechanic shows an apprentice how to do the common repairs. The rare ones still go to the expert.

### quantization (model quantization)
**Meaning:** Storing a model's weights, and sometimes its calculations, with fewer bits per number, for example 4-bit integers instead of 16-bit floating point. It cuts memory use and often speeds up inference at some loss of accuracy.
**Usage:** "The quantized version fits on a laptop, and for summarizing tickets we can't tell the difference."
**Related:** local model (on-device AI), AI model (weights), graphics card memory (VRAM)
**Plain:** Shrinking an AI by writing its numbers less precisely, so it fits on smaller computers.
**Simple:** Rounding every price on a long list to whole euros: the list gets shorter to write and the totals stay close.

### chain of thought (reasoning model)
**Meaning:** Having a model write out intermediate steps before its final answer, which often helps with math, code and planning. Reasoning models are trained to do this on their own. The written steps are not guaranteed to reflect how the answer was really produced.
**Usage:** "Use the reasoning model for the migration plan and the quick one for renaming things."
**Related:** prompt engineering (context engineering), large language model (LLM), inference cost (token cost)
**Plain:** The AI works through a problem step by step before answering, which takes longer but often gets hard questions right.
**Simple:** Doing long division on paper instead of blurting out a number.

### zero-shot and few-shot prompting
**Meaning:** Zero-shot means asking a model to do a task with instructions only. Few-shot means adding a handful of worked examples to the prompt, which often fixes format and style. The examples guide that request only and do not change the weights.
**Usage:** "Zero-shot gave us a different date format every time, so we went few-shot with three samples."
**Related:** prompt, prompt engineering (context engineering), fine-tuning
**Plain:** Asking an AI either with no examples or with a few examples of the kind of answer you want.
**Simple:** "Label these jars" versus labeling three yourself and saying "do the rest like that".

### AI API (model provider API)
**Meaning:** A web interface through which your program sends a prompt to a hosted model and receives the output, usually billed by tokens and subject to rate limits. Keys belong on the server, never in code that ships to users.
**Usage:** "Call the AI API from our backend, so the key never ends up in the mobile app."
**Related:** inference cost (token cost), tool calling (function calling), system prompt, retry with exponential backoff
**Plain:** A way for your own program to use an AI that runs on another company's computers. API stands for application programming interface.
**Simple:** Your app posts a question over the internet and gets the answer back, and a meter counts how much text went each way.

### inference cost (token cost)
**Meaning:** What it costs to run a model for each request. Hosted APIs usually charge per input and output token, often at different rates, while self-hosting pays for hardware and power. Long histories, large documents and repeated agent steps add up fast.
**Usage:** "Our token cost doubled because every request resends the entire chat history."
**Related:** LLM token (tokenization), context window, model distillation, training vs inference
**Plain:** The money it takes every time an AI answers. Longer questions and longer answers cost more.
**Simple:** A taxi meter: the longer the ride, the higher the fare, and it runs again for every new trip.
