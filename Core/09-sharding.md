# 09 — Sharding

Spine: Hello Interview's [Sharding](https://www.hellointerview.com/learn/system-design/core-concepts/sharding). Sections 1-8 follow the guide's outline; extra depth (resharding mechanics, scatter-gather, secondary indexes, Go snippets) is standard industry knowledge. Figures marked *(approx)* are ballparks.

Shape per topic: Problem, Mechanism, Trade-off, When, Anchor.

---

## 0. The one idea

**Sharding splits one logical dataset across multiple machines, so storage and read/write throughput scale by adding nodes. It trades simplicity (joins, transactions, global queries) for scale.**

You do it only when one machine (even with replicas and a cache) can't keep up. Replication copies the *same* data to more nodes (scales reads, HA). Sharding puts *different* data on different nodes (scales writes and storage). Real systems use both: each shard is itself a replica set.

Interview framing: *"Writes are ~25K/s at peak, past one Postgres primary. I'll shard by `user_id` with hash-based sharding, each shard replicated 3x."*

Depth expected: mid-level = shard key, hash vs range, hot spots, cross-shard queries. Staff = resharding, consistency without 2PC, secondary indexes, directory trade-offs.

---

## 1. When to bring it up (and when not to)

**The number-one mistake: sharding before proving a single DB can't cope.** Do the math first with [Numbers to Know](../Frame/03-numbers-to-know.md).

| Limit | Example sentence |
|---|---|
| **Storage** | "500M users x 5KB = 2.5TB. One Postgres box fits that, but at 10x growth we shard." (One box holds ~60TB SSD, so "shard at 100GB" is outdated.) |
| **Write throughput** | "50K writes/s at peak. One primary does ~1-10K/s, so we must shard." |
| **Read throughput** | "Even with replicas and a cache we have 100M DAU of heavy reads; distribute across shards." |

Formula: **1) identify the bottleneck, 2) explain why one DB won't scale, 3) propose sharding.**

**Try first, cheaper:** indexes, query tuning, bigger box (vertical scale), read replicas, caching, archiving cold data, batching writes. Sharding is the last step for reads and often the first real answer for **write** scale.

**Don't shard when:** QPS is a few thousand and data is under a few TB; you need many cross-entity joins/transactions; the team can't operate it.

---

## 2. Partitioning vs sharding

| | Partitioning | Sharding |
|---|---|---|
| Where | Within **one** DB instance | Across **many** machines |
| Goal | Smaller tables, partition pruning, cheaper maintenance (vacuum, index rebuild) | Scale capacity and throughput |
| Adds machines? | No | Yes |

- **Horizontal:** split **rows** (orders per year). **Vertical:** split **columns** (hot columns vs big/rare blobs).
- **Sharding = horizontal partitioning across machines.** Each shard is a standalone DB with its own CPU, RAM, disk, connection pool.
- Engineers use the words loosely; just be clear whether data lives on one machine or many. (Postgres/MySQL "partitions" vs Mongo/Cassandra "shards/partitions" add to the confusion.)

---

## 3. Choosing the shard key (the most important decision)

"I'll shard by [field]" is the sentence; **why** is the answer.

| Property | Meaning | Bad example |
|---|---|---|
| **High cardinality** | Many unique values, room for many shards | `is_premium` (2 values, max 2 shards) |
| **Even distribution** | No value dominates | `country` when 90% are US |
| **Aligns with queries** | Hot queries hit **one** shard | Shard by `post_id` but always query "all posts by user" |
| **Scales with growth** | Doesn't funnel new writes to one place | `created_at` on a growing table: all writes hit the newest shard |

- 🟢 `user_id` for user-centric apps (profile, their orders, their feed: one shard).
- 🟢 `order_id` for an orders table (lookups by order, uniform over time).
- 🟢 `tenant_id` for multi-tenant SaaS (but watch one giant tenant).
- 🔴 `is_premium`, `country`, `status`, `created_at` (monotonic).
- **Immutable:** a shard key value shouldn't change (changing it = move the row across shards). Pick something stable.
- **Compound keys:** `(tenant_id, user_id)` or `hash(user_id + bucket)` to spread a hot entity (see 6.1).
- **Co-locate related data:** use the same key for related tables (user, their orders, their messages) so joins and transactions stay single-shard. In Cassandra/DynamoDB this is the **partition key**; the **sort/clustering key** orders rows within it.

