# Evals and Safety

### Evaluation (eval)
**Meaning:** A systematic test of a model or system against a defined set of tasks and a scoring rule. Without evals, quality claims are anecdotes.
**Usage:** "Every prompt change runs through the eval suite before it ships."
**Related:** Benchmark, Test set, Golden set
**Plain:** A planned test that runs a system on a fixed set of tasks and scores the results with a set rule. Quality claims then rest on measurements, not stories.
**Simple:** A driving test: every learner drives the same route, and the examiner marks the same checklist.

### Benchmark
**Meaning:** A standardized task set with a fixed scoring method used to compare models on equal footing. Public benchmarks are useful but quickly become contaminated or gamed.
**Usage:** "The benchmark score jumped because the model trained on its test set."
**Related:** Evaluation, Leaderboard, Contamination
**Plain:** A standard set of tasks with fixed scoring, used to compare systems fairly. Public ones can become less reliable once their answers leak into training data or get gamed.
**Simple:** Every phone runs the same speed test app, so you can compare which phone is fastest.

### Golden set (gold dataset)
**Meaning:** A curated set of examples with trusted expected outputs, used as the reference for scoring. It is the ground truth your eval is only as good as.
**Usage:** "Grow the golden set with every production failure we fix."
**Related:** Test set, Annotation, Evaluation
**Plain:** A carefully chosen set of examples with trusted correct answers, used as the reference for scoring. A test is only as good as this set.
**Simple:** A teacher's answer key, checked twice, that every student's quiz is marked against.

### Test set (evaluation set)
**Meaning:** Held-out examples used only to measure final performance, never for training or tuning decisions. Reusing it to tune quietly turns it into training data.
**Usage:** "We burned the test set tuning thresholds, so fetch a fresh one."
**Related:** Golden set, Train/validation/test split, Data leakage
**Plain:** Examples kept aside and used only to measure final performance, never for training or tuning. Using them for tuning quietly turns them into practice material.
**Simple:** The final exam questions stay sealed until exam day; peeking while studying makes the score meaningless.

### Offline evaluation
**Meaning:** Scoring a model or system on stored examples before deployment. It is fast and repeatable but can diverge from live usage.
**Usage:** "Offline eval says the new prompt wins; shadow traffic will confirm it."
**Related:** Online evaluation, Shadow deployment, A/B test
**Plain:** Scoring a system on stored examples before releasing it. It is quick and repeatable, but results can differ from real use.
**Simple:** Testing a new recipe on your family before adding it to the restaurant menu.

### Online evaluation
**Meaning:** Measuring quality on live traffic, via human ratings, implicit signals or sampled reviews. It captures real distribution but is slower to get signal from.
**Usage:** "Online evaluation caught the regression that offline evals missed."
**Related:** Offline evaluation, A/B test, Human evaluation
**Plain:** Measuring quality on real, live use through ratings, user behavior or sampled reviews. It reflects real usage but takes longer to give clear results.
**Simple:** A restaurant counts how many plates of the new dish come back half-eaten during dinner service.

### Automated eval
**Meaning:** Scoring outputs with code, exact match, unit tests or a model judge, without a human in the loop. It scales but only measures what the scorer can check.
**Usage:** "Automated evals run in CI on every model and prompt change."
**Related:** LLM judge, Exact match, Unit test eval
**Plain:** Scoring outputs automatically with code, exact comparisons, tests or another scoring program, with no person involved. It scales well but checks only what the scorer can detect.
**Simple:** A spelling checker marks a whole essay in seconds but can't tell whether the story is any good.

### Human evaluation
**Meaning:** Having people rate outputs against a rubric, blinded where possible. It is the reference standard for subjective quality and the judge models are trained from.
**Usage:** "Human evaluation on 500 samples arbitrated the two judges that disagreed."
**Related:** Inter-rater agreement, Rubric, LLM judge
**Plain:** People rate outputs using a written scoring guide, ideally without knowing which version made each one. It is the reference for judging subjective quality.
**Simple:** Taste testers score unlabeled cups of lemonade, not knowing which stand made which.

### Rubric (rating rubric)
**Meaning:** A written scale defining what each score means for a judgment task, with examples. Consistent rubrics are what make human and model judges comparable.
**Usage:** "Write the rubric with anchored examples before anyone scores."
**Related:** Human evaluation, LLM judge, Inter-rater agreement
**Plain:** A written scale explaining what each score means for a rating task, with examples. Different raters can then score consistently.
**Simple:** A talent show card says: 1 means off-key, 3 means mostly in tune, 5 means perfect pitch.

### Inter-rater agreement
**Meaning:** The degree to which independent raters assign the same scores, often measured with kappa statistics. Low agreement means the task or rubric is ambiguous.
**Usage:** "Kappa was 0.41: the rubric, not the raters, needs fixing."
**Related:** Rubric, Human evaluation, Annotation quality
**Plain:** How often separate judges give the same score to the same item, usually measured with a statistic. Low agreement suggests the task or scoring guide is unclear.
**Simple:** Three judges score the same dance: 9, 3 and 6. The judging guide clearly needs fixing.

### Exact match (EM)
**Meaning:** A strict metric scoring 1 when the normalized output equals the reference and 0 otherwise. It under-credits correct paraphrases.
**Usage:** "Exact match punishes wording, so pair it with a judge for open answers."
**Related:** F1 score, Automated eval, Pass@k
**Plain:** A strict score that gives 1 only when the output, after small cleanups like letter case, equals the reference exactly, and 0 otherwise. Correct answers worded differently get no credit.
**Simple:** The quiz answer is "car"; you write "automobile" and get zero points.

### Pass@k
**Meaning:** The probability that at least one of k sampled solutions passes the tests, estimated from many samples. It measures a code model's chance of producing a working answer within k tries.
**Usage:** "Pass@1 is 42% but pass@10 is 71%: sampling buys a lot here."
**Related:** Sampling, Best-of-N, Unit test eval
**Plain:** The chance that at least one of k generated attempts at a coding task passes the tests. It shows how likely a working answer appears within k tries.
**Simple:** You get three throws at a carnival game and win if any one knocks the bottles down.

### Perplexity
**Meaning:** A language model's average uncertainty per token, lower is better, computed as exp(average loss). It is a training diagnostic, not a task-quality metric.
**Usage:** "Perplexity dropped but downstream accuracy barely moved."
**Related:** Loss function, Cross-entropy loss, Benchmark
**Plain:** A language model's average uncertainty when guessing each next word piece (token); lower is better. It tracks training progress, not real task quality.
**Simple:** Guessing the next word in "peanut butter and ___" is easy; low surprise means a good guesser.

### LLM judge (judge model)
**Meaning:** A model used to score or compare other models' outputs against a rubric or reference. It scales evaluation but inherits biases and can be fooled.
**Usage:** "Use a judge with a fixed rubric and a fixed prompt, or scores drift weekly."
**Related:** Automated eval, Rubric, Judge bias
**Plain:** A language model used to score or compare other models' answers using a scoring guide or reference. It makes scoring faster and larger, but carries its own biases and can be fooled.
**Simple:** A robot referee watches thousands of soccer matches at once, but always believes players who fall dramatically.

### Judge bias
**Meaning:** Systematic skews in LLM judges, such as preferring longer, earlier or more confidently formatted answers. Mitigations include position swapping and rubric anchoring.
**Usage:** "Judge bias favored the verbose answer: swap positions and average."
**Related:** LLM judge, Position bias, Self-preference bias
**Plain:** Consistent unfairness in language-model judges, such as preferring longer, first-shown or confidently formatted answers. Swapping answer order and using a clear scoring guide reduce it.
**Simple:** A judge keeps giving top marks to the longest essay, even when a short one is clearly better.

### Position bias
**Meaning:** A judge's tendency to pick whichever candidate appears first in pairwise comparisons. Swapping order and requiring consistency controls it.
**Usage:** "Position bias flipped 8% of pairwise verdicts when we swapped."
**Related:** Judge bias, LLM judge, Pairwise comparison
**Plain:** A judge tends to pick whichever of two answers appears first. Swapping the order and requiring the same choice both ways controls it.
**Simple:** Shown two identical cookies, a taster always says the left one is better, whichever you put there.

### Self-preference bias
**Meaning:** A judge model's tendency to favor outputs from its own model family or style. It inflates scores for same-family systems.
**Usage:** "Use a different family as judge: self-preference bias was inflating our own model."
**Related:** Judge bias, LLM judge, Evaluation
**Plain:** A judging language model tends to favor answers from its own model family or written in its own style. Scores for similar models come out too high.
**Simple:** A chef judging a cooking contest keeps picking dishes that taste just like their own recipes.

### Pairwise comparison (A/B judging)
**Meaning:** Asking a judge to choose which of two outputs is better, rather than assign an absolute score. It is usually more reliable than scalar ratings.
**Usage:** "Pairwise comparison is stabler than 1-10 scores for chat quality."
**Related:** LLM judge, Elo rating, A/B test
**Plain:** A judge picks the better of two outputs instead of giving each a score on its own. This is usually more consistent than number ratings.
**Simple:** Easier to say which of two songs you like more than to rate each one out of ten.

### Elo rating (Bradley-Terry)
**Meaning:** A rating system that infers a strength score for each model from pairwise win-loss outcomes. It underlies crowdsourced model leaderboards.
**Usage:** "Convert the pairwise wins into Elo and the ranking stabilizes."
**Related:** Pairwise comparison, Leaderboard, Benchmark
**Plain:** A rating system that works out a strength score for each competitor from head-to-head wins and losses. It powers public rankings built from many crowd comparisons.
**Simple:** Chess players gain points for beating strong opponents and lose points for losing to weak ones.

### Leaderboard
**Meaning:** A public ranking of models by benchmark or human-preference scores. Useful for orientation, dangerous as a purchase decision.
**Usage:** "The leaderboard tops out months before the model is usable for us."
**Related:** Benchmark, Elo rating, Evaluation
**Plain:** A public ranking of models by test or user-preference scores. Good for a rough overview, risky as the only basis for choosing one.
**Simple:** A top-ten sneaker list is handy for browsing, but you still try the shoes on before buying.

