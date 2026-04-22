# Architecture Laws

## Conway's Law
**"Organizations design systems that mirror their own communication structure."** (Senior)

Software architecture reflects the org chart: frontend/backend/DB teams → three-tier systems; small distributed teams → modular services; monolithic teams → monoliths. Counter via the **Inverse Conway Maneuver**: restructure the org to match the target architecture.

**Examples:** Amazon's two-pizza teams produced service-oriented architecture. Spotify's Squads/Tribes/Chapters model organizes around features rather than technologies.

**Origin:** Melvin Conway, 1967 paper "How Do Committees Invent?" Popularized by Fred Brooks in *The Mythical Man-Month*.

## Hyrum's Law
**"With a sufficient number of API users, all observable behaviors of your system will be depended on by somebody."** (Senior)

Documentation is the intended contract; implementation is the de facto contract. Every observable side effect, error message, timing, or bug becomes someone's dependency at scale.

**Examples:** Microsoft preserves quirky bugs in Windows for backward compat. A library docs say "unordered return" but actually sorts — users depend on the sort.

**Origin:** Hyrum Wright (Google) c. 2011. Formalized in *Software Engineering at Google*.

## Gall's Law
**"A complex system that works is invariably found to have evolved from a simple system that worked."** (Senior)

Start with an MVP and grow incrementally. Designing full complexity up front fails because you haven't validated assumptions. Common advice: "start with a monolith, extract services later."

**Examples:** Facebook began as a Harvard directory. Microservices guidance: start monolith, extract services as boundaries prove out.

**Origin:** John Gall, *Systemantics* (1975), later retitled *The Systems Bible* (2002).

## Law of Leaky Abstractions
**"All non-trivial abstractions, to some degree, are leaky."** (Mid-Level)

No library/framework perfectly hides its internals. Leaks appear as performance cliffs, surprising errors, or edge-case bugs. Abstractions are still necessary; just document the leaks and expect to debug through them.

**Examples:** Garbage collection → memory leaks via lingering refs. ORMs → SQL perf debugging. HTTP → latency/packet loss. TCP → timeouts on bad networks.

**Related:** Box's "All models are wrong, but some are useful."

## Tesler's Law (Conservation of Complexity)
**"Every application has an inherent amount of irreducible complexity that can only be shifted, not eliminated."** (Senior)

Design trade-off is *who* bears the complexity. Simple UX ↔ complex engineering. Simple code ↔ complex user workflows. Good design shifts complexity away from users.

**Examples:** Calendly vs email coordination. Stored procedures vs app logic.

**Origin:** Larry Tesler (Apple Lisa, GUI pioneer).

## CAP Theorem
**"A distributed system can guarantee only two of: consistency, availability, and partition tolerance."** (Senior)

Because partitions are inevitable, you really choose between C and A during partitions. MongoDB = CP (blocks writes during partition). Cassandra = AP (serves possibly-stale reads). DNS = AP.

**Origin:** Eric Brewer, 2000. Formalized by Gilbert & Lynch, 2002.

## Second-System Effect
**"Small, successful systems tend to be followed by overengineered, bloated replacements."** (Senior)

v1 succeeded *because* of its constraints. v2 teams, now confident, try to add every deferred feature and edge case; complexity wrecks it.

**Examples:** Netscape → Mozilla Suite rewrite. Startup MVP → microservices rebuild.

**Origin:** Fred Brooks, *The Mythical Man-Month* (1975). Closely related to YAGNI and Gall's Law.

## Fallacies of Distributed Computing
**8 false assumptions about networks.** (Senior)

1. Network is reliable. 2. Latency is zero. 3. Bandwidth is infinite. 4. Network is secure. 5. Topology doesn't change. 6. One admin. 7. Transport cost is zero. 8. Network is homogeneous.

Treating remote calls like local ones is the core failure. Defensive design: retries, timeouts, caching, security protocols, discovery.

**Origin:** L. Peter Deutsch (Sun, ~1994). 8th added by James Gosling.

## Law of Unintended Consequences
**"Whenever you change a complex system, expect surprise."** (Senior)

Outcomes: unexpected benefits, detrimental side effects, or perverse results that worsen the original issue. Mental models are always incomplete.

**Examples:** Debug logging fills disk and crashes server. Engagement-optimizing algorithm amplifies misinformation. Fixing a bug breaks code that depended on it.

**Origin:** Robert K. Merton (sociology).

## Zawinski's Law
**"Every program attempts to expand until it can read mail."** (Senior)

Feature creep is the default state of successful software. Platformization pressure mounts as users spend more time in the app. Resisting sprawl is a deliberate act.

**Examples:** Netscape → Communicator (browser + email + news + editor). Slack → voice/video/files/bots. GitHub → issues + projects + CI + packages.

**Origin:** Jamie Zawinski (jwz) at Netscape, ~1995. Related: Second-System Effect, YAGNI.
