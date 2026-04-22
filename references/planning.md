# Planning Laws

## Knuth's Premature Optimization Principle
**"Premature optimization is the root of all evil."** (Junior)

Full quote: "We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil. Yet we should not pass up our opportunities in that critical 3%." Sequence: make it work → make it right → make it fast (if needed). Profile first; ~20% of code usually consumes 80% of runtime.

**Example:** Two days of bit-manipulation on a function that runs once at startup.

**Origin:** Donald Knuth, "Structured Programming with Go To Statements," *ACM Computing Surveys*, 1974.

## Parkinson's Law
**"Work expands to fill the time available for its completion."** (Junior)

Generous deadlines invite procrastination, scope creep, and gold-plating. Tight-but-realistic deadlines focus effort. Agile time-boxing counteracts.

**Examples:** Month-long assignment drifts; same task with a week concludes in a week. All-day meetings vs 2-hour meetings on the same agenda.

**Watch:** Overcorrecting toward aggressive deadlines triggers Hofstadter's Law and burnout.

**Origin:** Cyril Parkinson, *The Economist*, 1955.

## The Ninety-Ninety Rule
**"The first 90% of the code accounts for the first 90% of development time; the remaining 10% accounts for the other 90%."** (Mid-Level)

Integration, edge cases, perf, and bug-fixing consume as much time as the visible build. The comic 180% captures real underestimation, not a math error.

**Examples:** Mobile app's "one-month buffer" becomes three months once integration testing starts.

**Origin:** Tom Cargill (Bell Labs); popularized by Jon Bentley, ACM *Bumper-Sticker Computer Science*, Sep 1985.

## Hofstadter's Law
**"It always takes longer than you expect, even when you take into account Hofstadter's Law."** (Junior)

Self-referential: awareness of the bias doesn't remove it. Hidden complexity, integration, and requirement churn consistently break estimates. Buffers never seem enough.

**Heuristic:** 2-minute tasks run immediately; small tasks estimate as 1 hour; multi-hour work as a full day.

**Origin:** Douglas Hofstadter, *Gödel, Escher, Bach* (1979).

**Counterbalance:** Parkinson's Law — excess buffering invites its own waste.

## Goodhart's Law
**"When a measure becomes a target, it ceases to be a good measure."** (Senior)

Strathern's popular phrasing. Setting metrics as goals causes optimization for the metric, not the underlying outcome. Use multiple metrics; keep judgment in the loop.

**Software gaming examples:** lines of code, tickets closed, coverage %, trivial test counts, AI token throughput ("tokenmaxxing").

**Related — Cobra Effect:** British bounty on cobras → people bred cobras. Perverse incentives.

**Origin:** Charles Goodhart (monetary policy).

## Gilb's Law
**"Anything you need to quantify can be measured in some way better than not measuring it."** (Mid-Level)

Counterbalance to Goodhart. Don't abandon measurement just because the perfect metric doesn't exist. Use imperfect proxies — deployment frequency, lead time, complexity, incident rate — to replace blindness.

**Pairing with Goodhart:** Gilb says *measure*; Goodhart says *don't hardwire the measure into incentives*. Use metrics for awareness, not as targets that print money.

**Origin:** Tom Gilb (Planguage, evolutionary project management).
