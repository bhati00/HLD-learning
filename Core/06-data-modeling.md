# 06 — Data Modeling

Spine: Hello Interview's [Data Modeling](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling). This file goes deeper on the parts interviewers probe: *why* a schema looks the way it does, key choice, index design, denormalization with a consistency story, and shard-key choice. Go specifics are included because that is your anchor. Figures marked *(approx)* are commonly quoted ballparks.

How to use it: read §0-§2 once for the mental model, treat §3-§7 as per-topic mini-notes in the 5-step shape (Problem, Mechanism, Trade-off, When, Anchor), §8 is a full worked example, §9 is the interview cheat sheet, §10 is self-test.

---

## 0. The one idea behind everything

**A schema is not a picture of your entities. It is a precomputed answer to your queries.**

Every modeling choice (which DB, which keys, which indexes, what to duplicate, how to shard) is a bet on *how data will be read and written*. If you design from entities alone you get a pretty diagram that falls over on the first real endpoint. So the order is always:

```
Requirements → API endpoints → queries those endpoints need → schema that makes those queries cheap
```

Three inputs decide everything (state them out loud):

| Input | Question | Drives |
|---|---|---|
| **Data volume** | Does it fit on one machine? How fast does it grow? | Sharding, separate stores |
| **Access patterns** | What exact queries does each endpoint run? Read/write ratio? | Indexes, denormalization, shard key, DB type |
| **Consistency needs** | What must never be wrong, even briefly? | Single DB + ACID vs split stores + eventual |

Interview sentence that shows reasoning: *"Feeds must load fast and like counts can lag a few seconds, so I'll keep a denormalized `like_count` on posts. Payments can't be wrong, so those stay in one Postgres with transactions."*

---

## 1. Where it appears in the delivery framework (02)

Twice, and briefly:

1. **Core entities (≈2 min, early).** Nouns only: `User, Post, Follow, Like`. They usually map 1:1 to tables/collections.
2. **High-level design (≈10 min).** When you draw the database box, sketch its schema: key columns, PK/FK, which columns are indexed and why, and how you'd shard *if* needed.

The bar is "clear, functional, matches the requirements," not a normalized ERD. Spend ~2-3 minutes, then move on. A sloppy model hurts later (hot shards, impossible queries); a "good enough" one lets the rest of the interview focus elsewhere.

---

## 2. Choosing the database model

**Problem.** Different workloads need different storage shapes, but each model gives up something. Picking an exotic one to look clever creates operational cost and loses joins/transactions you later need.

**Default: relational (Postgres).** Pick another only when a requirement clearly points away from it. For a ground-up explanation of *why* each model behaves this way (LSM trees, ACID, embed vs reference, query-first modeling), see [06a-database-models-deep-dive.md](./06a-database-models-deep-dive.md).

| Model | Shape | Reach for it when | Modeling impact | Examples |
|---|---|---|---|---|
| **Relational** | Tables, fixed schema, FKs, ACID | Almost everything: users/orders/payments, anything needing transactions, ad-hoc queries | Normalize, add indexes | Postgres, MySQL |
| **Document** | JSON docs, flexible schema | Schema genuinely varies per record or changes rapidly; data is read as one nested blob | Embed related data; denormalize | MongoDB, Firestore |
| **Key-value** | `key → blob`, lookup by exact key | Sessions, caches, feature flags, counters, very high throughput single-key access | Flat; duplicate data per access pattern | Redis, DynamoDB, Memcached |
| **Wide-column** | Partition key + sorted clustering key; rows can differ | Huge write volume, time-series, append-heavy, known query patterns | **Query-first**: one table per query, duplicate freely; time is first-class | Cassandra, HBase |
| **Graph** | Nodes + edges, traversal | Multi-hop relationship queries (rare) | Edges are first-class | Neo4j, Neptune |

Key judgments:

