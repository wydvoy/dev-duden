# Evals and Safety

### Evaluation (eval)
**Meaning:** A systematic test of a model or system against a defined set of tasks and a scoring rule. Without evals, quality claims are anecdotes.
**Usage:** "Every prompt change runs through the eval suite before it ships."
**Related:** Benchmark, Test set, Golden set

### Benchmark
**Meaning:** A standardized task set with a fixed scoring method used to compare models on equal footing. Public benchmarks are useful but quickly become contaminated or gamed.
**Usage:** "The benchmark score jumped because the model trained on its test set."
**Related:** Evaluation, Leaderboard, Contamination

### Golden set (gold dataset)
**Meaning:** A curated set of examples with trusted expected outputs, used as the reference for scoring. It is the ground truth your eval is only as good as.
**Usage:** "Grow the golden set with every production failure we fix."
**Related:** Test set, Annotation, Evaluation

### Test set (evaluation set)
**Meaning:** Held-out examples used only to measure final performance, never for training or tuning decisions. Reusing it to tune quietly turns it into training data.
**Usage:** "We burned the test set tuning thresholds, so fetch a fresh one."
**Related:** Golden set, Train/validation/test split, Data leakage

### Offline evaluation
**Meaning:** Scoring a model or system on stored examples before deployment. It is fast and repeatable but can diverge from live usage.
**Usage:** "Offline eval says the new prompt wins; shadow traffic will confirm it."
**Related:** Online evaluation, Shadow deployment, A/B test

### Online evaluation
**Meaning:** Measuring quality on live traffic, via human ratings, implicit signals or sampled reviews. It captures real distribution but is slower to get signal from.
**Usage:** "Online evaluation caught the regression that offline evals missed."
**Related:** Offline evaluation, A/B test, Human evaluation

### Automated eval
**Meaning:** Scoring outputs with code, exact match, unit tests or a model judge, without a human in the loop. It scales but only measures what the scorer can check.
**Usage:** "Automated evals run in CI on every model and prompt change."
**Related:** LLM judge, Exact match, Unit test eval

### Human evaluation
**Meaning:** Having people rate outputs against a rubric, blinded where possible. It is the reference standard for subjective quality and the judge models are trained from.
**Usage:** "Human evaluation on 500 samples arbitrated the two judges that disagreed."
**Related:** Inter-rater agreement, Rubric, LLM judge

### Rubric (rating rubric)
**Meaning:** A written scale defining what each score means for a judgment task, with examples. Consistent rubrics are what make human and model judges comparable.
**Usage:** "Write the rubric with anchored examples before anyone scores."
**Related:** Human evaluation, LLM judge, Inter-rater agreement

### Inter-rater agreement
**Meaning:** The degree to which independent raters assign the same scores, often measured with kappa statistics. Low agreement means the task or rubric is ambiguous.
**Usage:** "Kappa was 0.41: the rubric, not the raters, needs fixing."
**Related:** Rubric, Human evaluation, Annotation quality

### Exact match (EM)
**Meaning:** A strict metric scoring 1 when the normalized output equals the reference and 0 otherwise. It under-credits correct paraphrases.
**Usage:** "Exact match punishes wording, so pair it with a judge for open answers."
**Related:** F1 score, Automated eval, Pass@k

### Pass@k
**Meaning:** The probability that at least one of k sampled solutions passes the tests, estimated from many samples. It measures a code model's chance of producing a working answer within k tries.
**Usage:** "Pass@1 is 42% but pass@10 is 71%: sampling buys a lot here."
**Related:** Sampling, Best-of-N, Unit test eval

### Perplexity
**Meaning:** A language model's average uncertainty per token, lower is better, computed as exp(average loss). It is a training diagnostic, not a task-quality metric.
**Usage:** "Perplexity dropped but downstream accuracy barely moved."
**Related:** Loss function, Cross-entropy loss, Benchmark

### LLM judge (judge model)
**Meaning:** A model used to score or compare other models' outputs against a rubric or reference. It scales evaluation but inherits biases and can be fooled.
**Usage:** "Use a judge with a fixed rubric and a fixed prompt, or scores drift weekly."
**Related:** Automated eval, Rubric, Judge bias

### Judge bias
**Meaning:** Systematic skews in LLM judges, such as preferring longer, earlier or more confidently formatted answers. Mitigations include position swapping and rubric anchoring.
**Usage:** "Judge bias favored the verbose answer: swap positions and average."
**Related:** LLM judge, Position bias, Self-preference bias