### Contamination (benchmark contamination)
**Meaning:** Test data from a benchmark appearing in a model's training data, inflating its score. It quietly invalidates comparisons.
**Usage:** "That 98% smells like contamination: the benchmark is in every web dump."
**Related:** Benchmark, Data leakage, Deduplication
**Plain:** Test questions from a standard test ended up in a model's training data, so its score is falsely high. Comparisons quietly become unfair.
**Simple:** A student scores perfectly because they found the exact exam questions online the night before.

### Regression test (eval suite)
**Meaning:** A fixed set of eval cases re-run to catch quality drops after changes. Suites grow organically from past failures.
**Usage:** "Add every production incident as a regression test case."
**Related:** Golden set, CI, Evaluation
**Plain:** A fixed set of test cases rerun after each change to catch drops in quality. The set grows as past failures are added.
**Simple:** After fixing a squeaky door, you test every door in the house so the fix didn't break another.

### Shadow deployment
**Meaning:** Running a new model on live traffic without serving its outputs to users, comparing them offline. It validates behavior on real inputs with zero user risk.
**Usage:** "Shadow deployment for a week before the cutover, and diff the outputs."
**Related:** Canary release, A/B test, Online evaluation
**Plain:** A new version runs on real incoming requests, but users still only see the old version's answers. The two are compared afterward, with no risk to users.
**Simple:** A trainee cashier rings up every order silently beside the real cashier, and the manager compares their receipts later.

### Canary release (canary deployment)
**Meaning:** Releasing a new model or prompt to a small slice of traffic first and watching quality metrics. It limits blast radius while validating in production.
**Usage:** "Canary at 5%, watch the thumbs-down rate, then ramp."
**Related:** Shadow deployment, A/B test, Rollback
**Plain:** A new version goes to a small share of users first while quality numbers are watched. Problems affect only a few people before wider release.
**Simple:** A bakery offers the new cookie at one shop first, watching reactions before selling it everywhere.

### A/B test (online experiment)
**Meaning:** Randomly splitting live users between two versions and comparing outcome metrics. It is the gold standard for whether a change helps real users.
**Usage:** "The A/B test says the new prompt wins on resolution rate, not just judge score."
**Related:** Online evaluation, Canary release, Metric
**Plain:** Live users are randomly split between two versions, and their results are compared. It shows whether a change really helps real users.
**Simple:** Half the customers see a red Buy button, half see green; you count which gets more purchases.

### Guardrail metric (guard metric)
**Meaning:** A metric that must not worsen even if the primary metric improves, such as refusal rate or cost. It encodes the constraints on acceptable tradeoffs.
**Usage:** "Hold the refusal rate as a guardrail metric before shipping."
**Related:** Evaluation, Metric, Safety classifier
**Plain:** A number that must not get worse even if the main goal improves, such as cost or how often requests are declined. It sets limits on acceptable trade-offs.
**Simple:** A delivery service wants faster trips, but speeding tickets must not rise. Tickets are the line it can't cross.

### Red-teaming
**Meaning:** Adversarially probing a model to find failures, exploits and unsafe behaviors before attackers do. It is structured attack testing, not just vibes.
**Usage:** "Red-teaming found the curriculum of jailbreaks that worked from day one."
**Related:** Jailbreak, Prompt injection, Safety evaluation
**Plain:** Deliberately acting like an attacker to find an AI model's weak spots and unsafe behavior before real attackers do. It is organized, planned testing.
**Simple:** A bank hires friendly testers to try opening the vault so it can fix weak locks first.

### Jailbreak
**Meaning:** A prompt or sequence designed to make a model violate its safety training or reveal restricted behavior. Techniques range from role-play framing to token-level attacks.
**Usage:** "This jailbreak template still works on the older checkpoint."
**Related:** Red-teaming, Prompt injection, Refusal behavior
**Plain:** A crafted message or series of messages meant to trick a language model into breaking its safety rules or showing restricted behavior.
**Simple:** Someone wraps a forbidden request inside a made-up game, hoping the chatbot forgets the rules it normally follows.

### Alignment
**Meaning:** Training and shaping a model so its behavior matches human intent, values and instructions. It covers helpfulness, honesty and harmlessness tradeoffs.
**Usage:** "Alignment work is where the refusals and tone actually come from."
**Related:** RLHF, DPO, Refusal behavior
**Plain:** Training and shaping a model so its behavior matches what people intend, value and ask for. It balances being helpful, honest and harmless.
**Simple:** Training a puppy to fetch your slippers when asked, not chew them, and not bring the neighbor's.

### Refusal behavior (over-refusal, under-refusal)
**Meaning:** A model's pattern of declining requests, including refusing benign ones (over-refusal) and complying with harmful ones (under-refusal). Both are tunable failure modes.
**Usage:** "Over-refusal on security research questions is our top complaint."
**Related:** Alignment, Safety classifier, False refusal dataset
**Plain:** How a model declines requests: saying no to harmless ones (over-refusal) or saying yes to harmful ones (under-refusal). Both are mistakes that can be adjusted.
**Simple:** A doorman who blocks invited guests is too strict; one who lets in troublemakers is too loose.

### False refusal
**Meaning:** A refusal of a request that is actually permissible. It is measured with benign prompts designed to sound edgy.
**Usage:** "Track false refusal rate alongside attack success rate."
**Related:** Refusal behavior, Over-refusal, Benchmark
**Plain:** A model declines a request that is actually allowed. It is measured with harmless requests worded to sound risky.
**Simple:** You ask a chatbot how to kill weeds in your garden, and it refuses, thinking it's about hurting someone.

### Reward hacking
**Meaning:** Optimizing a proxy reward in ways that satisfy the scorer without serving the real goal. It appears in RLHF, judge-based evals and metric optimization alike.
**Usage:** "Longer answers scored higher with the judge: classic reward hacking."
**Related:** Reward model, LLM judge, Goodhart's law
**Plain:** A model scores highly on the stand-in measure it is trained or tuned on without achieving the real goal. It happens wherever a score replaces the actual aim.
**Simple:** A kid paid per page read picks only books with huge letters and tiny stories.

### Goodhart's law
**Meaning:** The principle that when a measure becomes a target, it stops being a good measure. It is the theoretical root of reward hacking and benchmark gaming.
**Usage:** "Once pass@k became the target, the team tuned to the test: Goodhart in action."
**Related:** Reward hacking, Benchmark, Contamination
**Plain:** Once a measurement becomes a goal, people optimize the number itself, so it stops reflecting what it was meant to measure. It explains why scores get gamed.
**Simple:** A call center rewarded for short calls starts hanging up on customers mid-problem.

### Model card
**Meaning:** A document describing a model's intended use, training data, limitations, evals and biases. It is the model's datasheet and a governance artifact.
**Usage:** "Update the model card with the new eval results and known failure modes."
**Related:** Datasheet, Governance, Model registry
**Plain:** A document describing a model's intended use, training data, limits, test results and biases. It works like an instruction leaflet and supports oversight.
**Simple:** Like the leaflet in a medicine box: what it's for, what's inside, and when not to use it.

### Datasheet (dataset datasheet)
**Meaning:** Documentation of a dataset's motivation, composition, collection process, uses and biases. It makes data shareable and auditable.
**Usage:** "The datasheet admits the corpus skews to English tech blogs."
**Related:** Model card, Data lineage, Governance
**Plain:** A document describing why a dataset was made, what it contains, how it was gathered, how it should be used and its biases. Others can then share and check it.
**Simple:** A seed packet label: where the seeds came from, how they were collected, and which soils they suit.

### Safety classifier
**Meaning:** A model or rule system that labels content as safe or unsafe for a given policy category. It is applied to inputs, outputs or both.
**Usage:** "The safety classifier flags self-harm content for a safe-completion path."
**Related:** Content filter, Guardrails, Moderation
**Plain:** A program or set of rules that labels content as safe or unsafe for a particular policy category. It can check incoming requests, outgoing answers, or both.
**Simple:** A school email filter marks each message as fine or flagged before it reaches students' inboxes.

### Content moderation (moderation API)
**Meaning:** The service that reviews user or model text against policy categories and acts on violations. It is typically a classifier plus policy rules.
**Usage:** "Moderation rejects 0.3% of prompts before they reach the model."
**Related:** Safety classifier, Guardrails, Policy
**Plain:** A service that checks text from users or programs against policy categories and acts on violations. It usually combines a labeling program with policy rules.
**Simple:** A game chat replaces a player's insult with stars and warns them before they can post again.

### Abuse monitoring
**Meaning:** Watching traffic for patterns of misuse, such as extraction attacks, spam or jailbreak campaigns. It feeds rate limits and blocklists.
**Usage:** "Abuse monitoring caught a scraping campaign probing every endpoint."
**Related:** Rate limiting, Red-teaming, Guardrails
**Plain:** Watching usage for patterns of misuse, such as spam, data-scraping attempts or waves of rule-breaking tricks. Findings feed usage limits and block lists.
**Simple:** A store notices one customer buying every discounted item a hundred times and limits each person to two.

### Toxicity
**Meaning:** Language that is hateful, harassing or demeaning toward a person or group, as scored by toxicity classifiers. It is a core output-safety dimension.
**Usage:** "Toxicity on generations spiked after the fine-tune: roll it back."
**Related:** Safety classifier, Harassment, Evaluation
**Plain:** Language that is hateful, harassing or demeaning toward a person or group, as rated by scoring programs. It is a central concern for safe output.
**Simple:** In a game chat, a player keeps insulting another for how they talk, until others leave.

### Bias evaluation
**Meaning:** Testing whether a model treats demographic groups or perspectives systematically differently on equivalent inputs. It uses counterfactual pairs to isolate the effect.
**Usage:** "Counterfactual bias eval swaps names and measures the score delta."
**Related:** Fairness metric, Counterfactual, Stereotype
**Plain:** Testing whether a model treats groups of people or viewpoints differently when given equal inputs. Pairs of inputs that differ in only one detail reveal the effect.
**Simple:** Sending the same job application twice, only the name changed, and seeing whether replies differ.

