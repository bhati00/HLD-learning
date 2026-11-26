# 11 — CAP Theorem

Spine: Hello Interview's [CAP Theorem](https://www.hellointerview.com/learn/system-design/core-concepts/cap-theorem). Structured as a learning path: each section answers the question the previous one raises. Extra depth (quorums, PACELC, what "CP/AP" really means for real databases) is standard industry knowledge.

---

## 0. The one idea (read this last, understand it first through §1-§5)

**When the network between your nodes breaks (a partition), you must pick: refuse some requests (stay consistent) or answer with possibly stale data (stay available). Partitions are unavoidable, so CAP is really "C or A, *during a partition*".**

It answers: *"If nodes can't talk to each other, what should the system do?"*

Interview framing: *"Does every read need to see the latest write? If yes → consistency. If a few seconds of staleness is fine → availability."*

Depth expected: mid-level = define C/A/P, partition tolerance is mandatory, pick C or A per system with a reason. Senior/staff = pick per feature, consistency spectrum (causal, read-your-writes, eventual), quorums, latency trade-off even without partitions (PACELC).

---

## 1. Warm-up: why is this a problem only for distributed systems?

One server, one database: there is one copy of the data. Every read sees the last write. No dilemma.

Once data is **replicated** across nodes (for scale or fault tolerance), copies can disagree:

```
 USA node  <-- replication -->  Europe node
```

Normally a write on the USA node is copied to Europe within milliseconds. The question is what happens when that copy step **cannot happen**.

---

## 2. The three properties

| Letter | Name | Plain meaning |
|---|---|---|
| **C** | Consistency | Every read returns the **most recent write** (or an error). All nodes look like one copy. |
| **A** | Availability | Every request to a **non-failing** node gets a (non-error) response. It may be stale. |
| **P** | Partition tolerance | The system keeps working even when messages between nodes are lost or delayed (network split). |

Two traps:

- **CAP "consistency" ≠ ACID "consistency".** ACID-C means "a transaction leaves the DB satisfying its constraints (FKs, unique, etc.)". CAP-C means "all replicas agree; reads see the latest write" (linearizability). Same word, different idea. Say which one you mean.
- **CAP "availability" ≠ "uptime 99.99%".** It means: a node that is up answers every request, even if it can't reach the others.

---

## 3. Why "pick 2 of 3" is misleading

The popular slogan says choose any two. In practice:

- **Networks fail.** Cables, switches, cross-region links, GC pauses, overloaded nodes that look dead. A distributed system **must** tolerate partitions. So **P is not optional**.
- A "CA" system only exists if the network never fails, i.e. a single node. Not distributed.

So the real choice is only:

```
Partition happens  →  CP (consistent, may refuse)   or   AP (available, may be stale)
No partition       →  you can have both C and A (normal operation)
```

CAP says nothing about normal operation. It describes the trade-off **while the network is broken**.

---

## 4. Worked example: profile name across two regions

Two servers, USA and Europe. User A (USA) changes their display name from `Alice` to `Alicia`. User B (Europe) views the profile.

**Normal:** USA writes, replicates to Europe, B sees `Alicia`.

**Partition:** the USA ↔ Europe link goes down. A updates the name in USA. B asks Europe.

| Choice | What Europe does | B sees | Property kept |
|---|---|---|---|
| **Option A (CP)** | "I can't confirm I'm up to date" → returns an **error** (or blocks) | Error | Consistency |
| **Option B (AP)** | Returns what it has | `Alice` (stale) | Availability |

For a display name, stale beats an error. **AP**.

When the partition heals, replicas **reconcile** (replay writes, last-write-wins, version vectors, CRDTs…). That's *eventual consistency*.

---

## 5. How to decide: one question

> **"Would it be catastrophic if users briefly saw inconsistent data?"**
> Yes → **consistency**. No → **availability**.

### Choose consistency (CP) when stale or conflicting data causes real damage

| System | Why |
|---|---|
| Ticket / seat booking | Two people book seat 6A during a split → double-booking |
| E-commerce inventory (last toothbrush) | Oversell |
| Payments, bank balances | Wrong balance, double spend |
| Stock order book | Trades at wrong prices |

Cost: during a partition some requests **fail or block**; higher latency (must coordinate with other nodes).

### Choose availability (AP) when stale data is tolerable

| System | Why |
|---|---|
| Social media profile / feed | Old picture for a few minutes is fine |
| Netflix / content catalogue | Old description is harmless |
| Yelp-style reviews, opening hours | Slightly stale > nothing |
| DNS | Designed for eventual consistency |