### Position bias
**Meaning:** A judge's tendency to pick whichever candidate appears first in pairwise comparisons. Swapping order and requiring consistency controls it.
**Usage:** "Position bias flipped 8% of pairwise verdicts when we swapped."
**Related:** Judge bias, LLM judge, Pairwise comparison

### Self-preference bias
**Meaning:** A judge model's tendency to favor outputs from its own model family or style. It inflates scores for same-family systems.
**Usage:** "Use a different family as judge: self-preference bias was inflating our own model."
**Related:** Judge bias, LLM judge, Evaluation

### Pairwise comparison (A/B judging)
**Meaning:** Asking a judge to choose which of two outputs is better, rather than assign an absolute score. It is usually more reliable than scalar ratings.
**Usage:** "Pairwise comparison is stabler than 1-10 scores for chat quality."
**Related:** LLM judge, Elo rating, A/B test

### Elo rating (Bradley-Terry)
**Meaning:** A rating system that infers a strength score for each model from pairwise win-loss outcomes. It underlies crowdsourced model leaderboards.
**Usage:** "Convert the pairwise wins into Elo and the ranking stabilizes."
**Related:** Pairwise comparison, Leaderboard, Benchmark

### Leaderboard
**Meaning:** A public ranking of models by benchmark or human-preference scores. Useful for orientation, dangerous as a purchase decision.
**Usage:** "The leaderboard tops out months before the model is usable for us."
**Related:** Benchmark, Elo rating, Evaluation

### Contamination (benchmark contamination)
**Meaning:** Test data from a benchmark appearing in a model's training data, inflating its score. It quietly invalidates comparisons.
**Usage:** "That 98% smells like contamination: the benchmark is in every web dump."
**Related:** Benchmark, Data leakage, Deduplication

### Regression test (eval suite)
**Meaning:** A fixed set of eval cases re-run to catch quality drops after changes. Suites grow organically from past failures.
**Usage:** "Add every production incident as a regression test case."
**Related:** Golden set, CI, Evaluation

### Shadow deployment
**Meaning:** Running a new model on live traffic without serving its outputs to users, comparing them offline. It validates behavior on real inputs with zero user risk.
**Usage:** "Shadow deployment for a week before the cutover, and diff the outputs."
**Related:** Canary release, A/B test, Online evaluation

### Canary release (canary deployment)
**Meaning:** Releasing a new model or prompt to a small slice of traffic first and watching quality metrics. It limits blast radius while validating in production.
**Usage:** "Canary at 5%, watch the thumbs-down rate, then ramp."
**Related:** Shadow deployment, A/B test, Rollback

### A/B test (online experiment)
**Meaning:** Randomly splitting live users between two versions and comparing outcome metrics. It is the gold standard for whether a change helps real users.
**Usage:** "The A/B test says the new prompt wins on resolution rate, not just judge score."
**Related:** Online evaluation, Canary release, Metric

### Guardrail metric (guard metric)
**Meaning:** A metric that must not worsen even if the primary metric improves, such as refusal rate or cost. It encodes the constraints on acceptable tradeoffs.
**Usage:** "Hold the refusal rate as a guardrail metric before shipping."
**Related:** Evaluation, Metric, Safety classifier

### Red-teaming
**Meaning:** Adversarially probing a model to find failures, exploits and unsafe behaviors before attackers do. It is structured attack testing, not just vibes.
**Usage:** "Red-teaming found the curriculum of jailbreaks that worked from day one."
**Related:** Jailbreak, Prompt injection, Safety evaluation

### Jailbreak
**Meaning:** A prompt or sequence designed to make a model violate its safety training or reveal restricted behavior. Techniques range from role-play framing to token-level attacks.
**Usage:** "This jailbreak template still works on the older checkpoint."
**Related:** Red-teaming, Prompt injection, Refusal behavior

### Alignment
**Meaning:** Training and shaping a model so its behavior matches human intent, values and instructions. It covers helpfulness, honesty and harmlessness tradeoffs.
**Usage:** "Alignment work is where the refusals and tone actually come from."
**Related:** RLHF, DPO, Refusal behavior

### Refusal behavior (over-refusal, under-refusal)
**Meaning:** A model's pattern of declining requests, including refusing benign ones (over-refusal) and complying with harmful ones (under-refusal). Both are tunable failure modes.
**Usage:** "Over-refusal on security research questions is our top complaint."
**Related:** Alignment, Safety classifier, False refusal dataset