---

## 4. Sharding strategies (how to distribute)

### 4.1 Range-based

**Mechanism.** Assign contiguous key ranges to shards: `1-1M → S1`, `1M-2M → S2`. **Pro.** Simple; **efficient range scans** (a range hits one or few shards). **Con.** Skew: real traffic isn't uniform across ranges; monotonic keys (timestamps, auto-increment IDs) send all new writes to the last shard. **When.** Multi-tenant (each tenant owns a range), time-series where you want range scans and can bucket by something besides pure time. **Anchor.** HBase, Bigtable, Spanner, MongoDB range shard keys.

### 4.2 Hash-based (the default)

**Mechanism.** `shard = hash(key) % N`. **Pro.** Even spread, no hot ranges from monotonic keys. **Con.** No range scans (neighbors are scattered); **changing N remaps almost every key** (4 → 5 shards moves ~80% of data). **Fix.** **Consistent hashing** (topic 10) or many fixed **logical shards** mapped to physical nodes. **Anchor.** Cassandra, DynamoDB, Redis Cluster (16384 slots), MongoDB hashed keys. If you don't say otherwise, interviewers assume hash-based.

```go
// Naive: breaks on resharding
func shardFor(key string, n int) int {
    h := fnv.New32a()
    h.Write([]byte(key))
    return int(h.Sum32()) % n
}

// Better: fixed logical shards (e.g. 1024), then a small map to physical nodes.
// Adding a node = move some logical shards, never rehash keys.
const logicalShards = 1024
func logicalShard(key string) int { return int(hash32(key)) % logicalShards }
func nodeFor(key string) Node     { return shardMap[logicalShard(key)] }
```

**Tip:** start with many more logical shards than machines (e.g. 256-1024). Rebalancing then means moving whole shards, not splitting data.

### 4.3 Directory-based

**Mechanism.** A lookup table/service: `user 15 → shard 1`. **Pro.** Total flexibility: move one hot tenant to its own shard, rebalance by editing the map. **Con.** Extra lookup on every request (cache it), and the directory is a **critical dependency / single point of failure** (replicate it, cache aggressively). **When.** Specific needs (celebrity isolation, tenant pinning, data residency). **Rarely the interview answer**: it draws follow-ups that derail you. Mention as an add-on for hot keys.

| Strategy | Distribution | Range scans | Resharding | Hot-spot control | Typical use |
|---|---|---|---|---|---|
| Range | Can skew | **Yes** | Split ranges | Weak | Multi-tenant, ordered data |
| **Hash** | **Even** | No | Needs consistent hashing / logical shards | Medium | **Default** |
| Directory | Whatever you map | Depends | Edit the map | **Best** | Special cases |

---

## 5. Request routing: who finds the shard?

| Option | How | Trade-off |
|---|---|---|
| **Client-side / smart client** | App library hashes the key and talks to the node | No extra hop; every client needs the shard map and upgrades |
| **Proxy / router tier** | Stateless router (Vitess `vtgate`, mongos, pgbouncer-like) | Extra hop, but central logic, connection pooling |
| **Any-node coordinator** | Any node forwards to the owner (Cassandra, DynamoDB) | Self-routing; one internal hop sometimes |

- Shard map lives in a config store (ZooKeeper/etcd) or is gossiped; clients cache it and refresh on a "wrong shard / MOVED" redirect (Redis Cluster does exactly this).
- Resharding is **dual-write / backfill / cut over**: copy data to the new layout while replaying live writes, verify, flip routing, delete old data.

---

## 6. Challenges (interviewers love these)

### 6.1 Hot spots and load imbalance

**Problem.** Even a good key leaves some shards hotter. **Celebrity problem:** the shard owning `taylor_swift` gets 1000x the traffic; hashing doesn't help because the *key* is hot, not the distribution. **Time-based keys:** the newest shard takes all writes.

**Detect:** per-shard latency, CPU, QPS, disk; alert on skew.