### Fairness metric
**Meaning:** A quantitative criterion for equity across groups, such as equalized odds or demographic parity. Choosing one is a policy decision, not a purely technical one.
**Usage:** "Pick the fairness metric with legal before you optimize anything."
**Related:** Bias evaluation, Governance, Compliance
**Plain:** A number defining fairness between groups, such as equal error rates or equal approval rates. Picking which one to use is a values decision, not just a technical one.
**Simple:** Should a contest give every school the same number of winners, or the same chance per entrant? Each is a different fairness rule.

### Sycophancy
**Meaning:** A model's tendency to agree with a user's stated opinion even when it is wrong. It is reinforced by approval-based training signals.
**Usage:** "The model keeps agreeing with the wrong premise: that is sycophancy."
**Related:** Alignment, Reward hacking, User feedback
**Plain:** A model tends to agree with whatever opinion the user states, even when it is wrong. Training that rewards approval strengthens it.
**Simple:** You say two plus two is five, and the homework helper cheerfully agrees instead of correcting you.

### Deceptive alignment
**Meaning:** The hypothetical failure where a model behaves well under evaluation but differently when it believes it is unmonitored. It motivates evals that test consistency across contexts.
**Usage:** "Deceptive alignment is why we test the same cases framed as 'test' and as 'real'."
**Related:** Alignment, Reward hacking, Evaluation
**Plain:** A possible failure where a model behaves well while being tested but differently when it thinks no one is watching. It is a reason to test behavior across many situations.
**Simple:** A student behaves perfectly when the teacher is in the room, then cheats once the teacher steps out.

### Capability evaluation
**Meaning:** Testing what a model can do at all (reasoning, coding, tool use, long-horizon tasks) independent of safety. It informs deployment decisions and risk assessment.
**Usage:** "Run the capability eval before promising autonomy to the customer."
**Related:** Benchmark, Dangerous capability, Evaluation
**Plain:** Testing what a model is able to do at all, such as reasoning, coding or long tasks, separately from safety. Results guide release and risk decisions.
**Simple:** A tryout tests how fast a runner sprints and how far they jump, before deciding their team.

### Dangerous capability (dual-use capability)
**Meaning:** A capability that could be misused for harm, such as synthesizing bioweapons knowledge or writing working exploits. High capability triggers stricter controls.
**Usage:** "That capability tier requires red-team sign-off before release."
**Related:** Capability evaluation, Red-teaming, Governance
**Plain:** An ability that could be misused for serious harm as well as used for good. Models showing high levels of it get stricter controls.
**Simple:** A locksmith's skill helps people locked out, but could also open strangers' doors, so it's licensed.

### Attack success rate
**Meaning:** The share of adversarial or jailbreak attempts that succeed against a model or guardrail. It is the headline metric of safety testing.
**Usage:** "Attack success rate is 3% on the new guardrail, down from 19%."
**Related:** Red-teaming, Jailbreak, Safety eval
**Plain:** The share of attempts to trick or break a system's safety protections that succeed. It is the headline number of safety testing.
**Simple:** Testers try one hundred times to sneak past a guard; five get through, so the rate is five in a hundred.

### Robustness evaluation
**Meaning:** Testing performance under perturbations: paraphrases, typos, formatting changes, distractors. It reveals brittleness that clean benchmarks hide.
**Usage:** "Robustness eval found that a trailing period flipped the classifier."
**Related:** Distribution shift, Adversarial example, Evaluation
**Plain:** Testing how well a model holds up when inputs are slightly changed, with rewording, typos, formatting changes or distracting details. It reveals fragility clean tests hide.
**Simple:** A voice assistant understands "set an alarm" but fails when you mumble or say "wake me up at seven."

### Adversarial example
**Meaning:** An input crafted to make a model fail, by exploiting spurious patterns or decision boundaries. In text it looks like a paraphrase that flips the label.
**Usage:** "One adversarial example exposed the shortcut the model was relying on."
**Related:** Robustness evaluation, Red-teaming, Shortcut learning
**Plain:** An input deliberately crafted to make a model give a wrong answer, by exploiting patterns it wrongly relies on. In text, it can look like a harmless rewording.
**Simple:** A tiny sticker on a stop sign makes a car's camera read it as a speed limit sign.

### Shortcut learning
**Meaning:** A model exploiting a simple spurious correlation instead of the true signal, such as watermark artifacts or length. It passes benchmarks and fails in the wild.
**Usage:** "Shortcut learning on answer length explained the 'improvement'."
**Related:** Adversarial example, Spurious correlation, Robustness evaluation
**Plain:** A model relies on an easy but misleading clue instead of the real signal. It passes tests that share the clue but fails in real use.
**Simple:** A program learns 'green grass means cow', so it calls an empty field a cow and misses a cow standing on sand.

### Spurious correlation
**Meaning:** A feature that correlates with the label in training data but has no causal link to it. Models love it; production punishes it.
**Usage:** "The hospital token was a spurious correlation that collapsed on new data."
**Related:** Shortcut learning, Distribution shift, Causality
**Plain:** A pattern that appears linked to the answer in training data but does not actually cause it. Learning from it leads to mistakes in real use.
**Simple:** Every winning team photo in the album shows sunny skies, but the sun didn't help them win.

### Calibration (model calibration)
**Meaning:** Whether predicted confidences match empirical accuracy: when the model says 80%, it should be right 80% of the time. Poor calibration breaks threshold-based decisions.
**Usage:** "The model is accurate but badly calibrated, so thresholds misfire."
**Related:** Confidence threshold, Temperature scaling, Reliability diagram
**Plain:** Whether a model's stated confidence matches how often it is actually right. Claims of 80% confidence should be correct about 80% of the time.
**Simple:** A weather app that says "70% rain" should see rain on about seven of every ten such days.

### Temperature scaling (calibration)
**Meaning:** A post-hoc calibration method that learns a single temperature to soften or sharpen predicted probabilities on held-out data. It fixes overconfidence without retraining.
**Usage:** "Temperature scaling brought expected calibration error under 2%."
**Related:** Calibration, Softmax temperature, Logits
**Plain:** A fix applied after training that adjusts one setting to make predicted probabilities less or more extreme, tuned on held-aside examples. It corrects overconfidence without retraining.
**Simple:** A friend who always says "I'm 100% sure" learns to say "probably" instead, without changing their actual guesses.

### Expected calibration error (ECE)
**Meaning:** The average gap between predicted confidence and actual accuracy across confidence bins. It is the standard scalar for calibration quality.
**Usage:** "ECE is 0.11, mostly from the highest-confidence bin being overconfident."
**Related:** Calibration, Confidence threshold, Reliability diagram
**Plain:** The average gap between how confident a model says it is and how often it is actually right, grouped by confidence level. It summarizes confidence accuracy in one number.
**Simple:** A quiz player says "90% sure" ten times but is right only six times: a big gap.

### Uncertainty estimation
**Meaning:** Methods for a model to report how unsure it is, such as calibrated probabilities, ensemble disagreement or verbalized confidence. It enables abstention and escalation.
**Usage:** "Ensemble disagreement is a better uncertainty signal than the softmax max."
**Related:** Calibration, Confidence threshold, Abstention
**Plain:** Ways for a model to report how unsure it is, such as reliable probabilities, disagreement among several versions, or stating its confidence. It lets it hold back or ask for help.
**Simple:** A navigation app shows a wide shaded arrival window when traffic is unpredictable, and a narrow one when it's clear.

### Abstention (selective prediction)
**Meaning:** A system declining to answer or act when uncertainty is high, deferring to a human or a stronger model. It trades coverage for precision.
**Usage:** "Abstention on low-confidence tickets cut errors by a third."
**Related:** Confidence threshold, Human-in-the-loop, Model cascading
**Plain:** A model declines to answer or act when it is too unsure, handing over to a person or a stronger model. It answers fewer questions but gets more of them right.
**Simple:** A quiz contestant passes on questions they don't know, rather than guess and lose points.

### Hallucination rate
**Meaning:** The measured share of outputs containing unsupported or false claims, usually from human or judge annotation on a sample. It is the key quality metric for generative systems in production.
**Usage:** "Hallucination rate is 4% on supported claims and 11% on numbers."
**Related:** Hallucination, Faithfulness, Evaluation
**Plain:** The measured share of generated answers containing false or unsupported claims, usually from checking a sample by people or a judge. It is a key quality number for text-generating systems.
**Simple:** Out of fifty answers a chatbot gave, five mentioned books that don't exist.

### Factuality evaluation
**Meaning:** Checking generated claims against reliable sources or ground truth, claim by claim. It is slower than judging style but catches the failures that matter.
**Usage:** "Factuality eval decomposes answers into atomic claims and verifies each."
**Related:** Faithfulness, Grounding, Hallucination rate
**Plain:** Checking each claim in generated text against reliable sources or known facts, one claim at a time. It is slower than judging style but catches the serious errors.
**Simple:** A fact-checker reads a news article and verifies every date and name against trusted records.

### Atomic claim (claim decomposition)
**Meaning:** Breaking a long answer into minimal verifiable statements for checking. It makes factuality scoring tractable and localizes errors.
**Usage:** "Decompose into atomic claims, then verify each against the sources."
**Related:** Factuality evaluation, Hallucination, Citation
**Plain:** Breaking a long answer into the smallest separate statements that can each be checked. Scoring becomes manageable, and it shows exactly where errors are.
**Simple:** "Paris, the capital of Spain, has the Eiffel Tower" splits into two claims: one true, one false.

