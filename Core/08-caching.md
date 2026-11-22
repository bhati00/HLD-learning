# 08 — Caching

Spine: Hello Interview's [Caching](https://www.hellointerview.com/learn/system-design/core-concepts/caching). Sections 1-8 follow the guide's outline; extra depth (race conditions, TTL jitter, negative caching, Redis config, Go snippets) is standard industry knowledge. Figures marked *(approx)* are ballparks.

Shape per topic: Problem, Mechanism, Trade-off, When, Anchor.

---

## 0. The one idea

**A cache keeps a copy of data that is slow or expensive to get in a place that is fast to read. It trades freshness and complexity for lower latency and less load on the source.**

Reading a profile from Postgres ~**50ms** *(approx)* vs Redis ~**1ms**: about 50x, because the DB pays for disk and query execution and the cache serves from memory.

Interview framing: *"The bottleneck is read load on the DB. I'll cache X, with cache-aside in Redis, LRU plus a TTL, and invalidate on write."*

Depth expected: mid-level = where to cache, cache-aside, TTL/LRU, invalidation. Staff = stampede, hot keys, consistency races, failure modes.

---

## 1. When to bring it up (and when not to)

Don't say "add a cache" by reflex. **Name the problem, quantify it, then cache.**

| Trigger | Example sentence |
|---|---|
| Read-heavy | "10M DAU x 20 reads = 200M reads/day (~2.3K/s avg, maybe 10K/s peak). Even indexed that's 20-50ms each on the DB. Cache drops it under 2ms and removes most DB load." |
| Expensive query | "Feed needs joins across posts, follows, likes: 200ms. Cache the computed feed for 60s." |
| High DB CPU | "DB at 80% CPU serving the same reads. Caching hot queries cuts 70-80%." |
| Latency SLO | "Need sub-10ms API. DB takes 30-50ms. Must cache." |

**Don't cache when:** a well-indexed DB already meets the SLO; data must be strongly consistent every read (balances, inventory at checkout); write-heavy and rarely re-read; every request is unique (low hit rate).

Use [Numbers to Know](../Frame/03-numbers-to-know.md) for realistic latencies.

---

## 2. Where to cache (the layers)

Request path: **client → CDN → load balancer / app (in-process) → external cache → DB**. Each layer can hold a copy.

### 2.1 External cache (default)

**Problem.** DB is the shared bottleneck. **Mechanism.** Standalone service (Redis, Memcached) all app servers call over the network. One shared copy, so no per-server inconsistency. Supports TTL and eviction (LRU/LFU). **Trade-off.** Network hop (~1ms), another system to run and fail. **When.** Default answer for any high-read system; start here, add other layers only if the problem calls for it. **Anchor.** Redis (richer: data structures, persistence, replication, cluster), Memcached (simple, multi-threaded key-value), AWS ElastiCache.

### 2.2 CDN

**Problem.** Users far from origin pay long RTT (Virginia server, India user: ~250-300ms vs ~20-40ms from an edge). **Mechanism.** Geographically distributed edge servers cache content. Request goes to nearest edge; hit = return; miss = edge fetches from origin, stores, returns (this is a **read-through** cache). **Trade-off.** Invalidation is slow/costly (purge APIs, versioned URLs); mostly public content. **When.** **Static media at scale** (images, video, JS/CSS). Modern CDNs also cache public API responses and HTML, but lead with media in interviews. **Anchor.** Cloudflare, Fastly, Akamai, CloudFront.

Tip: **version the URL** (`app.3f9a1c.js`, `/img/123?v=7`) with a long TTL instead of purging.

### 2.3 Client-side cache

**Mechanism.** Data stored on the requester: browser HTTP cache, localStorage, mobile on-device storage, or inside a client library (Redis clients cache cluster slot→node maps). **Trade-off.** Little backend control; stale data; hard to invalidate. **When.** Offline support (Strava keeps runs on device and syncs later), avoiding repeat downloads. **Anchor.** `Cache-Control`, `ETag`, `If-None-Match` (304 Not Modified).

