# 13 — Scaling Writes

Spine: Hello Interview's [Scaling Writes](https://www.hellointerview.com/learn/system-design/patterns/scaling-writes) (the body is Premium; only the outline is public: *vertical scaling and DB choice → sharding and partitioning → queues and load shedding → batching and hierarchical aggregation*, plus two deep dives: resharding and hot keys). Everything below follows that outline; the depth is standard industry knowledge. Figures marked *(approx)* are ballparks.

Shape per step: Problem, Mechanism, Trade-off, When, Anchor.

---

## 0. The one idea

**Reads are easy to scale because you can copy data. Writes are hard because every write has to land in the one place that owns that data. So write scaling is about (1) making each write cheaper, (2) giving data more owners (sharding), (3) smoothing out bursts (queues, load shedding), and (4) doing fewer, bigger writes (batching, aggregation).**

Picture a restaurant. Reads are customers looking at the menu: you can print 1,000 copies. Writes are orders going into the kitchen. You can't photocopy the kitchen. If orders pour in faster than the chef can cook, you can: hire a faster chef (vertical scaling), open more kitchens each handling a section of the menu (sharding), let orders wait on a ticket rail during the dinner rush (queue), turn people away when the rail is full (load shedding), or cook 20 identical burgers in one go (batching).

Why replicas don't help: a replica must apply *every* write the primary does. Ten replicas = ten times the write work in total, none of it saved.

Interview framing: *"Peak writes are ~50K/s. One Postgres primary does roughly 5-10K/s *(approx)*, so I'll shard by `user_id`, put a queue in front to absorb bursts, and batch the writes."*

---

## 1. Start with the numbers

Use [Numbers to Know](../Frame/03-numbers-to-know.md).