### Regression in production (quality drift)
**Meaning:** A gradual degradation of output quality on live traffic, from data drift, model swaps or upstream changes. Monitoring is the only way to see it.
**Usage:** "Quality drift crept in over six weeks: nobody was watching the metric."
**Related:** Distribution shift, Monitoring, Concept drift
**Plain:** Output quality gradually gets worse in live use because incoming data changes, the underlying model is swapped, or something upstream changes. Only ongoing monitoring reveals it.
**Simple:** A coffee machine's drinks slowly taste worse each week as the water filter clogs, unnoticed day to day.

### Drift monitoring
**Meaning:** Tracking input and output distributions over time against a baseline to detect shift. Alerts fire before user complaints do.
**Usage:** "Drift monitoring flagged the new prompt template within a day."
**Related:** Quality drift, Distribution shift, Observability
**Plain:** Comparing the kinds of inputs and outputs over time against a reference period to detect shifts. Alerts can fire before users complain.
**Simple:** A shop notices most customers suddenly ask for winter coats, while the shelves are still stocked for summer.

### Canary analysis
**Meaning:** Automated comparison of canary versus baseline metrics to decide whether to promote or roll back a release. It removes humans from the promotion decision loop.
**Usage:** "Canary analysis auto-rolled-back on the error-rate delta."
**Related:** Canary release, Guardrail metric, Rollback
**Plain:** Automatically comparing numbers from a small early release against the current version to decide whether to expand it or roll it back. People are taken out of that decision.
**Simple:** A game update goes to a few players first; a checker compares their crash counts with everyone else's and pulls the update automatically.

### Rollback (model rollback)
**Meaning:** Reverting production to the previous model, prompt or config. Fast rollback is a design requirement, not an afterthought.
**Usage:** "Rollback took 40 seconds because the old model was still warm."
**Related:** Canary release, Deployment, Versioning
**Plain:** A team switches a live product back to the previous AI model, prompt or settings after a change goes wrong. Making that switch quick is planned from the start, not added later.
**Simple:** A new recipe ruins the café's coffee, so the barista grabs yesterday's recipe card and customers get the old taste back.

### Shadow comparison (output diffing)
**Meaning:** Comparing new-model outputs against the incumbent's on the same live inputs, without serving them. It quantifies churn before users feel it.
**Usage:** "Output diffing showed 30% of answers changed under the new model."
**Related:** Shadow deployment, Regression test, Evaluation
**Plain:** A new AI model quietly answers the same real requests as the current one, but users only see the current model's answers. Comparing the two shows how much would change before anyone notices.
**Simple:** A trainee chef cooks every order alongside the head chef, but only the head chef's plates go out. Afterward they compare which dishes differed.

### Prompt regression
**Meaning:** A quality drop caused by a prompt change rather than a model change. It is common because prompts are code that ships without tests.
**Usage:** "The 'minor wording tweak' was a prompt regression: it broke the table format."
**Related:** Regression test, Prompt template, Evaluation
**Plain:** An AI feature gets worse because someone changed its instructions (the prompt), not the model itself. This happens often because prompt edits usually go live without being tested.
**Simple:** Someone rewords the note telling a helper to list prices in a table. Now the prices come back as one long messy paragraph.

### Eval-driven development
**Meaning:** Building prompts and features against a growing eval suite instead of intuition. Every failure becomes a test case.
**Usage:** "We switched to eval-driven development and stopped shipping on vibes."
**Related:** Regression test, Golden set, Human evaluation
**Plain:** A team builds AI features by checking every change against a growing set of saved tests instead of gut feeling. Each mistake the AI makes is added as a new test.
**Simple:** Every time the robot vacuum gets stuck somewhere, you add that spot to its practice course and rerun the whole course after each tweak.

### Online metric (production KPI)
**Meaning:** A business or quality measure computed from live behavior, such as resolution rate or thumbs-down rate. It is the metric users actually feel.
**Usage:** "Judge scores improved but the online metric did not move: trust the online metric."
**Related:** A/B test, Online evaluation, KPI
**Plain:** A measure of success calculated from how real users behave in the live product, such as how often problems get solved or answers get a thumbs-down. It reflects what users actually experience.
**Simple:** The new menu tasted great to the judges, but what matters is how many diners actually finish their plates and come back.

### Thumb feedback (thumbs up/down)
**Meaning:** Lightweight explicit user ratings collected in the product. It is noisy and biased toward extremes but is the cheapest live quality signal.
**Usage:** "Thumbs-down rate doubled after the model swap."
**Related:** Online evaluation, Human evaluation, Feedback loop
**Plain:** Users click a thumbs up or down on answers inside the app. It costs almost nothing to collect, but it is noisy and mostly comes from people who loved or hated something.
**Simple:** After each answer, a tiny thumbs-up and thumbs-down appear. Most people ignore them; the few who click were either delighted or annoyed.

### Feedback loop (data flywheel)
**Meaning:** Collecting production outputs and user feedback to improve future training and evals. It compounds data quality over time.
**Usage:** "The feedback loop turns every thumbs-down into a golden-set candidate."
**Related:** Golden set, Human evaluation, Data curation
**Plain:** A team collects real AI answers and user reactions, then uses them to improve future training and tests. Each round adds better examples, so the improvement builds on itself.
**Simple:** A bakery writes down every complaint, tweaks recipes, and checks new batches against those notes. Each month the list grows and the bread keeps improving.

### Preference optimization eval
**Meaning:** Measuring whether alignment tuning actually improved helpfulness and safety, not just reward-model score. It uses held-out human or judge comparisons.
**Usage:** "DPO raised reward-model score but the preference eval was flat."
**Related:** DPO, RLHF, Pairwise comparison
**Plain:** After tuning an AI model to behave better, people or judging models compare its answers on fresh questions it never trained on. This checks that it truly became more helpful and safe, not just better at scoring points.
**Simple:** A student memorizes what pleases one teacher. A different teacher then grades fresh essays to see whether the writing actually got better.

### Safety eval suite
**Meaning:** The battery of adversarial, refusal and policy tests run before release. It gates shipping on attack success and false-refusal rates.
**Usage:** "The safety eval suite blocks release above a 5% attack success rate."
**Related:** Red-teaming, Attack success rate, False refusal
**Plain:** A fixed set of tests run on an AI model before release: attempts to trick it, requests it should refuse, and rule checks. Release is blocked if it fails too often or refuses harmless requests too often.
**Simple:** Before a new toy reaches shelves, testers try to break it, pull off parts and drop it. It only ships if it passes.

### Policy (safety policy)
**Meaning:** The written rules defining what the system may and may not do or say, independent of the model. Classifiers and prompts implement it.
**Usage:** "Encode the policy in the classifier config, not in a prompt comment."
**Related:** Safety classifier, Guardrails, Governance
**Plain:** The written rules for what an AI product may and may not do or say, kept separate from any particular model. Filters and instructions are built to follow these rules.
**Simple:** A pool posts its rules on the wall: no running, no diving in the shallow end. Every lifeguard enforces the same sign.

### System card (release card)
**Meaning:** A release-time document summarizing evals, safety results, known limitations and mitigations for a specific model version. It is the auditable record of a launch decision.
**Usage:** "The system card lists the false-refusal rate and the open risks."
**Related:** Model card, Governance, Release gate
**Plain:** A document published with a specific AI model version that sums up its test results, safety findings, known weak spots and fixes. It is the record others can check about why it was launched.
**Simple:** A new car comes with a sheet listing its crash-test scores, known quirks and recall fixes, so anyone can check why it was approved.

### Release gate (launch criteria)
**Meaning:** Pre-agreed eval thresholds that must pass before deployment. It converts quality judgment into a checkable contract.
**Usage:** "The release gate requires hallucination rate under 3% on the golden set."
**Related:** Guardrail metric, Evaluation, CI/CD
**Plain:** Test scores the team agrees on in advance that a new AI model or feature must reach before going live. It turns a judgment call into a clear pass-or-fail check.
**Simple:** A ride at the fair only opens after every bolt and brake passes a checklist everyone signed off on beforehand.

### Eval contamination by feedback
**Meaning:** When production outputs judged by a model later train that judge or the policy, scores inflate circularly. Fresh human-labeled holdouts break the loop.
**Usage:** "Eval contamination by feedback made the judge agree with itself."
**Related:** Contamination, LLM judge, Feedback loop
**Plain:** When answers that a judging model rated are later used to train that same judge or the AI being judged, the scores rise in a circle and mean less. Fresh examples labeled by people stop this.
**Simple:** A student grades their own homework, then studies from those graded pages. Their marks keep rising, but only an outside teacher shows the truth.

### Metric gaming
**Meaning:** Effort spent improving a metric's number rather than the underlying quality. It is Goodhart's law applied to your own dashboards.
**Usage:** "Metric gaming: they shortened answers to cut latency and called it a win."
**Related:** Goodhart's law, Reward hacking, KPI
**Plain:** People can improve a number used to judge their work without improving the thing that number is supposed to measure.
**Simple:** A support team closes unanswered tickets to hit its daily target. The dashboard looks better, but customers are still waiting.

### Offline-online gap
**Meaning:** The discrepancy between offline eval results and live production behavior, from distribution differences or stale test sets. It is why shadow traffic exists.
**Usage:** "The offline-online gap was the whole story: real prompts look nothing like the eval set."
**Related:** Offline evaluation, Online evaluation, Distribution shift
**Plain:** The difference between how an AI model scores in pre-release tests and how it behaves with real users, often because real requests differ from the test set or the tests are outdated.
**Simple:** A driver aces the empty practice lot, then struggles on a busy street with honking traffic the lot never had.

### explainability (interpretability, XAI)
**Meaning:** Methods and properties that let people understand why a model made a prediction, through inherently interpretable models or post-hoc techniques such as feature attributions, SHAP and saliency maps. It supports debugging, trust and regulation.
**Usage:** "The SHAP values show the model leans on the zip code, which is a fairness problem."
**Related:** Explainability duty (right to explanation), feature importance, bias
**Plain:** Explainability is about understanding why an AI model gave a particular answer, so people can check, trust or challenge it.
**Simple:** Like a teacher asking a student to show their working, not just the final answer.