- **"SQL doesn't scale" is mostly a myth.** Read replicas, caching, connection pooling, and sharding take it very far. Large companies run on MySQL/Postgres. Scale is about architecture around the DB, not just the DB.
- **Document DB:** interview requirements are intentionally narrow and stable, so the "flexible schema" argument rarely applies. Only use it if the interviewer says data shape varies or evolves quickly.
- **Key-value is usually a companion, not a replacement.** Typical pattern: Postgres = source of truth, Redis in front for hot reads.
- **Wide-column:** you lose ad-hoc queries and joins; you must know your queries up front. In return you get cheap, huge, append-friendly writes.
- **Graph:** almost never the right interview answer. Even social graphs at Facebook/LinkedIn-scale run on SQL-like stores for core relationship data. Say you considered it and why you didn't.

**Trade-off.** Specialized models buy you one strength (write throughput, flexible shape, traversal) and cost you joins, transactions, and ad-hoc querying, plus a second system to operate. Relational buys flexibility and correctness; you pay with harder horizontal scaling.

**When not.** Don't pick NoSQL because "it scales" (unjustified) or because the schema "might change" (it won't, in the scope of the interview). Don't use a graph DB for "users follow users"; a `follows(follower_id, followee_id)` table is fine.

**Anchor.** `database/sql` + `pgx` for relational. A Go `map[string]T` is a key-value store; `map[K][]V` where you manually keep several maps in sync (by user, by tag, by time) is exactly wide-column/denormalized thinking: *one structure per lookup pattern, you keep them consistent*.

---

## 3. Entities, keys, relationships, constraints

**Problem.** Without identity and integrity rules you get duplicate records, orphans (a post whose user was deleted), and keys that break when business rules change (users change email).

**Mechanism.**

*Entities → tables.* One table per core entity: `users, posts, comments, likes, follows`.

*Primary key (PK):* identifies a row. **Use a system-generated surrogate key, not business data.** Emails change, usernames get recycled; a `user_id` never changes.

*Foreign key (FK):* a column referencing another table's PK (`posts.user_id → users.id`). The DB then guarantees **referential integrity** (no orphans).

*Relationships:*

| Type | Example | How to model |
|---|---|---|
| 1:N | user → posts | FK on the "many" side (`posts.user_id`) |
| N:M | users ↔ posts (likes), users ↔ users (follows) | **Junction table** with two FKs; PK is the pair, e.g. `PRIMARY KEY (user_id, post_id)` |
| 1:1 | user ↔ profile | Rare; usually just merge into one table (or split only for size/security reasons) |

*Constraints:* `NOT NULL`, `UNIQUE`, `CHECK`, composite PK. They move correctness into the DB, where it holds regardless of which service writes.

**Choosing the ID type** (a common follow-up):

| ID | Pros | Cons |
|---|---|---|
| Auto-increment `BIGINT` | Small, sequential (good index locality), simple | Needs a single issuer; leaks volume/order; awkward to shard or generate client-side |
| Random UUIDv4 | Generate anywhere, no coordination, unguessable | 16 bytes; random inserts fragment B-tree indexes (slower writes, worse cache locality) |
| Time-ordered IDs (Snowflake, ULID, UUIDv7) | Generate anywhere **and** roughly sorted by time → good index locality, free "recent first" ordering | Slightly more machinery; embeds a timestamp |

Default line: *"Surrogate `BIGINT` or time-ordered ID as PK; if I need to generate IDs across shards or services I'll use Snowflake-style IDs."*

**Foreign keys have a cost.** Each insert/update triggers a lookup to validate. At very large scale (and always across shards, where a DB-level FK is impossible) teams drop them and enforce integrity in application code, accepting orphans cleaned up by background jobs. Mention this trade-off; don't just say "FKs everywhere."

Example (the social app used throughout):