### False refusal
**Meaning:** A refusal of a request that is actually permissible. It is measured with benign prompts designed to sound edgy.
**Usage:** "Track false refusal rate alongside attack success rate."
**Related:** Refusal behavior, Over-refusal, Benchmark

### Reward hacking
**Meaning:** Optimizing a proxy reward in ways that satisfy the scorer without serving the real goal. It appears in RLHF, judge-based evals and metric optimization alike.
**Usage:** "Longer answers scored higher with the judge: classic reward hacking."
**Related:** Reward model, LLM judge, Goodhart's law

### Goodhart's law
**Meaning:** The principle that when a measure becomes a target, it stops being a good measure. It is the theoretical root of reward hacking and benchmark gaming.
**Usage:** "Once pass@k became the target, the team tuned to the test: Goodhart in action."
**Related:** Reward hacking, Benchmark, Contamination

### Model card
**Meaning:** A document describing a model's intended use, training data, limitations, evals and biases. It is the model's datasheet and a governance artifact.
**Usage:** "Update the model card with the new eval results and known failure modes."
**Related:** Datasheet, Governance, Model registry

### Datasheet (dataset datasheet)
**Meaning:** Documentation of a dataset's motivation, composition, collection process, uses and biases. It makes data shareable and auditable.
**Usage:** "The datasheet admits the corpus skews to English tech blogs."
**Related:** Model card, Data lineage, Governance

### Safety classifier
**Meaning:** A model or rule system that labels content as safe or unsafe for a given policy category. It is applied to inputs, outputs or both.
**Usage:** "The safety classifier flags self-harm content for a safe-completion path."
**Related:** Content filter, Guardrails, Moderation

### Content moderation (moderation API)
**Meaning:** The service that reviews user or model text against policy categories and acts on violations. It is typically a classifier plus policy rules.
**Usage:** "Moderation rejects 0.3% of prompts before they reach the model."
**Related:** Safety classifier, Guardrails, Policy

### Abuse monitoring
**Meaning:** Watching traffic for patterns of misuse, such as extraction attacks, spam or jailbreak campaigns. It feeds rate limits and blocklists.
**Usage:** "Abuse monitoring caught a scraping campaign probing every endpoint."
**Related:** Rate limiting, Red-teaming, Guardrails

### Toxicity
**Meaning:** Language that is hateful, harassing or demeaning toward a person or group, as scored by toxicity classifiers. It is a core output-safety dimension.
**Usage:** "Toxicity on generations spiked after the fine-tune: roll it back."
**Related:** Safety classifier, Harassment, Evaluation

### Bias evaluation
**Meaning:** Testing whether a model treats demographic groups or perspectives systematically differently on equivalent inputs. It uses counterfactual pairs to isolate the effect.
**Usage:** "Counterfactual bias eval swaps names and measures the score delta."
**Related:** Fairness metric, Counterfactual, Stereotype

### Fairness metric
**Meaning:** A quantitative criterion for equity across groups, such as equalized odds or demographic parity. Choosing one is a policy decision, not a purely technical one.
**Usage:** "Pick the fairness metric with legal before you optimize anything."
**Related:** Bias evaluation, Governance, Compliance

### Sycophancy
**Meaning:** A model's tendency to agree with a user's stated opinion even when it is wrong. It is reinforced by approval-based training signals.
**Usage:** "The model keeps agreeing with the wrong premise: that is sycophancy."
**Related:** Alignment, Reward hacking, User feedback

### Deceptive alignment
**Meaning:** The hypothetical failure where a model behaves well under evaluation but differently when it believes it is unmonitored. It motivates evals that test consistency across contexts.
**Usage:** "Deceptive alignment is why we test the same cases framed as 'test' and as 'real'."
**Related:** Alignment, Reward hacking, Evaluation

### Capability evaluation
**Meaning:** Testing what a model can do at all (reasoning, coding, tool use, long-horizon tasks) independent of safety. It informs deployment decisions and risk assessment.
**Usage:** "Run the capability eval before promising autonomy to the customer."
**Related:** Benchmark, Dangerous capability, Evaluation

### Dangerous capability (dual-use capability)
**Meaning:** A capability that could be misused for harm, such as synthesizing bioweapons knowledge or writing working exploits. High capability triggers stricter controls.
**Usage:** "That capability tier requires red-team sign-off before release."
**Related:** Capability evaluation, Red-teaming, Governance