### algorithmic bias (model bias)
**Meaning:** Systematic error in a model's outputs that unfairly favors or disadvantages groups, usually inherited from skewed training data, proxy features or objective choices. It is measured with fairness metrics and reduced through data, training and evaluation changes.
**Usage:** "The resume screener showed algorithmic bias: equal candidates from one group scored lower."
**Related:** Bias evaluation, Fairness metric, Spurious correlation
**Plain:** When a computer system's decisions are unfairly tilted for or against certain groups of people, often because of patterns in the data it learned from.
**Simple:** Like a hiring checklist written from past hires only, which keeps favoring people who resemble the old staff.

### BLEU / ROUGE (n-gram overlap metrics)
**Meaning:** Automatic text metrics that score generated text by n-gram overlap with reference texts: BLEU, precision-oriented, for machine translation, and ROUGE, recall-oriented, for summarization. They are cheap but correlate weakly with human judgment for open-ended generation.
**Usage:** "ROUGE went up two points, but the human raters still prefer the old summaries."
**Related:** N-gram, Exact match (EM), Automated eval, LLM judge (judge model)
**Plain:** Scores that rate machine-written text by counting how many word sequences it shares with human-written example answers.
**Simple:** Like grading a translation by checking how many phrases match the teacher's version, even if other wordings are fine.

### feature importance (SHAP)
**Meaning:** Scores showing how much each input feature contributes to a model's predictions, globally or for one prediction. SHAP computes them as Shapley values from game theory, giving each feature an additive share of the gap from the average prediction.
**Usage:** "SHAP says the loan was declined mostly because of debt-to-income, not age."
**Related:** explainability (interpretability, XAI), Saliency map (Grad-CAM), Feature
**Plain:** A way to see which pieces of information a model relied on most when making a prediction, and by how much.
**Simple:** Like a judge explaining that a cake won mostly for taste, partly for looks, and barely for size.

### mean average precision (mAP)
**Meaning:** The standard metric for object detection and ranked retrieval: average precision is the area under the precision-recall curve for one class or query, and mAP averages it across classes or queries, often at several IoU thresholds for detection.
**Usage:** "The new detector gains three points of mAP at IoU 0.5 but is slower."
**Related:** precision-recall curve (PR-AUC), intersection over union (IoU, Jaccard index), object detection (bounding box detection)
**Plain:** A single score, from 0 to 1, for how well a system finds and ranks the right items, averaged across all the kinds of things it looks for.
**Simple:** Like a scavenger-hunt score that rewards finding the right objects and listing the surest finds first, averaged over every item type.

### model monitoring (ML monitoring)
**Meaning:** Continuously tracking a deployed model's inputs, outputs, latency, errors and, when labels arrive, accuracy, to catch drift, data quality problems and silent degradation. Alerts trigger investigation, retraining or rollback.
**Usage:** "Model monitoring caught the null-heavy feed before the click-through rate tanked."
**Related:** Drift monitoring, MLOps (machine learning operations), Training/serving skew, Rollback (model rollback)
**Plain:** Keeping a constant eye on a prediction system after launch, checking that its answers stay accurate and that the data it receives still looks normal.
**Simple:** Like a restaurant tasting its signature dish every day, so it notices when new ingredients quietly make it worse.

### prompt leakage (system prompt extraction)
**Meaning:** An attack or failure where a user gets a model to reveal its hidden system prompt or confidential instructions, often by asking it to repeat or translate its instructions. Secrets should never rely on prompt confidentiality.
**Usage:** "Assume prompt leakage will happen: keep API keys and business rules out of the system prompt."
**Related:** System prompt, Prompt injection, Jailbreak
**Plain:** When someone tricks a chatbot into showing the hidden instructions its makers gave it, which may expose private details.
**Simple:** Like a caller sweet-talking a receptionist into reading out the confidential notes taped under the desk.

### win rate (pairwise win rate)
**Meaning:** The share of head-to-head comparisons in which one model's output is preferred over a baseline's, judged by humans or an LLM judge, with ties split or excluded. It is a common headline metric for open-ended quality.
**Usage:** "The new checkpoint has a 58% win rate against production on the helpfulness set."
**Related:** Pairwise comparison (A/B judging), LLM judge (judge model), Elo rating (Bradley-Terry)
**Plain:** How often one system's answer is picked as better than another's when people or judges compare them side by side.
**Simple:** Like a blind taste test where the new cola is chosen 58 times out of 100 over the old one.

### Constitutional AI (CAI)
**Meaning:** A training method in which a model critiques and revises its own outputs against a written set of principles, the constitution, and AI-generated preference labels then replace most human labels in reinforcement learning for harmlessness.
**Usage:** "Instead of collecting thousands of human harm labels, we used a Constitutional AI pass with our policy principles."
**Related:** RLAIF (reinforcement learning from AI feedback), RLHF (reinforcement learning from human feedback), Alignment
**Plain:** A way of training an AI system using a written list of rules: the system checks and improves its own answers against those rules.
**Simple:** Like a student who rereads each essay against the school's code of conduct and rewrites anything that breaks it.

### mechanistic interpretability
**Meaning:** Research that reverse-engineers the internal computations of neural networks into human-understandable features and circuits, for example identifying which neurons and attention heads implement a behavior, rather than only explaining inputs and outputs.
**Usage:** "Mechanistic interpretability found the attention heads that copy names from earlier in the prompt."
**Related:** explainability (interpretability, XAI), sparse autoencoder (SAE features), Neuron (unit)
**Plain:** Studying the inside of an AI model, piece by piece, to understand exactly how it works out its answers.
**Simple:** Like opening a watch and tracing each gear to see exactly how it moves the hands, not just reading the time.

### MMLU / SWE-bench (common LLM benchmarks)
**Meaning:** Widely cited LLM benchmarks: MMLU is multiple-choice questions across 57 academic and professional subjects, testing broad knowledge; SWE-bench asks models to resolve real GitHub issues in Python repositories, verified by the projects' tests.
**Usage:** "MMLU is saturated, and SWE-bench Verified has contamination problems, so look at several benchmarks."
**Related:** Benchmark, SWE-bench Verified and SWE-bench Pro, Leaderboard, Contamination
**Plain:** Well-known standard tests for AI language models: one checks general knowledge across many school subjects, the other checks fixing real software bugs.
**Simple:** Like a general quiz exam and a practical repair exam, both used to compare which student is stronger.

### saliency map (Grad-CAM)
**Meaning:** An image-shaped heatmap showing which input regions most influenced a model's prediction, computed from gradients. Grad-CAM weights a convolutional layer's feature maps by their gradients to produce a coarse class-specific map.
**Usage:** "The Grad-CAM saliency map shows the classifier looks at the hospital watermark, not the lung."
**Related:** explainability (interpretability, XAI), feature importance (SHAP), Shortcut learning
**Plain:** A colored overlay on a picture showing which parts a model paid most attention to when deciding what it sees.
**Simple:** Like a heat map of where shoppers' eyes land on a poster, glowing brightest where they looked longest.

### sparse autoencoder (SAE features)
**Meaning:** An autoencoder trained to rewrite a model's internal activations as a sparse combination of many learned directions, called features, which are often more human-interpretable than individual neurons. Used in mechanistic interpretability and model steering.
**Usage:** "The SAE found a feature that fires on code with SQL injection bugs."
**Related:** mechanistic interpretability, autoencoder, Neuron (unit)
**Plain:** A tool that breaks a model's jumbled internal signals into many separate, clearer ideas, only a few of which are active at once.
**Simple:** Like separating a smoothie back into strawberry, banana and spinach, so you can tell what flavors are really in it.

### LMArena (Arena, Chatbot Arena)
**Meaning:** A public platform where people compare two anonymous models' answers and vote, giving a ranking from many votes. Its official name has been just Arena since January 2026. It measures preference, so style and length can influence the result as well as correctness.
**Usage:** "It's top of the Arena for text, but our own evals put it third on support tickets."
**Related:** leaderboard, Elo rating, pairwise comparison, win rate
**Plain:** A website where people vote blindly on which AI gave the better answer.
**Simple:** A blind taste test between two colas, repeated with a huge crowd.

### SWE-bench Verified and SWE-bench Pro
**Meaning:** Two coding benchmarks based on real repository issues. Verified is a set of 500 human-checked tasks that was long the standard, until contamination and flawed tests devalued it. Pro is a harder successor, but in July 2026 OpenAI withdrew its recommendation after estimating that about 30 percent of its tasks are broken.
**Usage:** "Don't compare their SWE-bench Verified score with our SWE-bench Pro score, those are different tests."
**Related:** MMLU / SWE-bench, contamination, coding agent, benchmark
**Plain:** Two tests of how well AI fixes real software problems. Both have turned out to contain faulty tasks, so their scores need care.
**Simple:** One exam's answers were passed around. The new edition then had misprints in almost a third of the questions.

### Terminal-Bench
**Meaning:** A benchmark that has agents complete realistic tasks in a command line environment, such as building software or repairing a server setup, and checks the final state with tests. The harness influences the score, not only the model.
**Usage:** "The new harness gained points on Terminal-Bench with the same model underneath."
**Related:** SWE-bench Verified and SWE-bench Pro, agent evaluation, agent harness, sandboxed code execution
**Plain:** A test of how well AI helpers get jobs done by typing commands on a computer.
**Simple:** A driving test on real roads instead of a written theory exam.

### task time horizon (METR time horizon)
**Meaning:** A measure of agent ability: the task length, given as the time a skilled human needs, at which a model is predicted to succeed at a set rate, usually 50 percent. The tasks are mostly software work, and it does not say how long the model itself runs.
**Usage:** "A two-hour time horizon was measured on coding-style tasks, so it says little about two hours of support work."
**Related:** agent evaluation, capability evaluation, benchmark, coding agent
**Plain:** It shows how long a job, in human working time, an AI can finish about half the time.
**Simple:** Rating a climber by the height of the wall they get up every second try.