```sql
CREATE TABLE users (
  id          BIGINT PRIMARY KEY,
  username    TEXT NOT NULL UNIQUE,
  email       TEXT NOT NULL UNIQUE,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE posts (
  id          BIGINT PRIMARY KEY,
  user_id     BIGINT NOT NULL REFERENCES users(id),
  content     TEXT NOT NULL,
  like_count  INT NOT NULL DEFAULT 0,          -- denormalized, see §5
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE likes (                            -- N:M junction
  user_id     BIGINT NOT NULL REFERENCES users(id),
  post_id     BIGINT NOT NULL REFERENCES posts(id),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, post_id)                -- also makes "like twice" impossible
);

CREATE TABLE follows (
  follower_id BIGINT NOT NULL REFERENCES users(id),
  followee_id BIGINT NOT NULL REFERENCES users(id),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (follower_id, followee_id)
);
```

**Trade-off.** Keys, FKs, and constraints give correctness at the DB layer; you pay write overhead and (for FKs) a hard coupling that does not survive sharding.

**When not.** Don't use business data (email, phone) as a PK. Don't model 1:1 as two tables without a reason. Don't rely on DB-enforced FKs across shards or services.

**Anchor.** A composite PK is a Go `map[[2]int64]struct{}` (a set keyed by a struct): inserting the same pair twice is a no-op. `UNIQUE` is the DB-enforced version of "check the map before inserting," but atomic (no race between check and insert).

---

## 4. Indexing for access patterns

**Problem.** Without an index, "posts by user X" is a full table scan: O(rows). At millions of rows every read endpoint becomes slow.

**Mechanism.** An index is a separate sorted structure (usually a B-tree) mapping column values → row locations, so lookup is O(log n) instead of O(n). Like a book index: jump to the page instead of reading the book.

**Method: derive indexes from endpoints, and say so.**