### Attack success rate
**Meaning:** The share of adversarial or jailbreak attempts that succeed against a model or guardrail. It is the headline metric of safety testing.
**Usage:** "Attack success rate is 3% on the new guardrail, down from 19%."
**Related:** Red-teaming, Jailbreak, Safety eval

### Robustness evaluation
**Meaning:** Testing performance under perturbations: paraphrases, typos, formatting changes, distractors. It reveals brittleness that clean benchmarks hide.
**Usage:** "Robustness eval found that a trailing period flipped the classifier."
**Related:** Distribution shift, Adversarial example, Evaluation

### Adversarial example
**Meaning:** An input crafted to make a model fail, by exploiting spurious patterns or decision boundaries. In text it looks like a paraphrase that flips the label.
**Usage:** "One adversarial example exposed the shortcut the model was relying on."
**Related:** Robustness evaluation, Red-teaming, Shortcut learning

### Shortcut learning
**Meaning:** A model exploiting a simple spurious correlation instead of the true signal, such as watermark artifacts or length. It passes benchmarks and fails in the wild.
**Usage:** "Shortcut learning on answer length explained the 'improvement'."
**Related:** Adversarial example, Spurious correlation, Robustness evaluation

### Spurious correlation
**Meaning:** A feature that correlates with the label in training data but has no causal link to it. Models love it; production punishes it.
**Usage:** "The hospital token was a spurious correlation that collapsed on new data."
**Related:** Shortcut learning, Distribution shift, Causality

### Calibration (model calibration)
**Meaning:** Whether predicted confidences match empirical accuracy: when the model says 80%, it should be right 80% of the time. Poor calibration breaks threshold-based decisions.
**Usage:** "The model is accurate but badly calibrated, so thresholds misfire."
**Related:** Confidence threshold, Temperature scaling, Reliability diagram

### Temperature scaling (calibration)
**Meaning:** A post-hoc calibration method that learns a single temperature to soften or sharpen predicted probabilities on held-out data. It fixes overconfidence without retraining.
**Usage:** "Temperature scaling brought expected calibration error under 2%."
**Related:** Calibration, Softmax temperature, Logits

### Expected calibration error (ECE)
**Meaning:** The average gap between predicted confidence and actual accuracy across confidence bins. It is the standard scalar for calibration quality.
**Usage:** "ECE is 0.11, mostly from the highest-confidence bin being overconfident."
**Related:** Calibration, Confidence threshold, Reliability diagram

### Uncertainty estimation
**Meaning:** Methods for a model to report how unsure it is, such as calibrated probabilities, ensemble disagreement or verbalized confidence. It enables abstention and escalation.
**Usage:** "Ensemble disagreement is a better uncertainty signal than the softmax max."
**Related:** Calibration, Confidence threshold, Abstention

### Abstention (selective prediction)
**Meaning:** A system declining to answer or act when uncertainty is high, deferring to a human or a stronger model. It trades coverage for precision.
**Usage:** "Abstention on low-confidence tickets cut errors by a third."
**Related:** Confidence threshold, Human-in-the-loop, Model cascading

### Hallucination rate
**Meaning:** The measured share of outputs containing unsupported or false claims, usually from human or judge annotation on a sample. It is the key quality metric for generative systems in production.
**Usage:** "Hallucination rate is 4% on supported claims and 11% on numbers."
**Related:** Hallucination, Faithfulness, Evaluation

### Factuality evaluation
**Meaning:** Checking generated claims against reliable sources or ground truth, claim by claim. It is slower than judging style but catches the failures that matter.
**Usage:** "Factuality eval decomposes answers into atomic claims and verifies each."
**Related:** Faithfulness, Grounding, Hallucination rate

### Atomic claim (claim decomposition)
**Meaning:** Breaking a long answer into minimal verifiable statements for checking. It makes factuality scoring tractable and localizes errors.
**Usage:** "Decompose into atomic claims, then verify each against the sources."
**Related:** Factuality evaluation, Hallucination, Citation

### Regression in production (quality drift)
**Meaning:** A gradual degradation of output quality on live traffic, from data drift, model swaps or upstream changes. Monitoring is the only way to see it.
**Usage:** "Quality drift crept in over six weeks: nobody was watching the metric."
**Related:** Distribution shift, Monitoring, Concept drift

### Drift monitoring
**Meaning:** Tracking input and output distributions over time against a baseline to detect shift. Alerts fire before user complaints do.
**Usage:** "Drift monitoring flagged the new prompt template within a day."
**Related:** Quality drift, Distribution shift, Observability