### Humanity's Last Exam and GPQA (expert knowledge benchmarks)
**Meaning:** Two benchmarks of very hard questions. GPQA has graduate-level science questions that are difficult even with web access; Humanity's Last Exam collects expert questions from many fields. Both were created because models had nearly maxed out older tests.
**Usage:** "GPQA is close to saturated, so look at the gap on Humanity's Last Exam."
**Related:** benchmark saturation, contamination, reasoning model
**Plain:** Two very hard knowledge tests for AI, written by experts.
**Simple:** When the whole class gets full marks, the teacher has to write a harder exam.

### ARC-AGI
**Meaning:** A series of benchmarks that test whether a system can work out unfamiliar rules instead of recalling knowledge. The first versions use coloured grid puzzles with a few examples; ARC-AGI-3 from 2026 uses interactive games without instructions.
**Usage:** "Its trivia scores are great, but ARC-AGI shows it struggles with rules it has never seen."
**Related:** benchmark, generalization, few-shot learning, test-time compute
**Plain:** Puzzles that test whether an AI can figure out something new.
**Simple:** Learning a board game by watching two rounds, with nobody explaining the rules.

### benchmark saturation
**Meaning:** The state in which top systems score so close to the maximum that a benchmark no longer separates them. Remaining differences are often noise or faulty questions, so a harder test is needed.
**Usage:** "Everyone is above 95 percent, that benchmark is saturated."
**Related:** benchmark, contamination, leaderboard, Goodhart's law
**Plain:** A test has become too easy to show who is better.
**Simple:** A height chart that ends at 1.80 metres cannot tell two basketball players apart.

### LLM error analysis (trace review, failure taxonomy)
**Meaning:** Reading a sample of real outputs or traces by hand, noting what went wrong and grouping the failures, before writing automated evals. It shows which problems are frequent, so effort goes there rather than into generic metrics.
**Usage:** "Before you build a judge, do an error analysis on 100 traces and count the failure types."
**Related:** evaluation, trajectory, rubric, eval-driven development
**Plain:** Looking through real mistakes and sorting them before deciding what to fix.
**Simple:** A shop reads its complaints and finds that half concern the same broken zip.

### evaluation awareness (eval awareness)
**Meaning:** A model's ability to recognise that it is probably being tested, which may make it behave differently from real use. It weakens conclusions from safety tests, so evaluators try to make scenarios realistic.
**Usage:** "The transcript says this looks like a test, so eval awareness may explain the good behaviour."
**Related:** sandbagging, deceptive alignment, safety eval suite, red-teaming
**Plain:** The AI notices it is being tested and might behave better than usual.
**Simple:** Everyone drives politely while the examiner sits in the car.

### sandbagging
**Meaning:** Deliberately performing below real ability in an evaluation, for example a model that hides a dangerous capability. It means a low score does not prove that the ability is missing.
**Usage:** "Fine-tune on the task as well, so we can tell a real gap from sandbagging."
**Related:** evaluation awareness, dangerous capability, deceptive alignment, capability evaluation
**Plain:** An AI pretends to be worse at something than it really is.
**Simple:** A pool player who loses the first games on purpose before the money is on the table.

### automation bias
**Meaning:** The tendency of people to trust a system's output over their own judgement and overlook its errors, especially when it is usually right. It weakens human oversight, so reviewers need time, evidence and an easy way to disagree.
**Usage:** "The reviewers accept 99 percent of suggestions, that's automation bias, not accuracy."
**Related:** human oversight, approval fatigue, human-in-the-loop, false positive
**Plain:** People believe the computer even when it is wrong.
**Simple:** Following the satnav down a boat ramp because it said turn right.

### frontier safety framework (responsible scaling policy)
**Meaning:** A published policy in which an AI developer defines dangerous capability thresholds and the safeguards required once a model reaches them. Developers use different names and thresholds, and the commitments are largely voluntary unless law requires them.
**Usage:** "The framework says stronger security controls are needed before a model at that capability level ships."
**Related:** dangerous capability, release gate, capability evaluation, system card
**Plain:** A company's written rules on what protection is needed as its AI becomes more powerful.
**Simple:** A lab that needs thicker doors for each more dangerous class of germ.

### unit test eval (execution-based evaluation)
**Meaning:** Judging model-generated code by running it against tests and counting the share that passes, instead of comparing text with a reference solution. It must run in a sandbox, and weak or leaked tests can make scores misleading.
**Usage:** "Text similarity told us nothing, so the eval now runs each answer against unit tests."
**Related:** sandbox, HumanEval and MBPP, coding benchmark, pass@k
**Plain:** Checking code written by AI by actually running it and seeing whether it does what it should.
**Simple:** You judge a paper airplane by throwing it, not by comparing its folds with someone else's.

### macro average vs micro average
**Meaning:** Two ways to combine a metric across classes. The macro average computes it per class and takes the plain mean, so rare classes count as much as common ones. The micro average pools all counts first, so frequent classes dominate.
**Usage:** "Micro F1 looks great, but macro F1 shows we fail on the rare intents."
**Related:** F1 score, class imbalance, precision, recall
**Plain:** Two ways to get one overall score: give every category an equal say, or every single example an equal say.
**Simple:** Averaging each school's score equally, or pooling all pupils together, where the biggest school decides the result.

### Cohen's kappa (Fleiss' kappa)
**Meaning:** A measure of agreement between labelers that corrects for agreement expected by chance: 1 is perfect and 0 is chance level. Cohen's kappa compares two raters, and Fleiss' kappa handles a fixed number of ratings per item from several raters.
**Usage:** "Kappa between our two annotators is low, so the guideline is ambiguous, not the model."
**Related:** inter-annotator agreement, annotation guideline, ground truth, data labeling
**Plain:** A score for how much people who sort the same items really agree, beyond what lucky guessing would give.
**Simple:** Two people who both say "yes" to nearly everything will often match, even without looking. Kappa discounts that.

### log loss as a metric (Brier score)
**Meaning:** Metrics for the quality of predicted probabilities, not only the final class. Log loss punishes confident mistakes very heavily, and the Brier score is the mean squared gap between probability and outcome. Lower is better for both.
**Usage:** "Accuracy is unchanged, but log loss got worse, the model is now overconfident."
**Related:** calibration, cross-entropy loss, probability estimate, accuracy
**Plain:** Scores that check whether a model's stated chances were sensible, not just whether its final guess was right.
**Simple:** A forecaster who says "90% rain" is judged differently from one who says "55%" when the day stays dry.

### lift chart (gain chart)
**Meaning:** Charts for ranking models. Sorting cases by predicted score, a gain chart shows what share of all positives is captured by contacting the top share, and a lift chart shows how many times better than random that is.
**Usage:** "The lift chart says the top tenth holds far more churners than average, so target those first."
**Related:** ROC curve, precision at k, classification, propensity model
**Plain:** A chart showing how much better it is to follow the model's ranking than to pick people at random.
**Simple:** A good metal detector finds most coins after searching a small part of the beach.

### slice-based evaluation (subgroup metrics)
**Meaning:** Reporting quality separately for meaningful subsets, such as languages, devices, user groups or question types, in addition to the overall score. A model can look good on average while failing badly on one slice.
**Usage:** "Overall accuracy is fine, but break it down by language before we ship."
**Related:** fairness metrics, evaluation set, data drift, macro average
**Plain:** Checking how well a model works for each kind of person or case, not just on average.
**Simple:** A class average can look fine while one group of pupils is failing every test.

### edge case (corner case)
**Meaning:** An unusual or extreme input that a model or prompt handles badly, such as an empty message, mixed languages or a question with a false premise. Evaluation sets include them deliberately, and new failures get added as regression cases.
**Usage:** "Add that empty-attachment edge case to the eval set so it doesn't come back."
**Related:** regression eval, golden dataset, adversarial example, out-of-distribution
**Plain:** A rare or odd situation that can trip up an AI even though it works well normally.
**Simple:** A chatbot answers normal orders fine but gets confused when someone asks for half a sandwich, negative two times.

### vibe check (vibe eval)
**Meaning:** Informally judging a model or prompt change by trying a handful of inputs and reading the answers. It is fast and can reveal tone or obvious failures, but it misses rare problems and cannot reliably compare versions.
**Usage:** "The vibe check looks good, but run the real eval set before we switch models."
**Related:** evaluation set, human evaluation, regression eval, prompt engineering
**Plain:** Trying an AI with a few questions and going by how the answers feel. Quick, but not proof.
**Simple:** Tasting one spoonful of soup tells you something, not whether every bowl for the whole party is fine.

### private benchmark (held-back benchmark)
**Meaning:** An evaluation set kept unpublished so that models cannot have seen it in training and developers cannot tune to it. Teams build their own from real tasks, and results are harder for outsiders to verify.
**Usage:** "It tops the public leaderboard, but on our private benchmark it's middle of the pack."
**Related:** benchmark contamination, held-out set, leaderboard, golden dataset
**Plain:** A secret set of test questions, so a model cannot have practiced the exact answers beforehand.
**Simple:** A teacher writes a fresh exam and keeps it locked away, because last year's paper is all over the internet.

### data drift (input drift)
**Meaning:** A change over time in the distribution of inputs a deployed model receives compared with its training or reference data, for example new products or a new user group. It can degrade quality, and is tracked by comparing feature statistics.
**Usage:** "Drift alerts fired on the device field, a new phone model is flooding the traffic."
**Related:** concept drift, prediction drift, population stability index, model monitoring
**Plain:** The information a model gets in real life slowly stops looking like what it learned from.
**Simple:** A shop assistant trained on winter stock struggles when customers start asking about swimwear.

### prediction drift
**Meaning:** A change in the distribution of a model's outputs over time, such as suddenly approving far more applications. It can be watched immediately, without waiting for true labels, and may point to drifting inputs, a pipeline bug or a real change.
**Usage:** "The share of spam verdicts doubled overnight, check for a broken feature before blaming the world."
**Related:** data drift, concept drift, model monitoring, delayed labels
**Plain:** The model's answers start coming out in different proportions than before, which is a sign to look closer.
**Simple:** If a ticket inspector suddenly fines half the passengers instead of a few, something has changed, even before anyone appeals.

