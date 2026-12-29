# Engineering laws and biases

Sayings, laws and thinking traps that developers quote when they discuss software and teams.

### Parkinson's law
**Meaning:** The observation that work expands to fill the time available for it. Teams answer it with small batches and timeboxes, not with impossible deadlines.
**Usage:** "Give it a month and it takes a month, Parkinson's law, so let's timebox it to a week."
**Related:** timeboxing, Hofstadter's law, bikeshedding, sprint
**Plain:** A task takes as long as the time you allow for it.
**Simple:** A small suitcase and a big one: both end up full.

### Hofstadter's law
**Meaning:** A half-serious rule: it always takes longer than you expect, even when you take the law into account.
**Usage:** "I doubled the estimate and still missed it, Hofstadter's law."
**Related:** ninety-ninety rule, Parkinson's law, story points, Brooks's law
**Plain:** Things take longer than planned, even if you planned for that.
**Simple:** Leaving early because you're always late, and still arriving late.

### ninety-ninety rule (90-90 rule)
**Meaning:** A saying that the first 90 percent of the code takes the first 90 percent of the time, and the last 10 percent takes the other 90 percent. Error handling, edge cases and polish are what the early demo hides.
**Usage:** "The demo works, so by the ninety-ninety rule we're about half done."
**Related:** Hofstadter's law, edge case, proof of concept, definition of done
**Plain:** The last small part of a project takes as long as everything before it.
**Simple:** Moving house: the furniture is gone by noon, the odds and ends take all week.

### Pareto principle (80/20 rule)
**Meaning:** The observation that a large share of effects often comes from a small share of causes, such as most crashes from a few bugs. The exact numbers vary, so measure before relying on them.
**Usage:** "Pareto principle: three queries cause most of the load, start there."
**Related:** hot path, bottleneck, RICE score, profiling
**Plain:** A few causes often lead to most of the results.
**Simple:** Owning forty shirts and wearing the same eight.

### Chesterton's fence
**Meaning:** The principle of not removing something until you know why it was put there. Strange-looking code may guard against a problem nobody remembers.
**Usage:** "Chesterton's fence, check the blame for that sleep before you delete it."
**Related:** legacy code, blame, refactoring, ADR
**Plain:** Find out why something exists before you get rid of it.
**Simple:** A fence across an empty field looks silly until the bull appears.

### Gall's law
**Meaning:** The observation that complex systems that work have grown out of simple systems that worked, while complex ones designed from scratch rarely work.
**Usage:** "Gall's law says ship the one-queue version first, then grow it."
**Related:** walking skeleton, MVP, second-system effect, KISS
**Plain:** Big things that work started as small things that worked.
**Simple:** Learning to juggle: three balls after two, never seven on the first day.

### Linus's law
**Meaning:** The claim, named after the creator of Linux, that given enough eyeballs all bugs are shallow. It holds only where people really look, and serious bugs have survived for years in popular projects.
**Usage:** "Linus's law needs reviewers, and this library has one maintainer."
**Related:** open source software, code review, maintainer, bus factor
**Plain:** The more people look at a problem, the sooner someone sees the answer.
**Simple:** A crowd searching for a lost ring finds it faster, if they actually look down.

### Wirth's law
**Meaning:** The observation that software gets slower faster than hardware gets faster. Added layers and features can eat up the gains of new machines.
**Usage:** "A chat app using a gigabyte of memory is Wirth's law in action."
**Related:** Moore's law, performance budget, bundle size, premature optimization
**Plain:** Programs grow so heavy that faster computers do not feel faster.
**Simple:** A wider road that fills with cars until the trip takes as long as before.

### Occam's razor
**Meaning:** The principle of preferring the explanation that needs the fewest assumptions. In debugging, suspect your last change before you suspect the compiler; it is a guide for the order of checks, not proof.
**Usage:** "Occam's razor: it's a typo in the config, not a kernel bug."
**Related:** bisection, root cause analysis, KISS, Hanlon's razor
**Plain:** Try the simplest explanation first.
**Simple:** Hoofbeats outside: think horse before zebra.