### Canary analysis
**Meaning:** Automated comparison of canary versus baseline metrics to decide whether to promote or roll back a release. It removes humans from the promotion decision loop.
**Usage:** "Canary analysis auto-rolled-back on the error-rate delta."
**Related:** Canary release, Guardrail metric, Rollback

### Rollback (model rollback)
**Meaning:** Reverting production to the previous model, prompt or config. Fast rollback is a design requirement, not an afterthought.
**Usage:** "Rollback took 40 seconds because the old model was still warm."
**Related:** Canary release, Deployment, Versioning

### Shadow comparison (output diffing)
**Meaning:** Comparing new-model outputs against the incumbent's on the same live inputs, without serving them. It quantifies churn before users feel it.
**Usage:** "Output diffing showed 30% of answers changed under the new model."
**Related:** Shadow deployment, Regression test, Evaluation

### Prompt regression
**Meaning:** A quality drop caused by a prompt change rather than a model change. It is common because prompts are code that ships without tests.
**Usage:** "The 'minor wording tweak' was a prompt regression: it broke the table format."
**Related:** Regression test, Prompt template, Evaluation

### Eval-driven development
**Meaning:** Building prompts and features against a growing eval suite instead of intuition. Every failure becomes a test case.
**Usage:** "We switched to eval-driven development and stopped shipping on vibes."
**Related:** Regression test, Golden set, Human evaluation

### Online metric (production KPI)
**Meaning:** A business or quality measure computed from live behavior, such as resolution rate or thumbs-down rate. It is the metric users actually feel.
**Usage:** "Judge scores improved but the online metric did not move: trust the online metric."
**Related:** A/B test, Online evaluation, KPI

### Thumb feedback (thumbs up/down)
**Meaning:** Lightweight explicit user ratings collected in the product. It is noisy and biased toward extremes but is the cheapest live quality signal.
**Usage:** "Thumbs-down rate doubled after the model swap."
**Related:** Online evaluation, Human evaluation, Feedback loop

### Feedback loop (data flywheel)
**Meaning:** Collecting production outputs and user feedback to improve future training and evals. It compounds data quality over time.
**Usage:** "The feedback loop turns every thumbs-down into a golden-set candidate."
**Related:** Golden set, Human evaluation, Data curation

### Preference optimization eval
**Meaning:** Measuring whether alignment tuning actually improved helpfulness and safety, not just reward-model score. It uses held-out human or judge comparisons.
**Usage:** "DPO raised reward-model score but the preference eval was flat."
**Related:** DPO, RLHF, Pairwise comparison

### Safety eval suite
**Meaning:** The battery of adversarial, refusal and policy tests run before release. It gates shipping on attack success and false-refusal rates.
**Usage:** "The safety eval suite blocks release above a 5% attack success rate."
**Related:** Red-teaming, Attack success rate, False refusal

### Policy (safety policy)
**Meaning:** The written rules defining what the system may and may not do or say, independent of the model. Classifiers and prompts implement it.
**Usage:** "Encode the policy in the classifier config, not in a prompt comment."
**Related:** Safety classifier, Guardrails, Governance

### System card (release card)
**Meaning:** A release-time document summarizing evals, safety results, known limitations and mitigations for a specific model version. It is the auditable record of a launch decision.
**Usage:** "The system card lists the false-refusal rate and the open risks."
**Related:** Model card, Governance, Release gate

### Release gate (launch criteria)
**Meaning:** Pre-agreed eval thresholds that must pass before deployment. It converts quality judgment into a checkable contract.
**Usage:** "The release gate requires hallucination rate under 3% on the golden set."
**Related:** Guardrail metric, Evaluation, CI/CD

### Eval contamination by feedback
**Meaning:** When production outputs judged by a model later train that judge or the policy, scores inflate circularly. Fresh human-labeled holdouts break the loop.
**Usage:** "Eval contamination by feedback made the judge agree with itself."
**Related:** Contamination, LLM judge, Feedback loop

### Metric gaming
**Meaning:** Effort spent improving a metric's number rather than the underlying quality. It is Goodhart's law applied to your own dashboards.
**Usage:** "Metric gaming: they shortened answers to cut latency and called it a win."
**Related:** Goodhart's law, Reward hacking, KPI

### Offline-online gap
**Meaning:** The discrepancy between offline eval results and live production behavior, from distribution differences or stale test sets. It is why shadow traffic exists.
**Usage:** "The offline-online gap was the whole story: real prompts look nothing like the eval set."
**Related:** Offline evaluation, Online evaluation, Distribution shift