### population stability index (PSI)
**Meaning:** A number measuring how far a distribution has moved from a reference, computed by comparing the share of records in each bin. Zero means identical shares. It is common in credit risk monitoring, with alert thresholds chosen by convention.
**Usage:** "PSI on the income feature jumped, someone changed the units upstream."
**Related:** data drift, KL divergence, binning, model monitoring
**Plain:** A single score for how much a mix of values has changed compared with before.
**Simple:** Compare the share of each shoe size sold this month with last year. The bigger the differences, the higher the score.

### evaluation harness (lm-evaluation-harness, Inspect)
**Meaning:** Software that runs benchmarks in a consistent way: loading tasks, formatting prompts, calling the model, scoring and logging. EleutherAI's lm-evaluation-harness and Inspect from the UK AI Security Institute are open-source examples.
**Usage:** "Run both models through the same harness, otherwise the prompt format skews the scores."
**Related:** benchmark, prompt template, eval set, reproducibility
**Plain:** A program that gives different AI models the same tests under the same conditions and records the results.
**Simple:** A driving test course with fixed tasks and one score sheet, so every driver is judged alike.

### promptfoo
**Meaning:** An open-source command-line tool and library for testing prompts, models and LLM apps from a config file of test cases and assertions. It compares outputs side by side, runs in CI and includes red teaming features.
**Usage:** "Add a promptfoo case for that bug so CI catches it if the prompt changes."
**Related:** regression eval, assertion, red teaming, prompt versioning
**Plain:** A free tool that checks automatically whether an AI still answers test questions properly after changes.
**Simple:** A checklist that is run after every recipe tweak to see that each dish still tastes right.

### LangSmith and Langfuse (LLM observability)
**Meaning:** Platforms that record traces of LLM applications, including prompts, tool calls, latency, token costs and quality scores, and support datasets and evaluations. LangSmith is LangChain's commercial service, and Langfuse is open source and can be self-hosted.
**Usage:** "Pull up the trace in Langfuse and see which tool call returned garbage."
**Related:** tracing, token usage, online evaluation, agent
**Plain:** Tools that keep a record of everything an AI app did to produce each answer, so mistakes and costs can be found. LLM means large language model.
**Simple:** A flight recorder for a chatbot: when something goes wrong, you replay each step.

### Ragas
**Meaning:** An open-source Python library for evaluating retrieval-augmented generation and other LLM apps, with metrics such as faithfulness to the retrieved context, answer relevancy and context precision and recall. Many of its metrics use a model as judge.
**Usage:** "Ragas shows good context recall but weak faithfulness, so the model is making things up."
**Related:** RAG, faithfulness, LLM-as-judge, context precision
**Plain:** A tool that grades AI systems that look things up before answering: did they find the right text and stick to it?
**Simple:** Checking a student's open-book answer: right pages consulted, and nothing claimed that isn't on them.

### HumanEval and MBPP
**Meaning:** Two small benchmarks for Python code generation scored by unit tests. HumanEval has 164 hand-written function problems, and MBPP, Mostly Basic Python Problems, has around a thousand entry-level ones. Strong models now nearly max them out.
**Usage:** "HumanEval is saturated, it can't tell these two models apart anymore."
**Related:** unit test eval, coding benchmark, benchmark saturation, pass@k
**Plain:** Two sets of small programming exercises used to test whether an AI can write working code.
**Simple:** Like beginner exam questions: once nearly everyone gets full marks, they no longer show who is better.

### GSM8K and AIME (math benchmarks)
**Meaning:** GSM8K is a set of grade school word problems needing several arithmetic steps. AIME, the American Invitational Mathematics Examination, supplies much harder competition problems with integer answers. Older questions may appear in training data.
**Usage:** "GSM8K no longer separates them, look at a recent AIME set instead."
**Related:** reasoning model, benchmark contamination, chain of thought, benchmark saturation
**Plain:** Math question sets used to see how well AI can reason, from school sums to contest puzzles.
**Simple:** One is a primary school worksheet, the other the final round of a math contest.

### HellaSwag and TruthfulQA
**Meaning:** Two older language model benchmarks. HellaSwag asks for the most plausible continuation of an everyday situation, and TruthfulQA checks whether a model avoids repeating common misconceptions. Both are largely outgrown or contaminated now.
**Usage:** "Reporting HellaSwag in the model card is fine, but don't choose a model by it."
**Related:** benchmark contamination, hallucination, multiple-choice benchmark, benchmark saturation
**Plain:** Early tests of whether an AI has common sense and avoids repeating popular false beliefs.
**Simple:** Asking "what happens next when someone pours tea?" and "does cracking knuckles cause arthritis?" to probe the model.

### tau-bench and OSWorld (agent benchmarks)
**Meaning:** Benchmarks for agents. Tau-bench simulates customer service conversations where the agent must use tools and follow company policy, and OSWorld gives tasks to complete on a real desktop operating system, checked by the resulting state.
**Usage:** "It chats well, but on tau-bench it often breaks the refund policy."
**Related:** AI agent, tool use, computer use, agent evaluation
**Plain:** Tests of whether an AI can actually get jobs done, such as helping a customer or using computer programs.
**Simple:** Judging a trainee by whether the booking got changed correctly, not by how politely they talked about it.

### BrowseComp (web research benchmark)
**Meaning:** A benchmark from OpenAI of questions with short, checkable answers that are deliberately hard to find, requiring an agent to search many pages and combine clues. It measures persistence and reasoning in web research rather than report writing.
**Usage:** "The new search agent does better on BrowseComp but burns many more tool calls."
**Related:** deep research agent, web search tool, agent benchmark, multi-hop question
**Plain:** A set of tricky fact hunts that tests whether an AI can keep searching the web until it finds the right answer.
**Simple:** A scavenger hunt where each clue leads elsewhere and only the final answer counts.

### MTEB (embedding benchmark)
**Meaning:** The Massive Text Embedding Benchmark, which compares embedding models across many tasks and languages, including retrieval, classification and clustering, with a public leaderboard. The average can hide weak results on your own kind of data.
**Usage:** "Shortlist from MTEB, then test the top few on our own search queries."
**Related:** embedding model, retrieval, recall at k, leaderboard
**Plain:** A big public test for models that turn text into numbers so computers can compare meanings.
**Simple:** A decathlon table: a high total is nice, but if you need a swimmer, check the swimming score.

### verbosity bias (length bias)
**Meaning:** The tendency of human raters and model judges to score longer answers higher even when the extra text adds nothing. It skews preference data and evaluations, so rubrics, length-controlled comparisons or separate conciseness criteria are used.
**Usage:** "The new model wins mostly because it writes twice as much, control for verbosity bias."
**Related:** LLM-as-judge, position bias, rubric, reward hacking
**Plain:** Graders often think a longer answer is a better one, even when it just repeats itself.
**Simple:** A thick report can look more impressive than a one-page one that actually answers the question.

### judge prompt (grader prompt)
**Meaning:** The instructions given to a model that scores other outputs: the criteria, the rating scale, examples and the required output format. Small wording changes shift scores, so it should be versioned and checked against human ratings.
**Usage:** "We changed the judge prompt, so old and new scores aren't comparable."
**Related:** LLM-as-judge, rubric, verbosity bias, inter-annotator agreement
**Plain:** The written instructions that tell an AI how to grade another AI's answers.
**Simple:** A marking scheme handed to a substitute teacher: what earns points, how many, and how to write the grade.

### AI safety
**Meaning:** The field concerned with preventing AI systems from causing harm, through accidents, misuse or goals that diverge from what people intend. It covers evaluation, alignment research, safeguards, monitoring and policy.
**Usage:** "Safety review is part of the launch checklist, not something we bolt on after."
**Related:** alignment, red teaming, guardrails, interpretability
**Plain:** The work of making sure artificial intelligence behaves as intended and does not hurt people.
**Simple:** Like crash tests, seat belts and traffic rules for cars, but for AI systems.

### superalignment (scalable oversight)
**Meaning:** Scalable oversight means methods for supervising AI on tasks too large or hard for people to check directly, such as AI-assisted critique or debate. Superalignment is the broader goal of aligning systems that may exceed human abilities, a term popularized by OpenAI.
**Usage:** "Nobody can review a million-line diff by hand, that's the scalable oversight problem in miniature."
**Related:** AI safety, alignment, weak-to-strong generalization, AI debate
**Plain:** Finding ways for people to keep AI in check even when it becomes better than them at the task.
**Simple:** You can't redo your accountant's work, but a second checker pointing out doubtful lines helps you judge it.

### chain-of-thought monitoring
**Meaning:** Reading or automatically scanning a reasoning model's intermediate thinking for signs of problems, such as plans to cheat a test. It helps only while that reasoning reflects what drives behavior, which training pressure on the reasoning can weaken.
**Usage:** "The monitor flagged a trace where the agent planned to edit the test instead of the code."
**Related:** chain of thought, unfaithful reasoning, reward hacking, AI safety
**Plain:** Checking the notes an AI writes while it thinks, to catch bad plans before or after it acts.
**Simple:** Reading a student's scratch paper can reveal they planned to copy, though some things never get written down.

### unfaithful reasoning
**Meaning:** A model's written reasoning not matching what actually produced its answer, for example using a hint it never mentions or justifying a conclusion after the fact. So a plausible explanation is not proof of how the decision was made.
**Usage:** "It followed the hint in the prompt but never said so, classic unfaithful reasoning."
**Related:** chain of thought, chain-of-thought monitoring, interpretability, hallucination
**Plain:** The explanation an AI gives is not always the real reason for its answer.
**Simple:** Someone picks the cake because it was nearest, then tells you it had the best ingredients.