```
Cache-Control: public, max-age=31536000, immutable     # versioned static asset
Cache-Control: private, max-age=0, must-revalidate     # user-specific, revalidate with ETag
```

### 2.4 In-process (local) cache

**Problem.** Even Redis costs a network hop; a tiny, super-hot value shouldn't pay it. **Mechanism.** Keep data in the app process's memory (map/LRU lib). **Trade-off.** Fastest (no network), but **each instance has its own copy**: not shared, no cross-instance invalidation, duplicated memory, cold on restart. **When.** Small, hot, rarely-changing data: config, feature flags, small reference tables, hot keys, rate-limit counters, precomputed values. **Say it only as an optimization layer *after* you've introduced the external cache.** **Anchor.** Go: `ristretto`, `bigcache`, `groupcache`; Java: Caffeine; Node: `lru-cache`.

Use a very short TTL (seconds) on in-process copies to bound staleness.

### Summary

| Layer | Latency | Shared? | Best for |
|---|---|---|---|
| Client | ~0 | No (per user) | Offline, repeat downloads |
| CDN | 10s of ms | Yes (per region) | Static media, public content |
| In-process | ~µs | No (per instance) | Config, flags, hot keys |
| External (Redis) | ~1ms | Yes | Default DB-offload cache |
| DB's own buffer pool | n/a | n/a | Automatic; mention only if asked |

---

## 3. Cache architectures (read/write patterns)

How you read from and write to the cache decides consistency, speed, and complexity.

### 3.1 Cache-aside (lazy loading) — **the default**

1. App checks cache. 2. Hit: return. 3. Miss: read DB, **write to cache**, return.
Writes go to the DB; then **delete** (invalidate) the cache key.

```
read(k):  v = cache.get(k); if v != nil → return v
          v = db.get(k); cache.set(k, v, ttl); return v
write(k): db.update(k, val); cache.delete(k)
```

- **Pro:** cache holds only data that's actually requested; cache failure degrades to DB (still works); app controls everything; works with any cache.
- **Con:** miss costs extra latency (cache check + DB + cache write); data can be stale between write and invalidation; cold start.
- *"If you only remember one pattern, make it cache-aside."*

### 3.2 Write-through

App writes to the cache; **the cache synchronously writes to the DB** before acking.
- **Pro:** cache always fresh for written keys; reads after writes are consistent.
- **Con:** slower writes (two hops); caches data that may never be read; still has the **dual-write problem** (one succeeds, one fails → inconsistent), so needs retries; **Redis doesn't do this natively**: you need a library/framework.
- **When:** reads must always be fresh and slower writes are OK. Less common in interviews than cache-aside.

### 3.3 Write-behind (write-back)

App writes only to the cache; the cache **asynchronously batches** to the DB.
- **Pro:** very fast writes, batching/coalescing reduces DB writes.
- **Con:** if the cache dies before flush, **data is lost**; DB is stale; harder to reason about ordering.
- **When:** high write throughput, eventual consistency OK, small loss acceptable: counters, analytics, metrics pipelines. Never for money.

### 3.4 Read-through

The cache is a smart proxy: app only talks to the cache; on miss **the cache loads from the DB**, stores, returns. Read-side twin of write-through; often combined.
- **Pro:** loading logic centralized. **Con:** needs specialized cache/library.
- **When:** mostly when discussing **CDNs** (a CDN is a read-through cache). For app-level Redis, cache-aside is far more common.

| Pattern | Who talks to DB | Write latency | Staleness | Data loss risk | Typical use |
|---|---|---|---|---|---|
| Cache-aside | App | DB only | Until invalidate/TTL | None | **Default** |
| Read-through | Cache (reads) | n/a | Until invalidate/TTL | None | CDN |
| Write-through | Cache (writes) | DB + cache | Low | None (retry needed) | Fresh reads |
| Write-behind | Cache (async) | Cache only (fast) | DB is stale | **Yes** | Metrics, counters |