| Endpoint | Query | Index |
|---|---|---|
| `GET /users/{id}/posts` | `WHERE user_id = ? ORDER BY created_at DESC LIMIT 20` | `(user_id, created_at DESC)` |
| `GET /posts/{id}` | by PK | PK index (free) |
| `GET /users/{id}/followers` | `WHERE followee_id = ?` | `(followee_id, follower_id)` (the PK `(follower_id, followee_id)` doesn't help this direction) |
| Login by email | `WHERE email = ?` | `UNIQUE(email)` (index + constraint) |

Rules worth knowing:

- **Composite index = leftmost-prefix.** `(user_id, created_at)` serves queries filtering on `user_id` alone, or `user_id` + `created_at`, but **not** `created_at` alone. Order columns: equality filters first, then the range/sort column.
- **Covers the sort too.** `(user_id, created_at DESC)` returns rows already ordered, so no sort step.
- **Prefer keyset pagination over `OFFSET`.** `OFFSET 100000` still walks 100k rows. Use `WHERE user_id=? AND (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT 20` (the `id` is a tie-breaker so equal timestamps don't skip/duplicate rows).
- **Don't index everything.** Every index slows each write (it must be updated too) and uses memory/disk. Low-selectivity columns (a boolean) are rarely worth it.
- Deep dive on B-tree vs hash vs LSM, covering indexes, etc. is topic 7.

**Trade-off.** Faster reads vs slower writes and more storage. Index only what an actual endpoint needs.

**When not.** Write-heavy, append-only tables with few read patterns (event logs); tiny tables; columns never used in a filter/sort.

**Anchor.** A `map[userID][]Post` you maintain alongside the main `[]Post` *is* an index: O(1) lookup instead of scanning the slice, and you pay on every insert to keep it updated. `sort.Search` on a sorted slice is the B-tree idea (binary search over ordered keys).

---

## 5. Normalization vs denormalization

**Problem.** Storing the same fact in many places makes updates risky (change a username, miss a row, now the data disagrees). But storing it in one place can force expensive joins on the hot read path.

**Mechanism.**

- **Normalized:** each fact lives in exactly one place. `posts` stores `user_id`; the username lives only in `users`. Reads need a join; writes touch one row; no anomalies.
- **Denormalized:** deliberately duplicate data to make a hot read cheap (embed `username` in each post, store `like_count` on the post, precompute a feed). Reads are one lookup; writes must update every copy.

**Default rule: start normalized, denormalize only when a measured/obvious read pattern demands it.** The consistency bugs from duplication are harder to fix than the performance problem you were solving.

Legitimate reasons to denormalize:

- **Counters and aggregates** on hot reads (`like_count`, `follower_count`), instead of `COUNT(*)` per page load.
- **Immutable snapshots**: an order stores the *price at purchase time* and the shipping address used, because history must not change when the product or profile changes. (This is not really "duplication," it is recording a fact about that moment.) Same for audit logs.
- **Read-optimized/derived views**: search indexes, precomputed feeds, analytics tables.
- **Stores without joins** (key-value, wide-column): you have no choice; duplicate per access pattern.

**Keep the source of truth clean; denormalize in a derived layer.** Postgres stays normalized; the denormalized shape lives in a cache (Redis), a search index, or a materialized view, rebuilt from the source. If it gets corrupted, you can regenerate it.

**Keeping copies consistent** (always give the interviewer this story):

| Technique | How | Cost |
|---|---|---|
| Same transaction | Update both rows atomically | Only within one DB; lock contention on hot rows |
| Eventual / async | Write source, publish event (Kafka/outbox), a consumer updates the derived copy | Copy lags; need idempotent consumers; reconcile periodically |
| Recompute | Periodic job recomputes counters from the source | Staleness window |
| Cache with TTL / invalidation | Derived view expires or is invalidated on write | Stale reads, invalidation bugs |

Counter example (idempotent, same transaction):

```go
func Like(ctx context.Context, db *sql.DB, userID, postID int64) error {
    tx, err := db.BeginTx(ctx, nil)
    if err != nil { return err }
    defer tx.Rollback()

    // PK (user_id, post_id) makes a repeat like a no-op instead of a double count
    res, err := tx.ExecContext(ctx,
        `INSERT INTO likes (user_id, post_id) VALUES ($1, $2) ON CONFLICT DO NOTHING`,
        userID, postID)
    if err != nil { return err }

    if n, _ := res.RowsAffected(); n == 1 {
        // atomic increment in SQL, not read-modify-write in Go
        if _, err := tx.ExecContext(ctx,
            `UPDATE posts SET like_count = like_count + 1 WHERE id = $1`, postID); err != nil {
            return err
        }
    }
    return tx.Commit()
}
```

Hot-row warning: a celebrity post receiving thousands of likes/sec makes that one `posts` row a lock hot spot. Fix: buffer likes (Redis `INCR` / queue) and flush counts in batches, accepting a slightly stale count (see topic 14, contention).

**Trade-off.** Denormalization buys fast reads; you give up simple writes, storage, and strict consistency, and you take on the job of keeping copies in sync.

**When not.** Data that changes often and must be exact everywhere (balances, inventory) should not be copied around; keep one authoritative row and read it (or cache it carefully). Don't denormalize "just in case" before you know the read pattern.

**Anchor.** Think of the DB as one canonical struct and the cache as a derived `map` you rebuild from it. In Go the "update the counter atomically" idea is `atomic.AddInt64` instead of read-then-write; the DB equivalent is `SET x = x + 1`. Caching/stampede details: `singleflight` (topic 8).

---

## 6. Scaling the model: sharding and the shard key

**Problem.** Data or write volume outgrows one machine. You must split rows across machines, and the split decides which queries stay cheap.

**Mechanism.** Pick a **shard key**; route each row to a shard by `hash(key) → shard` (or by range). The rule:

> **Shard by your primary access pattern**, so one request is answered by one shard.

If the main query is "posts by user," shard by `user_id`: all of a user's posts live together, `GET /users/{id}/posts` hits one shard.

Pitfalls:

- **Cross-shard queries** (a feed merging posts from 500 followed users across many shards) need scatter-gather: slow, and tail latency is the slowest shard. Avoid by design, or precompute (fan-out on write) into a per-user feed store.
- **Hot shards / hot keys.** Time-range sharding (`shard = month`) looks natural for "recent posts" but sends *all* current writes to the newest shard. Fine for archival/analytics (writes spread, old data cold), bad for write-heavy live traffic. A celebrity `user_id` is a hot key even with hash sharding.
- **FKs and joins across shards don't work.** Co-locate related tables on the same shard key (`users`, `posts`, `likes by user_id`), or accept app-level integrity.
- **The shard key is nearly permanent**; changing it means migrating all data. Naive `hash % N` reshuffles almost every key when N changes, which is why consistent hashing (topic 10) or a fixed large number of logical shards mapped to physical nodes is used.
- Secondary access patterns (e.g., "likes on a post" when sharded by `user_id`) need a second copy of the data keyed differently (denormalization again) or a global secondary index.

**Trade-off.** Horizontal scale of data and writes vs. lost cross-shard joins/transactions, operational complexity, and a hard-to-change key.

**When.** Only after simpler tools are exhausted or clearly insufficient: indexes, caching, read replicas, vertical scaling, archiving. State a number: *"~1 TB and 50k writes/s is past one Postgres primary, so shard by `user_id`."* **When not:** a few hundred GB and modest QPS; sharding early is pure cost. (Details: topic 9.)

**Anchor.** The **sharded-mutex map** pattern: split one big `map` into N buckets chosen by `hash(key) % N`, each with its own lock, to cut contention:

```go
type Shard struct {
    mu sync.RWMutex
    m  map[string]string
}
type ShardedMap struct{ shards [64]Shard }

func (s *ShardedMap) shard(key string) *Shard {
    h := fnv.New32a(); h.Write([]byte(key))
    return &s.shards[h.Sum32()%uint32(len(s.shards))]
}
```

Same ideas apply: key choice decides distribution, a hot key still hammers one bucket, and an operation spanning keys (iterate all) must touch every shard.

---

## 7. NoSQL modeling in one page (query-first)

When you do choose Cassandra/DynamoDB, the method inverts: **list queries first, then design one table per query.**

- **Partition key** → which node holds the data (must be high-cardinality, evenly accessed).
- **Clustering/sort key** → order within a partition (enables range scans).

```
Table posts_by_user      PK: (user_id)  CK: created_at DESC   → "latest posts of a user"
Table post_by_id         PK: (post_id)                        → "fetch one post"
Table likes_by_post      PK: (post_id)  CK: user_id           → "who liked this post"
```

Same post is written to several tables (duplication on purpose); the app (or a stream) keeps them in step. Partitions must stay bounded: an unbounded "all events for a device" partition grows forever, so add a bucket to the key, e.g. `(device_id, day)`.

**Trade-off.** Predictable low-latency at huge scale vs. no ad-hoc queries, no joins, and manual duplication/consistency.

---

## 8. Worked example: model "posts + follows + feed" in interview order

Prompt: *social app; users post, follow others, like, view a home feed.*

1. **Requirements → API:** `POST /posts`, `POST /follow`, `POST /posts/{id}/like`, `GET /users/{id}/posts`, `GET /feed`.
2. **DB choice:** Postgres. Relational data, need uniqueness/transactions, moderate query variety. (*Not* graph: follows is just a two-column table.)
3. **Entities & keys:** `users, posts, likes, follows` as in §3 (surrogate IDs, junction tables, composite PKs).
4. **Indexes tied to endpoints:** `posts(user_id, created_at DESC)` for profile pages; `follows(followee_id, follower_id)` for "followers of X"; PKs cover the rest.
5. **Denormalize?** `posts.like_count` (cheap counter, eventual is fine). Feed: naive pull = join `follows` × `posts` per request (expensive at scale). So: either a **Redis sorted set per user** of recent post IDs (fan-out on write, hydrate posts by ID), or a pull/merge hybrid for celebrities. Source of truth stays normalized; the feed is a derived, rebuildable cache.
6. **Scale:** shard `posts` by `user_id`; profile page hits one shard; the feed is served from the per-user precomputed store, avoiding scatter-gather. Mention the celebrity hot-key problem and the hybrid fan-out answer.

Whiteboard line: *"Postgres, four tables, composite PKs on the junctions, index `(user_id, created_at)` for the profile endpoint, denormalized `like_count`, feed precomputed in Redis, shard posts by `user_id` when we pass one primary."*

---

## 9. Interview cheat sheet

### Process (the six steps, in order, ~2-3 min total)
1. Pick the database type (default Postgres; justify deviations).
2. List the columns each functional requirement needs, per entity.
3. State PKs and FKs for each relationship (junction table for N:M).
4. Name indexes and the endpoint each one serves.
5. Decide whether to denormalize, and how copies stay consistent.
6. Shard only if needed; shard key = primary access pattern.

### Defaults
| Decision | Default | Deviate when |
|---|---|---|
| Database | Postgres | write-heavy time-series/telemetry → Cassandra/DynamoDB; pure key lookup/caching → Redis/DynamoDB |
| Primary key | Surrogate ID (time-ordered if generated distributed) | never business data |
| N:M | Junction table with composite PK | |
| Schema form | Normalized | measured hot read, counters, snapshots, derived views |
| Denormalized data lives in | Cache / search index / materialized view | key-value or wide-column stores force it |
| Pagination | Keyset, not OFFSET | tiny result sets |
| Sharding | Not yet | past a single node's data/write capacity |

### Phrases that signal depth
- "I'm deriving indexes from the endpoints: `GET /users/{id}/posts` needs `(user_id, created_at)`."
- "The source of truth stays normalized; the denormalized read model lives in a cache I can rebuild."
- "Orders store the price at purchase time, because history must not change when the product does."
- "Counters are eventually consistent and updated atomically in SQL, not read-modify-write."
- "Shard key is `user_id` because that's the dominant access pattern; time-range sharding would funnel all writes to one hot shard."
- "FKs don't cross shards, so integrity moves to the application and a reconciliation job."

### Common mistakes
- Opening with a graph/document DB to look sophisticated.
- Email as primary key.
- Denormalizing up front "for performance" with no read pattern and no consistency plan.
- Schema with no indexes, or indexes with no endpoint justifying them.
- Sharding at 100 GB; sharding by timestamp for a write-heavy workload.
- Complex multi-table reporting joins on the hot path without discussing caching or precomputation.

### Where this shows up later in the plan
DB indexing (#7), Caching (#8, denormalized read models), Sharding (#9) and consistent hashing (#10), CAP (#11, consistency choices), Scaling reads/writes (#12-13), Contention (#14, hot rows/counters), Postgres (#21), DynamoDB/Cassandra (#23, query-first modeling), Bitly (#25, key design), News feed (#27, fan-out), Ticketmaster/Flash sale (#30-31, inventory rows and constraints), Payment system (#33, ACID + snapshots).

---

## 10. Self-test

Answer in interview style (decision → why → trade-off). Answers not included; attempt them, then ask for a check.

1. You are designing an e-commerce order system. Pick the database, list the entities and keys, and explain why an order line item stores `price_at_purchase` instead of joining to `products.price`.
2. `GET /users/{id}/posts?limit=20` is slow at 500M rows. Which index fixes it, why does column order matter, and why is `OFFSET`-based pagination a problem?
3. Users "like" posts. Model it, prevent double-likes, and show the home page like counts cheaply. What consistency do you accept, and what breaks when one post goes viral?
4. A teammate wants to shard `posts` by `created_at` month "because feeds show recent posts." What goes wrong, and what shard key would you choose and what query becomes hard?
5. Your DB is sharded by `user_id`. How do you serve "who liked this post?" and a home feed built from 500 followed users without scatter-gather on every request?
6. When would you drop foreign keys, and what do you do instead? How does sharding force this?
7. Auto-increment vs UUIDv4 vs Snowflake/UUIDv7 for the primary key of a table that will be sharded and inserted at high rate: compare, and pick one.
8. The interviewer says "use MongoDB, our schema changes a lot." Under what conditions would you agree, and how does your modeling change compared to Postgres?
