# Quality Laws

## Boy Scout Rule
**"Leave the code better than you found it."** (Junior)

Incremental cleanup beats scheduled big-bang refactors. Rename a variable, extract a helper, delete dead TODOs whenever you visit code. Google's "If you touch it, you own it" embodies this. Counters Broken Windows.

**Origin:** Adapted from the Scouts by Robert C. Martin in *Clean Code* (2008).

## Murphy's Law / Sod's Law
**"Anything that can go wrong will go wrong."** (Junior)

Defensive coding imperative: validate inputs, handle exceptions, plan for null/empty/malformed/missing. Production finds every edge case you didn't cover. "Sod's Law" is the British variant.

**Examples:** Unvalidated form gets a 10,000-char unicode string. Critical servers fail on the on-call's day off.

**Origin:** Edward A. Murphy Jr., 1949 rocket sled engineer.

## Postel's Law
**"Be conservative in what you do, be liberal in what you accept from others."** (Mid-Level)

Strict when *sending*, lenient when *receiving*. Built the web's interoperability (browsers parse broken HTML). Modern caveat: leniency can mask upstream bugs and create security holes.

**Origin:** Jon Postel, RFC 760 (TCP, 1980).

## Broken Windows Theory
**"Don't leave broken windows (bad designs, wrong decisions, or poor code) unrepaired."** (Mid-Level)

Unaddressed quality issues signal that quality is optional, accelerating entropy. Fix early; maintained codebases attract continued care.

**Software entropy:** systems drift toward disorder without active maintenance.

**Origin:** Wilson & Kelling (criminology, 1982); brought to software by Hunt & Thomas, *The Pragmatic Programmer* (1999).

## Technical Debt
**"Technical Debt is everything that slows us down when developing software."** (Junior)

Shortcuts = loans; principal = fix work; interest = daily drag + bugs + workarounds. Intentional, managed debt is fine (market timing, prototypes). Unmanaged debt compounds.

**Repayment:** refactoring, tests, design improvement.

**Origin:** Ward Cunningham, OOPSLA 1992, explaining to management why refactoring time was needed.

## Linus's Law
**"Given enough eyeballs, all bugs are shallow."** (Mid-Level)

Works only with an *active* reviewing community. Open source ≠ automatic quality.

**Counterexamples:** Heartbleed (2014) sat undetected 2 years in OpenSSL. xz backdoor.

**Origin:** Eric S. Raymond, *The Cathedral and the Bazaar* (1997), named for Linus Torvalds.

## Kernighan's Law
**"Debugging is twice as hard as writing the code in the first place."** (Junior)

Implication: "Therefore, if you write the code as cleverly as possible, you are, by definition, not smart enough to debug it." Favor readable, structured code over showy one-liners.

**Origin:** Kernighan & Plauger, *The Elements of Programming Style* (1974/78).

## Testing Pyramid
**"Many fast unit tests, fewer integration tests, a few UI/E2E tests."**

Costs rise up the pyramid (speed, flakiness, maintenance). Inverted pyramid = slow, brittle CI.

**Beyoncé Rule (Google):** "If you liked it, you should put a test on it." Missing-test ownership goes to the change that lands breakage.

**Origin:** Mike Cohn, *Succeeding with Agile* (2009).

## Pesticide Paradox
**"Repeatedly running the same tests becomes less effective over time."** (Mid-Level)

Fixed test suites catch fewer new bugs as code evolves — software builds "immunity." Refresh tests, add exploratory testing, post-mortem escaped bugs into new cases.

**Origin:** Boris Beizer; one of the ISTQB seven principles of testing.

## Lehman's Laws of Software Evolution
**"Software that reflects the real world must evolve, and that evolution has predictable limits."** (Senior)

Eight laws (1974–1990s, from studying IBM OS/360):
1. Continuing Change 2. Increasing Complexity 3. Self-Regulation 4. Conservation of Organizational Stability 5. Conservation of Familiarity 6. Continuing Growth 7. Quality Degradation 8. Feedback System

Implications: no "done," tech debt is natural, per-release throughput is bounded, maintenance costs scale with age.

## Sturgeon's Law
**"90% of everything is crap."** (Junior)

Extreme Pareto. Most code, features, and ideas produce little value. "10x engineer" ≠ 10x output — it's 10x impact from picking the vital 10%.

**Examples:** 100-feature app → 10 features drive usage. Most quarterly proposals don't pay off.

**Origin:** Theodore Sturgeon, 1957, responding to "sci-fi is mostly crap."