---

## 4. Eviction and expiry

Memory is finite: when full, which entry goes?

| Policy | Evicts | Strength | Weakness |
|---|---|---|---|
| **LRU** | Least recently used | Adapts to most workloads; **safe default** | A one-time big scan flushes the hot set |
| **LFU** | Least frequently used | Keeps consistently popular keys (trending) | Old-popular keys linger; needs counters (often approximate) |
| **FIFO** | Oldest inserted | Trivial | Ignores usage; evicts hot items |
| **TTL** | Entries older than N seconds | Bounds staleness | Not an eviction policy by itself; pair with LRU/LFU |

- LRU implementation: hash map + doubly linked list → O(1) get/put. (A classic LLD question.) Redis uses *approximated* LRU (samples a few keys).
- Redis: `maxmemory 2gb`, `maxmemory-policy allkeys-lru` (or `allkeys-lfu`; `volatile-*` only evicts keys with a TTL; `noeviction` returns errors on full, which is wrong for a cache).
- **Always set a TTL**: it is your safety net if an invalidation is missed. TTL = how stale you tolerate: profile 10 min, trending feed 60s, config 30s.
- **Add jitter** to TTLs (`ttl + rand(0, 10%)`) so keys loaded together don't expire together.

---

## 5. Common problems (interviewers love these)

### 5.1 Cache stampede (thundering herd)

**Problem.** A popular key expires; at that instant thousands of requests miss and all hit the DB to rebuild it. E.g. homepage feed with a 60s TTL expiring at 12:01:00 → DB spike → cascading failure.

**Fixes (pick by situation):**
- **Request coalescing / single flight** *(most effective)*: one request rebuilds, the rest wait for its result.
- **Cache warming / refresh-ahead:** refresh hot keys before they expire. Works for TTL-based expiry only; if you invalidate on write, warming doesn't prevent it.
- **Probabilistic early expiration:** each reader may refresh slightly *before* TTL with rising probability, so refreshes spread out.
- **Lock with short TTL** (`SET lock:k 1 NX PX 5000`) when coalescing across many app instances; losers wait/retry or serve stale.
- **Serve stale while revalidating:** return the old value, refresh in background.
- **TTL jitter** to avoid mass simultaneous expiry (the "cache avalanche" variant: many keys expire at once, or the whole cache restarts cold).
- **Circuit breaker / load shedding** in front of the DB as a last defense.

```go
// Single flight within one process (golang.org/x/sync/singleflight)
var g singleflight.Group

func GetUser(ctx context.Context, id string) (*User, error) {
    key := "user:" + id
    if u, ok := cache.Get(ctx, key); ok {
        return u, nil
    }
    v, err, _ := g.Do(key, func() (any, error) { // 1000 concurrent misses → 1 DB call
        u, err := db.LoadUser(ctx, id)
        if err == nil {
            cache.Set(ctx, key, u, 10*time.Minute+jitter())
        }
        return u, err
    })
    if err != nil {
        return nil, err
    }
    return v.(*User), nil
}
```
`singleflight` only dedupes **within one instance**. With 50 instances you still get up to 50 DB calls: acceptable, or add a Redis lock.

### 5.2 Cache consistency

**Problem.** Writes hit the DB first, so the cache can hold stale data (new profile pic in DB, old one cached). No perfect answer: **choose by how fresh the data must be.**

**Strategies:**
- **Invalidate on write:** update DB, then **delete** the key; next read repopulates. Prefer **delete over set** (see race below).
- **Short TTL:** accept bounded staleness.
- **Accept eventual consistency:** feeds, counts, analytics.
- **Event-driven invalidation:** DB change → CDC/queue → consumer deletes keys. Good for many writers or derived data (Debezium + Kafka).

