# Teams Laws

## Brooks's Law
**"Adding manpower to a late software project makes it later."** (Mid-Level)

Onboarding cost + communication paths (n²) usually outweigh new hires' contribution on a late project. Brooks: "You cannot get a baby in one month by impregnating nine women." Fix lateness via scope or timeline, not headcount.

**Little's Law connection:** Adding people raises WIP without increasing throughput, so lead time extends.

**Origin:** Fred Brooks, *The Mythical Man-Month* (1975), from managing IBM OS/360.

## Dunbar's Number
**"~150 stable relationships is the cognitive ceiling."** (Senior)

Nested layers: ~5 intimate, ~15 trusted, ~50 close collaborators, ~150 stable bonds. Engineering orgs start needing formal structure / subdivision around 100–150 people. Effective collaborative units are much smaller (5–10).

**Examples:** Startups report culture-shift around 150 employees. Linux kernel: thousands of contributors but structured into smaller subsystem teams. Amazon two-pizza teams.

**Origin:** Robin Dunbar, 1992 paper; *Grooming, Gossip, and the Evolution of Language*.

## The Ringelmann Effect
**"Individual productivity decreases as group size increases."** (Mid-Level)

Social loafing + coordination overhead + lower personal accountability. Diminishing or negative per-person returns past a threshold.

**Examples:** 3-person brainstorms outperform 15-person. 10 devs on one module burn time on merges. Amazon's Two-Pizza Rule: 4 people = 6 relationships; 6 = 15.

**Origin:** Max Ringelmann (1913 rope-pulling studies). Psychology later formalized "social loafing."

## Price's Law
**"The square root of the total number of participants does 50% of the work."** (Senior)

30-contributor project: ~5 people produce half the output. 7,500 employees: ~87 core contributors. More extreme than Pareto for larger groups. Implications: hire for quality, retain the √N core, avoid burnout among them.

**Origin:** Derek de Solla Price, *Little Science, Big Science* (1963).

## Putt's Law
**"Those who understand technology don't manage it, and those who manage it don't understand it."** (Senior)

Corollary: "Every technical hierarchy, in time, develops a competence inversion." Non-technical managers impose unrealistic deadlines; expert engineers get excluded from strategy. CTO/tech lead roles are bridges. Early-stage companies avoid this because founders do both.

**Origin:** *Putt's Law and the Successful Technocrat* (1981), pseud. Archibald Putt. Related to Peter Principle and Dilbert Principle.

## Peter Principle
**"In a hierarchy, every employee tends to rise to their level of incompetence."** (Mid-Level)

Promotion for current performance doesn't test fitness for the new role. Classic: top engineer → bad manager. Healthy orgs: dual IC/management tracks, management training, rotations before permanent promotion.

**Origin:** Laurence J. Peter, *The Peter Principle* (1969).

## Bus Factor
**"Min number of team members whose loss would kill the project."** (Mid-Level)

Low (1–2) = dangerous. High (5+) = resilient. Raise it via pair programming, docs, code review, rotation.

**Examples:** left-pad NPM incident (bus factor of 1). Sole DBA holding all backup/schema knowledge.

**Related — Dead Sea Effect** (Bruce Webster, 2008): dysfunctional orgs lose skilled people first; knowledge concentrates in those who stay because they can't leave.

## Dilbert Principle
**"Companies tend to promote incompetent employees to management to limit the damage they can do."** (Senior)

The cynical twin of the Peter Principle. Whereas Peter says *competent* people rise until incompetent, Dilbert says *incompetents* are promoted *because* they're incompetent — to get them out of real work. Accumulates non-credible leadership. Countered by dual career tracks.

**Origin:** Scott Adams, *The Dilbert Principle* (1996).
