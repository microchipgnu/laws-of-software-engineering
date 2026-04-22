# Decision Laws

## Dunning-Kruger Effect
**"The less you know about something, the more confident you tend to be."** (Junior)

Low skill → unaware of unknowns → overconfidence. Skill growth first *lowers* confidence (valley of despair), then rebuilds it on real knowledge. Experts speak in ranges and trade-offs.

**Mirror — Impostor Syndrome:** skilled people underestimate themselves because they see the complexity.

**Origin:** Dunning & Kruger, Cornell, 1999.

## Hanlon's Razor
**"Never attribute to malice that which is adequately explained by stupidity or carelessness."** (Junior)

Bugs > sabotage; misconfigs > conspiracies. Security contexts still warrant malice models, but for routine dev/ops work, start with simpler explanations.

**Origin:** Robert J. Hanlon, 1980. Echoes of Napoleon and Goethe.

## Occam's Razor
**"The simplest explanation is often the most accurate one."** (Junior)

Prefer fewer assumptions. Debug via typos and config before blaming compiler regressions. Einstein refinement: "Everything should be made as simple as possible, but not simpler."

**Origin:** William of Ockham, 14th c. "Plurality should not be posited without necessity."

## Sunk Cost Fallacy
**"Sticking with a choice because you've invested time or energy in it, even when walking away helps you."** (Mid-Level)

Past costs are irrelevant to future decisions. Decide on forward expected value. Pre-mortems and explicit decision points ("if we don't hit X by Q-end, we stop") help teams escape the trap. Google's willingness to kill products illustrates the counter-pattern.

**Origin:** Economics; popularized in behavioral econ by Kahneman, Tversky, Thaler (c. 1980).

## The Map Is Not the Territory
**"Our representations of reality are not the same as reality itself."** (Mid-Level)

Requirements docs, architecture diagrams, and mental models are maps. Production is the territory. Plan with models; adjust when reality contradicts them. Box: "All models are wrong, but some are useful."

**Examples:** Kafka design assumed reliable network; prod needed retries. DB capacity modeled at 10k qps delivered 5k under real query patterns.

**Origin:** Alfred Korzybski, *Science and Sanity* (1933).

## Confirmation Bias
**"A tendency to favor information that supports our existing beliefs or ideas."** (Mid-Level)

Classic debugging trap: fixate on suspect module A, ignore module B. Countered by adversarial reviewers, "what would falsify this?" checks, A/B tests, rotating a devil's advocate.

**Origin:** Peter Cathcart Wason, 1960 rule-discovery experiments.

## The Hype Cycle & Amara's Law
**"We overestimate a technology's short-term impact and underestimate its long-term impact."** (Mid-Level)

Gartner Hype Cycle: Peak of Inflated Expectations → Trough of Disillusionment → Slope of Enlightenment → Plateau of Productivity. Combine stable, boring tech with targeted bets on maturing tech.

**Examples:** AI (1960s boom → winter → 2020s transformation). Microservices (silver bullet → operational pain → context-appropriate adoption).

**Origin:** Roy Amara (IFTF). Gartner's Jackie Fenn formalized the cycle, 1995.

## The Lindy Effect
**"The longer something has been in use, the more likely it is to continue being used."** (Mid-Level)

For non-perishables (ideas, tech, tools), age predicts remaining life. Favor boring, battle-tested tech over trend-chasing. Most "new" things are resurrected old things.

**Examples:** COBOL (1959) still runs 70–80% of global financial transactions. SQL (1970s) outlasts most frameworks. JavaScript (25+ yr) outlasts Angular/Ember/Knockout.

**Origin:** Albert Goldman, 1964 (Lindy's Delicatessen). Popularized by Nassim Taleb in *The Black Swan* and *Antifragile*.

## First Principles Thinking
**"Breaking a complex problem into its most basic components and then building up from there."** (Mid-Level)

Instead of reasoning by analogy ("Framework Y is what everyone uses"), decompose to fundamentals and rebuild. High leverage for transformative rethinks; expensive for everyday problems where analogy already works.

**Examples:** SpaceX — rocket raw materials cost << finished price → reusable rockets. Building an analytics stack on open source instead of licensing proprietary tools.

**Origin:** Aristotle; Descartes; modern advocacy via Elon Musk.

## Inversion
**"Solving a problem by considering the opposite outcome and working backward from it."** (Mid-Level)

For every goal, also ask "what would guarantee failure?" Pre-mortems, chaos engineering, threat modeling, TDD (write failing test first).

**Examples:** Netflix Chaos Monkey randomly kills servers in prod. Stoic *premeditatio malorum*.

**Origin:** Carl Gustav Jacobi: "Invert, always invert." Popularized in decision-making by Charlie Munger.

## Pareto Principle (80/20 Rule)
**"80% of the problems result from 20% of the causes."** (Junior)

Non-uniform impact distributions are everywhere — bugs, features used, perf bottlenecks, defect-prone modules. Prioritize the vital 20%.

**Examples:** Microsoft: ~20% of bugs caused 80% of crashes; 1% caused ~50%. 50-feature apps typically see 10% of features drive 80%+ of usage.

**Origin:** Vilfredo Pareto, 1906 (wealth distribution). Juran applied it to quality as "vital few, trivial many."

## Cunningham's Law
**"The best way to get the correct answer on the Internet is not to ask a question, it's to post the wrong answer."** (Junior)

Assertions invite engagement; questions invite silence. Share a draft, a wrong hypothesis, or a PR — people will correct you faster than they'll answer an open-ended question. French proverb: "Preach the false to know the true."

**Origin:** Named after Ward Cunningham (first wiki). Formulated by Steven McGeady; articulated publicly in a 2010 NYT blog comment.
