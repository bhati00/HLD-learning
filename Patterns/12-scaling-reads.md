# 12 — Scaling Reads

Spine: Hello Interview's [Scaling Reads](https://www.hellointerview.com/learn/system-design/patterns/scaling-reads) (the body is Premium; only the outline is public: *optimize within the DB → scale the DB horizontally → add external caching*, plus four deep dives). Everything below follows that outline; the depth is standard industry knowledge. Figures marked *(approx)* are ballparks.

Shape per step: Problem, Mechanism, Trade-off, When, Anchor.

---

## 0. The one idea

**Reads usually outnumber writes 10:1, often 100:1 or more. You scale them by climbing a ladder, cheapest rung first: (1) make each read cheaper inside the database, (2) spread reads across more database machines, (3) stop reads from reaching the database at all with caches.**

Think of a library. One person donates a book (a write). Thousands borrow it (reads). When the queue at the desk gets long you don't rebuild the library. You first organize the shelves better (indexes), then open more desks that all have the same catalogue (replicas), then split the collection across buildings (shards), and finally put popular books on a table by the entrance so people never reach the desk (cache). Each step costs more complexity than the last, so you climb only as far as the numbers force you.

Why can't you just "optimize the code"? Because eventually it's physics: a CPU runs so many instructions per second, RAM holds so much, a disk does so many IOPS. Past that point you need more machines or fewer requests.

Interview framing: *"Reads are ~100x writes: 50K reads/s at peak. A single Postgres does maybe 10-20K simple reads/s *(approx)*. I'll index first, then add read replicas, and put Redis in front for the hot data."*

---

## 1. Start with the numbers (do this out loud)

Before choosing a rung, show the interviewer you measured the problem. Use [Numbers to Know](../Frame/03-numbers-to-know.md).

- **Read QPS:** DAU x reads per user per day / 86,400, then x2-3 for peak. 100M DAU x 20 reads = 2B/day ≈ 23K/s avg, ~70K/s peak.
- **Read/write ratio:** tells you how aggressively you can cache and replicate. High ratio = cache heavily. Low ratio = caching and replicas help less.
- **Working set:** how much data is actually *hot*? 10TB total but 50GB hot means a cache can absorb most traffic.
- **Latency target:** a 200ms p99 budget changes the answer versus "within a second is fine".

Then: *"One DB can't serve 70K/s, so we need to reduce load per read, add read capacity, or avoid the DB."*

---

## 2. Rung 1: Optimize within your database

**The principle:** the cheapest read to scale is one that's already fast. Do this before buying hardware or adding components.

### 2.1 Indexing

**Problem.** Without an index, the DB scans every row to find yours. Imagine finding one name in a phone book that isn't sorted. As the table grows, the same query gets slower and slower. That's the first deep dive: *"queries slow down as the dataset grows"*. The answer starts here.

**Mechanism.** A B-tree index turns an O(n) scan into O(log n). Composite indexes match your `WHERE` + `ORDER BY`; **covering indexes** hold all the columns the query needs so the DB never touches the table. Full detail in [DB Indexing](../Core/07-db-indexing.md).

**Trade-off.** Every index slows writes and eats storage. Fine for read-heavy systems, which is exactly our case.

**When.** Always the first move. **Anchor.** `CREATE INDEX ON posts(user_id, created_at DESC)` for "latest posts by user".

### 2.2 Hardware upgrades (vertical scaling)

**Mechanism.** Bigger box: more RAM (so the working set fits in memory and reads never hit disk), faster NVMe, more cores.

**Trade-off.** Easy and no code change, but it has a ceiling and big boxes get expensive fast. Still, modern machines are huge (hundreds of GB of RAM, tens of TB of SSD), so "just buy a bigger instance" is a legit first answer for a few thousand QPS. Interviewers like that you didn't over-engineer.

### 2.3 Denormalization

**Problem.** A normalized schema needs joins. A feed item needs post + author + like count + comment count = 4 tables, 4 lookups, per item, times 50 items. That's the "100+ reads to load one feed" problem.

**Mechanism.** Store data the way you read it. Duplicate the author name into the post row, keep a `like_count` column instead of `COUNT(*)`-ing likes, or maintain a **materialized view** / precomputed table that the DB refreshes for you.

**Trade-off.** Reads get fast; writes get harder because the same fact lives in many places and must be kept in sync (a user renames themselves: update every post? or accept staleness?). Use for read-heavy data that changes rarely.

**When.** Joins on the hot path; counts and aggregates computed on every request. **Anchor.** Instagram `like_count`, denormalized `author_name`, precomputed feed tables.