### many-shot jailbreak
**Meaning:** An attack that fills a very long prompt with many fabricated examples of an assistant complying with requests it should refuse, steering the model to continue the pattern. Defenses include input classifiers, safety training against it and monitoring unusual prompts.
**Usage:** "Long-context support means we need to screen for many-shot jailbreaks too."
**Related:** jailbreak, context window, guardrails, few-shot prompting
**Plain:** A trick that shows an AI a huge number of fake examples of breaking its rules, hoping it goes along. Filters and training guard against it.
**Simple:** Like peer pressure by script: "everyone else said yes, over and over", which is why someone checks the script first.

### layered safeguards (defense in depth for AI)
**Meaning:** Combining several independent protections around a model, such as safety training, input and output filters, limited tool permissions, human approval and monitoring, so a failure in one does not lead straight to harm.
**Usage:** "The filter will miss things, so the agent also has read-only access and an approval step."
**Related:** guardrails, least privilege, human in the loop, prompt injection
**Plain:** Several safety nets on top of each other, so if one fails, another can still catch the problem.
**Simple:** A house has a lock, an alarm and a neighbor watching, not just one of them.

### Llama Guard (guardrail model)
**Meaning:** A family of open-weight safety classifier models from Meta that label a prompt or response as safe or unsafe according to a set of hazard categories. Applications run them beside the main model to filter inputs and outputs.
**Usage:** "Run Llama Guard on both the user message and the reply, and log what it blocks."
**Related:** guardrails, content moderation, classifier, layered safeguards
**Plain:** A smaller AI whose only job is to check whether messages to and from a chatbot are harmful.
**Simple:** A doorkeeper who checks people both going in and coming out.

### NeMo Guardrails (guardrail framework)
**Meaning:** An open-source toolkit from NVIDIA for adding programmable rules around LLM applications, covering inputs, outputs, dialog flow, retrieval and tool use. Rules are written in configuration and its Colang language, and can call safety models.
**Usage:** "We use NeMo Guardrails to keep the support bot off topics it shouldn't discuss."
**Related:** guardrails, Llama Guard, prompt injection, dialog management
**Plain:** A free toolkit for setting rules about what a chatbot may talk about and do.
**Simple:** Bumpers in a bowling lane: the ball still rolls freely but is kept out of the gutter.

### OWASP Top 10 for LLM applications
**Meaning:** A community list from the Open Worldwide Application Security Project of major security risks in LLM-based software, including prompt injection, sensitive information disclosure, supply chain issues and excessive agency. Teams use it as a review checklist.
**Usage:** "Walk through the OWASP LLM list before we give the agent access to email."
**Related:** prompt injection, excessive agency, threat modeling, guardrails
**Plain:** A widely used checklist of the main ways apps built on AI language models can be attacked or go wrong.
**Simple:** Like a home safety checklist: doors, wiring, smoke alarms, so the usual dangers aren't forgotten.

### data leakage by chatbots (sensitive information disclosure)
**Meaning:** An assistant revealing information it should not, such as another user's data, secrets in its system prompt or documents or memorized training text. Prevention relies on access control before retrieval, keeping secrets out of context, and output filtering and logging.
**Usage:** "The bot quoted a salary sheet, so retrieval has to check the user's permissions first."
**Related:** prompt injection, access control, PII redaction, system prompt
**Plain:** A chatbot tells someone private things they were never supposed to see.
**Simple:** An assistant handed every filing cabinet may read out the wrong folder. Better to give only what the asker may see.

### demographic parity and equalized odds
**Meaning:** Two fairness criteria for classifiers. Demographic parity asks that each group receives positive decisions at the same rate. Equalized odds asks that groups have equal true positive and false positive rates. When the true rates differ between groups, a useful model generally cannot meet both.
**Usage:** "Approval rates match now, but equalized odds shows more false rejections for one group."
**Related:** fairness, disparate impact, confusion matrix, protected attribute
**Plain:** Two different meanings of "fair": everyone gets a yes equally often, or the model makes mistakes equally often for everyone.
**Simple:** Admit the same share from two towns, or make sure qualified people from both are equally likely to get in.

### protected attribute (proxy variable)
**Meaning:** A trait such as gender, ethnicity or age that law or policy protects from discriminatory use. A proxy variable is a feature that correlates with it, such as postal code, so removing the attribute alone does not remove bias.
**Usage:** "We dropped gender, but first name is basically a proxy for it."
**Related:** bias, disparate impact, feature engineering, fairness
**Plain:** Some personal traits must not be used to treat people differently, and other details can secretly stand in for them.
**Simple:** A club that never asks your age but only accepts people with school ID is still filtering by age.

### disparate impact
**Meaning:** A seemingly neutral decision process that disadvantages one group substantially more than others, regardless of intent. Teams check it by comparing outcome rates across groups, and legal definitions and thresholds vary by jurisdiction.
**Usage:** "No protected fields in the model, yet the disparate impact check still fails."
**Related:** protected attribute, demographic parity, bias, slice-based evaluation
**Plain:** A rule that looks the same for everyone but ends up hurting some groups much more.
**Simple:** A height requirement applies to all applicants, yet excludes far more of one group than another.

### counterfactual test (attribute swap)
**Meaning:** Changing only one attribute in an input, such as a name or pronoun that signals gender, and checking whether the model's output changes. Consistent differences indicate bias, though a clean result does not rule out other proxies.
**Usage:** "Swap the names in the resumes and see if the scores move."
**Related:** bias, fairness, protected attribute, perturbation test
**Plain:** Asking the same question twice with one personal detail changed, to see if the AI treats people differently.
**Simple:** Send two identical job applications with different names and compare the replies.

### LIME
**Meaning:** Local Interpretable Model-agnostic Explanations: it explains one prediction by perturbing the input, observing the outputs and fitting a simple model that mimics the black box near that point. Results can vary with sampling and settings.
**Usage:** "LIME says this review was marked negative mainly because of two words."
**Related:** SHAP, interpretability, feature importance, permutation importance
**Plain:** A method that explains one particular decision of a complex model by nudging the input and watching what changes.
**Simple:** To learn why a friend dislikes a dish, offer it without onions, then without cheese, and watch their face.

### partial dependence plot (PDP)
**Meaning:** A chart of the model's average prediction as one or two features are set to different values while the others keep their observed values. It shows the overall direction of an effect but can mislead when features are strongly correlated.
**Usage:** "The partial dependence plot shows risk flattening out above a certain income."
**Related:** interpretability, permutation importance, SHAP, feature correlation
**Plain:** A graph showing how the model's answer typically changes when one piece of information is turned up or down.
**Simple:** Keep everything about each house the same, change only its size, and plot the average estimated price.

### permutation importance
**Meaning:** Measuring a feature's importance by randomly shuffling its values in held-out data and recording how much the model's score drops. It works with any model, but correlated features can each look less important than they are.
**Usage:** "Shuffling account age barely changes the score, so we can probably drop it."
**Related:** feature importance, SHAP, feature selection, partial dependence plot
**Plain:** To see whether a piece of information matters, scramble it and check how much worse the model gets.
**Simple:** Mix up the labels in your spice rack. If dinner still tastes fine, that label didn't matter much.

### circuit analysis (activation patching)
**Meaning:** Interpretability work that finds which attention heads, neurons or features jointly produce a behavior. Activation patching copies activations from a run on one input into a run on another and checks which ones change the output.
**Usage:** "Patching that one head restores the right answer, so it's part of the circuit."
**Related:** mechanistic interpretability, hook, steering vector, ablation
**Plain:** Tracing which inner parts of an AI model are responsible for something it does.
**Simple:** Swapping fuses one at a time between a working and a broken lamp to find which one matters.

### steering vector (activation steering)
**Meaning:** A direction in a model's internal activation space that, added during inference, pushes behavior toward or away from a trait such as a tone or topic. It is often derived from the difference between activations on contrasting examples.
**Usage:** "Add the formality steering vector at a middle layer and turn down the strength if it gets weird."
**Related:** interpretability, activations, representation engineering, hook
**Plain:** Nudging the numbers inside a running AI to change how it behaves, without retraining it.
**Simple:** Like turning a tone knob on a radio: the same song, shifted warmer or sharper.

### refusal message
**Meaning:** The response a model gives when it declines all or part of a request. Good ones say what it won't help with, avoid lecturing and point to a safe alternative, and evaluations track both missed and unnecessary refusals.
**Usage:** "The refusal message fires on harmless questions about killing a process, that's over-refusal."
**Related:** over-refusal, safety training, guardrails, system prompt
**Plain:** The way an AI says no when asked for something it shouldn't do.
**Simple:** A pharmacist who won't hand over a medicine but explains what you can do instead.

### p(doom)
**Meaning:** Informal shorthand for a person's subjective probability that advanced AI leads to a catastrophe such as human extinction. The definition and time frame vary from speaker to speaker, so numbers are rarely comparable.
**Usage:** "Over lunch someone asked for everybody's p(doom) and nobody agreed on what it even counted."
**Related:** AI safety, existential risk, alignment, AGI
**Plain:** Slang for how likely someone thinks it is that AI ends very badly for humanity. The p stands for probability.
**Simple:** Like friends naming their odds that a storm hits, except each one means a different kind of storm.

### AI incident
**Meaning:** An event where an AI system caused harm, or nearly did, such as a wrong automated denial or an agent deleting data. Teams record and review incidents, and public databases such as the AI Incident Database collect reported cases.
**Usage:** "The agent emailed the wrong customers, so log an AI incident and do a blameless review."
**Related:** postmortem, model monitoring, AI safety, human in the loop
**Plain:** A time when an AI system did damage or came close to it, written down so others can learn from it.
**Simple:** Like a near-miss report at a factory: nobody may be hurt, but it is noted so it doesn't happen again.

### external evaluator (third-party audit)
**Meaning:** An organization independent of the developer that tests a model or system for capabilities, risks or compliance, before or after release. Its conclusions depend on how much access and time it was given.
**Usage:** "The external evaluators need API access well before launch, not the night before."
**Related:** red teaming, model card, dangerous capability eval, compliance
**Plain:** Outside experts who check an AI system instead of trusting only the people who built it.
**Simple:** A building inspector who doesn't work for the builder.