Cost: readers may see old data; concurrent writes may **conflict** and need resolution.

**Default:** most systems are AP. Pick CP only for the narrow parts that need it.

---

## 6. What each choice means for the design

### If you choose consistency
- **Distributed transactions / 2PC**: keep cache + DB (or multiple stores) in sync. Adds latency and complexity; blocks if the coordinator dies.
- **Single node (or single leader) for the source of truth**: avoids replication disagreement. Limits write scalability.
- **Synchronous replication / quorum reads+writes / consensus (Raft, Paxos)**: a write is acknowledged only after enough replicas have it; a node in the minority side of a split stops serving.
- **Tech:** PostgreSQL / MySQL (single primary), Google Spanner, DynamoDB with strongly consistent reads.

### If you choose availability
- **Multiple replicas with async replication**: serve reads from any replica even if behind.
- **CDC (change data capture)**: stream changes from the primary to replicas, caches, search index; they converge eventually.
- **Conflict resolution** for concurrent writes (last-write-wins, vector clocks, CRDTs).
- **Tech:** Cassandra, DynamoDB (multi-AZ / global tables, eventually consistent reads), Redis clusters (async replication).

Most modern databases are **tunable**: don't say "Cassandra is AP, full stop". Say "Cassandra defaults to availability, and I can raise the consistency level per query".

---

## 7. Quorums: the dial between C and A (extra depth)

With `N` replicas, write to `W` of them, read from `R`:

```
R + W > N   →  read set and write set overlap  →  reads see the latest write (strong-ish)
R + W ≤ N   →  may miss the latest write       →  eventual
```

Example `N = 3`:

| Config | Behaviour |
|---|---|
| `W=2, R=2` | Overlap guaranteed. Survives 1 node down. During a split, the side with <2 nodes can't serve → **CP-ish** |
| `W=1, R=1` | Fast and always available, but reads can be stale → **AP-ish** |
| `W=3, R=1` | Fast reads; any one node down blocks writes |

This is how Cassandra (`QUORUM`, `ONE`, `ALL`) and DynamoDB-style systems expose the trade-off.

---

## 8. Different consistency levels (the spectrum)

"Consistency" is not just on/off:

| Level | Guarantee | Example |
|---|---|---|
| **Strong** | Every read sees the latest write | Bank balance, seat booking |
| **Causal** | Causally related events appear in order for everyone | A comment never appears before the post it replies to |
| **Read-your-own-writes** | *You* always see your own updates; others may lag | Update profile, refresh, still see your change |
| **Eventual** | Replicas converge given time, no ordering guarantee meanwhile | DNS, like counts, most AP stores |

Cost goes down as you move down the table (strong is slowest, eventual is cheapest). Pick the weakest level that is still correct for the feature.

Cheap way to get read-your-writes on an AP system: after a write, route that user's reads to the primary / the same replica for a short window (sticky session), or pass a version token.

---

## 9. Pick per feature, not per system (senior-level)

A real system has both kinds of requirement:

| System | Needs consistency | Can be available/eventual |
|---|---|---|
| **Ticketmaster** | Booking / reserving a seat (no double-booking) | Browsing events, event descriptions |
| **Tinder** | Matching (both swipe right → both see the match) | Viewing profiles / photos |
| **E-commerce** | Checkout, stock decrement, payment | Product page, reviews, recommendations |
| **Chat** | Message ordering within a conversation | Presence / "last seen" |

Interview line: *"I'll make booking strongly consistent, backed by a single-leader SQL DB with transactions, and keep browsing eventually consistent with replicas and a cache."*

---

## 10. Beyond CAP: PACELC (extra depth)

CAP only talks about partitions, but latency vs consistency is a trade-off **all the time**:

> **If Partition → choose A or C. Else (normal) → choose Latency or Consistency.**

- Synchronous cross-region replication = consistent but slow (every write waits for a far-away ack).
- Async replication = fast but replicas lag.

Examples: Dynamo/Cassandra/Riak = PA/EL (available, low latency). Spanner, traditional single-primary RDBMS = PC/EC. Useful one-liner when an interviewer asks "why not just always be consistent?": *"Because it costs latency even when nothing is broken."*

---

## 11. Common misconceptions