- **Write QPS:** peak, not average. Bursts (flash sale, New Year's Eve, a viral event) are 5-10x average.
- **Write size:** 100 bytes of counter vs 1MB of upload changes everything (bandwidth and disk throughput, not just QPS).
- **Bottleneck:** which resource runs out first? Disk IOPS/throughput, CPU, network, locks/contention, or storage?
- **Durability and consistency needs:** can you lose a write? Must the user see it instantly? That decides whether queues, async, and batching are allowed.

Rough single-node limits *(approx)*: Postgres/MySQL ~ 5-20K simple writes/s on good hardware; Cassandra/DynamoDB-style stores scale to 100K+/s per cluster by adding nodes; Kafka does 100K-1M+ msgs/s per broker group. Say the number, then say why it's insufficient.

---

## 2. Strategy 1: Vertical scaling and write optimization

Before you add machines, make the one you have do more. A lot of "needs sharding" is really "needs a better database setup".

### 2.1 Vertical scaling

**Mechanism.** Faster NVMe disks, more RAM, more cores, bigger network. Writes are often disk-bound, so fast SSDs matter most.

**Trade-off.** Easy, no code changes, but has a hard ceiling, gets expensive, and a bigger box is a bigger single point of failure. Modern machines are large though, so one big primary can carry a surprising load. Interviewers like it when you don't jump to sharding for 2K writes/s.

### 2.2 Database choices (match the engine to the write pattern)

**Mechanism.** The storage engine decides how expensive a write is.

- **B-tree DBs (Postgres, MySQL):** update pages in place; random disk writes, plus index maintenance on *every* write. Great for mixed workloads, slower for write floods. Trim unneeded indexes, since each index is an extra write.
- **LSM-tree DBs (Cassandra, RocksDB, ScyllaDB, HBase):** a write goes to an in-memory memtable plus an append-only log (sequential, fast), and is merged to disk later. Built for **write-heavy** workloads; reads cost more. See [DB Indexing](../Core/07-db-indexing.md).
- **Write-optimized services (DynamoDB, Cassandra):** designed to spread writes across many nodes from day one.
- **Append-only logs / time-series stores (Kafka, TimescaleDB, ClickHouse):** perfect for event streams, metrics, clicks.
- **Tuning knobs:** batch commits, group `fsync`, relax durability when allowed (async commit), bulk inserts / `COPY`, fewer indexes, avoid wide rows, avoid hot rows.

**Trade-off.** LSM and wide-column stores buy write speed at the cost of weaker querying (no joins, limited secondary indexes) and eventual consistency choices. Pick based on access patterns, don't just name-drop Cassandra.

**When.** The first answer for moderately high writes; also the natural choice when the product is event-like (logs, chat messages, IoT).

---

## 3. Strategy 2: Sharding and partitioning

One machine can't take the writes even after tuning. Give the data multiple owners. Full mechanics in [Sharding](../Core/09-sharding.md); here's the write-scaling angle.

### 3.1 Horizontal sharding

**Mechanism.** Split rows across nodes by a **shard key**, usually hashed so writes spread evenly. 8 shards ≈ 8x write capacity (if the key distributes well). Each shard is its own replica set, so a shard has one primary taking its writes.

**Choosing the key for writes (this is the interview moment):**
- **High cardinality, even distribution:** `user_id`, `order_id`, `device_id`.
- **Avoid monotonic keys** (`timestamp`, auto-increment) with range sharding: all new writes pile onto the last shard.
- **Align with the write path:** a write should touch **one** shard. If every write needs two or more shards you get cross-shard transactions (slow, complex, see [Dealing with contention](./14-dealing-with-contention.md)).
- **Match queries too:** a key great for writes but forcing scatter-gather on every read may need a secondary lookup table.

**Trade-off.** Linear write scale, but cross-shard queries/transactions, resharding, hot keys, and operational load.

**Anchor.** Vitess/Citus on MySQL/Postgres; DynamoDB/Cassandra/MongoDB shard natively.

### 3.2 Vertical partitioning

**Mechanism.** Split by **columns or by feature/table** rather than rows. Hot, frequently updated columns (`last_seen`, `view_count`) go into their own table or store, away from stable ones (`name`, `email`). Or put different domains on different databases (orders DB, users DB, messages DB; "functional partitioning").

**Why it helps writes.** Updates touch smaller rows, fewer indexes, less lock contention, and each DB gets its own write budget. A noisy workload (analytics events) stops starving a critical one (payments).

**Trade-off.** Cross-database joins and transactions are gone; you coordinate in the app or with sagas. It doesn't scale a *single* hot table beyond one machine, so combine it with horizontal sharding.

**Quick contrast:** horizontal = same table, rows split across nodes. Vertical = different columns/tables on different nodes.

---

## 4. Strategy 3: Handle bursts with queues and load shedding

**The real problem often isn't average load, it's the spike.** If your system handles 10K/s on average but 100K/s for 30 seconds, you don't have to build for 100K/s forever if you can smooth the spike.

### 4.1 Write queues (buffering bursts)

**Mechanism.** Accept the write, put it durably onto a queue/log (Kafka, SQS, Kinesis), reply quickly, and have workers drain the queue into the database at a rate the DB can sustain. The queue is the shock absorber, like the ticket rail in the kitchen.

```
client ─► API ─► Kafka (durable buffer) ─► consumers (rate-limited) ─► DB
          ▲ ack "accepted"
```

**Why it works.** Producers and consumers are decoupled. Kafka sustains huge append rates because it's sequential disk I/O. You scale consumers and partitions independently (partition by the same key as the DB shard to keep ordering per key and keep each consumer talking to one shard).

**Trade-offs (say these):**
- **Async = eventual.** The user gets "accepted", not "committed". The UI must cope (pending state, polling, websockets for completion).
- **Backlog lag.** If the average inflow exceeds drain rate, the queue grows forever. A queue absorbs *bursts*, not *sustained overload*. Monitor **consumer lag** and autoscale consumers.
- **Duplicates and ordering.** Delivery is at-least-once, so make consumers **idempotent** (idempotency key / upsert). Ordering only holds within a partition.
- **Poison messages.** Use retries with backoff and a dead-letter queue.
- **Not for flows needing an immediate answer** (payment authorization result, seat booked yes/no).

**When.** Bursty, write-heavy, loss-intolerant, and fine with seconds of delay: orders, clicks, logs, notifications, ride location pings. **Anchor.** Kafka in front of the DB; SQS + Lambda; Flash Sale and Notification breakdowns.

### 4.2 Load shedding (when buffering isn't enough)

**Problem.** Sustained overload. Queue is growing without end and latency is blowing up for everyone. Better to fail some requests fast than to fail all of them slowly.

**Mechanisms:**
- **Rate limiting / throttling** per user, IP, or API key (token bucket) so one abuser can't eat the capacity. Return `429` with `Retry-After`.
- **Priority-based shedding:** drop the least important first (analytics pings, "typing…" indicators, telemetry) and protect the critical (payments, checkout).
- **Bounded queues:** when full, reject new work (backpressure) instead of growing without bound.
- **Sampling:** for metrics/logging, keep 1 in N events when overloaded.
- **Degrade features:** turn off non-essential writes (e.g. don't record "seen" receipts).
- **Backpressure upstream:** tell clients to slow down; clients retry with exponential backoff + jitter (otherwise retries make the storm worse: a **retry storm**).
- **Circuit breakers** around a struggling downstream.

**Trade-off.** You deliberately lose or reject some writes. Only acceptable for lossy or low-value data, or when the client can retry. Never silently shed money-related writes.

**One-liner:** *queue to absorb bursts, shed to survive sustained overload.*

---

## 5. Strategy 4: Batching and hierarchical aggregation

**Fewer, bigger writes beat many tiny ones.** Each write has fixed overhead: network round trip, transaction setup, index updates, `fsync`. Pay it once for 1,000 rows instead of 1,000 times.

### 5.1 Batching

**Mechanism.**
- **Client/app batching:** buffer writes for N items or T milliseconds, then send one bulk request (multi-row `INSERT`, `COPY`, DynamoDB `BatchWriteItem`, Kafka producer `linger.ms` + `batch.size`).
- **Consumer batching:** a worker pulls 500 messages off the queue and writes them in one transaction.
- **Coalescing:** if you get 100 updates to the same row/key in a window, apply only the final value or the sum.

**Trade-off.** Adds latency (you wait to fill the batch) and risk (a crash can lose the unflushed buffer unless it's backed by a durable queue). Batch size is a knob: bigger = more throughput, more latency and bigger blast radius on failure.

**When.** Events, logs, metrics, counters; anywhere slight delay is fine.

### 5.2 Hierarchical aggregation

**Problem.** Millions of tiny updates to the *same aggregate*: view counts, likes, ad-click totals, metrics. Writing each one to a single row means all of them contend for one hot row/shard.

**Mechanism.** Aggregate in stages, shrinking the volume at each level, like a tree:

```
edge/app servers (count locally for 1-5 s)
        │  flush partial sums
        ▼
regional aggregators / stream processors (merge)
        │  flush bigger sums
        ▼
central store (a handful of writes per interval)
```

Each level combines many small updates into one, so the final database sees e.g. 1 write per second per counter instead of 1 million. Tools: Flink/Kafka Streams/Spark Streaming, or simple in-memory counters flushed on a timer; Redis `INCR` as a first hop.

**Trade-offs.** Results are **eventually consistent** and approximate in real time (a count may lag seconds). You must think about crashes (lost in-memory partial counts, so use durable intermediate logs) and exactly-once vs at-least-once (idempotent merges). Perfect for "total views", poor for "debit exactly this balance".

**Anchor.** Ad Click Aggregator, YouTube Top K, Metrics Monitoring, Strava segments (Hello Interview breakdowns using this pattern).

---

## 6. When to use it (and when not to)

**Bring it up when:** the prompt has high ingest or bursty traffic: logs, metrics, clicks, location updates (Uber/Strava), messaging, IoT, flash sales, notifications, counters, leaderboards. Or whenever the interviewer asks "how does this scale?" and the weak link is the write path.

**Common scenarios (from the breakdown list):** YouTube Top K, Strava, rate limiter, job scheduler, ad click aggregator, FB post search indexing, metrics monitoring, notification system, flash sale.

**When NOT to:**
- **Writes are small.** A few hundred or thousand writes/s fits one Postgres. Don't build Kafka + shards + aggregation tiers for it. Say "a single primary handles this" and move on.
- **Read-heavy system:** your problem is [Scaling Reads](./12-scaling-reads.md).
- **Strict, immediate consistency** (payments, inventory, bookings): queues and async batching change semantics; you need transactional or contention-handling designs instead.
- **Premature sharding:** exhaust cheaper options first (tuning, bigger box, right engine, batching, queue).

**Order to say it:** *tune and pick the right DB → batch and buffer (queue) → shed if still overloaded → shard when one primary is truly the bottleneck → aggregate hierarchically for hot counters.* (Sharding is a big cost, but for sustained high writes it's often unavoidable, unlike with reads.)

---

## 7. Common deep dives

### 7.1 "How do you handle resharding when you need to add more shards?"

**Problem.** `hash(key) % N` remaps almost every key when N changes (4→5 shards moves ~80%). Moving data under live writes is risky.

**Approaches:**
- **Many logical shards up front** (e.g. 1024 mapped onto 8 physical nodes). To grow, move whole logical shards to new nodes; the key→logical-shard mapping never changes.
- **Consistent hashing / virtual nodes:** adding a node moves only ~1/N of keys. See [Consistent hashing](../Core/10-consistent-hashing.md).
- **Online migration (no downtime):**
  1. Start **dual-writing** to old and new location (or tail the old shard's change log / CDC).
  2. **Backfill** historical data to the new shard.
  3. **Verify** (checksums, row counts, shadow reads).
  4. **Cut over** reads, then writes, by flipping the routing map.
  5. Keep the old copy for a while for rollback, then delete.
- **Throttle** the copy so it doesn't starve production writes. Prefer off-peak.
- **Directory/lookup service** makes the flip a metadata change.
- **Managed systems do it for you:** DynamoDB auto-splits partitions; MongoDB's balancer moves chunks; Vitess has online resharding workflows; Cassandra streams token ranges to new nodes.

Say the mantra: **dual-write, backfill, verify, cut over.** If you chose logical shards from the start, resharding is mostly moving them.

### 7.2 "A hot key is too popular even for a single shard"

**Problem.** Sharding spreads *keys*, not *traffic on one key*. A celebrity's counter, a viral post, one popular product: all writes still hit one shard (and often one row). Adding shards doesn't help.

**Fix A: Split all keys (static).** Always write to `key#0 … key#N-1`, choosing the suffix at random (or by hash of something like request ID). Each sub-key lives on a different shard. Reads fetch all N and merge (sum for counters).
- Simple and predictable, but you pay N-fold read fan-out and extra storage for **every** key, even the cold ones that don't need it.

**Fix B: Split hot keys dynamically.** Detect hot keys (per-key QPS metrics, heavy-hitter sketches like count-min) and only for those, switch to sub-keys. Keep a small "hot key registry"; writers consult it (cached) to decide `key` vs `key#rand(N)`. Reads for a hot key fan out; reads for normal keys are unchanged.
- Efficient (complexity only where needed), but more moving parts: detection lag, registry consistency, migrating a key from cold to hot and back.

**Other tools for hot writes:**
- **Local aggregation/batching** in front (section 5): 1M increments become 1 write per second.
- **Write buffering through a queue** partitioned so one hot key doesn't block the rest.
- **Dedicated shard** for the hot tenant/celebrity.
- **Approximate counters** (sampling, probabilistic counting) when exactness isn't needed.
- **Choose a different key** altogether if the hotness is a design flaw.

Trade-off to state: **splitting trades write throughput for read cost and complexity.**

---

## 8. Interview script

1. **Quantify:** "Peak writes ~50K/s, ~300 bytes each = 15MB/s. A single primary does ~5-10K/s, so the write path is the bottleneck."
2. **Cheap first:** "Tune: drop unneeded indexes, bulk insert, NVMe. If it's event-like data, an LSM store like Cassandra fits better than Postgres."
3. **Buffer bursts:** "Writes go into Kafka partitioned by `user_id`; consumers write to the DB in batches of a few hundred. Peaks become queue depth, not DB load. Consumers are idempotent."
4. **Shard:** "DB sharded by `user_id`, 16 shards x replicas. 1024 logical shards so we can grow by moving them."
5. **Hot counters:** "Like counts aggregate in memory per app server and flush every second, or sub-key the counter for celebrities; reads sum the sub-keys."
6. **Protect the system:** "Per-user rate limits, bounded queue, shed low-priority events like typing indicators first."
7. **Close with trade-offs:** "We get high write throughput and burst tolerance, at the cost of eventual consistency, idempotency requirements, and shard operations."

---

## 9. Worked example: ad click aggregator

| Concern | Decision |
|---|---|
| Load | 10B clicks/day ≈ 115K/s avg, ~1M/s peak. No single DB takes that |
| Write path | Click servers append to **Kafka**, partitioned by `ad_id`; reply immediately (accepted) |
| Burst | Kafka absorbs spikes; consumer lag is the key metric |
| Aggregation | Stream processor (Flink) keeps per-`ad_id` counts in 1-minute windows, **hierarchical**: per-partition partial counts, then merged |
| Storage | One row per `(ad_id, minute)` in an OLAP/time-series store (ClickHouse/Druid) or a sharded NoSQL; writes are batched upserts, ~thousands/s instead of ~1M/s |
| Hot key | Viral ad: partition key `ad_id#rand(N)` so one partition isn't overwhelmed; the aggregator merges the N partial counts |
| Idempotency | Click ID dedupes retried events; aggregator uses at-least-once + dedupe, or exactly-once via transactional sinks |
| Raw data | Also kept in object storage (S3) for reconciliation and recompute |
| Shedding | Fraud/low-value events can be sampled under overload; billing-critical events are never dropped |
| Consistency | Dashboard numbers lag by seconds-to-a-minute; billing uses the reconciled batch result |

---

## 10. Interview cheat sheet

1. **Replicas don't scale writes.** Every write still lands on the primary and replays on each replica.
2. Order of attack: **tune / right engine → queue & batch → shed → shard → hierarchical aggregation for hot counters.**
3. **LSM stores** (Cassandra, RocksDB) and **append-only logs** (Kafka) are the write-friendly engines.
4. **Vertical partitioning** splits columns/domains; **horizontal sharding** splits rows. Combine them.
5. A good write shard key is **high-cardinality, evenly spread, non-monotonic, and keeps a write on one shard.**
6. **Queues absorb bursts, not sustained overload.** Watch consumer lag; make consumers idempotent; use a DLQ.
7. **Load shedding** (rate limits, priorities, bounded queues, sampling) protects the system under sustained overload. Beware retry storms: backoff + jitter.
8. **Batching** trades latency for throughput; **hierarchical aggregation** collapses millions of increments into a few writes.
9. **Resharding:** logical shards, consistent hashing, or dual-write → backfill → verify → cut over.
10. **Hot key:** split keys (all, or only hot ones dynamically); aggregate locally; reads then fan out and merge.
11. Don't over-engineer: a few thousand writes/s fits one tuned database.

---

## 11. Self-test

1. Why don't read replicas help write throughput?
2. Name three ways to make a single Postgres handle more writes before sharding.
3. B-tree vs LSM for a write-heavy event log: which and why? What do you lose?
4. Horizontal sharding vs vertical partitioning: give an example of each.
5. Why is `timestamp` a bad write shard key under range sharding?
6. Your traffic spikes 10x for 30 seconds each hour. How do you avoid over-provisioning the DB? What if the spike lasts for hours?
7. What does "idempotent consumer" mean and why must a queue-based write path have one?
8. Queue vs load shedding: when do you reach for each?
9. What's a retry storm and how do you prevent it?
10. How does batching raise throughput, and what do you pay for it?
11. 1M like events/s hit one viral post. Walk through hierarchical aggregation and the consistency trade-off.
12. Add 8 more shards to a live system. Describe the zero-downtime steps.
13. One celebrity key melts a shard. Compare splitting all keys vs splitting hot keys dynamically.
14. When should you NOT bring up this pattern?