---

## 3. Rung 2: Scale the database horizontally

You've squeezed one machine. Now add machines.

### 3.1 Read replicas

**Problem.** One primary is serving every read *and* every write.

**Mechanism.** Keep the primary for writes. Create copies (replicas) that receive its changes and serve reads. A load balancer or the app's DB driver sends `SELECT`s to replicas and `INSERT/UPDATE` to the primary. Need 3x read capacity? Add 3 replicas. This is the easiest horizontal win because the app barely changes.

Replication modes:
- **Asynchronous (the usual):** primary commits and moves on; replicas catch up a bit later. Fast, but replicas can be **stale** (replication lag, typically ms to seconds, worse under load).
- **Synchronous:** primary waits for replicas before acknowledging. No staleness, but slower writes and a stuck replica can stall writes. Usually only one sync replica for durability, not for read scaling.

**The gotcha you must mention: read-your-writes.** A user posts a comment, the page reloads and reads from a lagging replica, and the comment is missing. They think it's lost. Fixes:
- Read from the **primary** for a short window after that user writes (or for that user's own data).
- **Sticky routing:** pin a user's session to the same replica or to one that has caught up (track the log position / LSN).
- Accept staleness where nobody notices (like counts, view counts, feeds).

**Trade-off.** Scales reads, not writes (every write still goes to one primary, and every replica must apply every write). Adds replication lag and failover complexity. Replicas also improve availability: promote one if the primary dies.

**When.** The typical second step. Most read-heavy apps live happily at "primary + a few replicas + cache" for a long time. **Anchor.** Postgres streaming replication, MySQL replicas, Aurora (up to 15 replicas sharing storage), RDS read replicas. Cross-region replicas also cut latency for far-away users.

Connects to [CAP theorem](../Core/11-cap-theorem.md): async replicas are the "availability and speed over strict consistency" choice.

### 3.2 Database sharding

**Problem.** Replicas copy *all* the data. If the dataset itself is too big for one machine, or reads can't be served even by many full copies (e.g. a huge working set that doesn't fit in each replica's RAM), replicas stop helping.

**Mechanism.** Split the data across machines by a shard key (`user_id`, hashed). Each shard handles reads for its slice, and each shard is usually its own replica set. See [Sharding](../Core/09-sharding.md).

**Trade-off.** Biggest operational cost on the ladder: cross-shard queries (scatter-gather), no easy joins/transactions, resharding pain. For *reads only*, you reach for this late. Hello Interview's sequencing is replicas first, sharding when data volume or heavy mixed load demands it.

**When.** Dataset exceeds one machine's comfortable storage, or the hot working set doesn't fit in memory per node. **Anchor.** Vitess, Citus, DynamoDB/Cassandra (sharded by design).

**Quick contrast to remember:** replicas = same data on many nodes = more read throughput. Shards = different data on different nodes = more total capacity. Production systems combine both.

---

## 4. Rung 3: Add external caching layers

The fastest read is the one the database never sees. Details in [Caching](../Core/08-caching.md); here's how it fits the read-scaling story.

### 4.1 Application-level caching (Redis / Memcached)

**Mechanism.** A fast in-memory store sits between app and DB. **Cache-aside:** app checks cache; on miss reads the DB, writes result into cache with a TTL; on hit returns immediately. Redis answers in sub-millisecond time versus several ms for the DB, and one Redis node handles ~100K ops/s *(approx)*, which can take 90%+ of the load off the DB.

**Trade-off.** New failure modes: staleness, invalidation, stampedes, hot keys (section 6). Also one more system to run. Only cache what's read much more than written.

**What to cache:** expensive query results, user profiles, product pages, rendered fragments, precomputed aggregates. **Anchor.** Redis in front of Postgres for profiles; Memcached at Facebook scale.

### 4.2 CDN and edge caching

**Mechanism.** Copies of content stored in servers near users around the world. A request in Mumbai is served from a Mumbai edge, never reaching your origin. Perfect for static assets (images, video segments, JS/CSS) and **cacheable API responses** (public, same for everyone, e.g. a product page or a trending list with a 30 s TTL).

**Trade-off.** Hard to use for personalized data. Invalidation is by purge/versioned URLs (`app.v123.js`) or short TTLs.

**When.** Static or public content; global audience. **Anchor.** CloudFront, Cloudflare, Akamai. Instagram/YouTube media come from CDNs, not from the app database.

**Layering picture:** Client cache → CDN → app server (local cache) → Redis → read replica → primary. Each layer absorbs a share of the traffic so the one below sees less.

---

## 5. When to use it in an interview

**Bring it up when:** the read/write ratio is large and the prompt includes words like feed, timeline, product page, catalog, profile, URL redirect, video views, leaderboard.

Common scenarios (Hello Interview lists these breakdowns): Ticketmaster (event pages), Bitly (redirects are almost pure reads), Instagram / news feed, YouTube, Yelp, distributed cache, FB post search, metrics monitoring.

**When NOT to use it (what gets you dinged):**
- **Write-heavy or balanced workloads.** Replicas and caches don't help much and add lag/invalidation cost. That's [Scaling Writes](./13-scaling-writes.md) territory.
- **Low scale.** A few hundred QPS fits one Postgres with an index. Don't add Redis and 5 replicas "just in case".
- **Strong consistency required** (account balance, inventory at checkout, seat booking). Stale replicas/caches are dangerous; read from the primary or use the strongly consistent path. See [Dealing with contention](./14-dealing-with-contention.md).
- **Data that's rarely re-read** (cache hit ratio would be tiny).

**Always say the order:** *index/denormalize → replicas → cache (+CDN) → shard if data is too big.* Interviewers want to see you take the cheapest effective step first and justify each addition with numbers.

---

## 6. Common deep dives (the four Hello Interview questions)

### 6.1 "Queries get slower as the dataset grows. What do you do?"

The slow-query escalation:
1. **Explain the query** (`EXPLAIN ANALYZE`) and find the full scan.
2. **Add the right index** (composite, covering). Check it's actually used.
3. **Rewrite**: avoid `OFFSET` for deep pagination, use **keyset pagination** (`WHERE id < last_seen ORDER BY id DESC LIMIT 20`); avoid `SELECT *`; kill N+1 queries.
4. **Denormalize or precompute** the expensive join/aggregate.
5. **Partition** big tables (by date) so queries prune most data; **archive cold data**.
6. **Replicas / cache / shard** if it's now a throughput problem rather than a per-query problem.

Teaching note: slow queries are a *latency* problem (fix the query); too many queries is a *throughput* problem (add capacity). Name which one you have.

### 6.2 "Millions of concurrent reads for the same cached data" (hot keys)

**Problem.** One viral post or product: every request hits the same cache key on the same Redis node. That node's CPU/network saturates even though the cluster overall is idle. Hashing doesn't help; the *key* is hot.

**Fixes:**
- **In-process (local) cache** with a short TTL (1-5 s) on each app server: most requests never leave the process. Each server refreshes independently.
- **Replicate the hot key** across several cache nodes/suffix it (`post:123#1..#N`) and have clients pick randomly; invalidation must clear all copies.
- **CDN** for public hot content so traffic never reaches your origin.
- **Detect hot keys** (sampling, metrics) so you only pay the complexity for the few keys that need it.

Trade-off: more copies = more staleness and invalidation work.

### 6.3 "Many requests rebuild the same expired entry at once" (cache stampede)

**Problem.** A hot key expires. 10,000 requests miss simultaneously and all hit the DB to rebuild it. The DB buckles, which makes rebuilds slower, which makes it worse.

**Fixes:**
- **Request coalescing / single-flight:** the first miss takes a lock (or `SET NX` in Redis) and rebuilds; everyone else waits briefly or gets the stale value. In Go: `singleflight.Group`.
- **Stale-while-revalidate:** serve the expired value while one background job refreshes it.
- **Proactive refresh:** a job refreshes hot keys *before* they expire.
- **TTL jitter:** randomize expiry so thousands of keys don't die in the same second.

```go
// Coalesce concurrent misses for one key into a single DB call
var g singleflight.Group

func GetProfile(id string) (Profile, error) {
    if v, ok := cache.Get(id); ok {
        return v, nil
    }
    v, err, _ := g.Do(id, func() (any, error) {
        p, err := db.LoadProfile(id)
        if err == nil {
            cache.Set(id, p, ttlWithJitter())
        }
        return p, err
    })
    if err != nil {
        return Profile{}, err
    }
    return v.(Profile), nil
}
```

(`singleflight` only dedupes within one process; across many app servers you still want a distributed lock or stale-while-revalidate.)

### 6.4 "Updates must be visible immediately. How do you handle cache invalidation?"

There's no free lunch; choose by how strict you must be:
- **TTL only:** simplest, bounded staleness. Fine for most things.
- **Invalidate on write (cache-aside delete):** write the DB, then delete the cache key; the next read repopulates. Beware the race: a reader can re-cache the old value between your write and delete. Mitigate with short TTL, versioning, or delayed double-delete.
- **Write-through:** write updates DB and cache together. Fresher, but writes pay extra latency and cache stores things that may never be read.
- **Event-driven invalidation:** DB changes publish events (CDC / Kafka) and a consumer invalidates or updates caches. Good across many services/regions; eventually consistent.
- **Versioned keys:** `profile:123:v7`; bump the version on write, old entries just age out. No explicit delete needed.
- **Bypass cache for the writer** (read-your-writes): after a user's own write, read from the primary for them.

The honest interview line: *"We trade freshness for speed. For the profile page I'll accept a few seconds of staleness with TTL plus delete-on-write. For checkout inventory I read the primary."*

---

## 7. Interview script

1. **Quantify:** "70K read QPS at peak, 100:1 read/write. One primary can't serve that."
2. **Cheap wins first:** "Index `(user_id, created_at)`, denormalize like counts, keyset pagination."
3. **Add read capacity:** "Primary plus N async replicas. Reads go to replicas. For read-your-writes, a user reads from the primary for a few seconds after writing."
4. **Cache:** "Redis cache-aside for hot profiles and posts, 60 s TTL with jitter, single-flight on misses. CDN for media and public pages."
5. **Shard only if needed:** "Data is 8TB, fits one primary for now. If it grows 10x we shard by `user_id`; each shard keeps its replicas."
6. **Close with trade-offs:** "We gain read throughput and low latency, at the cost of staleness, invalidation complexity, and more moving parts."

---

## 8. Worked example: Instagram-style feed

| Concern | Decision |
|---|---|
| Load | 500M DAU x 30 feed reads ≈ 15B/day ≈ 175K/s avg, peaks ~500K/s. Writes: ~100M posts/day ≈ 1K/s. Ratio >100:1 |
| Rung 1 | Index `posts(user_id, created_at)`, keep `like_count`/`comment_count` columns, keyset pagination |
| Rung 2 | Postgres/MySQL primary + replicas per shard; shard by `user_id` because the dataset is huge |
| Rung 3 | Redis caches post metadata and precomputed feed lists; hot celebrity posts also in a short local cache |
| Media | Photos/videos in object storage behind a CDN, never through the app tier |
| Consistency | Feed and counts eventually consistent (seconds). Your own post shows immediately via read-your-writes from primary/cache |
| Hot key | Celebrity post: local cache + replicated cache keys + CDN for the media |
| Stampede | Single-flight + TTL jitter on hot posts |

The deeper design question (precompute the feed per user on write vs assemble on read) is the fan-out discussion in the News Feed breakdown (topic 27).

---

## 9. Interview cheat sheet

1. Reads dominate (10:1 to 100:1). Quantify with QPS and the **hot working set**.
2. **Ladder:** optimize DB (index, denormalize, vertical) → replicas/shards → cache/CDN. Cheapest effective step first.
3. **Replicas scale reads, not writes.** Async replicas = staleness. Name replication lag and **read-your-writes** fixes.
4. **Replicas copy data; shards split data.** Shard for size, replicate for read throughput.
5. **Cache-aside + TTL + jitter** is the default. Always mention invalidation.
6. **Hot key:** local cache, replicated key copies, CDN.
7. **Stampede:** single-flight/lock, stale-while-revalidate, proactive refresh, jitter.
8. Use a **CDN** for static and public content; caches don't fit personalized or strongly consistent data.
9. Keyset pagination beats `OFFSET`; fix slow queries before adding hardware.
10. Not for write-heavy or strict-consistency paths; say that and move on.

---

## 10. Self-test

1. Why does read traffic grow faster than write traffic? Give a number for the ratio on a feed.
2. List the three rungs of the ladder in order and why that order.
3. Your query slows as the table grows from 1M to 100M rows. Walk through what you check and fix.
4. What does denormalization buy you and what does it cost?
5. Replicas vs shards: which scales read throughput, which scales storage?
6. A user posts a comment, reloads, and it's gone. Why, and give two fixes.
7. Sync vs async replication: pick one for read scaling and justify.
8. One Redis key gets 200K reads/s and the node melts. Give three fixes and one cost each.
9. A hot key expires and the DB spikes. What's happening and how do you stop it (two methods)?
10. Delete-on-write has a race. Describe it and a mitigation.
11. When would you NOT add a cache or replicas?
12. 70K reads/s on a 5TB dataset: describe your design in under a minute.
