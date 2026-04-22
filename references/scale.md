# Scale Laws

## Amdahl's Law
**"The speedup from parallelization is limited by the fraction of work that cannot be parallelized."** (Senior)

If `s` = serial fraction, max speedup approaches `1/s`. 10% serial → 10× cap. 50% serial → 2× cap. Applies beyond CPUs: shared DBs, auth services, centralized decision-making.

**Examples:** Adding app servers doesn't help if all traffic hits one DB. Splitting a monolith into microservices fails if every request still serializes through billing/auth.

**Optimization strategy:** remove serial bottlenecks *before* scaling parallelism.

**Origin:** Gene Amdahl, AFIPS, 1967.

## Gustafson's Law
**"It is possible to achieve significant speedup in parallel processing by increasing the problem size."** (Senior)

Optimistic counter to Amdahl. Real workloads don't stay fixed — given more cores, you tackle bigger problems. Serial fraction shrinks relative to the expanded parallel workload, enabling near-linear scaled speedup.

**Examples:** Climate models raise resolution with more CPUs. MapReduce/Spark split across more nodes. 10M records across 10 machines in 1 hour ≈ 6 minutes on 1 machine per record.

**Origin:** Gustafson & Barsis, "Reevaluating Amdahl's Law," Sandia, 1988.

**Pairing:** Amdahl bounds fixed-size parallelism; Gustafson says design so workloads scale with resources.

## Metcalfe's Law
**"The value of a network is proportional to the square of the number of users."** (Senior)

5 nodes → 10 pairwise connections; 12 nodes → 66. Drives network-effect tipping points; in reverse, drives death spirals as users leave.

**Examples:** Early Facebook was useless with 10 users, invaluable at 10M. Messaging apps (WhatsApp, WeChat) same story.

**Contrasts:**
- **Sarnoff's Law** — broadcast value scales linearly with audience.
- **Reed's Law** — group-forming networks (Slack, Discord) scale exponentially (2ⁿ) because every subset can become a group.

**Origin:** Robert Metcalfe, ~1980, re: Ethernet adoption.