- **"We pick two of three."** No: P is forced; the choice is C vs A during a partition.
- **"CP means unavailable."** Only the minority side / affected requests fail; most of the time the system is fully up.
- **"AP means inconsistent forever."** AP is *eventually* consistent once the partition heals.
- **"A database is CP or AP."** Often tunable per query, per table, or per configuration.
- **"Consistency = ACID C."** Different meaning (see §2).
- **"Single-region means no partitions."** Nodes in one datacenter can still be split by a bad switch, GC pause, or overloaded node.

---

## 12. When to bring it up in an interview

- **Always, early.** It belongs in **non-functional requirements**: right after functional requirements, state *"Does this system prioritise consistency or availability?"* and justify.
- It drives later choices: DB (SQL single-primary vs Cassandra/Dynamo), replication mode, caching strategy, whether you need distributed transactions.
- Revisit it in **deep dives** when a feature has a different need (booking vs browsing).

### Script
1. **Ask:** "If two replicas disagree, is that catastrophic for this feature?"
2. **State:** "Partitions will happen, so it's really C vs A during a partition."
3. **Decide (per feature):** "Booking/payment: consistency. Feed/profile/browse: availability, eventual consistency."
4. **Design consequence (C):** "Single-leader Postgres with transactions; reject writes on the minority side."
5. **Design consequence (A):** "Read replicas / cache with async replication; CDC to propagate; last-write-wins or idempotent merges for conflicts."
6. **Name the cost:** "Consistency costs latency and some failed requests; availability costs staleness and conflict handling."

**End with the trade-off:** "I'm choosing the weakest consistency that is still correct for each feature, to keep latency and availability as high as possible."

---

## 13. Worked example: Ticketmaster

| Concern | Decision |
|---|---|
| Reserve / book a seat | **CP.** Single-leader SQL (or row lock / distributed lock), one winner per seat; during a split, reject rather than risk double-booking |
| Browse events, search, descriptions | **AP.** Read replicas + cache + search index fed by CDC; stale by seconds is fine |
| Waiting room / high load | Accept degraded availability for booking to protect correctness |
| User's own booking confirmation | Read-your-own-writes: read from the primary right after booking |
| Trade-off | Booking path is slower and may return "try again"; browsing stays fast and up |

---

## 14. Interview cheat sheet

1. CAP: during a **partition**, choose **Consistency** (error/block) or **Availability** (maybe stale). Can't have both.
2. **P is mandatory** in any distributed system. "CA" only means a single node.
3. CAP-C = reads see latest write (linearizable). Not the same as ACID-C.
4. CAP-A = every non-failing node responds (maybe stale). Not the same as "high uptime".
5. Decision test: "Is brief inconsistency catastrophic?" Yes → C, no → A. Most systems → A.
6. **C examples:** booking, inventory, payments, order books. **A examples:** social, catalogue, reviews, DNS.
7. C design: single node/leader, 2PC, synchronous/quorum replication, consensus. Tech: Postgres, Spanner, DynamoDB strong reads.
8. A design: async replicas, CDC, conflict resolution, caches. Tech: Cassandra, DynamoDB multi-AZ, Redis cluster.
9. Quorum: `R + W > N` → strong reads; lower → eventual.
10. Spectrum: strong > causal > read-your-writes > eventual.
11. Decide **per feature** (booking vs browsing).
12. PACELC: even with no partition, consistency costs **latency**.
13. Bring it up in **non-functional requirements**, early.

---

## 15. Self-test

1. State C, A and P in one sentence each. How does CAP-C differ from ACID-C?
2. Why is "pick any two" misleading? What is the real choice?
3. Can a distributed system be "CA"? Explain.
4. USA/Europe profile example: what does each of the two options return during a partition? Which would you choose and why?
5. Give two systems that need consistency and two that prefer availability, with a reason each.
6. What does "eventual consistency" mean, and what happens when a partition heals?
7. You choose consistency for a booking service: name two design techniques and the cost of each.
8. You choose availability for a feed: name two design techniques and the cost.
9. `N=3`: what do `W=2,R=2` and `W=1,R=1` give you? Why does `R+W>N` matter?
10. Order strong, causal, read-your-writes, eventual by cost, and give a use case for each.
11. A user updates their profile and refreshes but sees the old one. Which guarantee is missing and how do you provide it cheaply?
12. Ticketmaster: which parts are C and which are A? Say it in 30 seconds.
13. Why isn't "always choose consistency" a free answer? (Hint: PACELC.)
14. Is Cassandra "AP"? Is DynamoDB "CP"? Give the nuanced answer.