### Hanlon's razor
**Meaning:** The advice not to assume malice when carelessness or missing information explains something well enough. It helps in reviews and incident talks, though security work must still consider intent.
**Usage:** "Hanlon's razor, they probably just didn't see your review comment."
**Related:** Occam's razor, blameless postmortem, code review norms, postmortem
**Plain:** Do not think someone is being mean when it may just be a mistake.
**Simple:** A neighbour's car blocking yours usually means a hurried morning, not a feud.

### Murphy's law
**Meaning:** The saying that anything that can go wrong will go wrong. As a design attitude it means assuming that disks fill, networks fail and users click twice.
**Usage:** "Murphy's law, so test the restore before we need it."
**Related:** defensive programming, fault tolerance, edge case, chaos engineering
**Plain:** If something can go wrong, sooner or later it will.
**Simple:** The toast that always lands butter side down.

### second-system effect
**Meaning:** The observation that the successor to a small, successful system tends to be overloaded with everything left out the first time. Rewrites are a common place to meet it.
**Usage:** "The rewrite has a plugin engine nobody asked for, pure second-system effect."
**Related:** scope creep, overengineering, Gall's law, YAGNI
**Plain:** The follow-up to something simple often gets far too big.
**Simple:** A hit song followed by a triple album.

### not invented here (NIH syndrome)
**Meaning:** The tendency to reject outside solutions and build your own mainly because the others come from elsewhere. Sometimes building is right, but then for reasons that can be written down.
**Usage:** "We wrote our own date library, classic not invented here."
**Related:** build vs buy, technical decision, open source software, total cost of ownership
**Plain:** Refusing a good solution only because someone else made it.
**Simple:** Carving your own spoon while a drawer full of spoons stands open.

### cargo cult programming
**Meaning:** Copying code, settings or rituals without understanding why they exist, hoping for the same result. The parts may do nothing, or do harm in a different setting.
**Usage:** "That retry decorator is cargo cult programming, the function never fails."
**Related:** vibe coding, boilerplate code, Chesterton's fence, code review
**Plain:** Copying what others do without knowing what it is for.
**Simple:** Wearing a chef's hat and expecting the soup to taste better.

### worse is better
**Meaning:** The idea that a simple, incomplete design that is easy to implement can spread faster and win over a more correct but complex one.
**Usage:** "Worse is better: plain text files beat our beautiful schema because everyone could use them."
**Related:** KISS, Unix philosophy, MVP, trade-off
**Plain:** A simple thing that mostly works can beat a perfect one that is hard to make.
**Simple:** A bicycle available today beats the ideal car that is still being designed.

### sunk cost fallacy
**Meaning:** Continuing with something because of the time or money already spent, although only future costs and benefits should count.
**Usage:** "We've spent six months on it isn't a reason, that's the sunk cost fallacy."
**Related:** opportunity cost, business pivot, technical spike, tech debt
**Plain:** Sticking with a bad choice because you have already put so much into it.
**Simple:** Finishing an awful meal just because you paid for it.

### opportunity cost
**Meaning:** The value of the best alternative you give up by choosing something. In engineering, every week on one feature is a week not spent on another.
**Usage:** "The migration is only three weeks, but the opportunity cost is the launch."
**Related:** sunk cost fallacy, build vs buy, RICE score, trade-off
**Plain:** What you miss out on by doing this instead of something else.
**Simple:** Spending your one free evening at the cinema means missing the concert.

### survivorship bias
**Meaning:** Drawing conclusions only from cases that made it through, while the failures are invisible. Asking current users why they stay says nothing about why others left.
**Usage:** "We only surveyed active customers, that's survivorship bias."
**Related:** user research, customer churn, sampling, statistical significance
**Plain:** Learning only from the winners because the losers are not around to ask.
**Simple:** Judging old buildings by the ones still standing: the bad ones collapsed long ago.