**The classic race (know this):**
```
Reader A: miss → reads DB (old value v1)
Writer B: updates DB to v2 → deletes cache key
Reader A: writes v1 into cache      ← stale value now cached until TTL
```
Why: reader's read-then-fill isn't atomic with the writer's update-then-delete. Mitigations: **TTL (the backstop)**, delayed double-delete (delete again ~500ms later), versioned values / compare-and-set, or leases (Facebook memcache "lease" tokens).

**Why delete, not update, the cache on write?** Two concurrent writers can set the cache in a different order than they wrote the DB, leaving the cache permanently wrong until TTL. Deleting is idempotent and order-insensitive.

**Dual-write caveat:** if DB write succeeds and cache delete fails, the cache stays stale: retry, push the delete through a queue/outbox, rely on TTL.

### 5.3 Hot keys

**Problem.** One key gets disproportionate traffic (`user:taylorswift`, a viral post): even with 99% hit rate, the **single Redis node/shard** owning it saturates. Sharding by key doesn't help; one key lives on one node.

**Fixes:**
- **Replicate the hot key** to multiple nodes, spread reads (e.g. `user:ts#1..#N`, random suffix on read, write all N, or use read replicas).
- **Local in-process fallback cache** (short TTL) in front of Redis.
- **Rate limit** abusive patterns per key.
- CDN for public content.
- Detect: Redis `--hotkeys`, per-key metrics, client-side sampling.

Connects to the *Scaling Reads* pattern (topic 12).

### 5.4 Other failure modes worth one sentence

| Problem | What | Fix |
|---|---|---|
| **Cache penetration** | Requests for keys that don't exist always miss and hit the DB (bug or attack) | **Negative caching** (cache "not found" with short TTL), **Bloom filter** of valid keys, input validation |
| **Cache avalanche** | Many keys expire at once, or cache node dies | TTL jitter, replicas/cluster, warm-up, circuit breaker |
| **Cache down** | Redis outage sends all traffic to DB | Replication + failover, fail open to DB with rate limiting/circuit breaker, in-process fallback, don't let cache timeout block requests (short timeouts) |
| **Cold start** | Empty cache after deploy/restart | Pre-warm hot keys, gradual traffic shift |
| **Big values / big keys** | Slow, memory-heavy, blocks single-threaded Redis | Cap value size, compress, split |
| **Cache pollution** | Caching low-value data evicts useful data | Cache selectively; LFU |

---

## 6. Designing the cache: keys, values, sizing

- **Key design:** namespaced and unique: `user:123:profile`, `trending:posts:global`, `feed:{userId}:v2` (version in the key lets you invalidate a whole schema by bumping `v`).
- **What to cache:** read often, change rarely, expensive to fetch/compute. Profiles, product pages, computed feeds, session tokens, permissions, query results.
- **Granularity:** cache the *entity* (reusable by many queries) vs the *query result* (simple, but invalidation is hard: which results include the changed row?). Prefer entity caching or short TTL for query results.
- **Serialize:** JSON (debuggable) or protobuf/msgpack (compact, faster).
- **Sizing (back-of-envelope):** 10M hot profiles x 1KB = **~10GB**: fits a single Redis node (128GB+ possible) *(approx)*. Use the 80/20 rule: caching ~20% of the data often serves ~80% of reads. A single Redis node does roughly **100K+ ops/s** *(approx)*; above that, shard (cluster) or add read replicas.
- **Hit rate** is the metric: `hits / (hits + misses)`. 90% hit rate → DB sees 10% of reads. Going 90% → 99% cuts DB load 10x again, so the last few % matter.
- **Scaling the cache itself:** replicas for read throughput/HA; Redis Cluster (16384 hash slots) or consistent hashing (topic 10) to shard keys across nodes.

---

## 7. How to introduce caching in an interview (script)