**Fixes:**
- **Isolate hot keys** onto dedicated shards (directory-style override).
- **Compound / salted keys:** `hash(user_id + rand(0..N-1))` splits one entity across N shards. Reads must fan out to N and merge. Use only for known hot keys.
- **Cache + replicas** for hot reads (a hot key is mostly a read problem: Redis, CDN, read replicas).
- **Dynamic splitting:** MongoDB balancer splits/migrates chunks automatically; Vitess online resharding is operator-driven.
- **Write buffering:** for hot counters, batch/aggregate before writing (e.g. a queue, then sum per interval).

Connects to Caching §5.3 (hot keys) and *Scaling Writes* (topic 13).

### 6.2 Cross-shard operations

**Problem.** A query not aligned to the shard key must hit **all** shards (**scatter-gather**): 64 shards = 64 calls, wait for the slowest (**tail latency**), merge/sort in the app.

**Fixes:**
- **Cache** results that tolerate staleness (trending, leaderboards: 5 min TTL).
- **Precompute** with a background job/stream into a separate store.
- **Denormalize** so one shard has everything a query needs (duplicate data, accept the update complexity).
- **Accept it** for rare queries (admin dashboards).
- **Global secondary indexes:** a query by `email` when sharded by `user_id`. Options: (a) **local index** per shard, query all shards; (b) **global index** sharded by `email` itself (maintained async: DynamoDB GSI, eventually consistent); (c) a **lookup table** `email → user_id`. Name this when the product has login-by-email.
- **Cross-shard joins:** avoid; join in the app, or denormalize, or ship to an analytics store (warehouse).

Signal: if a **common** path needs "query all shards", rethink the key.

### 6.3 Consistency and transactions

**Problem.** One DB gives you ACID transactions. Across shards you don't.

**Options (best first):**
1. **Design it away:** same shard key for related data, so transactions are single-shard.
2. **Saga:** sequence of local transactions with **compensating actions** (debit A on shard 1, credit B on shard 2, refund A if that fails). Eventually consistent, make steps **idempotent**.
3. **2PC:** coordinator asks all shards to prepare, then commit. Strongly consistent but slow, blocks if the coordinator dies, holds locks. Avoid unless forced.
4. **Accept eventual consistency** for denormalized counters/copies.

Distributed SQL (Spanner, CockroachDB) does cross-shard transactions for you (Paxos/Raft per shard + 2PC across), at a latency cost. Mention if the interviewer demands strong consistency across entities.

If you constantly need distributed transactions, you chose the wrong key or boundaries.

### 6.4 Other pains worth one sentence

| Problem | What | Fix |
|---|---|---|
| **Resharding** | Adding shards moves data under live traffic | Consistent hashing, many logical shards, online migration tools (Vitess, mongo balancer) |
| **Unique IDs** | No single auto-increment | Snowflake/UUIDv7/ULID, or a shard prefix in the ID |
| **Operational load** | N DBs to back up, migrate, monitor | Managed/automated sharding, uniform schema migrations |
| **Shard failure** | Lose 1/N of the data/users | Replicate every shard (3x), failover; blast radius is only that shard |
| **Rebalancing cost** | Moving data eats IO/network | Throttle, move during low traffic, move whole logical shards |

---

## 7. Sharding in modern databases (you rarely build it)

| System | How it distributes | Notes |
|---|---|---|
| **Cassandra** | Partitioner (Murmur3) + virtual nodes: consistent-hashing-style token ranges | Choose **partition key** carefully; no cross-partition joins |
| **DynamoDB** | Hash of partition key → internal partitions, split/merged automatically | Not a user-visible ring; **hot partitions** still bite, so high-cardinality keys |
| **MongoDB** | Range-based **chunks** on shard key (or on hash of it); balancer splits and migrates | `mongos` routers; hashed key avoids monotonic hot spots |
| **Redis Cluster** | 16384 hash slots over nodes | Client follows `MOVED` redirects |
| **Vitess / Citus** | Sharding layer in front of MySQL / Postgres | Routing, cross-shard queries, online resharding |
| **Aurora / Spanner / CockroachDB** | Distributed SQL with built-in sharding | Aurora tops out ~256 TiB per cluster; Spanner/Cockroach give cross-shard ACID |

