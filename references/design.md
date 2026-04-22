# Design Laws

## YAGNI (You Aren't Gonna Need It)
**"Don't add functionality until it is necessary."** (Junior)

Resist speculative hooks, config flags, and abstraction for hypothetical future needs. Requires confidence in refactoring (tests, CI) so you trust you can add things later.

**Examples:** Skip the plugin framework; build the needed export format; avoid "in case we need it" config toggles.

**Origin:** Extreme Programming, late 1990s, promoted by Ron Jeffries; formalized in *Extreme Programming Installed* (2001).

**Related:** KISS, DRY, Premature Optimization, Gall's Law.

## DRY (Don't Repeat Yourself)
**"Every piece of knowledge must have a single, unambiguous, authoritative representation."** (Junior)

About duplicated *intent*, not duplicated *syntax*. Two lookalike blocks with different reasons to change should stay separate. Applies to code, schemas, tests, docs, config.

**Origin:** Hunt & Thomas, *The Pragmatic Programmer* (1999). XP's "Once and Only Once" is the same idea.

**Caution:** Premature DRY couples unrelated concepts and creates worse maintenance pain than duplication.

## KISS (Keep It Simple, Stupid)
**"Designs and systems should be as simple as possible."** (Junior)

"Each line of code has the potential to cause an error." Prefer boring, obvious solutions. Hoare: "There are two ways of constructing a software design: One way is to make it so simple that there are obviously no deficiencies, and the other way is to make it so complicated that there are no obvious deficiencies."

**Origin:** Kelly Johnson, Lockheed Skunk Works, 1960s — designs had to be repairable by field mechanics with basic tools.

## SOLID Principles
**"5 OO guidelines for maintainable, scalable code."** (Mid-Level)

- **S — Single Responsibility:** one reason to change per class.
- **O — Open/Closed:** open for extension, closed for modification.
- **L — Liskov Substitution:** subclasses substitute cleanly for parents.
- **I — Interface Segregation:** don't force clients to depend on interfaces they don't use.
- **D — Dependency Inversion:** depend on abstractions, not concretions.

**Over-application risk:** "AbstractFactoryFactory" — too many thin interfaces hide rather than clarify.

**Origin:** Robert C. Martin (principles); Michael Feathers coined the SOLID acronym (~2004). Drew from Meyer, Liskov, Xerox PARC.

## Law of Demeter
**"An object should only interact with its immediate friends, not strangers."** (Mid-Level)

Also "Principle of Least Knowledge." Call methods only on: self, direct components, parameters, objects you create. Avoid chains like `a.getB().getC().doSomething()`.

**Dot-counting heuristic:** ≥2 dots through getters = likely violation. Fix by exposing a method on the immediate neighbor.

**Origin:** Demeter Project, Northeastern Univ., ~1987 (Holland, Lieberherr et al.).

## Principle of Least Astonishment (POLA)
**"Software and interfaces should behave in a way that least surprises users and other developers."** (Mid-Level)

Match the caller's mental model. `deleteFile()` deletes; `toString()` returns readable text; `isReady` is a boolean. Sensible defaults, conventional naming, no hidden global mutation.

**Unix equivalent:** Eric Raymond's "Rule of Least Surprise" in *The Art of Unix Programming*.

**Origin:** Traced to PL/I docs (~1967), explicitly stated in 1972 language-design writing.