1. **Identify the bottleneck:** "Profile reads are 500/s at 30ms each against Postgres at peak. That's our hotspot."
2. **Decide what to cache + keys:** "User profiles (`user:{id}:profile`), read on every page load, rarely edited; trending posts (`trending:posts:global`), expensive aggregation, ok to be 1 min stale."
3. **Choose architecture:** "Cache-aside with Redis. Check Redis, on miss load from the DB and populate." Mention CDN for images/video; in-process only for ultra-hot keys.
4. **Eviction + TTL:** "LRU, 10-min TTL on profiles, 60s on trending."
5. **Address downsides (pick 1-2 relevant):**
   - Staleness: "On profile update, write DB then delete the key."
   - Stampede: "For hot keys, single-flight so only one request rebuilds."
   - Cache down: "Fail open to the DB with a circuit breaker and timeouts."
   - Hot key: "Local in-process cache for celebrity profiles."

Don't list every problem. Staff-level: skip what the interviewer already assumes; dig into the **non-obvious** (invalidation race, hot-key skew, failure behavior).

**End with the trade-off:** "Faster reads and a protected DB, at the cost of possible staleness and another component to operate."

---

## 8. Worked example: Twitter-like profile and timeline

| Data | Layer / pattern | TTL / invalidation |
|---|---|---|
| Profile images, videos | **CDN**, versioned URLs | Long TTL; new URL on change |
| User profile | **Redis, cache-aside** `user:{id}:profile` | 10 min + jitter; delete on edit |
| Home timeline (precomputed list of IDs) | Redis list/sorted set, **write-time fan-out** | Capped length; rebuilt on miss |
| Tweet bodies | Redis, cache-aside `tweet:{id}` | Long TTL (tweets are near-immutable) |
| Celebrity profile (hot key) | In-process cache (5s) in front of Redis, hot-key replication | Short TTL |
| Like / view counters | **Write-behind** style: increment in Redis, flush to DB in batches | Loss of a few counts is OK |
| Feature flags, config | In-process | 30s refresh |
| Nonexistent user IDs | Negative cache | 30-60s |
| Account balance / payments | **Not cached** (strong consistency, read the DB) | n/a |

Say what you *didn't* cache and why.

---

## 9. Interview cheat sheet

1. Quantify the problem first (QPS, latency, DB CPU), then cache.
2. **Default: external Redis + cache-aside**, LRU + TTL (+ jitter).
3. Layers: client → **CDN (static media)** → in-process (hot keys, optimization only) → **Redis** → DB.
4. Write path: **update DB, then delete the key**. Delete, don't overwrite.
5. Write-through = fresh reads, slow writes. Write-behind = fast writes, may lose data. Read-through ≈ CDN.
6. Always have a **TTL** as the staleness backstop.
7. **Stampede** → single flight / lock / early refresh / jitter.
8. **Hot key** → replicate the key, local cache, rate limit.
9. **Penetration** → negative cache / Bloom filter. **Cache down** → fail open with circuit breaker.
10. Don't cache strongly consistent data (balances, inventory at checkout) or everything: *"a well-indexed DB may be enough."*

---

## 10. Self-test

1. Why is a Redis read ~50x faster than a Postgres read for the same row?
2. Walk through cache-aside on read and on write. Why delete instead of set on write?
3. Draw the race where a stale value gets cached after an update. What bounds the damage?
4. Write-through vs write-behind: which can lose data and why? Give a use case for each.
5. Why is a CDN a read-through cache?
6. A key expires and 5,000 requests arrive in that second. What happens, and name three fixes.
7. Why does `singleflight` not fully solve stampede across 50 app servers?
8. Redis shard is at 100% CPU but hit rate is 99%. Diagnose and fix (hot key).
9. Attackers request random nonexistent IDs. How do you protect the DB?
10. When is in-process caching better than Redis, and what's its main drawback?
11. LRU vs LFU: pick one for a "trending videos" cache and justify.
12. Estimate the memory needed to cache 20M user profiles of 2KB each. Does it fit one node?
13. Redis goes down. What does your system do, and how do you avoid taking down the DB with the resulting traffic?