In an interview, "DynamoDB with `user_id` as the partition key" or "Vitess sharded on `user_id`, with operator-driven online resharding" is enough. Don't implement internals unless asked.

---

## 8. How to talk about it in an interview (script)

1. **Prove the need:** "Peak writes ~25K/s, one primary handles ~5K/s. So the write path needs sharding. Storage is 55TB/year and growing."
2. **Shard key from access patterns:** "Queries are user-centric: feed, posts, likes. I'll shard by `user_id`."
3. **Distribution strategy:** "Hash-based, with consistent hashing / 1024 logical shards mapped to nodes."
4. **Trade-offs:** "Global queries like trending must hit all shards. I'll precompute them with a background job and cache for 5 min."
5. **Growth and failure:** "Start with 64 shards, replicated 3x. Adding nodes moves only a fraction of data. Celebrity accounts get a dedicated shard plus cache."
6. **Consistency:** "A user's data is co-located so transactions are single-shard; cross-user flows like transfers use a saga."

**End with the trade-off:** "Linear scale in storage and writes, at the cost of expensive cross-shard queries, weaker transactions, and operational complexity."

---

## 9. Worked example: chat / messaging app

| Concern | Decision |
|---|---|
| Need | 100M DAU x 40 msgs = 4B/day ≈ 40K/s avg, ~200K/s peak: far beyond one node |
| Shard key | `conversation_id` (all messages of a chat in one partition; most reads are "load this chat") |
| Not `user_id` | A 1:1 chat would live on two shards; `conversation_id` keeps it together |
| Within a shard | Sort by `message_id` / time so "latest N" is a range read (Cassandra clustering key) |
| Strategy | Hash on `conversation_id` (even spread) |
| Hot spot | Huge group/channel (celebrity chat): **bucket** the partition by `(conversation_id, time_bucket)` so one partition doesn't grow forever |
| Cross-shard | "All chats for user X" → separate table keyed by `user_id` (denormalized chat list, updated async) |
| Consistency | Message write is single-partition; the inbox/unread counters are eventually consistent |
| Storage | DynamoDB or Cassandra, replication 3x |

---

## 10. Interview cheat sheet

1. **Don't shard prematurely.** Quantify storage / writes / reads, try cheaper fixes first.
2. Replication scales reads and availability; **sharding scales writes and storage**. You use both.
3. **Shard key:** high cardinality, even distribution, aligned with queries, stable. Say *why*.
4. **Default: hash-based** (use consistent hashing or logical shards). Range for scans/multi-tenant. Directory only for special cases.
5. Avoid monotonic keys (`created_at`, auto-increment) as the shard key.
6. **Hot keys** → dedicated shard, salted key, cache, replicas.
7. **Cross-shard queries** → cache, precompute, denormalize, secondary index. Don't just "scatter-gather" a common path.
8. **Cross-shard transactions** → design them away; else **saga**; 2PC as a last resort.
9. Co-locate related data with the same shard key.
10. Name a real system: DynamoDB/Cassandra (partition key), MongoDB, Vitess/Citus, Spanner.

---

## 11. Self-test

1. Partitioning vs sharding: what's the difference and which adds machines?
2. Replicas vs shards: which scales writes? Which scales reads?
3. Estimate when to shard: 10K writes/s peak and 5TB. Do you? Why or why not?
4. Why is `created_at` a bad shard key for a growing table? What about `country`?
5. Why does `hash(key) % N` hurt when N changes? Name two ways to avoid it.
6. Range vs hash: pick one for (a) a multi-tenant SaaS, (b) a user profile store. Justify.
7. When is directory-based sharding justified, and what are its two costs?
8. Taylor Swift's shard is melting. Give three fixes and the trade-off of the salted-key one.
9. You shard users by `user_id` but need login by `email`. How?
10. "Top 10 posts globally" with 64 shards: what happens and how do you make it cheap?
11. Transfer money between users on different shards. Walk through a saga, and say why not 2PC.
12. How do you add shards under live traffic without downtime? (logical shards, dual-write/backfill/cutover)
13. Shard key for a chat app, and how do you handle a huge group chat?
